<div align="center">

# langchain-brightdata

**Bright Data 网页数据 API 的 LangChain 集成**

[![PyPI 版本](https://img.shields.io/pypi/v/langchain-brightdata?color=blue)](https://pypi.org/project/langchain-brightdata/) [![Python](https://img.shields.io/pypi/pyversions/langchain-brightdata)](https://pypi.org/project/langchain-brightdata/) [![许可证：MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT) [![下载量](https://img.shields.io/pypi/dm/langchain-brightdata)](https://pypi.org/project/langchain-brightdata/)

[安装](#安装) • [快速开始](#快速开始) • [工具](#工具) • [配置](#配置) • [资源](#资源)

</div>

---

## 概述

**langchain-brightdata** 为 [Bright Data](https://www.bright.cn/) 的网页数据 API 提供 LangChain 工具，让你的 AI 智能体能够：

- **搜索** - 使用地理位置定向和语言自定义功能查询搜索引擎
- **获取** - 读取任意网页，包括受反机器人机制保护的网页
- **抓取** - 从 Amazon、LinkedIn 和 100 多个域名提取结构化数据
- **搜索爬虫工具** - 查找适用于某个网站的现成抓取工具及其所需输入

---

## 安装

```bash
pip install langchain-brightdata
```

**要求：** Python 3.9+

---

## 快速开始

### 1. 获取 API 密钥

在 [Bright Data](https://www.bright.cn/) 注册，并从控制面板获取 API 密钥。

### 2. 设置身份验证

```python
import os
os.environ["BRIGHT_DATA_API_KEY"] = "your-api-key"
```

或直接传入：

```python
from langchain_brightdata import BrightDataSERP
tool = BrightDataSERP(bright_data_api_key="your-api-key")
```

### 3. 与 LangChain 智能体配合使用

```python
from langchain_brightdata import BrightDataSERP, BrightDataWebFetch, BrightDataWebScraperAPI
from langchain.agents import initialize_agent, AgentType
from langchain_openai import ChatOpenAI

# Initialize tools
tools = [
    BrightDataSERP(),
    BrightDataWebFetch(),
    BrightDataWebScraperAPI()
]

# Create agent
llm = ChatOpenAI(model="gpt-4")
agent = initialize_agent(tools, llm, agent=AgentType.OPENAI_FUNCTIONS)

# Run
agent.run("Search for the latest AI news and summarize the top result")
```

---

## 工具

### BrightDataSERP

获取支持地理位置定向和自定义的搜索引擎结果。

```python
from langchain_brightdata import BrightDataSERP

serp = BrightDataSERP()

# Simple search
results = serp.invoke("latest AI research")

# Advanced search
results = serp.invoke({
    "query": "electric vehicles",
    "country": "de",
    "language": "de",
    "search_type": "nws"
})
```

#### 参数

| 参数 | 类型 | 默认值 | 说明 |
|-----------|------|---------|-------------|
| `query` | str | 必填 | 搜索查询 |
| `search_engine` | str | `"google"` | 搜索引擎（`google` 或 `bing`） |
| `country` | str | `"us"` | 两位字母的国家/地区代码。在 Bing 上大多数时候会遵循此设置，但并非总是如此 |
| `language` | str | `"en"` | 语言代码。实际仅适用于 Google：Bing 会使用相应国家/地区的语言回答 |
| `search_type` | str | `None` | 仅适用于 Google。`None`（网页）、`"isch"`（图片）、`"shop"`、`"nws"`（新闻）、`"jobs"` |
| `device_type` | str | `None` | `None`（桌面端）、`"mobile"`、`"ios"`、`"android"` |
| `parse_results` | bool | `True` | 结构化 JSON。`False` 返回原始 HTML 页面 |

每次搜索返回约 10 条结果。`results_count` 已不再起作用，因为 Google 和 Bing 已不再允许请求选择结果数量。为保持现有代码正常运行，仍会接受该参数，并将在 0.4.0 中移除。

---

### BrightDataWebFetch

读取一个网页，包括会阻止普通请求的页面。它只需要 API 密钥：不会使用或创建区域。

```python
from langchain_brightdata import BrightDataWebFetch

fetch = BrightDataWebFetch()

# Markdown by default
content = fetch.invoke({"url": "https://example.com"})

# Plain text or the page source
content = fetch.invoke({"url": "https://example.com", "format": "text"})
```

无法读取的页面会以错误返回，绝不会作为页面内容返回。错误会指明 URL，并按 Bright Data 发回时的原样携带其回复：

```
Could not read https://example.com/missing: The navigation resulted in a dead page (404 status code) (dead_page)
Could not read https://example.com (Bright Data replied: HTTP 401: Invalid credentials).
```

大多数页面会在几秒内返回。对于响应缓慢的页面，最多等待 120 秒；之后，错误会携带 Bright Data 的最后一次回复。要更改时限，请在创建工具时设置：

```python
fetch = BrightDataWebFetch(timeout=180)
```

如果 Bright Data 返回 HTTP 502（其服务器端错误），工具会再请求一次。

Bright Data 只会在大约一分钟后回复“仍在处理中”，因此低于 75 秒的时限无法为跟进缓慢页面留出时间。超过时限后不会发送新请求；已经在途的请求可能稍晚片刻才结束。

#### 参数

| 参数 | 类型 | 默认值 | 说明 |
|-----------|------|---------|-------------|
| `url` | str | 必填 | 要读取页面的完整 URL |
| `format` | str | `"markdown"` | `"markdown"`、`"text"`（纯文本）或 `"html"`（页面源代码） |

`BrightDataUnlocker` 已移除。请改用 `BrightDataWebFetch`。

---

### BrightDataSearchScrapers

查找适用于某个网站的现成 Bright Data 爬虫及其所需输入。它只查找抓取工具，不会运行它们。它读取 Bright Data 的公开爬虫目录，因此不需要也不会发送 API 密钥。

```python
from langchain_brightdata import BrightDataSearchScrapers

search_scrapers = BrightDataSearchScrapers()
found = search_scrapers.invoke({"query": "amazon products", "limit": 1})
```

使用 1 到 3 个简单关键词：网站名称和数据类型。回答是一个 JSON 字符串，最佳匹配排在最前（此处缩短为五种方法之一）：

```json
{"query": "amazon products", "results": [{"id": "gd_l7q7dkf244hwjntr0", "name": "Amazon products", "site": "amazon.com", "methods": [{"method": "collect_by_url", "required": ["url"], "optional": 5}]}], "unmatched_words": []}
```

每种方法都会按名称列出其必需输入，并统计可选输入的数量。`unmatched_words` 保存查询中未被任何爬虫工具提及的词。拼写错误的网站名称会被修正并报告，如 `"corrections": {"linkedn": "linkedin"}` 所示。粘贴的 URL 或域名会按其网站名称进行搜索。

有内容需要说明时，`note` 会紧跟在 `query` 之后、结果之前：无匹配项、某个词未被任何抓取工具提及、拼写已修正，或无法加载输入（此时 `required` 为 `null`）。`limit` 的取值为 1 到 10，默认为 5。目录和每个返回爬虫的输入会在内存中保留 24 小时，因此重复搜索不会发送请求。单次搜索中的输入加载会在 20 秒后停止。

---

### BrightDataWebScraperAPI

从热门网站提取结构化数据。

```python
from langchain_brightdata import BrightDataWebScraperAPI

scraper = BrightDataWebScraperAPI()

# Amazon product
product = scraper.invoke({
    "url": "https://www.amazon.com/dp/B08L5TNJHG",
    "dataset_type": "amazon_product"
})

# LinkedIn profile
profile = scraper.invoke({
    "url": "https://www.linkedin.com/in/satyanadella/",
    "dataset_type": "linkedin_person_profile"
})
```

#### 参数

| 参数 | 类型 | 默认值 | 说明 |
|-----------|------|---------|-------------|
| `url` | str | 必填 | 要抓取的 URL |
| `dataset_type` | str | 必填 | 要提取的数据类型 |
| `zipcode` | str | `None` | 用于指定位置数据的邮政编码 |

#### 支持的数据集类型（44 个数据集）

<details>
<summary><strong>电商（10 个数据集）</strong></summary>

| 类型 | 说明 | 必填输入 |
|------|-------------|-----------------|
| `amazon_product` | 商品详情、价格和规格 | `url`（包含 /dp/） |
| `amazon_product_reviews` | 客户评论和评分 | `url`（包含 /dp/） |
| `amazon_product_search` | Amazon 搜索结果 | `keyword`, `url` |
| `walmart_product` | Walmart 商品数据 | `url`（包含 /ip/） |
| `walmart_seller` | Walmart 卖家信息 | `url` |
| `ebay_product` | eBay 商品数据 | `url` |
| `homedepot_products` | Home Depot 商品数据 | `url` |
| `zara_products` | Zara 商品数据 | `url` |
| `etsy_products` | Etsy 商品数据 | `url` |
| `bestbuy_products` | Best Buy 商品数据 | `url` |

</details>

<details>
<summary><strong>LinkedIn（5 个数据集）</strong></summary>

| 类型 | 说明 | 必填输入 |
|------|-------------|-----------------|
| `linkedin_person_profile` | 职业资料数据 | `url` |
| `linkedin_company_profile` | 公司信息 | `url` |
| `linkedin_job_listings` | 职位列表详情 | `url` |
| `linkedin_posts` | 帖子内容和互动数据 | `url` |
| `linkedin_people_search` | 搜索人员 | `url`, `first_name`, `last_name` |

</details>

<details>
<summary><strong>商业智能（2 个数据集）</strong></summary>

| 类型 | 说明 | 必填输入 |
|------|-------------|-----------------|
| `crunchbase_company` | 公司融资、投资者和指标 | `url` |
| `zoominfo_company_profile` | B2B 公司情报 | `url` |

</details>

<details>
<summary><strong>Instagram（4 个数据集）</strong></summary>

| 类型 | 说明 | 必填输入 |
|------|-------------|-----------------|
| `instagram_profiles` | 个人资料数据和统计信息 | `url` |
| `instagram_posts` | 帖子内容和互动数据 | `url` |
| `instagram_reels` | Reels 内容和指标 | `url` |
| `instagram_comments` | 帖子评论 | `url` |

</details>

<details>
<summary><strong>Facebook（4 个数据集）</strong></summary>

| 类型 | 说明 | 必填输入 |
|------|-------------|-----------------|
| `facebook_posts` | 帖子内容和互动数据 | `url` |
| `facebook_marketplace_listings` | Marketplace 商品信息数据 | `url` |
| `facebook_company_reviews` | 公司评价 | `url`, `num_of_reviews` |
| `facebook_events` | 活动详情 | `url` |

</details>

<details>
<summary><strong>TikTok（4 个数据集）</strong></summary>

| 类型 | 说明 | 必填输入 |
|------|-------------|-----------------|
| `tiktok_profiles` | 个人资料数据和统计信息 | `url` |
| `tiktok_posts` | 视频内容和指标 | `url` |
| `tiktok_shop` | 商店商品数据 | `url` |
| `tiktok_comments` | 视频评论 | `url` |

</details>

<details>
<summary><strong>YouTube（3 个数据集）</strong></summary>

| 类型 | 说明 | 必填输入 |
|------|-------------|-----------------|
| `youtube_profiles` | 频道资料数据 | `url` |
| `youtube_videos` | 视频内容和指标 | `url` |
| `youtube_comments` | 视频评论 | `url`、`num_of_comments`（默认值：10） |

</details>

<details>
<summary><strong>Google（3 个数据集）</strong></summary>

| 类型 | 说明 | 必填输入 |
|------|-------------|-----------------|
| `google_maps_reviews` | 地图中的商家评价 | `url`、`days_limit`（默认值：3） |
| `google_shopping` | 购物商品数据 | `url` |
| `google_play_store` | 应用商店数据 | `url` |

</details>

<details>
<summary><strong>其他平台（9 个数据集）</strong></summary>

| 类型 | 说明 | 必填输入 |
|------|-------------|-----------------|
| `apple_app_store` | iOS 应用数据 | `url` |
| `x_posts` | X（Twitter）帖子数据 | `url` |
| `reddit_posts` | Reddit 帖子数据 | `url` |
| `github_repository_file` | GitHub 文件内容 | `url` |
| `yahoo_finance_business` | 金融企业数据 | `url` |
| `reuter_news` | 新闻文章数据 | `url` |
| `zillow_properties_listing` | 房地产房源数据 | `url` |
| `booking_hotel_listings` | 酒店房源数据 | `url` |

</details>

---

## 配置

### 区域配置

Bright Data 使用“区域”管理 API 配置。只有 `BrightDataSERP` 需要区域。它使用名为 `serp` 的区域，你无需创建它：如果账户尚无该区域，首次搜索会创建它。这需要具有 Admin 或 Ops 角色的 API 密钥，并且在新区域启动期间，首次搜索可能需要几分钟。

要使用其他区域，请在创建工具时设置：

```python
from langchain_brightdata import BrightDataSERP

serp = BrightDataSERP(
    bright_data_api_key="your-api-key",
    zone="my_serp_zone"
)
```

无法在搜索调用中设置区域，因此 AI 模型绝不可能选择区域。设置了 `zone` 的调用不会被发送：它会返回错误，提示应在工具上设置区域。

你可以在 [Bright Data 控制面板](https://www.bright.cn/cp/zones)中查看自己的区域。

---

## 资源

- [Bright Data 文档](https://docs.brightdata.com/integrations/langchain)
- [LangChain 工具指南](https://docs.langchain.com/oss/python/integrations/providers/brightdata)
- [API 参考](https://docs.brightdata.com/api-reference)

---

## 许可证

MIT 许可证 - 详情请参阅 [LICENSE](LICENSE)。
