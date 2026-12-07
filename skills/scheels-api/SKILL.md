---
name: scheels-api
description: Scheels API for Scheels (scheels.com, one US store; USD) - what an item costs at Scheels and how many units of each size and color the site itself shows at each Scheels store and online, as shown by Scheels - the price of every variant with the list price the site gives before a sale, the site's own on sale flag, the site's EXACT online units and online in-stock flag, and per variant the site's EXACT units, in-stock flag and low-stock flag at each Scheels store (filter by store number, state or the stores nearest a US ZIP code), with SKU, UPC, color, size and width (on 2026-12-07 the Men's Carhartt Washed Duck Insulated Active Jacket, product 35481-104050, showed USD 129.99 to 139.99 in 24 variants, and the Carhartt Brown 2XLarge, SKU 19277618041, read 3,934 units online, 12 at the Fargo store and 3 at Grand Forks) plus specifications, features, the states the site does not ship to and the site's own ships-from-vendor flag; keyword search, category pages (optionally one brand within a category) and brand pages, the FIRST 24 items only in the site's four sorts (most popular, newest, price low to high, price high to low) with the site's own On Sale refinement, total count, price ranges, regular prices, rating, review count and badge; every Scheels store by state or nearest a ZIP code with address, published phone and weekly hours; a product's review rollup with rating dimensions and up to 63 reviews and comments from one visit; the site's own search box suggestions. 8 endpoints, 1 credit each. US store only, page 1 only, no facet filters beyond sort and on sale, no reviewer names, no review paging, no product questions and answers.
version: 1.0.0
tags: scheels, scheels-com, scheels-api, scheels-store-stock, scheels-stock-checker, scheels-inventory, scheels-prices, scheels-sale, scheels-search, scheels-brands, scheels-categories, scheels-stores, scheels-store-locator, scheels-store-hours, scheels-reviews, scheels-search-suggestions, sporting-goods, outdoor-gear, hunting, fishing, camping, apparel, footwear, coolers, drinkware, store-stock, store-inventory, store-locator, product-search, product-data, product-reviews, upc, us-retail, usd, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/scheels-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=scheels-api
---

# Scheels API - Store Stock Units per Store, Prices, Search, Reviews

Read Scheels (scheels.com), the US sporting goods and outdoor store: keyword search, category pages, brand pages, one product with every variant, the site's own units of each variant at each Scheels store, every Scheels store, a product's reviews, and the site's search box suggestions. All 8 endpoints return structured JSON and cost 1 credit each.

This skill covers the one US store, in USD (`country` accepts `us` only). Scavio is not affiliated with or endorsed by Scheels; this skill reads the public pages of the store on request.

**The job this skill is for: what an item costs at Scheels, and how many units of a size or color the site itself shows at each Scheels store and online, as shown by Scheels.** Grid rows carry `product_id`, `sku`, `name`, `brand`, `min_price`, `max_price`, `min_regular_price`, `max_regular_price`, the site's `on_sale` and `promotional_sale` flags, `rating`, `review_count`, `badge` and the row's `variants`. `/product` adds every variant with its `sku`, `upc`, `color`, `size`, `width`, `price`, `list_price`, `in_stock` and the site's exact `online_units`. `/store-stock` returns, per variant, the site's exact `units` with its `in_stock` and `low_stock` flags at each Scheels store, filtered by store number, state or the stores nearest a US ZIP code.

Six limits shape every answer, so say them plainly:
- **Prices are as shown by Scheels.** On a grid row, `min_price` / `max_price` are the lowest and highest variant prices the site shows today and `min_regular_price` / `max_regular_price` the regular prices it shows next to them. On a product, each variant's `price` is the price shown and `list_price` the price the site gives before a sale (equal when the variant is not on sale). Scavio computes no saving and no percentage.
- **Units are the site's own figures.** `online_units` and each store's `units` are Scheels' own exact figures as the product page gives them; `in_stock` and `low_stock` are the site's own flags. When the site lists a store as low on a variant without a figure, `units` is null. A store the site lists neither way is not in that variant's `stores`. Scavio derives nothing from them and totals nothing.
- **Stores and other channels are kept apart.** A variant's `stores` are Scheels stores only. `other_channels` are the site's other stock channels for the variant (for example a banquet table, Scheels Hardware or Canada availability; `channel` is null when the site gives no name): they are never stores and never counted as stores. An item the site ships from the brand (`ships_from_vendor` true) can have no store rows at all.
- **Grids are the first 24 items only.** Search, category and brand pages return the first 24 items in the site's order for the chosen sort; the site loads further items as a shopper scrolls, and that is not offered. `page` accepts `1` only. `total` is the site's own count and `has_more` says whether it is above the items returned. To reach other items, change the `sort`, send `on_sale`, or narrow by category or brand. The site's other filters (size, color, price band and so on) are not offered.
- **Reviews are one visit's worth.** `/reviews` returns the review rollup and the reviews the product page shows in one visit: its first 3, then 20 more for each of up to 3 presses of Show More, so up to 63 when the product has that many, in the site's own order. Later reviews are not offered. Reviewer and commenter names, ids and profiles are never returned, and neither is the review widget's AI-written summary.
- **Some endpoints are slow and less steady.** Search, category, brand, reviews and suggestions can take from a few seconds to over a minute; some calls fail at the source even after Scavio's one retry and answer an unbilled `502`. Product, store stock and stores usually answer in a few seconds.

