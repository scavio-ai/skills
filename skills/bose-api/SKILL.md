---
name: bose-api
description: Search the Bose store, page through its categories and read headphones, speakers and soundbars with price in USD, regular price, features, colors, rating, review count and availability as structured JSON. US store. 3 endpoints, 2 credits each.
version: 1.0.0
tags: bose, bose-api, headphones, earbuds, speakers, soundbars, audio, headphone-prices, product-data, product-search, ecommerce, retail, price-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/docs/bose-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=bose-api
---

# Bose API - Headphones, Speakers, Prices, Categories, Ratings

Read public product data from the Bose US store (bose.com) as JSON: headphones, speakers, soundbars and accessories. Search by words, page through a category, or open one product. This reads the bose.com store; it does not control a Bose speaker. Prices are in USD. Scavio is not affiliated with Bose.

## When to trigger

Use this skill when the user asks to:
- Find Bose headphones, speakers, soundbars or accessories by words
- List a Bose category, such as all headphones
- Read a Bose product's price, regular price, features, rating or review count
- See which colors a Bose product comes in

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=bose-api) (50 free credits, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

Without a key every call answers `401`. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=bose-api); a key is created at signup, under API Keys. When credits run out the API answers `402` with a `billing_url`.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Failed calls and refused inputs are free; a page the store no longer has is charged.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/bose/search` | 2 | Search by words: up to 46 products a page with price, regular price, colors, image and link. The total number of results comes with page 1. |
| `POST /api/v1/bose/category` | 2 | One category page by link or path: 30 products a page, the total, the breadcrumb and the subcategories. |
| `POST /api/v1/bose/product` | 2 | One product by link or id: price, availability, description, features, images, rating, all colors, and the color the page opens on with its price. |

A call usually takes 3 to 27 seconds. Set a client timeout of 100 seconds on all three.

## Workflow

1. **Search** with `query`, or open a **category** such as `c/headphones`. The Bose range is small: that category held 6 products when captured, so one page often covers it.
2. Read `total` and `total_pages` from page 1 of a search; later pages give `null`. A later page can repeat an accessory, so drop rows whose `product_id` you already have.
3. **Open a product** with its `product_id` or `url` for features, rating and description. Search and category rows have none of these.

## Parameters

### `/search`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Search words, 1 to 100 characters. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `name_asc`, `name_desc`. |
| `page` | integer | no | Page number, 1 to 50. Defaults to 1. |

### `/category`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `category` | string | yes | A Bose category link, or its path as `subcategories[].path` or `breadcrumb[].path` gives it, such as `c/headphones`. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `name_asc`, `name_desc`. |
| `page` | integer | no | Page number, 1 to 50. Defaults to 1. |

### `/product`

Send `url` or `product_id`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | no | A Bose product link, such as `https://www.bose.com/p/headphones/bose-quietcomfort-headphones-2nd-gen/QC2G-HEADPHONEARN.html`. |
| `product_id` | string | no | Instead of `url`: `product_id` from a search or category row, such as `QC2G-HEADPHONEARN`. |

## Reading the response

The result is in `data`, next to `credits_used` and `credits_remaining`. Lists have `total`, `total_pages`, `count` and `products`.

- **Price.** `price` is what Bose charges now and `regular_price` the struck price: 219 against 359 for the headphones below.
- **Colors.** `colors` on a product lists every color. `variants` holds only the color the page opens on, and that is the only color with a price. Do not quote that price for another color.
- **Order.** There is no sort by price. To compare prices, read the rows and order them yourself.
- **Two rows, one style.** A category can list two colors of one product as two rows, each with its own price.
- **Ratings.** Only `/product` gives `rating` and `review_count`; they are `null` in search and category.

## Example

