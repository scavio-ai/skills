---
name: lg-com-api
description: LG API for LG's own US online shop (www.lg.com/us; TVs, monitors, laptops, home appliances such as refrigerators, washers, dryers, dishwashers and air conditioners, audio and smart home; the US shop only, USD) - what an LG TV, appliance, monitor or laptop costs today as shown by LG, the price it asks now with the MSRP figure and the discount it shows, whether LG sells it online itself, another seller on its site does or LG points to retailers, LG's own stock code (shown without a ZIP code) with its backorder and in-transit flags, and for one product the model's other sizes or colors with their own prices and in-stock flags, the add-on services LG offers with it by type (extended protection, installation, haul-away, TV setup) with their prices, the outlet price when shown, the items inside a set or bundle, key features, specs and the rating with its review count (on 2026-12-12 the LG 48 inch Class C6 OLED evo 4K TV, OLED48C6PUA, read 1,199.99 USD, in stock, with the label Black Friday Price, in 6 sizes from 42 to 83 inches at 1,099.99 to 3,499.99, extended protection from 99.99 for one year, 4.64 stars from 765 reviews; the monitors listing showed its first 48 items, the first the 39 inch UltraGear evo GX9 OLED gaming monitor at 1,599.99 USD). One listing by path or link with its first 48 items in LG's own order (name, SKU, price, availability) and its sub-listings; LG's main menu with every listing path. 3 endpoints, 1 credit each; usually 2 to 11 s, allow 60 s. No keyword search, listing paging, sorts or filters, review texts, store or ZIP stock, or other countries.
version: 1.0.0
tags: lg, lg-com, lg-com-api, lg-api, lg-electronics, lg-us, lg-tv, lg-tv-prices, lg-oled, lg-oled-tv, lg-qned, lg-monitors, lg-ultragear, lg-ultrafine, lg-ultrawide, lg-gram, lg-laptops, lg-appliances, lg-refrigerators, lg-washers, lg-dryers, lg-dishwashers, lg-air-conditioners, lg-soundbars, lg-prices, lg-product-data, lg-specs, lg-stock, oled-tv, 4k-tv, tvs, monitors, gaming-monitors, laptops, home-appliances, refrigerators, washers, dryers, dishwashers, soundbars, product-specs, category-listing, product-data, electronics, appliances, ecommerce, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/lg-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=lg-com-api

---

# LG.com API - LG TV, Appliance, Monitor and Laptop Prices, Stock Status, Specs

Read LG's own US online shop (www.lg.com/us): TVs, monitors, laptops, home appliances (refrigerators, washers and dryers, cooking, dishwashers, vacuums, air care, air conditioning), audio and smart home. One product in full, one listing with its first 48 items, and LG's main menu. All three endpoints return structured JSON and cost 1 credit each.

**One market: the US shop, in USD.** There is no `country` parameter. Every answer carries `store` "LG", `country` `us` and `currency` `USD`. LG's shops for other countries are not offered, and a link to one is refused.

LG and its marks are trademarks of their owner. Scavio is not affiliated with or endorsed by LG Electronics; this skill reads the public pages of its US shop on request.

**The job this skill is for: what an LG TV, appliance, monitor or laptop costs today on LG's own US shop, the MSRP figure and discount LG shows beside it, whether LG sells it online or points to retailers, LG's own stock code, the model's other sizes or colors with their prices, and the add-on services LG offers with it.** `/product` carries `sku`, `name`, `upc`, `price`, `msrp`, `discount`, `price_shown`, `buy_online`, `retailers_only`, `sold_by`, `stock_status`, `backorder`, `in_transit`, `store_pickup`, `promotions`, `rating`, `review_count`, `options`, `services`, `open_box`, `package_items`, `key_features` and `specs`. Listing items carry `position`, `sku`, `name`, `brand`, `path`, `price` and `availability`.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 11 s; allow 60 s.** Set that client timeout.
- **No keyword search.** LG's search is not offered. Find products by browsing: read the menu with `/categories`, list one listing with `/category`, then read a product with `/product`. A product is read by its path or link, not by a bare SKU.
- **The first 48 items of a listing, in LG's own order.** `/category` returns the listing's first 48 items. LG gives no total, and its listings take no page, sort or filter here. Narrow down with the listing's `subcategories`.
- **Prices as shown, in USD.** `price` is what LG asks now; `msrp` is LG's MSRP figure as its product data carries it and `discount` the amount and text LG shows next to a lower price. Where LG shows no price (a model it points to retailers for) `price` is null and `retailers_only` is true. `promotions` are LG's own labels and offer texts and never change a price. Member-only prices are never returned as a price. Savings are never computed.
- **LG's own stock code, without a ZIP code.** `stock_status` is LG's own code for its US shop (`in_stock`, `out_of_stock`, `backorder`, `pre_order`, `coming_soon`, `discontinued`, `low_stock`) as the product page shows it without a ZIP code; LG says availability can vary by ZIP code. A listing's `availability` is its own summary and can differ from the product page: read `/product` for stock. There is no store or ZIP stock and no unit count.

