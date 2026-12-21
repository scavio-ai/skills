---
name: walmart-product-data
description: "Walmart product data API: keyword search, full product detail by item id, customer reviews with the rating breakdown, category listings, the buy-box offer on an item, marketplace seller storefronts and catalogs, and stores near a US ZIP or Canadian postal code for store-targeted results, as structured JSON. 8 endpoints; 1 credit, or 2 for walmart.com.mx search/category or a store-targeted search/product."
version: 3.2.0
tags: walmart, walmart-product-data, walmart-api, ecommerce, retail, product-search, product-data, pricing, price-monitoring, reviews, buy-box, marketplace-sellers, store-locator, local-inventory, walmart-canada, langchain, crewai, autogen, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    emoji: "\U0001F3EA"
    homepage: https://scavio.dev/docs/walmart-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=walmart-product-data
---

# Walmart Product Data API - Search, Detail, Reviews, Offers

Search Walmart, read a product in full, page its customer reviews, list a category, look up the buy-box offer on an item, read a marketplace seller's storefront and catalog, and find Walmart stores near a ZIP or postal code so search and product results can be targeted at one store. All endpoints return structured JSON.

## When to trigger

Use this skill when the user asks to:
- Search Walmart for products by keyword, price band or sort order
- Look up a Walmart item by its item id (usItemId)
- Read customer reviews and the rating breakdown for a Walmart product
- List the products inside a Walmart category
- Check who holds the buy box on a Walmart listing and at what price
- Look up a Walmart marketplace seller: rating, review count, Pro Seller badge
- See what a Walmart marketplace seller lists, page by page
- Get the search suggestions walmart.com shows for a partial term
- List Walmart's departments and subcategories, or find a category id
- Compare Walmart pricing against another retailer (pair with scavio-amazon, scavio-ebay or scavio-target)
- Search the Canadian (walmart.ca) or Mexican (walmart.com.mx) marketplace
- Find the Walmart stores near a US ZIP or Canadian postal code
- See what a specific Walmart store carries, or a product's availability at that store (walmart.com and walmart.ca)

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=walmart-product-data) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=walmart-product-data) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Endpoints in this skill cost 1 credit each unless the table below says otherwise.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
The smallest purchase is 2,500 credits for $25, and monthly plans work out
cheaper per credit if the usage is steady rather than one-off.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/walmart/search` | 1, or 2 when `domain` is `com.mx` or the request targets a store | Keyword search: `products[]`, `products_count`, `location` |
| `POST /api/v1/walmart/product` | 1, or 2 when the request targets a store | Full product detail by item id |
| `POST /api/v1/walmart/reviews` | 1 | Customer reviews plus the rating breakdown |
| `POST /api/v1/walmart/category` | 1, or 2 when `domain` is `com.mx` | Products in a category, same shape as search |
| `POST /api/v1/walmart/offers` | 1 | The buy-box seller for an item |
| `POST /api/v1/walmart/seller` | 1 | Marketplace seller storefront |
| `POST /api/v1/walmart/seller-products` | 1 | A seller's catalog, 40 a page (path is hyphenated) |
| `POST /api/v1/walmart/suggestions` | 1 | Search-box completions for a partial term, plus shortcut links (walmart.com only) |
| `POST /api/v1/walmart/categories` | 1 | Every department and its subcategories, with `category_id` for `/category` (walmart.com only) |
| `POST /api/v1/walmart/stores` | 1 | Stores near a US ZIP or Canadian postal code, nearest first, with `store_id` |

### Cost rule

Cost is a function of the request body, not a constant. Two things change it:

- `domain: "com"` (US, the default) costs 1 credit
- `domain: "ca"` (Canada) costs 1 credit
- `domain: "com.mx"` (Mexico) costs 2 credits, on `/search` and `/category`
- A store-targeted request (`store_id` + `delivery_zip`) on `/search` or `/product` costs 2 credits, on walmart.com or walmart.ca

So `/search` can cost 2 through either rule, `/category` only through `com.mx`, and `/product` only through store targeting. `/reviews`, `/offers`, `/seller`, `/seller-products`, `/suggestions`, `/categories` and `/stores` are always 1 credit. Never quote a flat price for search, category or product without stating the rule.

## Workflow

1. **Find items:** call `/walmart/search` with `query`. The item id is `id` on each row of `data.products[]` — that is the value the other endpoints take as `product_id`.
2. **Read an item:** call `/walmart/product` with `product_id`.
3. **Reviews:** call `/walmart/reviews` with the same `product_id`, paging with `page` (10 reviews per page).
4. **Browse a category:** call `/walmart/category` with `category_id`.
5. **Buy box:** call `/walmart/offers` with `product_id` to see who currently wins the buy box and at what price.
6. **Sellers:** a product, search or offers response carries `seller_catalog_id`. Pass that numeric id as `seller_id` to `/walmart/seller` for the storefront and to `/walmart/seller-products` for the catalog.
7. **Target a store:** call `/walmart/stores` with `zipcode` (add `"domain": "ca"` for a Canadian postal code). Pick a `store_id` from `data.stores[]`, then send it with `delivery_zip` (and the same `domain`) to `/walmart/search` or `/walmart/product`. The results reflect that store's assortment and availability, and `data.location` confirms the store that was used. Store-targeted calls take 10-60 seconds.

`search`, `reviews`, `category` and `seller-products` paginate with `page` (1-based). On `seller-products`, keep going while `has_next_page` is true. `product`, `offers`, `seller`, `suggestions`, `categories` and `stores` do not paginate.

## Parameters

### Search (`/search`)

| Parameter | Type | Default | Description |
|---|---|---|---|
| `query` | string | required | Search query (1-500 chars) |
| `page` | integer >= 1 | -- | Results page, 1-based |
| `start_page` | integer >= 1 | -- | Deprecated alias for `page`. Prefer `page` |
| `sort_by` | string | `best_match` | `best_match`, `price_low`, `price_high`, `best_seller`, `rating_high`, `new` |
| `min_price` | number | -- | Minimum price filter |
| `max_price` | number | -- | Maximum price filter |
| `fulfillment_speed` | string | -- | `today` or `tomorrow` only |
| `fulfillment_type` | string | -- | `in_store` for in-store pickup |
| `sold_by_walmart` | boolean | `false` | Only items sold by Walmart itself, no marketplace sellers. `com` and `ca` only (`com.mx` answers 400) |
| `domain` | string | `com` | `com` (1 credit), `ca` (1 credit), `com.mx` (2 credits) |
| `delivery_zip` | string | -- | Shopper's 5-digit US ZIP, or Canadian postal code with `domain: "ca"`. Send together with `store_id` |
| `store_id` | string | -- | Store from `/walmart/stores` on the same domain. Send together with `delivery_zip`. 2 credits; `com` and `ca` only |

### Product (`/product`)

| Parameter | Type | Default | Description |
|---|---|---|---|
| `product_id` | string | required | Walmart item id (usItemId), e.g. `13544111159` |
| `delivery_zip` | string | -- | Same as on search. Send together with `store_id` |
| `store_id` | string | -- | Same as on search. 2 credits |
| `domain` | string | `com` | `ca` is accepted only together with `store_id` + `delivery_zip` |

### Reviews (`/reviews`)

| Parameter | Type | Default | Description |
|---|---|---|---|
| `product_id` | string | required | Walmart item id (usItemId) |
| `page` | integer >= 1 | -- | Reviews page, 1-based. 10 reviews per page |
| `sort` | string | -- | `relevancy`, `submission-desc`, `submission-asc`, `rating-desc`, `rating-asc`, `helpful-desc` |

### Category (`/category`)

| Parameter | Type | Default | Description |
|---|---|---|---|
| `category_id` | string | required | Leaf id (`1095191`) or full underscore path (`3944_133251_1095191`) |
| `limit` | integer >= 1 | -- | Trims the returned products. Applied after fetching, so it does NOT reduce cost |
| `page` | integer >= 1 | -- | Results page, 1-based |
| `sort_by` | string | `best_match` | Same six values as search |
| `min_price` | number | -- | Minimum price filter |
| `max_price` | number | -- | Maximum price filter |
| `fulfillment_speed` | string | -- | `today` or `tomorrow` only |
| `sold_by_walmart` | boolean | `false` | Only items sold by Walmart itself, no marketplace sellers. `com` and `ca` only |
| `domain` | string | `com` | `com` (1 credit), `ca` (1 credit), `com.mx` (2 credits) |

### Offers (`/offers`)

| Parameter | Type | Default | Description |
|---|---|---|---|
| `product_id` | string | required | Walmart item id (usItemId), e.g. `2979510112` |

### Seller (`/seller`) and seller products (`/seller-products`)

| Parameter | Type | Default | Description |
|---|---|---|---|
| `seller_id` | string | required | NUMERIC catalog seller id, as returned in `seller_catalog_id`. Example `101480084` |
| `page` | integer | `1` | `/seller-products` only: catalog page, 40 items a page, max 100 |

### Suggestions (`/suggestions`)

| Parameter | Type | Default | Description |
|---|---|---|---|
| `query` | string | required | What a shopper has typed so far, 1-100 characters, e.g. `air fry` |

### Categories (`/categories`)

No parameters: send `{}`. Departments and `browse` links carry a `category_id` for `/category`. Subcategory `cp` links are curated hub pages: they carry a `page_id` and `category_id` is null, because hub ids are not valid Category input.

### Stores (`/stores`)

| Parameter | Type | Default | Description |
|---|---|---|---|
| `zipcode` | string | required | 5-digit US ZIP (`50036`), or a Canadian postal code (`M5V 2T6`, with or without the space) with `domain: "ca"` |
| `domain` | string | `com` | `com` (walmart.com) or `ca` (walmart.ca) |

## Examples

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

# 1. Search (1 credit on the default com domain)
results = requests.post(f"{BASE}/api/v1/walmart/search", headers=HEADERS,
    json={"query": "wireless headphones", "sort_by": "price_low", "max_price": 100}).json()

product_id = results["data"]["products"][0]["id"]   # search rows carry `id`, not `product_id`

# 2. Full product detail
product = requests.post(f"{BASE}/api/v1/walmart/product", headers=HEADERS,
    json={"product_id": product_id}).json()

# 3. Reviews, page 2 (10 per page)
reviews = requests.post(f"{BASE}/api/v1/walmart/reviews", headers=HEADERS,
    json={"product_id": product_id, "page": 2, "sort": "rating-desc"}).json()

# 4. Buy box for an item
offers = requests.post(f"{BASE}/api/v1/walmart/offers", headers=HEADERS,
    json={"product_id": "2979510112"}).json()

# 5. Seller storefront, then their catalog (numeric seller_catalog_id)
seller = requests.post(f"{BASE}/api/v1/walmart/seller", headers=HEADERS,
    json={"seller_id": "101480084"}).json()
catalog = requests.post(f"{BASE}/api/v1/walmart/seller-products", headers=HEADERS,
    json={"seller_id": "101480084", "page": 2}).json()   # 40 a page; check has_next_page

# 6. Mexican marketplace search: this call costs 2 credits, not 1
mx = requests.post(f"{BASE}/api/v1/walmart/search", headers=HEADERS,
    json={"query": "audifonos", "domain": "com.mx"}).json()

# 7. Stores near a ZIP, then one store's search results (2 credits, 10-60s)
stores = requests.post(f"{BASE}/api/v1/walmart/stores", headers=HEADERS,
    json={"zipcode": "50036"}).json()
store_id = stores["data"]["stores"][0]["store_id"]   # nearest first, e.g. "1389"
local = requests.post(f"{BASE}/api/v1/walmart/search", headers=HEADERS, timeout=120,
    json={"query": "whole milk", "delivery_zip": "50036", "store_id": store_id}).json()
print(local["data"]["location"])   # the store the results were served against

# 8. Same on walmart.ca: postal code + domain "ca" on both calls
ca_stores = requests.post(f"{BASE}/api/v1/walmart/stores", headers=HEADERS,
    json={"zipcode": "M5V 2T6", "domain": "ca"}).json()
```

