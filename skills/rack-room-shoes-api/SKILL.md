---
name: rack-room-shoes-api
description: Rack Room Shoes API for Rack Room Shoes and Off Broadway Shoe Warehouse (rackroomshoes.com, one US store; USD) - what a pair costs at Rack Room Shoes and the stock figure of one size at one store or at the stores nearest a US ZIP code, as shown by Rack Room Shoes - the price, the compare price shown next to it, the site's own sale, best seller, new arrival and online only tags, every size with its 12-digit variant code, width, size conversion, UPC, price and the site's own pickup, ship and expedited flags, and for one size the site's own exact stock level and status (inStock, lowStock, outOfStock) at each store checked, with address, published phone and pickup flag (on 2026-12-06 the Nike Womens Court Vision Low Sneaker, product 402698, showed USD 59.97 beside a compare price of USD 84.99 in 10 sizes, and size 7 read 1 unit at two of the 4 stores nearest Raleigh ZIP 27601 and 0 at the other two) with keyword search, category pages, the On Sale page and brand pages, 30 or 90 a page, in the site's seven sorts with the site's own filters and their counts (gender, brand, category, color, women's, men's and kids' sizes, style, feature, width, availability, price band, rating, material, heel height); the stores near a ZIP code or a point (Rack Room Shoes and Off Broadway Shoe Warehouse) with weekly and special hours; a product's review rollup and its 10 newest reviews. 8 endpoints, 1 credit each; store stock by ZIP ceil((stores checked + 1) / 5). US store only, no reviewer names, no review paging, no search suggestions.
version: 1.0.0
tags: rack-room-shoes, rackroomshoes, rack-room-shoes-com, rack-room-shoes-api, off-broadway-shoes, off-broadway-shoe-warehouse, rack-room-shoes-store-stock, rack-room-shoes-stock-checker, rack-room-shoes-inventory, rack-room-shoes-prices, rack-room-shoes-sale, rack-room-shoes-search, rack-room-shoes-brands, rack-room-shoes-stores, rack-room-shoes-store-locator, rack-room-shoes-store-hours, rack-room-shoes-reviews, shoes, sneakers, boots, sandals, kids-shoes, footwear, store-stock, store-inventory, in-store-pickup, store-locator, product-search, product-data, product-reviews, upc, us-retail, usd, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/rackroomshoes-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=rack-room-shoes-api
---

# Rack Room Shoes API - Store Stock by ZIP, Sizes, Prices, Off Broadway

Read Rack Room Shoes (rackroomshoes.com), the US shoe store it shares with Off Broadway Shoe Warehouse: keyword search, category pages, the On Sale page and brand pages, one product with every size, the stock figure of one size at one store or at the stores nearest a US ZIP code, the stores near a ZIP code or a point, and a product's reviews. All 8 endpoints return structured JSON. Each costs 1 credit, except store stock by ZIP code: ceil((stores checked + 1) / 5) credits.

This skill covers the one US store, in USD (`country` accepts `us` only). Scavio is not affiliated with or endorsed by Rack Room Shoes; this skill reads the public pages of the store on request.

**The job this skill is for: what a pair costs at Rack Room Shoes, and what the site's own stock figure for one size says at one store or at the nearest stores, as shown by Rack Room Shoes.** Grid rows carry `code`, `name`, `brand`, `price`, `compare_price`, `price_visible`, `price_note`, `rating`, the site's own tags (`on_sale`, `best_seller`, `new_arrival`, `online_only`) and the style's `colors`. `/product` adds every size with its 12-digit `variant_code`, `width`, `size_conversion`, `upc`, price and the site's pickup, ship and expedited flags. `/store-stock` takes a size's `variant` and one `store` or a US `zip`, and returns the site's own `stock_level` and `status` for that size at each store checked.

