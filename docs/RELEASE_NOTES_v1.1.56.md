# RealPLC Agent 1.1.56 · 统一 Windows 网络运行时兼容性修复

**状态：官网版本接口已登记 1.1.56；GitHub 公开预发布 [v1.1.56-rc.1](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.56-rc.1) 附件已上传并核对。安装包未签名，尚未完成干净机及真实产品验收。当前 GitHub Latest 为 1.1.46。**

## 改动

- Agent UI、AgentHost、CloudBridge、Focus Worker、本地 HTTP 与 MCP 六个 .NET Framework 4.8 入口统一补齐目标框架声明与相邻运行时配置，使用 Windows 系统默认安全 TLS 和强加密。
- 修复网络运行时配置缺失引起的 WSS 建连失败及 UI HTTPS 检查更新的 SSL/TLS 错误。既有用户机器的两个进程分别通过受控临时配置 A/B 恢复；新构建实际干净安装仍待验证。
- 保留 1.1.55 的连接阶段诊断、有限异常类型和错误码，以及 CloudBridge 中文日志编码修复。原配对、身份保护、正式升级来源校验和 SHA-256 校验保留。不改变全局 TLS、注册表、证书信任或正式云端地址。
- HMI .NET 10 组件仅同步版本标签，没有新增现场写入、下载、硬件能力或工程权限。

## 构建与验证

Windows x64 包完成构建：八个版本化组件实际离线编译、逐字节复现对应 1.1.55 基线；六个 NET48 PE 唯一准确的目标框架属性和全部相邻配置校验通过；520 个载荷文件前后 SHA-256 校验通过。实际 Windows 安装、原生 IDE 和云端链路都必须另行验收。详见 [MT1](MT1_v1.1.56.md)。

## 下载与校验

- 官网版本信息：[查询入口](https://www.realplc.com/api/realplc-agent/releases/latest)；当前接口返回 1.1.56，下载地址为 [RealPLC-Agent-Setup-x64.exe](https://www.realplc.com/api/tia-agent/download)。
- 构建文件名：`RealPLC_Agent_V1.1.56_x64.exe`；大小：240,323,147 字节；SHA-256：`1f21b2d5e9d0a2814f032dddfc3cbf529cf59e68af2c48466baa2b73b1a09975`。
- [SHA-256 校验文件](../checksums/v1.1.56/RealPLC_Agent_V1.1.56_x64.exe.sha256)。本次核对官网元数据、GitHub 安装包资产大小及摘要、本地构建记录，并实际下载 GitHub 校验附件核对文本与 SHA-256，EXE 下载直链 HTTP 200、长度一致，未重新下载整个安装包。
- GitHub 公开预发布：[v1.1.56-rc.1](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.56-rc.1) · [EXE](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.56-rc.1/RealPLC_Agent_V1.1.56_x64.exe) · [SHA-256 附件](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.56-rc.1/RealPLC_Agent_V1.1.56_x64.exe.sha256)。GitHub 当前 Latest 为 [1.1.46](https://github.com/JadeHuang/RealPLC-Agent/releases/latest)，保持不变。

本安装程序未作 Authenticode 签名；请只从可信官方来源下载并在测试环境使用。SHA-256 核对完整性，不替代可信数字签名。GitHub 自动生成的 Source code 压缩包仅用于公开文档、校验文件、图片及演示，本仓库不含 RealPLC Agent 产品实现源码。

[兼容性](COMPATIBILITY.md) · [许可](../LICENSE.md) · [隐私](../DATA_AND_PRIVACY.md) · [安全](../SECURITY.md) · [支持](../SUPPORT.md)
