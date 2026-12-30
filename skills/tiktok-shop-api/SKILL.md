---
name: tiktok-shop-api
description: "TikTok Shop API: search the catalog for products with exact prices, ratings and sold counts, read product detail (images, variants, stock, shipping, seller), read reviews with stars and photos, walk the category tree, list a category's or shop's catalog, and resolve a TikTok Shop link to an id. 8 endpoints, 1 credit each (search 2 from January 31, 2027)."
version: 2.0.0
tags: tiktok-shop, tiktok-shop-api, social-commerce, ecommerce, product-search, product-data, pricing, reviews, sellers, shops, category-catalog, competitor-research, langchain, crewai, autogen, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    emoji: "\U0001F6D2"
    homepage: https://scavio.dev/docs/tiktok-shop-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=tiktok-shop-api
---

# TikTok Shop API - Product Search, Prices, Shops, Sellers

Search the TikTok Shop catalog, read full product detail, pull reviews, walk the category tree, list a category's or a seller's products, and resolve a TikTok Shop link to a `product_id` or `shop_id`.

## When to trigger

Use this skill when the user asks to:
- Search TikTok Shop for products by keyword, with prices, ratings and sold counts
- Get autocomplete or keyword expansion for a TikTok Shop search term
- Read a product's description, images, variants, stock, shipping and seller profile
- Pull a product's reviews or filter them by star rating
- Browse the TikTok Shop category tree or list products in a category
- List a seller's / shop's product catalog
- Turn a TikTok Shop link (product page, store page or short link) into an id
- Do e-commerce price research, competitor catalog tracking or review mining on TikTok Shop

## Read this first

- **Prices are on the product cards** of `/search`, `/category/products` and `/shop/products`. `/product` returns no price.
- **`/product` answers `404` for about half of the ids that search returns**, and that is charged 1 credit. It is normal and permanent for those products: do not retry. `/product/reviews` often still answers for the same id.
- **Regions:** `/search` is the US catalog and takes no `region`. `/category/products` is US only. Reviews and shop products take US, SG, MY, PH, TH, VN and ID. `GB` works only on `/product` and `/search/suggestions`.
- `price.min`, `price.max` and `variant_count` of a card are always `null`.
- **Reviews:** pages of 20, up to page 5, so the first 100 reviews. `total_reviews` and `rating` are `null` there: `/product` has the rating. A call can take 40 seconds, and later pages take longer.
- To keep only reviews with photos or verified purchases, filter on `images` and `is_verified_purchase` in the rows.
- `/shop/products` lists up to 90 products (3 pages).
- Products can repeat across pages: remove duplicates by `product_id`.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=tiktok-shop-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=tiktok-shop-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every endpoint in this skill costs 1 credit per call; `/search` costs 2 from January 31, 2027.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`.

| Endpoint | Credits | What it returns |
|---|---|---|
| `POST /api/v2/tiktok-shop/search` | 1 per page (2 from January 31, 2027) | Search TikTok Shop products by keyword (US catalog). Up to 20 products per page with price, rating, units sold and shop. Paginate with next_cursor; dedupe by product_id across pages. degraded is true when part of a page could not be read: the page is short and next_cursor resumes where it stopped. |
| `POST /api/v2/tiktok-shop/product/reviews` | 1 per page | Product reviews, 20 per page, with text, stars, images, variant bought and verified-purchase flags. Page with has_more, up to page 5. |
| `POST /api/v2/tiktok-shop/categories` | 1 | The TikTok Shop category tree: about 240 categories with id, name, slug, level and image, nested under their parents. Category ids work in every region. |
| `POST /api/v2/tiktok-shop/category/products` | 1 per page | Products listed under a category id from /tiktok-shop/categories. Page size varies (about 15 to 20), so paginate with next_cursor. |
| `POST /api/v2/tiktok-shop/shop/products` | 1 per page | A shop's product catalog, 30 per page, up to 90 products (3 pages). |
| `POST /api/v2/tiktok-shop/resolve` | 1 | Resolve a TikTok Shop URL or short link to a product_id or shop_id, ready to pass to the other endpoints. Accepts shop.tiktok.com product and store pages, tiktok.com/view and tiktok.com/shop/store links, and vt.tiktok.com / vm.tiktok.com / tiktok.com/t short links to a shop. |

These have no v2 and stay on v1:

| Endpoint | Credits | What it returns |
|---|---|---|
| `POST /api/v1/tiktok-shop/product` | 1 | Full product detail: description, images, variants, stock, shipping, seller. No price |
| `POST /api/v1/tiktok-shop/search/suggestions` | 1 | Keyword autocomplete and expansion, 8 regions |

On v2, a call that finds nothing costs 0 credits. `credits_used` in the answer is the exact charge.

Code that calls the older `/api/v1/tiktok-shop/` paths of the first table keeps working until March 22, 2027. What changes per endpoint: [migration guide](https://scavio.dev/docs/social-v1-to-v2-migration?utm_source=agent-skills&utm_medium=skill&utm_campaign=tiktok-shop-api).

## Workflow

Paths are short here: take the full path, v2 or v1, from the tables above.

1. **Find products:** `/search` with `search`. Each row has the price, rating, units sold and shop, so price work needs no second call.
2. **Widen a query:** `/search/suggestions` with a partial `search`.
3. **One product:** `/product` for description, images, variants, stock, shipping and the seller profile. On `404`, skip it or read `/product/reviews`.
4. **Reviews:** `/product/reviews` with `page` 1 to 5; stop when `has_more` is false.
5. **Browse:** `/categories` once for the ids, then `/category/products`.
6. **Seller:** `/shop/products` with the `shop_id` of any card.
7. **From a link:** `/resolve`, then use the returned id.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `search` | yes | `/search` | What to search for. Example: `lip gloss` |
| `product_id` | yes | `/product/reviews` | 6 to 25 digits. Example: `1729440550649303062` |
| `page` | no | `/product/reviews` | Page number. Default `1`. 1 to 5 |
| `sort` | no | `/product/reviews` | relevant or recent. The two can come back in the same order; sort by created_at when order matters. One of `relevant`, `recent`. Default `relevant` |
| `rating` | no | `/product/reviews` | Only reviews with this star rating. 1 to 5 |
| `region` | no | `/product/reviews`, `/shop/products` | Marketplace region: US, SG, MY, PH, TH, VN, ID. One of `US`, `SG`, `MY`, `PH`, `TH`, `VN`, `ID`. Default `US` |
| `category_id` | yes | `/category/products` | From /tiktok-shop/categories; any level works. Example: `601450` |
| `region` | no | `/category/products` | Marketplace region: US. One of `US`. Default `US` |
| `shop_id` | yes | `/shop/products` | A TikTok Shop seller id. Example: `7495517293169510422` |
| `url` | yes | `/resolve` | A TikTok Shop product or store page, or a short link. Example: `https://www.tiktok.com/shop/store/urban-beauty-llc/7495517293169510422` |
| `cursor` | no | `/search`, `/category/products`, `/shop/products` | Next page. See Paging |

