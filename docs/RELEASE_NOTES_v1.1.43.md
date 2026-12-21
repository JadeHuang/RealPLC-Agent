# RealPLC Agent 1.1.43 · Windows x64

发布日期：2026-12-21

## 改进

- 继承 1.1.42 的 TIA 精确版本选择和心跳能力上报。
- TIA Openness 硬件快照分别回读模块地址范围和原生离散通道；缺少位地址、位宽或 I/O 方向时不推测点位。
- 保留 CODESYS Connector 0.1.4 原组件。

## 下载与校验

- [官网下载](https://www.realplc.com/api/realplc-agent/download) · [GitHub Release](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.43)
- GitHub 安装包：`RealPLC_Agent_V1.1.43_x64.exe`；官网文件名：`RealPLC-Agent-Setup-x64.exe`，与 GitHub 安装包 SHA-256 一致。
- 大小：239,788,432 字节。 [SHA-256 校验文件](../checksums/v1.1.43/RealPLC_Agent_V1.1.43_x64.exe.sha256)。

## 验证范围与回退

安装包未签名。建议先在测试工程或副本验证；V18 通道方向、位地址、位宽、点位绑定及原生编译的完整现场验收仍待完成。未执行现场 PLC 下载或仿真。回退可保留 [v1.1.41](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.41) 安装包。
