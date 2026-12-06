---
name: tj-maxx-api
description: T.J. Maxx API for T.J. Maxx (tjmaxx.tjx.com, the online store of the US off-price retailer TJ Maxx; US only, USD, online assortment only) - what an item costs online at T.J. Maxx and how many units the site shows as available online, as shown by T.J. Maxx - the price and its type (regular or marked down), the clearance flag, the struck-through original price, the Compare At price as shown by T.J. Maxx with the site's own explanation of it, the page's own savings line verbatim, the exact online units per SKU and in total, colors, sizes, the shipping surcharge, details, breadcrumbs and images (on 2026-12-06 an Estate by Hudson Valley Lighting table lamp, style 1001204350, showed USD 119.99, a Compare At price of USD 225 as shown by T.J. Maxx and 22 units online; a search for throw blanket listed 816 items; the clearance category listed 13,889) with keyword search and category pages (clearance, new arrivals and every menu category), up to 180 a page, in the site's six sorts with category, size, color and price refinements; the main menu; the brand behind a tile whose brand the grid hides; the store directory of 1,374 US stores (Puerto Rico included) filtered by state, city, ZIP start and store features; one store with hours, features, coordinates and the stores near it. 7 endpoints, 1 credit each. No store prices, store stock or pickup; no stores near a ZIP by distance; no reviews.
version: 1.0.0
tags: tj-maxx, tjmaxx, t-j-maxx, tj-maxx-api, tjmaxx-api, tj-maxx-product-data, tjmaxx-product-data, tj-maxx-prices, tj-maxx-products, tj-maxx-clearance, tj-maxx-new-arrivals, tj-maxx-stores, tj-maxx-store-locator, compare-at-price, off-price, off-price-retail, designer-brands, apparel, home-decor, clearance, online-stock, product-search, product-data, store-locator, us-retail, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/tjmaxx-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=tj-maxx-api
---

# TJ Maxx API - T.J. Maxx Prices, Compare At, Online Stock, Clearance, Stores

Read T.J. Maxx (tjmaxx.tjx.com), the online store of the US off-price retailer: keyword search, category pages (clearance, new arrivals and every menu category), the main menu, one item with its exact online units per SKU, the brand behind a hidden-brand tile, the store directory and one store's page. All 7 endpoints return structured JSON and cost 1 credit each.

T.J. Maxx's online store sells in the US only, in USD. The items are its online assortment: there are no store prices, no store stock and no store pickup. The store directory lists its US stores, Puerto Rico included.

**The job this skill is for: what an item costs online at T.J. Maxx, and how many units the site shows as available online, as shown by T.J. Maxx.** Search and category rows carry `style_id`, `color_id`, `brand` (or `brand_hidden`), `title`, `price`, `original_price`, `compare_at_price` and the grid's own `low_stock_text`. `/product` takes a `style_id` and adds `price_type`, `clearance`, the site's own `compare_at_help_text` and `savings_text_as_shown`, `online_units_total`, and every SKU with its price, color, size and `online_units`.

Five limits shape every answer, so say them plainly:
- **Values are as shown by T.J. Maxx.** `price` is T.J. Maxx's online price in USD as its site shows it. `original_price` is the struck-through original price the site shows on marked-down and clearance items. `compare_at_price` is the Compare At price as shown by T.J. Maxx: its own reference price, which the site explains in `compare_at_help_text`. `savings_text_as_shown` is the product page's own savings line, verbatim. Scavio computes no difference, percentage or saving from any of them. Report every figure "as shown by T.J. Maxx", with the `fetched_at` time.
- **Stock is online stock.** `online_units_total` and `skus[].online_units` are the units T.J. Maxx shows as available online, its own figures; the grid's `low_stock_text` (e.g. "only 1 left!") is its own line. Nothing here is store stock.
- **Some tiles hide the brand.** Where the grid hides it, `brand` is null and `brand_hidden` is true; `/reveal-brand` (or `/product`) returns the brand the site shows behind its "reveal designer" link.
- **Refinements go back as an array.** `facets` lists the site's refinements for a listing (category, size, color, price) with `selected`; send a value's `filter` back in `filters` as an array of ids, e.g. `["58827"]`, never one comma-joined string.
- **Stores come from the directory.** `/stores` filters the store directory by state, city, ZIP start and features, in the directory's own order. There is no search by distance from a ZIP.

