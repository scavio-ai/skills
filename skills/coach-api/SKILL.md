---
name: coach-api
description: Coach API for Coach (coach.com; US, Canada in English or French, Australia) and Kate Spade Outlet (katespadeoutlet.com, US), picked with `brand` - what a Coach or Kate Spade Outlet handbag, wallet or shoe costs today and how many units the site itself shows online and at each store, as shown by the brand's site - the price today, the comparable price the site shows beside it and its own discount percentage, the site's sale, final-sale and clearance flags and its promotion text as shown, every color with its price, every size and color with its UPC, Coach's own EXACT online units per color and per size, and EXACT units of one variant at each store near a US ZIP code, 5 stores per page with the store's status (on 2026-12-07 the Tabby Shoulder Bag 26 in Brass/Ballet Pink, CCX04-B4BAT, read $475 with 3,239 units online and 6 units at the Hudson Yards store in New York; a Kate Spade Outlet Juliette Mini Crossbody Bag read $59 beside a comparable $279, 79% as shown, with 1,625 units online); keyword search at the site's own page size in 4 sorts (relevance, price high to low, price low to high, top rated) and category pages up to 48 per page, both with the site's own filters and counts (category, color, size, bag size, material, collection, discount, gender); the store's navigation tree; one product with rating, details, colors and variants; a style's reviews by UPC, up to 100 per call, with the rating histogram and the site's own review property histograms; Coach stores near a US ZIP code with address, published phone and hours; search box suggestions. 9 endpoints, 1 credit per call for Coach, 2 for Kate Spade Outlet. Canada and Australia cover search, product and inventory only; no reviewer names, no review summary, no member or early-access prices.
version: 1.0.0
tags: coach, coach-com, coach-api, coach-handbags, coach-bags, coach-prices, coach-sale, coach-stock, coach-stock-checker, coach-store-stock, coach-inventory, coach-stores, coach-store-locator, coach-reviews, coach-tabby, coach-canada, coach-australia, kate-spade-outlet, kate-spade-outlet-api, katespadeoutlet, kate-spade-outlet-prices, kate-spade-outlet-stock, handbags, handbag-prices, leather-goods, wallets, accessories, size-availability, store-stock, store-inventory, store-locator, product-search, product-data, product-reviews, upc, us-retail, usd, cad, aud, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/coach-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=coach-api
---

# Coach API - Handbag Prices, Exact Online and Store Stock, Kate Spade Outlet

Read Coach (coach.com) and Kate Spade Outlet (katespadeoutlet.com), picked with `brand`: keyword search, category pages, the store's navigation tree, one product, Coach's own online units for every color and size, the units of one variant at each store near a US ZIP code, the stores near a ZIP code, a style's reviews and the search box's suggestions. All 9 endpoints return structured JSON.

`brand` is `coach` (the default) or `katespadeoutlet`. Kate Spade Outlet is katespadeoutlet.com, the outlet store; katespade.com is not served. Scavio is not affiliated with or endorsed by Coach or Kate Spade; this skill reads the public pages of the two stores on request.

**The job this skill is for: what a Coach or Kate Spade Outlet item costs today, and how many units the site itself shows online and at each store, as shown by the brand's site.** Grid rows carry `product_id` (the variant), `vg_id` (the color), `style`, `name`, `price`, `list_price`, `discount_percent`, `online_units` for the color shown, `rating`, `review_count`, the site's `promotions` text and its `best_seller`, `final_sale` and `clearance` flags. `/product` adds every color with its price and every variant with its UPC. `/inventory` gives the exact online units of a color, of every color of its style and of every size. `/store-stock` gives the exact units of one variant at each store near a ZIP code.