## Response

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }` (`fetched_at` is the ISO time the data was retrieved; nothing is cached), plus an optional `warnings[]` array of strings when part of the request was ignored (a retired parameter, `zipcode` sent to search or product, or store parameters sent to an endpoint that does not take them).

- **search** puts the rows in `data.products[]` with `data.products_count`, and reports the Walmart store the results were served against in `data.location`. Each row's `fulfillment.stock_source` is `store` (on the selected store's shelf), `fulfillment_center` or `marketplace`, and on a store-targeted search `fulfillment.aisle` gives the aisle in that store (e.g. `Z34`), null when the store has none on hand. **category** returns the same product shape as search.
- **product** returns price, rating, images, specifications, availability and seller. `seller_type` is `INTERNAL` for Walmart itself and `EXTERNAL` for a marketplace seller (`is_marketplace_seller`). On a store-targeted call, `fulfillment.pickup` is `true` only when that store has the item for pickup, and `fulfillment.pickup_information` carries Walmart's message (e.g. "Pickup not available at <store>"). `fulfillment.aisle` is the aisle at that store when Walmart lists one, and `fulfillment.available_nearby` is Walmart's flag for stock at a nearby store.
- **reviews** returns the review bodies with ratings, text, author and date, plus the rating breakdown.
- **offers** returns price, seller, condition, `seller_type` / `is_marketplace_seller` and the buy-box flag.
- **seller** returns store name, rating, review count, Pro Seller badge and business details.
- **seller-products** returns 40 items a page with `page`, `total_pages`, `has_next_page` and `total_count`.
- **suggestions** returns about 10 `suggestions` (pos, text, url, image) and `shortcuts` (title, url, category_id, image).
- **categories** returns `departments` (name, url, category_id, page_id, link_type, image, subcategories).
- **stores** returns `data.stores[]` nearest first: `store_id`, `name`, `type`, `distance_miles`, `address`, `latitude`, `longitude`, `open_24_hours`, `hours` and `pickup_types`, plus `zipcode`, `domain` and `count`.

Read `credits_used` on the response rather than assuming a cost, since search, category and product are body-priced.

## Changed in 3.2.0

New: `/suggestions` and `/categories`. `/seller-products` now pages with `page` (40 a page) and returns `page`, `total_pages` and `has_next_page`.

## Changed in 3.1.0

- New `/walmart/stores` endpoint: stores near a US ZIP or Canadian postal code.
- `delivery_zip` and `store_id` work again on `/search` and `/product`, sent together, on walmart.com and walmart.ca. They target one store's assortment and availability and cost 2 credits. `/product` accepts `domain: "ca"` with them.
- `device` is now the only retired parameter.

## Changed in 3.0.0

If you have an older version of this skill installed, stop sending these. The API answers `device` with a `warnings[]` entry rather than an error, which means a request that looks successful was silently unfiltered:

- **`device`** is gone. Desktop, mobile and tablet return identical page data, so the response would not change.
- **`fulfillment_speed: "2_days"`** is gone. It leaked items 3-4 days out.
- **`fulfillment_speed: "anytime"`** is gone. It was a no-op. To mean "anytime", omit the parameter entirely.

`domain` is NOT retired. It is live, it can change the price, and it is the only way to reach walmart.ca and walmart.com.mx.

New since 2.x: `/reviews`, `/category`, `/offers`, `/seller` and `/seller-products`. `sort_by` gained `rating_high` and `new`. `search` and `product` both changed response shape.

## Guardrails

- Never fabricate product names, prices, item ids, ratings or availability. Only return data the API returned.
- `/offers` returns the BUY-BOX SELLER ONLY. It is not the full offer list, and must never be described as one. If the user wants every seller on an item, say that this API cannot enumerate them.
- `/seller-products` returns 40 items a page. Stop when `has_next_page` is false: it turns false on the first short page even when `total_pages` says more, because Walmart counts items it then leaves out. A page past the end returns no items and a warning.
- `/suggestions` and `/categories` are walmart.com only; do not send `domain` to them.
- `seller_id` must be the NUMERIC catalog seller id from `seller_catalog_id`. The GUID form of `seller_id` returns 404.
- `domain` is accepted on `/search`, `/category` and `/stores`, and on `/product` only as `"ca"` together with a store target. The other id-keyed endpoints are US-only.
- `delivery_zip` and `store_id` must be sent together, and only on `/search` and `/product`. One alone is a `400`. Get `store_id` from `/walmart/stores` on the same domain; a `store_id` that does not exist is a `400`. Store targeting works on walmart.com and walmart.ca, not walmart.com.mx.
- `store_id` decides the store. Always read `data.location` to confirm which store the results came from, and tell the user.
- For "is it on the shelf at this store", use a store-targeted call and read `fulfillment.pickup`; on search rows also check `fulfillment.stock_source` is `store`. A marketplace offer (`seller_type: EXTERNAL`) fulfilled by Walmart ships from a fulfillment center and is not store stock, even when `fulfilled_by` is `Walmart`.
- A store-targeted product can return `404` when that store does not carry the item, even if it exists elsewhere. Say so rather than retrying.
- Store-targeted calls take 10-60 seconds. Use a client timeout of at least 120 seconds.
- `limit` on `/category` trims the response after fetching. It does not reduce the credit cost.
- `category_id` accepts either the leaf id or the full underscore-joined path.
- `sort_by`, `fulfillment_speed`, `fulfillment_type` and `domain` are closed enums - a value outside them is a `400`. Send only the values listed above; in particular `fulfillment_speed` no longer accepts `2_days` or `anytime`, and to mean "anytime" you omit the parameter.
- Always include the product URL so the user can verify and complete the purchase.

## Many items at once (Batch API)

For more than a few dozen calls, such as every product at every store (2 credits per store-targeted item), send one batch job instead of a loop. Scavio runs the items in the background at the plan's concurrency and retries temporary failures; each item costs exactly what the single call costs, and failed or skipped items are free.

```bash
curl -s -X POST https://api.scavio.dev/api/v1/batch \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"matrix": {"endpoint": "/api/v1/walmart/product", "body": {"delivery_zip": "72712"}, "expand": {"product_id": ["13544111159", "15714556693"], "store_id": ["100", "5260"]}}}'
```

The matrix makes one item per combination; a `requests` list of `{"endpoint", "body", "ref"}` items works too. Poll `GET /api/v1/batch/{id}?limit=1&include_response=false` until `queued` and `running` are both 0, then page the items with their full responses or stream them all from `GET /api/v1/batch/{id}/results` (one JSON line per item). Items per batch: Free 25, Pay As You Go 2,000, Hobby 1,000, Project 2,000, Bootstrap 5,000, Startup and above 10,000. Docs: [scavio.dev/docs/batch](https://scavio.dev/docs/batch?utm_source=agent-skills&utm_medium=skill&utm_campaign=walmart-product-data)

## Failure handling

- `400` means an invalid or missing parameter. Fix and retry. On a store-targeted call it can also mean `store_id` is not a real store, or only one of `delivery_zip` / `store_id` was sent.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `404` on `/seller` or `/seller-products` almost always means a GUID was sent instead of the numeric `seller_catalog_id`. On a store-targeted `/product` it means the store does not carry the item.
- `429` means a rate or usage limit was exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=walmart-product-data).
- `502` / `503` mean the source site is temporarily unavailable. Transient 502s happen on Walmart; wait a few seconds and retry once before reporting failure.
- If a response carries `warnings[]`, surface it to the user. It means part of their request was ignored.
- If search returns nothing, relax the filters (drop `fulfillment_speed`, widen `min_price`/`max_price`) and retry.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## Docs

- [Walmart search](https://scavio.dev/docs/walmart-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=walmart-product-data)
- [Walmart product](https://scavio.dev/docs/walmart-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=walmart-product-data)
- [Walmart reviews](https://scavio.dev/docs/walmart-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=walmart-product-data)
- [Walmart category](https://scavio.dev/docs/walmart-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=walmart-product-data)
- [Walmart offers](https://scavio.dev/docs/walmart-offers?utm_source=agent-skills&utm_medium=skill&utm_campaign=walmart-product-data)
- [Walmart seller](https://scavio.dev/docs/walmart-seller?utm_source=agent-skills&utm_medium=skill&utm_campaign=walmart-product-data)
- [Walmart seller products](https://scavio.dev/docs/walmart-seller-products?utm_source=agent-skills&utm_medium=skill&utm_campaign=walmart-product-data)
- [Walmart stores](https://scavio.dev/docs/walmart-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=walmart-product-data)