Six limits shape every answer, so say them plainly:
- **Prices are as shown by Rack Room Shoes.** `price` is the price the site shows and `compare_price` the higher price it shows next to it, when it shows one. When the site shows "See Price in Cart" instead of a price, `price` and `compare_price` are null, `price_visible` is false and `price_note` carries the site's words: say the price is shown in the cart, never guess it. Scavio computes no saving and no percentage.
- **One catalog, two banners.** Rack Room Shoes and Off Broadway Shoe Warehouse sell one catalog on this site: products carry no banner. Stores do: each store's `banner` is the sign it shows.
- **Store stock is the site's own figure.** `stock_level` and `status` (`inStock`, `lowStock` or `outOfStock`, as the site writes them) are Rack Room Shoes' own figures for the size at the store, exactly as given; `value_rounded` is the site's own flag for a rounded figure. Scavio derives nothing from them and totals nothing.
- **Store stock credits.** One `store`: 1 credit. A `zip`: the nearest stores, `max_stores` 1-20 (default 4), each checked for the size, for ceil((stores checked + 1) / 5) credits: 4 stores = 1 credit, 5 = 2, 20 = 5. An unknown store is a charged `404`, never a 0.
- **Grids stop at 1,000 items.** The site serves up to 1,000 items of one grid (34 pages of 30, 12 pages of 90) even when `total` is higher; use filters or a sort to reach other items. `total` is the site's own count and `total_exhaustive` the site's own flag for an exact count.
- **Reviews are the first page only.** `/reviews` returns the review rollup and the 10 newest reviews. Later pages are not offered. Reviewer names, locations and self-descriptions are never returned.

Not available: other countries, search box suggestions, a single store's page (use `/stores` near its ZIP code), review paging, price history, orders, carts and checkout.

Why not the official API: Rack Room Shoes offers no public developer API for product or store data. This skill reads the public pages of rackroomshoes.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Rack Room Shoes by keyword with prices, compare prices and the site's own sale, best seller, new arrival and online only tags
- Browse a Rack Room Shoes category page (e.g. womens, mens, kids, athletic and sneakers), the On Sale page or a brand page (e.g. Nike, Crocs, Dr. Martens, HEYDUDE), sorted by relevance, new arrivals, top rated, brand or price, narrowed by the site's own filters (gender, brand, category, color, sizes, style, feature, width, availability, price band, rating, material, heel height)
- Read one Rack Room Shoes product: price, compare price, colors, features, categories, and every size with its variant code, width, UPC, price and pickup, ship and expedited flags
- Check the stock figure of one size at one Rack Room Shoes or Off Broadway Shoe Warehouse store, or at the stores nearest a US ZIP code
- Find the Rack Room Shoes and Off Broadway Shoe Warehouse stores near a ZIP code or a point, with address, phone, pickup and curbside flags, weekly hours and special hours
- Read a Rack Room Shoes product's review rollup and its newest reviews

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=rack-room-shoes-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=rack-room-shoes-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Rack Room Shoes call costs 1 credit (store stock by ZIP code ceil((stores checked + 1) / 5)), so 50 credits cover up to 50 calls.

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
| `POST /api/v1/rackroomshoes/search` | Keyword search: sorted, filtered and paged (30 or 90 a page), with total, total pages, the site's filters with counts and the site's echo of what it applied | 1 |
| `POST /api/v1/rackroomshoes/category` | The items of one category page by code or link, with the same controls | 1 |
| `POST /api/v1/rackroomshoes/sale` | The items of the site's On Sale page, with the same controls | 1 |
| `POST /api/v1/rackroomshoes/brand` | The items of one brand page by brand code or name, with the same controls | 1 |
| `POST /api/v1/rackroomshoes/product` | One product by code or link: price, compare price, colors, features, categories, and every size with variant code, width, size conversion, UPC, price and pickup, ship and expedited flags | 1 |
| `POST /api/v1/rackroomshoes/stores` | The stores near a US ZIP code or a point, nearest first: banner, address, published phone, status, pickup and curbside flags, weekly and special hours | 1 |
| `POST /api/v1/rackroomshoes/store-stock` | The site's own stock level and status of one size at one store, or at the stores nearest a US ZIP code | 1 for one store; by ZIP ceil((stores checked + 1) / 5) |
| `POST /api/v1/rackroomshoes/reviews` | A product's review rollup and its 10 newest reviews | 1 |

