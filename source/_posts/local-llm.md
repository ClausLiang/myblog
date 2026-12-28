---
title: 本地部署大模型方案调研
date: 2026-12-09 15:12:24
updated: 2026-12-28
tags: agent
categories: agent
---
<script type="text/javascript" src="/myblog/custom.js"></script>

# 本地部署大模型的优劣势
## 优势
1. `数据隐私与安全`
敏感数据不出内网：客户资料、病历、合同、代码、财务数据等不必上传第三方。
可自行做访问控制、加密、日志审计、脱敏和隔离。
2. `合规与数据主权`
对金融、医疗、政务、军工、法务等场景，数据出境/出域限制往往是硬约束。
可冻结模型版本、保留训练/推理日志，便于审计和复现。
3. 成本可控，尤其在高负载长期场景
4. 低延迟与离线可用
5. 可定制与可微调
6. 避免供应商锁定与停服风险
## 劣势
1. 硬件成本高：GPU/显存、机房、电力、散热。
2. 运维复杂：部署、监控、扩容、故障恢复、安全补丁。
3. 模型能力可能落后：顶级闭源模型通常更强，开源模型需选型评测。
4. 安全责任自担：越权、提示注入、数据泄露、模型滥用都要自己防。
5. 更新慢：需要自己跟进模型和推理框架迭代。
## 适用场景
1. `数据高度敏感、不能出内网`；
2. 调用量大且长期稳定，API 成本高；
3. 需要离线/边缘低延迟；
4. 需要深度微调、私有知识库和内网集成；
5. 受合规、审计、供应商锁定约束；
6. 需要版本冻结和可复现。


# 设备
Mac studio M5 Max芯片 64G内存 1TB硬盘

# mac studio部署本地大模型的可行性
Mac Studio 最根本的差异化优势来自 Apple Silicon 的统一内存架构（UMA）。CPU 和 GPU 共享同一块高速内存池，GPU 可以直接访问全部系统内存，而不像独立显卡那样受限于固定的显存容量。这意味着在相同的预算下，Mac Studio 能装下独立 GPU 方案完全无法容纳的模型。
需要清醒认识的是，NVIDIA A100 在多数推理任务上仍然快于 Mac Studio，只是在统一内存允许装载更大模型这一点上，Mac Studio 具有不可替代性。

## 什么情况下值得选 Mac Studio
|场景 | 是否适合Mac studio | 理由 |
| - | - | -|
|运行 70B 级别模型，追求隐私与静音 |✅非常适合 |192GB 内存即可轻松容纳 70B INT4，速度 20–25 tok/s 可用，能效和隐私优势突出 |
|需要装载 200B–400B+ 超大模型，且接受较低速度 | ✅可行，但需接受慢速 | 512GB 统一内存是少数能在桌面级设备上实现这一目标的方案，代价是 3–5 tok/s 量级的速度 |
|小团队 / 个人开发者，1–5 人日常使用| ✅推荐作为起步平台 | Ollama + MLX 工具链成熟，部署门槛低，能快速验证场景|
|追求极低延迟、高并发推理| ❌ 不适合 | 内存带宽和 GPU 绝对算力不及 NVIDIA 方案，高并发下吞吐差距会放大|
| 需要第一时间运行最新前沿开源模型 | ⚠️ 需谨慎评估| 新模型可能超出当前内存容量，或需要等待针对 Apple Silicon 的适配优化|
|纯粹追求成本最优（替代云端订阅）| ❌ 回本周期长| 高配机型价格高昂，经济性只有在隐私/合规价值足够高时才成立|

Mac Studio 在 1–5 人小团队或个人使用场景下，是门槛最低、体验最完整的本地部署选择。

# 这台设备部署什么规模的大模型
这台 `M5 Max + 64GB + 1TB` 组合，定位非常清晰：它是专业级桌面工作站中的“高质量中型模型”档位。它的核心价值不在于“能塞下最大的模型”，而在于能在流畅的速度下，以接近无损的精度运行 30B–40B 级别的模型，并且在必要时，可以“够到” 70B 甚至更大参数模型的门槛。

## 舒适区：高质量主力模型（推荐日常使用）
1. 35B 级别的 MoE（混合专家）模型：这是 64GB 配置的“黄金点位”。
例如 Qwen3.6 35B-A3B，可以以 Q8_0（8-bit）近无损精度加载，体积约 38.7 GB，生成速度估算可达 ~103 tok/s。Q8 量化基本消除了精度损失，对于需要严谨推理或 Agent 任务来说，质量非常可靠。
2. 27B–32B 稠密模型 
如 Qwen3.8 27B 的 Q4 量化版，体积约 17.9 GB，实测速度约 24.7 tok/s，同时还能留出充足空间开启很长的上下文（最高 262K）。这是编程、长文档分析的均衡选择。
3. 20B 以下的模型
速度会非常快（可达 60–200+ tok/s），适合对实时性要求高的对话或轻量 Agent。

## 进阶/大模型区：可以“够到”，但有明确代价
当模型规模超过 40B，64GB 内存就需要在速度、精度或上下文长度之间做出取舍了。
1. 70B 稠密模型（Q4 量化）：这是 64GB 的“实用天花板”。
一个 70B 模型的 Q4 版本体积约 40–48 GB，技术上可以加载，但代价是几乎占满所有可用内存，留给 KV 缓存（上下文）的空间非常有限，不适合长对话，且生成速度会降至 个位数到十几 tok/s 的水平，仅适合对响应速度要求不高的离线任务。
2. 100B+ 的 MoE 模型（极限量化）
有实测表明，64GB M5 Max 可以通过 Q2_0 这样的极低比特量化，成功运行 125B 参数的 Qwen3.8-Flash-Next，并跑通 262K 上下文，生成速度约 79–89 tok/s（得益于 MoE 架构只激活部分参数）。但这属于“极限操作”，Q2 量化对模型能力的折损需要你自行评估是否可接受。

## 总结
这套 M5 Max + 64GB 是一台目的性极强的本地 AI 工作站。它最适合那些追求“质”而非单纯“量”的用户：宁愿以无损精度流畅运行一个 35B 的模型，也不愿勉强加载一个 70B 模型却忍受龟速和精度损失。

