---
name: five-below-store-stock-api
description: Five Below API for Five Below (fivebelow.com, the US discount store; US only, USD, prices national) - what an item costs and how many units one Five Below store and the online ship center hold, as shown by Five Below - each product's price, the site's own clearance flag and multi-buy sticker text, online availability, every variant with its SKU (Five Below's item number), UPC, color or style, size, price, order limit and release date, and for one store the exact units per SKU at that store and at the ship center that serves online orders (on 2026-12-06 a search for headphones listed 137 results, the Bluetooth Elite Wireless Headphones With Mic showed USD 8 in 17 colors, and store 8116 in Astoria, NY held 9 units of the black one against 84 at the ship center) with keyword search, 24 a page, with facet counts; category pages, 24 a page, in the page's own five sorts, clearance included; the site's category map (650 paths); search-box suggestions and trending searches; the store directory by state and city with address, weekly hours and business phone; one store with coordinates, holiday hours, services and pickup and same-day delivery flags. 8 endpoints, 1 credit each. One store per stock call; no store prices, no stores near a ZIP, no reviews.
version: 1.0.0
tags: five-below, fivebelow, five-below-api, five-below-store-stock, five-below-stock-checker, five-below-inventory, five-below-prices, five-below-products, five-below-stores, five-below-clearance, discount-store, variety-store, tech-accessories, headphones, toys, candy, room-decor, beauty, party-supplies, store-stock, store-inventory, store-locator, product-data, upc, us-retail, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/fivebelow-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=five-below-store-stock-api
---

# Five Below Store Stock API - Units per Store, Prices, Products, Stores

Read Five Below (fivebelow.com), the US discount store: keyword search, category pages, the category map, one product with every variant, the exact units of a product at one store and at the online ship center, the store directory, one store's details and the search box's suggestions. All 8 endpoints return structured JSON and cost 1 credit each.

Five Below sells in the US only, in USD, and its prices are national: the site shows one price online and for every store.

**The job this skill is for: what an item costs at Five Below, and how many units one store holds, as shown by Five Below.** Search and category rows carry `slug`, `name`, `price`, `on_clearance`, `sticker`, `in_stock_online` and every variant's `sku`. `/product` adds each variant's `upc`, color, style, size, `order_limit` and `release_date`. `/store-stock` takes a product `slug` with one store's `store_id`, `latitude` and `longitude` and returns `store_units` and `ship_center_units` per SKU.

Six limits shape every answer, so say them plainly:
- **Values are as shown by Five Below.** `price` is the price the site shows, in USD. Five Below shows no was or compare-at price: `on_clearance` is the site's own clearance flag and `sticker` its own multi-buy text (for example "4 for $5"). Neither is a discount Scavio computed, and Scavio never applies a sticker to a price. Report them as "as shown by Five Below", with the `fetched_at` time.
- **Prices are national.** There is no store price; the same price applies online and at every store.
- **`in_stock_online` is a flag, not a count.** It says whether the site lists the item as available to ship. Exact units come only from `/store-stock`.
- **Store stock is one store per call, and needs that store's coordinates.** Send `store_id` with the store's own `latitude` and `longitude` from `/store`. If the coordinates point the site at a different store, the call is a charged `404` that names the store the site answered. Stores near a ZIP code are not offered: find a store through `/stores` (state, then city), then `/store`.
- **Search has no sort and no filters.** `/search` returns 24 rows a page in the site's own order, up to page 42 (about the first 1,000 results); `facets` lists the site's filter values with their counts but cannot be sent back. Sorting is on `/category`, in the page's own sort menu.
- **A keyword can land on a category.** Five Below answers some keywords with a category page (for example `slime`). Then `redirected_to_category` names it and the rows are that category's first page; send its `path` to `/category` for later pages.

`total` and the rows of search and category pages are Five Below's online listing (items available to ship); a store's own assortment is not part of the count.

Not available: store prices, stores near a ZIP code, reviews and questions (the site has none), a weekly ad (none), price history, orders and checkout.

Why not the official API: Five Below offers no public developer API. This skill reads the public pages of fivebelow.com and its store directory on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Five Below for headphones, toys, candy, room decor, beauty or other items by keyword, with prices and online availability
- List the products in one Five Below category or in clearance, sorted by the page's own menu (featured, new arrivals, price)
- Read one Five Below product: price, clearance flag, multi-buy sticker, every variant with its SKU, UPC, color or style, size and order limit
- Check how many units of a product one Five Below store holds, per SKU, and how many the online ship center holds
- Find Five Below stores in a state or a city, with address, weekly hours and phone, or read one store's holiday hours, services and pickup and same-day delivery flags
- Map Five Below's categories, or turn a partial word into a search with the search box's suggestions

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=five-below-store-stock-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=five-below-store-stock-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Five Below call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/fivebelow/search` | Keyword search, 24 a page in the site's order, with total, pages and facet counts | 1 |
| `POST /api/v1/fivebelow/category` | One category's products, 24 a page, in the page's own sort menu (clearance is a category) | 1 |
| `POST /api/v1/fivebelow/categories` | The site's category map: every category path with its name, level and parent | 1 |
| `POST /api/v1/fivebelow/product` | One product: price, clearance flag, sticker, description, categories, every variant with SKU, UPC, color, style, size, order limit and release date | 1 |
| `POST /api/v1/fivebelow/store-stock` | Exact units per SKU of one product at one store and at the online ship center | 1 |
| `POST /api/v1/fivebelow/stores` | The store directory: a state's cities, or one city's stores with address, weekly hours and phone | 1 |
| `POST /api/v1/fivebelow/store` | One store: address, phone, coordinates, weekly and holiday hours, services, pickup and same-day delivery flags | 1 |
| `POST /api/v1/fivebelow/suggestions` | The search box's suggestions for the text typed (up to 5) and its trending searches (up to 5) | 1 |

## Workflow

1. **Find items.** `/search` with `query`, or `/categories` then `/category` with a `path` (for example `tech/headphone-shop` or `clearance`). `/suggestions` helps turn a partial word into a query.
2. **Read one product.** `/product` with `slug` (a row's `slug`) or a product `url`.
3. **Pick a store.** `/stores` with a `state` (its cities), then `state` and `city` (that city's stores, each with `store_id` and `url`). Then `/store` with the store's `url` (or `state`, `city` and `store_id`) for its `latitude` and `longitude`.
4. **Check store stock.** `/store-stock` with the product `slug`, the store's `store_id`, `latitude` and `longitude`. The units are per SKU at that store and at the ship center.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords as typed in the search box, 1-100 characters, e.g. `headphones` |
| `page` | search, category | Page 1-42, 24 a page |
| `path` | category (send `path` or `url`) | A category path: `categories[].path`, e.g. `tech/headphone-shop` or `clearance` |
| `url` | category | Or a category link, e.g. `https://www.fivebelow.com/categories/tech/headphone-shop` |
| `sort` | category | `featured` (default), `best_seller`, `new_arrivals`, `price_asc` or `price_desc`: the category page's own sort menu |
| (none) | categories | Send an empty body `{}` |
| `slug` | product, store-stock (send `slug` or `url`) | A product slug: `products[].slug`, e.g. `bluetooth-elite-wireless-headphones-with-mic` |
| `url` | product, store-stock | Or a Five Below product link, e.g. `https://www.fivebelow.com/products/bluetooth-elite-wireless-headphones-with-mic` |
| `store_id` | store-stock (required), store | A store number: `stores[].store_id` or `store.store_id`, e.g. `8116` |
| `latitude`, `longitude` | store-stock (required) | The store's own coordinates: `store.latitude` and `store.longitude`, e.g. `40.775507` and `-73.91115` |
| `state` | stores (send `state` or `url`), store | A 2-letter US state code, e.g. `TX`. On stores alone: its cities |
| `city` | stores, store | With `state`: a city name as the directory lists it, e.g. `Dallas` |
| `url` | stores | Or a store directory state or city page, e.g. `https://locations.fivebelow.com/tx/dallas` |
| `url` | store (send `url`, or `state` + `city` + `store_id`) | A store page: `stores[].url`, e.g. `https://locations.fivebelow.com/ny/astoria/22-23-31st-street` |
| `query` | suggestions (required) | What has been typed so far, 1-60 characters, e.g. `slime` |

## Examples

### Search

`/search` with `{"query": "headphones"}`: `total` 137, `total_pages` 6, 24 rows on page 1, `has_more` true, 10 facets (category, subcategory, sub_subcategory, department, class, brand, character, color, age, theme). The first row, abridged, as shown by Five Below:

```json
{
  "position": 1,
  "slug": "bluetooth-elite-wireless-headphones-with-mic",
  "name": "Bluetooth® Elite Wireless Headphones With Mic",
  "department": "TECH TREND",
  "class": "HEADPHONES",
  "price": 8,
  "price_max": 8,
  "currency": "USD",
  "on_clearance": false,
  "sticker": null,
  "order_limit": 10,
  "avg_units_sold_past_7_days": 18,
  "avg_units_sold_past_14_days": null,
  "pickup_eligible": true,
  "local_delivery": true,
  "in_stock_online": true,
  "variant_count": 17,
  "variants": [
    { "sku": "9097984", "style": "Black", "size": null, "price": 8, "price_state": null, "sticker": null, "in_stock_online": true }
  ]
}
```

Each facet is `{name, values: [{value, count}]}`; the category facet showed Tech with 136.

### Category

`/category` with `{"path": "tech/headphone-shop", "sort": "price_asc"}`: `name` "Tech > Headphones", `total` 98, `total_pages` 5, 24 rows on page 1, starting with Silicone Headphone Accessory at USD 3 and KPop Demon Hunters Wired Earbuds & Storage Pouch Value Set at USD 5. Rows have the same shape as search rows.

### Categories

`/categories` with `{}`: `count` 650, each with `path`, `name` (with its parents, e.g. "Clearance > Christmas"), `title`, `level`, `parent_path`, `url` and `featured_page`. Top-level paths include `tech`, `toys-and-games`, `room`, `beauty`, `candy`, `party` and `clearance`.

### Product

`/product` with `{"slug": "bluetooth-elite-wireless-headphones-with-mic"}`. Abridged, as shown by Five Below:

```json
{
  "requested_slug": "bluetooth-elite-wireless-headphones-with-mic",
  "product": {
    "slug": "bluetooth-elite-wireless-headphones-with-mic",
    "name": "Bluetooth® Elite Wireless Headphones With Mic",
    "brand": "bass jaxx™",
    "department": "TECH TREND",
    "sub_department": "AUDIO",
    "class": "HEADPHONES",
    "style_number": "9097983",
    "price_min": 8,
    "price_max": 8,
    "currency": "USD",
    "on_clearance": false,
    "avg_units_sold_past_7_days": 18,
    "avg_units_sold_past_14_days": 25,
    "variant_count": 17,
    "variants": [
      { "sku": "9097984", "upc": "1922342844137", "price": 8, "currency": "USD", "color": "Black", "style": "Black", "size": null, "product_state": "available", "price_state": null, "on_clearance": false, "sticker": null, "order_limit": 10, "release_date": "2023-09-25", "pickup_eligible": true, "local_delivery": true }
    ]
  }
}
```

`sku` is Five Below's item number. `avg_units_sold_past_7_days` and `avg_units_sold_past_14_days` are Five Below's own published average units sold over the past 7 / 14 days, as given by the site; Scavio derives nothing from them (null when the site gives none; search and category rows normally carry only the 7-day figure). `description` holds the product's own bullet points as plain text; `categories` lists the categories the product appears in.

### Store stock

`/store-stock` with `{"slug": "bluetooth-elite-wireless-headphones-with-mic", "store_id": "8116", "latitude": 40.775507, "longitude": -73.91115}`: `count` 17 variants. Abridged:

```json
{
  "product": { "slug": "bluetooth-elite-wireless-headphones-with-mic", "name": "Bluetooth® Elite Wireless Headphones With Mic", "style_number": "9097983" },
  "store": { "store_id": "8116", "name": "31st St Queens NY", "address_line": "22-23 31st Street", "city": "Astoria", "state": "NY", "postal_code": "11105", "phone": "+19294817160", "pickup_eligible": true, "same_day_delivery": true, "timezone": "America/New_York" },
  "ship_center": { "id": "2022", "name": "Ship Center Indiana" },
  "variants": [
    { "sku": "9097984", "color": "Black", "style": "Black", "price": 8, "store_units": 9, "store_in_stock": true, "ship_center_units": 84, "ship_center_in_stock": true },
    { "sku": "9247409", "color": "Brown", "style": "Light Brown", "price": 8, "store_units": 3, "store_in_stock": true, "ship_center_units": 144, "ship_center_in_stock": true },
    { "sku": "9247410", "color": "Pink", "style": "Pastel Pink", "price": 8, "store_units": 0, "store_in_stock": false, "ship_center_units": 78, "ship_center_in_stock": true }
  ]
}
```

Three of the 17 variants were in stock at the store (13 units in all); the ship center held 342 units across the variants. `null` units mean the page gave no figure for that SKU.

### Stores and store

`/stores` with `{"state": "TX", "city": "Dallas"}`: `count` 7 stores, each with `store_id`, `location_name`, address, `phone`, `timezone`, weekly `hours` and `url`. The first, abridged:

```json
{
  "store_id": "1110",
  "location_name": "Wheatland Towne Crossing",
  "address_line1": "3450 Bainbridge Drive",
  "address_line2": "suite 500",
  "city": "Dallas",
  "state": "TX",
  "postal_code": "75237",
  "phone": "+19727806182",
  "hours": [{ "day": "monday", "open": "09:00", "close": "22:00", "closed": false }],
  "url": "https://locations.fivebelow.com/tx/dallas/3450-bainbridge-drive"
}
```

`/stores` with `{"state": "TX"}` alone answers the state's cities (`name`, `slug`, `url`).

`/store` with `{"url": "https://locations.fivebelow.com/ny/astoria/22-23-31st-street"}`: store 8116, `store_name` "31st St Queens NY", `latitude` 40.77550666010122, `longitude` -73.91115014293955, weekly hours, 14 days of `holiday_hours`, `hours_note` "Hours may differ. Call store for more details.", `services` ["Buy Online, Pick up In Store", "Helium Inflated Balloons", "Same Day Delivery"], `pickup_in_store` true, `same_day_delivery` true, `open_date` "2023-10-06".

### Suggestions

`/suggestions` with `{"query": "slime"}`: 5 suggestions (slime kit, butter slime, slime squish ball, slime licker, cloud slime) and 5 trending searches (christmas, snoopy, pajamas, squishy, advent calendar).

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def fivebelow(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/fivebelow/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search Five Below (1 credit)
res = fivebelow("search", {"query": "headphones"})["data"]
print(res["total"], [(p["slug"], p["name"], p["price"]) for p in res["products"][:5]])

# 2. A city's stores, then one store's coordinates (1 credit each)
city = fivebelow("stores", {"state": "NY", "city": "Astoria"})["data"]
store = fivebelow("store", {"url": city["stores"][0]["url"]})["data"]["store"]

# 3. Units per SKU at that store and at the ship center (1 credit)
stock = fivebelow("store-stock", {
    "slug": res["products"][0]["slug"],
    "store_id": store["store_id"],
    "latitude": store["latitude"],
    "longitude": store["longitude"],
})["data"]
print(stock["store"]["name"], [(v["sku"], v["style"], v["store_units"], v["ship_center_units"]) for v in stock["variants"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `retailer`, `country` (`us`), `currency` (`USD`) and `notes` that restate the limits.

- **search** - `query`, `redirected_to_category` {`name`, `path`, `url`} or null, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `products` [{`position`, `slug`, `name`, `url`, `department`, `class`, `price`, `price_max`, `currency`, `on_clearance`, `sticker`, `order_limit`, `avg_units_sold_past_7_days`, `avg_units_sold_past_14_days`, `pickup_eligible`, `local_delivery`, `in_stock_online`, `image`, `variant_count`, `variants` [{`sku`, `style`, `size`, `price`, `price_state`, `sticker`, `in_stock_online`, `image`}]}], `facets` [{`name`, `values` [{`value`, `count`}]}].
- **category** - `path`, `url`, `name`, `sort`, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `products` (as in search), `facets`.
- **categories** - `count`, `categories` [{`path`, `name`, `title`, `level`, `parent_path`, `url`, `featured_page`}].
- **product** - `requested_slug`, `product` {`slug`, `name`, `url`, `brand`, `department`, `sub_department`, `class`, `style_number`, `price_min`, `price_max`, `currency`, `on_clearance`, `avg_units_sold_past_7_days`, `avg_units_sold_past_14_days`, `description`, `categories` [{`name`, `level`}], `variant_count`, `variants` [{`sku`, `upc`, `price`, `currency`, `color`, `style`, `size`, `product_state`, `price_state`, `on_clearance`, `sticker`, `order_limit`, `release_date`, `pickup_eligible`, `local_delivery`, `age`, `flavor`, `images`}]}.
- **store-stock** - `product` {`slug`, `name`, `url`, `style_number`}, `store` {`store_id`, `name`, `address_line`, `city`, `state`, `postal_code`, `country`, `phone`, `latitude`, `longitude`, `pickup_eligible`, `same_day_delivery`, `timezone`, `url`}, `ship_center` {`id`, `name`}, `count`, `variants` [{`sku`, `color`, `style`, `size`, `price`, `store_units`, `store_in_stock`, `ship_center_units`, `ship_center_in_stock`}].
- **stores** - `state`, `city`, `count`, `cities` [{`name`, `slug`, `url`}] (by state), `stores` [{`store_id`, `name`, `location_name`, `address_line1`, `address_line2`, `city`, `state`, `postal_code`, `country`, `phone`, `timezone`, `hours` [{`day`, `open`, `close`, `closed`}], `url`}] (by state and city).
- **store** - `store` {`store_id`, `name`, `location_name`, `store_name`, `address_line1`, `address_line2`, `city`, `state`, `postal_code`, `country`, `phone`, `latitude`, `longitude`, `timezone`, `hours`, `holiday_hours` [{`date`, `open`, `close`, `closed`}], `hours_note`, `services`, `pickup_in_store`, `same_day_delivery`, `helium_balloons`, `open_date`, `coming_soon`, `closed`, `url`}.
- **suggestions** - `query`, `count`, `suggestions` [{`position`, `text`}], `trending` [{`position`, `text`}].

Prices are decimals in USD. Hours are 24-hour clock, the store's local time. `hours_note`, `services` and `sticker` are the site's own words.

## Guardrails

- Name the store "Five Below (fivebelow.com)" on first mention and give every price in USD.
- Prices: `price`, `on_clearance`, `sticker`, availability and units are "as shown by Five Below" at the `fetched_at` time. Never compute a discount, saving or "real" price, never apply a multi-buy sticker to a price yourself, and never call an item the cheapest or a bargain beyond the site's own words.
- Stock: report units only as `/store-stock` shows them, per SKU, for the one store asked and the ship center. Never extend one store's units to other stores, never estimate stock from `in_stock_online`, and never turn a sort name into a claim about an item.
- Use: keep every use descriptive - answering the user's own question about an item, a category, a store or its stock at the moment they ask. Five Below's terms of use prohibit launching an automated program or script, such as web spiders or web robots, against the service. Do not store the answers, build a collection of products, prices or stock from them, republish or resell them, track prices or stock over time, or feed them into any model or dataset. Scavio does not store Five Below data: each call fetches the public page at the moment the request asks for it, with no response cache. Read the current terms for your use case and get your own advice. This is not legal advice.
- Links and content: refer to products by name and `slug`; do not republish photos or product descriptions.
- Never fabricate prices, slugs, SKUs, UPCs, units, store details or counts. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a missing `query`; a `page` outside 1-42; on category, neither or both of `path` and `url`, a path or link that is not a Five Below category, or a `sort` not in the list; on product and store-stock, neither `slug` nor `url`, a link that is not a Five Below product link, or a `slug` and `url` naming different products; on store-stock, a missing `store_id`, a `store_id` that is not digits, or a missing or out-of-range `latitude` / `longitude`; on stores, neither or both of `state` and `url`, `city` without `state`, a `state` that is not a 2-letter US state code; on store, `url` together with `state` / `city` / `store_id`, or `state`, `city` and `store_id` not sent together.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product slug, an unknown category path, a state or city the store directory does not list, an unknown store, or on store-stock coordinates where the site answers another store (the message names the store it answered; send that store's own `latitude` and `longitude` from `/store`).
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=five-below-store-stock-api).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`.
- Product, stores, store and categories answer in 1-10 seconds; search, category, suggestions and store-stock take 10 to 40 seconds. Allow a client timeout of 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.fivebelow.search({ query: "headphones" });
const { data: item } = await scavio.fivebelow.product({ slug: "bluetooth-elite-wireless-headphones-with-mic" });
const { data: shop } = await scavio.fivebelow.store({ url: "https://locations.fivebelow.com/ny/astoria/22-23-31st-street" });
const { data: units } = await scavio.fivebelow.storeStock({ slug: "bluetooth-elite-wireless-headphones-with-mic", store_id: shop.store.store_id, latitude: shop.store.latitude, longitude: shop.store.longitude });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.fivebelow.search(...)`, `category`, `categories`, `product`, `store_stock`, `stores`, `store` and `suggestions`, with the same parameter names as keyword arguments (in JavaScript, `storeStock`).

## MCP

The Scavio MCP server exposes all 8 endpoints as tools: `search_fivebelow`, `get_fivebelow_category`, `get_fivebelow_categories`, `get_fivebelow_product`, `get_fivebelow_store_stock`, `get_fivebelow_stores`, `get_fivebelow_store` and `get_fivebelow_suggestions`. Five Below is opt-in: add `fivebelow` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,fivebelow"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/fivebelow-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=five-below-store-stock-api), [category](https://scavio.dev/docs/fivebelow-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=five-below-store-stock-api), [categories](https://scavio.dev/docs/fivebelow-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=five-below-store-stock-api), [product](https://scavio.dev/docs/fivebelow-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=five-below-store-stock-api), [store stock](https://scavio.dev/docs/fivebelow-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=five-below-store-stock-api), [stores](https://scavio.dev/docs/fivebelow-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=five-below-store-stock-api), [store](https://scavio.dev/docs/fivebelow-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=five-below-store-stock-api), [suggestions](https://scavio.dev/docs/fivebelow-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=five-below-store-stock-api). Platform page: [scavio.dev/fivebelow-api](https://scavio.dev/fivebelow-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=five-below-store-stock-api).
