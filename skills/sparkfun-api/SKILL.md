---
name: sparkfun-api
description: SparkFun API for SparkFun Electronics' own online store (development boards, sensors, GNSS / RTK boards and receivers, kits and parts), one US store in USD - what a development board, sensor, GNSS receiver or kit costs today as shown by SparkFun, the price, the struck regular price shown next to a special price, the lowest quantity price it shows (As low as), SparkFun's stock label as shown (In stock, Backorder, Low Stock, Out of stock, Discontinued), and for one product the quantity price breaks, the order step, the retired flag and the notices the page shows, the category path, the Features & Specs list, documentation links (datasheets, schematics, hookup guides, libraries), images and videos (on 2026-12-13 the search temperature sensor counted 138 items over 6 pages by SparkFun's figure, the waterproof high-temperature DS18B20 probe SEN-18367 first at 11.95 USD; the gnss category listed 156 items over 7 pages and 7 subcategories, among them the GNSS Combo Breakout ZED-F9P, NEO-D9S at 175 USD beside a regular price of 319.95 shown; the DS18B20 product page carried 8 features, a datasheet and the path Sensors > Environmental Sensors > Temperature). Store search and category listings, 12 to 48 items a page, in SparkFun's relevance or category order or by name, price or release date, narrowed by its own filters (form factor, Qwiic connector, brand, SparkFun original and more), with SparkFun's total, page count and every filter with its counts; one product by slug or link. 3 endpoints, 1 credit each; usually 2 to 10 s, allow 60 s. No stock counts (SparkFun shows a label), reviews, recommended products, search suggestions, other countries or ordering.
version: 1.0.0
tags: sparkfun, sparkfun-api, sparkfun-electronics, sparkfun-com, sparkfun-store, sparkfun-prices, sparkfun-search, sparkfun-category, sparkfun-product-data, sparkfun-sku, sparkfun-stock-status, sparkfun-quantity-pricing, qwiic, development-boards, microcontrollers, arduino, raspberry-pi, sensors, gnss, gps, rtk, gnss-receivers, breakout-boards, electronics-kits, electronic-components, maker, iot, datasheets, electronics, product-search, product-data, category-listing, quantity-price-breaks, stock-status, specs, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/sparkfun-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=sparkfun-api

---

# SparkFun API (sparkfun.com) - Development Board, Sensor and GNSS Prices, Quantity Breaks, Stock Status, Specs

Read SparkFun, SparkFun Electronics' own online store: development boards, sensors, GNSS / RTK boards and receivers, kits and parts. Store search, category listings with their subcategories, and one product in full with its quantity price breaks, Features & Specs list and documentation links. All three endpoints return structured JSON and cost 1 credit each.

**One US store, prices in USD.** SparkFun's online store is one store; `country` is optional and accepts only `us`. There is no language parameter.

SparkFun is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by SparkFun Electronics; Scavio fetches the public page on request.

**The job this skill is for: what a development board, sensor, GNSS receiver, kit or part costs today at SparkFun, the quantity prices it shows, SparkFun's stock label for it, and for one product its features, specs and documentation links.** Search and category rows carry `id`, `sku`, `name`, `slug`, `url`, `image`, `price`, `regular_price`, `as_low_as`, `stock` and `availability`. `/product` adds `summary`, `quantity_breaks`, `quantity_increment`, `retired`, `notices`, `breadcrumb`, `features`, `documents`, `images` and `videos`.

Six limits shape every answer, so say them plainly:
- **1 credit per call, every endpoint.** `credits_used` in the response is the truth. A not-found (`404`, such as an unknown category or product), a search that matches nothing and a page past the last are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 10 s; allow 60 s.** Set a client timeout of 60 s on every endpoint.
- **Prices as shown by SparkFun.** `price` is the price SparkFun shows, in USD; `regular_price` the struck regular price it shows next to a special price (null when it shows none); `as_low_as` on a listing row the lowest quantity price it shows ("As low as"). On a product, `quantity_breaks` are the quantity prices of its Stock/Discounts box (`min_quantity` units and up). Savings are never computed. A retired product shows no price: every price field is null.
- **A label, not a count.** `stock` is SparkFun's stock label exactly as shown (In stock, Backorder, Low Stock, Out of stock, Discontinued) and `availability` the same label as a fixed value. SparkFun shows no stock count, so none is returned.
- **Paged listings.** Search and category answer one page: `per_page` 12, 24 (default), 36 or 48 items, `page` 1 to 200. `total` is SparkFun's own count for the request and `pages` its page count at that page size. A page past the last answers no items with a note, and `total` and `pages` are null on it.
- **SparkFun's own filters.** `filters` takes up to 8 ids from `facets[].values[].id`. Several values of one facet match any of them; values of different facets narrow the results the way SparkFun's own filter panel does. Facet counts are SparkFun's own figures (its brand filter shows none).

Not available: stock counts (SparkFun shows a label), reviews, recommended products, search suggestions, other countries, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `digikey-api` for DigiKey, `mouser-api` for Mouser, `rs-components-api` for RS, `micro-center-api` for Micro Center, `ubiquiti-store-api` for the Ubiquiti Store and `canada-computers-api` for Canada Computers.

## When to trigger

Use this skill when the user asks to:
- Find SparkFun products for some words, a part or a SKU (e.g. temperature sensor, zed-f9p, qwiic oled, DEV-11021), with each item's price, regular price, "As low as" quantity price and stock label
- List a SparkFun category (e.g. GPS / GNSS, Arduino boards, temperature sensors) with its subcategories and their counts, by name, price or release date
- Narrow a search or category to SparkFun's own filters (Qwiic connector, form factor, brand, SparkFun original, GNSS module and the like)
- Read one SparkFun product by its slug or link: the price and quantity price breaks, stock label, retired status and notices, features and specs, datasheets, schematics and hookup guides
- Compare what several boards or sensors cost at SparkFun (one search or category call, or one product call each)

Do not use it for stock counts, reviews, other countries, or to sign in, add to a cart or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=sparkfun-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=sparkfun-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every SparkFun call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every endpoint: usually 2 to 10 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/sparkfun/search` | One page of SparkFun's store search for some words, in its relevance order or by name, price or release date, narrowed by its own filters: each item's id, SKU, name, slug, link, image, price, regular price and "As low as" price as shown and the stock label, with SparkFun's total and page count, `no_match`, every filter with its value counts and the sorts on offer | 1 |
| `POST /api/v1/sparkfun/category` | One page of a SparkFun category by its path or link (e.g. `gnss`, `sensors/environmental-sensors/temperature`), in SparkFun's own category order or by name, price or release date, with the same filters, page sizes and item fields as search, plus the category name, its path (`breadcrumb`) and its subcategories with their counts | 1 |
| `POST /api/v1/sparkfun/product` | One product by its slug or link: id, SKU, name, summary, price and regular price as shown, quantity price breaks, order step, stock label, retired flag and the notices the page shows, category path, Features & Specs list, documentation links, images and videos | 1 |

## Workflow

1. **Search or browse.** `/search` with `query` set to product words, a part or a SKU (e.g. `temperature sensor`, `zed-f9p`, `DEV-11021`), or `/category` with a path such as `gnss` or `development-boards/microcontrollers/arduino`. Send `subcategories[].path` from a category answer as `category` to go one level down.
2. **Sort and narrow.** `sort` picks SparkFun's order (`relevance` default on search, `position` default on category; also `name_asc`, `name_desc`, `price_asc`, `price_desc`, `newest`, `oldest` by release date). `filters` takes ids from `facets[].values[].id`, e.g. `sf_global_qwiic_connector=8262` (has a Qwiic connector) or `sf_original_product=1` (SparkFun original).
3. **Page.** `per_page` 12, 24, 36 or 48; `page` for further pages up to `pages`.
4. **Read a product.** `/product` with `slug` set to an item's `slug`, or `url` set to its `url`, for the quantity price breaks, features, specs and documents.
5. **Answer.** Quote `price`, `regular_price`, `as_low_as` and `quantity_breaks` as SparkFun shows them, in USD; give `stock` as SparkFun's label; add the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. Search words as typed in SparkFun's own store search (e.g. `arduino`, `temperature sensor`, `zed-f9p`, `qwiic oled`, `DEV-11021`); up to 100 characters, with letters or digits |
| `sort` | `relevance` (default), `name_asc`, `name_desc`, `price_asc`, `price_desc`, `newest` or `oldest` (by release date): the sorts of SparkFun's own sort menu |
| `filters` | Up to 8 filter ids as `facets[].values[].id` gives them, as a list or comma-separated, e.g. `sf_global_qwiic_connector=8262`, `sf_original_product=1` or `sf_our_brands=5815` (a brand) |
| `per_page` | Items a page: 12, 24 (default), 36 or 48, the sizes of SparkFun's own items-per-page menu |
| `page` | Page number, 1 (default) to 200 |
| `country` | Optional: `us` only (one US store, prices in USD) |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `category` | Required. A category path as `subcategories[].path` or `breadcrumb[].path` gives it (e.g. `gnss`, `development-boards/microcontrollers/arduino`, `sensors/environmental-sensors/temperature`) or a SparkFun category link such as `https://www.sparkfun.com/gnss.html` |
| `sort` | `position` (default, SparkFun's own category order), `name_asc`, `name_desc`, `price_asc`, `price_desc`, `newest` or `oldest` |
| `filters`, `per_page`, `page`, `country` | As for search |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `slug` | A product page name as `items[].slug` gives it (the link without `https://www.sparkfun.com/` and `.html`, e.g. `sparkfun-rtk-facet`). Send `slug` or `url` |
| `url` | A SparkFun product link as `items[].url` gives it, e.g. `https://www.sparkfun.com/sparkfun-rtk-facet.html` |
| `country` | Optional: `us` only |

Send words, paths and links as strings; `page` and `per_page` can also be numbers.

## Examples

All three captured on 2026-12-13 (USD). Images and some fields are left out.

### Search

`/search` with `{"query": "temperature sensor"}`: `sort` "relevance", `page` 1, `pages` 6, `per_page` 24, `total` 138, `count` 24, `no_match` false, facets Form Factor, Qwiic Connector?, Brands and SparkFun Original. The first two rows, as shown by SparkFun:

```json
[
  {
    "id": 2227,
    "sku": "SEN-18367",
    "name": "Temperature Sensor - High Temperature, Waterproof (DS18B20)",
    "slug": "temperature-sensor-high-temperature-waterproof-ds18b20",
    "url": "https://www.sparkfun.com/temperature-sensor-high-temperature-waterproof-ds18b20.html",
    "price": 11.95,
    "regular_price": null,
    "as_low_as": null,
    "stock": "In stock",
    "availability": "in_stock"
  },
  {
    "id": 361,
    "sku": "DEV-08777",
    "name": "LilyPad Temperature Sensor",
    "slug": "lilypad-temperature-sensor",
    "url": "https://www.sparkfun.com/lilypad-temperature-sensor.html",
    "price": 5.95,
    "regular_price": null,
    "as_low_as": 5.06,
    "stock": "In stock",
    "availability": "in_stock"
  }
]
```

Report it as "SparkFun counts 138 results for temperature sensor (6 pages of 24); first, the waterproof high-temperature DS18B20 probe (SEN-18367) at 11.95 USD, in stock; the LilyPad Temperature Sensor (DEV-08777) at 5.95 USD, as low as 5.06 USD in quantity". The same page showed the SparkFun Temperature Sensor - STTS22H (Qwiic) at 6.95 USD with the label Backorder, and the Qwiic Connector? filter `sf_global_qwiic_connector=8262` with a count of 49.

### Category

`/category` with `{"category": "gnss"}`: `name` "GPS / GNSS", `sort` "position", `pages` 7, `total` 156, `breadcrumb` [{"name": "GPS / GNSS", "path": "gnss"}], `subcategories` [{"name": "GPS / GNSS Boards", "path": "gnss/gnss-boards", "count": 69}, {"name": "GPS / GNSS Accessories", "path": "gnss/gnss-accessories", "count": 12}, {"name": "GPS / GNSS Antennas", "path": "gnss/gnss-antennas", "count": 45}, {"name": "GPS / GNSS Modules", "path": "gnss/gnss-modules", "count": 9}, {"name": "RTK Surveyors", "path": "gnss/rtk-surveyors", "count": 33}, {"name": "Global Tracking", "path": "gnss/global-tracking", "count": 6}, {"name": "GNSS Timing", "path": "gnss/gnss-timing", "count": 4}], and a GNSS Module filter (ZED-F9P 12, LG290P 9, ZED-F9R 8 and more). A row with a special price:

```json
{
  "id": 7736,
  "sku": "GPS-22560",
  "name": "SparkFun GNSS Combo Breakout - ZED-F9P, NEO-D9S (Qwiic)",
  "slug": "sparkfun-gnss-combo-breakout-zed-f9p-neo-d9s-qwiic",
  "url": "https://www.sparkfun.com/sparkfun-gnss-combo-breakout-zed-f9p-neo-d9s-qwiic.html",
  "price": 175,
  "regular_price": 319.95,
  "as_low_as": null,
  "stock": "In stock",
  "availability": "in_stock"
}
```

Report it as "SparkFun GNSS Combo Breakout - ZED-F9P, NEO-D9S (Qwiic), GPS-22560: 175 USD as shown, beside a regular price of 319.95 USD; in stock". The first row of the category was the SparkFun GPS-RTK-SMA Breakout - ZED-F9P (Qwiic) at 259.95 USD, as low as 220.96 USD in quantity.

### Product

`/product` with `{"slug": "temperature-sensor-high-temperature-waterproof-ds18b20"}` (features shortened; images and notes left out):

```json
{
  "store": "SparkFun",
  "country": "us",
  "currency": "USD",
  "id": 2227,
  "sku": "SEN-18367",
  "name": "Temperature Sensor - High Temperature, Waterproof (DS18B20)",
  "slug": "temperature-sensor-high-temperature-waterproof-ds18b20",
  "summary": "This sealed digital temperature probe lets you precisely measure temperatures in wet environments with a simple 1-Wire interface.",
  "price": 11.95,
  "regular_price": null,
  "quantity_breaks": [],
  "quantity_increment": 1,
  "stock": "In stock",
  "availability": "in_stock",
  "retired": false,
  "notices": [],
  "breadcrumb": [
    {"name": "Sensors", "path": "sensors"},
    {"name": "Environmental Sensors", "path": "sensors/environmental-sensors"},
    {"name": "Temperature", "path": "sensors/environmental-sensors/temperature"}
  ],
  "features": [
    "3.0-5.5V input voltage",
    "-55°C to +125°C temperature range",
    "±0.5°C accuracy from -10°C to +85°C",
    "Waterproof",
    "1 Wire interface"
  ],
  "documents": [
    {"name": "Datasheet", "url": "https://cdn.sparkfun.com/assets/7/5/9/5/b/DS-18367-Temperature_Sensor_-_High_Temperature__Waterproof__DS18B20_.pdf"}
  ],
  "videos": []
}
```

Report it as "SparkFun's waterproof high-temperature DS18B20 probe (SEN-18367): 11.95 USD as shown, in stock, no quantity prices shown; 3.0-5.5V input, -55°C to +125°C range, ±0.5°C accuracy from -10°C to +85°C, 1-Wire interface; datasheet linked". The captured page carried 8 features and 3 images. A product with quantity prices lists them as `quantity_breaks` [{`min_quantity`, `price`}], e.g. the 10+, 25+ and 100+ unit prices the page shows.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def sparkfun(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/sparkfun/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Search by price, low to high, Qwiic boards only (1 credit; usually 2 to 10 s, allow 60 s)
s = sparkfun("search", {"query": "temperature sensor", "sort": "price_asc", "filters": ["sf_global_qwiic_connector=8262"]})["data"]
print(s["total"], s["pages"], s["no_match"])
for i in s["items"][:5]:
    print(i["sku"], i["name"], i["price"], i["regular_price"], i["as_low_as"], i["stock"])

# 2. A category with its subcategories and filters (1 credit)
c = sparkfun("category", {"category": "gnss", "per_page": 48})["data"]
print(c["name"], c["total"], [(x["path"], x["count"]) for x in c["subcategories"]])
print([(f["name"], [v["id"] for v in f["values"]][:3]) for f in c["facets"]])

# 3. One product: quantity price breaks, specs, documents (1 credit)
p = sparkfun("product", {"slug": s["items"][0]["slug"]})["data"]
print(p["sku"], p["price"], p["regular_price"], p["quantity_breaks"], p["stock"], p["retired"])
print(p["features"][:3], [d["name"] for d in p["documents"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("SparkFun"), `country` ("us"), `currency` ("USD") and `notes` that restate the limits.

- **search** - `store`, `country`, `currency`, `query`, `no_match`, `sort`, `filters`, `page`, `pages`, `per_page`, `total`, `count`, `items` [{`id`, `sku`, `name`, `slug`, `url`, `image`, `price`, `regular_price`, `as_low_as`, `stock`, `availability`}], `facets` [{`id`, `name`, `values` [{`id`, `name`, `count`, `selected`}]}], `sorts`, `notes`.
- **category** - `store`, `country`, `currency`, `category`, `name`, `url`, `sort`, `filters`, `page`, `pages`, `per_page`, `total`, `count`, `items` (the same item fields as search), `facets`, `sorts`, `breadcrumb` [{`name`, `path`}], `subcategories` [{`name`, `path`, `count`}], `notes`.
- **product** - `store`, `country`, `currency`, `id`, `sku`, `name`, `slug`, `url`, `summary`, `price`, `regular_price`, `quantity_breaks` [{`min_quantity`, `price`}], `quantity_increment`, `stock`, `availability`, `retired`, `notices`, `breadcrumb` [{`name`, `path`}], `features`, `documents` [{`name`, `url`}], `images`, `videos`, `notes`.

Prices are numbers in USD. `availability` is one of `in_stock`, `low_stock`, `backorder`, `out_of_stock`, `discontinued` or `other`, the fixed form of the `stock` label. `filters` in an answer echoes the filter ids applied. `quantity_increment` is the order step the page sets (1 for single units). `features` is the page's Features & Specs list; `documents` are the links of its Documentation tab (schematics, datasheets, hookup guides, libraries); `notices` are the alert messages the page shows (e.g. retired, export questions). A retired product answers `retired` true, a note saying it is no longer for sale, and null prices. `no_match` true means SparkFun found no product for the words.

## Guardrails

- Name the store "SparkFun" and give every price in USD. Never call this an official SparkFun API, and never suggest that SparkFun is involved: Scavio is not affiliated with, endorsed by or sponsored by SparkFun Electronics.
- Prices: every price is "as shown by SparkFun" at the `fetched_at` time. Quote `regular_price`, `as_low_as` and `quantity_breaks` only as SparkFun shows them; never compute a saving and never call a price the lowest or a bargain.
- Stock: quote `stock` as SparkFun's label at that moment ("SparkFun shows Backorder"). Never turn it into a unit count and never predict when an item will be in stock.
- Use: keep every use descriptive - answering the user's own question about a product, its price, its specs or its stock label at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item to come back in stock or a price to change. Scavio does not store SparkFun data: each call fetches the public page at the moment the request asks for it, with no response cache. SparkFun's own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name, SKU and slug; do not republish images, descriptions or feature lists at length.
- Read-only: this skill never signs in, never adds to a cart and never orders anything.
- Never fabricate prices, SKUs, stock labels, specs, documents or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("SparkFun is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("SparkFun is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a category SparkFun does not have (`SparkFun has no category ... now.`) or a product it does not list (`SparkFun has no product ... now.`). Take paths, slugs and links from a previous answer rather than guessing them.
- A search that matches nothing is charged too: `no_match` true and no items. A page past the last answers no items with a note, and is charged.
- `400` means a missing or invalid parameter, and it is not charged: a `country` other than `us`; a `query` without letters or digits or over 100 characters; a `sort` outside the list for the endpoint; a `per_page` other than 12, 24, 36 or 48; a `page` outside 1 to 200; a filter that is not a `facets[].values[].id` or more than 8 of them; a `category` that is not a path or a SparkFun category link; a missing `slug` and `url`, or a `url` or `slug` that is not a SparkFun product page.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=sparkfun-api).
- Allow a client timeout of 60 s on every endpoint before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; these calls allow 60 s
const { data: results } = await scavio.sparkfun.search({ query: "temperature sensor", sort: "price_asc" });
const { data: qwiic } = await scavio.sparkfun.search({ query: "temperature sensor", filters: ["sf_global_qwiic_connector=8262"] });
const { data: gnss } = await scavio.sparkfun.category({ category: "gnss", per_page: 48 });
const { data: product } = await scavio.sparkfun.product({ slug: "sparkfun-rtk-facet" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.sparkfun.search(...)`, `client.sparkfun.category(...)` and `client.sparkfun.product(...)`, with the same parameter names as keyword arguments: `client.sparkfun.search("temperature sensor", sort="price_asc")`, `client.sparkfun.category("sensors/environmental-sensors/temperature", per_page=48)`, `client.sparkfun.product("sparkfun-rtk-facet")` or `client.sparkfun.product(url="https://www.sparkfun.com/sparkfun-rtk-facet.html")`. Both SDKs allow 60 s on these calls.

## MCP

The Scavio MCP server exposes the three endpoints as tools: `search_sparkfun`, `get_sparkfun_category` and `get_sparkfun_product`. SparkFun is opt-in: add `sparkfun` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 60 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,sparkfun"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/sparkfun-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=sparkfun-api), [category](https://scavio.dev/docs/sparkfun-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=sparkfun-api), [product](https://scavio.dev/docs/sparkfun-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=sparkfun-api). Platform page: [scavio.dev/sparkfun-api](https://scavio.dev/sparkfun-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=sparkfun-api).
