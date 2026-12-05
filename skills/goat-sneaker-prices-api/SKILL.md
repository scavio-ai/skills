---
name: goat-sneaker-prices-api
description: GOAT API for GOAT (goat.com, the sneaker and apparel marketplace; one global catalogue with product text in English, prices in 14 currencies) - what a sneaker or apparel item costs on GOAT per size and condition, as shown by GOAT to a visitor who is not signed in - the lowest ask, the instant-ship lowest price and the last sale for every size x shoe condition x box condition, with GOAT's stock status - next to GOAT's recent sales, which GOAT shows in US dollars in every market (on 2026-12-05 the Air Jordan 4 Retro OG 'Bred' 2026, retail $230, read 36 size and condition rows with 29 in stock, size 10 new with a box in good condition at a $241 lowest ask, $269 instant-ship and a $241 last sale; in Japan a New Balance 990v6 size 10 read JPY 39,930; the search "jordan 4" matched 1,040 products) with keyword or style-code search with GOAT's filters (condition, brand, category, product type, gender, color, release year, size, price, instant ship, under retail, collection), 12 a page, sorted popular, newest release or price; one product in full; size prices alone; recent sales, 20 a page; brands and the category tree with GOAT's counts; the products GOAT recommends; GOAT's country and currency list. 8 endpoints, 1 credit each; product 2, countries 0. No sellers (GOAT shows none), no buyer data, no price history.
version: 1.0.0
tags: goat, goat-com, goat-api, goat-sneakers, goat-prices, goat-sneaker-prices, goat-lowest-ask, goat-last-sale, goat-recent-sales, goat-size-prices, goat-instant-ship, goat-apparel, goat-brands, sneakers, sneaker-prices, sneaker-resale, sneaker-api, sneaker-data, apparel, streetwear, resale, resale-prices, marketplace, lowest-ask, last-sale, recent-sales, size-prices, shoe-condition, style-code, sku-lookup, release-dates, upcoming-releases, under-retail, multi-currency, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/goat-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=goat-sneaker-prices-api
---

# GOAT Sneaker Prices API - Lowest Ask by Size, Last Sale, Recent Sales

Read GOAT (goat.com, the sneaker and apparel marketplace): search by keywords or style code, one product in full, the size prices alone, recent sales, brands, the category tree, the products GOAT recommends and GOAT's country and currency list. All 8 endpoints return structured JSON and cost 1 credit each; product costs 2 and countries 0.

**The job this skill is for: GOAT prices per size and condition.** `/prices` (and `/product`) returns one row per size x shoe condition x box condition, as GOAT's product page shows it in its size and condition picker: `lowest_price` (the lowest ask), `instant_ship_lowest_price`, `last_sold_price` and `stock_status`, each price also as GOAT's own US dollar figure (`*_usd`). `/sales` lists the product's recent purchases, newest first, with price, subtotal, size and time.

Five limits shape every answer, so say them plainly:
- **Prices are as shown by GOAT.** Lowest ask, instant-ship lowest and last sale are GOAT's own figures; Scavio computes none. A price is `null` where GOAT shows none. Report them as "as shown by GOAT", with the size, both conditions, the currency and the `fetched_at` time.
- **Market and currency.** `country` (a 2-letter code as GOAT lists it; Britain is `UK`, `GB` is accepted; default `US`) and `currency` (USD, EUR, GBP, CAD, AUD, JPY, KRW, CNY, HKD, TWD, SGD, MYR, PHP, MXN; default: the country's currency in GOAT's list) set the currency of the prices. Product text is English in every market.
- **Recent sales are always US dollars.** GOAT shows recent sales in USD whatever the market, so `/sales` takes no `country` or `currency`. Convert explicitly, with the rate and its date, before comparing them with asks in another currency.
- **Conditions are GOAT's own codes.** `shoe_condition` (`new_no_defects`, `new_with_defects`, `used`) and `box_condition` (`good_condition`, `badly_damaged`, `missing_lid`, `no_original_box`) and `stock_status` (`single_in_stock`, `not_in_stock`, ...) come back verbatim. Keep them apart: a used pair or a damaged box is a different row with a different price.
- **Not available: sellers (GOAT shows no seller names, ratings or listings), buyer names or locations, price history, search suggestions.** This API cannot buy, sell, make offers or manage an account.

