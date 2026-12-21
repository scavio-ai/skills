---
name: ebay-product-data
description: "eBay product data API: search live listings with price, condition, bids, units sold, watchers, shipping and seller feedback, read one listing in full with item specifics, shipping, returns and auction state, and pull a seller's feedback score, items sold and location. Search sold listings with sold price and sale date up to 90 days back. 3 endpoints, 1 credit each, sold search 3 credits per 20 results."
version: 1.1.0
tags: ebay, ebay-product-data, live-listings, price-research, resale, ecommerce, marketplace, product-data, seller-profile, price-monitoring, arbitrage, auctions, langchain, crewai, autogen, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    emoji: "\U0001F4E6"
    homepage: https://scavio.dev/docs/ebay-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebay-product-data
---

# eBay Product Data API - Sold Prices, Live Listings, Sellers

Search eBay's completed sales and live listings, read a single listing in full, pull a seller's public profile card, and read a seller's feedback page by page. Sold rows carry the sold price and sale date; live rows carry demand signals (units sold, watchers, bids). All endpoints return structured JSON and cost 1 credit each, except sold listings: 3 credits per 20 results, free when nothing is found.

## When to trigger

Use this skill when the user asks to:
- Find what an item sold for on eBay: completed sales up to 90 days back, on 8 eBay sites
- Price an item against live eBay asks, using units sold, watchers and bids to separate listings that sell from optimistic ones
- Search live eBay listings by keyword, price band, condition or buying format
- Filter to auctions, Buy It Now or Best Offer listings
- Read one eBay listing in full: item specifics, shipping, returns, auction state
- List everything a particular eBay seller has for sale
- Look up an eBay seller's feedback score, items sold and location
- Read what buyers said about an eBay seller: every feedback with rating, comment, item and price, plus positive / neutral / negative counts for 1, 6 and 12 months and the detailed seller ratings
- Vet a seller before buying or partnering: recent negative and neutral feedback, 12-month positive percentage
- Compare eBay resale prices against retail (pair with scavio-amazon, scavio-walmart or scavio-target)

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebay-product-data) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebay-product-data) - email or Google, no card required.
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

