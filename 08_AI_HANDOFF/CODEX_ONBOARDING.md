# Codex Onboarding

最后更新：2026-07-20

## 项目持久规则

- 根目录 `AGENTS.md` 保存项目稳定规则。
- 主题仓库可保留更具体的 `AGENTS.md`，网站任务以更靠近主题目录的规则为准。
- `.codex/config.toml` 只保存可信项目的非敏感配置。
- 可重复的专项流程可放在 `.agents/skills/<name>/SKILL.md`。
- 外部实时数据与动作使用 connector、MCP、API 或 Chrome，不写死到 Skill。

## 新任务启动

1. 打开本包根目录作为工作范围。
2. 阅读 `AGENTS.md` 和 AI Task Router。
3. 如果是网站任务，进入 theme repo 后再次读取其项目规则并检查 Git 状态。
4. 如果是 Drive/Sheets 任务，使用授权连接器并先精确读取目标文档结构。
5. 如果是浏览器任务，确认 Chrome plugin、正确 Profile、站点权限和人工操作边界。

## 可封装为 Repo Skills 的候选流程

- `lemurea-brand-and-copy`：品牌/文案读取顺序、合规和输出 QA。
- `lemurea-shopify-draft-operator`：Draft 主题修改、检查、上传和预览。
- `lemurea-creator-ops`：达人路由、模板、Pipeline 和授权记录。
- `lemurea-planning-and-models`：计划、复盘、预算模型和假设口径。

在真实重复需求稳定前，不急于把每个文档都包装成 Skill。Skill 应封装工作方法，不复制不断变化的业务事实。
