# macOS + Windows 本地跑大模型完整指南

> macOS 测试机：MacBook Air M4 / 16GB（实测环境）
> Windows 章节：通用流程 + 显存对应表
> 更新日期：2026-11-19

---

## 目录

1. [硬件自检](#一硬件自检)
2. [安装 Ollama](#二安装-ollama)
3. [第一次运行](#三第一次运行)
4. [你这台机器能跑多大](#四你这台机器能跑多大)
5. [性能调优](#五性能调优)
6. [模型清单](#六模型清单)
7. [从 HuggingFace 拉自定义模型](#七从-huggingface-拉自定义模型)
8. [接入其他工具](#八接入其他工具)
9. [故障排查](#九故障排查)
10. [合规提示](#十合规提示)
11. [Windows 环境完全指南](#十一windows-环境完全指南)
12. [pi-gui 桌面版](#十二pi-gui-桌面版)

---

## 一、硬件自检

先跑这三条，确认你的配置：

```bash
sysctl -n machdep.cpu.brand_string
system_profiler SPHardwareDataType | grep -E "Model Name|Chip|Memory"
df -h / | tail -1
```

**本文实测环境：**

| 项目 | 数值 |
|---|---|
| 机型 | MacBook Air (Mac16,12) |
| 芯片 | Apple M4，10 核（4 性能 + 6 能效），10 核 GPU |
| 统一内存 | 16 GB |
| 内存带宽 | 约 120 GB/s |
| 系统 | macOS 15.5 |
| 可用磁盘 | 301 GB |

### 关键认知：统一内存架构（UMA）

Apple Silicon 的 CPU 和 GPU **共享同一块内存**，没有独立显存。

- **好处**：不用像 PC 那样卡显存，模型能用的内存上限 = 系统内存
- **代价**：内存总量就是硬天花板，而且**跑模型时系统会变卡**

### 内存分配建议

| 系统内存 | 分给模型 | 留给系统 |
|---|---|---|
| 16 GB | 9~10 GB | 6~7 GB |
| 24 GB | 15~16 GB | 8 GB |
| 32 GB | 22~24 GB | 8~10 GB |

---

## 二、安装 Ollama

```bash
brew install ollama
```

启动服务（两种方式选一）：

```bash
# 方式一：前台运行（关掉终端就停）
ollama serve

# 方式二：后台常驻（推荐）
brew services start ollama
```

验证：

```bash
ollama --version
curl -s http://localhost:11434/api/version
```

### 国内网络检查

Ollama 的模型仓库走 `registry.ollama.ai`，**国内可直连，不需要镜像**。实测：

| 地址 | 状态 |
|---|---|
| `registry.ollama.ai/v2/...` | ✅ 通 |
| `ollama.com/library` | ✅ 通 |
| `huggingface.co` | ❌ 不通（需镜像） |
| `hf-mirror.com` | ✅ 通 |

---

## 三、第一次运行

```bash
ollama run qwen2.5:7b
```

首次会自动下载（约 4.7GB），然后进入交互对话。

常用命令：

```bash
ollama list                 # 看本地模型
ollama ps                   # 看正在加载的模型
ollama rm qwen2.5:7b        # 删除模型
ollama show qwen2.5:7b      # 看模型参数
/bye                        # 退出对话
```

**预期速度**（M4 / 16GB / 7B Q4）：**20~30 token/s**

---

## 四、你这台机器能跑多大

### 估算公式

```
Q4 量化模型大小 ≈ 参数量（B） × 0.6 GB
```

| 参数量 | Q4 大小 | 16GB 能否跑 | 体验 |
|---|---|---|---|
| 2~4B | 1.5~2.5 GB | ✅ | 很轻松，几乎不发热 |
| **7~9B** | **4~6 GB** | ✅ | **甜点区，推荐** |
| 12B | 7~8 GB | ✅ | 可以，略紧张 |
| **14B** | **8~9 GB** | ⚠️ | 极限，要关后台 |
| 27B | 16~17 GB | ❌ | 内存不够 |
| 32B+ | 20 GB+ | ❌ | 不行 |

### 速度估算

```
token/s ≈ 内存带宽 ÷ 模型文件大小
```

M4 约 120 GB/s：

| 模型 | 理论 | 实测（含损耗） |
|---|---|---|
| 7B Q4 | 30 t/s | 20~30 t/s |
| 9B Q4 | 22 t/s | 16~22 t/s |
| 14B Q4 | 15 t/s | 12~18 t/s |

> 无风扇的 MacBook Air 连续跑 14B 十几分钟会降频，掉到 8 t/s 左右。

---

## 五、性能调优

### 环境变量（写进 `~/.zshrc`）

```bash
# 开启 Flash Attention，长上下文提速 20~40%
export OLLAMA_FLASH_ATTENTION=1

# KV Cache 量化，省内存
export OLLAMA_KV_CACHE_TYPE=q8_0

# 模型在内存里保持 30 分钟不卸载（默认 5 分钟）
export OLLAMA_KEEP_ALIVE=30m

# 允许并行请求数
export OLLAMA_NUM_PARALLEL=1
```

改完执行 `source ~/.zshrc`，然后重启服务：

```bash
brew services restart ollama
```

### 上下文长度

Ollama 默认 `num_ctx=4096`，偏小。**上下文越长越吃内存**，16GB 建议：

| 模型大小 | 建议 num_ctx |
|---|---|
| 4B | 16384 |
| 7~9B | 8192~16384 |
| 12~14B | 4096~8192 |

临时指定：

```bash
ollama run qwen2.5:7b --parameter num_ctx 8192
```

永久修改见下一节的 Modelfile。

---

## 六、模型清单

本机只装了两个（实测数据见「八点五」）：

| 代号 | 模型 | 大小 |
|---|---|---|
| **主模型** | `kiwi_kiwi/qwen3.8-abliterated-9b:q4k` | 5.8 GB |
| **RP 模型** | `aiden_lu/peach-9b-8k-roleplay` | 5.3 GB |

想要别的，自己找：

```bash
# 搜索
open "https://ollama.com/search?q=abliterated"
open "https://ollama.com/search?q=roleplay"
open "https://hf-mirror.com/models?search=abliterated"
```

**选模型的判断标准：**

| 看什么 | 标准 |
|---|---|
| 参数量 | 16GB 最多 14B，甜点是 7~9B |
| 量化 | 优先 `Q4_K_M`，避开 `IQ2/IQ3`（掉智明显） |
| 中文 | Qwen 系最好，Llama/Mistral 底子弱 |
| tags | 先查 tags 页，可能没有 `latest` |

## 七、从 HuggingFace 拉自定义模型

国内 `huggingface.co` 直连不通（实测 000），必须走镜像。

### 1. 配置镜像

```bash
# 写进 ~/.zshrc
export HF_ENDPOINT=https://hf-mirror.com
```

### 2. 安装下载工具

```bash
pip install -U "huggingface_hub[cli]"
```

### 3. 下载 GGUF 文件

```bash
# 只下载单个 Q4_K_M 文件（推荐，省磁盘）
hf download TheDrummer/RimDialogue-3B-v1-GGUF \
  RimDialogue-3B-v1.Q4_K_M.gguf \
  --local-dir ~/models/rimdialogue

# 或者列出仓库所有文件，先看清楚再下
hf models ls TheDrummer/RimDialogue-3B-v1-GGUF
```

**量化档位怎么选：**

| 后缀 | 质量 | 大小 | 建议 |
|---|---|---|---|
| `Q8_0` | 几乎无损 | 最大 | 内存富裕时用 |
| **`Q4_K_M`** | **平衡最好** | **中等** | **默认选这个** |
| `Q3_K_M` | 有损 | 小 | 内存紧张时 |
| `Q2_K` | 明显掉智 | 最小 | 不推荐 |

### 4. 导入 Ollama

先写一个 `Modelfile`：

```dockerfile
FROM ./RimDialogue-3B-v1.Q4_K_M.gguf

PARAMETER num_ctx 8192
PARAMETER temperature 0.85
PARAMETER top_p 0.92
PARAMETER repeat_penalty 1.08

SYSTEM "你是一个角色扮演助手，始终以第一人称、口语化地回应。"
```

然后：

```bash
cd ~/models/rimdialogue
ollama create rimdialogue:q4 -f Modelfile
ollama run rimdialogue:q4
```

### 5. 直接拉 HF 仓库（Ollama 0.3+ 支持）

```bash
# 需要先设 HF_ENDPOINT，否则会卡在 huggingface.co
ollama run hf.co/TheDrummer/RimDialogue-3B-v1-GGUF:Q4_K_M
```

---

## 八、接入其他工具

### A. OpenAI 兼容 API

Ollama 自带兼容层，任何支持 OpenAI 协议的客户端都能接：

```bash
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen2.5:7b",
    "messages": [{"role":"user","content":"你好"}],
    "stream": false
  }'
```

| 参数 | 值 |
|---|---|
| Base URL | `http://localhost:11434/v1` |
| API Key | 任意字符串（如 `ollama`） |
| Model | `ollama list` 里的名字 |

### B. 图形界面

```bash
# Open WebUI（功能最全，类似 ChatGPT 界面）
docker run -d -p 3000:8080 \
  -v open-webui:/app/backend/data \
  --add-host=host.docker.internal:host-gateway \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  --name open-webui ghcr.io/open-webui/open-webui:main
# 打开 http://localhost:3000

# 或者更简单：装 LM Studio（图形化，能直接搜模型）
brew install --cask lm-studio
```

### C. 接入 pi

pi 支持自定义 provider。在配置里加一个指向本地的入口：

```
provider: ollama
baseUrl: http://localhost:11434/v1
api: openai-completions
model: qwen2.5:7b
```

具体字段格式参考 pi 文档 `docs/custom-provider.md`。接入后写代码、查资料时数据不出本机。

### D. 命令行直接调用

```bash
ollama run qwen2.5:7b "用一句话解释什么是量子纠缠"

# 管道输入
cat 文档.md | ollama run qwen2.5:7b "总结这篇文档的三个要点"
```

---

## 八点五、实测记录（M4 / 16GB / 2026-11-19）

本节是实际安装后跑出来的结果，**不是理论值**，踩到的坑都记在这里。

### 已安装的模型（就这两个）

| 代号 | 模型 | 大小 | 速度 | 中文 | 备注 |
|---|---|---|---|---|---|
| **主模型** | `kiwi_kiwi/qwen3.8-abliterated-9b:q4k` | 5.8 GB | 16~17 t/s | ✅ 强 | 日常通用，**需 `--think=false`** |
| **RP 模型** | `aiden_lu/peach-9b-8k-roleplay` | 5.3 GB | 15~16 t/s | ✅ 好 | 角色扮演 |

**磁盘占用 10 GB。** 两者都是 9B 级，16GB 机器的甜点区。

> 14B 档待补（换机器或换模型后再测）。此前测过的 `richardyoung/qwen3-14b-abliterated:iq4_xs` 质量不合格，已删除。

### 建议加两个 shell 别名

模型全名太长，加到 `~/.zshrc`：

```bash
alias k9='ollama run kiwi_kiwi/qwen3.8-abliterated-9b:q4k --think=false'
alias p9='ollama run aiden_lu/peach-9b-8k-roleplay'
```

之后直接 `k9` / `p9` 就能聊。

### 坑 1：默认上下文 65536，会吃爆内存

`kiwi_kiwi/qwen3.8-abliterated-9b:q4k` 自带 `num_ctx = 65536`。16GB 机器直接跑会疯狂 swap。

**已用 Modelfile 覆盖成 8192**，验证生效：

```bash
ollama show kiwi_kiwi/qwen3.8-abliterated-9b:q4k --parameters
```

从 HuggingFace 导入模型时务必检查这一项。

### 坑 2：Qwen3.5 系模型会输出思考链

这个模型的 template 里硬编码了 thinking，**`PARAMETER think false` 不支持**（会报 `unknown parameter 'think'`），在 SYSTEM 里写 `/no_think` 也无效（反而更糟）。

**唯一有效的方式是调用时传参：**

```bash
# 命令行
ollama run kiwi_kiwi/qwen3.8-abliterated-9b:q4k --think=false "你的问题"

# API
curl http://localhost:11434/api/generate -d '{
  "model": "kiwi_kiwi/qwen3.8-abliterated-9b:q4k",
  "prompt": "你的问题",
  "think": false
}'
```

不加的话输出长这样（思考过程混在正文里）：

```
用户要求用一句话解释熵，需要简洁准确。熵是热力学和信息论中的核心概念……

熵是描述系统无序程度的物理量……
```

### 坑 3：`brew services` 会覆盖环境变量

`brew services restart ollama` 每次都会重新生成 plist，**手动加的 `OLLAMA_MODELS` 会被清掉**，模型会默默下到 `~/.ollama`。

**解决办法：改用自定义 LaunchAgent**（已配置好）：

```
~/Library/LaunchAgents/com.local.ollama.plist    # Label: com.local.ollama
```

管理命令：

```bash
# 停止
launchctl bootout gui/$(id -u)/com.local.ollama

# 启动
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.local.ollama.plist

# 查看状态
launchctl print gui/$(id -u)/com.local.ollama | grep state
```

**不要再对 ollama 用 `brew services`**，否则目录配置会丢。

### 坑 4：Ollama 模型名不一定有 `latest` tag

```bash
ollama pull kiwi_kiwi/qwen3.8-abliterated-9b        # ❌ Error: file does not exist
ollama pull kiwi_kiwi/qwen3.8-abliterated-9b:q4k    # ✅ 5.8GB
```

先看 tags 页再拉：

```bash
open "https://ollama.com/<user>/<model>/tags"
```

### 日常怎么用

```bash
# 通用问答 / 写作 / 翻译（走别名）
k9

# 角色扮演
p9

# 不想加别名，用全名
ollama run kiwi_kiwi/qwen3.8-abliterated-9b:q4k --think=false
ollama run aiden_lu/peach-9b-8k-roleplay
```

---

## 八点六、如何自己构建带提示词的模型

### 核心概念

Modelfile 是**配方文件**，不是镜像。`ollama create` 只生成几百字节的配置文件指向已有权重，**不复制那几 GB**。

实测数据：重新构建一次耗时 **0.5 秒**，磁盘占用 **0 增加**。

```
blobs/sha256-7bda57...  5.4 GB   ← 权重只有一份
blobs/sha256-e07d45...   984 B   ← 配置层（提示词+参数）
```
同一个基础模型的多个名字（比如你自己建的不同人设版本）共享同一份 5.4GB 权重，各自只挂一个几百字节的配置。

### 三步流程

**第 1 步：写 Modelfile**

存到 `~/workspace/llm/modelfiles/<名字>`，内容格式：

```dockerfile
FROM kiwi_kiwi/qwen3.8-abliterated-9b:q4k   # 必须指向已下载的模型

PARAMETER num_ctx 8192                      # 上下文长度，16GB 建议 8192
PARAMETER temperature 0.8                   # 0~1，越高越随机
PARAMETER top_p 0.9                         # 采样范围
PARAMETER repeat_penalty 1.05               # 抑制重复

SYSTEM "你叫小满，是一个温柔、有耐心的陪伴者。始终用中文聊天……"
```

**第 2 步：构建**

```bash
cd ~/workspace/llm/modelfiles
ollama create 你的名字 -f 你的文件
```

**第 3 步：验证并运行**

```bash
ollama show 你的名字 --system       # 看提示词是否生效
ollama show 你的名字 --parameters   # 看参数
ollama run 你的名字
```

### 已备好的四份配方

`~/workspace/llm/modelfiles/` 里已经写好，按需构建即可：

当前 `modelfiles/` 里没有现成配方——需要时自己建，模板如下：

```bash
cat > ~/workspace/llm/modelfiles/我的助手 << 'EOF'
FROM kiwi_kiwi/qwen3.8-abliterated-9b:q4k

PARAMETER num_ctx 8192
PARAMETER temperature 0.7

SYSTEM "你的提示词写这里"
EOF

cd ~/workspace/llm/modelfiles
ollama create 我的助手 -f 我的助手
ollama run 我的助手
```

### 改提示词的两种方式

**方式 A：临时改（不保存）**

```bash
ollama run kiwi_kiwi/qwen3.8-abliterated-9b:q4k --think=false
>>> /set system "你是一个说话简短的助手，爱用网络梗。"
>>> /show system
```

**方式 B：永久改**

```bash
vim ~/workspace/llm/modelfiles/我的助手   # 改 SYSTEM
cd ~/workspace/llm/modelfiles
ollama create 我的助手 -f 我的助手    # 0.5 秒完成
```

### 什么时候会真的占用磁盘

| 改动 | 后果 |
|---|---|
| 改 SYSTEM / PARAMETER | 0.5 秒，0 磁盘 |
| 改 `FROM` 指向另一个模型 | 会下载新权重的几 GB |

### 删除构建出来的模型

```bash
ollama rm kiwi_kiwi/qwen3.8-abliterated-9b:q4k
```

不会删掉基础权重（ollama 会检查引用计数），磁盘大小不变。配方文件也还在，随时可以重建。

---

## 八点七、让思考过程变成中文（实测结论：很难）

### 先说结论

**思考语言基本由「输入语言」决定，改 SYSTEM 和改 TEMPLATE 都改不动。**

| 方法 | 中文提问 | 英文提问 |
|---|---|---|
| 原始模型 | ✅ 中文思考 | ❌ 英文思考 |
| SYSTEM 写「必须用中文思考」 | ✅ | ❌ |
| TEMPLATE 注入「【全程中文思考】」 | ✅ | ❌ |
| TEMPLATE 预填中文开头（prefill） | ✅ | ❌（预填被丢弃） |
| TEMPLATE 在 user 消息后追加指令 | ✅ | ⚠️ 中英混杂，仍以英文为主 |
| **直接在用户消息内容末尾加指令** | ✅ | **✅ 中文** |

### 唯一有效的方法

**把指令写进用户消息本身，紧贴问题：**

```bash
ollama run kiwi_kiwi/qwen3.8-abliterated-9b:q4k --think=false "What is the capital of France? 请用中文思考并用中文回答。"
```

实测结果：

```
用户问的是法国的首都，用中文思考并用中文回答。这是一个简单的事实性问题，
不需要复杂推理。法国首都是巴黎。
```

而同样的问题，指令放在 SYSTEM 或 TEMPLATE 里，输出就是：

```
The user is asking "What is the capital of France?" in English...
```

### 为什么改不动

1. **近因效应**：指令离生成位置越近，权重越高。SYSTEM 在几千 token 之前，早被注意力稀释
2. **模板注入被当噪音**：模型把模板里额外插入的句子视为格式噪音，直接忽略
3. **语言由内部表征决定**：英文输入 → 英文内部表征 → 英文思考链，这是训练分布决定的，后置指令只能部分干预

### 实用建议（三选一）

| 你的情况 | 做法 |
|---|---|
| **最省事** | **用中文提问**，思考自然就是中文 |
| 必须用英文提问 | 在问题末尾加「请用中文思考并回答」 |
| 不在乎思考过程 | `--think=false` 直接关掉，问题消失 |

```bash
# 关掉思考，最简单
ollama run kiwi_kiwi/qwen3.8-abliterated-9b:q4k --think=false "What is the capital of France?"
```

### 已撤销的改动

文档早期版本写过「改 TEMPLATE 有效」，**那是误判**——当时测试用例恰好是中文提问，所以看起来有效。实际用英文提问测试时全部失败。

已把构建过的模型里的 TEMPLATE 注入全部移除（副作用是会丢失工具调用能力，不值得）。

**如果以后看到有人说「注入模板就能让思考变中文」，基本是没做英文提问的对照组。**

---

## 九、故障排查

| 症状 | 原因 | 解决 |
|---|---|---|
| 下载卡住不动 | registry 波动 | `brew services restart ollama` 后重试；或改从 hf-mirror 手动下 |
| `ollama run` 报内存不足 | 模型超过可用内存 | 换更小的量化（Q4→Q3），或减小 `num_ctx` |
| 系统卡死、风扇狂转 | 模型 + 浏览器抢内存 | 关掉 Chrome / 微信，跑 14B 前务必清后台 |
| 速度从 20 t/s 掉到 8 t/s | 无风扇降频 | 垫高底盖、别放床上；或改用 7B |
| `connection refused` | 服务没起 | `brew services start ollama` |
| 中文回答乱码/断句 | 模型中文弱 | 换 Qwen 系列，别用 Llama 原版 |
| HF 下载报 SSL 错误 | 直连被打断 | 确认 `HF_ENDPOINT=https://hf-mirror.com` 已生效 |
| 模型加载很久 | 首次要从磁盘读入内存 | 正常，7B 约 3~5 秒，14B 约 10 秒 |
| 长时间不用后第一次很慢 | 模型已被卸载出内存 | 设 `OLLAMA_KEEP_ALIVE=30m` |

### 查看实时资源占用

```bash
# 看 Ollama 进程吃多少内存
ps aux | grep ollama

# 看模型是否在显存/内存里
ollama ps
```

---

## 十、合规提示

1. **abliterated / uncensored 模型移除了安全对齐**，输出的内容不受模型自身约束。**责任在使用者**。
2. 各模型的开源许可证不同（Apache 2.0 / Llama 社区许可 / 自定义），商用前务必单独核查。
3. 生成内容若涉及他人肖像、真实人物、未成年人，**无论模型是否"无审查"，都受法律约束**。
4. 本地运行的隐私优势只体现在**不联网、不上传**。如果你用了第三方 Web UI 或云同步，这个优势就不存在了。
5. 角色扮演类模型产出的内容属于虚构，不应冒充真实信息使用。

---

## 十一、Windows 环境完全指南

同样的模型，Windows 上的关键区别是：**显存是硬限制，不是共享内存**。

### 11.1 硬件与显存对应表

| 显存 | 能跑的模型 | 预期速度 |
|---|---|---|
| 4 GB | 3~4B Q4 | 15~25 t/s |
| 6 GB | 7B Q4 | 20~35 t/s |
| **8 GB** | **7~9B Q4** | **18~30 t/s** |
| **12 GB** | **14B Q4** | **15~22 t/s** |
| 16 GB | 14B Q5/Q6、27B Q4 | 12~18 t/s |
| 24 GB | 27B Q4/Q5、32B Q4 | 10~15 t/s |

**没有独显（纯 CPU）**：只能跑 3~7B，速度 **2~8 t/s**，体验很差。

显存不够时，Ollama 会自动把部分层卸载到 CPU，能跑但速度暴跌。用 `ollama ps` 看 `PROCESSOR` 列：

```
100% GPU          ← 正常
40%/60% CPU/GPU   ← 显存不够，速度掉一半以上
100% CPU          ← 完全没用到 GPU
```

### 11.2 安装

1. 下载：<https://ollama.com/download/windows>
2. 双击 `OllamaSetup.exe`，一路下一步
3. 装完托盘区会出现羊驼图标，服务自动启动
4. 打开 **PowerShell** 验证：

```powershell
ollama --version
ollama list
```

> Windows 版自带 CUDA / ROCm 运行时，NVIDIA 卡一般开箱即用。AMD 卡需要较新的驱动，且支持不稳定。

### 11.3 修改模型目录（重要）

默认路径：`C:\Users\<用户名>\.ollama\models`

**改成你的大容量盘：**

```powershell
# 用户级（不需要管理员，推荐）
setx OLLAMA_MODELS "D:\ollama\models"

# 或者系统级（需要管理员 PowerShell）
setx OLLAMA_MODELS "D:\ollama\models" /M
```

**然后必须重启 Ollama：**

1. 右下角托盘找到羊驼图标
2. 右键 → `Quit Ollama`
3. 从开始菜单重新打开 Ollama
4. 验证：

```powershell
[Environment]::GetEnvironmentVariable("OLLAMA_MODELS","User")
# 应输出 D:\ollama\models

ollama list
```

**其他建议的变量：**

```powershell
setx OLLAMA_FLASH_ATTENTION 1
setx OLLAMA_KV_CACHE_TYPE q8_0
setx OLLAMA_KEEP_ALIVE 30m
```

同样需要重启 Ollama 才生效。

### 11.4 拉取同样的模型

```powershell
# 中文主力
ollama pull kiwi_kiwi/qwen3.8-abliterated-9b:q4k

# 角色扮演
ollama pull aiden_lu/peach-9b-8k-roleplay
```

### 11.5 构建带人设的模型

Windows 下写 Modelfile 建议用 PowerShell 的 here-string：

```powershell
mkdir D:\llm\modelfiles -Force
cd D:\llm\modelfiles

@"
FROM kiwi_kiwi/qwen3.8-abliterated-9b:q4k

PARAMETER num_ctx 8192
PARAMETER temperature 0.8

SYSTEM "你叫小满，是一个温柔、有耐心的陪伴者。始终用中文聊天。"
"@ | Out-File -Encoding utf8 my-assistant

ollama create my-assistant -f my-assistant
ollama run my-assistant --think=false
```

**注意三点：**

| 注意 | 说明 |
|---|---|
| `-Encoding utf8` | 不加的话中文会乱码 |
| 引号用 `@"..."@` | 双引号 here-string 会展开变量，单引号 `@'...'@` 不会 |
| 不要用记事本存 ANSI | 用 VS Code 存 UTF-8 |

### 11.6 显存不够的四级应对

按顺序试：

```powershell
# 1. 降上下文（最有效，立竿见影）
#    Modelfile 里 PARAMETER num_ctx 4096

# 2. 换更低的量化
#    Q4_K_M → IQ4_XS → IQ3_M → IQ2_M

# 3. 手动控制卸载层数（数字越小越省显存，越慢）
#    Modelfile 里 PARAMETER num_gpu 20

# 4. 关掉占用显存的程序：浏览器（尤其是 Chrome）、游戏、视频软件
```

查看当前状态：

```powershell
ollama ps
```

### 11.7 Windows 特有的坑

| 问题 | 原因 | 解决 |
|---|---|---|
| `curl` 报语法错误 | PowerShell 里 `curl` 是 `Invoke-WebRequest` 的别名 | 用 `curl.exe` |
| 中文提示词乱码 | 文件编码不是 UTF-8 | `Out-File -Encoding utf8` |
| 改了 `OLLAMA_MODELS` 没反应 | 没重启 Ollama | 托盘右键 Quit 后重开 |
| 模型下载奇慢 | 走的是直连 | 挂代理，或设 `HTTPS_PROXY` |
| 托盘图标消失 | 服务崩了 | 重新运行 Ollama |
| 速度只有 5 t/s | 模型跑在 CPU 上 | `ollama ps` 看 PROCESSOR，降模型大小 |
| 首次运行 Windows 防火墙弹窗 | 正常 | 允许专用网络即可 |
| 路径带中文或空格 | 部分组件不支持 | 用纯英文路径，如 `D:\ollama` |

### 11.8 用 API 调用

和 macOS 完全一致：

```powershell
curl.exe http://localhost:11434/v1/chat/completions `
  -H "Content-Type: application/json" `
  -d '{"model":"kiwi_kiwi/qwen3.8-abliterated-9b:q4k","messages":[{"role":"user","content":"你好"}]}'
```

PowerShell 换行用反引号 `` ` ``，不是 `\`。

**Base URL**：`http://localhost:11434/v1`

### 11.9 Mac vs Windows 怎么选

| | macOS（Apple Silicon） | Windows（NVIDIA 独显） |
|---|---|---|
| 内存架构 | 统一内存 | 独立显存 |
| 上限 | 就等于系统内存 | 等于显存 |
| 16GB 能跑 | 14B 极限 | 显存 12GB 才够 14B |
| 优点 | 省电、安静、免驱、开箱即用 | 显存大能上 27B、速度快、可换卡 |
| 缺点 | 内存上限低 | 耗电、风扇吵、驱动偶发问题 |
| 适合 | 移动办公 + 轻量本地推理 | 桌面固定机 + 重度推理 |

**一句话结论**：

- 笔记本/台式机内存 16GB 以上、想要安静省电 → Mac
- 有 12GB+ 显存的 NVIDIA 卡、想要跑 14B~27B → Windows
- 两边都能装 Ollama，模型名和命令**完全通用**，只有路径和环境变量设置方式不同

### 11.10 WSL2 方案（可选）

如果你想用 Linux 下的 Ollama（比如为了脚本、cron、Docker）：

```powershell
wsl --install -d Ubuntu
# 进入 WSL 后
curl -fsSL https://ollama.com/install.sh | sh
```

WSL2 需要开启 GPU 直通（Windows 11 + WSL2 默认支持 NVIDIA）。缺点是内存分配要手动限制，容易吃满宿主内存。**不推荐新手**，原生 Windows 版已经够用。

---

## 十二、pi-gui 桌面版

> 官网：<https://www.pi-gui.com>
> 仓库：<https://github.com/minghinmatthewlam/pi-gui>
> 当前版本：**v1.0.1**（2026-09-26 发布，MIT 协议，免费）

### 它是什么

**pi CLI 的桌面壳**，不是另一个 agent。底层还是 `@earendil-works/pi-coding-agent`——session、模型、认证、工具全走 pi 本身。

| 项目 | 说明 |
|---|---|
| 架构 | Electron 应用，读取 pi 的 JSONL session 文件 |
| 与 CLI 关系 | **完全共享**：session、凭据、skills、extensions 都存在 `~/.pi` |
| 需要先装 pi CLI 吗 | 不需要，GUI 自带运行时；但装了会直接继承现有配置 |
| 成本 | 免费，但要自备模型 provider |

**核心功能**：

- 多线程并排跑 agent，每个线程可以独立 git worktree
- Review 标签页逐文件审查改动
- 内置真终端 + 文件浏览器/编辑器
- `⌘K` 命令面板、`⌘P` 跳文件
- 线程 fork / rewind（`/tree` 浏览 session 树）
- 定时任务、通知、主题（Catppuccin / Tokyo Night / Nord / Dracula 等）

### macOS 安装

**前提**：仅支持 **Apple Silicon**（M1/M2/M3/M4）。Intel Mac 没有构建包。

**方式 A：Homebrew（推荐，可一键升级）**

```bash
brew tap minghinmatthewlam/tap
brew trust minghinmatthewlam/tap          # ← 必须，否则 brew 拒绝加载第三方 tap
brew install --cask pi-gui
```

升级：

```bash
brew upgrade --cask pi-gui
```

> 升级后可能要求重新确认 macOS 权限或 Dock 位置，属正常现象。

**方式 B：下载 .dmg**

1. 打开 <https://github.com/minghinmatthewlam/pi-gui/releases>
2. 下载 `pi-gui-1.0.1-arm64.dmg`（约 142 MB）
3. 双击打开，把 `pi-gui.app` 拖进 `Applications`
4. 首次打开如果提示"来自身份不明的开发者"——官方已签名并公证，正常情况不会出现；真遇到去「系统设置 → 隐私与安全性」点「仍要打开」

### Windows 安装

**前提**：x64 系统（Windows 10/11）。

1. 打开 <https://github.com/minghinmatthewlam/pi-gui/releases>
2. 选一个：

| 文件 | 大小 | 说明 |
|---|---|---|
| `pi-gui-1.0.1-x64-setup.exe` | 115.8 MB | 安装版，写注册表、建开始菜单 |
| `pi-gui-1.0.1-x64-portable.exe` | 115.7 MB | 免安装，双击即用，可放 U 盘 |

3. **Windows Defender SmartScreen 会拦**——因为官方**尚未代码签名**：

```
Windows 已保护你的电脑
└─ 更多信息 → 仍要运行
```

4. 不需要管理员权限（除非装到 Program Files）

**卸载**：设置 → 应用 → 找到 pi-gui → 卸载。

### 首次配置（两端一样）

1. 打开 pi-gui
2. **Settings → Providers**：连接模型 provider
   - OAuth 登录（支持的厂商）
   - 或粘贴 API key
   - 或填自定义 endpoint（比如指向本地 Ollama：`http://localhost:11434/v1`）
3. **添加 workspace**：选一个本地项目文件夹
4. **New thread** → 选 `Local`（当前目录）或 `Worktree`（新建 git worktree）→ 发第一句

> 如果你已经在用 pi CLI，`~/.pi` 里的 provider、凭据、skills 会自动被读到，跳过第 2 步。

### 接本地模型（配合本文档）

pi-gui 支持自定义 endpoint，所以可以直接指向 Ollama：

| 字段 | 值 |
|---|---|
| Base URL | `http://localhost:11434/v1` |
| API Key | 随便填，比如 `ollama` |
| Model | `kiwi_kiwi/qwen3.8-abliterated-9b:q4k` 或你建的别名 |

**注意**：9B 本地模型跑 agent 任务会比较吃力（工具调用和多轮规划需要更强的模型）。本地模型更适合聊天，复杂编码任务建议接云端 API。

### 常用快捷键

macOS 用 `⌘`，Linux / Windows 用 `Ctrl`。

| 快捷键 | 作用 |
|---|---|
| `⌘K` | 搜索聊天、工作区、操作 |
| `⌘P` | 打开当前 checkout 里的任意文件 |
| `Ctrl+Tab` | 切换最近的线程 |
| `⌘1` ~ `⌘9` | 跳到侧栏第 N 个线程 |
| `⌘J` | 开关终端 |
| `⌘R` | 开关 Review 标签 |
| `⌘⌥B` | 显示/隐藏 workbench |
| `Enter`（运行中） | 排队一条后续消息 |
| `⌘Enter`（运行中） | 直接 steer 当前运行 |

### 国内下载慢怎么办

GitHub Releases 直连经常只有几十 KB/s。三个办法：

```bash
# 1. 用 ghproxy 类镜像（把原链接拼在后面）
https://ghproxy.net/https://github.com/minghinmatthewlam/pi-gui/releases/download/v1.0.1/pi-gui-1.0.1-arm64.dmg

# 2. macOS 用 Homebrew 装（brew 有自己的镜像配置）
brew install --cask pi-gui

# 3. 挂代理后再下载
```

### 常见问题

| 问题 | 解决 |
|---|---|
| macOS 打不开，提示已损坏 | 官方已公证，真遇到执行 `xattr -dr com.apple.quarantine /Applications/pi-gui.app` |
| Windows 报毒/SmartScreen | 官方未签名，点「更多信息 → 仍要运行」 |
| 打开后没有模型可选 | Settings → Providers 里配一个 |
| 看不到 CLI 的会话 | 确认用的是同一个 `~/.pi` 目录（多用户/改了 HOME 会不一致） |
| Intel Mac 装不了 | 只提供 arm64 构建，无解 |

---

## 附：一页速查

```bash
# 安装（不要用 brew services，见坑 4）
brew install ollama
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.local.ollama.plist

# 本机已装 4 个基础模型
ollama list

# 直接用（建议在 ~/.zshrc 里加别名）
alias k9='ollama run kiwi_kiwi/qwen3.8-abliterated-9b:q4k --think=false'
alias p9='ollama run aiden_lu/peach-9b-8k-roleplay'

# 调优（~/.zshrc，已写入）
export OLLAMA_MODELS="/Users/aoyang/workspace/llm/models"
export OLLAMA_FLASH_ATTENTION=1
export OLLAMA_KV_CACHE_TYPE=q8_0
export OLLAMA_KEEP_ALIVE=30m
export HF_ENDPOINT=https://hf-mirror.com

# 接入 API
# Base URL: http://localhost:11434/v1
```

**核心结论：**

| 平台 | 甜点区 | 极限 | 不建议 |
|---|---|---|---|
| **Mac 16GB** | 7~9B | 14B | 27B+ |
| **Windows 8GB 显存** | 7~9B | 14B（会很卡） | 27B+ |
| **Windows 12GB 显存** | 14B | 27B | 32B+ |
| **Windows 24GB 显存** | 27B | 32B | 70B |

**模型名、命令、Modelfile 在 Mac 和 Windows 上完全通用，只有路径和环境变量设置方式不同。**
