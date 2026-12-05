---
name: asda-grocery-prices-api
description: Asda API for Asda (asda.com groceries, one of the UK's largest supermarket chains; Great Britain, GBP) - what a product costs in the online shop, the Rollback or Dropped was price, multibuy offers with their dates and the Asda Rewards value exactly as shown by Asda, the unit price, stock at a store, ingredients and nutrition, plus petrol and diesel prices at Asda filling stations, as asda.com shows them to a visitor who is not signed in (on 2026-12-05 the search "semi skimmed milk" matched 26 products, British Milk Semi Skimmed 2 Pints at GBP 1.30, 1.15 a litre, rated 4.35 from 284; Organic Whole Fresh Milk 1L read GBP 1.40 on Rollback with a was price of GBP 1.84 as shown by Asda; 5,351 products carried a multibuy such as "Any 7 for GBP 10"; the Asda Leckwith Road Superstore in Cardiff listed unleaded at 150.7 and diesel at 185.7 pence per litre, dated 2026-12-04) with search (six sorts, with the shop's search suggestions), one product in full, an aisle's or shelf's products, the grocery menu, the multibuy and Rollback lists, the stores near a UK postcode or town, one store page and the fuel prices of the Asda stations near a postcode. 8 endpoints, 1 credit each. National online price; rating aggregate only, no review text; no George clothing.
version: 1.0.0
tags: asda, asda-com, asda-api, asda-groceries, asda-prices, asda-rollback, rollback, asda-multibuy, multibuy, asda-rewards, asda-offers, asda-stores, asda-fuel-prices, fuel-prices, petrol-prices, diesel-prices, uk-fuel-prices, pence-per-litre, uk-supermarket, uk-grocery, supermarket, grocery, grocery-prices, grocery-api, unit-price, was-price, offers, nutrition, ingredients, allergens, gtin, store-locator, store-hours, gbp, product-data, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/asda-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=asda-grocery-prices-api
---

# Asda Grocery Prices API - Rollback, Multibuys, Fuel Prices, Stores

