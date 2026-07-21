# Secrets 与授权清单

最后更新：2026-07-20  
本文件只列变量和用途，不保存任何真实值。

| 变量/授权 | 用途 | 建议保存位置 | 是否可进入 Git |
| --- | --- | --- | --- |
| `SHOPIFY_STORE_DOMAIN` | Shopify store 标识 | 非敏感配置可进入 example | 仅 example |
| `SHOPIFY_ADMIN_API_TOKEN` | Shopify Admin API | 密码管理器 / secret store | 否 |
| `SHOPIFY_CLIENT_ID` | Shopify app identity | 配置系统；按项目政策 | example 可留空 |
| `SHOPIFY_CLIENT_SECRET` | Shopify app secret | 密码管理器 / secret store | 否 |
| `META_AD_ACCOUNT_ID` | Meta 广告账号标识 | 受控配置 | 视共享范围 |
| `META_ACCESS_TOKEN` | Meta API | Apps Script Properties / secret store | 否 |
| Google OAuth client | Sheets/Drive 授权 | Google Cloud + OAuth cache | 否 |
| GitHub auth | push/pull | Keychain / credential manager | 否 |
| Shopify CLI session | theme CLI 登录 | Lemurea 隔离 CLI 状态 | 否，不可迁移 |
| Chrome website sessions | 后台登录 | Chrome profile | 否，不可作为交接文件 |

## 交接原则

新设备先由账号负责人授权，再运行最小只读测试。不要向 AI 发送完整 secret；需要执行时应通过本地环境变量、平台授权页、连接器或 secret store 提供。
