# RealPLC Agent 1.1.29 · Windows x64

[官网下载](https://www.realplc.com/api/realplc-agent/download) · [SHA-256 校验文件](../checksums/v1.1.29/RealPLC-Agent-Setup-x64.exe.sha256) · [v1.1.28-rc.1 回退包](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.28-rc.1)

## 改进

- 覆盖升级时保留已有设备身份、配对和连接设置。处理设备密钥并发创建冲突；主动更换配对码失败时不清除原配对。
- 首次默认在 Windows 登录后静默启动，保留用户明确关闭的设置，可从托盘打开。
- CODESYS 增加运行前的设备归属、模式和数据核对，改进失败清理；无法确认身份时不复用旧窗口。
- TIA Worker 和 Cloud Bridge 区分工程占用和其他基线读取失败，不回传本地路径。

## 验证范围

官网包的登记摘要与本地 RC2 及 GitHub 草稿资产一致。安装程序未签名。同一安装包在 TIA 主机的覆盖升级、原生编译和回退还未完成验收；此前 R5 真机负例运行在 Agent 1.1.28，不是本包的验收。R5 网关和网页修复不在本 EXE 中。GitHub RC2 仍未公开。
