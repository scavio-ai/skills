---
name: bh-photo-api
description: B&H Photo API for B&H Photo (bhphotovideo.com, the New York camera, audio and electronics store; US store, USD) - what a camera, a lens, a microphone, a light, a memory card or a computer costs today as shown by B&H Photo, the price it shows now and the higher price it shows struck through beside it, its own savings labels with the amounts it prints, the site's stock status and stock message, rating and review count, the lowest used, open-box and refurbished offer, mail-in rebates, and for one product every configuration and kit option with its own price and stock, full specifications with UPC, what is in the box, protection plan prices, the per-order limit, the site's delivery estimate and pickup status at its New York City store (on 2026-12-12 the search "sony a7 iv" sorted price low to high counted 21 items, the Sony a7 IV Mirrorless Camera, id 1667800, reading 1,998 USD beside a struck-through 2,498 with the label Holiday Savings 500, in stock, 4.6 stars from 501 reviews, a used one from 1,637.95; its kit options ran 2,024 to 4,346 USD; "mirrorless camera" in stock only counted 896 items). Keyword search, 28 items a page with the site's total, its nine sorts and its filters with counts (category, brand, savings and stock incl. in stock only, rating, the category's own specs; one filter per search); one product by its B&H number or page link. 2 endpoints, 2 credits each; usually 4 to 12 s, allow 90 s. US store only. No review text, category pages, used or open-box item pages, price-band filter, more than one filter per search or other countries.
version: 1.0.0
tags: b-and-h-photo, bh-photo, bh-photo-api, bhphoto, bhphotovideo, bhphotovideo-com, b-and-h-photo-video, bh-photo-prices, bh-photo-search, bh-photo-product-data, bh-photo-in-stock, bh-photo-stock-status, bh-photo-used, bh-photo-open-box, bh-photo-refurbished, bh-photo-rebates, bh-photo-specs, cameras, camera-prices, mirrorless-cameras, dslr, lenses, lens-prices, camera-kits, pro-audio, microphones, lighting, pro-video, drones, memory-cards, computers, electronics, used-cameras, open-box, refurbished, rebates, specifications, upc, protection-plans, stock-status, product-search, product-data, ecommerce, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 90
    throttle: 1
    homepage: https://scavio.dev/bhphoto-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=bh-photo-api

---

# B&H Photo API - Camera, Lens and Audio Prices, Stock Status, Specs

Read B&H Photo (bhphotovideo.com), the New York store for cameras, lenses, pro audio, lighting, pro video, drones, memory cards and computers. Keyword search and one product in full. Both endpoints return structured JSON and cost 2 credits each.

**US store only.** B&H Photo is served for its United States store, in USD. `country` takes `us` only (the default); no other country is offered.

B&H Photo and bhphotovideo.com are trademarks of their owner. Scavio is not affiliated with or endorsed by B&H Photo; this skill reads the public pages of the store on request.

**The job this skill is for: what an item costs at B&H Photo today, the savings the site shows on it, whether the site shows it in stock, and what a product is exactly (its kits, specifications and what is in the box).** Search rows carry `id`, `name`, `price`, `regular_price`, `savings`, `stock_status`, `stock_message`, `stock_text`, `rating`, `review_count` and the lowest `used`, `open_box` and `refurbished` offer. `/product` adds every configuration and kit option with its own price and stock, `specifications` with UPC, `in_the_box`, protection plan prices, `max_per_order`, the site's `delivery` estimate and `store_pickup`.

Seven limits shape every answer, so say them plainly:
- **2 credits per call.** Search and product cost 2 credits each. `credits_used` in the response is the truth. A not-found (`404`) and an empty answer are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Usually 4 to 12 s; allow 90 s. Set a client timeout of 90 s on every call.
- **Prices as shown.** `price` is the price B&H Photo shows now, in USD; `regular_price` is the higher price it shows struck through beside it, and `savings` are its own savings labels with the amounts it prints (for example "Holiday Savings"). Savings are never computed. When the site does not show a price (`price_shown` false, for example on discontinued items) every price field is `null`.
- **Stock comes back in three fields, never combined.** `stock_status` and `stock_message` are the site's own. The site shows "In Stock" for every item whose `stock_status` is `IN_STOCK` (its `stock_message` is then not shown to the shopper, even when it reads "Temporarily Out of Stock"), and shows `stock_message` for every other status (for example "Special Order" or "Discontinued"). `stock_text` is the text the results page prints beside the item. The site shows no unit counts.
- **One filter per search.** B&H Photo applies one filter per search in total: one facet id with one value. A second facet id, or a second value, is refused (`400`). A filter the site did not apply comes back in `unmatched_filters`, and `notes` names it.
- **The delivery estimate is the site's own.** `delivery.estimated_for` is the place B&H Photo assumed for its estimate, and it can change between requests: quote the day with that place, never as a promise for the user's own address.
- **Reviews are a count and a rating only.** `rating` and `review_count` are the site's own; review text is not offered.

