# 外贸找客户与主动获客工具大全 · Awesome Foreign Trade Lead Generation

中文外贸人用的主动获客工具与实操清单：覆盖 LinkedIn 开发、海关数据与官方贸易统计、Google Maps 抓取与多源邮箱补全、冷邮件基础设施与送达率红线、CRM 与访客识别、WhatsApp、展会名片扫描、买家背调防骗以及开源自托管方案。全部工具与定价均于 **2026 年 12 月**对照官网核对，并写明适用场景与缺点。

[English Summary](README.en.md)

<p>
<a href="https://github.com/Lowlp86/awesome-waimao-kaifa-kehu"><img src="https://img.shields.io/github/stars/Lowlp86/awesome-waimao-kaifa-kehu?style=social" alt="Stars"></a>
<a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs welcome"></a>
<img src="https://img.shields.io/badge/license-CC0-lightgrey.svg" alt="License CC0">
<img src="https://img.shields.io/badge/last%20update-2026--12-blue.svg" alt="last update 2026-12">
</p>

---

## 为什么维护这份清单

GitHub 上的英文 B2B 获客清单大多围绕北美 SaaS 销售团队编写，很少涵盖中国外贸团队日常要面对的海关提单、WhatsApp、欧洲企业 M365 邮箱送达、展会扫码和买家反诈。这份清单按实际使用流程整理，去掉不适合外贸场景的工具，补上现行规则、价格区间和已知坑点。

几组有明确出处的 2025–2026 买家调研数据，能说明为什么不能只靠平台等询盘：

- **Gartner（2026-03）**：67% 的 B2B 买家偏好不接触销售人员的采购方式；45% 在最近一次采购中使用了 AI。上一年同系列调研显示，73% 的买家会主动避开发送不相关开发信的供应商。
- **6sense（2026 买家体验报告，厂商统计）**：82% 的首次供应商沟通由买家主动发起，81% 的买家使用大语言模型做前期调研。
- **Forrester（2026-01，近 1.8 万名全球企业买家）**：94% 的企业买家在采购过程中使用 AI；一笔典型 B2B 采购涉及 13 名内部利益相关者和 9 名外部影响者。
- **冷邮件回复率现实（两份厂商统计口径不同）**：Instantly 2026 基准报告统计平台平均回复率为 3.43%（前 25% 为 5.5%+，前 10% 为 10.7%+）；Belkins 2026 研究统计 753 万封严格冷外联（按总发送量计）平均回复率为 0.45%，其中 58.6% 的回复来自跟进邮件。

工具的定价、归属和平台风控变动很快（比如 Clearbit 已并入 HubSpot 改为 Data Enrichment，Dux-Soup 已改名 STACKED 并停售浏览器插件，Trigify 已于 2026-10 停服）。发现信息过期或链接失效，欢迎提 Issue 或 PR。

---

## 30 秒选路 · Quick Start

| 你现在的情况 | 先看哪几节 | 推荐起步组合 |
|---|---|---|
| 零预算刚起步，想验证主动开发有没有戏 | 第 2 节 → 第 4 节 → 第 5 节 | Trade Map / ImportYeti（免费）+ Prospeo/Hunter 免费额度 + HubSpot 免费 CRM |
| 已有目标品类，想每天稳定发几百封开发信 | 第 3 节 → 第 4 节 | 独立相似副域名 + Zapmail/Mailforge + Smartlead/Instantly（配自定义追踪域）+ MillionVerifier/BounceBan |
| 开发欧美高客单 B2B 采购决策人 | 第 1 节 → 第 3 节 | LinkedIn Sales Navigator + Evaboot + FullEnrich/BetterContact + 人工背调发精写开发信 |
| 找海外当地批发商、经销商、实体店 | 第 3 节 → 第 9 节 | Outscraper / Apify / `gosom/google-maps-scraper` + n8n + Firecrawl `/v2` |
| 主攻中东、拉美、东南亚、印度 | 第 6 节 → 第 8 节 | WhatsApp Business（起步）或 WATI / 360dialog（团队上量）+ 买家背调防骗 |
| 开发信突然大面积进垃圾箱或被退信 | 第 4 节（急救清单） | 停发信 → 查 Spamhaus DBL / Validity Heatwave / MXToolbox → 单独测 Outlook/M365 落箱 |

---

## 目录

