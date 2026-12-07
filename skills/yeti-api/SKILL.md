---
name: yeti-api
description: YETI API for YETI (yeti.com and yeti.ca, the cooler and drinkware brand's own store; the US store in English or Spanish, USD, and the Canadian store in English or French, CAD, for search, category, product, variant and suggestions; reviews and stores on the US store) - what a YETI cooler, tumbler, bottle, bag or gift set costs on the brand's own store today and whether each color and size is in stock, as shown by YETI - the price today and the struck list price the site shows next to it, a price the site writes as text ("Starting at $270"), the site's own badges and promotion callouts as written, UPC (US store), breadcrumbs, features, every color and size with the site's selectable flag and its own out-of-stock note, and for one color and size the site's own stock status and message ("In Stock", "Out of Stock", "Custom Only"), back-in-stock alert flag, order quantity limits and specs (capacity, dimensions, empty weight); YETI shows no unit counts (on 2026-12-07 the Rambler 30 oz Tumbler with MagSlider lid, pid 21071503813, read $30 beside a list price of $40 with the site's "25% Off" badge, as shown, 14 colors and 29 color and size pairs, and in Black it read "Out of Stock" with a back-in-stock alert; on yeti.ca in French the Rambler 769 ml water bottle read 50 CAD); keyword search and category pages (/coolers/hard-coolers, /drinkware/tumblers, /bags/backpacks), 32 items per page with paging, in 5 sorts (best matches, price low to high, price high to low, best selling, newest) with the site's own filters and their counts (product type, product family, size, color, features, collections and more) and a price range; what the search box suggests for a few words (related searches, the site's result count, top products without prices); the newest 8 reviews of a product with the site's own totals, average, star distribution and recommendation counts; YETI's own 28 stores (27 in the US and Calgary) and one store with address, published phone, weekly hours, parking note and coordinates. 7 endpoints, 1 credit each. Reviews and stores are US only; older reviews, unit counts, dealer stock and YETI's other country stores are not offered.
version: 1.0.0
tags: yeti, yeti-api, yeti-com, yeti-ca, yeti-product-data, yeti-prices, yeti-sale, yeti-stock, yeti-stock-checker, yeti-in-stock, yeti-cooler, yeti-coolers, yeti-cooler-prices, yeti-tumbler, yeti-tumblers, yeti-rambler, yeti-tundra, yeti-hopper, yeti-roadie, yeti-bottle, yeti-backpack, yeti-gift-sets, yeti-reviews, yeti-stores, yeti-store-locator, yeti-canada, coolers, drinkware, tumblers, water-bottles, outdoor-gear, product-search, product-data, upc, stock-status, product-reviews, store-hours, ecommerce, usd, cad, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/yeti-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=yeti-api
---

# YETI API (yeti.com) - Cooler and Tumbler Prices, Stock Status, Reviews, Stores

Read YETI (yeti.com and yeti.ca), the cooler and drinkware brand's own store: keyword search and category pages with the site's own filters, what the search box suggests, one product with every color and size it comes in, the price and stock status of one color and size, the newest reviews of a product, and YETI's own stores. All 7 endpoints return structured JSON and cost 1 credit each.

`country` and `language` pick the store: `us` (the default: yeti.com, USD) in `en` (default) or `es`, or `ca` (yeti.ca, CAD) in `en` or `fr`, each with its own prices, currency and language. Search, category, product, variant and suggestions cover all four; reviews and stores cover the US store in English only. YETI's other country stores (UK, Europe, Australia, New Zealand, Japan) are not offered. Scavio is not affiliated with or endorsed by YETI; this skill reads the public pages of the store on request.

**The job this skill is for: what a YETI item costs on the brand's own store today, and whether each color and size is in stock, as shown by YETI.** Search and category rows carry `pid`, `master_id`, `name`, `subline`, the site's own `price` and `list_price`, `price_text` / `starting_price` for a price the site writes as text, `badges`, `promotions`, `customizable` and every color swatch with the site's `selectable` flag and note. `/product` adds the UPC, breadcrumbs, features and every color and size with the pairs the page lists; `/variant` gives one color and size its price, list price, UPC and the site's own stock status and message.