GOAT publishes no public API. This skill reads the public pages on request instead, with no account.

See also: `nike-api` for Nike's own prices and sizes, `foot-locker-api` for Foot Locker releases and size availability, `ebay-product-data` for eBay sold listings, `poshmark-api` and `depop-api` for second-hand fashion.

## When to trigger

Use this skill when the user asks to:
- Check what a sneaker or apparel item asks on GOAT in a given size and condition, with the instant-ship price and the last sale, as shown by GOAT
- Compare GOAT's lowest ask with the retail price GOAT shows for a release
- Read a GOAT product's recent sales: price, subtotal, size and time
- Search GOAT by keywords or a style code (SKU), filtered by condition, brand, category, size, color, release year, price, instant ship or under retail
- List upcoming or recent releases on GOAT (sort `newest_release` with a `year`)
- See GOAT prices in another market's currency (Japan, the UK, the EU, Canada, Australia and more)
- Browse GOAT's brands and category tree with product counts

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=goat-sneaker-prices-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=goat-sneaker-prices-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A GOAT call costs 1 credit (2 for a product), so 50 credits cover 50 size-price checks.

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
| `POST /api/v1/goat/search` | Products for keywords or a style code, 12 a page, with four sorts, GOAT's filters and facet counts | 1 |
| `POST /api/v1/goat/product` | One product in full: details, retail price, size options, description, images and every size x condition price row | 2 |
| `POST /api/v1/goat/prices` | The size x condition price rows of one product: lowest ask, instant-ship lowest, last sale, stock status | 1 |
| `POST /api/v1/goat/sales` | Recent purchases of one product, newest first, 20 a page, in USD | 1 |
| `POST /api/v1/goat/brands` | The brands GOAT lists with GOAT's product count, optionally for a query or category | 1 |
| `POST /api/v1/goat/categories` | The category tree (category > product type > activity) with counts, plus sizes, genders, conditions, colors and years | 1 |
| `POST /api/v1/goat/related` | The products GOAT recommends on one product's page (up to 8) | 1 |
| `POST /api/v1/goat/countries` | GOAT's countries and currencies (the values of `country` and `currency`) | 0 |

## Workflow

