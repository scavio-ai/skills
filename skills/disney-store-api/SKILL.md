---
name: disney-store-api
description: Disney Store API for Disney Store (disneystore.com, shopDisney; the US store only, USD) - what an item costs on Disney Store and whether it can be ordered online, as shown by Disney Store - the price, the struck original price shown next to it, a price range's high end, the site's own badges (Limited Time Offer, New, Low Stock, Sold Out) and callouts (DAILY DEAL), the date the shown price ends (a sale's end date when the site gives one), the online stock word and flags (in stock, low stock, sold out, pre-order, back-order with the in-stock date), the most one order may hold and the promotions that apply, every size or color with its variant id and price, details, features, images, the rating and the newest reviews with the rating breakdown (on 2026-12-06 the Stitch Gingerbread Plush, pid 415131166349, showed USD 18.89 with a struck USD 26.99 and a price end date of 2026-12-07 07:59 UTC as shown; the Sorcerer Mickey Mouse Pullover Sweatshirt for Adults showed USD 69.99 in six sizes, size M "In Stock" with at most 20 per order) with keyword search and category, character, brand, franchise, movie and sale listings, up to 48 a page, in the site's four sorts with product type, character, franchise, movie or show, gender, age, size, brand, toys by age and department filters, an on-sale switch and a price band; search box suggestions; the site menu. 7 endpoints, 1 credit each. US store only, no unit counts, no store stock, no reviews past the newest 8, no reviewer names.
version: 1.0.0
tags: disney-store, disneystore, disneystore-com, shopdisney, shop-disney, disney-store-api, shopdisney-api, disney-store-prices, disney-store-sale, disney-store-search, disney-store-reviews, disney-merchandise, disney-merch, disney-plush, disney-toys, disney-collectibles, disney-pins, disney-clothing, disney-costumes, star-wars-merchandise, marvel-merchandise, pixar-merchandise, loungefly, spirit-jersey, sale-end-date, pre-order, back-order, low-stock, product-search, product-data, product-reviews, us-retail, usd, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/disneystore-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=disney-store-api
---

# Disney Store API - shopDisney Prices, Sale End Dates, Stock Flags, Reviews

Read Disney Store (disneystore.com, also called shopDisney), the US online store for Disney, Pixar, Marvel and Star Wars merchandise: keyword search, category, character, brand, franchise, movie and sale listings, one product with every size or color, the price and stock flags of one product or size, the search box's suggestions, the newest reviews and the site menu. All 7 endpoints return structured JSON and cost 1 credit each.

This skill covers the US Disney Store only, in USD (`country` accepts `us` only). Scavio is not affiliated with or endorsed by Disney; this skill reads the public pages of the store on request.

**The job this skill is for: what an item costs on Disney Store, until when the shown price runs, and whether it can be ordered online, as shown by Disney Store.** Grid rows carry `pid`, `name`, `url`, `price`, `price_max`, `was_price`, `rating`, `review_count`, `badges`, `callout` and the `availability` word. `/product` adds every size or color with its `variant_id` and price, details, features and images. `/availability` gives one product's or one size's price, `was_price`, `price_ends_at`, the stock flags, `max_quantity` and the promotions that apply.

Five limits shape every answer, so say them plainly:
- **Prices are as shown by Disney Store.** `price` is the price the site shows, `was_price` the struck original price it shows next to it (null when none is shown), and `price_max` the high end when the site shows a price range. `badges` (e.g. "Limited Time Offer", "New", "Low Stock", "Sold Out") and `callout` (e.g. "DAILY DEAL") are the site's own labels. `promotions` are the site's own promotion text: Scavio never applies one to a price and computes no discount or saving. Report figures "as shown by Disney Store", with the `fetched_at` time.
- **No unit counts.** The site shows flags, not quantities: `availability` (e.g. `in_stock`), and on `/availability` the `availability_messages` (e.g. "In Stock"), `low_stock`, `sold_out`, `pre_order`, `back_order` and `in_stock_date`. There is no store stock or store pickup.
- **Sale end dates are on `/availability`.** `price_ends_at` is the date the site gives for the end of the current price (a sale's end date), null when it gives none. Grid rows and `/product` do not carry it.
- **Some keywords land on a listing.** The site sends some keywords to a character, brand or category page (e.g. "spirit jersey" to `/brands/spirit-jersey/`). The answer then names it in `redirected_to` and its items are that page's, with your sort, filters and paging kept. A keyword that goes straight to one product returns it in `product`. A guessed listing path can also land elsewhere (`redirected_to`); take paths from `/categories` or `/suggestions`.
- **Reviews are the newest 8 at most**, with the product's review statistics. Older reviews are not offered. Reviewer names, nicknames and locations are never returned.

Not available: other countries' Disney stores, unit counts, store stock and store locations, reviews past the newest 8, question and answer text, price history, orders, carts and checkout.

Why not the official API: Disney Store offers no public developer API for shopDisney product data. This skill reads the public pages of disneystore.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Disney Store by keyword with prices, struck original prices, badges, ratings and online stock words
- Browse a Disney Store category, character, brand, franchise, movie or show page, or the sale page, sorted by most popular, newest or price, filtered by product type, character, franchise, movie or show, gender, age, size, brand, toys by age or department, on sale only or within a price band
- Read one Disney Store product: price, struck original price, sizes or colors with their variant ids and prices, details, features, images and rating
- Check one Disney Store product or size: the price, until when the shown price runs, whether it is in stock, low stock, sold out, on pre-order or back-order, and the most one order may hold
- Read the newest reviews of a Disney Store product with its rating breakdown and quality and value ratings
- List the Disney Store menu, or the search box's suggestions for what the user has typed

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=disney-store-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=disney-store-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Disney Store call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/disneystore/search` | Keyword search: sorted, filtered and paged (up to 48 a page), with total, the site's filters and the price span | 1 |
| `POST /api/v1/disneystore/listing` | The items of one listing page (category, character, brand, franchise, movie or show page, or the sale page) by path or link, with the same controls | 1 |
| `POST /api/v1/disneystore/product` | One product by id or link: price, struck original price, badges, sizes or colors with variant ids and prices, details, features, images, rating | 1 |
| `POST /api/v1/disneystore/availability` | One product's or one size's price, struck original price, the date the shown price ends, stock flags, order limit and promotions | 1 |
| `POST /api/v1/disneystore/suggestions` | The search box's suggestions: listing pages and searches for what has been typed, and top products | 1 |
| `POST /api/v1/disneystore/reviews` | The newest reviews of one product (up to 8) with the rating breakdown and sub-ratings | 1 |
| `POST /api/v1/disneystore/categories` | The site menu: 8 sections and their links, each with the path to send to listing | 1 |

## Workflow

1. **Find the item.** `/search` with `query`, or `/listing` with a `path` from `/categories` or from a `/suggestions` term of kind `listing` (e.g. `/characters/disney/stitch/`, `/brands/loungefly/`, `/sale/`).
2. **Narrow.** Send a facet's `name` and an `options[].value` back in `filters`; add `on_sale`, `min_price` / `max_price`, `sort`, `page` and `page_size`.
3. **Read one product.** `/product` with a row's `pid` or `url`. A clothing item usually has a master id ending in `M` with sizes in `options`.
4. **Check price and stock.** `/availability` with the same `pid`; for one size of a master, add `options` (e.g. `{"size": "M"}`) or send that size's `variant_id` as `pid`.
5. **Reviews.** `/reviews` with the same `pid` or `url`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required), suggestions (required) | Keywords, 1-100 characters, e.g. `lightsaber`. On suggestions, what has been typed so far, e.g. `elsa` |
| `path` | listing (send `path` or `url`) | A listing path as `/categories` or a `/suggestions` term gives it, e.g. `/toys-plush/plush/`, `/characters/disney/stitch/`, `/brands/loungefly/`, `/sale/` |
| `url` | listing | Or a disneystore.com listing link, e.g. `https://www.disneystore.com/sale/`. Its own filters, price band and sort are kept unless you send your own |
| `sort` | search, listing | `most_popular`, `newest`, `price_asc` or `price_desc` (the site's four sorts). Omitted: the site's own default order |
| `page` | search, listing | Page 1-200 |
| `page_size` | search, listing | Items per page, 1-48 (default 24, the site's own page). A page of 48 can take about 30 s |
| `filters` | search, listing | An object of filter name to one value or an array of values, e.g. `{"character": "Stitch"}`, `{"product_type": ["Lightsabers", "Face Masks"]}`. Names: `product_type`, `character`, `franchise`, `movie_show`, `gender`, `age`, `size`, `brand`, `toys_by_age`, `department`. Values come from an answer's `facets[].options[].value`; a value with a comma (e.g. `"Cars, Trains & RC Toys"`) is one value, never split it. Up to 6 filters, up to 10 values each |
| `on_sale` | search, listing | `true`: only items the site marks as on sale |
| `min_price`, `max_price` | search, listing | A price band in USD, e.g. `10` and `30` |
| `pid` | product, availability, reviews (send `pid` or `url`) | A Disney Store product id as a string: `items[].pid`, an `options[].values[].variant_id` of product, or the number ending a product link, e.g. `"415131166349"`. A master id ends in `M`, e.g. `"5201058381487M"`. Ids are case-sensitive (a trailing `m` is read as `M`) |
| `url` | product, availability, reviews | Or a disneystore.com product link, e.g. `https://www.disneystore.com/stitch-gingerbread-plush-lilo-and-stitch-12-415131166349.html` |
| `options` | availability | For a master id only: the size or color to price, as product `options[].attribute` to `values[].value`, e.g. `{"size": "M"}` (up to 4 attributes) |
| `country` | every endpoint | Optional, `us` only (the default) |

`on_sale`, `min_price` and `max_price` have their own fields: do not send them inside `filters` (the `on_sale` facet a listing shows is that switch). Leave `filters` out rather than sending an empty object.

## Examples

### Search

`/search` with `{"query": "lightsaber"}`: `total` 58, `page_size` 24, `count` 24, `has_more` true, `sort` "default", `price_range` {`min` 19, `max` 401}, 6 facets (Product Type, Gender, Age, Franchise, Movie/Show, Character). The second row, as shown by Disney Store:

```json
{
  "pid": "418140894760",
  "name": "LIGHTSABER Blade 31'' – Star Wars: Galaxy's Edge",
  "url": "https://www.disneystore.com/lightsaber-blade-31-star-wars-galaxys-edge-418140894760.html",
  "image": "https://cdn-ssl.s7.shopdisney.com/is/image/DisneyShopping/1814047620347",
  "price": 54.99,
  "price_max": null,
  "was_price": null,
  "rating": 3.5,
  "review_count": 2,
  "badges": ["New"],
  "callout": null,
  "product_brand": null,
  "availability": "in_stock",
  "category": { "id": "collectibles-lightsabers-relics", "name": "Lightsabers and Relics" },
  "characters": [],
  "target_ages": ["Adults", "Kids"]
}
```

One facet, abridged, as the site's filter panel showed it:

```json
{
  "name": "product_type",
  "label": "Product Type",
  "options": [
    { "value": "Cars, Trains & RC Toys", "count": null, "selected": false },
    { "value": "Lightsabers", "count": null, "selected": false },
    { "value": "Replicas", "count": null, "selected": false }
  ]
}
```

`count` is null where the site shows no count. Sent back as `{"query": "lightsaber", "filters": {"product_type": "Cars, Trains & RC Toys"}}` the search returned 3 items. `{"query": "spirit jersey"}` answered with `redirected_to` "/brands/spirit-jersey/" and that page's 31 items. A search with no matches answers 200 with `total` 0 and no items.

### Listing

`/listing` with `{"path": "/toys-plush/plush/", "sort": "newest"}`: `canonical_url` "https://www.disneystore.com/toys-plush/plush/", `site_sort` "newest", `total` 353, `count` 24, `price_range` {`min` 5, `max` 151}, and 7 facets. One row on sale, as shown by Disney Store:

```json
{
  "pid": "415161753748",
  "name": "Mickey and Minnie Mouse Icons Christmas Tree Plush",
  "url": "https://www.disneystore.com/mickey-and-minnie-mouse-icons-christmas-tree-plush-415161753748.html",
  "image": "https://cdn-ssl.s7.shopdisney.com/is/image/DisneyShopping/1516039166125",
  "price": 27.99,
  "price_max": null,
  "was_price": 39.99,
  "rating": 4.5,
  "review_count": 2,
  "badges": ["Limited Time Offer"],
  "callout": null,
  "product_brand": null,
  "availability": "in_stock",
  "category": { "id": "plush", "name": "Plush" },
  "characters": ["Mickey Mouse", "Minnie Mouse"],
  "target_ages": ["Adults", "Kids"]
}
```

`was_price` is the struck original price as shown; report both figures as shown, never a computed saving. `/listing` with `{"path": "/sale/", "page": 3, "page_size": 48}` returned 48 of 1,014 sale items in about 29 s. A path that is not a listing is a charged `404`.

### Product

`/product` with `{"pid": "5201058381487M"}`. Abridged, as shown by Disney Store:

```json
{
  "pid": "5201058381487M",
  "page_pid": "5201058381487M",
  "name": "Sorcerer Mickey Mouse Pullover Sweatshirt for Adults – Fantasia",
  "url": "https://www.disneystore.com/sorcerer-mickey-mouse-pullover-sweatshirt-for-adults-fantasia-5201058381487M.html",
  "product_brand": "Disney",
  "item_number": "5201058381487M",
  "price": 69.99,
  "price_max": null,
  "was_price": null,
  "availability": "in_stock",
  "rating": 5,
  "review_count": 1,
  "badges": ["New"],
  "options": [
    {
      "attribute": "size",
      "label": "Size",
      "values": [
        { "value": "S", "variant_id": "452012202796", "price": 69.99, "url": "https://www.disneystore.com/sorcerer-mickey-mouse-pullover-sweatshirt-for-adults-fantasia-452012202796.html", "selectable": true },
        { "value": "M", "variant_id": "452012202871", "price": 69.99, "url": "https://www.disneystore.com/sorcerer-mickey-mouse-pullover-sweatshirt-for-adults-fantasia-452012202871.html", "selectable": true }
      ]
    }
  ],
  "variant_count": 6,
  "max_quantity": 20,
  "quantity_limit": null,
  "details": ["100% cotton", "Imported"]
}
```

(Abridged: six sizes, S to 3XL.) The answer also carries `breadcrumbs` [{`name`, `url`}], `features` (the page's feature bullets), `safety_warnings` and `images`. `selectable` is false where the site greys a value out. A dead id is a charged `404`.

### Availability

`/availability` with `{"pid": "5201058381487M", "options": {"size": "M"}}`. Abridged, as shown by Disney Store:

```json
{
  "requested_pid": "5201058381487M",
  "options_requested": { "size": "M" },
  "pid": "452012202871",
  "product_type": "variant",
  "master_id": "5201058381487M",
  "price": 69.99,
  "was_price": null,
  "price_starts_at": "2026-07-27T07:00:00.000Z",
  "price_ends_at": null,
  "available": true,
  "online": true,
  "ready_to_order": true,
  "sold_out": false,
  "availability_messages": ["In Stock"],
  "low_stock": false,
  "pre_order": false,
  "back_order": false,
  "in_stock_date": null,
  "max_quantity": 20,
  "quantity_limit": null,
  "promotions": []
}
```

The answer also carries `name`, `url`, `currency`, `options` (each value with `selected`, `selectable` and `notify_me`), `drop_ship`, `drop_ship_days`, `gift_wrappable`, `gated`, `restricted`, `shipping_restrictions` and `shipping_message`. On the same day `{"pid": "415131166349"}` (the Stitch Gingerbread Plush) answered `price` 18.89, `was_price` 26.99 and `price_ends_at` "2026-12-07T07:59:59.000Z": the date the site gives for the end of that price. The site does not answer for a dead id: that is an uncharged `502` after about 40 s; check the id with `/product` (a dead id is a `404` there).

### Suggestions

`/suggestions` with `{"query": "elsa"}`: `count` 8, `term_count` 2, `product_count` 6. The terms, as the search box showed them:

```json
[
  { "text": "Elsa", "in": "Characters", "kind": "listing", "path": "/characters/disney/elsa/", "url": "https://www.disneystore.com/characters/disney/elsa/" },
  { "text": "elsa", "in": null, "kind": "search", "path": null, "url": "https://www.disneystore.com/search?q=elsa" }
]
```

A term of kind `listing` goes to `/listing` with its `path`. `products` are grid rows (the fields above), e.g. "Elsa Costume for Kids – Frozen" at USD 59.99.

### Reviews

`/reviews` with `{"pid": "419079084116"}` (the Mickey Mouse Club 70th Anniversary MagicBand+): `total_reviews` 9, `text_reviews` 8, `average_rating` 5, `rating_distribution` {"1": 0, "2": 0, "3": 0, "4": 0, "5": 9}, `recommended_count` 5, `not_recommended_count` 1, `secondary_ratings_averages` {`value` {`average` 4.5, `max` 5}, `quality` {`average` 5, `max` 5}}, `count` 8. One review, as shown:

```json
{
  "id": "252719332",
  "rating": 5,
  "rating_max": 5,
  "title": "Fond memories.",
  "text": "Too cute! My earliest memory is me, sitting on the floor watching The Mickey Mouse Club.",
  "submitted_at": "2026-07-11T16:35:36.000Z",
  "recommended": true,
  "helpful_votes": 1,
  "unhelpful_votes": 0,
  "verified_purchaser": false,
  "incentivized": false,
  "syndicated": false,
  "secondary_ratings": { "quality": { "value": 5, "max": 5 }, "value": { "value": 5, "max": 5 } },
  "photos": [],
  "brand_response": null
}
```

`photos` holds links to a review's customer photos as the site shows them; `brand_response` is the store's reply when there is one. The answer also carries `review_product_id`, `question_count`, `answer_count` and `upcs` (the product codes the reviews are filed under). A product without reviews answers 200 with `total_reviews` 0.

### Categories

`/categories` with `{}`: `section_count` 8 (Holiday, Gifts, Trending, Clothing, Accessories, Toys, Collectibles, Home), `category_count` 183. The Toys section, abridged:

```json
{
  "name": "Toys",
  "path": "/toys-plush/toys/",
  "url": "https://www.disneystore.com/toys-plush/toys/",
  "links": [
    { "name": "Action Figures", "path": "/toys-plush/toys/action-figures/", "url": "https://www.disneystore.com/toys-plush/toys/action-figures/", "group": "Toys" },
    { "name": "Dolls", "path": "/toys-plush/toys/dolls/", "url": "https://www.disneystore.com/toys-plush/toys/dolls/", "group": "Toys" }
  ]
}
```

`group` is the menu column a link sits in. A link with `path` null carries the site's own filters or sort in its `url`: send the `url` to `/listing`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def disney(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/disneystore/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search, price low to high, one character (1 credit, allow 180 s)
res = disney("search", {"query": "plush", "sort": "price_asc", "filters": {"character": "Stitch"}})["data"]
print(res["total"], res["redirected_to"], [(i["pid"], i["name"], i["price"], i["was_price"]) for i in res["items"][:5]])

# 2. The sale page, 48 a page (1 credit; a page of 48 can take about 30 s)
sale = disney("listing", {"path": "/sale/", "page_size": 48})["data"]
print(sale["total"], [(i["name"], i["price"], i["was_price"], i["badges"]) for i in sale["items"][:5]])

# 3. One product with its sizes (1 credit)
item = disney("product", {"pid": "5201058381487M"})["data"]
print(item["name"], item["price"], [(v["value"], v["variant_id"], v["price"]) for o in item["options"] for v in o["values"]])

# 4. One size: price, the date the shown price ends, stock flags (1 credit)
av = disney("availability", {"pid": "5201058381487M", "options": {"size": "M"}})["data"]
print(av["price"], av["was_price"], av["price_ends_at"], av["availability_messages"], av["low_stock"], av["pre_order"])

# 5. The newest reviews (1 credit; 15-60 s)
rev = disney("reviews", {"pid": "419079084116"})["data"]
print(rev["total_reviews"], rev["average_rating"], [(r["rating"], r["title"]) for r in rev["reviews"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Disney Store"), `country` (`us`), `currency` (`USD`) and `notes` that restate the limits.

- **search** - `query`, `redirected_to`, `product` ({`pid`, `name`, `url`} when the keyword goes straight to one product, else null), `filters`, `on_sale`, `min_price`, `max_price`, `sort`, `site_sort`, `page`, `page_size`, `total`, `has_more`, `count`, `items` [{`pid`, `name`, `url`, `image`, `price`, `price_max`, `was_price`, `rating`, `review_count`, `badges`, `callout`, `product_brand`, `availability`, `category` {`id`, `name`}, `characters`, `target_ages`}], `facets` [{`name`, `label`, `options` [{`value`, `count`, `selected`}]}], `price_range` {`min`, `max`}.
- **listing** - `path`, `redirected_to`, `canonical_url`, and the same grid fields as search.
- **product** - `pid`, `page_pid`, `name`, `url`, `product_brand`, `item_number`, `price`, `price_max`, `was_price`, `availability`, `rating`, `review_count`, `badges`, `breadcrumbs` [{`name`, `url`}], `options` [{`attribute`, `label`, `values` [{`value`, `variant_id`, `price`, `url`, `selectable`}]}], `variant_count`, `max_quantity`, `quantity_limit`, `details`, `features`, `safety_warnings`, `images`.
- **availability** - `requested_pid`, `options_requested`, `pid`, `product_type`, `master_id`, `name`, `url`, `price`, `was_price`, `price_starts_at`, `price_ends_at`, `available`, `online`, `ready_to_order`, `sold_out`, `availability_messages`, `low_stock`, `pre_order`, `back_order`, `in_stock_date`, `max_quantity`, `quantity_limit`, `promotions` [{`name`, `text`, `callout`}], `options` [{`attribute`, `label`, `values` [{`value`, `label`, `selected`, `selectable`, `notify_me`}]}], `drop_ship`, `drop_ship_days`, `gift_wrappable`, `gated`, `restricted`, `shipping_restrictions`, `shipping_message`.
- **suggestions** - `query`, `count`, `term_count`, `product_count`, `terms` [{`text`, `in`, `kind`, `path`, `url`}], `products` [grid rows].
- **reviews** - `pid`, `review_product_id`, `total_reviews`, `text_reviews`, `average_rating`, `rating_distribution`, `recommended_count`, `not_recommended_count`, `secondary_ratings_averages`, `question_count`, `answer_count`, `upcs`, `count`, `reviews` [{`id`, `rating`, `rating_max`, `title`, `text`, `submitted_at`, `recommended`, `helpful_votes`, `unhelpful_votes`, `verified_purchaser`, `incentivized`, `syndicated`, `secondary_ratings`, `photos`, `brand_response`}].
- **categories** - `section_count`, `category_count`, `categories` [{`name`, `path`, `url`, `links` [{`name`, `path`, `url`, `group`}]}].

Prices are decimals in USD. `availability` on grid rows and `/product` is the site's own stock word (e.g. `in_stock`, `outofstock`).

## Guardrails

- Name the store "Disney Store (disneystore.com)" on first mention and give every price in USD. This skill covers the US Disney Store only; do not offer it for other countries' Disney stores, Disney parks or other retailers. Never call it an official or Disney API, and never suggest that Disney is involved: Scavio is not affiliated with or endorsed by Disney.
- Prices: every price, struck original price, badge, callout, promotion and date is "as shown by Disney Store" at the `fetched_at` time. Report `price` and `was_price` side by side when asked; do not compute a difference or a percentage between them, and do not describe an item as a bargain or a saving in your own words. Say "the date Disney Store gives for the end of this price" for `price_ends_at`.
- Stock: quote `availability`, `availability_messages`, `low_stock`, `sold_out`, `pre_order` and `back_order` exactly as shown, as the store's online flags, never as a unit count or a guarantee that an order will ship.
- Use: keep every use descriptive - answering the user's own question about an item, a listing or its reviews at the moment they ask. Do not store the answers, build a collection or data set of items or prices from them, republish or resell them, track prices over time, or feed them into any model or dataset. Scavio does not store Disney Store data: each call fetches the public page at the moment the request asks for it, with no response cache. Disney Store's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and pid; do not republish product images, reviews or product details at length.
- Reviews: no reviewer names, nicknames or locations are returned; quote a review's title or text only as the user's question needs.
- Never fabricate prices, ids, dates, stock flags or reviews. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search and suggestions, a missing `query` or one over 100 characters; on search and listing, a `sort` not in the list, a `page` outside 1-200, a `page_size` outside 1-48, `filters` that are not an object, an unknown filter name (including `on_sale`, `min_price` or `max_price`, which have their own fields), more than 6 filters or more than 10 values for one, a value containing `|`, a negative or too large price, or `min_price` above `max_price`; on listing, neither or both of `path` and `url`, a path that is not a listing path, or a link that is not a disneystore.com listing link; on product, availability and reviews, neither `pid` nor `url`, a `pid` that is not 6-16 digits with an optional `M`, a link that is not a disneystore.com product link, or a `pid` and `url` that name different products; on availability, `options` that are not an object of attribute to value, more than 4 of them, or `options` sent with an id that does not end in `M`; any `country` other than `us`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a dead product id on product or reviews, or a listing path that is not a listing. A search with no matches and a product without reviews are not errors: they answer 200 with nothing listed.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=disney-store-api).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`. A dead id on availability is an uncharged `502` after about 40 s.
- Most calls answer in about 2-10 s; a page of 48 can take about 30 s, and reviews take about 15-60 s. Allow a client timeout of 180 s on every endpoint.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.disneystore.search({ query: "lightsaber", sort: "price_asc" });
const { data: sale } = await scavio.disneystore.listing({ path: "/sale/", page_size: 48 });
const { data: item } = await scavio.disneystore.product({ pid: "5201058381487M" });
const { data: av } = await scavio.disneystore.availability({ pid: "5201058381487M", options: { size: "M" } });
const { data: sug } = await scavio.disneystore.suggestions({ query: "elsa" });
const { data: rev } = await scavio.disneystore.reviews({ pid: "419079084116" });
const { data: menu } = await scavio.disneystore.categories();
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.disneystore.search(...)`, `listing`, `product`, `availability`, `suggestions`, `reviews` and `categories`, with the same parameter names as keyword arguments: `client.disneystore.search(query="lightsaber")`, `client.disneystore.availability(pid="5201058381487M", options={"size": "M"})`, `client.disneystore.reviews(pid="419079084116")`.

## MCP

The Scavio MCP server exposes all 7 endpoints as tools: `search_disneystore`, `get_disneystore_listing`, `get_disneystore_product`, `get_disneystore_availability`, `get_disneystore_suggestions`, `get_disneystore_reviews` and `get_disneystore_categories`. Disney Store is opt-in: add `disneystore` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,disneystore"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/disneystore-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=disney-store-api), [listing](https://scavio.dev/docs/disneystore-listing?utm_source=agent-skills&utm_medium=skill&utm_campaign=disney-store-api), [product](https://scavio.dev/docs/disneystore-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=disney-store-api), [availability](https://scavio.dev/docs/disneystore-availability?utm_source=agent-skills&utm_medium=skill&utm_campaign=disney-store-api), [suggestions](https://scavio.dev/docs/disneystore-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=disney-store-api), [reviews](https://scavio.dev/docs/disneystore-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=disney-store-api), [categories](https://scavio.dev/docs/disneystore-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=disney-store-api). Platform page: [scavio.dev/disneystore-api](https://scavio.dev/disneystore-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=disney-store-api).
