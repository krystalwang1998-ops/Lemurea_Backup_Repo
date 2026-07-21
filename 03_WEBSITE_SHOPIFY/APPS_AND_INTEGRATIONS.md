# Apps 与 Integrations

最后更新：2026-07-20  
状态说明：以下为已出现过的系统和用途，不代表全部仍在付费或启用。每次操作前在 Shopify Apps、App Embeds 和 Billing 中核实。

| 系统 | 用途 | 已知状态 | 正式检查入口 |
| --- | --- | --- | --- |
| Growave | Wishlist、Reviews、Rewards/Points | 测试/接入过；最终保留范围需确认 | Shopify Apps + Theme App Embed |
| Shopify Collabs | Creator program、affiliate、gift、code/link | 已配置 point of contact；邮件发送问题曾排查 | Shopify Apps > Collabs |
| Shopify Email/Notifications | 店铺通知、sender authentication | 曾显示 Authenticated | Settings > Notifications |
| Email/Wishlist 其他应用 | 邮件、Wishlist 等 | Nini 曾负责筛选；最终清单需确认 | Apps and sales channels |
| Google Workspace | `@lemurea.com` 邮箱 | MX 与域名验证曾存在 | Google Admin + Shopify DNS |
| GMass | 批量邮件 | 曾提示 SPF missing | Gmail/GMass + DNS 实测 |
| Modash | 达人发现/沟通 | Inbox 可用；群发/导入能力需按当前套餐核实 | Modash workspace |
| Meta | Instagram、Ads、Partnership Ads、Pixel/CAPI | 有投流与诊断资料 | Meta Business Suite / Ads Manager |
| TikTok Shop | 店铺、上品、affiliate/creator | 启动和资质进度需确认 | TikTok Shop Seller Center |
| Shopify Admin API | 读取/维护店铺数据 | Dev Dashboard app 已创建过；凭据不得进入文档 | Dev Dashboard + secure secret store |
| Shopify CLI | Theme pull/push/check | Lemurea 独立 wrapper 可用，登录态可能过期 | 本地 CLI + 浏览器授权 |
| Google Drive/Docs/Sheets | 正式文档、Tracker、模型 | 大量正式原件在 Drive | Google Drive |
| Meta Diagnostician | 数据同步和诊断 | 独立子系统 | `/Lemurea-Systems-SOP` |

## 域名与邮件已知事项

- Shopify Email domain authentication 曾显示 `Authenticated`。
- DMARC 曾为 `_dmarc` / `v=DMARC1; p=none`。
- Google Workspace/GMass 所需根域 SPF：`v=spf1 include:_spf.google.com ~all` 曾因 Shopify DNS UI 对 apex Name 的限制无法添加。
- Shopify 客服已将问题升级给技术团队；最终是否已写入和传播必须重新查询 DNS 并发送测试邮件。

## API 和凭据规则

- 文档只记录变量名、用途、权限和保存位置，不记录值。
- 使用最小权限；写权限与读权限分开申请。
- 新 AI、Claude Project 或新电脑不能继承当前连接器授权，必须逐个平台重新授权。
- Shopify Admin API token、Meta token、Google OAuth 凭据不得上传到 GitHub、Drive 公共目录或聊天。

## 应用清理规则

每个应用必须记录：用途、负责人、费用、数据访问范围、页面依赖、保留/移除决定和移除后的回归测试。不要仅因前端暂时不可见就直接卸载应用。
