---
name: sharkninja-api
description: SharkNinja API for SharkNinja (sharkninja.com and its stores in Canada, the UK, Germany, France, Poland and Mexico, where Shark and Ninja are sold on one site; each store in its own currency and language - USD, CAD in English or French, GBP, EUR in German, EUR in French, PLN in Polish, MXN in Spanish - for search, category, product, variant and suggestions; reviews on the US store) - what a Shark vacuum or a Ninja air fryer, blender, ice cream maker or grill costs on the brand's own store today and whether each color is in stock, as shown by SharkNinja - the price today and the struck price the site shows next to it, a price range where the site shows one, the site's own badges and promotion texts as written, breadcrumbs, what is in the box, every color with its own price, and for one color the site's own stock flag and message ("Out of Stock"), the back-in-stock date exactly as it shows it, its low-stock, discontinued and coming-soon flags, the most one order may hold, warranty and product details; SharkNinja shows no unit counts, UPCs or store stock (on 2026-12-07 the Ninja 6.5-QT Air Fryer Pro, AF181, read $119.99 beside a struck price of $179.99 with the site's "Sale" badge, as shown, in 2 colors, and in Stone Gold, AF181SD, it read $179.99, "Out of Stock", back in stock "Mon Dec 07 2026"; on sharkninja.de the Ninja Dual Zone air fryer DZ300EU read 129.99 EUR beside 199.99 EUR); keyword search and category pages (/vacuums-air-care/vacuum-cleaners, /kitchen/small-kitchen-appliances), 16 items per page with paging and the site's total, in the sorts each store offers (best match, price low to high, price high to low, top sellers, highest rated, most popular), with the site's own brand filter (Shark or Ninja) and its other filters (category, product type, color, collection, features and more, no per-option counts) and a price range; what the search box suggests for a few words (top products with their price text, categories and popular searches); the 8 reviews a product page lists, and on the US store the site's own review totals, average, star distribution, recommendation counts, sub-rating averages, question and answer counts, the first 8 reviews and up to 50 reviews with photos, with the site's own incentivized and verified-buyer badges and SharkNinja's own replies. 6 endpoints, 1 credit each. Reviews are US only; unit counts, UPCs, store stock, later review pages and SharkNinja's other country stores are not offered.
version: 1.0.0
tags: sharkninja, sharkninja-api, shark-ninja, sharkninja-com, sharkninja-product-data, sharkninja-prices, sharkninja-sale, sharkninja-stock, sharkninja-stock-checker, sharkninja-in-stock, sharkninja-reviews, shark, shark-vacuum, shark-vacuums, shark-robot-vacuum, shark-hair-dryer, shark-flexstyle, ninja, ninja-kitchen, ninja-air-fryer, ninja-air-fryers, ninja-air-fryer-prices, ninja-creami, ninja-blender, ninja-blast, ninja-slushi, ninja-coffee-maker, ninja-grill, ninja-foodi, sharkninja-canada, sharkninja-uk, sharkninja-de, sharkninja-fr, sharkninja-pl, sharkninja-mx, home-appliances, kitchen-appliances, vacuums, air-fryers, product-search, product-data, stock-status, back-in-stock, product-reviews, ecommerce, usd, cad, gbp, eur, pln, mxn, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/sharkninja-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=sharkninja-api

---

# SharkNinja API (sharkninja.com) - Shark Vacuum and Ninja Air Fryer Prices, Stock Status, Reviews

Read SharkNinja (sharkninja.com and its country stores), the brand store where Shark and Ninja are sold on one site: keyword search and category pages with the site's own filters, what the search box suggests, one product with every color it comes in, the price and stock status of one color, and the reviews of a product. All 6 endpoints return structured JSON and cost 1 credit each.

`country` picks the store: `us` (the default: sharkninja.com, USD), `ca` (CAD, `language` `en` (default) or `fr`), `gb` (GBP), `de` (EUR, German), `fr` (EUR, French), `pl` (PLN, Polish) or `mx` (MXN, Spanish), each with its own catalog, prices, currency and language. Search, category, product, variant and suggestions cover all seven stores; reviews cover the US store only. SharkNinja's other country stores are not offered. Scavio is not affiliated with or endorsed by SharkNinja; this skill reads the public pages of the store on request.

