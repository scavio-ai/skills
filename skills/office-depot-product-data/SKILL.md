---
name: office-depot-product-data
description: Office Depot API for Office Depot and OfficeMax (officedepot.com, the US office supply retailer; Office Depot and OfficeMax share one online store; US only, USD) - what an item costs online at Office Depot, as shown to a visitor who is not signed in - the price, the regular price and Office Depot's own savings figure with its end date, the unit, bulk price tiers, the subscription price, the online quantity, the delivery promise, same-day delivery, store pickup, delivery-only, walk-in-only, clearance and overstock flags, manufacturer number, UPC, specifications, variants and related item numbers, rating and review count (on 2026-12-06 Boise X-9 copy paper, 10 reams, item 196517, showed USD 48.99 with a regular price of USD 71.89, Office Depot's own savings figure of USD 22.90 through 12/26/26, a subscription price of USD 46.54 and 9,762 available online; a search for stapler listed 120 items; Electronics with the On Sale refinement listed 283) with keyword search and category pages, 24 a page up to page 100, in the site's five sorts with up to 3 refinements (brand, availability, On Sale, Clearance, Pickup & Save or any facet) and the category's own tree; an item's rating breakdown, its 4 newest written reviews and its photo reviews; search-box suggestions with categories; one Office Depot or OfficeMax store by store number with address, hours, phone and services. 6 endpoints, 1 credit each. No store stock, store prices or store search by ZIP; no reviewer names; business contract prices not covered.
version: 1.0.0
tags: office-depot, officedepot, office-depot-api, office-depot-product-data, office-depot-prices, office-depot-products, office-depot-reviews, office-depot-stores, office-depot-clearance, officemax, officemax-api, officemax-prices, office-supplies, office-supplies-prices, copy-paper, ink-and-toner, staplers, school-supplies, office-electronics, bulk-pricing, product-search, product-data, product-reviews, upc, us-retail, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/officedepot-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=office-depot-product-data
---

# Office Depot Product Data API - OfficeMax, Prices, Bulk Pricing, Reviews

Read Office Depot (officedepot.com), the US office supply retailer: keyword search, category pages (brand and deal pages included), one item, an item's reviews, search-box suggestions and one store by its number. All 6 endpoints return structured JSON and cost 1 credit each.

Office Depot and OfficeMax share one online store: officemax.com opens the same site, so one platform covers both and there is no brand parameter. Office Depot sells online in the US only, in USD, in English.

