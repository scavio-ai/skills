---
name: lululemon-api
description: lululemon API for lululemon's own online shop (shop.lululemon.com for the US in English and Canada in English or French, www.lululemon.com.au for Australia; yoga and running clothing, leggings, joggers, jackets, shoes and bags, each store in its own currency) - what a lululemon item costs today as shown by lululemon, the price it asks now and the higher list price it shows beside a sale price such as a We Made Too Much markdown, and for one product every size and color with its own price, final-sale flag and the site's own online availability with its own low-stock words (no unit counts), materials, care, fabric, features and fit text, its other lengths, the rating with its fit rating and the first reviews the page shows (on 2026-12-12 the US lululemon Align High-Rise Pant 25 inch read 49 to 98 USD beside list prices of 98 to 118, in 47 colors and 11 sizes, 87 of its 460 size and color options available, 3.99 stars from 22,852 reviews with the fit rated True to size; the women's leggings listing counted 98 items, sorted by price low to high the first at 39 USD beside 118). Keyword search 20 a page with the site's total and its spelling correction; one listing by id or link 40 a page with the site's total, its refinements as listing ids with counts and breadcrumbs; five sorts on both; the main menu with every listing id. 4 endpoints, 1 credit each; usually 2 to 12 s, allow 60 s. No search filters, reviews past the first ones, store list or store stock, back-in-stock, Like New or other country sites.
version: 1.0.0
tags: lululemon, lululemon-api, lululemon-athletica, shop-lululemon, lululemon-prices, lululemon-search, lululemon-leggings, lululemon-align, lululemon-we-made-too-much, lululemon-sale, lululemon-sizes, lululemon-reviews, lululemon-product-data, lululemon-belt-bag, lululemon-canada, lululemon-australia, leggings, yoga-pants, activewear, athleisure, running-clothes, yoga-clothes, joggers, belt-bags, clothing, apparel, fashion, sizes, sku, product-search, category-listing, product-reviews, product-data, ecommerce, usd, cad, aud, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/lululemon-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=lululemon-api

---

# lululemon API - Search, Leggings and Activewear Prices, Sizes, Availability, Reviews

Read lululemon's own online shop: yoga and running clothing, leggings, joggers, jackets, shoes and bags. Keyword search, one listing with its refinements and sorts, one product in full with every size and color, and the main menu. All four endpoints return structured JSON and cost 1 credit each.

**Three countries, each store in its own currency.** Pick the store with `country` and, for Canada, `language`: `us` (shop.lululemon.com, English, USD, the default), `ca` (shop.lululemon.com for Canada, `en` default or `fr`, CAD) and `au` (www.lululemon.com.au, English, AUD). Every answer carries `store` "lululemon", `country`, `language` and `currency`. lululemon's other country sites are not offered.

lululemon and its marks are trademarks of their owner. Scavio is not affiliated with or endorsed by lululemon athletica; this skill reads the public pages of its stores on request.

**The job this skill is for: what a lululemon item costs today in one country, the list price the site shows beside a sale price, and for one product every size and color with its own price, final-sale flag and the site's own online availability.** Search and listing items carry `id`, `name`, `url`, `category`, `price_min`, `price_max`, `list_price_min`, `list_price_max`, `on_sale`, `highlights`, `sizes`, `inseams`, `activities`, `color_count` and `colors` with each color's own `price`, `list_price` and `available`. `/product` adds `gender`, `length`, `rating` with its fit rating, `colors` with materials and care, `styles` with fabric, features and fit text, `other_lengths`, and `skus`: every size and color (and length) with its own `price`, `list_price`, `final_sale`, `available`, `low_stock` and the site's own `low_stock_message`.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`), a search with no matches and an empty listing are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 12 s; allow 60 s.** Set that client timeout.
- **Search has no filters.** `/search` takes words, a `sort` and a `page`, 20 a page. To narrow by size, color, collection, activity or fabric, open a listing with `/category` and follow its `facets`: every option is a listing id of its own.
- **Prices as shown, in the store's currency.** `price` is what lululemon asks now and `list_price` the higher price it shows beside a sale price (null when it shows one price). Savings are never computed. A SKU with a members' early-access price carries `early_access_markdown` true; that price itself is never returned.
- **The site's own online availability, no unit counts.** `available` is whether the site offers a size and color online now, `low_stock` whether it shows only a few left, with its own words in `low_stock_message` (e.g. Only a few left). There are no unit counts and no store stock.
- **The first reviews only.** `/product` returns the site's rating summary over all reviews and the first reviews its product page shows (6 on the captured page), without reviewer names; lululemon's own replies are kept. There is no reviews paging.

Not available: search filters, reviews past the first ones, the store list and store stock, back-in-stock, Like New, other lululemon country sites, price history and ordering.

Why this skill: no account or sign-in is needed. It reads the public pages of the store on request and returns them as structured JSON.

See also: `nike-api` for Nike, `adidas-api` for adidas, `under-armour-api` for Under Armour, `gap-old-navy-api` for Gap and Old Navy and `american-eagle-api` for American Eagle and Aerie. Compare prices only with each answer's date and currency.

## When to trigger

Use this skill when the user asks to:
- Search lululemon for words (e.g. belt bag, align pant, running jacket) and read the price, list price and colors of each match, sorted by price, newest or rating
- Read one lululemon product: the price it asks now and the list price beside it, every size and color with its own price, final-sale flag and online availability, materials, care, fabric and fit text, its other lengths, the rating with its fit rating and the first reviews
- List one lululemon listing (e.g. women's leggings, men's joggers, bags, We Made Too Much) with 40 items a page and the site's total, and narrow it by the site's own refinements (size, color, collection, activity, fabric and more)
- Read the main menu to find the id of a listing
- Compare what one product costs in the US, Canada and Australia stores, each in its own currency

Do not use it for search filters, store stock or the store list, reviews past the first ones, back-in-stock, Like New, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=lululemon-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=lululemon-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every lululemon call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Usually 2 to 12 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/lululemon/search` | Products for the words you send, as the site's own search shows them: 20 a page in the site's order or one of five sorts, with the site's total and its spelling correction on page 1, each with its price range, list price range, sale flag, labels and colors | 1 |
| `POST /api/v1/lululemon/category` | One listing by its id or link (e.g. women's leggings, men's clothes, bags, We Made Too Much): 40 items a page in the site's order or one of five sorts, the site's total, its refinements with counts (each option a listing id of its own) and breadcrumbs | 1 |
| `POST /api/v1/lululemon/product` | One product by its id or link: name, category, the price asked now and the list price during a sale, every size and color with its own price, final-sale flag and online availability, colors with materials and care, fabric, features and fit text, other lengths, the rating with its fit rating and the first reviews the page shows | 1 |
| `POST /api/v1/lululemon/categories` | The main menu: its sections (new and featured, women, men, accessories, We Made Too Much, gifts) and every listing link with the id to send to category | 1 |

## Workflow

1. **Pick the store.** `country` (`us`, `ca`, `au`) and, for `ca`, `language` (`en` or `fr`). Send the same `country` and `language` on every call of one question.
2. **Find items.** `/search` with a `query`, or find a listing with `/categories` (every node with `listing` true has an `id`, e.g. `women-leggings/n1udsq`) and open it with `/category`.
3. **Narrow a listing.** Send a `facets[].options[].id` of a listing answer as the next `id` to `/category`: it is the listing narrowed by that option (a selected option's id leads back without it). Page with `page` while `has_next_page` is true.
4. **Read a product.** `/product` with `id` (`items[].id` of search or category, or an `other_lengths[].id` of a product answer) and the same `country` and `language`, or with one product `url`.
5. **Answer.** Quote prices as the site shows them, in the answer's `currency`, availability as the site's own flag and words for each size and color, and the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Words to look for, as a shopper types them in the site's search box, 1 to 100 characters, e.g. `belt bag`. Required |
| `country` | `us` (default), `ca` or `au` |
| `language` | `en` on `us` and `au`; `en` (default) or `fr` on `ca` |
| `sort` | `featured` (default: the site's own relevance order), `new_arrivals`, `top_rated`, `price_desc` or `price_asc` |
| `page` | 1 to 50 (default 1), 20 a page. `total` and `corrected_query` come on page 1 only; later pages give the items and `has_next_page` |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `id` | A listing id as categories, facets or breadcrumbs give it: the name and the id of a listing link, e.g. `women-leggings/n1udsq`. Send `id` or `url`, not both |
| `url` | Or a listing link of a served store (`/c/<name>/<id>`); its market, and any sort and page it carries, are read from it |
| `country`, `language` | As on search |
| `sort` | As on search; `featured` is the site's own order |
| `page` | 1 to 50 (default 1), 40 a page |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `id` | The product id: `items[].id` of search or category, the last part of a product link, e.g. `i4goprzy85`. Send `id` or `url` |
| `url` | Or a product link of a served store (`/p/<name>/<id>`); its market is read from it. Older links ending in `/_/prod` and a number are refused: open the product on the site and send its current link |
| `country`, `language` | As on search. With `url` they may be left out; if sent they must match the link |

### Categories (`/categories`)

| Parameter | Description |
|---|---|
| `country`, `language` | As on search |

## Examples

All captured on 2026-12-12 on the US store (shop.lululemon.com, English, USD).

### Search

`/search` with `{"query": "belt bag"}`: `corrected_query` "belt bag", `total` 14, `count` 14, `has_next_page` false. The first match is the Everywhere Belt Bag 1.3L *Evolve at 44 USD in 7 colors. One match with a sale price on some colors (link and images left out; two of six colors shown):

```json
{
  "id": "ovcz71risq",
  "name": "Fast and Free Running Belt",
  "category": "Equipment",
  "price_min": 24,
  "price_max": 44,
  "list_price_min": 44,
  "list_price_max": 44,
  "on_sale": true,
  "highlights": [],
  "sizes": [],
  "inseams": [],
  "activities": [],
  "color_count": 6,
  "colors": [
    { "style_id": "LU9DRGS", "color_id": "82391", "name": "Flamingo Fun Tone/Flamingo Fun", "price": 24, "list_price": 44, "available": true },
    { "style_id": "LU9DRGS", "color_id": "79911", "name": "Bleu Nuit", "price": 44, "list_price": null, "available": true }
  ]
}
```

Report it as "Fast and Free Running Belt (id ovcz71risq on the US store): 24 to 44 USD as shown by lululemon, depending on the color; the Flamingo Fun Tone/Flamingo Fun color at 24 with a list price of 44 beside it, Bleu Nuit at 44; 6 colors".

### Category

`/category` with `{"id": "women-leggings/n1udsq", "sort": "price_asc"}`: `name` "Women's Leggings", `total` 98, `count` 40, `has_next_page` true, breadcrumbs Women's Clothes (`women-clothes/n14uwk`), Pants (`women-pants/n1qd1q`), Leggings, and 11 `facets`: Size, Size Type, Inseam, Rise, Fit, Colour, Collection, Activity, Fabric, Features and Climate. The first item (link and images left out; one of 13 colors shown):

```json
{
  "id": "fvuyt9ynub",
  "name": "lululemon Glow Up™ Super-High-Rise Tight 25\"",
  "category": "Women's Leggings",
  "price_min": 39,
  "price_max": 89,
  "list_price_min": 118,
  "list_price_max": 118,
  "on_sale": true,
  "highlights": [],
  "sizes": ["0", "14", "6", "2", "10", "4", "12", "8"],
  "inseams": ["25\""],
  "activities": ["Training", "Workout"],
  "color_count": 13,
  "colors": [
    { "style_id": "LW5FZES", "color_id": "31382", "name": "True Navy", "price": 39, "list_price": 118, "available": true }
  ]
}
```

One facet as the site shows it, with its counts (three of its options):

```json
{
  "name": "Collection",
  "multi_select": true,
  "options": [
    { "label": "Align", "id": "women-align-leggings/n1esuuzudsq", "count": 1034, "selected": false },
    { "label": "Wunder Train", "id": "women-wunder-train-leggings/n1a1dczudsq", "count": 473, "selected": false },
    { "label": "Wunder Under", "id": "women-wunder-under-leggings/n15qs9zudsq", "count": 81, "selected": false }
  ]
}
```

Report it as "lululemon, Women's Leggings: 98 items on the US store; sorted by price low to high, the first is the lululemon Glow Up Super-High-Rise Tight 25 inch at 39 to 89 USD as shown by lululemon, with a list price of 118 beside it". To see only the Align collection, send `{"id": "women-align-leggings/n1esuuzudsq"}`. The counts are the site's own and are quoted as shown.

### Product

`/product` with `{"id": "i4goprzy85"}` (links, images, breadcrumbs and notes left out; one of 47 colors, one of 17 styles, two of 460 SKUs and one of 6 reviews shown):

```json
{
  "store": "lululemon",
  "country": "us",
  "language": "en",
  "currency": "USD",
  "requested": "i4goprzy85",
  "id": "i4goprzy85",
  "name": "lululemon Align™ High-Rise Pant 25\"",
  "category": "Leggings",
  "category_id": "women-leggings/n1udsq",
  "gender": ["Women"],
  "length": "25\"",
  "price_min": 49,
  "price_max": 98,
  "list_price_min": 98,
  "list_price_max": 118,
  "on_sale": true,
  "sold_out": false,
  "highlights": ["Best Gift"],
  "rating": {
    "average": 3.99,
    "count": 22852,
    "distribution": { "1": 2209, "2": 2283, "3": 2567, "4": 2281, "5": 13512 },
    "fit": { "label": "True to size", "value": 3.05, "scale": 5 }
  },
  "colors": [
    {
      "code": "76998",
      "name": "Dreamy Blue",
      "style_id": "LW5FBUS",
      "materials": [
        { "part": "Body", "items": ["81% Nylon", "19% Lycra Elastane"] },
        { "part": "Lining", "items": ["90% Nylon", "10% Lycra Elastane"] }
      ],
      "care": ["Machine Wash Cold", "Do Not Bleach", "Tumble Dry Low", "Do Not Iron", "Do Not Dry Clean", "Wash With Like Colors"]
    }
  ],
  "styles": [
    {
      "id": "LW5CTAS",
      "designed_for": "Yoga",
      "fabric": { "name": "Nulu", "title": "Buttery-Soft and Weightless Nulu™ Fabric", "details": ["So buttery soft, it feels weightless", "Four-way stretch", "Sweat-wicking", "Breathable", "Added Lycra® fibre for stretch and shape retention"] },
      "features": ["Hidden waistband pocket fits a card or key, and won’t get in your way", "This collection’s great for low-impact workouts like yoga or whenever you want to feel really, really comfortable"],
      "fit": { "title": "High Rise, 25\" Length", "details": ["Intended to sit above ankle"] }
    }
  ],
  "other_lengths": [
    { "id": "vggwe5mu1w", "length": "28\"" },
    { "id": "ttns018unf", "length": "31\"" }
  ],
  "sizes": ["14", "2", "0", "10", "12", "6", "8", "4", "16", "20", "18"],
  "size_count": 11,
  "available_skus": 87,
  "skus": [
    { "sku": "159451540", "style_id": "LW5CT3S", "color_code": "77066", "color": "Sassy Sage", "size": "2", "inseam": "25\"", "price": 59, "list_price": 98, "on_sale": true, "early_access_markdown": false, "final_sale": true, "available": true, "low_stock": true, "low_stock_message": "Only a few left" },
    { "sku": "127676241", "style_id": "LW5CT3S", "color_code": "31382", "color": "True Navy", "size": "14", "inseam": "25\"", "price": 98, "list_price": null, "on_sale": false, "early_access_markdown": false, "final_sale": false, "available": true, "low_stock": false, "low_stock_message": null }
  ],
  "reviews": {
    "total": 22852,
    "shown": 6,
    "items": [
      {
        "id": "274935408",
        "rating": 5,
        "title": "Just right",
        "text": "The best pair I own. This particular black material feels slightly thicker, giving a bit more structure. Very comfortable",
        "date": "2026-12-10T02:02:25.000+00:00",
        "verified_buyer": true,
        "staff": false,
        "syndicated": false,
        "badges": ["Verified purchase"],
        "fit": "True to size",
        "size_purchased": "6",
        "usual_size": "6",
        "likes": 1,
        "photo_count": 0,
        "response": { "text": "Comfort and confidence that keep showing up, wear after wear.", "date": "2026-12-10T13:31:33.000+00:00" }
      }
    ]
  }
}
```

Report it as "lululemon Align High-Rise Pant 25 inch (id i4goprzy85 on the US store): 49 to 98 USD as shown by lululemon, with list prices of 98 to 118 beside the sale prices; Sassy Sage in size 2 at 59 beside 98, final sale, shown as Only a few left; True Navy in size 14 at 98; 87 of 460 size and color options available, in 47 colors and 11 sizes, also in 28 and 31 inch lengths; 3.99 stars from 22,852 reviews, fit rated True to size".

### Categories

`/categories` with `{}`: `count` 203 listing links under 7 top links - New & Featured (`whats-new/n1q0cf`), Women and Men (pages without a product grid, `listing` false, whose columns hold listings such as Women's Clothes `women-clothes/n14uwk` and Bestsellers `women-bestsellers/n16o10znskl`), Accessories (`accessories/n1dslk`), Activity (story pages only), We Made Too Much (`we-made-too-much/n18mhd`) and Gifts (`gift-ideas/n1ktp8`). Featured links carry `group` "Featured"; a column link can carry its own `children` (e.g. Women's Clothes with Capris, Dresses, Joggers and Leggings).

A product id or a listing id the store does not have is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def lululemon(endpoint, body):
    # usually 2 to 12 s; allow 60 s
    r = requests.post(f"{BASE}/api/v1/lululemon/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Search the US store (1 credit)
s = lululemon("search", {"query": "belt bag", "sort": "price_asc"})["data"]
print(s["total"], s["corrected_query"], s["has_next_page"])
for i in s["items"]:
    print(i["id"], i["name"], i["price_min"], i["price_max"], i["on_sale"])

# 2. One listing, narrowed by one of its own facet options (1 credit each)
cat = lululemon("category", {"id": "women-leggings/n1udsq", "sort": "price_asc"})["data"]
print(cat["name"], cat["total"], cat["count"], cat["has_next_page"])
align = next(o for f in cat["facets"] for o in f["options"] if o["label"] == "Align")
narrowed = lululemon("category", {"id": align["id"]})["data"]
print(narrowed["name"], narrowed["total"])

# 3. One product with every size and color (1 credit)
p = lululemon("product", {"id": "i4goprzy85"})["data"]
print(p["name"], p["currency"], p["price_min"], p["price_max"], p["available_skus"], len(p["skus"]))
for k in p["skus"]:
    if k["available"]:
        print(k["color"], k["size"], k["price"], k["list_price"], k["final_sale"], k["low_stock_message"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store`, `country`, `language`, `currency` and `notes` that restate the limits.

- **search** - `store`, `country`, `language`, `currency`, `query`, `corrected_query`, `sort`, `page`, `total`, `count`, `has_next_page`, `items` [{`id`, `name`, `url`, `category`, `price_min`, `price_max`, `list_price_min`, `list_price_max`, `on_sale`, `highlights`, `sizes`, `inseams`, `activities`, `color_count`, `colors` [{`style_id`, `color_id`, `name`, `price`, `list_price`, `available`, `image`}]}], `sorts`, `notes`.
- **category** - `store`, `country`, `language`, `currency`, `id`, `name`, `sort`, `page`, `total`, `count`, `has_next_page`, `items` (as on search), `facets` [{`name`, `multi_select`, `options` [{`label`, `id`, `count`, `selected`}]}], `applied`, `breadcrumbs` [{`name`, `id`}], `sorts`, `notes`.
- **product** - `store`, `country`, `language`, `currency`, `requested`, `id`, `name`, `url`, `category`, `category_id`, `breadcrumbs`, `gender`, `length`, `price_min`, `price_max`, `list_price_min`, `list_price_max`, `on_sale`, `sold_out`, `highlights`, `rating` {`average`, `count`, `distribution`, `fit`}, `colors` [{`code`, `name`, `swatch`, `style_id`, `images`, `materials`, `care`}], `styles` [{`id`, `designed_for`, `fabric`, `features`, `fit`}], `other_lengths` [{`id`, `length`, `url`}], `sizes`, `size_count`, `available_skus`, `skus` [{`sku`, `style_id`, `color_code`, `color`, `size`, `inseam`, `price`, `list_price`, `on_sale`, `early_access_markdown`, `final_sale`, `available`, `low_stock`, `low_stock_message`}], `reviews` {`total`, `shown`, `items` [{`id`, `rating`, `title`, `text`, `date`, `verified_buyer`, `staff`, `syndicated`, `badges`, `fit`, `size_purchased`, `usual_size`, `likes`, `photo_count`, `response`}]}, `notes`.
- **categories** - `store`, `country`, `language`, `currency`, `count`, `categories` [{`name`, `id`, `url`, `listing`, `children` [{`name`, `id`, `url`, `listing`, `group`, `children`}]}], `notes`. `count` is the number of listing links.

Prices are numbers in the answer's `currency`. An item is one product with all its colors: `price_min` / `price_max` are the lowest and highest price asked now over its colors (over all SKUs on product), `list_price_min` / `list_price_max` the same for the regular price, and `on_sale` whether any color shows a sale price. `highlights` are the site's own labels (e.g. Best Gift, Bestseller). A product `id` covers every color and size of one product in one length; `other_lengths` lists the same product in other lengths with their own ids. Each facet option's `id` is a listing of its own; `applied` lists the labels of the refinements the listing already carries. `total` is the site's count for the whole search or listing; `count` is the number of items returned (at most 20 on search, 40 on category). In a review, `response` is lululemon's own reply; reviewer names are never returned.

## Guardrails

- Name the store with its country on first mention, e.g. "lululemon (shop.lululemon.com, US)" or "lululemon Australia (lululemon.com.au)", and give every price in the answer's `currency`. Never call this an official lululemon API, and never suggest that lululemon is involved: Scavio is not affiliated with or endorsed by lululemon athletica.
- Prices: every price is "as shown by lululemon" at the `fetched_at` time. Quote `list_price` only as the site shows it; never compute a saving, never call a price the lowest, and never convert between currencies. An `early_access_markdown` SKU has a members' price that is not returned: say so rather than guess it.
- Availability: quote `available` and `low_stock_message` as the site's own online flag and words for a size and color at that moment. Never present it as a unit count or as store stock, and never predict when a size will be available.
- Reviews: quote ratings, titles and texts as the site shows them, never with a reviewer's name; say that only the first reviews of the page are returned.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its colors and sizes, its reviews or a listing at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for a size or a price. Scavio does not store lululemon data: each call fetches the public page at the moment the request asks for it, with no response cache. lululemon's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name and id; do not link to lululemon pages, and do not republish images, product text or review texts at length.
- Read-only: this skill never signs in, never adds to a bag, never reserves and never orders anything.
- Never fabricate prices, ids, SKUs, sizes, colors, availability, ratings, reviews or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("lululemon is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("lululemon is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a product the store does not have (`lululemon has no product ... in the ... store (take id from search or category of that store).`) or a listing it does not have (`lululemon has no listing ... in the ... store (ids come from categories, facets or breadcrumbs).`). Take ids from a previous answer of the same store rather than guessing them.
- A search with no matches and an empty listing are answers, and they are charged: `total` 0 and no items, with `notes` saying "lululemon shows no products for these words." or "lululemon shows no items in this listing here.". A page past the end is an answer with no items too.
- `400` means a missing or invalid parameter, and it is not charged: a `country` outside `us`, `ca` and `au`, or a `language` that store does not have; a missing `query`, or one with no letter or number; a `sort` outside the five; a `page` outside 1 to 50; a product `id` that is not a lululemon product id (e.g. `i4goprzy85`); an older product link ending in `/_/prod` and a number; `id` and `url` naming different products; neither or both of `id` and `url` on category; a listing `id` not in the form `women-leggings/n1udsq`; a link that is not a product or listing link of a served store, or one on another lululemon country site; a `country` or `language` that does not match the link.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=lululemon-api).
- Allow a client timeout of 60 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.126.0
npm install scavio@0.126.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: results } = await scavio.lululemon.search({ query: "belt bag", sort: "price_asc" });
const { data: list } = await scavio.lululemon.category({ id: "women-leggings/n1udsq", sort: "price_asc" });
const { data: product } = await scavio.lululemon.product({ id: "i4goprzy85" });
const { data: menu } = await scavio.lululemon.categories({ country: "ca", language: "fr" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.lululemon.search(...)`, `client.lululemon.category(...)`, `client.lululemon.product(...)` and `client.lululemon.categories(...)`, with the same parameter names as keyword arguments: `client.lululemon.search(query="belt bag")`, `client.lululemon.category(id="women-leggings/n1udsq", sort="price_asc", page=2)`, `client.lululemon.product(id="i4goprzy85", country="au")`, `client.lululemon.categories()`. Allow 60 s.

## MCP

The Scavio MCP server exposes the four endpoints as tools: `search_lululemon`, `get_lululemon_category`, `get_lululemon_product` and `get_lululemon_categories`. lululemon is opt-in: add `lululemon` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,lululemon"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/lululemon-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=lululemon-api), [category](https://scavio.dev/docs/lululemon-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=lululemon-api), [product](https://scavio.dev/docs/lululemon-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=lululemon-api), [categories](https://scavio.dev/docs/lululemon-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=lululemon-api). Platform page: [scavio.dev/lululemon-api](https://scavio.dev/lululemon-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=lululemon-api).
