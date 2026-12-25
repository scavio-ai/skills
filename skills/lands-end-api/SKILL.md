---
name: lands-end-api
description: Search Lands' End, page through its categories and read clothing with price in USD, regular price, promo code price, rating, and every color and size with its own price and availability as structured JSON. Clothing, swimwear, outerwear and home from the US store. 3 endpoints, 1 credit each.
version: 1.0.0
tags: lands-end, lands-end-api, landsend, clothing, swimwear, outerwear, apparel, clothing-prices, promo-price, product-data, product-search, ecommerce, retail, price-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/docs/landsend-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=lands-end-api
---

# Lands' End API - Product Search, Prices, Promo Prices, Sizes

Read public product data from the Lands' End US store (landsend.com) as JSON: clothing, swimwear, outerwear and home. Search by words, page through a category, or open one product with every color and size. Prices are in USD. Scavio is not affiliated with Lands' End.

## When to trigger

Use this skill when the user asks to:
- Find Lands' End clothing, swimwear, outerwear or home products by words
- List a Lands' End category sorted by newest, price, biggest discount or rating
- Read a Lands' End product's price, regular price, price with the current promo code, or rating
- Check which colors and sizes of a Lands' End product are available online, and what each one costs

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=lands-end-api) (50 free credits, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

Without a key every call answers `401`. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=lands-end-api); a key is created at signup, under API Keys. When credits run out the API answers `402` with a `billing_url`.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Failed calls and refused inputs are free; a page the store no longer has is charged.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/landsend/search` | 1 | Search by words: the first 96 matches by relevance with price, regular price, colors, image and link, plus the total number of results. No second page and no other order. |
| `POST /api/v1/landsend/category` | 1 | One category page by link or path: 48 products a page with price, promo price, rating and colors, the total, the breadcrumb and the subcategories. |
| `POST /api/v1/landsend/product` | 1 | One product by link or id: price, promo price, availability, description, features, images, rating, and every color and size with its own price and availability. |

A search usually takes 13 to 30 seconds, a category or product 10 to 60. Set a client timeout of 100 seconds on all three.

## Workflow

1. **Search** with `query` to find products by words. It returns the first 96 matches only, even when `total` is higher (627 for `swimsuit`).
2. To page or sort, use a **category** such as `shop/new-arrivals/S-013-xec`, 48 products a page. Take narrower paths from `subcategories`, such as `shop/mens/S-y5b-013-xec`. Copy paths exactly as given.
3. **Open a product** with its `product_id` or `url` for colors, sizes and what each one costs.

## Parameters

### `/search`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Search words, 1 to 100 characters. |
| `sort_by` | string | no | Only `relevance`, which is the default. |
| `page` | integer | no | Only `1`. Lands' End gives no further page of a search. |

### `/category`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `category` | string | yes | A Lands' End category link, or its path as `subcategories[].path` or `breadcrumb[].path` gives it, such as `shop/new-arrivals/S-013-xec`. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `newest`, `price_asc`, `price_desc`, `biggest_discount`, `top_rated`. |
| `page` | integer | no | Page number, 1 to 100. Defaults to 1. |

### `/product`

Send `url` or `product_id`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | no | A Lands' End product link, such as `https://www.landsend.com/products/mens-super-t-long-sleeve-t-shirt/id_130670`. |
| `product_id` | string | no | Instead of `url`: `product_id` from a search or category row, such as `130670`. |

## Reading the response

The result is in `data`, next to `credits_used` and `credits_remaining`. Lists have `total`, `total_pages`, `count` and `products`.

- **Price.** `price` is what Lands' End charges now, without a code; `price_max` is the top when colors or sizes differ. `regular_price` is the struck price.
- **Promo price.** `promo_price` is the price with the store's current promo code: 13.99 next to a `price` of 34.99 for the T-shirt below. Never call it the price. Say that it needs the store's code, and that the code is not in the answer.
- **Variants.** Each entry in `variants` is one color and size with `sku`, `price`, `regular_price`, `promo_price` and `availability`. `option` is the fit, such as `Regular`. Quote the variant when the user names a color or size: that T-shirt costs 39.95 in Tourmaline and starts at 34.99.
- **Search rows are thinner.** `rating`, `review_count` and `promo_price` come from category and product only; they are `null` in search.
- **Sold out.** A product with nothing left to buy has no price and no variants.
- **Unknown words.** Words that match nothing are answered with other products, and nothing in the answer says so. Check that the names fit the question before you use the rows.

## Example

