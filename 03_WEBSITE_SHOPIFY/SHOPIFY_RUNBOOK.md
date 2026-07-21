# Shopify Runbook

最后更新：2026-07-20  
Source of Truth：`Lemurea_网站交接文档_2026-07-10.md` 与主题仓库实际状态。

## 固定身份

- Store：`crystalk2024.myshopify.com`
- 默认工作 Draft：`Lemurea KK Draft v1`
- Draft Theme ID：`183281352977`
- 本地主题：`/Users/tongweiwang/Desktop/Lemurea/lemurea-shopify-theme-v1`
- CLI wrapper：`/Users/tongweiwang/Desktop/Lemurea/scripts/lemurea-shopify`
- GitHub：`https://github.com/krystalwang1998-ops/lemurea-shopify-theme.git`
- Draft preview：`https://crystalk2024.myshopify.com?preview_theme_id=183281352977`

不要根据文档里的历史 live theme ID 执行发布。live theme 每次操作前必须从 Shopify 后台重新确认。

## 开始前

1. 查看本地 `git status --short` 和最近提交。
2. 确认用户或同事是否在 Theme Editor 手动修改过 Draft。
3. 若需要 pull，先保留当前本地改动；不要覆盖未提交工作。
4. 确认任务只影响 desktop、mobile 或两端。
5. 确认修改文件、验证页面和回滚方式。

## 常用文件

- 全站外壳：`layout/theme.liquid`
- 全局样式：`assets/lemurea-theme.css`
- 全局交互：`assets/lemurea-theme.js`
- Header：`sections/header.liquid`
- Footer：`sections/footer.liquid`
- Hero：首页 Hero section
- PDP：`sections/main-product.liquid`
- PLP：collection 主 section 与 `snippets/product-card.liquid`
- Cart Drawer：`snippets/cart-drawer.liquid`
- Search：`sections/main-search.liquid` 与 `snippets/search-overlay.liquid`
- 首页配置：`templates/index.json`
- Theme settings：`config/settings_schema.json`、`config/settings_data.json`

实际工作前用 `rg --files` 和关键词搜索确认文件名，不依赖历史记忆。

## 修改与上传

默认只上传本次修改文件到 Draft：

```bash
/Users/tongweiwang/Desktop/Lemurea/scripts/lemurea-shopify theme push --theme 183281352977 --only <file>
```

禁止使用 `--live`、`--publish` 或未经确认的全量 push。

## 验证

- 运行 theme check 或至少检查 Liquid/JSON/CSS/JS 语法。
- Draft preview 检查桌面和手机。
- 检查 Header、Footer、Search、PDP、PLP、Cart、Wishlist、Newsletter 和关键链接。
- 对交互功能完成真实点击，不只看静态截图。
- 记录修改文件、预览地址、验证结果、未解决问题和是否已 push GitHub。

## GitHub

仅提交本次任务相关文件。提交前检查 diff，不提交 cache、node_modules、密钥、临时截图、大型无关 zip 或用户未确认的其他改动。

## 回滚

- 代码回滚：基于已确认的 commit 或备份恢复指定文件，不使用破坏性 reset。
- Shopify 回滚：使用 Draft 主题历史或已验证备份；不要直接切换 live。
- Theme Editor 设置：修改前记录原值或截图，尤其是 App Embed、菜单、颜色、字体和 section 配置。
