---
name: journeys-shoes-api
description: Journeys API for Journeys and Journeys Kidz (journeys.com, the US shoe store; USD) - what a pair costs at Journeys and how many units of one size the Journeys stores near a US ZIP code hold, as shown by Journeys - the price, the list price shown next to it, the site's own sale flag and badges, the site's own stock quantity and times-bought figures for a style exactly as its grid gives them, every size with its SKU, size id, UPC, price and the site's own in-stock, warehouse and on-order unit figures, and for one size the exact units at each nearby store the site's own pickup check shows, with pickup and ship-to-store flags, address, published phone and hours (on 2026-12-06 the Vans Old Skool Skate Shoe in Black, style 498066, showed USD 74.99 in 21 sizes, and the site's pickup check for size Mens 8/Womens 9.5 near Atlanta ZIP 30301 listed 20 stores, nearest first, each with its own unit count) with keyword search, category pages and brand pages, 48 a page, in the site's five sorts with the site's own filters and their counts (brand, brand style, gender, six size systems, color, price band, product type, style, ways to shop); the store directory by state (Journeys, Journeys Kidz, SHI by Journeys and Underground by Journeys stores) and one store's page with weekly hours; search box suggestions; a product's review rollup with fit, comfort and quality breakdowns and its 5 newest reviews. 9 endpoints, 1 credit each. US store only, no reviewer names, no review paging.
version: 1.0.0
tags: journeys, journeys-com, journeys-shoes, journeys-api, journeys-shoes-api, journeys-kidz, journeys-store-stock, journeys-stock-checker, journeys-inventory, journeys-prices, journeys-sale, journeys-search, journeys-stores, journeys-store-locator, journeys-store-hours, journeys-reviews, shi-by-journeys, underground-by-journeys, shoes, sneakers, skate-shoes, boots, kids-shoes, footwear, store-stock, store-inventory, in-store-pickup, store-locator, product-search, product-data, product-reviews, upc, us-retail, usd, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/journeys-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=journeys-shoes-api
---

# Journeys Shoes API - Store Stock by ZIP, Sizes, Prices, Reviews

Read Journeys (journeys.com), the US shoe store, together with its Journeys Kidz section: keyword search, category pages and brand pages, one product with every size, the exact units of one size at the stores near a US ZIP code, the store directory by state, one store's page, the search box's suggestions and a product's reviews. All 9 endpoints return structured JSON and cost 1 credit each.

This skill covers the US Journeys store only, in USD (`country` accepts `us` only). Scavio is not affiliated with or endorsed by Journeys; this skill reads the public pages of the store on request.

**The job this skill is for: what a pair costs at Journeys, and how many units of one size the nearby Journeys stores hold, as shown by Journeys.** Grid rows carry `style_id`, `name`, `brand`, `handle`, `price`, `list_price`, `on_sale`, `badges`, `quantity`, `times_bought` and the style's other `colors` with their prices. `/product` adds every size with its `sku`, `sku_id`, `upc`, price and the site's own unit figures. `/store-stock` takes a product `handle`, a `size` and a US `zip` and returns the nearby stores with their exact `units` of that size.

Six limits shape every answer, so say them plainly:
- **Prices are as shown by Journeys.** `price` is the price the site shows and `list_price` the list price it shows next to it (the same when the item is not marked down); `on_sale` and `badges` are the site's own. Scavio computes no saving and no percentage.
- **`quantity` and `times_bought` are Journeys' own figures.** On grid rows, `quantity` is the site's own stock quantity for the style (all sizes together) and `times_bought` the site's own popularity figure for the style, both exactly as the site's grid gives them. Scavio derives nothing from them and totals nothing; never call `times_bought` sales.
- **Size unit figures are the site's own.** On `/product`, each size's `in_stock_units`, `warehouse_units` and `on_order_units` are the site's own inventory figures for that size as its product record gives them, with its `backorder_date` and `availability`.
- **Store stock is the site's own pickup check.** `/store-stock` returns the nearby stores the site's pickup check shows for one size and one ZIP code (about 20, nearest first), each with its exact `units`. The site leaves stores in Puerto Rico, Hawaii and Alaska out of this check. It takes about 15-45 s and is the least steady endpoint: the site sometimes refuses its own store check, Scavio retries, and otherwise the call is an unbilled error.
- **Filters are the grid's own.** `filters` is an object of a facet's `attribute` (e.g. `brand`, `price`, `product-type`, `womens-sizes`) to one of its `options[].value` or an array of them, in plain text exactly as the facets show them. A value may not contain a comma: send several values as an array. `applied_filters` is the site's own echo of what it applied; a value the grid does not offer is ignored by the site and the answer's `notes` say so.
- **Reviews are the first page only.** `/reviews` returns the review rollup (average rating, counts, the star histogram, the recommended ratio and the fit, comfort and quality breakdowns as given) and the 5 newest reviews. Later pages are not offered. Reviewer names and locations are never returned.

Not available: other countries (the Canadian store is not offered), review paging, store prices (the site shows one price), price history, orders, carts and checkout.

Why not the official API: Journeys offers no public developer API for product or store data. This skill reads the public pages of journeys.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Journeys by keyword with prices, list prices, the site's sale flag and badges, and the site's own stock quantity and times-bought figures
- Browse a Journeys category page (e.g. athletic shoes and sneakers, women's boots, men's sale shoes, a Journeys Kidz page) or a brand page (e.g. Vans, Dr. Martens, New Balance), sorted by relevance, newest, best sellers or price, narrowed by the site's own filters (brand, brand style, gender, size, color, price band, product type, style)
- Read one Journeys product: price, list price, color, material, attributes, feature bullets, rating, and every size with its SKU, UPC, price and the site's own unit figures
- Check how many units of one size the Journeys stores near a US ZIP code hold, with pickup and ship-to-store flags, address, phone and hours
- List the Journeys, Journeys Kidz, SHI by Journeys and Underground by Journeys stores in a US state, or read one store's weekly hours
- Get the search box's suggestions for what the user has typed
- Read a Journeys product's review rollup (fit, comfort, quality) and its newest reviews

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=journeys-shoes-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=journeys-shoes-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Journeys call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/journeys/search` | Keyword search: sorted, filtered and paged (48 a page), with total, total pages, the site's filters with counts and the site's echo of what it applied | 1 |
| `POST /api/v1/journeys/category` | The items of one category page (products, collections, women, men, or a Journeys Kidz page) by path or link, with the same controls | 1 |
| `POST /api/v1/journeys/brand` | The items of one brand page by brand slug or link, with the same controls | 1 |
| `POST /api/v1/journeys/product` | One product by handle or link: price, list price, attributes, bullets, rating, related colors, and every size with SKU, size id, UPC, price and the site's own unit figures | 1 |
| `POST /api/v1/journeys/store-stock` | The exact units of one size at the nearby stores the site's pickup check shows for a US ZIP code, nearest first, with pickup and ship-to-store flags, phone and hours | 1 |
| `POST /api/v1/journeys/stores` | The store directory for one state: every Journeys, Journeys Kidz, SHI by Journeys and Underground by Journeys store with address, phone and map point | 1 |
| `POST /api/v1/journeys/store` | One store's page: address, phone, map point and weekly hours | 1 |
| `POST /api/v1/journeys/suggestions` | The search box's suggestions: terms and products | 1 |
| `POST /api/v1/journeys/reviews` | A product's review rollup and its 5 newest reviews | 1 |

## Workflow

1. **Find the item.** `/search` with `query`, `/category` with a `path` (e.g. `/products/athletic-shoes-and-sneakers`), `/brand` with a `brand` slug (e.g. `vans`), or `/suggestions` for what has been typed.
2. **Narrow.** Send a facet's `attribute` and one or more of its `options[].value` back in `filters`; add `sort` and `page`.
3. **Read one product.** `/product` with a row's `handle` (e.g. `vans-old-skool-skate-shoe-black-498066`) or `url`. The style id alone does not open a product page.
4. **Check the stores.** `/store-stock` with the `handle`, a `size` from the product's `sizes` (its `size` text or its `sku_id`) and a US `zip`.
5. **Find a store.** `/stores` with a two-letter `state`, then `/store` with a store's `slug` for its weekly hours.
6. **Read reviews.** `/reviews` with the product's `handle`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required), suggestions (required) | Keywords, 1-100 characters, e.g. `dr martens`. On suggestions, what has been typed so far, 1-60 characters, e.g. `nik` |
| `kidz` | search, brand, product, store-stock, suggestions, reviews | Boolean. `true`: the Journeys Kidz section of the site (its search, its brand page, a `/kidz/product/` handle, its search box) |
| `path` | category (send `path` or `url`) | A category path as the site links it: `/products/<slug>`, `/collections/<slug>`, `/women/<slug>`, `/men/<slug>`, or the Kidz section's `/kidz/products/<slug>`, `/kidz/collections/<slug>`, `/kidz/girls/<slug>`, `/kidz/boys/<slug>`, e.g. `/products/mens-sale-shoes` |
| `url` | category | Or a journeys.com category link. Its own filters, page and sort are kept unless you send your own |
| `brand` | brand (send `brand` or `url`) | The brand page's slug as the site links it, lower case, words joined by `-`, e.g. `vans`, `dr-martens`, `new-balance` |
| `url` | brand | Or a journeys.com brand link, e.g. `https://www.journeys.com/brand/vans` or `https://www.journeys.com/kidz/brand/nike` |
| `sort` | search, category, brand | `relevance` (default), `newest`, `best_sellers`, `price_desc` or `price_asc` (the site's five sorts) |
| `page` | search, category, brand | Page 1-100 (48 items a page) |
| `page_size` | search, category, brand | Optional; `48` only (the site's fixed page size) |
| `filters` | search, category, brand | An object of a facet's `attribute` to one value or an array of up to 10 values (several values of one facet match any of them), e.g. `{"price": "$50 - $75"}` or `{"brand": "nike", "product-type": ["casual shoes", "sneakers"]}`. Attributes and values come from an answer's `facets`, in plain text as `options[].value` gives them (e.g. `brand`, `brand-style`, `gender`, `womens-sizes`, `mens-sizes`, `big-kid-sizes`, `color`, `price`, `product-type`, `style`, `badges`); case is ignored. A value may not contain a comma. At most 8 attributes |
| `handle` | product, store-stock, reviews (send `handle` or `url`) | The product's handle as the site links it: its slug and style id, `items[].handle` of search, category or brand, e.g. `vans-old-skool-skate-shoe-black-498066` |
| `url` | product, store-stock, reviews | Or a journeys.com product link, e.g. `https://www.journeys.com/product/vans-old-skool-skate-shoe-black-498066` (a `/kidz/product/` link too) |
| `size` | store-stock (required) | The size as the product's size picker shows it (`sizes[].size`, e.g. `Mens 8/Womens 9.5` or `Womens 7`) or its size id (`sizes[].sku_id`, e.g. `259095`), as a string. The picker's plain size number also works: `8` picked Mens 8/Womens 9.5 on the sample |
| `zip` | store-stock (required) | A 5-digit US ZIP code as a string, e.g. `"30301"`: the stores near it |
| `state` | stores (required) | A two-letter code the site's store directory lists (the 50 states without DC, plus `pr`), e.g. `tn` |
| `slug` | store (send `slug` or `url`) | A store's slug, `stores[].slug` of stores, e.g. `journeys-tanger-outlets-nashville` |
| `url` | store | Or a journeys.com store link, e.g. `https://www.journeys.com/store/journeys-tanger-outlets-nashville` |
| `country` | every endpoint | Optional, `us` only (the default) |

Leave `filters` out rather than sending an empty object. Never join several values into one string: send them as an array.

## Examples

### Search

`/search` with `{"query": "vans", "sort": "price_asc", "page": 2, "filters": {"price": "$50 - $75"}}`: `site_sort` "price_asc", `total` 68, `total_pages` 2, `site_page` 2, `count` 20, `has_more` false, `applied_filters` {"price": ["$50 - $75"]}, `landing_page` null. The first row, as shown by Journeys:

```json
{
  "style_id": "1496298",
  "name": "Vans Super Lowpro Skate Shoe - Big Kid - Black",
  "brand": "Vans",
  "handle": "vans-super-lowpro-skate-shoe-big-kid-black-1496298",
  "url": "https://www.journeys.com/product/vans-super-lowpro-skate-shoe-big-kid-black-1496298",
  "price": 64.99,
  "list_price": 64.99,
  "on_sale": false,
  "quantity": 347,
  "times_bought": 344,
  "rating": null,
  "review_count": null,
  "badges": [],
  "map_pricing": false,
  "genders": ["boys", "girls"],
  "colors": [
    { "style_id": "1496302", "name": "Vans Super Lowpro Skate Shoe - Big Kid - Racing Red", "color": "RED", "handle": "vans-super-lowpro-skate-shoe-big-kid-racing-red-1496302", "price": 64.99, "list_price": 64.99 }
  ]
}
```

(Abridged: rows also carry `image` and `alt_image`, and each color its `url`.) `quantity` and `times_bought` are Journeys' own figures for the style as its grid gives them. The `price` facet on that answer, abridged, with the site's own counts:

```json
{
  "attribute": "price",
  "label": "Price",
  "options": [
    { "value": "under $25", "label": "under $25", "count": 30, "selected": false },
    { "value": "$25 - $50", "label": "$25 - $50", "count": 112, "selected": false },
    { "value": "$50 - $75", "label": "$50 - $75", "count": 68, "selected": true }
  ]
}
```

Other facets on that answer: `brand`, `brand-style` (e.g. `vans old skool`), `gender`, `womens-sizes`, `mens-sizes`, `big-kid-sizes`, `little-kid-sizes`, `toddler-sizes`, `color`, `product-type`, `style` and `badges` (Ways to Shop, e.g. `exclusive`). `sorts` lists the site's five sorts with their labels. A search with no matches answers 200 with `total` 0 and no items. Journeys answers some keywords with one of its category or brand pages: the answer names it in `landing_page` and its items are that page's.

### Category

`/category` with `{"path": "/products/athletic-shoes-and-sneakers", "page": 2, "filters": {"price": "$50 - $75"}}`: `total` 178, `total_pages` 4, `count` 48, `has_more` true. The first row, abridged, as shown by Journeys:

```json
{
  "style_id": "389338",
  "name": "Converse Chuck Taylor All Star High-Top Dark Swan Sneaker - Black / Pink",
  "brand": "Converse",
  "handle": "converse-chuck-taylor-all-star-high-top-dark-swan-sneaker-black-pink-389338",
  "price": 59.98,
  "list_price": 74.99,
  "on_sale": true,
  "quantity": 1286,
  "times_bought": 323,
  "badges": ["Exclusive"],
  "genders": ["mens", "womens"],
  "colors": []
}
```

A path that is not a category page is a charged `404`.

### Brand

`/brand` with `{"brand": "vans", "filters": {"brand-style": "vans old skool"}}`: `path` "/brand/vans", `total` 68, `count` 48, `has_more` true. The first row, abridged, with two of its 13 other colors:

```json
{
  "style_id": "498066",
  "name": "Vans Old Skool Skate Shoe - Black",
  "handle": "vans-old-skool-skate-shoe-black-498066",
  "price": 74.99,
  "list_price": 74.99,
  "on_sale": false,
  "quantity": 15456,
  "times_bought": 1833,
  "colors": [
    { "style_id": "498065", "name": "Vans Old Skool Skate Shoe - Black Monochrome", "color": "black", "price": 74.99, "list_price": 74.99 },
    { "style_id": "497419", "name": "Vans Old Skool Skate Shoe - Pewter Gray", "color": "GRAY", "price": 54.98, "list_price": 69.99 }
  ]
}
```

A brand without a page is a charged `404`.

### Product

`/product` with `{"handle": "vans-old-skool-skate-shoe-black-498066"}`. Abridged, as shown by Journeys:

```json
{
  "requested_handle": "vans-old-skool-skate-shoe-black-498066",
  "style_id": "498066",
  "name": "Vans Old Skool Skate Shoe - Black",
  "brand": "Vans",
  "department": "Footwear - Guys",
  "color": "Black",
  "material": "Canvas",
  "price": 74.99,
  "list_price": 74.99,
  "min_price": 74.99,
  "max_price": 74.99,
  "promo_text": null,
  "badges": [],
  "rating": 5,
  "review_count": 234,
  "purchasable": true,
  "no_longer_available": false,
  "free_shipping": false,
  "returnable": false,
  "map_pricing": false,
  "attributes": [
    { "name": "Brand Style", "value": "Vans Old Skool" },
    { "name": "Product Type", "value": "Sneakers" },
    { "name": "Style", "value": "Skate Shoes" }
  ],
  "sizes": [
    { "sku": "00498066/8/M", "sku_id": "259095", "size": "Mens 8/Womens 9.5", "size_short": "M8W9.5", "size_code": "080", "upc": "700053803855", "price": 74.99, "list_price": 74.99, "in_stock_units": 34, "warehouse_units": 769, "on_order_units": 1, "backorder_date": null, "availability": "in_stock" },
    { "sku": "00498066/15/M", "sku_id": "360620", "size": "Mens 15/Womens 16.5", "size_short": "M15W16.5", "size_code": "150", "upc": "700053815629", "price": 74.99, "list_price": 74.99, "in_stock_units": 0, "warehouse_units": 0, "on_order_units": 0, "backorder_date": null, "availability": "out_of_stock" }
  ]
}
```

The answer also carries `handle`, `url`, `currency`, `bullets` (the site's short feature list), `images` and `related_colors` (the style's other colors, each {`style_id`, `name`, `color`, `handle`, `url`, `price`, `list_price`}; 13 on the sample); the sample has 21 sizes. `in_stock_units`, `warehouse_units` and `on_order_units` are the site's own inventory figures for the size as its product record gives them. A dead handle is a charged `404`.

### Store stock

`/store-stock` with `{"handle": "vans-old-skool-skate-shoe-black-498066", "size": "8", "zip": "30301"}`: `size` "Mens 8/Womens 9.5", `sku_id` "259095", `count` 20, `stores_with_units` 20. The two nearest stores, abridged, as the site's pickup check shows them:

```json
[
  { "store_number": "1872", "name": "JOURNEYS #1872", "banner": "Journeys", "mall": "Locust Grove Outlet Center", "city": "Locust Grove", "state": "GA", "distance_miles": 10.51, "units": 2, "pickup_available": true, "ship_to_store_available": true, "availability_checked": true },
  { "store_number": "0036", "name": "UNDERGROUND #0036", "banner": "Underground by Journeys", "mall": "Southlake Mall", "city": "Morrow", "state": "GA", "distance_miles": 10.83, "units": 1, "pickup_available": true, "ship_to_store_available": true, "availability_checked": true }
]
```

Each store also carries `address`, `postal_code`, `country`, `phone` (the store's published phone), `latitude`, `longitude` and `hours` [{`day`, `opens`, `closes`}]. `units` is the store's exact unit count for the size as the site gives it. A size the product does not offer is a charged `404` whose message lists the sizes the picker offers; a product page without a size picker is a charged `404` too. A ZIP with no stores nearby answers 200 with `count` 0.

### Stores and store

`/stores` with `{"state": "tn"}`: `state` "TN", `count` 24, with Journeys, Journeys Kidz, SHI by Journeys and Underground by Journeys stores in the site's own order. One store:

```json
{ "store_number": "1991", "name": "JOURNEYS #1991", "banner": "Journeys", "slug": "journeys-tanger-outlets-nashville", "url": "https://www.journeys.com/store/journeys-tanger-outlets-nashville", "mall": "Tanger Outlets Nashville", "address": "4060 Cane Ridge Pkwy Sp 115", "city": "Antioch", "state": "TN", "postal_code": "37013-5553", "country": "US", "latitude": 36.0595, "longitude": -86.6591 }
```

(Each also carries `phone`, the store's published phone.) `/store` with `{"slug": "journeys-tanger-outlets-nashville"}` returns that store's page: the same fields plus `title` ("JOURNEYS #1991 - Tanger Outlets Nashville"), `image` and `hours` as shown, e.g. `{"day": "Saturday", "opens": "9:00 AM", "closes": "9:00 PM"}`. Holiday hours can differ; the site sets them. A dead slug is a charged `404`.

### Suggestions

`/suggestions` with `{"query": "nik"}`: `count` 7. Abridged:

```json
{
  "terms": ["nike", "nike vomero 5", "nike air force 1", "nike socks"],
  "products": [
    { "style_id": "230062", "name": "Womens Nike V5 RNR Athletic Shoe - White / Black / Vast Grey / Metallic Silver", "brand": "Nike", "handle": "womens-nike-v5-rnr-athletic-shoe-white-black-vast-grey-metallic-silver-230062", "price": 71.98, "list_price": 94.99, "on_sale": true }
  ]
}
```

(Each product also carries `url` and `image`.) Send a term to `/search`, a product's `handle` to `/product`.

### Reviews

`/reviews` with `{"handle": "vans-old-skool-skate-shoe-black-498066"}`: `total` 2617, `newest_first` true, `count` 5. The rollup, abridged:

```json
{
  "average_rating": 4.77,
  "rating_count": 2617,
  "review_count": 2617,
  "recommended_ratio": 0.96,
  "rating_histogram": [9, 14, 65, 383, 2146],
  "properties": [
    { "name": "Fit", "values": [{ "label": "Just Right", "count": 321 }, { "label": "Slightly Small", "count": 11 }, { "label": "Too Small", "count": 10 }] },
    { "name": "Comfort", "values": [{ "label": "Comfortable", "count": 222 }, { "label": "Average", "count": 68 }] }
  ]
}
```

One review, as shown:

```json
{ "review_id": "590373582", "rating": 5, "headline": "Great shoes", "comments": "The shoes are super cute, fit perfectly, and were a good price.", "created_at": "2026-11-14T12:46:25.400Z", "bottom_line": "Yes", "verified_buyer": true, "staff_reviewer": false, "helpful_votes": 1, "not_helpful_votes": 0, "photo_count": 0 }
```

(Each review also carries `properties`, its own fit, comfort and quality answers.) The rollup can span every color of the style. A product without reviews answers 200 with `total` 0.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def journeys(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/journeys/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search, one price band (1 credit, allow 180 s)
res = journeys("search", {"query": "vans", "sort": "price_asc", "filters": {"price": "$50 - $75"}})["data"]
print(res["total"], res["applied_filters"], [(i["handle"], i["price"], i["list_price"]) for i in res["items"][:5]])

# 2. A brand page narrowed by the site's own filters (1 credit)
page = journeys("brand", {"brand": "vans", "filters": {"brand-style": "vans old skool"}})["data"]
print(page["total"], [(i["name"], i["price"], i["on_sale"]) for i in page["items"][:5]])

# 3. One product with every size (1 credit)
item = journeys("product", {"handle": "vans-old-skool-skate-shoe-black-498066"})["data"]
print(item["name"], item["price"], [(s["size"], s["sku_id"], s["availability"]) for s in item["sizes"][:5]])

# 4. Units of one size at the stores near a ZIP code (1 credit, allow 180 s)
stock = journeys("store-stock", {"handle": "vans-old-skool-skate-shoe-black-498066", "size": "Mens 8/Womens 9.5", "zip": "30301"})["data"]
print(stock["size"], [(s["name"], s["city"], s["distance_miles"], s["units"]) for s in stock["stores"][:5]])

# 5. The newest reviews and the rollup (1 credit)
rev = journeys("reviews", {"handle": "vans-old-skool-skate-shoe-black-498066"})["data"]
print(rev["rollup"]["average_rating"], [(r["rating"], r["headline"]) for r in rev["reviews"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Journeys"), `country`, `currency` (`USD`) and `notes` that restate the limits.

- **search** - `query`, `kidz`, `landing_page`, `filters`, `sort`, `site_sort`, `page`, `site_page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `items` [{`style_id`, `name`, `brand`, `handle`, `url`, `price`, `list_price`, `on_sale`, `quantity`, `times_bought`, `rating`, `review_count`, `badges`, `map_pricing`, `genders`, `image`, `alt_image`, `colors` [{`style_id`, `name`, `color`, `handle`, `url`, `price`, `list_price`}]}], `applied_filters`, `facets` [{`attribute`, `label`, `options` [{`value`, `label`, `count`, `selected`}]}], `sorts` [{`sort`, `label`, `selected`}].
- **category** - `path`, `url`, `kidz`, `filters`, and the same grid fields as search.
- **brand** - `brand`, `path`, `url`, `kidz`, `filters`, and the same grid fields as search.
- **product** - `requested_handle`, `style_id`, `name`, `brand`, `department`, `color`, `material`, `handle`, `url`, `price`, `list_price`, `min_price`, `max_price`, `promo_text`, `badges`, `rating`, `review_count`, `purchasable`, `no_longer_available`, `free_shipping`, `returnable`, `map_pricing`, `attributes` [{`name`, `value`}], `bullets`, `images`, `sizes` [{`sku`, `sku_id`, `size`, `size_short`, `size_code`, `upc`, `price`, `list_price`, `in_stock_units`, `warehouse_units`, `on_order_units`, `backorder_date`, `availability`}], `related_colors` [{`style_id`, `name`, `color`, `handle`, `url`, `price`, `list_price`}].
- **store-stock** - `style_id`, `handle`, `requested_size`, `size`, `sku_id`, `zip`, `count`, `stores_with_units`, `stores` [{`store_number`, `name`, `banner`, `mall`, `address`, `city`, `state`, `postal_code`, `country`, `phone`, `latitude`, `longitude`, `distance_miles`, `units`, `pickup_available`, `ship_to_store_available`, `availability_checked`, `hours` [{`day`, `opens`, `closes`}]}].
- **stores** - `state`, `count`, `stores` [{`store_number`, `name`, `banner`, `slug`, `url`, `mall`, `address`, `city`, `state`, `postal_code`, `country`, `phone`, `latitude`, `longitude`}].
- **store** - `store_number`, `name`, `title`, `banner`, `slug`, `url`, `mall`, `address`, `city`, `state`, `postal_code`, `phone`, `latitude`, `longitude`, `hours` [{`day`, `opens`, `closes`}], `image`.
- **suggestions** - `query`, `kidz`, `count`, `terms`, `products` [{`style_id`, `name`, `brand`, `handle`, `url`, `price`, `list_price`, `on_sale`, `image`}].
- **reviews** - `style_id`, `handle`, `page_id`, `total`, `newest_first`, `rollup` {`average_rating`, `rating_count`, `review_count`, `recommended_ratio`, `rating_histogram`, `properties` [{`name`, `values` [{`label`, `count`}]}]}, `count`, `reviews` [{`review_id`, `rating`, `headline`, `comments`, `created_at`, `bottom_line`, `properties`, `verified_buyer`, `staff_reviewer`, `helpful_votes`, `not_helpful_votes`, `photo_count`}].

Prices are decimals in USD.

## Guardrails

- Name the store "Journeys (journeys.com)" on first mention and give every price in USD. This skill covers the US Journeys store only; do not offer it for other countries or other retailers. Never call it an official or Journeys API, and never suggest that Journeys is involved: Scavio is not affiliated with or endorsed by Journeys.
- Prices: every price, list price, sale flag, badge and promo text is "as shown by Journeys" at the `fetched_at` time. Report `price` and `list_price` side by side when asked; do not compute a difference or a percentage yourself, and do not describe an item as a bargain or a saving in your own words.
- Figures: `quantity`, `times_bought`, the size unit figures and store `units` are Journeys' own figures as given. Quote them as Journeys' figures; never add them up, never derive sales, demand or sell-through from them, and never call `times_bought` sales.
- Stock: store `units` and per-size `availability` are a snapshot at the `fetched_at` time, not a hold or a guarantee that a pair will be there.
- Reviews: quote ratings and review text as shown by Journeys; never name a reviewer, and never summarize the reviews into themes of your own as if the site said them.
- Use: keep every use descriptive - answering the user's own question about a product, a listing, a size at nearby stores, a store or a product's reviews at the moment they ask. Scavio does not store Journeys data: each call fetches the public page at the moment the request asks for it, with no response cache. Journeys' own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and handle; do not republish product images, descriptions or review text at length.
- Never fabricate prices, handles, sizes, unit figures, store details or ratings. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search and suggestions, a missing `query` or one too long (100 characters on search, 60 on suggestions); on search, category and brand, a `sort` not in the list, a `page` outside 1-100, a `page_size` other than 48, `filters` that are not an object, a filter name that is not a facet name, a facet given twice, more than 8 facets or more than 10 values for one, an empty value or one over 120 characters, or a value containing a comma; on category, neither or both of `path` and `url`, or a path or link that is not a category page; on brand, neither or both of `brand` and `url`, or a slug or link that is not a brand page; on product, store-stock and reviews, neither `handle` nor `url`, a handle without its style id, a link that is not a journeys.com product link, or a `handle` and `url` that name different products; on store-stock, a missing or malformed `size`, or a `zip` that is not a 5-digit US ZIP code; on stores, a `state` the directory does not list; on store, neither or both of `slug` and `url`; a `kidz` that is not true or false; any `country` other than `us`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a dead handle, a category path or brand without a page, a size the product does not offer (the message lists its sizes), a product page with no size picker on store-stock, or a dead store slug. A search with no matches is not an error: it answers 200 with `total` 0.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=journeys-shoes-api).
- `502` and `503` mean the site could not be read right now, including when the site refuses its own store check. They are not charged; a `503` carries `Retry-After`.
- Product, stores and store usually answer in a few seconds; search, category, brand, suggestions and reviews take about 15-25 s; store-stock takes about 15-45 s. Allow a client timeout of 180 s on every endpoint.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.journeys.search({ query: "vans", sort: "price_asc", filters: { price: "$50 - $75" } });
const { data: cat } = await scavio.journeys.category({ path: "/products/athletic-shoes-and-sneakers", page: 2 });
const { data: brand } = await scavio.journeys.brand({ brand: "vans", filters: { "brand-style": "vans old skool" } });
const { data: item } = await scavio.journeys.product({ handle: "vans-old-skool-skate-shoe-black-498066" });
const { data: stock } = await scavio.journeys.storeStock({ handle: "vans-old-skool-skate-shoe-black-498066", size: "Mens 8/Womens 9.5", zip: "30301" });
const { data: tn } = await scavio.journeys.stores({ state: "tn" });
const { data: store } = await scavio.journeys.store({ slug: "journeys-tanger-outlets-nashville" });
const { data: sug } = await scavio.journeys.suggestions({ query: "nik" });
const { data: rev } = await scavio.journeys.reviews({ handle: "vans-old-skool-skate-shoe-black-498066" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.journeys.search(...)`, `category`, `brand`, `product`, `store_stock`, `stores`, `store`, `suggestions` and `reviews`, with the same parameter names as keyword arguments: `client.journeys.search(query="vans", sort="price_asc")`, `client.journeys.product(handle="vans-old-skool-skate-shoe-black-498066")`, `client.journeys.store_stock(handle="vans-old-skool-skate-shoe-black-498066", size="Mens 8/Womens 9.5", zip="30301")`.

## MCP

The Scavio MCP server exposes all 9 endpoints as tools: `search_journeys`, `get_journeys_category`, `get_journeys_brand`, `get_journeys_product`, `get_journeys_store_stock`, `get_journeys_stores`, `get_journeys_store`, `get_journeys_suggestions` and `get_journeys_reviews`. Journeys is opt-in: add `journeys` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,journeys"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/journeys-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=journeys-shoes-api), [category](https://scavio.dev/docs/journeys-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=journeys-shoes-api), [brand](https://scavio.dev/docs/journeys-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=journeys-shoes-api), [product](https://scavio.dev/docs/journeys-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=journeys-shoes-api), [store stock](https://scavio.dev/docs/journeys-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=journeys-shoes-api), [stores](https://scavio.dev/docs/journeys-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=journeys-shoes-api), [store](https://scavio.dev/docs/journeys-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=journeys-shoes-api), [suggestions](https://scavio.dev/docs/journeys-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=journeys-shoes-api), [reviews](https://scavio.dev/docs/journeys-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=journeys-shoes-api). Platform page: [scavio.dev/journeys-api](https://scavio.dev/journeys-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=journeys-shoes-api).