**The job this skill is for: what an item costs online at Office Depot, as shown by Office Depot.** Search and category rows carry `sku` (Office Depot's item number, digits), `name`, `brand`, `price`, `regular_price`, `savings_text`, `unit`, `rating`, `review_count` and `online_quantity`. `/product` takes a `sku` and adds the savings block with its end date, bulk price tiers, the subscription price, the delivery promise, the item's flags, specifications and variants.

Five limits shape every answer, so say them plainly:
- **Values are as shown by Office Depot.** `price` is Office Depot's online price in USD as its site shows it to a visitor who is not signed in. `regular_price`, `savings` and `savings_text` are Office Depot's own figures, returned exactly as given; Scavio computes no discount. Business account (ODP Business) contract prices are not covered. Report every figure "as shown by Office Depot", with the `fetched_at` time.
- **Online quantity is not store stock.** `online_quantity` is the quantity Office Depot shows available online. Store stock and store prices are not offered, and listing rows carry no availability status.
- **Store is one store by its number.** `/store` needs an Office Depot or OfficeMax store number; there is no store search by ZIP or city.
- **Reviews are what the item's page shows.** The 4 newest written reviews and the reviews with photos the page loads, with the rating breakdown; no other page, sort or star filter. No reviewer names, ids or locations. Question counts only, no question or answer text.
- **Brand pages and deals are refinements of a category.** On Sale, Clearance and Pickup & Save are `filters` tokens (`Featured_Items--On_Sale`, `Featured_Items--Clearance`, `Featured_Items--Pickup_XaX_Save`) sent with a category or a search; up to 3 refinements in all.

Not available: store stock, store prices, store search by ZIP or city, review paging, question and answer text, price history, orders and checkout.

Why not the official API: Office Depot offers no public developer API for retail data. This skill reads the public pages of officedepot.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Office Depot or OfficeMax for staplers, copy paper, ink and toner, school supplies or other items by keyword, with prices and online quantity
- List the items in one Office Depot category, one brand within a category, or the items marked On Sale, Clearance or Pickup & Save, sorted by price, newest or rating
- Read one Office Depot item: price, regular price, Office Depot's own savings figure and its end date, bulk price tiers, subscription price, delivery promise, flags, specifications, UPC and variants
- Read an item's rating breakdown, newest reviews and photo reviews
- See what Office Depot's search box suggests for a few typed letters, with matching categories
- Look up one Office Depot or OfficeMax store by store number: address, hours, phone and services

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=office-depot-product-data) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=office-depot-product-data) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. An Office Depot call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/officedepot/search` | Keyword search, 24 a page, sorted and refined, with total, pages, facets and category refinements | 1 |
| `POST /api/v1/officedepot/category` | One category's items (a brand or deal refinement included), 24 a page, sorted and refined like search, with the category's tree | 1 |
| `POST /api/v1/officedepot/product` | One item: prices, savings, bulk tiers, subscription, online quantity, delivery promise, flags, specifications, variants, rating breakdown | 1 |
| `POST /api/v1/officedepot/reviews` | An item's rating breakdown, 4 newest written reviews and its photo reviews | 1 |
| `POST /api/v1/officedepot/suggestions` | What the search box suggests for a text, with matching categories | 1 |
| `POST /api/v1/officedepot/store` | One Office Depot or OfficeMax store by store number: address, phone, hours, services | 1 |

## Workflow

1. **Find items.** `/search` with `query`, or `/category` with a `category` (an id such as `530715`, or a path such as `paper/N-530715`). `/suggestions` turns a few letters into search terms and category ids.
2. **Narrow.** Send a `facets[].values[].filter` token back in `filters` (e.g. `Brand--Swingline`), or `Featured_Items--On_Sale` / `Featured_Items--Clearance` for deals. Category ids come from `breadcrumbs`, `category_refinements`, `categories` and `/suggestions`.
3. **Read one item.** `/product` with `sku` (a row's `sku`, e.g. `196517`) or a product `url`. Each of `variants.skus` is its own item number.
4. **Reviews.** `/reviews` with the same `sku`.
5. **A store.** `/store` with a `store_id` (an Office Depot or OfficeMax store number, e.g. `3248`).

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords, an item number or a manufacturer number, 1-200 characters, e.g. `stapler` |
| `query` | suggestions (required) | The text typed into the search box, 1-60 characters, e.g. `toner` |
| `category` | category (send `category` or `url`) | An id (`530715` or `N-530715`) or a path as category links write it after `/b/`: `paper/N-530715`, `pens/Brand--Pilot/N-4520`, `electronics/Featured_Items--On_Sale/N-9021` |
| `url` | category | Or an officedepot.com category link (`https://www.officedepot.com/b/...`) |
| `page` | search, category | Page 1-100, 24 items a page |
| `sort` | search, category | `relevance` (default), `newest`, `rating` (customer rating), `price_asc` or `price_desc`: Office Depot's sort menu |
| `filters` | search, category | Up to 3 refinement tokens exactly as `facets[].values[].filter` gives them, e.g. `["Brand--Pilot"]`, `["Featured_Items--On_Sale"]`. Refinements already in a category path count toward the 3 |
| `sku` | product, reviews (send `sku` or `url`) | An Office Depot item number: `items[].sku`, digits, e.g. `196517` |
| `url` | product, reviews | Or an officedepot.com product link: `items[].url` |
| `store_id` | store (required) | An Office Depot or OfficeMax store number, digits, e.g. `3248` |

## Examples

### Search

`/search` with `{"query": "stapler"}`: `total` 120, `total_pages` 5, `has_more` true, 24 rows, 11 facets (Availability, Categories, Capacity, Brand, Color, Size (Strip), Features, Size (Staple), Featured Items, Product Type, Number Of Rings) and 29 category refinements. The first row, as shown by Office Depot:

```json
{
  "position": 1,
  "sku": "7380230",
  "name": "Swingline® Standard Staplers",
  "brand": "Swingline",
  "url": "https://www.officedepot.com/a/products/7380230/Swingline-Standard-Staplers/",
  "price": 8.99,
  "price_text": "$8.99",
  "regular_price": 8.99,
  "regular_price_text": "$8.99",
  "savings_text": null,
  "unit": "each",
  "rating": 4.5385,
  "review_count": 13,
  "online_quantity": 27,
  "clearance": false,
  "new": false,
  "sponsored": false,
  "more_options": false,
  "labels": [],
  "department": "Office Supplies",
  "category": "Basic Supplies",
  "sub_category": "Staplers & Staples",
  "category_id": "1886"
}
```