Base URL: `https://api.scavio.dev`. Every endpoint costs **1 credit**, except `sold: true`.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/ebay/search` | 1 | Search live listings: price, condition, bids, units sold, watchers, shipping, seller, feedback |
| `POST /api/v1/ebay/search` with `sold: true` | 3 per 20 results | Search completed sales: sold price, sale date, shipping, condition, seller |
| `POST /api/v1/ebay/product` | 1 | One listing in full: images, item specifics, shipping, returns, auction state, seller |
| `POST /api/v1/ebay/seller` | 1 | Seller profile card: store name, feedback score and percentage, items sold, followers, location, categories |
| `POST /api/v1/ebay/seller-feedback` | 1 per page | Feedback profile: score, 12-month positive %, 1/6/12-month counts, detailed seller ratings, 25-200 feedback a page |

## Workflow

1. **Price research:** call `/ebay/search` with `query` and `sold: true`. `price` is what the item sold for and `sold_date` the day. eBay matches loosely, so drop rows whose title is a different item before you average. Then check live asks with their `sold_count`, `watchers` and `bids`.
2. **Live listings:** call `/ebay/search` with `query`, filtered by price, condition or format.
3. **Read a listing:** call `/ebay/product` with `item_id` (the eBay item number, or a full `ebay.com/itm/...` URL — tracking parameters are discarded).
4. **List a seller's inventory:** call `/ebay/search` with `seller` set and NO `query`. That is the paginated route through a seller's catalogue.
5. **Seller reputation:** call `/ebay/seller` with the username as it appears in `ebay.com/usr/<name>`.
6. **What buyers said:** call `/ebay/seller-feedback` with the same username. Send `include_automated: false` to drop eBay's automated positives, `sort: "recent"` for newest first, and `period` to narrow the window.

Live `/search` and `/seller-feedback` paginate with `page`, sold `/search` with `page_token`. `/product` and `/seller` do not paginate.

## Parameters

### Search (`/search`)

`query` or `seller` is required. At least one must be present.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `query` | string | one of | Search keywords (1-500 chars) |
| `seller` | string | one of | Scope to one seller (1-64 chars). Usable with NO query to page their whole catalogue |
| `page` | integer >= 1 | -- | Results page, 1-based |
| `per_page` | integer | `60` | Accepts ONLY `60`, `120` or `240` |
| `sort_by` | string | `best_match` | `best_match`, `ending_soonest`, `newly_listed`, `price_low`, `price_high` |
| `min_price` | number >= 0 | -- | Minimum price filter |
| `max_price` | number >= 0 | -- | Maximum price filter |
| `condition` | string | -- | `new`, `open_box`, `refurbished`, `used`, `for_parts` |
| `buying_format` | string | -- | `auction`, `buy_it_now`, `best_offer` |
| `free_shipping` | boolean | -- | Only listings with free shipping |
| `sold` | boolean | -- | Search completed sales. Needs `query`; works only with `min_price` and the four below. Any other filter is an unbilled `400` that names it |
| `days` | integer 1-90 | `30` | With `sold`: how many days back to look |
| `site` | string | `ebay.com` | With `sold`: `ebay.com`, `ebay.co.uk`, `ebay.de`, `ebay.fr`, `ebay.it`, `ebay.es`, `ebay.ca`, `ebay.com.au` |
| `limit` | integer 1-200 | `20` | With `sold`: most results to return |
| `page_token` | string | -- | With `sold`: `next_page_token` from the last response, same parameters |
| `category_id` | string | -- | Numeric eBay category id, e.g. `112529` |

### Product (`/product`)

| Parameter | Type | Default | Description |
|---|---|---|---|
| `item_id` | string | required | eBay item number (e.g. `168591664725`) or a full `ebay.com/itm/...` URL |

### Seller (`/seller`)

| Parameter | Type | Default | Description |
|---|---|---|---|
| `seller` | string | required | eBay username as in `ebay.com/usr/<name>`, e.g. `red-rock-uk` (1-64 chars) |

### Seller feedback (`/seller-feedback`)

| Parameter | Type | Default | Description |
|---|---|---|---|
| `seller` | string | required | eBay username as in `ebay.com/usr/<name>` (1-64 chars) |
| `role` | string | `seller` | `seller` (received as seller), `buyer` (received as buyer), `all` (adds `from_role` per entry) |
| `sort` | string | `relevant` | `relevant` (eBay's order) or `recent` (newest first) |
| `period` | string | `all` | `all`, `1m`, `6m`, `12m` |
| `include_automated` | boolean | `true` | Include eBay's automated positive feedback |
| `page` | integer >= 1 | `1` | Results page; the response carries `total_pages` and `has_next_page` |
| `limit` | integer | `25` | ONLY `25`, `50`, `100` or `200`; anything else is an unbilled `400` |

## Examples

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

# 1. What it sold for in the last 30 days
sold = requests.post(f"{BASE}/api/v1/ebay/search", headers=HEADERS,
    json={"query": "nintendo switch oled", "sold": True}).json()
for row in sold["data"]["products"]:
    print(row["sold_date"], row["price"], row["currency"], row["title"])

# Live used asks, with demand signals on every row
used = requests.post(f"{BASE}/api/v1/ebay/search", headers=HEADERS,
    json={"query": "nintendo switch oled", "condition": "used"}).json()
for row in used["data"]["products"]:
    print(row["price"], row["sold_count"], row["watchers"], row["bids"], row["url"])

# 2. Live listings, cheapest first, 120 per page
live = requests.post(f"{BASE}/api/v1/ebay/search", headers=HEADERS,
    json={"query": "nintendo switch oled", "sort_by": "price_low", "per_page": 120}).json()

# 3. One listing in full
item = requests.post(f"{BASE}/api/v1/ebay/product", headers=HEADERS,
    json={"item_id": "168591664725"}).json()

# 4. A seller's whole catalogue: /search with seller and no query
catalogue = requests.post(f"{BASE}/api/v1/ebay/search", headers=HEADERS,
    json={"seller": "red-rock-uk", "page": 1}).json()

# 5. That seller's reputation card
profile = requests.post(f"{BASE}/api/v1/ebay/seller", headers=HEADERS,
    json={"seller": "red-rock-uk"}).json()

# 6. What buyers wrote, newest first, without eBay's automated positives
feedback = requests.post(f"{BASE}/api/v1/ebay/seller-feedback", headers=HEADERS,
    json={"seller": "red-rock-uk", "sort": "recent", "include_automated": False, "limit": 200}).json()
```

