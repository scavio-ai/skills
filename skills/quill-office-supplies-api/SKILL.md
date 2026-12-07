---
name: quill-office-supplies-api
description: Quill API for Quill (quill.com, the US online office supply retailer; US only, USD, online only - no stores) - what an item costs online at Quill, as shown to a visitor who is not signed in - the price, the struck-through was price and percent-off text as shown, the selling unit and the site's own per-unit price, quantity price tiers, the subscribe + save offer, availability, the delivery estimate, free shipping and returns terms, rating and review count, key and full specifications, item and model numbers, and the compatible printers of ink and toner (on 2026-12-06 Quill Brand copy paper, 10 reams, item 200885, showed USD 72.99 per carton, USD 7.30 a ream, a subscribe + save price of USD 69.34, in stock, 4.6 stars from 4,354 reviews; a search for copy paper listed 2,005 items; the Hot Deals page listed 1,671 deals) with keyword search and category pages, 24 a page up to page 100, in the site's five sorts with up to 5 refinements (brand, category, delivery speed, price range, rating or any facet); the first page of Quill's Hot Deals with the deal price as shown there; an item's reviews, 10 a page in four sorts, with the rating breakdown; search-box suggestions with top products. 6 endpoints, 1 credit each. No stores, no Rewards+ or business account prices, no reviewer names.
version: 1.0.0
tags: quill, quill-com, quill-api, quill-office-supplies, quill-office-supplies-api, quill-product-data, quill-prices, quill-products, quill-reviews, quill-deals, quill-hot-deals, office-supplies, office-supplies-api, office-supplies-prices, copy-paper, ink-and-toner, toner-cartridges, compatible-printers, school-supplies, breakroom-supplies, quantity-pricing, product-search, product-data, product-reviews, us-retail, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/quill-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=quill-office-supplies-api
---

# Quill Office Supplies API - quill.com Prices, Product Data, Reviews, Hot Deals

Read Quill (quill.com), the US online office supply retailer: keyword search, category pages (brand pages are refinements), the first page of Hot Deals, one item, an item's reviews and search-box suggestions. All 6 endpoints return structured JSON and cost 1 credit each.

Quill sells online in the US only, in USD, in English. It has no stores, so there are no store prices and no store stock.

