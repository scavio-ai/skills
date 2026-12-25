---
name: world-market-api
description: Search World Market, page through its categories and read products with price in USD, sale and regular price, rating, review count, availability and every color or size option as structured JSON. Home decor, furniture, rugs, food and drink from the US store. 3 endpoints, 1 credit each.
version: 1.0.0
tags: world-market, world-market-api, cost-plus-world-market, home-decor, furniture-prices, rugs, product-data, product-search, ecommerce, retail, price-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/docs/worldmarket-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=world-market-api
---

# World Market API - Product Search, Categories, Prices, Ratings

Read public product data from World Market's US store (worldmarket.com) as JSON: home decor, furniture, rugs, food and drink. Search by words, page through a category, or open one product. Prices are in USD. Scavio is not affiliated with World Market.

## When to trigger

Use this skill when the user asks to:
- Find furniture, rugs, kitchenware, decor, food or drink at World Market by words
- List a World Market category sorted by top sellers, newest, rating or price
- Read a World Market product's price, sale price, rating or review count
- Check which colors or options of a World Market product are in stock online, and what each one costs

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=world-market-api) (50 free credits, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

Without a key every call answers `401`. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=world-market-api); a key is created at signup, under API Keys. When credits run out the API answers `402` with a `billing_url`.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Failed calls and refused inputs are free; a page the store no longer has is charged.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/worldmarket/search` | 1 | Search by words: 60 products a page with price, regular price, rating, review count, badges, image and link, plus the total number of results. |
| `POST /api/v1/worldmarket/category` | 1 | One category page by link or path: 60 products a page, the total, the breadcrumb and the subcategories. |
| `POST /api/v1/worldmarket/product` | 1 | One product by link or id: price, availability, description, images, rating, breadcrumb and every option with its own price and availability. |

A call usually takes 5 to 20 seconds. Set a client timeout of 100 seconds on all three.

## Workflow

1. **Search** with `query`, or open a **category** such as `c/rugs/rugs-by-style/wool-rugs`. Both take `sort_by` and `page`, and give 60 products a page.
2. A top category such as `c/rugs` lists its subcategories and no products. Take a `path` from `subcategories` and call `/category` again.
3. **Open a product** with its `product_id` or `url` for the description, all images and the options.

## Parameters

### `/search`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Search words, 1 to 100 characters. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `top_sellers`, `newest`, `rating`, `price_asc`, `price_desc`. |
| `page` | integer | no | Page number, 1 to 100. Defaults to 1. |

### `/category`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `category` | string | yes | A World Market category link, or its path as `subcategories[].path` or `breadcrumb[].path` gives it, such as `c/rugs/rugs-by-style/wool-rugs`. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `top_sellers`, `newest`, `rating`, `price_asc`, `price_desc`. |
| `page` | integer | no | Page number, 1 to 100. Defaults to 1. |

### `/product`

Send `url` or `product_id`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | no | A World Market product link, such as `https://www.worldmarket.com/p/bistro-distressed-wood-dining-chair-set-of-2-10360.html`. |
| `product_id` | string | no | Instead of `url`: `product_id` from a search or category row, such as `10360`. |

## Reading the response

The result is in `data`, next to `credits_used` and `credits_remaining`. Lists have `total`, `total_pages`, `count` and `products`.

- **Price.** `price` is what World Market charges now. When the options of a product differ in price, `price` is the lowest and `price_max` the highest: the Bistro dining chair set runs from 159.98 to 399.98.
- **Sale.** `regular_price` is the struck price next to a lower one. It is `null` when nothing is struck. Options in `variants` carry `price` only.
- **Options.** Each entry in `variants` has `sku`, `color`, `size`, `option`, `price` and `availability`. The lowest price can belong to an option that is out of stock, so read `availability` before quoting it.
- **Ratings.** Search, category and product all give `rating` and `review_count` where World Market shows them.
- **Empty fields.** `brand` is `null` and `features` is empty for World Market; the details are in `description`. List rows have no `colors`.

## Example

