---
name: shopee-api
description: Search Shopee in Singapore, Malaysia, the Philippines, Indonesia, Thailand, Vietnam, Taiwan and Brazil and read products, prices, SKUs with stock, reviews, shops, categories, trending searches and search suggestions as structured JSON. 8 endpoints, from 1 credit; nothing found is free.
version: 1.0.0
tags: shopee, ecommerce, marketplace, southeast-asia, singapore, malaysia, philippines, indonesia, thailand, vietnam, taiwan, brazil, product-data, product-search, reviews, seller-data, price-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/docs/shopee-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopee-api
---

# Shopee API - Product Search, Prices, SKUs, Reviews, Shops

Read public Shopee data from 8 stores as JSON: product search, one product, its specs and SKUs, reviews, shops, categories, trending searches and search suggestions. Prices come in each store's currency. Scavio is not affiliated with Shopee.

## When to trigger

Use this skill when the user asks to:
- Find products or compare prices on Shopee in one or more countries
- Read a Shopee product's price, description, images, attributes or SKUs
- Check which sizes or colors of a Shopee product are in stock
- Read Shopee reviews, by star rating or with photos
- Check a Shopee seller's rating, followers, age or cancellation rate
- See what people search for on Shopee, or get keyword ideas for a listing

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopee-api) (50 free credits, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

Without a key every call answers `401`. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopee-api); a key is created at signup, under API Keys. When credits run out the API answers `402` with a `billing_url`.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Nothing found, refused inputs and failed calls are free.

| Endpoint | Credits | Description |
|---|---|---|
| `POST /api/v1/shopee/search` | 10 per 20 products | Search one Shopee store: up to 100 products with title, price, currency, shop and item id, image, link and, where Shopee shows them, original price, discount, rating, units sold and location. There is no second page. |
| `POST /api/v1/shopee/product` | 3 | One Shopee product by link or ids: title, description, price, currency, rating, review count, image, shop and variants. Shopee hides the price of some products; price is then null. Not available for Taiwan: use the specs there. |
| `POST /api/v1/shopee/product/specs` | 1 | What a Shopee product is, by link or ids: description, brand, category path, every image, variations and SKUs with stock yes or no, attributes, where it ships from, and the shop profile. No price. |
| `POST /api/v1/shopee/reviews` | 20 per page | Reviews of one Shopee product, 20 per page: stars, text, date, variant bought, photos and video, seller reply, and separate ratings for quality, service and delivery. Not available for Indonesia. |
| `POST /api/v1/shopee/shop` | 1 | One Shopee shop: rating with good, neutral and bad counts, followers, number of products, response rate and time, cancellation rate, official shop or not, opening date and last active time. |
| `POST /api/v1/shopee/categories` | 1 | The category tree of one Shopee store in its own language, about 250 to 400 categories with id, level and parent. |
| `POST /api/v1/shopee/trending` | 1 | What people search for now on one Shopee store, 10 to 35 keywords in Shopee's order. Not available for Brazil. |
| `POST /api/v1/shopee/suggestions` | 1 | The suggestions Shopee shows while someone types a search, in its order. |

## Workflow

1. **Search** one store with `query` and `country`. Words in the store's own language find the most. Each row has `url`, `item_id` and `shop_id`.
2. **Open a product** with that `url`: `/product` for price and rating, `/product/specs` for SKUs, stock and attributes.
3. **Read reviews** with the same `url`. Continue with `next_page_token`.
4. **Check the seller** with `/shop`, using the row's `shop_id` and `country`.

## Parameters

### `/search`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Search words. The store's own language finds the most. |
| `country` | string | yes | Shopee store. One of `sg`, `my`, `ph`, `id`, `th`, `vn`, `tw`, `br`. |
| `sort_by` | string | no | Sort order. Defaults to relevance. One of `relevance`, `popular`, `newest`, `price_asc`, `price_desc`. |
| `min_price` | number | no | Lowest price, in the store's currency. |
| `max_price` | number | no | Highest price, in the store's currency. |
| `limit` | integer | no | Most products to return, 1 to 100. Defaults to 20. |

### `/product`

Send `url`, or `shop_id`, `item_id` and `country`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | no | Shopee product link, ending in i.<shop id>.<item id> or /product/<shop id>/<item id>. Short links are not read. |
| `shop_id` | string | no | Instead of url, with item_id and country. |
| `item_id` | string | no | Instead of url, with shop_id and country. |
| `country` | string | no | Shopee store. Needed only without url. One of `sg`, `my`, `ph`, `id`, `th`, `vn`, `br`. |

