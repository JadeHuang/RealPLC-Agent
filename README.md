<p align="center">
  <img src="assets/realplc-icon.png" alt="RealPLC" width="80">
</p>

<h1 align="center">RealPLC Agent</h1>

<p align="center">
  <strong>让 AI 生成的 PLC 程序，进入真实工业软件完成闭环验证。</strong>
</p>

<p align="center">
  RealPLC AI × CODESYS × Siemens TIA Portal
</p>

<p align="center">
  <a href="https://www.realplc.com">官网</a> ·
  <a href="https://www.realplc.com/api/realplc-agent/releases/latest">官网版本与校验（Windows x64）</a> ·
  <a href="https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.67-rc.1">1.1.67 预发布候选</a> ·
  <a href="https://github.com/JadeHuang/RealPLC-Agent/issues">问题反馈</a> ·
  <a href="CHANGELOG.md">更新日志</a>
</p>

---

## 🚀 RealPLC Agent 是什么？

**RealPLC Agent** 是运行在 Windows 本地的工业软件连接组件。

它负责连接 **RealPLC AI** 与本机 PLC 开发环境，让 AI 不仅能够生成 PLC 程序，还可以进一步进入真实工程环境进行验证。

**RealPLC Agent 1.1.67（Windows x64）公开预发布候选 [v1.1.67-rc.1](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.67-rc.1)。** 基于原 1.1.67 构建，527 个安装载荷及 2 个嵌入资源完成完整性校验；未签名，独立干净 Windows、虚拟机连接及完整原生验证仍待验收。官网默认下载以[实际版本接口](https://www.realplc.com/api/realplc-agent/releases/latest)为准；GitHub Latest 保持 1.1.46。查看 [版本说明](docs/RELEASE_NOTES_v1.1.67.md)、[MT1](docs/MT1_v1.1.67.md) 和 [SHA-256](checksums/v1.1.67/RealPLC_Agent_V1.1.67_x64.exe.sha256)。

**RealPLC Agent 1.1.56（Windows x64）已在官网提供，GitHub 预发布 [v1.1.56-rc.1](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.56-rc.1) 已同步。** 本版为网络运行时兼容性修复构建，未完成干净机验收，不标记为 GitHub 稳定发行。查看 [版本说明](docs/RELEASE_NOTES_v1.1.56.md)、[MT1](docs/MT1_v1.1.56.md) 和 [SHA-256](checksums/v1.1.56/RealPLC_Agent_V1.1.56_x64.exe.sha256)。

GitHub 当前 Latest 发行仍为 1.1.46，保留 [版本说明](docs/RELEASE_NOTES_v1.1.46.md) 与 [SHA-256](checksums/v1.1.46/RealPLC_Agent_V1.1.46_x64.exe.sha256)。

修复 TIA 工程树的逻辑文件夹路径被误判为 Windows 文件路径的问题，保留原生文件夹层级。CODESYS Connector 0.1.4 随包文件与 1.1.45 完全一致。安装包未作 Authenticode 签名，请从官方渠道下载并核对 SHA-256。

### 公开预发布候选 · RealPLC Agent 1.1.53

1.1.53 是 Windows x64 公开预发布候选（v1.1.53-rc.1）。新增独立单 POU（FUNCTION / FUNCTION_BLOCK）验证的隔离范围、关闭及清理证据保护；CODESYS Visualization 候选的布局与回执也有更新。相关新增原生能力默认关闭，真实 IDE 编译、工程闭环、安装升级和设备运行仍待验收。

- [1.1.53 候选版本说明](docs/RELEASE_NOTES_v1.1.53.md) · [MT1 构建与验收记录](docs/MT1_v1.1.53.md)
- [公开预发布页面](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.53-rc.1)；安装包与校验文件已上传。该候选发布时官网和 GitHub 稳定入口均为 1.1.46；当前渠道状态见下方下载区。

---

## 🔄 CODESYS 闭环验证

传统 AI PLC 编程：

```text
需求
 ↓
AI 生成 ST
 ↓
人工复制到 CODESYS
 ↓
手动编译和修改
```

RealPLC Agent：

```text
用户需求
  ↓
RealPLC AI
  ↓
生成 ST
  ↓
RealPLC Agent
  ↓
CODESYS
  ↓
真实验证
  ↓
Diagnostics
  ↓
AI 分析 / 修复
  ↓
再次验证
```

我们的目标很简单：

> **AI 不再自己判断代码“应该可以运行”，而是交给真实 PLC 工程环境验证。**

---

## ✨ 主要功能

- 🤖 AI 生成 PLC Structured Text 程序
- 🔗 RealPLC Agent 本地连接
- ⚙️ CODESYS 工程闭环验证
- 🔍 获取真实验证结果
- 🧾 Diagnostics 诊断结果返回
- 🔄 支持 AI 分析错误并继续修复
- 📋 Agent 本地运行状态与日志
- 🛡️ 云端 AI 与本地工程环境分离
- 💽 在已就绪的本地固定磁盘上发现 CODESYS / TIA 安装
- 📂 支持手动选择非标准安装路径
- 🖥️ 改善 Windows 高 DPI、中文字体与窄窗口下的界面布局
- ✅ 构建时强制校验发布 EXE 与 Connector Manifest 版本
- 🔷 兼容 TIA Portal V21+ 模块化 Openness PublicAPI，同时保留旧版本入口识别
- 🎯 首次自动选择本机最高 TIA / CODESYS 版本，之后固定使用用户手动选择
- 🧰 CODESYS Scripting 缺失时可从 Agent 中直接安装或修复
- 📖 说明文档使用即时原生渲染，可用系统浏览器打开本地增强排版，无需 WebView2
- 📡 TIA 状态以真实 Openness 成功操作为依据，避免进程扫描误报“未运行”
- 🎛️ 多个 TIA 实例同时打开项目时要求明确选择 ProcessId，避免连接错误工程
- 🧪 CODESYS 增加实际 `--runscript --noUI` 能力验证，区分组件文件存在和真正可用
- 🗂️ TIA 与 CODESYS 的项目树、诊断、摘要和原始结果按工作区隔离
- 🕘 提供最近 30 天任务记录和“更多 → 检查软件更新”入口
- 🔷 增加 TIA Portal Project Discovery，获取项目、PLC 与 TIA 版本信息
- 📋 支持读取 Program Cycle OB 信息
- 🎯 支持 TIA Target Project
- 🧪 支持 Target Project 中的 SCL Validation / Compile
- 🔄 支持 Target Project 创建或复制，避免直接修改用户原始项目
- 🔌 增加 CloudBridge Job Contract 与 Validation Job
- 📡 完善 Worker → CloudBridge → Agent 的 Result 返回链路
- 🧰 Installer 自动注册 TIA Openness Worker 到 whitelist
- 🧹 Installer 卸载时自动清理 Worker 注册
- 📦 Release 支持构建到独立 staging folder，无需停止正在运行的 Agent
- 🧪 增加 CloudBridge、Worker 与 Target Job 的端到端测试
- 👁️ TIA Portal 可见验证：打开或创建工程、导入候选程序、原生编译并读取块级诊断
- 🔁 根据编译诊断在同一 Run 内导入修复候选并再次编译
- 🔐 首次 Openness 授权时提示用户在 TIA 窗口完成操作
- 🧩 修复原生验证建运行记录时运行计划 ID 超长导致的数据库写入失败
- ⚡ CODESYS 检测与本地服务检查改为后台执行，装有 CODESYS 的电脑上窗口不再周期性卡顿
- 🚀 窗口先于 AgentHost 出现，启动更快；重复启动会把已有窗口调到前台
- 🏷️ 主页直接显示所连接的 IDE 版本，例如 TIA V18、CODESYS SP21 P5
- 🧪 CODESYS IDE 打开时也可以验证 Scripting
- 🈶 带中文注释的 SCL 源文件完整导入 TIA Portal，变量声明不再丢失
- 🪟 TIA 验证结束后在编辑器中打开导入的程序（Main），窗口进入项目视图；从验证结果打开的工程同样如此
- 🔁 服务端重启后云端连接自动恢复，云端状态如实显示
- ⏱️ “保存并连接”“断开连接”和环境配置向导不再让窗口无响应
- 🧭 主窗口重新排版：侧栏按钮大小统一，概览页按“名称 / 值”对齐
- 🔎 缩放高于 100% 的显示器上，正文、列表、表格和标签页的文字更清晰
- 🌐 RealPLC 正式云端的地址随 Agent 内置，不会再出现空白，只需输入首次配对码
- 🔌 配对过的 Agent 启动后自动连接；从旧版本升级的电脑在第一次启动时自动获得这一设置
- 🎛️ 启动设置里的自动连接开关与云端连接对话框显示同一个保存值
- 🔑 Agent 不再在本机按配对当天的到期时间拦下凭据（凭据续期在云端上线配套改动后生效）
- 📮 云端不接收的任务结果不再无限重发
- 🗂️ AgentHost 写的日志到 20 MB 轮转，不再无限增长
- 🧪 Windows 繁忙时，CODESYS 验证以正常优先级启动，超时会报告最后到达的阶段
- 📝 支持将当前 TIA 工程另存为持久工作副本（`working-projects`），在工作副本内验证并按本机审批写回原工程
- 🪟 TIA 工程发现按版本枚举桌面已打开窗口，多窗口不再互相覆盖
- ⚡ 工作台显式一键升级请求继续校验下载源、SHA-256 与空闲状态，并保留 Windows UAC
- 🔒 网页被动更新仅在 Agent 本机已配置的可信 HTTPS 来源提供校验和匹配的更高版本时进入下载；未发版、来源不可达或同版本不再弹 Agent 对话框
- 📊 TIA 发现回执按互斥原因统计窗口缺项数量，不发送路径、工程名、PID 或源码

核心流程：

**Generate → Validate → Diagnose → Fix → Validate Again**

---

## 📥 下载

**统一下载入口：先核对版本，再下载对应安装包。** 两个渠道可能暂时不同步；不要用一个版本的 SHA-256 核对另一个版本。

### 1.1.67 预发布候选（非稳定版本）

- [GitHub 预发布](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.67-rc.1) · [EXE](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.67-rc.1/RealPLC_Agent_V1.1.67_x64.exe) · [SHA-256 附件](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.67-rc.1/RealPLC_Agent_V1.1.67_x64.exe.sha256) · [版本说明](docs/RELEASE_NOTES_v1.1.67.md) · [MT1](docs/MT1_v1.1.67.md)
- 文件：`RealPLC_Agent_V1.1.67_x64.exe`；大小：241,332,356 字节；SHA-256：`51fa514eaf3e342de82968864ac35bc557aad6cb8da72129d54d73c0256b2f67`；数字签名：未签名。

```powershell
Get-FileHash .\RealPLC_Agent_V1.1.67_x64.exe -Algorithm SHA256
```

### 官网当前版本与历史版本（以实际渠道为准）

- **官网当前 1.1.56**：[官网版本与校验信息](https://www.realplc.com/api/realplc-agent/releases/latest) · [官网下载](https://www.realplc.com/api/tia-agent/download) · [GitHub 预发布](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.56-rc.1) · [GitHub EXE](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.56-rc.1/RealPLC_Agent_V1.1.56_x64.exe) · [GitHub SHA-256](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.56-rc.1/RealPLC_Agent_V1.1.56_x64.exe.sha256) · [1.1.56 版本说明](docs/RELEASE_NOTES_v1.1.56.md) · [MT1](docs/MT1_v1.1.56.md)
- [GitHub 最新发行（当前 1.1.46）](https://github.com/JadeHuang/RealPLC-Agent/releases/latest) · [全部 GitHub 发行与预发布](https://github.com/JadeHuang/RealPLC-Agent/releases) · [1.1.46 版本说明](docs/RELEASE_NOTES_v1.1.46.md) · [v1.1.43 历史版本](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.43)

| 项目 | 官网当前构建 / GitHub 预发布 | GitHub Latest 发行 |
| --- | --- | --- |
| 产品版本 | `1.1.56` | `1.1.46` |
| 文件名 | 官网 `RealPLC-Agent-Setup-x64.exe`；GitHub `RealPLC_Agent_V1.1.56_x64.exe` | `RealPLC_Agent_V1.1.46_x64.exe` |
| 大小（字节） | 240,323,147 | 239,796,557 |
| SHA-256 | `1f21b2d5e9d0a2814f032dddfc3cbf529cf59e68af2c48466baa2b73b1a09975` | `60f9a7f8492ac8f6e1cf41bd52af7b6f6757a96201a808af738d56805e18047a` |
| 发布状态 | 官网版本接口已登记；GitHub v1.1.56-rc.1 附件已上传并核对；干净机与实际产品验收待验证 | 现有历史发行，保持不变 |
| 数字签名 | 未签名 | 未签名 |

安装包未签名，Windows 可能显示未知发布者。SHA-256 仅用于完整性核对，不替代数字签名。下载前查看官网版本接口，确认版本和 SHA-256；目前 1.1.56 已核对官网元数据、GitHub 安装包资产大小与摘要、本地构建记录，并重新下载核对 GitHub SHA-256 附件；未重新下载完整安装包。

```powershell
Get-FileHash .\RealPLC-Agent-Setup-x64.exe -Algorithm SHA256
```

[1.1.67 SHA-256](checksums/v1.1.67/RealPLC_Agent_V1.1.67_x64.exe.sha256) · [1.1.56 SHA-256](checksums/v1.1.56/RealPLC_Agent_V1.1.56_x64.exe.sha256) · [1.1.46 SHA-256](checksums/v1.1.46/RealPLC_Agent_V1.1.46_x64.exe.sha256)。根据实际下载来源及版本选用对应校验值。GitHub 1.1.56 请选择 [预发布 EXE](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.56-rc.1/RealPLC_Agent_V1.1.56_x64.exe) 并核对 [校验附件](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.56-rc.1/RealPLC_Agent_V1.1.56_x64.exe.sha256)；GitHub 自动生成的 Source code 压缩包不是安装包。

安装完成后启动：

```text
RealPLC Agent
```

按照 Agent 界面的提示连接 RealPLC 与 CODESYS / TIA Portal。

### 系统要求

- Windows 10/11 x64；安装程序需要管理员权限。
- CODESYS V3.5 SP15 及更高 Service Pack；首次运行默认选择已发现的最高版本，用户选择后保持固定。
- 需要官方 CODESYS Scripting 组件才能执行 IDE 自动化验证。
- TIA Portal Openness 支持传统 `Siemens.Engineering.dll` 入口及 V21+ `Siemens.Engineering.Base.dll` 模块化入口；需安装对应版本的 Openness 组件。
- TIA Portal 自动化功能需要本机安装对应版本的 TIA Portal。
- 安装程序在系统缺失时提供 .NET Framework 4.8 安装支持；文档查看不依赖 Microsoft Edge WebView2 Runtime。
- 需要网络连接 RealPLC 服务；PLC 工程验证在本机执行。

不同 OEM IDE、Profile、补丁版本和工程插件可能影响兼容性。遇到问题请在 Issue 中附上完整版本信息。

---

## 🧪 使用建议

安装候选版本前请保存工程及现有配置，保留 [v1.1.56-rc.1](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.56-rc.1) 和 [v1.1.46](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.46) 下载与校验记录。降级、配对保留和配置兼容性仍需独立验收，不建议未经测试直接覆盖工作电脑。亦可保留 [v1.1.43 历史版本](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.43)。

建议优先使用：

- CODESYS 测试工程
- TIA Portal 测试工程
- 工程副本
- Target Project
- 虚拟 PLC
- Sandbox 环境

> ⚠️ 请勿未经工程师确认，直接将 AI 生成的程序用于真实生产设备。

输送线启停演示（生成 → 编译失败 → 修复 → Rebuild 复验）：[docs/demos/conveyor-start-stop](docs/demos/conveyor-start-stop/)。

### 安全与数据边界

- CODESYS 验证链支持原生编译和 IDE Simulation，不自动下载到真实 PLC 或 Control Win / SoftMotion Runtime。
- TIA 验证优先使用 Target Project，避免直接修改用户自己的原始工程。
- 工程验证在本机环境、工程副本或 Target Project 中执行，云端与本地工程环境保持分离。
- 日志和验证数据保存在当前 Windows 用户的本地应用数据目录中。
- 提交 Issue 前请删除项目源码、访问令牌、设备密钥、客户名称和其他敏感信息。

详细说明请参阅 [数据与隐私说明](DATA_AND_PRIVACY.md) 和 [安全策略](SECURITY.md)。

---

## 🔜 下一步

### ⚙️ CODESYS

继续完善：

- AI 自动修复
- 多轮闭环验证
- Diagnostics 标准化
- 验证历史与报告
- Agent 稳定性

### 🔷 Siemens TIA Portal

v1.1.1 已打通可见 TIA 导入、原生编译和诊断回传，下一阶段将继续完善：

- TIA Portal 多版本兼容回归
- PLC 工程读取能力
- OB / FB / FC / DB 更完整的工程读取
- SCL 导入与工程集成
- Compile 能力增强
- Diagnostics 标准化
- AI 自动修复
- TIA 编译闭环验证
- 更完整的 Target Project 自动化

```text
RealPLC AI
     ↓
RealPLC Agent
     ↓
CloudBridge
     ↓
TIA Worker
     ↓
TIA Portal Openness
     ↓
TIA Portal
     ↓
Compile / Validation
     ↓
Result
```

---

## 🗺️ Roadmap

- RealPLC Agent 本地运行框架
- CODESYS 闭环验证
- 验证结果回传
- Diagnostics 基础链路
- AI 自动修复
- 多轮自动验证
- 验证历史与报告
- TIA Portal 多版本 Openness
- TIA Project Discovery
- TIA Target Project
- TIA SCL Validation
- TIA Compile 闭环
- CloudBridge / Worker 工程自动化
- 更多 PLC 开发平台

---

## 🐛 问题反馈

如果遇到：

- Agent 连接问题
- CODESYS 兼容问题
- TIA Portal 兼容问题
- 验证失败
- 安装问题
- Diagnostics 异常
- CloudBridge / Worker 问题

欢迎提交 [GitHub Issue](https://github.com/JadeHuang/RealPLC-Agent/issues/new/choose)。

提交问题时建议附带：

- RealPLC Agent 版本
- Windows 版本
- CODESYS 版本
- TIA Portal 版本（如适用）
- 错误截图
- Agent 日志
- Worker 日志（如适用）

更多排障信息请参阅 [支持说明](SUPPORT.md)。

---

## 🌐 About RealPLC

**RealPLC** 是面向 PLC 与工业自动化工程师的 AI 工程平台。

我们希望让 AI 从：

```text
PLC Code Generator
```

逐渐进化成为：

```text
PLC Engineering Agent
```

最终实现：

> **理解需求 → 生成代码 → 真实验证 → 发现错误 → 自动修复 → 再次验证**

🌐 **Website:** [https://www.realplc.com](https://www.realplc.com)

## 📚 项目文档

- [v1.1.67 候选版本说明](docs/RELEASE_NOTES_v1.1.67.md) · [MT1 构建与验收记录](docs/MT1_v1.1.67.md)
- [v1.1.56 版本说明](docs/RELEASE_NOTES_v1.1.56.md) · [MT1 构建与验收记录](docs/MT1_v1.1.56.md)
- [v1.1.46 发布说明](docs/RELEASE_NOTES_v1.1.46.md)
- [v1.1.41 历史发布说明](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.41)
- [v1.1.28-rc.1 预发布说明](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.28-rc.1)
- [v1.1.27-rc.1 预发布说明](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.27-rc.1)
- [v1.1.14 发布说明](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.14)
- [v1.1.4 发布说明](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.4)
- [v1.1.3 发布说明](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.3)
- [v1.1.2 发布说明](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.2)
- [v1.1.1 发布说明](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.1)
- [v1.1.0 发布说明](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.0)
- [v0.4.5 发布说明](docs/RELEASE_NOTES_v0.4.5.md)
- [v0.4.4 发布说明](docs/RELEASE_NOTES_v0.4.4.md)
- [更新日志](CHANGELOG.md)
- [兼容性说明](docs/COMPATIBILITY.md)
- [支持与问题反馈](SUPPORT.md)
- [数据与隐私说明](DATA_AND_PRIVACY.md)
- [安全策略](SECURITY.md)
- [第三方组件声明](THIRD_PARTY_NOTICES.md)
- [版本发布流程](docs/RELEASE_PROCESS.md)
- [许可声明](LICENSE.md)

---

<p align="center">
  <strong>RealPLC Agent · 官网当前 / GitHub 预发布 1.1.56 · GitHub Latest 1.1.46</strong>
</p>

<p align="center">
  AI × PLC × CODESYS × TIA Portal
</p>
