---
name: spirit-halloween-spencers-api
description: Spirit Halloween and Spencer's API for Spirit Halloween and Spencer's (spirithalloween.com and spencersonline.com, the US Halloween costume and decor store and the US gift and pop culture store of one company; brand spencers or spirithalloween, US store, USD, prices national) - what an item costs and where it can be picked up, as shown by Spencer's or Spirit Halloween - each item's price and the original price shown with it, a sale flag, the site's own promotion text, rating and review count, the online units the site lists, every color and size with its own price and ship-to-me units, and for a US ZIP or a city the 10 nearest stores with whether the item can be picked up there and the exact units per variant at one store (on 2026-12-06 Spencer's 16 Inch Black Base Magma Lava Lamp showed USD 49.99 and could be picked up at all 8 stores the store picker listed near ZIP 33101, with 9 units at the nearest; the Spirit Halloween menu held 11 sections and 753 category links) with keyword search and category, sale and clearance pages, 24 or 48 a page, in the site's six sorts with size, license, color, gender, product type and in-stock filters; the site menu; search suggestions; stores near a ZIP, by state or by city with hours and business phone (Spencer's US and Canada; Spirit Halloween's seasonal stores); reviews, 6 a page up to page 10, with the rating breakdown. 8 endpoints, 1 credit each. Spirit Halloween store pickup only while its Halloween stores are open; no reviewer names.
version: 1.0.0
tags: spirit-halloween, spirithalloween, spirit-halloween-api, spirit-halloween-costumes, spirit-halloween-prices, spirit-halloween-stores, spencers, spencers-gifts, spencers-api, spencers-gifts-api, spencers-prices, spencers-store-stock, spencers-stores, spencers-reviews, halloween-costumes, halloween-decor, costumes, inflatables, animatronics, lava-lamps, band-merch, pop-culture-merch, gifts, clearance, store-pickup, store-stock, store-locator, product-data, us-retail, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/spencers-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=spirit-halloween-spencers-api
---

# Spirit Halloween + Spencer's API - Costumes, Gifts, Prices, Store Stock, Reviews

Read Spencer's (spencersonline.com) and Spirit Halloween (spirithalloween.com), two US stores of one company: keyword search, category, sale and clearance pages, the site menu, one product with every color and size, search suggestions, store locations, which nearby stores have an item for pickup with exact units at one store, and reviews. All 8 endpoints return structured JSON and cost 1 credit each. Every endpoint takes `brand`: `spencers` (the default) or `spirithalloween`. Product, category and store ids belong to one brand.

**The job this skill is for: what an item costs on Spencer's or Spirit Halloween, and which store near the user has it, as shown by the site.** Grid rows carry `product_id`, `name`, `url`, `price`, `original_price`, `on_sale`, `online_stock_units`, `rating`, `review_count` and `promotions`. `/product` adds the fulfillment options, clearance and online-only flags, details and every variant with `variant_id`, `sku`, `color`, `size`, its own `price` and `original_price`, `ship_to_me_units` and availability. `/store-stock` lists the nearest stores with whether the item can be picked up there, and the exact units per variant at one store.

