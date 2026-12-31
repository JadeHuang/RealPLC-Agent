<p align="center">
  <img src="assets/realplc-icon.png" alt="RealPLC" width="88">
</p>

<h1 align="center">RealPLC Agent</h1>

<p align="center">
  <strong>懂控制，更懂你</strong><br>
  AI For Real Control
</p>

<p align="center">
  连接 RealPLC AI 与 Windows 本地 PLC 工程软件<br>
  The local engineering bridge for CODESYS and Siemens TIA Portal.
</p>

<p align="center">
  <strong>Windows x64</strong> · <strong>v1.1.67-rc.1 · 未签名候选 / Unsigned pre-release</strong>
</p>

<p align="center">
  <a href="https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.67-rc.1/RealPLC_Agent_V1.1.67_x64.exe"><strong>下载 1.1.67 候选版</strong></a> ·
  <a href="https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.67-rc.1">Release</a> ·
  <a href="https://www.realplc.com">官网 / Website</a> ·
  <a href="docs/COMPATIBILITY.md">兼容性 / Compatibility</a> ·
  <a href="https://github.com/JadeHuang/RealPLC-Agent/issues">反馈 / Issues</a>
</p>

> [!IMPORTANT]
> **1.1.67 是候选版，并非稳定发行。** 安装包未签名；建议在测试电脑、工程副本中使用。官网当前版本与 GitHub Latest 独立维护，请先核对版本及 SHA-256。

---

## 从控制需求，到原生编译验证

**RealPLC Agent** 是运行在 Windows 工程电脑上的连接组件，让 RealPLC AI 生成的 PLC 候选程序进入本地工程工具获取真实编译诊断。工程师掌握决策，AI 辅助分析和修复；原生工具验证不能用模型自检替代。

| 工程环节 | RealPLC Agent 的作用 |
| :--- | :--- |
| 连接 | 发现本机 CODESYS / TIA Portal，建立项目和版本上下文 |
| 验证 | 在实际已授权的 IDE 环境或测试工程中执行支持的验证 |
| 诊断 | 返回编译诊断与任务结果，支持进一步分析和复验 |
| 边界 | 保持工程身份、用户授权与设备操作边界，不等同于自动下装 |

```
RealPLC AI  ── ST / SCL 候选 ──► RealPLC Agent
       ▲                               │
       │                               ▼
       └── 诊断 / Diagnostics ── 本地 CODESYS / TIA Portal
```

[输送线启停演示：生成 → 编译失败 → 修复 → Rebuild 复验](docs/demos/conveyor-start-stop/) · **Generate → Validate → Diagnose → Fix → Validate Again**

## 下载 / Downloads

选择对应版本，不要混用不同版本的安装包与校验值。

