---
name: ralph-lauren-api
description: Search Ralph Lauren, page through its categories and read products with price in USD, price range, regular price, brand line, colors, rating, and the sizes of the color shown with their availability as structured JSON. Clothing, shoes, accessories and home from the US store. 3 endpoints, 2 credits each.
version: 1.0.0
tags: ralph-lauren, ralph-lauren-api, polo-ralph-lauren, polo-shirts, clothing, fashion, apparel, clothing-prices, product-data, product-search, ecommerce, retail, price-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/docs/ralphlauren-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=ralph-lauren-api
---

# Ralph Lauren API - Product Search, Categories, Prices, Sizes

Read public product data from the Ralph Lauren US store (ralphlauren.com) as JSON: clothing, shoes, accessories and home. Search by words, page through a category, or open one product with its colors and sizes. Prices are in USD. Scavio is not affiliated with Ralph Lauren.

## When to trigger

Use this skill when the user asks to:
- Find Ralph Lauren polo shirts, sweaters, shoes, accessories or home products by words
- List a Ralph Lauren category sorted by best sellers, newest, price or rating
- Read a Ralph Lauren product's price range, regular price, brand line, rating or review count
- Check which sizes of a Ralph Lauren product are available online in the color shown

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=ralph-lauren-api) (50 free credits, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

Without a key every call answers `401`. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=ralph-lauren-api); a key is created at signup, under API Keys. When credits run out the API answers `402` with a `billing_url`.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Failed calls and refused inputs are free; a page the store no longer has is charged.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/ralphlauren/search` | 2 | Search by words: 30 products a page with price range, regular price, brand line, colors, image and link, plus the total number of results. |
| `POST /api/v1/ralphlauren/category` | 2 | One category page by link or path: 30 products a page, the total, the breadcrumb and the subcategories. |
| `POST /api/v1/ralphlauren/product` | 2 | One product by link or id: price range, availability, description, features, images, rating, all colors, and the sizes of the color the page opens on. |

Search and category usually take 7 to 31 seconds, a product 8 to 40. Set a client timeout of 100 seconds on all three.

## Workflow

1. **Search** with `query`, or open a **category** such as `men-clothing-hoodies-sweatshirts`. Both take `sort_by` and `page`, and give 30 products a page.
2. In a category, `relevance` is the store's top sellers.
3. **Open a product** with its `product_id` or `url` for sizes, features and rating. Search and category rows have none of these.

## Parameters

### `/search`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Search words, 1 to 100 characters. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `best_sellers`, `newest`, `price_asc`, `price_desc`, `top_rated`. |
| `page` | integer | no | Page number, 1 to 100. Defaults to 1. |

### `/category`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `category` | string | yes | A Ralph Lauren category link, or its path as `subcategories[].path` or `breadcrumb[].path` gives it, such as `men-clothing-hoodies-sweatshirts`. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `best_sellers`, `newest`, `price_asc`, `price_desc`, `top_rated`. |
| `page` | integer | no | Page number, 1 to 100. Defaults to 1. |

### `/product`

Send `url` or `product_id`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | no | A Ralph Lauren product link, such as `https://www.ralphlauren.com/men-clothing-sweatshirts/luxury-jersey-quarter-zip-pullover/462516.html`. |
| `product_id` | string | no | Instead of `url`: `product_id` from a search or category row, such as `462516` or `401480-P`. |

## Reading the response

The result is in `data`, next to `credits_used` and `credits_remaining`. Lists have `total`, `total_pages`, `count` and `products`.

- **Price range.** Colors can differ in price. `price` is the lowest and `price_max` the highest: 69.99 to 135 for the pullover below, with `regular_price` 135.
- **Variants are one color.** `variants` are the sizes of the color the page opens on, with that color's price: Aviator Navy costs 135, not 69.99. `colors` lists all 13 colors. The answer does not say which color has the lowest price, so give the range. `sku` is `null`.
- **Collections.** The price of a collection is the range over its pieces.
- **Made to order.** A piece made to order has no price and no variants.
- **Brand.** `brand` is the line, such as `Polo Ralph Lauren`.
- **Ratings.** Only `/product` gives `rating` and `review_count`; they are `null` in search and category.

## Example

