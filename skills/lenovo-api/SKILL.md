---
name: lenovo-api
description: Lenovo API for Lenovo's own online shops (lenovo.com and its country shops, plus Lenovo's US outlet; laptops, desktops, workstations, tablets, displays, accessories and software; 34 countries in 40 shop languages, each in its own currency) - what a ThinkPad, IdeaPad, Yoga, Legion, ThinkCentre or accessory costs today as shown by Lenovo, the price it shows now, the list price beside it, Lenovo's own savings figures and the eCoupon it names, the status and delivery text it shows, key specs, flags and the star rating with its review count, and for one product the spec tables of its page, its breadcrumbs and series name (on 2026-12-12 the US search "thinkpad" with 32 GB of memory, price low to high, counted 102 products; the ThinkPad T14s Gen 6 AMD, code 21TB0059US, read 1,339.99 USD beside a list price of 1,819.99 with Lenovo's own savings of 480 (26%), shown Temporarily Unavailable, 4.5 stars from 115 reviews; the US outlet search "thinkpad" counted 835 units, a certified refurbished ThinkPad T14 Gen 2 at 556.99 USD first). Keyword search with up to 60 rows a page, the site's total, its five sorts and its filters with counts (memory, screen size, processor, storage, price, brand, graphics, product type, availability and more); one product by Lenovo code or product link; what the search box suggests. 3 endpoints, 1 credit each; search and suggestions usually 2 to 6 s, product 5 to 12 s, allow 60 s. No model or configuration lists, configurator prices, review text, delivery by ZIP, member or sign-in prices, outlet outside the US, or China.
version: 1.0.0
tags: lenovo, lenovo-api, lenovo-com, lenovo-prices, lenovo-search, lenovo-product-data, lenovo-outlet, lenovo-ecoupon, lenovo-stock-status, lenovo-specs, thinkpad, ideapad, yoga, legion, thinkcentre, thinkbook, thinkstation, laptops, laptop-prices, desktops, workstations, tablets, monitors, pc-accessories, refurbished, outlet, ecoupons, product-specs, product-ratings, product-search, search-suggestions, product-data, electronics, ecommerce, usd, cad, gbp, eur, chf, aud, inr, jpy, krw, brl, mxn, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/lenovo-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=lenovo-api

---

# Lenovo API - Laptop and PC Prices, Specs, eCoupons, Stock Status, Outlet

Read Lenovo's own online shops (lenovo.com and its country shops) and Lenovo's US outlet: laptops, desktops, workstations, tablets, displays, accessories and software. Keyword search, one product in full and what the search box suggests. All three endpoints return structured JSON and cost 1 credit each.

**34 countries, 40 shop languages.** `country` picks the shop, and with it the language and currency; `language` matters only in Canada, Switzerland, Belgium, Thailand and Hong Kong:

| `country` | Shop | `language` | Currency |
|---|---|---|---|
| `us` (default) | United States | `en` | USD |
| `ca` | Canada | `en` (default) or `fr` | CAD |
| `mx` | Mexico | `es` | MXN |
| `br` | Brazil | `pt` | BRL |
| `ar` | Argentina | `es` | ARS |
| `cl` | Chile | `es` | CLP |
| `co` | Colombia | `es` | COP |
| `pe` | Peru | `es` | PEN |
| `gb` | United Kingdom | `en` | GBP |
| `ie` | Ireland | `en` | EUR |
| `de` | Germany | `de` | EUR |
| `at` | Austria | `de` | EUR |
| `ch` | Switzerland | `de` (default), `fr` or `en` | CHF |
| `fr` | France | `fr` | EUR |
| `be` | Belgium | `fr` (default) or `nl` | EUR |
| `nl` | Netherlands | `nl` | EUR |
| `it` | Italy | `it` | EUR |
| `es` | Spain | `es` | EUR |
| `pt` | Portugal | `pt` | EUR |
| `fi` | Finland | `fi` | EUR |
| `dk` | Denmark | `da` | DKK |
| `se` | Sweden | `sv` | SEK |
| `no` | Norway | `no` | NOK |
| `au` | Australia | `en` | AUD |
| `nz` | New Zealand | `en` | NZD |
| `in` | India | `en` | INR |
| `sg` | Singapore | `en` | SGD |
| `my` | Malaysia | `en` | MYR |
| `ph` | Philippines | `en` | PHP |
| `th` | Thailand | `th` (default) or `en` | THB |
| `hk` | Hong Kong | `zh` (default) or `en` | HKD |
| `tw` | Taiwan | `zh` | TWD |
| `jp` | Japan | `ja` | JPY |
| `kr` | South Korea | `ko` | KRW |