Eight limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint in every market is 1 credit. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Reviews usually take 20 to 75 s: allow a client timeout of 180 s on reviews. Search and category usually take 2 to 25 s, up to about 95 s with a retry: allow 180 s on them too. Product, variant, suggestions and stores usually take 2 to 10 s.
- **Prices are as shown by YETI**, in the store's own currency. `price` is the price an item sells at today and `list_price` the struck list price the site shows next to it (`null` when none is shown). `badges` (e.g. "25% Off") and `promotions` are the site's own labels and callouts, as written. Scavio computes no saving.
- **Stock is a status, never a count.** `/variant` returns the site's own `availability_status` and `availability_messages` ("In Stock", "Out of Stock", "Custom Only"), `notify_me` (a back-in-stock alert) and `custom_only`. YETI shows no unit counts anywhere, so none are returned. `max_order_quantity` is the most one order may hold as the site sets it, not stock.
- **Product shows one variant.** `/product` returns the price, list price, UPC and stock word of the color and size the page shows (`selected`), plus every color and size with the site's `selectable` flag and its own note (e.g. "Color Stag Red is Out Of Stock"). For another color or size, call `/variant`.
- **Members-only items carry no price.** `members_only` on a variant is the site's own flag for an item sold to signed-in members only; its price fields are `null`.
- **The Canadian store differs.** yeti.ca has its own catalog and prices in CAD; `upc` is `null` there. In French, names, sublines, features and color names come in French as the page shows them.
- **Reviews are the newest 8 only.** `/reviews` returns the site's own totals and the newest 8 reviews (the first page the product page shows); older reviews are not offered. YETI pools reviews across a product family, so `product_reviewed` names the item each review was written for. Reviewer names, nicknames, ids and locations are never returned.

Not available: unit counts, stock at a store or at dealers, independent dealers that sell YETI, reviews past the newest 8, reviews and stores on the Canadian store, YETI's UK, European, Australian, New Zealand and Japanese stores, prices of suggested products, price history, customization, orders, carts and checkout.

Why not the official API: YETI offers no public developer API for product or stock data. This skill reads the public pages of the store on request instead, with no account.

See also: multi-brand outdoor and sporting goods stores, where they carry the same YETI item, `rei-api`, `dicks-sporting-goods-api`, `academy-sports-api`, `scheels-api`, `blains-farm-and-fleet-api`, `ace-hardware-prices-api`. Compare only the same item, color and size, each with its date and currency.

## When to trigger

Use this skill when the user asks to:
- Search YETI by keyword (tumbler, cooler, Rambler, Hopper) with prices and list prices as shown, the site's own badges and promotions, and every color of each item
- Read a YETI category page (hard coolers, soft coolers, tumblers, bottles, backpacks) with the site's own filters and their counts, in one of 5 sorts
- Read one YETI product: every color and size it comes in, which ones the site greys out and why, UPC, features and breadcrumbs
- Check whether one color and size of a YETI item is in stock, with the site's own stock message, back-in-stock alert flag and order limits
- Read the same YETI item on yeti.ca, in CAD, in English or French, or on yeti.com in Spanish
- See what YETI's search box suggests for a few words
- Read the rating totals and the newest 8 reviews of a YETI product
- List YETI's own stores, or read one store's address, phone, hours and parking note

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=yeti-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=yeti-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A YETI call costs 1 credit, so 50 credits cover up to 50 calls.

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
| `POST /api/v1/yeti/search` | The site's search results for the words typed: 32 per page with paging, the site's total, 5 sorts, the site's own filters with counts, a price range; allow 180 s | 1 |
| `POST /api/v1/yeti/category` | One category page by path or link: 32 per page with paging, the site's total, 5 sorts, filters with counts, a price range; allow 180 s | 1 |
| `POST /api/v1/yeti/product` | One product by pid or link: price, list price, UPC and stock word of the variant shown, badges, promotions, breadcrumbs, features, every color and size with the site's flags | 1 |
| `POST /api/v1/yeti/variant` | One color and size: price, list price, UPC, the site's stock status and message, back-in-stock alert, order quantity limits, specs | 1 |
| `POST /api/v1/yeti/suggestions` | What the search box suggests: related searches, the site's result count, top products with their pid (no prices) | 1 |
| `POST /api/v1/yeti/reviews` | The site's review totals, average, star distribution and recommendation counts, with the newest 8 reviews (US store); allow 180 s | 1 |
| `POST /api/v1/yeti/stores` | YETI's own stores (27 in the US and Calgary), or with `store_id` one store's address, phone, weekly hours, parking note and coordinates (US store) | 1 |