1. **Find the product.** `/search` with `query` (e.g. `jordan 4`) or `sku` (e.g. `IX8180 001`). Each item carries `id` (the input of product, prices and related) and `slug` (the input of sales).
2. **Read the size prices.** `/prices` with `product_id` (1 credit), or `/product` for the details and the prices together (2 credits).
3. **Read recent sales.** `/sales` with the `slug`; pass `next_cursor` back as `cursor` for older pages.
4. **Another market.** Add `country` (and optionally `currency`) to search, product, prices, related, brands or categories. `/countries` lists the codes (0 credits).

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search, brands, categories | Keywords as typed in the GOAT search box, 1-200 characters, e.g. `jordan 4`. Optional on search: without `query` or `sku` the filters browse the whole catalogue |
| `sku` | search | A style code instead of `query`, e.g. `IX8180 001`. Send one of the two, not both |
| `sort` | search | `popular` (default), `newest_release` (release date, newest first; with a coming `year`, upcoming releases), `price_asc` or `price_desc` |
| `page` | search | 1-100, 12 products a page |
| `condition` | search | One or more of `new_no_defects`, `new_with_defects`, `used`, `goat_clean` |
| `brand` | search, categories | One or more brand slugs from `/brands` (`brands[].slug`, e.g. `air-jordan`, `nike`, `new-balance`) |
| `category` | search, brands | One or more category slugs from `/categories` (`footwear`, `apparel`, `accessories`, `bags`, ...) |
| `product_type` | search | One or more product type slugs (`categories[].product_types[].slug`: `sneakers`, `boots`, `tops`, ...) |
| `gender` | search | One or more of `men`, `women`, `youth`, `infant` |
| `color` | search | One or more color slugs (`black`, `white`, `grey`, ...; `/categories` `colors[].value`) |
| `year` | search | One or more release years, e.g. `2025` |
| `size` | search | A US shoe size (`10`, `10.5`; the men's run unless one gender is filtered) or a size key from `/categories` (e.g. `universal_tops_men_m`). With a size, `lowest_price` is for that size |
| `price_min`, `price_max` | search | A price range in US dollars (GOAT filters in USD whatever the display currency) |
| `instant_ship` | search | `true`: products GOAT shows with an instant-ship price |
| `under_retail` | search | `true`: products GOAT flags as under retail |
| `collection` | search | One GOAT collection slug, e.g. `just-dropped`, `most-wanted-new`, `new-arrivals-apparel` |
| `product_id` | product, prices (required), related (required) | A GOAT product id (`items[].id`, e.g. `1730008`) |
| `slug` | product, sales (required) | A GOAT product slug (`items[].slug`, e.g. `air-jordan-4-retro-og-bred-2026-ix8180-001`); sales also takes a goat.com product link |
| `url` | product | A goat.com product link, instead of `product_id` or `slug` (send exactly one of the three) |
| `cursor` | sales | `next_cursor` of the previous page, for older sales |
| `country` | search, product, prices, brands, categories, related | 2-letter code as GOAT lists it (`US` default, `UK` for Britain, `JP`, `DE`, ...) |
| `currency` | search, product, prices, brands, categories, related | One of the 14 currencies; default the country's currency |
| `ships_to` | countries | `true`: only the countries GOAT lists as shipped to |

List filters take one value or a list of up to 10.

## Examples

### Search

`/search` with `{"query": "jordan 4"}`: `total` 1,040, 12 a page, sorted popular; facets count 441 products with an instant-ship price and 188 under retail. First row, abridged:

```json
{
  "position": 1,
  "id": "1581606",
  "slug": "undefeated-x-air-jordan-4-retro-ib1519-200",
  "name": "Undefeated x Air Jordan 4 Retro 2025",
  "brand": "Air Jordan",
  "release_date": "2025-08-02",
  "in_stock": true,
  "under_retail": false,
  "retail_price": 225,
  "lowest_price": 187,
  "instant_ship_lowest_price": 236,
  "lowest_price_size": null,
  "currency": "USD"
}
```

### Product and size prices

`/product` with `{"product_id": "1730008"}`: Air Jordan 4 Retro OG 'Bred' 2026, style code IX8180 001, released 2026-11-27, retail $230; `count` 36 price rows, `in_stock_count` 29. Two rows for size 10, as shown by GOAT:

```json
[
  {
    "size": "10",
    "shoe_condition": "new_no_defects",
    "box_condition": "good_condition",
    "lowest_price": 241,
    "instant_ship_lowest_price": 269,
    "last_sold_price": 241,
    "stock_status": "single_in_stock",
    "currency": "USD"
  },
  {
    "size": "10",
    "shoe_condition": "new_no_defects",
    "box_condition": "badly_damaged",
    "lowest_price": null,
    "instant_ship_lowest_price": null,
    "last_sold_price": 236,
    "stock_status": "not_in_stock",
    "currency": "USD"
  }
]
```

`/prices` with `{"product_id": "1068308", "country": "JP"}` (a New Balance 990v6 in Japan): 72 rows, 33 in stock, in JPY. Size 10 new with a box in good condition: lowest ask JPY 39,930 (`lowest_price_usd` 245.73), last sale JPY 34,124; size 10 used without its original box: lowest ask JPY 15,641 (`lowest_price_usd` 96.25).

### Recent sales, brands and more

`/sales` with `{"slug": "990v6-made-in-usa-castlerock-m990gl6"}`: 20 sales from 2026-11-10 to 2026-12-01, newest a size 10 at $179 (subtotal $210), `has_more` true with a `next_cursor`. `/brands` with `{"category": "apparel"}`: 427 brands, Supreme first with 15,646 products. `/categories` with `{"query": "dunk low"}`: 3,417 products, 3,402 of them sneakers. `/related` with `{"product_id": "1068308"}`: 8 products, first the New Balance 990v7 MiUSA 'Kool Grey' (retail $200). `/countries` with `{"ships_to": true}`: 170 countries, 14 currencies.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def goat(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/goat/{endpoint}", headers=HEADERS, json=body, timeout=120)
    r.raise_for_status()
    return r.json()

# 1. Find the product by style code (1 credit)
item = goat("search", {"sku": "IX8180 001"})["data"]["items"][0]

# 2. Its size 10 rows, as shown by GOAT (1 credit)
prices = goat("prices", {"product_id": item["id"]})["data"]
for p in prices["prices"]:
    if p["size"] == "10":
        print(p["shoe_condition"], p["box_condition"], p["lowest_price"], p["last_sold_price"], p["stock_status"])

# 3. Its latest recent sales, in USD (1 credit)
sales = goat("sales", {"slug": item["slug"]})["data"]
print([(s["size"], s["price"], s["purchased_at"]) for s in sales["sales"][:5]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Price answers carry `country` and `currency`; every answer carries `notes`.

- **search** - `query`, `sku`, `sort`, `filters`, `total` (GOAT's count, capped at 10000), `page`, `page_size` (12), `count`, `has_more`, `items[]` {`position`, `id`, `slug`, `name`, `brand`, `silhouette`, `category`, `product_type`, `gender`, `release_date`, `status`, `in_stock`, `under_retail`, `activities`, `tags`, `image`, `retail_price`, `lowest_price`, `instant_ship_lowest_price`, `lowest_price_size`, `currency`}, `facets` {`brands`, `categories`, `genders`, `conditions`, `colors`, `years`, `price_min`, `price_max`, `instant_ship_count`, `under_retail_count`}.
- **product** - `requested`, `id`, `slug`, `name`, `nickname`, `sku`, `brand`, `silhouette`, `designer`, `colorway`, `color`, `gender`, `release_date`, `season`, `midsole`, `upper_material`, `category`, `product_type`, `taxonomy`, `status`, `availability_restricted`, `size_unit`, `size_options[]` {`size`, `value`}, `retail_price`, `retail_price_currency`, `description` (plain text, up to 1,000 characters), `images`, `prices_read`, `count`, `in_stock_count`, `prices[]`.
- **price row** (product, prices) - `size`, `size_value`, `shoe_condition`, `box_condition`, `lowest_price`, `lowest_price_usd`, `instant_ship_lowest_price`, `instant_ship_lowest_price_usd`, `last_sold_price`, `last_sold_price_usd`, `stock_status`, `currency`.
- **prices** - `product_id`, `count`, `in_stock_count`, `prices[]`.
- **sales** - `slug`, `cursor`, `currency` (USD), `count`, `has_more`, `next_cursor`, `sales[]` {`position`, `price`, `subtotal`, `currency`, `size`, `size_value`, `purchased_at`}.
- **brands** - `query`, `category`, `count`, `brands[]` {`slug`, `name`, `count`}.
- **categories** - `query`, `brand`, `total`, `count`, `categories[]` {`slug`, `name`, `count`, `product_types[]` {`slug`, `name`, `count`, `activities[]`}}, `sizes[]` {`group`, `genders[]` {`gender`, `sizes[]` {`size`, `key`, `count`}}}, `genders`, `conditions`, `colors`, `years[]` {`value`, `label`, `count`}.
- **related** - `product_id`, `count`, `items[]` {`position`, `id`, `slug`, `name`, `sku`, `brand`, `colorway`, `color`, `release_date`, `category`, `product_type`, `retail_price`, `currency`, `image`}.
- **countries** - `count`, `currencies`, `countries[]` {`code`, `name`, `currency`, `ships_to`, `tax_included`}.

## Guardrails

- Name it "GOAT (goat.com, the sneaker and apparel marketplace)" on first mention.
- Prices: lowest ask, instant-ship lowest and last sale are "as shown by GOAT", for one size and one shoe and box condition, at the `fetched_at` time. Never call them a market value, a resale value or a real price, and never merge conditions into one number.
- Search prices: `lowest_price` on a search item is across sizes and conditions unless `size` or `condition` is filtered (`lowest_price_size` names the size). Read `/prices` before quoting a price for a specific size.
- Recent sales are in US dollars in every market; say so whenever you set them next to asks in another currency.
- Make no claims about delivery speed, shipping times or how GOAT checks items: none of it is returned.
- No personal names: GOAT shows no sellers, and buyer names and locations are never returned.
- Use: keep any use descriptive - looking up sizes, prices and recent sales for a buying or selling decision.
- Links and content: refer to products by name and style code; do not republish GOAT's photos or product copy, and do not use the answers to copy or rebuild GOAT's catalogue.
- Terms: Scavio does not store GOAT data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. GOAT's terms of service cover how its service and content may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, sizes, conditions, sales or product ids. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: both `query` and `sku`; none or more than one of `product_id`, `slug` and `url`; a `sort`, `condition`, `gender` or `currency` not listed; a `country` GOAT does not list; more than 10 values in a list filter; a `page` past 100; a `cursor` that is not a previous `next_cursor`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product id or slug.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=goat-sneaker-prices-api).
- `502` and `503` mean GOAT data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- `/product` with `prices_read` false means the size prices did not answer: the details are returned without them and 1 credit is charged. Call `/prices` for the rows.
- A search with no match returns an empty `items` list, not an error.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.goat.search({ query: "jordan 4" });
const { data: prices } = await scavio.goat.prices({ product_id: "1730008" });
const { data: sales } = await scavio.goat.sales({ slug: "990v6-made-in-usa-castlerock-m990gl6" });
const { data: jp } = await scavio.goat.prices({ product_id: "1068308", country: "JP" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.goat.search(...)`, `product`, `prices`, `sales`, `brands`, `categories`, `related` and `countries`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 8 endpoints as tools: `search_goat`, `get_goat_product`, `get_goat_prices`, `get_goat_sales`, `get_goat_brands`, `get_goat_categories`, `get_goat_related` and `get_goat_countries`. GOAT is opt-in: add `goat` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,goat"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/goat-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=goat-sneaker-prices-api), [product](https://scavio.dev/docs/goat-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=goat-sneaker-prices-api), [prices](https://scavio.dev/docs/goat-prices?utm_source=agent-skills&utm_medium=skill&utm_campaign=goat-sneaker-prices-api), [sales](https://scavio.dev/docs/goat-sales?utm_source=agent-skills&utm_medium=skill&utm_campaign=goat-sneaker-prices-api), [brands](https://scavio.dev/docs/goat-brands?utm_source=agent-skills&utm_medium=skill&utm_campaign=goat-sneaker-prices-api), [categories](https://scavio.dev/docs/goat-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=goat-sneaker-prices-api), [related](https://scavio.dev/docs/goat-related?utm_source=agent-skills&utm_medium=skill&utm_campaign=goat-sneaker-prices-api), [countries](https://scavio.dev/docs/goat-countries?utm_source=agent-skills&utm_medium=skill&utm_campaign=goat-sneaker-prices-api). Platform page: [scavio.dev/goat-api](https://scavio.dev/goat-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=goat-sneaker-prices-api).
