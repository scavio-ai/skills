---
name: canakit-api
description: CanaKit API for CanaKit, CanaKit's own online store (Raspberry Pi 5, Pi 500, Pi 4 and Pi Pico boards and kits, Raspberry Pi starter kits and desktop kits, official Raspberry Pi accessories, Arduino boards and kits, electronic kits, cables, breadboards, power supplies and other parts), www.canakit.com - what a Raspberry Pi board, a CanaKit kit or an Arduino part costs today as shown on canakit.com, every product of a category in the store's own order with its price as shown (a "From" price flagged, no price where the tile shows none) and the store's badge (BEST SELLER, NEW), or a parent category's subcategories, and for one product its brand, SKU, the price, the store's stock label where it shows one (In Stock), whether an order button is shown, every option the page lists (memory size or kit contents) with its own SKU, price, orderable flag and the store's label where it shows one instead (Sold Out), the option selector linking the sibling pages, bullet features, breadcrumb and related items, in USD or with country ca in CAD, the store's own Canadian prices (on 2026-12-13 the Raspberry Pi 5 category listed 41 products in one answer, 16 tiles without a price and 9 with a "From" price, the Raspberry Pi 5 1GB from 45 USD and the 8GB from 175 USD; the CanaKit Raspberry Pi 5 Starter Kit - Turbine Black, badged BEST SELLER, listed 5 options from 149.95 USD for 1GB to 479.95 USD for 16GB, all orderable; the Raspberry Pi 5 16GB page read In Stock at 385 USD board only with a 5-size memory selector; the CanaKit Turbine Case for the Pi 5 - Black read 14.95 USD and 19.95 CAD). Whole category listings in one answer; one product by slug or link. 2 endpoints, 1 credit each; usually 1 to 5 s, allow 30 s. No keyword search, category pages, sorting or filters, stock counts, was or sale prices, reviews, descriptions, images, CAD category prices, other countries or ordering.
version: 1.0.0
tags: canakit, canakit-api, canakit-com, canakit-store, canakit-prices, canakit-category, canakit-product, canakit-product-data, canakit-sku, canakit-raspberry-pi, canakit-raspberry-pi-5, canakit-pi-5-kit, canakit-starter-kit, canakit-desktop-kit, canakit-arduino, canakit-electronic-kits, canakit-canada, raspberry-pi, raspberry-pi-5, raspberry-pi-5-kit, raspberry-pi-kits, raspberry-pi-prices, raspberry-pi-500, raspberry-pi-pico, raspberry-pi-accessories, raspberry-pi-cases, raspberry-pi-power-supply, arduino, arduino-boards, arduino-kits, electronic-kits, breadboards, single-board-computers, maker, electronics, product-data, category-listing, options, stock-label, multi-country, us, ca, usd, cad, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 30
    throttle: 1
    homepage: https://scavio.dev/canakit-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=canakit-api

---

# CanaKit API (canakit.com) - Raspberry Pi Kit, Board and Arduino Prices, Options, Stock Labels, USD and CAD

Read CanaKit, CanaKit's own online store at www.canakit.com: Raspberry Pi boards and kits (Pi 5, Pi 500, Pi 4, Pi Pico), Raspberry Pi starter and desktop kits, official Raspberry Pi accessories, Arduino boards and kits, electronic kits, cables, breadboards, power supplies and other parts. Every product of a category in one answer, and one product in full with every option it lists. Both endpoints return structured JSON and cost 1 credit each.

**USD, and CAD on product.** `/category` answers in USD only (`country` `us`, the default). `/product` takes `country` `us` (the default, USD) or `ca` (CAD): the store's own Canadian prices as canakit.com shows them for Canada, not a conversion. There is no language parameter.

CanaKit and Raspberry Pi are trademarks of their owners. Scavio is not affiliated with, endorsed by or sponsored by CanaKit or Raspberry Pi; Scavio fetches the public page on request.

**The job this skill is for: what a Raspberry Pi board, a CanaKit kit or an Arduino part costs on canakit.com today, every product of a category with its price as shown and the store's badge, and for one product each option it lists (memory size or kit contents) with its own SKU, price and orderable flag, the store's stock label where it shows one, in USD or in CAD.** Category rows carry `slug`, `name`, `url`, `price`, `price_is_from` and `badge`. `/product` gives `brand`, `sku`, `price`, `stock_label`, `orderable`, `option_groups`, every option in `variants`, `features`, `breadcrumb` and `related`.

