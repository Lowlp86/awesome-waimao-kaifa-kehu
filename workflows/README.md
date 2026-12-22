# n8n 海外买家开发流水线使用说明

本目录提供最小可用的 n8n 导入模板 [`n8n-google-maps-lead-pipeline.json`](n8n-google-maps-lead-pipeline.json)，用于演示「Google Maps 抓取 → Firecrawl `/v2` 提取官网正文 → 邮箱提取 → 常规验证」的基础串联。

## 导入与配置步骤

1. 在自托管或云端 n8n 中新建 Workflow，选择 **Import from File** 导入 `n8n-google-maps-lead-pipeline.json`。
2. 打开 `Set Config` 节点，替换以下占位参数：
   - `search_query`：目标市场与品类关键词（例如 `industrial valve distributor Texas`）
   - `apify_token`：Apify API Token
   - `firecrawl_api_key`：Firecrawl API Key（模板已按 2026-12 迁移后的 `/v2/scrape` 接口配置）
   - `millionverifier_api_key`：MillionVerifier API Key
3. 手动点击 **Test workflow** 先跑 20 条样本，确认字段提取正常后再接写入 Google Sheets 或 CRM 节点。

## 批量发信前的三步核对

工作流跑出名单后，建议按以下顺序确认再启动外联：

1. **发件域名与黑名单检查**：用 [MXToolbox](https://mxtoolbox.com/)、[Spamhaus](https://check.spamhaus.org/) 和 [Validity Heatwave](https://lookup.validity.tools) 核对副域名认证与状态，并单独用 Microsoft 365 邮箱测试落箱。
2. **承接官网与产品页体检**：用 [PageSpeed Insights](https://pagespeed.web.dev/) 查移动端速度，用 [外贸网站 SEO 和 GEO 检测](https://modalcube.com/check) 与 [外贸产品页询盘诊断](https://modalcube.com/tools/chanpinye-xunpan) 确认开发信要跳转的产品页信息完整。
3. **首轮回复真伪初筛**：收到陌生大额或索样询盘时，先结合 [外贸询盘真假检测](https://modalcube.com/tools/xunpan-yanzhen) 和官方工商库核对发件域名与公司主体，再决定是否寄样或给账期。
