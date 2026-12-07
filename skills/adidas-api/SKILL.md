---
name: adidas-api
description: adidas API for adidas (adidas.com, the US store; USD) - what an adidas article costs on adidas.com today and how many units adidas itself shows per size online and at one adidas store, as shown by adidas - the standard price, the sale price and the site's own sale percentage text, the current price, discount text and the site's own on-sale and outlet flags, every size with its SKU and GTIN, the site's status and online units per size (exact below 15; where adidas caps the figure it is returned as the text 15+, never as a number), and adidas' own EXACT units of one size at one store (on 2026-12-07 the Samba OG Shoes, article B75806, read $100 with 14 of 28 sizes at 15+ online, size M 11.5 / W 12.5 at 4 units online, and size M 7 / W 8 at 2 units, Low on Stock, at the adidas Outlet Store Commerce, Citadel Outlets near Los Angeles); keyword search with the term and match pass the site reports, category pages and the site's own Sale page, 48 items per page, in relevance order or the site's four sorts (price low to high, price high to low, newest, top sellers) with the site's own filters and their counts (size, gender, color, category, sport, collection, discount, price range and more), article and model numbers, rating, rating count, badges, colors and sizes; one product with model number, color, category, sport, materials, badges, the site's own promo callouts, orderable and max order quantity, the site's own launch flags (flash sale, waiting room, special launch) and every other color with its standard price; reviews newest or most helpful first, 1 to 10 per call with offset paging, with rating, title, text, date, recommended, verified purchaser and incentivized flags and helpful votes; up to 20 adidas stores nearest a US ZIP code or a point with address, published phone, the site's own distance in km, hours and features. 8 endpoints, 2 credits each. US store only, no member or app-only prices, no reviewer names, no review summary, no search suggestions.
version: 1.0.0
tags: adidas, adidas-com, adidas-api, adidas-product-api, adidas-product-data, adidas-prices, adidas-sale, adidas-deals, adidas-stock, adidas-stock-checker, adidas-store-stock, adidas-size-availability, adidas-inventory, adidas-stores, adidas-store-locator, adidas-reviews, adidas-samba, adidas-gazelle, adidas-originals, adidas-running, adidas-sneakers, adidas-outlet, sneakers, sportswear, athletic-shoes, size-availability, store-stock, store-inventory, store-locator, product-search, product-data, product-reviews, gtin, us-retail, usd, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/adidas-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=adidas-api
---

# adidas API - Prices, Online Stock per Size, Store Stock Checker, Reviews

Read adidas (adidas.com), the sportswear brand's own US store: keyword search, category pages, the site's own Sale page, one product, the site's online units for every size of an article, an article's reviews, the adidas stores near a US ZIP code, and adidas' own units of one size at one store. All 8 endpoints return structured JSON and cost 2 credits each.

This skill covers the US store, in USD (`country` accepts `us` only). Scavio is not affiliated with or endorsed by adidas; this skill reads the public pages of the store on request.

**The job this skill is for: what an adidas article costs on adidas.com today, and how many units adidas itself shows per size online and at one adidas store, as shown by adidas.** Grid rows carry `product_id` (the article), `model_id`, `name`, `price` (the standard price), `sale_price`, the site's `sale_percentage` text, `badge`, `rating`, `rating_count`, the site's `orderable`, `preorderable` and `flash_sale` flags, `color_variations` and `available_sizes`. `/product` adds the model number, color, materials, `current_price`, `standard_price`, `sale_price`, `discount_text`, the site's `on_sale` and `outlet` flags, badges, the site's own promo `callouts`, launch flags and every size as `variants` with SKU and GTIN. `/availability` gives the site's status and online units for every size. `/store-stock` gives adidas' own exact units of one size at one store.