`shop` `outlet` is Lenovo's US outlet (with `country` `us` only): each row is one unit with its own code and the condition Lenovo shows, and its product answer carries the unit's serial number. China is a separate site and is not offered, nor are outlets outside the US. Product names, delivery texts and specs come in the shop's language ("Versand innerhalb von ca. 6-9 Tagen" in Germany).

Lenovo, ThinkPad, IdeaPad, Yoga and Legion are trademarks of Lenovo. Scavio is not affiliated with or endorsed by Lenovo; this skill reads the public pages of its shops on request.

**The job this skill is for: what a Lenovo laptop, desktop, tablet, display or accessory costs today in one of its shops, the list price, savings and eCoupon Lenovo shows beside it, the status and delivery text it shows, and the full spec tables of one product.** Search rows carry `id`, `type`, `name`, `price`, `list_price`, `savings`, `savings_percent`, `instant_savings`, `coupon_code`, `price_without_coupon`, `coupon_savings`, `order_limit_text`, `status`, `available`, `inventory_status`, `ships_text`, `preorder`, `outlet`, `condition`, `rating`, `specs`, `flags`, `special_offers` and `series_id`. `/product` adds `series_name`, `serial_number` (outlet units), `breadcrumbs`, `tech_specs` and the `page_offer` the product page declares. `/suggestions` returns the search words Lenovo completes and the products it suggests.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** Search, product and suggestions cost 1 credit each, by code or by link. `credits_used` in the response is the truth. A not-found (`404`) and an empty answer are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Search and suggestions usually 2 to 6 s, product usually 5 to 12 s; allow 60 s.** Set that client timeout.
- **Prices as shown.** `price` is the price Lenovo shows now and `list_price` the list price beside it, both in the shop's currency. `savings`, `savings_percent` and `instant_savings` are Lenovo's own figures. Where Lenovo names an eCoupon, `coupon_code`, `coupon_savings` and `price_without_coupon` are as it shows them, and `price` already includes it. Savings are never computed; member, education and other sign-in prices are never returned.
- **Status is the site's own.** `status` is the status Lenovo shows on the card: an item marked Available whose stock code is not 1 shows as Temporarily Unavailable, as on the site. `available` is true when it shows Available, `inventory_status` is the site's own stock code and `ships_text` is Lenovo's own delivery text as shown without a ZIP code. There are no unit counts.
- **Configurable models are shown at their starting configuration.** `type` `build_your_own` is a configurable model at the price of its starting configuration; other configurations and configurator prices are not returned. Some configurable models are not listed by Lenovo's search: by link they answer from their product page alone (no savings, eCoupon, stock code or delivery text), by `id` they are a charged `404` that asks for the link.
- **Pick the shop for every code.** A code is looked up in the shop that `country`, `language` and `shop` name, which is `us` when they are left out. Send the same `country` a code came from, or its product link.

Not available: model or configuration lists, configurator prices, review text, delivery estimates by ZIP code, member, education or ID.me prices, outlets outside the US, China, price history and orders.

Why not the official API: Lenovo offers no public API for its shops' prices and stock status. This skill reads the shops' public pages on request instead, with no account.

See also: `microsoft-store-api` for the Microsoft Store, `best-buy-product-data` for Best Buy, `newegg-api` for Newegg, `bh-photo-api` for B&H Photo, `amazon-product-data` for Amazon and `walmart-product-data` for Walmart. Compare prices only with each answer's date.

## When to trigger

