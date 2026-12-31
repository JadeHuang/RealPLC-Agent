# RealPLC Agent 1.1.67 · Windows x64 公开预发布候选

**版本：`v1.1.67-rc.1`。未签名，非稳定发行。** 原 1.1.67 安装载荷保留，不包含后续实验性的启动权限变更。官网默认下载以实际版本接口为准；GitHub Latest 1.1.46 保持不变。

## 改动与范围

- TIA Portal：包含受控桌面读取候选及相应本地组件，以精确窗口、工程和版本身份为前提；本版不声明新的 TIA 原生写入、编译或下装资格。
- CODESYS：保留持久工作区相关组件及标准 MAIN 模板；工程操作必须符合真实项目身份、实际能力和用户授权。
- AgentHost、UI、CloudBridge、本地 HTTP/MCP、Focus Worker 和 HMI 等组件随原 1.1.67 构建同步；继承 1.1.56 的安全网络运行时配置、安装身份及升级校验。
- 本次正式命名候选仅重新打包原 1.1.67 安装载荷，不改变工作组件内容，不自动访问或控制实际 PLC。

## 已验证与待验证

原构建双轮实际编译一致；本候选独立提取核对 527/527 安装载荷、2/2 嵌入资源（529/529）。安装包文件版本为 1.1.67.0。此证据不代表独立干净机安装、普通用户/管理员登录、虚拟机本地与云端连接、目标 IDE 原生闭环及升级回退全部通过。请参阅 [MT1](MT1_v1.1.67.md)。

## 下载与完整性

- 文件：`RealPLC_Agent_V1.1.67_x64.exe`（241,332,356 字节）
- SHA-256：`51fa514eaf3e342de82968864ac35bc557aad6cb8da72129d54d73c0256b2f67`
- [GitHub 预发布](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.67-rc.1) · [EXE](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.67-rc.1/RealPLC_Agent_V1.1.67_x64.exe) · [SHA-256 附件](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.67-rc.1/RealPLC_Agent_V1.1.67_x64.exe.sha256) · [仓库校验文件](../checksums/v1.1.67/RealPLC_Agent_V1.1.67_x64.exe.sha256)。
- [官网现有版本与校验信息](https://www.realplc.com/api/realplc-agent/releases/latest)以接口实时返回为准；[GitHub 现有 Latest](https://github.com/JadeHuang/RealPLC-Agent/releases/latest) 当前为 1.1.46。

未作 Authenticode 签名，Windows 可能显示未知发布者。SHA-256 仅核对文件完整性，不替代可信数字签名。仅从官方渠道下载，校验后在测试电脑或测试工程/副本内使用。公开上传后的资产摘要、下载与完整文件复算须另行实际核对。

## 环境与安全

目标环境为 Windows 10/11 x64，安装程序需管理员权限；CODESYS V3.5 SP15 或更高及相应 Scripting 组件；TIA Portal 需配套版本的 Openness；相应 .NET 运行时按安装提示配置。OEM 客制版本、虚拟机和具体 IDE 版本须按实际环境核验。连接 Agent 或 IDE 不等于连接物理 PLC，不等于授权写入、下载或控制真实设备。安装前请保留工程、配置和现有版本的安装包，回退须在独立环境先验证。

[兼容性](COMPATIBILITY.md) · [许可](../LICENSE.md) · [隐私](../DATA_AND_PRIVACY.md) · [安全](../SECURITY.md) · [支持](../SUPPORT.md) · [反馈](https://github.com/JadeHuang/RealPLC-Agent/issues)。GitHub 自动生成的 Source code 压缩包只包含公开仓库资料，不包含 Agent 产品实现源码。