Not available: review text, category pages, used or open-box item pages (each product lists its lowest used, open-box and refurbished offer under `buying_options`), a price-band filter (`price_range` is returned for information), more than one filter per search, other countries, price history and orders.

Why not the official API: B&H Photo offers no public product API for its store. This skill reads the store's public pages on request instead, with no account.

See also: `best-buy-product-data` for Best Buy, `micro-center-api` for Micro Center, `newegg-api` for Newegg, `sweetwater-api` for Sweetwater, `amazon-product-data` for Amazon and `walmart-product-data` for Walmart. Compare prices only with each answer's date.

## When to trigger

Use this skill when the user asks to:
- Search B&H Photo for cameras, lenses, microphones, lights, drones, memory cards or computers by keyword, with prices, struck-through regular prices and the site's savings labels
- Sort a search by price, rating, number of reviews, brand, newest or best sellers, or narrow it with one filter: one brand, in-stock items or one of the category's own specs
- Read one B&H Photo product by its number or link: price, savings, stock status, the lowest used, open-box and refurbished offer, rebates and the per-order limit
- Compare the kits and options of one camera or lens (body only, lens kits, bundles, colors), each with its own price and stock
- Read a product's full specifications, UPC, what is in the box and the protection plans B&H Photo offers with it at their prices
- See the site's delivery estimate and its pickup status at the New York City store

Do not use it for review text, other countries, used or open-box item pages, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=bh-photo-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=bh-photo-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every B&H Photo call costs 2 credits, so 50 credits cover 25 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Allow 90 s on every endpoint.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/bhphoto/search` | Items for the words typed: 28 a page with the site's total, price, struck-through regular price and savings labels, stock status, stock message and the text the results page prints, rating and review count, the lowest used, open-box and refurbished offer, rebates, badge and key features; the site's filters with counts, its nine sorts, the price span of the results and its count of used items | 2 |
| `POST /api/v1/bhphoto/product` | One product by its B&H number or page link: price, regular price and savings, stock status and message, the site's delivery estimate, pickup status at its New York City store, the lowest used, open-box and refurbished offer, every configuration and kit option with its own price and stock, rating and review count, key features, what is in the box, full specifications with UPC, rebates, protection plan prices and the per-order limit | 2 |

## Workflow

1. **Find items.** `/search` with a `query`. Send a `sort` and, from an answer's `facets`, one filter to narrow it (one facet id with one value, for example in-stock items or one brand).
2. **Page.** While `has_more` is true, send `page` 2, 3 ... with the same `query`, `sort` and `filters`.
3. **Read a product.** `/product` with `id` (`items[].id` of search) or one product page `url`. Its `configurations` list the other kits and options, each with its own `id` for another `/product` call.
4. **Answer.** Quote `price`, `regular_price` with the `savings` label, `stock_status` and `stock_message` as the site shows them, with the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. The words typed into the site's search box, up to 200 characters, e.g. `sony a7 iv` |
| `country` | `us` (the only store served; default) |
| `sort` | `relevance` (default, the site's Best Match order), `best_sellers`, `price_asc`, `price_desc`, `top_rated`, `most_rated`, `brand_asc`, `brand_desc` or `newest` |
| `filters` | ONE filter per search in total (one facet id with one value), as `{facet id: value}`, from `facets[].id` and `facets[].options[].value` of an answer, e.g. `{"fct_a_filter_by": "03_INSTOCK"}` for in-stock items or `{"fct_brand_name": "sandisk"}` for one brand. The `fct_` prefix may be left out (`{"brand_name": "sandisk"}`). The price band is not offered as a filter |
| `page` | The page of results, 1-100 (default 1), 28 items a page |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `id` | B&H Photo's product number, `items[].id` of search (the number in a product link before `-REG`), e.g. `1667800`. Send `id` or `url` |
| `url` | Or one product page link, e.g. `https://www.bhphotovideo.com/c/product/1667800-REG/sony_ilce_7m4_b_alpha_a7_iv_mirrorless.html`. Used and open-box pages are not offered: they are listed under `buying_options` of the product |
| `country` | `us` (the only store served; default) |

Send the query and the id as strings and `page` as a number.

## Examples

All captured on 2026-12-12 on the US store.

### Search