Not available: keyword search, search suggestions, listing paging, sorts and filters, offer and collection pages, review texts (the rating and review count only), store or ZIP-code stock, lookup by SKU alone, LG's shops in other countries, price history and orders.

Why this skill: no account or sign-in is needed. It reads the public pages of LG's US shop on request and returns them as structured JSON.

See also: `best-buy-product-data` for Best Buy, `lenovo-api` for Lenovo, `dyson-api` for Dyson, `home-depot-product-data` for The Home Depot and `lowes-product-data` for Lowe's. Compare prices only with each answer's date.

## When to trigger

Use this skill when the user asks to:
- Read one LG product on LG's US shop: the price LG asks now, the MSRP figure and discount it shows, LG's labels, whether LG sells it online or points to retailers, LG's stock code, rating and review count, key features and specs
- See the other sizes or colors of an LG model (e.g. every screen size of an OLED TV) with their own prices and in-stock flags
- See the add-on services LG offers with a product (extended protection plans, installation, haul-away, TV setup) and their prices, or the items inside an LG set or bundle
- List one LG listing (e.g. monitors, laptops, OLED TVs, refrigerators, washers) with its first 48 items in LG's order and their prices
- Read LG's main menu to find the path of a listing

Do not use it for keyword search, store or ZIP-code stock, review texts, LG's shops in other countries, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=lg-com-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=lg-com-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every LG call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Usually 2 to 11 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/lg/product` | One product by its path or link: name, SKU, UPC, the price asked now with the MSRP figure and discount as shown, whether LG sells it online or points to retailers, LG's own stock code with its backorder and in-transit flags, LG or another seller on its site, the model's other sizes or colors with their prices, the add-on services LG offers with it and their prices, the outlet price when shown, the items inside a set, rating and review count, key features, specs and images | 1 |
| `POST /api/v1/lg/category` | One listing by its path or link (e.g. monitors, laptops, oled-tvs, refrigerators, washers): its first 48 items in LG's own order with name, SKU, brand, price as shown and availability, its sub-listings and breadcrumbs | 1 |
| `POST /api/v1/lg/categories` | LG's main menu for its US shop: sections (Appliances, TV & Audio, Monitors & Laptops, Smart Home), their groups and every listing with the path to send to category | 1 |

## Workflow

1. **Find the listing.** `/categories` with an empty body. Each group and each of its `children` has a `path` (e.g. `monitors`, `oled-tvs`, `french-door-refrigerators`); a group with `path` null has no listing of its own.
2. **List it.** `/category` with that `path` (or a listing `url`). Read the first 48 items; to go narrower, send one of its `subcategories[].path`.
3. **Read a product.** `/product` with `items[].path` of a listing (e.g. `monitors/lg-39gx950b-b-gaming-monitor`), `options[].path` of a product answer for another size or color, or a product `url` of www.lg.com/us.
4. **Answer.** Quote prices as LG shows them in USD, the stock code as LG's own code shown without a ZIP code, and the `fetched_at` time.

## Parameters

### Product (`/product`)

| Parameter | Description |
|---|---|
| `path` | A product path as category gives it (`items[].path`, or `options[].path` and `package_items[].path` of a product answer): the part of the link after `/us/`, two parts, e.g. `tvs/lg-oled48c6pua-oled-4k-tv`. Letters, digits, dots, underscores and dashes. Send `path` or `url`, not both |
| `url` | Or a product link of LG's US shop, e.g. `https://www.lg.com/us/monitors/lg-39gx950b-b-gaming-monitor`. Its query part is not applied |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `path` | A listing path as categories gives it (`categories[].groups[].path`, `children[].path`) or `subcategories[].path` of a listing answer: one part, e.g. `monitors`, `laptops`, `oled-tvs`, `refrigerators`, `washers`. Send `path` or `url`, not both |
| `url` | Or a listing link of LG's US shop, e.g. `https://www.lg.com/us/refrigerators`. Its query part (filters, sort, page) is not applied |

