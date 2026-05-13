# AI 编程工具远程控制端项目调研

日期：2026-05-12

项目名称：Agentro

## 1. 目标定义

要做的不是“远程桌面工具”，而是一个面向 AI 编程代理的远程任务控制器：

- 程序员离开电脑后，可以用手机继续给本机上的 Claude Code、Codex 或其它 AI 编程工具下达任务。
- 手机端能看到任务进度、工具输出、文件变更摘要、错误信息和需要人工确认的审批点。
- 本机继续保留代码仓库、开发环境、密钥、浏览器登录态、数据库、本地服务等上下文。
- 远端只发送指令和接收结果，尽量不直接暴露完整电脑控制权。

核心价值：把“人在电脑前盯着终端输入下一句”的模式，改成“本机代理常驻运行，手机负责派发任务和审批”。

### 1.1 初期平台范围

前期电脑端优先支持：

- Windows
- macOS

Linux 暂不作为第一阶段目标。后续如果要支持 Linux，可以复用 PTY/tmux/CLI adapter 的一部分设计，但第一版的进程管理、窗口发现、系统权限、安装包、开机自启和 UI 自动化能力都先围绕 Windows/macOS 设计。

## 2. 关键结论

### 2.0 根据补充需求修正后的总判断

你补充后的目标更接近“远程输入/输出桥接器”，而不是单纯的 headless agent 控制器：

```text
手机输入文本
  -> 远程传输到电脑
  -> 电脑端把文本投递给某个正在运行的 CC/Codex/其它 AI 编程工具
  -> 电脑端捕获该工具输出文本
  -> 输出回传手机显示
```

这个目标可以做，但要分成两类能力：

1. **托管会话模式**
   - 由我们的电脑端 Agent 启动 Claude Code、Codex、Gemini CLI 等工具。
   - Agent 从一开始就持有该进程的 stdin/stdout/stderr 或伪终端 PTY。
   - 输入、输出、多会话切换都可以稳定实现。
   - 这是第一版最推荐方向。

2. **接管既有会话模式**
   - 用户已经自己打开了 Claude Code、Codex、Cursor、Trae、终端窗口或 App。
   - 我们的软件尝试识别窗口、向输入框发送文本、读取屏幕或控件输出。
   - 技术上可以做部分适配，但跨工具、跨系统、跨终端稳定性较差。
   - 更适合作为后续增强功能，不适合作为 MVP 的核心基础。

因此，产品方向建议调整为：

- **第一阶段主打：托管会话模式。**
- **第二阶段增加：可发现已有窗口/进程，但只对明确适配过的工具提供接管。**
- **第三阶段支持：更多 AI 编程工具的 adapter 插件。**

已确认的产品决策：