`/categories` takes no parameters: send `{}`.

**Paging.** Lists return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours. Leave `cursor` out for the first page. A v1 cursor is refused with a free `400`. Reviews page with `page` instead. The v1-only endpoints page as their table below says.

### v1-only endpoints

| Endpoint | Parameter | Required | Description |
|---|---|---|---|
| `/product` | `product_id` | yes | 6 to 25 digits, for example `1732293553906094315` |
| `/product` | `region` | no | `US`, `GB`, `SG`, `MY`, `PH`, `TH`, `VN`, `ID`. Default `US` |
| `/search/suggestions` | `search` | yes | Partial query, 1 to 100 characters |
| `/search/suggestions` | `region` | no | `US`, `GB`, `SG`, `MY`, `PH`, `TH`, `VN`, `ID`. Default `US` |

- **`/product`** returns `product_id`, `title`, `description`, `url`, `images[]`, `price` (`current` and `original` are `null`), `rating` (`score`, `review_count`, `distribution`), `sold_count`, `variants[]` (`sku_id`, `name`, `in_stock`, `available_quantity`, `properties[]`, `weight_kg`, `dimensions_cm`), `shipping`, `shop` (`shop_id`, `shop_name`, `rating`, `followers_count`, `product_count`, `is_official` and more), `categories[]`, `breadcrumbs[]`, `top_reviews[]` (up to 3) and `seller`.
- **`/search/suggestions`** returns `query`, `region` and `suggestions[]` (plain strings, no search volume).
- A `404` from `/product` has `error` and the credit fields and no `data`: test the status code.

## Examples

```bash
curl -s -X POST https://api.scavio.dev/api/v2/tiktok-shop/search \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"search": "lip gloss"}'
```

