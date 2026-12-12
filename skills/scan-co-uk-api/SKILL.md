---
name: scan-co-uk-api
description: Scan API for the Scan Computers online store (www.scan.co.uk, the UK PC components and computer shop; graphics cards, processors, motherboards, memory, storage, Scan 3XS gaming PCs, laptops, monitors, peripherals and pro audio, plus its Today Only offers page; UK store, GBP including VAT) - what a graphics card, CPU, motherboard, gaming PC or laptop costs today as shown by Scan, the price it asks now and the price it shows struck through next to it with its own Was or RRP label, its stock line (In stock, Low stock, Pre order, Due 20th Dec) and the store's in-stock flag, the delivery day it shows, the star average with its review count, brand, key specifications and the store's tags, and for one product its manufacturer part number and barcode, condition, delivery cut-off line, delivery and in-store pickup choices with their prices, model variants with their prices, the full specification table, warranty terms and the items frequently bought together (on 2026-12-12 the GeForce RTX 5070 graphics cards listing counted 28 products, the MSI GeForce RTX 5070 12GB Gaming Trio OC at 879.98 GBP beside a Was price of 899.99, In stock, delivery Tomorrow, 13 Dec, 5 stars from 10 reviews; the ASUS Prime GeForce RTX 5070 OC Edition 12GB, LN156892, read 879.98 GBP, In stock, free delivery, 4.7 stars from 27 reviews, 33 specification rows and a 36-month warranty). Keyword search (a keyword, an LN code or a model number) and any listing by path or link, where the store returns every match on one page and Scavio applies the store's own sort menu (featured, price, name, brand), brand, in-stock and price narrowing and paging up to 100 rows a page over that full list; one product by LN code or link; what the search box suggests. 4 endpoints, 1 credit each; usually 2 to 8 s, allow 60 s. UK store only. No review text, Q&A, ex-VAT prices, popularity, stock or discount sorts, brand-shop pages or other countries.
version: 1.0.0
tags: scan, scan-co-uk, scan-co-uk-api, scan-computers, scan-uk, scan-api, scan-3xs, 3xs-systems, scan-prices, scan-search, scan-product-data, scan-stock, scan-deals, scan-today-only, scan-specs, graphics-cards, gpu-prices, rtx-5070, rtx-5060, rtx-5080, geforce, radeon, processors, cpu-prices, motherboards, memory, ssd, pc-components, pc-parts, gaming-pcs, custom-pcs, laptops, gaming-laptops, monitors, peripherals, pro-audio, uk-prices, product-specs, product-ratings, product-search, search-suggestions, product-data, electronics, ecommerce, uk, gbp, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/scan-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=scan-co-uk-api

---

# Scan.co.uk API - Scan Computers Graphics Card, PC Parts and Gaming PC Prices, Stock, Specs

Read the Scan Computers online store (www.scan.co.uk), the UK PC components and computer shop: graphics cards, processors, motherboards, memory, storage, Scan 3XS gaming PCs, laptops, monitors, peripherals and pro audio, plus its Today Only offers page. Keyword search, one listing by its path, one product in full and what the search box suggests. All four endpoints return structured JSON and cost 1 credit each.

**UK store only, in GBP including VAT.** There is no `country` parameter: every answer comes from the one Scan store and carries `store` "Scan", `country` "gb" and `currency` "GBP".

Scan and the brand names it sells are trademarks of their owners. Scavio is not affiliated with or endorsed by Scan Computers; this skill reads the public pages of the store on request.