Six limits shape every answer, so say them plainly:
- **2 credits per call.** Every endpoint is 2 credits. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Prices are as shown by adidas.** On a grid row `price` is the site's standard price and `sale_price` the price it sells at today (the same figure when the item is not on sale), with `sale_percentage` the site's own text (`45%`). On a product `current_price` is the price today, `standard_price` the standard price, and `sale_price` and `discount_text` are filled when the item is on sale. Scavio computes no saving.
- **Member, app-only and early-access prices are never returned as a price.** `other_price_types` names any other price type the site gives (no figure), `member_flags` carries the site's own member and exclusive flags as given, and `callouts` are the site's own promo notes as shown. When the site's price today differs from both its standard and its sale price (for example a member price), `current_price` is null and a note says so.
- **Online units are capped by adidas at 15.** `/availability` gives each size's `online_units` exactly below 15. At the cap adidas does not show the real number: `online_units` is null, `online_units_text` is `15+` and `online_units_capped` is true. Say "15+ units online, as shown by adidas", never "15".
- **Store units are adidas' own exact figure.** `/store-stock` returns `units` and `status` (`IN_STOCK`, `LOW_ON_STOCK`, `OUT_OF_STOCK` as given) for one size SKU at one store. Scavio derives nothing from them and totals nothing.
- **Reviewer names and the AI review summary are never returned.** `/reviews` returns review content and the site's own flags and votes, up to 10 per call with offset paging. The site's AI-written summary of the reviews is not returned.

Not available: other countries, member or app-only prices, search box suggestions, the long marketing description, price history, orders, carts and checkout.

Why not the official API: adidas offers no public developer API for product or store data. This skill reads the public pages of adidas.com on request instead, with no account.

See also: Nike on nike.com `nike-api` (adidas adds online units per size, exact units per store and a store locator); the same shoe at Foot Locker `foot-locker-api`, at Dick's Sporting Goods `dicks-sporting-goods-api` or at Journeys `journeys-shoes-api`. Compare only the same article, each with its date.

## When to trigger

Use this skill when the user asks to:
- Search adidas by keyword (Samba, Gazelle, Ultraboost, running shorts) with prices as shown, the site's sale percentage, ratings and sizes
- Browse an adidas category page (e.g. women-running-shoes, samba, boys-youth-shoes) in one of the site's sorts with its own filters (size, gender, color, category, sport, collection, price range)
- List the adidas Sale page, narrowed by the site's own discount bands, category or color
- Read one adidas product: model number, color, materials, current, standard and sale price as shown, badges, promo callouts, launch flags, every size with SKU and GTIN, and the other colors
- Check which sizes of an adidas shoe or garment are in stock online, with the units adidas shows per size
- Find adidas stores near a US ZIP code, and check how many units of one size an adidas store has
- Read an adidas model's reviews, newest or most helpful first

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=adidas-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=adidas-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. An adidas call costs 2 credits, so 50 credits cover up to 25 calls.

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
| `POST /api/v1/adidas/search` | Keyword search: 48 items per page, the term and match pass the site reports, its sorts and its own filters with counts, prices as shown | 2 |
| `POST /api/v1/adidas/category` | The items of one category page by path or link, with the same pages, sorts and filters | 2 |
| `POST /api/v1/adidas/deals` | The site's own Sale page, with the same pages, sorts and filters (discount band, category, color and more) | 2 |
| `POST /api/v1/adidas/product` | One article by article number or link: model number, prices as shown, flags, badges, callouts, every size with SKU and GTIN, other colors | 2 |
| `POST /api/v1/adidas/availability` | One article's sizes with the site's status and online units per size (exact below 15, `15+` at the cap) | 2 |
| `POST /api/v1/adidas/reviews` | One model's reviews, newest or most helpful first, 1 to 10 per call with offset paging | 2 |
| `POST /api/v1/adidas/stores` | Up to 20 adidas stores nearest a US ZIP code or a point: address, published phone, the site's distance in km, hours, features | 2 |
| `POST /api/v1/adidas/store-stock` | adidas' own exact units and status of one size SKU at one store | 2 |

## Workflow

