---
name: skechers-api
description: Search Skechers, page through its categories and read shoes with price in USD, regular price, rating, review count, colors, and every size with its width and availability as structured JSON. Shoes, clothing and accessories from the US store. 3 endpoints, 1 credit each.
version: 1.0.0
tags: skechers, skechers-api, shoes, sneakers, sandals, footwear, shoe-prices, shoe-sizes, product-data, product-search, ecommerce, retail, price-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/docs/skechers-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=skechers-api
---

# Skechers API - Shoe Search, Categories, Prices, Sizes, Colors

Read public product data from the Skechers US store (skechers.com) as JSON: shoes, clothing and accessories. Search by words, page through a category, or open one style in one color with its sizes. Prices are in USD. Scavio is not affiliated with Skechers.

## When to trigger

Use this skill when the user asks to:
- Find Skechers shoes, sandals, boots or clothing by words
- List a Skechers category sorted by best sellers, newest, biggest discount or price
- Read a Skechers style's price, regular price, rating or review count
- Check which sizes and widths of a Skechers style are available online in one color

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=skechers-api) (50 free credits, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

Without a key every call answers `401`. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=skechers-api); a key is created at signup, under API Keys. When credits run out the API answers `402` with a `billing_url`.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Failed calls and refused inputs are free; a page the store no longer has is charged.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/skechers/search` | 1 | Search by words: 24 products a page with price, regular price, colors, badges, image and link, plus the total number of results. |
| `POST /api/v1/skechers/category` | 1 | One category page by link or path: 24 products a page, the total, the breadcrumb and the subcategories. |
| `POST /api/v1/skechers/product` | 1 | One style in one color by link or id: price, availability, description, images, rating, the other color codes, and every size with its availability. |

A call usually takes 3 to 14 seconds. Set a client timeout of 100 seconds on all three.

## Workflow

1. **Search** with `query`, or open a **category** such as `women/shoes`. Both take `sort_by` and `page`, and give 24 products a page.
2. Narrow a category with a `path` from `subcategories`, such as `women/shoes/boots`.
3. **Open a product** with its `product_id` or `url` for sizes, width, rating and description. Search and category rows have none of these.
4. For another color, open the `product_id` of that color: `product_id` is the style and its color.

## Parameters

### `/search`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Search words, 1 to 100 characters. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `best_sellers`, `newest`, `biggest_discount`, `price_asc`, `price_desc`. |
| `page` | integer | no | Page number, 1 to 100. Defaults to 1. |

### `/category`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `category` | string | yes | A Skechers category link, or its path as `subcategories[].path` or `breadcrumb[].path` gives it, such as `women/shoes`. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `best_sellers`, `newest`, `biggest_discount`, `price_asc`, `price_desc`. |
| `page` | integer | no | Page number, 1 to 100. Defaults to 1. |

### `/product`

Send `url` or `product_id`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | no | A Skechers product link, such as `https://www.skechers.com/go-walk-arch-fit-2.0-sandal---exhilarate/140876_NAT.html`. |
| `product_id` | string | no | Instead of `url`: `product_id` from a search or category row: the style and its color, such as `140876_NAT`. |

## Reading the response

The result is in `data`, next to `credits_used` and `credits_remaining`. Lists have `total`, `total_pages`, `count` and `products`.

- **Price.** `price` is what Skechers charges now and `regular_price` the struck price: 39.99 against 70 for the sandal below. `price_max` is set when a row spans a range.
- **One color at a time.** `variants` are the sizes of the color you opened. `size` is the shoe size, `option` the width (`Medium`), `availability` is `in_stock` or `out_of_stock`. `sku` is `null`.
- **Colors.** On a product, `colors` holds color codes (`NAT`, `BBK`); on a search row it holds color names (`TAUPE`).
- **Ratings.** Only `/product` gives `rating` and `review_count`; they are `null` in search and category.
- **Unknown words.** Words that match nothing are answered with other products, and nothing in the answer says so. Check that the names fit the question before you use the rows.

## Example