- 第一版核心能力选择 **A：只控制由本应用电脑端启动的 AI 工具会话**。
- 第一版不承诺接管用户已经手动打开的 Claude Code、Codex、Cursor、Trae、Windows Terminal、iTerm、VS Code Terminal 等既有窗口或进程。
- 既有窗口/进程接管作为后续增强能力调研，不进入 MVP 必须交付范围。
- 第一版只支持 CLI 工具，不支持 Cursor、Trae 等桌面 GUI App。
- Claude Code CLI、Codex CLI、Gemini CLI、Aider 这类工具统一通过 CLI adapter/PTY 托管会话模型支持。
- 第一版必须同时支持 Claude Code CLI 和 Codex CLI。
- Gemini CLI、Aider、workbuddy CLI 等工具作为后续 adapter 扩展。
- 项目长期定位是远程控制 AI 编程工具，不限于 CLI；Codex App、Cursor、Trae 等 App 形态工具属于后续 adapter 方向。
- 第一版手机端展示选择 **聊天式界面为主**。
- PTY 原始输出作为底层 transcript 保存，但默认不以远程终端形式展示。
- 手机端主要展示用户输入、AI 输出、任务状态、关键错误、完成摘要。
- 手机端聊天消息支持展开查看对应的原始 CLI 输出。
- 第一版不单独做完整远程终端主界面，但会保留原始 transcript 供排查。
- 第一版必须支持手机端停止任务。
- 停止能力至少包括强制关闭整个 Claude/Codex CLI 会话进程。
- 实现上可先尝试向 PTY 发送 Ctrl+C 进行软停止；如果无效，再允许用户结束会话进程。
- 手机端需要同时提供“停止当前任务”和“关闭会话”两个操作。
- “停止当前任务”尽量保留 CLI 会话，可继续输入新 prompt。
- “关闭会话”结束整个 Claude/Codex CLI 进程，只保留历史记录。
- 项目导入只允许在电脑端完成。
- 手机端只能查看和使用电脑端已导入的项目，不能输入任意本机路径，也不能浏览电脑文件系统。
- 手机端可以查看项目当前 Git 分支和变更状态。
- 第一版不支持手机端切换 Git 分支，启动会话时使用项目在电脑端的当前分支。
- 第一版手机端不提供独立 Git 客户端能力。
- Git 操作通过向 Claude Code CLI / Codex CLI 发送自然语言指令完成，例如提交、推送、查看 diff、整理 commit message。
- 手机端可以显示 Git 状态和变更摘要，但不直接提供 commit/push/discard 等专用按钮。
- 第一版不内置语音输入功能。
- Prompt 语音输入依赖手机系统输入法或第三方输入法，不属于本应用功能范围。
- 第一版不做任何手机通知。
- 任务完成、需要审批、任务失败、长时间无输出等状态只在手机 App 打开并连接时展示。
- 手机端形态可能包括微信小程序和独立 App。
- 第一版手机端形态选择 **独立 App 优先**。
- 独立 App 第一版采用跨平台方案，目标同时覆盖 iOS 和 Android。
- 独立 App 技术栈选择 Flutter。
- 第一版不自建云端中转服务。
- 第一版不要求用户自行配置 Tailscale / ZeroTier。
- 第一版由电脑端应用内置或引导内网穿透方案，让手机 App 能访问电脑端 Agent。
- 可选技术方向包括 Cloudflare Tunnel、ngrok、frp、自建 tunnel broker 等。
- 内网穿透方案选择第三方隧道和自建隧道都支持的方向。
- MVP 先使用 Cloudflare Tunnel 测试。
- 如果 Cloudflare Tunnel 集成过于复杂、体验不好或稳定性不足，后续重新评估自建云端中转服务器。
- 连接层需要抽象，避免业务协议和 Cloudflare Tunnel 强绑定。
- 后续可支持 ngrok、自建 frp、自研 tunnel broker 或云端中转服务。
- Cloudflare Tunnel 第一版目标是由电脑端应用内置 `cloudflared` 二进制，并在应用内引导用户登录、创建隧道和管理隧道地址。
- 需要重点调研 Cloudflare Tunnel 的账号授权、跨平台打包、隧道配置文件、token 保存、自动启动和更新策略。
- MVP 阶段要求用户使用自己的 Cloudflare 账号完成隧道授权。
- 不采用项目方统一 Cloudflare 账号代用户创建隧道。
- 如果 Cloudflare Tunnel 体验不理想，后期考虑自建云中转服务，而不是项目方托管 Cloudflare 账号。
- 这会降低自建业务云端复杂度和会话隐私风险，但仍需要处理隧道账号、访问鉴权、连接稳定性和公网入口安全。
- 第一版不做云端账号系统。
- 手机 App 与电脑端 Agent 通过二维码配对。
- 配对后手机获得设备 token。
- 电脑端还需要支持本地访问密码或设备授权管理，形成二维码配对 + 本地密码/设备授权的双重保护。
- 配对二维码包含电脑端访问地址和一次性配对 token。
- 手机扫码后需要输入本地访问密码或完成电脑端确认，绑定成功后才生成长期设备 token。
- 二维码不直接包含长期访问 token。
- 电脑端第一版需要提供已绑定手机设备管理。
- 设备管理包括设备名称、最后在线时间、最后访问地址、撤销设备、暂停设备访问、重新生成配对二维码。
- 电脑端应用形态选择桌面壳 + 本地 Web UI。
- 桌面壳负责 Windows/macOS 打包、托盘/菜单栏、开机启动、权限申请、本地服务生命周期。
- 本地 Web UI 负责项目导入、设备管理、会话管理、配对二维码、日志查看。
- 电脑端桌面技术栈选择 Tauri。
- Tauri 方案需要重点验证 Rust 侧 PTY、进程树管理、Windows ConPTY、macOS pseudo-terminal、托盘、开机启动和本地 WebSocket 服务能力。
- 电脑端 Local Agent 核心后端选择 Rust 实现。
- PTY、WebSocket、本地存储、进程管理、设备配对、项目管理、会话控制都优先放在 Rust/Tauri 后端中。
- Node.js Agent 不作为第一版默认方案，仅作为 Rust PTY 验证失败时的备选。
- 电脑端本地数据存储选择文件 JSON/YAML。
- JSON/YAML 用于保存项目、会话元数据、设备 token、配对 token、设置项和轻量审计信息。
- transcript 和运行日志建议按会话拆分为独立文件，避免单个配置文件过大。
- SQLite 不作为第一版默认方案，可作为后续会话历史和审计日志增长后的升级选项。
- 会话 transcript 默认永久保存，由用户手动删除。
- 第一版需要提供删除单个会话历史的能力，后续可增加批量清理或保留策略。
- 电脑端第一版需要支持开机自启和后台常驻。
- Windows 通过登录启动项或计划任务实现；macOS 通过 Login Items / LaunchAgent 实现。
- 桌面壳需要提供托盘/菜单栏状态入口，用于查看服务状态、打开本地 Web UI、暂停远程访问和退出应用。
- 第一版提供防休眠设置/提示。
- 电脑端可支持“任务运行时防止系统睡眠”，并提示用户配置 Windows/macOS 电源设置，确保远程任务期间电脑保持在线。
- 如果电脑已经睡眠、断网或 Agent 不可达，手机端显示电脑离线/连接断开。
- 远程唤醒 Wake-on-LAN 作为后续调研项，不进入第一版必须范围。
- 手机 App 退出、切后台、断网后，电脑端 Claude/Codex 会话继续运行。
- 手机重新连接后，应能看到当前会话状态和断开期间新增的输出。
- 同一个电脑端允许多个手机设备同时绑定、同时查看和控制会话。
- 会话 transcript 需要记录每条用户输入来自哪个设备。
- 第一版需要处理并发输入的顺序问题：同一会话内按电脑端 Agent 接收顺序串行写入 PTY。
- 多手机同时收到审批请求时，任意已授权手机都可以审批，先提交的选择生效。
- 审批请求需要唯一 ID；处理后其它手机端同步显示该审批已由某设备处理。
- 第一版只区分设备，不做用户身份系统。
- transcript 和审计记录显示输入来源设备，例如 iPhone、Android Phone，而不是用户账号。
- 电脑端需要支持多个项目同时运行多个会话。
- 不同项目可以同时运行 Claude Code CLI / Codex CLI 会话。
- 第一版不限制最大并发会话数，由用户自行控制。
- 手机端和电脑端需要清楚显示当前运行中的会话，避免用户误开过多任务。
- 第一版会话名称自动生成，不支持用户手动修改。
- 命名规则：项目名称 + 工具名 + 首个任务摘要。
- 首个任务摘要需要通过 Claude/Codex 或本地规则生成短标题，不采用简单截断作为最终策略。
- 摘要生成不能阻塞会话启动；可先显示临时名称，再异步更新为短标题。
- 会话历史采用两种组织方式：全局最近会话时间线 + 项目内会话列表。
- 手机端首页显示所有项目最近活跃会话；项目详情页显示该项目下的历史会话。
- 手机端第一版不提供历史会话搜索。
- 手机端只通过最近会话列表和项目内会话列表查找历史。
- 电脑端本地 Web UI 第一版不提供历史会话搜索。
- 第一版不提供文件查看或 diff 查看能力。
- 变更说明依赖 Claude Code CLI / Codex CLI 在聊天输出中总结。
- 手机端不直接展示 git diff 或文件内容。
- 电脑端本地 Web UI 第一版也不提供文件查看或 diff 查看。
- 用户需要查看详细代码变更时，仍使用本机 IDE 或 Git 工具。
- 第一版手机端需要内置常用 Prompt 模板。
- 模板示例包括：继续上一个任务、总结当前改动、运行测试并修复失败、提交代码、推送代码、解释当前错误、生成下一步计划。
- Prompt 模板只负责快速填充输入框，最终仍以用户发送的自然语言指令控制 Claude/Codex。
- 第一版支持用户自定义 Prompt 模板，包括新增、编辑、删除。
- 自定义 Prompt 模板保存在电脑端 Agent。
- 多个已绑定手机共享同一套模板。
- 第一版 Prompt 模板不按项目区分，所有项目共用一套模板。
- 第一版只配置全局默认启动工具，不配置项目级默认工具。
- 手机端启动新会话时默认选中全局默认工具，也允许用户切换 Claude Code CLI / Codex CLI。
- 第一版支持自定义 Claude/Codex CLI 启动参数。
- 启动参数只在电脑端高级设置中配置，不在手机端频繁选择。
- 可配置内容包括命令路径、默认参数、权限模式、模型参数、环境变量和 shell 类型等。
- Claude/Codex CLI 路径采用自动检测 + 手动覆盖。
- 电脑端优先从 PATH 检测 `claude` 和 `codex`，检测失败或用户有多版本需求时，可手动配置命令路径。
- 如果检测不到 Claude/Codex CLI，电脑端提供安装说明和官方链接。
- 第一版不自动安装 Claude/Codex CLI。
- 第一版不主动检测 Claude/Codex CLI 登录状态。
- 如果启动会话或执行任务因未登录/token 失效失败，直接将 CLI 错误展示给手机端和电脑端。
- 第一版不做任何远程日志、崩溃或错误上报。
- 诊断日志只保存在电脑本地。
- 第一版支持用户手动导出诊断日志包。
- 导出操作由用户主动触发；默认应避免包含完整源码、密钥和敏感 transcript。
- 诊断日志包完全不包含会话 transcript。
- 导出内容限定为应用运行日志、配置摘要、平台信息、版本信息、错误堆栈和连接状态等非会话正文信息。
- 敏感项使用系统安全存储，普通配置使用 JSON/YAML。
- Windows 使用 Credential Manager，macOS 使用 Keychain。
- 设备 token、本地访问密码 hash、隧道 token、敏感环境变量等不应明文写入普通配置文件。
- 电脑端第一版需要支持“暂停远程访问”开关。
- 暂停后保留电脑端本地会话运行状态，但拒绝手机端新连接或远程输入。
- 暂停入口应出现在托盘/菜单栏和本地 Web UI 中。
- 暂停远程访问时，第一版主要阻止新连接。
- 已有连接是否断开取决于具体内网穿透和连接层实现。
- 即使已有连接未断开，应用层也应能根据暂停状态限制后续远程操作。
- 手机端到电脑端的 HTTPS/WSS 能力取决于所采用的内网穿透服务是否提供 TLS。
- 公网访问场景应优先选择提供 HTTPS/WSS 的隧道方案，避免明文 HTTP 暴露远程控制接口。
- 第一版不做应用层端到端加密。
- 第一版依赖隧道 TLS、设备 token、本地访问密码和设备授权来保护通信。
- 电脑端 Agent 本地服务端口采用默认固定端口，端口冲突时自动选择可用端口。
- 配对二维码和连接信息中包含实际访问地址和端口。
- 电脑端 Agent 第一版只监听 `127.0.0.1`。
- 不直接监听局域网 `0.0.0.0`；手机外部访问通过本机隧道进程转发到本地 Agent。
- 电脑端和手机端通信采用 HTTP REST + WebSocket。
- REST 用于项目、设备、会话、模板、设置等管理操作。
- WebSocket 用于会话输出流、状态变化和审批请求。
- WebSocket 断线重连后，手机端按会话 transcript offset 请求补发增量输出。
- transcript 事件需要有递增序号或可定位 offset，便于断点续传。
- 会话 transcript 同时保存原始 PTY chunk 和语义事件。
- 原始 PTY chunk 用于还原 CLI 输出和排查问题。
- 语义事件用于手机端聊天展示、审批卡片和状态变化。
- 第一版语义事件只解析关键闭环：用户输入、AI 输出、审批请求、状态变化。
- 命令执行、文件修改、测试结果等细节第一版不做结构化解析，依赖 CLI 文本输出。
- 审批请求识别采用公共识别框架 + 工具专用 adapter 规则。
- Claude Code CLI 和 Codex CLI 分别维护自己的 approval detector，用于从 PTY 输出中识别审批提示和选项。
- 如果审批识别失败，手机端显示相关原始输出，并允许用户手动输入响应文本或按键。
- 该兜底能力用于应对 CLI 输出格式变化或 adapter 未覆盖的交互提示。
- 手机端第一版需要支持发送常用特殊按键。
- 常用按键包括 Enter、Ctrl+C、Esc、Tab、上下方向键、数字选择 1/2/3 等。
- 特殊按键主要用于审批、菜单选择、停止任务和原始输出兜底操作。
- 手机端普通 prompt 点击发送时自动追加 Enter。
- 特殊按键面板仍可单独发送 Enter，用于审批或兜底场景。
- 手机端第一版需要支持多行 prompt 编辑。
- 多行 prompt 发送时保留换行，并在末尾追加 Enter。
- 手机端发送多行长 prompt 时，第一版优先采用模拟粘贴方式写入 CLI。
- 技术上可验证并使用 bracketed paste，避免中间换行被 CLI 误判为多次提交。
- 手机端发送 prompt 前不做二次确认，点击发送即写入目标 CLI 会话。
- 危险操作确认依赖 Claude/Codex CLI 自身审批机制和手机端审批转发。
- 手机端第一版需要保存输入框草稿。
- 草稿应按会话保存，避免不同会话之间误用。
- 草稿保存在手机本地，发送成功后清空。
- 草稿不同步到电脑端，也不跨设备共享。
- 手机端第一版支持基础 Markdown 渲染。
- 重点支持代码块、列表、命令和基础格式，不追求完整 Markdown 能力。
- 手机端第一版支持复制输出内容。
- 复制范围包括单条消息、代码块和命令。
- 手机端第一版不支持分享会话输出。
- 手机端第一版只做浅色模式，不支持深色模式。
- 电脑端本地 Web UI 第一版也只做浅色模式。
- 第一版需要支持中文和英文界面。
- 手机端、电脑端和内置 Prompt 模板都需要纳入中英文文案管理。
- 默认语言跟随系统语言。
- 用户可以在设置中手动切换中文/英文。
- 第一版不内置完整产品帮助/引导，使用外部文档说明安装、隧道、配对和常见问题。
- 第一版外部文档需要覆盖安装、快速开始、隧道配置、手机配对、安全说明和常见问题。
- 第一版电脑端需要支持应用自动更新。
- 手机端通过应用商店、TestFlight 或安装包方式更新，不在应用内自建更新机制。
- Windows/macOS 正式签名安装包和 macOS notarization 后续产品化再做。
- MVP/第一版可先使用内部测试发布方式，但需要接受未签名应用的系统安全提示。
- 项目定位为开源免费软件。
- 第一版不做收费、订阅、license key 或商业授权机制。
- 开源许可证选择 MIT。
- 开源代码采用多仓库模式。
- 电脑端和手机端分别维护独立仓库。
- 电脑端相关文档放在电脑端仓库，手机端相关文档放在手机端仓库。
- 电脑端和手机端之间的协议定义放在电脑端仓库。
- 手机端按电脑端提供的接口版本和协议文档适配。
- 电脑端和手机端通信协议需要版本号。
- REST API 使用版本路径，例如 `/api/v1`。
- WebSocket 握手消息包含 protocolVersion，手机端需要做兼容性检查。
- 手机端和电脑端协议不兼容时，提示用户升级电脑端或手机端。
- 第一版需要自动化测试。
- 测试重点包括核心协议、Agent 会话管理、设备鉴权、WebSocket 断线续传、审批识别和 PTY 控制。
- PTY 交互建议用假 CLI 程序做集成测试，避免测试依赖真实 Claude/Codex 账号。
- 真实 Claude Code CLI / Codex CLI 端到端测试采用手动验收清单。
- 不把真实 CLI 账号、网络和额度依赖纳入稳定自动化测试。
- 第一版电脑端和手机端仓库都需要配置 CI。
- CI 至少覆盖格式检查、静态检查、自动化测试和基础构建。
- 微信小程序通知优先使用微信订阅消息。限制是通常需要用户主动订阅，很多场景是一次性订阅，不能等同于原生 App 的长期自由推送。
- 独立 App 第一版不接入系统/厂商推送通道，也不做专门通知服务。
- 第一版必须支持任务运行中的远程审批/确认。
- 当 Claude Code CLI / Codex CLI 出现审批选项时，手机端应尽量显示 CLI 的原始选项。
- 常见审批选项包括：允许、一直允许同类操作、不允许。
- 用户在手机端选择后，电脑端 Agent 将对应按键/文本写回 PTY 会话。
- 第一版不自建审批规则系统。
- “一直允许”只作为 CLI 原始选项转发，由 Claude Code CLI / Codex CLI 自己决定后续同类审批是否继续弹出。

