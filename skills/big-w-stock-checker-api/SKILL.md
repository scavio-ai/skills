---
name: big-w-stock-checker-api
description: Big W API for Big W (bigw.com.au, the Australian discount department store chain; Australia only, AUD) - what a product costs nationally or in one state, the was price with its date, saving and deal labels exactly as shown by Big W, and the stock status Big W shows at each store (in stock, low stock or out of stock - no unit counts) with pickup and delivery estimates, as bigw.com.au shows them to a visitor who is not signed in (on 2026-12-05 the search "air fryer" matched 3,639 products; a Masterclass air fry basket read $3.50 with a was price of $4.50 from 2026-09-14 and the label PRICE DROP as shown by Big W; a Breville Easy Flow kettle read $69 in WA; 1,640 products were on clearance; 178 stores were listed) with search with Big W's filters, search suggestions, one product in full (barcodes, specifications, fulfilment flags, variants), prices for up to 150 products in one call by state, category, brand and deal listings, the category tree, the stores nearest a postcode, suburb or point, and store stock at up to 10 stores. 10 endpoints, 1 credit each; product 2, store-stock 2 (3 with a delivery postcode and no suburb). No unit counts, no review texts.
version: 1.0.0
tags: big-w, bigw, bigw-com-au, big-w-api, big-w-prices, big-w-stock, big-w-stock-checker, big-w-store-stock, big-w-clearance, big-w-deals, big-w-stores, australia, australian-retail, discount-department-store, department-store, homewares, appliances, toys, gaming, clothing, ecommerce, product-search, product-data, product-prices, price-by-state, bulk-prices, was-price, price-drop, clearance, deals, store-stock, stock-checker, click-and-collect, store-locator, store-hours, search-suggestions, barcode, ean, marketplace-sellers, aud, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/bigw-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=big-w-stock-checker-api
---

# Big W Stock Checker API - Store Stock, Prices by State, Deals

Read Big W (bigw.com.au, the Australian discount department store chain): search, search suggestions, one product in full, prices for up to 150 products in one call, category, brand and deal listings, the category tree, the store finder and store stock. All 10 endpoints return structured JSON and cost 1 credit each; product costs 2, store-stock 2 (3 with a delivery postcode and no suburb).

**The one fact to get right: store stock is a status per store, not a count.** `/store-stock` gives, for each of up to 10 Big W store ids, `in_store_status` (`inStock`, `lowStock` or `outOfStock`) with the pickup flags, as Big W shows them. Big W shows no unit counts, so none are returned. Store ids come from `/stores` (e.g. `0130`); name the store next to its status.

Five limits shape every answer, so say them plainly:
- **Was prices and labels are as shown by Big W.** `was_price`, `was_date`, `saving`, `price_label` (PRICE DROP, CLEARANCE, 1/2 PRICE, Lowest price in 14 days and others) and `promo_labels` (for example "Originally $18.00") are returned as the page shows them and are null when it shows none. Scavio computes no saving. Report them as "as shown by Big W", never as a real saving.
- **Prices are national unless you ask for a state.** `/product` and `/prices` take `state` (NAT default, or NSW, VIC, QLD, WA, SA, TAS, ACT, NT) and echo `price_state`; listings return the national price.
- **Marketplace items.** `sold_by` is `BIG W` or `Marketplace Seller`; `vendors` carries the business name.
- **Not available: unit counts per store, review texts (only the average `rating`), questions and answers, the printed catalogue, New Zealand.**
- **Credits.** 1 credit a call; `/product` 2; `/store-stock` 2, or 3 with `delivery_postcode` and no `delivery_suburb`. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

Big W publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `jb-hi-fi-prices-api` for JB Hi-Fi, `bunnings-stock-checker-api` for Bunnings, `coles-grocery-prices-api` for Coles.

## When to trigger

