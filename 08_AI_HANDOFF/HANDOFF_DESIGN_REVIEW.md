# 对原 AI 交接建议的审核与调整

最后更新：2026-07-20

## 结论

原建议的方向是对的：Lemurea 需要一套模块化的交接系统，而不是一篇很长的项目总结。但若直接照原方案执行，会产生大量重复的 Markdown 文档，并逐渐与 Google Docs、Google Sheets、Shopify 和本地代码的真实状态脱节。

本交接包采用的结构是：

1. **薄核心**：只保留接手者必须先读的项目事实、规则和当前状态。
2. **原文件索引**：Google Docs、Google Sheets、本地仓库和后台系统继续作为原始依据。
3. **任务路由**：接手者根据任务类型读取对应模块，不需要一次吞下全部历史材料。
4. **验收测试**：新 AI 在执行修改前，先证明它理解品牌、权限、版本和发布边界。
5. **持续维护**：用状态、负责人、最后核验日期和变更记录控制过期风险。

## 原建议中值得保留的部分

- 按品牌、网站、数据、SOP、浏览器和技术环境拆分模块。
- 建立 `START_HERE`、项目现状、开放问题、风险和决策记录。
- 明确敏感信息不能直接写进交接文档或 GitHub。
- 将代码、模板、脚本和系统方法放入 GitHub 或本地仓库管理。
- 单独记录 Chrome、Shopify、Meta、Google Drive 等工具的访问方式和人工确认点。
- 为 Claude、ChatGPT、Codex 准备不同的接手入口。

## 必须调整的部分

### 1. 不要复制所有业务文档

品牌 Overview、月度计划、Year 1 模型、SOP 等已经有 Google 原件。再次转写成 Markdown 会形成多个“最终版”。本包只提炼稳定事实，并在 `SOURCE_OF_TRUTH_INDEX.md` 中链接原文件。

### 2. 一个超长 Prompt 不能代替系统

大 Prompt 适合首次说明，不适合长期管理。接手 AI 应先读 `00_START_HERE.md`，再按 `AI_TASK_ROUTER.md` 读取任务相关材料，最后通过 `HANDOFF_ACCEPTANCE_TEST.md`。

### 3. GitHub 只能同步可版本化材料

GitHub 适合保存代码、主题文件、SOP、模板、示例配置、技能和变更记录。它不能同步 Chrome 登录状态、Shopify CLI 登录、Google/Meta 授权、连接器权限、API 密钥、2FA 或人工审批。

### 4. 浏览器能力必须分开说明

- Codex 的内置浏览器有独立登录环境。
- Chrome 控制依赖用户现有 Chrome、扩展与授权。
- Claude 或其他 AI 不会自动继承 Codex 的 Chrome 会话。
- 对后台写入、发布、付款、删改和权限操作，仍需明确人工确认。

### 5. Skill 只保存方法，不保存频繁变化的业务事实

仓库 Skill 应放在 `.agents/skills/<skill-name>/SKILL.md`，用于保存稳定工作方法。预算、负责人、SKU、活动日期和账号状态等动态信息必须留在项目状态或原始业务文件中。

### 6. 必须有“读后验收”

新 AI 不能在读完材料后直接改网站或后台。它应先回答品牌边界、当前主题、发布权限、敏感信息规则、主要原文件和回滚方式，再获得写入任务。

## Codex 当前能交接什么

- 本地文件、主题代码、脚本、SOP 和 Git 历史。
- Google Drive 中已被授权访问的 Docs、Sheets 和文件夹链接。
- Shopify 主题结构、CLI 操作方法、草稿主题和 QA 规则。
- 品牌、产品、内容、达人、投流、预算模型和团队协作的已知上下文。
- 浏览器操作流程、后台入口和人工操作边界。

## Codex 不能直接交接什么

- 当前对话的完整“记忆体验”。其他 AI 只能读取被导出的材料。
- Chrome、Shopify、Meta、Google、Modash 等账号的实时登录状态。
- 密钥、密码、恢复码和 2FA。
- 没有被记录的口头决定、老板临时意见或团队成员脑内信息。
- 尚未重新核验的后台实时状态。

## 最终采用的交接路径

新 AI 的标准接手顺序：

1. 阅读 `00_START_HERE.md`。
2. 阅读 `AI_CONTEXT_SUMMARY.md` 和 `CURRENT_STATE.md`。
3. 在 `AI_TASK_ROUTER.md` 中找到任务路径。
4. 从 `SOURCE_OF_TRUTH_INDEX.md` 打开原文件。
5. 查看该任务对应的风险、权限和回滚规则。
6. 完成 `HANDOFF_ACCEPTANCE_TEST.md`。
7. 先做只读检查或草稿，再进行实际修改。