Each facet is `{name, values: [{label, count, filter}]}`; the Brand facet showed Bostitch with 28 and PaperPro with 10 (`filter` `Brand--Bostitch`, `Brand--PaperPro`). Send a value's `filter` back in `filters`.

A search the site answers with one product page (an item number, a UPC) returns no rows and `redirected_to_product` with that `sku`; a search it answers with a category page sets `redirected_to_category` and returns that page's items.

### Category

`/category` with `{"category": "electronics/Featured_Items--On_Sale/N-9021", "sort": "price_desc"}`: `category` Electronics (`id` 9021), `filters_applied` Featured Items: On Sale, `total` 283, `total_pages` 12, 24 rows, and `categories` with Electronics' 12 sub-categories (Batteries & Power Protection, Networking & Cables, Audio, ... Warranties & Services), each with its `children`. One row, abridged, as shown by Office Depot:

```json
{
  "position": 3,
  "sku": "9280196",
  "name": "Epson® FastFoto® FF-680W High-Speed Wireless Desktop Photo Scanner",
  "brand": "Epson",
  "price": 529.99,
  "regular_price": 629.99,
  "savings_text": "$100.00",
  "unit": "each",
  "rating": 4.3314,
  "review_count": 522,
  "online_quantity": 138,
  "labels": ["multiDayDelivery", "ecoConscious", "energyEfficient"],
  "sub_category": "Scanners & Accessories"
}
```

The Featured Items facet of that page listed On Sale 283, Pickup & Save 9, Clearance 54 and New Arrivals 388, each with its `filter` token.

### Product

`/product` with `{"sku": "196517"}`. Abridged, as shown by Office Depot:

```json
{
  "requested_sku": "196517",
  "sku": "196517",
  "name": "Boise® X-9® Multi-Use Printer & Copy Paper, 10 Reams, White, Letter (8.5\" x 11\"), 5000 Sheets Per Case, 20 Lb, 92 Brightness",
  "brand": "BOISE",
  "manufacturer_number": "OX9001-CTN",
  "upc": "50000210607353",
  "price": 48.99,
  "price_text": "$48.99",
  "regular_price": 71.89,
  "regular_price_text": "$71.89",
  "savings": {
    "amount": 22.9,
    "text": "$22.90",
    "expires": "12/26/26",
    "details": [{ "type": "INSTANT_SAVINGS", "amount": 22.9, "text": "$22.90", "expires": "12/26/26", "coupon_code": null }]
  },
  "unit": "case",
  "min_quantity": 1,
  "quantity_increment": 1,
  "bulk_prices": [],
  "subscription": { "subscribable": true, "percent_off_text": "5%", "price": 46.54 },
  "online_quantity": 9762,
  "delivery_message": "Next Business Day Delivery",
  "same_day_delivery_eligible": true,
  "store_pickup_enabled": true,
  "pickup_only": false,
  "delivery_only": false,
  "walk_in_only": false,
  "clearance": false,
  "overstock": false,
  "rating": 4.6806,
  "review_count": 20121,
  "question_count": 3
}
```

`savings` is Office Depot's own figure and end date, as given. `variants` grouped 8 items of this paper by Color, Sheet Size and Reams per Case (each with its own `sku` and `available`), and `alternate_skus` listed 3 related item numbers.

### Reviews

`/reviews` with `{"sku": "196517"}`: `rating` 4.6806, `review_count` 20121, `total_written` 19886, `rating_distribution` 5 stars 16555, 4 stars 2312, 3 stars 360, 2 stars 181, 1 star 713, `recommended_count` 17012, `not_recommended_count` 629, `count` 4 newest, `photo_reviews_total` 217 with the photo reviews the page loaded. Each review has `rating`, `title`, `text`, `date`, `recommended`, `syndicated`, `badges` (such as `incentivizedReview`), `helpful_votes`, `photos` and `responses` (text and date only). `review_count` also counts rating-only reviews, so it can exceed `total_written`.

### Suggestions

`/suggestions` with `{"query": "toner"}`: `count` 20 suggestions in the search box's order ("brother toner", "hp laserjet toner", "hp laserjet toner cartridge", ...) and 3 `categories`: Ink & Toner (`id` 1819363), Fax Machines, All-In-One Printers. Send a category `id` to `/category`.

### Store

`/store` with `{"store_id": "3248"}`. Abridged:

```json
{
  "store_id": "3248",
  "brand": "Office Depot",
  "address": { "line1": "46301 POTOMAC RUN PLAZA", "line2": null, "city": "STERLING", "state": "VA", "zip": "20164" },
  "phone": "+1 571-434-0425",
  "timezone": "America/New_York",
  "hours": [{ "day": "monday", "text": "08:00AM-09:00PM", "open": "08:00AM", "close": "09:00PM" }],
  "services": { "usps": true, "shredding": true, "printer_services": true, "tech_recycling": true, "tech_trade_in": true, "notary": false, "curbside_pickup": true }
}
```

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def officedepot(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/officedepot/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search Office Depot (1 credit, allow 180 s)
res = officedepot("search", {"query": "stapler", "sort": "price_asc"})["data"]
print(res["total"], [(i["sku"], i["name"], i["price"]) for i in res["items"][:5]])

# 2. One item in full (1 credit)
item = officedepot("product", {"sku": res["items"][0]["sku"]})["data"]
print(item["price"], item["regular_price"], item["savings"], item["online_quantity"])

# 3. Its reviews (1 credit)
rev = officedepot("reviews", {"sku": item["sku"]})["data"]
print(rev["rating"], rev["review_count"], [r["title"] for r in rev["reviews"]])

# 4. Clearance items in one category (1 credit)
deals = officedepot("category", {"category": "paper/N-530715", "filters": ["Featured_Items--Clearance"]})["data"]
print(deals["total"], [(i["sku"], i["price"]) for i in deals["items"][:5]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `retailer` ("Office Depot"), `country` (`us`), `currency` (`USD`) and `notes` that restate the limits.

- **search** - `query`, `corrected_query`, `did_you_mean`, `redirected_to_category` {`url`}, `redirected_to_product` {`sku`, `url`} (only when the site answers with one product page), `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `sort`, `filters_applied` [{`facet`, `value`, `filter`}], `breadcrumbs` [{`id`, `name`, `url`}], `items` [{`position`, `sku`, `name`, `brand`, `url`, `image`, `price`, `price_text`, `regular_price`, `regular_price_text`, `savings_text`, `unit`, `rating`, `review_count`, `online_quantity`, `clearance`, `new`, `sponsored`, `more_options`, `labels`, `department`, `category`, `sub_category`, `category_id`}], `facets` [{`name`, `values` [{`label`, `count`, `filter`}]}], `category_refinements` [{`id`, `name`, `count`, `path`, `url`}].
- **category** - `category` {`id`, `name`, `url`}, the list fields as in search, and `categories` [{`id`, `name`, `url`, `children` [{`id`, `name`, `url`}]}] (the category's own tree).
- **product** - `requested_sku`, `sku`, `name`, `brand`, `manufacturer_number`, `upc`, `url`, `images`, `breadcrumbs` [{`name`, `url`, `type`}], `price`, `price_text`, `regular_price`, `regular_price_text`, `savings` {`amount`, `text`, `expires`, `details` [{`type`, `amount`, `text`, `expires`, `coupon_code`}]}, `unit`, `min_quantity`, `quantity_increment`, `bulk_prices` (quantity tiers with their prices, keys as the site names them), `subscription` {`subscribable`, `percent_off_text`, `price`}, `online_quantity`, `delivery_message`, `delivery_days`, `delivery_date`, `same_day_delivery_eligible`, `store_pickup_enabled`, `pickup_only`, `delivery_only`, `walk_in_only`, `clearance`, `overstock`, `new`, `labels`, `rating`, `review_count`, `rating_distribution` [{`stars`, `count`}], `recommended_count`, `not_recommended_count`, `question_count`, `specifications` [{`name`, `value`}], `alternate_skus` [{`sku`, `relationships`, `url`}], `variants` {`style_id`, `attributes` [{`name`, `values`}], `skus` [{`sku`, `url`, `available`, `attributes`}]} (null when the item has none).
- **reviews** - `requested_sku`, `sku`, `item` {`name`, `url`}, `rating`, `review_count`, `rating_range`, `rating_distribution` [{`stars`, `count`}], `recommended_count`, `not_recommended_count`, `question_count`, `answer_count`, `sort` (`newest`), `total_written`, `count`, `reviews` and `photo_reviews_total`, `photo_reviews`: [{`id`, `rating`, `rating_range`, `title`, `text`, `date`, `recommended`, `syndicated`, `badges`, `secondary_ratings` [{`name`, `value`, `range`}], `helpful_votes`, `unhelpful_votes`, `photos`, `responses` [{`text`, `date`}]}].
- **suggestions** - `query`, `count`, `suggestions` [{`position`, `text`}], `categories` [{`id`, `name`, `url`}].
- **store** - `store` {`store_id`, `brand`, `address` {`line1`, `line2`, `city`, `state`, `zip`}, `phone`, `latitude`, `longitude`, `timezone`, `new_store`, `hours` [{`day`, `text`, `open`, `close`}], `services` {`usps`, `shredding`, `printer_services`, `tech_recycling`, `tech_trade_in`, `ink_refill`, `photo_print`, `self_serve_workstations`, `notary`, `furniture_showroom`, `printing_3d`, `cell_phone_repair`, `tech_zone`, `coworking`, `curbside_pickup`}}.

Prices are decimals in USD; `price_text`, `regular_price_text`, `savings_text` and `savings.text` are the site's own text. Store hours are the site's own text in the store's local time.

## Guardrails

- Name the store "Office Depot (officedepot.com)" on first mention and give every price in USD. Say that Office Depot and OfficeMax share one online store only as a fact, when it helps.
- Prices: `price`, `regular_price`, `savings`, `bulk_prices` and `subscription` are "as shown by Office Depot" to a visitor who is not signed in, at the `fetched_at` time. Report each figure as the site gave it, side by side when the user asks; do not compute a difference or a percentage between them, do not apply a coupon or a subscription to a price, and do not call an item cheap or a bargain beyond the site's own words. Business contract prices are not covered.
- Stock: `online_quantity` is the online quantity only. Never present it as a store's stock and never claim that a store holds an item.
- Use: keep every use descriptive - answering the user's own shopping question about an item, a category, its reviews or a store at the moment they ask. Office Depot's terms of use permit copying portions of its site only to place an order with Office Depot or to use the site as a shopping resource; otherwise its contents may not be copied, republished or mirrored without Office Depot's prior written permission. Do not store the answers, build a collection of items, prices or reviews from them, republish or resell them, track prices over time, or feed them into any model or dataset. Scavio does not store Office Depot data: each call fetches the public page at the moment the request asks for it, with no response cache. Read the current terms for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and `sku`; do not republish photos, specifications or review text at length.
- Reviews: never name or describe a reviewer; the API returns none.
- Never fabricate prices, item numbers, UPCs, quantities, store details or counts. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search, a missing `query` or one over 200 characters; on suggestions, a missing `query` or one over 60 characters; on category, neither or both of `category` and `url`, a `category` that is not an id, a path ending in `N-` and digits, or a www.officedepot.com/b/ link, or the clearance listing itself (send a category with `["Featured_Items--Clearance"]` instead); a `page` outside 1-100, a `sort` not in the list, more than 3 refinements in all (a category path's included), or a filter that is not a `Facet--Value` token; on product and reviews, neither `sku` nor `url`, a `sku` that is not 3-9 digits, a link that is not an Office Depot product link, or a `sku` and `url` that name different items; on store, a missing `store_id` or one that is not digits.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown category, item number or store number. A search with no matches is not an error: it answers with `total` 0.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=office-depot-product-data).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`.
- Search, category, product, reviews and suggestions take about 10-60 seconds; store is a single lighter call. Allow a client timeout of 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.officedepot.search({ query: "stapler", sort: "price_asc" });
const { data: item } = await scavio.officedepot.product({ sku: "196517" });
const { data: rev } = await scavio.officedepot.reviews({ sku: "196517" });
const { data: sale } = await scavio.officedepot.category({ category: "electronics/N-9021", filters: ["Featured_Items--On_Sale"] });
const { data: store } = await scavio.officedepot.store({ store_id: "3248" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.officedepot.search(...)`, `category`, `product`, `reviews`, `suggestions` and `store`, with the same parameter names as keyword arguments: `client.officedepot.search(query="stapler")`, `client.officedepot.product(sku="196517")`.

## MCP

The Scavio MCP server exposes all 6 endpoints as tools: `search_officedepot`, `get_officedepot_category`, `get_officedepot_product`, `get_officedepot_reviews`, `get_officedepot_suggestions` and `get_officedepot_store`. Office Depot is opt-in: add `officedepot` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,officedepot"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/officedepot-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=office-depot-product-data), [category](https://scavio.dev/docs/officedepot-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=office-depot-product-data), [product](https://scavio.dev/docs/officedepot-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=office-depot-product-data), [reviews](https://scavio.dev/docs/officedepot-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=office-depot-product-data), [suggestions](https://scavio.dev/docs/officedepot-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=office-depot-product-data), [store](https://scavio.dev/docs/officedepot-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=office-depot-product-data). Platform page: [scavio.dev/officedepot-api](https://scavio.dev/officedepot-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=office-depot-product-data).