- [0. 主动获客漏斗 · B2B Lead Generation Funnel](#0-主动获客漏斗--b2b-lead-generation-funnel)
- [1. LinkedIn 开发与 Sales Navigator · LinkedIn Prospecting](#1-linkedin-开发与-sales-navigator--linkedin-prospecting)
- [2. 海关数据与官方贸易统计 · Customs Data & Trade Statistics](#2-海关数据与官方贸易统计--customs-data--trade-statistics)
- [3. 获客自动化、地图抓取、多源补全与 AI 背调 · Scraping & Automation](#3-获客自动化地图抓取多源补全与-ai-背调--scraping--automation)
- [4. 冷邮件基础设施、发信工具与 2025–2026 送达率红线 · Cold Email & Deliverability](#4-冷邮件基础设施发信工具与-20252026-送达率红线--cold-email--deliverability)
- [5. 询盘筛选、访客识别与 CRM · Inquiry Qualification & CRM](#5-询盘筛选访客识别与-crm--inquiry-qualification--crm)
- [6. WhatsApp 与社媒触达 · WhatsApp & Social Outreach](#6-whatsapp-与社媒触达--whatsapp--social-outreach)
- [7. 展会获客、名片扫描与海外红人 · Trade Shows & Influencers](#7-展会获客名片扫描与海外红人--trade-shows--influencers)
- [8. 买家背调与外贸防骗 · Buyer Verification & Scam Prevention](#8-买家背调与外贸防骗--buyer-verification--scam-prevention)
- [9. 开源自托管获客工具 · Open-Source Self-Hosted Tools](#9-开源自托管获客工具--open-source-self-hosted-tools)
- [落地页承接：工具买齐还是没单先查网站](#落地页承接工具买齐还是没单先查网站)
- [三种预算下的获客组合](#三种预算下的获客组合)
- [可复制模板与 n8n 工作流 · Templates & Workflows](#可复制模板与-n8n-工作流--templates--workflows)
- [避坑清单（社区真实案例）· Pitfalls](#避坑清单社区真实案例-pitfalls)
- [常见问题 FAQ](#常见问题-faq)
- [数据来源与核验日期 · Sources](#数据来源与核验日期--sources)
- [贡献 / Star History / License / 关于](#贡献)

---

## 0. 主动获客漏斗 · B2B Lead Generation Funnel

买工具之前先理清整条链路，避免每一段买重、中间断档：

```mermaid
flowchart LR
    A[1. 找目标公司<br/>海关数据 / LinkedIn<br/>Google Maps / 展会] --> B[2. 找人并验证<br/>Sales Navigator / Waterfall 补全<br/>常规验证 + Catch-all 验证]
    B --> C[3. 多渠道触达<br/>冷邮件副域名 / LinkedIn<br/>WhatsApp / 展会约见]
    C --> D[4. 承接与筛单<br/>英文官网落地页 / 询盘表单<br/>买家背调 / CRM 跟进]
```

每一段都有对应工具，下文按这个顺序展开。最右侧的「官网落地页 + 询盘表单 + CRM」最容易被忽视，但前面所有流量最终都要落在这里转化。

---

## 1. LinkedIn 开发与 Sales Navigator · LinkedIn Prospecting

欧美、中东、印度的大多数采购负责人和品牌主都在 LinkedIn 上。这个渠道适合做精准找人和内容种草，但平台风控在 2026 年明显收紧。

### 工具清单（价格为 2026-12 官网标价）

- **[LinkedIn](https://www.linkedin.com)**：免费版能搜索、发动态、加好友。起步阶段先把个人主页、公司页和身份认证做好，再考虑买工具。
- **[LinkedIn Sales Navigator](https://business.linkedin.com/sell/sales-navigator)**：官方高级检索（[套餐对比页](https://business.linkedin.com/sell/sales-navigator/compare-plans)），按行业、职位、公司规模、地区和近期变动筛选决策人。Core 月付 $119.99/席位（年付 $1,079.88，约 $90/月），Advanced 月付 $159.99/席位（年付 $1,799.88）。价格高，但做高客单 B2B 时数据最准。
- **[Evaboot](https://evaboot.com)**：把 Sales Navigator 搜索结果一键导出为干净的表格，顺带清洗职位、查找并验证邮箱。$9/月起（100 credits，额度可结转），必须配合 Sales Navigator 账号使用。
- **[Prospeo](https://prospeo.io/)**：已从纯找邮箱工具升级为带 28–41 个筛选条件和意向话题的 B2B 数据库。免费 100 credits/月，Starter $49/月（年付 $37），有效邮箱扣 1 credit、手机号扣 10 credits，查不到不扣费；缺点是额度不结转。
- **[PhantomBuster](https://phantombuster.com)**：老牌多平台抓取与自动化工具。套餐已调整为 Start $69/月、Grow $159/月、Scale $439/月（年付 $56 / $128 / $352），试用 14 天后转受限免费版。能力强，但配置过猛极易触发限号。
- **[STACKED（原 Dux-Soup）](https://www.dux-soup.com)**：2026 年 9 月改名并停售原有 Chrome 插件套餐，改为桌面应用与云端版本。本地版 $55/席位/月，云端版 $99/席位/月（年付 $41.25 / $74.17），14 天试用后无免费版。不再依赖浏览器插件，但价格远高于旧插件且仍有违约风险。
- **[Waalaxy](https://www.waalaxy.com)**：LinkedIn 加邮件多渠道序列。2026-07-01 起下架 Chrome 插件转为纯云端。年付折合 €19 / €49 / €69/用户/月，月付 €39 / €99 / €139/用户/月，导入名单和发起活动均需付费。操作省心，但同样违反 LinkedIn 用户协议。
- **[SalesQL](https://salesql.com)**：从轻插件扩展成了 185M+ 档案数据库和邮件群发平台。免费 50 credits/月，Basic $39/月起，1 credit 可同时解锁邮箱、电话和公司信息。

### 2026 LinkedIn 实操与风控要点

1. **所有第三方自动化都违反用户协议**：LinkedIn 帮助中心明确禁止未授权的爬虫、机器人、浏览器插件和 AI agent。2026 年 4 月 LinkedIn 已公开承认会扫描浏览器扩展来识别抓取插件（这也是 Dux-Soup 和 Waalaxy 放弃插件的原因）。「云端自动化更安全」只是工具厂商的宣传口径，交出账号 Cookie 同样违反规则。
2. **邀请限额与附言限制**：LinkedIn 官方不公布每周邀请上限（社区经验约 100 次/周）。免费账号每月带附言的好友申请额度很少，官方最新帮助页写 **3 条/月**（旧帮助页仍写 5 条），每条上限 200 字符；Premium 账号不限附言条数。
3. **先认证、先发内容**：LinkedIn 帮助文档明确说明，新号或尚未建立信誉的账号内容默认只推给一度人脉；完成身份认证（Verification）是官方给出的解除冷启动限流方式之一（LinkedIn 2026-09 官方数据称认证用户帖子互动高 50%，主页浏览量高接近 90%）。

---

## 2. 海关数据与官方贸易统计 · Customs Data & Trade Statistics

选市场先看官方宏观贸易和关税数据，找具体买家再看提单数据，把两类数据配合着用效率最高。

### 商业海关提单数据

- **[ImportYeti](https://www.importyeti.com)**：入门首选。永久免费版支持不限次查询**美国海运进口**提单，看进口商的合作工厂与采购频次，但不能导出。付费 Professional 版 $50/用户/月（年付 $600，年营收低于 $2M 的小企业半价 $300/年），已扩展覆盖美国空运、陆运、出口数据以及墨西哥进出口（2021 年至今）。
- **[ImportGenius](https://www.importgenius.com)**：老牌付费提单库。定价页标准为 USA Essentials Flex $229/月（年付折合 $183/月，含 3 席位），USA Pro Flex $449/月，Global Enterprise $1,999/月起（覆盖 21+ 国）。无免费试用（首页仍挂着 $199/月旧文案，以定价页为准）。
- **[Volza](https://www.volza.com)**：新增永久免费档（注册送 $15 credits，可查 2023–2025 历史数据，不能下载）。付费按年计：Startup $1,500/年（165 国，2 用户），SME $4,500/年，Corporate $9,600/年。各国数据完整度差异大，下单前先用免费档核对目标市场。
- **[Panjiva](https://panjiva.com)**：S&P Global 旗下企业级贸易数据平台（900 万+ 公司、20 亿+ 条货运记录），维度全、数据权威，需定制报价，小团队通常用不起。
- **[腾道 Tendata](https://www.tendata.com)**：国内厂商，中文界面和客服，整合海关数据与企业联系方式，按需报价。销售跟进较紧，签单前先明确目标国数据字段和更新频率。

### 免费官方贸易统计与关税查询

- **[Trade Map (ITC)](https://www.trademap.org)**：国际贸易中心官方统计，核心功能免费，按 HS 编码看各国进出口规模与增速，适合选市场；最新月度数据和税号级细分需 MAT Pro 付费。
- **[UN Comtrade](https://comtrade.un.org/en/)**：联合国官方商品贸易数据库（原 `comtradeplus.un.org` 已迁至此地址），免费查询与基础下载，批量文件和高频 API 需 Premium。
- **[海关总署统计数据在线查询平台](http://stats.customs.gov.cn/)**：中国海关官方交互查询（2015–2026 年，按商品、贸易伙伴、贸易方式、注册地筛选）；免登录看汇总月报可直接访问 **[海关总署英文站月度统计](http://english.customs.gov.cn/statics/report/monthly.html)**。
- **[ITC Market Access Map](https://www.macmap.org/)**：免费查 HS 6 位商品在目标国的进口关税、关税配额、贸易救济（反倾销/反补贴）和非关税壁垒，报价前算落地成本很有用。
- **[WTO Tariff & Trade Data](https://ttd.wto.org/en)**：世贸组织官方数据，覆盖 150 个经济体的双边关税和月度贸易看板。
- **[World Bank WITS](https://wits.worldbank.org/)**：世界银行贸易统计，按 HS6 看目标国进口来源结构（自定义查询需免费注册，数据有一定滞后）。
- **[Eurostat Easy Comext](https://ec.europa.eu/eurostat/comext/newxtweb/)**：欧盟官方细分贸易库，查欧盟各国进口来源最权威，界面较老。
- **[USA Trade Online](https://usatradeonline.census.gov/)**：美国人口普查局官方进出口统计门户。

---

## 3. 获客自动化、地图抓取、多源补全与 AI 背调 · Scraping & Automation

把「找公司 → 抓官网 → 找人并验证 → 写个性化开头 → 进 CRM」串成流水线。

### 数据库、抓取与工作流编排

- **[Apollo.io](https://www.apollo.io)**：联系人数据库与序列一体机。**注意 2026 免费额度已大幅收紧**：免费版仅 75 credits/月（查手机号 1 个扣 8 credits）、只能绑定 Gmail、日发上限 250 封，仅适合前期测 ICP。付费 Basic 年付 $49/席位/月（月付 $65），Pro $79/$99，credits 不结转。重度发信建议用它出数据，发信交给专业冷邮工具。
- **[Clay](https://www.clay.com)**：多数据源编排与 AI 背调平台，把几十个数据源串成瀑布式补全。2026 年两次改价：免费版 100 data credits + 500 actions/月；**2026-12 新增 Flex 档 $50/月**（仅月付，500 data credits + 3,000 actions）；Launch $185/月起，Growth $495/月起。能力强但上手陡峭，没专人维护容易闲置。
- **[n8n](https://n8n.io)**：开源、可自托管的工作流引擎。自托管 Community 版免费，云端 Starter €20/月（年付）。数据在自己手里、能直接串 Apify / Firecrawl / 大模型，适合懂一点技术的团队压低 SaaS 成本。
- **[Apify](https://apify.com/)**：现成爬虫市场（Actors），一键抓 Google Maps 商家、展会参展商目录和黄页。免费档每月 $5 额度，Starter $19/月，多数 Actor 按抓取事件计费。
- **[Outscraper](https://outscraper.com/)**：专攻 Google Maps 批量导出（按国家/城市/关键词抓当地批发商、经销商电话和官网），按量付费无月费，每月前 500 家免费，之后 $3/千条（10 万条以上 $1/千条）。
- **[Firecrawl](https://www.firecrawl.dev/)**：把买家官网转成干净 Markdown 供大模型做背调。免费 1,000 credits/月，Hobby $19/月（年付 $16）。**重要提醒：v1 API 已于 2026-12-17 永久关闭（返回 410），n8n 请使用官方节点并切换至 `/v2` 接口。**
- **[Exa](https://exa.ai/)**：语义搜索引擎，可按「找和现有大客户相似的公司」做探索。免费 $10/月额度，Search $4/千次请求起。
- **[Make](https://www.make.com)**：可视化自动化平台。计费单位已从 operations 改名为 **credits**，免费 1,000 credits/月，Core $12/月起（年付）；调用自带 AI 模块会消耗更多 credits。
- **[Zapier](https://zapier.com)**：集成生态最广、门槛最低。免费 100 tasks/月，Professional $19.99/月起（年付），量大时单价高。
- **[ZoomInfo](https://www.zoominfo.com)** / **[Lusha](https://www.lusha.com)** / **[Cognism](https://www.cognism.com)**：ZoomInfo 是北美标杆但年付门槛高；Lusha 轻量（免费 40 credits/月，Starter $49.90/月，电话 5 credits）；Cognism 主打欧洲与 GDPR 合规，需按团队报价且 **5 席起购**，不适合 1–2 人小团队。

### Waterfall 多源邮箱补全（单库查不到时串联查）

只靠一个数据库往往漏掉一半联系人，2026 年主流做法是按顺序串 20+ 数据源，查到有效邮箱才扣费：

- **[BetterContact](https://bettercontact.rocks/pricing)**：接 20+ 数据源，邮箱 1 credit、手机号 10 credits，查不到或 catch-all 不扣费。Starter $15/月（200 credits），Pro $49/月（1,000 credits），额度可结转（上限 2 倍）。缺点：catch-all 验证仅 Pro 及以上档位提供。
- **[FullEnrich](https://www.fullenrich.com/pricing)**：接 20+ 数据源，所有套餐**不限用户数**，带 API 与 MCP。500 credits $29/月，1,000 credits $55/月（年付 $49），工作邮箱 1 credit、手机号 10 credits，未找到不扣费。缺点：单条 credit 成本略高。
- **[Findymail](https://www.findymail.com/pricing)**：找邮箱与验证一体（含 catch-all 验证），提供 API 和 MCP，官方承诺退信率高于 5% 退还 credits。起步 $99/月（Individual 或 5,000 Finder + 5,000 验证 credits）。缺点：起步价偏高，手机号查找不覆盖欧盟。
- **[LeadMagic](https://leadmagic.io/pricing)**：偏 API 与开发者向，Basic 补全档 $49.99/月（2,000 credits），Essential $99/月（5,000 credits），找邮箱 1 credit、**邮箱验证仅 0.25 credit**，大批量跑接口划算。缺点：不退款，逾期会立即暂停 API。

### 信号驱动与 AI SDR：外贸团队先看清现实再买单

- **停服提醒**：原热门社媒信号工具 **Trigify 已于 2026-10-22 停止运营**（团队并入 HubSpot），旧攻略里的推荐请直接略过。
- **信号平台**：想低成本试水可选 **[Unify](https://www.unifygtm.com/pricing)**（有免费档，Base $20/席/月，但网站意向信号仅企业版有）。**[Common Room](https://www.commonroom.io/pricing/)**（$2,500/月年付）、**[Warmly](https://www.warmly.ai/p/pricing)**（$10,000/年起）、**[Vector](https://www.vector.co/pricing)**（$36,000/年，偏 ABM 广告）起步价高且偏北美 SaaS 生态，中小外贸团队一般用不上。
- **AI SDR 实测口碑（防交学费）**：11x（[Alice 定价页](https://www.11x.ai/products/alice/pricing)写 $36,000/年起，[帮助文档](https://docs.11x.ai/help-center/overview/11x-pricing-overview)写 $3,750/月年付，两处口径不一）、Artisan（创业版 Intern $250/月、Employee $600/月年付）、AiSDR（$1.50/联系人或全托管 $2,500/月）在 G2 上评分虽高（4.3–4.6），但页面包含大量厂商邀请或带激励的评论。Reddit（`r/sales`、`r/SaaS`、`r/b2bmarketing`）独立用户的反馈以负面为主：非英语市场文案生硬、客户名单跑偏、需要花大量时间调配置、年约带严格解约条款。对绝大多数外贸团队，**把钱花在干净名单 + 人工筛选 + 少量精写开发信，回报比直接买全自动 AI SDR 稳得多。**

---

## 4. 冷邮件基础设施、发信工具与 2025–2026 送达率红线 · Cold Email & Deliverability

开发信能不能出单，先看能不能进对方收件箱，再看写得好不好。

### 2025–2026 现行送达率红线

2026 年 Gmail、Outlook、Yahoo 均未发布新的硬性门槛，但 2024–2025 年出台的规则已经全部进入常态化严格执行阶段：

| 邮箱商 | 现行要求（≥5,000 封/天认定为批量发件人） | 实操注意 |
|---|---|---|
| **Gmail** | SPF + DKIM（≥1024-bit，推荐 2048）+ DMARC（最低 `p=none`）+ `From:` 与 SPF 或 DKIM 对齐 + 一键退订（RFC 8058） | 2025-11 起加严执行（临时 4xx / 永久 5xx 拒收）；个人 Gmail 批量认定一旦触发永久有效（仅发往 Google Workspace 企业邮箱不适用此个人规则）；垃圾举报率压在 **0.1% 以下**，绝不超 0.3% |
| **Outlook / Hotmail / Live** | SPF **和** DKIM 必须全部 Pass + DMARC 至少 `p=none` 且对齐（比 Gmail 更严） | 2025-05-05 起执行，不合规邮件**可能被直接拒收（`550 5.7.515`）**（微软自家各文档在直接拒收与先进垃圾箱的表述上存在差异） |
| **Yahoo / AOL** | SPF + DKIM + DMARC（至少 `p=none`）+ 2 天内处理退订 | 垃圾举报率低于 0.3%；2025-10 起可在 Sender Hub Insights 看举报率 |

> **单独提醒 Microsoft 365 / Outlook 企业收件箱**：2026 年末欧美冷邮件社区最普遍的痛点是发往 Gmail 还能进箱，发往 **Microsoft / Outlook 企业邮箱**的落箱率却极低。欧洲和传统制造企业大量使用 M365，开跑前务必拿真实的 M365 测试邮箱单独测落箱。

**免费体检工具：**
- **[Google Postmaster Tools](https://postmaster.google.com/)**：监控 Gmail 侧垃圾举报率与合规状态。**注意 v2 版本已宣布下线域名/IP 声誉看板**，后续以垃圾率和合规状态看板为准。
- **[MXToolbox](https://mxtoolbox.com/)**：查 SPF、DKIM、DMARC 记录和黑名单状态。
- **[Mail-tester](https://mail-tester.com/)**：发一封测试信检查配置与评分。

### 2026 下半年黑名单新风险（Spamhaus DBL 与 Validity Heatwave）

2026 年下半年，反垃圾组织对冷邮件预热网络的打击明显升级，以前的「随便买域名 + 开预热池」打法不能再照搬：

- **Spamhaus（2026-10-24）**公开重申冷邮件属于垃圾邮件，并在半年报中披露 2026 年 8 月下旬起约 **100 万个冷邮件域名**被列入黑名单。
- **Validity（2026-09-03）**推出 **[Heatwave 黑名单](https://lookup.validity.tools)**，专门识别和列入参与人工合成预热池（synthetic warming）的发件域名，已覆盖百万级域名。
- **域名实测提示（核验日 2026-12-21，状态随时可能变化）**：`instantly.ai`、`smartlead.ai` 以及邮箱代购商 `zapmail.ai` 的主域名在 Spamhaus DBL 上，`instantly.ai` 同时在 Validity Heatwave 上。**发信时务必配置独立的自定义追踪域名（Custom Tracking Domain），或直接关闭打开/点击追踪**，避免邮件正文带平台默认域名触发过滤；上线前用 [check.spamhaus.org](https://check.spamhaus.org/) 和 [lookup.validity.tools](https://lookup.validity.tools) 自查发件域。

### 冷邮件发信基础设施（Inbox Infrastructure）

只买独立副域名后，还需要配发件邮箱。以下是 2026-12 常见方案对比（起步标价）：

| 方案 | 架构类型 | 起步单价（2026-12） | 适用场景与注意 |
|---|---|---|---|
| **[Zapmail](https://zapmail.ai/pricing)** | Google / Outlook 代购，自动配 DNS | Starter $39/月（10 邮箱）；Pro 年付合 $2.50/邮箱 | 性价比高；**注意第 13 个月起按 Google 新价续费**，不支持子域名，且主域截至 2026-12-21 在 DBL 上 |
| **[Mailforge](https://www.mailforge.ai/pricing)** | 共享 IP 池 | $3/邮箱/月（最少 10 slot） | 自动配认证、换邮箱不加钱；共享 IP 信誉会受同池用户影响，无试用 |
| **[ScaledMail](https://www.scaledmail.com/pricing)** | Google / Outlook / SMTP 混合托管 | Google $3.50/邮箱；Outlook $50/域（25 邮箱） | 48 小时交付，可在同一套里混搭多服务商分散风险；报表需另购 |
| **[Infraforge](https://www.infraforge.ai/pricing)** | 专用服务器与独立 IP | $4/邮箱/月（季付），独立 IP 另加 $99/个/月 | 适合发信规范、量大的团队；成本高，无试用 |
| **[Mailreef](https://mailreef.com/pricing)** | 专用 SMTP 服务器 | $240–$249/台/月 + $0.001/封（含 150+ 邮箱） | 仅适合日发万级的大发量团队；非 Google/MS 邮箱需自测落箱 |
| **[Instantly 代购邮箱](https://instantly.ai/email-accounts)** | 平台内代购 Google 邮箱 | $5/邮箱/月 | 与 Instantly 省事衔接；单价偏高且单一依赖 Google |
| **[Smartlead SmartSenders](https://www.smartlead.ai/pricing)** | 平台内转售多家邮箱 | $3.99–$9/邮箱/月 + 域名年费 | 必须先订阅付费 Smartlead 套餐（试用期不可买）；域名锁定 12 个月不可转出 |

### 冷邮件发送与邮箱验证工具

**发送序列工具：**
- **[Instantly](https://instantly.ai)**：多邮箱轮发 + 预热 + 自带线索库。Growth $47/月（5,000 封/月，1,000 联系人），含线索积分的打包套餐 Starter $94/月，**无免费档**。发信和数据分开计费，实际预算要按总价算；注意配置自定义追踪域。
- **[Smartlead](https://www.smartlead.ai)**：无限邮箱 + 轮发 + 统一收件箱。Base $39/月（年付 $32），Pro $94/月。入门价比 Instantly 低，但验证与专用 IP 需加购。
- **[Saleshandy](https://www.saleshandy.com/)**：Starter 月付 $41（年付 $34），7 天试用，预算更紧时的备选。
- **[Lemlist](https://www.lemlist.com)**：已转型为邮件 + LinkedIn + 电话 + WhatsApp 多渠道平台。Email 套餐 $69/月（年付 $55），Multichannel $109/月（年付 $87），数据积分另计（$20/月起）。适合少而精的定制外联。
- **[Reply.io](https://reply.io)**：老牌多渠道触达。Email Volume $59/月起（年付 $49），Multichannel $99/用户/月，LinkedIn 自动化 $69/账号/月加购。
- **[Hunter.io](https://hunter.io)**：查企业邮箱 + 验证 + 轻量发信。免费 50 credits/月（仅接 1 邮箱，适合零星查人），Starter $49/月（年付 $34，2,000 credits）。
- **[Snov.io](https://snov.io)**：找邮箱 + 验证 + 发信 + 轻量 CRM。免费试用每月 50 credits，Starter $49/月（年付 $36.75），LinkedIn 自动化另加 $69/槽位/月。
- **[Mailmeteor](https://mailmeteor.com)**：Gmail / Google Sheets 轻量邮件合并。免费 50 封/天，Starter $5.99/用户/月，Premium $17.99/月才含自动跟进；**终身版已于 2024-12 停售**。

**常规邮箱验证（发信前必洗，把退信率压在 2% 以下）：**
- **[MillionVerifier](https://www.millionverifier.com/)**：大批量名单的高性价比选择。$39/1 万条、$149/10 万条、$449/100 万条，credits 永不过期（定价直接看首页）。
- **[Reoon Email Verifier](https://www.reoon.com/email-verifier/pricing/)**：极低单价。免费每天 20 次，一次性买 1 万 credits 仅 $11.90（永不过期），unknown 结果自动退额度。**局限：只标记 catch-all，不解析真假。**
- **[NeverBounce](https://www.neverbounce.com)**（ZoomInfo 旗下）：$8/千条（12 个月过期），Growth $49/月（1 万条），稳妥但单价明显高于 MillionVerifier。
- **[ZeroBounce](https://www.zerobounce.net/)**：按量最低 $39/2,000 条，企业域名注册每月送 100 次。

**Catch-all 邮箱专项验证（B2B 采购域名里有大量全收服务器）：**
- **[BounceBan](https://bounceban.com/pricing)**：不发信，靠自研算法验证 catch-all。1 万条约 $40（$0.004/条），credits 不过期；准确率数据为厂商自述，单价是普通验证器的 3–5 倍，建议只把常规验证标出 catch-all 的那批名单再过它一遍。
- **[Scrubby](https://scrubby.io/pricing)**：Starter $47/月（6,000 credits，可结转）。深度验证（3 credits/条）通过真实发信观测 72 小时内的延迟退信。优点是能筛出延迟退信；缺点是耗时长、会真实发信且不退款。

### 送达率掉进垃圾箱急救清单（5 步）

1. **立刻暂停该域名发信**，不要继续硬发拉高举报率。
2. **查黑名单**：用 [MXToolbox](https://mxtoolbox.com/)、[check.spamhaus.org](https://check.spamhaus.org/) 和 [lookup.validity.tools](https://lookup.validity.tools) 查发件域名和追踪域名是否被列入。
3. **关掉打开率/点击追踪像素**，改发纯文本邮件，去掉正文里的外链和图片附件。
4. **切走预热池并查认证**：确认 SPF、DKIM（2048-bit）、DMARC 全部 Pass 且与 `From:` 对齐；若因预热池进名单，直接换新副域名重启。
5. **分收件商重测**：把 Gmail 客户和 M365/Outlook 客户拆成两条发送计划，先按每天每箱 10–15 封低量恢复，观察回复与退信。

---

## 5. 询盘筛选、访客识别与 CRM · Inquiry Qualification & CRM

### CRM 工具

- **[HubSpot CRM](https://www.hubspot.com)**：免费版即可管联系人、跟进记录和销售管道，小团队起步够用；付费高级功能价格上升快。
- **[Pipedrive](https://www.pipedrive.com)**：界面直观，专注推进商机阶段，适合 SOHO 和中小外贸团队。
- **[Zoho CRM](https://www.zoho.com/crm/)**：性价比高、办公套件全，缺点是设置项多、上手稍繁琐。

### 网站访客识别与数据补全

- **[Leadfeeder](https://www.leadfeeder.com)**：基于企业 IP 反查识别访问官网但未留资的公司。**品牌更新：Dealfront 已于 2026-03-24 统一改回 Leadfeeder 品牌。** Lite 档永久免费（每月最近 100 家公司，保留 7 天历史）；Discover 年付折合 €79/月起（月付 €113）；查具体联系人需 Activate €369/月起。欧洲数据与 GDPR 背景强。
- **[RB2B](https://www.rb2b.com/)**：网站访客识别。**2026 档位变化**：免费版现在**只含公司级识别**（150 次/月，全球可用，不含个人与邮箱）；个人级识别（推 LinkedIn 主页）从 Starter $79/月起，含邮箱和集成需 Pro $149/月起，且**个人级仅限美国访客**。
- **[HubSpot Data Enrichment（原 Clearbit / Breeze Intelligence）](https://www.hubspot.com/products/crm/data-enrichment)**：Clearbit 并入 HubSpot 后，原 Breeze Intelligence 名称已停用，现改称 Data Enrichment。作为各 Hub 付费版（Starter 起，Smart CRM 需 Pro 起）自带功能，**不消耗 HubSpot Credits**；免费版 CRM 不含，且不单独售卖，非 HubSpot 用户直接用 Apollo 或 BetterContact。

### 过滤 2026 高发的 AI 垃圾询盘与同行套价

2026 年外贸圈反馈收到大量 AI 生成的长篇假询盘和同行套价。进 CRM 前建议用四个硬字段给询盘打分：
1. **发件邮箱后缀**是否与对方公司官网一致（免费邮箱 + 含糊公司名优先降级）；
2. **采购规格与数量**是否具体（有无型号、材质、目标 MOQ、交期或图纸附件）；
3. **公司真实性**是否能在 LinkedIn / 官网 / 海关记录里交叉核对；
4. **回复互动测试**：先抛 2 个关键技术或交期问题再报阶梯价，AI 自动回复或纯套价通常答不上具体工艺细节。

---

## 6. WhatsApp 与社媒触达 · WhatsApp & Social Outreach

中东、拉美、东南亚、印度的买家往往更习惯在 WhatsApp 上谈单。

### 2025–2026 Meta WhatsApp Business API 关键规则变化

1. **按条计费（2025-07-01 起生效）**：Meta 已取消按 24 小时会话计费，改为按**每条送达的消息**按「消息类别 + 收件人国家区号」计费。
2. **客服消息恢复收费（2026-10-01 起）**：24 小时窗口内的客服消息（Service）和工具类回复不再无限免费，改为每号码每月提供 **1,000 条免费客服消息**（不结转），超出按条收费；未绑付款方式超额会停止送达。下一次调价在 2027-01-01（印度、印尼费率下调）。
3. **营销模板动态限频与美国限制**：Meta 不设固定的单人营销消息条数上限，而是按收件人近期的已读率动态限制（触发错误码 `131049` 时至少等 24 小时重发）；**目前 WhatsApp 不向美国号码送达营销模板消息**。
4. **Coexistence 共存模式**：支持同一个手机号同时登录 WhatsApp Business App 和 Cloud API（同步近 6 个月记录，App 手动发继续免费，API 发按量计费，速率固定 20 mps）。已覆盖欧盟、英国、日本、印度、澳洲等地区，需通过官方合作伙伴开通。

### 常用工具

- **[WhatsApp Business](https://business.whatsapp.com)**：官方免费 App，小团队手动跟单、发产品目录起步够用。
- **[WATI](https://www.wati.io)**：官方 API 团队共享收件箱与自动化。Growth $64/月（按季付，含 3 用户），Pro $135/月，Meta 模板消息费另算，有 7 天试用。
- **[360dialog](https://360dialog.com)**：官方认证 API 服务商，平台月费 **€49/号码/月**（Premium €99）加 Meta 原价消息费（官方承诺不在 Meta 费率上加价），适合有开发能力想直连 API 的团队。
- **[Twilio](https://www.twilio.com)**：老牌全球通讯 API（WhatsApp / 短信 / 语音），文档完善，偏开发向。
- **[Unipile](https://www.unipile.com/)**：统一消息 API（LinkedIn、WhatsApp、Instagram、邮件），最低 **€49/月（含 10 账号）**，方便接 n8n。**风险提醒：官方 FAQ 明确说明其 LinkedIn、WhatsApp、Instagram 接入采用逆向工程，非官方 API，账号封禁风险高于 WATI/360dialog。**

> 切勿用主力 WhatsApp 号向陌生人批量群发营销消息，先获取对方同意（opt-in）再上 API 自动化。

---

## 7. 展会获客、名片扫描与海外红人 · Trade Shows & Influencers

### 全球展会查询

- **[10times](https://10times.com)**：全球展会库，按行业、国家、时间查展并提前约见；2026 年起首页部分 Radar 与参展商信息需登录后查看。
- **[Trade Fair Dates](https://www.tradefairdates.com)**：欧洲展会覆盖全，适合与 10times 交叉核对排期。

### 展会名片 / 胸卡扫描进 CRM（当天跟进不丢人）

- **[HubSpot 移动端名片扫描](https://knowledge.hubspot.com/import-and-export/import-contacts-on-the-hubspot-mobile-app)**：HubSpot App 内置名片和二维码扫描，**所有套餐（含免费 CRM）可用**，直接生成联系人。局限：仅支持 iOS 16+ 和 Android（不支持 iPad），无 AI 背调补全。
- **[HiHello](https://www.hihello.com/pricing)**：电子名片加扫描，Personal 免费（每月扫 5 张），Pro 年付 $6/月（月付 $8，每月 20 张含联系人补全），可同步 HubSpot / Salesforce。
- **[Blinq](https://blinq.me/pricing)**：通用名片/胸卡/LinkedIn 扫描，Free 起步，Pro 年付 $16.58/月；完整展会线索采集模块需另购（$500/场或 $4,999 不限场）。
- **[Popl](https://popl.co/pages/pricing)**：专攻展会的通用胸卡扫描与补全平台，官方称遇到加密胸卡二维码也能识别印刷姓名与公司再补全，适合一年跑多场大展的中大型团队，需询价。

### 海外红人与 KOL

- **[Modash](https://www.modash.io)**：覆盖 3.8 亿+ 创作者（Instagram / YouTube / TikTok），Essentials **年付 $199/月（月付 $299）**，14 天试用限看 20 个主页。门槛偏高，适合已有明确红人预算的品牌。
- **[TKMetrics](https://tkmetrics.com/)**：免费查 TikTok 创作者公开数据、按国家浏览，CSV 导出需注册。局限：仅覆盖 TikTok，完整分析目录约 1,349 名创作者，部分数据需付费购买。
- **[Upfluence](https://www.upfluence.com)**：红人全流程管理平台，按模块定制报价，**最低合约 12 个月**，适合成熟品牌。

---

## 8. 买家背调与外贸防骗 · Buyer Verification & Scam Prevention

2026 年外贸社区高频骗局集中在三类：WhatsApp 陌生客户主动提 **USDT 付款**、发件邮箱后缀与目标公司官网不一致却要求 **50 天账期**、以及冒充买家的**代发钓鱼邮件**。在发样品、给账期或点对方发来的压缩包/链接前，花 5 分钟做一次背调：

- **[OpenCorporates](https://opencorporates.com/)**：全球公司注册主体公开检索，核对买家法定名称、注册地和存续状态。
- **[UK Companies House](https://find-and-update.company-information.service.gov.uk/)**：英国官方企业登记免费查询，可直接看董事名单和公开年报。
- **[GLEIF LEI Search](https://search.gleif.org/)**：全球法人识别码免费检索，适合核对跨国大买家的真实主体与注册地址。
- **[外贸询盘真假检测](https://modalcube.com/tools/xunpan-yanzhen)**：免费中文在线工具，粘贴询盘正文和签名，快速核对发件邮箱、公司官网和域名注册时间，排查可疑链接、索样运费和收款变更等风险信号并生成英文追问回复。局限：仅作邮件级初筛，不能核验企业真实工商存续与偿付能力，涉及账期或大额交易仍需配合上述官方库和中信保核实，粘贴前建议脱敏。

**四条核验底线：**
1. **核对域名与邮箱**：只认对方官网同域名企业邮箱，警惕字母替换的相似钓鱼域名；
2. **拒绝异常付款方式**：陌生 B2B 客户首次合作就提 USDT、私人账户代付或要求先付「认证费/解冻费」的，直接终止；
3. **赊账必查信用**：要求 OA 账期前先查中信保额度，或先跑 1–2 笔小额前 T/T 测试单；
4. **不点陌生附件和登录页**：遇到「查看 RFQ 请先登录你的企业邮箱」的网页链接，一律当钓鱼处理。

---

## 9. 开源自托管获客工具 · Open-Source Self-Hosted Tools

适合有技术能力、在意数据归属和长期订阅成本的团队（Star 数核验于 2026-12-22）：

- **[Crawl4AI](https://github.com/unclecode/crawl4ai)**（约 8.9 万 ★，Apache-2.0）：面向大模型的开源爬虫，输出干净 Markdown 和结构化字段，带 MCP，可替代部分 Firecrawl 场景；强反爬站点仍需自配代理。
- **[Twenty CRM](https://github.com/twentyhq/twenty)**（约 6.2 万 ★）：现代技术栈开源 CRM，接口灵活、社区活跃；注意其许可证非标准 OSI 协议，商用前先读 LICENSE，且外贸邮件同步和 WhatsApp 需自行扩展。
- **[listmonk](https://github.com/knadh/listmonk)**（约 2.4 万 ★，AGPL-3.0）：单文件部署的高性能邮件列表与 Newsletter 系统，适合给已留资老客户发新品通讯；定位是许可式邮件，不含冷邮序列跟进。
- **[Postal](https://github.com/postalserver/postal)**（约 1.7 万 ★，MIT）：自建交易邮件投递平台（类似自托管 SendGrid），适合官网通知与订单邮件，不适合直接用自建 IP 发冷邮件。
- **[Mautic](https://github.com/mautic/mautic)**（约 1.1 万 ★）：开源营销自动化（线索打分、表单、培育流程），基于 PHP，部署维护相对重。
- **[Reacher](https://github.com/reacherhq/check-if-email-exists)**（约 1 万 ★，MIT）：Rust 编写的 SMTP 邮箱验证服务，可自建接口省验证费；局限是对 catch-all 无效，且服务器需干净出口 IP 和 25 端口。
- **[gosom/google-maps-scraper](https://github.com/gosom/google-maps-scraper)**（约 8,900 ★，MIT）：开源 Google Maps 商家抓取工具，支持 CLI、Web UI、REST API 和内置 MCP，可导出 CSV/JSONL；抓取需注意代理与平台服务条款风险。

---

## 落地页承接：工具买齐还是没单先查网站

前面所有工具都是在把目标买家引到你的官网或产品页。如果访客点进来遇到以下问题，前面的开发信、海关数据和 LinkedIn 预算都会折损：

- 海外打开首屏超过 3 秒，移动端排版错位或图片模糊；
- 页面看不到真实产品参数、资质文件或清晰的询盘入口；
- 表单必填项过多吓跑买家，或者没配反垃圾验证（如 [Cloudflare Turnstile](https://www.cloudflare.com/products/turnstile/)）导致每天收满垃圾广告。

开跑批量获客前，先做四项基础体检：
1. 用 **[PageSpeed Insights](https://pagespeed.web.dev/)** 测移动端跑分（目标 80+）；
2. 用 **[外贸网站 SEO 和 GEO 检测](https://modalcube.com/check)** 核对官网当前的海外可见度，自动生成 25 个买家词和采购问题，一次看清谷歌前 10、必应/雅虎排名以及 ChatGPT、Gemini、Copilot 推荐实测（自动词包适合做基线体检，细分子品类需结合 GSC 人工补词）；
3. 把准备放进开发信的产品页放进 **[外贸产品页询盘诊断](https://modalcube.com/tools/chanpinye-xunpan)** 过一遍规格、认证、起订量、交期和询价表单缺口，参考给出的英文改稿（基于公开页面静态分析，需配合 GA4 或 Clarity 看真实访客行为）；
4. 用手机走一遍从产品页到提交询盘的完整流程，必填项控制在 3–4 项（姓名、公司邮箱/WhatsApp、需求简述）。

我自己的外贸站之前找 [模酷 ModalCube](https://modalcube.com) 重做过，手机端加载速度和跑分提升明显，有建站需求可以直接联系他们（微信 **gav1nq**）。

---

## 三种预算下的获客组合

| 阶段 | 目标 | 工具组合示例 | 月成本量级 |
|---|---|---|---|
| **0 → 1 冷启动** | 验证品类与话术是否有回复 | Trade Map + ImportYeti 免费版 + Prospeo/Hunter 免费额度 + MXToolbox + HubSpot 免费 CRM + WhatsApp Business | 近 0 |
| **1 → 10 稳定跑量** | 建立可持续的多邮箱发信与跟进 | 独立相似副域名 × 2–3 + Zapmail/Mailforge + Smartlead/Instantly（自定义追踪域）+ MillionVerifier + BounceBan（仅洗 catch-all）+ Sales Navigator + Pipedrive/HubSpot | $250–$500/月 |
| **10 → N 团队规模化** | 自动化背调与多渠道协同 | n8n / Clay + Apify / Firecrawl `/v2` + BetterContact/FullEnrich + ImportGenius/Volza + ScaledMail/Infraforge + WATI + Leadfeeder + 专人维护 | $1,000+/月 |

---

## 可复制模板与 n8n 工作流 · Templates & Workflows

### 可直接导入的 n8n 工作流骨架

- **[`workflows/n8n-google-maps-lead-pipeline.json`](workflows/n8n-google-maps-lead-pipeline.json)**：一条最小可用的海外线下买家开发流水线骨架（Apify 抓 Google Maps 商家 → Firecrawl `/v2` 提取买家官网 Markdown → HTTP 验证邮箱 → 写入待发名单）。导入说明与发信前自查步骤见 **[`workflows/README.md`](workflows/README.md)**。

### 可复制表格字段模板

| 模板 | 建议字段 |
|---|---|
| ICP 客户画像 | 目标国家、细分行业、公司规模、采购角色、常见痛点、现有替代供应商、首选触达渠道 |
| 线索与询盘评分表 | 域名与官网匹配度、采购量级、产品规格明确度、预算/交期信号、邮箱验证结果、优先级 |
| 精写冷邮件 Brief（日发 15–30 封） | 触发事件（展会/新产品/海关记录）、对方具体痛点、一句可验证的产能/案例证据、低门槛 CTA、退订方式 |
| 发件域名上线检查表 | 独立相似副域名（非主站子域名）、SPF、DKIM（2048-bit）、DMARC、自定义追踪域（或关追踪）、Spamhaus/Heatwave 自查、M365 实测落箱 |
| CRM 跟进字段 | 线索来源、首触达日期、最近互动、下一步动作、负责人、预计金额、预计成交月份、丢单原因 |

---

## 避坑清单（社区真实案例）· Pitfalls

- **用主域名或主站子域名发冷邮件**：主域名进黑名单会连累老客户报价邮件；社区实测子域名与主域名的信誉并不完全隔离，稳妥做法是单独买相似的新域名。
- **只测 Gmail 落箱，忽略 Microsoft / Outlook**：很多团队把 Gmail 调通后直接全量发，结果欧洲企业 M365 收件箱落箱率接近零。发前必须分收件商实测。
- **迷信 AI 堆量群发**：2026 年社区大量复盘显示，发 4,000–5,000 封模板化 AI 开发信零约见很常见；反而把发信量降到每天 15–30 封、结合对方官网和采购记录精写的邮件，回复率明显更高。
- **盲目依赖预热池和平台默认追踪域名**：2026 下半年 Spamhaus 和 Validity Heatwave 专门打击合成预热网络和批量冷邮域名，必须配自定义追踪域或发纯文本，并定期查名单。
- **拿海关数据直接当邮箱库**：提单给的是进口商公司名和货运记录，通常不含采购负责人邮箱，要配合 Sales Navigator 和多源补全工具找人。
- **拿免费邮箱验证器直接发 catch-all 名单**：普通验证器（包括 Reoon）只能标记 catch-all 无法判断真假，直接硬发会拉爆退信率，应单独挑出来过 BounceBan 或分批小量测试。
- **LinkedIn 新号直接上自动化插件**：2026 年平台会检测浏览器扩展，新号先做身份认证、发几周行业内容，再低频人工加人。
- **WhatsApp 陌生人提 USDT 或换邮箱要账期**：按第 8 节先查企业登记和域名，别急着发货或付任何名义的费用。

---

## 常见问题 FAQ

**1. 2026 年底做外贸冷邮件还能出单吗？**
能，但「无脑堆量 + 套旧模板」基本失效。把发信量压低、做干净的细分名单、单独测过 M365 落箱、用纯文本写清你和对方的业务关联，仍然是最可控的主动获客渠道之一。

**2. 副域名买什么后缀？需要用子域名吗？**
优先选 `.com`（Spamhaus 2026 报告显示 `.help` 等冷门便宜后缀黑名单比例极高），选与主站相近的独立域名，不要用主站的子域名。

**3. Apollo 免费版现在还够用吗？**
不够跑量。2026 年免费版只剩 75 credits/月且只能连 Gmail，适合前期测试目标客户画像；真要批量找人，需要付费或搭配 Apify / Outscraper + BetterContact。

**4. 发往 Google Workspace 企业邮箱也受 5,000 封/天规则限制吗？**
Google 官方 FAQ 明确写明，这套 5,000 封/天批量发件人指南仅针对发往**个人 Gmail 账户**的邮件，不适用于发往 Google Workspace 企业账户的邮件。但 SPF/DKIM/DMARC 仍是发往所有企业邮箱的基本底线。

**5. 到底要不要买 11x、Artisan 这类全自动 AI SDR？**
中小外贸团队不建议一上来就签年约。价格高（年付数千到数万美元），非英语市场和工业品细分场景效果不稳定。自己用 n8n + Firecrawl + 人工审核复核前 50 封，成本低且可控。

**6. 收到很长的英文询盘，怎么判断是不是 AI 群发或套价？**
看四点：邮箱域名是否对得上真实公司官网、有没有具体型号/数量/图纸、公司是否有真实进口或社媒痕迹、追问 2 个工艺/包装细节后对方能不能正常回答。

**7. WhatsApp 既想业务员手机手动聊，又想接 CRM 怎么办？**
优先看支持 Meta **Coexistence** 共存模式的官方 API 服务商，同一个号码可以同时在 WhatsApp Business App 和 API 上使用，App 手动聊天继续免费。

**8. 海关数据买哪家最划算？**
只做美国市场先用 ImportYeti 免费版（需要空运/出口或墨西哥再买 $50/月付费版）；需要多国数据先用 Volza 免费档测目标国字段完整度，确认有真数据再考虑年付。

---

## 补充资源

- **[LinkedIn Sales Solutions Resource Center](https://business.linkedin.com/sell/resources)**：LinkedIn 官方销售与社交获客资料。
- **[Google SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)**：官方搜索基础指南，配合修好承接落地页。
- **[网站 SEO 排名查询](https://modalcube.com/tools/seo-paiming)**：免付费订阅的快速排名抽查工具，输入官网即可查海外买家常搜词在谷歌前 30 名、必应和雅虎前 10 名的自然排名与同行独立站（适合初步摸底，长期监测仍需配 Google Search Console）。
- **[TikTok Ads Help Center](https://ads.tiktok.com/resources/)**：短视频与信息流线索广告官方文档。
- **[OWASP ASVS](https://asvs.owasp.org/)**：落地页涉及表单、文件上传或 CRM 接口时的基础安全检查标准。
- **[FactoryBase](https://factorybase.ai)**：面向海外买家的中国供应商尽调档案库，由平台基于公开数据整理，支持买家免费查询和 MCP 接入；工厂认证审核为付费服务。
- **兄弟清单**：做工厂官网、资质认证、2026–2027 欧美法规合规与 RFQ/3D 目录，见 [awesome-gongchang-chuhai](https://github.com/Lowlp86/awesome-gongchang-chuhai)。

---

## 数据来源与核验日期 · Sources

以下数据与规则均于 **2026-12-21** 对照一手页面核验（价格和黑名单状态可能随时变动，请以各官网当日页面为准）：

- **买家调研**：[Gartner 2026-03](https://www.gartner.com/en/newsroom/press-releases/2026-03-09-gartner-sales-survey-finds-67-percent-of-b2b-buyers-prefer-a-rep-free-experience)、[Gartner 2025-06](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-sales-survey-finds-61-percent-of-b2b-buyers-prefer-a-rep-free-buying-experience)、[6sense 2026 Buyer Experience Report](https://6sense.com/buyer-experience-report-2026)、[Forrester State of Business Buying 2026](https://www.forrester.com/blogs/state-of-business-buying-2026/)。
- **冷邮件基准（厂商统计）**：[Instantly 2026 Report](https://instantly.ai/cold-email-benchmark-report-2026)、[Belkins 2026 Response Rates](https://belkins.io/blog/cold-email-response-rates)、[Belkins 2026 Follow-up](https://belkins.io/blog/sales-follow-up-statistics)。
- **邮箱与平台规则**：[Google Email Sender Guidelines](https://support.google.com/a/answer/81126)、[Google FAQ 2025-11 Enforcement](https://support.google.com/a/answer/14229414)、[Postmaster Tools v2](https://support.google.com/mail/answer/16594218)、[Microsoft Outlook High-Volume Senders](https://techcommunity.microsoft.com/blog/microsoftdefenderforoffice365blog/strengthening-email-ecosystem-outlook%E2%80%99s-new-requirements-for-high%E2%80%90volume-senders/4399730)、[Yahoo Sender Best Practices](https://senders.yahooinc.com/best-practices/)、[Spamhaus 2026-10-24](https://www.spamhaus.org/resource-hub/spam/cold-email-one-year-on)、[Validity Heatwave 2026-09-03](https://validity.com/press-releases/validity-launches-heatwave-blocklist-to-combat-unethical-cold-email-practices-and-synthetic-domain-warming)、[Meta WhatsApp Pricing](https://developers.facebook.com/docs/whatsapp/pricing)、[Meta Coexistence](https://developers.facebook.com/docs/whatsapp/embedded-signup/custom-flows/onboarding-business-app-users)、[LinkedIn Prohibited Software](https://www.linkedin.com/help/linkedin/answer/a1341387)。

---


## 公共数据 API（Apify）

- [公司社交账号 MCP：从官网找到 LinkedIn 与社交链接](https://apify.com/publicrecords/company-social-profile-finder) - 根据公司名称或官网，找到其 LinkedIn、X、YouTube、Instagram 和 Facebook 账号，并附证据 (Apify).
- [Google 广告透明度 MCP：竞品广告](https://apify.com/publicrecords/google-ads-transparency-scraper) - 从 Google 广告透明度中心获取竞品新投放、投放中和已停止的 Google 广告，含首次和最后展示日期 (Apify).
- [Ashby 职位 MCP：任意日期以来的新职位](https://apify.com/publicrecords/ashby-jobs-scraper) - 任意 Ashby 招聘页面自指定日期或时间窗口（24 小时、7 天、30 天）以来发布的新职位，含完整信息 (Apify).
- [Greenhouse 职位 MCP：任意日期以来的新职位](https://apify.com/publicrecords/greenhouse-jobs-scraper) - 任意 Greenhouse 招聘页面自指定日期或时间窗口（24 小时、7 天、30 天）以来发布的新职位，含完整信息 (Apify).
- [Lever 职位 MCP：任意日期以来的新职位](https://apify.com/publicrecords/lever-jobs-scraper) - 任意 Lever 招聘页面自指定日期或时间窗口（24 小时、7 天、30 天）以来发布的新职位，含完整信息 (Apify).
- [SmartRecruiters 职位 MCP：任意日期以来的新职位](https://apify.com/publicrecords/smartrecruiters-jobs-scraper) - 任意 SmartRecruiters 招聘网站自指定日期或时间窗口（24 小时、7 天、30 天）以来发布的新职位，含完整信息 (Apify).

## 贡献

欢迎提 Issue 或 PR，详见 [CONTRIBUTING.md](CONTRIBUTING.md)：

- 工具涨价、改名、停服或链接失效，欢迎直接修正；
- 新增工具请附带干净官方 URL（不含 `?utm_` 等追踪参数）以及明确优缺点与费用门槛；
- 开源项目或实测好用的 n8n 工作流模板同样欢迎。

---

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=Lowlp86/awesome-waimao-kaifa-kehu&type=Date)](https://star-history.com/#Lowlp86/awesome-waimao-kaifa-kehu&Date)

---

## License

[CC0 1.0 Universal](LICENSE)：公共领域，可自由复制、修改和商用，无需署名。

---

## 关于

这份清单由 **Leo** 维护，定期复核链接与价格。如果对你的外贸开发工作有帮助，欢迎点个 Star 方便后续查阅。
