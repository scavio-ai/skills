---
name: coles-grocery-prices-api
description: Coles API for Coles (coles.com.au, one of Australia's two largest supermarket chains; Australia only, AUD) - what a product costs at the Coles store you choose, the was price, saving and half-price or multibuy special exactly as shown by Coles, the unit price, the stock units at that store and the aisle, as coles.com.au shows them to a visitor who is not signed in (on 2026-12-05 the search "milk" matched 324 products; Coles Full Cream Milk 3L read $4.95, $1.65 per litre, with 5,003 units at the default store 7674; 1,357 products were on half price, a Maltesers Milk Chocolate Gift Box 360g at $7.75 with a was price of $15.50 as shown by Coles; on 2026-12-04 the Karratha store in Western Australia priced 12 of 18 shared milk products higher than the default store) with search, one product in full (barcode, ingredients, allergens, nutrition, country of origin with the Australian ingredients percentage), a category's products, the category tree, this week's specials, a brand's products, one store's address and hours and the Coles group stores nearest a postcode or suburb. 8 endpoints, 1 credit each. Coles shows no end date for its specials; no Flybuys member prices and no reviews.
version: 1.0.0
tags: coles, coles-com-au, coles-api, coles-supermarkets, coles-prices, coles-specials, coles-half-price, coles-multibuy, coles-stores, coles-stock, australian-supermarket, australia, australian-grocery, grocery, grocery-prices, grocery-api, supermarket, supermarket-prices, store-prices, price-per-store, unit-price, half-price, multibuy, specials, was-price, stock-by-store, aisle-location, barcode, ean, nutrition, ingredients, allergens, country-of-origin, store-locator, liquorland, aud, product-data, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/coles-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=coles-grocery-prices-api
---

# Coles Grocery Prices API - Store Prices, Specials, Unit Price, Store Stock

Read Coles (coles.com.au, one of Australia's two largest supermarket chains) store by store: search, one product in full, a category's products, the category tree, this week's specials, a brand's products, one store and the stores nearest a postcode or suburb. All 8 endpoints return structured JSON and cost 1 credit each.

**The one fact to get right: prices and stock belong to one store.** Send `store_id` for the store you choose (default 7674, the store Coles shows a visitor who has not chosen one). Every answer echoes `store_requested`, `store_used` (the store the page priced at) and `store_matches`. Metro stores mostly price alike, but regional and remote stores can price higher. Measured 2026-12-04: for the search "milk", store 313 (Karratha, WA) priced 12 of 18 products shared with store 7674 higher (one product $2.95 at 7674, $3.20 at 313), while two Melbourne-area stores matched 7674 exactly. Stock units differ at every store. Always name the store next to a price.

Five limits shape every answer, so say them plainly:
- **Was prices and specials are as shown by Coles.** `price`, `was_price`, `save_amount`, `save_text`, `save_percent` and `price_text` are returned exactly as the page shows them; Scavio computes no saving. Report them as "as shown by Coles", never as a real or true saving.
- **No end dates.** Coles shows no end date for its specials, so none is returned.
- **No member prices, no reviews.** Flybuys offers are personalised and not shown to visitors; Coles product pages show no reviews here.
- **Australia only, AUD.** Prices are Australian dollars as numbers (4.95 = $4.95).
- **Credits.** Every call costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

Coles publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `woolworths-grocery-prices-api` for Woolworths Australia, `aldi-grocery-data` for ALDI, `bunnings-stock-checker-api` for Bunnings.

## When to trigger

Use this skill when the user asks to:
- Look up what a Coles product costs at a given Coles store, with its unit price and stock units there
- Compare one product's price across Coles stores (metro against regional)
- List the Coles specials this week: every special, half price only or multibuy only
- Read one Coles product's barcode, ingredients, allergens, nutrition panel and country of origin
- Browse a Coles category or a brand's products, sorted by price, unit price or best sellers
- Find the Coles, Liquorland, First Choice Liquor and Vintage Cellars stores nearest an Australian postcode or suburb, with hours

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=coles-grocery-prices-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=coles-grocery-prices-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Coles call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/coles/search` | Products for keywords or a product id, 48 a page, priced at the store, with brand, allergen, dietary and special filter counts | 1 |
| `POST /api/v1/coles/product` | One product in full at the store: price, was price, unit price, stock units, aisle, barcode, ingredients, allergens, nutrition, country of origin, variations | 1 |
| `POST /api/v1/coles/category` | One category's products by path (1 to 3 levels), 48 a page, priced at the store | 1 |
| `POST /api/v1/coles/categories` | The category tree (3 levels) with product counts, or one category's subcategories | 1 |
| `POST /api/v1/coles/specials` | This week's specials: every special, half price or multibuy, priced at the store | 1 |
| `POST /api/v1/coles/brand` | One brand's products, best sellers first, priced at the store | 1 |
| `POST /api/v1/coles/store` | One store by number or link: address, phone, hours, holiday hours, services | 1 |
| `POST /api/v1/coles/stores` | Up to 50 Coles group stores nearest a postcode or suburb, nearest first | 1 |

## Workflow

1. **Pick the store.** `/stores` with `location` (a postcode such as `2000` or a suburb such as `Fremantle`); add `coles_only: true` for supermarkets only. A `brand_id` COL row's `store_id` is the input of `store_id` everywhere.
2. **Find products.** `/search` with `query` and `store_id`, or `/category` with a path from `/categories`, or `/specials`, or `/brand` with a brand id from `facets.brands`.
3. **Read one product.** `/product` with `product_id` and `store_id` for its price, stock units and aisle at that store, plus ingredients and nutrition.
4. **Compare stores.** Repeat `/product` with each `store_id` (1 credit each) and compare `price` and `stock_units`, naming each `store_used`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords or a Coles product id, 1-150 characters, e.g. `milk` |
| `store_id` | search, product, category, specials, brand | A Coles store number (`stores[].store_id` of a COL store, e.g. `313`). Default 7674 |
| `store_id` | store | A Coles store number. Send `store_id` or `url` |
| `url` | store | A coles.com.au/find-stores/coles/... store link, instead of `store_id` |
| `product_id` | product | A Coles product id (`items[].product_id`, e.g. `8150288`). Send `product_id` or `url` |
| `url` | product | A coles.com.au/product/... link, instead of `product_id` |
| `category` | category (required), categories | A category path as Coles writes it (`categories[].path`, e.g. `dairy-eggs-fridge/milk`) or a coles.com.au/browse/... link. On categories: list that category's subcategories |
| `brand` | brand (required) | A Coles brand id (`facets.brands[].id` of a search, e.g. `3308789130`), its slug-id (e.g. `air-wick-3308789130`) or a brand link |
| `type` | specials | `half_price` or `multibuy`. Without it: every product on special |
| `special` | search, category, brand | Only products on `half_price` or `multibuy` special |
| `sort` | search | `relevance` (default), `price_asc` or `unit_price_asc` |
| `sort` | category, specials, brand | `recommended` (the page's own order), `price_asc`, `unit_price_asc` or `best_selling` |
| `page` | search, category, specials, brand | 1-200, 48 products a page |
| `location` | stores (required) | A 4-digit Australian postcode (e.g. `2000`) or a suburb name (e.g. `Fremantle`) |
| `coles_only` | stores | `true`: Coles Supermarkets only. Default false: also Liquorland, First Choice Liquor and Vintage Cellars |

## Examples

### One product at the default store

`/search` with `{"query": "milk"}`: `total` 324, `max_page` 7, store 7674. First item, abridged:

```json
{
  "position": 1,
  "product_id": 8150288,
  "name": "Full Cream Milk",
  "brand": "Coles",
  "size": "3L",
  "price": 4.95,
  "was_price": null,
  "unit_price": { "price": 1.65, "per_quantity": 1, "per_unit": "l" },
  "unit_price_text": "$1.65/ 1L",
  "promotion_type": "EVERYDAY",
  "available": true,
  "availability_type": "InStoreAndOnline",
  "stock_units": 5003,
  "retail_limit": 20,
  "fresh_life": "Life 7 days min",
  "variations_count": 18,
  "sponsored": false
}
```

`/product` with `{"product_id": 8150288}` adds `barcode` 9300601186945, `ingredients` "Homogenised and Pasteurised Full Cream Milk", `country_of_origin` {country "Australian", statement "Australian Milk", `australian_ingredients_percent` 100} and a nutrition panel per 250 mL serving and per 100 mL.

### Half-price specials

`/specials` with `{"type": "half_price"}`: `total` 1,357 at store 7674. One row, as shown by Coles: Maltesers Milk Chocolate Gift Box 360g, `price` 7.75, `was_price` 15.5, `save_text` "save $7.75", `save_percent` 50, `price_text` "1/2 Price", `special_type` PERCENT_OFF, `unit_price_text` "$2.15/ 100g", `stock_units` 139. Multibuy rows carry `offer_text` (e.g. "Pick any 3 for $12") and `multibuy` {`quantity`, `price_each`, `unit_price_text`, `instruction`}.

### Stores near a postcode

`/stores` with `{"location": "2000"}`: `searched_place` Barangaroo NSW 2000, 50 stores. Nearest: Coles Central Wynyard Express, `store_id` 840, `brand_id` COL, 0.579 km, "Today from 7am to 10pm", with two Liquorland stores in `next_door_stores`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def coles(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/coles/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. One product at two stores (1 credit each)
for store in (7674, 313):
    p = coles("product", {"product_id": 8150288, "store_id": store})["data"]
    print(p["store_used"], p["name"], p["size"], p["price"], p["unit_price_text"], p["stock_units"])

# 2. Half-price specials at a store, lowest unit price first (1 credit)
res = coles("specials", {"type": "half_price", "sort": "unit_price_asc", "store_id": 313})["data"]
print(res["total"], [(i["name"], i["price"], i["was_price"]) for i in res["items"][:3]])

# 3. Supermarkets near a postcode (1 credit)
stores = coles("stores", {"location": "6160", "coles_only": True})["data"]
print([(s["store_id"], s["name"], s["distance_km"]) for s in stores["stores"][:5]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` (coles), `country` (au), `currency` (AUD) and `language` (en-AU), plus `notes`.

- **item** (search, category, specials, brand) - `position`, `product_id`, `name`, `brand`, `size`, `description`, `url`, `image`, `price`, `was_price`, `save_amount`, `save_text`, `save_percent`, `price_text`, `unit_price` {`price`, `per_quantity`, `per_unit`}, `unit_price_text`, `sold_by_weight`, `promotion_type` (EVERYDAY, SPECIAL, NEW ...), `special_type` (MULTI_SAVE, PERCENT_OFF), `offer_text`, `multibuy` {`quantity`, `price_each`, `unit_price_text`, `instruction`}, `online_special`, `currency`, `available`, `availability_type`, `stock_units`, `aisle` {`aisle`, `side`, `shelf`, `text`}, `retail_limit`, `promotional_limit`, `age_restricted`, `fresh_life`, `categories[]` {`department`, `category`, `subcategory` and their ids}, `variations_count`, `sponsored`.
- **lists** (search, category, specials, brand) - `store_requested`, `store_used`, `store_matches`, `special`, `sort`, `total`, `page`, `page_size` (48), `max_page`, `count` (sponsored tiles can take it past 48), `has_more`, `items[]`, `facets` {`brands`, `allergens`, `dietary`, `specials`: [{`id`, `name`, `count`}]}, `categories[]` {`id`, `name`, `slug`, `level`, `count`}, `did_you_mean`; search adds `query`, category adds `category` and `category_url`, specials `type`, brand `brand_id` and `brand_name`.
- **product** - the item price and stock fields plus `store_requested`, `store_used`, `store_matches`, `brand_id`, `long_description`, `barcode` (EAN), `images`, `ingredients`, `allergens`, `dietary`, `dimensions`, `storage`, `additional_info[]` {`title`, `text`}, `lifestyle`, `claims`, `country_of_origin` {`country`, `statement`, `australian_ingredients_percent`}, `nutrition` {`servings_per_package`, `serving_size`, `per_serving[]`, `per_100[]` {`nutrient`, `value`, `daily_intake`}}, `related_categories[]` {`name`, `path`, `url`}, `variations[]` and `sizes[]` {`product_id`, `name`, `brand`, `size`, `available`, `url`}, `last_updated`.
- **categories** - `category`, `count`, `departments`, `categories[]` {`id`, `name`, `slug`, `path`, `level`, `count`, `seasonal`, `url`, `children[]`}.
- **store** - `store_requested`, `store_id`, `name`, `brand`, `address` {`street`, `suburb`, `state`, `postcode`}, `latitude`, `longitude`, `phone` (the store's own number), `hours_today`, `hours[]` {`days`, `hours`}, `holiday_hours[]` {`date`, `holiday`, `hours`, `open`}, `services`, `next_door_stores`, `collection_point_id`, `url`.
- **stores** - `location`, `searched_place` {`suburb`, `state`, `postcode`, `latitude`, `longitude`}, `other_matches`, `coles_only`, `count`, `stores[]` {`position`, `store_id`, `brand_id` (COL, LQR, FCL, VIN), `brand`, `name`, `address`, `latitude`, `longitude`, `distance_km`, `phone`, `trading`, `hours_today`, `open_now`, `holiday_today`, `services`, `next_door_stores`, `url`}.

## Guardrails

- Name it "Coles (coles.com.au, one of Australia's two largest supermarket chains)" on first mention.
- Store scope: every price, stock figure and aisle is one store's. Always name `store_used` next to a price, and never call one store's price "the Coles price".
- Prices: was prices, savings and specials are "as shown by Coles". Never call them a real discount, a true saving or the lowest price. Say Coles shows no end date for its specials. Give the `fetched_at` time.
- Not shown: Flybuys member prices, reviews, delivery slots. Say so when asked.
- Use: keep any use descriptive - looking up prices, specials, stock and stores for a shopping decision.
- Links and content: refer to products by name and id and to stores by name; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild Coles' catalogue.
- Terms: Scavio does not store Coles data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Coles' website terms cover how its site and content may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, product ids, stock units or store numbers. Only return what the API returned, with the store it came from.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, `category`, `brand` or `location`; a `sort` or `type` not listed; a `page` past 200.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product id, category, brand or store number, or a location Coles has no suggestion for.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=coles-grocery-prices-api).
- `502` and `503` mean Coles data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- `/stores` takes 15-30 seconds. Allow a client timeout of at least 180 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.120.0
npm install scavio@0.121.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.coles.search({ query: "milk", store_id: 313 });
const { data: product } = await scavio.coles.product({ product_id: 8150288, store_id: 313 });
const { data: specials } = await scavio.coles.specials({ type: "half_price" });
const { data: stores } = await scavio.coles.stores({ location: "2000" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.coles.search(...)`, `product`, `category`, `categories`, `specials`, `brand`, `store` and `stores`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 8 endpoints as tools: `search_coles`, `get_coles_product`, `get_coles_category`, `get_coles_categories`, `get_coles_specials`, `get_coles_brand`, `get_coles_store` and `find_coles_stores`. Coles is opt-in: add `coles` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.122.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,coles"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/coles-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=coles-grocery-prices-api), [product](https://scavio.dev/docs/coles-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=coles-grocery-prices-api), [category](https://scavio.dev/docs/coles-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=coles-grocery-prices-api), [categories](https://scavio.dev/docs/coles-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=coles-grocery-prices-api), [specials](https://scavio.dev/docs/coles-specials?utm_source=agent-skills&utm_medium=skill&utm_campaign=coles-grocery-prices-api), [brand](https://scavio.dev/docs/coles-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=coles-grocery-prices-api), [store](https://scavio.dev/docs/coles-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=coles-grocery-prices-api), [stores](https://scavio.dev/docs/coles-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=coles-grocery-prices-api). Platform page: [scavio.dev/coles-api](https://scavio.dev/coles-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=coles-grocery-prices-api).