**The job this skill is for: what an item costs online at Quill, as shown by Quill.** Search, category and deals rows carry `sku` (Quill's item number in its product links, digits), `item_number`, `name`, `price`, `was_price`, `percent_off_text`, `unit`, `unit_price_text`, `quantity_prices`, `availability`, `rating` and `review_count`. `/product` takes a `sku` and adds the subscribe + save price, the delivery estimate, shipping and returns terms, brand, model number, specifications and, for ink and toner, the compatible printers.

Five limits shape every answer, so say them plainly:
- **Values are as shown by Quill.** `price` is Quill's online price in USD as its site shows it to a visitor who is not signed in. `was_price` (the struck-through price) and `percent_off_text` are Quill's own figures, returned exactly as given; Scavio computes no discount. Rewards+ member prices and business account prices are not covered. Report every figure "as shown by Quill", with the `fetched_at` time.
- **Hot Deals prices belong to the Hot Deals page.** `/deals` returns the first page of Quill's Hot Deals (up to 48) in the page's own order. Its `price` is the deal price as shown on Quill's Hot Deals page, and it can differ from the price on the item's own page (`/product`). Quill changes the selection and its total from one request to the next, and further pages are not offered.
- **Units matter.** `unit` is the selling unit as shown (e.g. "Per carton") and `unit_price_text` the site's own per-unit price; `quantity_prices` lists the site's quantity price tiers when it shows more than one. `price_in_cart` true means the site shows the price only in the cart.
- **Reviews carry no people.** 10 a page, sorted newest, helpful, highest or lowest rating, with the rating breakdown; each review has its rating, title, text, date, the site's verified-buyer flag and helpful votes. No reviewer names. Reviews with a rating only have no title or text.
- **Brands are refinements.** A brand within a search or category is a `filters` token (e.g. `Brand_Hammermill`), as `facets[].values[].filter` gives it; up to 5 refinements in all.

Not available: stores, store stock or store prices, question and answer text, Rewards+ or business account prices, a delivery date for a ZIP, the ink finder, Hot Deals pages after the first, price history, orders and checkout.

Why not the official API: Quill offers no public developer API for product data. This skill reads the public pages of quill.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Quill for copy paper, ink and toner, school supplies, breakroom supplies or other items by keyword, with prices and units
- List the items in one Quill category or department, or one brand within it, sorted by price, rating or on-sale first
- See what Quill's Hot Deals page shows right now, with the deal price, was price and percent-off text as shown
- Read one Quill item: price, was price, unit and per-unit price, quantity tiers, subscribe + save price, availability, delivery estimate, shipping and returns terms, specifications and compatible printers
- Read an item's reviews and rating breakdown, newest, most helpful, highest or lowest rated first
- See what Quill's search box suggests for a few typed letters, with top products and their prices

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=quill-office-supplies-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=quill-office-supplies-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Quill call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/quill/search` | Keyword search, 24 a page, sorted and refined, with total, pages and facets | 1 |
| `POST /api/v1/quill/category` | One category listing or department page, 24 a page, sorted and refined like search, with the page's category links | 1 |
| `POST /api/v1/quill/deals` | The first page of Quill's Hot Deals (up to 48) with the deal price as shown there | 1 |
| `POST /api/v1/quill/product` | One item: price, was price, unit, quantity tiers, subscribe + save, availability, delivery, shipping and returns, specifications, compatible printers | 1 |
| `POST /api/v1/quill/reviews` | An item's reviews, 10 a page in four sorts, with the rating breakdown | 1 |
| `POST /api/v1/quill/suggestions` | What the search box suggests for a text: keywords and top products with prices | 1 |

## Workflow

1. **Find items.** `/search` with `query`, or `/category` with a `category` path (e.g. `copy-paper/cbc/228`). `/suggestions` turns a few letters into search keywords. `/deals` takes no input.
2. **Narrow.** Send a `facets[].values[].filter` token back in `filters` (e.g. `Brand_Hammermill`, `Delivery_Next day`, `Product Ratings_4`). Category paths come from `categories[].path`, a product's `breadcrumbs` and `redirected_to_category`.
3. **Read one item.** `/product` with `sku` (a row's `sku`, e.g. `200885`; keep leading zeros) or a product `url`.
4. **Reviews.** `/reviews` with the same `sku`, then `page` and `sort` as needed.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords, an item number or a model number, 1-200 characters, e.g. `copy paper` |
| `query` | suggestions (required) | The text typed into the search box, 1-60 characters, e.g. `toner` |
| `category` | category (send `category` or `url`) | A category as Quill's links write it: `<slug>/<type>/<id>` (`copy-paper/cbc/228`, `colored-copy-paper/cbk/120754`, `office-supplies/cbu/2`) or `<type>/<id>` (`cbc/228`); type is `cbc`, `cbk`, `cbl` or `cbd` (category listings) or `cbu` (a department page) |
| `url` | category | Or a quill.com category link (`https://www.quill.com/copy-paper/cbc/228.html`) |
| `page` | search, category | Page 1-100, 24 items a page |
| `sort` | search, category | `best_match` (default), `price_asc`, `price_desc`, `rating` (highest rated) or `on_sale`: Quill's sort menu |
| `filters` | search, category | Up to 5 refinement tokens exactly as `facets[].values[].filter` gives them, e.g. `["Brand_Hammermill"]`, `["Delivery_Next day"]` |
| `sku` | product, reviews (send `sku` or `url`) | A Quill item number: `items[].sku`, 4-10 digits, e.g. `200885` |
| `url` | product, reviews | Or a quill.com product link: `items[].url` (`https://www.quill.com/<slug>/cbs/<sku>.html`) |
| `page` | reviews | Page 1-1000, 10 reviews a page |
| `sort` | reviews | `newest` (default), `helpful`, `rating_desc` or `rating_asc` |

## Examples

### Search

`/search` with `{"query": "copy paper"}`: `total` 2005, `total_pages` 84, `has_more` true, 24 rows, `sort_shown` "Best match" and 20 facets (Delivery, Category, Brand, Paper Type, Sheet Dimension, More Ways to Save, Number of Reams, Price, Color Family, Brightness, ...). The first row, as shown by Quill:

```json
{
  "sku": "200885",
  "item_number": "901-720222CT",
  "name": "Quill Brand® 8.5\" x 11\" Copy Paper, 20 lbs., 92 Brightness, 500 Sheets/Ream, 10 Reams/Carton (720222CT)",
  "url": "https://www.quill.com/quill-brand-copy-paper-8-1-2-x-11-92-bright-20-lb-10-reams-500-sheets-720222/cbs/200885.html",
  "price": 72.99,
  "price_text": "$72.99",
  "was_price": null,
  "was_price_text": null,
  "percent_off_text": null,
  "unit": "Per carton",
  "unit_price_text": "$7.30/Ream",
  "quantity_prices": [],
  "min_quantity": 1,
  "quantity_multiple": 1,
  "price_in_cart": false,
  "promo_labels": [],
  "subscribe_save_text": "5% off with subscribe + save",
  "delivery_text": "Next-day delivery",
  "availability": "in_stock",
  "rating": 4.6,
  "review_count": 4354,
  "position": 1
}
```

Each facet is `{name, values: [{label, count, filter, selected}]}`; the Brand facet showed Hammermill with 104 (`filter` `Brand_Hammermill`). Send a value's `filter` back in `filters`.

A search the site answers with one product page returns no rows and `redirected_to_product` {`sku`, `url`}; a search it answers with a category page sets `redirected_to_category` {`path`, `url`} and returns that page's items. A search with no matches answers 200 with `total` 0.

### Category

`/category` with `{"category": "copy-paper/cbc/228"}`: `category` {`type` cbc, `id` 228, `name` "Shop Copy & Printer Paper for the Office", `path` copy-paper/cbc/228}, `breadcrumbs` Paper > Copy & Printer Paper for the Office, `total` 1754, `total_pages` 74, 24 rows, 19 facets and 18 `categories`, the category links the page shows, as shown by Quill:

```json
[
  { "type": "cbk", "id": "169436", "name": "10 Ream copy paper", "count": 86, "url": "https://www.quill.com/10-reams-paper/cbk/169436.html", "path": "10-reams-paper/cbk/169436" },
  { "type": "cbl", "id": "23873", "name": "Cardstock", "count": 584, "url": "https://www.quill.com/card-stock/cbl/23873.html", "path": "card-stock/cbl/23873" },
  { "type": "cbk", "id": "120754", "name": "Colored paper", "count": 391, "url": "https://www.quill.com/colored-copy-paper/cbk/120754.html", "path": "colored-copy-paper/cbk/120754" }
]
```

Send a `path` back as `category`. A department page (`cbu`) returns the department's own category links as `categories`.

### Deals

`/deals` with `{}`: `page_size` 48, `total` 1671, `count` 48. One row, as shown on Quill's Hot Deals page:

```json
{
  "sku": "163147",
  "item_number": "901-720700CT",
  "name": "Quill Brand® 8.5\" x 11\" Multipurpose Copy Paper, 20 lbs., 94 Brightness, 500 Sheets/Ream, 10 Reams/Carton (720700CT)",
  "price": 64.99,
  "price_text": "$64.99",
  "was_price": 84.99,
  "was_price_text": "$84.99",
  "percent_off_text": "24% off",
  "unit": "Per carton",
  "unit_price_text": "$6.50/Ream",
  "promo_labels": ["Sale"],
  "subscribe_save_text": "5% off with subscribe + save",
  "availability": null,
  "rating": 4.6,
  "review_count": 2006,
  "position": 1
}
```

Hot Deals rows carry no availability. A desk chair on the same page showed `quantity_prices` of USD 179.99 for 1, USD 161.99 for 2-4 and USD 143.99 for 5 or more (`max_quantity` null means no limit). The same request a few minutes later can list a different selection and total.

### Product

`/product` with `{"sku": "200885"}`. Abridged, as shown by Quill:

```json
{
  "requested_sku": "200885",
  "sku": "200885",
  "item_number": "901-720222CT",
  "model_number": "720222",
  "brand": "Quill Brand",
  "color": "White",
  "price": 72.99,
  "price_text": "$72.99",
  "was_price": null,
  "percent_off_text": null,
  "unit": "Per carton",
  "unit_price_text": "$7.30/Ream",
  "unit_conversion": "1 CARTON = 10 EACH",
  "quantity_prices": [],
  "min_quantity": 1,
  "quantity_multiple": 1,
  "price_in_cart": false,
  "subscribe_save": { "label": "Extra 5% off", "price": 69.34, "price_text": "$69.34" },
  "availability": "in_stock",
  "delivery_estimate": "Tomorrow, Dec 7",
  "free_shipping": true,
  "shipping_transit_days": { "min": 1, "max": 3 },
  "returns": { "days": 30, "free": true },
  "rating": 4.6,
  "review_count": 4354,
  "key_specs": [
    { "name": "Brightness", "value": "92" },
    { "name": "Weight", "value": "20" },
    { "name": "Paper size", "value": "8.5\" x 11\"" },
    { "name": "Sheets", "value": "500" },
    { "name": "Reams", "value": "10" }
  ],
  "compatible_printers": [],
  "breadcrumbs": [
    { "name": "Paper", "url": "https://www.quill.com/bulk-printer-paper-best-price/cbu/28.html" },
    { "name": "Copy & Printer Paper for the Office", "url": "https://www.quill.com/copy-paper/cbc/228.html" },
    { "name": "10-Ream Case of Copy & Printer Paper", "url": "https://www.quill.com/10-reams-paper/cbk/169436.html" }
  ]
}
```

`specifications` listed 18 name-value pairs and `description_bullets` 7 lines. `delivery_estimate` is the site's estimate for a visitor without a ZIP. On ink and toner pages, `compatible_printers` lists `{brand, models}` as the page shows them.

### Reviews

`/reviews` with `{"sku": "200885"}`: `rating` 4.6, `review_count` 4355, `rating_distribution` 5 stars 79% (3432), 4 stars 13% (566), 3 stars 4% (154), 2 stars 1% (60), 1 star 3% (143), `total_pages` 436, `sort` newest, `count` 10. One review:

```json
{
  "id": "422382460",
  "rating": 3,
  "title": "Thin",
  "text": "I know it says that it is 20 lb paper, but this last box I ordered doesn't seem like it is. ???",
  "date": "2026-12-02",
  "verified_buyer": true,
  "helpful_yes": 0,
  "helpful_no": 0,
  "photos": []
}
```

`sort_shown` is the order Quill applied; when it differs from `sort`, a note says so. An item with no reviews, or an unknown item number, answers 200 with `review_count` 0.

### Suggestions

`/suggestions` with `{"query": "toner"}`: `count` 16, 14 `keywords` ("toner", "toner cartridge", "toner box", ... "brother toner", "hp toner") and 2 `products`, each with `position`, `sku`, `name`, `url`, `image`, `price`, `price_text`, `was_price`, `was_price_text` and `quantity_prices` (the first, an HP 148X black toner cartridge, showed USD 281.99). Send a keyword to `/search` or a `sku` to `/product`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def quill(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/quill/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search Quill (1 credit, allow 180 s)
res = quill("search", {"query": "copy paper", "sort": "price_asc"})["data"]
print(res["total"], [(i["sku"], i["name"], i["price"], i["unit"]) for i in res["items"][:5]])

# 2. One item in full (1 credit)
item = quill("product", {"sku": res["items"][0]["sku"]})["data"]
print(item["price"], item["was_price"], item["unit_price_text"], item["subscribe_save"], item["availability"])

# 3. Its reviews, most helpful first (1 credit)
rev = quill("reviews", {"sku": item["sku"], "sort": "helpful"})["data"]
print(rev["rating"], rev["review_count"], [r["title"] for r in rev["reviews"]])

# 4. One brand within a category (1 credit)
cat = quill("category", {"category": "copy-paper/cbc/228", "filters": ["Brand_Hammermill"]})["data"]
print(cat["total"], [(i["sku"], i["price"]) for i in cat["items"][:5]])

# 5. The first page of Hot Deals (1 credit)
deals = quill("deals", {})["data"]
print(deals["total"], [(i["sku"], i["price"], i["was_price"], i["percent_off_text"]) for i in deals["items"][:5]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `retailer` ("Quill"), `country` (`us`), `currency` (`USD`) and `notes` that restate the limits.

- **search** - `query`, `redirected_to_category` {`path`, `url`} or null, `redirected_to_product` {`sku`, `url`} (only when the site answers with one product page), `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `sort`, `sort_shown`, `filters_applied`, `items` [{`position`, `sku`, `item_number`, `name`, `url`, `image`, `price`, `price_text`, `was_price`, `was_price_text`, `percent_off_text`, `unit`, `unit_price_text`, `quantity_prices` [{`min_quantity`, `max_quantity`, `price`}], `min_quantity`, `quantity_multiple`, `price_in_cart`, `promo_labels`, `subscribe_save_text`, `delivery_text`, `availability`, `rating`, `review_count`}], `facets` [{`name`, `values` [{`label`, `count`, `filter`, `selected`}]}].
- **category** - `category` {`type`, `id`, `name`, `path`, `url`}, `breadcrumbs` [{`name`, `url`}], the list fields as in search, and `categories` [{`type`, `id`, `name`, `count`, `url`, `path`}] (the page's category links).
- **deals** - `page` (1), `page_size` (48), `total`, `count`, `items` (as in search).
- **product** - `requested_sku`, `sku`, `item_number`, `model_number`, `brand`, `name`, `url`, `images`, `color`, `price`, `price_text`, `was_price`, `was_price_text`, `percent_off_text`, `unit`, `unit_price_text`, `unit_conversion`, `quantity_prices`, `min_quantity`, `quantity_multiple`, `price_in_cart`, `subscribe_save` {`label`, `price`, `price_text`}, `availability`, `delivery_estimate`, `free_shipping`, `shipping_transit_days` {`min`, `max`}, `returns` {`days`, `free`}, `rating`, `review_count`, `key_specs` [{`name`, `value`}], `description_bullets`, `specifications` [{`name`, `value`}], `compatible_printers` [{`brand`, `models`}], `breadcrumbs` [{`name`, `url`}].
- **reviews** - `sku`, `rating`, `review_count`, `rating_distribution` [{`stars`, `percent`, `count`}], `page`, `page_size`, `total_pages`, `has_more`, `sort`, `sort_shown`, `count`, `reviews` [{`id`, `rating`, `title`, `text`, `date`, `verified_buyer`, `helpful_yes`, `helpful_no`, `photos`}].
- **suggestions** - `query`, `count`, `keywords` (strings), `products` [{`position`, `sku`, `name`, `url`, `image`, `price`, `price_text`, `was_price`, `was_price_text`, `quantity_prices`}].

Prices are decimals in USD; `price_text`, `was_price_text`, `percent_off_text` and `unit_price_text` are the site's own text. `availability` is `in_stock`, `out_of_stock`, `preorder`, `backorder`, `discontinued`, `limited_availability`, `sold_out` or null.

## Guardrails

- Name the store "Quill (quill.com)" on first mention and give every price in USD. Describe Quill only as the US online office supply retailer; do not describe its ownership.
- Prices: `price`, `was_price`, `percent_off_text`, `quantity_prices` and `subscribe_save` are "as shown by Quill" to a visitor who is not signed in, at the `fetched_at` time. Report each figure as the site gave it, side by side when the user asks; do not compute a difference or a percentage between them, do not apply a subscription or a quantity tier to a price, and do not call an item cheap or a bargain beyond the site's own words. A Hot Deals `price` is the deal price as shown on Quill's Hot Deals page, never the item's own page price. Rewards+ and business account prices are not covered.
- Stock: `availability` is Quill's online status only. Quill has no stores; never claim store stock or a store price.
- Use: keep every use descriptive - answering the user's own shopping question about an item, a category, the deals or the reviews at the moment they ask. Quill's terms of use say its materials may not be reproduced, republished, posted, transmitted or distributed without Quill's prior written permission. Do not store the answers, build a collection of items, prices or reviews from them, republish or resell them, track prices over time, or feed them into any model or dataset. Scavio does not store Quill data: each call fetches the public page at the moment the request asks for it, with no response cache. Read the current terms for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and `sku`; do not republish photos, specifications or review text at length.
- Reviews: never name or describe a reviewer; the API returns none.
- Never fabricate prices, item numbers, model numbers, counts or delivery estimates. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search, a missing `query` or one over 200 characters; on suggestions, a missing `query` or one over 60 characters; on category, neither or both of `category` and `url`, a `category` that is not a `<slug>/<type>/<id>` or `<type>/<id>` path with type `cbc`, `cbk`, `cbl`, `cbd` or `cbu`, or a link that is not a quill.com category link; a `page` outside 1-100 (reviews 1-1000), a `sort` not in the list, more than 5 `filters`, or a filter that is not a `Facet_Value` token; on product and reviews, neither `sku` nor `url`, a `sku` that is not 4-10 digits, a link that is not a quill.com product link, or a `sku` and `url` that name different items.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown category or item number. A search with no matches is not an error: it answers with `total` 0.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=quill-office-supplies-api).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`.
- Every endpoint usually answers in about 3-10 seconds, with slow spells up to 60 seconds. Allow a client timeout of 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.quill.search({ query: "copy paper", sort: "price_asc" });
const { data: item } = await scavio.quill.product({ sku: "200885" });
const { data: rev } = await scavio.quill.reviews({ sku: "200885", sort: "helpful" });
const { data: cat } = await scavio.quill.category({ category: "copy-paper/cbc/228", filters: ["Brand_Hammermill"] });
const { data: deals } = await scavio.quill.deals();
const { data: sug } = await scavio.quill.suggestions({ query: "toner" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.quill.search(...)`, `category`, `deals`, `product`, `reviews` and `suggestions`, with the same parameter names as keyword arguments: `client.quill.search(query="copy paper")`, `client.quill.product(sku="200885")`, `client.quill.deals()`.

## MCP

The Scavio MCP server exposes all 6 endpoints as tools: `search_quill`, `get_quill_category`, `get_quill_deals`, `get_quill_product`, `get_quill_reviews` and `get_quill_suggestions`. Quill is opt-in: add `quill` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,quill"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/quill-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=quill-office-supplies-api), [category](https://scavio.dev/docs/quill-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=quill-office-supplies-api), [deals](https://scavio.dev/docs/quill-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=quill-office-supplies-api), [product](https://scavio.dev/docs/quill-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=quill-office-supplies-api), [reviews](https://scavio.dev/docs/quill-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=quill-office-supplies-api), [suggestions](https://scavio.dev/docs/quill-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=quill-office-supplies-api). Platform page: [scavio.dev/quill-api](https://scavio.dev/quill-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=quill-office-supplies-api).