Use this skill when the user asks to:
- Search a Lenovo shop for ThinkPad, IdeaPad, Yoga, Legion, ThinkCentre or ThinkBook models, tablets, monitors or accessories by keyword, with price, list price and Lenovo's own savings
- Narrow a search with Lenovo's own filters (memory, screen size, processor, storage, price band, graphics, product type, availability) and sort by price, best-selling or newest
- Read one Lenovo product by its code or link: price, eCoupon as shown, status, delivery text, key specs, the full spec tables and its rating
- Search Lenovo's US outlet for refurbished and new outlet units with their condition
- See what Lenovo's search box suggests for a partial model name
- Compare what one Lenovo model costs in two of the 34 countries, each in its own currency

Do not use it for configurator prices, review text, delivery dates for a ZIP code, sign-in or member prices, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=lenovo-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=lenovo-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Lenovo call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Search and suggestions usually 2 to 6 s; product usually 5 to 12 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/lenovo/search` | Products for the words typed: up to 60 a page (20 by default) with the site's total and page count, price, list price, Lenovo's own savings and eCoupon figures, order-limit text, status, stock code, delivery text, pre-order, outlet and condition, key specs, flags, special offers and the star rating with its review count; the site's filters with counts and its five sorts. `shop` `outlet` searches the US outlet | 1 |
| `POST /api/v1/lenovo/product` | One product by Lenovo code or product link: every field of a search row plus its series name, breadcrumbs, the spec tables of its product page, the offer the page declares and, for an outlet unit, its serial number | 1 |
| `POST /api/v1/lenovo/suggestions` | What Lenovo's search box suggests for the words typed so far: the search words it completes and the products it suggests, each with its code, link, the price text it shows (flagged when it is a starting price) and its rating. Main shop only | 1 |

## Workflow

1. **Pick the shop.** `country` from the table above (and `language` in Canada, Switzerland, Belgium, Thailand or Hong Kong), or `shop` `outlet` for the US outlet. Keep the same `country`, `language` and `shop` for every call that follows from one answer.
2. **Find products.** `/search` with a `query`. If the user only has part of a name, `/suggestions` first and search one of its `completions`.
3. **Narrow.** Send `filters` taken from an answer's `facets` (`facets[].id` and `facets[].options[].value`; ids differ by shop) and a `sort`. Values the shop did not apply come back in `unmatched_filters`.
4. **Page.** While `has_more` is true, send `page` 2, 3 ... with the same inputs.
5. **Read a product.** `/product` with `id` (`items[].id` of a search, or `products[].id` of suggestions) and the same shop inputs, or with one product page `url`.
6. **Answer.** Quote `price`, `list_price`, Lenovo's own savings and eCoupon figures, `status` and `ships_text` as Lenovo shows them, with the shop and the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. The words typed into Lenovo's search box, or a product code, up to 100 characters, e.g. `thinkpad`. Lenovo's search also matches related words, so it can list products that do not contain every word |
| `country` | The shop: `us` (default) or any country in the table above |
| `language` | Only where the shop has several: `ca` `en` (default) or `fr`; `ch` `de` (default), `fr` or `en`; `be` `fr` (default) or `nl`; `th` `th` (default) or `en`; `hk` `zh` (default) or `en` |
| `shop` | `main` (default) or `outlet`: Lenovo's US outlet, `country` `us` only |
| `sort` | `recommended` (default), `price_asc`, `price_desc`, `best_selling` or `newest`: the site's own five sorts |
| `filters` | The site's own filters, `{facet id: value}` or `{facet id: [values]}`, from `facets[].id` and `facets[].options[].value` of an answer, e.g. `{"lengs_US_Memory_facet_704": "32 GB"}`. Facet ids differ by shop. Up to 8 facets and 10 values a facet; several values of one facet match any of them |
| `page` | The page of results, 1-100 (default 1) |
| `page_size` | Rows a page, 1-60 (default 20, as on Lenovo's own page) |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `id` | Lenovo's product code: `items[].id` of search or `products[].id` of suggestions, e.g. `83KT001TUS` (a model, a configurable model, an accessory, an outlet unit or a series code). A series code (`LEN...`) answers the model Lenovo shows for that series. Send `id` or `url` |
| `url` | Or one product link on a Lenovo shop served here, e.g. `https://www.lenovo.com/us/en/p/laptops/ideapad/ideapad-2-in-1-series/lenovo-ideapad-5-2-in-1-gen-10-14-inch-amd/83kt001tus`; its shop is read from the link |
| `country`, `language`, `shop` | As on search, with `id`. With a `url` they must match the link's shop when sent |