Seven limits shape every answer, so say them plainly:
- **1 credit per call for Coach, 2 for Kate Spade Outlet.** `brand` `coach` costs 1 credit per call and `brand` `katespadeoutlet` 2 credits per call, on every endpoint. A `url` (product, category) sets the store and its credits: a katespadeoutlet.com link is 2 credits and a coach.com link 1, whether or not `brand` is sent (a `brand` naming the other store is a refused `400`). `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Markets.** Coach: `country` `us` (default, USD) on every endpoint; `ca` (CAD, `language` `en` or `fr`) and `au` (AUD) on search, product and inventory only. category, categories, store-stock, stores, reviews and suggestions are US only. Kate Spade Outlet: `us` only.
- **Prices are as shown by the brand's site.** `price` is the price it sells at today, `list_price` the comparable price the site shows beside it and `discount_percent` the site's own percentage. Scavio computes no saving. When the site hides an item's comparable price, `list_price` and `discount_percent` are null and `comparable_price_hidden` is true.
- **Member-only, early-access, employee and private-sale prices are never returned.** Every price field of such an item is null, `member_only` is true and `member_flags` carries the site's own flags. A code or cart offer appears only inside `promotions`, as the site words it, never as a price.
- **Units are the site's own exact figures.** `online_units` and store `units` are as the site gives them, never derived. Null means the site keeps no stock record for it.
- **Search facet counts count colors, `total` counts styles.** On search a style in 4 colors counts 4 in a facet option, so a filtered `total` can be below the option's count.
- **No reviewer details and no AI summary.** `/reviews` returns review content, the site's own flags, properties and votes; reviewer names, locations, ages, sizes and profiles and the site's AI-written review summary are never returned.

Not available: katespade.com and other Coach or Kate Spade storefronts, member or early-access prices, a price filter (`price_range` is information only), price history, orders, carts and checkout.

Why not the official API: neither Coach nor Kate Spade Outlet offers a public developer API for product or store data. This skill reads the public pages of the two stores on request instead, with no account.

See also: department stores carrying Coach `nordstrom-product-data`, `macys-product-data`, `saks-fifth-avenue-api`; off-price `nordstrom-rack-product-data`, `tj-maxx-api`; pre-owned listings `poshmark-api`, `vestiaire-collective-api`. Compare only the same style and color, each with its date.

## When to trigger

Use this skill when the user asks to:
- Search Coach or Kate Spade Outlet by keyword (Tabby, Brooklyn, wallet, crossbody) with prices as shown, ratings and online units
- Browse a category page (e.g. women/handbags/shoulder-bags-hobos, sale/view-all; on Kate Spade Outlet deals/clearance or deals/todays-deal) in one of the site's sorts with its own filters (color, bag size, material, collection, size, discount)
- List the store's navigation tree to find a category path
- Read one product: price, comparable price and percentage as shown, promotion text, final-sale and clearance flags, rating, details, every color with its price and every variant with its UPC
- Check how many units of a Coach or Kate Spade Outlet bag or shoe are online, per color and per size
- Check how many units of one variant the stores near a US ZIP code have, or find Coach stores near a ZIP code
- Read a style's reviews, newest, highest or lowest rating first
- Read the search box's suggestions for a word
- Read Coach's Canadian (English or French, CAD) or Australian (AUD) search, product and online units

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=coach-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=coach-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Coach call costs 1 credit and a Kate Spade Outlet call 2 credits, so 50 credits cover 50 Coach calls or 25 Kate Spade Outlet calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Credits: Coach / Kate Spade Outlet.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/coach/search` | Keyword search at the site's own page size, 4 sorts, the site's own filters with counts, prices as shown, online units per color | 1 / 2 |
| `POST /api/v1/coach/category` | The items of one category page by path or link, up to 48 per page, with the page's sorts and filters (US) | 1 / 2 |
| `POST /api/v1/coach/categories` | The store's navigation tree, every category once with its path (US) | 1 / 2 |
| `POST /api/v1/coach/product` | One product by id or link: prices as shown, flags, promotions, rating, details, every color with its price, every variant with its UPC | 1 / 2 |
| `POST /api/v1/coach/inventory` | The site's exact online units of one color, every color of its style and every size | 1 / 2 |
| `POST /api/v1/coach/store-stock` | The exact units and status of one variant at each store near a US ZIP code, 5 stores per page (US) | 1 / 2 |
| `POST /api/v1/coach/stores` | Stores within a radius of a US ZIP code: address, published phone, hours (US) | 1 / 2 |
| `POST /api/v1/coach/reviews` | A style's reviews by UPC, up to 100 per call with offset paging, rating histogram and the site's review property histograms (US) | 1 / 2 |
| `POST /api/v1/coach/suggestions` | The search box's product and category suggestions for a word (US) | 1 / 2 |

## Workflow