### 2.1 最推荐的 MVP 技术路线

先做“本机 Agent 网关 + 手机 Web 控制台”，不要一开始做完整远程桌面。

推荐架构：

```text
手机浏览器 / 微信内嵌页 / PWA
        |
        | HTTPS / WebSocket
        v
公网中转服务 / 反向隧道
        |
        | 长连接
        v
开发电脑上的 Local Agent
        |
        +-- 托管 PTY 会话：claude / codex / gemini / aider
        +-- codex exec / codex exec --json
        +-- claude -p / Claude Agent SDK
        +-- 可选：窗口/UI 自动化适配器
        +-- git / test / build / shell
        +-- 文件变更与任务状态采集
```

这个路线的优势：

- 与 Claude Code、Codex 的自动化能力匹配。
- 能稳定支持多个会话并行运行、切换和恢复。
- 手机端只需要做任务输入、进度查看、审批、结果确认。
- 安全边界更清楚：暴露的是受控任务 API，不是整个桌面。
- MVP 能较快验证真实需求。

### 2.2 不建议第一版做的方向

- 不建议第一版直接做远程桌面/VNC/RDP 替代品。它能解决“看屏幕”，但不能很好解决 AI 任务编排、审批、会话续接、结果摘要。
- 不建议第一版依赖 UI 自动化去模拟在 Claude Code / Codex 输入框打字。CLI/PTY/SDK/headless 模式更稳定。
- 不建议直接把本机 shell 端口暴露到公网。这个项目的最大风险不是技术实现，而是安全。

