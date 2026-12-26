# RealPLC Agent 1.1.53 · Windows x64 公开预发布候选

**状态：公开预发布候选 v1.1.53-rc.1；产品版本 1.1.53。安装包和校验文件已上传。当前稳定版本、官网入口仍为 1.1.46。**

## 候选改动

- CODESYS 独立单 POU：增加私有临时工程的隔离范围、签名关闭、进程退出确认、文件身份核对及仅对已证明所属文件的清理保护。未知状态保留记录并阻止重复派发。该新增能力默认关闭。
- CODESYS Visualization：更新候选布局、稳定符号和应用相对表达式，区分布局设计与真实原生回读。原生能力默认关闭，待独立验证。
- 保留既有 Windows x64 组件；本地候选构建和组件映射核验通过。不将独立 Web、Gateway 候选描述为安装程序中已上线的功能。

## 本地验证情况

- Bridge x64 编译、组件映射核验与本地验收安装程序构建通过。
- Windows 合成文件清理与合成持久记录测试通过，验证范围仅限独立测试对象，不等于真实工程清理、原生 IDE 编译或实际设备运行。
- 覆盖安装、干净 Windows 环境验收、真实 CODESYS/TIA 原生闭环、实际 PLC 和网页端到端升级仍未完成。

## 发布范围

本次为公开预发布候选，不是稳定发行。安装程序构建已通过，但尚未获得可信 Authenticode 签名，也未完成覆盖安装、干净机或真实原生资格验证。安装包与校验文件均已上传；请仅用于验收，安装前核对实际附件的完整性。Inno Setup 官方许可允许符合条款的商用与分发，官方建议商业用户购买商业许可（[许可条款](https://raw.githubusercontent.com/jrsoftware/issrc/is-6_7_3/license.txt) · [商业许可说明](https://jrsoftware.org/inno-setup/purchase)）。

已上传安装包：`RealPLC_Agent_V1.1.53_x64.exe`，240,300,265 字节。[SHA-256 校验文件](../checksums/v1.1.53-rc.1/RealPLC_Agent_V1.1.53_x64.exe.sha256) 已登记；下载后仍应核对。

GitHub 自动生成的 Source code (zip/tar.gz) 仅包含此公开文档仓库的文档、校验文件、图片及 ST 演示，不包含 RealPLC Agent 产品实现源代码；安装请使用 Release 中的 EXE 附件。

当前稳定下载仍为 [1.1.46](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.46)。

[MT1 构建与验收记录](MT1_v1.1.53.md) · [兼容性](COMPATIBILITY.md) · [许可](../LICENSE.md) · [隐私](../DATA_AND_PRIVACY.md) · [安全](../SECURITY.md) · [支持](../SUPPORT.md)