它的 1TB 存储也提供了很好的缓冲，可以同时存放多个量化版本的大模型（一个 70B Q4 模型约 40GB，35B Q8 约 39GB）。如果你未来的工作流稳定在 30B–40B 模型的高精度推理，或者需要偶尔用极低量化“探索”一下百B级模型，这台机器是完全对路的。但如果你核心需求是持续、高速地运行 70B 以上模型，那么内存瓶颈会是绕不过去的限制。

# B是什么计量单位
B就是Billion（十亿）的缩写，代表模型的参数数量。而“越大越强”这个说法，在趋势上成立，但并非绝对的线性关系。

模型名称里的“B”直接指明了它的“脑容量”规模。例如，7B代表70亿参数，35B代表350亿参数，70B代表700亿参数。你可以把这些参数想象成模型内部无数个可调节的“旋钮”，它们存储了模型从海量数据中学到的知识和模式，参数量的大小直接决定了模型的复杂度和潜在表达能力。

# 选定的模型
## qwen在12月4号新出的模型`Qwen4-35B-A3B`
“MLX 优化版”指的是使用 Apple 自家的 MLX 框架来运行模型，而不是 Ollama 默认的 llama.cpp 后端。你可以把它理解为：在你的 M5 Max 上，走了一条专为 Apple 芯片设计的“高速通道”。所以最终选定的模型是`qwen4:35b-a3b-nvfp4`,这个是mlx版

## 为什么不选deepseek模型
DeepSeek 在 30B–40B 这个级别上，确实有可以运行在 M5 Max 64GB 上的选择，但它的产品思路和 Qwen 不太一样：Qwen 提供了原生设计的 35B 级 MoE 通用模型，而 DeepSeek 在这个尺寸上，主要依靠“代码专精”和“大型模型的蒸馏版本”来覆盖。
1. 最直接的匹配：`DeepSeek-Coder-33B`是一个专为代码任务设计的稠密模型。
`需要注意`：它的定位非常专一。如果你的主要用途是编程、代码补全、仓库级代码理解，它会是比通用 35B 模型更对口的选择。但如果你需要一个能处理广泛对话和推理任务的通用模型，它就不太合适了。
2. 另一种选择：DeepSeek 的“蒸馏”系列
DeepSeek 的另一个策略，是将他们庞大的旗舰模型（如 R1 或 V3）的能力，通过知识蒸馏“压缩”到更小的稠密模型中。根据 2026 年的硬件指南，DeepSeek 官方提供了从 1.5B 到 70B 的一系列蒸馏版本，其中就明确包含了 32B 这个尺寸。
### 总结：DeepSeek 在这个级别的特点
和你之前了解的 Qwen 35B-A3B 这类“原生中等规模 MoE”不同，DeepSeek 的现代旗舰（V3、V4 系列）都是总参数 200B 以上的巨型 MoE。因此，想在 64GB 内存上运行 DeepSeek，可行的路径主要是这两条：
要顶尖的代码能力：选择 DeepSeek-Coder-33B，这是最直接、最匹配你硬件的选择。
要通用的推理对话能力：寻找 DeepSeek 官方发布的 32B 蒸馏版本，用它来获得一个能力不错、且能在你机器上流畅运行的通用模型。
所以，DeepSeek 有适合你这个级别的模型，但它不是以“原生 35B 通用 MoE”的形式存在，而是体现在专门的代码模型和旗舰能力的蒸馏版本上。

# 这台设备是否需要装两个模型
## 可行性
64GB 内存足以轻松容纳你提到的一大一小两个模型。

一个几B参数的小模型，Q4量化后运行内存通常在 4-6GB 左右。而你关注的三十多B模型，以 Qwen3.6-35B-A3B 的 Q8 精度为例，占用约 38.7GB。两者相加，总占用大约在 43-45GB，再算上 macOS 系统本身约 2-3GB 的开销，总内存占用依然在 64GB 的安全范围内，不会触及内存压力警戒线。

所以，同时存放两个模型，甚至让它们同时加载在内存中，在硬件上是完全可行的。
## 小模型拆解任务，让大的模型去执行？
这个安排的方向是对的，但成败的关键完全取决于“小模型”到底有多小。让一个小模型来规划、一个大模型来执行，在学术界和工程实践中都是有依据的协作模式，但它有一个相当陡峭的能力门槛。有一个反直觉的“能力陷阱”：
问题出在规划模型自身的能力上。一项针对“小模型规划、前沿模型执行”的专门测试给出了非常关键的发现：规划模型存在一个能力窗口，太弱和“半吊子”都会出问题。
`小模型可以做规划，但它必须跨过一道质量门槛。`
一个几B的模型如果规划能力不足，它输出的看似合理实则错误的拆解，会主动误导下游的大模型，效果可能还不如不让它规划。另一篇论文也警告，当模型容量不足时，额外的结构不会引导推理，反而会放大 compounding missteps（复合错误）。
`一个值得尝试的混合模式：大模型规划，小模型执行细节。`
MIT CSAIL 提出的协作策略方向正好相反：大型模型负责“策略规划”，把实际细节任务分发给低成本的小模型执行。在你的场景里，这未必是反过来的，而是可以结合：对于稍微复杂的活，先让 35B 级模型做一次高层规划（它更擅长判断任务结构和约束），再把其中独立的、相对简单的子任务（如格式转换、信息抽取、短文本生成）交给几B小模型去跑。这样既利用了 35B 模型的规划质量，又发挥了小模型在轻量执行上的速度优势。
## 我的结论
模型的切换是后续考虑的问题，初始阶段先只装一个35B的

# 模型平台的选择
## Ollama
Ollama 是命令行优先。

## LM studio
LM Studio 是图形界面优先。

## 对比
Mac Studio 放在局域网里，主要从其他电脑远程调用 Qwen4——我建议先选 Ollama。它安装、下载指定模型和通过 API 调用的步骤更少：
|需求|更适合的选择|
|-|-|
|Mac Studio 长期开机，作为局域网模型服务|Ollama：配置简单，适合用 SSH 维护|
|经常在桌面上搜索、下载、切换模型并调参数|LM Studio：图形界面更完整|
|无显示器运行|两者都可以；LM Studio 现在也提供 llmster 后台服务|

