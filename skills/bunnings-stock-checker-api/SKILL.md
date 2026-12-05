---
name: bunnings-stock-checker-api
description: Bunnings API for Bunnings Warehouse (bunnings.com.au and bunnings.co.nz, Australia and New Zealand's largest home improvement and hardware chain; AUD or NZD) - the exact stock units of a product at each Bunnings store with its aisle and bay, and its price at that store's pricing region, as Bunnings shows them to a visitor who is not signed in (on 2026-12-05 a 90 x 45mm H3 treated pine length of 3.0m read $23.13 at Mentone VIC, $27.57 at Joondalup WA with 43 in store at aisle 404 bay 6, and $35.49 at Alice Springs NT with 42 in store; the search "cordless drill" matched 272 products, an Ozito PXC 18V drill driver kit at $79 rated 4.38 from 48 reviews) with search (nine sorts, brand and promotion-label filters), one product in full (specs, manuals, variants, store stock), stock at up to 10 stores, category and brand listings, the department menu, products carrying a Bunnings promotion label, one store's address and hours, the store locator (311 stores in Australia) with the nearest to a point, customer reviews with the rating breakdown and the product's barcodes, and search suggestions. country au or nz. 11 endpoints, 1 credit each; stock 1 per store. Bunnings shows no was price; no PowerPass trade prices.
version: 1.0.0
tags: bunnings, bunnings-warehouse, bunnings-com-au, bunnings-co-nz, bunnings-api, bunnings-stock, bunnings-stock-checker, bunnings-prices, bunnings-stores, bunnings-reviews, bunnings-specials, home-improvement, hardware, hardware-store, diy, tools, power-tools, timber, building-supplies, garden, paint, australia, new-zealand, store-stock, stock-by-store, inventory, aisle-bay, store-prices, pricing-region, price-by-store, unit-price, store-locator, product-reviews, search-suggestions, barcode, ean, aud, nzd, product-data, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/bunnings-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=bunnings-stock-checker-api
---

# Bunnings Stock Checker API - Store Stock, Prices by Store, Search, Reviews

Read Bunnings Warehouse (bunnings.com.au and bunnings.co.nz, Australia and New Zealand's largest home improvement and hardware chain) store by store: search, one product in full, stock at up to 10 stores, category and brand listings, the department menu, products with a promotion label, one store, the store locator, reviews and search suggestions. All 11 endpoints return structured JSON and cost 1 credit each (stock 1 per store).

**The one fact to get right: price follows the store's pricing region, stock follows the store.** Send `store_id` and the answer is that store's: its pricing region's price and the exact units it shows, with aisle and bay. Without it Bunnings picks a store for a new visitor (6400 Mentone, VIC, in Australia; 9489 Lyall Bay in New Zealand). Every answer says which store in `store` {`store_id`, `name`, `pricing_region`, `state`, `requested`}. Measured 2026-12-05 for item 8032174 (90 x 45mm Outdoor Framing H3 Treated Pine - 3.0m): $23.13 at Mentone (VICMetro), $27.57 at Joondalup (WAMetro) and $35.49 at Alice Springs (NTMetro). Always name the store next to a price or a stock count.

Five limits shape every answer, so say them plainly:
- **No was price.** Bunnings shows no was or strike-through price. `price` is the store's price, and `offers` and `campaign` are Bunnings' own promotion labels, verbatim (e.g. Redemption Offer, Bulk Pack, New Arrival, New Lowest Prices). Never compute or claim a saving or "lowest price".
- **Two markets.** `country` au (bunnings.com.au, AUD, the default) or nz (bunnings.co.nz, NZD). A Bunnings link sets it. Prices are numbers (79 = $79.00).
- **Slow pages.** `/stores`, `/reviews` and `/suggestions` take 15-50 seconds: allow a client timeout of at least 180 seconds.
- **Not offered.** Questions and answers (Bunnings has none), the printed catalogue, PowerPass trade prices, was prices.
- **Credits.** 1 credit a call; `/stock` 1 per store answered (1-10). `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

Bunnings publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `home-depot-product-data` and `lowes-product-data` for US home improvement, `coles-grocery-prices-api` and `woolworths-grocery-prices-api` for Australian groceries.

## When to trigger

Use this skill when the user asks to:
- Check how many units of a Bunnings product a store has, and in which aisle and bay
- Compare a Bunnings product's price and stock across stores or states (pricing regions)
- Search Bunnings products by keyword, brand or promotion label, sorted by price, rating or name
- Read one product's specs, model number, manuals, variants and warranty
- Find Bunnings stores in a state, by suburb or nearest a point, with hours and services
- Read a product's customer reviews, rating breakdown and barcodes, or the search box's suggestions

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=bunnings-stock-checker-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=bunnings-stock-checker-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Bunnings call costs 1 credit (stock 1 per store), so 50 credits cover 50 calls.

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
| `POST /api/v1/bunnings/search` | Products for keywords, 36 a page, nine sorts, brand and promotion-label filters, priced at the store | 1 |
| `POST /api/v1/bunnings/product` | One product in full: price at the store, exact store units, aisle and bay, specs, manuals, variants | 1 |
| `POST /api/v1/bunnings/stock` | One product at up to 10 stores: each store's price, exact units, aisle and bay | 1 per store |
| `POST /api/v1/bunnings/category` | One category's products by path, 36 a page (a department path lists its children) | 1 |
| `POST /api/v1/bunnings/categories` | The department menu with every category path | 1 |
| `POST /api/v1/bunnings/brand` | One brand's products, 36 a page | 1 |
| `POST /api/v1/bunnings/specials` | Products with one Bunnings promotion label inside a category or a search | 1 |
| `POST /api/v1/bunnings/store` | One store: format, pricing region, address, phone, hours, services | 1 |
| `POST /api/v1/bunnings/stores` | The store locator for a country, by state, suburb, postcode or nearest a point | 1 |
| `POST /api/v1/bunnings/reviews` | A product's reviews, newest first, with the rating breakdown and barcodes | 1 |
| `POST /api/v1/bunnings/suggestions` | The search box's suggested terms for text typed | 1 |

## Workflow

1. **Find the stores.** `/stores` with `state`, `suburb`, `postcode` or `latitude` and `longitude`. Each row carries `store_id` and `pricing_region`.
2. **Find the product.** `/search` with `query` (or `/category`, `/brand`, `/specials`). Each item carries `item_number` (send it as a string: leading zeros count).
3. **Check stock.** `/stock` with `item_number` and up to 10 `store_ids` for each store's price, units, aisle and bay; or `/product` with one `store_id` for the full page.
4. **Read reviews.** `/reviews` with `item_number`, page by page.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `country` | every endpoint | `au` (default, AUD) or `nz` (NZD). A Bunnings link sets it |
| `query` | search (required), specials | Keywords, e.g. `cordless drill`. On specials send `query` or `category` |
| `query` | suggestions (required) | The text typed so far, 2-60 characters, e.g. `pressure wa` |
| `store_id` | search, product, category, brand, specials | A Bunnings store code (`stores[].store_id`, e.g. `6400` Mentone, `2435` Joondalup, `9531` Queenstown). Default: the store Bunnings picks for a new visitor |
| `store_id` | store | A store code. Send `store_id` or `url` (a Bunnings /stores/... link) |
| `item_number` | product, stock, reviews | A Bunnings item number (`items[].item_number`, e.g. `"0299323"`). Send `item_number` or `url` |
| `url` | product, stock, reviews | A bunnings.com.au or bunnings.co.nz product link, instead of `item_number` |
| `store_ids` | stock (required) | 1-10 store codes of one market, a list or comma-separated, e.g. `["6400", "2435", "2325"]` |
| `category` | category (required), specials | A category path from categories, e.g. `/tools/power-tools/drills`, or a category link |
| `brand` | brand (required) | A brand slug (`items[].brand_slug`, e.g. `ozito-pxc`) or a brand link |
| `brand` | search, category, specials | Products of this brand (`facets.brands[].value`, e.g. `Ozito`) |
| `offer` | specials (required), search, category | A promotion label as Bunnings writes it (`facets.offers[].value`, e.g. `Redemption Offer`) |
| `sort` | search, category, brand, specials | `relevance` (default), `price_asc`, `price_desc`, `rating_desc`, `rating_asc`, `name_asc`, `name_desc`, `newest`, `oldest` |
| `page` | search, category, brand, specials | 1-100, 36 a page |
| `page` | reviews | 1-8: page 1 holds up to 36 reviews, each further page up to 30 |
| `state` | stores | Australia: `act`, `nsw`, `nt`, `qld`, `sa`, `tas`, `vic` or `wa`. New Zealand: the region as stores lists it |
| `suburb` | stores | Stores whose suburb or name contains this |
| `postcode` | stores | Stores nearest the store that lists this 4-digit postcode (for any other place send `latitude` and `longitude`) |
| `latitude`, `longitude` | stores | The stores nearest this point, with `distance_km` |
| `limit` | stores | 1-400 stores (default 20 nearest a point or postcode, else all) |

## Examples

### One product at three stores

`/stock` with `{"item_number": "8032174", "store_ids": ["6400", "2435", "2325"]}` (3 credits), abridged:

```json
{
  "item_number": "8032174",
  "name": "90 x 45mm Outdoor Framing H3 Treated Pine - 3.0m",
  "count": 3,
  "in_stock_count": 2,
  "stores": [
    { "store_id": "6400", "name": "Mentone", "pricing_region": "VICMetro", "state": "VIC", "price": 23.13, "unit_price": { "value": 7.71, "per": "linear metre", "measure_quantity": 3 }, "in_store_units": null, "aisle_bay": [{ "aisle": "403", "bay": "3" }] },
    { "store_id": "2435", "name": "Joondalup", "pricing_region": "WAMetro", "state": "WA", "price": 27.57, "in_store_units": 43, "in_store_status": "inStock", "aisle_bay": [{ "aisle": "404", "bay": "6" }] },
    { "store_id": "2325", "name": "Alice Springs", "pricing_region": "NTMetro", "state": "NT", "price": 35.49, "in_store_units": 42, "in_store_status": "inStock", "aisle_bay": [{ "aisle": "401", "bay": "10" }] }
  ]
}
```

### Search and reviews

`/search` with `{"query": "cordless drill"}`: `total` 272, 36 a page, priced at store 6400 (Mentone, `requested` false). First item: Ozito PXC 18V Cordless Drill Driver Kit PXDDK-250C, `item_number` "0299323", `price` 79, `rating` 4.38 from 48, `offers` []. `facets.offers` listed Redemption Offer (65 products), New Arrival (13) and New Lowest Prices (1) - Bunnings' own labels. `/reviews` for that item: `total` 48, `rating` 4.375, 34 five-star, `recommended_count` 29, `eans` ["9319510027461"], `model_numbers` ["PXDDK-250C"].

### Stores and suggestions

`/stores` with `{"postcode": "3194", "limit": 5}`: 311 stores in Australia, ordered from store 6400 (Mentone, which lists 3194). `/store` with `{"store_id": "2435"}`: Joondalup, warehouse format, WAMetro, 9 Sundew Rise, Australia/Perth, hours per day. `/suggestions` with `{"query": "pressure wa"}`: pressure washer, ryobi pressure washer, karcher pressure washer...

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def bunnings(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/bunnings/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. The stores nearest a point in Perth (1 credit)
near = bunnings("stores", {"latitude": -31.95, "longitude": 115.86, "limit": 3})["data"]
ids = [s["store_id"] for s in near["stores"]]

# 2. A product at those stores (1 credit per store)
st = bunnings("stock", {"item_number": "0299323", "store_ids": ids})["data"]
for s in st["stores"]:
    print(s["name"], s["pricing_region"], s["price"], s["in_store_units"], s["aisle_bay"])

# 3. Products with a promotion label in a category (1 credit)
sp = bunnings("specials", {"offer": "Redemption Offer", "category": "/tools/power-tools"})["data"]
print(sp["total"], [(i["title"], i["price"]) for i in sp["items"][:3]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Answers carry `market` {`store`, `country`, `site`, `currency`, `language`} and `notes`.

- **item** (search, category, brand, specials) - `position`, `item_number`, `title`, `brand`, `brand_slug`, `price`, `currency`, `unit`, `unit_price` {`value`, `per`, `measure_quantity`}, `offers` (Bunnings' labels, verbatim), `campaign` {`code`, `starts_at`, `ends_at`, `onepass_exclusive`}, `rating`, `rating_count`, `sponsored`, `bestseller`, `new_arrival`, `availability`, `variant_count`, `category` {`code`, `name`, `path`}, `url`, `image`.
- **lists** - `page`, `page_size` (36), `sort`, `filters_applied`, `total`, `total_pages`, `has_more`, `count`, `items[]`, `facets` {`brands`, `offers`, `availability`, `store_fulfilment`, `categories`}, `store`; search adds `query` and `redirected_to` (where Bunnings sends a term that matches a category or brand page); category adds `category` {`name`, `code`, `level`, `path`, `url`, `breadcrumb`}, `is_department`, `children`; brand adds `brand` {`slug`, `name`, `url`}; specials adds `offer`, `category`, `query`.
- **product** - `item_number`, `name`, `brand`, `brand_slug`, `manufacturer`, `model_number`, `model_name`, `url`, `images`, `breadcrumb`, `unit`, `rating`, `review_count`, `offers`, `highlights`, `specs[]` {`name`, `value`}, `manuals`, `warranty`, `flags`, `price`, `price_text`, `price_type`, `currency`, `unit_price`, `store`, `stock` {`in_store_units` (exact), `in_store_status`, `aisle_bay[]` {`aisle`, `bay`}, `stock_panel_location`, `click_and_collect_available`, `click_and_collect_units`, `delivery_available`, `drive_and_collect`}, `variants[]` {`item_number`, `values`, `colour`, `store_stock_status`, `url`}, `tints`.
- **stock** - `item_number`, `name`, `count`, `in_stock_count`, `stores[]` {`store_id`, `found`, `name`, `pricing_region`, `state`, `price`, `price_text`, `currency`, `unit_price`, `in_store_units`, `in_store_status`, `aisle_bay`, `click_and_collect_available`, `click_and_collect_units`, `delivery_available`} in the order sent.
- **categories** - `count`, `total`, `departments[]` {`name`, `code`, `level`, `path`, `url`, `children[]`}.
- **store** - `store_id`, `name`, `format` (warehouse or small_format), `pricing_region`, `state`, `address` {`line1`, `suburb`, `state`, `postcode`, `country`}, `formatted_address`, `phone`, `latitude`, `longitude`, `time_zone`, `hours[]` {`day`, `closed`, `opens`, `closes`}, `services`, `click_and_collect`, `delivery`, `drive_and_collect`, `active`, `url`.
- **stores** - `center`, `filters_applied`, `total_stores`, `matched`, `count`, `stores[]` (the store fields plus `distance_km`).
- **reviews** - `item_number`, `name`, `url`, `page`, `total`, `total_pages`, `has_more`, `count`, `reviews[]` {`id`, `rating`, `title`, `text`, `submitted_at`, `verified_purchaser`, `recommended`, `pros`, `cons`, `helpful_votes`, `unhelpful_votes`, `photo_count`, `syndicated`, `retailer_responses`}, `rating`, `rating_distribution`, `recommended_count`, `secondary_ratings`, `eans`, `model_numbers`.
- **suggestions** - `query`, `count`, `suggestions[]` {`text`}.

## Guardrails

- Name it "Bunnings (Australia and New Zealand's largest home improvement and hardware chain)" on first mention.
- Store scope: every price belongs to a store's pricing region and every stock count to one store. Always name the store (and its region) next to a price or units.
- Prices: no was price exists. Quote `offers` and `campaign` as Bunnings' own labels; never call anything a discount, a saving or the lowest price. Give the `fetched_at` time.
- Stock: `in_store_units` is the count the page shows at that store at that moment; a null means the page showed none.
- Reviews: summarise; reviewer names, nicknames and locations are not returned.
- Not covered: Q&A, the printed catalogue, PowerPass trade prices, was prices, cart and ordering.
- Use: keep any use descriptive - checking stock, prices and stores for a purchase or a trip to the store.
- Links and content: refer to products by name and item number and to stores by name; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild Bunnings' catalogue.
- Terms: Scavio does not store Bunnings data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Bunnings' terms cover how its site may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, item numbers, store codes or stock counts. Only return what the API returned, with the store it came from.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: no `offer` on specials, both or neither of `category` and `query` on specials, a department path on specials, both or neither of `store_id` and `url` on store, a lone `latitude`, a postcode that is not 4 digits, an unknown Australian `state`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown item number, store code, category path or brand. On `/stock` an unknown store code comes back as a row with `found` false.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=bunnings-stock-checker-api).
- `502` and `503` mean Bunnings data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- `/stores`, `/reviews` and `/suggestions` take 15-50 seconds. Allow a client timeout of at least 180 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.120.0
npm install scavio@0.121.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.bunnings.search({ query: "cordless drill", store_id: "2435" });
const { data: product } = await scavio.bunnings.product({ item_number: "0299323", store_id: "2435" });
const { data: stock } = await scavio.bunnings.stock({ item_number: "8032174", store_ids: ["6400", "2435", "2325"] });
const { data: stores } = await scavio.bunnings.stores({ state: "wa" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.bunnings.search(...)`, `product`, `stock`, `category`, `categories`, `brand`, `specials`, `store`, `stores`, `reviews` and `suggestions`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 11 endpoints as tools: `search_bunnings`, `get_bunnings_product`, `get_bunnings_stock`, `get_bunnings_category`, `get_bunnings_categories`, `get_bunnings_brand`, `get_bunnings_specials`, `get_bunnings_store`, `find_bunnings_stores`, `get_bunnings_reviews` and `get_bunnings_suggestions`. Bunnings is opt-in: add `bunnings` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.122.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,bunnings"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/bunnings-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=bunnings-stock-checker-api), [product](https://scavio.dev/docs/bunnings-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=bunnings-stock-checker-api), [stock](https://scavio.dev/docs/bunnings-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=bunnings-stock-checker-api), [category](https://scavio.dev/docs/bunnings-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=bunnings-stock-checker-api), [categories](https://scavio.dev/docs/bunnings-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=bunnings-stock-checker-api), [brand](https://scavio.dev/docs/bunnings-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=bunnings-stock-checker-api), [specials](https://scavio.dev/docs/bunnings-specials?utm_source=agent-skills&utm_medium=skill&utm_campaign=bunnings-stock-checker-api), [store](https://scavio.dev/docs/bunnings-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=bunnings-stock-checker-api), [stores](https://scavio.dev/docs/bunnings-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=bunnings-stock-checker-api), [reviews](https://scavio.dev/docs/bunnings-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=bunnings-stock-checker-api), [suggestions](https://scavio.dev/docs/bunnings-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=bunnings-stock-checker-api). Platform page: [scavio.dev/bunnings-api](https://scavio.dev/bunnings-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=bunnings-stock-checker-api).