`/search` with `{"query": "sony a7 iv", "sort": "price_asc"}`: `total` 21, `pages` 1, `count` 21, `has_more` false, `unmatched_filters` {}, `used_count` 8, `price_range` {"min": 1998, "max": 4607}. A row, as shown by B&H Photo (`key_features` shortened here):

```json
{
  "id": "1667800",
  "item_code": "SOA74",
  "mfr_part": "ILCE-7M4/B",
  "name": "Sony a7 IV Mirrorless Camera",
  "url": "https://www.bhphotovideo.com/c/product/1667800-REG/sony_ilce_7m4_b_alpha_a7_iv_mirrorless.html",
  "image": "https://static.bhphoto.com/images/images345x345/1634812545_1667800.jpg",
  "price": 1998,
  "regular_price": 2498,
  "savings": [{ "type": "instant", "label": "Holiday Savings", "amount": 500, "ends": null }],
  "map_message": null,
  "call_for_price": false,
  "price_shown": true,
  "stock_status": "IN_STOCK",
  "stock_message": "Temporarily Out of Stock",
  "stock_text": "In Stock",
  "rating": 4.6,
  "review_count": 501,
  "badge": "TOP_GIFTED",
  "key_features": ["33MP Full-Frame Exmor R CMOS BSI Sensor", "Up to 10 fps Shooting, ISO 100-51200", "4K 60p Video in 10-Bit, S-Cinetone"],
  "used": {
    "price": 1637.95,
    "condition_code": "8+",
    "condition": "Moderate wear",
    "id": "803590394",
    "url": "https://www.bhphotovideo.com/c/used/1667800/sony_ilce_7m4_b_alpha_a7_iv_mirrorless.html"
  },
  "open_box": null,
  "refurbished": null,
  "rebates": [{ "description": "Sony $50.00 Cash Back Campaign", "type": "FREE", "expires": "2027-01-01T04:59:59.000Z", "redeemable_online": true }],
  "shipping_type": "CALCULATE_SHIPPING",
  "store_pickup": "AVAILABLE_IN_PICKUP_TIME",
  "flags": { "new_arrival": false, "new_release": false, "bh_exclusive": false, "flash_deal": false, "edu_special": false, "sold_in_store_only": false }
}
```

Report it as "Sony a7 IV Mirrorless Camera, 1,998 USD as shown by B&H Photo, beside a struck-through 2,498 with the site's label Holiday Savings (500); shown In Stock; 4.6 stars from 501 reviews; a used one (condition 8+, moderate wear) from 1,637.95 USD". The same search listed kits from 2,024 USD (with Basic Bundle) to 4,606.99, and four discontinued items with every price `null` (`price_shown` false), `stock_status` "NO_LONGER_AVAILABLE" or "DYNAMIC" with the message "Discontinued".

A facet, as the site gives it for these results:

```json
{ "id": "fct_a_filter_by", "name": "Savings & Stock", "options": [{ "value": "01_FREESHIP", "name": "Free Shipping", "count": 17, "selected": false }, { "value": "03_INSTOCK", "name": "In Stock", "count": 17, "selected": false }, { "value": "11_AVAILABLE_IN_STORE", "name": "Available In Store", "count": 17, "selected": false }] }
```

Other searches that day: `{"query": "mirrorless camera", "sort": "top_rated", "filters": {"fct_a_filter_by": "03_INSTOCK"}}` counted 896 items; `{"query": "sd card", "sort": "price_desc", "filters": {"brand_name": "sandisk"}, "page": 3}` counted 123.

### Product

`/product` with `{"id": "1667800"}`. Part of the product, as shown by B&H Photo (`specifications`, `in_the_box`, `key_features` and the other protection plans left out here):

```json
{
  "id": "1667800",
  "item_code": "SOA74",
  "mfr_part": "ILCE-7M4/B",
  "upc": ["027242923577"],
  "name": "Sony a7 IV Mirrorless Camera",
  "brand": "Sony",
  "authorized_dealer": true,
  "price": 1998,
  "regular_price": 2498,
  "savings": [{ "type": "instant", "label": "Holiday Savings", "amount": 500, "ends": null }],
  "price_shown": true,
  "stock_status": "IN_STOCK",
  "stock_message": "Temporarily Out of Stock",
  "delivery": { "estimated_day": "2026-12-15", "order_by": "2026-12-14T23:00:00.000Z", "estimated_for": "Bend, OR", "shipping_type": "FREE_DELIVERY" },
  "store_pickup": {
    "status": "AVAILABLE_IN_PICKUP_TIME",
    "on_display": "YES",
    "store_purchase": true,
    "store": { "name": "New York City SuperStore", "address": "420 9th Ave.", "city_state_zip": "New York, NY 10001" }
  },
  "buying_options": {
    "used": { "price": 1637.95, "condition_code": "8+", "condition": "Moderate wear", "id": "803590394", "url": "https://www.bhphotovideo.com/c/used/1667800/sony_ilce_7m4_b_alpha_a7_iv_mirrorless.html" },
    "open_box": null,
    "refurbished": null
  },
  "rating": 4.6,
  "review_count": 501,
  "warranty": {
    "manufacturer": "Limited 1-Year Warranty",
    "protection_plans": [{ "name": "2-Year Protect Plus", "plan": "Protect Plus", "years": 2, "price": 132.99, "regular_price": null, "item_code": "SO2YWADP1999" }]
  },
  "max_per_order": 50,
  "cannot_ship_to": ["CANADA"]
}
```

