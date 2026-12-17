# RealPLC Agent 1.1.41 · Windows x64

[GitHub Release](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.41) · [官网下载](https://www.realplc.com/api/realplc-agent/download) · [SHA-256 校验文件](https://github.com/JadeHuang/RealPLC-Agent/blob/main/checksums/v1.1.41/RealPLC_Agent_V1.1.41_x64.exe.sha256) · [v1.1.31 回退包](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.31)

本包继承 1.1.31 发布之后的本地 QA 迭代（1.1.32–1.1.40，未单独发布），全部 Windows 组件重新构建为 1.1.41；CODESYS Worker 0.1.4 的组件文件与内置 Node 与上一 QA 包逐字节一致。

## 本版改进

- **网页一键更新**：只有 Agent 本机已配置的可信 HTTPS 来源确实提供校验和匹配的更高版本，才进入原有下载、空闲保护和 Windows UAC；未发版、来源不可达或同版本不再弹 Agent 对话框，不会切到手动更新。原因只在现有 Agent 更新入口和本地结构化日志中可见，不伪报安装成功。
- **TIA 窗口缺项诊断**：发现回执增加按互斥原因统计的数量，沿用同一可见性判据。不会多读一次工程，不发送路径、工程名、PID 或源码，不改变可选项目与操作权限，也不保证原本未显示的第三项会显示。

## 自 1.1.31 以来累积的 QA 迭代

- TIA 工程工作副本：支持“另存为工作副本”到 Agent 管理的 `working-projects` 目录，与验证副本分离并永久保留；可在工作副本内验证并按本机一次性审批写回原工程。
- 工作副本与验证副本判定只信任 Agent 记录（Agent 验证目录、副本登记记录、基线所有权标记），不再根据路径或名称字符串猜测；历史误标条目在打开或选档时自动恢复为普通用户工程。
- TIA 原生读回按对象类型选择扩展名（DB `.db`、PLC 数据类型/UDT `.udt`、SCL 块 `.scl`）。
- TIA 桌面工程发现按版本枚举已打开窗口，多窗口不再互相覆盖；工作台显式一键升级请求沿用下载源、SHA-256、空闲状态检查与 Windows UAC。
- 持久普通工程/工作副本的 Agent 窗口显示状态与对应诊断计数；不新增登记、不提升打开/关联/读写权限。

## 安装包与校验

| 项目 | 信息 |
| --- | --- |
| 文件名 | `RealPLC_Agent_V1.1.41_x64.exe`（官网下载名 `RealPLC-Agent-Setup-x64.exe`，同一文件） |
| 大小 | 239,786,045 字节 |
| SHA-256 | `37cd700e74d32e1744b2d08aed825d9f986e078e8ac54a4ad2ce8be34f20fd14` |
| 产品 / 文件版本 | 1.1.41 / 1.1.41.0 |
| CODESYS Worker | 0.1.4（未变更） |
| 数字签名 | 未签名（NotSigned） |

## 验证范围

本包为本地 QA 构建：TIA 合成回归 24 项、模拟更新路径 32 项通过；完整 Windows 安装包构建与逐文件校验通过。构建阶段未执行覆盖安装、Windows UAC、TIA 真机重读、PLC 操作；安装包未签名。官网云端发布与 GitHub Releases 使用同一 SHA-256 安装包。
