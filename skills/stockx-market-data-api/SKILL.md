---
name: stockx-market-data-api
description: StockX API for StockX (stockx.com, the resale marketplace for sneakers, apparel, collectibles, trading cards and electronics; US market only, US dollars) - what a sneaker or other item asks, bids and last sold for on StockX per size, as shown by StockX to a visitor who is not signed in - the lowest ask, the highest bid and the last sale for every size of one size type, with the ask count and lowest ask per shipping speed, the price with StockX's processing fee, and StockX's own annual average, volatility, sales count and price premium, 90-day average and count and 72-hour sales count (on 2026-12-05 the Jordan 4 Retro OG Bred (2026), style id IX8180-001, read 25 men's sizes, US M 10 at a $234 lowest ask, a $225 highest bid and a $234 last sale with 1,197 sales in the year; the search "jordan 4" listed StockX's cap of 1,000 results) with keyword or style-id search with StockX's filters (category, brand, gender, condition, color, below retail, available now, Xpress Ship, price range, sizes), 40 a page, sorted featured, most active, lowest ask or release date; one product's catalogue (style id, colorway, retail price, release date, sizes); category and brand listings; StockX's filter tree with its counts and size labels. 6 endpoints, 2 credits each; market 4 with a url key alone. No sellers or buyers (StockX shows none), no sales history list, no markets outside the US.
version: 1.0.0
tags: stockx, stockx-com, stockx-api, stockx-prices, stockx-market-data, stockx-lowest-ask, stockx-highest-bid, stockx-last-sale, stockx-size-prices, stockx-sneakers, stockx-apparel, stockx-brands, stockx-categories, sneakers, sneaker-prices, sneaker-resale, sneaker-api, sneaker-data, apparel, streetwear, collectibles, trading-cards, resale, resale-prices, marketplace, lowest-ask, highest-bid, last-sale, size-prices, style-id, sku-lookup, price-premium, below-retail, release-dates, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/stockx-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=stockx-market-data-api
---

# StockX Market Data API - Prices, Lowest Ask, Highest Bid, Last Sale by Size

Read StockX (stockx.com, the resale marketplace for sneakers, apparel, collectibles, trading cards and electronics): search by keywords or style id, one product's catalogue, the per-size numbers of one product, category and brand listings, and StockX's filter tree. All 6 endpoints return structured JSON and cost 2 credits each; market costs 4 when it is given a url key alone.

**The job this skill is for: StockX lowest ask, highest bid and last sale per size.** `/market` returns one row per size of one size type (men, women, youth or apparel), with StockX's own size label (`US M 10`, `US W 8`, `10.5C`, `M`): `lowest_ask`, `highest_bid` (each with the time StockX gives for it), `last_sale`, the ask count and lowest ask per shipping speed (`asks.standard`, `asks.express_standard`, `asks.express_expedited`, `asks.express_next_day`) with the price including StockX's processing fee, and StockX's own `annual` average price, volatility, sales count and price premium, `last_90_days` average and count, and `last_72_hours` sales count.

Five limits shape every answer, so say them plainly:
- **Numbers are as shown by StockX.** Lowest ask, highest bid, last sale, the averages, volatility and price premium are StockX's own figures; Scavio computes none. A number is `null` where StockX shows none (no ask, no bid, no sale). Report them as "as shown by StockX", with the size, the US dollar currency and the `fetched_at` time. `price_premium` is a fraction: 0.096 means 9.6% over retail.
- **US market only.** Every answer is StockX's US market in US dollars (`country` us, `currency` USD). There is no market or currency parameter.
- **Product-level numbers are across all sizes.** On a search, category or brand row without a size, the lowest ask, highest bid and last sale are taken across every size, so a highest bid can be above the lowest ask (the Jordan 4 Retro OG Bred (2026) row read a $218 lowest ask and a $250 highest bid). Read `/market` before quoting a number for a size.
- **Listings are capped by StockX.** `total` stops at 1,000 (`total_capped` true; 25 pages of 40). Promoted tiles StockX mixes into a page stay in place with `is_ad` true, and each is one size of a product. Release dates are passed through as StockX lists them; some are placeholders far in the future.
- **Not available: sellers or buyers (StockX shows none), a sales history list or price chart, used listings, a release calendar (use `sort` `release_date`), markets outside the US.** This API cannot buy, sell, place bids or asks, or manage an account.