```python
import requests

BASE = "https://api.scavio.dev/api/v1/worldmarket"
# Your key from https://scavio.dev. Load it from your secret store in real code.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

found = requests.post(f"{BASE}/search", headers=HEADERS, timeout=100,
    json={"query": "coffee mug", "sort_by": "rating"}).json()["data"]
print(found["total"], "results")
for p in found["products"]:
    print(p["product_id"], p["price"], p["regular_price"], p["name"])

page = requests.post(f"{BASE}/category", headers=HEADERS, timeout=100,
    json={"category": "c/rugs/rugs-by-style/wool-rugs", "page": 1}).json()["data"]
print(page["title"], page["total"], [s["path"] for s in page["subcategories"]])

item = requests.post(f"{BASE}/product", headers=HEADERS, timeout=100,
    json={"product_id": "10360"}).json()["data"]
for v in item["variants"]:
    print(v["color"], v["size"], v["price"], v["availability"])
```

Part of `data` for that product, read on 2026-12-25. Prices and availability change, so call again for current values.

```json
{
  "store": "World Market",
  "country": "us",
  "currency": "USD",
  "product_id": "10360",
  "name": "Bistro Distressed Wood Dining Chair Set of 2",
  "brand": null,
  "url": "https://www.worldmarket.com/p/bistro-distressed-wood-dining-chair-set-of-2-10360.html",
  "availability": "in_stock",
  "price": 159.98,
  "price_max": 399.98,
  "regular_price": null,
  "promo_price": null,
  "rating": 4.02,
  "review_count": 54,
  "colors": [
    "Blackwash",
    "Light Walnut"
  ],
  "variants": [
    {
      "sku": "574146",
      "color": "Blackwash",
      "size": null,
      "option": null,
      "price": 159.98,
      "regular_price": null,
      "availability": "out_of_stock"
    },
    {
      "sku": "433870",
      "color": "Light Walnut",
      "size": null,
      "option": null,
      "price": 399.98,
      "regular_price": null,
      "availability": "in_stock"
    }
  ]
}
```

## Not available

- Review text. Only the rating and the review count are returned.
- Stock in a given store, store locations, delivery times or shipping cost. `availability` is for the online store.
- Other countries and currencies: the US store only, in USD.
- Search suggestions, sale flyers or coupons.

## Guardrails

- Never fabricate prices, ids, ratings, sizes or availability. Only return data the API returned.
- `null` means World Market did not show the value there. It is not zero.
- Every call costs 1 credit. Ask before opening many products or pages.
- Include the product link so the user can verify.

## Failure handling

- `400` means an invalid or missing parameter; the message names it. Not charged.
- `401` means the API key is invalid or missing.
- `404` means World Market no longer has this page, or never had it. It is charged like a normal call, so do not retry it.
- A list with `count` 0 is an answer and is charged.
- `429` means a rate or usage limit. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=world-market-api).
- `502` / `503` mean World Market could not be read right now. Not charged; retry after a few seconds.

## SDKs

```bash
pip install scavio==0.142.0
npm install scavio@0.141.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; allow 100 s for each call
const scavio = new Scavio({ timeout: 100_000 });
const { data: found } = await scavio.worldmarket.search({ query: "coffee mug", sort_by: "rating" });
const { data: page } = await scavio.worldmarket.category({ category: "c/rugs/rugs-by-style/wool-rugs" });
const { data: item } = await scavio.worldmarket.product({ product_id: "10360" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=100)`) the same methods are `client.worldmarket.search(query="coffee mug", sort_by="rating")`, `client.worldmarket.category(category="c/rugs/rugs-by-style/wool-rugs")` and `client.worldmarket.product(product_id="10360")` or `client.worldmarket.product(url=...)`.

## MCP

The Scavio MCP server exposes the endpoints as tools: `search_worldmarket`, `get_worldmarket_category` and `get_worldmarket_product`. World Market is opt-in: add `worldmarket` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 100 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.147.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,worldmarket"
      }
    }
  }
}
```

## Docs

- [Search Products](https://scavio.dev/docs/worldmarket-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=world-market-api)
- [Browse a Category](https://scavio.dev/docs/worldmarket-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=world-market-api)
- [Get Product](https://scavio.dev/docs/worldmarket-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=world-market-api)
- [World Market API overview](https://scavio.dev/world-market-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=world-market-api)
