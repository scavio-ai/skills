---
name: hersheys-candy-prices-api
description: Hershey's candy prices API for The Hershey's Store (shop.hersheys.com, the candy brand's own online store, US only, USD) - what HERSHEY'S, KISSES, REESE'S, JOLLY RANCHER, TWIZZLERS and other Hershey candy, bulk bags, holiday candy, gifts and branded clothing cost on the brand's own store today, as shown by the store - the price and the struck list price next to it, the store's stock line, its badges and its offers as written (an offer such as 5 for $25 is never part of the price), the UPC, the largest order quantity, the Cool Ship flag and the sizes of clothing (on 2026-12-07 the GOLDEN ALMOND Box of Five 2.8oz Candy Bars, UPC 034000021031, read $19.99, "In Stock", rated 4.84 from 185 ratings; the sale items category held 8 items, with REESE'S Mini Pumpkins, 7 oz, at $4.19 and $5.99 struck); keyword search and category pages (brands, candy types, seasons, gifts, sale items), 36 items per page with paging and the store's total, in five sorts (customer favorites, best selling, newest, price up or down), with the store's own filters (brand, chocolate type, candy type, new, best seller, exclusive) and a price band; the rating totals, the first 8 reviews and the first 10 questions with answers of a product, without names; what the search box suggests, without prices. 5 endpoints, 1 credit each; usually 1 to 10 s, reviews 15 to 30 s. No nutrition, ingredient or allergen data, and an agent must not guess it. Unit counts, images, later reviews, stores, store stock, price history and checkout are not offered.
version: 1.0.0
tags: hersheys, hershey, hersheys-api, hersheys-store, hersheys-store-api, hershey-store, shop-hersheys-com, hersheys-candy, hershey-candy, hersheys-candy-prices, hershey-candy-prices, hersheys-prices, hersheys-product-data, hersheys-chocolate, hershey-chocolate, hershey-bar, hersheys-kisses, hershey-kisses, kisses, golden-almond, hersheys-sale, hersheys-in-stock, hersheys-reviews, hersheys-bulk-candy, hersheys-gifts, hersheys-christmas-candy, reeses, reeses-prices, reeses-peanut-butter-cups, jolly-rancher, twizzlers, candy, candy-prices, candy-store, bulk-candy, chocolate, chocolate-prices, dark-chocolate, milk-chocolate, christmas-candy, halloween-candy, easter-candy, holiday-candy, candy-gifts, candy-upc, upc-lookup, product-search, product-data, product-reviews, stock-status, ecommerce, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/hersheys-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=hersheys-candy-prices-api

---

# Hershey's Candy Prices API (The Hershey's Store) - KISSES, REESE'S, Chocolate, Sale Items, Stock Status, Reviews

Read The Hershey's Store (shop.hersheys.com), the candy brand's own online store: keyword search and category pages with the store's own sorts and filters, one product by UPC with its price, stock line and offers, the rating totals with the first reviews and questions, and what the search box suggests. All 5 endpoints return structured JSON and cost 1 credit each.

US only, in English, prices in USD. Scavio is not affiliated with or endorsed by The Hershey Company; this skill reads the public pages of the store on request.

**There is no nutrition, ingredient or allergen data, and you must not guess it.** No endpoint returns nutrition facts, calories, an ingredient list, allergens or dietary claims (gluten free, nut free, kosher, vegan). Never infer them from a product name, a filter, a feature line, a review, an answer to a question or your own knowledge. When the user asks, say this skill does not have it and point them to the label on the package or to The Hershey Company.

**The job this skill is for: what a Hershey candy, gift or piece of merchandise costs on the brand's own store today, and whether the store shows it as available.** Search and category rows carry `pid`, `name`, `brand`, `price`, `list_price`, `available`, `badges` and `promotions`. `/product` adds the UPC, the stock line, the largest order quantity, clothing sizes and the page's own bullet points; `/reviews` gives the rating totals, the first 8 reviews and the first 10 questions.