Report it as "Sony a7 IV Mirrorless Camera (B&H # SOA74), 1,998 USD as shown by B&H Photo, beside a struck-through 2,498 (Holiday Savings); shown In Stock; limit 50 per order; the site estimated delivery on December 15, 2026 for Bend, OR if ordered by the stated time; available for pickup at the New York City SuperStore". Its `configurations` held two groups: Lens Options (No Lens 1,998 USD; 50mm f/2.5, id 1845221, 2,646; 28-70mm f/3.5-5.6 II, id 1947060, 2,198; 24-105mm f/4, id 1681601, 3,396; 24-70mm f/2.8 II, id 1681602, 4,346) and Kit Options (Basic Bundle, id 1732436, 2,024; Essentials+, id 1850768, 2,238.39), each with its own regular price and stock. Six protection plans ran 95.99 to 211.99 USD. `specifications` carried 12 groups (Key Specs, Imaging, Video Capture ... Packaging Info), and `in_the_box` 9 lines (the camera, an NP-FZ100 battery, an AC adapter ...).

A number the site does not know is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def bh(endpoint, body):
    # Usually 4 to 12 s; allow 90 s
    r = requests.post(f"{BASE}/api/v1/bhphoto/{endpoint}", headers=HEADERS, json=body, timeout=90)
    if r.status_code in (502, 503):
        # not charged: the site refused or is busy right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Search, lowest price first (2 credits)
res = bh("search", {"query": "sony a7 iv", "sort": "price_asc"})["data"]
print(res["total"], res["unmatched_filters"])
for i in res["items"]:
    print(i["id"], i["name"], i["price"], i["regular_price"], i["stock_status"], i["stock_message"], i["stock_text"])

# 2. In-stock items only, from the answer's own facet (2 credits)
stock = bh("search", {"query": "mirrorless camera", "sort": "top_rated", "filters": {"fct_a_filter_by": "03_INSTOCK"}})["data"]
print(stock["total"], [(i["name"], i["price"]) for i in stock["items"][:5]])