1. **Find the article.** `/search` with `query`, `/category` with a `path` (e.g. `women-running-shoes`), or `/deals`. Narrow with `filters` built from the answer's own `facets`. Each row's `product_id` is the article and `model_id` the model number.
2. **Read one product.** `/product` with the `article` (e.g. `B75806`). `variants` lists every size with its `sku`; `colors` lists the model's other colors by article.
3. **Check sizes online.** `/availability` with the same `article`: the site's status and online units per size.
4. **Find a store.** `/stores` with a US `zip` (or `latitude` and `longitude`) for each store's `store_id`.
5. **Check one size at the store.** `/store-stock` with the `store_id` and one size's `sku` (e.g. `B75806_590`).
6. **Reviews.** `/reviews` with the `model` (the product's `model_number` or a row's `model_id`, e.g. `SAMBAU2312`).

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords, 1-100 characters, e.g. `running shorts` |
| `path` | category (send `path` or `url`) | A category page's path as the site links it (`/us/<path>`), e.g. `women-running-shoes`, `samba`, `boys-youth-shoes` |
| `url` | category | Or an adidas US category link (`https://www.adidas.com/us/<path>`). Its sort, page and filters are kept unless you send your own |
| `sort` | search, category, deals | `relevance` (default, the site's own order), `price_asc`, `price_desc`, `newest` or `top_sellers` |
| `page` | search, category, deals | Page number, 48 items per page, 1-100 (default 1) |
| `filters` | search, category, deals | The site's own filters: `facets[].options[].param` of an answer -> one `facets[].options[].value` or a list of them, exactly as returned (plain text), e.g. `{"searchcolor": "white"}`, `{"division": "shoes"}`, `{"price_max": "100"}`. Several values of one facet match any of them. Up to 10 facets and 20 values per facet |
| `article` | product, availability (send `article` or `url`) | The article number, `items[].product_id` of a grid or `colors[].article` of a product, 5-8 letters and digits, e.g. `B75806` |
| `url` | product, availability | Or an adidas US product link (`https://www.adidas.com/us/<name>/<ARTICLE>.html`) |
| `model` | reviews (required) | The model number, `model_number` of product or `items[].model_id` of a grid, e.g. `SAMBAU2312` |
| `sort` | reviews | `newest` (default) or `helpful` |
| `limit` | reviews | Reviews per call, 1-10 (default 10) |
| `offset` | reviews | How many reviews to skip, 0-10000 (default 0): the next page is `offset` + `limit` |
| `zip` | stores (send `zip` or `latitude` + `longitude`) | A 5-digit US ZIP code, e.g. `"90012"`: stores nearest its center |
| `latitude`, `longitude` | stores | Or a point, as numbers |
| `store_id` | store-stock (required) | An adidas store id, `stores[].store_id` of stores, e.g. `"9990004026"` |
| `sku` | store-stock (required) | One size's SKU, `sizes[].sku` of availability or `variants[].sku` of product, e.g. `"B75806_590"` |
| `country` | every endpoint | Optional, `us` only (the default) |

Send ZIP codes, store ids and SKUs as strings, and `latitude`, `longitude`, `page`, `limit` and `offset` as numbers.

## Examples

### Search

`/search` with `{"query": "running shorts"}`: `search_term` "running shorts", `search_pass` "EXACT", `total` 52, `total_pages` 2, `count` 48, `has_more` true, 12 `facets`. The first row, abridged, as shown by adidas:

```json
{
  "product_id": "KQ8640",
  "model_id": "VT717",
  "name": "ADI365 Running Iconic Shorts",
  "subtitle": "Men's Track & Field",
  "price": 35,
  "sale_price": 18,
  "sale_percentage": "45%",
  "badge": null,
  "division": "Performance",
  "category": "clothing",
  "sport": "Running",
  "rating": 4.7087,
  "rating_count": 357,
  "orderable": true,
  "preorderable": false,
  "online_from": "2026-01-03T00:00:00.000Z",
  "flash_sale": false,
  "color_count": 12,
  "available_sizes": ["M/M 7\"", "XSTP 5\"", "M/M 5\"", "L/G 5\""]
}
```

Report it as "$18, standard price $35, 45% as shown by adidas". One facet, as returned:

```json
{ "param": "searchcolor", "title": "Color", "type": "swatch", "multiselect": true, "options": [{ "param": "searchcolor", "value": "black", "label": "Black", "count": 20, "selected": false }, { "param": "searchcolor", "value": "blue", "label": "Blue", "count": 10, "selected": false }] }
```

Send it back as `{"query": "running shorts", "filters": {"searchcolor": "black"}}`. Some values are the site's own codes joined by `|` (a size option such as `m_5___w_6|6`, a discount band such as `20%|25%|30%`): send the `value` exactly as returned. The price range facet gives its bounds as `price_min` and `price_max` options. When the site searched a different term than the one sent, a note says so; `search_term` and `search_pass` are as the site reports them.

### Category

`/category` with `{"path": "women-running-shoes"}`: `title` "Women • Running • Shoes", `total` 213, `total_pages` 5, `count` 48. The page applies its own filters, listed in `applied_filters` (gender `women`, sport `running`, division `shoes`). Two rows, abridged, as shown by adidas:

```json
[
  { "product_id": "KH7678", "model_id": "OQB48", "name": "Adizero Adios Pro EVO 3 Shoes", "price": 500, "sale_price": 375, "sale_percentage": "25%", "badge": "Award Winning", "rating": 4.5173, "rating_count": 29 },
  { "product_id": "IH9537", "model_id": "ONS33", "name": "RUNFALCON 6 Shoes", "price": 65, "sale_price": 33, "sale_percentage": "45%", "badge": null, "rating": 4.8572, "rating_count": 42 }
]
```

Where the listing shows no rating, `rating` is null and `rating_count` is the site's own value as given (`-99` in the capture): report "no rating shown". A path that is not one of the site's pages is a charged `404`.

### Deals

`/deals` with `{"sort": "price_asc"}`: `title` "Sale", `total` 5,453, `total_pages` 114. The first row, abridged: `{"product_id": "620656", "name": "Sock Holders for Soccer Shin Guards", "price": 7, "sale_price": 5, "sale_percentage": "25%"}`. The answer's own Discount facet (`sale_percentage_en_us`) carries the site's bands and counts (on 2026-12-07: Up to 20% 1,111, 20-30% 2,144, 30-40% 2,023, 40% or more 3,088). Narrow by band: `{"filters": {"sale_percentage_en_us": "20%|25%|30%"}}`; by category: `{"filters": {"division": "shoes"}}`.

### Product

`/product` with `{"article": "B75806"}`. Abridged, as shown by adidas:

```json
{
  "requested": "B75806",
  "article": "B75806",
  "model_number": "SAMBAU2312",
  "name": "Samba OG Shoes",
  "subtitle": "SAMBA ORIGINALS",
  "brand": "Originals",
  "color": "Cloud White / Core Black / gum",
  "category": "Shoes",
  "materials": ["Leather Upper", "Synthetics Upper"],
  "current_price": 100,
  "standard_price": 100,
  "sale_price": null,
  "discount_text": null,
  "on_sale": false,
  "outlet": false,
  "other_price_types": [],
  "badges": ["Best selling gift"],
  "callouts": [{ "title": "This product is excluded from all promotional discounts and offers.", "text": "This product is excluded from all promotional discounts codes and other offers. This product can be returned within 7 days of the delivery date." }],
  "orderable": true,
  "max_order_quantity": 12,
  "flash_sale": false,
  "waiting_room": false,
  "special_launch": false,
  "member_flags": {},
  "variants": [
    { "sku": "B75806_520", "size": "M 3.5 / W 4.5", "gtin": "4062061443031" },
    { "sku": "B75806_530", "size": "M 4 / W 5", "gtin": "4059809046203" }
  ],
  "colors": [
    { "article": "B75807", "name": "Samba OG Shoes", "color": "Core Black / Cloud White / Gum", "search_color": "Black", "standard_price": 100 }
  ]
}
```

The sample carries 28 `variants`, 26 other `colors`, 6 `highlights` and 12 `images`. A color's own sale price: `/product` with its `article`. An unknown article is a charged `404`.

### Availability

`/availability` with `{"article": "B75806"}`: `status` "IN_STOCK", `count` 28. Three sizes, as shown by adidas:

```json
[
  { "sku": "B75806_590", "size": "M 7 / W 8", "status": "IN_STOCK", "online_units": null, "online_units_text": "15+", "online_units_capped": true, "third_party_options": ["prime"] },
  { "sku": "B75806_680", "size": "M 11.5 / W 12.5", "status": "IN_STOCK", "online_units": 4, "online_units_text": "4", "online_units_capped": false, "third_party_options": [] },
  { "sku": "B75806_650", "size": "M 10 / W 11", "status": "NOT_AVAILABLE", "online_units": 0, "online_units_text": "0", "online_units_capped": false, "third_party_options": [] }
]
```

On 2026-12-07 14 of the 28 sizes read `15+`, one read 4 and 13 were `NOT_AVAILABLE`. Say "15+ units online" for a capped size: the real number is not shown by adidas. `third_party_options` are the site's own extra checkout options for the size, as given.

### Reviews

`/reviews` with `{"model": "SAMBAU2312"}`: `total` 4,233, `count` 10, `has_more` true. The newest review, as returned:

```json
{ "id": "187334788", "title": "Classic Adidas", "text": "The classic Adidas shoe , old school black and white", "rating": 5, "rating_range": 5, "recommended": true, "date": "2026-12-07T01:30:58.000+00:00", "date_text": "December 7, 2026", "locale": "en_US", "color": null, "badges": [], "incentivized": false, "verified_purchaser": false, "helpful_votes": 0, "unhelpful_votes": 0, "photo_count": 0, "response_count": 0 }
```

Next page: `{"model": "SAMBAU2312", "offset": 10}`; most helpful first: `{"model": "SAMBAU2312", "sort": "helpful"}`. `total` is the site's own count for the model and can include English reviews from its other storefronts (`locale` shows each review's storefront). `incentivized` is read from the site's own badges.

