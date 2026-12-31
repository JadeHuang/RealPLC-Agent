# 更新日志

本项目遵循 [Semantic Versioning](https://semver.org/) 进行版本管理。预发布版本使用 `-alpha`、`-beta.N` 或 `-rc.N` 后缀；已发布的版本文件和标签不覆盖、不复用。

## [1.1.67-rc.1] - 2026-12-31（Windows x64 公开预发布候选）

- 基于原 1.1.67 的本地构建，保留 TIA 桌面读取候选、精确窗口与工程身份校验，以及 CODESYS 持久工作区、标准 MAIN 模板和相关本地验证组件。新增候选能力不代表实际原生操作已验收或可自动授权。
- 继承 1.1.56 的网络运行时和升级身份保护；本次安装载荷与原 1.1.67 一致，不引入后续实验性启动权限变更。保持安装升级身份、依赖和工程权限边界，不自动访问或下装真实 PLC。
- 原 1.1.67 双轮编译一致；本次 527 个安装载荷与 2 个嵌入资源共 529 项独立提取校验通过。安装包 `RealPLC_Agent_V1.1.67_x64.exe`（241,332,356 字节），SHA-256 `51fa514eaf3e342de82968864ac35bc557aad6cb8da72129d54d73c0256b2f67`，未作 Authenticode 签名。
- 本候选未完成独立干净机、虚拟机连接、完整原生工程闭环及升级回退验收；GitHub Latest 1.1.46 保持不变；官网默认下载以实际版本接口为准。公开资产上传后的下载及 digest 回读另行验证，不将构建证据冒充正式发布证据。

[GitHub 预发布](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.67-rc.1) · [EXE](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.67-rc.1/RealPLC_Agent_V1.1.67_x64.exe) · [SHA-256 附件](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.67-rc.1/RealPLC_Agent_V1.1.67_x64.exe.sha256) · [版本说明](docs/RELEASE_NOTES_v1.1.67.md) · [MT1](docs/MT1_v1.1.67.md) · [SHA-256](checksums/v1.1.67/RealPLC_Agent_V1.1.67_x64.exe.sha256)

## [1.1.56 / 1.1.56-rc.1] - 2026-12-28（官网已登记，GitHub 公开预发布）

- 六个 .NET Framework 4.8 入口统一明确目标框架声明和相邻运行时配置（Agent UI、AgentHost、CloudBridge、Focus Worker、本地 HTTP、MCP），使用 Windows 系统默认的安全 TLS 和强加密，未修改全局 TLS/注册表、证书信任或云端地址。
- 修复 1.1.54/1.1.55 配置缺失引发的 WebSocket 建连及检查更新 HTTPS SSL/TLS 问题。受影响机器上的两项独立临时配置 A/B 已确认恢复，但不等于新安装包干净机验收通过。
- 保留 1.1.55 的连接阶段诊断、异常类型和错误码，以及 CloudBridge 中文日志编码修复；保持原有配对、身份、升级来源和下载校验保护。
- HMI .NET 10 组件仅同步版本标签；八个版本化组件离线编译、六个 NET48 PE 目标框架及相邻配置、520 个载荷文件校验与 Windows x64 安装包构建通过。安装包未签名。
- 官网当前版本元数据已核对：1.1.56、240,323,147 字节、SHA-256 `1f21b2d5e9d0a2814f032dddfc3cbf529cf59e68af2c48466baa2b73b1a09975`。GitHub v1.1.56-rc.1 安装包及 SHA-256 附件均已上传，资产大小、摘要和下载的校验文本已核对一致。GitHub Latest 仍为 1.1.46；尚未完成的安装、原生验证不得认作稳定发行。

[官网版本入口](https://www.realplc.com/api/realplc-agent/releases/latest) · [GitHub 预发布](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.56-rc.1) · [EXE](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.56-rc.1/RealPLC_Agent_V1.1.56_x64.exe) · [SHA-256 附件](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.56-rc.1/RealPLC_Agent_V1.1.56_x64.exe.sha256) · [版本说明](docs/RELEASE_NOTES_v1.1.56.md) · [MT1](docs/MT1_v1.1.56.md) · [SHA-256](checksums/v1.1.56/RealPLC_Agent_V1.1.56_x64.exe.sha256)

## [1.1.53-rc.1] - 2026-12-26（公开预发布候选）

- CODESYS：新增独立单 POU 的私有临时工程、签名关闭、进程退出及文件身份核验与清理证据保护；未知状态保留记录，不自动重试或递归删除。新能力默认关闭。
- CODESYS Visualization：更新候选布局、稳定符号和原生回读证据设计；真实原生验证仍待完成。
- Windows x64 本地候选构建通过，完成组件映射核验和本地验收安装程序构建。未完成实际安装升级与真实工程闭环。
- 合成文件清理和持久记录测试已通过，不代表真实 IDE 编译或 PLC 实际运行通过。

[候选版本说明](docs/RELEASE_NOTES_v1.1.53.md) · [MT1 验收记录](docs/MT1_v1.1.53.md)。预发布安装包与校验文件已上传；现有 1.1.46 稳定入口保持不变。

## [1.1.46] - 2026-12-22

- 修复 TIA 工程快照误删逻辑文件夹路径的问题；保留原生工程树层级。
- TIA Portal V18 真实只读检验：248/248 XML 和 SHA-256 校验通过，无导出失败或截断；94 个文件夹、91 个嵌套，最深 5 层。未保存、编译或连接/下装 PLC。
- CODESYS Connector 0.1.4 随包 5 个文件与 1.1.45 完全一致。Windows x64 安装包未签名，请核对 SHA-256。

[GitHub Release](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.46) · [版本说明](docs/RELEASE_NOTES_v1.1.46.md) · [SHA-256](checksums/v1.1.46/RealPLC_Agent_V1.1.46_x64.exe.sha256)


## [1.1.43] - 2026-12-21

- 继承 1.1.42 的 TIA 逐版本能力上报和精确版本选择；关联工程按所需版本执行，不用默认最高版本替代。
- TIA Openness 硬件快照分别读取模块地址范围和原生离散通道；缺少位地址、位宽或 I/O 方向时不推测。
- CODESYS Connector 0.1.4 不变。Windows x64 安装包未签名；完整现场验收仍待完成。

[GitHub Release](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.43) · [版本说明](docs/RELEASE_NOTES_v1.1.43.md) · [SHA-256](checksums/v1.1.43/RealPLC_Agent_V1.1.43_x64.exe.sha256)

## [1.1.41] - 2026-12-17

基于 1.1.31 之后的本地 QA 迭代（1.1.32–1.1.40，未单独发布）：TIA 工作副本与只信任 Agent 记录的工作副本/验证副本判定、TIA 桌面多窗口工程发现、工作台显式一键升级、持久 Agent 窗口显示状态；本版网页被动更新仅在 Agent 本机已配置的可信 HTTPS 来源提供校验和匹配的更高版本时进入下载、空闲保护和 Windows UAC，未发版、来源不可达或同版本不再弹 Agent 对话框；TIA 窗口缺项发现回执按互斥原因统计数量，不发送路径、工程名、PID 或源码。安装包未签名；TIA 合成回归 24 项与模拟更新路径 32 项通过，构建阶段未执行覆盖安装、Windows UAC、TIA 真机重读或 PLC 操作。[版本说明](docs/RELEASE_NOTES_v1.1.41.md) · [SHA-256](checksums/v1.1.41/RealPLC_Agent_V1.1.41_x64.exe.sha256)

## [1.1.31] - 2026-12-16

TIA 工程关联体验优化：打开选择器自动轻量发现明确绑定的工程电脑上已打开的工程（不扫描目录、不读取 PLC/OB 内容），支持多进程/多版本并区分实时与缓存；工程登记新增用途与生命周期元数据，临时验证工程从普通关联入口排除且不能通过普通关联绑定；关联由用户显式确认，服务端校验 Agent、TIA 版本、工程身份与权限后持久化，确认后自动复用现有快照读取链路并分别呈现关联与读取状态；移除无打开工程自动新建回退，原生 TIA 新建入口移至工程面板。同时延续 CODESYS Connector 0.1.3 依赖准备与修复闭环，管理后台安装包与 Markdown 更新说明可一起选择上传，Agent 更新弹窗简单渲染 Markdown。安装包未签名；真实 TIA V18/V21 环境验收尚未执行。[版本说明](docs/RELEASE_NOTES_v1.1.31.md) · [SHA-256](checksums/v1.1.31/RealPLC_Agent_V1.1.31_Setup_x64.exe.sha256)

## [1.1.29] - 2026-12-15

RealPLC 官网下载入口已提供 Windows x64 安装包。改进覆盖安装后的设备身份及配对保留、登录后静默启动、CODESYS 运行前校验与失败清理，以及 TIA Worker 和 Bridge 的基线读取诊断。本包不包含单独部署的 R5 Gateway/Web 更新。安装包未签名；同包的 TIA 覆盖安装、原生编译和回退仍待验收。[版本说明](docs/RELEASE_NOTES_v1.1.29.md) · [SHA-256](checksums/v1.1.29/RealPLC-Agent-Setup-x64.exe.sha256)

## [1.1.28-rc.1] - 2026-12-14

修复 CODESYS 在隐私模式下误丢工程树应用路径的问题。关联工程编译会核对对象与应用归属，不再因路径缺失而默认选应用。[发布说明](docs/RELEASE_NOTES_v1.1.28.md) · [SHA-256](checksums/v1.1.28/RealPLC_Agent_V1.1.28_Setup_x64.exe.sha256)

## [1.1.27-rc.1] - 2026-12-14

CODESYS 读取窗口的身份不再只按 PID 判断。新版同时校验可执行路径和进程启动时间；PID 被 Windows 复用给 `wslhost` 等无关进程时，不再把它当成原来的 CODESYS 窗口，而是自动打开新窗口。无法确认身份、但原进程已经退出且工程没有被其他窗口占用时，也会自动重开；只有进程仍存活或工程被其他窗口锁定时才要求人工处理。读取失败的具体错误码会传到界面，不再统一显示为泛化错误。

验证：staged bundle 自检 PASS；合成工程原生重开 PASS；已占用窗口拒绝 PASS；复用 PID 自动重开 PASS；本机安装后真实工程读取 PASS。

安装包：`RealPLC_Agent_V1.1.27_Setup_x64.exe`，SHA-256 `bc693ee5b7c623f109d4eebbb76a2ca8567aef490713a7f3f1c5af0f5fa33e8c`。[发布页](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.27-rc.1)

## [1.1.26-rc.1] - 2026-12-12

TIA V18 的基线检查增加对西门子搜索子进程的识别，保留原有工程窗口保护。CODESYS 连接器核对单 FB 的实际编译覆盖，同一连接器在 SP21 Patch 5 的网页正例通过，负例回读 C32。完整 1.1.26 安装包的 V18 网页编译待现场复验。[安装包、校验值和验收范围](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.26-rc.1)

2026-12-13 更新本预发布安装包。1.1.26 宿主搭载新版 CODESYS 连接器，新增独立 FUNCTION 编译覆盖和工程占用检查。SP21 Patch 5 已用现有 Scripting 跑过配对自动就绪、真实网页编译正例和 C32 反例。干净 Windows 的自动下载安装仍待验收。[更新后安装包和 SHA-256](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.26-rc.1)

## [1.1.24-rc.1] - 2026-12-11

TIA 验证前的依赖检查会跳过注释和字符串中的示例名称。上一版会将这类名称误报为缺失的 UDT，阻止编译。新版对同一 SCL 工件通过预检，并保留对实际缺失类型的检查。验收包同时更新了 CODESYS 连接器。现场已确认升级后保留配对。若 V18 同时运行搜索子进程，正式验证仍可能在写入前返回 VALIDATION_BASELINE_STATE_UNKNOWN。[安装包和校验文件](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.24-rc.1)

## [1.1.23-rc.1] - 2026-12-11

Windows 工程台验收版。TIA Worker 递归查找设备组中的 PLC，桌面配置可按完整名称选择编译目标。CODESYS 修复流程在首次绑定前检查工程文件锁，识别已在独立窗口打开的工程。安装包及校验文件见 [GitHub 预发布页](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.23-rc.1)。

## [1.1.14] - 2026-12-03

从 RealPLC Agent 或工作台确认更新后，Agent 自动下载并校验安装包，等待执行中的作业结束，完成安装并重新打开 Agent。升级显示进度并保留 Windows 管理员授权。正式覆盖安装先退出旧 Agent 和占用 OPC UA 文件的 HTTP 进程。CODESYS SP21 可直接打开已验证的工程并返回窗口回执；聊天自动复用需要配套工作台。

## [1.1.6] - 2026-11-30

### 修复

- 调整 Windows Agent 登录任务和 CODESYS 验证子进程优先级，减少系统繁忙时后台启动超时。超时回执包含最后到达的阶段。
- 使用 CODESYS Scripting 4.2 的静默接口，并兼容较早版本。验证准备回执记录实际编译器版本。
- 使用 UTF-8 写回编译诊断和中文声明，修正任务配置中的程序引用导致的回读误判，并在隐私模式下验证工程身份。

在 CODESYS V3.5 SP21 Patch 5 上验证了环境准备、Rebuild、Generate Code 和对象回读。Windows 安装包未签名，发布页提供 SHA-256 校验文件。

[查看 v1.1.6 发布说明](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.6)

## [1.1.4] - 2026-10-12

> 正式 Release（公开测试）。云端连接不再需要客户操心：RealPLC 正式云端的地址随 Agent 内置，配对过的 Agent 启动后自动连接，Agent 不再在本机按 30 天截止凭据（续期在云端上线配套改动后生效）；云端不接收的任务结果不再无限重发，AgentHost 的日志有了大小上限。

### 修复

- 云端连接对话框的“云端地址”为空：“RealPLC 正式云端”这一条只在第一次生成地址列表时写入。之后列表一旦丢了它（唯一的连接被删除、这一条的地址为空，或列表文件损坏），对话框每次打开都是空地址；地址列表保存在用户配置里，重新安装也不会恢复。现在每次读取列表都会补回这一条；读不出来的列表文件会另存一份再重建。
- “RealPLC 正式云端”这一条不能再被改写或删除：选中它时“连接名称”“云端地址”为只读，“删除”不可用，只需填写首次配对码。局域网或私有部署的地址仍通过“新增”添加，可以编辑和删除。
- RealPLC 正式云端的地址统一：新写入的条目使用 `wss://www.realplc.com/api/agent-gateway/agent/ws`，与随包的后端配置一致；窗口程序自带的默认值此前仍是 `wss://realplc.com/api/openness/agent/ws`。两个地址通向同一个服务。
- 旧版本允许把“RealPLC 正式云端”这一条的地址改成别的服务器：这样的地址不会丢失，会成为单独的一条连接，并且仍是正在使用的那一条——对话框打开时选中它，启动设置里的自动连接开关也作用于它。
- “启动与常规”设置里的“Agent 启动后自动连接上次使用的云端”显示的是设置页自己保存的一份副本：在云端连接对话框里取消勾选后，设置页仍显示勾选，之后为别的设置点“应用”会把自动连接重新打开。现在两处显示的是同一个保存值。
- 凭据每 30 天必须重新配对：CloudBridge 按配对当天拿到的到期时间在本机拦下凭据，云端根本看不到它，也从不保存更晚的到期时间。现在 CloudBridge 不再按本地保存的到期时间拒用凭据，由云端决定是否接受，并把云端返回的新到期时间写回凭据文件。
- 云端不接收的任务结果不再无限重发：有一条 2026-09-02 写下的结果，到 2026-10-10 仍在重发，当天发了 1942 次，因为云端回的“找不到任务”被 CloudBridge 读成了“稍后再试”。现在这类答复和云端标为终局的答复都按终局处理；确实需要保留的结果按 30 秒起、逐次翻倍到 15 分钟的间隔重发；写下一天后仍未送达的结果移入 `rejected-job-results`，不再发送。
- AgentHost 写的日志不再无限增长：`cloud-bridge.log`、`http.log`、`agent-host.log` 以前只追加、不轮转，CloudBridge 那一份已到 35 MB。现在到 20 MB 轮转并保留 5 个旧文件，与 CloudBridge 按日期的日志使用同一组上限（`REALPLC_TIA_LOG_MAX_MB`、`REALPLC_TIA_LOG_FILE_COUNT`）。已经超过上限的日志不会被截短，而是整体改名为 `<名称>.1`。

### 变更

- “RealPLC 正式云端”默认勾选“Agent 启动时自动连接”。此前新建的这一条默认不勾选，配对时没有勾选的 Agent 重启后不会自动连接；而通过“新增”添加的连接默认勾选，启动设置里的开关也一直显示为勾选。现在配对一次后，Agent 每次启动都会自动连接。在对话框里保存或选中一条连接之前不会发起任何连接。
- 从旧版本升级的电脑，在 v1.1.4 第一次启动时为旧版本留下的这一条勾选一次；如果这台电脑已经用这一条的地址配对过，保存的连接配置也同时改为启动时连接，所以升级后的第一次启动就会自动连上，不需要打开对话框。这一步由 AgentHost 在连接云端之前完成（安装程序和开机自启都是先启动 AgentHost）。每台电脑只做一次，之后取消勾选不会被改回来；在启动设置里关掉过自动连接的电脑不做。

### 兼容性

- 已配对的 Agent 升级后无需重新配对：凭据与配对时使用的地址逐字符绑定，所以已保存着 RealPLC 云端地址的条目保持原样；需要重建这一条时，使用凭据里记录的地址。
- 升级后的第一次启动可能改变两项已保存的设置，都在上面说明了：旧版本留下的那一条的自动连接勾选，以及随之改动的连接配置里的 `autoConnect`。
- 升级后的第一次启动还可能移动两类文件：等待超过一天的任务结果移入 `rejected-job-results`；已经超过 20 MB 的 AgentHost 日志改名为 `<名称>.1`。
- Agent 的窗口程序、AgentHost、CloudBridge 有变化；本地 HTTP 服务、Worker、各连接器和 HMI Runtime 除版本号外没有变化。

### 验证

- Openness harness：120/120，其中云端地址列表的规则 107/107、CloudBridge 认证 48/48、任务结果确认 33/33、日志轮转 12/12。
- 发布校验 28/28、工程回归 10/10；HMI Runtime 自检、映射、端到端、基准测试通过。
- 在 v1.1.3 留下的配置上启动 AgentHost（不开窗口）的测试通过：勾选、连接配置、当次启动即发起连接。
- 界面响应性测试（使用真实 AgentHost）、直接启动测试、由 AgentHost 拉起启动的测试通过；其中包含从空地址列表打开云端对话框的检查，该检查在 v1.1.3 上失败。
- 在一台已配对的电脑上从 v1.1.3 升级安装：已安装的文件与构建产物逐个一致；AgentHost 启动 17 秒后云端连接完成认证，期间没有任何操作。
- 发布安装包：`RealPLC_Agent_V1.1.4_Setup_x64.exe`；同一文件另以固定文件名 `RealPLC-TIA-Agent-Setup-x64.exe` 提供。
- 安装包 SHA-256：`C7926F9C583F9599D33EE626092114110513D05AE04483A71D156C2DBFE925A3`。

### 已知限制

- 凭据续期要等 RealPLC 云端上线配套的网关改动后才生效；在那之前云端仍会在配对满 30 天时结束凭据，v1.1.4 届时和旧版本一样要求重新输入配对码。
- v1.1.3 中 TIA 相关的四处修复只在离线的 Openness 模拟环境中验证过：构建机没有安装 TIA Portal。
- 在缩放高于 100% 的显示器上，标签和按钮仍由系统放大显示，与已变清晰的文字相比略显模糊。GDI 缩放只在 200% 下核对过，125% 和 150% 未验。
- 安装包尚未使用可信代码签名证书签名。

## [1.1.3] - 2026-10-09

> 正式 Release（公开测试），让带中文注释的程序完整进入 TIA Portal、验证后窗口停在程序上，补上最后两处界面等待，让云端连接在服务端重启后自己恢复并修正云端状态的错误提示，重排主窗口布局，并让高分屏上的文字更清晰。

### 修复

- 带中文注释的程序导入 TIA Portal 后变量声明缺失、编译报出程序本身没有的错误：TIA 把不带 BOM 的源文件按系统 ANSI 代码页读取（中文 Windows 上是 GBK），中文注释末尾落单的一个字节会把换行一起吞掉，下一行（一条声明、一条语句或 END_VAR）就成了注释的一部分。现在源文件是 UTF-8 且不带 BOM 时，Worker 交给 TIA 一份带 BOM 的副本；原文件不改动，GBK 编码的源文件按原样导入。
- 在 Agent 打开的 TIA 窗口中完成验证后，窗口仍停在 Portal 视图：现在会在编辑器中打开程序的循环 OB（Main），窗口随之进入项目视图并停在这个块上；编译有错误的程序同样打开。只操作 Agent 自己打开的 TIA 窗口。
- 从验证结果在 TIA 中打开工程后看不到程序：TIA 加载完工程后，Agent 会在编辑器中打开 RealPLC 的程序循环 OB。只对 Agent 自己创建且之后无人改动的工程和验证副本这样做；其他工程，以及有未保存修改的工程，保持 TIA 打开时的样子。
- 整个程序作为一个源文件导入时，按文件名而不是块名查找生成结果：Worker 读不出带引号的块名（TIA 的块名都带引号）。在 Openness 支持“生成到用户分组”的 TIA 版本上，这类程序不论内容一律以“Generated object was created but not placed in the intended target folder”失败。现在按声明读取块名，程序的各个块留在 TIA 生成它们的位置。
- “保存并连接”和“断开连接”执行时窗口无响应（3～18 秒）：两者改为后台执行；请求进行中对话框显示“正在连接 / 正在断开”，两个按钮都不可点。
- 环境配置向导中点击步骤、“上一步”“下一步”“检测当前步骤”时窗口卡住；切到新步骤后，“下一步”要等这一步自己检测完才可点。
- 服务端重启或一时繁忙后 Agent 一直离线：服务端没能在时限内完成认证、或在自己一侧出错时，云端桥接进程把它当成凭证被拒而直接退出，此后没有任何东西会再把它启动。现在这类情况按掉线处理并自动重连，重连间隔逐次加长，直到认证成功；凭证确实被拒（配对码错误、已用过或已过期，凭证被吊销等）时仍然停止并给出原因。
- 云端桥接进程没有运行时，界面仍显示“连接已断开，正在自动重连”：配对码错误或缺失 20 秒后、连接状态下退出 Agent 后的下次启动、以及桥接进程意外退出后都会出现。现在保留桥接进程给出的原因；上次会话留下的状态显示“未连接”；桥接进程退出后显示“连接已中断”，并说明不会自动重连。
- 云端状态另外五处显示错误：连接失败的提示一秒后被更早的状态盖掉；桥接进程先于窗口启动时，它留下的“需要配对码”被当成上次会话的遗留；云端任务执行中对话框显示英文“busy”并允许“重新连接”（会中断任务）；桥接进程在任务中途被结束后，残留状态让之后的更新一律被拒、任务一直显示为执行中；“断开连接”不论是否成功都显示“已断开”。
- 底部状态栏“云端”一格显示的文字过长被折成两行，并可能在云端未连接时显示绿色的“HTTP 在线”：现在与顶部“云端”按钮显示同一个状态。
- 左侧流程按钮大小不一：CODESYS 工作区的两个按钮被拉到 74 像素高，TIA 工作区最后一个按钮比其余的高 3 像素，“清空”比所有流程按钮都大且不对齐。现在一律 40 像素高、上下对齐；“使用说明”不再整段加粗。
- 概览页：摘要改为“名称 / 值”对齐的列表，标题不再显示成“【CODESYS 云端验证】：-”，CODESYS 验证结果显示“通过”“L2 工业规则”而不是 `passed`、`L2_INDUSTRIAL_RULES`；右侧提示改为同字号的编号列表，两张卡片上下对齐。
- 状态卡的名称和值不再是同一种粗体、同一种颜色；工作区标题旁的说明在窄窗口下不再折成两三行，云端任务结束后不再停在“正在执行…”。
- TIA 工作区开场说明里“不导入 SCL、不保存项目、不下载 PLC”的说法已经过时，改为与按钮实际行为一致。
- 右下角更新提示里的“查看更新”按钮下半部分被截断。
- 窗口较窄时“云端”“本地服务”按钮的文字被挤成一字一行；窗口较矮时左侧栏的内容互相重叠、标签页只剩一百像素高。现在窗口变矮时依次收起使用说明、压低按钮和状态卡，最小窗口下标签页仍有 241 像素。
- 设置对话框中“工具与维护”按钮被拉伸到整个对话框高度；RealPLC HMI 对话框中“HTML HMI 项目”被折成两行。

### 改进

- 在缩放高于 100% 的显示器上（Windows 10 1703 及以上），正文、输入框、列表、表格和标签页的文字按屏幕实际分辨率绘制，不再发虚；布局不变，100% 缩放下与之前一致。
- 所有对话框和提示窗口的标题栏都使用 RealPLC Agent 图标。

### 验证

- Openness harness：117/117；CloudBridge target tests：38/38；CloudBridge 认证测试：39/39。
- 发布校验 28/28、工程回归 10/10；HMI Runtime 自检、映射、端到端、基准测试通过。
- 界面响应性测试（使用真实 AgentHost）、直接启动测试、由 AgentHost 拉起启动的测试通过。
- 发布安装包：`RealPLC_Agent_V1.1.3_Setup_x64.exe`；同一文件另以固定文件名 `RealPLC-TIA-Agent-Setup-x64.exe` 提供。
- 安装包 SHA-256：`8848CC3D9D85F55D6F83D84D571EA755CAC842F9C9B3A18DD6F0515F196F27C5`。

### 已知限制

- TIA 相关的四处修复只在离线的 Openness 模拟环境中验证过：构建机没有安装 TIA Portal。仍需在装有 TIA Portal 的电脑上确认三件事：带 BOM 的副本被完整读取；打开 OB 后窗口离开 Portal 视图；同一窗口里第二次验证能替换编辑器中开着的块。
- 在缩放高于 100% 的显示器上，标签和按钮仍由系统放大显示，与已变清晰的文字相比略显模糊。GDI 缩放只在 200% 下核对过，125% 和 150% 未验。
- 安装包尚未使用可信代码签名证书签名。

## [1.1.2] - 2026-10-09

> 正式 Release（公开测试），解决界面卡顿、加快启动，并在主页显示所连接的 IDE 版本。

### 修复

- 装有 CODESYS 的电脑上窗口每隔几秒卡住：CODESYS 状态检测改为只查官方安装位置、结果保留 30 秒，并移到后台执行；Agent 留在托盘时也不再长时间占用一个 CPU 核。
- CODESYS Connector 对话框要等检测完成才出现：现在立即打开，检测结果随后填入。
- “启动/检查本地服务”“打开 Data Studio”、RealPLC HMI 对话框、“加入 Openness 用户组”和开机自启设置执行时窗口无响应。
- 云端连接停止后的 20 秒内，窗口每秒卡顿一次。
- 运行中捕获的错误不再显示为“启动失败”。

### 改进

- 窗口不再等 AgentHost 启动完成才出现；重复启动 Agent 会把已有窗口调到前台。
- 主页的平台按钮和状态栏直接显示所连接的 IDE 版本，例如“TIA V18”“CODESYS SP21 P5”；鼠标悬停可查看完整版本和安装路径。
- CODESYS IDE 打开时也可以验证 Scripting，耗时约为平时的两倍。
- 修复重连 TIA 时，同样提示用户在 TIA 窗口完成 Openness 授权。

### 验证

- Openness harness：106/106；CloudBridge target tests：33/33。
- 发布校验与 HMI Runtime 自检通过。
- 界面响应性测试、直接启动测试、由 AgentHost 拉起启动的测试通过。
- 同一台开发机、同等负载下与 v1.1.1 对比：启动到窗口显示 33 秒 → 3～5 秒；空闲时最长无响应 9.8 秒 → 0.1～0.2 秒；打开 CODESYS Connector 对话框 44 秒 → 0.5～2 秒；托盘空闲时占用一个 CPU 核的 56% → 1～4%。
- 发布安装包：`RealPLC_Agent_V1.1.2_Setup_x64.exe`；同一文件另以固定文件名 `RealPLC-TIA-Agent-Setup-x64.exe` 提供。
- 安装包 SHA-256：`265AEC60F28BE8B57C23653C333288CEE6B682681390914676829DC1EE45D779`。

### 已知限制

- “连接云端”和环境向导中的用户组检查仍在界面线程执行，通常不到一秒。
- 程序尚未声明 DPI 感知，在缩放高于 100% 的显示器上由系统拉伸显示。
- 安装包尚未使用可信代码签名证书签名。
- 当前构建机未安装 TIA Portal，TIA 相关改动仍需在装有 TIA Portal 的环境验收。

## [1.1.1] - 2026-10-01

> 正式 Release（公开测试），完善可见 TIA Portal 验证链路。

### 改进

- 在可见的 TIA Portal 会话中完成验证与修复：打开或创建验证工程、导入候选程序、执行原生编译并返回块级诊断；同一次运行内可导入修复后的候选程序再次编译。
- Openness 进度与编译诊断按事件顺序上报，工作区可以显示 TIA 当前在做什么。

### 修复

- 运行计划审批 ID 不再被截断，自动原生验证建立运行记录时不再因数据库字段长度失败。

### 验证

- Openness harness：101/101；CloudBridge target tests：33/33。
- 发布校验与 HMI Runtime 自检通过。
- 发布安装包：`RealPLC_Agent_V1.1.1_Setup_x64.exe`。
- 安装包 SHA-256：`A7C16A1ED357FFD02C7743DC906BC8C06CD428B569BDBED1C1FAFE8BEA6CF74A`。

### 已知限制

- 首次 Openness 授权仍需用户在 TIA 窗口中确认。

## [1.1.0] - 2026-09-29

> 正式 Release（公开测试），完善 TIA Portal 自动化、Worker、CloudBridge 与目标项目编译链路。

### 新增

- TIA 项目发现：获取已打开的 TIA 项目、PLC、TIA Portal 版本和 Program Cycle OB 信息。
- Target Project：`validate-scl` 可在指定的目标项目中编译；目标项目不存在时自动创建或复制，不直接修改用户自己的原始项目。
- CloudBridge Job Contract 与 Validation Job，打通 Agent → CloudBridge → Worker → TIA Portal → Result 的返回链路。
- Data Studio 支持将 HMI 画面与 OPC UA 变量绑定。

### 改进

- 安装程序自动把 TIA Openness Worker 注册到 whitelist，卸载时清理。
- Release 可以构建到独立的 staging 目录，打包时无需停止正在运行的 Agent。
- 改进 HMI Activation 流程，激活失败时不留下运行中的残余。

### 验证

- 发布安装包：`RealPLC_Agent_V1.1.0_Setup_x64.exe`。
- 安装包 SHA-256：`C46DA71EE81E5DCC93A241B6276056F8E4F9064334C447F509AC53F86BB778DA`。

## [0.4.5] - 2026-09-17

> 正式 Release（公开测试），统一默认 RealPLC 云端地址并发布 Windows x64 安装包。

### 变更

- 默认 RealPLC 云端 WebSocket 地址统一为 `wss://www.realplc.com/api/agent-gateway/agent/ws`。
- 产品、程序集、TIA Connector manifest 和安装器元数据统一为 `0.4.5`。
- 已有用户配置不被覆盖；新安装或重新生成默认配置时使用新地址。
- 发布页同步提供安装包 SHA-256 校验文件。

### 验证

- 完整 Release Rebuild 通过。
- 六个 RealPLC EXE 的文件版本均为 `0.4.5.0`。
- 发布安装包：`RealPLC_Agent_V0.4.5_Setup_x64.exe`。
- 安装包 SHA-256：`E0C69AB751575671FF636BC6F0C68731DC9328501FF8DB4D8CB30148208D5EFB`。
- 安装包当前尚未使用可信代码签名证书签名。

### 已知限制

- 当前构建机未安装 TIA Portal，TIA Openness 的最终连接仍需在目标 Windows 环境验收。

## [0.4.4] - 2026-09-15

> 正式 Release（公开测试），用于验证 v0.4.3 → v0.4.4 自动升级。

### 修复

- TIA 状态改用最近一次真实 Openness 成功操作作为连接证据，避免已能读取快照却显示“未运行”。
- 多 TIA 实例同时打开项目时要求明确选择 `ProcessId`，避免静默连接到错误工程。
- TIA 环境向导收敛为六步，移除源码构建、Mock Gateway、云端、MCP 和本地 HTTP 等无关阻断项。
- CODESYS 编译、仿真和测试阶段独立呈现，后续阶段失败不再覆盖已经通过的编译结论。

### 改进

- CODESYS 增加实际 Scripting 能力验证，以及安装/修复入口；首次选最高版本，用户保存后固定。
- TIA 与 CODESYS 工作区结果完全隔离；增加最近 30 天任务记录和手动检查更新入口。
- 云端状态文件使用原子写入，并识别过期状态。
- Markdown 说明使用本机即时阅读器，增强排版交给系统浏览器，不依赖 WebView2。

### 验证

- 完整 Release Rebuild 通过，六个 EXE 的文件版本均为 `0.4.4.0`。
- UI 自动回归通过，覆盖 150% DPI、TIA 连接证据、CODESYS 阶段状态和对话框布局。
- v0.4.4 Release regression：22/22 通过。
- CODESYS Doctor 确认 SP21 Patch 5、Scripting 4.2.0.0 及两个仿真 Runtime 已发现；完整无界面运行在本机超时，因此仍需用户点击“验证 Scripting”完成环境验收。

### 已知限制

- 安装包尚未使用可信代码签名证书签名。
- 当前构建机未安装 TIA Portal，TIA V21+ 与各旧版本仍需在对应真机完成最终 Openness 验收。

## [0.4.3] - 2026-09-11

> 早期公开测试版（Pre-release）

### 新增

- 支持 TIA Portal V21+ 模块化 Openness PublicAPI，并兼容传统版本入口。
- TIA 与 CODESYS 首次运行自动选择本机最高版本，后续保持用户选定版本。
- CODESYS 配置窗口增加 Scripting 安装/修复入口。
- 文档说明改用即时原生渲染，并支持系统浏览器打开本地增强排版。

### 改进

- 默认云端连接改为 RealPLC 正式云端，并保留已有用户配置。
- 优化高 DPI 下按钮、版本选择框、说明区域、状态栏和详情区域布局。
- 精简主窗口、“更多”菜单和托盘菜单中的重复功能。
- 删除 WebView2 编译、运行及安装依赖，改善首次打开速度和安装成功率。

### 验证

- CODESYS：97 项测试通过，类型检查通过。
- TIA 离线验证：48/48 通过；SimaticML：53/53 通过。