### `/product/specs`

Send `url`, or `shop_id`, `item_id` and `country`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | no | Shopee product link, ending in i.<shop id>.<item id> or /product/<shop id>/<item id>. Short links are not read. |
| `shop_id` | string | no | Instead of url, with item_id and country. |
| `item_id` | string | no | Instead of url, with shop_id and country. |
| `country` | string | no | Shopee store. Needed only without url. One of `sg`, `my`, `ph`, `id`, `th`, `vn`, `tw`, `br`. |

### `/reviews`

Send `url`, or `shop_id`, `item_id` and `country`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | no | Shopee product link, ending in i.<shop id>.<item id> or /product/<shop id>/<item id>. Short links are not read. |
| `shop_id` | string | no | Instead of url, with item_id and country. |
| `item_id` | string | no | Instead of url, with shop_id and country. |
| `country` | string | no | Shopee store. Needed only without url. One of `sg`, `my`, `ph`, `th`, `vn`, `tw`, `br`. |
| `rating` | integer | no | Only reviews with this star rating. |
| `with_media` | boolean | no | Only reviews with photos or video. Not together with rating. |
| `page_token` | string | no | next_page_token from the last response, with the same parameters. |

### `/shop`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `shop` | string | yes | Shop username, numeric shop id, or shop link. |
| `country` | string | no | Shopee store. Not needed when shop is a link. One of `sg`, `my`, `ph`, `id`, `th`, `vn`, `tw`, `br`. |

### `/categories`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `country` | string | yes | Shopee store. One of `sg`, `my`, `ph`, `id`, `th`, `vn`, `tw`, `br`. |

### `/trending`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `country` | string | yes | Shopee store. One of `sg`, `my`, `ph`, `id`, `th`, `vn`, `tw`. |

### `/suggestions`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | The words typed so far, in the store's own language. |
| `country` | string | yes | Shopee store. One of `sg`, `my`, `ph`, `id`, `th`, `vn`, `tw`, `br`. |

## Example

```python
import requests

BASE = "https://api.scavio.dev/api/v1/shopee"
# Your key from https://scavio.dev. Load it from your secret store in real code.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

found = requests.post(f"{BASE}/search", headers=HEADERS, timeout=100,
    json={"query": "running shoes", "country": "sg", "sort_by": "popular"}).json()
first = found["data"]["products"][0]
print(first["price"], first["currency"], first["title"])

specs = requests.post(f"{BASE}/product/specs", headers=HEADERS, timeout=100,
    json={"url": first["url"]}).json()
print([s["name"] for s in specs["data"]["skus"] if s["in_stock"]])
```

## Guardrails

- Never fabricate prices, ids, ratings or shop names. Only return data the API returned.
- `null` means Shopee did not show the value. A null `price` on `/product` is not zero: call again, or use the price from search.
- Do not compare prices across stores without converting the currency.
- An empty search can be wrong: Shopee sometimes answers a busy search with no products, and `note` then says so. Send it again before reporting no match. It is free.
- Search returns at most 100 products and has no second page. Narrow it with words or a price range.
- Reviews cost 20 credits a page. Ask before reading many pages.
- Include the product link so the user can verify.

## Failure handling

- `400` means an invalid or missing parameter; the message names it. Not charged.
- `401` means the API key is invalid or missing.
- `404` means the product or shop was not found. Not charged.
- `429` means a rate or usage limit. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopee-api).
- `502` / `503` mean Shopee could not be read right now. Not charged; retry after a few seconds.

## Docs

- [Search Products](https://scavio.dev/docs/shopee-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopee-api)
- [Get Product](https://scavio.dev/docs/shopee-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopee-api)
- [Get Product Specs](https://scavio.dev/docs/shopee-product-specs?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopee-api)
- [Get Product Reviews](https://scavio.dev/docs/shopee-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopee-api)
- [Get Shop](https://scavio.dev/docs/shopee-shop?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopee-api)
- [Get Categories](https://scavio.dev/docs/shopee-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopee-api)
- [Get Trending Searches](https://scavio.dev/docs/shopee-trending?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopee-api)
- [Get Search Suggestions](https://scavio.dev/docs/shopee-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=shopee-api)
