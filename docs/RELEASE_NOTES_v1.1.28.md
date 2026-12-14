# RealPLC Agent 1.1.28

状态：Windows x64 [工程台预发布](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.28-rc.1) · [下载安装包](https://github.com/JadeHuang/RealPLC-Agent/releases/download/v1.1.28-rc.1/RealPLC_Agent_V1.1.28_Setup_x64.exe)。

## 修复

- CODESYS 在隐私模式下仍可传递工程树中的逻辑应用路径，真实磁盘路径继续脱敏。逻辑路径缺失、无效或归属不唯一时，不默认选择其他应用。
- 关联工程编译前校验对象与应用路径一致，避免把原版或候选送进错误的应用。

## 验证范围

- 在 CODESYS SP21 Patch 5 和现役 1.1.27 加单脚本修复的合成工程上，已实测同轮读取、原版与候选原生重建和代码生成、回读及 ST、Diff、源码 ZIP 和原生工程下载；两次编译均为 0 错误、0 警告。
- 1.1.28 在本机完成覆盖安装，实际运行版本、原配对重连、HMI 和 Worker 已核对；未验证全新安装，也未在 1.1.28 重跑原生编译。TIA Portal 原生编译闭环未作为本版本通过项。上述验证不涵盖物理 PLC 行为。
- Windows 安装包未签名；下载后请使用配套的 [SHA-256 校验文件](../checksums/v1.1.28/RealPLC_Agent_V1.1.28_Setup_x64.exe.sha256) 核对下载字节。
