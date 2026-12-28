# MT1 · RealPLC Agent 1.1.56

本记录区分已验证的构建证据、临时现场 A/B 和未完成的正式产品验收；不代表稳定发行。

| 项目 | 结果 |
| --- | --- |
| Windows x64 安装包构建 | 通过；Inno Setup 实际构建退出码 0 |
| 版本组件 | 8/8 实际编译；对应 1.1.55 基线逐字节复现 |
| NET48 入口 | 6/6 PE 唯一 .NET Framework 4.8 目标框架属性与安全相邻配置校验 |
| 安装包载荷 | 520/520 前后 SHA-256 一致 |
| 受影响机器的 WSS 与 UI TLS 临时 A/B | 两项临时配置分别恢复；不是 1.1.56 完整安装验收 |
| 可信签名 | 未签名（NotSigned） |
| 官网版本元数据 | 1.1.56、240,323,147 字节及精确 SHA-256 一致 |
| GitHub 公开预发布资产 | [v1.1.56-rc.1](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.56-rc.1)；公开、非草稿；EXE 下载直链公开 HTTP 200、Content-Length 240,323,147；资产 SHA-256 与本地构建一致 |
| GitHub SHA-256 附件实际下载 | HTTP 200、97 字节、文本内安装包名称和 SHA-256 一致；附件摘要 `b41f878b576d7126d079a09813dbc7fbce91cac6dd668748444506da27d3e9d0` |
| 重新下载完整官网/GitHub 安装包后独立复算 SHA-256 | 待验证 |
| 干净 Windows 安装、升级、卸载 | 待验收 |
| 安装后真实 WSS 认证心跳及 UI HTTPS 检查、下载与 SHA-256 | 待验收 |
| 两个相邻配置分别缺失的独立负向测试 | 待验收 |
| 正式 CODESYS/TIA 原生闭环和网页一键升级 | 待验收 |

## 回归门禁

使用无历史手工配置残留的独立 Windows 测试环境；核对实际安装文件，分别测试 CloudBridge 的 WSS 与 UI 的 HTTPS。分别在独立可丢弃副本中测试各一个相邻配置缺失时的门禁；不得修改正常客户机器的工作配置。本次构建不自动访问、下载或控制实际 PLC，不扩大既有工程权限。

安装包：`RealPLC_Agent_V1.1.56_x64.exe`，240,323,147 字节，SHA-256 `1f21b2d5e9d0a2814f032dddfc3cbf529cf59e68af2c48466baa2b73b1a09975`。

[版本说明](RELEASE_NOTES_v1.1.56.md) · [GitHub 预发布](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.56-rc.1) · [EXE](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.56-rc.1/RealPLC_Agent_V1.1.56_x64.exe) · [SHA-256 附件](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.56-rc.1/RealPLC_Agent_V1.1.56_x64.exe.sha256) · [SHA-256](../checksums/v1.1.56/RealPLC_Agent_V1.1.56_x64.exe.sha256)