Eight limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint is 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty list are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Usually 1 to 10 s: allow a client timeout of 120 s. `/reviews` usually takes 15 to 30 s: allow 180 s.
- **Prices are as shown by The Hershey's Store**, in USD. `price` is what it asks now, `list_price` the struck price it shows next to it (`null` when none is shown). Scavio computes no saving.
- **Offers are text, never part of `price`.** `promotions` holds the store's offers as written, e.g. "Our Favorite Share Bags - 5 for $25". `price` stays the price of one item without the offer.
- **Stock is the store's own line and flag, never a count.** `/product` returns `availability` (e.g. "In Stock") and `available`. In a list, `availability` is `null` unless the item cannot be bought. `in_stock_date` is the store's expected date, returned only when it is in the future. `max_order_quantity` is an order limit, not stock.
- **Reviews: the first 8, and the first 10 questions.** `total_reviews` counts every rating, with or without text; `listed_reviews` counts the reviews with text. A product can have a rating and no listed review. Later ones are not offered. Names are never returned.
- **Some words open a category page** instead of search results (e.g. `sale`). The items are then that category's, `opened_url` names it, and your sort, filters and page apply to it.
- **Categories come and go.** Some paths are seasonal, and `categories` can list seasons and offers that are not running now.

Not available: nutrition facts, ingredients, allergens, dietary claims, unit counts, images, reviews after the first 8, questions after the first 10, reviewer names, physical stores, store stock, other countries, price history, orders, carts and checkout.

Why not the official API: The Hershey's Store has no public product API. This skill reads the public pages of the store on request instead, with no account.

See also: multi-brand stores where they carry the same candy, `walmart-product-data`, `target-product-data`, `amazon-product-data`, `cvs-product-data`, `walgreens-product-data`. Compare only the same item and pack size, each with its date.

## When to trigger

Use this skill when the user asks to:
- Search The Hershey's Store by keyword (kisses, reeses, gift box) with prices, struck prices and the store's own offers
- Read one of its categories (a brand, bulk candy, holiday candy, gifts, sale items) by price, newest or best selling, or within a price band
- Look up one Hershey product by its UPC: price, struck price, stock line, offers, largest order quantity
- See which sizes of a piece of Hershey's, KISSES or REESE'S clothing can be picked
- Read the rating totals, the first reviews and the first questions with answers of a product
- See what the store's search box suggests for a few letters

Do not use it for nutrition, ingredient, allergen or dietary questions: the data is not there.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=hersheys-candy-prices-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=hersheys-candy-prices-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Hershey's Store call costs 1 credit, so 50 credits cover up to 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Allow 120 s, and 180 s on reviews.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/hersheys/search` | The store's results for the words typed: 36 per page with paging, the store's total, five sorts, its own filters and a price band | 1 |
| `POST /api/v1/hersheys/category` | One category by path or link, with the same paging, sorts, filters and price band | 1 |
| `POST /api/v1/hersheys/product` | One product by UPC or link: price and struck price, stock line, offers, badges, largest order quantity, clothing sizes, bullet points | 1 |
| `POST /api/v1/hersheys/reviews` | Rating totals and star distribution, the first 8 reviews, and the first 10 questions with their answers | 1 |
| `POST /api/v1/hersheys/suggestions` | What the search box shows for the letters typed: words, brands and products with their pid, no prices | 1 |

## Workflow