# 如何远程访问
## 键鼠显示器需要吗
初始设置必需，之后可选，Mac studio必须用键盘、鼠标、显示器完成初始化设置。
### 可以不登录apple账号
Mac Studio 完全能在不登录 Apple 账号的情况下使用。这对于你把它当作一台专注的本地AI工作站来说，不仅可行，而且在隐私和专注度上可能还更合适。
在开机后的“设置助理”环节，系统会引导你登录 Apple ID，但这不是强制的。你只需要在登录界面选择“稍后设置”，然后系统就会允许你创建一个不绑定任何 Apple ID 的本地账户。这个本地账户就是你日常登录 Mac Studio 的凭证，和 Apple ID 是两套独立的体系。
小提示：部分新版 macOS 可能会把“稍后设置”的选项藏得比较深，如果找不到，可以尝试在设置时断开网络连接（不插网线、不连 Wi-Fi），离线状态下通常更容易触发跳过选项。
#### 不登录时，哪些功能会受限
App Store
iCloud 同步
“查找我的 Mac”
其他苹果服务：iMessage、FaceTime、Apple Pay、Siri 等。
#### 核心替代方案：用 Homebrew 替代 App Store
既然 App Store 不能用，那需要装软件时怎么办？对于你的使用场景，最佳答案是 Homebrew。
Homebrew 是 macOS 上最主流的命令行包管理器。
Homebrew不是系统自带的，它是macOS 上最主流的命令行包管理器。
1. 安装Homebrew:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
2. 安装后：让 brew 命令生效
安装完成后，终端通常会提示你执行两行命令，将 Homebrew 添加到环境变量中，这样系统才能找到 brew 指令。请留意终端末尾的 “Next steps” 提示，复制并执行类似下面的命令（具体以你的终端显示为准）：
```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```
执行后，输入 brew --version，如果能看到版本号，就说明安装成功了。之后，你就可以用 brew install 来安装绝大多数开发工具和软件，完全绕开 App Store。
## windows远程访问
Mac Studio接入局域网并通过Windows电脑远程访问，是标准的服务器用法，macOS对此有完善的内置支持。

接入局域网：将Mac Studio通过网线连接到路由器，或接入同一Wi-Fi网络即可。为了确保远程连接的稳定性，建议使用有线网络，并为Mac Studio在路由器上设置静态IP地址（或在macOS中配置DHCP手动地址），避免其IP地址变动导致连接中断
### 图形界面远程桌面（VNC）
在Mac Studio上启用：
1. 打开 系统设置 > 通用 > 共享。
2. 开启 “屏幕共享”。
3. 点击右侧的“信息”图标，在“电脑设置”中勾选 “VNC 显示程序可以使用密码控制屏幕”，并设置一个专用的VNC连接密码。

从Windows连接：
1. 在Windows电脑上安装VNC客户端，如 RealVNC Viewer、TightVNC 等。
2. 在客户端中输入Mac Studio的局域网IP地址，格式通常为 IP地址:5900（5900是VNC默认端口）。
3. 连接时，先输入你设置的VNC密码，随后可能还需要输入Mac Studio的账户登录密码进行验证。
### ssh（推荐）
在Mac Studio上启用：
  在系统设置 > 通用 > 共享 中，开启 “远程登录”。
从Windows连接：
  `ssh Mac用户名@Mac的IP地址`

# 下载Ollama和大模型
## 下载Ollama
Ollama官网https://ollama.com/ 
官网展示的下载方式`curl -fsSL https://ollama.com/install.sh | sh`
但我们采用Homebrew方式下载，上文已提到Homebrew 是 macOS 上最主流的命令行包管理器
```bash
brew install ollama # 安装Ollama
brew services start ollama # 启动Ollama

brew services restart ollama  # 重启服务
brew services stop ollama     # 停止整个服务

ollama --version # 查看 Ollama 版本
```
## 下载并运行大模型qwen4:35b-a3b-nvfp4
```bash
ollama run qwen4:35b-a3b-nvfp4 # 下载并运行

ollama pull qwen4:35b-a3b-nvfp4 # 只下载
ollama run qwen4:35b-a3b-nvfp4 # 运行

ollama stop qwen4:35b-a3b-nvfp4 # 从内存卸载模型，保留下载文件

ollama list # 查看已下载的模型及磁盘占用

ollama ps # 查看当前加载在内存中的模型

ollama show qwen4:35b-a3b-nvfp4 # 查看模型信息

ollama rm qwen4:35b-a3b-nvfp4 # 删除本地模型文件，释放磁盘空间
```
# 下一步计划（截止12月9号）
ollama运行本地大模型后，可以先在终端访问大模型，提问题和对话。
## 客户端访问
下一步为了方便使用，并应用于具体业务场景，需要搭建终端，比如web终端或客户端。
## 网络限制
先做局域网访问。之后外网VPN访问？还是登录访问？

---
---

# Ollama和大模型的关系（12月18号）
Ollama和qwen4大模型安装好以后，已经能通过`ollama run qwen4:35b-a3b-nvfp4`启动模型，在终端向大模型提问和对话。
## 四种方式调用Ollama
| 调用方式 | 是否需要额外安装 | 使用场景 |
|-|-|-|
| 终端命令 | 不需要 | 测试、调试模型|
| Ollama官方桌面客户端（brew安装没有）| 官网安装版自带| mac本机日常对话|
| web网页聊天| 需要部署web UI| 团队共享，类似ChatGPT|
| Http Api 接口| 不需要 | 程序开发、业务系统集成|
### 通过浏览器使用（推荐）
考虑到 Mac Studio 是用来给团队提供 AI 服务的，建议部署一个网页版聊天平台。
![img](/images/local-llm-2026-12-18-1.png)

**`open webUI`**
- 中文界面
- 多用户登录
- 独立聊天记录
- 流式输出
- Markdown 和代码高亮
- 图片上传与识别
- 文件上传与知识库
- 模型参数调整
- 工具调用

**`AnythingLLM`**
如果更侧重企业知识库和agent工作流