## Workflow

1. **Find the item.** `/search` with a `query`, or `/category` with a `path` (e.g. `/coolers/hard-coolers`, or a `breadcrumbs[].url` of a product). Narrow with `filters` built from the answer's own `facets`; page with `page`. Each row's `pid` is the product.
2. **Read one product.** `/product` with that `pid`. `options` lists every color and size; `master_id` names the product family.
3. **One color and size.** `/variant` with that `master_id` and a `color` and / or `size` from `options[].values[].value`, or with a `variant_id` (a numeric `pid`).
4. **Another market.** Send the same call with `country` `ca` (and `language` `fr` for French), or `language` `es` on the US store. yeti.ca has its own catalog and ids: take a pid from a search on the same store.
5. **Reviews.** `/reviews` with the same US `pid`.
6. **A store.** `/stores` with no body fields for the list, then with one `store_id` from it.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search, suggestions (required) | The words typed into the site's search box, 1-100 characters, e.g. `tumbler` |
| `path` | category (send `path` or `url`) | A category path as breadcrumbs and the site's menu link it: lowercase words and dashes, e.g. `/coolers/hard-coolers`, `/drinkware/tumblers`, `/bags/backpacks`. A `/es` or `/fr` prefix sets the language |
| `url` | category | Or a category link on www.yeti.com or www.yeti.ca, e.g. `https://www.yeti.com/bags/backpacks`; its store and language pick the market |
| `sort` | search, category | `best_matches`, `price_asc`, `price_desc`, `best_selling` or `newest`. Omit for the site's own default order |
| `page` | search, category | Page number, 1-60 (default 1), 32 items per page. A page past the last answers an empty list with a note |
| `filters` | search, category | The site's own filters: `facets[].id` of an answer -> one of its `facets[].options[].value` as returned, or an array of them, e.g. `{"productType": "Gift Sets"}`, `{"color": ["Blue", "Black"]}`. Up to 6 filters, up to 10 values each. A price band goes in `min_price` / `max_price`, not in `filters` |
| `min_price`, `max_price` | search, category | A price range in the store's currency; the `price` facet's options carry `min_price` / `max_price` to send, e.g. `50` and `100` |
| `pid` | product, reviews (send `pid` or `url`) | A product id: `items[].pid` of search or category, or the number in a product link, e.g. `21071503813`. Some items use a style id instead, e.g. `pack-leader-set-US`; ids are case-sensitive |
| `url` | product, reviews | Or a product link, e.g. `https://www.yeti.com/drinkware/tumblers/21071503813.html`; its store and language pick the market. Reviews: yeti.com English links only |
| `variant_id` | variant (send `variant_id`, or `master_id` with `color` and / or `size`) | A variant number: `pid` of product, or a numeric `items[].pid` of search, e.g. `21071503808` |
| `master_id` | variant | The `master_id` product gives, e.g. `rambler`, with `color` and / or `size` |
| `color` | variant | A color as product options list it (`options[].values[].value`), e.g. `black` |
| `size` | variant | A size as product options list it (`options[].values[].value`), e.g. `30-oz`, or `769-ml` and `1.36-l` on yeti.ca |
| `store_id` | stores (optional; or `url`) | Omit for the list; send one `stores[].store_id`, e.g. `houston-store`, for that store |
| `url` | stores | Or a store page link, e.g. `https://www.yeti.com/houston-store.html` |
| `country` | every endpoint | `us` (default) or `ca`. Reviews and stores: `us` only |
| `language` | every endpoint | `en` (default); `es` on `us`, `fr` on `ca`. Reviews and stores: `en` only |