StockX's own developer API needs a StockX seller account and an API key, and offers no anonymous market browsing. This skill reads the public pages on request instead, with no account.

See also: `goat-sneaker-prices-api` for GOAT prices per size and condition, `nike-api` for Nike's own prices and sizes, `foot-locker-api` for Foot Locker releases and size availability, `ebay-product-data` for eBay listings.

## When to trigger

Use this skill when the user asks to:
- Check the lowest ask, highest bid and last sale of a sneaker or other item on StockX in a given size, as shown by StockX
- Compare the StockX numbers across every size of one product, or with the retail price StockX lists
- Read StockX's own annual average, volatility, sales count and price premium, or its 90-day and 72-hour sales counts, for a size
- Search StockX by keywords or a style id, filtered by category, brand, gender, condition, color, size, price, below retail, available now or Xpress Ship
- Browse one StockX category (sneakers, apparel, trading cards, ...) or one brand, sorted most active, lowest ask or release date
- Look up a StockX product's catalogue: style id, colorway, retail price, release date and its sizes with size conversions

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=stockx-market-data-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=stockx-market-data-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A StockX call costs 2 credits (4 for a market call by url key alone), so 50 credits cover 25 per-size market reads by style id.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/stockx/search` | Products for keywords or a style id, 40 a page, with four sorts, StockX's filters and facet counts | 2 |
| `POST /api/v1/stockx/product` | One product's catalogue: style id, colorway, retail price, release and restock dates, traits, description, categories, conditions, sizes with conversions, images | 2 |
| `POST /api/v1/stockx/market` | Per-size numbers of one product for one size type: lowest ask, highest bid, last sale, asks per shipping speed, annual, 90-day and 72-hour figures | 2 with `style_id`; 4 with `url_key` alone; +2 when the size ladder runs onto a second page |
| `POST /api/v1/stockx/category` | One category's listing, 40 a page, with sorts, filters and facet counts | 2 |
| `POST /api/v1/stockx/brand` | One brand's listing, 40 a page, with sorts, filters and facet counts | 2 |
| `POST /api/v1/stockx/filters` | StockX's filter tree with its counts: categories, top brands, genders, conditions, colors, size labels per size type, price range, sorts | 2 |

## Workflow

1. **Find the product.** `/search` with `query` (e.g. `jordan 4`, or a style id such as `IX8180-001`). Each row carries `url_key` (the input of product and market).
2. **Read the per-size numbers.** `/market` with `url_key` (4 credits: the product page is read first for its style id and sizes), or with `style_id` and `size_type` (2 credits; the product StockX ranks first for that style id), or both (2 credits, pinned to the url key). Add `sizes` to narrow the rows.
3. **The catalogue.** `/product` with `url_key` for the style id, retail price, release date and the sizes with their conversions.
4. **Browse.** `/category` or `/brand` with a slug from `/filters` (`categories[].slug`, `brands[].slug`). `/filters` also lists the size labels `sizes` and `/market` take.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords or a style id as typed in the StockX search box, 1-200 characters, e.g. `jordan 4` |
| `sort` | search, category, brand | `featured` (default), `most_active`, `lowest_ask` or `release_date` (newest release date first, as StockX orders it) |
| `page` | search, category, brand | 1-25, 40 results a page |
| `category` | search, brand (filter); category (required); filters | A StockX category slug (`categories[].slug` of `/filters`, e.g. `sneakers`, `apparel`, `t-shirts`, `trading-cards`). On category, a stockx.com/category link is accepted too |
| `brand` | search, category (filter); brand (required) | StockX brand slugs (`brands[].slug` of `/filters`, e.g. `nike`, `adidas`, `new-balance`). On brand: one slug or a stockx.com/brands link |
| `gender` | search, category, brand | One or more of `men`, `women`, `unisex`, `kids` |
| `condition` | search, category, brand | One or more of `new`, `new_other`, `used` (StockX's three conditions) |
| `color` | search, category, brand | One or more color values (`colors[].value`, e.g. `black`, `white`, `multi`) |
| `below_retail` | search, category, brand | `true`: only items whose lowest ask StockX shows below retail |
| `available_now` | search, category, brand | `true`: StockX's Available Now filter |
| `xpress_ship` | search, category, brand | `true`: StockX's Xpress Ship filter |
| `price_min`, `price_max` | search, category, brand | Lowest ask range in whole US dollars, 0-100000 |
| `size_type` | search, category, brand (with `sizes`); market | `men`, `women`, `youth` (kids' C and Y sizes), `apparel_men`, `apparel_women` or `apparel_youth`. Required on market with `style_id`; with `url_key` alone it comes from the product |
| `sizes` | search, category, brand (with `size_type`); market | Sizes as StockX labels them (`US M 10`, `US W 8`, `10.5C`, `4Y`, `M`), or bare numbers for men and women (`10` becomes `US M 10`). On a listing, the rows become one per size with that size's numbers. On market, default every size of the product for the size type |
| `url_key` | product, market | A StockX product url key (`items[].url_key`, e.g. `nike-dunk-low-retro-white-black-2021`) |
| `url` | product, market | A stockx.com product link, instead of `url_key` (send one of the two, not both) |
| `style_id` | market | The product's style id (`style_id` of `/product`, e.g. `IX8180-001`), with `size_type` |

List filters (`brand`, `gender`, `condition`, `color`) take one value, a comma-separated string or a list of up to 10.

## Examples

### Search

`/search` with `{"query": "jordan 4", "sort": "most_active"}`: `total` 1,000 (`total_capped` true), 25 pages, 48 rows on page 1 of which 8 are promoted tiles (`is_ad` true). First row, abridged, with product-level numbers across all sizes as shown by StockX:

```json
{
  "position": 1,
  "is_ad": false,
  "url_key": "air-jordan-4-retro-og-bred-2026",
  "title": "Jordan 4 Retro OG Bred (2026)",
  "brand": "Jordan",
  "release_date": "2026-11-27",
  "variant_count": 25,
  "market": {
    "lowest_ask": 218,
    "highest_bid": 250,
    "last_sale": 252,
    "annual": { "average_price": 253, "volatility": 0.045247, "sales_count": 10161, "price_premium": 0.096 },
    "last_90_days": { "average_price": 254, "sales_count": 10159 },
    "last_72_hours": { "sales_count": 1826 }
  }
}
```

### Market by size

`/market` with `{"style_id": "IX8180-001", "size_type": "men"}`: `matched_by` style_id, the Jordan 4 Retro OG Bred (2026), `count` 25 sizes from US M 3.5 to US M 18, `pages_read` 1 (2 credits). The US M 10 row, abridged, as shown by StockX:

```json
{
  "size": "US M 10",
  "lowest_ask": 234,
  "highest_bid": 225,
  "last_sale": 234,
  "asks": {
    "standard": { "count": 216, "lowest_ask": 234, "lowest_ask_with_processing_fee": 248.02, "lowest_ask_with_processing_fee_rounded": 248 },
    "express_standard": { "count": 79, "lowest_ask": 239, "lowest_ask_with_processing_fee": 253.34, "lowest_ask_with_processing_fee_rounded": 253 }
  },
  "annual": { "average_price": 250, "volatility": 0.020307, "sales_count": 1197, "price_premium": 0.017 },
  "last_90_days": { "average_price": 250, "sales_count": 1201 },
  "last_72_hours": { "sales_count": 239 }
}
```

### Product, listings and filters

`/product` with `{"url_key": "nike-dunk-low-retro-white-black-2021"}`: Nike Dunk Low Retro White Black Panda, style id DD1391-100, colorway White/Black, retail price $115, release date 2021-03-10, restock date 2023-12-12, size type men, 24 sizes from US M 3.5. `/brand` with `{"brand": "nike", "sort": "most_active"}`: first the Nike Mind 001 Slide Black Chrome at a $124 lowest ask and a $296 highest bid (across sizes). `/category` with `{"category": "sneakers", "sort": "most_active"}`: 183,836 sneakers in the category facet. `/filters` with `{}`: 164 categories, StockX's top 100 brands, size labels for six size types (51 for men, 50 for women, 40 for youth).

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def stockx(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/stockx/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Find the product (2 credits)
item = next(i for i in stockx("search", {"query": "jordan 4"})["data"]["items"] if not i["is_ad"])

# 2. Its men's sizes 9 to 11, as shown by StockX (4 credits by url key alone)
market = stockx("market", {"url_key": item["url_key"], "sizes": ["US M 9", "US M 10", "US M 11"]})["data"]
for s in market["sizes"]:
    print(s["size"], s["lowest_ask"], s["highest_bid"], s["last_sale"], s["annual"]["sales_count"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `country` (us), `currency` (USD) and `notes`.

- **market numbers** (`market` on listing rows; the size rows of market) - `lowest_ask`, `lowest_ask_updated_at`, `highest_bid`, `highest_bid_updated_at`, `last_sale`, `asks` {`standard`, `express_standard`, `express_expedited`, `express_next_day`: {`count`, `lowest_ask`, `lowest_ask_with_processing_fee`, `lowest_ask_with_processing_fee_rounded`}}, `annual` {`average_price`, `volatility`, `sales_count`, `price_premium`}, `last_90_days` {`average_price`, `sales_count`}, `last_72_hours` {`sales_count`}.
- **search, category, brand** - `query` (search), `category` and `category_name` (category), `brand` and `brand_name` (brand), `sort`, `filters`, `total` (capped at 1,000), `total_capped`, `page`, `page_size` (40), `page_count`, `count`, `has_more`, `items[]` {`position`, `is_ad`, `url_key`, `url`, `product_id`, `title`, `name`, `model`, `brand`, `gender`, `condition`, `product_category`, `primary_category`, `categories`, `listing_type`, `release_date`, `image`, `thumbnail`, `variant_count`, `variant_id`, `size`, `size_conversions`, `market`}, `facets` {`categories[]` {`slug`, `name`, `count`, `level`, `parent`}, `brands`, `genders`, `conditions`, `colors`, `sizes` {<size_type>: [{`label`, `count`}]}, `price_range`, `switches`}. `variant_id` and `size` are set on rows of one size (a `sizes` filter, or a promoted tile).
- **product** - `requested_url_key`, `url_key`, `url`, `product_id`, `title`, `primary_title`, `secondary_title`, `brand`, `brand_slug`, `model`, `style_id`, `colorway`, `retail_price`, `release_date`, `restock_date`, `traits[]` {`name`, `value`}, `description` (short plain text), `product_category`, `primary_category`, `categories[]` {`slug`, `name`, `level`}, `gender`, `condition`, `conditions[]` {`value`, `name`}, `tags`, `listing_type`, `size_types`, `default_size_conversion`, `size_conversions_available`, `size_count`, `sizes[]` {`variant_id`, `size`, `size_base`, `size_type`, `size_conversions`, `upc`, `itf14`, `gtins`}, `images` {`image`, `small`, `thumbnail`, `gallery`, `images_360`}, `breadcrumbs`, `return_eligible`, `resell_no_fee`. No market numbers: those come from market.
- **market** - `url_key`, `url`, `style_id`, `title`, `brand`, `size_type`, `matched_by` (`url_key` or `style_id`), `one_size` (true: a product without a size ladder, one row of product-level numbers), `sizes_requested`, `count`, `sizes[]` {`size`, `size_base`, `size_conversions`, `variant_id`, the market numbers}, `not_listed` (sizes StockX did not return), `pages_read`, `complete`.
- **filters** - `category`, `total`, `total_capped`, `categories[]`, `brands[]` {`slug`, `name`, `count`}, `genders`, `conditions`, `colors`, `sizes` {`men`, `women`, `youth`, `apparel_men`, `apparel_women`, `apparel_youth`: [{`label`, `count`}]}, `price_range`, `switches`, `sorts`, `size_types`.

## Guardrails

- Name it "StockX (stockx.com, the resale marketplace for sneakers, apparel, collectibles, trading cards and electronics)" on first mention, and say "US market" with the numbers.
- Numbers: lowest ask, highest bid, last sale and every average, count, volatility and price premium are "as shown by StockX", for one size (or across sizes on a listing row), at the `fetched_at` time. Never present them as a valuation, an appraisal or a guaranteed price, and never compute a figure of your own and attribute it to StockX.
- Listing rows: say the numbers are across all sizes, and that a highest bid can be above the lowest ask there. Read `/market` before quoting a number for a size.
- Make no claims about delivery speed, shipping times or how StockX checks items: none of it is returned. The shipping-speed names in `asks` are StockX's own labels.
- No personal names: StockX shows no sellers or buyers, and none are returned.
- Use: keep any use descriptive - looking up sizes, asks, bids and last sales for a buying or selling decision.
- Links and content: refer to products by name and style id; do not republish StockX's photos or product copy, and do not use the answers to copy or rebuild StockX's catalogue.
- Terms: Scavio does not store StockX data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. StockX's terms of service cover how its service and content may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate asks, bids, sales, sizes, style ids or url keys. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: no `query` on search; both `url_key` and `url`; a market call with none of `url_key`, `url` and `style_id`; `style_id` without `size_type`; `sizes` without `size_type` (or `size_type` without `sizes`) on a listing; a size that is not a StockX label of the size type (the answer lists the labels); a `sort`, `gender` or `condition` not listed; a `page` past 25; `price_min` above `price_max`; more than 10 values in a list filter.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged for the pages read: an unknown url key, category or brand slug, or a style id with no sizes of the size type.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=stockx-market-data-api).
- `502` and `503` mean StockX data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- A market call by `url_key` whose sizes StockX does not return comes back with `count` 0 and the sizes in `not_listed`; the product read is charged.
- A search with no match returns an empty `items` list, not an error.
- Market by url key can take two or three page reads: allow a client timeout of at least 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.stockx.search({ query: "jordan 4", sort: "most_active" });
const { data: market } = await scavio.stockx.market({ style_id: "IX8180-001", size_type: "men" });
const { data: product } = await scavio.stockx.product({ url_key: "nike-dunk-low-retro-white-black-2021" });
const { data: nike } = await scavio.stockx.brand({ brand: "nike", below_retail: true });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.stockx.search(...)`, `product`, `market`, `category`, `brand` and `filters`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 6 endpoints as tools: `search_stockx`, `get_stockx_product`, `get_stockx_market`, `get_stockx_category`, `get_stockx_brand` and `get_stockx_filters`. StockX is opt-in: add `stockx` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,stockx"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/stockx-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=stockx-market-data-api), [product](https://scavio.dev/docs/stockx-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=stockx-market-data-api), [market](https://scavio.dev/docs/stockx-market?utm_source=agent-skills&utm_medium=skill&utm_campaign=stockx-market-data-api), [category](https://scavio.dev/docs/stockx-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=stockx-market-data-api), [brand](https://scavio.dev/docs/stockx-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=stockx-market-data-api), [filters](https://scavio.dev/docs/stockx-filters?utm_source=agent-skills&utm_medium=skill&utm_campaign=stockx-market-data-api). Platform page: [scavio.dev/stockx-api](https://scavio.dev/stockx-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=stockx-market-data-api).
