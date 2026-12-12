---
name: adorama-api
description: Adorama API for Adorama (adorama.com, the New York photo, video, audio and electronics store; US store, USD) - what a camera, a lens, a microphone, a light or a used camera body costs today as shown by Adorama, the price it shows now and the higher list price beside it, its sale end date, the total of its mail-in rebates and its badge, Adorama's own stock status and wording (In Stock, Backordered with its ships-in text, Pre Order Now with its date), its flags for pickup at its New York City store, used items with their grade range and unit count, refurbished and pre-order flags, rating and review count, and for one product every color, kit or used unit with its own grade, price and stock, UPC, what is in the box, highlights, Adorama's review summary with its star breakdown, its Q&A counts and up to the 30 newest review texts (on 2026-12-12 the search "sony a7 iv" with the Sony E lens mount filter, sorted price low to high, counted 94 items, 73 new and 21 used; the Sony Alpha a7 IV, SKU ISOA7M4, read 1,998 USD beside a list price of 2,498 with a sale price ending 2026-12-28 04:59 UTC and 850 USD in mail-in rebates, In Stock, 4.8 stars from 296 reviews; the category Audio/Microphones counted 2,139 new items). Keyword search with Adorama's total and its new / used split, condition new or used, a category, its filters with counts and six sorts; one category by path or link with its subcategories; one product by SKU or page link. 3 endpoints, 1 credit each; search usually 3 to 20 s, allow 180 s; category and product usually 2 to 10 s, allow 120 s. US store only. No search suggestions, full specification tables, refurbished condition filter or other countries.
version: 1.0.0
tags: adorama, adorama-api, adorama-com, adorama-prices, adorama-search, adorama-product-data, adorama-used, adorama-used-cameras, adorama-in-stock, adorama-stock-status, adorama-rebates, adorama-reviews, adorama-categories, cameras, camera-prices, mirrorless-cameras, dslr, lenses, lens-prices, camera-kits, used-cameras, used-lenses, used-gear, refurbished, open-box, microphones, pro-audio, lighting, pro-video, drones, electronics, rebates, pre-order, stock-status, product-reviews, product-search, product-data, ecommerce, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/adorama-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=adorama-api

---

# Adorama API - Camera, Lens, Audio and Used Gear Prices, Stock Status, Reviews

Read Adorama (adorama.com), the New York store for cameras, lenses, used camera gear, microphones and pro audio, lighting, pro video, drones and electronics. Keyword search, one category and one product in full. All three endpoints return structured JSON and cost 1 credit each.

**US store only.** Adorama is served for its United States store, in USD. `country` takes `us` only (the default); no other country is offered.

Adorama and adorama.com are trademarks of their owner. Scavio is not affiliated with or endorsed by Adorama; this skill reads the public pages of the store on request.

**The job this skill is for: what an item costs at Adorama today, new or used, the list price and rebates the site shows beside it, whether the site shows it in stock, and what one product is exactly (its colors, kits or used units, what is in the box and what buyers wrote about it).** Search and category rows carry `sku`, `name`, `brand`, `price`, `list_price`, `lowest_used_price`, `rebate_savings`, `badge`, `condition`, `refurbished`, `used_grades`, `variant_count`, `stock_status`, `stock_note`, `pre_order`, `store_pickup`, `rating` and `rating_count`. `/product` adds every variant (colors and kits, or every used unit with its grade, price and what is included), `sale_ends`, `expected`, UPC and maker part number, `in_the_box`, `highlights`, the review summary with `star_breakdown`, the Q&A counts and the newest `reviews`.