### 2.3 输入/输出控制方式分层

为了支持 CLI、App、未来其它 AI 工具，需要把“控制某个工具”的方式抽象成 adapter：

| 控制方式 | 能否输入 | 能否读取输出 | 能否多会话 | 稳定性 | 适合对象 |
|---|---:|---:|---:|---:|---|
| 托管 PTY | 高 | 高 | 高 | 高 | Claude Code CLI、Codex CLI、Gemini CLI、Aider |
| 官方 headless/SDK | 高 | 高 | 高 | 高 | Codex exec、Claude SDK |
| tmux/screen 会话 | 高 | 中高 | 高 | 中高 | Linux/macOS 终端会话 |
| Windows Terminal/VS Code Terminal 既有进程接管 | 中 | 低到中 | 中 | 低到中 | 用户手动打开的 CLI |
| GUI Accessibility/UI Automation | 中 | 中 | 中 | 中 | Cursor、Trae、桌面 App、Electron App |
| 剪贴板 + 快捷键 + OCR | 中 | 低 | 低 | 低 | 兜底方案 |
| 远程桌面 | 高 | 视觉可见 | 中 | 中 | 兜底人工操作 |

关键判断：

- 如果进程由我们启动，最稳的是 **PTY**。
- 如果进程不是我们启动，但运行在 **tmux/screen** 里，可以通过 tmux/screen 控制。
- 如果进程已经运行在普通终端里，通常不能可靠地重新接管它的 stdin/stdout。
- 如果是 GUI App，只能靠系统可访问性 API、窗口自动化或 OCR，稳定性取决于 App 是否暴露控件文本。

