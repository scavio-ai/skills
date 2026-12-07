---
name: under-armour-api
description: Under Armour API for Under Armour (underarmour.com, the sportswear brand's own store; the US store for every endpoint and the German store underarmour.de, in German and EUR, for search and product) - what an Under Armour hoodie, shoe or piece of gear costs on the brand's own store today and how many units Under Armour itself shows online for every color, size and length, as shown by Under Armour - the price today and the site's own list price, the site's own promotion callouts with their end date as written, badges, and every SKU with its UPC, color, size, length, price, list price, Under Armour's own EXACT online units, orderable and preorder flags and the site's per-order limit, plus every color with its colorway, hex code and prices, sizes, lengths, features, specs, care, the site's feature icons and the rating summary (on 2026-12-07 the UA Rival Fleece Men's Hoodie, style 1379861, read $22.78 in Marine OD Green / White beside a list price of $60, as shown, with 9 colors, 59 SKUs and 399 units online in size SM; on underarmour.de the UA Icon Fleece women's hoodie read 65 EUR in Ultimate Black / White with 56 units online in size M); keyword search, 24 items per page with paging, in 2 sorts on the US store (now trending, price low to high) with the site's own refinement boxes and their counts (gender, product type, category, sport, color, size, size range, fit, team, collection, age group, features and more) as filters, up to 3 at a time, standing in for category pages; the first 10 reviews of a product with the site's own rating average, total, distribution, recommendation counts, secondary averages (size, comfort) and question and answer counts; Under Armour's own store directory by country and region, and one store with address, the store's published phone, weekly and special hours, coordinates, store type and in-store pickup flag. 5 endpoints, 1 credit each. Search on the German store keeps the site's own order with no filters; reviews, stores and store are US only; no category pages, store stock, ZIP store finder, search suggestions, reviews past the first 10 or reviewer names.
version: 1.0.0
tags: under-armour, underarmour, under-armour-api, underarmour-api, under-armour-product-data, under-armour-prices, under-armour-sale, under-armour-stock, under-armour-stock-checker, under-armour-size-stock, under-armour-inventory, under-armour-hoodies, under-armour-shoes, under-armour-reviews, under-armour-stores, under-armour-store-locator, under-armour-factory-house, under-armour-brand-house, ua-rival-fleece, ua-icon-fleece, under-armour-germany, underarmour-de, sportswear, athletic-apparel, activewear, hoodies, size-availability, product-search, product-data, upc, product-reviews, store-hours, ecommerce, usd, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/underarmour-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=under-armour-api
---

# Under Armour API (underarmour) - Prices, Exact Online Stock per Size, Reviews, Stores

Read Under Armour (underarmour.com), the sportswear brand's own store: keyword search with the site's own refinements, one style with every color and every SKU and Under Armour's own online units for each, the first 10 reviews of a product, and Under Armour's own stores. All 5 endpoints return structured JSON and cost 1 credit each.

`country` picks the store: `us` (the default: underarmour.com/en-us, USD) or `de` (underarmour.de/de-de, EUR, in German). Search and product cover both stores; reviews, stores and store cover the US store only. Scavio is not affiliated with or endorsed by Under Armour; this skill reads the public pages of the store on request.

**The job this skill is for: what an Under Armour style costs on the brand's own store today, and how many units Under Armour itself shows online for every color, size and length, as shown by Under Armour.** Search rows carry `style_id`, `name`, `sub_header`, the site's own `price_min` / `price_max` and `list_price_min` / `list_price_max`, `members_only`, `orderable`, `badges`, `promotions`, the `product_path` to read it and every color with its own prices. `/product` adds every SKU as `variants` with its UPC, color, size, length, price, list price and Under Armour's EXACT `online_units`, every color with its colorway, sizes, lengths, features, specs, care, icons and the rating summary.

Eight limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint on every store is 1 credit. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Search is slow and sometimes fails at the source.** It usually takes 12 to 75 s and can take up to about 135 s: allow a client timeout of 180 s on search. When Under Armour does not answer in time the call fails and is not charged; asking again a little later usually works. Product, reviews, stores and store answer in a few seconds.
- **Prices are as shown by Under Armour**, in the store's own currency. `price` is the price a SKU sells at today and `list_price` the site's own list price (the same figure when nothing is reduced). `promotions` are the site's own callouts with their details and end date as written (e.g. "Ends 12/14"). Scavio computes no saving. On a product, `price_min` / `price_max` and `list_price_min` / `list_price_max` are the range of its SKUs' own prices as shown (each color carries its own range); for one color and size, quote `variants[].price`.
- **Members-only and exclusive items carry no price.** `members_only` is the site's own flag for an item or color sold to signed-in members only, and `exclusive_type` marks a SKU the site sells as exclusive: neither carries a price here.
- **Online units are Under Armour's own exact figures.** `variants[].online_units` is the site's count of units available to sell online for one SKU (color, size and length), as the page gives it, never derived and never totalled. `purchase_limit` is the site's per-order limit, not a unit count.
- **No category pages: the refinements stand in for them.** Search takes the site's own refinement boxes as `filters`: `facets[].id` with ONE of its `facets[].values[].value`, as returned, up to 3 filters (e.g. `{"gender": "Womens"}`, `{"subsilhouette": "Hoodies and Sweatshirts"}`). Price ranges and rating boxes come back in `reference_facets` for reference only and are not offered as filters.
- **The German store differs.** On `de`, search and product only. German search returns the site's own default order with no other sort and takes no filters; its refinement boxes are listed in `reference_facets` for reference only. Features, specs, sub headers and icons come in German, prices in EUR; style and color names often stay in English (the UA Icon Fleece is "Hoodie für Damen", in "Ultimate Black / White").
- **Reviews are the first 10 only.** `/reviews` returns the site's own totals and the first 10 reviews in the site's own order; later pages are not available. Reviewer names, nicknames and locations are never returned.

Not available: category pages, store stock (per-store stock of a product), a ZIP or nearby store finder, search suggestions, reviews past the first 10, reviewer names, the UK and other country stores, reviews and stores on the German store, price history, orders, carts and checkout.

Why not the official API: Under Armour offers no public developer API for product or stock data. This skill reads the public pages of the store on request instead, with no account.

See also: other brands' own stores `nike-api`, `adidas-api`, `on-running-shoes-api`, `crocs-api`; multi-brand sporting goods stores, where they carry the same Under Armour style, `dicks-sporting-goods-api`, `scheels-api`, `academy-sports-api`. Compare only the same style, color and size, each with its date and currency.

## When to trigger

Use this skill when the user asks to:
- Search Under Armour by keyword (hoodie, running shoes, Rival Fleece) with prices and list prices as shown, the site's own promotions and badges, and every color of each style
- Narrow an Under Armour search with the site's own refinements (gender, product type, sport, color, size, fit, team, collection, features) in place of a category page
- Read one Under Armour style: every color with its colorway and prices, every SKU with its UPC, size and length, features, specs, care and the rating summary
- Check which sizes and lengths of an Under Armour item are in stock online, with the units Under Armour shows per SKU
- Read the same Under Armour style on the German store, in EUR
- Read the rating summary and the first 10 reviews of an Under Armour product
- List Under Armour's own stores (Brand Houses and Factory Houses) in a US state or another country, or read one store's address, phone and hours

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=under-armour-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=under-armour-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. An Under Armour call costs 1 credit, so 50 credits cover up to 50 calls.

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
| `POST /api/v1/underarmour/search` | The site's search results for the words typed: 24 per page with paging, the site's total, 2 sorts on the US store, the site's own refinement boxes with counts, usable as filters (US store); allow 180 s | 1 |
| `POST /api/v1/underarmour/product` | One style by path or link: price and list price ranges as shown, promotions, every color, every SKU with UPC, size, length, price and exact online units, features, specs, care, rating summary | 1 |
| `POST /api/v1/underarmour/reviews` | The site's rating average, total, distribution, recommendation counts, secondary averages and question and answer counts, with the first 10 reviews (US store) | 1 |
| `POST /api/v1/underarmour/stores` | Under Armour's own store directory: every country with its regions, or one region's stores with their ids (US store) | 1 |
| `POST /api/v1/underarmour/store` | One store: name, store type, address, the store's published phone, weekly and special hours, coordinates, in-store pickup flag (US store) | 1 |

## Workflow

1. **Find the style.** `/search` with a `query`. Narrow with `filters` built from the answer's own `facets`; page with `page`. Each row's `product_path` is the product.
2. **Read one style.** `/product` with that `path`. `variants` lists every SKU with its online units; send `color` (a `colors[].color` code such as `390`) to narrow `variants` to one color.
3. **Another market.** Search on `de` and send that answer's `product_path` with `country` `de`: the German store has its own product paths.
4. **Reviews.** `/reviews` with the same US `path`.
5. **A store.** `/stores` without `region` for the directory, then with one `regions[].region` (e.g. `US/TX`) for its stores, then `/store` with a `store_id` from that list.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | The words typed into the site's search box, 1-100 characters, e.g. `hoodie` |
| `sort` | search | US store: `now_trending` (default, the site's own order) or `price_low_high`. German store: `now_trending` only |
| `page` | search | Page number, 1-100 (default 1), 24 items per page. A page past the last answers an empty page with a note |
| `filters` | search | US store only. The site's own refinements: `facets[].id` of an answer -> ONE of its `facets[].values[].value`, as returned, e.g. `{"icons": "Keeps You Warm"}`, `{"gender": "Womens"}`, `{"subsilhouette": "Hoodies and Sweatshirts"}`. One value per filter, up to 3 filters. `price` and `starRating` are not offered |
| `path` | product, reviews (send `path` or `url`) | A product path as the site links it: `items[].product_path` of search, e.g. `/p/ua_rival_fleece_mens_hoodie/1379861.html`. Take it from an answer: the name part must be the site's own |
| `url` | product, reviews | Or a product link, e.g. `https://www.underarmour.com/en-us/p/ua_rival_fleece_mens_hoodie/1379861.html`; on product its store picks the market (`underarmour.de/de-de` for Germany). Reviews: US links only |
| `color` | product | Optional: one color code as `colors[].color` gives it (three characters, e.g. `001`) to narrow `variants` and `colors` to that color |
| `country` | every endpoint | Search and product: `us` (default) or `de`. Reviews, stores and store: `us` only |
| `region` | stores | Omit for the directory; send one `regions[].region` as the directory gives it (e.g. `US/MD`, `US/TX`, `CA/ON`, or a whole-country entry such as `AE/*`) for that region's stores |
| `store_id` | store (send `store_id` or `url`) | A store id as `stores[].store_id` gives it, e.g. `UABH-10300LPPS2` |
| `url` | store | Or a store page link, e.g. `https://www.underarmour.com/en-us/stores/detail/UABH-10300LPPS2/` |

Send paths, filter values, regions and store ids as strings, and `page` as a number.

## Examples

### Search

`/search` with `{"query": "hoodie", "filters": {"icons": "Keeps You Warm"}}`: `total` 267, `total_pages` 12, `page_size` 24, `has_more` true, 13 `facets`. One row, abridged, as shown by Under Armour:

```json
{
  "style_id": "1379861",
  "name": "UA Rival Fleece",
  "sub_header": "Men's Hoodie",
  "product_path": "/p/ua_rival_fleece_mens_hoodie/1379861.html",
  "price_min": 22.78,
  "price_max": 22.78,
  "list_price_min": 60,
  "list_price_max": 60,
  "members_only": false,
  "exclusive_type": null,
  "orderable": true,
  "badges": [],
  "promotions": [{ "message": "UA Holiday Countdown Sale", "details": "Priced as marked. Select styles only. Cannot be combined with other offers, including ID.me. Ends 12/14.", "ends": "12/14" }],
  "color_count": 4,
  "colors": [
    { "color": "390", "name": "Green", "hex": "565543", "orderable": true, "members_only": false, "price_min": 22.78, "price_max": 22.78, "list_price_min": 60, "list_price_max": 60 },
    { "color": "015", "name": "Gray", "hex": "a2a8ae", "orderable": true, "members_only": false, "price_min": 31.18, "price_max": 31.18, "list_price_min": 60, "list_price_max": 60 }
  ]
}
```

Report it as "$22.78, list price $60, as shown by Under Armour, with the site's UA Holiday Countdown Sale callout ending 12/14". One facet, abridged, as returned:

```json
{ "id": "gender", "name": "Gender", "values": [{ "value": "Mens", "count": 113, "selected": false }, { "value": "Womens", "count": 50, "selected": false }, { "value": "Boys", "count": 81, "selected": false }] }
```

Send it back as `{"query": "hoodie", "filters": {"icons": "Keeps You Warm", "gender": "Womens"}}`. Other facets on that answer include `subsilhouette` (product type), `enduse` (sport), `colorgroup`, `size`, `length` (size range: Regular, Tall), `fittype`, `team`, `merchCollection`, `agegroup` and `subsubsilhouette`. A filter value the site does not offer for these words is a charged `404`; words that match nothing answer `total` 0 with a note.

### Product

`/product` with `{"path": "/p/ua_rival_fleece_mens_hoodie/1379861.html"}`. Abridged, as shown by Under Armour:

```json
{
  "requested": "/p/ua_rival_fleece_mens_hoodie/1379861.html",
  "style_id": "1379861",
  "name": "UA Rival Fleece",
  "sub_header": "Men's Hoodie",
  "gender": "Mens",
  "division": "Apparel",
  "silhouette": "Tops",
  "fit_type": "Regular",
  "currency": "USD",
  "price_min": 22.78,
  "price_max": 32.38,
  "list_price_min": 60,
  "list_price_max": 60,
  "members_only": false,
  "exclusive_type": null,
  "orderable": true,
  "promotions": [{ "message": "UA Holiday Countdown Sale", "details": "Priced as marked. Select styles only. Cannot be combined with other offers, including ID.me. Ends 12/14.", "ends": "12/14" }],
  "features": ["Ultra-soft cotton-blend fleece with brushed inside for extra warmth", "Front kangaroo pocket", "Ribbed cuffs & bottom hem"],
  "specs": ["Style #: 1379861", "80% Cotton/20% Polyester", "Imported"],
  "icons": ["Keeps You Warm", "Anti-Odor"],
  "breadcrumbs": ["Men", "Shirts & Tops"],
  "rating": { "average": 4.8, "count": 1730 },
  "lengths": [{ "length": "R", "orderable": true }, { "length": "T", "orderable": true }],
  "color_count": 9,
  "colors": [{ "color": "390", "name": "Green", "colorway": "Marine OD Green / White", "hex": "565543", "orderable": true, "new_color": false, "members_only": false, "price_min": 22.78, "price_max": 22.78, "list_price_min": 60, "list_price_max": 60 }],
  "sku_count": 59,
  "variants": [
    { "sku": "1379861-390-SM", "upc": "196884206482", "color": "390", "size": "SM", "length": "R", "price": 22.78, "list_price": 60, "online_units": 399, "orderable": true, "preorderable": false, "purchase_limit": 22, "exclusive_type": null },
    { "sku": "1379861-015-XLT", "upc": "197780913689", "color": "015", "size": "XLT", "length": "T", "price": 31.18, "list_price": 60, "online_units": 3, "orderable": true, "preorderable": false, "purchase_limit": 3, "exclusive_type": null },
    { "sku": "1379861-390-4XL", "upc": "196884206420", "color": "390", "size": "4XL", "length": "R", "price": 22.78, "list_price": 60, "online_units": 0, "orderable": false, "preorderable": false, "purchase_limit": 22, "exclusive_type": null }
  ]
}
```

The style reads $22.78 to $32.38 across its colors, list price $60, as shown. Report a SKU as "399 units online for Marine OD Green / White, size SM, at $22.78 (list price $60), as shown by Under Armour". Send `{"path": "/p/ua_rival_fleece_mens_hoodie/1379861.html", "color": "390"}` for that color's SKUs only. An unknown style is a charged `404`.

On the German store, `{"path": "/p/ua-icon-fleece/6013544.html", "country": "de"}`: `currency` "EUR", `language` "de", `sub_header` "Hoodie für Damen", 5 colors, 30 SKUs. Ultimate Black / White (`009`) read 65 EUR with 56 units online in size `MD` (`sizes[].name` "M"); Claret / White read 51.97 EUR beside a list price of 65 EUR. Features, specs and icons come in German (`"Hält dich warm"`, `"Artikelnr.: 6013544"`).

### Reviews

`/reviews` with `{"path": "/p/ua_rival_fleece_mens_hoodie/1379861.html"}`: `average` 4.83, `total` 1730, `distribution` 5 stars 1527, 4 stars 156, 3 stars 19, 2 stars 12, 1 star 16, `recommended` {yes 1603, no 47}, `secondary_averages` Size 4.22 and Comfort 6.36 (out of 7), `question_count` 19, `answer_count` 22, `count` 10. One review, as returned:

```json
{
  "review_id": "274790251",
  "rating": 5,
  "title": "Comfy",
  "text": "This hoodie is soft and comfy",
  "submitted_at": "2026-12-06T21:29:02.000+00:00",
  "recommended": true,
  "ratings_only": false,
  "syndicated": false,
  "featured": false,
  "badges": [],
  "secondary_ratings": [{ "id": "Comfort", "value": 7, "range": 7 }, { "id": "Size", "value": 4, "range": 7 }],
  "helpful_yes": 0,
  "helpful_no": 0,
  "photo_count": 0,
  "brand_responses": []
}
```

These are the first 10 reviews only; there is no way to page further. Quote `average` and `total` as the site's own figures and do not write a summary of reviews you were not given.

### Stores and store

`/stores` with `{"region": "US/TX"}`: `title` "United States - Texas", `count` 14. Rows carry `store_id`, `name` and `url` only (address, phone and hours come from `/store`), e.g. `{"store_id": "UABH-8687NCESE7", "name": "Under Armour Brand House - NorthPark Center"}` and `{"store_id": "22", "name": "Under Armour Factory House - Houston Premium Outlets"}`. Without `region`, the directory lists every country with its regions (`countries[].regions[].region`).

`/store` with `{"store_id": "UABH-10300LPPS2"}`. Abridged, as the page gives it:

```json
{
  "store_id": "UABH-10300LPPS2",
  "store_number": "531",
  "name": "Under Armour Brand House - Columbia",
  "store_type": "Brand House",
  "in_store_pickup": true,
  "address": { "street": "10300 Little Patuxent Parkway", "street2": "Space 2233", "city": "Columbia", "state": "MD", "postal_code": "21044", "country": "US" },
  "phone": "4433937188",
  "hours": [{ "day": "monday", "hours": "10:00 AM - 08:00 PM" }, { "day": "sunday", "hours": "11:00 AM - 07:00 PM" }],
  "special_hours": [{ "date": "12/07/2026", "hours": "10:00 AM-9:00 PM" }],
  "latitude": 39.215571,
  "longitude": -76.8601
}
```

These are Under Armour's own stores only, not other retailers that sell Under Armour. `in_store_pickup` is the store's own flag, not stock of any product. Take store ids and regions from a previous answer rather than guessing them.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def ua(endpoint, body, timeout=30):
    r = requests.post(f"{BASE}/api/v1/underarmour/{endpoint}", headers=HEADERS, json=body, timeout=timeout)
    r.raise_for_status()
    return r.json()

# 1. Search, narrowed by the answer's own refinements (1 credit, allow 180 s)
res = ua("search", {"query": "hoodie", "filters": {"icons": "Keeps You Warm"}}, timeout=180)["data"]
print(res["total"], [(f["id"], [v["value"] for v in f["values"][:3]]) for f in res["facets"]])
print([(i["name"], i["sub_header"], i["price_min"], i["list_price_min"]) for i in res["items"][:5]])

# 2. Online units for every SKU of one color (1 credit)
item = ua("product", {"path": "/p/ua_rival_fleece_mens_hoodie/1379861.html", "color": "390"})["data"]
for v in item["variants"]:
    print(v["size"], v["length"], v["upc"], v["price"], v["online_units"])

# 3. The rating summary and the first 10 reviews (1 credit)
rev = ua("reviews", {"path": "/p/ua_rival_fleece_mens_hoodie/1379861.html"})["data"]
print(rev["average"], rev["total"], [(r["rating"], r["title"]) for r in rev["reviews"]])

# 4. A region's stores, then one store's hours (1 credit each)
stores = ua("stores", {"region": "US/TX"})["data"]["stores"]
shop = ua("store", {"store_id": stores[0]["store_id"]})["data"]
print(shop["name"], shop["address"], shop["phone"], shop["hours"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Under Armour") and `notes` that restate the limits; search, product and reviews also carry `country`, `language` and `currency`.

- **search** - `query`, `url`, `sort`, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `filters` [{`id`, `value`}], `items` [search row], `facets` [{`id`, `name`, `values` [{`value`, `count`, `selected`}]}], `reference_facets` (same shape), `sorts` [{`id`, `label`}].
- **search row** - `style_id`, `name`, `sub_header`, `product_path`, `url`, `image`, `price_min`, `price_max`, `list_price_min`, `list_price_max`, `members_only`, `exclusive_type`, `orderable`, `preorderable`, `coming_soon_message`, `badges`, `promotions` [{`message`, `details`, `ends`}], `color_count`, `colors` [{`color`, `name`, `hex`, `orderable`, `members_only`, `price_min`, `price_max`, `list_price_min`, `list_price_max`, `image`}].
- **product** - `requested`, `style_id`, `name`, `sub_header`, `gender`, `division`, `silhouette`, `fit_type`, `url`, `product_path`, `price_min`, `price_max`, `list_price_min`, `list_price_max`, `members_only`, `exclusive_type`, `orderable`, `preorderable`, `preorder_message`, `coming_soon_message`, `badges`, `promotions`, `description`, `features`, `specs`, `care`, `icons`, `breadcrumbs`, `rating` {`average`, `count`}, `image`, `sizes` [{`size`, `name`, `orderable`}], `lengths` [{`length`, `orderable`}], `color_count`, `colors` [{`color`, `name`, `colorway`, `hex`, `orderable`, `new_color`, `members_only`, `price_min`, `price_max`, `list_price_min`, `list_price_max`, `promotions`, `image`}], `sku_count`, `variants` [{`sku`, `upc`, `color`, `size`, `length`, `price`, `list_price`, `online_units`, `orderable`, `preorderable`, `purchase_limit`, `exclusive_type`}].
- **reviews** - `requested`, `style_id`, `url`, `average`, `total`, `distribution` [{`rating`, `count`}], `recommended` {`yes`, `no`}, `secondary_averages` [{`id`, `average`, `range`}], `question_count`, `answer_count`, `count`, `reviews` [{`review_id`, `rating`, `title`, `text`, `submitted_at`, `recommended`, `ratings_only`, `syndicated`, `featured`, `badges`, `secondary_ratings` [{`id`, `value`, `range`}], `helpful_yes`, `helpful_no`, `photo_count`, `brand_responses` [{`text`, `date`}]}].
- **stores** - `url`, `region`; without region: `country_count`, `region_count`, `countries` [{`country`, `regions` [{`region`, `name`, `url`}]}]; with region: `title`, `count`, `stores` [{`store_id`, `name`, `url`}].
- **store** - `store_id`, `store_number`, `name`, `store_type`, `in_store_pickup`, `url`, `address` {`street`, `street2`, `city`, `state`, `postal_code`, `country`}, `phone`, `hours` [{`day`, `hours`}], `special_hours` [{`date`, `hours`}], `latitude`, `longitude`.

Prices are numbers in the store's currency. `total` on search counts styles, one row per style; `sku_count` counts SKUs (color x size x length).

## Guardrails

- Name the store "Under Armour (underarmour.com)" or "Under Armour Germany (underarmour.de)" on first mention, and give every price in the answer's `currency`. Never call this an official Under Armour API, and never suggest that Under Armour is involved: Scavio is not affiliated with or endorsed by Under Armour.
- Prices: every price, list price, promotion, badge and flag is "as shown by Under Armour" at the `fetched_at` time. Report a price and its list price side by side when asked; do not compute a difference or a percentage yourself, and do not describe an item as a bargain in your own words. Quote a promotion's end date exactly as written. Never convert between currencies.
- Members-only and exclusive items: say the site sells them to signed-in members only or as exclusive, and that they have no price here.
- Online units: quote `online_units` as the site's figure for one SKU at the `fetched_at` time, not a hold or a guarantee. Never add units across SKUs, colors, styles or stores, never treat `purchase_limit` as stock, and never derive demand or sell-through from them.
- Search: say a filtered search uses the site's own refinements, and that there are no category pages here.
- Reviews: quote the site's own average and totals, and say the reviews are the first 10 the page gives. Never name or describe a reviewer.
- Stores: Under Armour's own stores only; never present them as every place that sells Under Armour, and never claim a store has a product in stock.
- Use: keep every use descriptive - answering the user's own question about a style, its colors and sizes, its units online, its reviews or a store at the moment they ask. Scavio does not store Under Armour data: each call fetches the public page at the moment the request asks for it, with no response cache. Under Armour's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name, color and style id; do not link deep into Under Armour pages, and do not republish product images, descriptions or review text at length.
- Read-only: this skill never adds to a cart, reserves or buys anything.
- Never fabricate prices, ids, UPCs, units, reviews or store details. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a `country` other than `us` or `de`; reviews, stores or store with any `country` other than `us`; on search, a missing `query` or one over 100 characters, a `sort` the store does not offer, a `page` outside 1-100, `filters` that are not an object of facet ids to one value, more than 3 filters, a `price` or `starRating` filter, or any filter on the German store; on product and reviews, neither or both of `path` and `url`, a path that is not a product path, a link not on underarmour.com/en-us or underarmour.de/de-de, a link on another store than `country`, or a `color` that is not a color code; on stores, a `region` not in the directory's form; on store, neither or both of `store_id` and `url`, or a store id not in the site's form.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown style, a filter value the site does not offer for these words, or a region or store id the directory does not list. Take paths, filter values, regions and store ids from a previous answer on the same store rather than guessing them.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=under-armour-api).
- `502` and `503` mean the store could not be read right now. They are not charged; a `503` carries `Retry-After`. Scavio already retries a failed attempt once before answering. On search this happens more often than on the other endpoints: wait a little and ask again, which usually works.
- Search usually takes 12 to 75 s and can take up to about 135 s: allow a client timeout of 180 s on search before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.underarmour.search({ query: "hoodie", filters: { icons: "Keeps You Warm" } });
const { data: item } = await scavio.underarmour.product({ path: "/p/ua_rival_fleece_mens_hoodie/1379861.html" });
const { data: de } = await scavio.underarmour.product({ path: "/p/ua-icon-fleece/6013544.html", country: "de" });
const { data: rev } = await scavio.underarmour.reviews({ path: "/p/ua_rival_fleece_mens_hoodie/1379861.html" });
const { data: tx } = await scavio.underarmour.stores({ region: "US/TX" });
const { data: shop } = await scavio.underarmour.store({ store_id: "UABH-10300LPPS2" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.underarmour.search(...)`, `product`, `reviews`, `stores` and `store`, with the same parameter names as keyword arguments: `client.underarmour.search(query="hoodie", filters={"gender": "Womens"})`, `client.underarmour.product(path="/p/ua-icon-fleece/6013544.html", country="de")`, `client.underarmour.reviews(path="/p/ua_rival_fleece_mens_hoodie/1379861.html")`, `client.underarmour.stores(region="US/MD")`, `client.underarmour.store(store_id="UABH-10300LPPS2")`. Both SDKs already allow at least 180 s on search; the other endpoints keep the client's own timeout.

## MCP

The Scavio MCP server exposes all 5 endpoints as tools: `search_underarmour`, `get_underarmour_product`, `get_underarmour_reviews`, `get_underarmour_stores` and `get_underarmour_store`. Under Armour is opt-in: add `underarmour` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,underarmour"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/underarmour-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=under-armour-api), [product](https://scavio.dev/docs/underarmour-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=under-armour-api), [reviews](https://scavio.dev/docs/underarmour-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=under-armour-api), [stores](https://scavio.dev/docs/underarmour-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=under-armour-api), [store](https://scavio.dev/docs/underarmour-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=under-armour-api). Platform page: [scavio.dev/underarmour-api](https://scavio.dev/underarmour-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=under-armour-api).