### Categories (`/categories`)

No parameters: send an empty JSON body `{}`.

## Examples

All captured on 2026-12-12 on LG's US shop (www.lg.com/us, USD).

### Product

`/product` with `{"path": "tvs/lg-oled48c6pua-oled-4k-tv"}` (links, images, breadcrumbs, the short name, LG's member and rewards texts, key features, specs and notes left out; two of six sizes and one of three services shown, its title and subtitle left out):

```json
{
  "store": "LG",
  "country": "us",
  "currency": "USD",
  "requested": "tvs/lg-oled48c6pua-oled-4k-tv",
  "sku": "OLED48C6PUA",
  "name": "48 Inch Class LG OLED evo AI C6 4K Smart TV 2026",
  "brand": "LG",
  "sold_by": "LG",
  "upc": "195174144428",
  "path": "tvs/lg-oled48c6pua-oled-4k-tv",
  "category": "TVs",
  "price": 1199.99,
  "price_text": "$1,199.99",
  "msrp": null,
  "discount": null,
  "price_shown": true,
  "buy_online": true,
  "retailers_only": false,
  "stock_status": "in_stock",
  "stock_message": null,
  "inventory_type": "warehouse",
  "backorder": false,
  "in_transit": false,
  "store_pickup": true,
  "model_status": "ACTIVE",
  "member_pricing": false,
  "promotions": ["Black Friday Price"],
  "rating": 4.64,
  "review_count": 765,
  "variant": { "type": "size", "value": "48\"" },
  "options": [
    { "sku": "OLED83C6HUP", "label": "83\"", "name": "83 Inch Class LG OLED evo AI C6H 4K Smart TV 2026", "path": "tvs/lg-oled83c6hup-oled-4k-tv", "price": 3499.99, "price_text": "$3,499.99", "msrp": null, "discount": null, "in_stock": false, "selected": false },
    { "sku": "OLED42C6PUA", "label": "42\"", "name": "42 Inch Class LG OLED evo AI C6 4K Smart TV 2026", "path": "tvs/lg-oled42c6pua-oled-4k-tv", "price": 1099.99, "price_text": "$1,099.99", "msrp": null, "discount": null, "in_stock": true, "selected": false }
  ],
  "services": [
    {
      "type": "extended_protection",
      "options": [
        { "name": "1-Year Additional Protection", "price": 99.99, "price_text": "$99.99", "msrp": 99.99, "discount": null, "term_months": 12, "available": null, "parts": [] },
        { "name": "2-Year Additional Protection", "price": 129.99, "price_text": "$129.99", "msrp": 129.99, "discount": null, "term_months": 24, "available": null, "parts": [] },
        { "name": "3-Year Additional Protection", "price": 149.99, "price_text": "$149.99", "msrp": 149.99, "discount": null, "term_months": 36, "available": null, "parts": [] }
      ]
    }
  ],
  "open_box": null,
  "package_items": []
}
```

Report it as "48 Inch Class LG OLED evo AI C6 4K Smart TV 2026 (OLED48C6PUA, LG's US shop): 1,199.99 USD as shown by LG, sold by LG online, LG's stock code in stock (shown without a ZIP code; LG says it can vary by ZIP code), with LG's label Black Friday Price; 6 sizes from 42 inches at 1,099.99 to 83 inches at 3,499.99, the 83 inch size not in stock; extended protection offered at 99.99 for one year, 129.99 for two and 149.99 for three; 4.64 stars from 765 reviews". The answer also carries 8 key features and 11 spec groups with 91 rows, e.g. Display Resolution 4K Ultra HD (3,840 x 2,160) and Refresh Rate 120Hz Native (VRR 165Hz).

### Category

`/category` with `{"path": "monitors"}`: `name` "Monitors", `count` 48 (LG gives no total) and 7 `subcategories` (UltraGear OLED Gaming Monitors, UltraGear evo Gaming Monitors, UltraGear Gaming Monitors, UltraWide Widescreen Monitors, UltraFine 5K / 4K UHD Monitors, Smart Monitors with webOS, FHD & QHD Monitors). The first item (link and image left out):

```json
{
  "position": 1,
  "sku": "39GX950B-B",
  "name": "39 Inch UltraGear™ evo GX9, World's First 39\" 5K2K OLED Gaming Monitor",
  "brand": "LG",
  "path": "monitors/lg-39gx950b-b-gaming-monitor",
  "price": 1599.99,
  "availability": "in_stock",
  "condition": "new_condition"
}
```

Report it as "LG Monitors (LG's US shop), the first 48 items in LG's order: the first is the 39 inch UltraGear evo GX9 OLED gaming monitor (39GX950B-B) at 1,599.99 USD as shown by LG". The name is LG's own product name, quoted as shown. For its stock, read the product with its `path`.

### Categories

`/categories` with `{}`: `count` 77 listing links under 4 sections - Appliances (Laundry, Refrigerators, Cooking, Dishwashers, Vacuums, Air Care, Air Conditioning & Heating), TV & Audio (TVs, Lifestyle Screens, Projectors, Sound Suite, Soundbars, Speakers, Earbuds), Monitors & Laptops (Monitors, Laptops) and Smart Home. One group, children shortened:

```json
{
  "name": "Laptops",
  "path": "laptops",
  "url": "https://www.lg.com/us/laptops",
  "children": [
    { "name": "gram Pro", "path": "lg-gram-pro-laptops", "url": "https://www.lg.com/us/lg-gram-pro-laptops", "group": null },
    { "name": "gram", "path": "lg-gram-notebook-laptops", "url": "https://www.lg.com/us/lg-gram-notebook-laptops", "group": null }
  ]
}
```

A product path or a listing path LG does not have is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def lg(endpoint, body):
    # usually 2 to 11 s; allow 60 s
    r = requests.post(f"{BASE}/api/v1/lg/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the shop is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. LG's main menu (1 credit)
menu = lg("categories", {})["data"]
for section in menu["categories"]:
    for g in section["groups"]:
        print(section["name"], g["name"], g["path"], [c["path"] for c in g["children"]])

# 2. One listing, its first 48 items (1 credit)
cat = lg("category", {"path": "monitors"})["data"]
print(cat["name"], cat["count"], [s["path"] for s in cat["subcategories"]])
for i in cat["items"]:
    print(i["position"], i["sku"], i["name"], i["price"], i["availability"])

# 3. One product with its sizes and services (1 credit)
p = lg("product", {"path": "tvs/lg-oled48c6pua-oled-4k-tv"})["data"]
print(p["sku"], p["price"], p["msrp"], p["stock_status"], p["retailers_only"], p["rating"], p["review_count"])
for o in p["options"]:
    print(o["label"], o["price"], o["in_stock"])
for s in p["services"]:
    print(s["type"], [(x["name"], x["price"]) for x in s["options"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store`, `country`, `currency` and `notes` that restate the limits.

- **product** - `store`, `country`, `currency`, `requested`, `sku`, `name`, `short_name`, `brand`, `sold_by`, `upc`, `url`, `path`, `category`, `breadcrumbs` [{`name`, `path`, `url`}], `price`, `price_text`, `msrp`, `discount`, `price_shown`, `buy_online`, `retailers_only`, `stock_status`, `stock_message`, `inventory_type`, `backorder`, `in_transit`, `store_pickup`, `model_status`, `member_pricing`, `member_pricing_note`, `rewards_note`, `promotions`, `rating`, `review_count`, `variant` {`type`, `value`}, `options` [{`sku`, `label`, `name`, `url`, `path`, `price`, `price_text`, `msrp`, `discount`, `in_stock`, `selected`}], `services` [{`type`, `title`, `subtitle`, `options` [{`name`, `price`, `price_text`, `msrp`, `discount`, `term_months`, `available`, `parts`}]}], `open_box` {`label`, `price`, `price_text`, `msrp`, `note`} or null, `package_items` [{`sku`, `name`, `url`, `path`, `price`, `price_text`, `msrp`, `discount`, `rating`, `review_count`, `promotions`}], `key_features`, `specs` [{`group`, `items` [{`name`, `value`}]}], `images`, `notes`.
- **category** - `store`, `country`, `currency`, `requested`, `id`, `name`, `count`, `items` [{`position`, `sku`, `name`, `brand`, `url`, `path`, `price`, `availability`, `condition`, `image`}], `subcategories` [{`name`, `path`, `url`}], `breadcrumbs`, `notes`.
- **categories** - `store`, `country`, `currency`, `count`, `categories` [{`name`, `groups` [{`name`, `path`, `url`, `children` [{`name`, `path`, `url`, `group`}]}]}], `notes`. `count` is the number of listing links; `group` is the title of the menu column a link sits in (e.g. Shop by Washer Type), or null.

Prices are numbers in USD, with `price_text` as LG writes them (e.g. `$1,199.99`, or `FREE` for a service at 0). `discount` is {`amount`, `text`} as LG shows it next to a lower price, else null; `msrp` is returned as LG's product data carries it, even where it is below the price, and is never used to compute a saving. `price_shown` false and `retailers_only` true mean LG shows no price for the model and points shoppers to retailers. `sold_by` is `LG` for items LG sells itself and `marketplace_seller` for items from other sellers on LG's site (then `brand` is the item's brand; LG shows no seller name). `services[].type` is one of `extended_protection`, `installation`, `haul_away`, `move_rooms`, `tv_setup`, `laundry_credit`, `membership` or `other`; an installation's price can be split into `parts`. `open_box` is LG's outlet price when the page shows one. `package_items` are the products inside a package or set (e.g. a laundry set) with their own prices. A listing item's `availability` and `condition` are the listing's own summary (e.g. `in_stock`, `new_condition`); the listing carries no MSRP or discount.

## Guardrails

- Name the shop on first mention, e.g. "LG (lg.com, US shop)", and give every price in USD. Never call this an official LG API, and never suggest that LG Electronics is involved: Scavio is not affiliated with or endorsed by LG Electronics.
- Prices: every price is "as shown by LG" at the `fetched_at` time. Quote `msrp`, `discount` and `promotions` only as LG shows them; never compute a saving, never call a price the lowest, and never present `member_pricing_note` or `rewards_note` as a price.
- Stock: quote `stock_status` as LG's own stock code at that moment, shown without a ZIP code, and say that LG notes availability can vary by ZIP code. Never present it as a unit count or as store stock, and never predict when a product will be in stock.
- Use: keep every use descriptive - answering the user's own question about a product, its price, its sizes, its services or a listing at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for a product or a price. Scavio does not store LG data: each call fetches the public page at the moment the request asks for it, with no response cache. LG's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the paths and links in an answer are there for the next call. Refer to products by name and SKU; do not link to LG pages, and do not republish images, feature texts or specs at length.
- Read-only: this skill never signs in, never adds to a cart, never reserves and never orders anything.
- Never fabricate prices, SKUs, paths, stock codes, ratings, service prices or listing items. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("LG is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("LG is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a product page LG does not have (`LG has no product page ... in its US shop (take path from category or a product link of www.lg.com/us).`) or a listing it does not have (`LG has no product listing at ... in its US shop (paths come from categories or subcategories; offer and content pages have no product listing).`). Take paths from a previous answer rather than guessing them.
- `400` means a missing or invalid parameter, and it is not charged: neither or both of `path` and `url`; a `path` that is not a plain path (a link, `?`, `#`, `%` or spaces: send a link as `url`); a product path that does not have two parts or a listing path that does not have one; a bare SKU; a search, support, cart, account, promotion, collection or other service page; a `url` that is not on www.lg.com, or a link of LG's shop in another country.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=lg-com-api).
- Allow a client timeout of 60 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.125.0
npm install scavio@0.126.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: menu } = await scavio.lg.categories({});
const { data: list } = await scavio.lg.category({ path: "monitors" });
const { data: product } = await scavio.lg.product({ path: "tvs/lg-oled48c6pua-oled-4k-tv" });
const { data: byLink } = await scavio.lg.product({ url: "https://www.lg.com/us/monitors/lg-39gx950b-b-gaming-monitor" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.lg.product(...)`, `client.lg.category(...)` and `client.lg.categories()`, with the same parameter names as keyword arguments: `client.lg.product(path="tvs/lg-oled48c6pua-oled-4k-tv")`, `client.lg.category(path="refrigerators")`, `client.lg.categories()`. Allow 60 s.

## MCP

The Scavio MCP server exposes the three endpoints as tools: `get_lg_product`, `get_lg_category` and `get_lg_categories`. LG is opt-in: add `lg` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,lg"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [product](https://scavio.dev/docs/lg-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=lg-com-api), [category](https://scavio.dev/docs/lg-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=lg-com-api), [categories](https://scavio.dev/docs/lg-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=lg-com-api). Platform page: [scavio.dev/lg-api](https://scavio.dev/lg-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=lg-com-api).