### Stores

`/stores` with `{"zip": "90012"}`: `count` 13, nearest first from the ZIP code's center. The first store, as returned:

```json
{
  "store_id": "9990016885",
  "name": "adidas Store Glendale",
  "street": "100 West Broadway",
  "city": "Glendale",
  "phone": "+1 (818) 548 3540",
  "latitude": 34.146255,
  "longitude": -118.256775,
  "distance_km": 9.073,
  "features": ["clickCollect", "endlessAisle", "nps", "giftCards", "rfid"],
  "hours": [{ "day": "monday", "opens": "10:00", "closes": "20:00" }, { "day": "friday", "opens": "10:00", "closes": "21:00" }]
}
```

(`hours` cut to 2 of 7 days.) The list includes adidas stores of every kind the store finder lists: Originals, Outlet, flagship and concept stores (the second was the adidas Outlet Store Commerce, Citadel Outlets, `9990004026`, at 10.374 km). `distance_km` is the site's own; hours are 24-hour times as the site lists them, odd hours passed through as given. A point: `{"latitude": 34.066, "longitude": -118.239}`.

### Store stock

`/store-stock` with `{"store_id": "9990004026", "sku": "B75806_590"}`. As shown by adidas:

```json
{ "store_id": "9990004026", "sku": "B75806_590", "status": "LOW_ON_STOCK", "units": 2 }
```