## 3. 官方能力调研

### 3.1 Claude Code / Claude Agent SDK

Claude Code 当前有适合自动化的能力：

- Claude Agent SDK 可以作为库使用，让 agent 读文件、跑命令、搜索、改代码，支持 Python 和 TypeScript。
- SDK 内置 Read、Write、Edit、Bash、Glob、Grep、WebSearch 等工具。
- 支持 permissions、sessions、hooks、MCP、subagents、成本追踪等能力。
- Anthropic 文档明确说明第三方产品应使用 API key 认证方式，不应擅自转售或复用 claude.ai 登录和额度。

适合本项目的接入方式：

- MVP 阶段：本机调用 `claude -p` 或 Claude Agent SDK 执行单次任务。
- 进阶阶段：使用 Claude Agent SDK 自己实现任务流、审批流、会话管理和 hooks。
- GitHub 流水线阶段：使用 Claude Code GitHub Actions，通过 issue/PR 评论中的 `@claude` 触发任务。

### 3.2 Codex CLI

Codex 有非常适合自动化的 `codex exec`：

- `codex exec` 用于 CI、预合并检查、定时任务、脚本流水线等非交互场景。
- 默认只读沙箱；需要编辑代码时显式使用 `--sandbox workspace-write`。
- 支持 `--json` 输出 JSONL 事件流，事件包含 thread、turn、agent message、reasoning、command execution、file changes、MCP tool calls、web searches、plan updates 等。
- 支持 `codex exec resume --last` 或指定 session id 续接之前的非交互任务。
- 官方建议自动化场景使用 API key，并提醒工具输出可能包含敏感代码或数据。
- Codex 还有 SSH remote connections，但官方标注为 alpha，适合关注但不应作为第一版唯一基础。

适合本项目的接入方式：

- MVP 阶段：Local Agent 启动 `codex exec --json --sandbox workspace-write "<task>"`。
- 实时进度：解析 JSONL 事件流，转成手机端可读的进度、命令、文件变更、最终结果。
- 续接任务：保存 session id，支持手机端继续发“继续修复刚才的问题”。

### 3.3 GitHub Actions 路线

Claude Code 和 Codex 都有 GitHub/CI 方向能力。这个路线不是“远程控制本机”，而是“远程驱动仓库里的自动化开发”。

适用场景：

- 在手机上创建 issue 或 PR 评论。
- 用 `@claude` / `@codex` 触发代码实现、review、修复 CI。
- 生成 PR 后人工 review、合并。

优点：

- 不要求本机在线。
- 权限和审计依赖 GitHub，安全模型更成熟。
- 非常适合团队协作。

缺点：

- 无法直接利用本机环境、私有本地服务、未提交代码、IDE 状态。
- 交互颗粒度较粗，更像“远程派单”，不像“继续操作当前电脑上的会话”。

## 4. 方案对比

| 方案 | 描述 | 优点 | 缺点 | 适合阶段 |
|---|---|---|---|---|
| 本机 Local Agent + 托管 PTY + 手机 Web 控制台 | 本机常驻服务启动并持有 Claude/Codex 等 CLI 会话，手机通过中转输入/查看输出 | 最贴近目标；保留本机上下文；多会话稳定；输入输出可控 | 只能稳定控制由 Agent 启动的会话 | MVP 首选 |
| 本机 Local Agent + headless/SDK | 本机服务调用 `codex exec`、`claude -p` 或 SDK | 结构化输出强；适合自动化；安全边界好 | 不完全等同用户正在看的交互式 CLI/App | MVP 可并行 |
| 接管既有终端/窗口 | 扫描已有进程或窗口，尝试输入文本并读取输出 | 更符合“控制用户已经打开的工具”的直觉 | 跨 OS/跨工具不稳定；输出捕获困难 | 后续增强 |
| GitHub Actions 控制 | 手机通过 issue/PR 评论触发 AI agent | 不依赖本机；审计好；团队友好 | 不能继续本机未提交上下文 | 并行验证 |
| SSH / Tailscale / 远程终端 | 手机直接 SSH 到开发机，运行 CLI | 实现快；技术成熟 | 手机终端体验差；安全风险转嫁给 SSH | 原型验证 |
| 远程桌面 | 手机看电脑屏幕并操作 | 通用；无需适配工具 | 手机操作效率低；不适合 AI 任务流 | 兜底方案 |
| 自研完整 AI IDE 后端 | 不调用 Claude/Codex CLI，直接用模型 API 构建 coding agent | 可控性最高 | 成本和复杂度最高 | 后期产品化 |

### 4.1 多进程/多会话模型

手机端不应该直接展示一堆 PID。PID 对用户没有意义，而且进程可能重启。更好的抽象是“工作会话”：

```text
Workspace
  - id
  - name
  - repoPath
  - branch
  - lastGitStatus
  - allowedTools: claude-code-cli | codex-cli
  - defaultTool

ToolSession
  - id
  - displayName，例如 "Codex - 支付模块修复"
  - toolType: claude-code-cli | codex-cli | gemini-cli | cursor-app | trae-app | custom
  - controlMode: managed-pty | headless | sdk | existing-window | tmux | remote-desktop
  - status: idle | running | waiting-input | waiting-approval | completed | failed | disconnected
  - workspaceId
  - processId，可选
  - windowId，可选
  - ptyId，可选
  - transcript
  - lastActiveAt
```

手机端要支持：