| 渠道 | 版本与状态 | 下载 |
| --- | --- | --- |
| GitHub 最新候选 | **1.1.67-rc.1** · 未签名、非稳定 | [安装包 EXE](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.67-rc.1/RealPLC_Agent_V1.1.67_x64.exe) · [Release](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.67-rc.1) · [校验附件](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.67-rc.1/RealPLC_Agent_V1.1.67_x64.exe.sha256) |
| 官网默认版本 | 最近核对为 1.1.56，实际以接口返回为准 | [版本与校验信息](https://www.realplc.com/api/realplc-agent/releases/latest) · [官网下载](https://www.realplc.com/api/tia-agent/download) |
| 历史候选 | 1.1.56-rc.1 · 未签名 | [安装包 EXE](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.56-rc.1/RealPLC_Agent_V1.1.56_x64.exe) · [Release](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.56-rc.1) · [校验附件](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.56-rc.1/RealPLC_Agent_V1.1.56_x64.exe.sha256) |
| GitHub Latest | 1.1.46 · 历史发行，未签名 | [固定版本 v1.1.46](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.46) · [Latest](https://github.com/JadeHuang/RealPLC-Agent/releases/latest) |

[全部发行与预发布](https://github.com/JadeHuang/RealPLC-Agent/releases) · [更新日志](CHANGELOG.md)

### 1.1.67 候选版完整性

| 项目 | 实际发布信息 |
| --- | --- |
| 安装包 | `RealPLC_Agent_V1.1.67_x64.exe` |
| 文件版本 | 1.1.67.0 |
| 大小 | 241,332,356 字节 |
| Authenticode | 未签名（Windows 可能显示未知发布者） |

**SHA-256**

```text
51fa514eaf3e342de82968864ac35bc557aad6cb8da72129d54d73c0256b2f67
```

下载后在 PowerShell 中核对：

```powershell
Get-FileHash -LiteralPath '.\RealPLC_Agent_V1.1.67_x64.exe' -Algorithm SHA256
```

[仓库 SHA-256 文件](checksums/v1.1.67/RealPLC_Agent_V1.1.67_x64.exe.sha256)。校验值一致仅说明文件完整性，不代表数字签名或可用于生产。请勿绕过组织安全策略；GitHub 自动生成的 Source code ZIP 不是 Windows 安装程序，也不包含 Agent 产品实现源码。

<details>
<summary>历史安装包校验及回退资料 / Previous versions</summary>

| 版本 | 文件大小（字节） | SHA-256 |
| --- | ---: | --- |
| 1.1.56（官网 `RealPLC-Agent-Setup-x64.exe`；GitHub `RealPLC_Agent_V1.1.56_x64.exe`） | 240,323,147 | `1f21b2d5e9d0a2814f032dddfc3cbf529cf59e68af2c48466baa2b73b1a09975` |
| 1.1.46（`RealPLC_Agent_V1.1.46_x64.exe`） | 239,796,557 | `60f9a7f8492ac8f6e1cf41bd52af7b6f6757a96201a808af738d56805e18047a` |

[1.1.56 SHA-256](checksums/v1.1.56/RealPLC_Agent_V1.1.56_x64.exe.sha256) · [1.1.46 SHA-256](checksums/v1.1.46/RealPLC_Agent_V1.1.46_x64.exe.sha256) · [v1.1.43 历史发行](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.43)

保留安装包及校验记录。版本回退、配对保留与配置迁移的兼容性须在独立环境验证。

</details>

## 快速开始 / Quick start

1. **准备。** 保存工程和配置，保留当前可用安装包；优先使用测试工程或副本。
2. **安装。** 从上述官方渠道下载 Windows x64 安装包、核对 SHA-256，按安装提示操作。安装程序需要管理员权限。
3. **连接。** 打开 RealPLC Agent，按界面提示连接 RealPLC 服务。首次配对按实际界面输入配对码。
4. **选择工程环境。** 确认 IDE 版本、插件及目标项目；如有多个 TIA 实例，请明确选择正确实例。安装或发现组件不等于原生自动化已可用。
5. **验证。** 在授权测试工程中从 RealPLC 工作区发起验证，查看实际编译诊断，再决定是否修复和复验。

[详细兼容性说明](docs/COMPATIBILITY.md) · [排障与支持](SUPPORT.md)

## 平台与系统要求 / Compatibility

| 环境 | 基础要求 |
| --- | --- |
| Windows | Windows 10 / 11 x64；安装需管理员权限；.NET Framework 4.8 按安装提示配置 |
| CODESYS | V3.5 SP15 及以上，自动化验证需要对应官方 Scripting 组件 |
| Siemens TIA Portal | 需本机安装对应版本与 Openness；识别传统 Siemens.Engineering.dll 与 V21+ 模块化 PublicAPI |
| 网络 | 访问 RealPLC 服务的 HTTPS / WSS；工程验证在本机执行 |

上述是产品兼容目标，不代表本次候选已重新覆盖全部 Windows、IDE、OEM、Profile、Patch 和插件组合。具体能力取决于当前版本、工程与权限。

## 1.1.67 有什么变化？ / What's new

- **TIA Portal：** 包含受控桌面读取候选组件；实际读取依赖精确工程、版本和窗口身份，不意味着新增原生写入、编译或下装资格。
- **CODESYS：** 保留持久工作区相关组件和标准 MAIN 模板；原生操作须符合工程身份、能力与授权。
- **本地连接：** AgentHost、UI、CloudBridge、本地 HTTP/MCP、Focus Worker 和 HMI 随原 1.1.67 构建同步；继承 1.1.56 的网络运行时配置和升级校验。

### 验证状态

| 验证项 | 1.1.67 候选状态 |
| --- | --- |
| 原构建编译 | 两轮 12 个目标一致 |
| 候选安装内容 | 527 个安装载荷及 2 个嵌入资源，共 529/529 独立提取核对一致 |
| GitHub 发布 | 预发布及两份资产的服务器 SHA-256 已核对，与本机一致；完整重新下载复算尚未完成 |
| 可信签名 | 未完成 |
| 干净 Windows、普通用户及管理员启动、虚拟机连接、升级回退 | 待验收 |
| 真实 CODESYS / TIA 目标工程闭环 | 按环境单独验收，不宣称新增原生能力通过 |

[1.1.67 版本说明](docs/RELEASE_NOTES_v1.1.67.md) · [MT1 构建与验收记录](docs/MT1_v1.1.67.md)

## 安全、数据与工程边界

- 连接 Agent 或打开 IDE **不等于**授予实际工程写入、下装或物理 PLC 操作权限。
- CODESYS V1 验证链不自动下载到真实 PLC 或 Control Win / SoftMotion Runtime；TIA 验证优先采用 Target Project 或工作副本。
- 生成代码、原生编译通过、现场运行是不同级别的证据。未经工程师确认，不应将 AI 生成或修改的程序直接用于生产设备。
- 工程验证在本机执行；联网涉及 RealPLC 服务。日志与验证数据位于当前 Windows 用户的本地应用数据目录。
- 反馈问题前请脱敏令牌、配对码、设备密钥、工程源码及客户、项目和网络信息。

[数据与隐私](DATA_AND_PRIVACY.md) · [安全策略](SECURITY.md) · [第三方组件声明](THIRD_PARTY_NOTICES.md)

## 文档 / Documentation

| 主题 | 入口 |
| --- | --- |
| 使用与排障 | [兼容性](docs/COMPATIBILITY.md) · [支持](SUPPORT.md) |
| 1.1.67 | [版本说明](docs/RELEASE_NOTES_v1.1.67.md) · [MT1](docs/MT1_v1.1.67.md) |
| 1.1.56 | [版本说明](docs/RELEASE_NOTES_v1.1.56.md) · [MT1](docs/MT1_v1.1.56.md) |
| 1.1.53 | [候选版本说明](docs/RELEASE_NOTES_v1.1.53.md) · [MT1](docs/MT1_v1.1.53.md) · [预发布](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.53-rc.1) |
| 1.1.46 | [版本说明](docs/RELEASE_NOTES_v1.1.46.md) |
| 发布与许可 | [版本发布流程](docs/RELEASE_PROCESS.md) · [许可声明](LICENSE.md) |

<details>
<summary>更早的版本 / Release archive</summary>

[v1.1.41](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.41) ·
[v1.1.28-rc.1](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.28-rc.1) ·
[v1.1.27-rc.1](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.27-rc.1) ·
[v1.1.14](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.14) ·
[v1.1.4](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.4) ·
[v1.1.3](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.3) ·
[v1.1.2](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.2) ·
[v1.1.1](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.1) ·
[v1.1.0](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.0) ·
[v0.4.5](docs/RELEASE_NOTES_v0.4.5.md) ·
[v0.4.4](docs/RELEASE_NOTES_v0.4.4.md)

</details>

## Roadmap / 后续方向

持续完善 CODESYS 与 TIA Portal 多版本连接、工程上下文、多轮编译诊断和复验、工作区历史与报告。新原生能力按实际工程验证逐步开放，不将路线图视为已经可用的功能。

## 支持与反馈 / Support

欢迎通过 [GitHub Issue 模板](https://github.com/JadeHuang/RealPLC-Agent/issues/new/choose) 反馈。建议提供 Agent 版本、Windows 版本、IDE 完整版本（SP / Patch / Profile）、最小复现步骤与已脱敏截图或日志。详见 [支持说明](SUPPORT.md)。

本仓库是 RealPLC Agent 的官方公开安装包和文档发布仓库。产品实现源码未公开，软件采用 [RealPLC 专有软件许可](LICENSE.md)。第三方组件按各自许可证授权。

---

<p align="center">
  <strong>RealPLC · 懂控制，更懂你</strong><br>
  AI For Real Control<br>
  <a href="https://www.realplc.com">www.realplc.com</a>
</p>
