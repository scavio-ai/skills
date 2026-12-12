---
name: revolve-api
description: Revolve API for REVOLVE's own US online store (www.revolve.com; women's and men's clothing, dresses, shoes, bags, designer brands and sale; USD) - what a Revolve dress, top or pair of shoes costs today as shown by Revolve, the price it shows now and the earlier price it shows struck through during a sale with the site's own price text, the brand, the department, the color and the style's other colors, the sizes the page lists in stock when the page shows them, and for one product every size with its own price and the site's sold-out, last-one, pre-order and final-sale flags, the estimated delivery window shown, the details list, the size the model wears and the product measurements (on 2026-12-12 the search "maxi dress" counted 886 items over 18 pages, the Amanda Uprichard Saladana Maxi Dress at 118 USD beside a struck-through 187; the sale listing Sale - All Sale Items sorted by price low to high counted 50,212 items, the first at $5 (FINAL SALE) beside $49; the LA FUORI Botanical Symphony Printed Bodycon Dress, style LFUO-WD76, read 504 USD beside 592 with sizes XS to L sold out, XL marked as the last one and the delivery window Dec 14 - Dec 16). Keyword search and one listing (a designer page, a sale page or a top-level listing such as dresses) by link or path, 50 rows a page with the site's total and page count, in the site's own order or sorted by newest, popular, price or designer; one product by style number or link. 3 endpoints, 2 credits each; usually 5 to 25 s, allow 60 s. No ratings or reviews, store stock, search suggestions, filters, other countries or ordering.
version: 1.0.0
tags: revolve, revolve-api, revolve-com, revolve-clothing, revolve-dresses, revolve-shoes, revolve-bags, revolve-sale, revolve-designers, revolve-prices, revolve-search, revolve-sizes, revolve-product-data, revolve-style-number, designer-clothing, designer-brands, dresses, maxi-dress, mini-dress, tops, jeans, swimwear, shoes, bags, womens-clothing, mens-clothing, sale, final-sale, sizes, colors, product-search, category-listing, product-data, fashion, ecommerce, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/revolve-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=revolve-api

---

# Revolve API (revolve.com) - Designer Clothing, Dress and Shoe Prices, Sale Prices, Sizes

Read REVOLVE's own US online store (www.revolve.com): women's and men's clothing, dresses, shoes, bags, designer brands and sale. Keyword search, one listing and one product in full. All three endpoints return structured JSON and cost 2 credits each.

**One market: the US, in USD.** The US store is the one served here. `country` is optional and accepts only `us`. Every answer carries `store` "Revolve", `country` "us" and `currency` "USD".

Revolve is a trademark of its owner. Scavio is not affiliated with or endorsed by Revolve or Revolve Group; this skill reads public pages of the store on request.

**The job this skill is for: what a Revolve item costs today, the earlier price the site shows struck through during a sale, and for one product every size with its own price and the site's own flags.** Search and listing rows carry `id` (the style number), `name`, `brand`, `department`, `url`, `image`, `price`, `price_text`, `was_price`, `was_price_text`, `color`, `category`, `sizes_in_stock`, `preorder_only` and `colors`. `/product` adds `title`, `in_stock`, `final_sale`, `estimated_delivery`, `colors` with the one selected, `size_count`, `available_sizes`, `sizes` with their own price and flags, `details`, `model_size`, `product_measurements` and `images`.

Six limits shape every answer, so say them plainly:
- **2 credits per call.** Every endpoint costs 2 credits. `credits_used` in the response is the truth. A not-found (`404`) and an empty page are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 5 to 25 s; allow 60 s.** Set that client timeout.
- **Prices as shown.** `price` is the price Revolve shows now and `was_price` the earlier price it shows struck through next to a sale price (null when it shows one price), both in USD. `price_text` and `was_price_text` are the site's own text (e.g. "$5 (FINAL SALE)"). Savings are never computed.
- **Sizes in stock on rows only when the page shows them.** On search and listing rows, `sizes_in_stock` lists the sizes the page shows in stock, for the rows its own list covers (at most the first 25 rows of page 1); it is null elsewhere, and rows outside that list also come with `color`, `category` and `preorder_only` null. For any row, `/product` gives every size with its flags.
- **Flags, not unit counts.** On `/product`, each size carries the site's `sold_out`, `last_one` (the site marks the last unit of a size), `preorder` and `final_sale` flags. Revolve shows no unit counts, so none are returned. `available_sizes` lists the sizes not sold out.
- **Listings: designer pages, sale pages and top-level listings.** `/category` reads a designer page, a sale page or a top-level listing such as dresses. Some sub-listings cannot be read here and answer an unbilled `502`; use search, a designer page or a sale page instead.

