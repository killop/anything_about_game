# Changelog

## 2026-12-15

本批用户发来 1 条 URL：新增 1 条（README.md「Animation」下的「Animation-Controller」）。去重跳过 0 条。无失效链接。随后用户又发来 1 条 URL：新增 1 条（README.md「Modeling」下的「Hair」）。去重跳过 0 条。无失效链接。随后用户要求把 wangrongding/SuperHive 挪到「IM-Agent-Swarm && Control-Plane && Bot」下面。它原先在 AI.md「IM」，已移到该节末尾，不另计为新增。随后用户又发来 1 条 URL：roeehrl/hopsesh 新增 1 条（AI.md「Agent-HandOff」）。随后用户又发来 1 条 URL：maxliebscher/weedsjs 新增 1 条（README.md「Scenes」下的「Tree/Vegetation/Grass」）。随后用户又发来 19 条 URL：新增 16 条（AI.md 14 条、README.md 2 条）；去重跳过 2 条；另有 1 条（@longhaiqwe123 的育儿帖子）与游戏、AI、量化都不相关，三个笔记文件中都没有合适的已有分类，未收录，待用户决定。随后用户又发来 1 条 URL：atemoyacode-sudo/i-See-through 新增 1 条（AI.md「Spine-Animation」）。随后用户又发来 1 条 URL：vonzoxo/pandeer-chan-live2d-studio 新增 1 条（AI.md「Spine-Animation」）。随后用户又发来 7 条 URL：新增 7 条（AI.md 7 条：wrong-nebula 的 sculta、hullyeah、bonedry、jolteon、rootcause 5 条放在「AI-3D」，Kordi-AI/Kordi 放在「IM-Agent-Swarm && Control-Plane && Bot」，rotejin/Keshin2D 放在「Spine-Animation」）；去重跳过 0 条。随后用户又发来 1 条 URL：danieldaeschle/rusty-teams 新增 1 条（AI.md「IM」）；去重跳过 0 条。随后用户又发来 1 条 URL：hirak99/pi-arnab-extensions 新增 1 条（AI.md「PI」）；去重跳过 0 条。

相对当前 HEAD（7b0efbe，2026-12-04 15:09，Asia/Shanghai，Merge pull request #55 from seraseraqqq/add-vfxsmith-2d-vfx）本次写入后未提交的是 AI.md、CHANGELOG.md、README.md、Quantification。

### 新增链接