## Workflow

1. **Find the item.** `/search` with `query`, `/category` with a `code` (e.g. `womens`), `/sale`, or `/brand` with a `brand` (e.g. `crocs`).
2. **Narrow.** Send a facet's `name` and one or more of its `options[].value` back in `filters`; add `sort`, `page` and `page_size`.
3. **Read one product.** `/product` with a row's 6-digit `code` (e.g. `402698`) or its link.
4. **Find a store.** `/stores` with a US `zip` (or `latitude` + `longitude`), for each store's `store_number`.
5. **Check the stock of one size.** `/store-stock` with the size's `variant_code` from `/product` as `variant`, and either one `store` or a `zip` (with `max_stores`).
6. **Read reviews.** `/reviews` with the product's `code`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords, 1-100 characters, e.g. `boots` |
| `code` | category (send `code` or `url`) | A category page's code as the site links it (`/cs/<code>`), e.g. `womens`, `mens`, `kids`, `athleticsneakers`, `courtsneakers-style` |
| `url` | category | Or a Rack Room Shoes category link (`https://www.rackroomshoes.com/cs/<code>`). Its own filters, page, page size and sort are kept unless you send your own |
| `brand` | brand (required) | The brand page's code as the site links it, e.g. `nike`, `crocs`, `dr.martens`, `heydude`. A brand name is turned into the site's code (lower case, words joined, `&` as `and`): `Dr. Martens` becomes `dr.martens` |
| `sort` | search, category, sale, brand | `relevance` (default), `new_arrivals`, `top_rated`, `brand_asc`, `brand_desc`, `price_asc` or `price_desc` (the site's seven sorts) |
| `page` | search, category, sale, brand | Page from 1: up to 34 with 30 a page, up to 12 with 90 a page (the site's 1,000-item limit) |
| `page_size` | search, category, sale, brand | `30` (default) or `90` (the site's two page sizes) |
| `filters` | search, category, sale, brand | An object of a facet's `name` to one value or an array of up to 10 values, e.g. `{"style": "Bootie & Ankle Boots"}` or `{"category": "Athletic & Sneakers", "sizeWomens": ["8", "8.5"]}`. Names and values come from an answer's `facets`, values in plain text exactly as `options[].value` gives them (e.g. `$20 - $29.99`); a URL-encoded value is accepted too. Facet names: `gender`, `brand`, `category`, `colorFamilies`, `sizeWomens`, `sizeMens`, `sizeGirlBaby`, `sizeGirlToddler`, `sizeGirlLittleKid`, `sizeGirlBigKid`, `sizeBoyBaby`, `sizeBoyToddler`, `sizeBoyLittleKid`, `sizeBoyBigKid`, `style`, `feature`, `width`, `availability`, `priceRange`, `rating`, `materials`, `heelHeightRange`. Several values of a facet with `multi_select` true match any of them; several values of a facet with `multi_select` false must all match (the site's own rule). At most 8 facets; a value of at most 120 characters that does not contain `:` or `\` and does not start with `-` |
| `code` | product, reviews (send `code` or `url`) | The product's 6-digit code as a string, `items[].code` of a grid, e.g. `"402698"` |
| `url` | product, reviews | Or a Rack Room Shoes product link (`https://www.rackroomshoes.com/p/<slug>/<code>`) |
| `zip` | stores (send `zip` or a point) | A 5-digit US ZIP code as a string, e.g. `"27601"`: the stores near it within the store finder's own distance |
| `latitude`, `longitude` | stores | Or a point in the US, both numbers |
| `radius_miles` | stores | With a point only: 1-100 miles (default 25) |
| `page` | stores | Page from 1 to 50 |
| `page_size` | stores | Stores a page, 1-20 (default 10) |
| `variant` | store-stock (required) | A size's 12-digit code as a string, `sizes[].variant_code` of product, e.g. `"070724026983"` |
| `store` | store-stock (send `store` or `zip`) | One store's number as a string, `stores[].store_number` of stores, e.g. `"442"`: 1 credit |
| `zip` | store-stock | Or a 5-digit US ZIP code as a string: the size at the nearest stores |
| `max_stores` | store-stock | With `zip` only: how many of the nearest stores to check, 1-20 (default 4). Credits: ceil((stores checked + 1) / 5) |
| `country` | every endpoint | Optional, `us` only (the default) |

Leave `filters` out rather than sending an empty object. Send codes, store numbers and ZIP codes as strings.

## Examples

### Search

`/search` with `{"query": "boots", "filters": {"style": "Bootie & Ankle Boots"}}`: `total` 747, `total_exhaustive` false, `total_pages` 25, `count` 30, `has_more` true, `applied_filters` {"style": ["Bootie & Ankle Boots"]}, `landing_page` null. The first row, as shown by Rack Room Shoes:

```json
{
  "code": "303712",
  "name": "WOMENS JUDY BOOT",
  "brand": "BJORNDAL",
  "price": 29.99,
  "compare_price": 84.99,
  "price_visible": true,
  "price_note": null,
  "rating": 5,
  "on_sale": true,
  "best_seller": true,
  "new_arrival": false,
  "online_only": false,
  "categories": ["Boots", "Promotions Eligible", "On Sale", "Best Seller"],
  "colors": [
    { "code": "303712", "colors": ["BROWN"], "materials": ["FAUX LEATHER"] },
    { "code": "303713", "colors": ["BLACK"], "materials": ["FAUX LEATHER"] }
  ],
  "more_colors": 0
}
```

(Abridged: rows also carry `url` and `image`.) Each color's `code` opens that color with `/product`. The `width` facet on that answer, with the site's own counts:

```json
{
  "name": "width",
  "multi_select": true,
  "options": [
    { "value": "Medium", "count": 656, "selected": false },
    { "value": "Narrow", "count": 5, "selected": false },
    { "value": "Wide", "count": 86, "selected": false }
  ]
}
```

That answer carried 21 facets; `sorts` lists the site's seven sorts with their labels. The site's own search sometimes adds a filter of its own for a keyword (e.g. a brand for a brand name): the answer's `applied_filters` shows it and its `notes` say so. Rack Room Shoes answers some keywords with one of its own pages: the answer names it in `landing_page` and its items are that page's.

### Category

`/category` with `{"code": "womens", "page": 2, "filters": {"style": "Bootie & Ankle Boots"}}`: `total` 689, `total_pages` 23, `count` 30, `has_more` true. The first two rows, abridged, as shown by Rack Room Shoes:

```json
[
  { "code": "305352", "name": "WOMENS JOAN RHAPSODY CHELSEA WEDGE BOOT", "brand": "SOREL", "price": null, "compare_price": null, "price_visible": false, "price_note": "See Price in Cart", "rating": 5, "on_sale": true, "best_seller": true },
  { "code": "331530", "name": "WOMENS EMBURY CHELSEA BOOT", "brand": "DR.MARTENS", "price": 89.97, "compare_price": 139.99, "price_visible": true, "price_note": null, "on_sale": true }
]
```

The first row shows its price in the cart only, so `price` is null. A code without a page is a charged `404`.

### Sale

`/sale` with `{"sort": "price_asc", "filters": {"priceRange": "$20 - $29.99"}}`: `code` "onsale", `total` 450, `total_pages` 15, `count` 30. The first row, abridged:

```json
{ "code": "913794", "name": "WOMENS ATHLETIC CUSHIONED NO SHOW SOCKS 6 PAIRS", "brand": "ADIDAS", "price": 20.8, "compare_price": 26, "price_visible": true, "rating": null, "on_sale": true, "categories": ["Accessories", "On Sale"] }
```

### Brand

`/brand` with `{"brand": "crocs"}`: `code` "crocs", `total` 479, `total_pages` 16, `count` 30, `has_more` true. The first row, abridged, with two of its colors:

```json
{
  "code": "113996",
  "name": "WOMENS CLASSIC CLOG",
  "brand": "CROCS",
  "price": 39.97,
  "compare_price": 49.99,
  "on_sale": true,
  "colors": [
    { "code": "113996", "colors": ["TURQUOISE"], "materials": ["EVA"] },
    { "code": "112371", "colors": ["PINK"], "materials": ["FAUX LEATHER"] }
  ],
  "more_colors": 17
}
```

`more_colors` is the count of colors the grid does not list. A brand without a page is a charged `404`.

### Product

`/product` with `{"code": "402698"}`. Abridged, as shown by Rack Room Shoes:

```json
{
  "requested_code": "402698",
  "code": "402698",
  "name": "WOMENS COURT VISION LOW SNEAKER",
  "brand": "NIKE",
  "color_primary": "PINK",
  "color_secondary": "WHITE",
  "price": 59.97,
  "compare_price": 84.99,
  "price_type": "FROM",
  "price_visible": true,
  "price_note": null,
  "min_price": 59.97,
  "max_price": 59.97,
  "pickup_available": true,
  "ship_available": true,
  "expedited_available": true,
  "categories": [{ "code": "courtsneakers-style", "name": "Court Sneakers" }, { "code": "athleticsneakers", "name": "Athletic & Sneakers" }],
  "features": ["Leather upper", "Perforated overlays", "Lace-up closure", "Comforting insoles", "Traction rubber outsole"],
  "sizes": [
    { "variant_code": "070724026983", "size": "7", "width": "M", "size_conversion": null, "upc": "197859102785", "price": 59.97, "compare_price": 84.99, "price_visible": true, "pickup_available": true, "ship_available": true, "expedited_available": true }
  ]
}
```

The sample has 10 sizes and lists 30 other `colors` [{`code`, `color_primary`, `color_secondary`, `url`}]; the answer also carries `url`, `currency` and `image`. `price_type` is the site's own label of the product price (FROM: the lowest size price). `size_conversion` is the site's own Men's / Women's conversion when it gives one. A dead code is a charged `404`.

### Stores

`/stores` with `{"zip": "27601"}`: `total` 18, `total_pages` 2, `count` 10, `has_more` true. The nearest store, abridged:

```json
{
  "store_number": "442",
  "name": "CRABTREE VALLEY MALL",
  "banner": "Rack Room Shoes",
  "address": "4325 GLENWOOD AVE STE 1053",
  "city": "RALEIGH",
  "state": "NC",
  "postal_code": "27612",
  "distance_miles": 5.3,
  "status": "open",
  "coming_soon": false,
  "pickup_enabled": true,
  "curbside_pickup": false,
  "hours": [{ "day": "Sun", "opens": "11:00 AM", "closes": "7:00 PM", "closed": false }],
  "special_hours": [{ "date": "12/24/26", "day": null, "opens": "9:00 AM", "closes": "6:00 PM", "closed": false }]
}
```

Each store also carries `address2`, `country`, `phone` (the store's published phone), `latitude`, `longitude` and `distance_text`; `hours` lists the week and `special_hours` the site's own dated list (e.g. holiday hours). `banner` is Rack Room Shoes or Off Broadway Shoe Warehouse, as the store's sign shows it. A point search takes `latitude`, `longitude` and `radius_miles`.

### Store stock

`/store-stock` with `{"variant": "070724026983", "zip": "27601"}` (size 7 of product 402698; 4 stores by default, 1 credit): `count` 4, `stores_in_stock` 2. As the site gives it:

```json
[
  { "store_number": "442", "name": "CRABTREE VALLEY MALL", "banner": "Rack Room Shoes", "city": "RALEIGH", "state": "NC", "distance_miles": 5.3, "stock_level": 1, "status": "inStock", "pickup_enabled": true, "value_rounded": false, "fulfillment_type": "PICKUP" },
  { "store_number": "134", "name": "CROSSROADS PLAZA", "banner": "Rack Room Shoes", "city": "CARY", "state": "NC", "distance_miles": 6.1, "stock_level": 0, "status": "outOfStock", "pickup_enabled": true, "value_rounded": false, "fulfillment_type": "PICKUP" }
]
```

(The other two stores read 1 / inStock and 0 / outOfStock. Each store also carries `address`, `postal_code` and `phone`.) One store instead: `{"variant": "070724026983", "store": "442"}`, 1 credit, the same row for that store. More stores: `{"variant": "070724026983", "zip": "27601", "max_stores": 10}` checks the 10 nearest for ceil((10 + 1) / 5) = 3 credits. An unknown store or an unknown variant is a charged `404`. A ZIP code with no stores nearby answers 200 with `count` 0 for 1 credit.

### Reviews

`/reviews` with `{"code": "402698"}`: `total` 200, `newest_first` true, `count` 10. The rollup, abridged:

```json
{
  "average_rating": 4.77,
  "rating_count": 200,
  "review_count": 200,
  "recommended_ratio": 0.98,
  "rating_histogram": [4, 3, 3, 15, 175],
  "properties": [
    { "name": "Sizing", "values": [{ "label": "Feels true to size", "count": 165 }, { "label": "Feels half size too big", "count": 5 }] },
    { "name": "Width", "values": [{ "label": "Feels true to width", "count": 147 }, { "label": "Feels too narrow", "count": 8 }] }
  ]
}
```

One review, as shown:

```json
{ "review_id": "589097212", "rating": 5, "headline": "Yes", "comments": "I buy my shoes here I love the way they fit", "created_at": "2026-10-24T17:56:05.729Z", "bottom_line": "Yes", "verified_buyer": false, "staff_reviewer": false, "helpful_votes": 0, "not_helpful_votes": 0, "photo_count": 0 }
```

(Each review also carries `properties`, its own pros, cons, best uses, sizing and width answers; the rollup's `properties` also hold the pros, cons and best uses tallies.) The rollup can span every color of the style. A product without reviews answers 200 with no reviews.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def rackroomshoes(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/rackroomshoes/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search, one style (1 credit, allow 180 s)
res = rackroomshoes("search", {"query": "boots", "filters": {"style": "Bootie & Ankle Boots"}})["data"]
print(res["total"], res["applied_filters"], [(i["code"], i["price"], i["compare_price"]) for i in res["items"][:5]])

# 2. The On Sale page, lowest price first, one price band (1 credit)
sale = rackroomshoes("sale", {"sort": "price_asc", "filters": {"priceRange": "$20 - $29.99"}})["data"]
print(sale["total"], [(i["name"], i["price"], i["compare_price"]) for i in sale["items"][:5]])

# 3. One product with every size (1 credit)
item = rackroomshoes("product", {"code": "402698"})["data"]
print(item["name"], item["price"], [(s["size"], s["width"], s["variant_code"]) for s in item["sizes"]])

# 4. Stock of size 7 at the 4 stores nearest a ZIP code (1 credit, allow 180 s)
stock = rackroomshoes("store-stock", {"variant": "070724026983", "zip": "27601"})["data"]
print([(s["name"], s["city"], s["stock_level"], s["status"]) for s in stock["stores"]])

# 5. The newest reviews and the rollup (1 credit, allow 180 s)
rev = rackroomshoes("reviews", {"code": "402698"})["data"]
print(rev["rollup"]["average_rating"], [(r["rating"], r["headline"]) for r in rev["reviews"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `country`, `currency` (`USD`) and `notes` that restate the limits; every answer but store-stock also carries `store` ("Rack Room Shoes").

- **search** - `query`, `landing_page`, `filters`, `sort`, `site_sort`, `page`, `site_page`, `page_size`, `total`, `total_exhaustive`, `total_pages`, `has_more`, `count`, `items` [{`code`, `name`, `brand`, `url`, `price`, `compare_price`, `price_visible`, `price_note`, `rating`, `on_sale`, `best_seller`, `new_arrival`, `online_only`, `categories`, `colors` [{`code`, `colors`, `materials`}], `more_colors`, `image`}], `applied_filters`, `facets` [{`name`, `multi_select`, `options` [{`value`, `count`, `selected`}]}], `sorts` [{`sort`, `label`, `selected`}].
- **category** - `code`, `url`, `filters`, and the same grid fields as search.
- **sale** - `code` ("onsale"), `url`, `filters`, and the same grid fields as search.
- **brand** - `code`, `url`, `brand`, `filters`, and the same grid fields as search.
- **product** - `requested_code`, `code`, `name`, `brand`, `color_primary`, `color_secondary`, `url`, `price`, `compare_price`, `price_type`, `price_visible`, `price_note`, `min_price`, `max_price`, `pickup_available`, `ship_available`, `expedited_available`, `categories` [{`code`, `name`}], `features`, `image`, `sizes` [{`variant_code`, `size`, `width`, `size_conversion`, `upc`, `price`, `compare_price`, `price_visible`, `pickup_available`, `ship_available`, `expedited_available`}], `colors` [{`code`, `color_primary`, `color_secondary`, `url`}].
- **stores** - `zip` (or `latitude`, `longitude`, `radius_miles`), `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `stores` [{`store_number`, `name`, `banner`, `address`, `address2`, `city`, `state`, `postal_code`, `country`, `phone`, `latitude`, `longitude`, `distance_miles`, `distance_text`, `status`, `coming_soon`, `pickup_enabled`, `curbside_pickup`, `hours` [{`day`, `opens`, `closes`, `closed`}], `special_hours` [{`date`, `day`, `opens`, `closes`, `closed`}]}].
- **store-stock** - `variant`, `store` (the store number asked, null by ZIP code), `zip`, `count`, `stores_in_stock`, `stores` [{`store_number`, `name`, `banner`, `address`, `city`, `state`, `postal_code`, `phone`, `distance_miles`, `stock_level`, `status`, `pickup_enabled`, `value_rounded`, `fulfillment_type`}].
- **reviews** - `code`, `page_id`, `total`, `page_size`, `newest_first`, `rollup` {`average_rating`, `rating_count`, `review_count`, `recommended_ratio`, `rating_histogram`, `properties` [{`name`, `values` [{`label`, `count`}]}]}, `count`, `reviews` [{`review_id`, `rating`, `headline`, `comments`, `created_at`, `bottom_line`, `properties`, `verified_buyer`, `staff_reviewer`, `helpful_votes`, `not_helpful_votes`, `photo_count`}].

Prices are decimals in USD. `stores_in_stock` is the count of stores in the answer whose `stock_level` is above 0.

## Guardrails

- Name the store "Rack Room Shoes (rackroomshoes.com)" on first mention and give every price in USD. This skill covers the one US store, which Off Broadway Shoe Warehouse shares; do not offer it for other countries or other retailers. Never call it an official or Rack Room Shoes API, and never suggest that Rack Room Shoes is involved: Scavio is not affiliated with or endorsed by Rack Room Shoes.
- Prices: every price, compare price and tag is "as shown by Rack Room Shoes" at the `fetched_at` time. Report `price` and `compare_price` side by side when asked; do not compute a difference or a percentage yourself, and do not describe an item as a bargain or a saving in your own words. When `price_visible` is false, say the site shows the price in the cart.
- Figures: `stock_level` and `status` are Rack Room Shoes' own figures as given. Quote them as the site's figures; never add them up across stores or sizes, and never derive sales, demand or sell-through from them.
- Stock: a store's `stock_level` and `status` are a snapshot at the `fetched_at` time, not a hold or a guarantee that a pair will be there.
- Reviews: quote ratings and review text as shown by Rack Room Shoes; never name a reviewer, and never summarize the reviews into themes of your own as if the site said them.
- Use: keep every use descriptive - answering the user's own question about a product, a size at nearby stores, a store or a product's reviews at the moment they ask. Scavio does not store Rack Room Shoes data: each call fetches the public page at the moment the request asks for it, with no response cache. Rack Room Shoes' own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and code; do not link deep into rackroomshoes.com pages, and do not republish product images, descriptions or review text at length.
- Never fabricate prices, codes, sizes, stock figures, store details or ratings. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search, a missing `query` or one over 100 characters; on search, category, sale and brand, a `sort` not in the list, a `page` past the site's 1,000-item limit, a `page_size` other than 30 or 90, `filters` that are not an object, a filter name that is not a facet name, a facet given twice, more than 8 facets or more than 10 values for one, a value over 120 characters, or a value containing `:` or `\` or starting with `-`; on category, neither or both of `code` and `url`, or a link that is not a category link; on brand, a missing or malformed `brand`; on product and reviews, neither `code` nor `url`, a code that is not 6 digits, a link that is not a product link, or a `code` and `url` that name different products; on stores, neither or both of `zip` and a point, a `zip` that is not a 5-digit US ZIP code, `radius_miles` with a `zip`, a point outside the US ranges, or a `page_size` outside 1-20; on store-stock, a `variant` that is not 12 digits, neither or both of `store` and `zip`, a malformed store number, `max_stores` with `store`, or `max_stores` outside 1-20; any `country` other than `us`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a dead product code, a category code or brand without a page, an unknown store number on store-stock (1 credit; never reported as 0), or an unknown variant.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=rack-room-shoes-api).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`.
- Product and stores usually answer in a few seconds, and a grid's first page in its default order in about 6 s; a later page, another sort or page size, or filters take about 12-20 s; store-stock by ZIP code took about 8 s for 4 stores and takes longer for more; reviews can take up to about 110 s. Allow a client timeout of 180 s on every endpoint.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.rackroomshoes.search({ query: "boots", filters: { style: "Bootie & Ankle Boots" } });
const { data: cat } = await scavio.rackroomshoes.category({ code: "womens", page: 2 });
const { data: sale } = await scavio.rackroomshoes.sale({ sort: "price_asc", filters: { priceRange: "$20 - $29.99" } });
const { data: brand } = await scavio.rackroomshoes.brand({ brand: "crocs" });
const { data: item } = await scavio.rackroomshoes.product({ code: "402698" });
const { data: near } = await scavio.rackroomshoes.stores({ zip: "27601" });
const { data: stock } = await scavio.rackroomshoes.storeStock({ variant: "070724026983", zip: "27601" });
const { data: rev } = await scavio.rackroomshoes.reviews({ code: "402698" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.rackroomshoes.search(...)`, `category`, `sale`, `brand`, `product`, `stores`, `store_stock` and `reviews`, with the same parameter names as keyword arguments: `client.rackroomshoes.search(query="boots")`, `client.rackroomshoes.product(code="402698")`, `client.rackroomshoes.store_stock(variant="070724026983", store="442")`.

## MCP

The Scavio MCP server exposes all 8 endpoints as tools: `search_rackroomshoes`, `get_rackroomshoes_category`, `get_rackroomshoes_sale`, `get_rackroomshoes_brand`, `get_rackroomshoes_product`, `get_rackroomshoes_stores`, `get_rackroomshoes_store_stock` and `get_rackroomshoes_reviews`. Rack Room Shoes is opt-in: add `rackroomshoes` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,rackroomshoes"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/rackroomshoes-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=rack-room-shoes-api), [category](https://scavio.dev/docs/rackroomshoes-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=rack-room-shoes-api), [sale](https://scavio.dev/docs/rackroomshoes-sale?utm_source=agent-skills&utm_medium=skill&utm_campaign=rack-room-shoes-api), [brand](https://scavio.dev/docs/rackroomshoes-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=rack-room-shoes-api), [product](https://scavio.dev/docs/rackroomshoes-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=rack-room-shoes-api), [stores](https://scavio.dev/docs/rackroomshoes-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=rack-room-shoes-api), [store stock](https://scavio.dev/docs/rackroomshoes-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=rack-room-shoes-api), [reviews](https://scavio.dev/docs/rackroomshoes-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=rack-room-shoes-api). Platform page: [scavio.dev/rackroomshoes-api](https://scavio.dev/rackroomshoes-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=rack-room-shoes-api).