## Response

Every response uses the envelope `{ data, response_time, credits_used, credits_remaining }`.

- **search** returns the listing rows with price, condition, bids, `sold_count`, `watchers`, shipping, seller and feedback, alongside `count` and `total_results`. `sold_count` is capped by eBay above a threshold, so "1,558+ sold" means at least that many.
- **search with `sold: true`** returns `price` (the sold price), `shipping_cost`, `total_price`, `currency`, `sold_date`, `condition`, `listing_type` and the seller on each row, alongside `count` and `next_page_token`.
- **product** returns price, condition, images, item specifics, shipping, returns, auction state and seller.
- **seller** returns store name, feedback score and percentage, items sold, followers, location and categories.
- **seller-feedback** returns `feedback_score`, `positive_percent_12_months` with `positive_12_months` / `negative_12_months`, `ratings` (positive, neutral, negative for `one_month`, `six_months`, `twelve_months`), `detailed_ratings` (name, average, count), `page`, `total_pages`, `has_next_page`, and `feedback[]`: `rating`, `comment`, `item_title`, `item_id`, `item_url`, `price`, `currency`, `automated`, `from` (masked by eBay, e.g. `p***o`; null on automated feedback), `from_feedback_score`, `verified_purchase`, `when` (eBay's time bucket, not a date).

## Guardrails

- Never fabricate prices, item numbers, feedback scores or seller names. Only return data the API returned.
- `/seller` is a PROFILE endpoint. It cannot enumerate a catalogue. If the user wants a seller's items, use `/search` with `seller` set and no keyword.
- `per_page` accepts only `60`, `120` or `240`. eBay silently falls back to 60 for any other value, so a request for 100 quietly returns 60 and looks successful.
- `category_id` must be numeric. An unrecognised category id returns the UNFILTERED result set under a `200`, which looks like a successful filter and is not one. Verify the id before relying on it.
- `condition: "refurbished"` is eBay's parent condition, not one of its three graded refurbished tiers. Do not present it as a specific grade.
- There is no "Distance: nearest first" sort. It ranks against a location other than the caller's, so it is deliberately absent. Never recommend it.
- Live asks are not sale prices. When the user asks what something sold for, use `sold: true`.
- `sold_date` is null on `ebay.co.uk`. Say so rather than guessing a date.
- `/seller-feedback` `when` is eBay's bucket ("Past month", "Past 6 months"), not a date. Never present it as an exact date.
- With `sort: "recent"` most of a big seller's newest feedback is eBay's automated "Order delivered on time with no issues". Use `include_automated: false` before summarising what buyers said.
- Buyers appear only as eBay masks them (`p***o`). Never try to identify them.
- Always include the listing URL so the user can verify.

## Failure handling

- `400` means an invalid or missing parameter, most often neither `query` nor `seller` being supplied, or a live-only filter sent with `sold: true`. Fix and retry.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `404` means the item or seller was not found. Check the item number or the `ebay.com/usr/<name>` spelling.
- `429` means a rate or usage limit was exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebay-product-data).
- `502` / `503` mean the source site is temporarily unavailable. Wait a few seconds before retrying.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## Docs

- [eBay search](https://scavio.dev/docs/ebay-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebay-product-data)
- [eBay product](https://scavio.dev/docs/ebay-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebay-product-data)
- [eBay seller](https://scavio.dev/docs/ebay-seller?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebay-product-data)
- [eBay seller feedback](https://scavio.dev/docs/ebay-seller-feedback?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebay-product-data)