1. **Find the item.** `/search` with a `query`, or `/category` with a `path` (e.g. `/our-brands/kisses`, `/holiday`, `/sales-offers/sale-items`). Narrow with `filters` built from the answer's own `facets`; page with `page` while `has_more` is true.
2. **Go into a category.** Send a `categories[].path` of a list, or a `breadcrumbs[].path` of a product, to `/category`.
3. **Read one product.** `/product` with a `pid` (e.g. `034000021031`). A 12-digit UPC from a Hershey package works when the store carries that item.
4. **Read the reviews and questions.** `/reviews` with the same `pid`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search, suggestions (required) | The words, or the letters so far, typed into the store's search box, up to 100 characters, e.g. `kisses` |
| `path` | category (send `path` or `url`) | A category path as `categories[].path` and `breadcrumbs[].path` list it, e.g. `/our-brands/kisses` |
| `url` | category | Or a category link on shop.hersheys.com, such as `opened_url` of a search |
| `sort` | search, category | `customer_favorites` (the store's default), `best_selling`, `newest`, `price_asc` or `price_desc` |
| `page` | search, category | Page number, 1-60 (default 1); 36 items per page |
| `filters` | search, category | The store's own filters: `facets[].id` of an answer -> one of its `facets[].options[].value`, or an array of them, e.g. `{"by-chocolate-type": "Dark Chocolate"}`. Up to 6 filters, up to 10 values each. Each list offers its own. A price band goes in `min_price` / `max_price`, not in `filters` |
| `min_price`, `max_price` | search, category | A price band in USD, one or both |
| `pid` | product, reviews (send `pid` or `url`) | `items[].pid` of a list or `products[].pid` of suggestions: the 12-digit UPC, or a 13-digit store number for clothing |
| `url` | product, reviews | Or a product link on shop.hersheys.com |

Send `pid` as a string, so its leading zeros stay, and `page`, `min_price` and `max_price` as numbers.

## Examples

All captured on 2026-12-07.

### Search

`/search` with `{"query": "kisses", "sort": "price_asc", "filters": {"by-chocolate-type": "Milk Chocolate"}}`: `total` 25, `count` 25, `has_more` false, `opened_url` null, 6 `facets` (Brand, New, Best Seller, Exclusive, Price, Chocolate Type). Two rows, abridged, as shown by The Hershey's Store:

```json
[
  {
    "pid": "034000463442",
    "name": "HERSHEY'S KISSES Milk Chocolate Candy Share Pack, 9.5 oz",
    "price": 6.49,
    "list_price": null,
    "available": true,
    "availability": null,
    "promotions": ["Our Favorite Share Bags - 5 for $25", "Free Gift on Orders $100+"]
  },
  {
    "pid": "034000463770",
    "name": "HERSHEY'S HUGS Milk Chocolate and White Creme Candy Share Pack, 9.4 oz",
    "price": 6.49,
    "list_price": null,
    "available": false,
    "availability": "This item is currently not available",
    "promotions": ["Our Favorite Share Bags - 5 for $25", "Free Gift on Orders $100+"]
  }
]
```

Report the first as "$6.49 as shown by The Hershey's Store, with the store's offer 'Our Favorite Share Bags - 5 for $25'". Do not turn the offer into a price per bag.

One option of the `price` facet, as returned: `{"value": "$10 - $25", "selected": false, "min_price": 10, "max_price": 25}`. Send it back as `"min_price": 10, "max_price": 25`. The store shows no count per option. Words or a filter value the store finds nothing for answer an empty list; a filter the store ignores is a `404`. Both are charged. Past the last page the list is empty and `total` is `null`.

### Category

`/category` with `{"path": "/sales-offers/sale-items"}`: `sort` "customer_favorites", `total` 8, `count` 8, `has_more` false. Two rows, abridged, as shown by The Hershey's Store:

```json
[
  {
    "pid": "034000466238",
    "name": "REESE'S Unwrapped Chocolate Peanut Butter Creme Mini Pumpkins, Halloween Candy Bag, 7 oz",
    "price": 4.19,
    "list_price": 5.99,
    "available": true,
    "badges": ["SALE!"],
    "promotions": ["Free Gift on Orders $100+"]
  },
  {
    "pid": "1941731417040",
    "name": "KISSES Lounge Pants",
    "price": 14.99,
    "list_price": 19.99,
    "available": true,
    "badges": ["EXCLUSIVE"],
    "promotions": ["Free Gift on Orders $100+", "Branded Hats & Bottoms - 2 for $15!"]
  }
]
```

Report the first as "$4.19 as shown by The Hershey's Store, with $5.99 struck and the store's 'SALE!' badge". A path without products is a charged `404`.

### Product

`/product` with `{"pid": "034000021031"}`. Abridged, as shown by The Hershey's Store:

```json
{
  "requested": "034000021031",
  "pid": "034000021031",
  "upc": "034000021031",
  "name": "GOLDEN ALMOND Milk Chocolate 14oz Box of Five 2.8oz Candy Bars",
  "brand": "GOLDEN ALMOND",
  "price": 19.99,
  "list_price": null,
  "available": true,
  "availability": "In Stock",
  "in_stock_date": null,
  "max_order_quantity": 100,
  "sizes": [],
  "badges": [],
  "promotions": ["Free Gift on Orders $100+"],
  "cool_ship": true,
  "exclusive": false,
  "features": [],
  "breadcrumbs": [{ "name": "OUR BRANDS", "path": "/our-brands" }, { "name": "GOLDEN ALMOND", "path": "/our-brands/golden-almond" }]
}
```

`cool_ship` marks an item the store can ship in cooled packaging. For clothing, `pid` is a 13-digit store number, `upc` is `null` and `sizes` lists each size with `available`, `price` and `list_price`. A product the store does not have is a charged `404`.

### Reviews and questions

`/reviews` with `{"pid": "034000021031"}`: `total_reviews` 185 (every rating), `listed_reviews` 52 (with text), `average_rating` 4.84, `rating_distribution` {"5": 172, "4": 4, "3": 5, "2": 0, "1": 4}, `recommended_count` 14, `not_recommended_count` 1, `question_count` 8, `answer_count` 16, `count` 8. One review, abridged, as returned:

```json
{
  "id": "282360351",
  "rating": 3,
  "rating_max": 5,
  "title": "Near Expiration",
  "submitted_at": "2026-12-06T20:57:50.000Z",
  "recommended": true,
  "verified_purchaser": true,
  "incentivized": false,
  "syndicated": false,
  "secondary_ratings": { "value": { "value": 2, "max": 5 }, "quality": { "value": 3, "max": 5 } },
  "photo_count": 0,
  "brand_replied_at": null
}
```

One answer to a question on the same product, abridged: `{"text": "Hi! Yes, this is 5 individually wrapped bars inside the box.", "submitted_at": "2025-03-14T09:59:45.000Z", "brand_answer": true}`. `brand_answer` marks an answer by The Hershey Company; the others are from shoppers. E-mail addresses and phone numbers in the texts read `[email]` and `[phone]`. `questions` is `null` when the questions did not load. Questions can ask about ingredients: neither a question nor an answer is ingredient or allergen data.

### Suggestions

`/suggestions` with `{"query": "kis"}`: `count` 9, `did_you_mean` ["kisses"], `popular_searches` ["mounds", "shirt", "m&m"], `brands` ["Kisses", "KISSES"] and 3 `products`, e.g. `{"pid": "034000142460", "name": "HERSHEY'S KISSES Milk Chocolate Santa Hat, Christmas, Candy Bag, 9 oz"}`. `popular_searches` are the store's own and do not depend on the letters. The box shows no prices: send a `pid` to `/product`, or a word to `/search`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def hersheys(endpoint, body):
    # Usually 1 to 10 s; reviews 15 to 30 s
    timeout = 180 if endpoint == "reviews" else 120
    r = requests.post(f"{BASE}/api/v1/hersheys/{endpoint}", headers=HEADERS, json=body, timeout=timeout)
    r.raise_for_status()
    return r.json()

# 1. Search, lowest price first (1 credit)
res = hersheys("search", {"query": "kisses", "sort": "price_asc"})["data"]
print(res["total"], res["opened_url"], [(f["id"], f["name"]) for f in res["facets"]])
print([(i["pid"], i["name"], i["price"], i["list_price"], i["promotions"]) for i in res["items"][:5]])

# 2. The sale items category (1 credit)
sale = hersheys("category", {"path": "/sales-offers/sale-items"})["data"]
print(sale["total"], [(i["name"], i["price"], i["list_price"], i["badges"]) for i in sale["items"]])

# 3. One product by UPC (1 credit)
item = hersheys("product", {"pid": "034000021031"})["data"]
print(item["name"], item["price"], item["availability"], item["max_order_quantity"])

# 4. Rating totals, the first 8 reviews and the first 10 questions (1 credit)
rev = hersheys("reviews", {"pid": "034000021031"})["data"]
print(rev["average_rating"], rev["total_reviews"], [(r["rating"], r["title"]) for r in rev["reviews"]])
print([(q["question"], q["answer_count"]) for q in rev["questions"] or []])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("The Hershey's Store"), `country` ("us"), `currency` ("USD") and `notes` that restate the limits.

- **search / category** - `query` and `opened_url` (search) or `path` and `url` (category), `filters`, `min_price`, `max_price`, `sort`, `page`, `page_size`, `total`, `has_more`, `count`, `items` [list row], `facets` [{`id`, `name`, `options` [{`value`, `selected`, and on the price facet `min_price`, `max_price`}]}], `categories` [{`name`, `path`}].
- **list row** - `pid`, `name`, `brand`, `url`, `price`, `list_price`, `available`, `availability`, `badges`, `promotions`, `bag_type`, `cool_ship`, `exclusive`.
- **product** - `requested`, `pid`, `upc`, `name`, `brand`, `url`, `price`, `list_price`, `available`, `availability`, `in_stock_date`, `max_order_quantity`, `sizes` [{`size`, `available`, `price`, `list_price`}], `badges`, `promotions`, `cool_ship`, `exclusive`, `bag_type`, `candy_type`, `apparel_cut`, `apparel_fit`, `features`, `breadcrumbs` [{`name`, `path`}].
- **reviews** - `requested`, `total_reviews`, `listed_reviews`, `average_rating`, `rating_distribution`, `recommended_count`, `not_recommended_count`, `secondary_ratings_averages`, `question_count`, `answer_count`, `count`, `reviews` [{`id`, `rating`, `rating_max`, `title`, `text`, `submitted_at`, `recommended`, `product_reviewed`, `language`, `helpful_votes`, `unhelpful_votes`, `verified_purchaser`, `incentivized`, `syndicated`, `secondary_ratings`, `photo_count`, `brand_replied_at`}], `questions` [{`id`, `question`, `details`, `submitted_at`, `answer_count`, `answers` [{`text`, `submitted_at`, `brand_answer`, `helpful_votes`, `unhelpful_votes`}]}].
- **suggestions** - `query`, `count`, `did_you_mean`, `popular_searches`, `brands`, `products` [{`pid`, `name`, `url`}].

Prices are numbers in USD. `total` is the count the store shows. `average_rating` is `null` for a product without ratings.

## Guardrails

- Nutrition, ingredients, allergens, diets: never state, infer or guess them, not even when a name, review or answer seems to say it. A product name without a nut in it does not mean nut free. Say the data is not available here and that the package label or The Hershey Company has it.
- Name the store "The Hershey's Store (shop.hersheys.com)" on first mention. Never call this an official Hershey API, and never suggest that The Hershey Company is involved: Scavio is not affiliated with or endorsed by it.
- Prices: every price, struck price, badge and offer is "as shown by The Hershey's Store" at the `fetched_at` time. Do not compute a saving, a percentage or a price per item from an offer, and do not describe an item as a bargain in your own words. Quote a badge such as "SALE!" as the store's own label.
- Offers: quote `promotions` from an item. A category name such as "SAVE ON KISSES - 20% OFF" is a menu entry, not proof that the offer runs now.
- Stock: quote `availability` as the store's own line at the `fetched_at` time, not a hold or a guarantee. Never state or estimate a number of units.
- Reviews: quote short passages only, never add or guess who wrote one, and do not write a summary of reviews you were not given.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its availability or its reviews at the moment they ask. Scavio does not store Hershey's Store data: each call fetches the public page at the moment the request asks for it, with no response cache. The Hershey Company's own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and UPC; do not link to pages of the store, and do not republish review, answer or offer text at length.
- Read-only: this skill never adds to a cart, reserves or buys anything.
- Never fabricate prices, UPCs, stock lines, offers or reviews. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a missing `query` or one over 100 characters; on search and category, a `sort` outside the five, a `page` outside 1-60, `filters` that are not an object of facet ids to a value or an array of values, a `price` filter (send `min_price` / `max_price`), more than 6 filters or 10 values, a value containing "|", or `min_price` above `max_price`; on category, neither or both of `path` and `url`, or a path or link that is not a category of the store; on product and reviews, no `pid` or `url`, a `pid` not in the store's form, a link that is not a product link of the store, or a `pid` and a `url` naming different products.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product, a path without products, or a filter the store did not apply. Take pids, paths and filter values from a previous answer rather than guessing them.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=hersheys-candy-prices-api).
- `502` and `503` mean the store could not be read right now. They are not charged; a `503` carries `Retry-After`. Scavio already retries a failed attempt once before answering a `502`.
- Allow a client timeout of 120 s, and 180 s on reviews, before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.123.0
npm install scavio@0.124.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.hersheys.search({ query: "kisses", sort: "price_asc" });
const { data: sale } = await scavio.hersheys.category({ path: "/sales-offers/sale-items" });
const { data: item } = await scavio.hersheys.product({ pid: "034000021031" });
const { data: rev } = await scavio.hersheys.reviews({ pid: "034000021031" });
const { data: sug } = await scavio.hersheys.suggestions({ query: "kis" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.hersheys.search(...)`, `category`, `product`, `reviews` and `suggestions`, with the same parameter names as keyword arguments: `client.hersheys.search(query="kisses", sort="price_asc")`, `client.hersheys.category(path="/sales-offers/sale-items")`, `client.hersheys.product(pid="034000021031")`, `client.hersheys.reviews(pid="034000021031")`, `client.hersheys.suggestions(query="kis")`. Allow 120 s, and 180 s on reviews.

## MCP

The Scavio MCP server exposes all 5 endpoints as tools: `search_hersheys`, `get_hersheys_category`, `get_hersheys_product`, `get_hersheys_reviews` and `get_hersheys_suggestions`. The Hershey's Store is opt-in: add `hersheys` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.125.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,hersheys"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/hersheys-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=hersheys-candy-prices-api), [category](https://scavio.dev/docs/hersheys-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=hersheys-candy-prices-api), [product](https://scavio.dev/docs/hersheys-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=hersheys-candy-prices-api), [reviews](https://scavio.dev/docs/hersheys-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=hersheys-candy-prices-api), [suggestions](https://scavio.dev/docs/hersheys-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=hersheys-candy-prices-api). Platform page: [scavio.dev/hersheys-api](https://scavio.dev/hersheys-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=hersheys-candy-prices-api).
