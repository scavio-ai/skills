---
name: temu-api
description: Search Temu's US store and read products with price in USD, original price, discount, rating, units sold, every variant with its own price and stock, specifications, images and the shop as structured JSON. 2 endpoints, 5 credits a search and 8 a product; nothing found is free.
version: 1.0.0
tags: temu, temu-api, temu-product-data, temu-prices, temu-search, ecommerce, marketplace, product-data, product-search, variants, stock, seller-data, price-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/docs/temu-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=temu-api
---

# Temu API - Product Search, Prices, Variants, Stock, Shop Data

Read public product data from Temu's US store as JSON: product search, and one product with its variants, stock, specifications and shop. Prices are in USD and text is in English. Scavio is not affiliated with Temu.

## When to trigger

Use this skill when the user asks to:
- Find products on Temu by words, sorted by relevance, popularity, newest or price
- Read a Temu product's price, original price, discount, rating or units sold
- Check which colors, sizes or models of a Temu product are in stock, and what each one costs
- Read a Temu product's specifications, brand, categories, images or videos
- Check the shop behind a Temu product: rating, followers, number of products, sales

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=temu-api) (50 free credits, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

Without a key every call answers `401`. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=temu-api); a key is created at signup, under API Keys. When credits run out the API answers `402` with a `billing_url`.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Nothing found, refused inputs and failed calls are free.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/temu/search` | 5 | Search Temu's US store: title, price in USD, original price, discount, rating, review count, units sold, shop id, image and link. Usually 10 to 20 products, 40 at most. There is no second page and no price filter. |
| `POST /api/v1/temu/product` | 8 | One product by link or id: price in USD, discount, brand, categories, images, videos, specifications, every variant with its own price and stock, rating, units sold, and the shop with its rating, followers and sales. |

A search usually takes 17 to 75 seconds and a product 5 to 25. Set a client timeout of 100 seconds or more on both.

## Workflow

1. **Search** with `query`. Each row has `product_id` and `url`.
2. **Open a product** with that `product_id` or `url` for variants, stock, specifications and the shop. A search row has none of these.

## Parameters

### `/search`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Search words, 1 to 200 characters. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `popular`, `newest`, `price_asc`, `price_desc`. |

### `/product`

Send `url` or `product_id`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | no | Temu product link, with `goods_id` or ending in `-g-<id>.html`. Short links are not read: open one first and send the address it leads to. |
| `product_id` | string | no | Instead of `url`: `product_id` from a search, 6 to 20 digits. |

## Reading the response

- **Price.** `price` is the headline price Temu shows. Each entry in `variants` has its own `price`, and it can be higher than the headline. Quote the variant's price when the user wants one color, size or model.
- **Units sold.** `sold_text` is the figure as shown by Temu ("200K+ sold"). `sold_count` is a number read from it and can differ. Quote `sold_text`.
- **Stock.** `variants[].stock` and `variants[].in_stock` are per variant; `purchase_limit` is the most one buyer can order.
- **Shop.** `/product` returns `shop` with `name`, `url`, `rating`, `follower_count`, `product_count`, `sold_count` and `sold_text`. A search row has only `shop_id`.

## Example

```python
import requests

BASE = "https://api.scavio.dev/api/v1/temu"
# Your key from https://scavio.dev. Load it from your secret store in real code.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

found = requests.post(f"{BASE}/search", headers=HEADERS, timeout=100,
    json={"query": "yoga mat", "sort_by": "popular"}).json()
for p in found["data"]["products"]:
    print(p["price"], p["currency"], p["sold_text"], p["title"])

item = requests.post(f"{BASE}/product", headers=HEADERS, timeout=100,
    json={"product_id": "601099519151014"}).json()["data"]
for v in item["variants"]:
    print(v["name"], v["price"], v["stock"])
```

## Not available

- Review text. Only the rating and the review count are returned.
- Categories to browse, and the product list of a shop.
- Other countries and currencies: the US store only.
- A second page of results, or a price filter. Use more exact words or another `sort_by` to see other products.

## Guardrails

- Never fabricate prices, ids, ratings, stock or shop names. Only return data the API returned.
- `null` means Temu did not show the value. It is not zero.
- Present `original_price` and `discount_percent` as shown by Temu.
- A search costs 5 credits and a product 8. Ask before opening many products.
- Include the product link so the user can verify.

## Failure handling

- `400` means an invalid or missing parameter; the message names it. Not charged.
- `401` means the API key is invalid or missing.
- `404` means Temu shows no product for this link or id. Not charged.
- A search with no match answers `200` with `count` 0 and costs 0 credits.
- `429` means a rate or usage limit. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=temu-api).
- `502` / `503` mean Temu could not be read right now. Not charged; retry after a few seconds.

## SDKs

```bash
pip install scavio==0.141.0
npm install scavio@0.140.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; a search can take 75 s, so allow 100 s
const scavio = new Scavio({ timeout: 100_000 });
const { data: found } = await scavio.temu.search({ query: "yoga mat", sort_by: "popular" });
const { data: item } = await scavio.temu.product({ product_id: "601099519151014" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=100)`) the same methods are `client.temu.search(query="yoga mat", sort_by="popular")` and `client.temu.product(product_id="601099519151014")` or `client.temu.product(url=...)`.

## MCP

The Scavio MCP server exposes both endpoints as tools: `search_temu` and `get_temu_product`. Temu is opt-in: add `temu` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 100 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.146.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,temu"
      }
    }
  }
}
```

## Docs

- [Search Products](https://scavio.dev/docs/temu-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=temu-api)
- [Get Product](https://scavio.dev/docs/temu-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=temu-api)
- [Temu API overview](https://scavio.dev/temu-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=temu-api)