**The job this skill is for: what a Shark or Ninja item costs on the brand's own store today, and whether each color is in stock, as shown by SharkNinja.** Search and category rows carry `pid`, `name`, `brand`, `category`, `model`, the site's own `price`, `price_max` and `list_price`, `badges`, `promotions`, `features`, `members_only` and every color swatch with its `variant_id` and the site's `selectable` flag. `/product` adds breadcrumbs, what is in the box, every color with its own price, the rating and the 8 reviews the page lists; `/variant` gives one color its price, struck price and the site's own stock flag, message and back-in-stock date.

Eight limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint in every market is 1 credit. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Reviews usually take 20 to 60 s, up to about 180 s with a retry: allow a client timeout of 180 s on reviews. Search, category and product usually take 2 to 15 s; variant and suggestions usually 1 to 8 s.
- **Prices are as shown by SharkNinja**, in the store's own currency. `price` is the price an item sells at today and `list_price` the struck price the site shows next to it (`null` when none is shown); `price_max` is the high end where the site shows a price range. `badges` (e.g. "Sale") and `promotions` are the site's own labels and texts, as written. Scavio computes no saving.
- **Stock is read with variant, and it is a status, never a count.** `/variant` returns the site's own `available` flag, `availability_messages` ("Out of Stock"), `in_stock_date` exactly as the site shows it (e.g. "Mon Dec 07 2026"), `limited_stock`, `discontinued` and `coming_soon`. Search, category and product carry no stock: the product page's own data can lag on stock, so call `/variant` for it. SharkNinja shows no unit counts, no UPCs and no store stock, so none are returned. `max_order_quantity` is the most one order may hold as the site sets it, not stock.
- **Members-only items carry no price.** `members_only` is the site's own flag for an item sold to signed-in members only; its price fields are `null`.
- **Filters have no counts.** `facets` list the site's own filters with their values, but SharkNinja shows no count per option. `brand` (`shark` or `ninja`) is the site's own brand filter.
- **Each store has its own sorts.** The US, UK, German and French stores offer `best_match`, `price_asc` and `price_desc`; Canada and Poland add `top_sellers` and `highest_rated`; Mexico offers `best_match`, `price_asc`, `price_desc`, `top_sellers` and `most_popular`. A sort the store does not offer is refused (`400`).
- **Reviews.** `/product` returns the 8 reviews the product page lists on every store; on the European and Mexican stores those reviews can be in English, as the site shows them. `/reviews` (US store) returns the site's own totals, the first 8 reviews in the site's order and up to 50 reviews with photos; later pages of reviews are not offered. Reviewer names, nicknames, ids and locations are never returned.

Not available: unit counts, UPCs, stock at a store or at other retailers, reviews past the first 8, reviews on the stores outside the US, SharkNinja's other country stores, price history, parts and support pages, orders, carts and checkout.

Why not the official API: SharkNinja offers no public developer API for product or stock data. This skill reads the public pages of the store on request instead, with no account.

See also: multi-brand stores, where they carry the same Shark or Ninja model, `best-buy-product-data`, `target-product-data`, `walmart-product-data`, `kohls-product-data`, `costco-product-data`, `canadian-tire-api`, `argos-stock-checker-api`, `media-expert-api`. Compare only the same model and color, each with its date and currency.

## When to trigger

Use this skill when the user asks to:
- Search SharkNinja by keyword (air fryer, robot vacuum, CREAMi, blender) with prices and struck prices as shown, the site's own badges and promotions, and every color of each item
- Read a SharkNinja category page (vacuum cleaners, small kitchen appliances) with the site's own filters, narrowed to Shark or Ninja, in one of the store's sorts
- Read one Shark or Ninja product: every color it comes in with its own price, what is in the box, breadcrumbs, the rating and the reviews the page lists
- Check whether one color of a Shark or Ninja item is in stock, with the site's own stock message, back-in-stock date and order limit
- Read the same item on the Canadian (English or French), UK, German, French, Polish or Mexican store, in that store's currency and language
- See what SharkNinja's search box suggests for a few words
- Read the review totals, star distribution and first reviews of a product on the US store

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=sharkninja-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=sharkninja-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A SharkNinja call costs 1 credit, so 50 credits cover up to 50 calls.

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
| `POST /api/v1/sharkninja/search` | The site's search results for the words typed: 16 per page with paging, the site's total, the store's sorts, the brand filter and the site's other filters, a price range | 1 |
| `POST /api/v1/sharkninja/category` | One category page by path or link: 16 per page with paging, the site's total, the store's sorts, filters, a price range | 1 |
| `POST /api/v1/sharkninja/product` | One product by pid or link: price and struck price of the color shown, badges, breadcrumbs, what is in the box, every color with its own price, the rating and the 8 reviews the page lists | 1 |
| `POST /api/v1/sharkninja/variant` | One color: price, struck price, the site's stock flag and message, back-in-stock date, low-stock, discontinued and coming-soon flags, order quantity limits, warranty, details | 1 |
| `POST /api/v1/sharkninja/suggestions` | What the search box suggests: top products with their pid and price text, categories and popular searches | 1 |
| `POST /api/v1/sharkninja/reviews` | The site's review totals, average, star distribution, recommendation counts and sub-ratings, the first 8 reviews and up to 50 reviews with photos (US store); allow 180 s | 1 |