Send ids, paths and filter values as strings, and `page`, `min_price` and `max_price` as numbers.

## Examples

### Search

`/search` with `{"query": "tumbler", "sort": "price_asc", "filters": {"productType": "Gift Sets"}}`: `total` 2, `page_size` 32, `has_more` false, 9 `facets`. One row, abridged, as shown by YETI:

```json
{
  "pid": "21071510449",
  "style_id": "rambler-ceramic-stackable-16oz-2pk",
  "master_id": "rambler-stackable-set",
  "name": "Rambler® 2-Pack 16 oz Stackable Cups",
  "subline": "with DuraSip™ Ceramic Lining",
  "color": "navy",
  "price": 65,
  "price_max": null,
  "list_price": null,
  "price_text": null,
  "starting_price": null,
  "badges": ["YETI EXCLUSIVE", "CUPHOLDER COMPATIBLE", "CERAMIC", "STACKABLE"],
  "promotions": [],
  "customizable": false,
  "colors": [
    { "color": "cape-taupe", "name": "Cape Taupe", "selectable": true, "note": null },
    { "color": "navy", "name": "Navy", "selectable": true, "note": null }
  ]
}
```

One facet, abridged, as returned:

```json
{ "id": "productType", "name": "Product Type", "options": [{ "value": "Tumblers", "count": 73, "selected": false }, { "value": "Mugs", "count": 6, "selected": false }, { "value": "Gift Sets", "count": 2, "selected": true }] }
```

Send it back as `{"query": "tumbler", "filters": {"productType": "Tumblers", "color": ["Blue", "Black"]}}`. Other facets on that answer include `collection` (product family), `capacitySiteFilters` (size), `color`, `beverageType`, `lidType` and `features`; the `price` facet's options carry `min_price` / `max_price` (e.g. "$50 - $99" -> `50` / `100`) to send as fields. Words that match nothing answer an empty list with a note.

### Category

`/category` with `{"path": "/bags/backpacks"}`: `total` 23, `count` 23, `has_more` false, 10 `facets` (`collection`, `price`, `features`, `style`, `colorCollection`, `capacitySiteFilters`, `productType`, `color`, `pursuit`, `tripLength`). One row, abridged, as shown by YETI:

```json
{
  "pid": "26010000434",
  "master_id": "crossroads-backpack",
  "name": "Crossroads® 27L Carry On Backpack",
  "subline": "For carry on travel",
  "price": 184,
  "list_price": 230,
  "badges": ["20% Off", "1-3 DAYS", "LUGGAGE SLEEVE", "15\" LAPTOP SLEEVE"],
  "promotions": ["20% off Crossroads®. See details."],
  "colors": [
    { "color": "rescue-red", "name": "Rescue Red", "selectable": true, "note": null },
    { "color": "black", "name": "Black", "selectable": false, "note": "Color Black is Out Of Stock" }
  ]
}
```

Report it as "$184, list price $230, as shown by YETI, with the site's 20% Off badge". On the same page The Pack Leader Set (`pid` `pack-leader-set-US`) has no `price`: the site writes it as text, `price_text` "Starting at $270", `starting_price` 270. A path the site does not have is a charged `404`.

### Product

`/product` with `{"pid": "21071503813"}`. Abridged, as shown by YETI:

