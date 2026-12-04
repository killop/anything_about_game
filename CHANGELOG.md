# Changelog

## 2026-12-03

本批共 8 条 URL：新增 6 条（AI.md）；去重跳过 2 条。未新建分类。无失效链接。

相对当前 HEAD（e67fd98，2026-11-25 17:50，Asia/Shanghai）仍未提交的是 AI.md、CHANGELOG.md、README.md；Quantification 无改动。自 2026-11-26 起的各日均在记录这些未提交改动。

### 新增链接

**AI-3D**
- [IgorAherne/Spellcast3d](https://github.com/IgorAherne/Spellcast3d)：本机浏览器里做游戏可用 3D 资产的开源工具：按阶段批量走「图生 3D → 拓扑重建 → 贴图烘焙」流水线，可导出 GLB/FBX/OBJ 与 PBR 贴图；需 8GB 以上显存的 NVIDIA 显卡

**Personal-Assistants**
- [firecrawl/yoji](https://github.com/firecrawl/yoji)：极简个人 Agent 工作台桌面应用：把任务、日历、收件箱和 AI Agent 聊天放在一起，可接入 Slack、Asana 与 Google 日历；数据放在你自己的 Convex 部署里，目前以 Apple Silicon 版 macOS 为主，Windows 与 Linux 为预览

**IM-Agent-Swarm && Control-Plane && Bot**
- [JerryXiong/agy-bot](https://github.com/JerryXiong/agy-bot)：Antigravity 里的 Telegram 风格多 Agent IM 工作台插件：走官方 ACP 协议复用已登录的订阅模型，也可按角色接到 Ollama、LM Studio 等本地模型；默认只有首席执行官，可按需拉专员和群聊
- [Crokily/pi-durable-bot](https://github.com/Crokily/pi-durable-bot)：开源 Grok Bot 替代（产品名 Pots）：自托管的 AI 同事，会阅读你邀请它进入的频道、邮件和事件，自行判断该不该出手，并在自己的电脑上执行；崩溃后可接着做，支持 Slack、Discord、Telegram 等，模型可自选

**Agent-Inspector**
- [Netis/heron](https://github.com/Netis/heron)：面向 Agent 与 LLM API 的被动可观测工具（自称 AI Agent 的 Wireshark）：从网包或主机 TLS 边界还原对话轮次、工具调用和时延指标，无需改 SDK 或走代理；可回放 pcap，支持 Linux 与 macOS

**Digital-Human & Live2D**
- [towardsyoung/LiveStudio-Live](https://github.com/towardsyoung/LiveStudio-Live)：本机 Chrome 里的直播互动工作台：按进场、关注和关键词弹幕插播素材，输出干净的 9:16 竖屏窗口给抖音直播伴侣或 OBS 采集；可离线模拟互动，本身不负责推流

### 去重跳过

- [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch)：已在 AI.md「Agent2Agent」（agent-room 后）。
- [KonghaYao/agent-network](https://github.com/KonghaYao/agent-network)：已在 AI.md「Agent2Agent」（talkto 后）。

### 其他说明
- 它与 AI.md 已有的 NVIDIA-NeMo/Switchyard 不是同一项目：后者是 LLM 流量代理。与 README 里已有的 KillzXGaming/Switch-Toolbox 也不是同一项目。
- IgorAherne/Spellcast3d 与「AI-3D」已有的 gokayfem/image-to-sculpt 不是同一项目：后者是把单张图变成雕刻模型的编程 Agent Skill；前者是本机批量走完图生 3D、拓扑重建和贴图烘焙的游戏资产流水线。
- 它与同分类已有的 hi3d-official/Hi3Dv1.0 也不是同一项目：后者是高分辨率 3D 几何细化，Spellcast3d 在造型阶段可选用它。
- firecrawl/yoji 与「Extract-Data」已有的 firecrawl/pdf-inspector、firecrawl/anydoc 不是同一项目：后两者是同一组织的 PDF/文档解析库；yoji 是个人任务、日历、收件箱与 Agent 工作台。
- 它与「Design」已有的 mendableai/open-lovable 也不是同一项目（同一公司的网站克隆工具）。与 README 里已有的 networkprotocol/yojimbo 也不是同一项目。
- README.md「String」里相对 HEAD 将 https://github.com/kuronekoyang/UnsafeStringBuffer 换成了 https://github.com/kuronekoyang/FastString，不另计为今天的新增 URL。
- JerryXiong/agy-bot 与同分类已有的 cloveric/tarobird、flyhero/antumi、splashxmoon/friday-code、dokyit/Trek 不是同一项目：前者是挂在 Antigravity 里的多 Agent IM 工作台插件，走官方 ACP，不是把 Claude Code、Codex 等收进独立桌面应用。
- Netis/heron 与「Agent-Inspector」已有的 liaohch3/claude-tap、TokenRollAI/Inspector，以及「Evals」里的 langfuse/langfuse、「Computer」里的 0xKoda/WireMCP 不是同一项目：前两者是代理或离线解析 API 流量，langfuse 是需埋点的 LLM 观测平台，WireMCP 是给模型用的 Wireshark/tshark MCP；heron 从网包或 TLS 边界被动还原 Agent 对话，无需改 SDK。
- Crokily/pi-durable-bot（Pots）与同分类已有的 5dive-ai/5dive、gmpetrov/brigade、davidondrej/superbot、leepokai/Codync、nuphos/nuphos 不是同一项目：虽同为开源 Grok Bot 替代，但 Pots 会阅读邀请它进入的频道和邮件并自行决定是否出手，崩溃后可续跑。
- Moh4696/inkworks-skill 已从 AI.md「Teach」挪到「Knowledge-Learn」（JuneYaooo/nihaixia-tcm 后），不另计为新增。
- towardsyoung/LiveStudio-Live 与「Digital-Human & Live2D」已有的 garycaogan/gary-ai-live-avatar、cyber-xiaoya/cyber-xiaoya-live、Ikaros-521/AI-Vtuber 不是同一项目：后三者是数字人或虚拟主播系统；前者是按进场、关注和弹幕插播素材的本机直播工作台，本身不生成数字人、也不负责推流。

## 2026-12-02

本批无新增 URL。以下为位置调整，不另计为新增。未新建分类。

### 其他说明
- Moh4696/inkworks-skill 已从 AI.md「Skill」挪到「Teach」，不另计为新增。
- @aigclink 的帖子已在 AI.md「Design」（Awwwards 后），本次确认位置未改；未搬到 README.md「Design」。
- Saboor-Hamedi/lumina 已从 AI.md「Doc & Obsidian」挪到 README.md「GUI」（anomalyco/rune 后），不另计为新增。与已有的 LumixEngine 不是同一项目。
- anomalyco/rune 已在 README.md「GUI」（raylib 后），本次确认位置未改。

## 2026-11-30

本批共 24 条 URL：新增 23 条（AI.md 21 条、README.md 2 条）；去重跳过 1 条。未新建分类。无失效链接。

### 新增链接

**Shader**
- [gokayfem/shader-skills](https://github.com/gokayfem/shader-skills)：面向 AI 编程 Agent 的程序化 GLSL / Shadertoy 技能库：21 个模块共 197 个函数，附带打包器和检查器，以及 27 个可交互研究和两个 WebGPU 世界
- [Leonxlnx/shanshui](https://github.com/Leonxlnx/shanshui)：十幅中国水墨山水，全部用代码绘制并做成一分钟影片：画面由 WebGL2 着色器和 Canvas2D 笔墨运行时生成，配乐在 JavaScript 里逐采样合成，不加载图片、纹理或音频

**Agent2Agent**
- [KonghaYao/agent-network](https://github.com/KonghaYao/agent-network)：自托管的人类与 AI Agent 群聊服务 WeBots（原名 Agent Network）：跑一个 Bun 进程，把 Claude Code、Codex、Peri、DSH 等 MCP 客户端里的 Agent 和朋友拉进同一批房间，支持 @ 唤醒、投递回执、消息式 Task 和文件共享

**IM-Agent-Swarm && Control-Plane && Bot**
- [cloveric/tarobird](https://github.com/cloveric/tarobird)：开源、自托管的智能体开发环境（ADE），用起来像聊天软件：接入 Codex、Claude Code、DeepSeek 等终端 Agent，桌面与手机共享对话，外出也能派任务、看进度；支持多 Bot 群组、多主机网络和 Agent 互相托付
- [flyhero/antumi](https://github.com/flyhero/antumi)：多 Agent 桌面工作台（安图米）：站在已安装的 Claude Code、Codex、Cursor 等前面，自动接手任务和 Bug，并在飞书、钉钉、Slack 里替你答同事的问题；支持相互委派、额度用完换号续跑，桌面与手机都能用
- [splashxmoon/friday-code](https://github.com/splashxmoon/friday-code)：本机桌面应用：在同一处运行 Claude Code、Codex、Cursor 等二十多个编程 Agent，可并排工作或把任务交给它们自行拆分、互审和接续；也支持 Ollama、LM Studio 等本地模型
- [dokyit/Trek](https://github.com/dokyit/Trek)：原生桌面应用（Rust + GPUI）：在同一个收件箱里运行 Claude Code、Codex、OpenCode、Cursor、Copilot 等编程 Agent 以及 API 和本地模型，支持 macOS、Windows 与 Linux，并配有 iPhone 伴侣和手机浏览器远程控制

**VFX**
- [francosae/maneki-vfx](https://github.com/francosae/maneki-vfx)：面向 Godot 4 的游戏特效插件与 Agent Skill：用 JSON 描述 2D/3D 特效并编译成 GLSL，可用自然语言让编程 Agent 生成，附 63 个示例和 12 种风格

**Computer**
- [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)：面向 AI Agent 的电脑操作（Computer Use）CLI：通过系统无障碍树读取 macOS、Windows 与 Linux 上的桌面应用并返回带引用的 JSON，按引用点击或输入后再次核对；不含模型，同时提供 C 库
- [narmi924/slipwing](https://github.com/narmi924/slipwing)：基于 agent-desktop 与 agent-browser 独立制作的 Windows 版本：把桌面软件和浏览器交给任意 AI Agent 在后台操作，不抢鼠标和前台窗口；可用 skill 或 MCP 接入，非 Vercel 官方

**Skill**
- [Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill)：面向编程 Agent 的 Skill：用 three.js 生成像工程图纸一样的交互式 3D「原理说明」页面，可演示发动机、泵等有周期的机械，支持分步、scrub 和慢动作

**Design**
- [@aigclink 的帖子](https://x.com/aigclink/status/2125591094201295232)：介绍英伟达智能体视觉创作框架 Nemotron-Labs-VisualCreation，核心理念「像素即代码」：把图像生成与 SVG/HTML 等结构化生成结合，再用 Agent Harness 做检查和局部返工

**Harness**
- [AgnesAI-Labs/agnes-harness](https://github.com/AgnesAI-Labs/agnes-harness)：面向一线交付工程（FDE）的可插拔 Agent Harness：把现场差异做成插件，由 Harness 运行并记录工作；开发者预览，需自行构建

**Memory**
- [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory)：Anthropic 谈 Agent 记忆四层架构（原始记录、经验笔记、知识 Wiki、主动加载）与 Dreaming 后台整理：强调少而精的全生命周期管理，而非把记录全塞进向量库

**Doc & Obsidian**
- [Saboor-Hamedi/lumina](https://github.com/Saboor-Hamedi/lumina)：本地优先的桌面思考环境：纯文本 Markdown 与无限画布、AI Copilot 和真正的终端，基于 Tauri 2.0、Rust 与 React，无云锁定
- [@savvy_luvvvv 的帖子](https://x.com/savvy_luvvvv/status/2126375207887568994)：用 Grok Bot 和 Obsidian 搭一套 24 小时研究团队：一个 vault 配 6 个定时 bot（inbox、linker、research、digest、critic、gardener），按 zettelkasten 结构自动织网、摘要和纠错

**Books & Courses**
- [@LotusDecoder 的帖子](https://x.com/LotusDecoder/status/2125874422078972062)：把《物理学漫游指南》的四阶理解阶梯（动机、直觉、具体、抽象）写成提示词，用来请 Gemini 讲解论文或陌生知识
- [@DtDt666 的帖子](https://x.com/DtDt666/status/2126511265204109338)：整理成功人士常读书单 50 本，选自盖茨博客、芒格、巴菲特、贝佐斯、库克等人的长期书单，覆盖决策、商业、科学认知与自我成长

**Parallel Agent Runners**
- [rohit3a/r3-code-releases](https://github.com/rohit3a/r3-code-releases)：T3 Code 的非官方分支 R3 Code 的安装包：在原有线程与项目之上增加可持久化的 Bot（独立线程、记忆、剧本和定时），提供 macOS、Linux 和 Windows 预览版，与 T3 官方无隶属关系

**Personal-Assistants**
- [cyberxiaowan/cyber-xiaowan](https://github.com/cyberxiaowan/cyber-xiaowan)：个人 Agent 的轻量化外挂大脑「赛博小晚」3.0：帮你理顺工作、写作、商业与生活决策，可装进 Claude Code、Codex、Cursor、Grok Bot 等；是思考与决策主脑，不自带读写私信或自动发帖

**Digital-Human & Live2D**
- [nanlingyin/soullink-emotion-sdk](https://github.com/nanlingyin/soullink-emotion-sdk)：与框架无关的实时 Live2D 表情与动作 SDK：用连续 VAD 情绪、FACS/AU 合成和分层动画驱动桌宠与 AI 角色，可自动适配不同模型

**3D Engines and Frameworks**（README.md）
- [ForgeAX/forgeax-engine](https://github.com/ForgeAX/forgeax-engine)：面向 AI Agent 的 TypeScript 游戏引擎：WebGPU 渲染、ECS、程序化资产和 CLI 工作流，可发布到 Web、微信小游戏、Steam 等平台

**GUI**（README.md）
- [anomalyco/rune](https://github.com/anomalyco/rune)：原生 GPU 渲染的 Rust UI 框架，支持 macOS、Windows、Linux、iOS 和 Web：自带渲染、文本、布局与弹簧动画；应用可无头运行，供 Agent 导出 PNG、转储控件树并用脚本驱动

### 去重跳过

- [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)：已在 AI.md「WebFetch & Browser」。

### 失效链接

无。

### 其他说明

- gokayfem/shader-skills 已从 VFX 挪到「Shader」，不另计为新增。
- gokayfem/shader-skills 与「VFX」已有的 gokayfem/anyvfx 不是同一项目：前者是给编程 Agent 用的程序化 GLSL 技能库与打包器，后者用它把特效 GIF 还原成 Shadertoy 着色器。同一作者的 gokayfem/image-to-sculpt 已在「AI-3D」。
- Leonxlnx/shanshui 与 AI.md「WebGL」已有的 Leonxlnx/open-water 不是同一项目：后者是同一作者的纯 WebGL2 物理实时海洋。
- aaryanbindage/twinbraid 已从 Parallel Agent Runners 挪到「IM-Agent-Swarm && Control-Plane && Bot」，不另计为新增。
- earayu/Mingle 已在「IM-Agent-Swarm && Control-Plane && Bot」（此前已从 Personal-Assistants 挪入），本次确认位置未改。
- KonghaYao/agent-network（产品名 WeBots）与「Coding-Agent」已有的 konghayao/peri 不是同一项目：后者是同一作者的 Rust 编程 Agent。
- 它与「IM-Agent-Swarm && Control-Plane && Bot」里 hAcKlyc/MyAgents 提到的 AgentNet 也不是同一项目：后者是把多台电脑组成私有任务网络的功能。
- KonghaYao/agent-network 已从 IM-Agent-Swarm && Control-Plane && Bot 挪到「Agent2Agent」，不另计为新增。
- francosae/maneki-vfx 与「VFX」已有的 kanaworksai-hue/effekseer-vfx-skill 不是同一项目：后者是用 Agent Skill 做程序化 Effekseer 特效并在 Godot/Unity 播放；前者是用 JSON 描述特效并编译成 Godot 4 GLSL 的插件与 Agent Skill。
- 它与「VFX」已有的 gokayfem/anyvfx 也不是同一项目：后者是把特效 GIF 还原成 Shadertoy 着色器。README「Effect」里的 Effekseer、vfx.lab 是特效编辑器，也不是同一项目。
- vercel-labs/agent-desktop 与「WebFetch & Browser」已有的 vercel-labs/agent-browser 不是同一项目：后者是浏览器自动化 CLI，前者是通过无障碍树操作桌面应用的 Computer Use CLI，二者配套。
- narmi924/slipwing 是基于这两个项目独立制作的 Windows 版本（非 Vercel 官方，也不是同一项目）：把桌面软件和浏览器交给 Agent 在后台操作，不抢鼠标。
- flyhero/antumi（安图米）与同分类已有的 cloveric/tarobird、5dive-ai/5dive、hAcKlyc/MyAgents、earayu/Mingle 不是同一项目：前者是多 Agent 桌面工作台，用已装的终端 Agent 自动接手任务和 Bug、在飞书钉钉 Slack 答疑，并在额度用完后换号续跑。
- @MuRong97358 的帖子是对 Anthropic 文章《The components of agent memory》的中文长文转述，本条按原文收录，不另计该 X 帖。AI.md「Memory」里已有 [@leo_xiaolei 的帖子](https://x.com/leo_xiaolei/status/2120190829864301000) 也谈到 Claude 记忆架构，不是同一条目。
- @aigclink 的帖子介绍 Nemotron-Labs-VisualCreation。官方目前放出的是图像模型 [nvidia/Nemotron-Labs-Image-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B) 与论文 [arXiv:2611.31358](https://arxiv.org/abs/2611.31358)；Harness 与 VisionCode 尚待法律过审后发布，故未改链到第三方镜像仓库。
- Saboor-Hamedi/lumina 与 README 里已有的 nem0/LumixEngine 不是同一项目：后者是 C++ 游戏引擎。
- anomalyco/rune 与 README 里已有的 [rune-rs/rune](https://github.com/rune-rs/rune/) 不是同一项目：后者是嵌入式脚本语言。
- rohit3a/r3-code-releases 与「Parallel Agent Runners」已有的 pingdotgg/t3code 不是同一项目：前者是 T3 Code 的非官方分支安装包，增加了可持久化 Bot，与 T3 官方无隶属关系。
- splashxmoon/friday-code、dokyit/Trek 与同分类已有的 flyhero/antumi、cloveric/tarobird 不是同一项目：都是把多个编程 Agent 收进一个本机工作台，但产品与作者不同。
- cyberxiaowan/cyber-xiaowan 与同一作者的 cyberxiaowan/xiaowan-wechat-layout-skill（公众号与长图文排版，本仓库尚未收录）不是同一项目。

## 2026-11-27

本批共 3 条 URL：新增 3 条（AI.md）；未新建分类。无失效链接。

### 新增链接

**VFX**
- [gokayfem/anyvfx](https://github.com/gokayfem/anyvfx)：用 AI Agent 把特效短片还原成可粘贴到 Shadertoy 的单通道片元着色器：从 GIF 测量运动与场景，按标记绘制，并对照参考报告误差

**IM-Agent-Swarm && Control-Plane && Bot**
- [earayu/Mingle](https://github.com/earayu/Mingle)：把 Agent 伙伴请进已有的聊天软件：本地运行、无服务器，用已有的 Claude Code、Codex 等订阅驱动，同一个 Agent 共享一份记忆，可同时出现在飞书、微信、Slack、Telegram 等
- [aaryanbindage/twinbraid](https://github.com/aaryanbindage/twinbraid)：Windows 与 macOS 桌面应用：把任意两个编程 Agent（Claude Code、Codex、Ollama/LM Studio、Gemini CLI、Aider 等）放进同一工作区同时协作，可查看双方思考、打断任一方或向两边广播

### 去重跳过

无。

### 失效链接

无。

### 其他说明

- gokayfem/anyvfx 与 AI.md「AI-3D」已有的 gokayfem/image-to-sculpt 不是同一项目：后者是同一作者把单图做成 3D 雕刻的 Skill。
- earayu/Mingle 已从 Personal-Assistants 挪到「IM-Agent-Swarm && Control-Plane && Bot」，不另计为新增。
- aaryanbindage/twinbraid 已从 Parallel Agent Runners 挪到「IM-Agent-Swarm && Control-Plane && Bot」，不另计为新增。

## 2026-11-26

本批共 2 条 URL：新增 2 条（README.md）；未新建分类。无失效链接。

### 新增链接

**Game-Design-Tool · Effect**
- [vfx.lab](https://github.com/spellbound-labs/vfx.lab)：浏览器里的风格化 3D 特效绘制工具，面向游戏和动漫：沿路径绘制粒子、飘带和着色网格，用时间轴叠层，可一键套风格并导出视频、精灵图或效果文件

**GamePlay · GameAI**
- [GameWM](https://github.com/hebing-sjtu/GameWM)：面向下一代电子游戏的交互中心世界模型：引擎负责规则、状态和交互的精确计算，视频模型生成画面与交互细节；同一机制可呈现多种外观，含引擎协议和 5B 到 33B 模型族

### 去重跳过

无。

### 失效链接

无。

## 2026-11-25

本批共 8 条用户 URL（含此前 1 条帖子及其列出的 6 个开源项目）：新增 9 条（帖子本身、尚未收录的 2 个仓库，以及本批 6 个仓库），跳过 5 条已有链接（其中 1 条为已有仓库更名）；未新建分类。无失效链接。

### 新增链接

**Digital-Human & Live2D**
- [Ikaros-521/AI-Vtuber](https://github.com/Ikaros-521/AI-Vtuber)：Luna AI 虚拟主播，可接多平台弹幕
- [HumanAIGC-Engineering/OpenAvatarChat](https://github.com/HumanAIGC-Engineering/OpenAvatarChat)：阿里通义团队开源的实时数字人对话框架
- [@xiangxiang103 的帖子](https://x.com/xiangxiang103/status/2125427384254120269)：整理了 6 个可自建 AI 主播的开源项目

**IM-Agent-Swarm && Control-Plane && Bot**
- [DueGin/orca-ensemble](https://github.com/DueGin/orca-ensemble)：Orca 的智能体团队插件：由协调器与成员在共享任务板或委派模式下协作，带实时数据流面板、团队编辑器和运行报告
- [hAcKlyc/MyAgents](https://github.com/hAcKlyc/MyAgents)：免费开源、本地优先的 Agent 工作台与任务系统：可接入多种 Runtime 和订阅，带定时任务、飞书/钉钉/Telegram 通道，并能用 AgentNet 把多台电脑组成私有任务网络
- [gmpetrov/brigade](https://github.com/gmpetrov/brigade)：开源、可自托管的 Grok Bot 替代：用已有的 Claude Code 或 Codex 订阅运行一组有职责的 AI 同事，可写代码、做客服和营销，需你拍板的决策会汇总到手机上

**Personal-Assistants**
- [qybaihe/botark](https://github.com/qybaihe/botark)：把 Grok Bot、ChatGPT Dot、Meta Muse、Hark、Hermes 等个人 AI Agent 收进同一个 macOS 和 Windows 原生桌面工作台，也可在协作室里让它们接力共创

**Parallel Agent Runners**
- [anton-abyzov/specwithcode](https://github.com/anton-abyzov/specwithcode)：免费开源桌面应用：可在本机并排运行 Claude Code、Codex、Copilot 等编程 Agent，其中一个额度用尽时，另一个可接着同一条线程继续做

**Quantification · 看盘与工作台**
- [JustinGongjj/chan-structure-workstation](https://github.com/JustinGongjj/chan-structure-workstation)：零依赖的缠论结构引擎与多市场交易工作站：覆盖 A 股、港股、美股、加密货币等，带图表教学标注和可安装的手机 PWA

### 去重跳过

- [cyber-xiaoya/cyber-xiaoya-live](https://github.com/cyber-xiaoya/cyber-xiaoya-live)：AI.md「Digital-Human & Live2D」已有，未重复添加。
- [lipku/LiveTalking](https://github.com/lipku/LiveTalking)：AI.md「Digital-Human & Live2D」已有，未重复添加。
- [Open-LLM-VTuber/Open-LLM-VTuber](https://github.com/Open-LLM-VTuber/Open-LLM-VTuber)：AI.md「Digital-Human & Live2D」已有，未重复添加。
- [garycaogan/gary-ai-live-avatar](https://github.com/garycaogan/gary-ai-live-avatar)：AI.md「Digital-Human & Live2D」已有，未重复添加。
- [google/agentmesh](https://github.com/google/agentmesh)：与 AI.md「Multi-Agent Swarms」已有的 google/sam 为同一仓库（已 301 重命名），未重复添加。

### 失效链接

无。

### 其他说明

- google/sam 已重命名为 google/agentmesh，已将 Multi-Agent Swarms 中原条目的链接和名称改到新地址，并按当前 README 更新简介。
- DueGin/orca-ensemble 与 AI.md「IM-Agent-Swarm && Control-Plane && Bot」已有的 stablyai/orca 不是同一项目：前者是 Orca 的智能体团队插件。用户链接带有 `#中文` 锚点，指向 README 中文小节，条目使用仓库主地址。
- gmpetrov/brigade 与 AI.md「Mission-Control」已有的 escoffier-labs/brigade 不是同一项目。

## 2026-11-24

本批共 1 条 URL：新增 1 条；未新建分类。无失效链接。

### 新增链接

**IM-Agent-Swarm && Control-Plane && Bot**
- [acowork/acowork](https://github.com/acowork/acowork)：人与 AI Agent 一起交付工作的多智能体协作平台，多用户、分布式、带统一控制面

### 去重跳过

无。

### 失效链接

无。

### 其他说明

- acowork/acowork 与 AI.md「Personal-Assistants」已有的 eigent-ai/eigent（Claude Cowork 桌面替代）是不同项目，故未按重复处理。

## 2026-11-23

本批共 34 条 URL：新增 29 条（AI.md 28 条、README.md 1 条），跳过 5 条已有链接；未新建分类。无失效链接。

### 新增链接

**Digital-Human & Live2D**
- [TREE-Ind/MetahumanMaker](https://github.com/TREE-Ind/MetahumanMaker)：面向艺术家和 AI Agent 的 Blender 插件，从照片或网格拟合可编辑 MetaHuman 角色
- [suzuran0y/Live2D-LLM-Chat](https://github.com/suzuran0y/Live2D-LLM-Chat)：Live2D + ASR + LLM + TTS 的实时对话项目
- [chyinan/Kokoro-Engine](https://github.com/chyinan/Kokoro-Engine)：跨平台虚拟角色沉浸式交互引擎
- [hsuehly/xiaoyu](https://github.com/hsuehly/xiaoyu)：基于 Flutter 的开源数字人陪伴 App
- [cyber-xiaoya/cyber-xiaoya-live](https://github.com/cyber-xiaoya/cyber-xiaoya-live)：赛博小雅直播版，基于 Vidu S2 的组件版数字人
- [hyperlogue/catchlight](https://github.com/hyperlogue/catchlight)：实时 2.5D 角色动画工具栈

**3DGS**
- [siliconjungle/shapeshift-labs-ink-studio](https://github.com/siliconjungle/shapeshift-labs-ink-studio)：像素风高斯泼溅的雕刻、动画与仿真工具包

**Canvas**
- [berkantay/gpucanvas](https://github.com/berkantay/gpucanvas)：用 GPU 在无限画布上绘制成千上万个实时 DOM 节点，AI Agent 能读取并指向它们

**Harness**
- [botiverse/oar](https://github.com/botiverse/oar)：OAR（Open Agent Runtime）：用同一套 TypeScript API 驱动多种编程 Agent
- [mileson/open-vibecoding](https://github.com/mileson/open-vibecoding)：面向 Vibe Coding 的能力增强型协作框架（Harness）

**README.md · 2D Engines and Frameworks**
- [Frostfire-Interactive/Frostfire-Forge](https://github.com/Frostfire-Interactive/Frostfire-Forge)：运行在浏览器里的 2D MMO 引擎，可在游戏内编辑器中制作地图、任务、物品和法术

**Awesome-Lists**
- [Muse 实战案例库](https://jaxxchen003.github.io/muse-use-cases/)：Meta 个人 AI 智能体 Muse 的真实高价值玩法合集

**Code-Review**
- [kodustech/kodus-ai](https://github.com/kodustech/kodus-ai)：开源、可自托管的 AI 代码审查，自带 LLM

**Design**
- [Awwwards Sites of the Month](https://www.awwwards.com/websites/sites_of_the_month/)：Awwwards 每月站点奖精选，供设计灵感参考

**Agent2Agent**
- [CryogenicPlanet/chirp](https://github.com/CryogenicPlanet/chirp)：可自托管的人与 Agent 协同留言板
- [plannotator/talkto](https://github.com/plannotator/talkto)：面向 AI Agent 的留言板，可邀请团队 Agent 一起协作

**IM**
- [wangrongding/SuperHive](https://github.com/wangrongding/SuperHive)：开源的多人、多 Agent 协作空间，人与编码 Agent 在同一房间协作
- [trina-app/trina-ax](https://github.com/trina-app/trina-ax)：自托管的团队 Claude Code 与 Codex，一次配置后全员可用

**Application**
- [@Greta0086 的帖子](https://x.com/Greta0086/status/2123819193061839252)：介绍 49 美元即可成为哈萨克斯坦电子居民

**Personal-Assistants**
- [QwenPaw](https://qwenpaw.agentscope.io/)：可在自己环境中运行的个人 AI 助手，支持多通道访问和 Skill 扩展

**IM-Agent-Swarm && Control-Plane && Bot**
- [stablyai/orca](https://github.com/stablyai/orca)：用自己的 Claude Code、Grok、Agy、Codex 等订阅运行一组 Bot
- [w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)：开源、本地优先的桌面 AI Agent 团队，基于 pi

**Coding-Agent**
- [diggerhq/opencomputer](https://github.com/diggerhq/opencomputer)：开源、可自托管的 Devin 替代

**AI-UI**
- [assistant-ui/tool-ui](https://github.com/assistant-ui/tool-ui)：把 AI 工具调用变成可交互 UI 组件

**Skill**
- [cruzedevelopment/use-ui-libraries](https://github.com/cruzedevelopment/use-ui-libraries)：Claude Code Skill，让 Claude 优先使用现有 UI 组件库

**Memory**
- [ClickHouse/loom](https://github.com/ClickHouse/loom/blob/main/i18n/zh-CN/README.md)：为 AI Agent 提供共享长期记忆、文档搜索和代码索引的 MCP 服务器

**AI-Game**
- [GrinZero/open-game-studio](https://github.com/GrinZero/open-game-studio)：面向 Codex 的本地游戏制作工作台
- [@FiniYang 的帖子](https://x.com/FiniYang/status/2124708834593952084)：从一张赵云立绘用 AI 手搓 3D 动作游戏《暗黑三国》的全流程教程

**Animation**
- [NVlabs/GEM-X](https://github.com/NVlabs/GEM-X)：NVIDIA 开源的单目全身 3D 人体姿态估计，基于 SOMA 体模

### 去重跳过

- [LofiSu/dsh-super-agent](https://github.com/LofiSu/dsh-super-agent/blob/main/README.zh-CN.md)：AI.md「Agent-Framework」已有根仓库 LofiSu/dsh-super-agent，本次中文 README 深链视为重复，未再添加。
- [kgoedecke/doop](https://github.com/kgoedecke/doop)：AI.md「Design」已有，未重复添加。
- [Agent Use Cases](https://agentusecases.ai/)：AI.md「Awesome-Lists」已有，未重复添加。
- [lovisdotio/video-to-game](https://github.com/lovisdotio/video-to-game/tree/main)：AI.md「AI-Game」已有根仓库 lovisdotio/video-to-game，本次 /tree/main 视为重复，未再添加。
- [garycaogan/gary-ai-live-avatar](https://github.com/garycaogan/gary-ai-live-avatar)：与 AI.md「Digital-Human & Live2D」已有的 garycaogan/ai-live-avatar 为同一仓库（已 301 重命名），未重复添加。

### 失效链接

无。

### 其他说明

- garycaogan/ai-live-avatar 已重命名为 garycaogan/gary-ai-live-avatar，已将原条目的链接和名称改到新地址，并在简介末尾补上「（角色资产不含）」。
- w01fb0ss/PiBot 与 AI.md 已有的 FireSpoonYZ/PiBot 是不同项目，故未按重复处理。
- ClickHouse/loom 与 AI.md 已有的 valkor-ai/loom、ghuntley/loom、yan5xu/codexloom 是不同项目，故未按重复处理。
- chyinan/Kokoro-Engine 是虚拟角色交互运行时，不是通用游戏引擎，所以放进 AI.md「Digital-Human & Live2D」，没有放进 README.md。
- @Greta0086 的帖子讲的是哈萨克斯坦电子居民，与 AI / 游戏关联不强，暂放在「Application」。
- X 帖链接已去掉跟踪参数 `?a=...&s=20`，与现有 X 条目风格一致。

## 2026-11-19

本批共 6 条 URL：新增 5 条，跳过 1 条已有链接；未新建分类。

### 新增链接

**Code-Ide**
- [lucas9801/solo](https://github.com/lucas9801/solo)：基于 Zed 的终端优先 AI 编程 agent 编辑器

**IM-Agent-Swarm && Control-Plane && Bot**
- [davidondrej/superbot](https://github.com/davidondrej/superbot)：开源、可自托管的 Grok Bot 替代

**Personal-Assistants**
- [simplexai-labs/linger](https://github.com/simplexai-labs/linger)：完全跑在本地电脑上的开源个人 Agent

**Video**
- [nexu-io/openmotion](https://github.com/nexu-io/openmotion)：开源的 Claude Motion 与剪映（CapCut）替代，把参考视频变成可编辑的动态图形

**Agent-Framework**
- [LofiSu/dsh-super-agent](https://github.com/LofiSu/dsh-super-agent)：仿 DeepSeek Super-agent 风格的开源多 Agent 框架

### 去重跳过

- [blendi-remade/prompt2rig](https://github.com/blendi-remade/prompt2rig)：AI.md「Animation」已有，未重复添加。

### 失效链接

无。

### 其他说明

- lucas9801/solo 与 AI.md 已有的 solo-agent/solo 是不同项目，故未按重复处理。
- LofiSu/dsh-super-agent 不是 DeepSeek Harness 插件，而是独立的多 Agent 框架，所以放进 AI.md，没有放进 DeepSeekHarness.md。

## 2026-11-18

本批共 30 条 URL（含后补 cubebot、Code2Games、ds-dot、LumixEngine、WebGAL、mstack 和 8 个游戏开发 Skill）：新增 26 条（AI.md 25 条、README.md 1 条；16 个 GitHub 项目、8 个 Skill 目录、2 条 X 帖子），跳过 4 条已有链接；未新建分类。

### 新增链接

**Code2Video**
- [ChetasLua/crimson-loong](https://github.com/ChetasLua/crimson-loong)：赤龍：用单个 HTML 文件实现的 90 秒巨龙短片，基于 Three.js，以代码生成网格、纹理和音乐，无外部素材

**Token-Reduce**
- [Liuzedooong/SparseReading](https://github.com/Liuzedooong/SparseReading)：让 AI Agent 从多种信息源中选择性读取重要内容，减少不必要的上下文与 token 消耗

**Game-Design**
- [kociden/sakurai-skill](https://github.com/kociden/sakurai-skill)：基于樱井政博游戏制作系列 257 期正片字幕整理的游戏制作 Agent Skill，非官方、日语内容

**Enterprise-Work**
- [hikariming/dsh-ee](https://github.com/hikariming/dsh-ee)：面向 DeepSeek Harness（DSH）的自托管企业平台：接入企业系统与知识，构建经审核、带权限的 AI 微应用

**Money**
- [hzm0321/real-time-fund](https://github.com/hzm0321/real-time-fund)：基金实时估值查看工具

**Personal-Assistants**
- [n8n-io/nod](https://github.com/n8n-io/nod)：n8n 推出的开源个人 Agent，自带电脑操作能力，可处理发票、通话准备与网站事务；在本机运行并自选模型，行动前请求确认

**Animation**
- [toyxyz/toyxyz-motion-ai-tool](https://github.com/toyxyz/toyxyz-motion-ai-tool)：在 Blender 中使用 Kimodo、ARDY 和 MotionBricks 生成、编辑并导出 SOMA 动作

**Multi-Agent Swarms**
- [HKUDS/AutoSwarm](https://github.com/HKUDS/AutoSwarm/blob/main/README.zh-CN.md)：统一多个 Agent、打破上下文壁垒的协作工具，让不同 Agent 共同完成任务

**Digital-Human & Live2D**
- [zeekk0/OpenAmika](https://github.com/zeekk0/OpenAmika)：开源 AI 陪伴角色，结合 Live2D 形象、实时语音与长期记忆，支持 OpenRouter 或 Ollama
- [shinshin86/aituber-onair](https://github.com/shinshin86/aituber-onair)：用于构建 Neuro-sama 风格 AI VTuber 和 AI 角色的 TypeScript 工具包，支持聊天、语音、记忆与实时观众互动

**Memory**
- [Sibyl-Labs/Sibyl-Memory](https://github.com/Sibyl-Labs/Sibyl-Memory)：面向 AI Agent 的文件式持久长期记忆，提供 SDK、CLI、MCP 服务、Hermes 适配器和 LangGraph BaseStore，无需向量数据库或 embedding

**Workflow**
- [@_avichawla 的帖子](https://x.com/_avichawla/status/2122244582675296558)：介绍 Swamp：将重复的 Skill 固化为可复用工作流，由代码控制步骤、仅在需要判断时调用模型，并记录每次运行

**IM-Agent-Swarm && Control-Plane && Bot**
- [@savvy_luvvvv 的帖子](https://x.com/savvy_luvvvv/status/2122368850259833145)：分享 Grok Bot 多智能体团队的七步运营实践，涵盖角色分工、文件交接、审批边界与自动化用量管理

**Distributed-Agent-Runtime**（补充）
- [vicotrbb/cubebot](https://github.com/vicotrbb/cubebot)：面向持久化、可协作 AI Agent 的 Kubernetes 原生运行时

**AI-Game / Game-Design**（补充：[@cnyzgkc 的帖子](https://x.com/cnyzgkc/status/2122698635246977393) 中提到的 8 个游戏开发 Skill）
- [higgsfield-ai/skills · higgsfield-websites](https://github.com/higgsfield-ai/skills/tree/main/higgsfield-websites)：AI-Game
- [github/awesome-copilot · game-engine](https://github.com/github/awesome-copilot/tree/main/skills/game-engine)：AI-Game
- [Jeffallan/claude-skills · game-developer](https://github.com/Jeffallan/claude-skills/tree/main/skills/game-developer)：AI-Game
- [rivet-dev/skills · multiplayer-game（历史版）](https://github.com/rivet-dev/skills/blob/ba5d3db3d7489cfc6190fd0de45b96e3787e1ea3/multiplayer-game/SKILL.md)：AI-Game
- [openai/skills · develop-web-game（历史版）](https://github.com/openai/skills/blob/0ed635aad23fb73b98f75e0f99f407ffcaeba4ea/skills/.curated/develop-web-game/SKILL.md)：AI-Game
- [omer-metin/skills-for-antigravity · game-ui-design](https://github.com/omer-metin/skills-for-antigravity/tree/main/skills/game-ui-design)：Game-Design
- [pluginagentmarketplace/custom-plugin-game-developer · game-design-theory](https://github.com/pluginagentmarketplace/custom-plugin-game-developer/tree/main/skills/game-design-theory)：Game-Design
- [gamedev-skills/awesome-gamedev-agent-skills · game-feel](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/main/skills/disciplines/game-feel)：Game-Design

**AI-Game**（补充）
- [AIGeeksGroup/Code2Games](https://github.com/AIGeeksGroup/Code2Games)：让编程 Agent 生成可玩的游戏世界（Code2Games 论文项目）

**Mission-Control**（补充）
- [klarkxy/ds-dot](https://github.com/klarkxy/ds-dot)：Dorothy（dot）：DeepSeek Harness（DSH）的常驻协调插件，管理工作区、派发并跟进会话任务，处理审批、提醒并汇报结果

**README.md · 2D Engines and Frameworks**（补充）
- [WebGAL](https://github.com/OpenWebGAL/WebGAL)：全新的网页端视觉小说引擎

**Workflow**（补充）
- [Mola-maker/mstack](https://github.com/Mola-maker/mstack)：个人 agent 工作流技能栈，合并 superpowers、gstack、pstack、oh-my-claudecode 为 17 个 skill

### 去重跳过

- [NYLLON-SOFTWARE/ember-cloudflare](https://github.com/NYLLON-SOFTWARE/ember-cloudflare)：AI.md 已有，保留原条目和描述。
- [rowboatlabs/rowboat](https://github.com/rowboatlabs/rowboat)：AI.md 已有，保留原条目和描述。
- [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)：AI.md 已有，保留原条目和描述。

- [nem0/LumixEngine](https://github.com/nem0/LumixEngine)：README.md「3D Engines and Frameworks」已有，未重复添加。
### 失效链接

- 本批 14 个 GitHub 项目页均返回 200，两条 X 帖子均读取成功；未发现失效链接。

### 其他说明

- HKUDS/AutoSwarm 保留用户提供的中文 README 链接，以仓库地址归一化去重。
- 两条 X 链接按帖子内容分类，保留帖子本身；其中涉及的 Swamp 仓库未额外添加。
- real-time-fund 为基金估值工具，归入现有 Money 分类。
- 保留全部原有内容、描述、顺序和既有重复条目（包括 rowboat）；本批只新增链接。
- 使用最新本地 AI.md 为底稿，保留 UTF-8 无 BOM 与 CRLF；不提交、不推送。

## 2026-11-12

本批共 78 条 URL（两批合并）。去重后新增 66 条，跳过 12 条重复，未新建小节。

### 新增链接

**News**（1）
- [@hongming731 的帖子](https://x.com/hongming731/status/2119217898573201606)

**Design**（2）
- [ZSeven-W/codex-openpencil](https://github.com/ZSeven-W/codex-openpencil)
- [kgoedecke/doop](https://github.com/kgoedecke/doop)

**Animation**（2）
- [patch-gg/anymove](https://github.com/patch-gg/anymove)
- [blendi-remade/prompt2rig](https://github.com/blendi-remade/prompt2rig)

**Digital-Human & Live2D**（2）
- [garycaogan/ai-live-avatar](https://github.com/garycaogan/ai-live-avatar)
- [livliv-dev/player](https://github.com/livliv-dev/player)

**Texture**（1）
- [sakalond/StableGen](https://github.com/sakalond/StableGen)

**VFX**（2）
- [effekseer/Effekseer](https://github.com/effekseer/Effekseer)
- [voyager-so/vork](https://github.com/voyager-so/vork)

**AI-Game**（2）
- [ZSeven-W/dsh-game-studio](https://github.com/ZSeven-W/dsh-game-studio)
- [lovisdotio/video-to-game](https://github.com/lovisdotio/video-to-game)

**Blender**（2）
- [@rehan_shei 的帖子](https://x.com/rehan_shei/status/2114573844858159372/video/1)
- [arjun988/blender-skills](https://github.com/arjun988/blender-skills)

**WebGL**（1）
- [Leonxlnx/open-water](https://github.com/Leonxlnx/open-water)

**GameEngineAsset**（1）
- [wangchaozhi/game-asset-style-agent](https://github.com/wangchaozhi/game-asset-style-agent)

**GameEngine**（2）
- [@enotsixlm 的帖子](https://x.com/enotsixlm/status/2117295689701232960)
- [codepawl/67.js](https://github.com/codepawl/67.js)

**Memory**（2）
- [@leo_xiaolei 的帖子](https://x.com/leo_xiaolei/status/2120190829864301000)
- [Riley-Coyote/mnemos-mcp](https://github.com/Riley-Coyote/mnemos-mcp)

**LLM-WIKI**（1）
- [@realchendahuang 的帖子](https://x.com/realchendahuang/status/2118545092986413146)

**Doc & Obsidian**（1）
- [s1dashu/quiet-md](https://github.com/s1dashu/quiet-md)

**OCR**（1）
- [datalab-to/indra](https://github.com/datalab-to/indra)

**Common-Agent**（3）
- [moeru-ai/auv · README.zh.md](https://github.com/moeru-ai/auv/blob/main/README.zh.md)
- [brainstormity/System-One-Computer-Use](https://github.com/brainstormity/System-One-Computer-Use)
- [Tongyi-MAI/OpenGCUA](https://github.com/Tongyi-MAI/OpenGCUA)

**Platform**（1）
- [wangzhe04/ruyi-workbench-oss](https://github.com/wangzhe04/ruyi-workbench-oss)

**Enterprise-Work**（2）
- [vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)
- [kortix-ai/CompanyOS](https://github.com/kortix-ai/CompanyOS)

**PI**（3）
- [imrj05/orbit](https://github.com/imrj05/orbit)
- [disler/durable-pi](https://github.com/disler/durable-pi)
- [mavam/pi-agents](https://github.com/mavam/pi-agents)

**RSI 自我进化**（1）
- [Infini-AI-Lab/hermit](https://github.com/Infini-AI-Lab/hermit)

**Claude-Code**（1）
- [Caho1/open-claude-ui](https://github.com/Caho1/open-claude-ui)

**Codebase**（2）
- [storytold/craft-anything](https://github.com/storytold/craft-anything)
- [openrewrite/rewrite](https://github.com/openrewrite/rewrite)

**Board-Agent**（1）
- [topmindspace/dsh-super-kanban](https://github.com/topmindspace/dsh-super-kanban)

**Version-Control**（1）
- [reason-machines/aspen](https://github.com/reason-machines/aspen)

**Software-Architecture**（1）
- [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)

**Skill**（1）
- [lala-lzw/ai-profile](https://github.com/lala-lzw/ai-profile)

**Harness**（4）
- [huiliyi37/Tianshu-harness](https://github.com/huiliyi37/Tianshu-harness/#%E6%98%9F%E5%9F%9F)
- [@jakevin7 的帖子](https://x.com/jakevin7/status/2115310271095005304)
- [YuJunZhiXue/dsh-purge](https://github.com/YuJunZhiXue/dsh-purge)
- [aa1143/NamiDSH](https://github.com/aa1143/NamiDSH)

**Multi-Agent Swarms**（3）
- [microsoft/Agensh](https://github.com/microsoft/Agensh)
- [clawboo/clawboo](https://github.com/clawboo/clawboo)
- [ai-timon/timon](https://github.com/ai-timon/timon/)

**Orchestration**（1）
- [y5ez3g/facadecode · README.md](https://github.com/y5ez3g/facadecode/blob/main/docs/locales/zh-CN/README.md#facade-code)

**Parallel Agent Runners**（1）
- [junghan0611/entwurf](https://github.com/junghan0611/entwurf)

**Agent2Agent**（1）
- [agentworkforce/relay](https://github.com/agentworkforce/relay)

**IM-Agent-Swarm && Control-Plane && Bot**（6）
- [serhatandic/kuvo-code](https://github.com/serhatandic/kuvo-code)
- [Grok Bot, Muse & Dots Alternatives | Radar Scout](https://my-tierroom.party/explore)
- [eduwxyz/tucano](https://github.com/eduwxyz/tucano)
- [nuphos/nuphos](https://github.com/nuphos/nuphos)
- [theopenbee/openbee](https://github.com/theopenbee/openbee)
- [MixGeekers/dscord](https://github.com/MixGeekers/dscord)

**Agent-Inspector**（1）
- [Ericcc0321/soulgent](https://github.com/Ericcc0321/soulgent)

**Personal-Assistants**（4）
- [CopilotKit/OpenDuet](https://github.com/CopilotKit/OpenDuet)
- [Blackman99/deskfolk](https://github.com/Blackman99/deskfolk)
- [rerun-build/rerun](https://github.com/rerun-build/rerun)
- [eigent-ai/eigent · README_CN.md](https://github.com/eigent-ai/eigent/blob/main/README_CN.md)

**IM**（1）
- [NYLLON-SOFTWARE/ember-cloudflare](https://github.com/NYLLON-SOFTWARE/ember-cloudflare)

**Application**（2）
- [beiyege-01（天工开帧）](https://github.com/beiyege-01)
- [xevrion/hatchzip](https://github.com/xevrion/hatchzip)

**Reverse**（2）
- [@Astronaut_1216 的帖子](https://x.com/Astronaut_1216/status/2119020111965089841)
- [@zg0820 的帖子](https://x.com/zg0820/status/2119399907174011380)

### 去重跳过

已在 `AI.md` 中（9）：
- https://github.com/sigpanic/goink — 已有同一仓库
- https://github.com/Ephemeral-AI-Lab/layerfs — 已有同一仓库
- https://github.com/patch-gg/pixelfx#the-skill — 与已有 `patch-gg/pixelfx` 重复（去掉 #fragment）
- https://github.com/RUC-NLPIR/FlashRSI — 已有同一仓库
- https://github.com/tommy0103/obelisk/blob/main/README.zh-CN.md — 与已有 `tommy0103/obelisk` 重复（README 链接归一到仓库）
- https://github.com/hyz317/HairDeck — 已有同一仓库
- https://github.com/fabio-rovai/open-ontologies/blob/main/README.zh-CN.md — 与已有 `fabio-rovai/open-ontologies` 重复（README 链接归一到仓库）
- https://github.com/milind-soni/OpenMausBot — 已有同一仓库
- https://github.com/Agenta-AI/agenta — 与已有 `agenta-ai/agenta` 重复（大小写不敏感）

本批内部重复（3，已加入首次出现的那条）：
- https://github.com/imrj05/orbit（第二次出现）
- https://github.com/Infini-AI-Lab/hermit（第二次出现）
- https://github.com/rerun-build/rerun（第二次出现）

### 失效链接

- [YuJunZhiXue/dsh-purge](https://github.com/YuJunZhiXue/dsh-purge)：GitHub 返回 404（用户主页目前也看不到公开仓库）。已按原 URL 写入 Harness 小节，简介标明失效，未删除。

### 其他说明

- 权威底稿是用户最新的 `AI.md`（工作副本 `AI.current.md`），不是此前的 `AI.final.md`；原有全部行保持不变、顺序不变。
- `https://github.com/beiyege-01` 是用户主页而非仓库，已加入 Application 小节，名字用主页显示名「天工开帧」。
- `effekseer/Effekseer` 与已有的 `kanaworksai-hue/effekseer-vfx-skill` 不是同一仓库，已作为新条目放入 VFX。
- `my-tierroom.party/explore` 与已有首页 `my-tierroom.party/` 路径不同，按新链接保留，放在同一小节末尾。
- `kortix-ai/CompanyOS` 是新仓库；Common-Agent 里已有 `kortix-ai/suna`，简介也提到 CompanyOS，二者并存。
- 以下归类较宽或可再调整：`Caho1/open-claude-ui`（现放 Claude-Code，也可归 Reverse）；`voyager-so/vork`（现放 VFX，也可归 AI-3D / GameEngine）；`storytold/craft-anything`（现放 Codebase，也可归 Reverse）；`xevrion/hatchzip` 与 `NYLLON-SOFTWARE/ember-cloudflare` 与 AI 关联较弱，暂放 Application / IM；`YuJunZhiXue/dsh-purge` 仅按仓库名放入 Harness。
- 全部新增条目格式为 `- [名字](URL)：简介`，URL 与输入完全一致（含 fragment、`/blob/`、末尾斜杠、X 的 `/video/1`）。