- 查看电脑端已导入的项目列表。
- 选择项目后，指定用 Claude Code CLI 或 Codex CLI 启动新会话。
- 查看当前电脑上所有可控会话。
- 按项目、工具类型、状态筛选。
- 切换当前活动会话。
- 向指定会话发送文本。
- 查看指定会话的输出流。
- 会话断开后显示“可恢复/不可恢复”的状态。

本机 Agent 要支持：

- 导入项目目录，并保存为 Workspace。
- 校验项目目录是否存在、是否为 git 仓库、当前分支和变更状态。
- 创建托管会话：启动一个新的 Claude/Codex/Gemini CLI。
- 枚举托管会话：列出自己启动并持有的进程。
- 尝试发现既有会话：扫描进程、窗口标题、终端标签、tmux session。
- 绑定既有会话：仅在 adapter 能确认可输入、可读取输出时标记为可控。
- 释放会话：不一定杀死进程，只取消手机端控制绑定。

### 4.2 托管会话模式

这是最稳定的核心能力。

实现方式：

```text
Local Agent
  -> 创建 PTY
  -> 在 PTY 中启动 claude / codex / gemini
  -> 手机输入文本时，写入 PTY stdin
  -> 工具输出时，从 PTY stdout 读取
  -> 输出流推送到手机
```

为什么必须用 PTY，而不是普通 child_process：

- Claude Code、Codex、Gemini CLI 这类交互式工具通常会检测自己是否运行在真实终端里。
- 它们可能使用全屏 TUI、颜色、光标控制、readline、快捷键、确认提示。
- 普通 stdin/stdout 管道不一定能正确模拟用户终端。
- PTY 更接近真实终端，适合远程控制交互式 CLI。

可选库：

- Node.js: `node-pty`
- Go: `creack/pty`
- Rust: `portable-pty`
- Python: `ptyprocess`，但 Windows 支持要额外评估

MVP 推荐：

- Node.js + `node-pty`
- 每个 AI 工具会话对应一个 PTY。
- Local Agent 保存 PTY 输出缓冲区和历史 transcript。
- 手机端以“聊天 + 终端输出”的混合视图展示。

### 4.3 接管用户自主运行的既有进程

这个能力要谨慎定位。结论如下：

### 4.3.1 CLI 既有进程

如果 Claude/Codex 是用户自己在普通终端里启动的，后续再由我们的 Agent 接管通常很难稳定实现。

原因：

- 进程的 stdin/stdout 已经绑定到原终端。
- 另一个进程不能通用、可靠地“抢走”它的 stdin/stdout。
- 可以向窗口模拟键盘输入，但输出捕获只能靠窗口文本、屏幕缓冲区或 OCR。
- 不同终端实现差异很大：Windows Terminal、PowerShell 控制台、iTerm2、Terminal.app、VS Code Terminal、JetBrains Terminal 都不一样。

可行例外：

- 如果用户的会话运行在 tmux/screen 里，可以通过 tmux 命令发送按键并捕获 pane 内容。
- 如果工具本身提供 attach/resume/server 模式，可以通过官方机制恢复。
- 如果终端暴露可访问性文本或 shell integration，可以有限读取输出。

建议产品策略：

- 第一版不承诺“接管任意已打开 CLI”。
- 可以提供“从本应用启动新会话”作为主要入口。
- 可以提供“导入 tmux 会话”作为高级功能。

### 4.3.2 GUI App 既有窗口

Cursor、Trae、未来可能的 Codex App / Claude App 属于 GUI App 场景。

可能技术路线：

- Windows：UI Automation、WinAppDriver、PowerShell UIAutomation、AutoHotkey、OCR。
- macOS：Accessibility API、AppleScript、AXUIElement、Shortcuts、OCR。
- Linux：AT-SPI、xdotool、Wayland Portal、OCR。
- Electron App：如果有调试端口或插件 API，可以走更稳定的内部接口。

能力边界：

- 输入文本通常可以通过聚焦输入框、设置剪贴板、粘贴、回车实现。
- 读取输出取决于 App 是否把聊天记录暴露给系统可访问性树。
- 很多现代 App 的文本渲染可能不是标准控件，读不到结构化文本。
- OCR 能兜底，但难以区分新旧输出、代码块、按钮、错误提示。

建议产品策略：

- GUI App 支持应做成 adapter 插件，不作为核心假设。
- 每个 App 单独适配和验收。
- 对 Cursor/Trae 这类工具，应优先研究是否有 CLI、插件 API、MCP 或内部 extension 能力，而不是一开始做屏幕模拟。

### 4.4 多工具 Adapter 设计

为了未来支持 workbuddy、Gemini CLI、Cursor、Trae 等工具，电脑端应设计统一 adapter 接口：

```ts
interface ToolAdapter {
  toolType: string;
  controlModes: ControlMode[];

  discover(): Promise<DiscoveredSession[]>;
  start(options: StartSessionOptions): Promise<ToolSession>;
  attach(target: AttachTarget): Promise<ToolSession>;
  sendText(sessionId: string, text: string): Promise<void>;
  sendKey?(sessionId: string, key: KeyInput): Promise<void>;
  readOutput(sessionId: string, cursor?: OutputCursor): AsyncIterable<OutputEvent>;
  stop(sessionId: string): Promise<void>;
  detach(sessionId: string): Promise<void>;
  getStatus(sessionId: string): Promise<ToolSessionStatus>;
}
```

第一批 adapter 建议：

1. `pty-cli-adapter`
   - 负责所有标准 CLI 工具：Claude Code CLI、Codex CLI、Gemini CLI、Aider。
   - 支持多会话。
   - 由本应用启动进程。

2. `codex-headless-adapter`
   - 调用 `codex exec --json`。
   - 用于自动化任务、结构化事件、CI 风格任务。

3. `claude-sdk-adapter`
   - 使用 Claude Agent SDK。
   - 用于更深的工具编排和权限控制。

4. `tmux-adapter`
   - 发现、接入、控制 tmux 会话。
   - 适合 macOS/Linux 高级用户。

5. `gui-automation-adapter`
   - 后续适配 Cursor、Trae 等 GUI App。
   - 每个 App 需要单独做 selector、快捷键、输出读取策略。