Not available: ratings and reviews, store stock (Revolve shows none), search suggestions, filters and facets, other countries, price history and ordering.

Why this skill: no account or sign-in is needed. It reads the public pages of the store on request and returns them as structured JSON.

See also: `ssense-api` for SSENSE, `saks-fifth-avenue-api` for Saks Fifth Avenue, `nordstrom-product-data` for Nordstrom, `michael-kors-api` for Michael Kors and `ugg-api` for UGG. Compare prices only with each answer's date.

## When to trigger

Use this skill when the user asks to:
- Search Revolve for dresses, tops, jeans, swimwear, shoes or bags by name, brand or keyword (e.g. maxi dress), with the price and the struck-through price as shown, sorted by newest, popular, price or designer
- List one Revolve listing (a designer page, a sale page, or a top-level listing such as dresses) by its link or path, with the site's total and page count
- Read one Revolve product by style number or link: the price and struck-through price as shown, every size with its own price and the sold-out, last-one, pre-order and final-sale flags, the colors, the estimated delivery window shown, details, the size the model wears and product measurements

Do not use it for ratings or reviews, store stock, search suggestions, filtered listings, Revolve stores outside the US, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=revolve-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=revolve-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Revolve call costs 2 credits, so 50 credits cover 25 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Usually 5 to 25 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/revolve/search` | What the store's own search finds for the words typed: 50 rows a page with the site's total and page count, in the site's order or one of its sorts; each row's style number, name, brand, department, price as shown, the struck-through price during a sale, the color, category, the style's other colors and, when the page shows them, the sizes in stock | 2 |
| `POST /api/v1/revolve/category` | One listing by its link or path: a designer page, a sale page or a top-level listing such as dresses. 50 rows a page with the listing's title, the site's total and page count, the same row fields and sorts as search (sale listings add `newest_markdowns`) | 2 |
| `POST /api/v1/revolve/product` | One product by its style number or link: name, brand, category, the price as shown and the struck-through price during a sale, in-stock, pre-order-only and final-sale flags, the estimated delivery window shown, the colors, every size with its own price and the sold-out, last-one, pre-order and final-sale flags, details, the size the model wears, product measurements and images | 2 |

## Workflow

1. **Find the items.** `/search` with a `query`, or `/category` with a listing `url` or `path` (a designer page, a sale page or a top-level listing; its path ends in `/br/` and a six-character id, e.g. `dresses/br/a8e981`).
2. **Sort and page.** Add a `sort` from `sorts` of a previous answer and a `page`; `total_pages` says how many there are and `has_more` whether another page follows.
3. **Read a product.** `/product` with `id` (`items[].id` of search or category, the style number) or with one product `url`.
4. **Another color.** Each color is its own style number: send an `id` from `colors[].id`.
5. **Answer.** Quote `price` and `was_price` (or `price_text` and `was_price_text`) as Revolve shows them in USD, each size's flags in the site's own terms, and the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. The words typed into the store's search box, up to 100 characters, with at least one letter or digit, e.g. `maxi dress` |
| `sort` | `featured` (default, the site's own order), `newest`, `popular`, `price_asc`, `price_desc` or `designer` |
| `page` | The page of results, 1-200 (default 1), 50 rows a page |
| `country` | Optional: `us`, the only market served (any other value is refused) |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `url` | A listing link on www.revolve.com: a designer page, a sale page or a top-level listing, e.g. `https://www.revolve.com/sale/all-sale-items/br/54cc7b/`. Send `url` or `path` |
| `path` | Or the same listing as a path, e.g. `dresses/br/a8e981`, `la-fuori/br/7a5c4c` or `sale/all-sale-items/br/54cc7b` |
| `sort` | As on search; sale listings also offer `newest_markdowns`. Each listing offers its own set, listed in `sorts` of the answer |
| `page`, `country` | As on search |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `id` | Revolve's style number: `items[].id` of search or category, or the code after `/dp/` in a product link, e.g. `LFUO-WD76`. Send `id` or `url` |
| `url` | Or one product link on www.revolve.com (it ends in `/dp/` and the style number) |
| `country` | As on search |