```json
{
  "pid": "21071503813",
  "page_id": "rambler-30oz",
  "master_id": "rambler",
  "name": "Rambler® 30 oz Tumbler",
  "subline": "WITH BLACK MAGSLIDER™ LID",
  "brand": "YETI",
  "upc": "888830371053",
  "currency": "USD",
  "price": 30,
  "list_price": 40,
  "availability": "in_stock",
  "badges": ["25% Off"],
  "promotions": ["25% off Rambler 30 oz. See details.", "Free customization with purchase. See details."],
  "breadcrumbs": [{ "name": "Drinkware", "url": "https://www.yeti.com/drinkware" }, { "name": "Tumblers", "url": "https://www.yeti.com/drinkware/tumblers" }],
  "features": ["Cupholder compatible", "Splash resistant", "Dishwasher safe", "Double-wall vacuum insulated"],
  "options": [
    { "attribute": "color", "values": [
      { "value": "rescue-red", "name": "Rescue Red", "selected": true, "selectable": true, "note": null, "available_with": ["20-oz", "30-oz"] },
      { "value": "stag-red", "name": "Stag Red", "selected": false, "selectable": false, "note": "Color Stag Red is Out Of Stock", "available_with": ["20-oz", "30-oz"] }
    ] },
    { "attribute": "size", "values": [
      { "value": "20-oz", "name": "20 oz", "selected": false, "selectable": true, "note": null, "available_with": ["olive-camo", "stag-red", "olive-kco"] },
      { "value": "30-oz", "name": "30 oz", "selected": true, "selectable": true, "note": null, "available_with": ["olive-camo", "stag-red", "olive-kco"] }
    ] }
  ],
  "combination_count": 29
}
```

The page shows the Rescue Red 30 oz at $30, list price $40, as shown, in 14 colors and 29 color and size pairs (`combinations`). A product the site does not offer is a charged `404`.

On the Canadian store in French, `{"pid": "70000005735", "country": "ca", "language": "fr"}`: `currency` "CAD", `name` "Rambler® Bouteille D'Eau 769 ML", `subline` "avec bouchon à goulot réducteur rabattable", `price` 50, `list_price` null, `upc` null, `badges` ["nouveau"], color names in French ("Camouflage Olive").

### Variant

`/variant` with `{"master_id": "rambler", "color": "black", "size": "30-oz"}`. Abridged, as shown by YETI:

```json
{
  "variant_id": "21071503808",
  "product_type": "variant",
  "master_id": "rambler",
  "name": "Rambler® 30 oz Tumbler",
  "upc": "888830371008",
  "price": 30,
  "list_price": 40,
  "members_only": false,
  "availability_status": "NOT_AVAILABLE",
  "availability_messages": ["Out of Stock"],
  "in_stock_date": null,
  "available": false,
  "custom_only": false,
  "notify_me": true,
  "end_of_life": false,
  "min_order_quantity": 1,
  "max_order_quantity": 99,
  "specs": { "capacity": "30 oz", "outer_width_in": 4, "outer_height_in": 7.8, "empty_weight_lbs": 1.1 }
}
```

Report it as "Black, 30 oz: Out of Stock on yeti.com, with a back-in-stock alert offered, at $30 (list price $40), as shown by YETI". The same variant by number is `{"variant_id": "21071503808"}`. A color and size the site does not offer is a charged `404`. With only `color` or only `size`, `product_type` can be `master` and `price` / `price_max` span the family's variants as the site shows them.

### Suggestions