Use this skill when the user asks to:
- Check whether Big W stores have a product in stock, low on stock or out of stock, with pickup options
- Search Big W and read prices, was prices and deal labels as shown, stock and marketplace sellers
- Price up to 150 Big W products in one call, nationally or in one Australian state
- Read one Big W product's barcodes, specifications, pickup, layby and delivery flags and variants
- Browse a Big W category, a brand, or the clearance, price drop, big deal, lowest price in 7 or 14 days, new or special listings
- Find the Big W stores nearest a postcode, suburb or point, with this week's hours

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=big-w-stock-checker-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=big-w-stock-checker-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Big W call costs 1 credit (2 for a product or store stock), so 50 credits cover 50 searches.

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
| `POST /api/v1/bigw/search` | Products for keywords, 48 a page, with six sorts and Big W's filters | 1 |
| `POST /api/v1/bigw/suggestions` | Search box suggestions for the text typed so far | 1 |
| `POST /api/v1/bigw/product` | One product in full: price, was price and labels, barcodes, specifications, fulfilment flags, variants | 2 |
| `POST /api/v1/bigw/prices` | Price, was price, saving and labels for 1 to 150 product codes, nationally or by state | 1 |
| `POST /api/v1/bigw/category` | One category's products, with sorts and filters | 1 |
| `POST /api/v1/bigw/categories` | The category tree, or one category and its subcategories | 1 |
| `POST /api/v1/bigw/brand` | One brand's products, with sorts and filters | 1 |
| `POST /api/v1/bigw/deals` | Clearance, price drop, big deal, lowest price in 7 or 14 days, new or special listings | 1 |
| `POST /api/v1/bigw/stores` | Stores nearest a postcode, suburb or point, with hours and services | 1 |
| `POST /api/v1/bigw/store-stock` | Stock status and pickup flags at up to 10 stores, plus delivery estimates for a postcode | 2 (3 with a delivery postcode and no suburb) |

## Workflow

1. **Find products.** `/search` with `query`, or `/categories` then `/category` with a `category_id`, `/brand`, or `/deals` with a `type`.
2. **Price them.** `/prices` with up to 150 `codes` (`items[].code`) and an optional `state` (1 credit), or `/product` for one product in full (2 credits).
3. **Find stores.** `/stores` with a `postcode`, `suburb` or `latitude` and `longitude`.
4. **Check stock.** `/store-stock` with the product `code` and up to 10 `store_id` values from `/stores`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords as typed in the Big W search box, 1-200 characters, e.g. `air fryer` |
| `query` | suggestions (required) | The start of a search, e.g. `kettle` |
| `code` | product, store-stock (required) | A Big W product code (`items[].code`, e.g. `6000502`, or a colour group such as `1822801-blossom`). Product also takes `url` |
| `url` | product | A bigw.com.au product link, instead of `code` |
| `codes` | prices (required) | 1 to 150 product codes |
| `state` | product, prices | `NAT` (national, default) or `NSW`, `VIC`, `QLD`, `WA`, `SA`, `TAS`, `ACT`, `NT` |
| `category_id` | category (required), categories, search, brand, deals | A category id from `/categories` (e.g. `6412118`) or a category link. On categories: that category and its subcategories (without it, the whole tree) |
| `brand` | brand (required), search, category, deals | A brand as Big W lists it (`items[].brand`, e.g. `Breville`; any case) |
| `type` | deals (required) | `clearance`, `price_drop`, `big_deal`, `lowest_7_days`, `lowest_14_days`, `new` or `special` |
| `deal` | search, category, brand | The same deal filter inside a listing |
| `sold_by` | search, category, brand, deals | `big_w` or `marketplace` |
| `in_stock` | search, category, brand, deals | `true`: only items Big W shows as in stock |
| `sort` | search, category, brand, deals | `relevance` (default), `name_asc`, `name_desc`, `price_asc`, `price_desc` or `newest` |
| `page` | search, category, brand, deals | 1-42, 48 items a page (Big W lists up to 2,000 results per listing) |
| `postcode` | stores | A 4-digit Australian postcode. Or send `suburb`, or `latitude` and `longitude` |
| `max` | stores | Stores to return, 1-50 (default 10) |
| `store_id` | store-stock (required) | 1 to 10 Big W store ids (`stores[].store_id`, e.g. `0130`): a list or one id |
| `delivery_postcode` | store-stock | Adds the delivery options and estimates for this postcode |
| `delivery_suburb` | store-stock | The suburb of `delivery_postcode`; without it the first suburb Big W lists for the postcode is used (3 credits instead of 2) |