## 5. MVP 功能范围

第一版只做必要闭环：

1. 本机 Local Agent
   - 导入和管理项目目录。
   - 保存项目名称、路径、默认工具、允许工具。
   - 向手机端提供项目列表。
   - 通过 PTY 启动 Claude/Codex CLI 会话。
   - 支持在指定项目目录下启动指定工具。
   - 维护多个 ToolSession。
   - 向指定 ToolSession 写入手机端发送的文本。
   - 捕获 PTY 输出流，并回传手机。
   - 可选支持 `codex exec --json` 等 headless 任务。
   - 保存任务状态、日志、最终结果、session id。
   - 读取 git diff，生成文件变更摘要。

2. 手机端
   - 登录。
   - 查看电脑在线状态。
   - 查看已导入项目列表。
   - 选择项目。
   - 选择使用 Claude Code CLI 或 Codex CLI 启动新会话。
   - 查看并切换多个 AI 工具会话。
   - 输入任务提示词。
   - 查看实时进度。
   - 查看原始终端输出和摘要输出。
   - 查看最终结果和 git diff 摘要。
   - 点击继续、停止、重试。

3. 中转服务
   - 管理用户、设备、项目、任务。
   - 手机和本机 Agent 之间通过 WebSocket 转发消息。
   - 不保存 API key，不执行代码。

4. 安全控制
   - Local Agent 默认只监听 `127.0.0.1`，不直接暴露公网。
   - 设备配对使用一次性 token / 二维码。
   - 任务执行白名单：只允许预配置项目目录。
   - 高危命令或大范围文件修改需要手机确认。
   - 所有任务、命令、文件变更留审计日志。

## 6. 建议技术栈

### 6.1 Local Agent

推荐：

- Node.js + TypeScript：更容易处理 child_process、WebSocket、前端共享类型。
- 或 Go：单文件部署更好，但接入生态和快速迭代不如 Node 方便。

第一版建议 Node.js：

- `execa` 或 Node `child_process.spawn` 启动 `codex exec` / `claude`。
- `ws` 或 Socket.IO 建立长连接。
- SQLite 保存任务、日志、session、设备配对。
- 使用 git 命令采集状态：`git status --short`、`git diff --stat`、`git diff --name-only`。

### 6.2 手机端

推荐：

- Next.js / React PWA。
- 手机浏览器优先，不急着做原生 App。
- 支持语音输入可以作为加分项，但不是 MVP 必需。

### 6.3 中转服务

推荐：

- Node.js / NestJS / Fastify。
- PostgreSQL 保存用户、设备、任务元数据。
- Redis 做在线状态、短期消息队列。
- WebSocket 做实时通信。

MVP 可以先简化：

- Local Agent 和 Web 控制台在同一个局域网或通过 Tailscale 访问。
- 或使用 Cloudflare Tunnel / Tailscale Funnel / ngrok 做临时隧道。

## 7. 核心数据流

### 7.1 发起任务

```text
手机提交 prompt
  -> 中转服务创建 task
  -> 推送给在线 Local Agent
  -> Local Agent 在指定 repo 执行 codex/claude
  -> 流式输出进度
  -> 中转服务转发给手机
  -> 完成后保存最终结果和 diff 摘要
```

### 7.2 继续任务

```text
手机点击继续并输入新 prompt
  -> Local Agent 找到上次 session id
  -> Codex: codex exec resume --last / resume <SESSION_ID>
  -> Claude: 使用 session / resume 能力或 SDK session 管理
  -> 输出继续流式转发
```

### 7.3 人工审批

第一版可以先粗粒度：

- 运行任务前选择权限模式：只读 / 允许编辑 / 允许运行测试。
- 执行结束后展示 diff，人工决定是否提交。

第二版再做细粒度：

- Local Agent 拦截高危命令。
- 手机端弹出审批：允许一次、拒绝、始终允许该项目。
- 审批结果回传给正在运行的 agent。

## 8. 主要风险

### 8.1 安全风险

这是最高优先级：

- 远程 prompt 等价于让 AI 在本机执行代码和命令。
- 如果账号被盗，攻击者可能读取源码、密钥、环境变量、数据库。
- 如果 Local Agent 暴露公网，风险会迅速放大。

应对：

- 不暴露 Local Agent 公网端口。
- 设备配对、短 token、强鉴权。
- 项目目录白名单。
- 命令权限分级。
- 默认只读，编辑和 shell 权限显式打开。
- 高危命令拦截：删除、密钥读取、系统目录访问、网络外传等。

### 8.2 会话一致性

不同工具的 session/resume 能力不完全一致。

应对：

- 不假设所有工具都能恢复完整交互上下文。
- 自己保存任务历史、prompt、输出、git diff。
- 对每次继续任务附加上下文摘要。

### 8.3 手机交互复杂度

手机不适合看大 diff 和长日志。

应对：

- 默认显示摘要。
- 日志折叠。
- diff 按文件分组，只展示关键变更。
- 提供“让 agent 总结当前状态”的按钮。

### 8.4 成本和失控任务

长任务可能消耗大量 token 和本机资源。

应对：

- 每个任务设置最大轮数、超时、预算。
- 任务运行中支持停止。
- 对连续失败的任务自动暂停。

## 9. 分阶段路线图

### Phase 0：验证 CLI 可控性

目标：证明本机脚本可以稳定驱动交互式 Claude/Codex CLI。

任务：

- 用 PTY 启动 `codex` 交互式 CLI。
- 用 PTY 启动 `claude` 交互式 CLI。
- 从脚本向 PTY 写入文本和回车。
- 捕获输出流，确认是否能拿到完整任务结果。
- 同时启动多个 PTY 会话，验证多会话切换。
- 验证任务运行中继续输入、停止、恢复显示。
- 并行验证 `codex exec --json`，作为 headless adapter。
- 验证 Claude 的 `claude -p` 或 Claude Agent SDK，作为自动化 adapter。

产出：