Seven limits shape every answer, so say them plainly:
- **Values are as shown by Spencer's or Spirit Halloween.** `price` is the price the site shows and `original_price` the original price it shows with it; `on_sale` marks a price below the original price. `promotions` are the site's own promotion text (for example "BOGO 30% Gifts"): Scavio never applies one to a price and computes no discount or saving. Report them as "as shown by Spencer's" (or Spirit Halloween), with the `fetched_at` time.
- **US store, USD, national prices.** Both sites sell to the US in USD, and a price is the same online and in every store. Spencer's store locator also lists its Canadian stores; there is no Canadian price.
- **Spirit Halloween stores are seasonal.** Its Halloween stores open in late summer and close after Halloween (about August to October). Outside that window `/store-stock` with `brand` `spirithalloween` finds no store (the site's own message comes back in `message`, and the call is charged), and `/stores` lists only its "Spirit Christmas" pop-ups with their planned open and close dates. Never say Spirit Halloween store stock works year-round.
- **A price sort is the site's own.** `price_asc` and `price_desc` follow the site's sort; say so rather than promising strict price order.
- **Online units can lag.** `online_stock_units` on a grid row is what the site's search index lists; the product page's `variants[].ship_to_me_units` is the closer figure.
- **Stores by ZIP stay inside the ZIP's state.** `/stores` with a `zip` reads the nearest cities in that state; stores across a state line are not returned (send that `state`).
- **Reviews are 6 a page, up to page 10**, newest first, with the review summary, and are slow (10 to 45 seconds). Reviewer names, nicknames, locations and photo captions are never returned; `photo_count` counts a review's photos.

Not available: question and answer text, the weekly ad, UPC or GTIN codes, per-store prices (prices are national), price history, orders, carts and checkout.

Why not the official API: Spencer's and Spirit Halloween offer no public developer API. This skill reads the public pages of spencersonline.com and spirithalloween.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Spirit Halloween costumes and decor or Spencer's gifts by keyword with prices, original prices, sale flags, promotion text and ratings
- Browse a Spirit Halloween or Spencer's category, sale or clearance page or license page, sorted by featured, newest, top rated, best sellers or price, filtered by size, license, color, gender, product type or in stock online
- Read one Spencer's or Spirit Halloween product: price, original price, every color and size with its own price and units listed for shipping, fulfillment options, details
- Check which Spencer's stores near a ZIP or a city have an item for pickup, and how many units one store has per size (Spirit Halloween stores only in their Halloween season)
- Find Spencer's or Spirit Halloween stores near a ZIP, in a state or in one city, with address, hours and phone
- Read the reviews of a Spencer's or Spirit Halloween product with its rating breakdown
- List the site menu of either store, or the search box's suggestions

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=spirit-halloween-spencers-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=spirit-halloween-spencers-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Spencer's or Spirit Halloween call costs 1 credit, so 50 credits cover 50 calls.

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

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/spencers/search` | Keyword search, 24 or 48 a page, with total, pages, facets and the site's sorts | 1 |
| `POST /api/v1/spencers/category` | One category page (department, license, sale or clearance) with the same filters and sorts | 1 |
| `POST /api/v1/spencers/categories` | The site menu: top sections, their groups and category links | 1 |
| `POST /api/v1/spencers/product` | One product: price range, original price, sale and clearance flags, fulfillment options, details, every variant with its price and ship-to-me units | 1 |
| `POST /api/v1/spencers/suggestions` | The search box's suggestions, a spelling hint, its top products and their categories | 1 |
| `POST /api/v1/spencers/stores` | Stores near a US ZIP, a state's cities, or one city's stores, with address, hours and business phone | 1 |
| `POST /api/v1/spencers/store-stock` | The 10 nearest stores to a ZIP or a city with pickup availability for one variant, exact units per variant at one store, and the same-day delivery check | 1 |
| `POST /api/v1/spencers/reviews` | One page of reviews (6, newest first) with the rating distribution, recommended share and sub-ratings | 1 |

## Workflow

1. **Pick the store.** Send `brand` `spencers` (default) or `spirithalloween`. Ids from one brand do not work on the other; a `url` sets the brand.
2. **Find items.** `/search` with `query`, or `/categories` then `/category` with a `path` or `category_id`. Read `facets` for the filter names and values this grid offers. A keyword the site answers with a category page returns that category's items, with `redirected_to`.
3. **Narrow.** Add `filters` (facet name to one value), `in_stock`, `sort`, `page` and `page_size`. Page while `has_more` is true.
4. **Read one product.** `/product` with `product_id` (a row's `product_id`) or a product `url`. Its `variants[].variant_id` feeds `/store-stock`.
5. **Check stores.** `/store-stock` with the `product_id`, a `zip` (or `address` "City, ST") and optionally a `variant_id` (default: the first variant) and a `store_id` for the units. `/stores` gives store addresses and hours alone.
6. **Reviews.** `/reviews` with the `product_id` and `page` (allow a long client timeout).

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `brand` | every endpoint | `spencers` (default; spencersonline.com) or `spirithalloween` (spirithalloween.com). A `url` sets it; a `brand` that contradicts a `url` is refused |
| `query` | search (required) | Keywords, 1-100 characters, e.g. `lava lamp` |
| `path` | category (send one of `path`, `url`, `category_id`) | A category path from `/categories`, e.g. `/category/lava-lamps/pc/5531/310.uts` |
| `url` | category | A spencersonline.com or spirithalloween.com category link, e.g. `https://www.spencersonline.com/category/clearance/3257.uts` |
| `category_id` | category | A category number (`categories[].category_id`, or the last number in a category link), e.g. `310` |
| `sort` | search, category | `featured`, `newest`, `top_rated`, `price_asc`, `price_desc`, `best_sellers` (the site's six sorts). Without it: the site's default order |
| `page`, `page_size` | search, category | `page` 1-250; `page_size` 24 or 48 (default 48), the site's own page sizes |
| `filters` | search, category | An object of facet name to one value, up to 5, both from an answer's `facets` (`facets[].name` and `facets[].options[].value`), e.g. `{"size_display_name": "XL"}`. Common names: `size_display_name`, `license_display_name`, `color_display_name`, `gender_display_name`, `product_classification` |
| `in_stock` | search, category | `true`: items in stock online only |
| `product_id` | product, store-stock, reviews (send `product_id` or `url`) | A product id: a row's `product_id`, or the number before `.uts` in a product link, e.g. `175091` |
| `url` | product, store-stock, reviews | A product link, e.g. `https://www.spencersonline.com/product/16-inch-black-base-magma-lava-lamp/175091.uts`, instead of `product_id` |
| `zip` | stores (send one of `zip`, `state`, `url`), store-stock (send `zip` or `address`) | A 5-digit US ZIP code, e.g. `60601` |
| `radius` | stores | With `zip`: miles, `10`, `25`, `50` (default) or `100` |
| `state` | stores | A 2-letter state (Spencer's also Canadian provinces): its cities. With `city`: that city's stores |
| `city` | stores | With `state`: a city name as the store locator lists it, e.g. `Aurora` |
| `url` | stores | A store locator state or city page link, e.g. `https://stores.spencersonline.com/il/aurora/` |
| `address` | store-stock | A city and a 2-letter state instead of `zip`, e.g. `"Dallas, TX"` |
| `variant_id` | store-stock | The color and size to check: a `variants[].variant_id` from `/product`. Default: the first variant |
| `store_id` | store-stock | A 5-digit store number (`stores[].store_id`) for `store_units`. Default: the nearest store with the item |
| `page` | reviews | Review page, 1-10 (6 reviews a page) |
| `query` | suggestions (required) | What has been typed so far, 1-100 characters, e.g. `lava` |

## Examples

### Search

`/search` with `{"query": "hoodie", "sort": "price_asc", "page_size": 24}` on Spencer's: `total` 124, `total_pages` 6, 24 rows on page 1, `has_more` true. One row, as shown by Spencer's:

```json
{
  "product_id": "291287",
  "sku": "04816062",
  "name": "Slipknot This Is 1999 Tour Hoodie",
  "price": 59.99,
  "original_price": 59.99,
  "on_sale": false,
  "online_stock_units": 21,
  "rating": 0,
  "review_count": 0,
  "product_type": "Hoodies",
  "categories": ["Sweatshirts & Outerwear", "Music & Band", "Metal", "Hoodies"],
  "promotions": []
}
```

The same answer carried 5 facets (Color, Price, License, Size, Product Type) and the site's six sort choices.

### Category

`/category` for Lava Lamps (`category_id` 310) with `sort` `price_desc` and `page_size` 24: `total` 64, `total_pages` 3, rows such as the 16.3 Inch Opalescent Pearl Lava Lamp at USD 49.99, and 8 facets (among them Size with `32 OZ`, `20 OZ` and `52 OZ`, Product Type and Theme).

`/categories` with `{"brand": "spirithalloween"}`: the Spirit Halloween site menu, 11 sections and 753 category links (Christmas, Gifting, Halloween Costumes, Decorations, Animatronics, TV, Movies & Gaming, Costume Ideas, Costume Accessories, Apparel, Collectibles, Sale). Sale and clearance are categories: Spirit Halloween's sale tree is `/category/sale/1861.uts`, Spencer's clearance `/category/clearance/3257.uts`.

### Product

`/product` with `{"product_id": "279305"}`. Abridged, as shown by Spencer's:

```json
{
  "brand": "spencers",
  "currency": "USD",
  "product_id": "279305",
  "master_sku": "04607172",
  "name": "Sleep Token Hoodie",
  "category": "Sleep Token Shirts & Merch",
  "price": 49.99,
  "price_max": 49.99,
  "original_price": 49.99,
  "on_sale": false,
  "on_clearance": false,
  "online_only": false,
  "ship_to_me_units": 413,
  "fulfillment": { "ship_to_me": true, "pickup_in_store": true, "same_day_delivery": true },
  "rating": 5,
  "review_count": 6,
  "variant_count": 4,
  "variants": [
    { "variant_id": "629942", "sku": "04607198", "color": "GRAY", "size": "ADULT EX LARGE", "price": 49.99, "original_price": 49.99, "on_sale": false, "ship_to_me_units": 126, "availability": "in_stock", "online": true, "pickup_in_store": true, "ship_to_store": true, "always_in_stock": false },
    { "variant_id": "629943", "sku": "04607206", "color": "GRAY", "size": "ADULT XXL", "price": 49.99, "original_price": 49.99, "on_sale": false, "ship_to_me_units": 9, "availability": "in_stock", "online": true, "pickup_in_store": true, "ship_to_store": true, "always_in_stock": false }
  ]
}
```

`ship_to_me_units` on the product is the sum of the variants' units listed for shipping. `details` held the listed specs (material, care, sizing notes).

### Stores and store stock

`/stores` with `{"zip": "60504", "radius": 25}`: 4 Spencer's stores in Illinois, nearest first; the first is Fox Valley Mall (`store_id` `00889`, Aurora, IL, 1.75 miles), with the business phone and regular weekly hours.

`/store-stock` with `{"product_id": "175091", "zip": "33101"}` (the 16 Inch Black Base Magma Lava Lamp): `count` 8, `available_count` 8, and units at the nearest store with the item. Abridged:

```json
{
  "variant": { "variant_id": "412403", "sku": "03479375", "color": "MULTI-COLOR", "size": "52 OUNCE" },
  "stores": [
    { "store_id": "00622", "name": "DOLPHIN", "mall": "DOLPHIN MALL", "city": "MIAMI", "state": "FL", "distance_mi": 11.59, "status": "Store will Re-Open at 11:00 AM", "available": true, "pickup_text": "Item available for pickup" }
  ],
  "store_units": {
    "store_id": "00622",
    "store_name": "DOLPHIN",
    "variants": [
      { "variant_id": "412403", "state": "IN_STOCK", "units": 9, "message": "FREE pickup today", "low_stock_message": "Hurry! Only 9 left in stock!" }
    ]
  },
  "same_day_delivery": { "available": null, "store_id": null, "stores_in_range": 0 }
}
```

The 9 units are the store's units as the product page shows them; `same_day_delivery` found no store in range for this ZIP.

### Suggestions and reviews

`/suggestions` with `{"query": "lava"}`: 5 suggestions (lava lamp, lava lamps, lava lamp lava, lava light, lava lamps lava), `did_you_mean` ["love"], `redirect_url` the Lava Lamps category, `total_products` 65, the top products with prices and their categories.

`/reviews` with `{"product_id": "175091"}`: `total_reviews` 74, `rating_count` 84, `average_rating` 4.99 (83 five-star and 1 four-star ratings), `recommended_ratio` 0.95, sub-ratings Durability 4.84 and Value 4.97, `pages_total` 13, and the 6 newest reviews (rating, title, text, date, helpful votes, verified buyer, photo count), with no reviewer names. Pages past 10 are not served.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def spencers(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/spencers/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search Spencer's (1 credit)
grid = spencers("search", {"query": "lava lamp", "sort": "best_sellers", "page_size": 24})["data"]
print(grid["total"], [(i["product_id"], i["name"], i["price"], i["original_price"]) for i in grid["items"][:5]])

# 2. One product with its variants (1 credit)
p = spencers("product", {"product_id": grid["items"][0]["product_id"]})["data"]
print(p["name"], p["price"], [(v["variant_id"], v["size"], v["ship_to_me_units"]) for v in p["variants"]])

# 3. Which stores near a ZIP have it for pickup, and units at one store (1 credit)
s = spencers("store-stock", {"product_id": p["product_id"], "zip": "33101"})["data"]
print(s["available_count"], [(x["name"], x["available"]) for x in s["stores"][:5]], s["store_units"])

# 4. The Spirit Halloween menu (1 credit)
menu = spencers("categories", {"brand": "spirithalloween"})["data"]
print(menu["section_count"], [c["name"] for c in menu["categories"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `brand`, `brand_name`, `country` (`us`), `currency` (`USD`) and `notes` that restate the limits.

- **search / category** - `query` and `redirected_to` (search) or `category_id`, `path`, `url` (category), `filters`, `in_stock`, `sort` (`default` when none), `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `items` [{`product_id`, `sku`, `style_sku`, `name`, `url`, `image`, `price`, `original_price`, `on_sale`, `online_stock_units`, `rating`, `review_count`, `size`, `gender`, `age_group`, `product_type`, `product_brand`, `categories`, `category_ids`, `promotions`}], `facets` [{`name`, `label`, `options` [{`value`, `count`}]}], `sort_options` [{`value`, `label`}].
- **categories** - `section_count`, `category_count`, `categories` [{`name`, `category_id`, `path`, `url`, `children` [the same shape]}]. A group without a `path` is a heading.
- **product** - `product_id`, `master_sku`, `name`, `url`, `product_brand`, `category`, `license`, `breadcrumbs` [{`name`, `url`}], `price` (lowest variant price), `price_max`, `original_price`, `on_sale`, `on_clearance`, `online_only`, `print_on_demand`, `ship_to_me_units`, `fulfillment` {`ship_to_me`, `pickup_in_store`, `same_day_delivery`}, `rating`, `review_count`, `details`, `images`, `variant_count`, `variants` [{`variant_id`, `sku`, `color`, `size`, `price`, `original_price`, `on_sale`, `ship_to_me_units`, `availability`, `online`, `pickup_in_store`, `ship_to_store`, `always_in_stock`}].
- **suggestions** - `query`, `count`, `suggestions`, `did_you_mean`, `redirect_url`, `total_products`, `products` [{`product_id`, `name`, `url`, `image`, `price`, `original_price`, `rating`, `review_count`}], `categories` [{`name`, `category_id`, `path`, `url`}].
- **stores** - by `zip`: `zip`, `state`, `radius_mi`, `directory`, `count`, `stores` [{`store_id`, `name`, `address_lines`, `city`, `state`, `postal_code`, `country`, `latitude`, `longitude`, `phone`, `hours` [{`day`, `open`, `close`}], `open_date`, `planned_open_date`, `planned_close_date`, `url`, `distance_mi`}]; by `state`: `state`, `directory`, `count`, `cities` [{`name`, `city`, `url`, `latitude`, `longitude`}]; by `state` and `city` or a city `url`: `state`, `city`, `directory`, `count`, `stores`. `directory` is `stores` for Spencer's and `halloween` or `christmas` for Spirit Halloween.
- **store-stock** - `product_id`, `name`, `master_sku`, `zip`, `address`, `variant` {`variant_id`, `sku`, `color`, `size`}, `count`, `available_count`, `stores` [{`store_id`, `name`, `mall`, `address_lines`, `city`, `state`, `zip`, `distance_mi`, `status`, `available`, `pickup_text`}], `message`, `store_units` {`store_id`, `store_name`, `variants` [{`variant_id`, `sku`, `color`, `size`, `state`, `units`, `message`, `low_stock_message`}]} or null, `same_day_delivery` {`available`, `store_id`, `store_name`, `city`, `state`, `zip`, `stores_in_range`} (with `zip` only; null when the check could not be read).
- **reviews** - `product_id`, `review_page_id`, `total_reviews`, `rating_count`, `average_rating`, `rating_distribution`, `recommended_ratio`, `sub_ratings` [{`name`, `value`}], `page`, `page_size`, `pages_total`, `has_more`, `count`, `reviews` [{`id`, `rating`, `title`, `text`, `created_at`, `recommended`, `helpful_votes`, `not_helpful_votes`, `verified_buyer`, `staff_reviewer`, `sub_ratings`, `photo_count`}].

Prices are decimals in USD. Store `status`, `pickup_text` and the units `message` are the site's own words.

## Guardrails

- Name the store "Spencer's (spencersonline.com)" or "Spirit Halloween (spirithalloween.com)" on first mention, by the `brand` the answer carries, and give every price in USD.
- Prices: `price`, `original_price`, promotion text, ratings and counts are "as shown by Spencer's" (or Spirit Halloween) at the `fetched_at` time. Never compute a discount, saving or "real" price from `original_price` or a promotion, never apply a promotion to a price yourself, and never call an item the cheapest, a bargain or a deal beyond the site's own words. Say that a price sort is the site's own order.
- Store stock: give units only as `store_units` shows them for that one store, and pickup as the store list shows it. For Spirit Halloween, say that its store pickup runs only while its Halloween stores are open (about August to October); outside that window report the site's `message`, never a guess.
- Reviews: never try to identify a reviewer. Quote a review's rating and title; summarize text rather than republishing it.
- Examples and answers: keep to what the user asked for. When showing what a store sells, use everyday items (costumes, decor, lava lamps, band shirts and hoodies, gifts) rather than listing every department.
- Use: keep every use descriptive - answering the user's own question about an item, a category or a store at the moment they ask. The terms of use shared by spencersonline.com and spirithalloween.com prohibit using any robot, spider, scraper or other automatic device to monitor, gather, copy or distribute the site's content. Do not store the answers, build a collection of products, prices or reviews from them, republish or resell them, track prices or stock over time, or feed them into any model or dataset. Scavio does not store Spencer's or Spirit Halloween data: each call fetches the public page at the moment the request asks for it, with no response cache. Read the current terms for your use case and get your own advice. This is not legal advice.
- Links and content: refer to products by name and `product_id`; do not republish photos, product descriptions or review text.
- Never fabricate prices, ids, units, availability, store details, ratings or counts. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a `product_id` that is not 4-7 digits; a `url` that is not a Spencer's or Spirit Halloween product, category or store locator link; a `brand` that contradicts the `url`; `product_id` and `url` naming different products; not exactly one of `path`, `url`, `category_id`; a `filters` name that is not a facet name, a filter given twice or more than 5 filters; a `page_size` other than 24 or 48; not exactly one of `zip`, `state`, `url` on stores, `city` without `state`, `radius` without `zip`, a `radius` other than 10, 25, 50 or 100; not exactly one of `zip` and `address` on store-stock, an `address` that is not "City, ST"; a `zip` that is not a known US ZIP code; a `variant_id` that is not digits or a `store_id` that is not 5 digits; a `sort` not in the list.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a product id the brand does not have, a category the brand does not have, a `variant_id` that is not one of the product's variants, or a city the brand's store locator does not list.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=spirit-halloween-spencers-api).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`.
- A page past the last returns `count` 0, not an error. Spirit Halloween store-stock outside its Halloween season returns no stores and the site's own `message` (charged).
- Search, category, product and suggestions answer in 2-6 seconds; `/stores` takes 3-15 seconds, `/store-stock` 8-20 seconds and `/reviews` 10-45 seconds (later pages longer). Allow a client timeout of 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: grid } = await scavio.spencers.search({ query: "lava lamp", sort: "best_sellers" });
const { data: item } = await scavio.spencers.product({ product_id: "279305" });
const { data: stock } = await scavio.spencers.storeStock({ product_id: "175091", zip: "33101" });
const { data: menu } = await scavio.spencers.categories({ brand: "spirithalloween" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.spencers.search(...)`, `category`, `categories`, `product`, `suggestions`, `stores`, `store_stock` and `reviews`, with the same parameter names as keyword arguments (in JavaScript, `storeStock`).

## MCP

The Scavio MCP server exposes all 8 endpoints as tools: `search_spencers`, `get_spencers_category`, `get_spencers_categories`, `get_spencers_product`, `get_spencers_suggestions`, `get_spencers_stores`, `get_spencers_store_stock` and `get_spencers_reviews`. Spencer's and Spirit Halloween are opt-in: add `spencers` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,spencers"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/spencers-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=spirit-halloween-spencers-api), [category](https://scavio.dev/docs/spencers-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=spirit-halloween-spencers-api), [categories](https://scavio.dev/docs/spencers-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=spirit-halloween-spencers-api), [product](https://scavio.dev/docs/spencers-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=spirit-halloween-spencers-api), [suggestions](https://scavio.dev/docs/spencers-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=spirit-halloween-spencers-api), [stores](https://scavio.dev/docs/spencers-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=spirit-halloween-spencers-api), [store stock](https://scavio.dev/docs/spencers-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=spirit-halloween-spencers-api), [reviews](https://scavio.dev/docs/spencers-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=spirit-halloween-spencers-api). Platform page: [scavio.dev/spencers-api](https://scavio.dev/spencers-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=spirit-halloween-spencers-api).
