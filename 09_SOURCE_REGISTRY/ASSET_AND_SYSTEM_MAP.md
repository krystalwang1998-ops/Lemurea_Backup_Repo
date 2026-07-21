# Lemurea 资产与系统地图

最后更新：2026-07-20

## 四类工作资产

| 类别 | 主要内容 | 常用系统 | 原件位置 |
|---|---|---|---|
| 管理层决策与数据测算 | 年度计划、预算、销售目标、资源判断、月度方向 | Google Docs、Google Sheets | `SOURCE_OF_TRUTH_INDEX.md` 的 STR 类 |
| Marketing 内部执行 | 品牌 Overview、短视频、IG、TikTok、达人、投流 | Google Docs、Google Sheets、Drive、Meta、Modash、Shopify Collabs | MKT 类与正式 SOP |
| 团队日常与任务管理 | 周计划、会议、招聘、候选人、Tracker、复盘 | Google Sheets、Google Docs | OPS 类 |
| 跨部门与网站产品 | SKU、采购、产品描述、图片、包装、网站、Shopify | Google Drive、Shopify、本地主题仓库 | XFN 与 TECH 类 |

## 系统与控制边界

| 系统 | 主要用途 | AI 可做 | 必须人工确认 |
|---|---|---|---|
| Google Drive | 文档、表格、图片和归档 | 检索、读取、编辑、整理，取决于连接器授权 | 权限变更、删除、敏感文件共享 |
| Shopify Admin | 店铺、产品、主题、应用、Collabs | 读取后台、维护草稿、协助配置 | 发布主题、付款、删除、重大设置变更 |
| Shopify CLI | 主题代码同步与预览 | 拉取、编辑、测试、推送到指定草稿主题 | 登录授权、推送 Live、不可逆操作 |
| Meta / Instagram | 内容、达人、广告和数据 | 浏览、整理、分析，取决于登录与连接器 | 发布、发信、预算和广告上线 |
| TikTok Shop | 商品、达人、订单和店铺健康 | 检查、整理、提出修改 | 上架、处罚申诉、资金和正式发布 |
| Modash / GMass | 达人发现、邮件和批量触达 | 模板、名单、流程设计 | 群发、发件域名、账号授权 |
| Chrome | 已登录网页和扩展 | 经用户授权后操作当前 Chrome | 新设备登录、2FA、付款、敏感权限 |
| Git / GitHub | 代码、SOP、模板和变更历史 | 版本控制、Diff、提交和同步 | 仓库访问授权、密钥、生产发布 |

## 不应放进 GitHub 的内容

- 密码、API token、client secret、恢复码、2FA。
- Chrome cookie、浏览器 Profile、CLI 会话文件。
- 未脱敏的顾客、订单、员工和达人个人信息。
- 产品成本、合同、付款与人事敏感文件，除非仓库权限和合规方式已明确。
- Google Drive 中持续更新且已有原件的业务文档副本。

## 建议的 GitHub 内容

- Shopify 主题代码和技术文档。
- 通用 SOP、模板、检查清单和示例配置。
- `.env.example`，只保留变量名称和用途。
- 数据处理脚本、测试、Skill 和自动化流程。
- `AGENTS.md`、变更记录、恢复和回滚说明。

## 跨 AI 交接事实

- Claude、ChatGPT 和 Codex 不会自动共享对话记忆。
- 只有被写入文件、连接器或项目知识库的内容，才可被另一个 AI 可靠读取。
- Claude Project 上传的是快照，不等同于实时同步；原文件更新后需要重传或使用可访问的连接方式。
- 任何新 AI 第一次接手时，都必须重新完成账号、浏览器、Drive 和代码仓库授权。