Seven limits shape every answer, so say them plainly:
- **1 credit per call.** Search, category and product cost 1 credit each. `credits_used` in the response is the truth. A not-found (`404`) and an empty answer are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed differs per endpoint.** Search: usually 3 to 20 s, at times about a minute; allow 180 s. Category and product: usually 2 to 10 s, at times about 25 s; allow 120 s. Set those client timeouts.
- **Prices as shown.** `price` is the price Adorama shows now, in USD; `list_price` is the higher price it shows beside it (its list price, or the earlier price of a used unit it has reduced), `null` when it shows none. `sale_ends` is the end of Adorama's own sale price (UTC), `rebate_savings` the total of the mail-in rebates it lists, `badge` its own label (for example "20% Off" or "$35 PRICE DROP"). Savings are never computed.
- **Stock is Adorama's own wording.** `stock_status` and `stock_note` are the site's words (In Stock; Backordered with its ships-in text; Pre Order Now with its ship date), `in_stock` its in / out flag, `store_pickup` and `in_store` its flags for its New York City store. Adorama shows no unit counts.
- **A used row is a group.** A used search or category row stands for a group of used units: `variant_count` of them, `used_grades` their grade range, `price` the lowest unit price. `/product` with its `sku` lists every unit with its own grade, price and what is included.
- **Filters the site did not apply are reported.** Filter values are matched without regard to case. Adorama shows its list without a filter that matches nothing, so a value it did not apply comes back in `unmatched_filters` and `notes` names it: take facet ids and values from `facets` of an answer.
- **Reviews are text, title and date only.** `/product` returns up to the 30 newest review texts the page shows, with title and date and no star per review, plus Adorama's own summary (`rating`, `review_count`, `star_breakdown`). A reviewer's name is never returned.

Not available: search suggestions, full specification tables (`highlights` and `in_the_box` are returned), a refurbished condition filter (rows carry a `refurbished` flag), other countries, price history and orders.

Why not the official API: Adorama offers no public product API for its store. This skill reads the store's public pages on request instead, with no account.

See also: `bh-photo-api` for B&H Photo, `best-buy-product-data` for Best Buy, `micro-center-api` for Micro Center, `sweetwater-api` for Sweetwater, `amazon-product-data` for Amazon and `walmart-product-data` for Walmart. Compare prices only with each answer's date.

## When to trigger

Use this skill when the user asks to:
- Search Adorama for cameras, lenses, microphones, lights or other gear by keyword, with prices, list prices, rebates and the site's badges
- Find used cameras and lenses at Adorama: search or a category with `condition` used, each row with its grade range, unit count and lowest price
- Sort by price, savings, newest or rating, or narrow with Adorama's own filters (brand, price range, rating, discount, NYC store pickup and the category's own specs such as lens mount or resolution)
- Browse one Adorama category (for example Audio/Microphones) and its subcategories
- Read one Adorama product by its SKU or link: price, list price, sale end, rebates, stock wording, every color, kit or used unit with its own price, what is in the box and highlights
- Read what buyers wrote about one product: its rating, star breakdown and the newest review texts