**The job this skill is for: what a graphics card, CPU, motherboard, gaming PC or laptop costs today at Scan, the struck-through Was or RRP price it shows beside it, its stock line, the delivery day it shows, its star rating, and for one product its part number, barcode, delivery choices, model variants, full specification table and warranty.** Search and category rows carry `id`, `name`, `description`, `url`, `image`, `brand`, `section`, `price`, `price_text`, `was_price`, `was_price_text`, `was_price_label`, `availability`, `availability_detail`, `in_stock`, `built_to_order`, `configurable`, `delivery_estimate`, `delivery_note`, `rating`, `review_count`, `tags`, `key_specs` and `position`. `/product` adds `mpn`, `gtin`, `condition`, `images`, `delivery_message`, `delivery_options`, `categories`, `variants`, `specs`, `warranty` and `bought_together`.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty answer are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 8 s; allow 60 s.** Set that client timeout.
- **One request covers the whole result list; Scavio sorts, narrows and pages it.** Scan returns every match of a search or listing on one page (`total_results`). `sort` is the store's own sort menu (`featured`, the store's own order, plus `price_asc`, `price_desc`, `name_asc`, `name_desc` and `brand`), applied by Scavio over that full list; the `brand`, `in_stock` and `price_min` / `price_max` narrowing and the `page` / `page_size` paging are applied by Scavio too, and `total` counts what is left after narrowing. The store itself does not page or filter its results.
- **Prices as shown, including VAT.** `price` is the price Scan asks now and `was_price` the price it shows struck through next to it, with its own label in `was_price_label` (`Was` or `RRP`; null when it shows one price), in GBP including VAT. Every price field is null when Scan shows no price for an item (it offers a notify-me button instead); such items sort last on price. Savings are never computed.
- **Stock is the store's own line.** `availability` is the stock line Scan shows (In stock, Low stock, Pre order, Due 20th Dec) and `availability_detail` its longer wording (Item due on 01 February 2027); `in_stock` is the store's own in-stock flag and `built_to_order` marks systems it builds to order. There are no unit counts.
- **Ratings, not review text.** `rating` and `review_count` are the star average and count the store shows. The review texts and questions are not returned.

Not available: review text, Q&A, ex-VAT prices, the store's popularity, stock and discount sorts, its brand-shop pages, other countries, price history and orders.

Why this skill: no account or sign-in is needed. It reads the public pages of Scan on request and returns them as structured JSON.

See also: `overclockers-uk-api` for Overclockers UK, `currys-prices-api` for Currys, `msi-store-api` for the MSI store, `newegg-api` for Newegg and `amazon-product-data` for Amazon. Compare prices only with each answer's date.

## When to trigger

Use this skill when the user asks to:
- Search Scan (scan.co.uk, Scan Computers) for a graphics card, processor, motherboard, memory, SSD, gaming PC, laptop or monitor by keyword, model number or LN code, with price, struck-through Was or RRP price, stock line and delivery day
- List one Scan category (e.g. GeForce RTX 5070 graphics cards, NVIDIA gaming GPUs, gaming laptops, Scan 3XS gaming PCs) or the Today Only offers page, sorted by price, name or brand and narrowed by brand, in stock or a price range
- Read one Scan product: price, Was or RRP price, stock line, delivery day and cut-off line, delivery and in-store pickup choices with their prices, manufacturer part number, barcode, condition, breadcrumb, rating, model variants with their prices, the full specification table, warranty terms and the items frequently bought together
- See what the Scan search box suggests for a partial model name