Send the query, paths, links and style numbers as strings and `page` as a number.

## Examples

All captured on 2026-12-12 on the US store. Links and images are left out.

### Search

`/search` with `{"query": "maxi dress"}`: `sort` "featured", `total` 886, `total_pages` 18, `count` 50, `has_more` true, `sorts` ["featured", "newest", "popular", "price_desc", "price_asc", "designer"]. Two rows, as shown by Revolve:

```json
[
  {
    "id": "AMAN-WD2373",
    "name": "Saladana Maxi Dress",
    "brand": "Amanda Uprichard",
    "department": "women",
    "price": 118,
    "price_text": "$118",
    "was_price": 187,
    "was_price_text": "$187",
    "color": "Ice Blue",
    "category": "Dresses: Strapless",
    "sizes_in_stock": ["L"],
    "preorder_only": false,
    "colors": []
  },
  {
    "id": "IAMR-WD93",
    "name": "Simone Maxi Dress",
    "brand": "I.AM.GIA",
    "department": "women",
    "price": 135,
    "price_text": "$135",
    "was_price": null,
    "was_price_text": null,
    "color": "Pink",
    "category": "Dresses: Maxi",
    "sizes_in_stock": ["XS", "M", "L"],
    "preorder_only": false,
    "colors": [{ "id": "IAMR-WD93", "name": "Pink" }, { "id": "IAMR-WD66", "name": "Black" }, { "id": "IAMR-WD151", "name": "Sand" }]
  }
]
```

Report it as "Revolve (revolve.com, US) shows 886 results for maxi dress; the Amanda Uprichard Saladana Maxi Dress (style AMAN-WD2373) at 118 USD as shown by Revolve beside a struck-through 187, size L listed in stock; the I.AM.GIA Simone Maxi Dress at 135 USD, also in Black and Sand". Rows past the page's own list came back with `sizes_in_stock`, `color` and `category` null.

### Category

`/category` with `{"url": "https://www.revolve.com/sale/all-sale-items/br/54cc7b/", "sort": "price_asc"}`: `title` "Sale - All Sale Items", `path` "/sale/all-sale-items/br/54cc7b/", `total` 50212, `total_pages` 1005, `count` 50, `sorts` ["featured", "newest_markdowns", "popular", "price_desc", "price_asc", "designer"]. The first row:

```json
{
  "id": "LIOR-WX19",
  "name": "Zuma Bottom",
  "brand": "LIONESS",
  "department": "women",
  "price": 5,
  "price_text": "$5 (FINAL SALE)",
  "was_price": 49,
  "was_price_text": "$49",
  "color": "Porcelain Stripe",
  "category": "Swimsuits & Cover-Ups: Bikini Bottoms: Brazilian",
  "sizes_in_stock": ["XL", "XXL"],
  "preorder_only": false,
  "colors": []
}
```

Report it as "Revolve's Sale - All Sale Items listing counts 50,212 items; sorted by price low to high, the first is the LIONESS Zuma Bottom (style LIOR-WX19) at $5 (FINAL SALE) as shown by Revolve beside a struck-through $49". Only pages 1 to 200 can be read, even where `total_pages` is higher.

### Product

`/product` with `{"id": "LFUO-WD76"}` (link, images and notes left out, sizes and details shortened):