Do not use it for search suggestions, full specification tables, other countries, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=adorama-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=adorama-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Adorama call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Allow 180 s on search and 120 s on category and product.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/adorama/search` | Items for the words typed: 24 a page with Adorama's total and its new / used split, price and list price, used items with their grade range and unit count, stock status, pre-order and refurbished flags, rating and review count, rebate total and badge; condition new or used, a category, Adorama's filters with counts and six sorts. Words that are exactly an Adorama SKU open that product | 1 |
| `POST /api/v1/adorama/category` | One category by its path or link (for example Audio/Microphones): 24 items a page with the same fields, filters, sorts and price range, new items by default or used items, and the category's subcategories and parent | 1 |
| `POST /api/v1/adorama/product` | One product by SKU or page link: price, list price, sale end date, rebate total, stock status and expected date, UPC and maker part number, gray-market, refurbished, discontinued and no-returns flags, what is in the box, highlights, category path, every variant (colors and kits, or every used unit with its grade, price and what is included), NYC store pickup flags, the review summary with its star breakdown, Q&A counts and up to the 30 newest review texts | 1 |

## Workflow

1. **Find items.** `/search` with a `query`, or `/category` with a `path`. Send `condition` used for used gear, a `sort`, and from an answer's `facets` the filters to narrow it.
2. **Browse.** `categories[].path` of an answer opens a category, or narrows a search when sent as its `category`; `category_path` and `parent_category` lead back up.
3. **Page.** While `has_more` is true, send `page` 2, 3 ... with the same inputs.
4. **Read a product.** `/product` with `sku` (`items[].sku` of an answer) or one product page `url`. A used row's `sku` lists every used unit; a unit's own `sku` opens its group.
5. **Answer.** Quote `price`, `list_price`, `rebate_savings` and `stock_status` with `stock_note` as Adorama shows them, with the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. The words typed into Adorama's search box, up to 120 characters, e.g. `sony a7 iv`. Words that are exactly an Adorama SKU (e.g. `isoa7m4`) open that product: the answer holds that one item and `opened_product` names it |
| `category` | Search inside one category: a `categories[].path` of an answer (e.g. `Photography/Cameras`) or an Adorama category link |
| `condition` | `all` (default), `new` or `used` (Adorama's used and open-box items) |
| `sort` | `relevance` (default, Adorama's own Relevancy order), `price_asc`, `price_desc`, `savings`, `newest` or `rating` |
| `filters` | Adorama's own filters, `{facet: value}` or `{facet: [values]}`, from `facets[].id` and `facets[].options[].value` of an answer, e.g. `{"Lens Mount": "Sony E"}` or `{"Brand": ["Sony", "Sigma"]}`. Up to 10 values a facet and 20 in all; case does not matter. Condition goes in `condition`, not here |
| `price_min`, `price_max` | A price range in whole USD (Adorama's own price range box). Send it here or as `filters["Price Range"]`, not both |
| `page` | The page of results, 1-100 (default 1), 24 items a page |
| `country` | `us` (the only store served; default) |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `path` | A category path as Adorama writes it, `categories[].path` or `category_path[].path` of an answer, e.g. `Audio/Microphones` or `Photography/Cameras/Mirrorless-Cameras`. Send `path` or `url` |
| `url` | Or an Adorama category link, e.g. `https://www.adorama.com/l/Audio/Microphones` |
| `condition` | `new` (default, Adorama's own category view) or `used` |
| `sort`, `filters`, `price_min`, `price_max`, `page`, `country` | As in search. A category takes no `query`: use search with `query` and `category` |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `sku` | The item's Adorama SKU: `items[].sku` of an answer or a `variants[].sku`, e.g. `ISOA7M4`. A used unit's SKU opens its group. Send `sku` or `url` |
| `url` | Or one product page link, e.g. `https://www.adorama.com/sony-alpha-a7-iv-mirrorless-camera-body-34mp-full-frame-4k/p/isoa7m4` |
| `country` | `us` (the only store served; default) |

Send the query, path and SKU as strings and `page`, `price_min` and `price_max` as numbers.

## Examples

All captured on 2026-12-12 on the US store.

### Search

`/search` with `{"query": "sony a7 iv", "sort": "price_asc", "filters": {"Lens Mount": "Sony E"}}`: `total` 94, `new_count` 73, `used_count` 21, `pages` 4, `count` 24, `has_more` true, `unmatched_filters` {}. Adorama's own results for these words include related models and lenses. A used row and a new row, as shown by Adorama:

```json
{
  "sku": "IMCSOA7M2",
  "name": "Sony Alpha a7II Mirrorless Digital Camera Body",
  "brand": "Sony",
  "category": ["Photography", "Cameras", "Mirrorless Cameras"],
  "price": 158,
  "list_price": 193,
  "lowest_used_price": null,
  "rebate_savings": null,
  "badge": "$35 PRICE DROP",
  "condition": "used",
  "refurbished": false,
  "used_grades": ["Excellent", "For Parts"],
  "variant_count": 13,
  "in_stock": true,
  "stock_status": "In Stock",
  "stock_note": null,
  "pre_order": false,
  "store_pickup": true,
  "in_store": true,
  "rating": 4.5,
  "rating_count": 460
}
```

```json
{
  "sku": "ISOA7M3",
  "name": "Sony Alpha a7 III 24MP UHD 4K Mirrorless Camera",
  "brand": "Sony",
  "maker_part": "ILCE7M3/B",
  "price": 1398,
  "list_price": 1998,
  "lowest_used_price": 897,
  "rebate_savings": 350,
  "badge": "30% Off",
  "condition": "new",
  "used_grades": [],
  "variant_count": 1,
  "stock_status": "In Stock",
  "rating": 5,
  "rating_count": 807
}
```

Report them as "a used Sony Alpha a7II body: 13 used units graded Excellent to For Parts, from 158 USD as shown by Adorama (list price 193, badge $35 PRICE DROP)" and "Sony Alpha a7 III, 1,398 USD as shown by Adorama beside a list price of 1,998, with 350 USD in mail-in rebates listed; In Stock; used from 897; 5 stars from 807 reviews".

A facet, as Adorama gives it for these results:

```json
{ "id": "In Store Pick Up", "name": "In Store Pick Up", "options": [{ "value": "FREE Ship to Store", "name": "FREE Ship to Store", "count": 81, "selected": false }, { "value": "NYC Store Pickup", "name": "NYC Store Pickup", "count": 71, "selected": false }] }
```

Other facets on that answer: Brand, Price Range, Ratings & Reviews (`4 & up`, `5`), Filter By (In Stock, Used, Specials, Kits only ...), Discount (`10% Off or More` ...), and the category's own specs (Resolution, Sensor Size, Kit Style, Color ...). A value that is not one of these, such as `{"In Store Pick Up": "Pick up in NYC store"}`, comes back in `unmatched_filters`. The words `isoa7m4` opened the product page: `total` 1, `opened_product` "ISOA7M4".

### Category

`/category` with `{"path": "Audio/Microphones", "sort": "rating"}`: `condition` new, `total` 2,139, `new_count` 2,139, `used_count` 186, `pages` 90, `parent_category` {"name": "Audio", "path": "Audio"}, and 13 subcategories with counts (Condenser Microphones 192, Shotgun Microphones 190, Wireless Microphones 829 ...), each with its `path`. The first row: Hollyland LARK M2 DUO 2-Person Wireless Combo Mic System, SKU HLLARKM2CMBO, 79.20 USD beside a list price of 99, used from 74, In Stock, badge Trending. The DJI Mic 2 (SKU DJIMIC2) read 199 USD beside 269, `stock_status` "Backordered" with the `stock_note` "Generally ships in 2 months (order today: for est. delivery Jan 2027)".

A path Adorama does not know is a charged `404`.

### Product

`/product` with `{"sku": "ISOA7M4"}`. Part of the product, as shown by Adorama (`variants`, `in_the_box`, `highlights` and `reviews` shortened or left out here):

```json
{
  "requested": "ISOA7M4",
  "sku": "ISOA7M4",
  "name": "Sony Alpha a7 IV Mirrorless Camera",
  "brand": "Sony",
  "model": "ALPHA A7 IV",
  "upc": "027242923577",
  "maker_part": "ILCE-7M4/B",
  "condition": "new",
  "refurbished": false,
  "gray_market": false,
  "discontinued": false,
  "pre_order": false,
  "price": 1998,
  "list_price": 2498,
  "on_sale": true,
  "sale_ends": "2026-12-28T04:59:00Z",
  "rebate_savings": 850,
  "badge": "20% Off",
  "in_stock": true,
  "stock_status": "In Stock",
  "stock_note": null,
  "expected": null,
  "store_pickup": true,
  "in_store": true,
  "used_options_text": "See all Used options (28) from $1,638",
  "rating": 4.8,
  "rating_count": 296,
  "review_count": 296,
  "star_breakdown": [{ "stars": 5, "count": 272, "percent": 92 }, { "stars": 4, "count": 14, "percent": 5 }, { "stars": 3, "count": 2, "percent": 1 }, { "stars": 2, "count": 5, "percent": 2 }, { "stars": 1, "count": 3, "percent": 1 }],
  "questions": 9,
  "answers": 20,
  "reviews": [{ "title": "Great mirrorless", "text": "So happy with my purchase! Fast, light. Easy and intuitive.", "date": "2026-12-02T05:45:22" }]
}
```

Report it as "Sony Alpha a7 IV (Adorama SKU ISOA7M4), 1,998 USD as shown by Adorama beside a list price of 2,498, sale price ending 2026-12-28 04:59 UTC, with 850 USD in mail-in rebates listed; In Stock; 28 used options from 1,638 USD; 4.8 stars from 296 reviews (272 five-star)". The answer held 30 review texts, 9 lines in `in_the_box` (the camera, an NP-FZ100 battery, a USB charger ...) and 6 `highlights` (33MP Full-Frame Exmor R CMOS Sensor, 4K60p Recording ...).

The used group the same day, `/product` with `{"sku": "IMCSOA7M4"}`: `condition` used, `price` 1,638 (the lowest unit), `new_item_price` 1,998, and 28 `variants`, one per used unit, each with its own grade, price and what is included, for example:

```json
{ "sku": "US2124887", "condition": { "code": "E+", "name": "Excellent Plus" }, "price": 1842, "new_item_price": 1998, "stock_status": "In Stock", "store_pickup": false, "includes": ["Battery", "Caps", "USB Charging block and cable"] }
```

A SKU Adorama does not know is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def adorama(endpoint, body):
    # search: usually 3 to 20 s, allow 180 s; category and product: usually 2 to 10 s, allow 120 s
    timeout = 180 if endpoint == "search" else 120
    r = requests.post(f"{BASE}/api/v1/adorama/{endpoint}", headers=HEADERS, json=body, timeout=timeout)
    if r.status_code in (502, 503):
        # not charged: the site is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Search with one of Adorama's own filters, lowest price first (1 credit)
res = adorama("search", {"query": "sony a7 iv", "sort": "price_asc", "filters": {"Lens Mount": "Sony E"}})["data"]
print(res["total"], res["new_count"], res["used_count"], res["unmatched_filters"])
for i in res["items"]:
    print(i["sku"], i["name"], i["condition"], i["price"], i["list_price"], i["stock_status"], i["used_grades"])

# 2. Used gear in one category (1 credit)
used = adorama("category", {"path": "Photography/Cameras/Mirrorless-Cameras", "condition": "used", "sort": "price_asc"})["data"]
print(used["total"], [(i["name"], i["price"], i["variant_count"]) for i in used["items"][:5]])

# 3. One product with its variants and newest reviews (1 credit)
p = adorama("product", {"sku": "ISOA7M4"})["data"]
print(p["name"], p["price"], p["list_price"], p["sale_ends"], p["rebate_savings"], p["stock_status"], p["stock_note"])
for v in p["variants"]:
    print(v["sku"], v["condition"]["name"], v["price"], v["stock_status"])
print(p["rating"], p["review_count"], [r["title"] for r in p["reviews"][:5]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Adorama"), `country` ("us"), `currency` ("USD") and `notes` that restate the limits.

- **search / category** - `store`, `country`, `currency`, `query`, `category`, `condition`, `sort`, `filters`, `price_range`, `searched_for`, `corrected_from`, `unmatched_filters`, `page`, `page_size`, `total`, `new_count`, `used_count`, `pages`, `count`, `has_more`, `items` [{`sku`, `name`, `brand`, `url`, `image`, `maker_part`, `category`, `price`, `list_price`, `new_item_price`, `lowest_used_price`, `rebate_savings`, `badge`, `condition`, `refurbished`, `used_grades`, `variant_count`, `in_stock`, `stock_status`, `stock_note`, `pre_order`, `available_to_buy`, `no_returns`, `store_pickup`, `in_store`, `rating`, `rating_count`}], `facets` [{`id`, `name`, `options` [{`value`, `name`, `count`, `selected`}]}], `categories` [{`name`, `path`, `count`, `subcategories`}], `parent_category`, `category_path` [{`name`, `path`}], `opened_product`, `notes`.
- **product** - `store`, `country`, `currency`, `requested`, `sku`, `selected_variant`, `name`, `brand`, `model`, `url`, `image`, `upc`, `maker_part`, `condition`, `refurbished`, `gray_market`, `discontinued`, `pre_order`, `no_returns`, `available_to_buy`, `price`, `list_price`, `new_item_price`, `on_sale`, `sale_ends`, `rebate_savings`, `badge`, `in_stock`, `stock_status`, `stock_note`, `expected`, `store_pickup`, `in_store`, `category_path`, `in_the_box`, `highlights`, `used_options_text`, `new_item`, `variants` [{`sku`, `name`, `url`, `condition` {`code`, `name`}, `options`, `colors`, `upc`, `maker_part`, `price`, `list_price`, `new_item_price`, `on_sale`, `sale_ends`, `badge`, `in_stock`, `stock_status`, `stock_note`, `expected`, `pre_order`, `available_to_buy`, `store_pickup`, `in_store`, `includes`}], `rating`, `rating_count`, `review_count`, `star_breakdown` [{`stars`, `count`, `percent`}], `questions`, `answers`, `reviews` [{`title`, `text`, `date`}], `notes`.

Prices are numbers in USD. `sku` is the key for `/product`. `new_item_price` is the new item's price Adorama shows beside a used one; `lowest_used_price` the lowest used price it shows beside a new item. `searched_for` and `corrected_from` are set when Adorama searched for other words than the ones sent, and `notes` say so. `total`, `new_count` and `used_count` are Adorama's own counts. `category_path` runs from the top, and its paths work in `/category`. `questions` and `answers` are Adorama's own Q&A counts; the Q&A text is not returned.

## Guardrails

- Name the store on first mention as "Adorama (adorama.com, US)" and give every price in USD. Never call this an official Adorama API, and never suggest that Adorama is involved: Scavio is not affiliated with or endorsed by Adorama.
- Prices: every price is "as shown by Adorama" at the `fetched_at` time. Quote `list_price`, `badge`, `sale_ends` and `rebate_savings` only as the site shows them; never compute a saving and never call a price the lowest.
- Stock: quote `stock_status` and `stock_note` as Adorama's own words. Never present them as unit counts, and never predict when an item will be back.
- Used gear: grades (`used_grades`, `condition.name`) are Adorama's own. Quote them as shown; never judge the condition of a unit yourself.
- Reviews: quote review text as written, with its date. Never attribute a review to a person; no reviewer names are returned.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its stock wording or its reviews at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item or a price. Scavio does not store Adorama data: each call fetches the public page at the moment the request asks for it, with no response cache. Adorama's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name and Adorama SKU; do not link to Adorama pages, and do not republish images, review texts or product text at length.
- Read-only: this skill never signs in, never reserves and never orders anything.
- Never fabricate prices, numbers, stock wording, grades, rebates or reviews. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("Adorama is temporarily unavailable. Please try again."), or Adorama asked for a visitor check on this request ("Nothing was charged: try again in a little while."). Neither is charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means Adorama is busy right now (`Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a SKU Adorama does not know (`Adorama has no product ... (take sku from search)`), a category path it does not know (`Adorama has no category ...`), or a search the site answers with its own not-found page. Take SKUs and paths from a previous answer rather than guessing them.
- An empty answer is charged too: no items for a search or category ("Adorama shows no items for this search."), no more items past a page. `notes` says so.
- `400` means a missing or invalid parameter, and it is not charged: a `country` other than `us`; a missing `query`, one over 120 characters or one without a letter or digit; a `category` or `path` that is not an Adorama category path or link; a `sort` or `condition` outside the list (`all` is search only); `filters` that are not an object, more than 10 values a facet or 20 in all, a condition sent as a filter; `price_min` above `price_max`, a price that is not whole dollars, or a price range sent twice; a `page` outside 1-100; a category with a `query`; both or neither of `path` and `url`, or of `sku` and `url`; a link that is not an Adorama product page.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=adorama-api).
- Allow a client timeout of 180 s on search and 120 s on category and product before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.125.0
npm install scavio@0.126.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.adorama.search({ query: "sony a7 iv", sort: "price_asc", filters: { "Lens Mount": "Sony E" } });
const { data: used } = await scavio.adorama.category({ path: "Audio/Microphones", condition: "used" });
const { data: product } = await scavio.adorama.product({ sku: "ISOA7M4" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.adorama.search(...)`, `client.adorama.category(...)` and `client.adorama.product(...)`, with the same parameter names as keyword arguments: `client.adorama.search(query="sony a7 iv", sort="price_asc")`, `client.adorama.category(path="Audio/Microphones")`, `client.adorama.product(sku="ISOA7M4")`. Allow 180 s on search and 120 s on category and product.

## MCP

The Scavio MCP server exposes the three endpoints as tools: `search_adorama`, `get_adorama_category` and `get_adorama_product`. Adorama is opt-in: add `adorama` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,adorama"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/adorama-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=adorama-api), [category](https://scavio.dev/docs/adorama-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=adorama-api), [product](https://scavio.dev/docs/adorama-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=adorama-api). Platform page: [scavio.dev/adorama-api](https://scavio.dev/adorama-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=adorama-api).
