# macOS + Windows 本地跑大模型完整指南

> macOS 测试机：MacBook Air M4 / 16GB（实测环境）
> Windows 章节：通用流程 + 显存对应表
> 更新日期：2026-12-02（新增「十三、本地脚本管道」；模型清单同步为当前 8 个）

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
13. [本地脚本管道](#十三本地脚本管道ollama-chatmd2mp3phonon)
14. [附录：模型介绍与选型](#附录模型介绍与选型)
15. [附录 B：语音相关](#附录-b语音相关)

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

当前本机共 7 个（2026-12-02 `ollama list` 实测，实测速度见「八点五」与附录 A.2；phonon TTS 未被脚本使用，已移除，简介见 13.3）：

| 角色 | 模型 | 大小 | 备注 |
|---|---|---|---|
| **主模型** | `kiwi_kiwi/qwen3.8-abliterated-9b:q5k` | 6.6 GB | ⭐ 首选，14~15 t/s，中文强 |
| 主模型（旧） | `kiwi_kiwi/qwen3.8-abliterated-9b:q4k` | 5.8 GB | 16~17 t/s，已被 q5k 取代 |
| **RP 模型** | `aiden_lu/peach-9b-8k-roleplay:latest` | 5.3 GB | 角色扮演，15~16 t/s |
| RP+去审查 | `ninjasatwork/gemma4_RP_Companion_abliterated:latest` | 7.4 GB | 双标签，仅 8k 上下文，未实测 |
| RP+去审查 | `Thor_Ragnar/Qwopus3.5-9B-v3-abliterated-GGUF:latest` | 7.4 GB | Qwopus 味，未实测 |
| 文风对照 | `huihui_ai/qwen3.5-abliterated:9b-Claude-4.6-Opus-q4_K` | 6.6 GB | Claude 文风微调，未实测 |
| 文风对照 | `huihui_ai/qwen3.5-abliterated:9b-Qwopus-q4_K` | 6.6 GB | Qwopus 微调（未 abliterate），未实测 |

> ⚠️ 当前列表里**没有 `k9q5` 覆盖版**（num_ctx 16384 + 调优参数）。裸跑 q5k 默认 num_ctx=65536 会 swap，用前先按「八点五点五」重建（0.5 秒）。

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

### 已安装的模型

| 代号 | 模型 | 大小 | 速度 | 中文 | 备注 |
|---|---|---|---|---|---|
| **主模型** | `kiwi_kiwi/qwen3.8-abliterated-9b:q5k` | 6.6 GB | 14~15 t/s | ✅✅ 强 | **2026-11-25 升级，推荐** |
| 主模型（旧） | `kiwi_kiwi/qwen3.8-abliterated-9b:q4k` | 5.8 GB | 16~17 t/s | ✅ 强 | Q4_K_M，已被 q5k 取代 |
| **RP 模型** | `aiden_lu/peach-9b-8k-roleplay` | 5.3 GB | 15~16 t/s | ✅ 好 | 角色扮演 |

**全部都是 9B 级，16GB 机器的甜点区。** q5k 比 q4k 慢 1~2 t/s，换来的是中文连贯度和抗跑偏能力的可见提升，非常值。

> 2026-12-02 更新：新增 4 个对照模型（gemma4 RP、Thor_Ragnar Qwopus、huihui 的 Claude 文风/Qwopus 版），完整清单见「六、模型清单」；新增模型速度未实测。phonon TTS 未被脚本使用，已移除（见 13.3）。

> **14B 档实测结论：在这台机器上不划算。**
> - `qwen3-14b-huihui`(9.0GB)：9.0GB + KV 顶满 10.7GB 金属显存，**必然 swap**，速度掉到个位数 t/s，体感就是「卡」
> - `richardyoung/qwen3-14b-abliterated:iq4_xs`：质量不合格，已删除。**IQ4_XS 对中文掉智明显**，问题在量化不在参数量
> - 详细分析见[八点五点五](#八点五点五升级q4k--q5k2026-11-25-新增建议先做这一步)

### 建议加两个 shell 别名

模型全名太长，加到 `~/.zshrc`：

```bash
# 推荐：q5k + 已调优参数（见八点五点五）
alias k9='ollama run k9q5 --think=false'

# 原始 q5k（参数未调）
alias k9raw='ollama run kiwi_kiwi/qwen3.8-abliterated-9b:q5k --think=false'
alias p9='ollama run aiden_lu/peach-9b-8k-roleplay'
```

之后直接 `k9` / `p9` 就能聊。

### 坑 1：默认上下文 65536，会吃爆内存

`kiwi_kiwi/qwen3.8-abliterated-9b` 的两个 tag（**q4k 和 q5k 都一样**）都自带 `num_ctx = 65536`（上下文窗口 256K）。16GB 机器直接跑会疯狂 swap。

**正确做法：用 Modelfile 建一个覆盖版**，而不是每次命令行加参数（详见[八点五点五](#八点五点五升级q4k--q5k2026-11-25-新增建议先做这一步)）：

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
ollama run kiwi_kiwi/qwen3.8-abliterated-9b:q5k --think=false
ollama run aiden_lu/peach-9b-8k-roleplay
```

---

## 八点五点五、升级：q4k → q5k（2026-11-25 新增，建议先做这一步）

> **结论：不用换模型，把同一个模型从 Q4_K_M 换成 Q5_K_M，是这台机器上性价比最高的一次升级。**

### 为什么值得升

`kiwi_kiwi/qwen3.8-abliterated-9b` 在 Ollama 上**一共只有 2 个 tag**：

| tag | 大小 | 量化 | 说明 |
|---|---|---|---|
| `:q4k` | 5.8 GB | Q4_K_M | 原来的主模型 |
| **`:q5k`** | **6.6 GB** | **Q5_K_M** | **同一份权重，只多 0.8 GB** |

内存账（M4 16GB，Ollama 可用金属显存 **10.7 GB**）：

| 项目 | 占用 |
|---|---|
| 模型 Q5_K_M | 6.6 GB |
| KV cache f16 @ 16384 | ~1.2 GB |
| **合计** | **~7.8 GB** |
| **余量** | **~2.9 GB** ✅ |

Q4 → Q5 对 9B 模型是可感知的提升：中文长句更连贯、生僻词更准，**尤其是在 temperature 0.85 这种偏高采样下不容易「跑偏」**——Q4 的量化噪声会被大温度放大成复读、突然飙英文、逻辑跳脱。

### 第 1 步：拉取 q5k

```bash
ollama pull kiwi_kiwi/qwen3.8-abliterated-9b:q5k
```

> ⚠️ 这个仓库**没有 `latest` tag**（见坑 4），必须写全 `:q5k`，否则报 `file does not exist`。

### 第 2 步：写 Modelfile

q5k 的上下文窗口同样是 256K，**默认 `num_ctx` 大概率还是 65536**，16GB 机器直接跑会疯狂 swap。必须覆盖：

```bash
cat > /tmp/k9q5.Modelfile <<'EOF'
FROM kiwi_kiwi/qwen3.8-abliterated-9b:q5k

PARAMETER num_ctx 16384
PARAMETER temperature 0.85
PARAMETER top_p 0.95
PARAMETER top_k 40
PARAMETER min_p 0.03
PARAMETER repeat_penalty 1.05
PARAMETER presence_penalty 0.15
EOF
```

**参数为什么这么设：**

| 参数 | 原值 | 新值 | 原因 |
|---|---|---|---|
| `num_ctx` | 65536 | **16384** | 65536 必爆内存；16384 够聊两万字 |
| `temperature` | 1.0 | **0.85** | 9B 撑不住 1.0 的随机性，容易跑题/飙英文/复读 |
| `top_p` | 0.9 | **0.95** | 稍放宽，配合降温用 |
| `min_p` | 无 | **0.03** | 砍掉长尾垃圾 token，比单纯调 top_p 更精准 |
| `presence_penalty` | 无 | **0.15** | **抑制复读**，长对话必开 |
| `repeat_penalty` | 1.05 | 1.05 | 保持不变，已经合适 |

### 第 3 步：构建并运行

```bash
ollama create k9q5 -f /tmp/k9q5.Modelfile
ollama show k9q5 --parameters        # 确认参数生效，重点看 num_ctx 是不是 16384
ollama run k9q5 --think=false
```

`ollama create` 只花 **0.5 秒**，配置层几百字节；真正占磁盘的只有新拉的 6.6GB 权重。

### 第 4 步：KV cache 换回 f16

`~/.zshrc` 里的 `OLLAMA_KV_CACHE_TYPE=q8_0` 是**为了 65536 上下文省内存的历史妥协**。现在 `num_ctx` 压到 16384，KV 需求小了一个数量级，用 f16 更划算：

```bash
# ~/.zshrc：改成 f16，或者直接删掉这行（默认就是 f16）
export OLLAMA_KV_CACHE_TYPE=f16
```

q8_0 的 KV 在长对话里会累积误差，典型表现就是**「聊到后面变笨、开始重复」**。改完记得重启 ollama 服务。

### 第 5 步：对比验证（别靠感觉）

固定 temperature、固定提示词，各跑一段 500 字的开场，记录三项：

| 观察项 | 说明 |
|---|---|
| **中英混杂** | 有没有突然整句飙英文 |
| **复读率** | 有没有把前一句换个说法再说一遍 |
| **语义断裂** | 500 字里出现几次明显的逻辑跳脱 |

**只有测同一段内容，q5k 的提升才看得出来。** 随手聊两句是分辨不出来的。

### 人设模型也要跟着升

`xian-world` / `tianxianglou-9b` / `linxie-9b` / `companion-cn` 这批人设模型都是 `FROM ...:q4k` 建的。把 `FROM` 改成 `:q5k` 重建即可，**人设提示词一行都不用改**：

```bash
# 1. 批量替换所有配方的 FROM 行
sed -i '' 's|qwen3.8-abliterated-9b:q4k|qwen3.8-abliterated-9b:q5k|' \
  ~/workspace/llm/modelfiles/*

# 2. 逐个重建（名字不变，直接覆盖）
for f in ~/workspace/llm/modelfiles/*; do
  ollama create "$(basename "$f")" -f "$f"
done
```

> ⚠️ **重建时顺手删掉 Modelfile 里的 `TEMPLATE {{ .Prompt }}` 行。**
>
> 这行会让 stop token（`<|im_start|>` / `<|im_end|>`）永远不出现，模型撞不到停止符，只能一路生成到上下文上限——表现就是**「生成不出内容」或「聊一半截断」**。删掉后 Ollama 会回落到 GGUF 自带的 `gguf_chat_template`，多轮对话的轮次边界才会正确。

### 14B 为什么没赢（实测结论）

| 模型 | 大小 | 结果 |
|---|---|---|
| `qwen3-14b-huihui` | 9.0 GB | 不如 9B q4k。9.0GB + KV 顶满 10.7GB，**必然 swap**，速度掉到个位数 t/s |
| `richardyoung/qwen3-14b-abliterated:iq4_xs` | — | 质量不合格，已删。**IQ4_XS 对中文掉智明显**，不是 14B 的问题 |

**结论：不是 14B 不行，是 16GB 装不下舒服的 14B。** 真要用 14B，得是 `Q4_K_M`（别用 IQ 系）+ `num_ctx 4096` + 接受 7~9 t/s，体验仍然不如 9B q5k。

想要真正跳一档，只有两条路：**内存加到 32GB 上 14B Q5**，或者**用云端 30B+**。在 9B 这个台阶上继续横跳，收益是「换个味道」而不是「变聪明」。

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

### 已备好的配方

`~/workspace/llm/modelfiles/9B/` 里有 6 份人设配方：`companion-cn` / `companion-cn-world` / `linxie` / `tianxianglou` / `xian-world` / `yanyan`。构建出的模型测试后已删（权重共享，重建 0.5 秒），配方文件都在，按需 `ollama create` 即可。新建模板如下：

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

## 十二点五、pi CLI 本体的安装与更新（2026-12-02 实测）

> pi-gui 是桌面壳；本节说的是 pi CLI 本体。两种安装方式，**推荐官方托管安装**。

### 两种安装方式

| 方式 | 命令 | 依赖锁定 |
|---|---|---|
| **官方安装器（推荐）** | `curl -fsSL https://pi.dev/install.sh \| sh` | 全部依赖（含传递依赖）钉死在官方验证过的版本+完整性校验，供应链更安全 |
| npm 全局 | `npm install -g --ignore-scripts @earendil-works/pi-coding-agent` | 只锁 pi 自身版本，依赖浮动 |

### 已装过 npm 版，跑安装器会怎样（实测）

安装器自动检测已有安装，给出三个选项：`y` 迁移到托管（默认）/ `u` 卸载 / `n` 不动；非交互环境按默认迁移。迁移过程：

1. 下载同一最新版本（当时为 1.7.0）的托管包 + 官方 package-lock.json（依赖全锁定）
2. 安装、验证、激活托管版（位置 `~/.pi/agent/bin/pi`）
3. **自动移除旧的 npm 全局安装**——不会双版本共存，也不会降版本
4. `~/.pi` 里的配置、扩展、会话记录完全不受影响

### 日常更新

```bash
pi --version        # 看当前版本
pi update           # 更新 pi 本体（托管版整包原子更新）
pi update --all     # pi + 全部扩展包
pi update --models  # 只刷新模型目录
```

> 实测记录：2026-12-02 从 npm 版 1.4.0 经 `pi update` 升到 1.7.0，再用官方安装器迁移到托管安装。1.5.0~1.7.0 含 undici 6 个安全公告、glob DoS、项目信任绕过等安全修复；`qwen4-max-preview` 在 1.7.0 退役，替换为 `qwen4-max`。

---

## 十三、本地脚本管道（ollama-chat、md2mp3、phonon）

> 三个脚本都在 `~/bin`（已在 PATH）。2026-12-02 新增，**脚本全文与新机器最小复刻步骤见 13.5**。
> **先澄清分工**：`md2mp3` 的中文 TTS 用的是 **Kokoro-82M-v1.1-zh**（独立 Python 环境），**不是 phonon**。phonon 是 Ollama 原生英文 TTS，本地脚本均未使用，已移除（简介见 13.3）。

### 13.0 管道总览

```
ollama-chat（本地 9B 聊天，自动落盘 md + json）
    ↓  chat-YYYYmmdd-HHMMSS.md（### 我 / ### 丫丫）
md2mp3 --duet（Kokoro 中文 TTS，双人音色）
    ↓  ~/pi-media/audio/<名字>-<音色>.mp3
英文内容（可选）→ phonon（未默认安装，需要时 ollama pull，见 13.3）
```

### 13.1 ollama-chat：边聊边落盘

**位置**：`~/bin/ollama-chat`，纯 Python3 标准库，零第三方依赖。

| 能力 | 说明 |
|---|---|
| 自动拉起服务 | 11434 没监听就后台启动 `ollama serve`（最多等 20 秒） |
| 流式输出 | 走 `/api/chat`，边生成边显示 |
| 思考默认关 | `--think` 打开；关闭时流式剥离内联 think 块（模板不支持分离的模型会吐到正文里） |
| 自动 /no_think | qwen3 系且无原生思考分离时，自动在用户消息末尾追加 `/no_think`（`--no-hint` 关闭） |
| 双格式落盘 | **md 只留对话**（### 我 / ### 丫丫）；**json 记完整会话**（--think 时含思考文本），每轮写盘 |
| 能力探测 | `/api/show` 查 capabilities/template，判断是否原生支持思考分离 |

**用法**：

```bash
ollama-chat                                  # 默认模型 kiwi_kiwi/qwen3.8-abliterated-9b:q5k
ollama-chat aiden_lu/peach-9b-8k-roleplay rp # 指定模型 + 输出前缀（默认 chat）
ollama-chat k9q5 chat --think                # 打开思考（思考进 json，不进 md）
ollama-chat k9q5 --no-hint                   # 不自动追加 /no_think
# 会话内：/bye、/exit、exit、quit 或 Ctrl-D 退出
```

输出：当前目录下 `<前缀>-<时间戳>.md` 和 `.json`。

**⚠️ 两个注意**：

1. 默认模型是**裸 q5k**（num_ctx=65536，16GB 会 swap）。建议先按「八点五点五」重建 k9q5 覆盖版，再 `ollama-chat k9q5`。**2026-12-02 当前 `ollama list` 里没有 k9q5**，需重建（0.5 秒）。
2. md 的 `### 我 / ### 丫丫` 格式是给 `md2mp3 --duet` 准备的，别改标题。

### 13.2 md2mp3：md/txt → 中文朗读 mp3

**位置**：`~/bin/md2mp3`，shebang 指向 `~/tts-venv/bin/python`。
**TTS 引擎**：`hexgrad/Kokoro-82M-v1.1-zh`（82M，中文专精，首次运行经 hf-mirror 自动下载），**不走 Ollama/phonon**。
**依赖**：kokoro / misaki / jieba / soundfile / numpy（tts-venv 已装）+ `ffmpeg`（编码）。

**核心特性**：

- 流式合成直写 mp3（ffmpeg 管道），内存恒定，超大文件不崩
- 断点续转：已存在的输出自动跳过（`--force` 强制重转）；Ctrl-C 中断自动清理 .part，重跑即续
- 噪声过滤：代码块 / 状态面板 / 管道表格 / HTML / JSON **默认提取文字照读**，可用开关静音
- 细粒度切分：中文句界优先、逗号兜底，加权限长（中文×2）上限 320，短句合并避免碎读
- 每 30 秒报进度：字数 / 已出音频分钟 / 实时倍率 / 预计剩余

**音色**（`--voice`，均为女声）：

| 音色 | 特点 |
|---|---|
| zf_072 | 甜润均衡（默认）⭐ |
| zf_038 | 音高最高，少女感最强 |
| zf_017 | 甜美明亮 |
| zf_022 | 温柔年轻 |
| zf_001 | 标准女声，沉稳（--duet 时「我」的默认音色） |
| zf_090 | 轻柔偏低 |

**用法**：

```bash
md2mp3 chat-20261202.md --duet            # 双人对话：我=zf_001，丫丫=主音色
md2mp3 chat.md --voice zf_038 --rate 1.1  # 指定音色 + 语速（0.5~2.0）
md2mp3 ~/docs/ --rotate                   # 批量目录，按文件轮播 6 音色，已完成自动跳过
md2mp3 big.txt --skip-head 50             # 跳过开头 50 行（如角色卡设定）
md2mp3 rp.txt --skip-code --skip-tables   # 状态面板/表格不读
md2mp3 chat.md --dry-run                  # 只看整理文本与噪声统计，不合成
md2mp3 chat.md --out ~/pi-media/audio --force
```

**输出**：`~/pi-media/audio/<文件名>-<音色>.mp3`（128 kbps / 24 kHz 单声道）。
**速度参考**：约 **5.5× 实时**（1 小时音频约 11 分钟合成）；音频时长估算 ≈ 字数 ÷ 4 字/秒。

**批量辅助 md2mp3-batch**（按体积升序序号选文件，1 最小，避免长文件名）：

```bash
md2mp3-batch ~/docs list        # 只列序号/大小/字数/音频小时/合成小时估算
md2mp3-batch ~/docs 1-3 --rotate
md2mp3-batch ~/docs 4,5,8 --rotate
```

### 13.3 phonon：Ollama 原生英文 TTS（已移除，仅留简介）

> 三个本地脚本**均未使用 phonon**（md2mp3 走 Kokoro）。2026-12-02 已 `ollama rm phonon` 移除，省 112 MB。

- 是什么：Ollama 0.40.9+ 的原生语音模型（张量打包 flow-matching），Ollama 里唯一能真出声的 TTS
- **只支持英语/欧语，没有中文**：中文输入不报错，但被英文发音规则硬读（语种/音色详情见附录 B.1）
- 分工：中文配音一律走 md2mp3；将来要英文配音再拉回来：

```bash
ollama pull phonon    # 112 MB，默认 31m-en
curl -X POST http://127.0.0.1:11434/v1/audio/speech \
  -H 'Content-Type: application/json' \
  -d '{"model":"phonon","input":"Hello.","voice":"Zoey"}' -o out.wav
```

### 13.4 端到端示例：本地 RP 广播剧

```bash
# 1) 重建调优主模型（一次性，配方见八点五点五）
ollama create k9q5 -f /tmp/k9q5.Modelfile

# 2) 聊天落盘
ollama-chat k9q5 rp
#    …聊… /bye
#    → rp-20261202-153000.md / .json

# 3) 双人对话 mp3
md2mp3 rp-20261202-153000.md --duet
#    → ~/pi-media/audio/rp-20261202-153000-zf_072.mp3

open ~/pi-media/audio
```

**注意**：

- LLM 与 TTS 串行跑，不会同时占满显存；TTS 期间可设 `OLLAMA_KEEP_ALIVE=1m` 让 Ollama 及时卸载腾内存（附录 B.6）
- 内容合规见「十、合规提示」：abliterated 模型输出责任在使用者；克隆真人声音有侵权风险
- 当前 `~/.zshrc` 仍是 `OLLAMA_KV_CACHE_TYPE=q8_0`（历史妥协）；num_ctx 降到 16384 后建议按八点五点五第 4 步改回 f16，长对话不易「聊到后面变笨」

### 13.5 脚本全文与新机器最小复刻

> 三个脚本共 **636 行**（ollama-chat 233 / md2mp3 344 / md2mp3-batch 59），全文如下。其他机器的 pi 读到本节即可按四步复刻：**存文件 → 装依赖 → 改 shebang → 验证**。除 shebang 外脚本不含机器特定路径（md2mp3-batch 经 `~/bin` 加载 md2mp3，输出默认 `~/pi-media/audio`，均为 expanduser）。

#### 依赖清单（本机实测，2026-12-02）

| 组件 | 版本 | 用途 | 谁需要 |
|---|---|---|---|
| Python | 3.11.9（建议 3.10+） | md2mp3 运行时 | md2mp3 |
| Ollama | 近期版本 | 本地 LLM | ollama-chat |
| ffmpeg | brew/apt | mp3 编码 | md2mp3 |
| espeak-ng | brew/apt | misaki 英文兜底发音 | md2mp3 |
| kokoro | 0.9.4 | TTS 引擎（自动带 torch） | md2mp3 |
| misaki[zh,en] | 0.9.4 | G2P：zh 带 jieba/cn2an/pypinyin，en 带 phonemizer-fork/espeakng-loader | md2mp3 |
| soundfile / numpy | 0.14.0 / 2.4.6 | 音频读写 | md2mp3 |

**ollama-chat 零第三方依赖**（纯标准库），只装 Ollama 就能单独用。

#### 第 1 步：存脚本

把下面三段代码块分别存为 `~/bin/ollama-chat`、`~/bin/md2mp3`、`~/bin/md2mp3-batch`：

```bash
mkdir -p ~/bin
chmod +x ~/bin/ollama-chat ~/bin/md2mp3 ~/bin/md2mp3-batch
# 确认 ~/bin 在 PATH（没有则加：export PATH="$HOME/bin:$PATH"）
```

#### 第 2 步：装依赖

```bash
# macOS
brew install ollama ffmpeg espeak-ng
python3 -m venv ~/tts-venv
~/tts-venv/bin/pip install -U pip
~/tts-venv/bin/pip install kokoro==0.9.4 "misaki[zh,en]==0.9.4" soundfile numpy

# Linux：brew 换成 sudo apt install ffmpeg espeak-ng（ollama 走官方 install.sh）
# Windows：建议在 WSL2 里复刻；原生需自行解决 ffmpeg/espeak-ng
```

#### 第 3 步：改 shebang（唯一机器相关处）

md2mp3 / md2mp3-batch 首行硬编码了本机 venv 路径 `#!/Users/aoyang/tts-venv/bin/python`，新机器改成自己的：

```bash
# macOS
sed -i '' "1s|.*|#!$HOME/tts-venv/bin/python|" ~/bin/md2mp3 ~/bin/md2mp3-batch
# Linux
sed -i "1s|.*|#!$HOME/tts-venv/bin/python|" ~/bin/md2mp3 ~/bin/md2mp3-batch
```

ollama-chat 用 `#!/usr/bin/env python3`，无需改。

#### 第 4 步：模型与验证

```bash
# LLM：ollama-chat 默认模型是 kiwi_kiwi/qwen3.8-abliterated-9b:q5k
# 新机器可先拉取，或运行时传任意已有本地模型
ollama pull kiwi_kiwi/qwen3.8-abliterated-9b:q5k
ollama-chat kiwi_kiwi/qwen3.8-abliterated-9b:q5k test   # 聊两句 /bye，检查 test-*.md/.json

# TTS：首次运行自动经 hf-mirror 下载 Kokoro 权重+音色（共约 376 MB）
# HF_ENDPOINT 已在脚本内默认 hf-mirror，国内网络无需额外配置
echo "你好，这是一段中文语音测试。" > /tmp/t.md
md2mp3 /tmp/t.md --dry-run    # 先看文本清理
md2mp3 /tmp/t.md              # 再合成 → ~/pi-media/audio/t-zf_072.mp3
```

**成本参考**：ollama-chat ≈ 0（存文件即用）；md2mp3 ≈ pip 依赖（含 torch，数 GB）+ 376 MB 模型下载 + brew 两个包。只要聊天落盘的话，做完第 1 步即可。

#### 脚本 A 全文：ollama-chat（233 行，纯标准库）

````python
#!/usr/bin/env python3
"""ollama-chat —— 边聊边落盘，自动导出 Markdown + JSON

用法:
  ollama-chat                                   # 默认模型
  ollama-chat <模型>
  ollama-chat <模型> <输出前缀>                 # 默认前缀 chat
  ollama-chat <模型> --think                    # 打开思考（默认关闭）
  ollama-chat <模型> --no-hint                  # 不自动追加 /no_think

Markdown 只写对话本身（用户 / 模型），元信息与思考内容都不进 md。
JSON 记录完整会话（含 think 打开时的思考文本）。
"""
import argparse, json, os, shutil, subprocess, sys, time, datetime, urllib.request, urllib.error

HOST = os.environ.get("OLLAMA_HOST", "127.0.0.1:11434").replace("http://", "").replace("https://", "")
BASE = f"http://{HOST}"
LT, GT = "\x3c", "\x3e"           # 避免源码里出现裸标签
OPEN, CLOSE = LT + "think" + GT, LT + "/think" + GT


def ensure_ollama():
    """检查 11434 是否在监听；没起来就尝试拉起 ollama serve"""
    def alive():
        try:
            urllib.request.urlopen(f"{BASE}/api/version", timeout=2).read()
            return True
        except Exception:
            return False

    if alive():
        return True

    exe = shutil.which("ollama")
    if not exe:
        print(f"[错误] 连不上 {BASE}，且 PATH 里找不到 ollama 命令")
        return False

    print(f"[提示] {BASE} 没在监听，正在后台拉起 ollama serve …")
    try:
        subprocess.Popen(
            [exe, "serve"],
            stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
            start_new_session=True,
        )
    except Exception as e:
        print(f"[错误] 启动失败：{e}")
        return False

    for _ in range(40):          # 最多等 20 秒
        time.sleep(0.5)
        if alive():
            print("[提示] Ollama 已就绪\n")
            return True

    print("[错误] 启动超时，请手动执行：ollama serve")
    return False


def model_info(name):
    body = json.dumps({"model": name}).encode()
    req = urllib.request.Request(f"{BASE}/api/show", data=body,
                                 headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req, timeout=10) as r:
        return json.load(r)


class ThinkStripper:
    """流式剥掉正文里内联的 think 标签块（模板不支持思考分离的模型会吐到 content 里）"""

    def __init__(self):
        self.buf = ""
        self.in_think = False

    def _tail_len(self, token):
        """buf 末尾有多长是 token 的前缀"""
        for n in range(min(len(token) - 1, len(self.buf)), 0, -1):
            if self.buf.endswith(token[:n]):
                return n
        return 0

    def feed(self, text):
        self.buf += text
        out = []
        while True:
            if self.in_think:
                i = self.buf.find(CLOSE)
                if i < 0:
                    self.buf = self.buf[-self._tail_len(CLOSE):] if self._tail_len(CLOSE) else ""
                    return "".join(out)
                self.buf = self.buf[i + len(CLOSE):]
                self.in_think = False
                continue
            i = self.buf.find(OPEN)
            if i < 0:
                n = self._tail_len(OPEN)
                out.append(self.buf[:-n] if n else self.buf)
                self.buf = self.buf[-n:] if n else ""
                return "".join(out)
            out.append(self.buf[:i])
            self.buf = self.buf[i + len(OPEN):]
            self.in_think = True

    def flush(self):
        if self.in_think:          # 思考块没闭合，整段丢弃
            self.buf, self.in_think = "", False
            return ""
        rest, self.buf = self.buf, ""
        return rest


def main():
    ap = argparse.ArgumentParser(description="Ollama 聊天并落盘（md 只留对话，默认关闭 think）")
    ap.add_argument("model", nargs="?", default="kiwi_kiwi/qwen3.8-abliterated-9b:q5k")
    ap.add_argument("prefix", nargs="?", default="chat")
    ap.add_argument("--think", dest="think", action="store_true", help="打开思考（默认关闭）")
    ap.add_argument("--no-think", dest="think", action="store_false")
    ap.add_argument("--no-hint", dest="hint", action="store_false",
                    help="不自动给 qwen3 系追加 /no_think")
    ap.set_defaults(think=False, hint=True)
    args = ap.parse_args()

    model, prefix, think = args.model, args.prefix, args.think
    stamp = datetime.datetime.now().strftime("%Y%m%d-%H%M%S")
    md_path, json_path = f"{prefix}-{stamp}.md", f"{prefix}-{stamp}.json"

    if not ensure_ollama():
        return 1

    # 判断模型能不能原生分离思考（模板里有 .Thinking / capabilities 含 thinking）
    try:
        info = model_info(model)
    except urllib.error.HTTPError as e:
        print(f"[错误] 取不到模型 {model}（HTTP {e.code}），先 ollama pull {model}？")
        return 1
    except Exception as e:
        print(f"[错误] 取不到模型 {model}：{e}")
        return 1

    caps = info.get("capabilities") or []
    template = info.get("template") or ""
    native_think = ("thinking" in caps) or (".Thinking" in template)
    family = ((info.get("details") or {}).get("family") or "").lower()
    # 模板不支持思考分离 + qwen3 系 → 追加 /no_think，省掉几百个思考 token
    hint = args.hint and not think and not native_think and family.startswith("qwen3")

    messages = []
    md = open(md_path, "w", encoding="utf-8")

    def save_json():
        with open(json_path, "w", encoding="utf-8") as f:
            json.dump(messages, f, ensure_ascii=False, indent=2)

    def chat(user_text):
        sent = f"{user_text} /no_think" if hint else user_text
        messages.append({"role": "user", "content": sent})
        md.write(f"### 我 \n\n{user_text}\n\n### 丫丫\n\n")
        md.flush()

        body = json.dumps({"model": model, "messages": messages,
                           "stream": True, "think": think}).encode()
        req = urllib.request.Request(f"{BASE}/api/chat", data=body,
                                     headers={"Content-Type": "application/json"})
        parts, thinking = [], []
        stripper = None if think else ThinkStripper()

        with urllib.request.urlopen(req) as r:
            for line in r:
                if not line.strip():
                    continue
                obj = json.loads(line)
                msg = obj.get("message", {})
                if msg.get("thinking"):
                    thinking.append(msg["thinking"])
                    if think:
                        sys.stdout.write(msg["thinking"]); sys.stdout.flush()
                piece = msg.get("content", "")
                if piece:
                    out = piece if think else stripper.feed(piece)
                    if out:
                        parts.append(out)
                        sys.stdout.write(out); sys.stdout.flush()
                if obj.get("done"):
                    break

        if stripper:
            tail = stripper.flush()
            if tail:
                parts.append(tail)
                sys.stdout.write(tail)
        sys.stdout.write("\n\n"); sys.stdout.flush()

        answer = "".join(parts).strip()
        # md 永远只留对话：即便 --think 打开，内联思考块也不写进去
        clean = ThinkStripper()
        md.write((clean.feed(answer) + clean.flush()).strip() + "\n\n")
        md.flush()

        entry = {"role": "assistant", "content": answer}
        if think and thinking:
            entry["thinking"] = "".join(thinking)
        messages.append(entry)
        save_json()

    print(f"模型: {model}")
    print(f"记录: {md_path} / {json_path}")
    print(f"思考: {'开' if think else '关'}    "
          f"思考分离: {'原生支持' if native_think else '无（内联，已过滤）'}"
          f"{'   /no_think 提示已开' if hint else ''}")
    print("输入 /bye 或 Ctrl-D 退出\n")
    try:
        while True:
            try:
                text = input("你 > ").strip()
            except (EOFError, KeyboardInterrupt):
                break
            if text in ("/bye", "/exit", "exit", "quit"):
                break
            if not text:
                continue
            try:
                chat(text)
            except Exception as e:
                print(f"[错误] {e}\n")
    finally:
        save_json()
        md.close()
        print(f"\n已保存:\n  {md_path}\n  {json_path}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
````

#### 脚本 B 全文：md2mp3（344 行，Kokoro 中文 TTS）

````python
#!/Users/aoyang/tts-venv/bin/python
"""md2mp3 v2 — md/txt → 中文朗读 mp3（Kokoro 本地离线，无内容审查）

v2 特性：
- 流式合成直写 mp3（ffmpeg 管道），内存恒定，超大文件不崩
- 逐块进度 + 实时速率 + 预计剩余时间
- 断点续转：已完成的文件自动跳过（--force 强制重转）
- 噪声过滤：代码块/状态面板表格/HTML块/JSON块 跳过或清理
- 细粒度切分：中文句界优先，逗号兜底，中英混合加权限长
"""
import argparse, os, re, sys, time, glob, io, contextlib, logging, warnings, subprocess
os.environ.setdefault("HF_ENDPOINT", "https://hf-mirror.com")
import numpy as np

warnings.filterwarnings("ignore", category=UserWarning, module=r"torch\..*")
warnings.filterwarnings("ignore", category=FutureWarning, module=r"torch\..*")
logging.getLogger("jieba").setLevel(logging.ERROR)

VOICES = {
    "zf_072": "甜润均衡（默认）⭐",
    "zf_038": "音高最高，少女感最强",
    "zf_017": "甜美明亮",
    "zf_022": "温柔年轻",
    "zf_001": "标准女声，沉稳",
    "zf_090": "轻柔偏低",
}
DEFAULT = "zf_072"
SR = 24000
REPO = "hexgrad/Kokoro-82M-v1.1-zh"
BOX_CHARS = "│║├└┌┐┬┴┼─━╔╗╚╝═╭╮╰╯┏┓┗┛"


def panel_to_text(s):
    """面板/表格行 → 单元格文字连读；纯边框行返回空"""
    cells = re.split(r"[\u2500-\u257F|]+", s)
    cells = [c.strip() for c in cells
             if c.strip() and not re.fullmatch(r"[-—─━\s]+", c.strip())]
    return "，".join(cells)


def wlen(s):
    """加权长度：中文×2，其他×1（近似音素负载）"""
    return sum(2 if "\u4e00" <= c <= "\u9fff" else 1 for c in s)


def clean_text(t, merge_lines=True, skip_code=False, skip_tables=False,
               skip_html_blocks=False, stats=None):
    if stats is None:
        stats = {}
    def bump(k, n=1):
        stats[k] = stats.get(k, 0) + n

    def fence_repl(m):
        if skip_code:
            bump("代码块跳过")
            return ""
        inner = re.sub(r"^(```|~~~)[^\n]*\n?", "", m.group(0))
        inner = re.sub(r"(```|~~~)$", "", inner)
        out = []
        for ln in inner.splitlines():
            s = ln.strip()
            if not s or re.fullmatch(r"[{}\[\](),;:\s]*", s):
                continue
            s = re.sub(r'^"([^"]+)"\s*:\s*', r"\1，", s)   # JSON 键值
            s = re.sub(r"[{}\[\]\"']", "", s)
            if any("\u2500" <= c <= "\u257f" for c in s):
                s = panel_to_text(s)
            s = re.sub(r"(?<=[\u4e00-\u9fff])\s*:\s*", "，", s)
            s = s.rstrip(",;，、 ")
            if s:
                out.append(s)
        bump("代码块转读")
        return "。".join(out) + "。" if out else ""
    t = re.sub(r"```.*?```|~~~.*?~~~", fence_repl, t, flags=re.S)
    if skip_html_blocks:
        n_blk = len(re.findall(r"<(details|div|table)[^>]*>.*?</\1>", t, flags=re.S))
        t = re.sub(r"<(details|div|table)[^>]*>.*?</\1>", "", t, flags=re.S)
        bump("HTML块跳过", n_blk)
    t = re.sub(r"!\[[^\]]*\]\([^)]*\)", "", t)
    t = re.sub(r"\[([^\]]+)\]\([^)]*\)", r"\1", t)
    t = re.sub(r"<br\s*/?>", "，", t)
    t = re.sub(r"</(summary|div|p|li|tr|h[1-6]|blockquote)>", "。", t)
    n_tag = len(re.findall(r"<[^>]+>", t))
    t = re.sub(r"<[^>]+>", "", t)
    bump("HTML标签清理", n_tag)
    t = re.sub(r"https?://\S+", "", t)
    t = re.sub(r"`([^`]*)`", r"\1", t)

    lines, n_panel, n_table = [], 0, 0
    for ln in t.splitlines():
        s = ln.strip()
        if not s:
            lines.append("")
            continue
        if any("\u2500" <= c <= "\u257f" for c in s):  # 状态面板→提取文字照读
            txt = panel_to_text(s)
            if txt:
                lines.append(txt + "。")
                n_panel += 1
            continue
        if s.startswith("|") and s.endswith("|"):       # 管道表格→默认连读
            n_table += 1
            if not skip_tables:
                cells = [c.strip() for c in s.strip("|").split("|")]
                if all(re.fullmatch(r":?-{3,}:?", c) for c in cells):
                    continue
                txt = "，".join(c for c in cells if c)
                if txt:
                    lines.append(txt + "。")
            continue
        if s.startswith(("{", "}")) or re.match(r'^"[^"]+"\s*:', s):  # JSON 行
            s2 = re.sub(r'^"([^"]+)"\s*:\s*', r"\1，", s)
            s2 = re.sub(r"[{}\[\]\"]", "", s2).rstrip(",，;； ")
            if s2.strip():
                lines.append(s2.strip() + "。")
                bump("JSON转读")
            continue
        if re.fullmatch(r"[{}\[\]（）()【】\s]*", s):     # 纯括号行
            continue
        lines.append(ln)
    bump("面板转读", n_panel)
    bump("表格转读" if not skip_tables else "表格跳过", n_table)
    t = "\n".join(lines)

    t = re.sub(r"(?m)^\s{0,3}#{1,6}\s*", "", t)
    t = re.sub(r"(?m)^\s*>\s?", "", t)
    t = re.sub(r"(?m)^\s*[-*+]\s+(.+)$", r"\1。", t)
    t = re.sub(r"(?m)^\s*\d+[.)]\s+(.+)$", r"\1。", t)
    t = re.sub(r"(?m)^\s*([-*_]\s*){3,}$", "", t)
    t = re.sub(r"\*\*([^*]+)\*\*", r"\1", t)
    t = re.sub(r"\*([^*]+)\*", r"\1", t)
    t = re.sub(r"__([^_]+)__", r"\1", t)
    t = re.sub(r"_([^_]+)_", r"\1", t)
    t = t.replace("*", "").replace("_", "")
    t = re.sub(r"[\U0001F000-\U0001FAFF\u2600-\u27BF\u2B00-\u2BFF\uFE0F]", "", t)
    t = re.sub(r"[ \t]+", " ", t)
    t = re.sub(r"\s*\n\s*", "\n", t)
    if merge_lines:
        t = re.sub(r"(?<=[\u4e00-\u9fff，。！？：；、])\n(?=[\u4e00-\u9fff])", "", t)
    t = re.sub(r"\n+", "。", t)
    t = re.sub(r"。{2,}", "。", t)
    t = re.sub(r"，。", "。", t)
    t = re.sub(r"，{2,}", "，", t)
    t = re.sub(r"\s+([，。！？：；、])", r"\1", t)
    t = re.sub(r"^。|。$", "", t.strip())
    return t.strip()


def parse_turns(text):
    parts = re.split(r"(?m)^###\s*(我|丫丫)\s*$", text)
    if len(parts) == 1:
        return [(None, text)]
    return [(parts[i], parts[i + 1] if i + 1 < len(parts) else "")
            for i in range(1, len(parts), 2)]


def chunk_text(text, limit=320):
    """句界优先切分，加权限长；短句合并避免碎读"""
    pieces = []
    for p in re.split(r"(?<=[。！？；…\n])", text):
        if wlen(p) <= limit:
            pieces.append(p)
            continue
        buf = ""
        for s in re.split(r"(?<=[，、：])", p):
            while wlen(s) > limit:
                if buf:
                    pieces.append(buf); buf = ""
                cut = max(1, int(len(s) * limit / max(1, wlen(s))))
                pieces.append(s[:cut]); s = s[cut:]
            if buf and wlen(buf) + wlen(s) > limit:
                pieces.append(buf); buf = s
            else:
                buf += s
        if buf:
            pieces.append(buf)
    merged = []
    for c in pieces:
        c = c.strip()
        if not c:
            continue
        if merged and wlen(c) < 16 and wlen(merged[-1]) + wlen(c) <= limit:
            merged[-1] += c
        else:
            merged.append(c)
    return merged


def build_script(turns, merge_lines=True, **kw):
    out = []
    for spk, body in turns:
        c = clean_text(body, merge_lines, **kw)
        if not c:
            continue
        if not c.endswith(("。", "！", "？", "…")):
            c += "。"
        cue = {"我": "我说：", "丫丫": "丫丫说："}.get(spk, "")
        out.append((spk, cue + c))
    return out


def main():
    ap = argparse.ArgumentParser(
        description="md/txt → 中文朗读 mp3（Kokoro 本地离线，流式合成，断点续转）",
        formatter_class=argparse.RawDescriptionHelpFormatter,
        epilog="可选音色（--voice）：\n" +
               "\n".join(f"  {k}  {v}" for k, v in VOICES.items()) +
               "\n\n示例：\n"
               "  md2mp3 chat.md                     # 默认 zf_072\n"
               "  md2mp3 ~/文档/ --rotate            # 批量轮播 6 音色，已完成自动跳过\n"
               "  md2mp3 big.txt --skip-head 50      # 跳过开头 50 行（如角色卡设定）\n"
               "  md2mp3 rp.txt                      # 状态面板/表格/代码块内文字默认照读\n"
               "  md2mp3 rp.txt --skip-code --skip-tables  # 不想听状态时静音\n"
               "  md2mp3 chat.md --dry-run           # 只看整理文本与噪声统计")
    ap.add_argument("inputs", nargs="+", help="md/txt 文件或目录")
    ap.add_argument("--voice", choices=list(VOICES), default=DEFAULT)
    ap.add_argument("--rotate", action="store_true", help="批量按文件轮播 6 音色")
    ap.add_argument("--duet", action="store_true", help="双人对话（仅 ### 我/丫丫 格式有效）")
    ap.add_argument("--user-voice", choices=list(VOICES), default=None)
    ap.add_argument("--rate", type=float, default=1.0, help="语速 0.5~2.0")
    ap.add_argument("--out", default=os.path.expanduser("~/pi-media/audio"))
    ap.add_argument("--force", action="store_true", help="已存在的输出也重转")
    ap.add_argument("--skip-head", type=int, default=0, help="跳过每个文件开头 N 行")
    ap.add_argument("--skip-code", action="store_true", help="代码块整块跳过（默认提取其中状态文字朗读）")
    ap.add_argument("--skip-tables", action="store_true", help="管道表格跳过（默认连读单元格）")
    ap.add_argument("--keep-tables", action="store_true", help="兼容旧参数，表格现已默认朗读")
    ap.add_argument("--skip-html-blocks", action="store_true", help="整块跳过 details/div/table")
    ap.add_argument("--dry-run", action="store_true", help="只打印整理文本（截断）与统计")
    args = ap.parse_args()

    user_voice = args.user_voice or ("zf_001" if args.duet else None)
    files = []
    for inp in args.inputs:
        p = os.path.expanduser(inp)
        if os.path.isdir(p):
            files += sorted(glob.glob(os.path.join(p, "*.md")) +
                            glob.glob(os.path.join(p, "*.txt")))
        else:
            files.append(p)
    files = [f for f in files if os.path.isfile(f)]
    if not files:
        sys.exit("[错误] 没找到 md/txt 文件")

    def load(f):
        raw = open(f, encoding="utf-8", errors="replace").read()
        if args.skip_head > 0:
            raw = "\n".join(raw.splitlines()[args.skip_head:])
        stats = {}
        script = build_script(parse_turns(raw), not f.lower().endswith(".txt"),
                              skip_code=args.skip_code, skip_tables=args.skip_tables,
                              skip_html_blocks=args.skip_html_blocks, stats=stats)
        return script, stats

    if args.dry_run:
        for f in files:
            script, stats = load(f)
            total = sum(len(s) for _, s in script)
            print(f"===== {os.path.basename(f)}：整理后 {total} 字 =====")
            for k, v in stats.items():
                if v:
                    print(f"  {k}: {v}")
            for spk, spoken in script[:3]:
                print(f"[{spk or '独白'}] {spoken[:200]}{'…' if len(spoken) > 200 else ''}")
        return

    os.makedirs(os.path.expanduser(args.out), exist_ok=True)
    import soundfile as sf  # noqa
    logging.getLogger("torch.distributed.elastic.multiprocessing.redirects").setLevel(logging.ERROR)
    from kokoro import KPipeline
    from misaki import en, espeak
    print("加载模型…", flush=True)
    with contextlib.redirect_stdout(io.StringIO()):
        _en = en.G2P(trf=False, british=False,
                     fallback=espeak.EspeakFallback(british=False), unk="")
        pipe = KPipeline(lang_code="z", repo_id=REPO, en_callable=lambda t: _en(t)[0])
    import jieba
    jieba.setLogLevel(logging.ERROR)

    voice_cycle = list(VOICES)
    for fi, f in enumerate(files):
        v_main = voice_cycle[fi % len(voice_cycle)] if args.rotate else args.voice
        stem = os.path.splitext(os.path.basename(f))[0]
        out = os.path.join(os.path.expanduser(args.out), f"{stem}-{v_main}.mp3")
        if os.path.exists(out) and not args.force:
            print(f"[{fi+1}/{len(files)}] 跳过（已完成）: {os.path.basename(out)}", flush=True)
            continue
        t0 = time.time()
        script, stats = load(f)
        if not script:
            print(f"[跳过] {os.path.basename(f)}：清理后无内容"); continue
        total_chars = sum(len(s) for _, s in script)
        noise = "  ".join(f"{k}:{v}" for k, v in stats.items() if v)
        print(f"\n[{fi+1}/{len(files)}] {os.path.basename(f)}", flush=True)
        print(f"  {len(script)} 段 / 整理后 {total_chars} 字 / 音色 {v_main}"
              + ("（轮播）" if args.rotate else ""), flush=True)
        if noise:
            print(f"  噪声过滤 → {noise}", flush=True)

        part = out + ".part"
        ff = subprocess.Popen(
            ["ffmpeg", "-y", "-f", "s16le", "-ar", str(SR), "-ac", "1",
             "-i", "pipe:0", "-b:a", "128k", "-f", "mp3", part],
            stdin=subprocess.PIPE, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
        done_chars = audio_sec = 0
        last_report = time.time()
        gap = np.zeros(int(SR * 0.4), dtype=np.float32)
        try:
            for ti, (spk, spoken) in enumerate(script, 1):
                v = user_voice if (spk == "我" and user_voice) else v_main
                for ch in chunk_text(spoken):
                    segs = [a for _, _, a in pipe(ch, voice=v, speed=args.rate)]
                    audio = np.concatenate(segs)
                    pcm = np.clip(audio * 32767, -32768, 32767).astype(np.int16)
                    ff.stdin.write(pcm.tobytes())
                    audio_sec += len(audio) / SR
                    done_chars += len(ch)
                    now = time.time()
                    if now - last_report >= 30:
                        el = now - t0
                        frac = done_chars / max(1, total_chars)
                        eta = el * (1 - frac) / max(1e-9, frac)
                        print(f"  …{done_chars}/{total_chars} 字（{frac*100:.0f}%）"
                              f" 已出 {audio_sec/60:.1f} 分钟音频 / 耗时 {el/60:.1f} 分钟"
                              f" / {audio_sec/el:.1f}x 实时 / 预计剩余 {eta/60:.0f} 分钟", flush=True)
                        last_report = now
                ff.stdin.write(gap.tobytes())
                if len(script) > 1:
                    print(f"  [{ti}/{len(script)}] {spk or '独白'} 完成", flush=True)
            ff.stdin.close()
            ff.wait()
            os.replace(part, out)
        except (KeyboardInterrupt, Exception) as e:
            ff.stdin.close(); ff.kill()
            if os.path.exists(part):
                os.remove(part)
            if isinstance(e, KeyboardInterrupt):
                print("\n[中断] 已清理未完成文件，重跑会自动续转"); sys.exit(130)
            raise
        el = time.time() - t0
        print(f"完成：{audio_sec/60:.1f} 分钟音频 / 耗时 {el/60:.1f} 分钟"
              f"（{audio_sec/el:.1f}x 实时）→ {out}", flush=True)


if __name__ == "__main__":
    main()
````

#### 脚本 C 全文：md2mp3-batch（59 行，按体积序号批量）

````python
#!/Users/aoyang/tts-venv/bin/python
"""md2mp3-batch — 按体积序号分批调用 md2mp3（序号=文件按大小升序，1 最小）

用法:
  md2mp3-batch <目录> <序号> [md2mp3 参数...]
  md2mp3-batch ~/docs 1-3 --rotate
  md2mp3-batch ~/docs 4,5,8 --rotate
  md2mp3-batch ~/docs list          # 只列出序号/大小/字数估算，不合成

序号对照表见本地报告（生成命令见 README），终端与对话中无需出现文件名。
"""
import os, sys, glob, subprocess, importlib.util, importlib.machinery

def load_md2mp3():
    path = os.path.expanduser("~/bin/md2mp3")
    loader = importlib.machinery.SourceFileLoader("md2mp3", path)
    spec = importlib.util.spec_from_loader("md2mp3", loader)
    m = importlib.util.module_from_spec(spec)
    loader.exec_module(m)
    return m

def main():
    if len(sys.argv) < 3:
        print(__doc__); sys.exit(1)
    dirpath, spec_str = os.path.expanduser(sys.argv[1]), sys.argv[2]
    extra = sys.argv[3:]
    files = sorted(glob.glob(os.path.join(dirpath, "*.txt")) +
                   glob.glob(os.path.join(dirpath, "*.md")), key=os.path.getsize)
    if not files:
        sys.exit("[错误] 目录里没有 md/txt")

    if spec_str == "list":
        m = load_md2mp3()
        print(f"{'序号':<5}{'大小MB':>8}{'整理后字数':>12}{'音频h':>8}{'合成h':>8}")
        for i, f in enumerate(files, 1):
            raw = open(f, encoding="utf-8", errors="replace").read()
            script = m.build_script(m.parse_turns(raw), not f.lower().endswith(".txt"), stats={})
            chars = sum(len(s) for _, s in script)
            ah = chars / 4.0 / 3600
            print(f"{i:<5}{os.path.getsize(f)/1048576:>8.1f}{chars:>12,}{ah:>8.1f}{ah/5.5:>8.1f}")
        print("\n文件名对照请查看本地报告（不在此回显）")
        return

    idx = set()
    for part in spec_str.split(","):
        if "-" in part:
            a, b = part.split("-")
            idx.update(range(int(a), int(b) + 1))
        else:
            idx.add(int(part))
    bad = [i for i in idx if not 1 <= i <= len(files)]
    if bad:
        sys.exit(f"[错误] 序号超出范围 1~{len(files)}: {bad}")
    selected = [files[i - 1] for i in sorted(idx)]
    print(f"选中 {len(selected)} 个文件（序号 {spec_str}，共 {sum(os.path.getsize(f) for f in selected)/1048576:.1f} MB）")
    print("启动 md2mp3（进度中的文件名仅本地可见）…\n", flush=True)
    sys.exit(subprocess.run([os.path.expanduser("~/bin/md2mp3"), *selected, *extra]).returncode)

if __name__ == "__main__":
    main()
````

---

## 附：一页速查

```bash
# 安装（不要用 brew services，见坑 4）
brew install ollama
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.local.ollama.plist

# 本机已装 7 个模型（清单见「六」）
ollama list

# 直接用（建议在 ~/.zshrc 里加别名）
alias k9='ollama run k9q5 --think=false'          # q5k + 调优参数，首选
alias p9='ollama run aiden_lu/peach-9b-8k-roleplay'

# 本地脚本管道（详见「十三」）
ollama-chat k9q5 rp                 # 聊天落盘 md+json
md2mp3 rp-*.md --duet               # 双人中文 mp3（Kokoro，非 phonon）
md2mp3-batch ~/docs list            # 批量估算序号表

# 升级到 q5k（一次性，详见八点五点五）
# ollama pull kiwi_kiwi/qwen3.8-abliterated-9b:q5k
# ollama create k9q5 -f /tmp/k9q5.Modelfile

# 调优（~/.zshrc）
export OLLAMA_MODELS="/Users/aoyang/workspace/llm/models"
export OLLAMA_FLASH_ATTENTION=1
export OLLAMA_KV_CACHE_TYPE=f16        # 曾是 q8_0，num_ctx 降到 16384 后换回 f16 更好
export OLLAMA_KEEP_ALIVE=30m
export HF_ENDPOINT=https://hf-mirror.com

# 接入 API
# Base URL: http://localhost:11434/v1
```

**核心结论：**

| 平台 | 甜点区 | 极限 | 不建议 |
|---|---|---|---|
| **Mac 16GB** | 7~9B（**首选 9B Q5_K_M**） | 14B（会 swap，不推荐） | 27B+ |
| **Windows 8GB 显存** | 7~9B | 14B（会很卡） | 27B+ |
| **Windows 12GB 显存** | 14B | 27B | 32B+ |
| **Windows 24GB 显存** | 27B | 32B | 70B |

**模型名、命令、Modelfile 在 Mac 和 Windows 上完全通用，只有路径和环境变量设置方式不同。**

---

## 附录：模型介绍与选型

> 本附录是模型部分的完整参考：术语解释、已测记录、待测候选、内存预算、决策树。
> 其中 **A.3 里的「RP + abliterated 双标签」** 是最容易踩坑的一块：abliterated 管「拒拒」，roleplay 管「文风」，两者不是一回事。
> 数据核实日期：2026-11-25（大小均从 Ollama 官方 tag 页抓取）

### A.0 先回答一个最常见的问题：`uncensored` 是什么

模型名里带 `uncensored`，意思是**“没做安全对齐、不拒绝请求”的版本**。

但它是个**营销词，不是技术手段**。下面三种都可能被叫 uncensored：

| 实际做法 | 表现 |
|---|---|
| 权重手术（= abliterated）| 通用能力基本不变，只是不再拒绝 |
| DPO / SFT 用无审查数据集微调 | 可能顺带把知识面、语感也改了 |
| 干脆就是原生 base 模型加个聊天模板 | 会聊天但很笨 |

**所以同名不同作者，“uncensored” 的实际表现可能差很远；而 “abliterated” 相对可预期。**

### A.1 术语表：看懂一个模型名

把名字拆开：

```
kiwi_kiwi / qwen3.8-abliterated-9b : q5k
    ↓            ↓      ↓       ↓       ↓
 发布者       底座模型   手法   参数量    量化
```

| 术语 | 含义 | 代价 / 注意 |
|---|---|---|
| **B** | 参数量（Billion） | 9B ≈ 5~7GB（Q4~Q5） |
| **MoE / a3b / a22b** | 稀疏专家，每 token 只激活一部分 | 速度看**总**参数，内存也是 |
| **Q4_K_M / Q5_K_M / Q6_K** | llama.cpp 的 k-quant 量化 | 越低越省内存，越掉智 |
| **IQ4_XS / IQ3** | i-quant，按英文 perplexity 优化 | ⚠️ **中文掉智明显，慎用** |
| **q8_0 / fp16 / bf16** | 高精度 | 内存翻倍，9B 就要 19GB |
| **abliterated** | 权重手术：找出“拒绝方向”向量并从权重中减掉 | 通用能力基本不变；但**该拒的也不拒** |
| **uncensored** | 泛称，方法不定（见 A.0） | 表现不可预期 |
| **heretic / obliterated / decensored** | 同类去拒答的其他工具链命名 | 类似 abliterated |
| **roleplay / RP** | 用角色扮演数据 SFT 微调 | 文风好、有代入感；知识面窄 |
| **thinking / reasoning** | 输出前先写思维链 | 吃 token，需 `--think=false` |
| **num_ctx** | 上下文窗口（token） | 线性吃内存，16GB 建议 ≤16384 |

**abliterated 的原理一句话**：模型内部存在一个代表“我要拒绝”的方向，把这个方向从权重矩阵里减掉，模型就不会拒绝了。不重新训练，所以知识不受影响——这是它比 DPO 微调更受欢迎的原因。

### A.2 本机实测记录（M4 / 16GB）

| 模型 | 大小 | 结论 |
|---|---|---|
| `kiwi_kiwi/qwen3.8-abliterated-9b:q5k` | 6.6 GB | ⭐ **当前主力**，14~15 t/s，中文强 |
| `kiwi_kiwi/qwen3.8-abliterated-9b:q4k` | 5.8 GB | ✅ 原主力，16~17 t/s，已被 q5k 取代 |
| `aiden_lu/peach-9b-8k-roleplay` | 5.3 GB | ✅ RP 可用，15~16 t/s，中文好但不惊艳 |
| `qwen3-14b-huihui` | 9.0 GB | ⚠️ 跑得动但必 swap，速度掉到个位数，体感卡 |
| `richardyoung/qwen3-14b-abliterated:iq4_xs` | — | ❌ **中文掉智明显，已删**。问题在 IQ4_XS 量化，不在 14B |
| 自建人设版（`xian-world` / `tianxianglou-9b` / `linxie-9b` / `companion-cn` 等） | 5.6~5.8 GB | ✅ 都是 `FROM ...:q4k` 建的，验证思路可行；**测试后已删除**，只留基础模型（权重共享，配方重跑 0.5 秒就能重建） |

**一句话总结：这台机器上 9B 是物理天花板，14B 不是不行、是装不下。**

> 2026-12-02：A.3 的 4 个候选（Thor_Ragnar Qwopus、ninjasatwork gemma4 RP、huihui 的 Claude 文风/Qwopus 版）已拉到本机，速度未实测；当前完整清单见「六、模型清单」。

### A.3 候选模型清单（已核实存在，按可用性分组）

#### ✅ 9B 级——能用，6.x GB，16GB 甜点

| 模型 : tag | 大小 | 特点 |
|---|---|---|
| `kiwi_kiwi/qwen3.8-abliterated-9b:q5k` | 6.6 GB | 当前主力 |
| `huihui_ai/qwen3.5-abliterated:9b` | 6.6 GB | 基线，**疑似与 kiwi 同源** |
| `huihui_ai/qwen3.5-abliterated:9b-q4_K` | 6.6 GB | 同上（digest 相同） |
| **`huihui_ai/qwen3.5-abliterated:9b-Claude-4.6-Opus-q4_K`** | 6.6 GB | ⭐ **Claude 文风微调，值得对比** |
| `huihui_ai/qwen3.5-abliterated:9b-Qwopus-q4_K` | 6.6 GB | Qwopus 微调，叙事风格另一种取向 |
| `huihui_ai/qwen3.5-abliterated:9b-OmniCoder-q4_K` | 6.4 GB | 偏代码，RP 不合适 |
| `kiwi_kiwi/qwen3.8-uncensored:9b` | 6.4 GB | 同作者另一条线（uncensored ≠ abliterated） |
| `sachasayan/interimlabs-huihui-qwen3.5-9b-abliterated:q4_k_m` | 5.6 GB | 体积最小的对照 |

> ⚠️ **重要发现**：`kiwi_kiwi/qwen3.8-abliterated-9b` 与 `huihui_ai/qwen3.5-abliterated:9b` 高度疑似同一份权重——都是 9.2B、GGUF 架构都是 `qwen35`、上下文窗口都是 256K、q5 量化都是 6.6GB。digest 不同只说明重打包批次不同。**所以真正“换味道”的是带 `-Claude-4.6-Opus` / `-Qwopus` 后缀的那几个。**

#### ⭐ RP + abliterated 双标签——最对口，但极稀缺

**先搞清一件事：abliterated 和 roleplay 是两条完全不同的路，经常被混为一谈。**

| 手法 | 做了什么 | 没做什么 |
|---|---|---|
| **abliterated** | 从权重里移除「拒绝方向」 | 不改文风，输出仍是助手腔 |
| **roleplay SFT** | 用 RP 对话语料重新微调 | 底模的拒绝倾向可能残留 |

```
abliterated 通用模型  →  不拒了，但不会演角色 ┊  kiwi / huihui 那批
roleplay 微调模型     →  会演了，但偶尔还是“作为AI我无法…” ┊  peach 那批
两者叠加            →  既有文风又不拒绝  ← 真正想要的
```

**为什么这类模型特别少？** 因为 RP 微调用的语料本身就没审查，训完基本「天然」不拒绝，作者往往认为没必要再 abliterate 一遍。反过来，abliterate 一个通用模型，它照样不会写剧本式对话。

**截至 2026-11-25，Ollama 上同时带这两个标签的只有 3 个（已逐个核实）：**

| 模型 | 大小 | 上下文 | 判断 |
|---|---|---|---|
| **`ninjasatwork/gemma4_RP_Companion_abliterated`** | **7.4 GB** | **8k** | ⭐ 唯一一个两者都做到位的 |
| **`Thor_Ragnar/Qwopus3.5-9B-v3-abliterated-GGUF`** | **7.4 GB** | — | ⭐ Qwopus(RP 向) + abliterated，9B |
| `n0404n0404/Qwen3.8-27B-Heretic-JP-Roleplay` | Q2 就要 **12 GB** | — | ❌ 27B，装不下 |

`heretic` 是 abliteration 的另一套实现，也算同类：

| 模型 | 大小 | 判断 |
|---|---|---|
| `R4C3R/qwen3-8b-heretic` | q4_k_m 5.0 / q5_k_m 5.9 GB | ✅ 8B，可用 |
| `R4C3R/qwen2.5-7b-instruct-heretic` | q4_k_m 4.7 / q5_k_m 5.4 GB | ✅ 7B（老一代） |

**`ninjasatwork/gemma4_RP_Companion_abliterated` 值得单独展开：**

| 项目 | 内容 |
|---|---|
| 底模 | Gemma4 + LoRA（r=128，524M 参数）|
| 训练数据 | **60k 条真实 RP 对话**（从 3.66M 条里筛出来）|
| 量化 | Q4_K_M / 7.4 GB |
| 上下文 | ⚠️ **只有 8k** |
| 回复结构 | `<model_think>` → `<char_think>` → 剧本式台词 |
| 人设字段 | CHARACTER / PERSONA / MOTIVATIONS / PERSONALITY / APPEARANCE / MEMORY / STYLE |

它不是「挂个标签」，底子是真的 RP 语料。但两个风险：

1. **8k 上下文**：大概 30~40 轮就撞墙，适合「短场景高质量」而不是长线连载
2. **Gemma 中文底子不如 Qwen**，训练集大概率英文，中文表现必须自己测

**别搞混的两个 Qwopus：**

| 模型 | 大小 | 是否 abliterate |
|---|---|---|
| `huihui_ai/qwen3.5-abliterated:9b-Qwopus-q4_K` | 6.6 GB | ❌ 只是 Qwopus 微调 |
| `Thor_Ragnar/Qwopus3.5-9B-v3-abliterated-GGUF` | 7.4 GB | ✅ Qwopus + abliterated |

```bash
# 三个都拉下来对比
ollama pull ninjasatwork/gemma4_RP_Companion_abliterated
ollama pull Thor_Ragnar/Qwopus3.5-9B-v3-abliterated-GGUF
ollama pull R4C3R/qwen3-8b-heretic:q5_k_m
```

内存校验：

| 模型 | 模型 + KV | 余量 |
|---|---|---|
| gemma4_RP_Companion | 7.4 + ~0.9（8k）= **8.3 GB** | 2.4 GB ✅ |
| Qwopus3.5-9B-abliterated | 7.4 + ~1.2（16k）= **8.6 GB** | 2.1 GB ✅ |
| qwen3-8b-heretic:q5_k_m | 5.9 + ~1.2 = **7.1 GB** | 3.6 GB ✅ |

三个都跑得动，但前两个已接近上限，跑的时候把 Chrome 关掉。

> ⚠️ `ninjasatwork` 和 `Thor_Ragnar` 下载量都不高，质量属于「未验证」。先拉下来跑固定测试文本，**别直接当主力**。`R4C3R` 的 heretic 系列社区认可度相对高一些。

#### ✅ 4B 级——3.x GB，速度快，质量降一档（做对照用）

| 模型 : tag | 大小 |
|---|---|
| `huihui_ai/qwen3.5-abliterated:4B-q4_K` | 3.3 GB |
| `huihui_ai/qwen3.5-abliterated:4b-Claude-4.6-Opus-q4_K` | 3.4 GB |
| `huihui_ai/qwen3.5-abliterated:4b-Qwopus-q4_K` | 3.4 GB |
| `huihui_ai/qwen3.5-abliterated:4B-q8_0` | 5.2 GB |

#### ❌ 不要拉——会 swap 或根本放不下

| 模型 : tag | 大小 | 原因 |
|---|---|---|
| `huihui_ai/qwen3.5-abliterated:9b-q8_0` | **11 GB** | 超过 10.7GB 金属显存上限 |
| `huihui_ai/qwen3.5-abliterated:9b-Claude-q8_0` | 11 GB | 同上 |
| `huihui_ai/qwen3.5-abliterated:9b-fp16` | **19 GB** | ❌ |
| `huihui_ai/qwen3.5-abliterated:27b` 系列 | 18 GB+ | ❌ |
| `huihui_ai/qwen3.5-abliterated:35b-a3b` | 20 GB+ | ❌ MoE，总参数 35B |
| `huihui_ai/qwen3.5-abliterated:122B` | — | ❌ |
| `huihui_ai/Qwen3.8-abliterated:27b` | **18 GB** | ❌ 最小就是 27B |
| `huihui_ai/Qwen3.6-abliterated:27b` / `:35b-a3b` | 18 GB+ | ❌ |
| `huihui_ai/qwen3-abliterated:14b` | ~8.5 GB | ⚠️ 会 swap |
| `huihui_ai/qwen3-abliterated:30b-a3b` / `:32b` / `:235b` | — | ❌ |
| `huihui_ai/gemma-4-abliterated:12b-q4_K` | ~7.3 GB | ⚠️ 勉强，加 KV 很紧 |
| `huihui_ai/gemma-4-abliterated:26b` / `:31b` | — | ❌ |
| `huihui_ai/glm-4.7-abliterated:358b-q2_K` | — | ❌ 只有 358B，没小尺寸 |
| `library/qwen3.8:27b-q4_K_M` | 18 GB | ❌ **官方 qwen3.8 最小就 27B** |

> 最后一行说明一件重要的事：**Ollama 上所有 9B 的 “qwen3.8” 都是社区二次打包**，官方 `library/qwen3.8` 只有 27B。看名字不如看参数量和大小。

### A.4 16GB 内存预算速查

Ollama 在 M4 上能用的金属显存 ≈ **10.7 GB**（总内存的 2/3）。

| 模型大小 | 16384 上下文（f16 KV） | 判断 |
|---|---|---|
| 3~4 GB | +0.9 GB ≈ 4.5 GB | ✅ 轻松，可多开 |
| 5.5~6 GB | ≈ 7.0 GB | ✅ **甜点区** |
| 6.5~6.6 GB | ≈ 7.8 GB | ✅ 推荐，余量 2.9 GB |
| 8~9 GB | ≈ 10 GB | ⚠️ 顶满，开始 swap |
| ≥11 GB | — | ❌ 直接报错或疯狂换页 |

**结论：9B 用 Q5_K_M（6.6GB）是性价比最优解；Q6_K 或 q8_0 就过头了。**

### A.5 选型决策树

```
你要干什么？
│
├─ 日常问答 / 写作 / 翻译
│    └─ kiwi_kiwi/qwen3.8-abliterated-9b:q5k
│
├─ 角色扮演 / 长篇对话
│    ├─ 想要「既去审查又有 RP 文风」→ ninjasatwork/gemma4_RP_Companion_abliterated
│    │                                    （但只有 8k 上下文，长线连载不够用）
│    ├─ 想要叙事细腻、有文采      → huihui ...:9b-Claude-4.6-Opus-q4_K
│    ├─ 想要 Qwopus 味 + 去审查   → Thor_Ragnar/Qwopus3.5-9B-v3-abliterated
│    ├─ 想要稳定不跑偏            → kiwi ...:q5k（先修 TEMPLATE）
│    └─ 想要更“脏”一点的语气       → kiwi_kiwi/qwen3.8-uncensored:9b
│
├─ 写代码 / 改 bug
│    └─ 别用这些，上 qwen3-coder-next 或直接用云端
│
└─ 就是要最快
     └─ huihui ...:4B-q4_K（3.3GB，速度翻倍，笨一半）
```

### A.6 Qwen 世代时间线与 Qwen4 现状

| 世代 | 状态 | 备注 |
|---|---|---|
| Qwen / Qwen1.5 | 已过时 | 不建议 |
| Qwen2 / Qwen2.5 | 可用 | `huihui_ai/qwen2.5-abliterate` 系列 |
| **Qwen3** | 可用 | `huihui_ai/qwen3-abliterated`，8b/14b/30b-a3b |
| **Qwen3.5** | ✅ **当前主力** | 9B 版正是本机在用的这条线 |
| Qwen3.6 / 3.8 | 可用但只有 27B+ | 16GB 装不下 |
| **Qwen4** | **2026-11-16 发布，闭源** | 见下 |

**Qwen4 现状（截至 2026-11-25）：**

| 项目 | 参数 |
|---|---|
| 发布日 | 2026-11-16（11-11 预览）|
| 模型 | **Qwen4-Max** |
| 总参数 | **2.4 万亿（MoE）** |
| 激活参数 | 71B / token |
| 上下文 | **100 万 token** |
| 能力 | 原生视觉（文本+图像+视频）、工具调用、深度思考 |
| **开放方式** | **闭源，只有 API / Token Plan** |

官方原话：**“Qwen4 系列中的中小尺寸模型将陆续开源发布。”**

所以：
- ❌ 本地跑不了，2.4T MoE 想都别想
- ⏳ 开源的中小尺寸还没出
- ✅ 但 **Token Plan 从 11-16 起已支持 `qwen4-max`**，重活可以直接调 API
- 👀 等开源时的观察顺序：官方 `Qwen/Qwen4-*` 权重 → `huihui_ai` 出 abliterated → `kiwi_kiwi` 出 9B 打包（通常 1~2 周）

> **2026-12-02 复查**：
> - `kiwi_kiwi/qwen3.8-abliterated-9b:q5k` 无更新（远端 digest d041ee777b06 与本地一致，仍只有 q4k/q5k 两 tag）；kiwi_kiwi / huihui_ai 均未出 Qwen4 底座去审查版；官方 Qwen4 中小尺寸开源权重仍未发布。
> - 新动态：官方已上 **`qwen3.8-flash-next`**（Qwen4 架构实验预览，**125B-a6b MoE**，vision/tools/thinking，256K）——最小 tag 105GB（nvfp4 MLX），16GB 装不下；社区去审查版 `orcarouter/Qwen3.8-Flash-Next-Uncensored` 最小 iq3_m 90GB，同样没戏。想尝 Qwen4 架构走百炼 `Qwen3.8-Flash-Next` API（¥1/¥3.1 每百万 token）。
> - 顺带发现：q5k 的 manifest 显示原始权重为 `Qwen3.8-9B-Distill-uncensored-heretic.Q5_K_M.gguf`（蒸馏版 + heretic 去审查，非原版直接 abliterated）。

**当前的务实组合：本地 9B q5k 当“随时可用的打字机”，云端 Qwen4-Max 当“重活外包”。**

### A.7 拉取前 5 条检查清单

```bash
# 1. 确认 tag 存在（很多仓库没有 latest）
curl -s https://ollama.com/huihui_ai/qwen3.5-abliterated/tags | grep -o ':[a-z0-9_.-]*' | sort -u

# 2. 先看默认 num_ctx（大概率 65536，必须覆盖）
ollama show <模型> --parameters

# 3. 看架构和参数量是否和名字对得上
ollama show <模型> | head -10

# 4. 拉完先建一个覆盖 num_ctx 的版本，别裸跑
#    （模板见八点五点五）

# 5. 确认磁盘
df -h /System/Volumes/Data
```

| 检查项 | 常见坑 |
|---|---|
| tag 存在性 | `ollama pull xxx` 报 `file does not exist` → 缺 tag |
| `num_ctx` | 默认 65536 直接跑 = 疯狂 swap |
| 架构是否一致 | 名字写 3.8 但 arch 是 `qwen35`，看参数不看名字 |
| 量化类型 | 中文场景避开 `IQ2/IQ3/IQ4_XS`，优先 `Q4_K_M`/`Q5_K_M` |
| thinking | Qwen3.5+ 系必须 `--think=false` |

---

## 附录 B：语音相关

> TTS / ASR / 音色克隆三种需求分别怎么做
> 实测环境：MacBook Air M4 / 16GB，Ollama 0.40.16
> 实测日期：2026-11-25（下面所有数字都是实跑结果，不是查的）

### B.0 先分清三种「语音」

| 需求 | 方向 | 简称 |
|---|---|---|
| 语音 → 文字 | 识别 | **ASR / STT** |
| 文字 → 语音 | 合成 | **TTS** |
| 语音 A → 语音 B（换音色） | 转换 | **VC / 语音克隆** |

**做角色扮演一般要的是 TTS，可能再加音色克隆。** 三个方向用的模型、跑的运行时完全不同，一开始就要分清，否则白折腾。

---

### B.1 Ollama 原生 TTS：能用，但只有英文

**Ollama 0.40.9 起原生支持语音模型**（2026-10 才出的能力）。你这台是 0.40.16，**已经支持**。

```bash
ollama pull phonon          # 112 MB，很快
```

> 2026-12-02：phonon 未被本地脚本使用，已移除（`ollama rm phonon`）；需要英文配音时按上面命令重新拉取。中文长文转 mp3 请用 `md2mp3`（Kokoro-zh，见「十三」）。

#### 两种调用方式

```bash
# ① 命令行：直接吐 WAV 到 stdout
ollama run phonon "Hello from Ollama." > out.wav

# ② OpenAI 兼容接口（推荐，方便接进程序）
curl -X POST http://127.0.0.1:11434/v1/audio/speech \
  -H 'Content-Type: application/json' \
  -d '{"model":"phonon","input":"Hello, this is a test.","voice":"Zoey"}' \
  -o out.wav
```

#### 实测结果

```
HTTP 200，92204 字节
out.wav: RIFF WAVE, Microsoft PCM, 16 bit, mono, 24000 Hz
```

输出格式：**24 kHz 单声道 PCM16**。加 `"response_format":"pcm"` 可拿裸 PCM 流（边生成边播）。

#### phonon 的全部语种（⚠️ 没有中文）

| tag | 大小 | 语言 |
|---|---|---|
| `31m-en` | 104 MB | 英语 |
| `40m-en` / `-de` / `-es` / `-fr` / `-pt` | 104~132 MB | 单语种 |
| `40m-multilingual` | 148 MB | 欧洲几语，**不含中文** |
| `latest` | 113 MB | 默认（31m-en） |

音色名例如 `Zoey`、`Easton`、`Freya`，不填则用 `default`。

**结论：phonon 是英语/欧语工具，不是中文配音工具。** 用中文文本输入它不会报错（HTTP 200），但出来的是用英文发音规则硬读的乱码。

---

### B.2 ❗【重要坑】其他 TTS 模型在 Ollama 里跑不出声音

Ollama 社区里能看到一堆看着像 TTS 的模型，我逐个拉下来测了，**全部失败**：

| 模型 | 大小 | `/v1/audio/speech` 结果 |
|---|---|---|
| `mannix/kokoro:82m` | 189 MB | ❌ `400 does not support speech` |
| `mannix/supertonic:3` | 312 MB | ❌ `400 does not support speech` |
| `sematre/orpheus:zh` | 3.5 GB | ❌ `400 does not support speech` |

#### 原因在 manifest 的 layer 类型里

```
library/phonon        →  application/vnd.ollama.image.tensor   ← 原生语音模型
sematre/orpheus:zh    →  application/vnd.ollama.image.model    ← 普通 GGUF 文本模型
```

- **phonon** 是以**张量格式**打包的 flow-matching 模型，Ollama 能直接解码成波形
- **orpheus / kokoro / supertonic** 都是**普通 GGUF**——它们输出的是音频 **token**（SNAC 编码），需要额外的解码器才能变声音，Ollama 做不到

> `orpheus:zh` 确实有真中文版（来自 `lex-au/Orpheus-3b-Chinese-FT-Q8_0.gguf`，3.5GB），但下载完也只会在 `ollama run` 里吐一堆 token 字符串，**不会出声**。

**一句话：目前 Ollama 里能真出声的只有 phonon，中文一个都没有。想要中文 TTS 必须走 Ollama 外面。**

---

### B.3 中文 TTS 方案对比

| 方案 | 大小 | 音质 | 克隆 | Mac 友好度 | 上手速度 |
|---|---|---|---|---|---|
| **macOS 自带 `say`** | **0** | ⭐⭐ 老式拼接音 | ❌ | ⭐⭐⭐⭐⭐ | **30 秒** |
| **Piper** | ~60 MB/音色 | ⭐⭐⭐ | ❌ | ⭐⭐⭐⭐ | 5 分钟 |
| **GPT-SoVITS** | ~1.5 GB | ⭐⭐⭐⭐⭐ | ✅ 几秒样本 | ⭐⭐⭐⭐ | 半天 |
| **CosyVoice 2/3** | ~3 GB | ⭐⭐⭐⭐⭐ | ✅ 零样本 | ⭐⭐ 偏重 | 一天+ |
| F5-TTS | ~1.5 GB | ⭐⭐⭐⭐ | ✅ 3~15 秒 | ⭐⭐⭐⭐ | 半天 |
| Kokoro（Python） | 82 M | ⭐⭐⭐⭐ | ❌ | ⭐⭐⭐⭐⭐ | 半小时 |

#### ① 立刻可用：macOS 自带的 `say`

**零安装、零延迟**，先拿它把链路跑通。你机器上已有十几个中文音色：

```bash
say -v '?' | grep zh_CN
```

```
Eddy (中文（中国大陆）)    zh_CN
Flo (中文（中国大陆）)     zh_CN
Grandma (中文（中国大陆）)  zh_CN
Grandpa (中文（中国大陆）)  zh_CN
Reed (中文（中国大陆）)     zh_CN
Rocko (中文（中国大陆）)    zh_CN
Meijia / Tingting         zh_TW
```

```bash
# 生成音频（实测时长 2.89 秒）
say -v Tingting -o out.aiff "你好，这是一段中文语音测试。"

# 转 wav
ffmpeg -i out.aiff out.wav

# 直接播放
say -v Tingting "你好"
```

**音质就是 Siri 老太太那个水平，但用来验证链路完全够用。**

#### ② 中文自然度最好：GPT-SoVITS（推荐）

优点：
- 中文社区调校最充分，多音字、语气、停顿都自然
- **推理很轻**，16GB 完全够
- **几秒参考音频就能零样本克隆**（1 分钟以上数据微调后相似度更高）
- 自带 WebUI，不用写代码

```bash
git clone https://github.com/RVC-Boss/GPT-SoVITS
cd GPT-SoVITS
# 按 README 装依赖（Python 3.10 + PyTorch）
```

#### ③ 音色最像：CosyVoice（但 Mac 上偏重）

阿里通义实验室，0.5B，流式首包延迟 150ms，18+ 方言，支持情绪指令。

**但官方面向 Linux + NVIDIA**，Mac 上直接按官方步骤走会连续报错。有现成的踩坑项目：

- https://github.com/BreetyGreen/cosyvoice2-mac

> ⚠️ 那个项目作者是在 **M4 Pro / 48GB** 上实测跑通的，你 16GB 会很紧。**建议先试 GPT-SoVITS。**

#### ④ 轻量首选：Piper

```bash
brew install piper-tts
piper --download-dir ~/piper-voices
# 中文音色：zh_CN-huayan-medium
```

CPU 就能跑，速度极快，音质中等但可用。**不支持克隆。**

---

### B.4 ASR：语音转文字

| 方案 | 说明 | 推荐度 |
|---|---|---|
| **whisper.cpp** | ggml 版，Metal 加速，`large-v3-turbo` 约 1.6GB | ⭐⭐⭐⭐⭐ |
| **WhisperKit** | Argmax 的 Swift/CoreML 实现，Mac 上最快 | ⭐⭐⭐⭐⭐ |
| **SenseVoice / FunASR** | 阿里，中文专精，比 Whisper 中文更准 | ⭐⭐⭐⭐ |
| macOS Speech 框架 | 系统自带，离线支持看版本 | ⭐⭐⭐ |

```bash
brew install whisper-cpp
whisper-cli -m ~/models/ggml-large-v3-turbo.bin -l zh audio.wav
```

> Ollama 里 `ibm/granite5-speech`（2b，3.1GB）看着像 ASR，但同样是普通 GGUF，**别指望它会转写**。

---

### B.5 音色克隆（VC）

「拿一段录音，换成另一个人的音色」：

| 工具 | 方式 | 门槛 |
|---|---|---|
| **GPT-SoVITS** | 几秒零样本 + 1 分钟微调 | 低 |
| **CosyVoice** | 数秒零样本 + 情绪指令 | 中 |
| **RVC** | 把已有录音的音色替换掉 | 中 |
| **Seed-VC** | 零样本，无需训练 | 中 |

**先想清楚合规问题**：克隆真人声音在很多场景涉及侵权，自己玩和对外发布是两回事。

---

### B.6 把链路拼起来（RP 场景）

```
【你说】麦克风
    ↓  Whisper / SenseVoice（ASR）
  文字
    ↓  kiwi_kiwi/qwen3.8-abliterated-9b:q5k --think=false
  角色回复文字
    ↓  GPT-SoVITS（固定角色音色，TTS）
  语音
```

本地全链路都能跑，16GB 也够——因为 ASR / TTS / LLM 是**串行**的，不会同时占满显存。

> 小技巧：TTS 跑起来的时候给 Ollama 设 `OLLAMA_KEEP_ALIVE=1m`，让它及时把模型卸下腾内存，避免换页。

---

### B.7 选型速查

| 你现在想干什么 | 直接做什么 |
|---|---|
| 就想听听效果 | `say -v Tingting "你好"`，30 秒 |
| 英语配音 | `ollama pull phonon`（本机未装，见 13.3） |
| 中文文字转语音、不克隆 | `brew install piper-tts` + `zh_CN-huayan` |
| 给角色配固定声音 | **GPT-SoVITS**，录 10 秒参考音频 |
| 中文语音识别 | `brew install whisper-cpp` + `large-v3-turbo` |
| 想找 Ollama 上的中文 TTS | **没有，别找了**（见 B.2）|