Read Asda (asda.com groceries, one of the UK's largest supermarket chains): search, one product in full, an aisle's or shelf's products, the grocery menu, the multibuy and Rollback offer lists, the stores near a postcode or town, one store page, and the fuel prices at Asda filling stations. All 8 endpoints return structured JSON and cost 1 credit each.

**The one fact to get right: offers and was prices are as shown by Asda.** `was_price` and `offer_type` (List, Rollback or Dropped) on listings, `price_type` (e.g. RollBack, Dropped & Locked) on product, `promotions[]` (e.g. "Any 2 for £4", with start and end) and `rewards` (the Asda Rewards value) are returned exactly as the shop shows them; Scavio computes no saving. Report them as "as shown by Asda", never as a real or true saving or the lowest price. Multibuy text is on listings (search, category, offers), not on the product page.

Five limits shape every answer, so say them plainly:
- **National online price.** Asda's online price is the same across Great Britain; stock (`in_stock`, `stock_store_id`) is for one store.
- **Fuel prices are Asda's own figures.** Pence per litre for unleaded, diesel, super unleaded and super diesel, with the date Asda gives; Asda states them as correct at close of business the day before.
- **Ratings, not reviews.** Products carry the aggregate `rating` and `rating_count`; review texts are not available.
- **Slow listings.** `/search`, `/category` and `/offers` take 10-60 seconds: allow a client timeout of at least 180 seconds (product: at least 60).
- **Credits.** Every call costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

Asda publishes no public product API. This skill reads the public pages on request instead, with no account.

See also: `tesco-grocery-prices-api` and `sainsburys-grocery-prices-api` for the other UK supermarkets, `walmart-product-data` for Walmart US.

## When to trigger

Use this skill when the user asks to:
- Look up what an Asda product costs online, with its unit price and any Rollback, Dropped or multibuy offer
- List Asda's multibuy offers or Rollback prices
- Read one Asda product's GTIN, ingredients, allergens, dietary flags, nutrition, origin and store availability
- Browse an Asda aisle or shelf, or the grocery menu
- Find Asda stores near a UK postcode or town, with format, hours, services and whether it has a petrol station
- Read petrol and diesel prices at the Asda filling stations near a postcode

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=asda-grocery-prices-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=asda-grocery-prices-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Asda call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/asda/search` | Products for a search with six sorts, plus the shop's search suggestions with hit counts | 1 |
| `POST /api/v1/asda/product` | One product in full: price, was price, price type, Rewards value, GTIN, store availability, ingredients, allergens, nutrition | 1 |
| `POST /api/v1/asda/category` | One aisle's or shelf's products by path (a category or department path answers its sub-pages) | 1 |
| `POST /api/v1/asda/categories` | The grocery menu, or one department's aisles and shelves | 1 |
| `POST /api/v1/asda/offers` | The multibuy list or the Rollback list, a page at a time | 1 |
| `POST /api/v1/asda/stores` | Stores near a UK postcode or town, 10 an answer, with hours, services and fuel prices | 1 |
| `POST /api/v1/asda/store` | One store page by link or path | 1 |
| `POST /api/v1/asda/fuel-prices` | Fuel prices at the Asda stations among the 20 stores nearest a postcode or town | 1 |

## Workflow

1. **Find products.** `/search` with `query` and `sort`, or `/categories` then `/category` with a `path`, or `/offers` with `type`. Each row carries `product_id`.
2. **Read one product.** `/product` with `product_id` for the was price, Rewards value, GTIN, nutrition and the day-by-day store availability.
3. **Find stores.** `/stores` with `postcode`; each row carries `store_path` (the input of `/store`) and, where Asda lists them, `fuel_prices`.
4. **Read fuel prices.** `/fuel-prices` with `postcode`; page with `offset` 0, 20, 40 ...

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Search text, as typed in the shop's search box, e.g. `semi skimmed milk` |
| `sort` | search | `relevance` (default), `price_asc`, `price_desc`, `unit_price_asc`, `unit_price_desc` or `rating_desc` |
| `page` | search, category, offers | Page (default 1, up to 100); `total_pages` says how deep the list goes |
| `product_id` | product | An Asda product id (`items[].product_id`, e.g. `165468`). Send `product_id` or `url` |
| `url` | product | An asda.com/groceries/product/<shelf>/<name>/<id> link |
| `category` | category (required) | A category path as categories returns it (e.g. `chilled-food/milk-butter-cream-eggs/fresh-milk`) or an asda.com groceries category link |
| `department_id` | categories | A department id (`categories[].departments[].id`, e.g. `1215339432024`) to list its aisles and shelves. Omit for the top menu |
| `type` | offers | `multibuys` (default: Any 2 for £4, 3 for £10 ...) or `rollback` |
| `postcode` | stores, fuel-prices (required) | A UK postcode or town, e.g. `LS11 5AD`, `EH1 1YZ`, `Cardiff` |
| `radius` | stores, fuel-prices | Miles, 1-50 (default 25) |
| `offset` | stores, fuel-prices | Stores to skip, nearest first: 0, 10, 20 ... (fuel-prices: 0, 20, 40 ...), up to 490 |
| `store` | store (required) | A store page link (`stores[].store_page`) or its path (`stores[].store_path`, e.g. `wales/cardiff/capital-retail-park-leckwith-road`) |

## Examples

### Search

`/search` with `{"query": "semi skimmed milk"}`: `total` 26, 60 a page, `suggestions` milk (1,377 hits), whole milk (70), skimmed milk (65). First item, abridged:

```json
{
  "position": 1,
  "product_id": "538241",
  "name": "British Milk Semi Skimmed 2 Pints",
  "brand": "ASDA",
  "pack_size": "2 PINT",
  "price": 1.3,
  "was_price": null,
  "offer_type": "List",
  "unit_price_text": "£1.15/LT",
  "promotions": [],
  "rewards": null,
  "rating": 4.35,
  "rating_count": 284,
  "in_stock": true,
  "stock_store_id": "4565",
  "max_quantity": 24,
  "category_path": { "category": "Chilled Food", "department": "Milk, Butter, Cream & Eggs", "aisle": "Fresh Milk", "shelf": "Semi Skimmed Milk" }
}
```

On the same search, as shown by Asda: Long Life Semi Skimmed Milk 6 x 1 Litre, `price` 6, `was_price` 6.14, `offer_type` Dropped. In the Fresh Milk aisle (`/category`, 44 products): Organic Whole Fresh Milk 1L, `price` 1.4, `was_price` 1.84, `offer_type` Rollback.

### Multibuys

`/offers` with `{"type": "multibuys"}`: `total` 5,351, 85 pages. A row: 12 Cheesy Mini Pizzas 336g, `price` 2.5, `promotions` [{`name` "Any 7 for £10", `start` 2026-11-24, `end` 2027-01-03}].

### Fuel prices

`/fuel-prices` with `{"postcode": "CF10 1EP"}`: 40 stores within 25 miles, the nearest 20 searched, 17 with fuel prices. Nearest: Asda Leckwith Road Superstore (`store_id` 4327), 1.23 miles, `unleaded` 150.7, `diesel` 185.7 pence per litre, `effective_date` 2026-12-04, `note` "Prices correct as at close of business yesterday".

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def asda(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/asda/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search, lowest unit price first (1 credit; allow up to 180 s)
res = asda("search", {"query": "semi skimmed milk", "sort": "unit_price_asc"})["data"]
print(res["total"], [(i["name"], i["price"], i["unit_price_text"]) for i in res["items"][:3]])

# 2. The Rollback list (1 credit)
rb = asda("offers", {"type": "rollback"})["data"]
print(rb["total"], [(i["name"], i["price"], i["was_price"]) for i in rb["items"][:3]])

# 3. Fuel prices near a postcode (1 credit)
fuel = asda("fuel-prices", {"postcode": "LS11 5AD"})["data"]
for s in fuel["stations"][:5]:
    print(s["name"], s["distance_miles"], s["unleaded"], s["diesel"], s["effective_date"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` (asda), `country` (gb), `currency` (GBP) and `language`, plus `notes`.

- **item** (search, category, offers) - `position`, `product_id`, `name`, `brand`, `pack_size`, `url`, `image`, `price`, `was_price`, `offer_type` (List, Rollback or Dropped), `unit_price`, `unit_price_text`, `unit_of_measure`, `promotions[]` {`promotion_id`, `name`, `start`, `end`, `type`}, `rewards` {`type`, `value_pence`, `label`, `end`, `store_inclusion_count`}, `rating`, `rating_count`, `label`, `label_start`, `label_end`, `sponsored`, `in_stock`, `stock_store_id`, `max_quantity`, `sold_by`, `category_path` {`category`, `department`, `aisle`, `shelf`, `shelf_id`}.
- **lists** - `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `items[]`; search adds `query`, `actual_query`, `sort`, `suggestions[]` {`term`, `hit_count`}; category adds `category`, `url`, `level` (aisle or shelf), `landing` false (a category or department path answers `landing` true with `departments[]` or `aisles[]` instead of items); offers adds `type`.
- **product** - `product_id_requested`, `product_id`, `name`, `brand`, `size`, `regulated_name`, `url`, `image`, `price`, `was_price`, `price_type`, `unit_price_text`, `rewards` {`value_pence`, `label`}, `gtin` {`value`, `type` (gtin, or asda_internal_code on own-label lines)}, `rating`, `rating_count`, `in_stock`, `orderable`, `store_availability` {`store_id`, `online`, `today`, `day_plus_1` .. `day_plus_4`, `after_4_days`}, `max_quantity`, `sold_by`, `category_path[]` {`level`, `id`, `name`}, `ingredients`, `allergens[]` {`allergen`, `level`}, `allergy_text`, `dietary` {`vegan`, `vegetarian`, `halal`, `kosher`}, `nutrition` {`table[]`, `per_100_basis`, `serving_size`, `per_100_and_serving[]`}, `storage`, `storage_type`, `preparation`, `origin[]` {`label`, `country`, `country_code`}, `pack_type`, `manufacturer` {`name`, `address`}.
- **categories** - `count`, `categories[]` {`id`, `name`, `slug`, `path`, `url`, `departments[]` {`id`, `name`, `slug`, `path`, `url`}}; with `department_id`: `department`, `category`, `count`, `aisles[]` {`id`, `name`, `slug`, `path`, `url`, `shelves[]`}.
- **stores** - `postcode`, `radius_miles`, `offset`, `total`, `count`, `has_more`, `search_location` {`postal_code`, `region`, `country_code`, `latitude`, `longitude`}, `stores[]` {`position`, `store_id`, `name`, `format` (Superstore, Supermarket, Express, Supercentre, Living, George ...), `closed`, `address`, `phone`, `phone_international` (the store's public number), `latitude`, `longitude`, `distance_miles`, `distance_km`, `hours[]`, `holiday_hours[]`, `services`, `facilities`, `petrol_station`, `fuel_prices` {`unit`, `unleaded`, `diesel`, `super_unleaded`, `super_diesel`, `effective_date`, `note`}, `store_path`, `store_page`}.
- **store** - `store_path_requested` and the store fields.
- **fuel-prices** - `postcode`, `radius_miles`, `offset`, `total_stores`, `stores_searched`, `has_more`, `search_location`, `count`, `stations[]` {`position`, `store_id`, `name`, `format`, `address`, `latitude`, `longitude`, `distance_miles`, `distance_km`, `unit` (pence per litre), `unleaded`, `diesel`, `super_unleaded`, `super_diesel`, `effective_date`, `note`, `store_path`, `store_page`}.

## Guardrails

- Name it "Asda (one of the UK's largest supermarket chains)" on first mention.
- Prices: Rollback, Dropped and was prices, multibuys and Asda Rewards values are "as shown by Asda", with their dates where given. Never call them a real discount, a true saving or the lowest price. Give the `fetched_at` time.
- Price scope: the national online price; stock is one store's. Never present a price as a store's or a region's.
- Fuel: quote pence per litre with `effective_date` and Asda's note that the prices are as at close of business the day before; a station with no figures has nulls.
- Not covered: review texts, store or region prices, George clothing, delivery slots, the basket and checkout.
- Use: keep any use descriptive - answering a shopper's or driver's question about a product, an offer, a store or a filling station.
- Links and content: refer to products by name and id and to stores by name; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild Asda's catalogue or store directory.
- Terms: Scavio does not store Asda data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Asda's terms claim rights in the content of its site; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, product ids, store ids or fuel prices. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: both or neither of `product_id` and `url`, a `sort` or `type` not listed, a `radius` or `offset` out of range.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a product id, category path or store page the shop does not have. A search with no match answers `200` with `count` 0.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=asda-grocery-prices-api).
- `502` and `503` mean Asda data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- `/search`, `/category` and `/offers` take 10-60 seconds: allow a client timeout of at least 180 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.120.0
npm install scavio@0.121.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.asda.search({ query: "semi skimmed milk" });
const { data: product } = await scavio.asda.product({ product_id: "538241" });
const { data: offers } = await scavio.asda.offers({ type: "rollback" });
const { data: fuel } = await scavio.asda.fuelPrices({ postcode: "CF10 1EP" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.asda.search(...)`, `product`, `category`, `categories`, `offers`, `stores`, `store` and `fuel_prices`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 8 endpoints as tools: `search_asda`, `get_asda_product`, `get_asda_category`, `get_asda_categories`, `get_asda_offers`, `find_asda_stores`, `get_asda_store` and `get_asda_fuel_prices`. Asda is opt-in: add `asda` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.122.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,asda"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/asda-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=asda-grocery-prices-api), [product](https://scavio.dev/docs/asda-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=asda-grocery-prices-api), [category](https://scavio.dev/docs/asda-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=asda-grocery-prices-api), [categories](https://scavio.dev/docs/asda-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=asda-grocery-prices-api), [offers](https://scavio.dev/docs/asda-offers?utm_source=agent-skills&utm_medium=skill&utm_campaign=asda-grocery-prices-api), [stores](https://scavio.dev/docs/asda-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=asda-grocery-prices-api), [store](https://scavio.dev/docs/asda-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=asda-grocery-prices-api), [fuel-prices](https://scavio.dev/docs/asda-fuel-prices?utm_source=agent-skills&utm_medium=skill&utm_campaign=asda-grocery-prices-api). Platform page: [scavio.dev/asda-api](https://scavio.dev/asda-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=asda-grocery-prices-api).