Not available: other countries, later grid pages, the site's other filters, product questions and answers, review paging, price history, orders, carts and checkout.

Why not the official API: Scheels offers no public developer API for product or store data. This skill reads the public pages of scheels.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Scheels by keyword with price ranges, regular prices, ratings and the site's own on sale flags and badges
- Browse a Scheels category page (e.g. running-shoes, fishing-reels, drinkware) or one brand within it, or a brand page (e.g. YETI, Carhartt, The North Face), sorted by most popular, newest or price, optionally on sale items only
- Read one Scheels product: specifications, features, the states the site does not ship to, and every variant with its SKU, UPC, color, size, price, list price and the site's online units
- Check how many units of a size or color the site shows at a Scheels store, at the Scheels stores in a state, or at the Scheels stores nearest a US ZIP code
- Find Scheels stores by state or nearest a ZIP code, with address, published phone, weekly hours and pickup flags
- Read a Scheels product's review rollup, rating dimensions and reviews
- See what the Scheels search box suggests for a few letters

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=scheels-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=scheels-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Scheels call costs 1 credit, so 50 credits cover up to 50 calls.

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
| `POST /api/v1/scheels/search` | Keyword search: the first 24 items in one of the site's four sorts, optionally on sale only, with the site's total | 1 |
| `POST /api/v1/scheels/category` | The first 24 items of one category page by slug or link, optionally one brand within it, with the same controls | 1 |
| `POST /api/v1/scheels/brand` | The first 24 items of one brand page, across the store or within one category, with the same controls | 1 |
| `POST /api/v1/scheels/product` | One product by product id, variant SKU or link: specifications, features, shipping flags, and every variant with SKU, UPC, color, size, price, list price and the site's online units | 1 |
| `POST /api/v1/scheels/store-stock` | The site's own units of each variant at each Scheels store, filtered by SKU, store number, state or the stores nearest a US ZIP code | 1 |
| `POST /api/v1/scheels/stores` | Every Scheels store, by state or nearest first from a US ZIP code: address, published phone, time zone, weekly hours and the site's pickup flags | 1 |
| `POST /api/v1/scheels/reviews` | A product's review rollup, rating dimensions and up to 63 reviews and the buyer comments from one visit | 1 |
| `POST /api/v1/scheels/suggestions` | The searches and products the site's search box suggests for a few letters | 1 |

## Workflow

