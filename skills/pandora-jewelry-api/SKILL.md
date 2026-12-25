---
name: pandora-jewelry-api
description: Search the Pandora jewelry store, page through its categories and read charms, bracelets and rings with price in USD, regular price, metal, stones, rating, and every size with its availability as structured JSON. US store. 3 endpoints, 1 credit each.
version: 1.0.0
tags: pandora, pandora-jewelry, pandora-jewelry-api, jewelry, charms, bracelets, rings, jewelry-prices, product-data, product-search, ecommerce, retail, price-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/docs/pandora-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=pandora-jewelry-api
---

# Pandora Jewelry API - Product Search, Categories, Prices, Sizes

Read public product data from Pandora's US jewelry store (us.pandora.net) as JSON: charms, bracelets, rings and other jewelry. Search by words, page through a category, or open one product. This is Pandora the jewelry store, not the music service. Prices are in USD. Scavio is not affiliated with Pandora.

## When to trigger

Use this skill when the user asks to:
- Find Pandora charms, bracelets, bangles or rings by words
- List a Pandora jewelry category sorted by best sellers, newest or price
- Read a Pandora piece's price, regular price, metal, stones, rating or review count
- Check which sizes of a Pandora bracelet or ring are available online

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=pandora-jewelry-api) (50 free credits, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

Without a key every call answers `401`. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=pandora-jewelry-api); a key is created at signup, under API Keys. When credits run out the API answers `402` with a `billing_url`.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Failed calls and refused inputs are free; a page the store no longer has is charged.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/pandora/search` | 1 | Search by words: 28 products a page with price, regular price, metals, badges, image and link, plus the total number of results. |
| `POST /api/v1/pandora/category` | 1 | One category page by link or path: 28 products a page, the total, the breadcrumb and the subcategories. |
| `POST /api/v1/pandora/product` | 1 | One product by link or id: price, availability, description, metal, stones, images, rating, and every size with its price and availability. |

Search and category usually take 10 to 30 seconds, a product 2 to 20. Set a client timeout of 100 seconds on all three.

## Workflow

1. **Search** with `query`, or open a **category** such as `charms/clips`. Both take `sort_by` and `page`, and give 28 products a page.
2. Use a `path` from `breadcrumb` or `subcategories` to move up or down the categories, such as `charms`.
3. **Open a product** with its `product_id` or `url` for sizes, stones, description and rating. Search and category rows have none of these.

## Parameters

### `/search`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Search words, 1 to 100 characters. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `best_sellers`, `newest`, `price_asc`, `price_desc`. |
| `page` | integer | no | Page number, 1 to 100. Defaults to 1. |

### `/category`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `category` | string | yes | A Pandora category link, or its path as `subcategories[].path` or `breadcrumb[].path` gives it, such as `charms/clips`. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `best_sellers`, `newest`, `price_asc`, `price_desc`. |
| `page` | integer | no | Page number, 1 to 100. Defaults to 1. |

### `/product`

Send `url` or `product_id`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | no | A Pandora product link, such as `https://us.pandora.net/en/bracelets/bangles/pave-flower-charm-bangle/594481C01.html`. |
| `product_id` | string | no | Instead of `url`: `product_id` from a search or category row, such as `594481C01`. |

## Reading the response

The result is in `data`, next to `credits_used` and `credits_remaining`. Lists have `total`, `total_pages`, `count` and `products`.

- **Price.** `price` is what Pandora charges now and `regular_price` the struck price: 48.99 against 98 for the bangle below. `regular_price` is `null` when nothing is struck.
- **Metal and stone.** In search and category, `colors` are the metals offered (`Silver`). On a product, the metal is in `option` of each variant (`Sterling silver`) and in `features`, and `colors` is the color of the stones (`Clear`).
- **Sizes.** Each entry in `variants` is one size, such as `6.7 in`, with its own `sku`, `price` and `availability`.
- **Badges.** `badges` holds the labels Pandora shows, such as `LAST CHANCE`, `BEST SELLER` or `LIMITED EDITION`.
- **Ratings.** Only `/product` gives `rating` and `review_count`; they are `null` in search and category.
- **Unknown words.** Words that match nothing are answered with other products, and nothing in the answer says so. Check that the names fit the question before you use the rows.

## Example