### 通过Api调用模型
在浏览器输入地址`http://localhost:11434`会返回`Ollama is running`
在浏览器输入地址`http://localhost:11434/api/tags`会返回已安装的模型信息
**方式一： 调用模式进行对话**
在 Mac Studio 的终端中执行：
```bash
curl http://localhost:11434/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen4:35b-a3b-nvfp4",
    "messages": [
      {
        "role": "user",
        "content": "你好，请介绍一下你自己"
      }
    ],
    "stream": false
  }'
```
模型会以 JSON 格式返回回答
**方式二： 通过JavaScript调用**
```javascript
const response = await fetch('http://localhost:11434/api/chat', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    model: 'qwen4:35b-a3b-nvfp4',
    messages: [
      {
        role: 'user',
        content: '请介绍一下SSL证书的工作原理'
      }
    ],
    stream: false
  })
})

const data = await response.json()

console.log(data.message.content)
```
### 不需要每次都执行Ollama run并保持对话框打开。
只要 Ollama 后台服务正在运行，其他应用就可以通过 API 调用模型。
甚至一次都不需要执行ollama run，Ollama 支持按需加载模型，当收到第一次 API 请求时，会自动将指定模型从硬盘加载到内存中。
**模型的生命周期:**
| 操作 | Ollama 服务 | 模型内存状态 |
|---|---|---|
| 启动 Ollama | 运行中 | 未加载 |
| 第一次 API 请求 | 运行中 | 自动加载 |
| 持续对话 | 运行中 | 保持加载 |
| 默认空闲约 5 分钟 | 运行中 | 自动卸载 |
| 再次收到请求 | 运行中 | 重新加载 |

自动卸载只释放内存，不会删除硬盘中的模型。

对于你这台专门提供 AI 服务的 Mac Studio，后续还可以`配置模型常驻内存`，避免团队成员每次间隔较长时间提问时，都要等待约 36GB 的模型重新加载。

## Ollama和模型的关系
可以把它们类比为数据库系统
| 大模型体系 | 数据库体系 | 作用 |
| - | - | - |
| Qwen4 模型文件| 数据库数据文件 | 存储模型参数和权重 |
| Ollama | MySQL 服务 | 加载、管理模型，提供服务 |
| Open WebUI | Navicat | 提供图形化操作界面 |
| Ollama HTTP API | 数据库连接协议 | 供其他程序调用 |
| `ollama run`| MySQL 命令行客户端| 通过终端交互 |

**模型下载到硬盘后，本质上是一组文件，本身不会监听端口，也不能主动接收 HTTP 请求。**
![img](/images/local-llm-2026-12-18-2.png)

当你输入一个问题时，整个过程大致如下。
1. 客户端将问题发送给 Ollama。
2. Ollama 检查指定模型是否已加载到内存。
3. 如果没有加载，就从硬盘加载模型。
4. 推理引擎利用模型权重和 GPU 进行计算。
5. Ollama 将生成的回答返回给客户端。

Ollama 在这里承担了模型管理、推理调度和 API 服务等职责。

## 可以绕过Ollama，直接调用模型吗？
可以，但仍然需要推理引擎来执行模型计算。
目前常见的方案有以下几种。
|推理框架或平台| 是否依赖 Ollama | 特点 |
|-|-|-|
|Ollama | 自身 | 部署简单，提供统一 API|
|MLX / MLX-LM | 否 | 针对 Apple Silicon 优化 |
|llama.cpp| 否| 支持 GGUF 格式模型 |
|LM Studio| 否 | 图形化管理，支持多种推理引擎 |
|PyTorch + Transformers | 否 | 灵活度高，适合自主开发|

前提是对应框架支持该模型架构和量化格式。

例如，使用 MLX-LM 时，可以在 Python 程序中直接加载兼容的模型权重进行推理，整个过程中无需启动 Ollama 服务，也无需经过 HTTP API。

## 为什么还需要Ollama
假设未来你想在公司内部开发一个自己的 AI 平台。
使用 Ollama，你只需要关注：
- 用户管理
- 聊天记录
- 知识库
- Agent 功能
- 调用 HTTP API

如果自己直接加载模型进行推理，还需要处理：
- 模型加载与卸载
- GPU 和内存管理
- 上下文缓存
- 并发请求调度
- 流式输出
- 推理服务的生命周期管理

这些工作 Ollama 已经帮你承担了大部分。

## Ollama和模型还可以是一对多的关系
![img](/images/local-llm-2026-12-18-3.png)
一个 Ollama 服务可以管理多个模型，调用方通过请求中的 model 参数指定使用哪个模型。多个模型不必同时加载到内存中。

对于你的 Mac Studio，我建议 **`将 Ollama 定位为公司内部统一的大模型推理服务`**。

# 安装Open WebUI（12月21号）
open webUI官网地址https://github.com/open-webui/open-webui
3种安装方式：`python` `docker` `桌面应用`
## 安装open webUI的四种方式对比（docker又拆分为docker desktop和colima+docker）
Docker Desktop/colima 在 macOS 上需要运行一个 Linux 虚拟机，会额外占用一定的内存和 CPU 资源。
如果你特别追求资源利用率，Python 原生安装更有优势。对于你这台 64GB 的 Mac Studio，我(AI)更倾向于优先考虑维护便利性。

| 对比项 | Python 原生 | Docker Desktop | Colima + Docker | 桌面应用 |
|---|---|---|---|---|
| Linux 虚拟机 | 不需要 | 需要 | 需要 | 不需要 |
| 额外资源开销 | 低 | 相对较高 | 通常较低 | 取决于实现 |
| 图形界面依赖 | 无 | 有 | 无 | 有 |
| SSH 远程管理 | 支持 | 部分受限 | 支持 | 不方便 |
| 环境隔离 | Python 虚拟环境 | 容器隔离 | 容器隔离 | 应用管理 |
| 部署和迁移 | 一般 | 方便 | 方便 | 一般 |
| 版本升级 | 方便 | 方便 | 方便 | 方便 |
| 后台运行 | 需配置 | 支持 | 支持 | 依赖应用 |
| 无人值守开机启动 | 需配置 | 通常需登录桌面 | 需配置 | 通常需登录桌面 |
| 适合你的场景 | **（领导）推荐** | 推荐 | **（AI）最推荐** | 不优先推荐 |
## docker安装（未采用）
### docker安装理由有如下3点：
1. 不影响已经部署好的 Ollama
2. 日常维护简单
以后通过 SSH 登录 Mac Studio，就可以使用以下命令管理服务。
```bash
docker compose up -d       # 启动
docker compose stop        # 停止
docker compose restart     # 重启
docker compose ps          # 查看运行状态
docker compose logs -f     # 查看日志
```
升级也很方便
```bash
docker compose pull
docker compose up -d
```
3. 方便后续扩展，将来还可以通过 Docker 部署其他服务。