### Suggestions (`/suggestions`)

| Parameter | Description |
|---|---|
| `query` | Required. The words typed so far, 2 to 60 characters, e.g. `thinkpad x1` |
| `country`, `language` | As on search. Suggestions come from the main shop of each country (`shop` `main` only) |

Send the query, code and filter values as strings and `page` and `page_size` as numbers.

## Examples

All captured on 2026-12-12.

### Search

`/search` with `{"query": "thinkpad", "sort": "price_asc", "filters": {"lengs_US_Memory_facet_704": "32 GB"}}` on the US shop: `total` 102, `total_pages` 6, `count` 19, `has_more` true, `unmatched_filters` {}. Two rows (key specs shortened here), as shown by Lenovo:

```json
{
  "id": "21TB0059US",
  "type": "model",
  "type_code": "0",
  "name": "ThinkPad T14s Gen 6 AMD (14″)",
  "price": 1339.99,
  "list_price": 1819.99,
  "savings": 480,
  "savings_percent": 26,
  "instant_savings": 480,
  "coupon_code": null,
  "price_without_coupon": null,
  "coupon_savings": null,
  "order_limit_text": null,
  "status": "Temporarily Unavailable",
  "marketing_status": "Available",
  "available": false,
  "inventory_status": 2,
  "ships_text": null,
  "preorder": false,
  "outlet": false,
  "condition": null,
  "rating": { "average": 4.5, "count": 115 },
  "specs": [{ "name": "Processor", "value": "AMD Ryzen™ AI 5 PRO 340 Processor (2.00 GHz up to 4.80 GHz)" }, { "name": "Memory", "value": "32 GB LPDDR5X-7500MT/s (Soldered)" }],
  "flags": [],
  "special_offers": [],
  "series_id": "LEN101T0109",
  "category_path": ["laptops", "thinkpad", "thinkpadt"]
}
```

```json
{
  "id": "21QGCTO1WWUS3",
  "type": "build_your_own",
  "type_code": "4",
  "name": "ThinkPad T14 Gen 6 Intel (14″)",
  "price": 1842.72,
  "list_price": 2094,
  "savings": 251.28,
  "savings_percent": 12,
  "instant_savings": null,
  "coupon_code": "THINKCTO2026US",
  "price_without_coupon": 2094,
  "coupon_savings": 251.28,
  "order_limit_text": "Promo price: Max 5 units per order",
  "status": "Temporarily Unavailable",
  "marketing_status": "Temporarily Unavailable",
  "available": false,
  "inventory_status": 1,
  "ships_text": "Ships FREE in 2 Weeks",
  "preorder": false,
  "outlet": false,
  "rating": { "average": 4.6, "count": 106 },
  "flags": ["Custom Build | Etching Available"],
  "series_id": "LEN101T0127"
}
```

Report them as "ThinkPad T14s Gen 6 AMD (code 21TB0059US), 1,339.99 USD as shown by Lenovo (US shop) beside a list price of 1,819.99, Lenovo's own savings 480 (26%); shown Temporarily Unavailable; 4.5 stars from 115 reviews" and "ThinkPad T14 Gen 6 Intel, a configurable model, 1,842.72 USD at its starting configuration with the eCoupon THINKCTO2026US as Lenovo shows it (2,094 without it), max 5 units per order at that price; shown Temporarily Unavailable, ships in 2 weeks".

The product type facet on that answer, as Lenovo gives it:

```json
{ "id": "lengs_US_ProductType_facet_711", "name": "Product Type", "type": "productAttribute", "options": [{ "value": "Pre-Built Models", "name": "Pre-Built Models", "count": 86 }, { "value": "Build Your Own", "name": "Build Your Own", "count": 15 }] }
```

That answer listed 17 facets: memory, storage, screen size, processor, price, operating system, features, graphics, brand, product category, display, AI, rating, color, availability, savings by % and product type.

