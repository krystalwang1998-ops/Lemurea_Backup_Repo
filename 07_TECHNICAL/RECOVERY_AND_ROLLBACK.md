# 恢复与回滚

最后更新：2026-07-20

## 新电脑恢复顺序

1. 获取本包和 Shopify theme repository 的只读副本。
2. 安装所需运行时、Git、Shopify CLI/Codex 环境。
3. 配置 Lemurea 专用 CLI wrapper 和隔离目录。
4. 由负责人重新完成 GitHub、Shopify、Google、Meta 和 Chrome 授权。
5. 运行只读检查：Git status、theme list/check、Drive 文件访问、API 读取测试。
6. 完成 AI/人员接手验收后再申请写权限。

## 网站回滚

- 小改动：恢复指定文件到已确认 commit，不清理其他未提交改动。
- Draft 问题：使用 Shopify theme 历史/备份创建恢复点，不直接替换 live。
- Theme Editor 问题：按修改前截图或记录恢复配置。
- 应用问题：先关闭测试入口或 App Embed，再确认数据和依赖后决定卸载。

## 数据与文档回滚

- Google Docs/Sheets 使用版本历史或复制正式文件后修改。
- 模型输入变更前保留版本、日期和假设说明。
- Source of Truth 替换时保留旧链接并写入 Decision Log。

## 事故记录

若发生错误发布、错误预算、权限泄露、数据覆盖或批量误发，立即停止后续动作，记录时间、范围、影响、已采取措施和需要通知的人；敏感凭据按平台流程轮换。