```python
import requests

BASE = "https://api.scavio.dev/api/v1/skechers"
# Your key from https://scavio.dev. Load it from your secret store in real code.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

found = requests.post(f"{BASE}/search", headers=HEADERS, timeout=100,
    json={"query": "sandals", "sort_by": "best_sellers"}).json()["data"]
print(found["total"], "results")
for p in found["products"]:
    print(p["product_id"], p["price"], p["regular_price"], p["name"])

page = requests.post(f"{BASE}/category", headers=HEADERS, timeout=100,
    json={"category": "women/shoes", "page": 1}).json()["data"]
print(page["title"], page["total"], [s["path"] for s in page["subcategories"]])

item = requests.post(f"{BASE}/product", headers=HEADERS, timeout=100,
    json={"product_id": "140876_NAT"}).json()["data"]
for v in item["variants"]:
    print(v["color"], v["size"], v["price"], v["availability"])
```

Part of `data` for that product, read on 2026-12-25. `colors` and `variants` are cut here. Prices and availability change, so call again for current values.

```json
{
  "store": "Skechers",
  "country": "us",
  "currency": "USD",
  "product_id": "140876_NAT",
  "name": "GO WALK Arch Fit 2.0 Sandal - Exhilarate",
  "brand": "Skechers",
  "url": "https://www.skechers.com/go-walk-arch-fit-2.0-sandal---exhilarate/140876_NAT.html",
  "availability": "in_stock",
  "price": 39.99,
  "price_max": null,
  "regular_price": 70,
  "promo_price": null,
  "rating": 4.5,
  "review_count": 99,
  "colors": [
    "NAT",
    "BBK"
  ],
  "variants": [
    {
      "sku": null,
      "color": "NATURAL",
      "size": "5.0",
      "option": "Medium",
      "price": 39.99,
      "regular_price": 70,
      "availability": "in_stock"
    },
    {
      "sku": null,
      "color": "NATURAL",
      "size": "6.0",
      "option": "Medium",
      "price": 39.99,
      "regular_price": 70,
      "availability": "out_of_stock"
    }
  ]
}
```

## Not available

- Review text. Only the rating and the review count are returned.
- Stock in a given store, store locations, delivery times or shipping cost. `availability` is for the online store.
- Other countries and currencies: the US store only, in USD.
- Search suggestions or a size chart.

## Guardrails

- Never fabricate prices, ids, ratings, sizes or availability. Only return data the API returned.
- `null` means Skechers did not show the value there. It is not zero.
- Say when search results do not match the words asked for. Do not present them as matches.
- Every call costs 1 credit. Ask before opening many products or pages.
- Include the product link so the user can verify.

## Failure handling

- `400` means an invalid or missing parameter; the message names it. Not charged.
- `401` means the API key is invalid or missing.
- `404` means Skechers no longer has this page, or never had it. It is charged like a normal call, so do not retry it.
- A list with `count` 0 is an answer and is charged.
- `429` means a rate or usage limit. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=skechers-api).
- `502` / `503` mean Skechers could not be read right now. Not charged; retry after a few seconds.

## SDKs

```bash
pip install scavio==0.142.0
npm install scavio@0.141.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; allow 100 s for each call
const scavio = new Scavio({ timeout: 100_000 });
const { data: found } = await scavio.skechers.search({ query: "sandals", sort_by: "best_sellers" });
const { data: page } = await scavio.skechers.category({ category: "women/shoes" });
const { data: item } = await scavio.skechers.product({ product_id: "140876_NAT" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=100)`) the same methods are `client.skechers.search(query="sandals", sort_by="best_sellers")`, `client.skechers.category(category="women/shoes")` and `client.skechers.product(product_id="140876_NAT")` or `client.skechers.product(url=...)`.

## MCP

The Scavio MCP server exposes the endpoints as tools: `search_skechers`, `get_skechers_category` and `get_skechers_product`. Skechers is opt-in: add `skechers` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 100 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.147.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,skechers"
      }
    }
  }
}
```

## Docs

- [Search Products](https://scavio.dev/docs/skechers-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=skechers-api)
- [Browse a Category](https://scavio.dev/docs/skechers-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=skechers-api)
- [Get Product](https://scavio.dev/docs/skechers-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=skechers-api)
- [Skechers API overview](https://scavio.dev/skechers-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=skechers-api)