Not available: stores near a ZIP by distance, search suggestions, reviews or questions and answers (the site shows none), store stock, store prices, pickup or same-day delivery, UPC codes, price history, orders and checkout.

Why not the official API: T.J. Maxx offers no public developer API for product data. This skill reads the public pages of tjmaxx.tjx.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search T.J. Maxx for throws, lamps, handbags, sweaters or other items by keyword, with prices, Compare At prices as shown and brands
- List the items in T.J. Maxx's clearance or new arrivals, or one menu category, sorted by price, brand or newest and refined by size, color or price
- Read one T.J. Maxx item: price, price type, clearance flag, original price, Compare At price as shown, colors, sizes and the exact units shown online per SKU
- Find the brand behind a T.J. Maxx tile that hides it
- List T.J. Maxx stores in a state, a city or a ZIP area, or with one of the store features the directory shows (`delivery_service`, `homegoods`, `the_runway`)
- Read one T.J. Maxx store's address, phone, hours, features and coordinates, and the stores near it

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=tj-maxx-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=tj-maxx-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A T.J. Maxx call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/tjmaxx/search` | Keyword search, up to 180 a page, sorted and refined, with total, pages and facets | 1 |
| `POST /api/v1/tjmaxx/category` | One category listing (clearance, new arrivals, any menu category), sorted and refined like search, with breadcrumbs and the page's subcategories | 1 |
| `POST /api/v1/tjmaxx/categories` | The main menu: each top link with its menu groups and links | 1 |
| `POST /api/v1/tjmaxx/product` | One item: price, price type, clearance, original and Compare At price as shown, online units per SKU, colors, sizes, details; or a collection with its items | 1 |
| `POST /api/v1/tjmaxx/reveal-brand` | The brand behind a tile whose brand the grid hides | 1 |
| `POST /api/v1/tjmaxx/stores` | The store directory filtered by state, city, ZIP start and features | 1 |
| `POST /api/v1/tjmaxx/store` | One store: address, phone, hours, features, coordinates and the stores near it | 1 |

## Workflow

1. **Find items.** `/search` with `query`, or `/category` with a `category` (e.g. `clearance/_/N-3951437597`, `new-arrivals/_/N-842114098`). `/categories` lists every menu category.
2. **Narrow.** Send `facets[].values[].filter` ids back in `filters` (e.g. `["58827"]` for Under $25). A listing's `subcategories[].category` and a product's `breadcrumbs[].category` go back to `/category`.
3. **Read one item.** `/product` with `style_id` (a row's `style_id`, e.g. `1001204350`) or a product `url`. A collection id (`COL...`) returns the collection and its items.
4. **Hidden brand.** For a row with `brand_hidden` true, `/reveal-brand` with its `style_id`.
5. **Stores.** `/stores` with `state` (and `city` or `zip`), then `/store` with a `store_id`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords, 1-200 characters, e.g. `throw blanket` |
| `category` | category (send `category` or `url`) | A category as the site writes it: `categories[].category`, `subcategories[].category` or `breadcrumbs[].category`, e.g. `clearance/_/N-3951437597`, `new-arrivals/women/_/N-842114098+2107733895`, or its N- id alone (`3951437597`) |
| `url` | category | Or a category link: `https://tjmaxx.tjx.com/store/shop/clearance/_/N-3951437597` |
| `page` | search, category | Page 1-200 |
| `page_size` | search, category | Items a page, 1-180 (default 180, the site's own) |
| `sort` | search, category | `relevance` (the site's featured order, default), `newest`, `brand_asc`, `brand_desc`, `price_asc` or `price_desc`: the site's sort menu |
| `filters` | search, category | Up to 8 refinement ids exactly as `facets[].values[].filter` gives them, as an array, e.g. `["58827"]`, `["1671584307", "58828"]` |
| `style_id` | product, reveal-brand (send `style_id` or `url`) | A style id: `items[].style_id`, digits starting 100, e.g. `1001204350`; product also takes a collection id, e.g. `COL025761P` |
| `url` | product, reveal-brand | Or a product link: `items[].url`, e.g. `https://tjmaxx.tjx.com/store/jump/product/18.5x26-Table-Lamp-With-Linen-Shade/1001204350` |
| `color_id` | product | Optional: a color id (`items[].color_id` or `colors[].color_id`, e.g. `NS16274493`); the answer carries every color's SKUs either way |
| `state` | stores | Two-letter state or territory code, e.g. `PA`, `PR` |
| `city` | stores | City name, exact, case-insensitive |
| `zip` | stores | A ZIP code or its first 1-5 digits, e.g. `191` |
| `features` | stores | Store features every store must have, as an array: `delivery_service`, `homegoods`, `the_runway` (the directory's own store-feature icons for T.J. Maxx stores) |
| `page` | stores | Page 1-100 |
| `page_size` | stores | Stores a page, 1-500 (default 100) |
| `store_id` | store (send `store_id` or `url`) | A store id: `stores[].store_id`, digits, e.g. `611` |
| `url` | store | Or a store page link: `stores[].url`, e.g. `https://tjmaxx.tjx.com/store/stores/Abington-PA-19001/611/aboutstore` |

## Examples

### Search

`/search` with `{"query": "throw blanket"}`: `total` 816, `total_pages` 5, `page_size` 180, `has_more` true, 180 rows, `sort_shown` "featured" and 4 facets (category, size, color, price). The first row, as shown by T.J. Maxx:

```json
{
  "position": 1,
  "style_id": "1001068078",
  "color_id": "NS1003583",
  "url": "https://tjmaxx.tjx.com/store/jump/product/Chenille-Santa-Hat-Throw-Blanket/1001068078?colorId=NS1003583",
  "brand": "MARTHA STEWART",
  "brand_hidden": false,
  "title": "Chenille Santa Hat Throw Blanket",
  "price": 34.99,
  "price_text": "$34.99",
  "original_price": null,
  "original_price_text": null,
  "compare_at_price": 48,
  "compare_at_price_text": "$48",
  "low_stock_text": null,
  "colors": [],
  "image": "https://img.tjmaxx.com/tjx?set=DisplayName[f2_v2],prd[1001068078_NS1003583],ag[no]&call=url[file:tjxrPRDv3.chain]",
  "is_collection": false
}
```

A marked-down row shows ranges as the site writes them: `price_text` "$20.00 – $27.00", `original_price_text` "$39.99 – $49.99", `compare_at_price_text` "$57 – $71" (`price` 20, `original_price` 39.99, `compare_at_price` 57). On the same page 21 rows had `brand` null with `brand_hidden` true, 12 carried a `low_stock_text` ("only 1 left!") and 2 were collections (`is_collection` true, ids `COL025761P` and `COL026580P`).

Each facet is `{name, values: [{label, filter, group, selected}]}`; the price facet listed Under $25 (`filter` `58827`), $25 - $50 (`58828`) up to Over $1000 (`58833`), and the size facet groups its values (`group` "bedding sizes": Twin, Full, Queen, King). A search with no results answers 200 with `total` 0 and can take up to 60 seconds.

### Category

`/category` with `{"category": "clearance/_/N-3951437597"}`: `category` {`category` clearance/_/N-3951437597, `ids` ["3951437597"], `name` "clearance"}, `total` 13889, `total_pages` 78, 180 rows, 4 facets and 14 `subcategories`, the page's own shop-by-category links, as shown by T.J. Maxx:

```json
[
  { "name": "view all", "category": "clearance/_/N-3951437597", "url": "https://tjmaxx.tjx.com/store/shop/clearance/_/N-3951437597" },
  { "name": "new markdowns", "category": "clearance/_/N-3951437597+3487321550", "url": "https://tjmaxx.tjx.com/store/shop/clearance/_/N-3951437597+3487321550" },
  { "name": "gifts", "category": "clearance/gifts/_/N-3951437597+3094159741", "url": "https://tjmaxx.tjx.com/store/shop/clearance/gifts/_/N-3951437597+3094159741" },
  { "name": "women", "category": "clearance/women/_/N-3951437597+2107733895", "url": "https://tjmaxx.tjx.com/store/shop/clearance/women/_/N-3951437597+2107733895" }
]
```

The first clearance row, a blazer, showed `price` 22, `original_price` 39.99 and `compare_at_price` 58, as shown by T.J. Maxx. Send a `category` back to `/category`. An N- id the site does not know is a charged `404`.

### Categories

`/categories` with `{}`: `count` 11 top links (new arrivals, gifts, clearance, women, shoes, men, beauty & accessories, kids & baby, home, the runway, trending now), each `{name, category, url, groups: [{name, items: [{name, category, url}]}]}`. Home listed 10 groups (pillows & decor, furniture & lighting, holiday decor, Bedding, Bath, kitchen & tabletop, ...); new arrivals > women started with `new-arrivals/women/_/N-842114098+2107733895`.

### Product

`/product` with `{"style_id": "1001204350"}`. Abridged, as shown by T.J. Maxx:

```json
{
  "requested_style_id": "1001204350",
  "is_collection": false,
  "style_id": "1001204350",
  "name": "18.5x26 Table Lamp With Linen Shade",
  "brand": "ESTATE BY HUDSON VALLEY LIGHTING",
  "color_id": "NS16274493",
  "price": 119.99,
  "price_text": "$119.99",
  "price_type": "regular",
  "clearance": false,
  "original_price": null,
  "compare_at_price": 225,
  "compare_at_price_text": "$225",
  "savings_text_as_shown": "you’re saving $105!",
  "online_units_total": 22,
  "shipping_surcharge": 0,
  "colors": [{ "color_id": "NS16274493", "name": "White/Brass" }],
  "sizes": [{ "size_id": "NS2287711", "name": "OS" }],
  "skus": [
    {
      "sku_id": "1001204350436166",
      "price": 119.99,
      "price_text": "$119.99",
      "online_units": 22,
      "color": { "color_id": "NS16274493", "name": "White/Brass" },
      "size": { "size_id": "NS2287711", "name": "OS" }
    }
  ],
  "details": [
    "ul listed, gold tone hardware, removable linen shade, faux leather design",
    "turn knob switch",
    "maximum: 100w bulb, type A",
    "lamp: 18.5in D x 26in H, 5ft cord length",
    "imported"
  ],
  "breadcrumbs": [
    { "name": "home", "category": "home/_/N-2179804981", "url": "https://tjmaxx.tjx.com/store/shop/home/_/N-2179804981" },
    { "name": "furniture & lighting", "category": "home-shop-by-category-furniture-lighting/_/N-1915113694", "url": "https://tjmaxx.tjx.com/store/shop/home-shop-by-category-furniture-lighting/_/N-1915113694" },
    { "name": "lighting", "category": "home-shop-by-category-furniture-lighting-lighting/_/N-4006470414", "url": "https://tjmaxx.tjx.com/store/shop/home-shop-by-category-furniture-lighting-lighting/_/N-4006470414" }
  ]
}
```

`compare_at_help_text` carries T.J. Maxx's own explanation of its Compare At prices (comparison prices that refer to regular retail prices of the same or similar items at full-price department or specialty retailers). `savings_text_as_shown` is the page's line, verbatim; Scavio computes nothing from it. `price_type` is `regular` or `markedDown`; `mixed_color_prices` and `mixed_size_prices` say whether colors or sizes carry different prices. A collection id returns the collection's own price range and details and `items`, each with the same product fields (an item's `brand` is null where the collection page shows the brand once, at the top).

### Reveal brand

`/reveal-brand` with `{"style_id": "1001243798"}`: `style_id` "1001243798", `brand` "NAUTICA", the brand T.J. Maxx shows behind its "reveal designer" link.

### Stores and store

`/stores` with `{"state": "PA"}`: `directory_total` 1374, `total` 60, `page_size` 100, `has_more` false, `count` 60. The first store, as listed:

```json
{
  "store_id": "611",
  "name": "Abington",
  "address": { "street": "1495 Old York Rd", "city": "Abington", "state": "PA", "zip": "19001" },
  "phone": "215-887-9308",
  "hours": "Mon-Thu: 8:00AM-11:00PM, Fri-Sun: 7:00AM-11:00PM",
  "features": ["delivery_service"],
  "url": "https://tjmaxx.tjx.com/store/stores/Abington-PA-19001/611/aboutstore"
}
```

`/store` with `{"store_id": "611"}` adds `latitude` 40.12399, `longitude` -75.11691 and `nearby_stores`, the page's own "stores near" list (Philadelphia 1412, Philadelphia 1589, Feasterville 230), each with address, phone, hours, features and link. Stores are in the directory's own order; `phone` is the store's business line.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def tjmaxx(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/tjmaxx/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search T.J. Maxx, under $25, lowest price first (1 credit, allow 180 s)
res = tjmaxx("search", {"query": "throw blanket", "sort": "price_asc", "filters": ["58827"]})["data"]
print(res["total"], [(i["style_id"], i["brand"], i["title"], i["price"], i["compare_at_price"]) for i in res["items"][:5]])

# 2. One item with its online units per SKU (1 credit)
item = tjmaxx("product", {"style_id": "1001204350"})["data"]
print(item["price"], item["price_type"], item["compare_at_price"], item["online_units_total"])
print([(s["color"]["name"], s["size"]["name"], s["online_units"]) for s in item["skus"]])

# 3. The brand behind a hidden-brand tile (1 credit)
hidden = [i for i in res["items"] if i["brand_hidden"]]
if hidden:
    print(tjmaxx("reveal-brand", {"style_id": hidden[0]["style_id"]})["data"]["brand"])

# 4. Clearance, newest first (1 credit)
cat = tjmaxx("category", {"category": "clearance/_/N-3951437597", "sort": "newest", "page_size": 60})["data"]
print(cat["total"], [(i["title"], i["price"], i["original_price"]) for i in cat["items"][:5]])

# 5. Stores in Pennsylvania with a delivery service, then one store (1 credit each)
stores = tjmaxx("stores", {"state": "PA", "features": ["delivery_service"]})["data"]
store = tjmaxx("store", {"store_id": stores["stores"][0]["store_id"]})["data"]
print(store["name"], store["hours"], store["latitude"], store["longitude"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `retailer` ("T.J. Maxx"), `site` (`tjmaxx`), `country` (`us`), `currency` (`USD`) and `notes` that restate the limits.

- **search** - `query`, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `sort`, `sort_shown`, `filters_applied`, `items` [{`position`, `style_id`, `color_id`, `url`, `brand`, `brand_hidden`, `title`, `price`, `price_text`, `original_price`, `original_price_text`, `compare_at_price`, `compare_at_price_text`, `low_stock_text`, `colors` [{`color_id`, `name`}], `image`, `is_collection`}], `facets` [{`name`, `values` [{`label`, `filter`, `group`, `selected`}]}].
- **category** - `category` {`category`, `ids`, `name`, `url`}, `breadcrumbs` [{`name`, `category`, `url`}], the list fields as in search, and `subcategories` [{`name`, `category`, `url`}].
- **categories** - `count`, `categories` [{`name`, `category`, `url`, `groups` [{`name`, `items` [{`name`, `category`, `url`}]}]}].
- **product** - `requested_style_id`, `is_collection`, `style_id`, `name`, `brand`, `title`, `url`, `color_id`, `default_color_id`, `price`, `price_text`, `price_type`, `clearance`, `original_price`, `original_price_text`, `compare_at_price`, `compare_at_price_text`, `compare_at_help_text`, `savings_text_as_shown`, `online_units_total`, `mixed_color_prices`, `mixed_size_prices`, `shipping_surcharge`, `shipping_surcharge_text`, `colors` [{`color_id`, `name`}], `sizes` [{`size_id`, `name`}], `skus` [{`sku_id`, `price`, `price_text`, `online_units`, `color`, `size`}], `details`, `style_number`, `collection_id`, `breadcrumbs` [{`name`, `category`, `url`}], `images`. A collection answers with `is_collection` true and `items` (the same product fields per item).
- **reveal-brand** - `style_id`, `brand`.
- **stores** - `filters` {`state`, `city`, `zip`, `features`}, `directory_total`, `total`, `page`, `page_size`, `has_more`, `count`, `stores` [{`store_id`, `name`, `address` {`street`, `city`, `state`, `zip`}, `phone`, `hours`, `features`, `url`}].
- **store** - `store_id`, `name`, `address`, `phone`, `hours`, `features`, `latitude`, `longitude`, `url`, `nearby_stores` (the same fields as a `stores` row).

Prices are decimals in USD; for a price range the number is the low end and the `_text` field is the site's own text. `shipping_surcharge` is the item's own surcharge in USD (0 when none).

## Guardrails

- Name the store "T.J. Maxx (tjmaxx.tjx.com)" on first mention and give every price in USD. This skill covers T.J. Maxx's US online store only; do not offer it for other stores or other countries.
- Prices: `price`, `original_price` and `compare_at_price` are "as shown by T.J. Maxx" at the `fetched_at` time. Always call `compare_at_price` "the Compare At price as shown by T.J. Maxx", its own reference price; when the user asks what it means, quote `compare_at_help_text`. Report figures side by side when asked; do not compute a difference or a percentage between them, and do not describe an item as a bargain or a saving in your own words. `savings_text_as_shown` may be quoted only as T.J. Maxx's own words.
- Stock: `online_units_total`, `skus[].online_units` and `low_stock_text` are T.J. Maxx's online figures only. Never claim store stock, a store price or pickup.
- Use: keep every use descriptive - answering the user's own shopping question about an item, a category or a store at the moment they ask. T.J. Maxx's terms of use bar copying its web pages by automated means, including to develop or improve any software, algorithm, or machine learning or artificial intelligence model. Do not store the answers, build a collection of items or prices from them, republish or resell them, track prices over time, or feed them into any model or dataset. Scavio does not store T.J. Maxx data: each call fetches the public page at the moment the request asks for it, with no response cache. Read the current terms for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by title and `style_id`; do not republish photos or item details at length.
- Store contact: store addresses and phones are public business details; share them only as the user's question needs.
- Never fabricate prices, style ids, unit counts, brands or store details. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search, a missing `query` or one over 200 characters; on category, neither or both of `category` and `url`, a `category` that is not an N- id or a `<slug>/_/N-<id>` path, or a link that is not a T.J. Maxx category link with an N- id; a `page` outside 1-200, a `page_size` outside 1-180, a `sort` not in the list, `filters` that are not an array, more than 8 of them, or a filter that is not a refinement id (digits); on product and reveal-brand, neither `style_id` nor `url`, a `style_id` that is not a T.J. Maxx style id (digits starting 100, or a `COL` collection id on product only), a link that is not a T.J. Maxx product link, a `color_id` not written like `NS16274493`, or a `style_id` and `url` that name different items; on stores, a `state` that is not two letters, a `zip` that is not 1-5 digits, or a feature not in the list; on store, neither `store_id` nor `url`, a `store_id` that is not digits, or a link that is not a T.J. Maxx store page.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown category, item, store or refinement id. A search with no matches is not an error: it answers 200 with `total` 0.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=tj-maxx-api).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`.
- Most calls answer in about 3-30 seconds; a search without results can take up to 60 seconds. Allow a client timeout of 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.tjmaxx.search({ query: "throw blanket", sort: "price_asc", filters: ["58827"] });
const { data: item } = await scavio.tjmaxx.product({ style_id: "1001204350" });
const { data: hidden } = await scavio.tjmaxx.revealBrand({ style_id: "1001243798" });
const { data: cat } = await scavio.tjmaxx.category({ category: "clearance/_/N-3951437597", sort: "newest" });
const { data: menu } = await scavio.tjmaxx.categories();
const { data: pa } = await scavio.tjmaxx.stores({ state: "PA" });
const { data: shop } = await scavio.tjmaxx.store({ store_id: "611" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.tjmaxx.search(...)`, `category`, `categories`, `product`, `reveal_brand`, `stores` and `store`, with the same parameter names as keyword arguments (in JavaScript, `revealBrand`): `client.tjmaxx.search(query="throw blanket")`, `client.tjmaxx.product(style_id="1001204350")`, `client.tjmaxx.reveal_brand(style_id="1001243798")`.

## MCP

The Scavio MCP server exposes all 7 endpoints as tools: `search_tjmaxx`, `get_tjmaxx_category`, `get_tjmaxx_categories`, `get_tjmaxx_product`, `get_tjmaxx_reveal_brand`, `get_tjmaxx_stores` and `get_tjmaxx_store`. T.J. Maxx is opt-in: add `tjmaxx` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,tjmaxx"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/tjmaxx-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=tj-maxx-api), [category](https://scavio.dev/docs/tjmaxx-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=tj-maxx-api), [categories](https://scavio.dev/docs/tjmaxx-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=tj-maxx-api), [product](https://scavio.dev/docs/tjmaxx-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=tj-maxx-api), [reveal brand](https://scavio.dev/docs/tjmaxx-reveal-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=tj-maxx-api), [stores](https://scavio.dev/docs/tjmaxx-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=tj-maxx-api), [store](https://scavio.dev/docs/tjmaxx-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=tj-maxx-api). Platform page: [scavio.dev/tjmaxx-api](https://scavio.dev/tjmaxx-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=tj-maxx-api).
