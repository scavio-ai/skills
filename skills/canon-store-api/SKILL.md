---
name: canon-store-api
description: Canon USA Store API for the Canon USA Store, Canon U.S.A.'s own US online store (mirrorless cameras, lenses, printers, ink and toner, photo paper, scanners and refurbished items), www.usa.canon.com in USD - what a Canon camera, lens, printer, ink cartridge or scanner costs today as shown on the Canon USA store, the price with its own label (Special Price, or As low as for items with options), the struck regular price shown next to it and the store's own offer lines as written (instant savings, free shipping, gift with purchase), with the store's stock flag and label, whether an item is sold online at all, and for one product its rating and review count, the offer terms as written, every option (new or refurbished, color) with its item code, UPC, price, tier prices, stock label, units in stock where the store shows them and per-order limit, plus overview, spec table and box contents (on 2026-12-13 the Mirrorless Cameras category counted 55 products, 48 in stock, over 5 pages of 12 with 15 filters; the EOS R6 Mark III Body read 2,599 USD as a Special Price with a struck regular price of 2,799 USD, In Stock, with the offer lines $200 Instant Savings and FREE Standard Shipping; its product page added 4.17 stars from 6 reviews, UPC 013803385540, a limit of 5 per order, 138 spec rows and 7 box items). Category listings, 12, 24 or 36 products a page, in the store's recommended order or by price or rating, narrowed by the store's own filters and in stock only, with the store's total and page count; one product by slug, link or product id. 2 endpoints, 1 credit each; usually 5 to 60 s, allow 180 s. No keyword search, review texts, images, store stock, other countries or ordering.
version: 1.0.0
tags: canon, canon-store, canon-store-api, canon-usa, canon-usa-store, usa-canon-com, canon-api, canon-shop, canon-prices, canon-category, canon-product-data, canon-cameras, canon-camera-prices, canon-eos, canon-eos-r, canon-mirrorless-cameras, canon-lenses, canon-rf-lenses, canon-printers, canon-printer-prices, canon-megatank, canon-ink, canon-toner, canon-photo-paper, canon-scanners, canon-imageformula, canon-refurbished, canon-offers, canon-instant-savings, cameras, mirrorless-cameras, camera-lenses, printers, ink-and-toner, photo-paper, scanners, refurbished-cameras, electronics, product-data, category-listing, upc, specs, us, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/canon-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=canon-store-api

---

# Canon USA Store API (usa.canon.com) - Camera, Lens, Printer and Ink Prices, Stock Shown, Offers

Read the Canon USA Store, Canon U.S.A.'s own online store: cameras, lenses, printers, ink and toner, photo paper, scanners and refurbished items. Category listings with the store's own sorts, filters and total, and one product in full with its offers, its options and their stock. Both endpoints return structured JSON and cost 1 credit each.

**One store, the United States only.** Every answer is the Canon USA Store at www.usa.canon.com with prices in USD. `country` accepts `us` only and can be left out; there is no language parameter.

Canon is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by Canon or Canon U.S.A.; Scavio fetches the public page on request.

**The job this skill is for: what a Canon camera, lens, printer, ink cartridge, scanner or refurbished item costs on the Canon USA store today, with the price label and struck regular price the store shows, which offer lines it carries and their terms, whether it is sold online and in stock, and for one product every option with its UPC, price and the units the store shows in stock.** Category rows carry `product_id`, `item_code`, `name`, `slug`, `url`, `price`, `regular_price`, `price_label`, `sellable`, `in_stock`, `stock_label` and `offers`. `/product` adds `sku`, `has_options`, `rating`, `review_count`, `offers` with their `terms`, every option in `variants`, `overview`, `specs`, `in_the_box` and `breadcrumb`.

