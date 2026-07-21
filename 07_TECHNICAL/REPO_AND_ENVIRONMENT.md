# Repository 与环境地图

最后更新：2026-07-20

## 本地根目录

`/Users/tongweiwang/Desktop/Lemurea`

## 关键目录

| 目录 | 作用 | 注意事项 |
| --- | --- | --- |
| `lemurea-shopify-theme-v1` | Shopify 正式工作仓库 | 有未提交改动；先检查 Git 状态 |
| `lemurea-shopify-theme-kk-draft-v1` | 历史/后台拉取快照 | 不默认作为正式编辑目录 |
| `Lemurea-Systems-SOP` | Meta 投流诊断子系统 SOP | 独立 Git repo，不等于总项目包 |
| `lemurea-meta-diagnostician-extension` | Chrome MV3 诊断扩展 | Google Sheets read-only 方向 |
| `lemurea-api-sync-apps-script` | Meta/Shopify 到 Google Sheet 同步 | 凭据在 Script Properties，不进入 Git |
| `outputs` | 历史交付物、模型、文档和表格 | 存在多个版本，以索引为准 |
| `document_management` | 文档总目录与达人文案库本地版本 | Google Drive 正式版优先 |
| `builders` / `build` / `scripts` | 文档、表格、检查和 Shopify 工具 | 修改前确认对应输出版本 |
| `Lemurea-AI-Handoff-Package` | 本次总交接系统 | 稳定事实、路由、权限和验收 |

## Codex 项目规则

- 仓库根目录使用 `AGENTS.md` 保存稳定、可执行的项目规则。
- 项目级 `.codex/config.toml` 只应放可信仓库的非敏感配置；不要把凭据写入项目配置。
- 重复工作可封装为 `.agents/skills/<skill-name>/SKILL.md`，文件名必须为大写 `SKILL.md`。
- Skill 适合任务流程、读取顺序、QA 和脚本；外部实时数据和授权操作应通过 connector、MCP 或平台 API，而不是写进 Skill。

## GitHub 应同步

- 主题代码、检查脚本、AGENTS.md。
- Markdown Handoff、SOP 模板、Source of Truth 索引。
- `.env.example`、变量说明和无敏感值的配置示例。
- 需要团队共享且可审查的 repo skills。

## GitHub 不应同步

- `.env`、token、password、Cookie、session、OAuth refresh token。
- Chrome profile、浏览器历史、客户/订单导出、支付信息。
- 未脱敏的截图、密码表、个人简历和敏感候选人信息。
- node_modules、cache、临时渲染和无关大型 zip。

## Claude / ChatGPT 接手

Claude 或 ChatGPT 可以读取本包和 Drive 正式原件，但不会自动获得当前 Codex 的工具、Chrome 登录态、连接器或本地权限。每个环境需单独安装工具、连接平台并通过验收。
