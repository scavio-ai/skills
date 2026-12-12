---
name: jellycat-api
description: Jellycat API for Jellycat's own online stores (us.jellycat.com, which also serves Canada, jellycat.com in the UK, eu.jellycat.com in English, de.jellycat.com, fr.jellycat.com and kr.jellycat.com, each with its own catalog, language and currency; soft toys and plush such as Bashful bunnies, bears and dragons, Amuseables, baby toys, bags and books) - what a Jellycat soft toy costs today as shown by Jellycat, the price or price range across sizes and the store's own struck-through and recommended prices when it shows them, the button each card shows (Add to Bag, Out of Stock or the store's Retired label, as shown), and for one product every size with its SKU, its size options, the store's own status, dimensions, sitting height and release date, the SKU, GTIN, price and stock flags of the size the page shows first, the product facts the store lists (materials, filling, age, care, safety), images, the rating and its reviews with stars, title, text and date (never reviewer names) (on 2026-12-12 the US search "bunny" counted 498 results, the Bashful Silver Bunny at 23.00 to 300.00 USD with the store's Add to Bag button; its page showed the Medium size at 33.00 USD, SKU BAS3BS, GTIN 670983073997, in stock, six sizes from Small to Giant, 5 stars from 80 reviews; the Large size read 43.00 USD with the store's in-stock flag false). Keyword search 16 cards a page with the store's total, any listing by path or link 24 cards a page, the store's menu, one product by id or link, the price, codes and stock flag of one size, and the reviews 5 a page; sorts by price and name. 6 endpoints, 1 credit each; usually 2 to 8 s, allow 60 s. No search suggestions, store stock, store locator, personalisation choices, other sorts or a separate Canada store.
version: 1.0.0
tags: jellycat, jellycat-api, jellycat-com, us-jellycat-com, jellycat-us, jellycat-uk, jellycat-eu, jellycat-germany, jellycat-france, jellycat-korea, jellycat-canada, jellycat-prices, jellycat-search, jellycat-product-data, jellycat-sizes, jellycat-reviews, jellycat-bunny, jellycat-bashful, bashful-bunny, jellycat-amuseables, amuseables, jellycat-bears, bartholomew-bear, jellycat-baby, jellycat-books, jellycat-gifts, plush, plush-toys, soft-toys, stuffed-animals, baby-gifts, toys, gtin, sku, product-reviews, product-search, product-data, ecommerce, usd, gbp, eur, krw, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/jellycat-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=jellycat-api

---

# Jellycat API - Plush Toy Prices, Sizes, Stock Flags, Reviews

Read Jellycat's own online stores: soft toys and plush (Bashful bunnies, bears, dragons and the rest of the animals), Amuseables, baby toys, bags and books. Keyword search, any listing of a store, the store's menu, one product in full, the price and stock flag of one size, and a product's reviews. All six endpoints return structured JSON and cost 1 credit each.

**Six stores, each with its own catalog, language and currency.** Pick the store with `country`: `us` (us.jellycat.com, which also serves Canada; USD, prices before sales tax), `gb` (jellycat.com, GBP), `eu` (eu.jellycat.com, EUR, English), `de` (de.jellycat.com, EUR, German), `fr` (fr.jellycat.com, EUR, French) and `kr` (kr.jellycat.com, KRW, Korean). Default `us`. Every answer carries `store`, `country`, `currency` and `language`. Product ids differ between the stores: an id from one store is not valid in another, so send it with the same `country` it came from.

Jellycat and its marks are trademarks of their owner. Scavio is not affiliated with or endorsed by Jellycat; this skill reads the public pages of its stores on request.

**The job this skill is for: what a Jellycat soft toy costs today in one store, which sizes it comes in with their codes and the store's own status, the price and stock flag the store shows for one size, and what its reviews say.** Search and listing cards carry `id`, `name`, `url`, `image`, `price`, `price_max`, `price_text`, `was_price`, `was_price_text`, `rrp_price`, `rrp_price_text`, `state`, `state_text` and `position`. `/product` adds `sku`, `gtin`, `in_stock`, `purchasable`, `message`, `retired`, `availability`, `selected_size`, `sizes` (with `options`, `status`, `dimensions`, `sitting_height`, `release_date`), `rating`, the page's first 5 `reviews`, `categories`, `breadcrumbs`, `images` and `details`.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty search or listing are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 8 s; allow 60 s.** Set that client timeout.
- **Prices as shown, in the store's currency.** `price` is the lowest price a card shows and `price_max` the highest when it shows a range across sizes (null for one price). `was_price` and `rrp_price` are the store's own struck-through and recommended prices, null when it shows none. US prices are before sales tax; the other stores show prices with VAT included. Savings are never computed.
- **The store's own labels, as shown.** `state` is the card's or page's own button: `available` (its add button), `unavailable` (out of stock or not available) or `retired` (the button the store labels Retired, in its language: Retired, Im Ruhestand, Épuisé), with `state_text` as shown. `sizes[].status` is the store's own status for a size (e.g. Live, Retired) and `availability` the page's own offer status (InStock, OutOfStock, Discontinued). There are no unit counts and no store stock.
- **One size at a time.** `price`, `sku`, `gtin`, `in_stock`, `purchasable` and `message` on `/product` belong to the size the page shows first (`selected_size`). `/variant` gives the price, codes and stock flag of any other size: send that size's `options` from `sizes[]`.
- **Reviews without names.** Reviews come 5 a page, newest first, with stars, title, text and date. Reviewer names are never returned.

Not available: search suggestions, store stock, the store locator, personalisation choices (names, jumpers), sorts other than the store's default, price and name, Canada as its own store (the US store serves it, in USD), price history and orders.

Why this skill: no account or sign-in is needed. It reads the public pages of the Jellycat stores on request and returns them as structured JSON.

See also: `build-a-bear-api` for Build-A-Bear, `disney-store-api` for shopDisney, `pokemon-center-api` for Pokémon Center and `target-product-data` for Target. Compare prices only with each answer's date and currency.

## When to trigger

Use this skill when the user asks to:
- Search a Jellycat store for a soft toy, Amuseable, baby toy, bag or book by name or keyword, with the price or price range across sizes and the button the store shows, sorted by price or name
- List one Jellycat listing (e.g. bears, bunnies, Amuseables, best sellers, baby gifts), or read the store's menu to find its listings
- Read one Jellycat product: every size with its SKU, the store's status, dimensions, sitting height and release date, the price and codes of the size shown first, the product facts (materials, filling, age, care, safety), its rating and first reviews
- Get the price, SKU, GTIN and stock flag the store shows for one size of a product
- Read a product's reviews, 5 a page, with stars, title, text and date
- Compare what one Jellycat toy costs in the US, UK, EU, German, French and Korean stores, each in its own currency (search each store by name: ids differ)

Do not use it for search suggestions, store stock, store addresses, personalisation, reviewer names, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=jellycat-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=jellycat-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Jellycat call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Usually 2 to 8 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/jellycat/search` | What the store's own search finds for the words typed: 16 cards a page with the store's result count, each with its id, name, the price or price range across sizes, the store's struck-through and recommended prices when it shows them and the state of its button; sorts by price and name | 1 |
| `POST /api/v1/jellycat/category` | One listing of a store by its path or link (an animal group, Amuseables, baby, books, gift ideas or a collection): 24 cards a page, the same as search, with the listing's title; no total | 1 |
| `POST /api/v1/jellycat/categories` | The store's own menu in its language: groups (animals, Amuseables, accessories, baby, books, personalised, gifts, collections) and their listings, each with the path to send to category | 1 |
| `POST /api/v1/jellycat/product` | One product by its id or link: the price, SKU, GTIN and stock flags of the size the page shows first, the page's button and offer status, every size with its code, options, the store's status, dimensions, sitting height and release date, the product facts, categories, breadcrumbs, images, the rating and the first 5 reviews | 1 |
| `POST /api/v1/jellycat/variant` | The price, SKU, GTIN, stock flag and message the store shows for one size of a product (send the size's options from the product answer) | 1 |
| `POST /api/v1/jellycat/reviews` | A product's reviews, 5 a page, newest first: the store's average and review count, and each review's stars, title, text and date | 1 |

## Workflow

1. **Pick the store.** `country` (`us`, `gb`, `eu`, `de`, `fr`, `kr`). Send the same `country` on every call of one question: ids differ between the stores.
2. **Find the items.** `/search` with a `query` (words in the store's language work best, e.g. `hase` on `de`), or `/category` with a `path` from `/categories` (`categories[].path` or `children[].path`, e.g. `animals/bears`, `amuseables`, `collections/best-sellers`) or a listing `url`.
3. **Sort and page.** Add a `sort` (`price_asc`, `price_desc`, `name_asc`, `name_desc`; `default` is the store's own order). While `has_more` is true, send `page` 2, 3 ... with the same inputs.
4. **Read a product.** `/product` with `id` (`items[].id` of search or category) and the same `country`, or with one product `url`.
5. **Read one size.** `/variant` with the product `id`, the same `country` and `options` from `sizes[].options` of the product answer (e.g. `{"140": "324"}`).
6. **Read more reviews.** `/reviews` with the product `id` (or `url`) and `page` 1, 2 ... while `has_more` is true.
7. **Answer.** Quote prices as the store shows them, in the answer's `currency`, the button, status and stock flags as the store's own labels, and the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. The words typed into the store's search box, up to 100 characters, with at least one letter or digit, e.g. `bunny` |
| `country` | `us` (default), `gb`, `eu`, `de`, `fr` or `kr` |
| `sort` | `default` (the store's own order; `relevance` and `featured` mean the same), `price_asc`, `price_desc`, `name_asc` or `name_desc` |
| `page` | The page of results, 1-100 (default 1) |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `path` | A listing on the store as a path: `categories[].path` or `children[].path` of `/categories`, e.g. `animals/bunnies`, `amuseables` or `collections/best-sellers`. Send `path` or `url`, not both |
| `url` | Or a listing link on a Jellycat store, e.g. `https://jellycat.com/animals/bears`; the store is read from it |
| `country` | As on search, with `path`. With `url` it may be left out; if sent it must match the link |
| `sort`, `page` | As on search |

### Categories (`/categories`)

| Parameter | Description |
|---|---|
| `country` | As on search |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `id` | The store's product id: `items[].id` of search or category on the same store, e.g. `303`. Send `id` or `url`, not both |
| `url` | Or one product link on a Jellycat store, e.g. `https://us.jellycat.com/bashful-silver-bunny/`; the store is read from it |
| `country` | As on search, with `id`. With `url` it may be left out; if sent it must match the link |

### Variant (`/variant`)

| Parameter | Description |
|---|---|
| `id` | Required. The store's product id (`product.id` of the product answer), e.g. `303` |
| `options` | Required. The size choice: `sizes[].options` of the product answer, as an object of option id to value id, e.g. `{"140": "324"}` (1 to 5 pairs) |
| `country` | As on search; the same store as the product answer |

### Reviews (`/reviews`)

| Parameter | Description |
|---|---|
| `id`, `url`, `country` | As on product |
| `page` | The page of reviews, 5 a page, 1-500 (default 1) |

Send `page` as a number; ids may be strings or numbers.

## Examples

All captured on 2026-12-12 on the US store (us.jellycat.com, USD).

### Search

`/search` with `{"query": "bunny"}`: `total` 498, `total_pages` 32, `count` 16, `has_more` true. One card (link and image left out), as shown by Jellycat:

```json
{
  "id": "303",
  "name": "Bashful Silver Bunny",
  "price": 23,
  "price_max": 300,
  "price_text": "$23.00 USD - $300.00 USD",
  "was_price": null,
  "was_price_text": null,
  "rrp_price": null,
  "rrp_price_text": null,
  "state": "available",
  "state_text": "Add to Bag",
  "position": 11
}
```

Report it as "Bashful Silver Bunny (id 303 on the US store), 23.00 to 300.00 USD across its sizes as shown by Jellycat, with the store's Add to Bag button". The cards on that page carried the store's own buttons Add to Bag, Out of Stock and Retired, each returned as `state` with its `state_text`.

### Category

`/category` with `{"path": "animals/bears", "sort": "price_asc"}`: `title` "Bears", `count` 24, `has_more` true (listings show no total). The second card (link and image left out):

```json
{
  "id": "322",
  "name": "Bartholomew Bear",
  "price": 23,
  "price_max": 150,
  "price_text": "$23.00 USD - $150.00 USD",
  "was_price": null,
  "was_price_text": null,
  "rrp_price": null,
  "rrp_price_text": null,
  "state": "available",
  "state_text": "Add to Bag",
  "position": 2
}
```

### Categories

`/categories` with `{}`: `count` 10 groups on the US store - New (`new`), Explore All (`shop-all`), Animals (`animals`, 15 listings such as Bears `animals/bears` and Bunnies `animals/bunnies`), Amuseables (`amuseables`, 4), Accessories (`bags-bag-charms`, 3), Baby (`baby`, 5), Books (`books`, 5), Personalized (`personalised`, 4), Gifts (`gift-ideas`, 24) and Collections (`collections`, 25, such as Best Sellers `collections/best-sellers`). One group, children shortened:

```json
{
  "id": "395",
  "name": "Amuseables",
  "path": "amuseables",
  "url": "https://us.jellycat.com/amuseables",
  "children": [
    { "id": null, "name": "Amuseables Food & Drink", "path": "amuseables/amuseables-food-drink", "url": "https://us.jellycat.com/amuseables/amuseables-food-drink", "children": [] }
  ]
}
```

### Product

`/product` with `{"id": "303"}` (link and images left out; three of six sizes, one of five reviews and part of `details` shown):

```json
{
  "store": "Jellycat US (us.jellycat.com, also serving Canada)",
  "country": "us",
  "currency": "USD",
  "language": "en",
  "requested": "303",
  "product": {
    "id": "303",
    "name": "Bashful Silver Bunny",
    "sku": "BAS3BS",
    "gtin": "670983073997",
    "price": 33,
    "price_text": "$33.00",
    "price_includes_tax": false,
    "in_stock": true,
    "purchasable": true,
    "message": null,
    "state": "available",
    "state_text": "Add to Bag",
    "retired": false,
    "availability": "InStock",
    "selected_size": "Medium",
    "sizes": [
      { "variant_id": "353", "sku": "BAS3BS", "name": "Medium", "options": { "140": "155" }, "selected": true, "status": "Live", "retired": false, "dimensions": "12.2in x 4.7in x 3.5in", "sitting_height": "9in", "release_date": "2012-01-01" },
      { "variant_id": "1623", "sku": "BAL2BS", "name": "Large", "options": { "140": "324" }, "selected": false, "status": "Retired", "retired": true, "dimensions": "14.2in x 5.9in x 5.1in", "sitting_height": "11in", "release_date": "2015-01-01" },
      { "variant_id": "1630", "sku": "BARB1BS", "name": "Really Big", "options": { "140": "331" }, "selected": false, "status": "Live", "retired": false, "dimensions": "26.4in x 12.2in x 8.7in", "sitting_height": "22in", "release_date": "2024-06-15" }
    ],
    "rating": { "average": 5, "count": 80 },
    "reviews": [
      { "rating": 5, "title": "So soft!", "text": "I got it to customize the ears and feet and it’s perfect! So soft and adorable", "date": "2026-11-29", "date_text": "Nov 29th 2026" }
    ],
    "categories": ["Baby/All Baby", "Collections/All Bashfuls", "Collections/All Soft Toys"],
    "details": {
      "material_composition": "100% Polyester",
      "filling": "Polyester Fibers, PE Beans",
      "age_suitability": "Suitable From Birth",
      "care_instructions": "86 degree Fahrenheit wash only. Do not tumble dry, dry clean, or iron. Check all labels upon arrival of purchase",
      "sub_brand": "Loveables",
      "release_date": "2012-01-01"
    }
  }
}
```

Report it as "Bashful Silver Bunny (id 303 on the US store): the Medium size at 33.00 USD before sales tax as shown by Jellycat, SKU BAS3BS, GTIN 670983073997, in stock; six sizes from Small to Giant, the store's status Live for Medium and Really Big and Retired for the other four; 5 stars from 80 reviews". The full answer had six sizes, five reviews, 26 images and 19 `details` entries.

### Variant

`/variant` with `{"id": "303", "options": {"140": "324"}}` (the Large size):

```json
{
  "product_id": "303",
  "options": { "140": "324" },
  "variant": {
    "variant_id": "1623",
    "sku": "BAL2BS",
    "gtin": "670983073980",
    "upc": null,
    "mpn": null,
    "price": 43,
    "price_text": "$43.00",
    "currency": "USD",
    "price_includes_tax": false,
    "in_stock": false,
    "purchasable": true,
    "message": "The selected product combination is currently unavailable."
  }
}
```

Report it as "Bashful Silver Bunny, Large (SKU BAL2BS, GTIN 670983073980): 43.00 USD as shown by Jellycat; the store's in-stock flag is false, with its message The selected product combination is currently unavailable." The call only reads the store's answer for that size; it never adds anything to a bag.

### Reviews

`/reviews` with `{"id": "1288", "page": 2}`: `name` "Smudge Elephant", `rating` {"average": 5, "count": 286}, `total_pages` 58, `count` 5, `has_more` true. One review:

```json
{ "rating": 5, "title": "Softest dreamie", "text": "One of my favourite smudge animals, it's so soft and cuddly. He is perfect!", "date": "2026-11-14", "date_text": "Nov 14th 2026" }
```

A product id the store does not have, a listing path it does not have or a size choice it does not offer is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def jellycat(endpoint, body):
    # usually 2 to 8 s; allow 60 s
    r = requests.post(f"{BASE}/api/v1/jellycat/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Keyword search on the US store (1 credit)
res = jellycat("search", {"query": "bunny"})["data"]
print(res["total"], res["total_pages"])
for i in res["items"]:
    print(i["id"], i["name"], i["price"], i["price_max"], i["state"], i["state_text"])

# 2. One listing on the UK store, price low to high (1 credit)
cat = jellycat("category", {"path": "animals/bears", "country": "gb", "sort": "price_asc"})["data"]
print(cat["title"], cat["currency"], cat["count"], cat["has_more"])

# 3. One product with its sizes (1 credit), then the price of one size (1 credit)
p = jellycat("product", {"id": "303"})["data"]["product"]
print(p["name"], p["selected_size"], p["price"], p["sku"], p["gtin"], p["rating"])
for s in p["sizes"]:
    print(s["name"], s["sku"], s["status"], s["options"])
v = jellycat("variant", {"id": "303", "options": {"140": "324"}})["data"]["variant"]
print(v["sku"], v["price"], v["in_stock"], v["message"])

# 4. The next page of reviews (1 credit)
rev = jellycat("reviews", {"id": "303", "page": 2})["data"]
print(rev["rating"], [(x["rating"], x["title"], x["date"]) for x in rev["reviews"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store`, `country`, `currency`, `language` and `notes` that restate the limits.

- **search** - `store`, `country`, `currency`, `language`, `query`, `sort`, `page`, `page_size`, `total`, `total_pages`, `count`, `has_more`, `items` [{`id`, `name`, `url`, `image`, `price`, `price_max`, `price_text`, `was_price`, `was_price_text`, `rrp_price`, `rrp_price_text`, `state`, `state_text`, `position`}], `sorts`, `notes`.
- **category** - `store`, `country`, `currency`, `language`, `path`, `url`, `title`, `sort`, `page`, `page_size`, `count`, `has_more`, `items` (as search), `sorts`, `notes`. No total: the store shows none on its listings.
- **categories** - `store`, `country`, `currency`, `language`, `count`, `categories` [{`id`, `name`, `path`, `url`, `children` [{`id`, `name`, `path`, `url`, `children`}]}], `notes`. `id` is the store's category id, null where the menu gives none (the listings under a group, and the groups on the Korean store); `path` is what `/category` takes.
- **product** - `store`, `country`, `currency`, `language`, `requested`, `product` {`id`, `name`, `url`, `sku`, `gtin`, `price`, `price_text`, `price_includes_tax`, `in_stock`, `purchasable`, `message`, `state`, `state_text`, `retired`, `availability`, `selected_size`, `sizes` [{`variant_id`, `sku`, `name`, `options`, `selected`, `status`, `retired`, `dimensions`, `sitting_height`, `release_date`}], `rating` {`average`, `count`}, `reviews`, `categories`, `breadcrumbs` [{`name`, `url`}], `images`, `details`}, `notes`.
- **variant** - `store`, `country`, `currency`, `language`, `product_id`, `options`, `variant` {`variant_id`, `sku`, `gtin`, `upc`, `mpn`, `price`, `price_text`, `currency`, `price_includes_tax`, `in_stock`, `purchasable`, `message`}, `notes`.
- **reviews** - `store`, `country`, `currency`, `language`, `product_id`, `name`, `page`, `page_size`, `total_pages`, `has_more`, `rating` {`average`, `count`}, `count`, `reviews` [{`rating`, `title`, `text`, `date`, `date_text`}], `notes`.

Prices are numbers in the answer's `currency`; `price_text`, `was_price_text`, `rrp_price_text` and `state_text` are the store's own text. `id` on a card is the store's product id and the key for `/product`, `/variant` and `/reviews` on the same store. `details` are the page's product facts as the store writes them (keys such as `material_composition`, `filling`, `age_suitability`, `safety_certificates`, `care_instructions`, `sub_brand`, `release_date`; book facts on books). `date` on a review is YYYY-MM-DD when it can be read, `date_text` as the store writes it. A product offered in one form only has no `sizes`.

## Guardrails

- Name the store on first mention, e.g. "Jellycat (us.jellycat.com)" or "Jellycat (de.jellycat.com)", and give every price in the answer's `currency`. Never call this an official Jellycat API, and never suggest that Jellycat is involved: Scavio is not affiliated with or endorsed by Jellycat.
- Prices: every price is "as shown by Jellycat" at the `fetched_at` time. Quote `was_price` and `rrp_price` only as the store shows them; never compute a saving, never call a price the lowest, and never convert between currencies.
- Labels: quote `state`, `state_text`, `sizes[].status`, `availability` and the stock flags as the store's own labels at that moment. Retired is the store's own label for an item or size, reported as shown; do not describe it as anything more. Never present a flag as a unit count or as store stock, and never predict when an item or size will be available.
- Use: keep every use descriptive - answering the user's own question about a toy, its price, its sizes or its reviews at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for a size or a price. Scavio does not store Jellycat data: each call fetches the public page at the moment the request asks for it, with no response cache. Jellycat's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name and id; do not link to Jellycat pages, and do not republish images, product text or review text at length.
- Reviews: reviewer names are never returned; do not try to identify a reviewer.
- Read-only: this skill never signs in, never adds to a bag, never reserves and never orders anything.
- Never fabricate prices, ids, SKUs, GTINs, sizes, labels, stock flags, ratings or reviews. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("The Jellycat store is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("The Jellycat store is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a product the store does not have (`Jellycat has no product ... on this store (take id from search or category with the same country, or send a product link).`), a listing path it does not have (`Jellycat has no listing at ... on this store (the categories endpoint lists the store's own paths).`) or a size choice it does not offer (`Jellycat does not offer this size choice for product ... on this store (send sizes[].options of the product answer, with the same country).`). An id from another store does not name the same product there. Take ids, paths and options from a previous answer rather than guessing them.
- An empty answer is charged too: no results for a search ("Jellycat shows no results for this search."), a page past the last ("Jellycat shows no results on this page (the search has fewer pages)." or "Jellycat shows no more products past this page." or "Jellycat shows no more reviews past this page."), no products on a listing ("Jellycat shows no products on this listing."), no reviews ("Jellycat shows no reviews for this product."). `notes` says so.
- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, one over 100 characters or without a letter or digit; a `country` outside the six; a `sort` outside the five; a `page` outside 1-100 (reviews 1-500); neither or both of `path` and `url`, or of `id` and `url`; a path or link that is not a listing or a product on a Jellycat store; a `country` that does not match the link; an `id` that is not a product id; `options` that are not an object of 1 to 5 option id / value id pairs.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=jellycat-api).
- Allow a client timeout of 60 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.125.0
npm install scavio@0.126.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.jellycat.search({ query: "bunny", sort: "price_asc" });
const { data: list } = await scavio.jellycat.category({ path: "animals/bears", country: "gb" });
const { data: menu } = await scavio.jellycat.categories({ country: "de" });
const { data: product } = await scavio.jellycat.product({ id: "303" });
const { data: size } = await scavio.jellycat.variant({ id: "303", options: { "140": "324" } });
const { data: reviews } = await scavio.jellycat.reviews({ id: "1288", page: 2 });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.jellycat.search(...)`, `client.jellycat.category(...)`, `client.jellycat.categories(...)`, `client.jellycat.product(...)`, `client.jellycat.variant(...)` and `client.jellycat.reviews(...)`, with the same parameter names as keyword arguments: `client.jellycat.search(query="bunny", country="gb")`, `client.jellycat.category(path="amuseables", sort="name_asc")`, `client.jellycat.product(id="303")`, `client.jellycat.variant(id="303", options={"140": "324"})`, `client.jellycat.reviews(id="1288", page=2)`. Allow 60 s.

## MCP

The Scavio MCP server exposes the six endpoints as tools: `search_jellycat`, `get_jellycat_category`, `get_jellycat_categories`, `get_jellycat_product`, `get_jellycat_variant` and `get_jellycat_reviews`. Jellycat is opt-in: add `jellycat` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,jellycat"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/jellycat-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=jellycat-api), [category](https://scavio.dev/docs/jellycat-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=jellycat-api), [categories](https://scavio.dev/docs/jellycat-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=jellycat-api), [product](https://scavio.dev/docs/jellycat-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=jellycat-api), [variant](https://scavio.dev/docs/jellycat-variant?utm_source=agent-skills&utm_medium=skill&utm_campaign=jellycat-api), [reviews](https://scavio.dev/docs/jellycat-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=jellycat-api). Platform page: [scavio.dev/jellycat-api](https://scavio.dev/jellycat-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=jellycat-api).