## Examples

### Search

`/search` with `{"query": "air fryer", "sort": "price_asc"}`: `total` 3,639, 48 a page. A row with a was price, abridged:

```json
{
  "code": "6025229",
  "name": "Masterclass Round Collapsing Air Fry Basket 20cm",
  "price": 3.5,
  "was_price": 4.5,
  "was_date": "2026-09-14",
  "price_label": "PRICE DROP",
  "price_state": "NAT",
  "currency": "AUD",
  "in_stock": true,
  "sold_by": "BIG W"
}
```

### Prices by state and store stock

`/prices` with `{"codes": ["6000502", "6017521", "447607"], "state": "WA"}`: Breville the Easy Flow Kettle $69, Strike Pro Paper Towel 8 Pack $6.50 with a was price of $8 and the label PRICE DROP as shown by Big W, PlayStation 5 Disc Console $999; `not_found` empty. `/store-stock` with `{"code": "6017521", "store_id": ["0130", "0121"], "delivery_postcode": "2171", "delivery_suburb": "Horningsea Park"}`: both stores `inStock` with drive-up and service desk pickup; delivery to Horningsea Park: Same Day Delivery (Metro only) and Standard Delivery "8th to 11th December", as Big W words them.

### Stores, deals and more

`/stores` with `{"postcode": "2000", "max": 5}`: 178 stores in total; nearest BIG W Town Hall (store `0101`, Sydney NSW 2000) with this week's opening hours. `/deals` with `{"type": "clearance"}`: 1,640 products; first row, as shown by Big W: a women's crew neck cardigan at $10 with a was price of $18, labels "Originally $18.00" and CLEARANCE. `/suggestions` with `{"query": "kettle"}`: kettle, kettlebells, kettle and toaster and 3 more.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def bigw(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/bigw/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. The 5 stores nearest Parramatta, then the product's status at each (1 + 2 credits)
stores = bigw("stores", {"suburb": "Parramatta", "max": 5})["data"]["stores"]
stock = bigw("store-stock", {"code": "6017521", "store_id": [s["store_id"] for s in stores]})["data"]
names = {s["store_id"]: s["name"] for s in stores}
print([(names[s["store_id"]], s["in_store_status"]) for s in stock["stores"]])

# 2. Three products priced in Victoria (1 credit)
prices = bigw("prices", {"codes": ["6000502", "6017521", "447607"], "state": "VIC"})["data"]
print([(i["name"][:40], i["price"], i["was_price"], i["price_label"]) for i in prices["items"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `country` (au), `currency` (AUD) and, where relevant, `notes`.

- **item** (search, category, brand, deals, prices) - `position`, `code`, `name`, `brand`, `url`, `image`, `ean`, `gtin`, `mpn`, `barcodes[]`, `price`, `price_max`, `was_price`, `was_date`, `was_date_text`, `saving`, `saving_max`, `unit_price`, `unit_price_unit`, `unit_price_text`, `price_label`, `clearance`, `online_only_promotion`, `promo_labels[]` {`type`, `text`}, `label_prices`, `rewards_offer`, `price_state`, `currency`, `in_stock`, `listing_status`, `condition`, `max_quantity`, `sold_by`, `vendors`, `categories[]`, `pickup`, `layby`, `collectable`, `deliverable`, `delivery`, `rating`.
- **lists** (search, category, brand, deals) - `sort`, `filters`, `total`, `page`, `page_size`, `max_page`, `count`, `has_more`, `items[]`, `sponsored[]`; search adds `query`, `suggestions`, `redirect_category`; deals adds `type` and `deal_label`.
- **prices** - `state`, `requested`, `count`, `not_found`, `items[]`.
- **product** - the item fields plus `requested_code`, `state`, the description, features, specifications and variants (`page_read` true when the product page answered).
- **store-stock** - `code`, `store_ids`, `delivery_location` {`postcode`, `suburb`, `suburb_looked_up`}, `count`, `in_stock_count`, `stores[]` {`store_id`, `in_store_status`, `in_store_available`, `pickup_available`, `pickup_drive_up`, `pickup_service_desk`, `pickup_capacity`, `listed`}, `delivery[]` {`option`, `method`, `available`, `estimate`, `from_date`, `to_date`}, `minimum_delivery_fee`.
- **stores** - `location` {`suburb`, `state`, `postcode`, `latitude`, `longitude`}, `max`, `total_stores`, `count`, `stores[]` {`position`, `store_id`, `name`, `address`, `latitude`, `longitude`, `phone`, `opening_hours`, `trading_hours`, ...}.
- **categories** - `category_id`, `count`, `categories[]` {`category_id`, `name`, `slug`, `level`, `parent_id`, `url`, `hidden`, `children`}.
- **suggestions** - `query`, `count`, `suggestions[]`, `redirect`.

## Guardrails

- Name it "Big W (the Australian discount department store chain)" on first mention.
- Store scope: stock is a status per store (in stock, low stock, out of stock). Name the store next to it, and never turn a status into a unit count.
- Prices: was prices, savings and labels are "as shown by Big W". Never call them a real discount, a true saving or the lowest price. Give the `fetched_at` time, the currency (AUD) and the `price_state`.
- No personal names: none are returned; marketplace sellers are business names.
- Use: keep any use descriptive - looking up products, prices and store availability for a shopping decision.
- Links and content: refer to products by name and code; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild Big W's catalogue.
- Terms: Scavio does not store Big W data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Big W's terms of use cover how its website and its content may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, codes, store ids or stock statuses. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, `category_id`, `brand` or `type`; neither `code` nor `url` on product; more than 150 `codes`; more than 10 store ids; a `state`, `sort` or deal type not listed; a `page` past 42.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product code, category or postcode.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=big-w-stock-checker-api).
- `502` and `503` mean Big W data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- `/product` and `/categories` are slow pages (around 35 seconds in the 2026-12-05 captures). Allow a client timeout of at least 180 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.121.0
npm install scavio@0.122.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.bigw.search({ query: "air fryer" });
const { data: prices } = await scavio.bigw.prices({ codes: ["6000502", "447607"], state: "NSW" });
const { data: stock } = await scavio.bigw.storeStock({ code: "6017521", store_id: ["0130", "0121"] });
const { data: deals } = await scavio.bigw.deals({ type: "clearance" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.bigw.search(...)`, `suggestions`, `product`, `prices`, `category`, `categories`, `brand`, `deals`, `stores` and `store_stock`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 10 endpoints as tools: `search_bigw`, `get_bigw_suggestions`, `get_bigw_product`, `get_bigw_prices`, `get_bigw_category`, `get_bigw_categories`, `get_bigw_brand`, `get_bigw_deals`, `get_bigw_stores` and `get_bigw_store_stock`. Big W is opt-in: add `bigw` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.123.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,bigw"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/bigw-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=big-w-stock-checker-api), [suggestions](https://scavio.dev/docs/bigw-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=big-w-stock-checker-api), [product](https://scavio.dev/docs/bigw-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=big-w-stock-checker-api), [prices](https://scavio.dev/docs/bigw-prices?utm_source=agent-skills&utm_medium=skill&utm_campaign=big-w-stock-checker-api), [category](https://scavio.dev/docs/bigw-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=big-w-stock-checker-api), [categories](https://scavio.dev/docs/bigw-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=big-w-stock-checker-api), [brand](https://scavio.dev/docs/bigw-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=big-w-stock-checker-api), [deals](https://scavio.dev/docs/bigw-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=big-w-stock-checker-api), [stores](https://scavio.dev/docs/bigw-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=big-w-stock-checker-api), [store-stock](https://scavio.dev/docs/bigw-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=big-w-stock-checker-api). Platform page: [scavio.dev/bigw-api](https://scavio.dev/bigw-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=big-w-stock-checker-api).