```python
import requests

BASE = "https://api.scavio.dev/api/v1/bose"
# Your key from https://scavio.dev. Load it from your secret store in real code.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

found = requests.post(f"{BASE}/search", headers=HEADERS, timeout=100,
    json={"query": "speaker", "sort_by": "name_asc"}).json()["data"]
print(found["total"], "results")
for p in found["products"]:
    print(p["product_id"], p["price"], p["regular_price"], p["name"])

page = requests.post(f"{BASE}/category", headers=HEADERS, timeout=100,
    json={"category": "c/headphones", "page": 1}).json()["data"]
print(page["title"], page["total"], [s["path"] for s in page["subcategories"]])

item = requests.post(f"{BASE}/product", headers=HEADERS, timeout=100,
    json={"product_id": "QC2G-HEADPHONEARN"}).json()["data"]
for v in item["variants"]:
    print(v["color"], v["size"], v["price"], v["availability"])
```

Part of `data` for that product, read on 2026-12-25. `colors` and `variants` are cut here. Prices and availability change, so call again for current values.

```json
{
  "store": "Bose",
  "country": "us",
  "currency": "USD",
  "product_id": "QC2G-HEADPHONEARN",
  "name": "Bose QuietComfort Headphones (2nd Gen)",
  "brand": "Bose",
  "url": "https://www.bose.com/p/headphones/bose-quietcomfort-headphones-2nd-gen/QC2G-HEADPHONEARN.html",
  "availability": "in_stock",
  "price": 219,
  "price_max": null,
  "regular_price": 359,
  "promo_price": null,
  "rating": 4.5,
  "review_count": 45,
  "colors": [
    "Black",
    "White Smoke",
    "Sky Pink"
  ],
  "variants": [
    {
      "sku": "QC2G-HEADPHONEARN-SKYPNK-WW",
      "color": "Sky Pink",
      "size": null,
      "option": null,
      "price": 219,
      "regular_price": 359,
      "availability": "in_stock"
    }
  ]
}
```

## Not available

- Review text. Only the rating and the review count are returned.
- Stock in a given store, store locations, delivery times or shipping cost. `availability` is for the online store.
- Other countries and currencies: the US store only, in USD.
- A price for each color, or a sort by price.
- Speaker control, app settings, manuals and support.

## Guardrails

- Never fabricate prices, ids, ratings, sizes or availability. Only return data the API returned.
- `null` means Bose did not show the value there. It is not zero.
- Every call costs 2 credits. Ask before opening many products or pages.
- Include the product link so the user can verify.

## Failure handling

- `400` means an invalid or missing parameter; the message names it. Not charged.
- `401` means the API key is invalid or missing.
- `404` means Bose no longer has this page, or never had it. It is charged like a normal call, so do not retry it.
- A list with `count` 0 is an answer and is charged.
- `429` means a rate or usage limit. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=bose-api).
- `502` / `503` mean Bose could not be read right now. Not charged; retry after a few seconds.

## SDKs

```bash
pip install scavio==0.142.0
npm install scavio@0.141.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; allow 100 s for each call
const scavio = new Scavio({ timeout: 100_000 });
const { data: found } = await scavio.bose.search({ query: "speaker", sort_by: "name_asc" });
const { data: page } = await scavio.bose.category({ category: "c/headphones" });
const { data: item } = await scavio.bose.product({ product_id: "QC2G-HEADPHONEARN" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=100)`) the same methods are `client.bose.search(query="speaker", sort_by="name_asc")`, `client.bose.category(category="c/headphones")` and `client.bose.product(product_id="QC2G-HEADPHONEARN")` or `client.bose.product(url=...)`.

## MCP

The Scavio MCP server exposes the endpoints as tools: `search_bose`, `get_bose_category` and `get_bose_product`. Bose is opt-in: add `bose` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 100 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.147.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,bose"
      }
    }
  }
}
```

## Docs

- [Search Products](https://scavio.dev/docs/bose-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=bose-api)
- [Browse a Category](https://scavio.dev/docs/bose-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=bose-api)
- [Get Product](https://scavio.dev/docs/bose-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=bose-api)
- [Bose API overview](https://scavio.dev/bose-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=bose-api)