```python
import requests

BASE = "https://api.scavio.dev/api/v1/landsend"
# Your key from https://scavio.dev. Load it from your secret store in real code.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

found = requests.post(f"{BASE}/search", headers=HEADERS, timeout=100,
    json={"query": "swimsuit"}).json()["data"]
print(found["total"], "results")
for p in found["products"]:
    print(p["product_id"], p["price"], p["regular_price"], p["name"])

page = requests.post(f"{BASE}/category", headers=HEADERS, timeout=100,
    json={"category": "shop/new-arrivals/S-013-xec", "sort_by": "price_asc", "page": 1}).json()["data"]
print(page["title"], page["total"], [s["path"] for s in page["subcategories"]])

item = requests.post(f"{BASE}/product", headers=HEADERS, timeout=100,
    json={"product_id": "130670"}).json()["data"]
for v in item["variants"]:
    print(v["color"], v["size"], v["price"], v["availability"])
```

Part of `data` for that product, read on 2026-12-25. `colors` and `variants` are cut here. Prices and availability change, so call again for current values.

```json
{
  "store": "Lands' End",
  "country": "us",
  "currency": "USD",
  "product_id": "130670",
  "name": "Men's Super-T Long Sleeve T-Shirt",
  "brand": "Lands' End",
  "url": "https://www.landsend.com/products/mens-super-t-long-sleeve-t-shirt/id_130670",
  "availability": "in_stock",
  "price": 34.99,
  "price_max": 39.95,
  "regular_price": 39.95,
  "promo_price": 13.99,
  "rating": 4.4,
  "review_count": 1548,
  "colors": [
    "Tourmaline",
    "Radiant Navy",
    "Black"
  ],
  "variants": [
    {
      "sku": "6396784",
      "color": "Tourmaline",
      "size": "S 34-36",
      "option": "Regular",
      "price": 39.95,
      "regular_price": null,
      "promo_price": 23.97,
      "availability": "in_stock"
    },
    {
      "sku": "6395810",
      "color": "Tourmaline",
      "size": "M 38-40",
      "option": "Regular",
      "price": 39.95,
      "regular_price": null,
      "promo_price": 23.97,
      "availability": "in_stock"
    }
  ]
}
```

## Not available

- Review text. Only the rating and the review count are returned.
- Stock in a given store, store locations, delivery times or shipping cost. `availability` is for the online store.
- Other countries and currencies: the US store only, in USD.
- The promo code itself.
- A second page or another order of a search.

## Guardrails

- Never fabricate prices, ids, ratings, sizes or availability. Only return data the API returned.
- `null` means Lands' End did not show the value there. It is not zero.
- Never present `promo_price` as the price without saying that it needs the store's promo code.
- Say when search results do not match the words asked for. Do not present them as matches.
- Every call costs 1 credit. Ask before opening many products or pages.
- Include the product link so the user can verify.

## Failure handling

- `400` means an invalid or missing parameter; the message names it. Not charged.
- `401` means the API key is invalid or missing.
- `404` means Lands' End no longer has this page, or never had it. It is charged like a normal call, so do not retry it.
- A list with `count` 0 is an answer and is charged.
- `429` means a rate or usage limit. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=lands-end-api).
- `502` / `503` mean Lands' End could not be read right now. Not charged; retry after a few seconds.

## SDKs

```bash
pip install scavio==0.142.0
npm install scavio@0.141.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; allow 100 s for each call
const scavio = new Scavio({ timeout: 100_000 });
const { data: found } = await scavio.landsend.search({ query: "swimsuit" });
const { data: page } = await scavio.landsend.category({ category: "shop/new-arrivals/S-013-xec", sort_by: "price_asc" });
const { data: item } = await scavio.landsend.product({ product_id: "130670" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=100)`) the same methods are `client.landsend.search(query="swimsuit")`, `client.landsend.category(category="shop/new-arrivals/S-013-xec", sort_by="price_asc")` and `client.landsend.product(product_id="130670")` or `client.landsend.product(url=...)`.

## MCP

The Scavio MCP server exposes the endpoints as tools: `search_landsend`, `get_landsend_category` and `get_landsend_product`. Lands' End is opt-in: add `landsend` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 100 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.147.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,landsend"
      }
    }
  }
}
```

## Docs

- [Search Products](https://scavio.dev/docs/landsend-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=lands-end-api)
- [Browse a Category](https://scavio.dev/docs/landsend-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=lands-end-api)
- [Get Product](https://scavio.dev/docs/landsend-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=lands-end-api)
- [Lands' End API overview](https://scavio.dev/lands-end-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=lands-end-api)