Six limits shape every answer, so say them plainly:
- **1 credit per call, both endpoints.** `credits_used` in the response is the truth. A not-found (`404`: an unknown category or product, or a page past the last) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 5 to 60 s; allow 180 s.** Set a client timeout of 180 s on both endpoints, or slower calls will be cut off before they answer.
- **Prices as shown on the Canon USA store, before tax and shipping.** `price` is the price shown with its own `price_label` ("Special Price", or "As low as" for items with options, where it is the lowest option price); `regular_price` is the struck regular price where the store shows one, else null. `offers` are the store's own offer lines as written. Savings are never computed.
- **Some items have no online price.** `sellable` is false for items the store lists without an online price; their `price` is null.
- **No keyword search.** Browse by category path (`digital-cameras/mirrorless-cameras`, `camera-lenses/mirrorless-lenses`, `printers/megatank-printers`, `ink-toner/ink`, `printer-paper/photo-paper`, `office/scanners`, `digital-cameras/refurbished-cameras`, `deals/lens-deals`) or a category link, then narrow with the store's own filters.
- **12, 24 or 36 products a page.** `per_page` is 12, 24 (default) or 36; `page` runs 1 to 100. `total` is the store's own count for the category with the filters applied, with `pages` and `has_next_page` from it. A page past the last is a charged `404`; a category with no products for the filters answers `total` 0 with no items.

Not available: keyword search, review texts, images, store stock, other countries, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `hp-store-api` for the HP Store, `dell-api` for Dell, `bh-photo-api` for B&H Photo, `adorama-api` for Adorama, `best-buy-product-data` for Best Buy and `amazon-product-data` for Amazon.

## When to trigger

Use this skill when the user asks to:
- List a Canon USA Store category (mirrorless cameras, lenses, MegaTank printers, ink, photo paper, scanners, refurbished cameras, lens deals) with each product's price as shown, price label, struck regular price, stock label and offer lines
- Sort a Canon category by price or rating, narrow it with the store's own filters (on sale, free shipping, sensor size, configuration, ink color, a price range) or to items in stock, and see each filter's counts
- Read one Canon product by its slug, link or product id: price, label, struck regular price, stock flag and label, rating, review count, the store's offer blocks with their terms as written, and every option (new or refurbished, color) with its item code, UPC, price, tier prices, stock label, units in stock where the store shows them and per-order limit
- Read a Canon product's overview, spec table, box contents and category path as the store shows them