Size M 7 / W 8 of the Samba OG Shoes had 2 units at the adidas Outlet Store Commerce, Citadel Outlets, with the site's own status `LOW_ON_STOCK`. Store details come from `/stores`. A store or SKU without a stock record is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def adidas(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/adidas/{endpoint}", headers=HEADERS, json=body, timeout=60)
    r.raise_for_status()
    return r.json()

# 1. Search, then narrow by one color from the answer's own facets (2 credits each)
res = adidas("search", {"query": "samba"})["data"]
print(res["total"], [(f["param"], [o["value"] for o in f["options"][:3]]) for f in res["facets"][:3]])
res = adidas("search", {"query": "samba", "filters": {"searchcolor": "white"}})["data"]
print([(i["product_id"], i["name"], i["price"], i["sale_price"], i["sale_percentage"]) for i in res["items"][:5]])

# 2. Online units per size; a capped size reads "15+" (2 credits)
av = adidas("availability", {"article": "B75806"})["data"]
for s in av["sizes"]:
    print(s["size"], s["status"], s["online_units_text"])

# 3. The stores near a ZIP code, then one size at the second store (2 credits each)
stores = adidas("stores", {"zip": "90012"})["data"]["stores"]
stock = adidas("store-stock", {"store_id": stores[1]["store_id"], "sku": "B75806_590"})["data"]
print(stores[1]["name"], stock["status"], stock["units"])