```python
import requests

BASE = "https://api.scavio.dev/api/v1/pandora"
# Your key from https://scavio.dev. Load it from your secret store in real code.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

found = requests.post(f"{BASE}/search", headers=HEADERS, timeout=100,
    json={"query": "bangle", "sort_by": "best_sellers"}).json()["data"]
print(found["total"], "results")
for p in found["products"]:
    print(p["product_id"], p["price"], p["regular_price"], p["name"])

page = requests.post(f"{BASE}/category", headers=HEADERS, timeout=100,
    json={"category": "charms/clips", "page": 1}).json()["data"]
print(page["title"], page["total"], [s["path"] for s in page["subcategories"]])

item = requests.post(f"{BASE}/product", headers=HEADERS, timeout=100,
    json={"product_id": "594481C01"}).json()["data"]
for v in item["variants"]:
    print(v["color"], v["size"], v["price"], v["availability"])
```

Part of `data` for that product, read on 2026-12-25. `colors` and `variants` are cut here. Prices and availability change, so call again for current values.

```json
{
  "store": "Pandora",
  "country": "us",
  "currency": "USD",
  "product_id": "594481C01",
  "name": "Pavé Flower Charm Bangle",
  "brand": "Pandora",
  "url": "https://us.pandora.net/en/bracelets/bangles/pave-flower-charm-bangle/594481C01.html",
  "availability": "in_stock",
  "price": 48.99,
  "price_max": null,
  "regular_price": 98,
  "promo_price": null,
  "rating": 4.6,
  "review_count": 20,
  "colors": [
    "Clear"
  ],
  "variants": [
    {
      "sku": "594481C01-17",
      "color": null,
      "size": "6.7 in",
      "option": "Sterling silver",
      "price": 48.99,
      "regular_price": 98,
      "availability": "in_stock"
    },
    {
      "sku": "594481C01-19",
      "color": null,
      "size": "7.5 in",
      "option": "Sterling silver",
      "price": 48.99,
      "regular_price": 98,
      "availability": "in_stock"
    }
  ]
}
```

## Not available

- Review text. Only the rating and the review count are returned.
- Stock in a given store, store locations, delivery times or shipping cost. `availability` is for the online store.
- Other countries and currencies: the US store only, in USD.
- Engraving choices, and anything from the Pandora music service.

## Guardrails

- Never fabricate prices, ids, ratings, sizes or availability. Only return data the API returned.
- `null` means Pandora did not show the value there. It is not zero.
- Say when search results do not match the words asked for. Do not present them as matches.
- Every call costs 1 credit. Ask before opening many products or pages.
- Include the product link so the user can verify.

## Failure handling

- `400` means an invalid or missing parameter; the message names it. Not charged.
- `401` means the API key is invalid or missing.
- `404` means Pandora no longer has this page, or never had it. It is charged like a normal call, so do not retry it.
- A list with `count` 0 is an answer and is charged.
- `429` means a rate or usage limit. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=pandora-jewelry-api).
- `502` / `503` mean Pandora could not be read right now. Not charged; retry after a few seconds.

## SDKs

```bash
pip install scavio==0.142.0
npm install scavio@0.141.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; allow 100 s for each call
const scavio = new Scavio({ timeout: 100_000 });
const { data: found } = await scavio.pandora.search({ query: "bangle", sort_by: "best_sellers" });
const { data: page } = await scavio.pandora.category({ category: "charms/clips" });
const { data: item } = await scavio.pandora.product({ product_id: "594481C01" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=100)`) the same methods are `client.pandora.search(query="bangle", sort_by="best_sellers")`, `client.pandora.category(category="charms/clips")` and `client.pandora.product(product_id="594481C01")` or `client.pandora.product(url=...)`.

## MCP

The Scavio MCP server exposes the endpoints as tools: `search_pandora`, `get_pandora_category` and `get_pandora_product`. Pandora is opt-in: add `pandora` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 100 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.147.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,pandora"
      }
    }
  }
}
```

## Docs

- [Search Products](https://scavio.dev/docs/pandora-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=pandora-jewelry-api)
- [Browse a Category](https://scavio.dev/docs/pandora-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=pandora-jewelry-api)
- [Get Product](https://scavio.dev/docs/pandora-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=pandora-jewelry-api)
- [Pandora API overview](https://scavio.dev/pandora-jewelry-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=pandora-jewelry-api)
