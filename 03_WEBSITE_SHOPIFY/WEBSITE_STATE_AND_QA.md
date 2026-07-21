# 网站状态与上线 QA

最后更新：2026-07-20

## 已知基础

网站已经完成较高比例的模板、页面和 UIUX 开发，并持续进行了手机版/网页版检查。当前阶段重点是产品与图片补齐后的应用联调、购买链路、链接和 Debug，而不是从零重做网站。

## 当前需要重新核实

- Draft 主题中最新产品、图片和页面是否完整。
- Theme Editor 的手动设置是否已同步到本地。
- `lemurealife.com`、`www.lemurealife.com`、`lemurea.com` 等域名的最终使用和跳转。
- Header/Footer/Search 中的 collection/page handle 是否存在。
- 公告栏与 Cart shipping progress 的免邮门槛是否一致。
- Creator Program、Collab、Wishlist、Reviews、Rewards、Tracking、FAQ 等页面是否已完成并正确链接。
- Bundle & Save 的前端展示与 checkout 真实折扣是否一致。

## Creator-ready QA

### 商品与内容

- 主推 SKU 已发布，标题、价格、库存、变体、材质、尺寸和描述正确。
- 白底图、模特图、细节图、尺度图和包装图按需要存在。
- Intention、California、礼赠和使用方式不互相冲突。

### 交易链路

- PDP 变体、Add to Cart、Buy Now/Shop Pay、Wishlist 和 Reviews 正常。
- Cart Drawer 数量、删除、Subtotal、折扣、免邮提示和 Checkout 正常。
- 真实测试订单或测试模式验证订单、邮件、库存和状态变化。

### 导航与页面

- Header、Footer、Search、商品卡和 CTA 不出现 404。
- Desktop 与 Mobile 无重叠、溢出、横向滚动或按钮不可点。
- Privacy、Terms、Shipping、Returns、Contact、Tracking 等政策/服务入口可用。

### 应用与数据

- App Embed 在正确 Draft 开启。
- Wishlist/Reviews/Rewards/Email 应用的保留范围和费用确认。
- GA/Meta Pixel/CAPI/UTM/Shopify analytics 的关键事件可验证。
- Newsletter 与 Shopify 通知邮件使用正确 sender，完成收件测试。

### 达人承接

- 达人产品链接可直接打开正确商品。
- 选品池只展示可寄样、可售和信息完整的产品。
- 折扣码、creator code、affiliate link 和 Partnership Ads 规则明确。
- 无需依赖 Google Sheet 内嵌图片才能理解产品；产品链接或一页纸可作为主入口。

## 完成标准

P0 问题为零；P1 问题有负责人和截止时间；关键购买路径至少完成一次桌面和手机端真实测试；所有对外活动信息与后台实际设置一致。