1. **Find the item.** `/search` with `query`, `/category` with a `slug` (e.g. `fishing-reels`), or `/brand` with a `brand` (e.g. `YETI`). `/suggestions` gives the site's own search terms for a few letters.
2. **Read one product.** `/product` with a row's `product_id` (e.g. `35481-104050`) or a variant's `sku` (e.g. `19277618041`).
3. **Find a store.** `/stores` with a `state` or a US `zip`, for each store's `store_number`.
4. **Check units at stores.** `/store-stock` with the `product_id` (or one `sku`) and a `zip`, a `state` or one or more `store` numbers; add `sku` values to narrow to the sizes asked about.
5. **Read reviews.** `/reviews` with the product's `product_id`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords, 1-100 characters, e.g. `yeti cooler` |
| `slug` | category (send `slug` or `url`) | A category page's slug as the site links it (`/c/<slug>`), e.g. `running-shoes`, `fishing-reels`, `drinkware`, `flash-sale` |
| `url` | category | Or a Scheels category link (`https://www.scheels.com/c/<slug>`, optionally `/b/<brand>` and a trailing `/sale`). Its brand, on sale part and sort are kept unless you send your own; other refinements in the path are refused |
| `brand` | category (with `slug` only) | Only this brand in the category, as the site shows the brand name, e.g. `HOKA` |
| `brand` | brand (required) | A brand name as the site shows it, e.g. `YETI`, `Carhartt`, `The North Face` (the answer gives it in lower case, as the site's links write it) |
| `category` | brand | Optional category slug, e.g. `drinkware`: the brand within that category (default: across the store, `slug` `all`) |
| `sort` | search, category, brand | `most_popular` (default), `newest`, `price_asc` or `price_desc` (the site's four sorts) |
| `on_sale` | search, category, brand | `true`: only the items the site flags as on sale (the site's own On Sale refinement) |
| `page` | search, category, brand | `1` only (the first 24 items of the grid are offered) |
| `product_id` | product, store-stock, reviews (send one of `product_id`, `sku`, `url`) | The product id as the site writes it, `items[].product_id` of a grid, e.g. `"35481-104050"` |
| `sku` | product, reviews | Or a variant's SKU, digits only, `variants[].sku` of product or `items[].sku` of a grid, e.g. `"19277618041"`: that variant is marked `requested` |
| `url` | product, store-stock, reviews | Or a Scheels product link (`https://www.scheels.com/p/<product id or SKU>`) |
| `sku` | store-stock | Alone, one SKU names the product and shows that variant. With `product_id` or `url`, one SKU or an array of up to 50 SKUs to show (default: every variant) |
| `store` | store-stock | Only these Scheels stores: one store number or an array of up to 50, `stores[].store_number` of stores, e.g. `"064"` (`64` and `064` are the same store) |
| `state` | store-stock | Only stores in this state, a 2-letter code as the store's stock record gives it, e.g. `ND` |
| `zip` | store-stock | Only the stores nearest this 5-digit US ZIP code, nearest first, e.g. `"58103"` |
| `max_stores` | store-stock | With `zip` only: how many of the nearest stores, 1-50 (default 5) |
| `in_stock_only` | store-stock | `true`: only stores with units in stock |
| `state` | stores | Only stores in this state, a 2-letter code, e.g. `ND` |
| `zip` | stores | A 5-digit US ZIP code: stores nearest first, with their distance |
| `query` | suggestions (required) | The letters typed into the site's search box, 2-50 characters, e.g. `yet` |
| `country` | every endpoint | Optional, `us` only (the default) |

Send product ids, SKUs, store numbers and ZIP codes as strings. `/stores` with no `state` or `zip` lists every store.

## Examples

### Search

`/search` with `{"query": "yeti cooler", "sort": "price_asc"}`: `total` 159, `page_size` 24, `count` 24, `has_more` true. The first row, as shown by Scheels:

```json
{
  "product_id": "14394-8170",
  "sku": "88883001455",
  "name": "YETI Replacement MagSlider",
  "brand": "YETI",
  "min_price": 3,
  "max_price": 3,
  "min_regular_price": 3,
  "max_regular_price": 3,
  "on_sale": false,
  "promotional_sale": false,
  "rating": 4.5,
  "review_count": 473,
  "category": "drinkware-lids",
  "badge": null,
  "colors": ["Black"],
  "variants": [{ "sku": "88883001455", "color": "Black", "in_stock": true, "on_sale": false }]
}
```

(Abridged: rows also carry `url`.) `sorts` lists the site's four sorts with their labels and which one is selected.

### Category

`/category` with `{"slug": "fishing-reels", "on_sale": true, "sort": "price_asc"}`: `url` the site's on sale page of the category, `total` 27, `count` 24, `has_more` true. The first row, abridged, as shown by Scheels:

```json
{ "product_id": "8950-VENGTACTSP", "sku": "03628273327", "name": "Abu Garcia Vengeance Tactical Spinning Reel", "brand": "Abu Garcia", "min_price": 19.99, "max_price": 19.99, "min_regular_price": 39.99, "max_regular_price": 39.99, "on_sale": true, "promotional_sale": false, "rating": 4.8, "review_count": 4, "category": "fishing-spinning-reels" }
```

The 27 items are more than 24, so the last 3 are not in this answer: another sort reaches them. One brand within a category: `{"slug": "running-shoes", "brand": "HOKA"}`. A slug without a page is a charged `404`; a category the site has moved answers a charged `404` naming its new address (ask that slug instead).

### Brand

`/brand` with `{"brand": "YETI", "category": "drinkware"}`: `slug` "drinkware", `brand` "yeti", `total` 232, `count` 24, `has_more` true. The first row, abridged:

```json
{
  "product_id": "14394-21070060018",
  "name": "YETI Rambler with Magslider Lid 20 oz. Tumbler",
  "brand": "YETI",
  "min_price": 24.5,
  "max_price": 40,
  "min_regular_price": 35,
  "max_regular_price": 40,
  "on_sale": true,
  "promotional_sale": true,
  "rating": 4.6,
  "review_count": 2288,
  "category": "tumblers",
  "badge": "Best Seller"
}
```

The row lists 23 colors and 23 `variants`, each with its own `sku` and the site's `in_stock` and `on_sale` flags. Without `category` the brand page covers the whole store. A brand without a page is a charged `404`.

### Product

`/product` with `{"sku": "19277618041"}`. Abridged, as shown by Scheels:

```json
{
  "requested": "19277618041",
  "product_id": "35481-104050",
  "name": "Men's Carhartt Washed Duck Insulated Active Jacket",
  "brand": "Carhartt",
  "category": "Jackets & Coats",
  "gender": ["Men"],
  "age_group": ["Adult"],
  "min_price": 129.99,
  "max_price": 139.99,
  "on_sale": false,
  "restricted_states": [],
  "ships_from_vendor": false,
  "not_returnable": false,
  "specifications": ["Exterior Fabric: 100% ringspun washed cotton duck", "Interior Fabric: Quilted nylon", "Warmth Rating Earned: Level 3 (Warmest)"],
  "variants": [
    { "sku": "19277618041", "upc": "192776180410", "color": "Carhartt Brown", "size": "2XLarge", "width": null, "price": 129.99, "list_price": 129.99, "on_sale": false, "in_stock": true, "online_units": 3934, "coming_soon": false, "badge": null, "requested": true },
    { "sku": "19277618044", "upc": "192776180441", "color": "Carhartt Brown", "size": "3XLarge", "width": null, "price": 139.99, "list_price": 139.99, "on_sale": false, "in_stock": true, "online_units": 90, "coming_soon": false, "badge": null, "requested": false }
  ]
}
```

The sample has 24 variants in 5 colors. `online_units` is the site's own exact online figure for the variant (a variant can read 0). Each variant also carries `options` (the site's own option names and values), `release_date`, `url` and `image`; the product also carries `features`, `max_order_quantity`, `hsa_fsa_eligible`, `prop65_warning`, `vendor_ship_days`, `signature_required`, `social_proof`, `callout` and `connected_products`. A SKU picks out its variant as `requested`. An unknown id or SKU is a charged `404`.

### Store stock

`/store-stock` with `{"product_id": "35481-104050", "zip": "58103", "max_stores": 3}`: `count` 24 variants; `stores` lists the 3 stores nearest ZIP 58103 (Fargo Scheels "064" at 2.1 mi, Moorhead Scheels "020" in MN at 2.7 mi, Grand Forks Scheels "084" at 73.5 mi). The first two variants, as the site gives them:

```json
[
  {
    "sku": "19277618041",
    "color": "Carhartt Brown",
    "size": "2XLarge",
    "price": 129.99,
    "online_in_stock": true,
    "online_units": 3934,
    "store_count": 2,
    "stores": [
      { "store_number": "064", "name": "Fargo Scheels", "state": "ND", "units": 12, "in_stock": true, "low_stock": false, "distance_miles": 2.1 },
      { "store_number": "084", "name": "Grand Forks Scheels", "state": "ND", "units": 3, "in_stock": true, "low_stock": false, "distance_miles": 73.5 }
    ],
    "other_channels": []
  },
  {
    "sku": "19277618044",
    "color": "Carhartt Brown",
    "size": "3XLarge",
    "price": 139.99,
    "online_in_stock": true,
    "online_units": 90,
    "store_count": 2,
    "stores": [
      { "store_number": "064", "name": "Fargo Scheels", "state": "ND", "units": 2, "in_stock": true, "low_stock": false, "distance_miles": 2.1 },
      { "store_number": "084", "name": "Grand Forks Scheels", "state": "ND", "units": null, "in_stock": null, "low_stock": true, "distance_miles": 73.5 }
    ],
    "other_channels": []
  }
]
```

(Each variant also carries `upc` and `width`.) Moorhead is not in either variant's `stores`: the site lists it neither way for them. Grand Forks on the 3XLarge is listed as low without a figure, so `units` is null. One size at one store: `{"sku": "19277618041", "store": "064"}`. Some sizes in one state, stores with units only: `{"product_id": "35481-104050", "sku": ["19277618041", "19277618104"], "state": "ND", "in_stock_only": true}`. Every call is 1 credit, whatever it filters. A store number the site does not list, or a SKU the product does not list, is named in `notes`. `distance_miles` is the straight-line distance from the ZIP code's center to the store, computed by Scavio. `state` is as the store's stock record gives it: Wichita's record reads `WI` there (its record in `/stores` reads `KS`), returned as shown.

### Stores

`/stores` with `{"state": "ND"}`: `count` 4 (Bismarck, Grand Forks, Minot, Fargo). The first store, abridged:

```json
{
  "store_number": "072",
  "name": "Bismarck",
  "address": "800 Kirkwood Mall",
  "city": "Bismarck",
  "state": "ND",
  "postal_code": "58504",
  "phone": "1-701-255-7255",
  "curbside_phone": "1-701-255-7255",
  "timezone": "US/Central",
  "hours": [{ "day": "monday", "opens": "9:30 AM", "closes": "9:00 PM", "closed": false }],
  "coming_soon": false,
  "closed": false,
  "pickup_available": true,
  "ship_to_store_available": true,
  "same_day_available": null
}
```

`hours` lists the whole week. Each store also carries `address2`, `latitude`, `longitude`, `coming_soon_message`, `pickup_location` and `temporary_pickup` (the site's own pickup notes); with a `zip`, stores come nearest first with `distance_miles`.

### Reviews

`/reviews` with `{"product_id": "35481-104050"}`: `rating` 4.6, `review_count` 1530, `incentivized_count` 209, `comment_count` 222, `count` 63 reviews and 9 comments. The rollup, abridged:

```json
{
  "review_product_id": "35481-104050",
  "rating": 4.6,
  "review_count": 1530,
  "rating_breakdown": [{ "rating": 1, "count": 53 }, { "rating": 2, "count": 43 }, { "rating": 3, "count": 59 }, { "rating": 4, "count": 114 }, { "rating": 5, "count": 1261 }],
  "dimensions": [
    { "name": "Sizing", "average": 1.14, "values": [{ "label": "Runs Small", "count": 0 }, { "label": "True to Size", "count": 6 }, { "label": "Runs Large", "count": 1 }] }
  ]
}
```

One review, as shown:

```json
{ "review_id": 9410641, "rating": 5, "title": null, "text": "Good quality and price", "created_at": "2026-11-29T12:15:45.000Z", "purchase_date": "Nov 27, 2026", "recommended": false, "incentivized": false, "staff_review": false, "helpful_votes": 0, "not_helpful_votes": 0, "dimensions": [{ "name": "Sizing", "value": 1, "value_label": "True to Size" }], "photo_count": 0 }
```

`comments` are the short buyer comments the page shows, `[{text, created_at}]`. The rollup is filed under `review_product_id`, the product's style, so it can cover every color. `question_count` and `answer_count` are the widget's own counts; the questions and answers themselves are not returned.

### Suggestions

`/suggestions` with `{"query": "yet"}`: `suggestions` ["yeti", "yeti cooler", "yeti rambler", "yeti tumbler", "yeti camino"] in the site's own order, and 4 `products` with the same fields as grid rows (send a `sku` to `/product`).

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def scheels(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/scheels/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search, lowest price first (1 credit, allow 180 s)
res = scheels("search", {"query": "yeti cooler", "sort": "price_asc"})["data"]
print(res["total"], [(i["product_id"], i["name"], i["min_price"], i["max_price"]) for i in res["items"][:5]])

# 2. A category's on sale items (1 credit, allow 180 s)
cat = scheels("category", {"slug": "fishing-reels", "on_sale": True})["data"]
print(cat["total"], [(i["name"], i["min_price"], i["min_regular_price"]) for i in cat["items"][:5]])

# 3. One product with every variant and the site's online units (1 credit)
item = scheels("product", {"product_id": "35481-104050"})["data"]
print(item["name"], [(v["sku"], v["color"], v["size"], v["price"], v["online_units"]) for v in item["variants"]])

# 4. Units of one size at the 3 stores nearest a ZIP code (1 credit)
stock = scheels("store-stock", {"sku": "19277618041", "zip": "58103", "max_stores": 3})["data"]
for v in stock["variants"]:
    print(v["sku"], v["size"], [(s["name"], s["units"], s["low_stock"]) for s in v["stores"]])

# 5. The review rollup and up to 63 reviews (1 credit, allow 180 s)
rev = scheels("reviews", {"product_id": "35481-104050"})["data"]
print(rev["rating"], rev["review_count"], [(r["rating"], r["text"]) for r in rev["reviews"][:5]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Scheels"), `country`, `currency` (`USD`) and `notes` that restate the limits.

- **search** - `query`, `sort`, `on_sale`, `page`, `page_size` (24), `total`, `has_more`, `count`, `items` [{`product_id`, `sku`, `name`, `brand`, `url`, `min_price`, `max_price`, `min_regular_price`, `max_regular_price`, `on_sale`, `promotional_sale`, `rating`, `review_count`, `category`, `badge`, `colors`, `variants` [{`sku`, `color`, `in_stock`, `on_sale`}]}], `sorts` [{`sort`, `label`, `selected`}].
- **category** - `slug`, `brand`, `url`, and the same grid fields as search.
- **brand** - `slug` (`all` across the store), `brand`, `url`, and the same grid fields as search.
- **product** - `requested`, `product_id`, `name`, `brand`, `url`, `category`, `gender`, `age_group`, `min_price`, `max_price`, `on_sale`, `max_order_quantity`, `hsa_fsa_eligible`, `prop65_warning`, `restricted_states`, `ships_from_vendor`, `vendor_ship_days`, `signature_required`, `not_returnable`, `social_proof`, `callout`, `specifications`, `features`, `connected_products`, `variants` [{`sku`, `upc`, `color`, `size`, `width`, `options` [{`name`, `value`}], `price`, `list_price`, `on_sale`, `in_stock`, `online_units`, `coming_soon`, `release_date`, `badge`, `url`, `image`, `requested`}].
- **store-stock** - `requested`, `product_id`, `name`, `brand`, `url`, `ships_from_vendor`, `zip`, `count`, `variants` [{`sku`, `upc`, `color`, `size`, `width`, `price`, `online_in_stock`, `online_units`, `store_count`, `stores` [{`store_number`, `name`, `state`, `units`, `in_stock`, `low_stock`, `distance_miles`}], `other_channels` [{`channel`, `units`, `in_stock`, `low_stock`}]}], `stores` [{`store_number`, `name`, `state`, `latitude`, `longitude`, `distance_miles`}].
- **stores** - `state`, `zip`, `count`, `stores` [{`store_number`, `name`, `address`, `address2`, `city`, `state`, `postal_code`, `latitude`, `longitude`, `phone`, `curbside_phone`, `timezone`, `hours` [{`day`, `opens`, `closes`, `closed`}], `coming_soon`, `coming_soon_message`, `closed`, `pickup_available`, `ship_to_store_available`, `same_day_available`, `pickup_location`, `temporary_pickup`, `distance_miles`}].
- **reviews** - `requested`, `review_product_id`, `rating`, `review_count`, `rating_breakdown` [{`rating`, `count`}], `dimensions` [{`name`, `average`, `values` [{`label`, `count`}]}], `incentivized_count`, `question_count`, `answer_count`, `comment_count`, `count`, `reviews` [{`review_id`, `rating`, `title`, `text`, `created_at`, `purchase_date`, `recommended`, `incentivized`, `staff_review`, `helpful_votes`, `not_helpful_votes`, `dimensions` [{`name`, `value`, `value_label`}], `photo_count`}], `comments` [{`text`, `created_at`}].
- **suggestions** - `query`, `count`, `suggestions`, `products` [the same fields as grid rows].

Prices are decimals in USD. `distance_miles` appears only when a `zip` is sent. `store_count` is the number of stores in the variant's `stores`.

## Guardrails

- Name the store "Scheels (scheels.com)" on first mention and give every price in USD. This skill covers the one US store; do not offer it for other countries or other retailers. Never call it an official or Scheels API, and never suggest that Scheels is involved: Scavio is not affiliated with or endorsed by Scheels.
- Prices: every price, regular price, list price, flag and badge is "as shown by Scheels" at the `fetched_at` time. Report a price and its regular or list price side by side when asked; do not compute a difference or a percentage yourself, and do not describe an item as a bargain or a saving in your own words.
- Figures: `online_units` and each store's `units`, `in_stock` and `low_stock` are Scheels' own figures and flags as given. Quote them as the site's figures; never add them up across stores, variants or channels, never count an `other_channels` entry as a store, and never derive sales, demand or sell-through from them.
- Stock: units are a snapshot at the `fetched_at` time, not a hold or a guarantee that an item will be on the shelf.
- Grids: say plainly that a grid answer is the first 24 items in the chosen sort, and that `total` can be higher.
- Reviews: quote ratings and review text as shown by Scheels; never name a reviewer, and never summarize the reviews into themes of your own as if the site said them.
- Use: keep every use descriptive - answering the user's own question about an item, a size at nearby stores, a store or a product's reviews at the moment they ask. Scavio does not store Scheels data: each call fetches the public page at the moment the request asks for it, with no response cache. Scheels' own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name, product id and SKU; do not link deep into scheels.com pages, and do not republish product images, descriptions or review text at length.
- Never fabricate prices, ids, SKUs, units, store details or ratings. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search, a missing `query` or one over 100 characters; on search, category and brand, a `sort` not in the list, a `page` other than 1, or an `on_sale` that is not true or false; on category, neither or both of `slug` and `url`, `brand` with `url`, or a link that is not a category or brand link (or carries other refinements in its path); on brand, a missing `brand`; on product, store-stock and reviews, none of `product_id`, `sku` and `url`, a `url` with a `product_id` or `sku`, a `product_id` not written as the site writes it, a SKU that is not 6-14 digits, or a link that is not a product link; on store-stock, more than 50 SKUs or store numbers, a store number that is not 1-3 digits, `max_stores` without `zip` or outside 1-50; a `state` that is not a 2-letter code; a `zip` that is not a known 5-digit US ZIP code; on suggestions, a `query` under 2 or over 50 characters; any `country` other than `us`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product id or SKU, a category slug or brand without a page, or a category the site has moved (the message names its new address).
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=scheels-api).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`. Search, category, brand, reviews and suggestions answer `502` more often than the other endpoints, even after Scavio's one retry: wait and ask again.
- Product, store stock and stores usually answer in a few seconds. Search, category, brand, reviews and suggestions take from a few seconds to over a minute (a brand page took about 83 s in one test). Allow a client timeout of 180 s on every endpoint.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.scheels.search({ query: "yeti cooler", sort: "price_asc" });
const { data: cat } = await scavio.scheels.category({ slug: "fishing-reels", on_sale: true });
const { data: brand } = await scavio.scheels.brand({ brand: "YETI", category: "drinkware" });
const { data: item } = await scavio.scheels.product({ product_id: "35481-104050" });
const { data: stock } = await scavio.scheels.storeStock({ sku: "19277618041", zip: "58103", max_stores: 3 });
const { data: near } = await scavio.scheels.stores({ state: "ND" });
const { data: rev } = await scavio.scheels.reviews({ product_id: "35481-104050" });
const { data: sug } = await scavio.scheels.suggestions({ query: "yet" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.scheels.search(...)`, `category`, `brand`, `product`, `store_stock`, `stores`, `reviews` and `suggestions`, with the same parameter names as keyword arguments: `client.scheels.search(query="yeti cooler")`, `client.scheels.product(sku="19277618041")`, `client.scheels.store_stock(sku="19277618041", store="064")`.

## MCP

The Scavio MCP server exposes all 8 endpoints as tools: `search_scheels`, `get_scheels_category`, `get_scheels_brand`, `get_scheels_product`, `get_scheels_store_stock`, `get_scheels_stores`, `get_scheels_reviews` and `get_scheels_suggestions`. Scheels is opt-in: add `scheels` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,scheels"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/scheels-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=scheels-api), [category](https://scavio.dev/docs/scheels-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=scheels-api), [brand](https://scavio.dev/docs/scheels-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=scheels-api), [product](https://scavio.dev/docs/scheels-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=scheels-api), [store stock](https://scavio.dev/docs/scheels-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=scheels-api), [stores](https://scavio.dev/docs/scheels-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=scheels-api), [reviews](https://scavio.dev/docs/scheels-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=scheels-api), [suggestions](https://scavio.dev/docs/scheels-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=scheels-api). Platform page: [scavio.dev/scheels-api](https://scavio.dev/scheels-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=scheels-api).