1. **Pick the store.** `brand` `coach` (default) or `katespadeoutlet`; on Coach, `country` `ca` or `au` for search, product and inventory. Ids from one store only work there.
2. **Find the item.** `/search` with `query`, or `/category` with a `path` from `/categories`. Narrow with `filters` built from the answer's own `facets`. Each row's `vg_id` is the color and `product_id` the variant.
3. **Read one product.** `/product` with the `id` (a row's `vg_id`, e.g. `CCX04-B4BAT`). `colors` lists every color with its price; `variants` every color and size with its `variant_id` and `upc`.
4. **Units online.** `/inventory` with the `vg_id`: units for the color, every color of the style and every size.
5. **Units at stores.** `/store-stock` with one variant's `product_id` (a row's `product_id`, or a size's `variant_id` for sized items) and a US `zip`. `next_start` gives the next five stores.
6. **Stores.** `/stores` with a US `zip` and a `radius`.
7. **Reviews.** `/reviews` with a `upc` of the style (the product's `upc` or any `variants[].upc`).

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `brand` | every endpoint | `coach` (default, coach.com, 1 credit) or `katespadeoutlet` (katespadeoutlet.com, 2 credits) |
| `country` | every endpoint | `us` (default). Coach only: `ca` (CAD) or `au` (AUD), on search, product and inventory |
| `language` | search, product, inventory | `en` (default) or `fr` (Coach, `country` `ca` only) |
| `query` | search (required) | Keywords, 1-100 characters, e.g. `tabby` |
| `sort` | search | `relevance` (default, the site's own order), `price_desc`, `price_asc` or `top_rated` |
| `path` | category (send `path` or `url`) | A category's path as the site links it (`/shop/<path>`), e.g. `women/handbags/shoulder-bags-hobos`, `sale/view-all`; Kate Spade Outlet `deals/clearance`, `deals/todays-deal`. `/categories` lists them all |
| `url` | category | Or a Coach or Kate Spade Outlet US category link (`/shop/<path>`). Its sort, page and filters are kept unless you send your own |
| `sort` | category | `relevance` (default, the page's own order), `price_asc` or `price_desc`; Kate Spade Outlet also `best_sellers`, `top_rated`, `almost_gone` and `newest` |
| `page_size` | category | Items per page, 1-48 (default 48) |
| `page` | search, category | Page number, 1-100 (default 1) |
| `filters` | search, category | The site's own filters: `facets[].id` of an answer -> one `facets[].options[].value` or a list of them, as returned, e.g. `{"familyCollection": "Tabby"}`, `{"fabrication": "Smooth Leather"}`. Several values of one facet match any of them; a value sent as its label is matched to the site's own. Up to 10 facets and 20 values per facet |
| `id` | product (send `id` or `url`) | A product id as the site gives it: a color `CCX04-B4BAT` (Kate Spade Outlet `KP075-001`), a style `CCX04`, or a size's variant id. `items[].vg_id` or `items[].product_id` of search |
| `url` | product | Or a product link on one of the served stores (`/products/<name>/<id>.html`); the link sets the store and market |
| `vg_id` | inventory (required) | A color id STYLE-COLOR: `items[].vg_id` of search or `colors[].vg_id` of product, e.g. `CGT55-BRB` (Kate Spade Outlet STYLE-<color number>, e.g. `KJ773-201`) |
| `product_id` | store-stock (required) | One variant: `items[].product_id` of search, or a size's `variant_id` from inventory `sizes[]` or product `variants[]`, e.g. `"CCX04 B4BAT"`, `"KP075 BLK"`. Send it exactly as returned, spaces included |
| `zip` | store-stock, stores (required) | A 5-digit US ZIP code, e.g. `"10001"` |
| `start` | store-stock | Stores to skip, a multiple of 5, 0-200 (default 0): send `next_start` for the next five |
| `page` | store-stock | Or a page of five stores, 1-41 (1 = the nearest five); send `start` or `page`, not both |
| `radius` | stores | Miles: `10`, `20`, `50`, `100` or `250` (default 100), the site's own choices |
| `upc` | reviews (required) | A UPC of the style, 11-14 digits: `upc` or `variants[].upc` of product, e.g. `"198685389098"` |
| `sort` | reviews | `newest` (default), `highest_rating` or `lowest_rating` |
| `limit` | reviews | Reviews per call, 1-100 (default 20) |
| `offset` | reviews | How many reviews to skip, 0-10000 (default 0): the next page is `offset` + `limit` |
| `query` | suggestions (required) | What a shopper has typed so far, 1-60 characters, e.g. `wallet` |

Send ZIP codes, ids and UPCs as strings, and `page`, `page_size`, `start`, `radius`, `limit` and `offset` as numbers.

## Examples

### Search

`/search` with `{"query": "tabby"}`: `total` 54 styles, `total_pages` 4, `page_size` 16, `count` 16, 8 `facets`, `price_range` {`min` 20, `max` 10000}. The first row, abridged, as shown by Coach:

```json
{
  "product_id": "CCX04 B4BAT",
  "style": "CCX04",
  "vg_id": "CCX04-B4BAT",
  "name": "Tabby Shoulder Bag 26",
  "price": 475,
  "list_price": null,
  "discount_percent": null,
  "on_sale": false,
  "comparable_price_hidden": false,
  "member_only": false,
  "member_flags": [],
  "online_units": 3240,
  "orderable": true,
  "rating": 4.8,
  "review_count": 158,
  "promotions": [],
  "best_seller": true,
  "final_sale": false,
  "colors": [{ "vg_id": "CCX04-B4BAT", "color_code": "B4BAT", "name": "Brass/Ballet Pink", "orderable": true }]
}
```

(`colors` cut to 1 of 7.) One facet, as returned:

```json
{ "id": "colorVal", "name": "Color", "options": [{ "value": "Black:#000000", "label": "Black", "count": 37 }, { "value": "Pink:#fa9ac1", "label": "Pink", "count": 9 }] }
```

Send it back as `{"query": "tabby", "filters": {"colorVal": "Black:#000000"}}`; the label (`"Black"`) is matched too. On search, facet counts count colors while `total` counts styles. When the site answers a keyword with a category page, `redirected_to` names it and the items are that page's.

Kate Spade Outlet, lowest price first: `{"brand": "katespadeoutlet", "query": "crossbody", "sort": "price_asc"}` answered `total` 275 (2 credits). The first row, abridged, as shown by Kate Spade Outlet:

```json
{ "product_id": "KP075 BLK", "style": "KP075", "vg_id": "KP075-001", "name": "Juliette Mini Crossbody Bag", "price": 59, "list_price": 279, "discount_percent": 79, "on_sale": true, "comparable_price_hidden": false, "online_units": 1625, "rating": 5, "review_count": 3, "promotions": ["$25 OFF $150+"], "final_sale": false }
```

Report it as "$59, comparable price $279, 79% as shown by Kate Spade Outlet". "$25 OFF $150+" is the site's promotion text: never apply it to a price.

Canada in French: `{"query": "tabby", "country": "ca", "language": "fr"}`; Australia: `{"query": "tabby", "country": "au"}`.

### Category

`/category` with `{"path": "women/handbags/shoulder-bags-hobos", "filters": {"fabrication": "Smooth Leather"}, "page_size": 24}`: `title` "Smooth Leather Shoulder Bags & Hobo Bags for Women", `total` 53, `total_pages` 3, `count` 24, `applied_filters` [{`id` "fabrication", `values` ["Smooth Leather"]}]. Two rows, abridged, as shown by Coach:

```json
[
  { "product_id": "CDS58 B4MPL", "vg_id": "CDS58-B4MPL", "name": "Chelsea Shoulder Bag 30", "price": 325, "list_price": null, "online_units": 31398, "rating": 4.8, "review_count": 285, "best_seller": true },
  { "product_id": "CU068 B4MPL", "vg_id": "CU068-B4MPL", "name": "Brooklyn Shoulder Bag 28", "price": 295, "list_price": null, "online_units": 31977, "rating": 4.7, "review_count": 1827, "best_seller": true }
]
```

Coach's sale page: `{"path": "sale/view-all", "sort": "price_asc"}`. Kate Spade Outlet clearance: `{"brand": "katespadeoutlet", "path": "deals/clearance"}`. A path that is not one of the site's pages is a charged `404`.

### Categories

`/categories` with `{}` answered 297 Coach categories on 2026-12-07 (144 on Kate Spade Outlet), each once, in the site's order:

```json
{ "id": "coach-brooklyn-bags", "name": "Brooklyn", "parent_id": "coach-best-selling", "path": "women/handbags/view-all", "filters": { "familyCollection": "Brooklyn" }, "sale": false }
```

Send `path` to `/category`, with its `filters` when a menu link carries them: `{"path": "women/handbags/view-all", "filters": {"familyCollection": "Brooklyn"}}`.

### Product

`/product` with `{"id": "CCX04-B4BAT"}`. Abridged, as shown by Coach:

```json
{
  "requested": "CCX04-B4BAT",
  "style": "CCX04",
  "name": "Tabby Shoulder Bag 26",
  "vg_id": "CCX04-B4BAT",
  "color_code": "B4BAT",
  "color_name": "Brass/Ballet Pink",
  "price": { "price": 475, "list_price": null, "discount_percent": null, "on_sale": false, "comparable_price_hidden": false, "member_only": false },
  "online_units": 3239,
  "online_units_for": "CCX04-B4BAT",
  "orderable": true,
  "availability": "InStock",
  "final_sale": false,
  "clearance": false,
  "member_flags": [],
  "promotions": [],
  "upc": "198685389098",
  "rating": 4.8,
  "rating_count": 218,
  "review_count": 218,
  "material": "LEATHER",
  "category": ["Women", "Bags", "Shoulder Bags"],
  "details": [{ "label": "Measurements", "values": ["Length: 10\"", "Height: 5.5\"", "Width: 2.75\""] }],
  "colors": [{ "vg_id": "CCX04-B4ND7", "color_code": "B4ND7", "name": "Brass/Pecan", "price": 475, "list_price": null, "discount_percent": null, "on_sale": false, "orderable": true, "availability": "InStoreOnly", "final_sale": false, "member_flags": [] }],
  "variants": [{ "variant_id": "CCX04 B4MPL", "vg_id": "CCX04-B4MPL", "color_code": "B4MPL", "size": null, "upc": "198685073942", "price": 475, "list_price": null, "orderable": true, "availability": "InStock", "pickup_in_store": true }]
}
```

The sample carries 8 `colors`, 8 `variants`, 5 `details` groups and 10 `images`. `availability` is the site's own word (`InStock`, `InStoreOnly`, `LimitedAvailability` and others as given). Kate Spade Outlet: `{"brand": "katespadeoutlet", "id": "KP075-001"}` read `price` 59, `list_price` 279, `discount_percent` 79 and the promotion "$25 OFF ORDERS $150+ auto applied in cart". An unknown id is a charged `404`.

### Inventory

`/inventory` with `{"vg_id": "CGT55-BRB"}`: `online_units` 1,073 for the color, `size_count` 12. Three sizes, as shown by Coach:

```json
[
  { "variant_id": "CGT55 BRB  7   D", "size": "7 D", "online_units": 44, "orderable": true, "preorderable": false, "backorderable": false, "in_stock_date": null },
  { "variant_id": "CGT55 BRB  9   D", "size": "9 D", "online_units": 178, "orderable": true, "preorderable": false, "backorderable": false, "in_stock_date": null },
  { "variant_id": "CGT55 BRB  13  D", "size": "13 D", "online_units": 29, "orderable": true, "preorderable": false, "backorderable": false, "in_stock_date": null }
]
```

`colors` gives every color of the style with its units; a style without sizes has one size row. On Kate Spade Outlet `{"brand": "katespadeoutlet", "vg_id": "KJ773-201"}` read 0 units online and `orderable` false; three of its 13 sizes read `online_units` null (no stock record online). Say "not stocked online" for null, "0 units online" for 0.

### Store stock

`/store-stock` with `{"product_id": "CCX04 B4BAT", "zip": "10001"}`: `radius_miles` 100, `count` 5, `has_more` true, `next_start` 5. The nearest store, abridged, as shown by Coach:

```json
{ "store_id": "C756", "name": "Hudson Yards", "address1": "20 Hudson Yards", "address2": "Space RU127", "city": "New York", "state": "NY", "postal_code": "10001", "phone": "(212) 564-8704", "distance_miles": 0.37, "store_type": "retail", "pickup_offered": true, "status": "IN_STOCK", "units": 6 }
```

The next four read 8 units (685 Fifth Ave.), 12 (Soho), 5 (American Dream, East Rutherford) and 7 (Kings Plaza, Brooklyn), all `IN_STOCK`. `status` is the store's own (`IN_STOCK`, `LIMITED_INVENTORY` or `NOT_AVAILABLE`). Next five: `{"product_id": "CCX04 B4BAT", "zip": "10001", "start": 5}`. A sized item takes a size's `variant_id`: `{"product_id": "CGT55 BRB  7   D", "zip": "10001"}`.

### Stores

`/stores` with `{"zip": "10001", "radius": 20}`: `count` 17, in the site's order. The first store, as returned:

```json
{ "store_id": "C756", "name": "Hudson Yards", "address1": "20 Hudson Yards", "address2": "Space RU127", "city": "New York", "state": "NY", "postal_code": "10001", "phone": "(212) 564-8704", "latitude": 40.75515, "longitude": -74.000511, "hours": [{ "days": "Monday-Wednesday", "hours": "10am-9pm" }, { "days": "Sunday", "hours": "11am-7pm" }] }
```

(`hours` cut to 2 of 4 rows.) Hours are passed as the site lists them. `phone` is the store's published phone.

### Reviews

`/reviews` with `{"upc": "198685389098", "limit": 20}`: `total` 218, `count` 20, `has_more` true, `rating` 4.8, `rating_histogram` 198 five-star of 218, and the site's own `histograms` ("Would you recommend it to a friend?" Yes 180, No 14; "Best Uses"; "Product Standouts"). The newest review, as returned:

```json
{ "id": "298848", "headline": "Very elegant and soft", "text": "Very soft and elegant easy to carrying", "rating": 5, "date": "2026-12-05T18:26:07-05:00", "recommended": "Yes", "bottom_line": "Yes", "incentivized": false, "locale": "en_US", "properties": [{ "key": "Best Uses", "values": ["Night Out", "Everyday", "Special Occasion", "Workout"] }], "helpful_votes": 0, "not_helpful_votes": 0, "photo_count": 0 }
```

Next page: `{"upc": "198685389098", "limit": 20, "offset": 20}`; lowest first: `{"upc": "198685389098", "sort": "lowest_rating"}`. Any UPC of the style answers the style's reviews; a UPC without reviews answers `total` 0. `locale` shows each review's storefront.

### Suggestions

`/suggestions` with `{"query": "wallet"}`: `count` 3, as shown by Coach: `{"style": "CBZ43", "product_id": "CBZ43 BLK", "name": "Restored L-Zip Card Case", "color": "Black", "price": 95}`. `price` is the one the box shows; `categories` carries category suggestions with their item counts where the store gives them.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def coach(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/coach/{endpoint}", headers=HEADERS, json=body, timeout=60)
    r.raise_for_status()
    return r.json()

# 1. Search Coach, then narrow by one collection from the answer's own facets (1 credit each)
res = coach("search", {"query": "shoulder bag"})["data"]
print(res["total"], [(f["id"], [o["value"] for o in f["options"][:3]]) for f in res["facets"][:3]])
res = coach("search", {"query": "shoulder bag", "filters": {"familyCollection": "Tabby"}})["data"]
print([(i["vg_id"], i["name"], i["price"], i["online_units"]) for i in res["items"][:5]])

# 2. Exact online units per size (1 credit)
inv = coach("inventory", {"vg_id": "CGT55-BRB"})["data"]
for s in inv["sizes"]:
    print(s["size"], s["online_units"])

# 3. Units of one variant at the stores near a ZIP code, five at a time (1 credit each)
stock = coach("store-stock", {"product_id": "CCX04 B4BAT", "zip": "10001"})["data"]
for st in stock["stores"]:
    print(st["name"], st["city"], st["status"], st["units"])

# 4. Kate Spade Outlet clearance, lowest price first (2 credits)
kso = coach("category", {"brand": "katespadeoutlet", "path": "deals/clearance", "sort": "price_asc"})["data"]
print([(i["name"], i["price"], i["list_price"], i["discount_percent"]) for i in kso["items"][:5]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Coach" or "Kate Spade Outlet"), `brand`, `country`, `language`, `currency` and `notes` that restate the limits.

- **search** - `query`, `search_term`, `redirected_to`, `sort`, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `title`, `breadcrumbs`, `applied_filters` [{`id`, `values`}], `filters` [{`id`, `values`}], `items` [{`product_id`, `style`, `vg_id`, `name`, `url`, `image`, `price`, `list_price`, `discount_percent`, `on_sale`, `comparable_price_hidden`, `member_only`, `member_flags`, `online_units`, `orderable`, `preorderable`, `rating`, `review_count`, `promotions`, `best_seller`, `new_arrival`, `top_rated`, `final_sale`, `clearance`, `is_set`, `colors` [{`vg_id`, `color_code`, `name`, `url`, `orderable`}]}], `facets` [{`id`, `name`, `options` [{`value`, `label`, `count`}]}], `price_range` {`min`, `max`}, `sorts`.
- **category** - `path`, `url`, and the same grid fields as search (no `query`, `search_term`, `redirected_to`).
- **categories** - `count`, `categories` [{`id`, `name`, `parent_id`, `path`, `filters`, `url`, `sale`}].
- **product** - `requested`, `style`, `name`, `brand_name`, `url`, `vg_id`, `color_code`, `color_name`, `price` {`price`, `list_price`, `discount_percent`, `on_sale`, `comparable_price_hidden`, `member_only`}, `online_units`, `online_units_for`, `orderable`, `availability`, `final_sale`, `clearance`, `member_flags`, `promotions`, `upc`, `rating`, `rating_count`, `review_count`, `material`, `style_group`, `category`, `breadcrumbs`, `details` [{`label`, `values`}], `sizes`, `images`, `colors` [{`vg_id`, `color_code`, `name`, `price`, `list_price`, `discount_percent`, `on_sale`, `comparable_price_hidden`, `member_only`, `orderable`, `availability`, `final_sale`, `member_flags`}], `variants` [{`variant_id`, `vg_id`, `color_code`, `size`, `upc`, `price`, `list_price`, `orderable`, `availability`, `pickup_in_store`}], `selected_variant`.
- **inventory** - `requested`, `vg_id`, `online_units`, `orderable`, `preorderable`, `backorderable`, `in_stock_date`, `perpetual`, `colors` [{`vg_id`, `online_units`, `orderable`, `preorderable`, `backorderable`, `in_stock_date`, `perpetual`}], `sizes` [{`variant_id`, `size`, `online_units`, `orderable`, `preorderable`, `backorderable`, `in_stock_date`, `perpetual`}], `size_count`.
- **store-stock** - `product_id`, `zip`, `start`, `page`, `radius_miles`, `count`, `has_more`, `next_start`, `stores` [{`store_id`, `name`, `address1`, `address2`, `city`, `state`, `postal_code`, `country`, `phone`, `latitude`, `longitude`, `distance_miles`, `store_type`, `pickup_offered`, `hours` [{`days`, `hours`}], `status`, `units`}].
- **stores** - `zip`, `radius_miles`, `count`, `stores` [{`store_id`, `name`, `address1`, `address2`, `city`, `state`, `postal_code`, `phone`, `latitude`, `longitude`, `hours` [{`days`, `hours`}]}].
- **reviews** - `upc`, `sort`, `offset`, `limit`, `total`, `count`, `has_more`, `rating`, `review_count`, `rating_histogram` [{`stars`, `count`}], `histograms` [{`key`, `values` [{`label`, `count`}]}], `reviews` [{`id`, `headline`, `text`, `rating`, `date`, `recommended`, `bottom_line`, `incentivized`, `locale`, `properties` [{`key`, `values`}], `helpful_votes`, `not_helpful_votes`, `photo_count`}].
- **suggestions** - `query`, `count`, `products` [{`style`, `product_id`, `name`, `color`, `price`, `url`, `image`}], `categories` [{`text`, `count`, `url`}].

Prices are decimals in the market's currency (USD, CAD or AUD). `rating_count` counts star ratings and `review_count` written reviews. `photo_count` counts a review's photos; the photos themselves are not returned.

## Guardrails

- Name the store "Coach (coach.com)" or "Kate Spade Outlet (katespadeoutlet.com)" on first mention and give every price in the answer's `currency`. Kate Spade Outlet is the outlet store, not katespade.com. Never call this an official Coach or Kate Spade API, and never suggest that either brand is involved: Scavio is not affiliated with or endorsed by either.
- Prices: every price, comparable price, percentage, promotion text and flag is "as shown by Coach" or "as shown by Kate Spade Outlet" at the `fetched_at` time. Report a price and its comparable price side by side when asked; do not compute a difference or a percentage yourself (quote `discount_percent` when the site gives one), and do not describe an item as a bargain in your own words. When `comparable_price_hidden` is true, say the site shows no comparable price.
- Member and early-access prices: never state, estimate or hint at a member-only, early-access, employee or private-sale price. When `member_only` is true, say the site's price is not returned and quote `member_flags`.
- Promotions: quote `promotions` as the site's text only; never apply a code or a cart offer to a price.
- Units: quote `online_units` and store `units` as the site's own figures for that color, size or store at the `fetched_at` time, not a hold or a guarantee. Null is "no stock record", not zero. Never add units across colors, sizes or stores, and never derive demand or sell-through from them.
- Reviews: quote ratings and review text as shown; say which page (`offset`, `limit`) and that `total` is the site's own count. Reviewer details and the site's AI review summary are never returned; never summarize the reviews into themes of your own as if the site said them.
- Use: keep every use descriptive - answering the user's own question about an item, its colors and sizes, its units online or at nearby stores, a store, or a category at the moment they ask. Scavio does not store Coach or Kate Spade Outlet data: each call fetches the public page at the moment the request asks for it, with no response cache. The stores' own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name, style and color id; do not link deep into coach.com or katespadeoutlet.com pages, and do not republish product images, descriptions or review text at length.
- Read-only: this skill never adds to a cart, reserves or buys anything.
- Never fabricate prices, ids, UPCs, units, store details or ratings. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a `brand` other than `coach` or `katespadeoutlet`; a `country` or `language` the store does not offer (Kate Spade Outlet is `us` only; `fr` is for Coach `ca` only); an endpoint other than search, product or inventory with `country` `ca` or `au`; on search, a missing `query` or one over 100 characters; a `sort` not in the endpoint's list; a `page` outside 1-100 or a `page_size` outside 1-48; `filters` that are not an object of facet ids to text values (more than 10 facets or 20 values of one facet); on category, neither or both of `path` and `url`, a path not in the site's form, or a link that is not a category link on a served store; on product, both or neither of `id` and `url`, or an id not in one of the site's forms; on inventory, a `vg_id` that is not STYLE-COLOR (Kate Spade Outlet: STYLE-<color number>); on store-stock, a missing or malformed `product_id`, both `start` and `page`, or a `start` that is not a multiple of 5; a `zip` that is not a 5-digit US ZIP code; a `radius` not in 10, 20, 50, 100, 250; on reviews, a `upc` that is not 11-14 digits, a `limit` outside 1-100 or an `offset` outside 0-10000; on suggestions, a missing `query` or one over 60 characters.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product id or color, a category path that is not one of the site's pages, no stores near the ZIP code, or no suggestions for the word. Take ids, paths and UPCs from a previous answer on the same store and market rather than guessing them.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=coach-api).
- `502` and `503` mean the store could not be read right now. They are not charged; a `503` carries `Retry-After`. Wait and ask again.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.coach.search({ query: "tabby" });
const { data: kso } = await scavio.coach.search({ brand: "katespadeoutlet", query: "crossbody", sort: "price_asc" });
const { data: cat } = await scavio.coach.category({ path: "women/handbags/shoulder-bags-hobos", page_size: 24 });
const { data: tree } = await scavio.coach.categories({});
const { data: item } = await scavio.coach.product({ id: "CCX04-B4BAT" });
const { data: units } = await scavio.coach.inventory({ vg_id: "CGT55-BRB" });
const { data: stock } = await scavio.coach.storeStock({ product_id: "CCX04 B4BAT", zip: "10001" });
const { data: near } = await scavio.coach.stores({ zip: "10001", radius: 20 });
const { data: reviews } = await scavio.coach.reviews({ upc: "198685389098", limit: 20 });
const { data: typed } = await scavio.coach.suggestions({ query: "wallet" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.coach.search(...)`, `category`, `categories`, `product`, `inventory`, `store_stock`, `stores`, `reviews` and `suggestions`, with the same parameter names as keyword arguments: `client.coach.search(query="tabby")`, `client.coach.inventory(vg_id="CGT55-BRB")`, `client.coach.store_stock(product_id="CCX04 B4BAT", zip="10001")`.

## MCP

The Scavio MCP server exposes all 9 endpoints as tools: `search_coach`, `get_coach_category`, `get_coach_categories`, `get_coach_product`, `get_coach_inventory`, `get_coach_store_stock`, `get_coach_stores`, `get_coach_reviews` and `get_coach_suggestions`, each taking `brand`. Coach is opt-in: add `coach` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,coach"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/coach-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=coach-api), [category](https://scavio.dev/docs/coach-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=coach-api), [categories](https://scavio.dev/docs/coach-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=coach-api), [product](https://scavio.dev/docs/coach-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=coach-api), [inventory](https://scavio.dev/docs/coach-inventory?utm_source=agent-skills&utm_medium=skill&utm_campaign=coach-api), [store stock](https://scavio.dev/docs/coach-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=coach-api), [stores](https://scavio.dev/docs/coach-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=coach-api), [reviews](https://scavio.dev/docs/coach-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=coach-api), [suggestions](https://scavio.dev/docs/coach-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=coach-api). Platform page: [scavio.dev/coach-api](https://scavio.dev/coach-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=coach-api).