Six limits shape every answer, so say them plainly:
- **1 credit per call, both endpoints.** `credits_used` in the response is the truth. A not-found (`404`: an unknown category or product) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 1 to 5 s; allow 30 s.** Set a client timeout of 30 s on both endpoints, or slower calls will be cut off before they answer.
- **Prices as shown on canakit.com, before tax and shipping.** `price` is the price shown; on a product page that lists several options it is the price of the option listed at the top, and each option's own price is in `variants`. No was or sale price is shown by the store, and savings are never computed.
- **Some category tiles show no price.** `price` is null where the tile shows none (most often a kit with several options: `/product` gives each option's price); `price_is_from` is true where the tile shows a starting price ("From $45.00").
- **A category comes whole, in the store's own order.** The store shows no pages, sorting or filters on a category, so none are offered. A parent category (`raspberry-pi`, `arduino`, `electronic-kits`, `accessories`, or `categories` for the whole catalog) lists `subcategories` instead of products.
- **No keyword search.** Start from a category path (`raspberry-pi-5`, `raspberry-pi/pi-pico`, `raspberry-pi/pi-4-kits`, `raspberry-pi/pi-500`, `raspberry-pi/official-accessories`, `arduino/boards`, `arduino/arduino-kits`, `accessories/cables`, `accessories/breadboards`, `accessories/ac-dc-adapters`, `electronic-kits/color-organs`) or a category link, then read a product by its `slug` or `url`.

Not available: keyword search, category pages, sorting or filters, stock counts, was or sale prices, ratings and reviews, product descriptions, images, CAD prices on a category, countries other than the US and Canada, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `pishop-api` for PiShop, `sparkfun-api` for SparkFun, `digikey-api` for DigiKey, `micro-center-api` for Micro Center and `amazon-product-data` for Amazon.

## When to trigger

Use this skill when the user asks to:
- List a CanaKit category (Raspberry Pi 5, Pi Pico, Pi 4 kits, Pi 500, official accessories, Arduino boards or kits, cables, breadboards, power supplies, electronic kits) with each product's price as shown, whether it is a "From" price, and the store's badge (BEST SELLER, NEW)
- Find the subcategories of a CanaKit parent category (Raspberry Pi, Arduino, Kits & Modules, Parts & Components) and their paths
- Read one CanaKit product by its slug or link: brand, SKU, price as shown, the store's stock label (In Stock), whether an order button is shown, and every option (memory size or kit contents) with its own SKU, price, orderable flag and the store's label where it shows one instead (Sold Out)
- Read a CanaKit product in CAD, the store's own Canadian prices, with `country` `ca`
- Read a CanaKit product's option selector (e.g. Select Memory Size) with the sibling pages it links, its bullet features, breadcrumb and related items with their prices

Do not use it for a keyword search, stock counts, was or sale prices, reviews, product descriptions, images, CAD category prices, other countries, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=canakit-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=canakit-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every CanaKit call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Both endpoints: usually 1 to 5 s; allow 30 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/canakit/category` | Every product of a CanaKit category by its path or link (e.g. `raspberry-pi-5`, `raspberry-pi/pi-pico`, `raspberry-pi/pi-4-kits`, `arduino/boards`, `accessories/cables`), in the store's own order, in one answer: each product's slug, name, link, price as shown (a "From" price flagged, null where the tile shows none) and the store's badge, with the count and breadcrumb; for a parent category (`raspberry-pi`, `arduino`, `electronic-kits`, `accessories`, `categories`) its subcategories with their paths. USD | 1 |
| `POST /api/v1/canakit/product` | One product by its slug or link: name, brand, SKU, price as shown, the store's stock label where it shows one, orderable flag, the option selector with the sibling pages it links, every option with its SKU, own page link where present, price, orderable flag and the store's label where it shows one (Sold Out), bullet features, breadcrumb and related items with their prices. USD, or CAD with `country` `ca` | 1 |

## Workflow

1. **Pick a category.** `/category` with `category` set to a path as the store's links name it (`raspberry-pi-5`, `raspberry-pi/pi-pico`, `raspberry-pi/pi-4-kits`, `raspberry-pi/pi-500`, `raspberry-pi/official-accessories`, `arduino/boards`, `arduino/arduino-kits`, `accessories/cables`, `accessories/breadboards`, `electronic-kits/color-organs`) or a CanaKit category link such as `https://www.canakit.com/raspberry-pi-5`. A parent category (`raspberry-pi`, `arduino`, `electronic-kits`, `accessories`, or `categories`) answers `subcategories`: send a `subcategories[].category` as `category`.
2. **Read a product.** `/product` with `slug` set to an item's `slug` (e.g. `canakit-raspberry-pi-5-starter-kit-turbine-black`, `raspberry-pi-5-8gb`) or `url` set to its `url`, for each option's price, SKU and orderable flag. Tiles with `price` null are most often kits with several options: the product answer gives each option's price.
3. **Canada.** Add `country` `ca` to `/product` for the same page in CAD, the store's own Canadian prices. A category answers in USD only.
4. **Sibling pages.** `option_groups[].values[].slug` and `variants[].slug` (where the store links an option's own page) are slugs for the next `/product` call.
5. **Answer.** Quote the price as shown on canakit.com, in USD or CAD and before tax and shipping; give each option's own price from `variants`; give `orderable` and `stock_label` as shown at that moment; add the `fetched_at` time.

## Parameters

### Category (`/category`)

| Parameter | Description |
|---|---|
| `category` | Required. A category path as the store's links name it, e.g. `raspberry-pi-5`, `raspberry-pi/pi-pico`, `raspberry-pi/pi-4-kits`, `raspberry-pi/pi-500`, `arduino/boards`, `arduino/arduino-kits`, `accessories/cables`, `accessories/breadboards` or `electronic-kits/color-organs`; `raspberry-pi`, `arduino`, `electronic-kits`, `accessories` or `categories` list subcategories. Or a CanaKit category link such as `https://www.canakit.com/raspberry-pi-5`, without a query. `subcategories[].category` gives the paths below a category |
| `country` | `us` only (the default): category prices are in USD. Can be left out |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `slug` | The product page name as `items[].slug` gives it (the link without `https://www.canakit.com/` and `.html`), e.g. `raspberry-pi-5-8gb` or `canakit-raspberry-pi-5-starter-kit-turbine-black`. Send one of `slug` or `url` |
| `url` | A CanaKit product link as `items[].url` gives it, e.g. `https://www.canakit.com/raspberry-pi-5-8gb.html` |
| `country` | `us` (the default, prices in USD) or `ca` (prices in CAD, as canakit.com shows them for Canada) |

Send every value as a string.

## Examples

All captured on 2026-12-13 on canakit.com. Some rows and some fields are left out.

### Category

`/category` with `{"category": "raspberry-pi-5"}`: `name` "Raspberry Pi 5", `count` 41 (the whole category in one answer, 16 tiles without a price, 9 with a "From" price), `subcategories` empty, `breadcrumb` Catalog > Raspberry Pi 5. Four rows, as shown on canakit.com (USD):

```json
[
  {
    "slug": "canakit-raspberry-pi-5-starter-kit-turbine-black",
    "name": "CanaKit Raspberry Pi 5 Starter Kit - Turbine Black",
    "url": "https://www.canakit.com/canakit-raspberry-pi-5-starter-kit-turbine-black.html",
    "price": null,
    "price_is_from": false,
    "badge": "BEST SELLER"
  },
  {
    "slug": "raspberry-pi-ai-camera",
    "name": "Raspberry Pi AI Camera",
    "url": "https://www.canakit.com/raspberry-pi-ai-camera.html",
    "price": 75.95,
    "price_is_from": false,
    "badge": "NEW"
  },
  {
    "slug": "raspberry-pi-5-1gb",
    "name": "Raspberry Pi 5 1GB",
    "url": "https://www.canakit.com/raspberry-pi-5-1gb.html",
    "price": 45,
    "price_is_from": true,
    "badge": null
  },
  {
    "slug": "raspberry-pi-5-8gb",
    "name": "Raspberry Pi 5 8GB",
    "url": "https://www.canakit.com/raspberry-pi-5-8gb.html",
    "price": 175,
    "price_is_from": true,
    "badge": null
  }
]
```

Report it as "CanaKit's Raspberry Pi 5 category lists 41 products in the store's own order. The Raspberry Pi 5 1GB shows from 45 USD and the 8GB from 175 USD; the Raspberry Pi AI Camera shows 75.95 USD, badged NEW; the CanaKit Raspberry Pi 5 Starter Kit - Turbine Black, badged BEST SELLER, shows no price on its tile (its options are priced on its own page), as shown on canakit.com before tax and shipping".

A parent category answers subcategories instead of products: `/category` with `{"category": "electronic-kits"}` gave `name` "Kits & Modules", `count` 0 and 16 `subcategories`, e.g. `{"name": "Color Organs", "category": "electronic-kits/color-organs", "url": "https://www.canakit.com/electronic-kits/color-organs"}`.

### Product

`/product` with `{"slug": "canakit-raspberry-pi-5-starter-kit-turbine-black"}` (related items shortened; 8 on the captured page):

```json
{
  "store": "CanaKit",
  "country": "us",
  "currency": "USD",
  "site": "www.canakit.com",
  "slug": "canakit-raspberry-pi-5-starter-kit-turbine-black",
  "name": "CanaKit Raspberry Pi 5 Starter Kit - Turbine Black",
  "url": "https://www.canakit.com/canakit-raspberry-pi-5-starter-kit-turbine-black.html",
  "brand": "CanaKit",
  "sku": null,
  "price": 149.95,
  "stock_label": null,
  "orderable": true,
  "option_groups": [],
  "variants": [
    {"name": "Pi 5 1GB Starter Kit - Black", "sku": "PI5-1GB-STR128-C4-BLK", "slug": null, "url": null, "price": 149.95, "orderable": true, "stock_label": null},
    {"name": "Pi 5 2GB Starter Kit - Black", "sku": "PI5-2GB-STR128-C4-BLK", "slug": null, "url": null, "price": 169.95, "orderable": true, "stock_label": null},
    {"name": "Pi 5 4GB Starter Kit - Black", "sku": "PI5-4GB-STR128-C4-BLK", "slug": null, "url": null, "price": 204.95, "orderable": true, "stock_label": null},
    {"name": "Pi 5 8GB Starter Kit - Black", "sku": "PI5-8GB-STR128-C4-BLK", "slug": null, "url": null, "price": 269.95, "orderable": true, "stock_label": null},
    {"name": "Pi 5 16GB Starter Kit - Black", "sku": "PI5-16GB-STR128-C4-BLK", "slug": null, "url": null, "price": 479.95, "orderable": true, "stock_label": null}
  ],
  "features": [
    "Raspberry Pi 5",
    "Quad-Core Arm Cortex-A76 processor at 2.4GHz",
    "SanDisk or Samsung 128GB MicroSD Card pre-loaded with Raspberry Pi OS",
    "CanaKit Turbine Case for the Pi 5",
    "CanaKit MEGA Heat Sink for the Pi 5",
    "CanaKit Low-Noise PWM Fan for the Pi 5",
    "CanaKit USB-C PD Power Supply (Black or White)",
    "Set of 2 Micro HDMI to HDMI Cables (6-foot each)"
  ],
  "breadcrumb": [
    {"name": "Catalog", "category": "categories", "url": "https://www.canakit.com/categories"},
    {"name": "Raspberry Pi 5", "category": "raspberry-pi-5", "url": "https://www.canakit.com/raspberry-pi-5"}
  ],
  "related": [
    {"slug": "canakit-usb-c-pd-piswitch-for-raspberry-pi-5", "name": "CanaKit USB-C PD PiSwitch for Raspberry Pi 5", "url": "https://www.canakit.com/canakit-usb-c-pd-piswitch-for-raspberry-pi-5.html", "price": 12.95, "price_is_from": false, "badge": null}
  ]
}
```

Report it as "The CanaKit Raspberry Pi 5 Starter Kit - Turbine Black lists 5 options on canakit.com: 1GB 149.95 USD, 2GB 169.95 USD, 4GB 204.95 USD, 8GB 269.95 USD and 16GB 479.95 USD (SKU PI5-16GB-STR128-C4-BLK), all with an order button shown, as shown before tax and shipping". `price` is the option listed at the top (1GB).

A page with an option selector: `/product` with `{"slug": "raspberry-pi-5-16gb"}` read `brand` "Raspberry Pi", `price` 385, `stock_label` "In Stock", `orderable` true, and:

```json
{
  "option_groups": [
    {"name": "Select Memory Size", "values": [
      {"name": "1GB", "slug": "raspberry-pi-5-1gb", "url": "https://www.canakit.com/raspberry-pi-5-1gb.html", "selected": false},
      {"name": "8GB", "slug": "raspberry-pi-5-8gb", "url": "https://www.canakit.com/raspberry-pi-5-8gb.html", "selected": false},
      {"name": "16GB", "slug": "raspberry-pi-5-16gb", "url": "https://www.canakit.com/raspberry-pi-5-16gb.html", "selected": true}
    ]}
  ],
  "variants": [
    {"name": "Pi 5 16GB Board Only", "sku": "PI5-16GB", "slug": null, "url": null, "price": 385, "orderable": true, "stock_label": null},
    {"name": "CanaKit Starter Kit (128GB / Turbine Black)", "sku": "PI5-16GB-STR128-C4-BLK-1", "slug": "canakit-raspberry-pi-5-16gb-starter-kit-turbine-black", "url": "https://www.canakit.com/canakit-raspberry-pi-5-16gb-starter-kit-turbine-black.html", "price": 479.95, "orderable": true, "stock_label": null}
  ]
}
```

(2GB and 4GB values and two more options left out.) In CAD: `/product` with `{"slug": "canakit-raspberry-pi-5-turbine-case-black", "country": "ca"}` read `currency` "CAD", `sku` "RSP-CASE4-PI5-BLK", `price` 19.95, `stock_label` "In Stock", `orderable` true; the US category showed the same case at 14.95 USD. Canadian answers keep the store's own wording (the breadcrumb reads "Catalogue").

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def canakit(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/canakit/{endpoint}", headers=HEADERS, json=body, timeout=30)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. A whole category in the store's order (1 credit; usually 1 to 5 s, allow 30 s)
c = canakit("category", {"category": "raspberry-pi-5"})["data"]
print(c["name"], c["count"], [s["category"] for s in c["subcategories"]])
for i in c["items"][:5]:
    print(i["slug"], i["price"], i["price_is_from"], i["badge"])

# 2. One product: every option with its own price (1 credit)
p = canakit("product", {"slug": c["items"][0]["slug"]})["data"]
print(p["name"], p["brand"], p["price"], p["stock_label"], p["orderable"])
for v in p["variants"]:
    print(v["sku"], v["name"], v["price"], v["orderable"], v["stock_label"])

# 3. The same product in CAD (1 credit)
ca = canakit("product", {"slug": p["slug"], "country": "ca"})["data"]
print(ca["currency"], ca["price"], [(v["sku"], v["price"]) for v in ca["variants"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("CanaKit"), `country` ("us" or "ca"), `currency` ("USD" or "CAD"), `site` ("www.canakit.com") and `notes` that restate the limits.

- **category** - `store`, `country`, `currency`, `site`, `category`, `name`, `url`, `count`, `items` [{`slug`, `name`, `url`, `price`, `price_is_from`, `badge`}], `subcategories` [{`name`, `category`, `url`}], `breadcrumb` [{`name`, `category`, `url`}], `notes`.
- **product** - `store`, `country`, `currency`, `site`, `slug`, `name`, `url`, `brand`, `sku`, `price`, `stock_label`, `orderable`, `option_groups` [{`name`, `values` [{`name`, `slug`, `url`, `selected`}]}], `variants` [{`name`, `sku`, `slug`, `url`, `price`, `orderable`, `stock_label`}], `features`, `breadcrumb` [{`name`, `category`, `url`}], `related` [{`slug`, `name`, `url`, `price`, `price_is_from`, `badge`}], `notes`.

Prices are numbers in the answer's `currency`, before tax and shipping. `price_is_from` is true where the store shows a starting price ("From"); `price` is null where a tile shows none. `badge` is the store's own tile label as shown. On a product, `price` is the item's price, or on a page listing several options the price of the option listed at the top; each option's own price is in `variants`. `sku` is the page's own SKU line where it shows one (single items); on a page listing options it is most often null and each option carries its own. `orderable` is true where the store shows an order button; a variant's `stock_label` is the store's label where it shows one instead (e.g. Sold Out). `stock_label` on the product is the store's own banner (e.g. In Stock) where the page shows one, else null: stock counts are not shown by the store. `option_groups` is the store's option selector linking sibling product pages, the current one `selected`. `features` are the bullet features as listed; `related` are the store's related item tiles. A product listed without a price or an order option answers with a note saying so. Ratings, review texts, descriptions and images are not returned.

## Guardrails

- Name the store "CanaKit" and give every price in the answer's currency (USD, or CAD for `country` `ca`), before tax and shipping. Never call this an official CanaKit or Raspberry Pi API, and never suggest that either is involved: Scavio is not affiliated with, endorsed by or sponsored by CanaKit or Raspberry Pi.
- Prices: quote `price` and each option's price "as shown on canakit.com" at the `fetched_at` time. Never compute a saving, a difference or a total, never convert between USD and CAD, and never present a "From" price as the price of every option.
- Stock: quote `orderable` and `stock_label` as the store shows them at the `fetched_at` time ("an order button is shown", "Sold Out as shown"). Never give a unit count, and never predict when an option will be orderable again.
- Use: keep every use descriptive - answering the user's own question about a product, its options and their prices at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an option to come back or a price to change. Scavio does not store CanaKit data: each call fetches the public page at the moment the request asks for it, with no response cache. CanaKit's own site policies apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name, slug and SKU; do not republish feature lists at length.
- Read-only: this skill never signs in and never orders anything.
- Never fabricate prices, SKUs, options, badges, stock labels or counts. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("CanaKit is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("CanaKit is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a category the store does not have (`CanaKit has no category ... now.`) or a product it does not list (`CanaKit has no product ... now.`). Take category paths, slugs and links from a previous answer rather than guessing them.
- A category with no products now answers `count` 0 with a note, and is charged.
- `400` means a missing or invalid parameter, and it is not charged: a `category` that is not a category path or a CanaKit category link (a product link or page sent as `category` is refused with a pointer to `/product`; a category link with a query is refused); `country` `ca` on `/category` (CAD is offered on `/product` only); a `country` other than `us` or `ca`; no `slug` or `url`, both of them, or a value that is not a CanaKit product page.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=canakit-api).
- Allow a client timeout of 30 s on both endpoints before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; these calls allow 30 s
const { data: pi5 } = await scavio.canakit.category({ category: "raspberry-pi-5" });
const { data: arduino } = await scavio.canakit.category({ category: "arduino/boards" });
const { data: kit } = await scavio.canakit.product({ slug: "canakit-raspberry-pi-5-starter-kit-turbine-black" });
const { data: kitCad } = await scavio.canakit.product({ slug: "canakit-raspberry-pi-5-starter-kit-turbine-black", country: "ca" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.canakit.category(...)` and `client.canakit.product(...)`, with the same parameter names as keyword arguments: `client.canakit.category("raspberry-pi-5")`, `client.canakit.category("arduino/boards")`, `client.canakit.product("raspberry-pi-5-8gb")`, `client.canakit.product("raspberry-pi-5-8gb", country="ca")` or `client.canakit.product(url="https://www.canakit.com/raspberry-pi-5-8gb.html")`. Both SDKs allow 30 s on these calls.

## MCP

The Scavio MCP server exposes the two endpoints as tools: `get_canakit_category` and `get_canakit_product`. CanaKit is opt-in: add `canakit` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 30 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,canakit"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [category](https://scavio.dev/docs/canakit-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=canakit-api), [product](https://scavio.dev/docs/canakit-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=canakit-api). Platform page: [scavio.dev/canakit-api](https://scavio.dev/canakit-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=canakit-api).