**Animation-Controller**
- [GameFXAI/reverse-animate-anything](https://github.com/GameFXAI/reverse-animate-anything)：把任意已绑定骨骼的 3D 角色或生物的动画重定向到 AI 生成的 3D 模型的引擎与命令行工具：自动检测 Unity Humanoid、UE5、VRM、Mixamo、ActorCore 等目标骨骼预设，标定 T 姿势，带脚部接触检测、双骨腿部 IK 与地面钳制；可为未绑定的 AI 生物网格重建 123 骨骨架并转移蒙皮权重，提供量化基准和单片段校验，无损导出带动画的 GLB；另有实验性的视频动作匹配流程（供编程 Agent 对照参考视频修正动作）和只读 MCP 服务器

**Hair**
- [vibegameengine/mesh-2-hair](https://github.com/vibegameengine/mesh-2-hair)：mesh-2-hair：在浏览器中用 WebGPU 把单个网格的 .GLB 角色半身像（Tripo、Meshy、Rodin、ZBrush 等雕刻或 AI 生成、皮肤以绿幕色标记）转换为可用于生产的 3D 头发与面部毛发 groom：按绿幕皮肤遮罩分离头发区域并去除绿溢色，重建封闭的头皮与被胡须遮住的上唇、下颌轮廓；生成头皮头发、胡子、络腮胡、胡茬和眉毛五个区域的发丝曲线；提供 7 种 Blender 风格的实时发丝曲线雕刻笔刷和 60 Hz 的 Chaos/Niagara FTL-XPBD 发丝物理；导出符合 UE5 Groom 导入规范与 MetaHuman 的二进制 Ogawa Alembic (.abc)，以及 OBJ 折线、JSON 曲线和 GLB；另有无界面 SDK；MIT 许可

**Agent-HandOff**
- [roeehrl/hopsesh](https://github.com/roeehrl/hopsesh)：把 Claude Code、Codex 或 OpenCode 会话搬到另一台电脑、换另一个智能体继续，或者交给云端，之后再带回来；会列出所有机器上各智能体的会话，迁移时处理好仓库、worktree 和路径，并事先展示哪些内容会带过去

**Tree/Vegetation/Grass**
- [maxliebscher/weedsjs](https://github.com/maxliebscher/weedsjs)：面向 Three.js（WebGPU 与 WebGL 2）的程序化植被库：根据种子和描述地形的函数，用 JavaScript 生成草地、作物、藤蔓、花园与林地的植物几何和材质贴图；几何 API 可在浏览器、worker 或 Node.js 中运行，光照、阴影、雾和风由场景提供；近处植物显示单颗谷粒、花瓣和浆果，远处田野改用更简单的形状并在移动时复用实例缓冲；植物库含 82 个条目、20 个生物群系和 17 个可交互栖息地；MIT 许可

**Spine-Animation**
- [lobehub/lobehub-live2d-studio](https://github.com/lobehub/lobehub-live2d-studio)：LobeHub Live2D Studio：上传一张角色立绘，在浏览器里自动拆件、为每个部件生成网格并绑定，变成会呼吸、眨眼、转头、摆动头发的 Live2D 风格角色；只用 WebGL2，不依赖 Cubism SDK、后端或密钥，处理都在浏览器内完成；面部绑定含分层眼睛、闭眼/笑眼/星星眼、五种口型和八种表情，发束用弹簧链，裙摆、飘带等各有物理；可导入 PNG 图层或 ZIP，导出绑定 JSON 和部件 PNG 包；可选附带用 Nano Banana 3 拆图层的工作流和 Skill
- [sa2kiryo/Keshin2D-Unlimited](https://github.com/sa2kiryo/Keshin2D-Unlimited)：Keshin2D Unlimited：在浏览器中运行的 2D 全身虚拟形象，基于 rotejin/Keshin2D，把全身模型和轻柔的动作作为标准；用 WebGL2 对分好部件的图做网格变形，逐帧绘制脸的朝向、视线、眨眼、表情、口型和头发饰品的摆动，可用鼠标、Web 摄像头或自动表演驱动，支持麦克风口型（按元音变换口形）并以透明背景输出到 OBS 浏览器源；可用一张角色图配合图像生成（Codex CLI 等）和附带工具制作自己的模型；只需 Python 与浏览器，程序为 MIT 许可
- [KAL0st/vts-texture-gradient-studio](https://github.com/KAL0st/vts-texture-gradient-studio)：VTS Texture Gradient Studio：VTube Studio 独立的 Live2D 模型纹理集渐变映射插件（Windows x64，C++20，也兼容 PiyLive 插件系统），为指定 ArtMesh 添加 Photoshop / CSP 风格的渐变映射图层，覆盖保存全分辨率纹理集 PNG 并自动触发 VTube Studio 热读取新纹理；支持多图层叠加、2–8 色标渐变、7 种混合模式、自定义颜色预设和多套纹理集预设，可用全局快捷键或 VTS 内部热键切换纹理集，内置备份与一键还原；MIT 许可
- [getzipzi/zipzi-2d](https://github.com/getzipzi/zipzi-2d/tree/main)：Zipzi 2D：与 AI 一起创作的开源 2D 建模与动画工具，支持 Live2D Cubism 的参数建模和 Spine 的骨骼动画工作流，并提供各自的工作区布局；可视化桌面编辑器与 Python API 相连，用户和 AI 编程 Agent 查看、编辑同一个模型并共享撤销历史；基于 Rust 和 GPUI，支持 macOS 和 Windows，处于早期开发阶段；SDK 为 MIT 许可，编辑器为 GPL-3.0-only
- [jeffstudio-dev/Jeff-live2d](https://github.com/jeffstudio-dev/Jeff-live2d)：Jeff Live 2d：纯 TypeScript 手写的零 SDK WebGL2 二游动态立绘引擎；无需 PSD、Live2D Cubism 或闭源运行时，在浏览器中以 60 FPS 实时驱动 20–25 层的多层立绘，带平滑的丝带流场变形、隔离眨眼、隔离的胸部呼吸和程序化 GPU 光效，可 60 帧所见即所得导出无缝循环视频；附带可复用的跨平台 Agent Skill，用 Nano Banana 3 直出透明图层，并做 3 轮自动质检；MIT 许可
- [mixel-games/mixel-toolbox](https://github.com/mixel-games/mixel-toolbox)：Mixel Toolbox：开源、免 SDK 的 WebGL2 Live2D 角色工坊，在浏览器中把单张二次元立绘做成 60 FPS 的多层 2.5D 虚拟主播；含 6 套 3D 虚拟直播间与 2D×3D 轮廓逆光融合、4 轨 BGM/环境音/TTS 混音台、离线 6DoF ARKit 52 面捕与 FFT 五元音口型、分层 .psd 导出、独立播放器 SDK @mixel/live2d-player 和 AI Agent MCP 自动质检修复；另有 Windows 桌宠 Lite 预览版；MIT 许可
- [flowith-ai/vibe-puppet](https://github.com/flowith-ai/vibe-puppet)：vibe-puppet：一张角色图进去，产出同一个角色的多种形态；用 Nano Banana 3 绘制角色并拆成零件，再由代码驱动，可做成口型跟随声音的虚拟主播、随倾斜闪光的收藏卡、360° 角色世界、带 AI 视频特效的动态漫画、角色当主角的小游戏、2.5D 视差角色官网、动态表情包和由代码渲染的预告片；v4 把绑骨锁定到原图（像素锁定），使静止时绑好的角色就是那张图，并支持角色的第二形态与变身
- [funsanity/Spine-AI-Generator](https://github.com/funsanity/Spine-AI-Generator)：Spine AI Generator：把一张 2D 立绘自动拆成部件、生成骨架并导出成 Spine 工程的本地工具；由视觉模型判断部件与遮挡关系，用 SAM 等做像素级切图，按遮挡关系推断层级，生成骨骼、网格和权重，可用图像生成模型补全被遮挡部分；一键导出 Cocos、Unity、LayaAir、Phaser、PixiJS 与 Spine 编辑器各版本的资源，以及可在 Spine 编辑器中继续编辑的 .spine 工程；Apache-2.0 许可

**Digital-Human & Live2D**
- [locraftapp/locavatar](https://github.com/locraftapp/locavatar)：LocAvatar：基于 Vidu S3 与 SenseNova-Realita（H3）的本地实时交互数字人引擎，把语音检测、语音识别、对话生成、语音合成、口型同步视频生成和 2×/4× 超分全部放在单张本地 NVIDIA GPU 上运行；原生提供 Vidu S3 与 SenseNova-Realita V1.0（MiniMax-H3）两套 C++20/CUDA 推理引擎，可实时切换，支持上传任意比例人像，并可接入本地或云端的 OpenAI 兼容大模型

**Memory**
- [MakiLoop/hello-agent-memory](https://github.com/MakiLoop/hello-agent-memory)：系统介绍 Agent 记忆的图解式中英文学习指南（开源技术小书）：从认知科学中的记忆分类讲起，厘清记忆与上下文、RAG 等概念之间的关系；给出由写入器、存储与索引、管理器、检索器四个组件和输入流、维护流、输出流三条数据流组成的通用工程框架，用来拆解 MemGPT / Letta、Mem0、Zep、Claude Code、Hermes Agent 与 ChatGPT 的记忆设计；最后讨论如何评价、如何设计记忆系统；附五个只用 Python 标准库的配套实验

**Version-Control**
- [yizhiyanhua-ai/fireworks-branch-killer · README.zh.md](https://github.com/yizhiyanhua-ai/fireworks-branch-killer/blob/main/README.zh.md)：fireworks-branch-killer（fbk）：零依赖、确定性、Fail-Closed 的 Git Worktree 与 Feature 分支治理引擎，用来清理 AI 编程助手并行任务留下的大量 worktree、已合入的分支和膨胀的本地 refs/remotes；所有扫描与清理都由零依赖 Python 引擎执行，默认只预览，须显式传 --apply 才改动磁盘，删除前备份到恢复区并可一键还原；以 Skill 和 Hook 形式兼容 Claude Code、Codex、Antigravity、DeepSeek Harness、Amy、T3 Code 与 Orca；MIT 许可

**Design**
- [DouyinFE/semi-design · README-zh_CN.md](https://github.com/DouyinFE/semi-design/blob/main/README-zh_CN.md)：Semi Design（Semi UI）：现代、全面、灵活的设计系统和 React UI 库，致力打通 DesignOps 与 DevOps，快速搭建美观的 React 应用；提供 Figma 设计稿转代码插件、设计系统管理工具 Semi DSM 与大量 Design Token，支持 50 多种语言、SSR 与 TypeScript，并易于兼容 Web Components

**Code2Video**
- [@0xMovez 的帖子](https://x.com/0xMovez/status/2131492985753960513/photo/1)：称 OpenAI 设计负责人分享了用 GPT-6.3 Astra 制作超写实动态视频的提示词，建议把它贴进 GPT-6.3 Astra，让它据此搭建一间高级动态影像工作室；配图是署名为 OpenAI 设计负责人 Ian Silber 的研究笔记「GPT-6.3 ASTRA MOTION STUDIO PROMPT」（面向 Codex harness）：让 Codex 中的 GPT-6.3 Astra 担任工作室，按项目规划分镜、渲染视频并审查，附输入、设置、流程、合成规范、验证与交付等约定

**Reverse**
- [erkamyaman/rea-games](https://github.com/erkamyaman/rea-games)：rea-games：面向游戏的逆向与重建项目，与用 Agent 拆解软件的 rea 等同属一个系列；在替换时钟和随机数的条件下运行原游戏，记录每一步的输入、随机数和状态，整理成行为规格 GAME.md，再用任意引擎写出的移植版本逐步比对，确认每个记录状态完全一致且用到的随机数相同，否则指出第一处差异；收录 2048、Chrome 离线小恐龙、Canvas Bird、Blocks（下落方块）等重建，可在浏览器中试玩；MIT 许可

**Tree/Vegetation/Grass**
- [SamG-Coder/ProcThreeTree](https://github.com/SamG-Coder/ProcThreeTree)：TreeGen Studio：为 Unity、Unreal Engine、Godot、Blender 和 Three.js 生成树木网格、LOD 和风力数据的工具；在支持 WebGL2 的浏览器中本地生成几何与贴图，也可离线打开；提供 1,362 个植物预设、54 个场景资产和 25 种岩石，可手绘树枝、用着色器图调整树叶与树皮风格，或用英文描述生成树木；MIT 许可

**Programmer-Common-Tool**
- [LewisOrton/tailremote · README.zh-CN.md](https://github.com/LewisOrton/tailremote/blob/main/docs/i18n/README.zh-CN.md)：TailRemote：0.5 MB 的原生远程桌面宿主端，支持 macOS、Windows 与 Omarchy（Arch Linux · Hyprland），基于 Tailscale；通过 P2P WebRTC 向任意电脑、iPad 或手机浏览器串流最高 120fps 的硬件 HEVC 画面，观看端无需安装客户端，也可切换为局域网 / VPN 模式（兼容 Headscale、NetBird、ZeroTier 或自建 WireGuard）

**Spine-Animation**
- [atemoyacode-sudo/i-See-through](https://github.com/atemoyacode-sudo/i-See-through)：把单张角色立绘拆分成可编辑图层和相对深度图的工具：受 See-through 启发的独立 CPU 实现，用共 191.7 MB 的四个 ONNX 模型预测身体与面部图层、修补被遮挡区域的颜色并估计各部件的相对深度，通过 ONNX Runtime 在本地推理；输出分层 PSD（layers.psd）、RGBA 图层与深度图的 ZIP、JSON 清单等；示例中拆出 19 个可见图层和 19 张深度图；效果最好的是透明背景上的单张正面角色插画；CLI 代码采用 Apache-2.0 许可，模型权重另受上游 Open RAIL++-M 与 Open RAIL-M 使用限制
- [vonzoxo/pandeer-chan-live2d-studio](https://github.com/vonzoxo/pandeer-chan-live2d-studio)：Pandeer-chan Live2D Studio：基于 React 19 + TypeScript + 原生 WebGL2 网格变形 + MediaPipe 纯本地摄像头面捕打造的轻量级 Live2D 虚拟形象交互工作台与 OBS 无背景透明直播源，内置单目录即插即用角色包架构与跨平台 Nano Banana 3 AI 自动拆图 Agent Skill；不依赖 Live2D Cubism SDK 或 Three.js，支持 2.5D 球面透视扭头与发丝物理、12 种动态表情与部位点击、摸头等互动；角色包放入 public/characters/<ID>/ 即可加载，无需修改代码或重新编译，兼容 4 层到 25 张 PNG 的角色；代码采用 AGPL-3.0 许可，原创形象 Pandeer-chan-Q 的美术与图层资产版权归作者所有

**AI-3D**
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)：Sculta：面向 AI Agent 的纯 Rust 无头 3D 多面体建模引擎（原生约 1.7 MB，WASM 约 0.8 MB），提供 CLI、WASM 和 MCP 服务；用单个纯 Rust 二进制替代无头 Blender 的 3D 网格建模、布尔运算与工作室预览流程，采用声明式管道语言 Sculta-Pipe（如 box | bevel | shell | cut）和语义化边/面选择器，默认严格的流形 CSG 布尔、事务式快照，并内置无需 GPU 的工作室渲染器与带尺寸标注的 SVG 技术图纸；可导入导出 .glb、.obj、.stl，并导出 STEP；GPL-3.0-or-later 许可
- [wrong-nebula/hullyeah](https://github.com/wrong-nebula/hullyeah)：Hullyeah（hullyeah-3d）：1.0 MB 原生（903 KB WASM）、纯 Rust、零依赖的无头 3D 扫描、CAD 与机器人网格整理工具，提供 CLI、MCP 和 WASM；把 Tripo、Meshy、Rodin、摄影测量或 Forma CAD 生成的杂乱 .glb、.obj、.stl 网格处理成水密、无自交、落地、经重网格或减面、紧凑 UV 展开、烘焙法线/ORM/反照率贴图、多 LOD、带碰撞体并可用于物理的资产，也可把原始扫描整理后交回 Forma 的 CAD 布尔内核；支持四边形重拓扑、多部件装配整理、精确多面体惯性与 MuJoCo MJCF / URDF / OpenUSD Physics 导出，可导出 .glb、量化 .glb 和 .usdz；MIT 或 Apache-2.0 双许可
- [wrong-nebula/bonedry](https://github.com/wrong-nebula/bonedry)：BoneDry（bonedry-3d）：1.5 MB 原生 / 1.95 MB WASM 的纯 Rust 无头 3D 与 2D 绑骨、运动学、布料与程序化动画引擎，面向 AI Agent、游戏引擎和机器人，提供 CLI、WebAssembly 和 4 工具 MCP 服务；用声明式管道语言 BoneDry-Pipe，支持 MJCF 超集的 3D 与 2D 约束图（闭环连杆、齿轮、活塞、肌腱）、测地体素绑定与 CoR 蒙皮、3D 与 2D XPBD 布料和头发、插槽武器与双手 IK、连续碰撞检测，以及内置无需 GPU 的 8 帧接触表与强化学习遥测 PNG 渲染；MIT 或 Apache-2.0 双许可
- [wrong-nebula/jolteon](https://github.com/wrong-nebula/jolteon)：Jolteon：面向 AI Agent 的无头 Rust 3D 渲染器，CPU 版本约 1 MB 且无依赖，提供 CLI、WASM、MCP 服务，以及可选的 Metal 和 Vulkan GPU 后端；用 6 行的声明式管道语言 Jolteon-Pipe，内置 realtime、fast、pt 三种基于物理的渲染引擎、OpenPBR v1.1.2 着色和 9 项不变量的 --strict 渲染校验；可读取 .glb/.gltf、.obj、.stl、.usda、.hdr 和 .blend；可单独运行，也可与 forma、hullyeah 组合；MIT 许可
- [wrong-nebula/rootcause](https://github.com/wrong-nebula/rootcause)：Rootcause：面向 AI Agent 的无头程序化自然与世界引擎，用一个纯 Rust 二进制（2.2 MB CLI，1.9 MB 零导入 WASM）生成树木、地形、水体、岩石、基于物理的 Hillaire 天空、体积云、CC0 摄影测量 PBR 材质和 15 个生物群系，可通过 CLI、MCP 或声明式管道语言 Rootcause-Pipe 驱动；导出可供 Three.js、Godot 4、Unity、Unreal Engine 5 和 Blender 使用的 .glb、高度场、impostor 和实例文件；每个结果按种子确定，原生与 WASM 输出一致；MIT 许可，附带的扫描 PBR 贴图为 CC0

**IM-Agent-Swarm && Control-Plane && Bot**
- [Kordi-AI/Kordi](https://github.com/Kordi-AI/Kordi)：Kordi：构建 AI 原生超级协作，把所有沟通集中在一处，AI 主动且协作；人和智能体在同一个聊天中，可以在已有上下文的对话里 @ 自己或他人的智能体；Mac 在线时智能体优先在本机运行并使用本机工具和模型登录，离线时由云端运行器在沙箱中接手；协作型智能体关注群组并在帮忙前先询问，个人型智能体可以主动发消息；记忆按类别和卡片整理，Mac 可导入 AGENTS.md 和 CLAUDE.md，智能体可使用 Google Calendar、Gmail、GitHub、Slack 以及 Mac 日历和联系人；每个聊天会生成决定与下一步的摘要，Facilitator 帮助群组就计划达成一致并跟踪提醒；提供 Mac、网页和 iPhone（TestFlight）应用，也可自托管；目前为 beta；MIT 许可

**Spine-Animation**
- [rotejin/Keshin2D](https://github.com/rotejin/Keshin2D)：Keshin2D（化身 2D）：让角色立绘在浏览器里动起来的 2D 虚拟形象，只用一张立绘也能做出自己角色的模型；把拆成部件的角色图用 WebGL2 做网格变形，逐帧绘制头部朝向、视线、眨眼、表情、嘴形，以及头发和饰品的摆动；可用鼠标、摄像头或自动方式操控，有 26 种表情、麦克风口型同步、6 种演出、13 种手势和变身 Q 版，可透明输出到 OBS 浏览器来源，也能用指令让直播画面做动作；从一张立绘出发，可用图像生成（Codex CLI）和附带工具制作新角色；不需要专门的建模软件，运行只需 Python 和浏览器；不是 Live2D 公司的产品，也不能读取 Live2D 模型；MIT 许可

**IM**
- [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams)：Rusty Teams：用 Rust 编写的原生 Microsoft Teams 客户端，可在 Windows、Linux 和 macOS 上运行，无需管理员批准；非官方，与 Microsoft 无关，使用与 Teams 网页版相同的 Web API；可用于公司租户，无需应用注册或管理员同意；支持聊天与频道、消息收发与编辑、一对一和群组通话、加入会议（视频、屏幕共享、实时字幕）、Outlook 日历（可选合并 Google 日历）以及离线全文搜索；内置默认关闭的本地 MCP 服务器，智能体可读取你允许的聊天并提议回复或表情回应，由你发送，智能体不会自行发送，可一键配置 Claude Code、Codex CLI、Copilot CLI、VS Code 和 Cursor，也可从消息工具栏把消息交给编程智能体 CLI；MIT 许可

**PI**
- [hirak99/pi-arnab-extensions](https://github.com/hirak99/pi-arnab-extensions)：pi-arnab-extensions：运行一组各自承担固定职责的 Pi 智能体团队的 Pi 扩展合集；给负责人（lead）一个目标，由它与其他智能体协调，需要决策时再由你介入；消息可以引导正在工作的智能体，也可以让空闲的智能体开始一轮，消息与回复保存在本地，协调不依赖终端或浏览器保持打开；包含 Agentic Team（注册智能体、发现队友，发送私信、线程回复或广播）、Background Jobs（在后台运行命令，不让智能体停在工具调用中）、Watch（外部条件变化时通知智能体）、Compact At（设置上下文压缩目标，未设置前不生效），可选 Team Console（自托管 Web 界面，可聊天、查看工具调用、审核请求，查看任务、监视项与用量）和 Discord Remote（从 Discord 与智能体聊天并引导它们）；原创包 Apache-2.0 许可，修改过的 Discord Remote 分支为 MIT 许可

### 去重跳过

- [haskaomni/koma-rig](https://github.com/haskaomni/koma-rig)：已在 AI.md「Spine-Animation」（sayaka-aiart/Live2D-Parts-Splitter 后）；2026-12-10 已新增。
- [sayaka-aiart/Live2D-Parts-Splitter](https://github.com/sayaka-aiart/Live2D-Parts-Splitter)：已在 AI.md「Spine-Animation」（tsunehimatoi/psd2live 后）；2026-12-10 已新增。

### 其他说明

- GameFXAI/reverse-animate-anything 是 3D 角色与生物动画的骨骼重定向引擎和命令行工具（把已绑定角色的动画迁移到 AI 生成的 3D 模型），属于游戏动画工具，因此放在 README.md「## Animation」下的「#### Animation-Controller」末尾，接在 unity-animation-system 之后、「#### Character-Controller」之前；该节已收录 fengkan/RuntimeRetargeting 和 robotron2084/animation-retargeting 两个重定向工具。AI.md「Animation」里虽有动作重定向相关项目，但那些以 AI 动作生成或视频动作为主，本项目核心是确定性的骨骼重定向，所以不放 AI.md。
- vibegameengine/mesh-2-hair 是在浏览器中把单个网格的 .GLB 角色半身像转换为 3D 头发与面部毛发 groom 的工具，可导出 Alembic 给 Unreal Engine 5 / MetaHuman 和 Blender，属于游戏角色制作与毛发工具，因此放在 README.md「#### Modeling」下的「##### Hair」末尾，接在 Unity-HairFX-Tutorial 之后、「##### Human/Stage」之前；该节已收录 Unity 毛发渲染、hairstudio、fluffy-grooming 等毛发相关条目。它虽然能处理 AI 生成的 GLB 模型，但本身不是 AI 模型，所以不放 AI.md「AI-3D」。
- roeehrl/hopsesh 用于把 Claude Code、Codex 或 OpenCode 会话搬到另一台电脑、换智能体继续或交给云端，用户标注 handoff，因此放在 AI.md「### Agent-HandOff」末尾，接在 zqiren/Orbital 之后、「### Token-Reduce」之前。
- maxliebscher/weedsjs 是面向 Three.js（WebGPU 与 WebGL 2）的程序化植被库，生成草地、作物、藤蔓、花园与林地的植物几何和材质贴图，属于游戏场景与植被生成工具，因此放在 README.md「## Scenes」下的「#### Tree/Vegetation/Grass」末尾，接在 Mithzzx/Project-GrassFlow 之后、「#### Road」之前；该节已收录多种草地着色器、植被渲染与程序化植物生成条目。另一个可选位置是同一「## Scenes」下的「#### Procedurally-Generation」（已收录 planter、hedera、unity-procedural-flower 等程序化植物条目），但本项目以草地与植被为主，所以未放那里。
- 本批 19 条中的 Live2D / Spine 类工具按以往放置习惯放在 AI.md「### Spine-Animation」末尾，依次接在 shinshin86/mesh-avatar-studio 之后：「Digital-Human & Live2D」之前。其中 KAL0st/vts-texture-gradient-studio 是 VTube Studio 的 Live2D 模型纹理渐变插件，本身不含 AI，另一个可选位置是 README.md「## Texture」下的「#### Texture-Tool」；getzipzi/zipzi-2d 是支持 AI Agent 协作的 Live2D / Spine 桌面编辑器，另一个可选位置是 README.md「#### Animation-DCC-Tool」（已收录 spine、live2d 等动画工具）。两者都与 Live2D 相关，所以仍放「Spine-Animation」。
- locraftapp/locavatar 是本地实时交互数字人引擎（Vidu S3 与 SenseNova-Realita H3），放在 AI.md「### Digital-Human & Live2D」末尾；该节已收录 shengshu-ai/Vidu-S3 等实时数字人项目。
- MakiLoop/hello-agent-memory 是 Agent 记忆的学习指南，放在 AI.md「### Memory」末尾。
- yizhiyanhua-ai/fireworks-branch-killer 是面向 AI 编程助手的 Git worktree 与分支治理引擎，放在 AI.md「### Version-Control」末尾；该节已收录面向并行 AI Agent 工作流的 worktree 管理工具 max-sixty/worktrunk。另一个可选位置是 README.md「## Version-Control」。
- DouyinFE/semi-design 是 React 设计系统与 UI 库，放在 AI.md「### Design」末尾；该节已收录 meta/astryx 设计系统和 ant-design/ant-design-pro。它本身不是 AI 项目，另一个可选位置是 README.md「#### UI」，但那里以 Unity UI 框架为主。
- @0xMovez 的帖子（带 /photo/1）介绍用 GPT-6.3 Astra 与 Codex 搭建动态影像工作室、以代码制作动态视频的提示词，放在 AI.md「### Code2Video」末尾；该节已收录用代码生成视频的项目。另一个可选位置是「### Video」。按用户发来的链接保留 /photo/1 后缀，只收录帖子本身。
- erkamyaman/rea-games 是面向游戏的逆向与重建、逐状态验证项目，属于 rea 系列，放在 AI.md「### Reverse」末尾；该节已收录 morluto/rea。另一个可选位置是 README.md「## Archive-GameReverse」，但那里以游戏破解、解包工具为主。
- SamG-Coder/ProcThreeTree（TreeGen Studio）是生成树木网格、LOD 和风力数据的工具，放在 README.md「## Scenes」下的「#### Tree/Vegetation/Grass」末尾，接在 maxliebscher/weedsjs 之后。
- LewisOrton/tailremote 是基于 Tailscale 的远程桌面工具，与 AI 无关，放在 README.md「## Programmer-Common-Tool」末尾，接在 https://www.cger.com/ 之后、「## Package」之前。另一个可选位置是 AI.md「### Agent-Remote」，但那里是远程操控编程 Agent 的工具。
- [@longhaiqwe123 的帖子](https://x.com/longhaiqwe123/status/2132474108181135631)：X 文章《万字长文，讲透提高孩子考试成绩的第一性原理》，内容是育儿与提高孩子考试成绩的方法，与游戏开发、AI、量化都无关；AI.md、README.md、Quantification 中没有合适的已有分类，本次未收录，待用户决定放在哪里或是否收录。
- atemoyacode-sudo/i-See-through 是把单张角色立绘拆分成可编辑图层和相对深度图的 CPU 工具（受 See-through 启发，ONNX 模型本地推理，输出分层 PSD），README 提到拆分结果用于后续绑骨（rigging），与 Live2D 立绘拆件相关，按以往 Live2D 类工具的放置习惯放在 AI.md「### Spine-Animation」末尾，接在 funsanity/Spine-AI-Generator 之后、「### Digital-Human & Live2D」之前；该节已收录 Live2D-Parts-Splitter、koma-rig 等立绘拆件工具。另一个可选位置是 AI.md「### Image & Nano-Banana」，那里已收录 gpt-image2-layered-psd、Qwen-Image-Layered 等图像分层工具。
- vonzoxo/pandeer-chan-live2d-studio 是轻量级 Live2D 虚拟形象交互工作台与 OBS 无背景透明直播源（零 Cubism SDK 的原生 WebGL2 渲染、本地 MediaPipe 面捕、即插即用角色包，内置 Nano Banana 3 拆图 Skill），与 Live2D 相关，按以往 Live2D 类工具的放置习惯放在 AI.md「### Spine-Animation」末尾，接在 atemoyacode-sudo/i-See-through 之后、「### Digital-Human & Live2D」之前；该节已收录 langcore-live2d-studio、lobehub-live2d-studio 等浏览器 Live2D 工作室。另一个可选位置是 AI.md「### Digital-Human & Live2D」，那里收录 Live2D 桌面 Agent 与 VTuber 类项目。
- wrong-nebula/sculta、hullyeah、bonedry、jolteon、rootcause 是同一作者的一组面向 AI Agent 的纯 Rust 无头 3D 引擎（分别负责建模、网格整理与碰撞体、绑骨与动画、光照渲染、程序化自然与世界生成），提供 CLI、WASM 和 MCP 服务，属于 AI 3D 工具，因此一起放在 AI.md「### AI-3D」末尾，依次接在 nirholas/three.ws 之后、「### 3DGS」之前；该节已收录 blender-mcp、three.ws 等面向 AI 的 3D 工具。其他可选位置：README.md「#### Modeling」「#### Mesh」「#### Remesh」「#### Animation-DCC-Tool」，rootcause 也可放 README.md「## Scenes」下的「#### Procedurally-Generation」或「#### Tree/Vegetation/Grass」；这些位置偏游戏开发工具，而五个项目都以 AI Agent 为主要用途，所以放 AI.md「AI-3D」。
- Kordi-AI/Kordi 是人和智能体在同一聊天中协作的通讯应用（Mac、网页、iPhone，可自托管），放在 AI.md「### IM-Agent-Swarm && Control-Plane && Bot」末尾，接在 wangrongding/SuperHive 之后、「### WorkRoom」之前；该节已收录 block/buzz（人和 AI Agent 共用房间的可自托管工作空间）、SuperHive 等多 Agent 协作空间。其他可选位置是 AI.md「### IM」或「### Enterprise-Work」。
- rotejin/Keshin2D（化身 2D）是让角色立绘在浏览器里动起来的 2D 虚拟形象，与 Live2D 类工具相似，按以往放置习惯放在 AI.md「### Spine-Animation」末尾，接在 vonzoxo/pandeer-chan-live2d-studio 之后、「### Digital-Human & Live2D」之前。AI.md 第 511 行的 sa2kiryo/Keshin2D-Unlimited 说明自己基于 rotejin/Keshin2D，但 rotejin/Keshin2D 的链接本身此前未收录，因此不算重复。另一个可选位置是 AI.md「### Digital-Human & Live2D」。
- danieldaeschle/rusty-teams（Rusty Teams）是用 Rust 编写的原生 Microsoft Teams 桌面客户端（Windows、Linux、macOS），主要功能是聊天、频道、通话、会议和日历，内置默认关闭的本地 MCP 服务器，让智能体读取你允许的聊天并提议回复，放在 AI.md「### IM」末尾，接在 trina-app/trina-ax 之后、「### Feishu」之前；该节已收录 crmne/zapfast（用 Rust 和 egui 编写的快速原生 WhatsApp 客户端）等即时通讯客户端。另一个可选位置是 AI.md「### IM-Agent-Swarm && Control-Plane && Bot」，但那里收录的是人和多个智能体共用的协作空间，而 rusty-teams 的核心是 Teams 客户端。
- hirak99/pi-arnab-extensions 是 Pi 编程智能体的扩展合集，用于运行一组各自承担固定职责的 Pi 智能体团队（智能体之间发消息协调，附带后台任务、条件监视、上下文压缩设置，以及可选的 Team Console 网页界面和 Discord 远程控制），放在 AI.md「### PI」末尾，接在 nicobailon/pi-better 之后、「### Git-Agent」之前；该节已收录 nicobailon/pi-messenger（pi 编程 Agent 的多 Agent 通信扩展）、nicobailon/pi-intercom（跨会话通信扩展）、mavam/pi-agents（为 Pi 提供持久、具名的 Agent）等 Pi 扩展。另一个可选位置是 AI.md「### Multi-Agent Swarms」，但那里收录的是通用的多智能体系统，而 pi-arnab-extensions 专属于 Pi。

### 位置调整

- 用户要求把 wangrongding/SuperHive 挪到「IM-Agent-Swarm && Control-Plane && Bot」下面。它原先在 AI.md「### IM」，接在 NYLLON-SOFTWARE/ember-cloudflare 之后、trina-app/trina-ax 之前；现已移到「### IM-Agent-Swarm && Control-Plane && Bot」末尾，接在 vicotrbb/cubebot 之后、「### WorkRoom」之前。条目文字未改，不另计为新增。

## 2026-12-11

用户自行整理了 AI.md：把原先放在「Office」的 dream-num/dsh-univer-office、baserow/baserow、JKZeng-cell/moki-library-for-dsh 三条移到新建的「## Agent-Office」（位于「Office」之后、「Writing」之前），并在目录中补了「Agent-Office」一行。这三条目的文字未改，DeepSeekHarness.md 未改。

本批用户另发来 1 条 URL：新增 1 条（AI.md「Agent-Office」）。去重跳过 0 条。无失效链接。随后用户又发来 2 条 URL：xerj-org/xerj 已在 AI.md「Extract-Data」，按用户要求移到「RAG」，不另计为新增；genspark-ai/genoffice 新增 1 条（AI.md「Office」）。随后用户又发来 1 条 URL：cmzy/geetree 新增 1 条（README.md「Version-Control」）。

相对当前 HEAD（7b0efbe，2026-12-04 15:09，Asia/Shanghai，Merge pull request #55 from seraseraqqq/add-vfxsmith-2d-vfx）本次写入后未提交的是 AI.md、CHANGELOG.md、README.md、Quantification。

### 结构整理

- 用户把 AI.md「Office」里的 dream-num/dsh-univer-office、baserow/baserow、JKZeng-cell/moki-library-for-dsh 移到新建的「## Agent-Office」。该标题是二级标题，写在「Office」之后、「Writing」之前。
- 目录在「Office」之后新增一行 `- [Agent-Office](#agent-office)`。这一行没有缩进，与上面的「应用场景 Applications」同级；按用户整理原样保留。

### 新增链接

**Agent-Office**
- [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote)：一体化 AI 工作空间，把笔记与知识库、无边界画布、数据库、日历，以及能按真正的 Word、Excel、PowerPoint 文件打开和保存的文档、表格、演示和 PDF 放在一起，用来替代 Notion、Miro 和 Microsoft Office；AI 可直接修改段落、单元格、公式和幻灯片，并提供 MCP，让 Claude、ChatGPT、Cursor、Codex 等编辑 Office 文件。前身是 MR Office

### 其他说明

- mrnote-ai/MRNote 放在用户新建的「Agent-Office」末尾，接在 JKZeng-cell/moki-library-for-dsh 之后。它是带 AI 编辑和 MCP 的一体化办公工作空间，与同组的 dsh-univer-office、baserow、moki-library-for-dsh 同属 Agent 办公方向，但不是同一项目：dsh-univer-office 是 DeepSeek Harness 的 Univer 办公插件，baserow 是开源无代码数据库平台，moki-library-for-dsh 是 DSH 的本地资料库插件。

### 位置调整

- 用户要求把 xerj-org/xerj 放到「RAG」。它原先在 AI.md「Extract-Data」，接在 jerryjliu/docjev 之后、docling-project/docling 之前；现已移到「RAG」末尾，接在 GiovanniPasq/agentic-rag-for-dummies 之后。条目文字未改，不另计为新增。

### 新增链接

**Office**
- [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)：免费开源的 AI 办公套件，支持 macOS、Windows 和 Linux：打开并保存原生 .docx、.xlsx、.pptx，也可编辑 PDF、Markdown 和 HTML；每个文档旁有 AI 智能体，改动以修订和差异呈现，可一键回滚。另有命令行和 Agent Skill，让 Claude Code、Codex、Cursor 在本地创建和编辑真实的 Office 文件

### 新增链接

**Version-Control**
- [cmzy/geetree](https://github.com/cmzy/geetree)：纯 GPU 渲染的专业 Git 客户端，用 Rust 和 GPUI（Zed 的 UI 框架）编写，支持 macOS、Windows 和 Linux；面向超大仓库，150 万个提交可在半秒内打开，并可按提交信息、作者、路径和 diff 毫秒级搜索；提供并排 diff、按块暂存、三方合并、blame 和任意版本对比

### 其他说明

- cmzy/geetree 是纯 GPU 渲染的专业 Git 客户端（Rust + GPUI，macOS、Windows、Linux），面向超大仓库，属于开发工具，因此放在 README.md「## Version-Control」，接在该节工具列表末尾的 UnityEditorGitTool 之后、「#### article」之前。AI.md「Git-Agent」里的 adoin/git-Agent 虽也是桌面 Git 客户端，但带 AI 辅助合并，GeeTree 的 README 没有 AI 功能，所以不放 AI.md。

## 2026-12-10

今天共 21 条 URL（前一批 5 条；后一批用户贴了 17 行，其中 @memuringo7544 的帖子重复粘贴一次，按 16 条计）：新增 18 条（AI.md）；去重跳过 3 条（均在后一批）。另按 @MarkBaii 帖子补录：用户发来该帖 1 条，新增 4 条（AI.md「Spine-Animation」：该帖本身 + 从帖内提取、尚未收录的 3 个 GitHub 仓库），帖内 GitHub 链接中已收录的 3 个去重跳过；帖内第 6 项 GitHub 链接是组织主页（livliv-dev）而非仓库，未收录。未新建分类。无失效链接。

相对当前 HEAD（7b0efbe，2026-12-04 15:09，Asia/Shanghai，Merge pull request #55 from seraseraqqq/add-vfxsmith-2d-vfx）本次写入后未提交的是 AI.md、CHANGELOG.md、README.md、Quantification。

### 新增链接

**Workflow**
- [RinDig/icm-architect](https://github.com/RinDig/icm-architect)：Agent Skill：把任意流程、想法或问题设计成 ICM 工作区（以文件夹结构作为 Agent 架构），或把已有文件夹、仓库或笔记库重构成这种结构；用编号文件夹表示步骤顺序、层级限定上下文范围、Markdown 文件记录状态，遵循开放的 Agent Skills 格式，可用于 Codex、Gemini CLI、Claude Code、Cursor 等

**Personal-Assistants**
- [migsilva89/miolo](https://github.com/migsilva89/miolo)：macOS 与 Windows 桌面应用：让你自己的 Bot 在各个「空间」里工作；首页每张卡片是一个空间（如邮件、机器、财务、项目），各有自己的数据、看板和 Bot；Bot 带聊天、记忆、工具、定时 routine 和可学习的 Skill，能互相交流，改动前会先询问；可用自己已有的模型账号，也可通过 Tailscale 在手机上打开
- [openvetta/open-vetta](https://github.com/openvetta/open-vetta)：开源、本地优先的桌面 AI Agent：把模型、项目文件、本地工具和可复用能力放进同一个桌面工作区，用于编程、文档、数据、研究和可重复工作流；自带模型（BYOK），可用 Skill、MCP、插件扩展，内置 Git 面板与逐轮改动审查，工具调用和执行过程可查看

**Video**
- [maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax)：Antigravity Agent Skill：把一张平面图做成 60fps 2.5D 视差短视频；用 Nano Banana 3 并行拆出 3~6 层原生透明 RGBA 图层并自动补全被遮挡的背景，再用 OpenCV + FFmpeg 做 3D 摄像机透视投影渲染，像素锁定原画
- [google-gemini/demolab · nano-banana-parallax](https://github.com/google-gemini/demolab/tree/main/skills/nano-banana-parallax)：Google Gemini 团队的 Agent Skill：用 Nano Banana 3 的原生透明能力，配合 Node.js + sharp 的 RGBA 图层流程和 Playwright 像素对比度 QA，搭建滚动驱动的 4K 多层 2.5D 视差叙事网站（默认规划 5~6 个场景，每场景约 3 个景深平面）

**Spine-Animation**
- [sayaka-aiart/Live2D-Parts-Splitter](https://github.com/sayaka-aiart/Live2D-Parts-Splitter)：本地 GUI 工具与提示词集：借助 Gemini API（gemini-4-neon、gemini-nano-banana-3 等）把立绘拆成适合高可动 Live2D 的部件，AI 自动设计分层（含通用 58 层预设）、可转成 A 姿势，并导出带日文图层名和混合模式（通常/乗算/加算/スクリーン）的 Photoshop / Live2D Cubism 兼容 PSD
- [haskaomni/koma-rig](https://github.com/haskaomni/koma-rig)：KomaRig：AI 2D 插画自动拆件与实时绑骨工作台；上传一张静态 2D 角色插画或用提示词生成透明底立绘，调用 Gemini Nano Banana 3 自动拆出像素对齐的 RGBA 图层（头发、脸、眼白/瞳孔、闭眼与口型差分等），在浏览器内用实时网格变形与弹簧物理驱动，可校准锚点并一键导出绑骨资产包（.zip）
- [kumi0708/Live2D-like](https://github.com/kumi0708/Live2D-like)：Live2D 风角色查看器：把一张插画用 Nano Banana 3 拆成的部件图，在浏览器中用 WebGL 网格变形做出 Live2D 式动作（视线与脸跟随鼠标、眨眼、呼吸、头发与翅膀摆动、点击跳跃、拖拽回弹），支持参数滑块和部件放置编辑；不使用 Live2D Cubism SDK，纯 HTML/CSS/JavaScript
- [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio)：LangCore Live2D Studio：零 SDK 的浏览器 WebGL2 Live2D 工作室；用 Nano Banana 3 把一张角色设定图拆成 47 个像素对齐的 RGBA 图层并绑骨，自研 4×4 三次贝塞尔 FFD 变形、Physics3 耦合摆锤物理，本地 MediaPipe ARKit 52 面捕（隐私模式）与麦克风口型同步，桌面/手机自适应、5 种语言，附可复用 Agent Skill nb3-live2d-studio
- [VITASID57/nanobanana3-live2d-playground](https://github.com/VITASID57/nanobanana3-live2d-playground)：DUDU · Live2D：用 Nano Banana 3 原生 RGBA 透明拆层与零依赖纯原生 WebGL 做的双幕交互网页；第一幕半身 Live2D 互动（视线跟随、柔美闭眼过渡、猫爪果冻物理、麦克风口型、音浪星环），第二幕 9 层琉璃解剖 3D（X 光透视、激光扫描、3D 切片展开），附 Nano Banana 3 拆层避坑经验
- [@memuringo7544 的帖子](https://x.com/memuringo7544/status/2130646166211822037)：X 文章《Museにイラスト1枚から「動くLive2D風アバター」をつくってもらう記事（丸投げ用）》：可直接交给 Muse 执行的制作规格书，从本地一张插画出发，用 Nano Banana 3 拆分部件、用开源引擎 Iki（zeikar/iki）自动绑骨，做出会动、会说话、会换表情的 Live2D 风桌面虚拟形象（28 个参数、表情、动作、物理、语音反应）
- [@MarkBaii 的帖子](https://x.com/MarkBaii/status/2130851869841113416)：整理目前开源、能直接在线试玩的 Nano Banana 3 Live2D 皮套仓库和体验入口：LangCore Live2D Studio、KomaRig、Nano Banana 3 × WebGL2 Rig Viewer、Live2D Forge、Live2D-like、LivLiv-R3-NB，以及 OBS 口播教程和 NanoLive2D 换装参考
- [fanhhh1103/nano-banana-3-live2d-rig](https://github.com/fanhhh1103/nano-banana-3-live2d-rig)：Nano Banana 3 × WebGL2 Live2D Rig Viewer：零依赖的 WebGL2 实时 Live2D 骨骼查看器，用 Nano Banana 3 与 Antigravity 拆出 25 个像素对齐的透明 RGBA 部件，带弹簧物理和 2.5D 转头，MIT 开源
- [pengx17/live2d-forge](https://github.com/pengx17/live2d-forge)：Live2D Forge：单图到 Live2D 的编译命令行与纯 WebGPU 浏览器播放器，把静态立绘做成 2K 分层 PSD、单文件 .k2d 角色包和 60fps 实时网页形象，可用 Nano Banana 3 拆层，并带自动质检
- [GBSOSS/nano-live2d](https://github.com/GBSOSS/nano-live2d)：Open Avatar：基于 Live2D 和 Gemini 的 2D 数字人，可用文字描述或服装参考图给已有 Live2D 模型换装并更新贴图

**Image & Nano-Banana**
- [@xiaoerzhan 的帖子](https://x.com/xiaoerzhan/status/2130545891790688767)：X 文章《Nano Banana 3 终极提示词指南（Google 官方 · 中文全译）》：Google Cloud 博客《The ultimate Nano Banana 3 prompting guide》（2026-12-09）的全文中文翻译，介绍 NB3 的精准编辑、透明抠图、图层分解、带可编辑文字的分层 SVG、颜色与字体控制、最高 8K 等新能力，给出新手五条基本功、写稳定提示词的四个习惯，以及各项新能力的分步提示词框架与常见问题修法；示例提示词附中文译文与英文原文
- [EvoLinkAI/Awesome-Nano-Banana-3-prompt-library](https://github.com/EvoLinkAI/Awesome-Nano-Banana-3-prompt-library)：Nano Banana 3 提示词与案例库：收录 205 个 Nano Banana 3 实际工作流案例（其中 37 个附原始提示词），按 Live2D/可交互 2D、网站滚动与交互、游戏与透明素材、全景图、拆层与可编辑输出等分类，另附 Nano Banana 2 提示词画廊，多语言 README
- [@vastxie 的帖子](https://x.com/vastxie/status/2130543214084215041)：零 3D 建模，用 Nano Banana 3 做三个 8K 360° 交互世界（按真实方位对齐的深圳湾、珠峰峰顶、3D 魔法树屋）：先出 11520×5760 的 8K 等距柱状全景底图，再把底图反喂 NB3 生成像素对齐的法线图、深度图与语义分割图，代码磨平拼缝后把四张图包回球面，实现实时打光与动效，可输出离线单文件 WebGL 或卡点视频；附可交给 Agent 的四步流程
- [@GeekCatX 的帖子](https://x.com/GeekCatX/status/2130703561499841012)：X 文章《Antigravity + Nano Banana 3：6 个真能出活的硬核玩法与 5 条搞钱路线》：6 个玩法包括静态立绘拆件做零 SDK 本地 Live2D 皮套、原生透明 3 层景深做 4K 视差滚动官网（Google 官方 demolab Skill）、游戏精灵图与整套 2D 素材、深度图+法线图做浏览器实时重打光、HEX 色值与分层 SVG 做品牌物料、Google Flow 抽主体做 2.5D 动效，另附 5 条变现路线、避坑点和提示词

**AI-UI**
- [Nirikshak01/openui-go](https://github.com/Nirikshak01/openui-go)：OpenUI Lang 1.0 的原生单文件 Go 终端 UI 渲染器（基于 Bubble Tea 与 Lip Gloss）：通过 SSE 从 OpenUI Gateway 流式接收 OpenUI Lang，或从 stdin 读入 git log、git diff 等，增量解析并在终端中渲染交互界面，支持 Kitty 高清图片、TrueColor、盲文图表、详情弹窗与鼠标点击，内置 18 个免 API Key 的开放 API 与网页抓取来实时补充提示词

**Design**
- [@VaneAILab 的帖子](https://x.com/VaneAILab/status/2130259942645100819)：整理 130 个决定产品高级感的 UI/UX 专业术语（13 类：操作手感与交互精度、响应速度与动效、状态管理、软件架构、人机交互与认知、信息架构与导航、视觉感知、人体工学、视觉工艺与字体排版、无障碍、AI 交互设计、容错与反馈、设计系统与行为伦理），每个术语配一句释义，方便写进提示词、说清想要的交互效果

**AI-3D**
- [@Saccc_c 的帖子](https://x.com/Saccc_c/status/2130119428226568567)：X 文章《开源一套用视频制作可玩 3D 游戏的全流程》：以视频作为复刻基准的「Video to Game」流程，用 Fable 5.2 梳理 PRD、Renoise 生成设计参考图与路线参考视频，6.2 Astra 操控 Blender 与 Three.js 按抽帧搭建场景，Renoise 生成的动作视频经 RGB MoCap 转为 3D 骨骼动画，最终整合为浏览器可玩的 3D 梦幻风滑板小游戏；公开全套流程与提示词

### 去重跳过

- [codeany-ai/codeany](https://github.com/codeany-ai/codeany)：已在 AI.md「Code-Ide」（lucas9801/solo 后）；2026-12-04 已新增，2026-12-07 也曾去重跳过。
- [simonlin1212/a-stock-data](https://github.com/simonlin1212/a-stock-data)：已在 Quantification「Data」（dennisyang1986/getk 前）。
- [OpenDCAI/GameFactory-3A](https://github.com/OpenDCAI/GameFactory-3A)：已在 AI.md「AI-Game」（GrinZero/open-game-studio 后）；2026-12-07 已新增。
- [@MarkBaii 帖子内] [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio)：已在 AI.md「Spine-Animation」；2026-12-10 前一批已新增。
- [@MarkBaii 帖子内] [haskaomni/koma-rig](https://github.com/haskaomni/koma-rig)：已在 AI.md「Spine-Animation」；2026-12-10 前一批已新增。
- [@MarkBaii 帖子内] [kumi0708/Live2D-like](https://github.com/kumi0708/Live2D-like)：已在 AI.md「Spine-Animation」；2026-12-10 前一批已新增。

### 其他说明
- RinDig/icm-architect 与「Doc & Obsidian」已有的 rtk-ai/icm 不是同一项目：后者是给 AI 智能体提供记忆的工具；前者是把流程或已有文件夹设计、重构成 ICM 工作区（文件夹结构即 Agent 架构）的 Agent Skill。
- 它与同分类已有的 OthmanAdi/planning-with-files、obra/superpowers、Mola-maker/mstack 不是同一项目：那些是面向编程 Agent 的文件式规划或开发流程 Skill 栈；前者不限于编程，面向任意流程，用文件夹结构本身承载步骤顺序、上下文范围和状态。
- migsilva89/miolo 与同分类已有的 firecrawl/yoji、qybaihe/botark 不是同一项目：yoji 是把任务、日历、收件箱和 Agent 聊天放在一起的个人 Agent 工作台，botark 把多个现成个人 Agent 收进同一桌面；前者以「空间」为单位，每个空间有自己的数据、看板和 Bot，空间类型以模块形式扩展。
- openvetta/open-vetta 与同分类已有的 migsilva89/miolo、KunAgent/Kun 不是同一项目：前者是面向真实工作的开源本地优先桌面 AI Agent，覆盖编程、文档、数据和研究，自带 Git 面板，可用 Skill、MCP、插件扩展。
- maobao-ai/banana3-25d-parallax 与 README「Creative Code」已有的 antfu/img-auto-parallax 不是同一项目：后者是替换网页 <img> 的 Web Component，在设备本地估计深度并做视差动画；前者是 Antigravity Agent Skill，用 Nano Banana 3 把平面图拆成多层透明 RGBA 图层，再渲染成 60fps 视差短视频，因此放在 AI.md「Video」。
- sayaka-aiart/Live2D-Parts-Splitter 与同分类已有的 tsunehimatoi/psd2live 不是同一项目：后者把已分层的 PSD 转成可编辑 Live2D 模型；前者在 PSD 之前，用 Gemini 把单张立绘拆成 Live2D 部件并导出分层 PSD。
- 本批 16 条中有 6 条是 X 帖子，其中 Saccc_c、xiaoerzhan、GeekCatX、memuringo7544 四条是 X 文章（长文）；均按已有「[@作者 的帖子](X 链接)」格式收录，未替换成帖内提到的 GitHub 仓库。
- @VaneAILab 的帖子与「Design」已有的 @JaceSpidoodle 的帖子不是同一条：两者都是可放进提示词的 UI/UX 专业词汇清单，但是不同作者的不同帖子；前者列出 130 个术语、分 13 类并逐条释义。
- @Saccc_c 的新帖（2130119428226568567）与「AI-3D」已有的 @Saccc_c 的帖子（2110694725640474759）不是同一条：前者是以视频为复刻基准的「Video to Game」全流程文章（含 RGB MoCap 动捕），后者是用 Opus 5.5 / Astra + Tripo 制作 3D 游戏的教程；放在旧帖之后。
- 它与「AI-Game」已有的 lovisdotio/video-to-game 不是同一项目：后者是教编程 Agent 把游戏实录视频做成浏览器游戏的仓库；前者是作者公开的制作流程与提示词文章。
- google-gemini/demolab · nano-banana-parallax 与同分类已有的 maobao-ai/banana3-25d-parallax 不是同一项目：后者用 NB3 拆层后渲染 60fps 2.5D 视差短视频；前者是 Google Gemini 团队的 Skill，产出滚动驱动的 4K 多层视差叙事网站。它与 README「Creative Code」已有的 antfu/img-auto-parallax 也不是同一项目。
- haskaomni/koma-rig、kumi0708/Live2D-like、Misakago/langcore-live2d-studio、VITASID57/nanobanana3-live2d-playground 与 @memuringo7544 的帖子都是用 Nano Banana 3 拆层做 Live2D 风角色的工具或教程，但彼此是不同项目：koma-rig 是拆件加实时绑骨的 Web 工作台并导出资产包；Live2D-like 是零依赖的部件网格变形查看器；langcore-live2d-studio 是 47 部件、带本地 ARKit 52 面捕的 WebGL2 工作室并附 Agent Skill；nanobanana3-live2d-playground 是 Live2D 互动加 9 层琉璃解剖 3D 的双幕网页；memuringo 的文章是交给 Muse 执行的制作规格书，使用 zeikar/iki 引擎。
- 它们与同分类已有的 sayaka-aiart/Live2D-Parts-Splitter、tsunehimatoi/psd2live 不是同一项目：Live2D-Parts-Splitter 用 Gemini 把立绘拆成部件并导出 Live2D 用分层 PSD，psd2live 把分层 PSD 转成 Live2D 模型；本批这些是浏览器内的 Live2D 风绑骨与播放工具或教程。
- @xiaoerzhan 的帖子、EvoLinkAI/Awesome-Nano-Banana-3-prompt-library、@vastxie 的帖子、@GeekCatX 的帖子都围绕 Nano Banana 3，放在「Image & Nano-Banana」（Voyager 后）：xiaoerzhan 是 Google 官方提示词指南的中文全译；EvoLinkAI 是 205 个案例的提示词库；vastxie 是 8K 360° 交互世界的制作流程；GeekCatX 是 Antigravity + NB3 的 6 个玩法与 5 条变现路线。它们与同分类已有的 PicoTrex/Awesome-Nano-Banana-images（Nano Banana / Pro 示例合集）不是同一项目。
- 用户在 EvoLinkAI/Awesome-Nano-Banana-3-prompt-library 链接后单独写了一行「怎样玩好香蕉3呢?」：该仓库中英文 README 和本批 X 帖子里都没有这句话，未作为单独条目收录。
- Nirikshak01/openui-go 是把 OpenUI Lang 渲染成终端界面的 Go 单文件渲染器，放在「AI-UI」末尾；README「ScriptWebTool&&TUI」是通用终端 UI 框架，不含 AI 生成式 UI。
- 按 @MarkBaii 帖子（2130851869841113416）补录：用户先说把文章里指出的 GitHub 链接都「修复」，后澄清是都总结到笔记里，并要求补上该帖本身。帖内共列 6 个 GitHub 链接（另有第 7 项是 X 文章教程链接，非 GitHub）：3 个已收录（见「去重跳过」），3 个新增（fanhhh1103/nano-banana-3-live2d-rig、pengx17/live2d-forge、GBSOSS/nano-live2d），加上该帖本身共 4 条，放在 AI.md「Spine-Animation」的 Nano Banana 3 Live2D 一组内，接在 @memuringo7544 的帖子后、shinshin86/mesh-avatar-studio 前。
- @MarkBaii 帖子第 6 项 LivLiv-R3-NB 的 GitHub 链接 https://github.com/livliv-dev 是组织主页，不是仓库；该组织公开仓库为 livliv-dev/player（已在 AI.md「Digital-Human & Live2D」）和 livliv-dev/vtuber-stage（未收录）。帖中说「配套的 WebGL2 播放器和 AI 直播舞台也开源了」，对应这两个仓库，但未收录组织主页，也未新增 vtuber-stage。
- 新增 3 个仓库与同组已有的 koma-rig、Live2D-like、langcore-live2d-studio、nanobanana3-live2d-playground 同属用 Nano Banana 3 拆层做 Live2D 风角色的工具，但彼此不同：nano-banana-3-live2d-rig 是 25 部件的零依赖 WebGL2 骨骼查看器（MIT）；live2d-forge 是单图到 Live2D 的单文件编译命令行加纯 WebGPU 播放器，输出分层 PSD 与 .k2d；nano-live2d（README 标题 Open Avatar）是给已有 Live2D 模型用 Gemini 换装、更新贴图的工具，并不拆层做新皮套。

## 2026-12-08

本批共 13 条 URL：新增 13 条（AI.md）；去重跳过 0 条。未新建分类。无失效链接。

相对当前 HEAD（7b0efbe，2026-12-04 15:09，Asia/Shanghai，Merge pull request #55 from seraseraqqq/add-vfxsmith-2d-vfx）本次写入后未提交的是 AI.md、CHANGELOG.md、README.md、Quantification。

### 新增链接

**AI-3D**
- [bakboem/ai-3d-character-pipeline](https://github.com/bakboem/ai-3d-character-pipeline)：从文字提示词生成 60fps WebGPU 可用的绑骨动画 3D 角色（约 1.1 MB GLB）：四视图概念图经 Tripo Studio MCP 整身穿装建模，再经 Blender 精修绑骨与 Mixamo 动作烘焙
- [nanocle/Charakuru](https://github.com/nanocle/Charakuru)：从一张角色全身图制作 VRM 1.0 虚拟形象的套件：本机制作应用配合 Claude Code 或 Codex 的 Skills，按步骤用 Tripo 生成 3D，并由智能体在 Blender 中组装、绑骨、设置摆动部位和表情
- [nirholas/three.ws](https://github.com/nirholas/three.ws)：给你的 AI 一副身体：开源、浏览器原生的 3D AI 智能体平台，用提示词或照片生成带贴图的 3D 模型与可绑骨 GLB 头像，可接上 LLM 大脑并嵌入网站

**2D-Game**
- [JaySpiffy/GameAssetStudio](https://github.com/JaySpiffy/GameAssetStudio)：开源本地 2D 游戏资产生成工作室：角色精灵、Wan 2.2 四/八方向动画、47 格自动拼接瓦片、2D 法线贴图光照与游戏音频，可导出并实时同步到 Godot 4 或 Unity，并提供 126 个 MCP 工具

**Orchestration**
- [hejiaz/native-ai-coordinator](https://github.com/hejiaz/native-ai-coordinator)：把一个任务交给你已订阅的多家 AI 一起做：由你选定的规划者把整段工作派给 ChatGPT、Claude、Gemini、Grok、Kimi、GLM、DeepSeek，以及 Claude Code、Codex、Antigravity 各自产品里的会话；走各家网页或官方客户端而非 API，结果以文件交接，可从手机遥控

**Sandbox**
- [crmne/takt](https://github.com/crmne/takt)：编程 Agent 的作业调度器：Agent 把构建、测试等作业交给它，它在你的多台电脑中选有空闲资源的机器，用容器或虚拟机运行，并以内存上限保护你正在使用的电脑

**Animation**
- [toyxyz/toyxyz_RGBMocap](https://github.com/toyxyz/toyxyz_RGBMocap)：原生 Windows 视频动作捕捉应用：本地 AI 从视频估计人体动作，支持接触修正、人形重定向，以及 FBX/VMD 导出；可多机位、实时推流到 Blender 与 Unreal MetaHuman，可选 MAMMA、PromptHMR、GEM-X 等模型运行时

**Digital-Human & Live2D**
- [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3)：Vidu S3 开源仓库：实时互动数字人与实时视频编辑；Avatar 以口型和肢体动作驱动肖像，Editing 用文本或参考图改直播画面或录像，官方描述还提到代码驱动游戏

**Reverse**
- [sai2fast/zword](https://github.com/sai2fast/zword)：面向 AI Agent 的逆向工程引擎：用 Rust 编写，几秒内把整个二进制反编译为带类型的 C 伪代码，每条结论都对应原始字节；提供终端命令和可被多个 Agent 共享的 MCP 服务

**Feishu**
- [ZSeven-W/openlark](https://github.com/ZSeven-W/openlark)：可自托管的开源 AI 原生飞书/Lark 协同办公套件：云文档、电子表格、多维表格、幻灯片、画板与 AI 问答；离线优先 CRDT，并提供 Rust MCP 与多端 SDK

**Office**
- [dream-num/dsh-univer-office](https://github.com/dream-num/dsh-univer-office)：DeepSeek Harness 的 Univer 办公插件：用自然语言让 Agent 创建和编辑电子表格、文档、演示文稿、多维表格与画布，也可处理现有 Excel、Word、PowerPoint 文件；修改先进入隔离草稿并经校验，可在会话中预览、确认或放弃，再导出为 .xlsx、.docx、.pptx
- [baserow/baserow](https://github.com/baserow/baserow)：开源无代码平台（Airtable 开源替代）：团队与 AI 智能体在同一数据库上协作，在类电子表格的数据库之上搭建 AI 智能体、自动化、应用与仪表盘；可云端使用或自托管，内置 AI 助手 Kuma 并提供 MCP 服务
- [JKZeng-cell/moki-library-for-dsh](https://github.com/JKZeng-cell/moki-library-for-dsh)：MOKI 资料库，DeepSeek Harness 的社区插件：给 DSH 加一个本地文件资料库，管理文件、文件夹与链接，多格式预览，在隔离草稿中编辑 Word、Excel、PPT，并把文本、单元格范围、幻灯片对象等精确选区交给 DSH 对话协作

### 去重跳过

无。

### 其他说明
- bakboem/ai-3d-character-pipeline 与同分类已有的 IgorAherne/Spellcast3d、gokayfem/image-to-sculpt、hi3d-official/Hi3Dv1.0 不是同一项目：后三者是图生 3D 资产流水线、图生雕刻 Skill 或几何细化模型；前者是从文字提示词到可运行绑骨动画角色的整身穿装生产管线（四视图、Tripo Studio MCP、Blender、Mixamo）。
- 它与同分类已有的 Halley-Lab/Awesome-3D-Coding 不是同一项目：后者是用可执行代码做 3D 内容的论文、基准、数据集与 Agent 精选列表。
- 它与同分类已有的 CXP-2024/cxp-character-forge、icesixgod/awesome-astra-blender-characters，以及 Tripo 的 GPT-6 Astra 角色工作流博文不是同一项目：虽都涉及角色、Tripo 与 Blender，但前者是独立的 charpipe 生产管线，含整身换装、骨骼对齐和动作修复工具。
- 它与「AI-Game」已有的 OpenDCAI/GameFactory-3A 不是同一项目：后者是覆盖图像、3D、动作、音频和 CG 视频的 3A 游戏生成 Skill 与资产生成框架。
- JaySpiffy/GameAssetStudio 与同分类已有的 VfxSmith、0x0funky/agent-sprite-forge、skulitom/Pixelbolt、gary149/h3-game-sprites 不是同一项目：后几者是 2D 像素特效工作室或精灵表生成 Skill；前者是覆盖角色精灵、多方向动画、自动拼接瓦片、2D 光照、游戏音频和 Godot 4 实时同步的本地 2D 资产生成工作室。
- 它与「AI-3D」已有的 IgorAherne/Spellcast3d、bakboem/ai-3d-character-pipeline、Halley-Lab/Awesome-3D-Coding，以及「AI-Game」已有的 OpenDCAI/GameFactory-3A 不是同一项目：那些面向 3D 资产、角色管线或 3A 游戏生成；前者是本机 GPU 上的 2D/2.5D 游戏资产工作室。
- hejiaz/native-ai-coordinator 与同分类已有的 open-multi-agent、bernstein、Untrivial-ai/agent-orchestrator、facadecode 不是同一项目：那些是编码 Agent 或 LLM 工作流编排框架；前者用你已订阅的各家 AI 产品自身会话（网页或官方客户端）协作，规划者只在会话这一层分工，结果以文件交接，不是 API 路由。
- 它与「IM-Agent-Swarm && Control-Plane && Bot」已有的 hongfaqiu/rokbot、Crokily/pi-durable-bot、vicotrbb/cubebot、aaryanbindage/twinbraid、splashxmoon/friday-code、dokyit/Trek、flyhero/antumi、earayu/Mingle 不是同一项目：那些是 IM/控制面工作台、Grok Bot 替代或把多个编程 Agent 放进同一收件箱；前者协调的是 ChatGPT、Claude、Gemini 等消费级 AI 产品里的完整会话，并可从手机遥控。
- crmne/takt 与同分类已有的 zerobootdev/zeroboot、superserve-ai/superserve、alibaba/OpenSandbox、daytonaio/daytona、perplexityai/space 不是同一项目：那些是给 Agent 用的沙箱或代码执行运行时；前者是跨你自己多台电脑的作业调度器，把编程 Agent 的构建和测试派到有空闲资源的机器上，用容器或虚拟机跑，并限制内存以免拖垮正在用的电脑。
- 它与同作者已收录的 crmne/zapfast 不是同一项目：zapfast 是 WhatsApp 客户端。
- nanocle/Charakuru 与同分类已有的 CXP-2024/cxp-character-forge、bakboem/ai-3d-character-pipeline、icesixgod/awesome-astra-blender-characters 不是同一项目：虽都从图像经 Tripo/Blender 做角色，但 Charakuru 专门从一张全身图产出带骨骼、摆动部位和表情的 VRM 1.0 虚拟形象，并带本机分步确认应用。
- nirholas/three.ws 与同分类已有的 img2threejs/img2threejs、IgorAherne/Spellcast3d、Halley-Lab/Awesome-3D-Coding 不是同一项目：前者是浏览器原生的 3D AI 智能体平台，生成带贴图模型和可绑骨 GLB 头像，再接 LLM 大脑并嵌入网站；后几者是图生 Three.js 代码、游戏 3D 资产流水线或精选列表。
- shengshu-ai/Vidu-S3 与同分类已有的基于 Vidu S2 的 garycaogan/gary-ai-live-avatar、cyber-xiaoya/cyber-xiaoya-live，以及接入 Vidu 的 hsuehly/xiaoyu 不是同一项目：那些是直播间或数字人应用；前者是 Vidu S3 模型本身的开源仓库，含实时 Avatar 与实时 Editing。
- sai2fast/zword 与用户消息里提到的 nanocle/Charakuru 不是同一项目：Charakuru 是从一张全身图制作 VRM 1.0 虚拟形象的套件，仍在 AI.md「AI-3D」，原文未改。zword 是面向 AI Agent 的二进制逆向/反编译引擎，故放在已有的「Reverse」。
- 它与同分类已有的 NationalSecurityAgency/ghidra、llnl/OGhidra、morluto/rea、Zfinix/eleven、saileaxh/iida-mcp 不是同一项目：那些是 Ghidra/IDA 框架、LLM 接入或 Agent 逆向工具；zword 是独立的 Rust 反编译引擎，原生 MCP，强调整二进制速度和用原始字节佐证答案。
- ZSeven-W/openlark 与同分类已有的 larksuite/openclaw-lark、larksuite/cli、riba2534/feishu-cli、EthanQC/feishu-user-plugin 不是同一项目：那些是飞书官方或第三方的 Channel 插件、CLI 和 MCP，用来操作已有飞书；前者是可自托管的开源 AI 原生协同办公套件，覆盖云文档、表格、多维表格、幻灯片和画板。
- 它与「Agent-Bridge」里把编程 Agent 接到飞书聊天的各类 bridge 也不是同一项目：那些是消息桥；前者是文档与协同办公套件本身。
- dream-num/dsh-univer-office、baserow/baserow、JKZeng-cell/moki-library-for-dsh 来自本仓库 DeepSeekHarness.md 的「## office」，本次只合并进主目录 AI.md，DeepSeekHarness.md 未改动。
- 三者与「Feishu」已有的 ZSeven-W/openlark 不是同一项目：openlark 是可自托管的开源 AI 原生飞书/Lark 协同办公套件；这三条里 dsh-univer-office 是给 DeepSeek Harness 用的 Univer 办公插件，baserow 是开源无代码数据库与应用平台，moki-library-for-dsh 是 DSH 的本地文件资料库与 Office 选区协同编辑插件。
- dream-num/dsh-univer-office 与同分类已有的 iOfficeAI/OfficeCLI 不是同一项目：后者是让任意 AI Agent 用一行命令操作 Word、Excel、PowerPoint 的命令行工具；前者是 DSH 插件，把电子表格、文档、幻灯片、画布与多维表格放进同一运行时，并带隔离 worktree 与版本化审阅。
- 它与「Excel」已有的 haris-musa/excel-mcp-server 不是同一项目：后者是只针对 Excel 的 MCP 服务。
- baserow/baserow 与同分类已有的 iOfficeAI/OfficeCLI 及各类 PPT Skill 不是同一项目：前者是以数据库为核心、可自托管的无代码平台，用来搭建 AI 智能体、自动化、应用和仪表盘。
- JKZeng-cell/moki-library-for-dsh 与同分类已有的 dream-num/dsh-univer-office 不是同一项目：后者让 Agent 在 Univer 运行时里创建和编辑办公文档；前者给 DSH 加本地文件管理器，侧重文件整理、多格式预览，以及把文档中的精确选区交给 DSH 对话协作。它与「Filesystem & VFS」里面向 Agent 的虚拟文件系统也不是同一项目。

## 2026-12-07

本批共 18 条 URL：新增 14 条（AI.md 11 条、README.md 3 条）；去重跳过 4 条。未新建分类。无失效链接。

相对当前 HEAD（7b0efbe，2026-12-04 15:09，Asia/Shanghai，Merge pull request #55 from seraseraqqq/add-vfxsmith-2d-vfx）本次写入后未提交的是 AI.md、CHANGELOG.md、README.md、Quantification。

### 新增链接

**AI-3D**
- [Halley-Lab/Awesome-3D-Coding](https://github.com/Halley-Lab/Awesome-3D-Coding)：用可执行代码创建和编辑 3D 内容的论文、基准、数据集与 Agent 精选：覆盖 Blender 场景、参数化 CAD 和交互式 Three.js 世界，以及编辑生成模型结构的接口

**Open-Knowledge-Format**
- [GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)：把幻灯片、PDF、Office 文档和长会话编译成可检查的本地 Markdown 知识库（OKF v0.3），并附带 60 FPS 的 3D WebGL 图谱，供编程 Agent 跨会话复用

**Memory**
- [gethrbr/harbor](https://github.com/gethrbr/harbor)：本机运行的编程 Agent 记忆与护栏：把 Claude Code、Codex、Cursor、Copilot 学到的规则留下来，在合适时机注入，并可拦下危险命令；无需账号

**Design**
- [@JaceSpidoodle 的帖子](https://x.com/JaceSpidoodle/status/2129396769113112592)：整理可放进提示词的 UI/UX 专业词汇：操作手感、动效、状态连续性、信息架构、视觉感知与 AI 交互设计等

**AI-Game**
- [OpenDCAI/GameFactory-3A](https://github.com/OpenDCAI/GameFactory-3A)：开源 3A 游戏生成 Skill 与资产生成框架：覆盖图像、3D、动作、音频和 CG 视频，并支持用编程 Agent 产出可接入 UE5、Blender、Unity、Godot 4 与 three.js 的资产与代码
- [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything)：用 AI 把想学的主题变成可玩互动游戏：寓教于乐的游戏化学习与浏览器游戏生成
- [LumineResearch/Lumine2](https://github.com/LumineResearch/Lumine2)：开源通用游戏 Agent：看屏幕、用键鼠操作，像人一样自适应思考，可实时通关现代 3A，也能玩训练时未见过的游戏；基于 Qwen3.5-9B

**IM-Agent-Swarm && Control-Plane && Bot**
- [ahang008/orca-review-board](https://github.com/ahang008/orca-review-board)：Orca 的本地「待我审查」看板插件：把多 Agent、多工作区里需要你验收或拍板的对话收成持久队列，识别编排归属并一键直跳
- [hongfaqiu/rokbot](https://github.com/hongfaqiu/rokbot)：可私有部署的开源 Grok Bot 替代：数据留在自有服务器，模型自选，配套网页、桌面与手机客户端，支持云电脑、定时任务、语音通话与本地画布
- [langbot-app/LangBot](https://github.com/langbot-app/LangBot)：生产级多平台 IM 智能机器人开发平台：将 LLM 接入微信、QQ、飞书、钉钉、Discord、Telegram、Slack 等，并支持 Agent、知识库编排与插件系统

**Agent2Agent**
- [DougBotAPP/DougBot](https://github.com/DougBotAPP/DougBot)：开源、可自托管的团队与 AI Agent 协作工作区：在频道里一起推进工作，免费自部署或由团队代为落地；基于 agentes.chat

**Embed-Script/VM/**
- [rowanellis-113/quickjs-turbo](https://github.com/rowanellis-113/quickjs-turbo)：在 QuickJS 体量下接近 V8 --jitless 的嵌入式 JS 引擎：基于 QuickJS-NG 0.17.0，用原生汇编加速、零 JIT、0 RWX，并保持 quickjs.h 可替换接口

**Code-Editor**
- [rokartur/vsrustium](https://github.com/rokartur/vsrustium)：用 Rust（GPUI）重写的 Visual Studio Code 原生应用：工作台、编辑器与服务为 Rust，扩展仍跑在上游扩展宿主上，外观、快捷键与扩展 API 对齐 VS Code

**Windows-Optimizer**
- [Ray-lea/Argus](https://github.com/Ray-lea/Argus)：用 Rust 与 GPUI Kit 做的现代 Windows 任务管理器：进程监控与系统信息，官网可在浏览器里预览完整界面

### 去重跳过

- [codeany-ai/codeany](https://github.com/codeany-ai/codeany)：已在 AI.md「Code-Ide」（lucas9801/solo 后）；2026-12-04 已新增。
- [Halley-Lab/Awesome-3D-Coding](https://github.com/Halley-Lab/Awesome-3D-Coding)：已在 AI.md「AI-3D」（Spellcast3d 后）；本批前半已新增，本次跳过。
- [croffasia/itsaplan](https://github.com/croffasia/itsaplan)：已在 AI.md「Mission-Control」。
- [vicotrbb/cubebot](https://github.com/vicotrbb/cubebot)：已在 AI.md「Distributed-Agent-Runtime」。

### 其他说明
- Halley-Lab/Awesome-3D-Coding 与同分类已有的 alchaincyf/3d-vibe-coding-handbook 不是同一项目：后者是《3D Vibe Coding 手册》的配套仓库；前者是用可执行代码做 3D 内容的论文、基准、数据集与 Agent 精选列表。
- 它与「Awesome-Lists」已有的 justimyhxu/awesome-3D-generation 也不是同一项目：后者收的是 3D 生成论文；前者专注用代码生成和编辑 3D。与同分类已有的 IgorAherne/Spellcast3d、gokayfem/image-to-sculpt、hi3d-official/Hi3Dv1.0 也不是同一项目：那三者是具体的图生 3D 或几何细化工具，不是这份列表。
- GoogleCloudPlatform/knowledge-compiler 与同分类已有的 GoogleCloudPlatform/knowledge-catalog 不是同一项目：后者是 Knowledge Catalog 工具与示例；前者把文档编译成 OKF Markdown Wiki 与 3D 图谱。与「LLM-WIKI」里的各类 llm-wiki-compiler 也不是同一项目：虽都做知识编译，但前者官方绑定 OKF v0.3 并带 WebGL 工作台。
- gethrbr/harbor 与「Memory」已有的 thedotmack/claude-mem、各类 Agent 记忆库不是同一项目：harbor 同时做跨 Claude Code/Codex/Cursor/Copilot 的规则记忆与命令护栏，本机运行。
- ahang008/orca-review-board 与同分类已有的 stablyai/orca、DueGin/orca-ensemble 不是同一项目：后两者是 Orca 本体与多智能体团队插件；前者是持久化「待我审查」看板插件。
- hongfaqiu/rokbot 与同分类已有的 Crokily/pi-durable-bot、5dive-ai/5dive、gmpetrov/brigade、davidondrej/superbot、nuphos/nuphos 不是同一项目：虽同为开源 Grok Bot 替代，但 rokbot 强调私有部署与多端客户端（含云电脑、语音通话、本地画布）。
- OpenDCAI/GameFactory-3A 与「AI-Game」已有的 AIGeeksGroup/Code2Games、GrinZero/open-game-studio，以及「AI-3D」里的 Spellcast3d 不是同一项目：前者是面向 3A 的资产生成 Skill/框架并跨多引擎落地。
- HKUDS/Game-Anything 与同分类游戏开发工作台不是同一项目：它把学习主题变成可玩教学游戏。
- LumineResearch/Lumine2 与「Robot & Embodied」或通用 Agent 不是同一项目：它是看屏键鼠通关 3A 的通用游戏 Agent。
- DougBotAPP/DougBot 与同分类已有的 agentes-chat/agentes-chat 不是同一项目：DougBot 基于 agentes.chat，但是独立产品与仓库。
- rowanellis-113/quickjs-turbo 与 README「Embed-Script/VM/」已有的 horhof/quickjs 不是同一项目：前者是基于 QuickJS-NG 的加速分支。
- rokartur/vsrustium 与「Code-Ide」已有的 lucas9801/solo、codeany-ai/codeany 不是同一项目：前者是 VS Code 的 Rust/GPUI 原生重写，不是 AI 编程工作台。
- Ray-lea/Argus 与系统监控类工具不是同一项目：它是 GPUI 写的现代 Windows 任务管理器。
- @JaceSpidoodle 的帖子是 UI/UX 提示词词汇清单，不是指向某个 GitHub 仓库，按帖收录为一条。
- vicotrbb/cubebot 已从 AI.md「Distributed-Agent-Runtime」挪到「IM-Agent-Swarm && Control-Plane && Bot」（hongfaqiu/rokbot 后），不另计为新增。
- langbot-app/LangBot 与同分类已有的 AstrBotDevs/AstrBot 不是同一项目：虽同为多平台 IM + LLM 机器人框架，但是不同仓库与产品。与「Bot」分类已有的 MaiM-with-u/MaiBot、lss233/kirara-ai 也不是同一项目：后两者是具体聊天机器人，前者是生产级开发平台。

## 2026-12-04

本批共 8 条 URL：新增 6 条（AI.md 3 条、README.md 2 条、Quantification 1 条）；去重跳过 2 条。未新建分类。无失效链接。

相对当前 HEAD（7b0efbe，2026-12-04 15:09，Asia/Shanghai，Merge pull request #55 from seraseraqqq/add-vfxsmith-2d-vfx）本次写入后未提交的是 AI.md、CHANGELOG.md、README.md、Quantification。该 merge 已在 AI.md「2D-Game」写入 VfxSmith，不另计为本批新增 URL。

### 新增链接

**Shader**
- [gokayfem/glsl-studies](https://github.com/gokayfem/glsl-studies)：454 个面向 WebGL2 的 GLSL ES 3.00 程序化图形研究：布料、皮毛、地形、大气光学等，每项附着色器源码和预览图

**Parallel Agent Runners**
- [paukraft/coop-for-t3code](https://github.com/paukraft/coop-for-t3code)：T3 Code 的点对点多人协作：在对方自己的 T3 Code 里共享指定项目、对话和本机开发服务器，可只看或允许提示，端到端加密，基于 iroh，无需自建服务器

**Code-Ide**
- [codeany-ai/codeany](https://github.com/codeany-ai/codeany)：本地优先的编程 Agent 桌面应用：在同一工作区运行 Claude Code、Codex、Gemini、OpenCode、Kimi、Cursor 等，带独立编辑器窗口、文件树、Git diff 和终端，并可在多台设备间共享 Agent 与会话

**Effect**
- [achrefelouafi/VFXPlayground2Gen2ThreeJS](https://github.com/achrefelouafi/VFXPlayground2Gen2ThreeJS)：浏览器里的 Three.js 法术特效秀（VFX Shots 2）：十个实时电影级法术，可暂停、逐帧回放并在编辑器里调大小、光晕和颜色；在线演示 https://vfxplayground2.chirostudio.xyz/

**Creative Code**
- [antfu/img-auto-parallax](https://github.com/antfu/img-auto-parallax)：可直接替换 <img> 的 Web Component：在设备本地为照片估计深度并做视差动画，基于 Vercel vgpu；无 WebGPU 时可提供预计算深度图并用 WebGL 回退

**看盘与工作台**
- [@yinjw0 的帖子](https://x.com/yinjw0/status/2128418500402348475)：整理了多个追踪 A 股国家队（汇金等）宽基 ETF 份额与资金流向的第三方看板，以及巨潮资讯、上交所基金等官方数据入口；日度份额变化只是代理指标，不能直接当成国家队买卖

### 去重跳过

- [firecrawl/yoji](https://github.com/firecrawl/yoji)：已在 AI.md「Personal-Assistants」（cyber-xiaowan 后）。
- [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch)：已在 AI.md「Agent2Agent」（agent-room 后）；2026-12-03 已因同一条去重跳过。

### 其他说明
- gokayfem/glsl-studies 与「Shader」已有的 gokayfem/shader-skills 不是同一项目：后者是给编程 Agent 用的程序化 GLSL 技能库与打包器；前者是 454 个 WebGL2 GLSL ES 3.00 程序化图形研究，每项附着色器源码和预览。同一作者的 gokayfem/anyvfx 已在「VFX」，gokayfem/image-to-sculpt 已在「AI-3D」。
- 它与同分类已有的 Leonxlnx/shanshui，以及「WebGL」里的 Leonxlnx/open-water 也不是同一项目。与 README「Shader-Collection」里的各类 Unity/Shader 教程合集也不是同一项目。
- paukraft/coop-for-t3code 与同分类已有的 pingdotgg/t3code、rohit3a/r3-code-releases 不是同一项目：后两者是 T3 Code 本体及其非官方分支 R3 Code 的安装包；前者是给 T3 Code 用的点对点多人协作，可在对方自己的应用里共享指定项目、对话和本机开发服务器。
- achrefelouafi/VFXPlayground2Gen2ThreeJS（VFX Shots 2）与 AI.md「VFX」已有的 achrefelouafi/HandCastAbilityThreeJS 不是同一项目：后者是同一作者更早的 Three.js 技能射击特效沙盒；前者是第二代十个电影级法术秀，带暂停、逐帧回放和实时调参编辑器。
- 它与「VFX」已有的 gokayfem/anyvfx、francosae/maneki-vfx 不是同一项目：后两者是用 AI 还原或用自然语言生成着色器/特效。与 README「Effect」已有的 vfx.lab、emberGen、Effekseer 也不是同一项目：那些是特效绘制或粒子编辑工具，不是这套开源法术秀。与 HEAD 已有的 VfxSmith（AI.md「2D-Game」，2D 像素特效工作室）也不是同一项目。
- codeany-ai/codeany 与「Claude-Code-Leak」已有的 codeany-ai/open-agent-sdk-typescript 不是同一项目：后者是同一组织把 Claude Code 套壳成 Agent SDK；前者是本地优先的多 Agent 桌面工作区，带编辑器和跨设备会话。
- 它与「Code-Ide」已有的 lucas9801/solo，以及「IM-Agent-Swarm && Control-Plane && Bot」里的 splashxmoon/friday-code、dokyit/Trek，「Parallel Agent Runners」里的 coollabsio/jean、johannesjo/parallel-code 也不是同一项目：虽都能在一处运行多个编程 Agent，但 codeany 以本地优先桌面、独立编辑器窗口和多设备共享会话为主。
- @yinjw0 的帖子列出的第三方看板（etf.maomaoci-a.com、quant.aohan.net、seedance.sale/etf、hongligu.com/national-team、brfg.github.io/etf-tracker）和官方入口（巨潮资讯、上交所基金）目前均未出现在 Quantification，按帖收录为一条，不拆成多条、也不单列官方门户。
- antfu/img-auto-parallax 与 README「Effect」已有的 vfx.lab、emberGen、Effekseer，以及 achrefelouafi/VFXPlayground2Gen2ThreeJS 不是同一项目：那些是游戏特效编辑器或法术秀；前者是给网页照片用的 <img> 替换组件，在设备本地做深度估计和视差。
- 它与 AI.md「Shader」里的 shaders.com、shader-effects-inc/shaders 也不是同一项目：后两者是面向前端框架的 WebGPU Shader 组件。与「2D-Game」已有的 VfxSmith（2D 像素特效工作室）也不是同一项目。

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