```json
{
  "store": "Revolve",
  "country": "us",
  "currency": "USD",
  "requested": "LFUO-WD76",
  "product": {
    "id": "LFUO-WD76",
    "name": "Botanical Symphony Printed Bodycon Dress",
    "title": "Botanical Symphony Printed Bodycon Dress in Printed",
    "brand": "LA FUORI",
    "department": "women",
    "category": "Dresses > Maxi",
    "currency": "USD",
    "price": 504,
    "price_text": "$504",
    "was_price": 592,
    "was_price_text": "$592",
    "in_stock": true,
    "preorder_only": false,
    "final_sale": false,
    "estimated_delivery": "Dec 14 - Dec 16",
    "color": "Printed",
    "colors": [{ "id": "LFUO-WD76", "name": "Printed", "selected": true }],
    "size_count": 5,
    "available_sizes": ["XL"],
    "sizes": [
      { "size": "XS", "label": "XS (Sold Out)", "sold_out": true, "last_one": false, "preorder": false, "final_sale": false, "price": 504, "price_text": "$504", "was_price": 592, "was_price_text": "$592" },
      { "size": "XL", "label": "XL", "sold_out": false, "last_one": true, "preorder": false, "final_sale": false, "price": 504, "price_text": "$504", "was_price": 592, "was_price_text": "$592" }
    ],
    "details": ["100% recycled nylon", "Dry clean only", "Fully lined", "Made in India", "Revolve Style No. LFUO-WD76"],
    "model_size": "S",
    "product_measurements": ["Shoulder seam to hem measures approx 58\" in length"]
  }
}
```

Report it as "LA FUORI Botanical Symphony Printed Bodycon Dress on Revolve (revolve.com, US), style LFUO-WD76: 504 USD as shown by Revolve beside a struck-through 592; sizes XS, S, M and L sold out, XL marked by the site as the last one; estimated delivery Dec 14 - Dec 16 as the site shows it; the model wears size S". That answer listed 5 sizes, each with its own price.

