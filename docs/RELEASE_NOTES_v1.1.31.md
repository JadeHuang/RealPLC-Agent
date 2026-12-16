# RealPLC Agent 1.1.31 · Windows x64

[GitHub Release](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.31) · [SHA-256 校验文件](https://github.com/JadeHuang/RealPLC-Agent/blob/main/checksums/v1.1.31/RealPLC_Agent_V1.1.31_Setup_x64.exe.sha256) · [v1.1.30 安装包](https://github.com/JadeHuang/RealPLC-Agent/releases/tag/v1.1.30)

## 改进

- 打开 TIA 工程选择器时自动对明确绑定的工程电脑执行轻量工程发现：复用 `tia_list_projects`，不扫描工作目录、不读取 PLC/OB 内容；区分实时结果与缓存，旧版 Agent 明确标注缓存降级。
- 支持多 TIA 进程、多版本、多工程探测；仅探测成功的版本更新对应工程打开状态，部分失败及跳过的进程/授权错误会如实回传。
- 工程登记新增用途与生命周期元数据（用户工程、Agent 正式工程、正式验证基线、临时验证工程、未知历史工程），不按 `RP_` 名称前缀分类；临时验证工程从普通关联入口排除，打开后仍保持临时属性。
- 选择器按「当前已关联 / 当前打开 / 最近关联 / Agent 创建正式工程 / 浏览本地工程」展示；移除新建工程入口、默认 CPU 说明、重复电脑名和内部工程 ID，关联必须由用户显式确认，取消不改变原有绑定。
- 服务端关联接口校验组织、项目、会话、Agent、TIA 版本、工程身份与权限；新对话可先建立服务端会话再持久化绑定；确认成功后自动复用现有快照读取链路，读取失败保留绑定并支持重试。
- 移除无打开工程时自动回退 `kind:new`，保留显式新建语义；原生 TIA 新建入口移至工程面板并复用现有验证环境准备能力；删除未经验证的 S7-1200 与 S7-1500 编译兼容性说明。
- 管理后台安装包与 Markdown 更新说明可在同一个文件选择器中一起选择后一次上传。
- Agent 更新弹窗中的 Markdown 更新说明简单渲染（标题、列表、加粗、行内代码、代码块、引用和链接）。
- 延续 1.1.30 的 CODESYS Connector 0.1.3：Standard 库依赖识别、占位符确定性准备与 library lock 回执、环境依赖缺失阻断；更新窗口先展示版本、发布时间和更新说明。

## 验证范围

本地已完成离线 harness（`passed=141 failed=0`）、打包后 Worker/CloudBridge 启动与更新说明 Markdown 渲染验证。安装程序未签名；真实 TIA Portal V18/V21 环境验收尚未执行；本机当前运行版本未被覆盖安装。
