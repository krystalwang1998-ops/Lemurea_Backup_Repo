# Lemurea AI Handoff Package

版本：1.0.0  
最后更新：2026-07-20  
维护人：KK  
安全级别：Internal Confidential

这套资料用于让新的 AI、Marketing 负责人、店铺运营、网站开发或协作人员快速接手 Lemurea。它不是把三个月的所有旧文件复制一遍，而是提供统一入口、当前状态、任务路由、权威来源和验收方式。

## 最快开始

新接手者先按顺序阅读：

1. `00_START_HERE.md`
2. `01_PROJECT_STATE/CURRENT_STATE.md`
3. `08_AI_HANDOFF/AI_CONTEXT_SUMMARY.md`
4. `08_AI_HANDOFF/AI_TASK_ROUTER.md`
5. `09_SOURCE_REGISTRY/SOURCE_OF_TRUTH_INDEX.md`

需要执行具体任务时，再根据 `AI_TASK_ROUTER.md` 进入相应模块。

## WPS 可读总览

- 可编辑版：`output/Lemurea_AI_Handoff_Master_v1.0_2026-07-20.docx`
- 固定版式：`output/Lemurea_AI_Handoff_Master_v1.0_2026-07-20.pdf`

DOCX 已使用 WPS Office 打开验证；PDF 由 WPS 导出并完成 13 页逐页检查。日常阅读优先使用 PDF，需要修改时再用 WPS 打开 DOCX。

## 这套资料的边界

- 包含：品牌、产品体系、网站与 Shopify、达人、短视频、投流、数据模型、SOP、浏览器工作流、API 配置原则和 AI 接手规则。
- 不包含：密码、Cookie、session、token、API key、客户隐私数据或支付信息。
- 不复制：Google Drive 中持续更新的正式原件。这里只记录原件链接、用途和优先级。
- 不默认：Chrome 登录状态、连接器授权和 Shopify CLI 登录态可以被迁移。换设备或换 AI 后必须重新授权。

## 现有子系统

`/Users/tongweiwang/Desktop/Lemurea/Lemurea-Systems-SOP` 是 Meta 投流诊断系统的独立 SOP，不是 Lemurea 全项目交接包。涉及 Meta 诊断、Google Sheet 数据同步、Meta/Shopify API 读取和诊断插件时，应继续使用该资料库。

## 更新规则

完成会改变项目状态的重要任务后，至少更新：

1. `01_PROJECT_STATE/CURRENT_STATE.md`
2. `01_PROJECT_STATE/DECISION_LOG.md`
3. `01_PROJECT_STATE/CHANGELOG.md`
4. `01_PROJECT_STATE/OPEN_QUESTIONS.md`
5. `09_SOURCE_REGISTRY/SOURCE_OF_TRUTH_INDEX.md`（仅当新增或替换正式原件时）

不要直接删除旧资料。过期或冲突内容移入 `archive/`，并在 Decision Log 记录替代关系。
