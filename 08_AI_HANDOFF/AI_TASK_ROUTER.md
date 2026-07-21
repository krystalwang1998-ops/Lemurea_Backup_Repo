# AI Task Router

最后更新：2026-07-20

新 AI 不要一次读取全部资料。先判断任务类型，再读取最小必要文件。

## 品牌、About Us、产品故事、文案

先读：

1. `02_BRAND_MARKETING/BRAND_CORE.md`
2. Brand Overview 中文或英文正式原件
3. 涉及具体商品时读 SKU 商品描述与采购/价格原件

不能擅自决定：材质、疗效、库存、价格、检测、尺寸和产品事实。

## 目标用户、会员、礼物、网站 Marketing 结构

先读：

1. `PRODUCT_AUDIENCE_SYSTEM.md`
2. Brand Overview
3. 网站正式结构/当前页面
4. 会员制 Outline（如任务相关）

## Shopify 主题/UIUX/功能

先读：

1. `SHOPIFY_RUNBOOK.md`
2. `WEBSITE_STATE_AND_QA.md`
3. 最新网站交接文档
4. 主题仓库 `AGENTS.md` 或执行规则、Git status、相关代码

写操作前确认 Draft theme ID、文件范围、desktop/mobile 和回滚。

## Shopify 店铺运营、上品、邮件、客服

先读：

1. `APPS_AND_INTEGRATIONS.md`
2. 产品/SKU 正式原件
3. 对应 Shopify 后台当前页面
4. `SOP_INDEX.md`

若 SOP 仍缺失，先建立草稿和检查清单，不直接批量发布。

## Instagram / 短视频

先读：

1. 短视频 SOP 对应语言版
2. Instagram Content Playbook 对应语言版
3. Brand Overview
4. 当前月计划/Tracker

## Creator / Influencer

先读：

1. Creator Ecosystem SOP
2. Creator Ops Workflow / Message Rounds
3. 达人文案库与工具流总表
4. 产品选品链接/一页纸
5. 当前 Pipeline/Channel Test Tracker

发送、报价、寄样、授权和付款前必须人工确认。

## Meta Ads / 投流诊断

先读：

1. `/Lemurea-Systems-SOP/README.md`
2. Meta 操作指南、Data Dictionary、Diagnostic Rules
3. 当前 Ads/Shopify 数据
4. Year 1 模型中相关预算与 Decision Gates

先判断数据可信度，再判断素材、网站、受众、结构或预算。

## Year 1 / Budget / 发样 / GMV 模型

先读：

1. `04_DATA_MODELS/MODEL_INDEX.md`
2. V11 Calculation Model
3. 对应正式计划文档
4. `KPI_AND_ASSUMPTIONS.md`

输出中区分 Actual、Target、Assumption 和 Formula-derived。

## 月度计划、复盘、人员分工

先读：

1. 当前月计划与上一月复盘
2. 团队 Tracker/周计划
3. `CURRENT_STATE.md` 和 `OPEN_QUESTIONS.md`
4. 相关模块实际状态

计划外新增事项单独记录，不用它覆盖原计划。

## 招聘与岗位

先读：候选人表、面试题、岗位大框架、当前老板决定。涉及薪资与市场价格时必须查询当前招聘市场和可靠来源。

## API、Chrome、连接器、插件

先读：

1. `06_BROWSER_OPERATIONS/*`
2. `07_TECHNICAL/*`
3. 对应子系统 API 文档

代码/Skill 可同步；登录态、插件授权、连接器和 secrets 必须在新环境重新建立。

## 文件归档

先查文档管理总目录和 Source of Truth Index；判断是否已存在；再决定新增、替换或归档。不要仅凭相似标题创建重复文件。