A product or listing the store does not have is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def revolve(endpoint, body):
    # usually 5 to 25 s; allow 60 s
    r = requests.post(f"{BASE}/api/v1/revolve/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the store did not answer right now, or the listing cannot be read here
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Keyword search, price low to high (2 credits)
res = revolve("search", {"query": "maxi dress", "sort": "price_asc"})["data"]
print(res["total"], res["total_pages"], res["sort"], res["sorts"])
for i in res["items"]:
    print(i["id"], i["brand"], i["name"], i["price"], i["was_price"], i["sizes_in_stock"])

# 2. One listing by path, page 2 (2 credits)
cat = revolve("category", {"path": "dresses/br/a8e981", "page": 2})["data"]
print(cat["title"], cat["total"], cat["count"], cat["has_more"])

# 3. One product by style number (2 credits)
p = revolve("product", {"id": res["items"][0]["id"]})["data"]["product"]
print(p["brand"], p["name"], p["price"], p["was_price"], p["estimated_delivery"], p["available_sizes"])
for s in p["sizes"]:
    print(s["size"], s["price"], s["sold_out"], s["last_one"], s["preorder"], s["final_sale"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Revolve"), `country` ("us"), `currency` ("USD") and `notes` that restate the limits.

- **search** - `store`, `country`, `currency`, `query`, `sort`, `sort_requested`, `page`, `page_size`, `total`, `total_pages`, `count`, `has_more`, `items` [{`id`, `name`, `brand`, `department`, `url`, `image`, `price`, `price_text`, `was_price`, `was_price_text`, `color`, `category`, `sizes_in_stock`, `preorder_only`, `colors` [{`id`, `name`}]}], `sorts`, `notes`.
- **category** - `store`, `country`, `currency`, `requested`, `path`, `url`, `title`, then as search from `sort` on.
- **product** - `store`, `country`, `currency`, `requested`, `product` {`id`, `name`, `title`, `brand`, `department`, `category`, `url`, `currency`, `price`, `price_text`, `was_price`, `was_price_text`, `in_stock`, `preorder_only`, `final_sale`, `estimated_delivery`, `color`, `colors` [{`id`, `name`, `selected`, `url`}], `size_count`, `available_sizes`, `sizes` [{`size`, `label`, `sold_out`, `last_one`, `preorder`, `final_sale`, `price`, `price_text`, `was_price`, `was_price_text`}], `details`, `model_size`, `product_measurements`, `images`}, `notes`.

Prices are numbers in USD. `id` is Revolve's style number, the input for `/product`. `department` is the site's own department (`women`, `men` or `unisex`). `colors` on a row are the style's other colors the site shows, each by its own style number (often empty). `preorder_only` true means the item is offered on pre-order only. `sorts` lists the sorts the listing offers; when the `sort` asked for is not one of them, the rows come in the site's own order, `sort` shows the order applied, `sort_requested` the one asked for, and `notes` says so. A page past the last one comes back empty and `notes` says so. On `/product`, `label` is the site's own size label, `in_stock` whether any size can be bought, `final_sale` the site's final-sale flag, `estimated_delivery` the delivery window the site shows for the US, `model_size` the size the site says the model wears, and `product_measurements` the site's own measurement lines.

## Guardrails

- Name the store "Revolve (revolve.com, US)" on first mention and give every price in USD. Never call this an official Revolve API, and never suggest that Revolve or Revolve Group is involved: Scavio is not affiliated with or endorsed by Revolve or Revolve Group.
- Prices: every price is "as shown by Revolve" at the `fetched_at` time. Quote `was_price` and the price text only as the site shows them; never compute a saving, never call a price the lowest or a bargain.
- Sizes: quote the flags as the site's own marks at that moment. Never present them as a unit count or as store stock, never predict when a size or color will be back, and quote `estimated_delivery` exactly as written.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its colors and sizes at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for a size, a color or a price. Scavio does not store Revolve data: each call fetches the public page at the moment the request asks for it, with no response cache. Revolve's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by brand, name and style number; do not link to Revolve pages, and do not republish images, details or measurements at length.
- Read-only: this skill never signs in, never adds to a bag and never orders anything.
- Never fabricate prices, style numbers, sizes, flags or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("Revolve is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `502` on `/category` with "This Revolve listing cannot be read here (not charged). Use search, a designer page or a sale page instead." means that listing cannot be read here. It is not charged; do not retry it. Use search, a designer page or a sale page.
- `503` means the service is busy right now ("Revolve is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a style number the store does not have (`Revolve has no product ... (take id from search or category, or send a product link).`) or a listing it does not have (`Revolve shows no listing at ... (take a listing link from the site ...).`). Take style numbers and listing links from a previous answer rather than guessing them.
- An empty answer is charged too: no results for a search ("Revolve shows no results for this search."), or a page past the last one. `notes` says so.
- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, one over 100 characters or without a letter or digit; a `country` other than `us`; a `sort` outside the list; a `page` outside 1-200; neither or both of `url` and `path` (category) or `id` and `url` (product); a link or path that is not a listing on www.revolve.com (a path ending in `/br/` and a six-character id); an `id` that is not a style number; a `url` that is not a product link on www.revolve.com.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=revolve-api).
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
const { data: res } = await scavio.revolve.search({ query: "maxi dress", sort: "price_asc" });
const { data: list } = await scavio.revolve.category({ path: "sale/all-sale-items/br/54cc7b", sort: "newest_markdowns" });
const { data: product } = await scavio.revolve.product({ id: "LFUO-WD76" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.revolve.search(...)`, `client.revolve.category(...)` and `client.revolve.product(...)`, with the same parameter names as keyword arguments: `client.revolve.search(query="maxi dress", sort="newest")`, `client.revolve.category(path="la-fuori/br/7a5c4c")`, `client.revolve.product(id="LFUO-WD76")`. Allow 60 s.

## MCP

The Scavio MCP server exposes the three endpoints as tools: `search_revolve`, `get_revolve_category` and `get_revolve_product`. Revolve is opt-in: add `revolve` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,revolve"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/revolve-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=revolve-api), [category](https://scavio.dev/docs/revolve-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=revolve-api), [product](https://scavio.dev/docs/revolve-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=revolve-api). Platform page: [scavio.dev/revolve-api](https://scavio.dev/revolve-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=revolve-api).