`/suggestions` with `{"query": "rambler"}`: `result_count` 920 (the site's own count), `terms` ["rambler 20 oz travel mug blue", "rambler lid"], and 4 `products`, e.g. `{"pid": "21071508312", "name": "Rambler® 30 oz Tumbler", "subline": "WITH COLOR-MATCHED MAGSLIDER™ LID", "badges": ["25% Off"], "color_count": 14}`. Suggested products carry no price on YETI: send a `pid` to `/product` for it.

### Reviews

`/reviews` with `{"pid": "21071503813"}`: `total_reviews` 15781 (every rating), `listed_reviews` 8597 (the full reviews the site lists; ratings without a review are not listed), `average_rating` 4.73, `rating_distribution` {"5": 13729, "4": 910, "3": 444, "2": 266, "1": 432}, `recommended_count` 7696, `not_recommended_count` 520, `count` 8. One review, as returned:

```json
{
  "id": "452456951",
  "rating": 5,
  "rating_max": 5,
  "title": null,
  "text": "I have several different sizes of the cup/glassware. I am very pleased.",
  "submitted_at": "2026-11-30T21:49:18.000Z",
  "recommended": null,
  "product_reviewed": "30 oz Tumbler",
  "language": "en_US",
  "helpful_votes": 3,
  "unhelpful_votes": 0,
  "verified_purchaser": false,
  "incentivized": false,
  "syndicated": false,
  "photo_count": 0,
  "brand_response": null
}
```

These are the newest 8 reviews only; older reviews are not offered. `brand_response` is YETI's own reply where there is one. Quote the totals and the average as the site's own figures and do not write a summary of reviews you were not given.

### Stores

`/stores` with `{}`: `count` 28, rows `{"store_id": "houston-store", "name": "Houston, TX", "group": "US Stores"}` ... and `{"store_id": "calgary-store", "name": "Calgary, AB", "group": "International Stores"}`. Then `/stores` with `{"store_id": "houston-store"}`. Abridged, as the page gives it:

```json
{
  "store_id": "houston-store",
  "name": "YETI Houston",
  "phone": "+17139093121",
  "address": { "street": "4048 Westheimer Road", "city": "Houston", "region": "TX", "postal_code": "77027", "country": "USA" },
  "hours": [{ "day": "monday", "hours": "10:00 AM – 7:00 PM" }, { "day": "sunday", "hours": "11:00 AM – 7:00 PM" }],
  "parking": "Park in the parking lot by our store.",
  "latitude": 29.742363,
  "longitude": -95.446513
}
```

These are YETI's own stores only, not the dealers that also sell YETI, and no store stock is returned. Take store ids from the list rather than guessing them.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def yeti(endpoint, body, timeout=30):
    r = requests.post(f"{BASE}/api/v1/yeti/{endpoint}", headers=HEADERS, json=body, timeout=timeout)
    r.raise_for_status()
    return r.json()

# 1. Search, narrowed by the answer's own filters (1 credit, allow 180 s)
res = yeti("search", {"query": "tumbler", "sort": "price_asc", "filters": {"productType": "Gift Sets"}}, timeout=180)["data"]
print(res["total"], [(f["id"], [o["value"] for o in f["options"][:3]]) for f in res["facets"]])
print([(i["pid"], i["name"], i["price"], i["list_price"]) for i in res["items"][:5]])

# 2. One product with every color and size (1 credit)
item = yeti("product", {"pid": "21071503813"})["data"]
print(item["price"], item["list_price"], item["upc"], item["master_id"])

# 3. Stock status of one color and size (1 credit)
v = yeti("variant", {"master_id": item["master_id"], "color": "black", "size": "30-oz"})["data"]
print(v["price"], v["availability_status"], v["availability_messages"], v["notify_me"])

# 4. The review totals and the newest 8 reviews (1 credit, allow 180 s)
rev = yeti("reviews", {"pid": "21071503813"}, timeout=180)["data"]
print(rev["average_rating"], rev["total_reviews"], [(r["rating"], r["title"]) for r in rev["reviews"]])

# 5. The store list, then one store's hours (1 credit each)
stores = yeti("stores", {})["data"]["stores"]
shop = yeti("stores", {"store_id": stores[0]["store_id"]})["data"]
print(shop["name"], shop["address_text"], shop["phone"], shop["hours"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("YETI") and `notes` that restate the limits; search, category, product, variant, suggestions and reviews also carry `country`, `language` and `currency`.

- **search / category** - `query` (search) or `path` and `url` (category), `filters`, `min_price`, `max_price`, `sort`, `site_sort`, `page`, `page_size`, `total`, `has_more`, `count`, `items` [grid row], `facets` [{`id`, `name`, `options` [{`value`, `count`, `selected`, `min_price`, `max_price`}]}], `sorts` [{`id`, `label`}].
- **grid row** - `pid`, `style_id`, `master_id`, `name`, `subline`, `color`, `url`, `image`, `price`, `price_max`, `list_price`, `price_text`, `starting_price`, `badges`, `promotions`, `customizable`, `colors` [{`color`, `name`, `selectable`, `note`}].
- **product** - `requested`, `pid`, `sku`, `page_id`, `master_id`, `name`, `master_name`, `variation_name`, `subline`, `brand`, `upc`, `url`, `price`, `price_max`, `list_price`, `price_text`, `starting_price`, `availability`, `badges`, `promotions`, `breadcrumbs` [{`name`, `url`}], `features`, `options` [{`attribute`, `values` [{`value`, `name`, `selected`, `selectable`, `note`, `available_with`}]}], `images`, `combination_count`, `combinations` [{`color`, `size`}].
- **variant** - `requested`, `variant_id`, `product_type`, `master_id`, `name`, `master_name`, `variation_name`, `subline`, `upc`, `url`, `price`, `price_max`, `list_price`, `members_only`, `availability_status`, `availability_messages`, `in_stock_date`, `available`, `ready_to_order`, `custom_only`, `notify_me`, `end_of_life`, `min_order_quantity`, `max_order_quantity`, `badges`, `promotions`, `options` [{`attribute`, `label`, `selected`, `values` [{`value`, `name`, `selected`, `selectable`, `custom_only`, `limited_edition`, `available_with`}]}], `specs`, `images`.
- **suggestions** - `query`, `count`, `term_count`, `product_count`, `result_count`, `terms`, `products` [{`pid`, `style_id`, `name`, `subline`, `url`, `image`, `badges`, `color_count`}].
- **reviews** - `requested`, `review_product_id`, `total_reviews`, `listed_reviews`, `average_rating`, `rating_distribution`, `recommended_count`, `not_recommended_count`, `secondary_ratings_averages`, `question_count`, `answer_count`, `count`, `reviews` [{`id`, `rating`, `rating_max`, `title`, `text`, `submitted_at`, `recommended`, `product_reviewed`, `language`, `helpful_votes`, `unhelpful_votes`, `verified_purchaser`, `incentivized`, `syndicated`, `secondary_ratings`, `photo_count`, `brand_response` {`text`, `date`}}].
- **stores** - without `store_id`: `count`, `stores` [{`store_id`, `name`, `group`, `url`}]; with `store_id`: `store_id`, `name`, `url`, `phone`, `address` {`street`, `city`, `region`, `postal_code`, `country`}, `address_text`, `hours` [{`day`, `hours`}], `parking`, `latitude`, `longitude`.

Prices are numbers in the store's currency. `total` is the count YETI shows; the grid can show one product more than once (one tile per size or style), so `has_more` follows the site's own next page, never the count.

## Guardrails

- Name the store "YETI (yeti.com)" or "YETI Canada (yeti.ca)" on first mention, and give every price in the answer's `currency`. Never call this an official YETI API, and never suggest that YETI is involved: Scavio is not affiliated with or endorsed by YETI.
- Prices: every price, list price, badge and promotion is "as shown by YETI" at the `fetched_at` time. Report a price and its list price side by side when asked; do not compute a difference or a percentage yourself, and do not describe an item as a bargain in your own words. Quote a badge such as "25% Off" as the site's own label. Never convert between currencies.
- Stock: quote `availability_messages` and `availability_status` as the site's own status for one color and size at the `fetched_at` time, not a hold or a guarantee. Never state or estimate a number of units: YETI shows none. Never treat `max_order_quantity` as stock, and never derive demand or sell-through.
- Members-only items: say the site sells them to signed-in members only and that they have no price here.
- Reviews: quote the site's own totals and average, and say the reviews are the newest 8 the page gives, each for the item `product_reviewed` names. Never name or describe a reviewer.
- Stores: YETI's own stores only; never present them as every place that sells YETI, and never claim a store has a product in stock.
- Use: keep every use descriptive - answering the user's own question about an item, its colors and sizes, its stock status, its reviews or a store at the moment they ask. Scavio does not store YETI data: each call fetches the public page at the moment the request asks for it, with no response cache. YETI's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name, color, size and pid; do not link deep into YETI pages, and do not republish product images, descriptions or review text at length.
- Read-only: this skill never customizes, adds to a cart, reserves or buys anything.
- Never fabricate prices, ids, UPCs, stock statuses, reviews or store details. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a `country` other than `us` or `ca`, or a `language` the store does not have (`es` is US only, `fr` Canada only); reviews or stores with a market other than `us` in `en`; on search and suggestions, a missing `query` or one over 100 characters; on search and category, a `sort` not in the list, a `page` outside 1-60, `filters` that are not an object of facet ids to a value or an array of values, a `price` filter (send `min_price` / `max_price`), more than 6 filters or 10 values, or `min_price` above `max_price`; on category, neither or both of `path` and `url`, a path that is not lowercase words and dashes, a link not on www.yeti.com or www.yeti.ca, or a language that differs from the path's prefix; on product and reviews, no `pid` or `url`, a pid not in the site's form, or a `pid` and a `url` (or a link and `country` / `language`) naming different products or stores; on variant, neither `variant_id` nor `master_id`, `variant_id` sent with `master_id`, `color` or `size`, `master_id` without `color` or `size`, or a color or size not in the options' form; on stores, both `store_id` and `url`, or a store id not in the list's form.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product, a color and size the site does not offer, a category path the site does not have, a filter value YETI did not apply to the page, or a store id not in the list. Take pids, master ids, option values, paths, filter values and store ids from a previous answer on the same store rather than guessing them.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=yeti-api).
- `502` and `503` mean the store could not be read right now. They are not charged; a `503` carries `Retry-After`. Scavio already retries a failed attempt once before answering.
- Reviews usually take 20 to 75 s, and search and category up to about 95 s with a retry: allow a client timeout of 180 s on reviews, search and category before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.yeti.search({ query: "tumbler", sort: "price_asc", filters: { productType: "Gift Sets" } });
const { data: cat } = await scavio.yeti.category({ path: "/bags/backpacks" });
const { data: item } = await scavio.yeti.product({ pid: "21071503813" });
const { data: ca } = await scavio.yeti.product({ pid: "70000005735", country: "ca", language: "fr" });
const { data: v } = await scavio.yeti.variant({ master_id: "rambler", color: "black", size: "30-oz" });
const { data: sug } = await scavio.yeti.suggestions({ query: "rambler" });
const { data: rev } = await scavio.yeti.reviews({ pid: "21071503813" });
const { data: shop } = await scavio.yeti.stores({ store_id: "houston-store" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.yeti.search(...)`, `category`, `product`, `variant`, `suggestions`, `reviews` and `stores`, with the same parameter names as keyword arguments: `client.yeti.search(query="tumbler", filters={"productType": "Gift Sets"})`, `client.yeti.category(path="/bags/backpacks")`, `client.yeti.product(pid="70000005735", country="ca", language="fr")`, `client.yeti.variant(master_id="rambler", color="black", size="30-oz")`, `client.yeti.suggestions(query="rambler")`, `client.yeti.reviews(pid="21071503813")`, `client.yeti.stores(store_id="houston-store")`. Both SDKs already allow at least 180 s on search, category and reviews; the other endpoints keep the client's own timeout.

## MCP

The Scavio MCP server exposes all 7 endpoints as tools: `search_yeti`, `get_yeti_category`, `get_yeti_product`, `get_yeti_variant`, `get_yeti_suggestions`, `get_yeti_reviews` and `get_yeti_stores`. YETI is opt-in: add `yeti` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,yeti"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/yeti-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=yeti-api), [category](https://scavio.dev/docs/yeti-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=yeti-api), [product](https://scavio.dev/docs/yeti-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=yeti-api), [variant](https://scavio.dev/docs/yeti-variant?utm_source=agent-skills&utm_medium=skill&utm_campaign=yeti-api), [suggestions](https://scavio.dev/docs/yeti-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=yeti-api), [reviews](https://scavio.dev/docs/yeti-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=yeti-api), [stores](https://scavio.dev/docs/yeti-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=yeti-api). Platform page: [scavio.dev/yeti-api](https://scavio.dev/yeti-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=yeti-api).