Do not use it for review text, ex-VAT prices, other countries, or to sign in or place orders. None of that is possible through this API. This skill is about the Scan shop, not about scanning documents, barcodes, files or networks.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=scan-co-uk-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=scan-co-uk-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Scan call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Usually 2 to 8 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/scan/search` | What the Scan search finds for the words typed (a keyword, an LN code or a model number): every match with the price as shown, the struck-through Was or RRP price, the stock line and its wording, the in-stock flag, the delivery day, the star average and review count, brand, key specifications and the store's tags; the brands with counts and the store's matching category links. Sorted, narrowed and paged by Scavio over the full list | 1 |
| `POST /api/v1/scan/category` | One listing by its path or link: a listing (e.g. GeForce RTX 5070 graphics cards), a section page ending in `/all` with every listing of that section, or `todayonly`, the store's offers page. The same rows as search, each with the block of the page it sits in, the brands and blocks with counts; the same sorts, narrowing and paging | 1 |
| `POST /api/v1/scan/product` | One product by its LN code or link: the price as shown, the Was or RRP price, the stock line, in-stock flag, condition (new or refurbished), the delivery day, cut-off line and delivery and in-store pickup choices with their prices, manufacturer part number and barcode, brand, breadcrumb, star average and review count, tags, model variants with their prices, the full specification table, warranty terms, images and the items frequently bought together with their prices | 1 |
| `POST /api/v1/scan/suggestions` | What the Scan search box shows as words are typed: matching categories with their paths and the section above each, and products with their LN codes, links, images, prices as shown, struck-through prices, in-stock flags and the store's tags | 1 |

## Workflow

1. **Find the listing.** `/search` with a `query` (a keyword, a model number or an LN code); its `categories` are the store's matching listings, each with the `path` to send to `/category`. `/suggestions` first when the user only has part of a name.
2. **List.** `/category` with a `path` (e.g. `gaming/gpu-nvidia-gaming/geforce-rtx-5070-graphics-cards`, `gaming/gpu-nvidia-gaming/all`, `todayonly`) or a listing `url`.
3. **Narrow and sort.** Add `brand` (one name or a list, as `brands[].name` of an answer shows them), `in_stock` true, `price_min` / `price_max` in GBP and a `sort`. Scavio applies them over the full list the store returned.
4. **Page.** While `has_more` is true, send `page` 2, 3 ... with the same inputs; `page_size` takes up to 100 rows a page (default 50).
5. **Read a product.** `/product` with `id` (`items[].id` of search or category, or `products[].id` of suggestions) or one product `url`.
6. **Answer.** Quote `price`, `was_price` with its `was_price_label` and the stock line as the store shows them, and the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. The words typed into the Scan search box, up to 100 characters, with at least one letter or digit: a keyword, an LN code or a model number, e.g. `rtx 5070` |
| `brand` | One brand or a list of up to 10, as `brands[].name` of an answer shows them, e.g. `["ASUS", "MSI"]` |
| `in_stock` | `true` keeps only items the store marks in stock |
| `price_min`, `price_max` | Lowest and highest price in GBP including VAT, 0-100000 (`price_min` not above `price_max`); items with no shown price are left out when either is sent |
| `sort` | The store's own sort menu, applied by Scavio over the full list: `featured` (default, the store's own order), `price_asc`, `price_desc`, `name_asc`, `name_desc` or `brand` |
| `page` | The page of rows, 1-100 (default 1) |
| `page_size` | Rows a page, 1-100 (default 50) |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `path` | A listing on Scan as the part of its link after `/shop/`: `categories[].path` of search or suggestions, or a path from a product's `categories`, e.g. `gaming/gpu-nvidia-gaming/geforce-rtx-5070-graphics-cards`; a section page ending in `/all`, e.g. `gaming/gpu-nvidia-gaming/all`; or `todayonly` for the store's offers page. Send `path` or `url` |
| `url` | Or one listing link on Scan, e.g. `https://www.scan.co.uk/shop/gaming/gpu-nvidia-gaming/geforce-rtx-5070-graphics-cards` |
| `brand`, `in_stock`, `price_min`, `price_max`, `sort`, `page`, `page_size` | As on search |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `id` | Scan's LN code: `items[].id` of search or category, or `products[].id` of suggestions, e.g. `LN156892`. Send `id` or `url` |
| `url` | Or one product link on Scan, e.g. `https://www.scan.co.uk/products/asus-prime-nvidia-geforce-rtx-5070-oc-12gb-gddr7-ray-tracing-graphics-card-dlss-4-6144-core-2587-mhz` |

### Suggestions (`/suggestions`)

| Parameter | Description |
|---|---|
| `query` | Required. The first letters or words of a search, up to 100 characters, e.g. `rtx 5070` |

Send the query, path, ids and brand names as strings, `in_stock` as a boolean and `page`, `page_size`, `price_min` and `price_max` as numbers.

## Examples

All captured on 2026-12-12.

### Category

`/category` with `{"path": "gaming/gpu-nvidia-gaming/geforce-rtx-5070-graphics-cards", "page_size": 20}`: `page_title` "GeForce RTX 5070 Graphics Cards", `total_results` 28, `total` 28, `total_pages` 2, `count` 20, `has_more` true, `sort` "featured". One row (link, image and key specifications left out), as shown by Scan:

```json
{
  "id": "LN156802",
  "name": "MSI NVIDIA GeForce RTX 5070 12GB GAMING TRIO OC Blackwell Graphics Card",
  "description": "MSI NVIDIA GeForce RTX 5070 GAMING TRIO OC 12GB GDDR7 Ray-Tracing Graphics Card, DLSS 4, 6144 Core, 2625MHz Boost",
  "brand": "MSI",
  "section": "GeForce RTX 5070 Graphics Cards",
  "price": 879.98,
  "price_text": "£879.98",
  "was_price": 899.99,
  "was_price_text": "£899.99",
  "was_price_label": "Was",
  "availability": "In stock",
  "availability_detail": "Item in stock",
  "in_stock": true,
  "built_to_order": false,
  "configurable": false,
  "delivery_estimate": "Tomorrow, 13 Dec",
  "delivery_note": "Free delivery on this item",
  "rating": 5,
  "review_count": 10,
  "tags": ["Hot Seller", "Christmas"],
  "position": 4
}
```

Report it as "MSI GeForce RTX 5070 12GB Gaming Trio OC (LN156802), 879.98 GBP including VAT as shown by Scan beside a Was price of 899.99; In stock, delivery Tomorrow, 13 Dec, free delivery on this item; 5 stars from 10 reviews". The first row of the page was the ASUS Dual GeForce RTX 5070 OC 12GB (LN159472) at 819.98 GBP, In stock, 5 stars from 8 reviews. On a later row, the ZOTAC GeForce RTX 5070 Solid OC 12GB at 869.99 GBP read `availability` "Due 1st Feb" with `availability_detail` "Item due on 01 February 2027" and `in_stock` false. 11 of the 20 rows on page 1 had no shown price: their price, stock and delivery fields were null. The answer's `brands` read ASUS 7, Gigabyte 6, MSI 4, Zotac 4, Palit 3, PNY 3 and Innovision 3D 1.

### Search

`/search` with `{"query": "rtx 5070", "sort": "price_asc", "page_size": 20}`: `total_results` 110, `total` 110, `total_pages` 6, `count` 20, `has_more` true. The store's search matches loosely, so the cheapest rows were not RTX 5070 cards: the first was a Corsair Hydro X Series XG3 RGB water block at 99.98 GBP ("Due 4th Jan"), the next an RTX 5050 card. That second row (link, image and key specifications left out):

```json
{
  "id": "LN161265",
  "name": "ASUS DUAL NVIDIA GeForce RTX 5050 8GB OC Blackwell Graphics Card",
  "brand": "ASUS",
  "price": 389.99,
  "price_text": "£389.99",
  "was_price": 409.99,
  "was_price_label": "Was",
  "availability": "In stock",
  "in_stock": true,
  "delivery_estimate": "Tomorrow, 13 Dec",
  "rating": 5,
  "review_count": 1,
  "tags": ["Hot Seller", "Christmas"],
  "position": 20
}
```

`position` is the row's place in the store's own order. The answer's `brands` led with ASUS 27, Scan 3XS Systems 23, MSI 15 and Gigabyte 14, and its 40 `categories` started with the store's matching listings, each with the path to send next:

```json
{ "name": "GeForce RTX 5070 Graphics Cards", "path": "gaming/gpu-nvidia-gaming/geforce-rtx-5070-graphics-cards", "parent": "GPU - NVIDIA Gaming", "parent_path": "gaming/gpu-nvidia-gaming/all" }
```

For the RTX 5070 cards only, send that `path` to `/category`; for systems, the same answer listed "GeForce RTX 5070 - Mid Range Gaming PC" under Desktop Gaming PCs.

### Product

`/product` with `{"id": "LN156892"}` (images, variants, specification table and delivery details shortened here):