```python
import requests

BASE = "https://api.scavio.dev/api/v1/ralphlauren"
# Your key from https://scavio.dev. Load it from your secret store in real code.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

found = requests.post(f"{BASE}/search", headers=HEADERS, timeout=100,
    json={"query": "polo shirt", "sort_by": "top_rated"}).json()["data"]
print(found["total"], "results")
for p in found["products"]:
    print(p["product_id"], p["price"], p["regular_price"], p["name"])

page = requests.post(f"{BASE}/category", headers=HEADERS, timeout=100,
    json={"category": "men-clothing-hoodies-sweatshirts", "page": 1}).json()["data"]
print(page["title"], page["total"], [s["path"] for s in page["subcategories"]])

item = requests.post(f"{BASE}/product", headers=HEADERS, timeout=100,
    json={"product_id": "462516"}).json()["data"]
for v in item["variants"]:
    print(v["color"], v["size"], v["price"], v["availability"])
```

Part of `data` for that product, read on 2026-12-25. `colors` and `variants` are cut here. Prices and availability change, so call again for current values.

```json
{
  "store": "Ralph Lauren",
  "country": "us",
  "currency": "USD",
  "product_id": "462516",
  "name": "Luxury Jersey Quarter-Zip Pullover",
  "brand": "Polo Ralph Lauren",
  "url": "https://www.ralphlauren.com/men-clothing-sweatshirts/luxury-jersey-quarter-zip-pullover/462516.html",
  "availability": "in_stock",
  "price": 69.99,
  "price_max": 135,
  "regular_price": 135,
  "promo_price": null,
  "rating": 4.4,
  "review_count": 678,
  "colors": [
    "Parchment Cream",
    "Warm Brown Heather",
    "Café Tan Heather"
  ],
  "variants": [
    {
      "sku": null,
      "color": "Aviator Navy",
      "size": "XS",
      "option": null,
      "price": 135,
      "regular_price": null,
      "availability": "in_stock"
    },
    {
      "sku": null,
      "color": "Aviator Navy",
      "size": "S",
      "option": null,
      "price": 135,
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
- The price and sizes of each color. Only the color the page opens on is read.
- Custom and made to order prices.

## Guardrails

- Never fabricate prices, ids, ratings, sizes or availability. Only return data the API returned.
- `null` means Ralph Lauren did not show the value there. It is not zero.
- Never give the lowest price of a range as the price of a named color.
- Every call costs 2 credits. Ask before opening many products or pages.
- Include the product link so the user can verify.

## Failure handling

- `400` means an invalid or missing parameter; the message names it. Not charged.
- `401` means the API key is invalid or missing.
- `404` means Ralph Lauren no longer has this page, or never had it. It is charged like a normal call, so do not retry it.
- A list with `count` 0 is an answer and is charged.
- `429` means a rate or usage limit. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=ralph-lauren-api).
- `502` / `503` mean Ralph Lauren could not be read right now. Not charged; retry after a few seconds.

## SDKs

```bash
pip install scavio==0.142.0
npm install scavio@0.141.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; allow 100 s for each call
const scavio = new Scavio({ timeout: 100_000 });
const { data: found } = await scavio.ralphlauren.search({ query: "polo shirt", sort_by: "top_rated" });
const { data: page } = await scavio.ralphlauren.category({ category: "men-clothing-hoodies-sweatshirts" });
const { data: item } = await scavio.ralphlauren.product({ product_id: "462516" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=100)`) the same methods are `client.ralphlauren.search(query="polo shirt", sort_by="top_rated")`, `client.ralphlauren.category(category="men-clothing-hoodies-sweatshirts")` and `client.ralphlauren.product(product_id="462516")` or `client.ralphlauren.product(url=...)`.

## MCP

The Scavio MCP server exposes the endpoints as tools: `search_ralphlauren`, `get_ralphlauren_category` and `get_ralphlauren_product`. Ralph Lauren is opt-in: add `ralphlauren` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 100 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.147.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,ralphlauren"
      }
    }
  }
}
```

## Docs

- [Search Products](https://scavio.dev/docs/ralphlauren-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=ralph-lauren-api)
- [Browse a Category](https://scavio.dev/docs/ralphlauren-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=ralph-lauren-api)
- [Get Product](https://scavio.dev/docs/ralphlauren-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=ralph-lauren-api)
- [Ralph Lauren API overview](https://scavio.dev/ralph-lauren-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=ralph-lauren-api)