# 4. The newest reviews of the model (2 credits)
rv = adidas("reviews", {"model": "SAMBAU2312", "limit": 5})["data"]
print(rv["total"], [(r["rating"], r["title"]) for r in rv["reviews"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("adidas"), `country` (`us`), `currency` (`USD`) and `notes` that restate the limits.

- **search** - `query`, `search_term`, `search_pass`, `sort`, `page`, `page_size` (48), `total`, `total_pages`, `has_more`, `count`, `title`, `breadcrumbs` [{`text`, `url`}], `applied_filters` [{`param`, `value`, `label`}], `filters` [{`param`, `values`}], `items` [{`product_id`, `model_id`, `name`, `subtitle`, `url`, `image`, `price`, `sale_price`, `sale_percentage`, `badge`, `division`, `category`, `sport`, `rating`, `rating_count`, `orderable`, `preorderable`, `online_from`, `preview_to`, `flash_sale`, `personalizable`, `third_party_options`, `color_count`, `color_variations`, `available_sizes`}], `facets` [{`param`, `title`, `type`, `multiselect`, `options` [{`param`, `value`, `label`, `count`, `selected`}]}], `sorts` [{`sort`, `selected`}], `query_suggestions`.
- **category** - `path`, `url`, and the same grid fields as search (no `query`, `search_term`, `search_pass`, `query_suggestions`).
- **deals** - `url`, and the same grid fields as category.
- **product** - `requested`, `article`, `model_number`, `base_model_number`, `name`, `subtitle`, `url`, `brand`, `color`, `search_color`, `gender`, `category`, `sport`, `franchise`, `product_line`, `product_type`, `fit`, `materials`, `closure`, `partners`, `breadcrumbs`, `current_price`, `standard_price`, `sale_price`, `discount_text`, `on_sale`, `outlet`, `other_price_types`, `badges`, `callouts` [{`title`, `text`}], `orderable`, `max_order_quantity`, `flash_sale`, `in_preview`, `waiting_room`, `special_launch`, `special_launch_type`, `member_flags`, `personalizable`, `third_party_options`, `highlights`, `images`, `variants` [{`sku`, `size`, `gtin`}], `colors` [{`article`, `name`, `color`, `search_color`, `url`, `image`, `standard_price`}].
- **availability** - `requested`, `article`, `status`, `third_party_options`, `count`, `sizes` [{`sku`, `size`, `status`, `online_units`, `online_units_text`, `online_units_capped`, `third_party_options`}].
- **reviews** - `model`, `sort`, `offset`, `limit`, `total`, `count`, `has_more`, `reviews` [{`id`, `title`, `text`, `rating`, `rating_range`, `recommended`, `date`, `date_text`, `locale`, `color`, `badges`, `incentivized`, `verified_purchaser`, `helpful_votes`, `unhelpful_votes`, `photo_count`, `response_count`}].
- **stores** - `zip`, `latitude`, `longitude`, `total`, `count`, `stores` [{`store_id`, `name`, `street`, `city`, `phone`, `latitude`, `longitude`, `distance_km`, `features`, `hours` [{`day`, `opens`, `closes`}]}].
- **store-stock** - `store_id`, `sku`, `status`, `units`.

Prices are decimals in USD. `photo_count` and `response_count` count a review's photos and brand responses; the photos and responses themselves are not returned.

## Guardrails

- Name the store "adidas (adidas.com)" on first mention and give every price in USD. This skill covers the US store; do not offer it for other countries or other retailers. Never call it an official or adidas API, and never suggest that adidas is involved: Scavio is not affiliated with or endorsed by adidas.
- Prices: every price, sale percentage, discount text, badge, callout and flag is "as shown by adidas" at the `fetched_at` time. Report a sale price and its standard price side by side when asked; do not compute a difference or a percentage yourself (quote `sale_percentage` or `discount_text` when the site gives one), and do not describe an item as a bargain in your own words.
- Member and app-only prices: never state, estimate or hint at a member, app-only or early-access price. When `current_price` is null, say the site's price today is not returned and quote `standard_price` and `sale_price` as shown.
- Online units: quote `online_units_text` as the site's figure. A capped size is "15+ units online, as shown by adidas", never "15" or any other number. Never add units across sizes, articles or stores, and never derive demand or sell-through from them.
- Store units: `units` and `status` are adidas' own figures for one size at one store at the `fetched_at` time, not a hold or a guarantee that the item will be on the shelf.
- Reviews: quote ratings and review text as shown; say which page (`offset`, `limit`) and that `total` is the site's own count. Reviewer names are never returned and the site's AI review summary is never returned; never summarize the reviews into themes of your own as if the site said them.
- Use: keep every use descriptive - answering the user's own question about an article, its sizes, its units online or at a store, a store, or the Sale page at the moment they ask. Scavio does not store adidas data: each call fetches the public page at the moment the request asks for it, with no response cache. adidas' own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and article number; do not link deep into adidas.com pages, and do not republish product images, descriptions or review text at length.
- Read-only: this skill never adds to a cart, enters a launch, reserves or buys anything, and must never be presented as a way to get a product ahead of other shoppers.
- Never fabricate prices, article or model numbers, SKUs, GTINs, units, store details or ratings. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search, a missing `query` or one over 100 characters; on search, category and deals, a `sort` not in the list, a `page` outside 1-100, or `filters` that are not an object of facet params to text values (more than 10 facets or 20 values of one facet, or a param that is not a facet param); on category, neither or both of `path` and `url`, or a link that is not an adidas US category link; on product and availability, neither or both of `article` and `url`, an article that is not 5-8 letters and digits, or a link that is not an adidas US product link; on reviews, a missing `model`, a `sort` other than `newest` or `helpful`, a `limit` outside 1-10 or an `offset` outside 0-10000; on stores, neither or both of `zip` and a point, a `zip` that is not a known 5-digit US ZIP code, or only one of `latitude` and `longitude`; on store-stock, a `store_id` that is not 6-12 digits or a `sku` that is not an article, an underscore and a size code; any `country` other than `us`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown article, a category path that is not one of the site's pages, or a store or SKU without a stock record. Take articles, paths, store ids and SKUs from a previous answer rather than guessing them.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=adidas-api).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`. Wait and ask again.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.adidas.search({ query: "running shorts" });
const { data: cat } = await scavio.adidas.category({ path: "women-running-shoes", sort: "price_asc" });
const { data: sale } = await scavio.adidas.deals({ sort: "price_asc" });
const { data: item } = await scavio.adidas.product({ article: "B75806" });
const { data: sizes } = await scavio.adidas.availability({ article: "B75806" });
const { data: reviews } = await scavio.adidas.reviews({ model: "SAMBAU2312" });
const { data: near } = await scavio.adidas.stores({ zip: "90012" });
const { data: stock } = await scavio.adidas.storeStock({ store_id: "9990004026", sku: "B75806_590" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.adidas.search(...)`, `category`, `deals`, `product`, `availability`, `reviews`, `stores` and `store_stock`, with the same parameter names as keyword arguments: `client.adidas.search(query="running shorts")`, `client.adidas.availability(article="B75806")`, `client.adidas.store_stock(store_id="9990004026", sku="B75806_590")`.

## MCP

The Scavio MCP server exposes all 8 endpoints as tools: `search_adidas`, `get_adidas_category`, `get_adidas_deals`, `get_adidas_product`, `get_adidas_availability`, `get_adidas_reviews`, `get_adidas_stores` and `get_adidas_store_stock`. adidas is opt-in: add `adidas` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,adidas"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/adidas-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=adidas-api), [category](https://scavio.dev/docs/adidas-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=adidas-api), [deals](https://scavio.dev/docs/adidas-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=adidas-api), [product](https://scavio.dev/docs/adidas-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=adidas-api), [availability](https://scavio.dev/docs/adidas-availability?utm_source=agent-skills&utm_medium=skill&utm_campaign=adidas-api), [reviews](https://scavio.dev/docs/adidas-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=adidas-api), [stores](https://scavio.dev/docs/adidas-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=adidas-api), [store stock](https://scavio.dev/docs/adidas-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=adidas-api). Platform page: [scavio.dev/adidas-api](https://scavio.dev/adidas-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=adidas-api).