Do not use it for a keyword search, review texts, images, store stock, Canon stores in other countries, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=canon-store-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=canon-store-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Canon USA Store call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Both endpoints: usually 5 to 60 s; allow 180 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/canon/category` | One page of a Canon USA Store category by its path or link (e.g. `digital-cameras/mirrorless-cameras`, `printers/megatank-printers`, `ink-toner/ink`, `office/scanners`), in the store's recommended order or by price or rating, narrowed by the store's own filters and in stock only: each product's id, item code, name, slug, link, price with its label, struck regular price, sold-online flag, stock flag and label and offer lines, with the store's total, page count, the count of items in stock, every filter with its values and counts, and the category path | 1 |
| `POST /api/v1/canon/product` | One product by its slug, link or product id: SKU, item code, name, price with its label, struck regular price, sold-online flag, stock flag and label, rating, review count, the store's offer blocks with their terms as written, and every option (e.g. new or refurbished, color) with its item code, UPC, price, struck regular price, tier prices, stock flag and label, units in stock where the store shows them, discontinued and free-shipping flags, per-order limit and offer lines; plus overview, spec table, box contents and category path | 1 |

## Workflow

1. **Pick a category.** `/category` with `category` set to a path as the store's links name it (`digital-cameras/mirrorless-cameras`, `camera-lenses/mirrorless-lenses`, `printers/megatank-printers`, `ink-toner/ink`, `printer-paper/photo-paper`, `office/scanners`, `digital-cameras/refurbished-cameras`, `deals/lens-deals` or a top level such as `printers`), or a Canon USA Store category link.
2. **Sort and narrow.** `sort` `price_asc`, `price_desc` or `rating` (default `recommended`, the store's own order); `filters` with ids from `facets[].values[].id` (e.g. `current_deals=1000` for On Sale, `facet_cameras_sensor_size=1153` for Full Frame, or a price range `price=500-1000`); `in_stock_only` true for items the store shows as in stock.
3. **Page.** `page` for further pages while `has_next_page` is true; `per_page` 12, 24 or 36.
4. **Read a product.** `/product` with `slug` set to an item's `slug` (e.g. `eos-r6-mark-iii`), `url` set to its `url`, or `product_id` set to its `product_id`, for the offer terms, every option with its UPC and stock, the specs and the box contents.
5. **Answer.** Quote the price with its label and the struck regular price as shown on the Canon USA store, in USD and before tax and shipping; give offer lines and terms as the store writes them; give stock labels and `units_in_stock` as shown at that moment; add the `fetched_at` time.

## Parameters

### Category (`/category`)

| Parameter | Description |
|---|---|
| `category` | Required. A category path as the store's links name it, e.g. `digital-cameras/mirrorless-cameras`, `camera-lenses/mirrorless-lenses`, `printers/megatank-printers`, `ink-toner/ink`, `printer-paper/photo-paper`, `office/scanners`, `digital-cameras/refurbished-cameras`, `deals/lens-deals` or `printers`. Or a Canon USA Store category link such as `https://www.usa.canon.com/shop/printers/megatank-printers` (its page, per_page, sort, filters and in-stock setting are read from the link; do not send them again as fields) |
| `page` | Page number, 1 (default) to 100 |
| `per_page` | Products a page: `12`, `24` (default) or `36` |
| `sort` | `recommended` (default, the store's own order), `price_asc`, `price_desc` or `rating` |
| `filters` | Filter ids as `facets[].values[].id` gives them, as a list or one comma-separated string: e.g. `current_deals=1000` (On Sale), `facet_cameras_configuration=1122` (Body), `facet_ink_color=924`, or one price range `price=500-1000` (`price=-50` and `price=1000-` work too). Up to 8 ids, one price range, and at most 2 different camera, lens or printer attribute filters in one request. Several ids of one filter match any of them |
| `in_stock_only` | `true` to list the items the store shows as in stock |
| `country` | `us` only (the default); can be left out |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `slug` | A product as `items[].slug` gives it, e.g. `eos-r6-mark-iii` or `megatank-gx7120`. Send one of `slug`, `url` or `product_id` |
| `url` | A Canon USA Store product link as `items[].url` gives it, e.g. `https://www.usa.canon.com/shop/p/eos-r6-mark-iii` |
| `product_id` | The store's product id as `items[].product_id` gives it, e.g. `203033` |
| `country` | `us` only (the default); can be left out |

Send paths, slugs and links as strings; `page`, `per_page` and `product_id` can also be numbers.

## Examples

Both captured on 2026-12-13 on the Canon USA Store (USD). Some rows and some fields are left out.

### Category

`/category` with `{"category": "digital-cameras/mirrorless-cameras", "per_page": 12}`: `name` "Mirrorless Cameras", `page` 1, `pages` 5, `per_page` 12, `total` 55, `count` 12, `has_next_page` true, `sort` "recommended", `in_stock_count` 48, and 15 filters in `facets`, among them Current Deals (On Sale 47, Free Shipping 55, Gift with Purchase 2), Configuration (Body 25, Lens Kit 20, Creator Kits 7), Sensor Size (Full Frame 33, APS-C 22) and Price (Under $1,000 14, $1,000 - $2,000 15, $2,000 - $3,000 14). Two rows, as shown on the Canon USA store:

```json
[
  {
    "product_id": 203033,
    "item_code": "7084C002",
    "name": "EOS R6 Mark III Body",
    "slug": "eos-r6-mark-iii",
    "url": "https://www.usa.canon.com/shop/p/eos-r6-mark-iii",
    "price": 2599,
    "regular_price": 2799,
    "price_label": "Special Price",
    "sellable": true,
    "in_stock": true,
    "stock_label": "In Stock",
    "offers": ["$200 Instant Savings", "FREE Standard Shipping"]
  },
  {
    "product_id": 105652,
    "item_code": null,
    "name": "EOS R3 Body",
    "slug": "eos-r3",
    "url": "https://www.usa.canon.com/shop/p/eos-r3",
    "price": 4399,
    "regular_price": 5399,
    "price_label": "As low as",
    "sellable": true,
    "in_stock": true,
    "stock_label": "In Stock",
    "offers": ["$1000 Instant Savings", "FREE Standard Shipping"]
  }
]
```

One filter, as `facets` gives it:

```json
{
  "id": "facet_cameras_sensor_size",
  "name": "Sensor Size",
  "multi_select": true,
  "values": [
    {"id": "facet_cameras_sensor_size=1153", "name": "Full Frame", "count": 33, "selected": false},
    {"id": "facet_cameras_sensor_size=1152", "name": "APS-C", "count": 22, "selected": false}
  ]
}
```

Report it as "The Canon USA Store counts 55 mirrorless cameras, 48 of them in stock, by the store's own count (5 pages of 12 in its recommended order). The EOS R6 Mark III Body shows 2,599 USD as a Special Price, with a struck regular price of 2,799 USD, In Stock, with the offer lines $200 Instant Savings and FREE Standard Shipping, as shown on the Canon USA store before tax and shipping". On the same page the EOS R1 Body showed 6,799 USD (As low as) and the EOS R8 Mark II Camera (Body) 1,899 USD (As low as) with the offer line FREE LP-E17 Battery Pack.

### Product

`/product` with `{"slug": "eos-r6-mark-iii"}` (overview, specs and box contents shortened; 138 spec rows and 7 box items on the captured page):

```json
{
  "store": "Canon USA Store",
  "country": "us",
  "currency": "USD",
  "site": "www.usa.canon.com",
  "product_id": 203033,
  "sku": "7084C002",
  "item_code": "7084C002",
  "name": "EOS R6 Mark III Body",
  "slug": "eos-r6-mark-iii",
  "url": "https://www.usa.canon.com/shop/p/eos-r6-mark-iii",
  "has_options": false,
  "price": 2599,
  "regular_price": 2799,
  "price_label": "Special Price",
  "sellable": true,
  "in_stock": true,
  "stock_label": "In Stock",
  "rating": 4.17,
  "review_count": 6,
  "offers": [
    {"name": "$200 Instant Savings", "terms": "Offer valid December 7, 2026, 12:05 a.m. through January 3, 2027, 11:50 p.m. ET. Offer valid in U.S.A. only, and void where prohibited, taxed or restricted. ..."},
    {"name": "FREE Standard Shipping", "terms": "Offer valid October 1, 2026, 12:05 a.m. through December 31, 2026, 11:50 p.m. ET. ..."}
  ],
  "variants": [
    {
      "variant_id": 203033,
      "item_code": "7084C002",
      "name": "EOS R6 Mark III Body",
      "upc": "013803385540",
      "options": {},
      "price": 2599,
      "regular_price": 2799,
      "tier_prices": [],
      "in_stock": true,
      "stock_label": "In Stock",
      "units_in_stock": null,
      "discontinued": null,
      "free_shipping": null,
      "max_order_quantity": 5,
      "offers": ["$200 Instant Savings", "FREE Standard Shipping"]
    }
  ],
  "overview": ["32.5MP full-frame CMOS Image Sensor, DIGIC X Image Processor.", "Up to 40-fps Photo Shooting with 20-frames of pre-continuous shooting."],
  "specs": [
    {"group": "Type", "name": "Type", "value": "Digital interchangeable lens mirrorless camera"},
    {"group": "Type", "name": "Image Processor", "value": "(one) DIGIC X"}
  ],
  "in_the_box": ["EOS R6 Mark III Body", "Shoe Cover", "Camera Cover R-F-5", "Strap ER-EOSR6 MarkIII", "Battery Charger LC-E6(JP/US)", "Battery Pack LP-E6P", "Battery Pack Cover"],
  "breadcrumb": [
    {"name": "Digital Cameras", "url": "https://www.usa.canon.com/shop/digital-cameras"},
    {"name": "Mirrorless Cameras", "url": "https://www.usa.canon.com/shop/digital-cameras/mirrorless-cameras"}
  ]
}
```

Report it as "The EOS R6 Mark III Body (item code 7084C002, UPC 013803385540) on the Canon USA store: 2,599 USD as a Special Price with a struck regular price of 2,799 USD, as shown before tax and shipping; In Stock, limit 5 per order; offer lines $200 Instant Savings (valid December 7, 2026 through January 3, 2027, as the store states) and FREE Standard Shipping; 4.17 stars from 6 reviews". This item has no options, so it has one variant (the item itself) and the store shows no stock quantity for it (`units_in_stock` null). An item with options (e.g. New or Refurbished, or a color) lists each option as its own variant with its own price, stock label and, where the store shows the option in stock, `units_in_stock`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def canon(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/canon/{endpoint}", headers=HEADERS, json=body, timeout=180)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. A category in the store's order (1 credit; usually 5 to 60 s, allow 180 s)
c = canon("category", {"category": "digital-cameras/mirrorless-cameras"})["data"]
print(c["total"], c["pages"], c["in_stock_count"], c["has_next_page"])
for f in c["facets"]:
    print(f["name"], [(v["id"], v["name"], v["count"]) for v in f["values"]][:3])
for i in c["items"][:5]:
    print(i["name"], i["price"], i["price_label"], i["regular_price"], i["stock_label"], i["offers"])

# 2. On sale, full frame, by price low to high, in stock only (1 credit)
s = canon("category", {
    "category": "digital-cameras/mirrorless-cameras",
    "filters": ["current_deals=1000", "facet_cameras_sensor_size=1153"],
    "sort": "price_asc",
    "in_stock_only": True,
})["data"]
print(s["total"], [(i["name"], i["price"]) for i in s["items"][:5]])

# 3. One product: offers with terms, every option with its stock (1 credit)
p = canon("product", {"slug": c["items"][0]["slug"]})["data"]
print(p["name"], p["price"], p["price_label"], p["regular_price"], p["rating"], p["review_count"])
for o in p["offers"]:
    print(o["name"], "-", o["terms"][:80])
for v in p["variants"]:
    print(v["item_code"], v["upc"], v["options"], v["price"], v["stock_label"], v["units_in_stock"], v["max_order_quantity"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Canon USA Store"), `country` ("us"), `currency` ("USD"), `site` ("www.usa.canon.com") and `notes` that restate the limits.

- **category** - `store`, `country`, `currency`, `site`, `category`, `name`, `url`, `page`, `pages`, `per_page`, `total`, `count`, `has_next_page`, `sort`, `applied_filters`, `in_stock_only`, `items` [{`product_id`, `item_code`, `name`, `slug`, `url`, `price`, `regular_price`, `price_label`, `sellable`, `in_stock`, `stock_label`, `offers`}], `facets` [{`id`, `name`, `multi_select`, `values` [{`id`, `name`, `count`, `selected`}]}], `in_stock_count`, `breadcrumb` [{`name`, `url`}], `notes`.
- **product** - `store`, `country`, `currency`, `site`, `product_id`, `sku`, `item_code`, `name`, `slug`, `url`, `has_options`, `price`, `regular_price`, `price_label`, `sellable`, `in_stock`, `stock_label`, `rating`, `review_count`, `offers` [{`name`, `terms`}], `variants` [{`variant_id`, `item_code`, `name`, `upc`, `options`, `price`, `regular_price`, `tier_prices` [{`min_quantity`, `price`}], `in_stock`, `stock_label`, `units_in_stock`, `discontinued`, `free_shipping`, `max_order_quantity`, `offers`}], `overview`, `specs` [{`group`, `name`, `value`}], `in_the_box`, `breadcrumb` [{`name`, `url`}], `notes`.

Prices are numbers in USD, before tax and shipping. `item_code` is null where the listing shows none. `regular_price` is null unless the store shows a struck regular price. `price_label` "As low as" marks an item with options, where `price` is the lowest option price. `sellable` false means the store lists the item without an online price, and `price` is null. `offers` on a listing row are the offer lines shown on the listing; on `/product` they are the offer blocks with their `terms` as written (validity dates and limits), and each variant carries the offer lines that apply to it. `in_stock` and `stock_label` are the store's own stock flag and label. `units_in_stock` is the store's own stock quantity for an option where it shows the option in stock; it is null otherwise and for items without options. `facets[].multi_select` says whether a filter takes several values; `selected` marks the filters applied. `rating` and `review_count` are the store's own review summary (null where it shows none); review texts are not returned. `specs` is the store's spec table by group.

## Guardrails

- Name the store "the Canon USA Store" and give every price in USD, before tax and shipping. Never call this an official Canon API, and never suggest that Canon is involved: Scavio is not affiliated with, endorsed by or sponsored by Canon or Canon U.S.A.
- Prices: quote `price` with its `price_label` and the struck `regular_price` "as shown on the Canon USA store" at the `fetched_at` time. Never compute a saving or a total, and never call an "As low as" price the price of a specific option.
- Offers: quote offer lines and `terms` as the store writes them, including their validity dates. Never restate an offer as a price the item costs.
- Stock: quote `in_stock`, `stock_label` and `units_in_stock` as the store shows them at the `fetched_at` time ("the store shows this option In Stock with N units in stock"). Never predict when an item will be in stock or how long its units will last.
- Use: keep every use descriptive - answering the user's own question about a product, its price, its offers or its stock label at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item to come back in stock or a price or offer to change. Scavio does not store Canon USA Store data: each call fetches the public page at the moment the request asks for it, with no response cache. The Canon USA Store's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name, slug and item code; do not republish specs, overviews or offer terms at length.
- Read-only: this skill never signs in and never orders anything.
- Never fabricate prices, labels, offers, ids, item codes, UPCs, stock labels, units, ratings or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("The Canon USA Store is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("The Canon USA Store is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a category the store does not have (`The Canon USA Store has no category ... now.`), a page past the last (`The Canon USA Store has no page ... for ... (past the last page).`) or a product it does not list (`The Canon USA Store has no product ... now.`). Take category paths, slugs, links and ids from a previous answer rather than guessing them, and stay within `pages`.
- A category with no products, or none for the filters, answers `total` 0 with no items and a note, and is charged.
- `400` means a missing or invalid parameter, and it is not charged: a `category` that is not a category path or a Canon USA Store category link (a product link sent as `category` is refused with a pointer to `/product`); a `page` outside 1 to 100; a `per_page` other than 12, 24 or 36; an unknown `sort`; a filter that is not a filter id or price range, more than 8 filter ids, more than one price range or more than 2 different camera, lens or printer attribute filters; an `in_stock_only` that is not true or false; a setting sent both in a category link and as a field; a `country` other than `us`; no `slug`, `url` or `product_id`, more than one of them, or a value that is not a Canon USA Store product.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=canon-store-api).
- Allow a client timeout of 180 s on both endpoints before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; these calls allow 180 s
const { data: cameras } = await scavio.canon.category({ category: "digital-cameras/mirrorless-cameras" });
const { data: onSale } = await scavio.canon.category({ category: "camera-lenses/mirrorless-lenses", filters: ["current_deals=1000", "price=500-1500"], sort: "price_asc" });
const { data: printers } = await scavio.canon.category({ category: "printers/megatank-printers", per_page: 36, in_stock_only: true });
const { data: product } = await scavio.canon.product({ slug: "eos-r6-mark-iii" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.canon.category(...)` and `client.canon.product(...)`, with the same parameter names as keyword arguments: `client.canon.category("digital-cameras/mirrorless-cameras")`, `client.canon.category("camera-lenses/mirrorless-lenses", filters=["current_deals=1000", "price=500-1500"], sort="price_asc")`, `client.canon.category("printers/megatank-printers", per_page=36, in_stock_only=True)`, `client.canon.product("eos-r6-mark-iii")`, `client.canon.product(url="https://www.usa.canon.com/shop/p/eos-r6-mark-iii")` or `client.canon.product(product_id=203033)`. Both SDKs allow 180 s on these calls.

## MCP

The Scavio MCP server exposes the two endpoints as tools: `get_canon_category` and `get_canon_product`. The Canon USA Store is opt-in: add `canon` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 180 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,canon"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [category](https://scavio.dev/docs/canon-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=canon-store-api), [product](https://scavio.dev/docs/canon-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=canon-store-api). Platform page: [scavio.dev/canon-api](https://scavio.dev/canon-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=canon-store-api).