```python
import requests

BASE = "https://api.scavio.dev/api"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def call(path, body):
    r = requests.post(f"{BASE}/{path}", headers=HEADERS, json=body, timeout=120)
    r.raise_for_status()
    return r.json()["data"]

# The field is "search", not "query". The price on the card is exact.
found = call("v2/tiktok-shop/search", {"search": "lip gloss"})
for card in found["products"]:
    print(card["product_id"], card["price"]["current"], card["sold_count"], card["title"][:60])

# Reviews of the first product
card = found["products"][0]
for r in call("v2/tiktok-shop/product/reviews", {"product_id": card["product_id"]})["reviews"]:
    print(r["rating"], r["text"][:80])

# Detail stays on v1. A 404 is normal: skip the product, do not retry.
r = requests.post(f"{BASE}/v1/tiktok-shop/product", headers=HEADERS,
    json={"product_id": card["product_id"], "region": "US"}, timeout=120)
if r.status_code != 404:
    r.raise_for_status()
    detail = r.json()["data"]
    print(detail["title"], len(detail["variants"]), "variants")
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. A value the platform does not show is `null`.

### `/search`

Body `{"search": "lip gloss"}`, one row of `products`, abridged:

```json
{
  "product_id": "1729440550649303062",
  "title": "NK Lip Gel Lip Gloss",
  "url": "https://shop.tiktok.com/us/pdp/1729440550649303062",
  "image": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/cf2cfcfc525b417e9084961e7051a853~tplv...",
  "price": {
    "current": 2.5,
    "original": null,
    "currency": "USD",
    "discount_percent": null,
    "savings": null,
    "min": null,
    "max": null
  },
  "rating": {
    "score": 4.7,
    "review_count": 365
  },
  "sold_count": 2435,
  "variant_count": null,
  "brand": null,
  "shop": {
    "shop_id": "7495517293169510422",
    "shop_name": "Urban Beauty LLC",
    "shop_logo": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/34cc732fded544d484c38d34d1f0373c~tplv..."
  },
  "labels": []
}
```

### `/resolve`

Body `{"url": "https://www.tiktok.com/shop/store/urban-beauty-llc/7495517293169510422"}`, `data`, abridged:

```json
{
  "type": "shop",
  "product_id": null,
  "shop_id": "7495517293169510422",
  "url": "https://shop.tiktok.com/us/store/7495517293169510422",
  "resolved_by": "url_pattern"
}
```

### Shared objects

These come back on several v2 endpoints with the same fields. Which fields are filled depends on the endpoint.

- **product card**: `product_id`, `title`, `url`, `image`, `price` (price), `rating` {`score`, `review_count`}, `sold_count`, `variant_count`, `brand`, `shop` {`shop_id`, `shop_name`, `shop_logo`}, `labels[]`. Empty in every capture: `variant_count`.
- **price**: `current`, `original`, `currency`, `discount_percent`, `savings`, `min`, `max`. Empty in every capture: `min`, `max`.

### Fields of `data` per v2 endpoint

Taken from captured answers. A name in brackets is a shared object. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/search`**: `query`, `products[]` (product card), `shops[]`, `next_cursor`, `has_more`, `degraded`. Empty in our capture: `shops`.
- **`/product/reviews`**: `product_id`, `page`, `page_size`, `filters_applied` {`sort`, `rating`, `has_media`, `verified_only`}, `total_reviews`, `rating` {`score`, `review_count`, `distribution`}, `reviews[]` {`review_id`, `rating`, `text`, `created_at`, `reviewer_name`, `reviewer_avatar`, `images[]`, `is_verified_purchase`, `is_incentivized`, `variant`, `country`}, `count`, `has_more`. Empty in our capture: `filters_applied.rating`, `total_reviews`, `rating.score`, `rating.review_count`, `rating.distribution`.
- **`/categories`**: `categories[]` {`category_id`, `name`, `slug`, `level`, `parent_id`, `image`, `children[]` {`category_id`, `name`, `slug`, `level`, `parent_id`, `image`, `children[]`}}, `total_categories`. Empty in our capture: `categories[].parent_id`, `categories[].children[].children`.
- **`/category/products`**: `category_id`, `products[]` (product card), `next_cursor`, `has_more`.
- **`/shop/products`**: `shop_id`, `shop` {`shop_id`, `shop_name`, `shop_logo`}, `products[]` (product card), `next_cursor`, `has_more`.
- **`/resolve`**: `type`, `product_id`, `shop_id`, `url`, `resolved_by`. Empty in our capture: `product_id`.

## Guardrails

- Every call costs 1 credit, per page on lists (`/search` 2 from January 31, 2027). Say the cost before you page or loop over products.
- Never compute a price from `discount_percent` or `savings`: read `price.current` of a card.
- If `degraded` is true on a search, part of the page could not be read. Say that the list is incomplete.
- Reviewer names arrive masked by TikTok (`C**`). Leave them so. Review images are links that expire.
- There is no product-to-video join: you cannot ask which products a TikTok video shows. For creators and videos use `tiktok-scraper-api`.
- Only report what the API returned. Never invent names, texts, counts, prices or links, and never fill a `null` with a guess.
- Public data only. Posts, comments and reviews are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: no such item. Not charged on v2. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=tiktok-shop-api).
- `502` / `503`: temporarily unavailable. Not charged. Wait a few seconds and retry once or twice.
- `404` from `/product` (v1) is charged 1 credit; every other `404` in this skill is free.
- `400` from `/resolve`: the link is not a TikTok Shop page or short link. `affiliate-*.tiktok.com` share links are refused: ask for the product page link.
- An empty list is a normal answer.