## Workflow

1. **Find the item.** `/search` with a `query`, or `/category` with a `path` (e.g. `/vacuums-air-care/vacuum-cleaners`, or a `breadcrumbs[].url` of a product). Narrow with `brand` and with `filters` built from the answer's own `facets`; page with `page`. Each row's `model` and `colors[].variant_id` name the item and its colors.
2. **Read one product.** `/product` with a `pid` (a model number such as `AF181`). `variants` lists every color with its `sku` and its own price.
3. **One color's stock.** `/variant` with a `variant_id`: a `variants[].sku` of product, or a `colors[].variant_id` of search or category.
4. **Another market.** Send the same call with `country` (`ca`, `gb`, `de`, `fr`, `pl` or `mx`; `language` `fr` for Canadian French). Each store has its own catalog and model numbers (e.g. `DZ300EU` on the German store): take a pid from a search on the same store.
5. **Reviews.** `/reviews` with the same US `pid`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search, suggestions (required) | The words typed into the site's search box, 1-100 characters, e.g. `air fryer` |
| `path` | category (send `path` or `url`) | A category path as breadcrumbs and the site's menu link it, e.g. `/vacuums-air-care/vacuum-cleaners`, `/kitchen/small-kitchen-appliances`. A `/fr/` prefix is the Canadian store in French |
| `url` | category | Or a category link on a SharkNinja store; its store and language pick the market |
| `sort` | search, category | `best_match`, `price_asc`, `price_desc`, `top_sellers` (Canada, Poland, Mexico), `highest_rated` (Canada, Poland) or `most_popular` (Mexico). Omit for the site's own default order |
| `page` | search, category | Page number, 1-60 (default 1), 16 items per page |
| `brand` | search, category | `shark` or `ninja`: the site's own brand filter |
| `filters` | search, category | The site's own filters: `facets[].id` of an answer -> one of its `facets[].options[].value` as returned, or an array of them, e.g. `{"classificationSubSubCategory": "Air Fryers"}`, `{"color": ["Black", "White"]}`. Up to 6 filters (brand counts as one), up to 10 values each. A price band goes in `min_price` / `max_price`, not in `filters` |
| `min_price`, `max_price` | search, category | A price range in the store's currency; the `price` facet's options carry `min_price` / `max_price` to send, e.g. `50` and `100` |
| `pid` | product, reviews (send `pid` or `url`) | A model number: `items[].pid` of search, `variants[].sku` of product, or the id that ends a product link, e.g. `AF181`, `BC151WH` |
| `url` | product, reviews | Or a product link on a SharkNinja store; its store and language pick the market. Reviews: US links only |
| `variant_id` | variant (required) | A color's model number: `variants[].sku` of product, or `colors[].variant_id` of search, category or variant, e.g. `AF181SD` |
| `country` | every endpoint | `us` (default), `ca`, `gb`, `de`, `fr`, `pl` or `mx`. Reviews: `us` only |
| `language` | every endpoint | Only the Canadian store has two: `en` (default) or `fr`. Every other store has its own language (`en` on `us` and `gb`, `de`, `fr`, `pl`, `es` on `mx`). Reviews: `en` only |

Send ids, paths and filter values as strings, and `page`, `min_price` and `max_price` as numbers.

## Examples

### Search

`/search` with `{"query": "air fryer", "filters": {"classificationSubSubCategory": "Air Fryers"}}`: `total` 153, `page_size` 16, `has_more` true, 9 `facets`. One row, abridged, as shown by SharkNinja:

```json
{
  "pid": "AF181-MASTER",
  "name": "Ninja 6.5-QT Air Fryer Pro",
  "brand": "Ninja",
  "category": "Air Fryers",
  "model": "AF181",
  "price": 119.99,
  "price_max": 179.99,
  "list_price": null,
  "badges": ["Sale"],
  "promotions": [],
  "features": ["6.5 qt capacity", "6 functions in 1", "Max crisp technology"],
  "availability": null,
  "members_only": false,
  "colors": [
    { "value": "000000", "name": "Black", "variant_id": "AF181", "selectable": true },
    { "value": "8d825a", "name": "Stone Gold", "variant_id": "AF181SD", "selectable": false }
  ]
}
```

One facet, abridged, as returned:

```json
{ "id": "classificationSubSubCategory", "name": "Category", "options": [{ "value": "Air Fryers", "label": "Air Fryers", "selected": true }, { "value": "Countertop Grills", "label": "Countertop Grills", "selected": false }] }
```

Send it back as `{"query": "air fryer", "brand": "ninja", "filters": {"color": ["Black", "White"]}}`. Other facets on that answer include `brand`, `customProductSubType` (product type), `isNew`, `color`, `collection` and `features`; the `price` facet's options carry `min_price` / `max_price` (e.g. "$50 - $99.99" -> `50` / `100`) to send as fields. A filter value the site does not apply is a charged `404`; words the site finds nothing for answer an empty list, charged as a normal call. When the site answers a search with one of its category pages, `landing_url` names it.

### Category

`/category` with `{"path": "/kitchen/small-kitchen-appliances", "sort": "price_desc"}`: `total` 332, `count` 16, `has_more` true, 8 `facets`. One row, abridged, as shown by SharkNinja:

```json
{
  "pid": "MW101-MASTER",
  "name": "Ninja Crispi™ Countertop Microwave and Air Fryer",
  "brand": "Ninja",
  "category": "Microwave",
  "model": "MW101BK1",
  "price": 449.99,
  "price_max": null,
  "list_price": null,
  "badges": [],
  "members_only": false,
  "colors": [
    { "value": "666e7c", "name": "Cyberspace", "variant_id": "MW101BL1BRN", "selectable": true },
    { "value": "b9bdbe", "name": "Silver", "variant_id": "MW101", "selectable": true }
  ]
}
```

A path the store does not have is a charged `404`.

### Product

`/product` with `{"pid": "AF181"}`. Abridged, as shown by SharkNinja:

```json
{
  "pid": "AF181",
  "master_id": "AF181-MASTER",
  "name": "Ninja 6.5-QT Air Fryer Pro",
  "model": "AF181",
  "brand": "Ninja",
  "currency": "USD",
  "price": 119.99,
  "price_max": null,
  "list_price": 179.99,
  "badges": ["Sale"],
  "price_range": { "min": 119.99, "max": 179.99 },
  "variants": [
    { "sku": "AF181SD", "name": "Ninja 6.5-QT Air Fryer Pro in Stone Gold", "color": "Stone Gold", "price": 179.99, "currency": "USD" },
    { "sku": "AF181", "name": "Ninja 6.5-QT Air Fryer Pro", "color": "Black", "price": 119.99, "currency": "USD" }
  ],
  "variant_count": 2,
  "breadcrumbs": [{ "name": "Kitchen" }, { "name": "Small Kitchen Appliances" }, { "name": "Air Fryers" }],
  "in_the_box": ["6.5-qt nonstick basket", "Crisper plate", "20 chef-inspired recipes"],
  "rating": { "average": 4.7, "count": 604 },
  "review_count": 8
}
```

Report it as "$119.99, struck price $179.99, as shown by SharkNinja, with the site's Sale badge". `reviews` holds the 8 reviews the page lists (`id`, `rating`, `title`, `text`, `date_created`, `date_published`, `incentivized`, `photo_count`). No stock here: call `/variant` with a `variants[].sku`. A product the store does not offer is a charged `404`.

On the German store, `{"pid": "DZ300EU", "country": "de"}`: `currency` "EUR", `name` "Ninja Dual Zone Heißluftfritteuse 7,6 L", `price` 129.99, `list_price` 199.99, `rating` {"average": 4.8, "count": 9381}, breadcrumbs and `in_the_box` in German.

### Variant

`/variant` with `{"variant_id": "AF181SD"}`. Abridged, as shown by SharkNinja:

```json
{
  "variant_id": "AF181SD",
  "product_type": "variant",
  "master_id": "AF181-MASTER",
  "name": "Ninja 6.5-QT Air Fryer Pro in Stone Gold",
  "brand": "Ninja",
  "price": 179.99,
  "list_price": null,
  "members_only": false,
  "available": false,
  "availability_messages": ["Out of Stock"],
  "in_stock_date": "Mon Dec 07 2026",
  "limited_stock": false,
  "ready_to_order": true,
  "online": true,
  "discontinued": false,
  "coming_soon": false,
  "min_order_quantity": 1,
  "max_order_quantity": 3,
  "promotions": ["Free shipping above $99", "50% off Expedited Shipping above $99"],
  "colors": [
    { "value": "000000", "name": "Black", "selected": false, "selectable": true, "variant_id": "AF181", "hex": "#000000" },
    { "value": "8d825a", "name": "Stone Gold", "selected": true, "selectable": false, "variant_id": "AF181SD", "hex": "#8d825a" }
  ],
  "warranty": "One (1) Year Limited Warranty"
}
```

Report it as "Stone Gold: Out of Stock on sharkninja.com, back in stock Mon Dec 07 2026 as the site shows it, at $179.99, as shown by SharkNinja". A variant the store does not offer is a charged `404`.

### Suggestions

`/suggestions` with `{"query": "blend"}`: `count` 9, 3 `products`, 3 `categories`, `terms` ["blender", "air fryer", "slushi"]. One product, as returned: `{"pid": "BC251PK", "name": "Ninja Blast™ Max Portable Blender in Dusty Pink", "price": 69.99, "list_price": 99.99, "price_text": "$69.99", "list_price_text": "$99.99"}`. Send a `pid` to `/product`, a category `url` to `/category` and a term to `/search` as `query`.

### Reviews

`/reviews` with `{"pid": "BC151WH"}` (Ninja Blast portable blender, US store): `total_reviews` 2221 (every rating), `listed_reviews` 2205 (the written reviews the site lists), `average_rating` 4.3, `rating_distribution` {"5": 1603, "4": 209, "3": 105, "2": 79, "1": 225}, `recommended_count` 1302, `not_recommended_count` 265, `question_count` 1, `answer_count` 1, `count` 8, `photo_review_total` 201, `photo_review_count` 50. One review, abridged, as returned:

```json
{
  "id": "246834173",
  "rating": 5,
  "rating_max": 5,
  "title": "EASY TO USE",
  "submitted_at": "2023-04-24T18:49:52.000Z",
  "recommended": true,
  "product_reviewed": "Ninja Blast™ Portable Blender in Denim Blue",
  "language": "en_US",
  "helpful_votes": 324,
  "unhelpful_votes": 7,
  "verified_purchaser": false,
  "incentivized": true,
  "syndicated": false,
  "photo_count": 6,
  "brand_response": null
}
```

`incentivized` and `verified_purchaser` are the site's own badges; `brand_response` is SharkNinja's own reply where there is one. Review photos are not returned (`photo_count` only). Quote the totals and the average as the site's own figures and do not write a summary of reviews you were not given.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def sharkninja(endpoint, body, timeout=30):
    r = requests.post(f"{BASE}/api/v1/sharkninja/{endpoint}", headers=HEADERS, json=body, timeout=timeout)
    r.raise_for_status()
    return r.json()

# 1. Search, narrowed by the answer's own filters (1 credit)
res = sharkninja("search", {"query": "air fryer", "filters": {"classificationSubSubCategory": "Air Fryers"}})["data"]
print(res["total"], [(f["id"], [o["value"] for o in f["options"][:3]]) for f in res["facets"]])
print([(i["model"], i["name"], i["price"], i["list_price"]) for i in res["items"][:5]])

# 2. One product with every color (1 credit)
item = sharkninja("product", {"pid": "AF181"})["data"]
print(item["price"], item["list_price"], [(v["sku"], v["color"], v["price"]) for v in item["variants"]])

# 3. Stock status of one color (1 credit)
v = sharkninja("variant", {"variant_id": item["variants"][0]["sku"]})["data"]
print(v["price"], v["available"], v["availability_messages"], v["in_stock_date"])