```json
{
  "store": "Scan",
  "country": "gb",
  "currency": "GBP",
  "requested": "LN156892",
  "product": {
    "id": "LN156892",
    "name": "ASUS PRIME NVIDIA GeForce RTX 5070 OC Edition 12GB Blackwell Graphics Card",
    "brand": "ASUS",
    "mpn": "PRIME-RTX5070-O12G",
    "gtin": "4711387837825",
    "condition": "new",
    "price": 879.98,
    "price_text": "£879.98",
    "was_price": null,
    "was_price_label": null,
    "availability": "In stock",
    "availability_detail": "Item in stock",
    "in_stock": true,
    "built_to_order": false,
    "tags": ["Christmas"],
    "rating": 4.7,
    "review_count": 27,
    "delivery_estimate": "Tomorrow, 13 Dec",
    "delivery_message": "Order in the next 10 mins and get it tomorrow",
    "delivery_note": "Free delivery on this item",
    "delivery_options": [
      { "name": "By DPD On 14th Dec", "detail": "Have your parcel delivered by DPD to your specified address. Receive SMS with one-hour delivery window", "price": 0, "price_text": "Free" },
      { "name": "Collect instore", "detail": "Order online, collect from our Bolton store (25-28 Enterprise Park, Middlebrook, Horwich, Bolton, BL6 6PE)", "price": 0, "price_text": "Free" }
    ],
    "categories": [
      { "name": "Computer Hardware", "path": null },
      { "name": "GPU - NVIDIA Gaming", "path": "computer-hardware/gpu-nvidia-gaming/all" },
      { "name": "GeForce RTX 5070 12GB (6144 Cores)", "path": "computer-hardware/gpu-nvidia-gaming/geforce-rtx-5070-graphics-cards" }
    ],
    "variants": [
      { "type": "Model", "options": [
        { "label": "RTX 5070 OC", "price": 879.98, "price_text": "£879.98", "availability": null, "selected": true },
        { "label": "RTX 5070 Ti OC", "price": 1369.49, "price_text": "£1369.49", "availability": null, "selected": false },
        { "label": "RTX 5070 Ti", "price": null, "price_text": null, "availability": "Pre Order", "selected": false }
      ] }
    ],
    "specs": [
      { "group": "Key Specifications", "name": "Chipset", "value": "GeForce RTX 5070" },
      { "group": "Cores & Clocks", "name": "Boost Clock", "value": "2587 MHz" },
      { "group": "Video Memory (VRAM)", "name": "Memory Size", "value": "12GB" },
      { "group": "I/O & Connectivity", "name": "Interface", "value": "PCIe 5.0 (x16)" }
    ],
    "warranty": [
      { "name": "Duration", "value": "36 months" },
      { "name": "Type", "value": "Return to base" },
      { "name": "DOA Period", "value": "28 days" }
    ],
    "bought_together": [
      { "id": "LN152885", "name": "AMD Ryzen 7 9800X3D 8 Core AM5 CPU/Processor", "price": 349.99, "price_text": "£349.99" }
    ]
  }
}
```

Report it as "ASUS Prime GeForce RTX 5070 OC Edition 12GB (LN156892, part number PRIME-RTX5070-O12G, barcode 4711387837825), new, 879.98 GBP including VAT as shown by Scan, no struck-through price; In stock; the store showed delivery Tomorrow, 13 Dec, free delivery on this item, and free collection at its Bolton store; 4.7 stars from 27 reviews; 36-month return-to-base warranty". That answer's specification table had 33 rows and the model choice 11 options. `delivery_message` is the cut-off line the store shows at the moment of the request. `categories` is the store's breadcrumb with the path of each listing (null for a department page, which lists no products itself); a listing can sit under more than one department, so this card's path starts `computer-hardware/` while search gave `gaming/` for the same listing.

A product code or link the store does not have is a charged `404`.

### Suggestions

`/suggestions` with `{"query": "rtx 5070"}`: `count` 50, 24 categories and 26 products, in the store's own order. One of each:

```json
{
  "categories": [
    { "name": "GeForce RTX 5070 Graphics Cards", "path": "gaming/gpu-nvidia-gaming/geforce-rtx-5070-graphics-cards", "parent": "GPU - NVIDIA Gaming", "parent_path": "gaming/gpu-nvidia-gaming/all" }
  ],
  "products": [
    { "id": "LN156802", "name": "MSI NVIDIA GeForce RTX 5070 GAMING TRIO OC 12GB GDDR7 Ray-Tracing Graphics Card, DLSS 4, 6144 Core, 2625MHz Boost", "price": 879.98, "was_price": 899.99, "in_stock": true, "tags": ["Hot Seller", "Sale"] }
  ]
}
```