**`docker compose是什么意思`**
Docker Compose 是 Docker 提供的一种容器编排和管理工具。 它允许你通过一个配置文件来定义应用如何安装、启动和运行。
可以简单理解为，Docker 负责运行应用，Docker Compose 负责管理应用的运行配置。
`Docker 和 Docker Compose 的区别`
假设你要安装 Open WebUI。
**方式一：直接使用 Docker 命令**
```bash
docker run -d \
  --name open-webui \
  -p 3000:8080 \
  -v open-webui:/app/backend/data \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```
所有的配置都写在命令里。以后如果要修改端口、环境变量等，需要重新创建容器。
**方式二：使用 Docker Compose**
创建一个名为 compose.yaml 的配置文件。
```bash
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    ports:
      - "3000:8080"
    # 使用数据卷，挂载到容器内部的指定目录
    volumes:
      - open-webui:/app/backend/data
    environment:
      - OLLAMA_BASE_URL=http://host.docker.internal:11434
    restart: always

# 声明一个名为 open-webui 的数据卷
volumes:
  open-webui:
```
然后只需要执行一条命令。
```bash
docker compose up -d
```
就能实现上面相同的效果。
以后修改配置文件，再执行这条命令，Docker Compose 就会根据新配置更新容器。

**`配置文件中各字段的含义:`**
| 字段 | 含义 |
|---|---|
| `services` | 定义需要运行的服务 |
| `image` | 指定下载哪个应用镜像 |
| `container_name` | 容器名称 |
| `ports` | 端口映射，外部 3000 对应容器内部 8080 |
| `volumes` | 持久化保存用户、聊天记录等数据 |
| `environment` | 设置环境变量，例如 Ollama 服务地址 |
| `restart: always` | Docker 引擎启动后自动恢复容器 |

### Docker Compose 常用命令
在 compose.yaml 所在目录执行。
| 命令 | 作用 |
|---|---|
| `docker compose up -d` | 创建并在后台启动服务 |
| `docker compose stop` | 停止服务 |
| `docker compose start` | 启动已停止的服务 |
| `docker compose restart` | 重启服务 |
| `docker compose ps` | 查看服务状态 |
| `docker compose logs -f` | 实时查看日志 |
| `docker compose pull` | 拉取镜像更新 |
| `docker compose down` | 停止并移除容器，默认保留命名数据卷 |

### 安装colima docker docker-compose
安装colima+docker+docker-compose是为了替代安装docker desktop，docker desktop方式没法通过ssh安装。
| 功能 | docker desktop | colima+docker+docker-compose |
|---|---|---|
| Linux 虚拟机 | Docker Desktop 内置 | Colima |
| Docker 引擎 | Docker Desktop 内置 | Colima 提供 |
| Docker 命令行 | Docker Desktop 内置 | Docker CLI |
| Docker Compose | Docker Desktop 内置 | Docker Compose |
| 图形化管理界面 | 有 | 无 |

**`1. 安装`**
```bash
brew install colima docker docker-compose
```
**`2. 配置 Docker Compose 插件`**
```bash
mkdir -p ~/.docker/cli-plugins
ln -s "$(brew --prefix)/bin/docker-compose" ~/.docker/cli-plugins/docker-compose
```
**`3. 启动容器运行环境`**
```bash
colima start --cpu 4 --memory 6 --disk 60
```
首次执行会：
- 下载约 332MB 的 Linux 虚拟机基础镜像。
- 创建 Linux 虚拟机。
- 启动 Docker 引擎。

完成后就可以使用 Docker 了。
这里建议初始分配： CPU：4 核，内存：6GB，虚拟磁盘容量：60GB

**`4. 验证安装`**
```bash
docker version
docker compose version
docker ps
```
**`日常管理`**
```bash
colima start       # 启动
colima stop        # 停止
colima restart     # 重启
colima status      # 查看状态
```
### 整个过程
```bash
安装 Colima、Docker、Docker Compose
                ↓
下载 Linux 虚拟机镜像（约 332MB）
                ↓
创建虚拟机并启动 Docker 引擎
                ↓
下载 Open WebUI 应用镜像（约 1.44GB）
                ↓
创建并启动 Open WebUI 容器
                ↓
浏览器访问 Open WebUI
```
### 架构图
![img](/images/local-llm-2026-12-21-1.png)

## python方式安装（最终采用）
### 用 macOS 普通用户运行 Open WebUI
这是一项**基于最小权限原则的安全建议**
如果 Open WebUI 存在安全漏洞，或者安装的第三方插件包含恶意代码，攻击者可能获得运行该服务的用户权限，进而读取该用户有权访问的文件。
管理员账号运行的程序并不会自动拥有 root 权限，但仍可能接触大量敏感数据。
如果创建一个独立的普通用户，例如 openwebui，则可以将服务与管理员的个人数据分开。
```bash
/Users/
├── admin/
│   ├── .ssh/
│   ├── .ollama/
│   ├── projects/
│   └── certificates/
│
└── openwebui/
    ├── Python 虚拟环境
    ├── Open WebUI
    ├── 聊天记录
    ├── 知识库
    └── 配置文件
```
在文件权限配置正确的情况下，即使 Open WebUI 出现安全问题，也能限制受影响的范围。
`不同用户运行 Ollama 和 Open WebUI 可以吗？`
完全可以，而且不需要重新下载模型。
两个程序通过 HTTP API 通信，无需使用同一个 macOS 账号。前提是 Ollama 服务持续运行。
### admin安装uv（python管理工具）
```bash
brew install uv
```
### 切到普通用户
```bash
sudo -iu openwebui
```
下载完后可以执行`exit`退回到admin账号
### 创建目录
```bash
mkdir -p ~/open-webui
cd ~/open-webui
```
### 创建python3.12虚拟环境
为什么要安装python3.12，因为是open-webui要求的。
```bash
/opt/homebrew/bin/uv venv --python 3.12
```
如果找不到合适的 Python 3.12，uv 默认会自动下载安装。
激活虚拟环境：
```bash
source .venv/bin/activate
```
激活虚拟环境后终端会展示`(open-webui) openwebui@admindeacStudio open-webui`
### 安装open-webui
```bash
/opt/homebrew/bin/uv pip install open-webui
```
### 启动open-webui
```bash
.venv/bin/open-webui serve --host 127.0.0.1 --port 8080
```
### 目录结构和架构图
最终目录结构：
```bash
Mac Studio
│
├── /opt/homebrew/
│   └── bin/
│       └── uv
│
└── /Users/
    ├── admin/
    │   └── .ollama/
    │       └── models/
    │           └── Qwen4
    │
    └── openwebui/
        ├── .local/share/uv/
        │   └── python/
        │       └── Python 3.12
        │
        └── open-webui/
            └── .venv/
                └── Open WebUI
```
架构图：
![img](/images/local-llm-2026-12-22-1.png)