On other shops the same day: `{"query": "thinkpad", "shop": "outlet", "sort": "price_asc"}` counted 835 units in the US outlet, a ThinkPad T14 Gen 2 (code 20W1R01GR0) first at 556.99 USD beside 599, `condition` "CERTIFIED REFURBISHED". `{"query": "thinkpad", "country": "de", "sort": "newest"}` counted 358 products in EUR, the ThinkPad P1 Gen 8 first at 4,264.02 EUR with `ships_text` "Versand innerhalb von ca. 6-9 Tagen". In Japan, `{"query": "ノートパソコン", "country": "jp"}` counted 413 products, with a ThinkPad E16 Gen 3 at 159,896 JPY including the eCoupon WEEKEND1213 (165,836 JPY without it, list price 319,990).

### Product

`/product` with `{"id": "83KT001TUS"}` (key specs left out and `tech_specs` shortened here):

```json
{
  "store": "Lenovo",
  "country": "us",
  "language": "en",
  "currency": "USD",
  "shop": "main",
  "requested": "83KT001TUS",
  "product": {
    "id": "83KT001TUS",
    "type": "model",
    "name": "IdeaPad 5 2-in-1 (14\" AMD) - Luna Grey",
    "url": "https://www.lenovo.com/us/en/p/laptops/ideapad/ideapad-2-in-1-series/lenovo-ideapad-5-2-in-1-gen-10-14-inch-amd/83kt001tus",
    "price": 1299.99,
    "list_price": 1299.99,
    "savings": 0,
    "savings_percent": 0,
    "coupon_code": null,
    "status": "Available",
    "available": true,
    "inventory_status": 1,
    "ships_text": "Ships FREE in 1-3 business days",
    "outlet": false,
    "rating": { "average": 4.4, "count": 157 },
    "series_id": "LEN101I0124",
    "series_name": "IdeaPad 5 2-in-1 (14″ AMD) Laptop",
    "serial_number": null,
    "breadcrumbs": ["Laptops", "IdeaPad", "IdeaPad 2-in-1 Series", "IdeaPad 5 2-in-1 (14” AMD)", "IdeaPad 5 2-in-1 (14\" AMD) - Luna Grey"],
    "tech_specs": [
      { "group": "Performance", "specs": [{ "name": "Processor", "value": "AMD Ryzen™ AI 7 350 Processor (2.00 GHz up to 5.00 GHz Max Boost, 8 Cores, 16 Threads, 16 MB Cache)" }, { "name": "Memory", "value": "16GB LPDDR5X 7500MT/s" }] },
      { "group": "Design", "specs": [{ "name": "Weight", "value": "Starting at 3.53lbs / 1.6kg" }] }
    ],
    "specs_for": "product",
    "page_offer": { "price": 1299.99, "currency": "USD", "availability": "InStock", "condition": "NewCondition" }
  }
}
```

Report it as "IdeaPad 5 2-in-1 (14\" AMD) in Luna Grey (code 83KT001TUS), 1,299.99 USD as shown by Lenovo (US shop), no savings shown; Available, ships free in 1-3 business days; 4.4 stars from 157 reviews; AMD Ryzen AI 7 350, 16 GB memory, from 1.6 kg".

The spec tables come grouped as the page shows them (Performance, Connectivity, Design, Sustainability, Other Information on that page). The series code `LEN101I0124` answered the same model. An outlet unit answers with its serial: in the US outlet, `{"url": "https://www.lenovo.com/us/outletus/en/p/laptops/legion-laptops/legion-pro-series/legion-pro-5i-gen-10-16-inch-intel/83nncto1ww-pf691pqn"}` read a Legion Pro 5 at 1,720.99 USD, `condition` "NEW", `serial_number` "PF691PQN".

A code the shop does not have is a charged `404`.

### Suggestions

`/suggestions` with `{"query": "thinkpad x1"}` on the US shop: `count` 11, 8 completions and 3 products:

```json
{
  "completions": ["thinkpad x1", "thinkpad x13", "thinkpad x12", "thinkpad x1 extreme", "thinkpad x1 carbon gen", "thinkpad x1 gen 13", "thinkpad x12 detachable", "thinkpad x1 gen 14"],
  "products": [
    {
      "id": "LEN101T0159",
      "name": "ThinkPad X1 Carbon Gen 14 Aura Edition (14″ Intel) Laptop",
      "url": "https://www.lenovo.com/us/en/p/laptops/thinkpad/thinkpadx1/lenovo-thinkpad-x1-carbon-gen-14-aura-edition-14-inch-intel/len101t0159",
      "price_text": "$ 2,049.00",
      "starting_at": true,
      "rating": { "average": 4.5, "count": 113 }
    }
  ]
}
```

Report it as "Lenovo suggests thinkpad x13, thinkpad x1 extreme, thinkpad x1 carbon gen ...; and the ThinkPad X1 Carbon Gen 14 Aura Edition from $2,049.00 as Lenovo shows it, 4.5 stars from 113 reviews". Send a product `id` to `/product` for its full price and status.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def lenovo(endpoint, body):
    # search and suggestions usually 2 to 6 s, product 5 to 12 s; allow 60 s
    r = requests.post(f"{BASE}/api/v1/lenovo/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the shop is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Search with a filter, price low to high (1 credit)
res = lenovo("search", {"query": "thinkpad", "sort": "price_asc", "filters": {"lengs_US_Memory_facet_704": "32 GB"}})["data"]
print(res["total"], res["total_pages"], res["unmatched_filters"])
for i in res["items"]:
    print(i["id"], i["name"], i["price"], i["list_price"], i["coupon_code"], i["status"], i["ships_text"])

# 2. The US outlet (1 credit)
out = lenovo("search", {"query": "thinkpad", "shop": "outlet", "sort": "price_asc"})["data"]
print(out["total"], [(i["name"], i["price"], i["condition"]) for i in out["items"][:5]])

# 3. One product with its spec tables (1 credit)
p = lenovo("product", {"id": "83KT001TUS"})["data"]["product"]
print(p["name"], p["price"], p["status"], p["ships_text"], p["rating"])
print([(g["group"], len(g["specs"])) for g in p["tech_specs"]])

# 4. What the search box suggests (1 credit)
s = lenovo("suggestions", {"query": "thinkpad x1"})["data"]
print(s["completions"], [(x["id"], x["price_text"]) for x in s["products"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Lenovo"), `country`, `language`, `currency`, `shop` and `notes` that restate the limits.

- **search** - `store`, `country`, `language`, `currency`, `shop`, `query`, `sort`, `filters`, `unmatched_filters`, `page`, `page_size`, `total`, `total_pages`, `count`, `has_more`, `items` [{`id`, `type`, `type_code`, `name`, `url`, `image`, `price`, `list_price`, `savings`, `savings_percent`, `instant_savings`, `coupon_code`, `price_without_coupon`, `coupon_savings`, `order_limit_text`, `status`, `marketing_status`, `available`, `inventory_status`, `ships_text`, `ready_to_ship`, `preorder`, `outlet`, `condition`, `rating` {`average`, `count`}, `specs` [{`name`, `value`}], `flags`, `special_offers`, `series_id`, `category_path`, `models_count`}], `facets` [{`id`, `name`, `type`, `options` [{`value`, `name`, `count`}]}], `sorts`, `notes`.
- **product** - `store`, `country`, `language`, `currency`, `shop`, `requested`, `product` {every search row field, plus `series_name`, `serial_number`, `breadcrumbs`, `tech_specs` [{`group`, `specs` [{`name`, `value`}]}], `specs_for`, `page_offer` {`price`, `currency`, `availability`, `condition`}}, `notes`.
- **suggestions** - `store`, `country`, `language`, `currency`, `shop`, `query`, `count`, `completions`, `products` [{`id`, `name`, `url`, `image`, `price_text`, `starting_at`, `rating`}], `notes`.

Prices are numbers in the shop's currency. `id` is the key for `/product`. `type` is `model` (a ready-made model), `build_your_own` (a configurable model at its starting configuration), `accessory`, `third_party`, `subscription`, `bundle`, `series`, `service` or `machine_type`; `type_code` is the site's own code. `specs` are the key specs Lenovo lists on the card; `flags` and `special_offers` are its own texts. `specs_for` is `series` when Lenovo shows the series page for a code: the tables then describe the series. `total` is the site's own count. A filter value the shop did not apply comes back in `unmatched_filters`, and `notes` name it: take facet ids and values from `facets` of an answer.

## Guardrails

- Name the shop on first mention as "Lenovo (<country> shop)" or "Lenovo (US outlet)" and give every price in that shop's currency. Never call this an official Lenovo API, and never suggest that Lenovo is involved: Scavio is not affiliated with or endorsed by Lenovo.
- Prices: every price is "as shown by Lenovo" at the `fetched_at` time. Quote `list_price`, `savings`, `savings_percent` and eCoupon figures only as Lenovo shows them; never compute a saving and never call a price the lowest. A `build_your_own` price is the starting configuration's price only.
- Status: quote `status` and `ships_text` as the site shows them. Never present `inventory_status` as a unit count, and never predict when an item will be available.
- Ratings: quote `rating` as Lenovo shows it. No review text is returned.
- Use: keep every use descriptive - answering the user's own question about a product, its price, its status or its specs at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item or a price. Scavio does not store Lenovo data: each call fetches the public page at the moment the request asks for it, with no response cache. Lenovo's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name and Lenovo code; do not link to Lenovo pages, and do not republish images or product text at length.
- Read-only: this skill never signs in, never configures, never reserves and never orders anything.
- Never fabricate prices, numbers, status, specs, ratings or offer text. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("Lenovo is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the shop is busy right now ("Lenovo is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a code the shop's search does not have (`Lenovo's us shop search has no product ... (take id from search; some builds are found by their product link only: send url)`), or a product link that leads to no product. Take codes from a previous answer rather than guessing them, keep the `country` the code came from, and send the product link for a configurable model that is not found by its code.
- An empty answer is charged too: no products for a search ("Lenovo shows no results for this search here."), no more products past a page ("Lenovo shows no more results past this page."), no suggestions ("Lenovo suggests nothing for these words."). `notes` says so.
- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, a search `query` over 100 characters or one without a letter or digit; a suggestions `query` under 2 or over 60 characters; a `country` outside the list or a `language` the shop does not have; a `shop` other than `main` or `outlet`, `outlet` with a `country` other than `us`, or `outlet` on suggestions; a `sort` outside the list; `filters` that are not an object, a key that is not a facet id, more than 8 facets, more than 10 values a facet, a facet given twice or a value containing `_`, `@` or `:`; a `page` outside 1-100 or a `page_size` outside 1-60; an `id` that is not a Lenovo code; both or neither of `id` and `url`; a `url` that is not a product link on a Lenovo shop served here; a `country`, `language` or `shop` that does not match the link's shop.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=lenovo-api).
- Allow a client timeout of 60 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.126.0
npm install scavio@0.126.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.lenovo.search({ query: "thinkpad", sort: "price_asc", filters: { lengs_US_Memory_facet_704: "32 GB" } });
const { data: outlet } = await scavio.lenovo.search({ query: "thinkpad", shop: "outlet" });
const { data: product } = await scavio.lenovo.product({ id: "83KT001TUS" });
const { data: hints } = await scavio.lenovo.suggestions({ query: "thinkpad x1" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.lenovo.search(...)`, `client.lenovo.product(...)` and `client.lenovo.suggestions(...)`, with the same parameter names as keyword arguments: `client.lenovo.search(query="thinkpad", country="gb", sort="best_selling")`, `client.lenovo.product(id="83KT001TUS")`, `client.lenovo.suggestions(query="legion")`. Allow 60 s.

## MCP

The Scavio MCP server exposes the three endpoints as tools: `search_lenovo`, `get_lenovo_product` and `get_lenovo_suggestions`. Lenovo is opt-in: add `lenovo` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,lenovo"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/lenovo-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=lenovo-api), [product](https://scavio.dev/docs/lenovo-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=lenovo-api), [suggestions](https://scavio.dev/docs/lenovo-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=lenovo-api). Platform page: [scavio.dev/lenovo-api](https://scavio.dev/lenovo-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=lenovo-api).
