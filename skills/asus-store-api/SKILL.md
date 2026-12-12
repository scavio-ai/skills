---
name: asus-store-api
description: ASUS Store API for ASUS's own online store in five markets (laptops, displays and desktops, handhelds, motherboards and components, networking, accessories; the US in USD, Canada in CAD, the UK in GBP, Australia in AUD and Germany in EUR, each its own store with its own prices and text) - what an ASUS or ROG laptop, monitor, desktop, handheld or component costs today as shown by ASUS, the price it asks now and, when ASUS shows one, the higher regular price with the site's own discount wording, a starting-at flag, the store's own stock state (in stock, out of stock, pre-order, choose options), the card's New and Deal flags, colors and spec bullets, and for one store product its SKU, brand, price, regular price, stock state and, for configurable products, the options and every configuration with its SKU, price, regular price and whether the store offers it now (on 2026-12-12 the US store's Laptops - For Gaming listing counted 29 items over 3 pages, the newest first, the ASUS TUF Gaming F16 (2026) at 2,399.99 USD in stock, and the ROG Strix SCAR 18 (2026) listed three times, once per configuration, at 4,299.99, 4,999.99 and 5,299.99 USD, the last two out of stock; that TUF Gaming F16, SKU 90NR0K11-M000Y0, read 2,399.99 USD in stock as a single configuration). One category or subcategory, 12 items a page, pages 1 to 5, in the store's default order or by price (not in the UK), with the store's total, the subcategories with counts and the store's categories; one store product by its link. 2 endpoints, 1 credit each; product usually 3 to 12 s, allow 60 s; category usually 12 to 40 s, allow 180 s. No keyword search, most-popular or rating sorts, filters, reviews or ratings, pages past 5, other countries or ordering.
version: 1.0.0
tags: asus, asus-api, asus-store, asus-store-api, asus-eshop, asus-laptops, asus-gaming-laptops, asus-rog, rog-laptops, rog-strix, rog-zephyrus, asus-tuf-gaming, asus-zenbook, asus-vivobook, asus-monitors, asus-desktops, asus-handhelds, asus-motherboards, asus-components, asus-networking, asus-accessories, asus-prices, asus-configurations, asus-sku, laptops, gaming-laptops, monitors, desktops, handhelds, motherboards, graphics-cards, routers, computer-hardware, electronics, category-listing, product-data, configurations, stock-status, ecommerce, usd, cad, gbp, aud, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/asus-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=asus-store-api

---

# ASUS Store API - Laptop, Gaming Laptop and Monitor Prices, Configurations, Stock Status

Read ASUS's own online store: laptops, displays and desktops, handhelds, motherboards and components, networking and accessories. One category or subcategory listing and one store product in full. Both endpoints return structured JSON and cost 1 credit each.

**Five markets, each its own store.** `country` picks the store, and with it the currency and the language of names and specs; each store has its own prices and text:

| `country` | Store | Currency | Language |
|---|---|---|---|
| `us` (default) | United States | USD | English |
| `ca` | Canada | CAD | English |
| `gb` (`uk` is accepted) | United Kingdom | GBP | English |
| `au` | Australia | AUD | English |
| `de` | Germany | EUR | German |

ASUS and ROG are trademarks of their owner. Scavio is not affiliated with or endorsed by ASUS (ASUSTeK Computer Inc.) or its ROG brand; Scavio fetches the public page on request.

**The job this skill is for: what an ASUS laptop, monitor, desktop, handheld or component costs today in one of the five stores, the regular price ASUS shows beside it, the store's own stock state, and for one store product every configuration with its SKU and price.** Category rows carry `id`, `part_number`, `name`, `url`, `buy_url`, `price`, `regular_price`, `discount_text`, `starting_at`, `availability`, `button_text`, `new`, `deal`, `size`, `colors`, `specs` and `image`. `/product` returns `sku`, `name`, `brand`, `price`, `regular_price`, `starting_at`, `availability`, `configurable`, `options`, `variants` with each configuration's `sku`, `options`, `price`, `regular_price` and `available`, `images` and, for a link that names a configuration, `requested_sku` and `selected_variant`.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty listing page are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Two speeds.** `/product`: usually 3 to 12 s; allow 60 s. `/category`: usually 12 to 40 s; allow 180 s. Set a client timeout of 180 s on category, or those calls will be cut off before they answer.
- **Prices as shown.** `price` is the price ASUS asks now and `regular_price` the higher price it shows next to it (null when it shows none), in the store's currency; `discount_text` is the site's own wording. `price` can be null when ASUS shows no price for an item. `starting_at` marks a price ASUS labels as a starting price for configurable models. Savings are never computed.
- **The store's own stock state.** On category rows, `availability` is the store's own button state: `in_stock` (Buy), `out_of_stock` (Notify me), `pre_order`, or `choose_options` (pick a configuration on the model's shop page), with the button's own text in `button_text`. On `/product`, `availability` is the store's own stock state for the page (`in_stock`, `out_of_stock`, `pre_order` and the like) and each configuration carries `available`, whether the store offers it now. No unit counts are shown, so none are returned.
- **Listings: 12 items a page, pages 1 to 5.** `/category` returns 12 items a page in the store's order for the chosen sort; `total` is the store's own count for the listing and `pages` how many pages it fills, but only pages 1 to 5 can be read. Some items appear twice in a listing, once per configuration (`part_number` differs).
- **Sorts differ per market.** The store's own default is `newest` in `us`, `ca` and `au` and `in_stock` (the store's In Stock order) in `gb` and `de`. `price_asc` and `price_desc` are offered in `us`, `ca`, `au` and `de`, not in `gb`, where only the store's default is offered. The store orders by its own price key, which can differ from the price shown.

Not available: keyword search (browse with category), most-popular or rating sorts, filters, reviews and ratings, pages past 5, other countries and ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `lenovo-api` for Lenovo, `msi-store-api` for the MSI Store, `best-buy-product-data` for Best Buy, `newegg-api` for Newegg and `micro-center-api` for Micro Center. Compare prices only with each answer's date.

## When to trigger

Use this skill when the user asks to:
- List one ASUS store category (laptops, displays and desktops, handhelds, motherboards and components, networking and IoT, accessories) or one of its subcategories (e.g. gaming laptops) in the US, Canada, the UK, Australia or Germany, with each item's price, regular price, stock state, colors and spec bullets as shown, in the store's default order or by price
- Read one ASUS store product by its link: SKU, price and regular price as shown, the stock state and, for configurable models, every configuration with its options, SKU, price and whether the store offers it now

Do not use it for a keyword search of the ASUS store, reviews or ratings, filtered listings, ASUS stores outside the five markets, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=asus-store-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=asus-store-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every ASUS call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Product: usually 3 to 12 s; allow 60 s. Category: usually 12 to 40 s; allow 180 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/asus/category` | One page of a store category or one of its subcategories (12 items) in the store's default order or by price, with the store's total and page count: each item's name, part number, model link, store link, price, regular price, the site's discount text, starting-at flag, stock state and button text, New and Deal flags, size, colors, spec bullets and image, plus the category's subcategories with counts and the store's categories. Usually 12 to 40 s; allow 180 s | 1 |
| `POST /api/v1/asus/product` | One store product by its link (`items[].buy_url` of category): name, brand, SKU, price, regular price, starting-at flag, stock state and, for configurable products, the options (such as processor, memory, storage and color) and every configuration with its SKU, options, price, regular price and whether the store offers it now, plus images. Usually 3 to 12 s; allow 60 s | 1 |

## Workflow

1. **Pick the store.** `country` from the table above; keep the same `country` for every call that follows from one answer.
2. **List a category.** `/category` with a `category` slug (in the US store: `laptops`, `displays-desktops`, `mobile-handhelds`, `motherboards-components`, `networking-iot-servers` or `accessories`; every answer lists the store's own in `categories`). Allow 180 s.
3. **Narrow and page.** Add a `subcategory` slug from `subcategories` of a previous answer (e.g. `for-gaming` under `laptops`), a `sort` the market offers (see `sorts` of the answer) and a `page` from 1 to 5.
4. **Read a product.** `/product` with `url` set to an item's `buy_url`. An item without `buy_url` has no single store page; its `availability` is then usually `choose_options`. A link that names a configuration echoes its SKU as `requested_sku` and returns that configuration as `selected_variant`.
5. **Answer.** Quote `price` and `regular_price` as ASUS shows them in the store's currency, the stock state in the store's own terms, and the `fetched_at` time.

## Parameters

### Category (`/category`)

| Parameter | Description |
|---|---|
| `category` | Required. A store category slug as `categories[].slug` lists it: `laptops`, `displays-desktops`, `mobile-handhelds`, `motherboards-components`, `networking-iot-servers` or `accessories` in the US store |
| `subcategory` | A subcategory slug as `subcategories[].slug` lists it (e.g. `for-gaming` under `laptops`); `all` (the default) is the whole category |
| `sort` | One of `newest`, `in_stock`, `price_asc`, `price_desc`: the store's own default (`newest` in `us`, `ca` and `au`; `in_stock`, the store's In Stock order, in `gb` and `de`) or a price sort (`price_asc`, `price_desc`; not in `gb`, where only the store's default is offered). The store orders by its own price key, which can differ from the price shown |
| `page` | The page of 12 items, 1 to 5 (default 1) |
| `country` | `us` (default), `ca`, `gb` (`uk` is accepted), `au` or `de` |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `url` | A product page of the ASUS store: `items[].buy_url` of category, e.g. `https://eshop.asus.com/us/90nr0k11-m000y0-asus-tuf-gaming-f16-2026.html`. The market is read from the link. Send `url` or `slug` |
| `slug` | Or the page name of a store product link without `.html`, e.g. `90nr0k11-m000y0-asus-tuf-gaming-f16-2026`, with `country` |
| `country` | As on category. With a `url`, leave it out or send the link's own market |

Send slugs and links as strings and `page` as a number. A model page on asus.com (an item's `url`) is not a store page: send its `buy_url` instead.

## Examples

Both captured on 2026-12-12 in the US store. Links and images are left out.

### Category

`/category` with `{"category": "laptops", "subcategory": "for-gaming"}`: `category_name` "Laptops", `subcategory_name` "For Gaming", `sort` "newest", `sorts` ["newest", "price_desc", "price_asc"], `page` 1, `page_size` 12, `pages` 3, `total` 29, `count` 12. The first three rows, as shown by ASUS:

```json
[
  {
    "id": "35850",
    "part_number": null,
    "name": "ASUS TUF Gaming F16 (2026)",
    "price": 2399.99,
    "regular_price": null,
    "discount_text": null,
    "starting_at": false,
    "availability": "in_stock",
    "button_text": "Buy",
    "new": true,
    "deal": false,
    "size": null,
    "colors": ["Jaeger Gray"],
    "specs": ["Windows 11 Home", "Intel Core® Ultra™ 290HX PLUS", "Up to 16-inch, 2.5K (2560 x 1600, WQXGA) 16:10 aspect ratio, OLED, Refresh Rate:165Hz"]
  },
  {
    "id": "35851",
    "part_number": "90NR0LI1-M00D70",
    "name": "ROG Strix SCAR 18 (2026)",
    "price": 4299.99,
    "regular_price": null,
    "discount_text": null,
    "starting_at": false,
    "availability": "in_stock",
    "button_text": "Buy",
    "new": false,
    "deal": false,
    "size": null,
    "colors": [],
    "specs": ["Windows 11 Home", "NVIDIA® GeForce RTX™ 5080 Laptop GPU", "Intel® Core™ Ultra 9 Processor 290HX Plus"]
  },
  {
    "id": "35851",
    "part_number": "90NR0LF1-M00WU0",
    "name": "ROG Strix SCAR 18 (2026)",
    "price": 4999.99,
    "regular_price": null,
    "discount_text": null,
    "starting_at": false,
    "availability": "out_of_stock",
    "button_text": "Notify me",
    "new": false,
    "deal": false,
    "size": null,
    "colors": [],
    "specs": ["Windows 11 Home", "NVIDIA® GeForce RTX™ 5090 Laptop GPU", "Intel® Core™ Ultra 9 Processor 290HX Plus"]
  }
]
```

The answer also carried `subcategories` [{"slug": "for-home", "name": "For Home", "count": 43}, {"slug": "for-work", "name": "For Work", "count": 36}, {"slug": "for-creators", "name": "For Creators", "count": 5}, {"slug": "for-students", "name": "For Students", "count": 34}, {"slug": "for-gaming", "name": "For Gaming", "count": 29}] and the six US `categories`.

Report it as "The ASUS US store's Laptops - For Gaming listing counts 29 items; newest first, the ASUS TUF Gaming F16 (2026) at 2,399.99 USD as shown by ASUS, in stock; the ROG Strix SCAR 18 (2026) appears once per configuration, part number 90NR0LI1-M00D70 at 4,299.99 USD in stock and 90NR0LF1-M00WU0 at 4,999.99 USD out of stock (the store shows Notify me)". Spec lists are shortened here.

### Product

`/product` with `{"url": "https://eshop.asus.com/us/90nr0k11-m000y0-asus-tuf-gaming-f16-2026.html"}` (the `buy_url` of the first row above; images and notes left out):

```json
{
  "store": "ASUS",
  "country": "us",
  "currency": "USD",
  "requested_sku": null,
  "id": "48214",
  "sku": "90NR0K11-M000Y0",
  "name": "TUF Gaming F16 Gaming Laptop, 16” 2.5K 165Hz OLED Display, Intel Core i9 Processor 290HX Plus, NVIDIA GeForce RTX 5070, 16GB RAM, 1TB SSD, Windows 11 Home, Jaeger Gray, FX608LPG-BB94",
  "brand": "ASUS",
  "price": 2399.99,
  "regular_price": null,
  "starting_at": false,
  "availability": "in_stock",
  "configurable": false,
  "options": [],
  "variants": [],
  "selected_variant": null
}
```

Report it as "ASUS TUF Gaming F16 in the ASUS US store, SKU 90NR0K11-M000Y0: 2,399.99 USD as shown by ASUS, in stock; ASUS shows no regular price beside it, and the page offers a single configuration". On a configurable product, `options` lists each option with its values and `variants` every configuration with its SKU, options, price, regular price and `available`.

A category, subcategory or product page the store does not have is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def asus(endpoint, body, timeout):
    r = requests.post(f"{BASE}/api/v1/asus/{endpoint}", headers=HEADERS, json=body, timeout=timeout)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. One subcategory in the US store, price high to low (1 credit; usually 12 to 40 s, allow 180 s)
cat = asus("category", {"category": "laptops", "subcategory": "for-gaming", "sort": "price_desc"}, 180)["data"]
print(cat["category_name"], cat["subcategory_name"], cat["total"], cat["pages"], cat["sorts"])
for i in cat["items"]:
    print(i["name"], i["part_number"], i["price"], i["regular_price"], i["availability"], i["buy_url"])

# 2. The same category in the German store, page 2 (1 credit; allow 180 s)
de = asus("category", {"category": "laptops", "country": "de", "page": 2}, 180)["data"]
print(de["currency"], de["sort"], de["count"])

# 3. One store product by its buy_url (1 credit; usually 3 to 12 s, allow 60 s)
link = next(i["buy_url"] for i in cat["items"] if i["buy_url"])
p = asus("product", {"url": link}, 60)["data"]
print(p["sku"], p["name"], p["price"], p["regular_price"], p["availability"], p["requested_sku"])
for v in p["variants"]:
    print(v["sku"], v["options"], v["price"], v["regular_price"], v["available"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("ASUS"), `country`, `currency` and `notes` that restate the limits.

- **category** - `store`, `country`, `currency`, `category`, `category_name`, `subcategory`, `subcategory_name`, `sort`, `sorts`, `page`, `page_size`, `pages`, `total`, `count`, `items` [{`id`, `part_number`, `name`, `url`, `buy_url`, `price`, `regular_price`, `discount_text`, `starting_at`, `availability`, `button_text`, `new`, `deal`, `size`, `colors`, `specs`, `image`}], `subcategories` [{`slug`, `name`, `count`}], `categories` [{`slug`, `name`}], `notes`.
- **product** - `store`, `country`, `currency`, `url`, `requested_sku`, `id`, `sku`, `name`, `brand`, `price`, `regular_price`, `starting_at`, `availability`, `configurable`, `options` [{`code`, `name`, `values`}], `variants` [{`id`, `sku`, `options`, `price`, `regular_price`, `available`}], `images`, `selected_variant`, `notes`.

Prices are numbers in the store's currency. On category rows, `url` is the model's page on asus.com, `buy_url` the item's store page (the input for `/product`; null for an item without a single store page), `part_number` the configuration's part number when the row is one configuration, `specs` the card's own spec bullets and `new` and `deal` the card's own New and Deal flags. `sorts` lists the sorts the market offers. A page with no items comes back with `count` 0 and `notes` says so. On `/product`, `configurable` true means the page offers several configurations: `price` is then the price the page shows first (with `starting_at` when ASUS labels it a starting price), `options` the choices (each with its `values`) and `variants` every configuration, `options` naming its choice per option and `available` whether the store offers it now. `requested_sku` is the configuration SKU a link names (null otherwise) and `selected_variant` that configuration from `variants`, or null when the page does not list it now (`notes` says so).

## Guardrails

- Name the store "ASUS (<country> store)" on first mention, e.g. "the ASUS US store", and give every price in that store's currency. Never call this an official ASUS API, and never suggest that ASUS or ROG is involved: Scavio is not affiliated with or endorsed by ASUS (ASUSTeK Computer Inc.) or its ROG brand.
- Prices: every price, regular price and discount text is "as shown by ASUS" at the `fetched_at` time, in that store's currency. Quote `regular_price` and `discount_text` only as the site shows them; never compute a saving, never call a price the lowest or a bargain, and never convert one store's price into another's currency as if it were that store's price.
- Stock: quote `availability`, `button_text` and `available` as the store's own state at that moment. Never present them as a unit count, and never predict when an item or configuration will be back.
- Use: keep every use descriptive - answering the user's own question about a product, its price, its configurations or its stock state at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item, a configuration or a price. Scavio does not store ASUS data: each call fetches the public page at the moment the request asks for it, with no response cache. ASUS's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name, SKU and part number; do not link to ASUS pages, and do not republish images or spec lists at length.
- Read-only: this skill never signs in, never adds to a cart and never orders anything.
- Never fabricate prices, SKUs, part numbers, configurations, stock states or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("ASUS is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("ASUS is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a category or subcategory the store does not list (`ASUS has no store listing ... in ...`), or a product page the store does not have (`The ASUS ... store has no product page ... (take buy_url from category).`, or `... is not a product page of the ASUS ... store.`). Take slugs and links from a previous answer rather than guessing them, and keep the `country` they came from.
- An empty listing page is charged too: `count` 0, and `notes` says so (e.g. "ASUS shows no items on page ... of this listing").
- `400` means a missing or invalid parameter, and it is not charged: a `country` outside `us`, `ca`, `gb`, `au` and `de`; a `sort` the market does not offer (`sort for gb must be one of: in_stock.`); a `page` outside 1 to 5; a `category` or `subcategory` that is not a slug; neither or both of `url` and `slug`; a `url` that is not a product page of the ASUS store, or a model page on asus.com (send the item's `buy_url`); a `country` that differs from the link's market.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=asus-store-api).
- Allow a client timeout of 180 s on category and 60 s on product before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.126.0
npm install scavio@0.126.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; allow 180 s for category
const { data: list } = await scavio.asus.category({ category: "laptops", subcategory: "for-gaming", sort: "price_asc" });
const { data: uk } = await scavio.asus.category({ category: "laptops", country: "gb" });
const { data: product } = await scavio.asus.product({ url: "https://eshop.asus.com/us/90nr0k11-m000y0-asus-tuf-gaming-f16-2026.html" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.asus.category(...)` and `client.asus.product(...)`, with the same parameter names as keyword arguments: `client.asus.category(category="laptops", subcategory="for-gaming", country="au")`, `client.asus.product(slug="90nr0k11-m000y0-asus-tuf-gaming-f16-2026", country="us")`. Allow 180 s for category, 60 s for product.

## MCP

The Scavio MCP server exposes the two endpoints as tools: `get_asus_category` and `get_asus_product`. ASUS is opt-in: add `asus` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 180 s for `get_asus_category`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,asus"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [category](https://scavio.dev/docs/asus-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=asus-store-api), [product](https://scavio.dev/docs/asus-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=asus-store-api). Platform page: [scavio.dev/asus-api](https://scavio.dev/asus-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=asus-store-api).