# 4. The review totals and the first 8 reviews, US store (1 credit, allow 180 s)
rev = sharkninja("reviews", {"pid": "BC151WH"}, timeout=180)["data"]
print(rev["average_rating"], rev["total_reviews"], [(r["rating"], r["title"]) for r in rev["reviews"]])

# 5. The same kind of item on the German store (1 credit)
de = sharkninja("product", {"pid": "DZ300EU", "country": "de"})["data"]
print(de["currency"], de["name"], de["price"], de["list_price"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("SharkNinja"), `country`, `language`, `currency` and `notes` that restate the limits.

- **search / category** - `query` and `landing_url` (search) or `path` and `url` (category), `sort`, `site_sort`, `page`, `page_size`, `total`, `has_more`, `count`, `brand`, `filters`, `min_price`, `max_price`, `items` [grid row], `facets` [{`id`, `name`, `options` [{`value`, `label`, `selected`, `min_price`, `max_price`}]}], `sorts` [{`id`, `label`}]. Page 2 and later carry items, total and sorts; the filters come with page 1.
- **grid row** - `pid`, `name`, `brand`, `category`, `model`, `url`, `price`, `price_max`, `list_price`, `badges`, `promotions`, `features`, `availability`, `members_only`, `colors` [{`value`, `name`, `variant_id`, `selectable`}].
- **product** - `requested`, `pid`, `master_id`, `name`, `model`, `brand`, `url`, `price`, `price_max`, `list_price`, `badges`, `price_range` {`min`, `max`}, `variants` [{`sku`, `name`, `color`, `price`, `currency`, `url`, `image`}], `variant_count`, `breadcrumbs` [{`name`, `url`}], `in_the_box`, `rating` {`average`, `count`}, `reviews` [{`id`, `rating`, `title`, `text`, `date_created`, `date_published`, `incentivized`, `photo_count`}], `review_count`, `images`.
- **variant** - `requested`, `variant_id`, `product_type`, `master_id`, `name`, `brand`, `url`, `price`, `price_max`, `list_price`, `members_only`, `available`, `availability_messages`, `in_stock_date`, `limited_stock`, `ready_to_order`, `online`, `discontinued`, `coming_soon`, `subscription_available`, `min_order_quantity`, `max_order_quantity`, `promotions`, `colors` [{`value`, `name`, `selected`, `selectable`, `variant_id`, `hex`}], `options`, `in_the_box`, `warranty`, `details` [{`label`, `value`}], `images`.
- **suggestions** - `query`, `count`, `product_count`, `category_count`, `term_count`, `products` [{`pid`, `name`, `url`, `price`, `list_price`, `price_text`, `list_price_text`}], `categories` [{`name`, `url`}], `terms`.
- **reviews** - `requested`, `review_product_id`, `total_reviews`, `listed_reviews`, `average_rating`, `rating_distribution`, `recommended_count`, `not_recommended_count`, `secondary_ratings_averages`, `question_count`, `answer_count`, `count`, `reviews` [{`id`, `rating`, `rating_max`, `title`, `text`, `submitted_at`, `recommended`, `product_reviewed`, `language`, `helpful_votes`, `unhelpful_votes`, `verified_purchaser`, `incentivized`, `syndicated`, `secondary_ratings`, `photo_count`, `brand_response` {`text`, `date`}}], `photo_review_total`, `photo_review_count`, `photo_reviews`.

Prices are numbers in the store's currency. `total` is the count SharkNinja shows, and `has_more` follows the site's own next-page button.

## Guardrails

- Name the store "SharkNinja (sharkninja.com)" or the country store you read (e.g. "SharkNinja Germany (sharkninja.de)") on first mention, and give every price in the answer's `currency`. Never call this an official SharkNinja API, and never suggest that SharkNinja is involved: Scavio is not affiliated with or endorsed by SharkNinja.
- Prices: every price, struck price, badge and promotion is "as shown by SharkNinja" at the `fetched_at` time. Report a price and its struck price side by side when asked; do not compute a difference or a percentage yourself, and do not describe an item as a bargain in your own words. Quote a badge such as "Sale" as the site's own label. Never convert between currencies.
- Stock: quote `availability_messages`, `available` and `in_stock_date` as the site's own status for one color at the `fetched_at` time, not a hold or a guarantee, and quote the date exactly as given. Never state or estimate a number of units: SharkNinja shows none. Never treat `max_order_quantity` or `limited_stock` as a count, and never derive demand or sell-through.
- Members-only items: say the site sells them to signed-in members only and that they have no price here.
- Reviews: quote the site's own totals and average, and say which reviews you were given (the 8 the page lists, or the first 8 and the photo reviews `/reviews` returns). Never name or describe a reviewer, and do not quote a brand reply at length.
- Use: keep every use descriptive - answering the user's own question about an item, its colors, its stock status or its reviews at the moment they ask. Scavio does not store SharkNinja data: each call fetches the public page at the moment the request asks for it, with no response cache. SharkNinja's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name, color and model number; do not link deep into SharkNinja pages, and do not republish product images, descriptions or review text at length.
- Read-only: this skill never adds to a cart, reserves or buys anything.
- Never fabricate prices, model numbers, stock statuses, dates or reviews. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a `country` not in the list, or a `language` the store does not have (`fr` or `en` on `ca`; one language on every other store); reviews with a market other than `us`; on search and suggestions, a missing `query` or one over 100 characters; on search and category, a `sort` the store does not offer, a `page` outside 1-60, a `brand` other than `shark` or `ninja`, `filters` that are not an object of facet ids to a value or an array of values, a `price` filter (send `min_price` / `max_price`), more than 6 filters (brand included) or 10 values, a value containing "|", `brand` and `filters.brand` that differ, or `min_price` above `max_price`; on category, neither or both of `path` and `url`, a link that is not a SharkNinja category link, or a `/fr/` path with a market other than Canadian French; on product and reviews, no `pid` or `url`, a pid not in the site's form, or a `pid` and a `url` (or a link and `country` / `language`) naming different products or stores; on variant, a missing `variant_id`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product or variant, a category path the store does not have, or a filter value SharkNinja did not apply to the page. Take model numbers, paths and filter values from a previous answer on the same store rather than guessing them.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=sharkninja-api).
- `502` and `503` mean the store could not be read right now. They are not charged; a `503` carries `Retry-After`. Scavio already retries a failed attempt once before answering.
- Reviews usually take 20 to 60 s, up to about 180 s with a retry: allow a client timeout of 180 s on reviews before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.sharkninja.search({ query: "air fryer", filters: { classificationSubSubCategory: "Air Fryers" } });
const { data: cat } = await scavio.sharkninja.category({ path: "/kitchen/small-kitchen-appliances", sort: "price_desc" });
const { data: item } = await scavio.sharkninja.product({ pid: "AF181" });
const { data: de } = await scavio.sharkninja.product({ pid: "DZ300EU", country: "de" });
const { data: v } = await scavio.sharkninja.variant({ variant_id: "AF181SD" });
const { data: sug } = await scavio.sharkninja.suggestions({ query: "blend" });
const { data: rev } = await scavio.sharkninja.reviews({ pid: "BC151WH" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.sharkninja.search(...)`, `category`, `product`, `variant`, `suggestions` and `reviews`, with the same parameter names as keyword arguments: `client.sharkninja.search(query="air fryer", filters={"classificationSubSubCategory": "Air Fryers"})`, `client.sharkninja.category(path="/kitchen/small-kitchen-appliances")`, `client.sharkninja.product(pid="DZ300EU", country="de")`, `client.sharkninja.variant(variant_id="AF181SD")`, `client.sharkninja.suggestions(query="blend")`, `client.sharkninja.reviews(pid="BC151WH")`. Both SDKs already allow at least 180 s on reviews; the other endpoints keep the client's own timeout.

## MCP

The Scavio MCP server exposes all 6 endpoints as tools: `search_sharkninja`, `get_sharkninja_category`, `get_sharkninja_product`, `get_sharkninja_variant`, `get_sharkninja_suggestions` and `get_sharkninja_reviews`. SharkNinja is opt-in: add `sharkninja` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,sharkninja"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/sharkninja-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=sharkninja-api), [category](https://scavio.dev/docs/sharkninja-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=sharkninja-api), [product](https://scavio.dev/docs/sharkninja-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=sharkninja-api), [variant](https://scavio.dev/docs/sharkninja-variant?utm_source=agent-skills&utm_medium=skill&utm_campaign=sharkninja-api), [suggestions](https://scavio.dev/docs/sharkninja-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=sharkninja-api), [reviews](https://scavio.dev/docs/sharkninja-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=sharkninja-api). Platform page: [scavio.dev/sharkninja-api](https://scavio.dev/sharkninja-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=sharkninja-api).