# 3. One product with its kits, specs and protection plans (2 credits)
p = bh("product", {"id": "1667800"})["data"]["product"]
print(p["name"], p["price"], p["regular_price"], p["stock_status"], p["max_per_order"], p["delivery"])
for group in p["configurations"]:
    for o in group["options"]:
        print(group["name"], o["name"], o["id"], o["price"], o["stock_status"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("B&H Photo"), `country` ("us"), `currency` ("USD") and `notes` that restate the limits.

- **search** - `store`, `country`, `currency`, `query`, `sort`, `filters`, `unmatched_filters`, `page`, `page_size`, `total`, `pages`, `count`, `has_more`, `items` [{`id`, `item_code`, `mfr_part`, `name`, `url`, `image`, `price`, `regular_price`, `savings` [{`type`, `label`, `amount`, `ends`}], `map_message`, `call_for_price`, `price_shown`, `stock_status`, `stock_message`, `stock_text`, `rating`, `review_count`, `badge`, `key_features`, `used`, `open_box`, `refurbished`, `rebates` [{`description`, `type`, `expires`, `redeemable_online`}], `shipping_type`, `store_pickup`, `flags`}], `facets` [{`id`, `name`, `options` [{`value`, `name`, `count`, `selected`}]}], `price_range`, `sorts`, `related_searches`, `used_count`, `notes`.
- **product** - `store`, `country`, `currency`, `requested`, `product` {`id`, `item_code`, `mfr_part`, `upc`, `name`, `brand`, `authorized_dealer`, `url`, `image`, `price`, `regular_price`, `savings`, `map_message`, `call_for_price`, `price_shown`, `stock_status`, `stock_message`, `delivery` {`estimated_day`, `order_by`, `estimated_for`, `shipping_type`}, `store_pickup` {`status`, `on_display`, `store_purchase`, `store`}, `buying_options` {`used`, `open_box`, `refurbished`}, `configurations` [{`name`, `options` [{`name`, `selected`, `disabled`, `id`, `item_code`, `price`, `regular_price`, `stock_status`, `stock_message`, `url`}]}], `rating`, `review_count`, `badge`, `key_features`, `in_the_box`, `specifications` [{`item`, `upc`, `groups` [{`name`, `key_specs`, `specs` [{`name`, `value`}]}]}], `rebates`, `warranty` {`manufacturer`, `protection_plans` [{`name`, `plan`, `years`, `price`, `regular_price`, `item_code`}]}, `max_per_order`, `cannot_ship_to`, `flags`}, `notes`.

Prices are numbers in USD. `item_code` is the number the site labels "B&H #"; `id` is the product number for `/product`. `map_message` and `call_for_price` are the site's own price notices. `used`, `open_box` and `refurbished` are the site's one lowest-priced offer of each kind, with its condition grade as shown. `delivery.estimated_day` is the day (New York) the site expects delivery, `order_by` the time (UTC) to order by for that estimate. `store_pickup` is the site's pickup status for its New York City store, with that store's published address. `upc` lists the UPC of each item in the box when the site gives one. `rating` is `null` when an item has no reviews.

## Guardrails

- Name the store on first mention as "B&H Photo (bhphotovideo.com, US)" and give every price in USD. Never call this an official B&H Photo API, and never suggest that B&H Photo is involved: Scavio is not affiliated with or endorsed by B&H Photo.
- Prices: every price is "as shown by B&H Photo" at the `fetched_at` time. Quote `regular_price` and the `savings` label only as the site shows them; never compute a saving or call a price the lowest.
- Stock: quote `stock_status`, `stock_message` and `stock_text` as the site's own, apart. Never merge them into one verdict of your own, never present them as unit counts, and never predict when an item will be available.
- Delivery: the estimate is for the place in `estimated_for`, which the site chose and which can change between requests. Never present it as the user's own delivery date.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its stock status or its specifications at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item or a price. Scavio does not store B&H Photo data: each call fetches the public page at the moment the request asks for it, with no response cache. B&H Photo's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name and B&H number; do not link to B&H Photo pages, and do not republish images, specifications or product text at length.
- Read-only: this skill never signs in, never reserves and never orders anything.
- Never fabricate prices, numbers, stock statuses, savings or delivery dates. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("B&H Photo is temporarily unavailable. Nothing was charged: please try again."), or the site refused the request ("B&H Photo refused this request. Nothing was charged: please try again later."). Neither is charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means B&H Photo is busy right now (`Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a product number the site does not know (`B&H Photo has no product ... (take id from search)`), or a search the site answers with its own not-found page. Take numbers from a previous answer rather than guessing them.
- An empty answer is charged too: no items for a search ("B&H Photo shows no results for this search."), no more items past a page. `notes` says so.
- `400` means a missing or invalid parameter, and it is not charged: a `country` other than `us`; a missing `query`, one over 200 characters or one without a letter or digit; a `sort` outside the list; `filters` that are not an object, more than one filter (a second facet id or a second value), a facet id that is not one of the site's (`fct_...`), a value that is not an option value as the answer lists it, or the price band; a `page` outside 1-100. On product, neither `id` nor `url`, both, an `id` that is not B&H Photo's product number, or a link that is not a B&H Photo product page (used and open-box pages included).
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=bh-photo-api).
- Allow a client timeout of 90 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.126.0
npm install scavio@0.126.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.bhphoto.search({ query: "sony a7 iv", sort: "price_asc" });
const { data: inStock } = await scavio.bhphoto.search({ query: "mirrorless camera", filters: { fct_a_filter_by: "03_INSTOCK" } });
const { data: product } = await scavio.bhphoto.product({ id: "1667800" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.bhphoto.search(...)` and `client.bhphoto.product(...)`, with the same parameter names as keyword arguments: `client.bhphoto.search(query="sony a7 iv", sort="price_asc")`, `client.bhphoto.product(id="1667800")`. Allow 90 s on every call.

## MCP

The Scavio MCP server exposes both endpoints as tools: `search_bhphoto` and `get_bhphoto_product`. B&H Photo is opt-in: add `bhphoto` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,bhphoto"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/bhphoto-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=bh-photo-api), [product](https://scavio.dev/docs/bhphoto-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=bh-photo-api). Platform page: [scavio.dev/bhphoto-api](https://scavio.dev/bhphoto-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=bh-photo-api).