# 配置open WebUI的后台启动和开机启动（12月23号）
如果还在openwebui账号的python虚拟环境，先执行`deactivate`退出虚拟环境，再执行`exit`退回到admin账号。
macOS 自带一个服务管理工具，叫作 `launchd`，功能类似 Linux 的 `systemd`
## 配置步骤
### 上传配置文件local.openwebui.plist
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>local.openwebui</string>
    <key>UserName</key>
    <string>openwebui</string>
    <key>WorkingDirectory</key>
    <string>/Users/openwebui/open-webui</string>
    <key>ProgramArguments</key>
    <array>
        <string>/Users/openwebui/open-webui/.venv/bin/open-webui</string>
        <string>serve</string>
        <string>--host</string>
        <string>127.0.0.1</string>
        <string>--port</string>
        <string>8080</string>
    </array>
    <key>EnvironmentVariables</key>
    <dict>
        <key>HOME</key>
        <string>/Users/openwebui</string>
        <key>PATH</key>
        <string>/Users/openwebui/open-webui/.venv/bin:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
        <key>DATA_DIR</key>
        <string>/Users/openwebui/open-webui/data</string>
        <key>OLLAMA_BASE_URL</key>
        <string>http://127.0.0.1:11434</string>
        <key>WEBUI_AUTH</key>
        <string>true</string>
        <key>FORWARDED_ALLOW_IPS</key>
        <string>127.0.0.1</string>
        <key>PYTHONUNBUFFERED</key>
        <string>1</string>
    </dict>
    <key>Umask</key>
    <integer>63</integer>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>ThrottleInterval</key>
    <integer>20</integer>
    <key>StandardOutPath</key>
    <string>/Users/openwebui/open-webui/stdout.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/openwebui/open-webui/stderr.log</string>
</dict>
</plist>

```
配置内容如下：
| 配置项 | 配置值 |
|---|---|
| 运行用户 | openwebui |
| Python 环境 | `/Users/openwebui/open-webui/.venv` |
| 数据目录 | `/Users/openwebui/open-webui/data` |
| Ollama 地址 | `http://127.0.0.1:11434` |
| Web 端口 | 8080 |
| 开机自动启动 | 开启 |
| 异常退出自动重启 | 开启 |
| 用户登录认证 | 开启 |
| 初始监听地址 | 127.0.0.1 |

将以上文件上传到mac studio
```bash
scp "C:\Users\clausliang\xxx\local.openwebui.plist" admin@192.168.110.76:~/
```
### SSH 登录 Mac Studio
这次登录时增加一个端口转发参数，方便在 Windows 上完成首次管理员注册。
```bash
ssh -L 18080:127.0.0.1:8080 admin@192.168.110.76
```
### 安装服务配置
在 SSH 中使用 admin 账号执行
```bash
sudo install -o root -g wheel -m 644 ~/local.openwebui.plist /Library/LaunchDaemons/local.openwebui.plist
```
检查配置文件是否合法。
```bash
sudo plutil -lint /Library/LaunchDaemons/local.openwebui.plist
```
正常应该返回 OK
### 启动服务
```bash
sudo launchctl bootstrap system /Library/LaunchDaemons/local.openwebui.plist
```
查看启动日志：
```bash
sudo tail -f /Users/openwebui/open-webui/stderr.log
```

## 遇到问题及解决方案
在查看启动日志的时候，发现如下报错
```bash
Retrying in 1s [Retry 1/5].
'[Errno 61] Connection refused' thrown while requesting HEAD https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/resolve/main/./modules.json
...
Retrying in 8s [Retry 4/5].
'timed out' thrown while requesting HEAD https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/resolve/main/./modules.json
```
由于 Hugging Face 在国内的网络访问经常受限，导致 Open WebUI 无法正常获取模型文件。
### 为什么已经安装了 Qwen4，还需要下载模型？
Open WebUI 默认还会使用一个小型的向量模型。
| 对比项 | Qwen4 | all-MiniLM-L6-v2 |
|---|---|---|
| 模型类型 | 大语言模型 | 向量模型（Embedding） |
| 主要用途 | 对话、推理、编程 | 文档检索、知识库、语义搜索 |
| 模型大小 | 约 36GB | 常用权重约 90MB |
| 运行管理 | Ollama | Open WebUI 默认自行加载 |
| 普通聊天是否需要 | 需要 | 不需要 |
| 当前状态 | 已安装 | 获取模型文件时网络异常 |

它们之间的关系如下:
```bash
                团队成员
                   │
                   ▼
              Open WebUI
                   │
          ┌────────┴─────────┐
          ▼                  ▼
       普通AI对话          知识库检索
          │                  │
          ▼                  ▼
        Ollama         Embedding 向量模型
          │                  │
          ▼                  ▼
        Qwen4          all-MiniLM-L6-v2
```
### AI建议：暂时启用离线模式
考虑到你目前的目标是先让团队成员能够使用 Qwen4 进行对话，我建议先启用 Open WebUI 官方提供的离线模式，跳过 Hugging Face 的联网下载。
后续需要部署企业知识库时，我们再单独配置更适合中文的向量模型。
我核对了昨天给你的 local.openwebui.plist 配置文件，目前没有配置离线模式，可以直接通过以下命令添加。
**`第一步：添加离线模式配置`**
```bash
sudo plutil -insert EnvironmentVariables.OFFLINE_MODE -string true /Library/LaunchDaemons/local.openwebui.plist
```
```bash
sudo plutil -insert EnvironmentVariables.HF_HUB_OFFLINE -string 1 /Library/LaunchDaemons/local.openwebui.plist
```
这两条命令分别设置：
| 环境变量 | 作用 |
|---|---|
| `OFFLINE_MODE=true` | 启用 Open WebUI 离线模式，关闭部分自动联网更新 |
| `HF_HUB_OFFLINE=1` | 禁止 Hugging Face Hub 联网获取模型文件 |