- 一个本地 CLI demo：
  - `remote-agent start --tool codex --repo <path>`
  - `remote-agent send <sessionId> "<prompt>"`
  - `remote-agent logs <sessionId>`
  - `remote-agent list`
- 一个多会话 transcript 存储文件。

### Phase 1：本机 Agent 原型

目标：本机服务可以接受远程任务并执行。

任务：

- Local Agent 常驻。
- 支持项目目录配置。
- 支持创建多个托管 PTY 会话。
- 支持会话列表、会话切换、会话命名。
- 支持向指定会话发送文本。
- 支持输出流 WebSocket 推送。
- 支持启动/停止/释放会话。
- 支持读取 git diff 摘要。

产出：

- `localhost` Web 页面或简单 REST API。

### Phase 2：手机 Web 控制台

目标：手机能完成“选择会话、发文本、看输出、继续任务”闭环。

任务：

- PWA 页面。
- WebSocket 实时日志。
- 电脑列表、项目列表、会话列表。
- 会话详情页。
- 输入框支持多行 prompt。
- diff 摘要。
- 继续/停止/重试。

产出：

- 手机浏览器可用的端到端 demo。

### Phase 3：安全和审批

目标：把 demo 变成可长期使用的个人工具。

任务：

- 设备配对。
- 用户登录。
- 项目白名单。
- 权限模式。
- 高危命令审批。
- 审计日志。

### Phase 4：产品化扩展

目标：支持多工具、多机器、多团队。

任务：

- 支持 Claude、Codex、Gemini CLI、Aider 等多 backend。
- 支持 workbuddy、Cursor、Trae 等工具 adapter。
- 支持发现和接入 tmux 会话。
- 探索 GUI App 自动化接管。
- GitHub Actions 集成。
- Slack/飞书/微信集成后续再评估。
- 任务模板和常用 prompt。
- 多设备管理。
- 团队权限与审计。

## 10. 下一步调研清单

优先回答这些问题：

1. Claude Code CLI 在 PTY 中运行时，是否能稳定接收远程写入的 prompt？
2. Codex CLI 在 PTY 中运行时，是否能稳定接收远程写入的 prompt？
3. 两者输出是否能从 PTY 流中完整捕获，还是会因为 TUI 控制字符导致难以解析？
4. 多个 PTY 会话同时运行时，资源占用、输出隔离、停止任务是否可靠？
5. 用户手动启动的 Claude/Codex CLI，是否有官方 attach/resume/server 能力？
6. macOS 上的 tmux/screen 是否能成为“接管既有 CLI 会话”的推荐高级模式？
7. Codex CLI 在本机的 `--json` 事件是否足够还原手机端进度？
8. Claude Code 当前本机 CLI 是否能稳定输出结构化事件，还是需要直接用 Claude Agent SDK？
9. Windows/macOS 上 Local Agent 启动 PTY、停止任务、捕获输出是否一致？
10. GUI App 场景下，Cursor/Trae 是否有插件 API、CLI 或可访问性文本可读？
11. 手机端展示什么信息最有用：完整终端、摘要、diff、还是“下一步建议”？
12. 本机 Agent 的最低安全边界是什么：只读、workspace-write、命令白名单、还是容器隔离？

## 10.1 第一版正式验收标准

第一版验收标准选择“接近可用版”，不是纯技术 demo。

第一版发布前至少需要满足：

- Windows 和 macOS 都可运行电脑端应用。
- 电脑端使用 Tauri + Rust Local Agent。
- 电脑端支持开机自启、后台常驻、托盘/菜单栏入口。
- 电脑端只监听 `127.0.0.1`。
- 电脑端内置或引导 Cloudflare Tunnel，使用用户自己的 Cloudflare 账号。
- 手机端使用 Flutter，覆盖 iOS 和 Android。
- 手机端可通过 Cloudflare Tunnel 连接电脑端。
- 支持二维码配对、本地访问密码、设备 token、设备管理和设备撤销。
- 支持导入项目，手机端只能使用已导入项目。
- 支持 Claude Code CLI 和 Codex CLI 路径自动检测与手动覆盖。
- 支持在指定项目下用 Claude Code CLI 或 Codex CLI 启动新会话。
- 支持多项目、多会话并行。
- 支持聊天式输入输出。
- 支持多行 prompt、模拟粘贴、发送时自动追加 Enter。
- 支持常用特殊按键。
- 支持审批识别、审批卡片、原始输出兜底和手动响应。
- 支持停止当前任务和关闭整个会话。
- 支持手机 App 断开后电脑端任务继续运行，重连后按 transcript offset 补输出。
- transcript 同时保存原始 PTY chunk 和语义事件，默认永久保存，用户手动删除。
- 支持 Prompt 模板，包括系统内置和用户自定义；模板保存在电脑端，所有项目共用。
- 支持基础 Markdown 渲染和复制消息/代码块/命令。
- 不做文件查看、diff 查看、Git 专用按钮、会话搜索、分享、通知、云端账号、远程日志上报。
- 支持中文和英文，默认跟随系统，允许手动切换。
- 电脑端支持自动更新；正式签名和 notarization 后续产品化再做。
- 电脑端和手机端仓库都配置 CI。
- 核心协议、Agent 逻辑、设备鉴权、断线续传、审批识别和 PTY 控制有自动化测试。
- 真实 Claude/Codex CLI 通过手动验收清单验证。
- 外部文档覆盖安装、快速开始、隧道配置、手机配对、安全说明和 FAQ。

## 11. 参考来源

- Claude Agent SDK overview: https://code.claude.com/docs/en/agent-sdk
- Claude Code GitHub Actions: https://code.claude.com/docs/en/github-actions
- Codex non-interactive mode: https://developers.openai.com/codex/noninteractive
- Codex remote connections: https://developers.openai.com/codex/remote-connections
- Codex GitHub integration: https://developers.openai.com/codex/integrations/github
- node-pty: https://github.com/microsoft/node-pty
- Microsoft UI Automation: https://learn.microsoft.com/en-us/windows/win32/winauto/entry-uiauto-win32
- Apple Accessibility: https://developer.apple.com/documentation/applicationservices/axuielement