(`products[].url` and `image` left out.) Send a product `id` to `/product` for its stock line, delivery and specifications, or a category `path` to `/category`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def scan(endpoint, body):
    # usually 2 to 8 s; allow 60 s
    r = requests.post(f"{BASE}/api/v1/scan/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. One listing, in stock only, price low to high (1 credit)
res = scan("category", {"path": "gaming/gpu-nvidia-gaming/geforce-rtx-5070-graphics-cards", "in_stock": True, "sort": "price_asc"})["data"]
print(res["total_results"], res["total"], res["brands"])
for i in res["items"]:
    print(i["id"], i["name"], i["price"], i["was_price"], i["was_price_label"], i["availability"], i["delivery_estimate"])

# 2. Keyword search narrowed to two brands and a price range (1 credit)
s = scan("search", {"query": "rtx 5070", "brand": ["ASUS", "MSI"], "price_min": 700, "price_max": 1000, "sort": "price_asc"})["data"]
print(s["total"], [(i["id"], i["name"], i["price"]) for i in s["items"][:5]])

# 3. One product with its delivery choices and specification table (1 credit)
p = scan("product", {"id": "LN156892"})["data"]["product"]
print(p["name"], p["price"], p["availability"], p["delivery_estimate"], p["delivery_options"])
print(p["mpn"], p["gtin"], len(p["specs"]), p["warranty"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Scan"), `country` ("gb"), `currency` ("GBP") and `notes` that restate the limits.

- **search** - `store`, `country`, `currency`, `query`, `brand`, `in_stock`, `price_min`, `price_max`, `sort`, `page`, `page_size`, `total_results`, `total`, `total_pages`, `count`, `has_more`, `items` [{`id`, `name`, `description`, `url`, `image`, `brand`, `section`, `price`, `price_text`, `was_price`, `was_price_text`, `was_price_label`, `availability`, `availability_detail`, `in_stock`, `built_to_order`, `configurable`, `delivery_estimate`, `delivery_note`, `rating`, `review_count`, `tags`, `key_specs`, `position`}], `brands` [{`name`, `count`}], `categories` [{`name`, `path`, `parent`, `parent_path`}], `sorts`, `notes`.
- **category** - `store`, `country`, `currency`, `path`, `url`, `page_title`, then as search from `brand` to `brands`, `sections` [{`name`, `count`}], `sorts`, `notes`.
- **product** - `store`, `country`, `currency`, `requested`, `product` {`id`, `name`, `description`, `url`, `brand`, `mpn`, `gtin`, `condition`, `images`, `price`, `price_text`, `was_price`, `was_price_text`, `was_price_label`, `availability`, `availability_detail`, `in_stock`, `built_to_order`, `tags`, `rating`, `review_count`, `delivery_estimate`, `delivery_message`, `delivery_note`, `delivery_options` [{`name`, `detail`, `price`, `price_text`}], `categories` [{`name`, `path`}], `variants` [{`type`, `options` [{`label`, `url`, `price`, `price_text`, `availability`, `selected`}]}], `specs` [{`group`, `name`, `value`}], `warranty` [{`name`, `value`}], `bought_together` [{`id`, `name`, `url`, `price`, `price_text`}]}, `notes`.
- **suggestions** - `store`, `country`, `currency`, `query`, `count`, `categories` [{`name`, `path`, `parent`, `parent_path`}], `products` [{`id`, `name`, `url`, `image`, `price`, `was_price`, `in_stock`, `tags`}], `notes`.

Prices are numbers in GBP including VAT; `price_text` and `was_price_text` are the store's own text. `id` is Scan's LN code and the key for `/product`. `name` is the store's short product name and `description` its full product line; `key_specs` its key specifications; `tags` its own labels (e.g. Christmas, Offer, Hot Seller, New, Refurbished, a bundle label); `configurable` marks a system with a configure option; `delivery_estimate` is the delivery day the store shows and `delivery_note` its delivery line for the item. `section` is the block of the page an item sits in on a listing (a `.../all` page lists every listing of its section, the offers page its offer blocks). `mpn` is the manufacturer part number and `gtin` the barcode number from the store's specification table. `total_results` is everything the store returned and `total` what is left after narrowing.

## Guardrails

- Name the store on first mention as "Scan (www.scan.co.uk)" and give every price in GBP including VAT. Never call this an official Scan API, and never suggest that Scan Computers is involved: Scavio is not affiliated with or endorsed by Scan Computers.
- Sorting, narrowing and paging: `sort` follows the store's own sort menu, and Scavio applies it, the narrowing and the paging over the full list the store returned. Never say the store pages or filters its results itself.
- Prices: every price is "as shown by Scan" at the `fetched_at` time. Quote `was_price` with its own `was_price_label` (Was or RRP) only as the store shows it; never compute a saving and never call a price the lowest. When `price` is null, say the store shows no price for that item; never fill one in.
- Stock: quote `availability` as the store's own stock line at that moment. Never present it as a unit count, and never predict when an item will be in stock beyond the date the store itself shows.
- Delivery: quote `delivery_estimate`, `delivery_message` and `delivery_options` as the store shows them for that moment; never promise a delivery date.
- Use: keep every use descriptive - answering the user's own question about a product, its price, its stock line, its specifications or its rating at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item or a price. Scavio does not store Scan data: each call fetches the public page at the moment the request asks for it, with no response cache. The store's own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name and LN code; do not link to store pages, and do not republish images or specification tables at length.
- Read-only: this skill never signs in, never configures a PC, never reserves and never orders anything.
- Never fabricate prices, numbers, stock lines, specs, ratings, delivery dates or tags. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("Scan is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the store is busy right now ("Scan is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: an LN code or product link the store does not have (`Scan has no product LN... (take id from search, category or suggestions, or send a product link).`), a listing path the store does not have (`Scan has no listing at ... (send a path from categories of search or suggestions, or from a product's categories).`), or a department page that lists no products itself, such as `gaming` (`... is a Scan department page, not a product listing ...`). Take codes and paths from a previous answer rather than guessing them.
- An empty answer is charged too: no products for a search ("Scan shows no results for this search."), no products on a listing, a page past the last one ("No rows on page ...: the search has fewer rows than that."), no suggestions ("Scan suggests nothing for these words."). `notes` says so. Narrowing that leaves nothing gives `total` 0 with `total_results` still showing what the store returned.
- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, a `query` over 100 characters or one without a letter or digit; a `sort` outside the list; a `page` or `page_size` outside 1-100; more than 10 brands or a brand name over 60 characters; an `in_stock` that is not true or false; a price outside 0-100000 or a `price_min` above `price_max`; neither or both of `path` and `url`, a path or link that is not a listing on Scan; neither or both of `id` and `url` on product, an `id` that is not an LN code, a `url` that is not a product link on Scan.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=scan-co-uk-api).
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
const { data: res } = await scavio.scan.search({ query: "rtx 5070", sort: "price_asc" });
const { data: list } = await scavio.scan.category({ path: "gaming/gpu-nvidia-gaming/geforce-rtx-5070-graphics-cards", in_stock: true, sort: "price_asc" });
const { data: product } = await scavio.scan.product({ id: "LN156892" });
const { data: hints } = await scavio.scan.suggestions({ query: "rtx 5070" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.scan.search(...)`, `client.scan.category(...)`, `client.scan.product(...)` and `client.scan.suggestions(...)`, with the same parameter names as keyword arguments: `client.scan.category(path="todayonly", sort="price_asc")`, `client.scan.product(id="LN156892")`, `client.scan.search(query="rtx 5070", page=2)`. Allow 60 s.

## MCP

The Scavio MCP server exposes the four endpoints as tools: `search_scan`, `get_scan_category`, `get_scan_product` and `get_scan_suggestions`. Scan is opt-in: add `scan` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,scan"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/scan-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=scan-co-uk-api), [category](https://scavio.dev/docs/scan-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=scan-co-uk-api), [product](https://scavio.dev/docs/scan-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=scan-co-uk-api), [suggestions](https://scavio.dev/docs/scan-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=scan-co-uk-api). Platform page: [scavio.dev/scan-api](https://scavio.dev/scan-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=scan-co-uk-api).