**`第二步：检查配置文件`**
```bash
sudo plutil -lint /Library/LaunchDaemons/local.openwebui.plist
```
正常应该返回：`/Library/LaunchDaemons/local.openwebui.plist: OK`

**`第三步：重新加载后台服务`**
停止服务：
```bash
sudo launchctl bootout system/local.openwebui
```
重新启动服务：
```bash
sudo launchctl bootstrap system /Library/LaunchDaemons/local.openwebui.plist
```
**`第四步：重新查看日志`**
```bash
sudo tail -n 30 -f /Users/openwebui/open-webui/stderr.log
```
-n 30 表示显示日志文件末尾的 30 行内容。

## 后续步骤
### 创建open webui管理员
在Windows的浏览器里访问`http://127.0.0.1:18080`
由于前面配置了 SSH 端口转发，你现在可以访问 Mac Studio 上的 Open WebUI。
首次打开需要注册账号，第一个注册的账号会自动成为 Open WebUI 管理员。
注册成功后进入管理员面板，检查以下配置。
**设置 → 连接 → Ollama**
| 参数 | 配置值 |
|---|---|
| 启用 Ollama API | 开启 |
| Ollama 地址 | `http://127.0.0.1:11434` |
| 模型 | `qwen4:35b-a3b-nvfp4` |

然后尝试发送一条消息，确认模型能够正常回答。
建议关闭自由注册，由管理员统一创建员工账号，或者启用注册审核。
### 正式开放局域网访问
确认管理员账号和模型均正常后，回到 SSH 终端。
修改监听地址，因为初始设置的是127.0.0.1
```bash
sudo plutil -replace ProgramArguments.3 -string 192.168.110.76 /Library/LaunchDaemons/local.openwebui.plist
```
重新加载服务配置。
```bash
sudo launchctl bootout system/local.openwebui
```
```bash
sudo launchctl bootstrap system /Library/LaunchDaemons/local.openwebui.plist
```
### 以后常用的管理命令
查看服务状态
```bash
sudo launchctl print system/local.openwebui
```
重启服务
```bash
sudo launchctl kickstart -k system/local.openwebui
```
# open webui聊天中不能上传文件的问题（12月23号）
`No embedding model is loaded. Set EMBEDDING_MODEL to a valid SentenceTransformer model name, or configure an external EMBEDDING_ENGINE (ollama, openai, azure_openai).`
这个报错和我们之前部署 Open WebUI 时遇到的 Hugging Face 模型下载失败问题有关。
还记得之前 Open WebUI 启动时，一直尝试下载 all-MiniLM-L6-v2 模型，后来我们讨论了开启离线模式吗？
如果当时没有成功下载这个模型，就会出现你现在遇到的问题。
## 为什么聊天正常，上传文件却报错？
Open WebUI 处理文件时，默认需要一个 Embedding 模型（向量模型），用于理解和检索文档内容。
目前你的系统架构是这样的：
```bash
                  Open WebUI
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
       普通聊天                 上传文件
          │                       │
          ▼                       ▼
        Ollama                解析文档内容
          │                       │
          ▼                       ▼
        Qwen4              Embedding 向量模型
          │                       │
          ▼                       ▼
       正常运行 ✅              尚未加载 ❌
```
两个模型承担不同的工作。
| 功能 | Qwen4 | Embedding 模型 |
|---|---|---|
| 日常对话 | ✅ | — |
| 编写代码 | ✅ | — |
| 逻辑推理 | ✅ | — |
| 文档向量化 | — | ✅ |
| 文档语义检索 | — | ✅ |
| 企业知识库问答 | 生成回答 | 检索相关资料 |
## 推荐的解决方案
建议直接使用你已经安装好的 Ollama 来管理向量模型。
这样就可以避免依赖 Hugging Face 下载默认向量模型，也方便以后统一维护。
对于你的 Mac Studio（M5 Max、64GB 内存），我推荐以下几个模型。
| 模型 | 下载大小（约） | 中文支持 | 推荐用途 |
|---|---:|---|---|
| `bge-m3` | 1.2GB | 优秀 | 中文文档、企业知识库 |
| `qwen3-embedding:0.6b` | 639MB | 优秀 | 轻量级文档检索 |
| `qwen3-embedding:4b` | 2.5GB | 优秀 | 对检索质量要求较高的场景 |
| `nomic-embed-text` | 274MB | 一般 | 英文文档、轻量级应用 |

结合你们团队的使用场景，我建议先安装 bge-m3。 它支持100多种语言，中文表现很好，资源占用也比较小。
查看 Ollama 官方 bge-m3 模型介绍: https://ollama.com/library/bge-m3
## 安装向量模型
通过 SSH 登录 Mac Studio，使用之前管理 Ollama 的 admin 账号即可。
**`下载模型`**
```bash
ollama pull bge-m3
```
**`查看已经安装的模型`**
```bash
ollama list
```
届时应该可以看到两个模型，类似：
```bash
NAME                   ID              SIZE      MODIFIED
bge-m3:latest          790764642607    1.2 GB    4 minutes ago
qwen4:35b-a3b-nvfp4    3586b16b4539    35 GB     12 days ago
```
**`测试向量模型`**
```bash
curl -sS http://127.0.0.1:11434/api/embed \
  -d '{
    "model": "bge-m3",
    "input": "这是一个中文文档检索测试"
  }'
```
如果返回大量类似下面的浮点数，就说明向量模型已经正常工作。
```bash
{
  "model": "bge-m3",
  "embeddings": [
    [0.0123, -0.0345, 0.0567]
  ]
}
```
实际返回的数字会比示例多很多。
**`在 Open WebUI 中配置向量模型`**
访问你的 Open WebUI：`http://192.168.110.76:8080`，使用管理员账号登录，依次进入：
**管理员面板 → 设置 → 文档（Documents）→ 嵌入（Embedding）**
按照下面的参数填写：
| 配置项 | 配置值 |
|---|---|
| 嵌入模型引擎（Embedding Model Engine） | `Ollama` |
| 接口地址（API Base URL） | `http://127.0.0.1:11434` |
| API 密钥（API Key） | 留空 |
| 嵌入模型（Embedding Model） | `bge-m3:latest` |
| 嵌入批次大小（Embedding Batch Size） | 暂时保持默认 |
| 其他参数 | 暂时保持默认 |

# 解决上传Excel失败以及卡顿的问题（12月28号）
## 上传Excel失败
### 报错信息
一个12000+行，n列（14列）的Excel上传时报错`The embeding service returned an error (400)`
后台详细报错信息
```bash
aiohttp.client_exceptions.ClientResponseError: 400, message='Ollama embed error (400): Post "http://127.0.0.1:53885/tokenize": dial tcp 127.0.0.1:53885: connect: connection reset by peer', url='http://127.0.0.1:11434/api/embed'
aiohttp.client_exceptions.ClientResponseError: 400, message='Ollama embed error (400): Post "http://127.0.0.1:57803/tokenize": EOF', url='http://127.0.0.1:11434/api/embed'
aiohttp.client_exceptions.ClientResponseError: 400, message='Ollama embed error (400): Post "http://127.0.0.1:57803/tokenize": EOF', url='http://127.0.0.1:11434/api/embed'
```
| 错误信息 | 含义 |
|---|---|
| `400` | Ollama 返回了请求处理错误 |
| `tokenize` | 将文本转换成模型能够处理的 Token |
| `connection reset by peer` | 对端异常重置了连接 |
| `EOF` | 连接在响应完成之前意外结束 |
| `53885`、`57803` | Ollama 内部模型运行进程使用的动态端口 |

目前的故障发生在下面这个位置:
```bash
          上传Excel
              │
              ▼
         Open WebUI
              │
         提取Excel文本
              │
           文本分块
              │
              ▼
       Ollama :11434
              │
              ▼
     BGE-M3 模型运行进程
              │
        Tokenize 分词
              │
             ❌
        内部连接异常中断
```
这意味着 Open WebUI 已经成功调用了 Ollama，但 Ollama 在处理向量化请求时，与内部模型运行进程的连接发生了异常。
### 原因

Open WebUI 在处理大型文档时，会将文档拆分为大量文本块，并通过异步并发方式调用向量模型进行处理。当短时间内产生大量并发请求时，可能导致`向量模型推理服务压力过大`，出现内部连接异常中断，进而导致文件上传处理失败。
本次通过关闭异步嵌入处理，将单个文档的向量化处理方式调整为**串行执行**，降低瞬时并发压力，提高文档处理的稳定性。

处理这份 Excel 时，就可能在单轮中创建大量异步请求任务，给 Ollama 带来很大压力。可概括为：`向量化并发请求过多`
```bash
                Open WebUI
                     │
          ┌──────────┼──────────┐
          ▼          ▼          ▼
        请求1      请求2      请求3
          ▼          ▼          ▼
        请求4      请求5      请求6
          ▼          ▼          ▼
                大量请求
                     │
                     ▼
                   Ollama
                     │
                   BGE-M3
```

### 解决方案：关闭异步嵌入处理

open-webui的管理员账号`设置-> 文档 -> 嵌入 -> 异步嵌入处理 -> 关闭`，关闭后`嵌入并发请求数`就不生效了
![img](/images/local-llm-2026-12-28-1.png)
| 异步嵌入处理 | 并发请求数 | 实际处理方式 |
|---|---:|---|
| 开启 | 0 | 不主动限制并发 |
| 开启 | 2 | 最多同时处理2个请求 |
| 开启 | 4 | 最多同时处理4个请求 |
| 关闭 | 0 | 串行处理 |
| 关闭 | 1 | 串行处理 |

### 是否需要把这个向量模型换一个大点的？
不需要，建议继续使用 BGE-M3。 目前没有必要更换更大的向量模型。
这次出现的问题主要涉及向量化任务的并发处理，尚无证据表明 BGE-M3 本身的能力不足。

## 预览文件卡顿
### 原因
Excel 附件预览是在用户电脑的浏览器中完成的。整个过程如下：
```bash
点击 Excel 附件
       ↓
从 Mac Studio 获取原始文件
       ↓
浏览器解析 Excel 文件
       ↓
浏览器生成 HTML 表格
       ↓
在右侧预览窗口展示
```
它目前采用一次性生成大量表格单元格的方式，缺少按可视区域动态加载的机制。
而且官方设置的预览保护阈值高达 20 万个单元格，低于这个阈值的工作表仍可能造成严重卡顿。

### 和之前上传失败有什么关系？
这是两个不同阶段的问题。
| 对比项 | 上传文件失败 | 点击附件预览卡顿 |
|---|---|---|
| 主要处理位置 | Mac Studio | 用户电脑浏览器 |
| 涉及向量模型 bge-m3 | 是 | 否 |
| 涉及 Qwen4 35B | 通常不涉及 | 否 |
| 关闭异步嵌入处理 | 有帮助 | 无直接帮助 |
| 优化方向 | 控制向量化并发 | 减少浏览器渲染量 |

### 解决方案
目前 Open WebUI 0.14.3 的管理员设置中没有直接限制 Excel 预览行数的选项。
**比较推荐限制 Excel 预览的数据量。**
我(AI)已经针对你部署的版本制作了一个可选补丁，默认采用以下策略。
| 功能 | 优化后 |
|---|---|
| 小型 Excel | 正常完整预览 |
| 大型 Excel | 最多预览前 100 行、30 列 |
| 原始文件下载 | 保留完整文件 |
| 上传和向量化 | 保持不变 |
| 大模型问答 | 保持原有处理逻辑 |
| 模型回答中的表格 | 不受影响 |

AI给开发了一个非官方补丁，部署到了mac studio上，情况得到了很大改善。
补丁代码略。
**我们这次安装的补丁，本质上属于 Open WebUI 前端性能优化。** 虽然补丁安装在 Mac Studio 上，但优化后的 JavaScript 代码是在每个团队成员自己的浏览器中执行的。