---
name: onbuy-api
description: OnBuy API for OnBuy (www.onbuy.com), a UK online marketplace where business sellers list their products (home and garden, electronics, toys and games, clothing, jewellery and more), in the United Kingdom storefront in GBP and the Ireland storefront in EUR - what a product costs on OnBuy today as the site shows it - search by keywords, one category or one brand's page, 60 products a page in the site's own order or by price, narrowed by the site's own filters (condition, price, stars, delivery time, Hot, brand, category and features) with their counts, each product with its id, OnBuy product code, name, brand, link, image, price, was price and saving label as shown, condition, delivery label, stars, badges and category path; one product by id or link with its GTIN, category path, the buy box (stock label, price, delivery, returns, the selling store), the condition tabs with their "from" prices, every seller the site lists for the condition with price, delivery, estimated delivery, total, returns, warranty and the store's stars, options and the rating breakdown (on 2026-12-13 the search kettle answered the site's "600+" label, the most it lists for one request (10 pages of 60) and not a count, with a 1.8L fast-boil kettle at 13.05 GBP with free delivery and a 2-litre glass kettle at 14.49 GBP next to a was price of 28.98 GBP and the site's "50% off!" label; the Headphones category's Brand filter counted Sony 253, JBL 106 and Bose 96; the Sony DualSense Midnight Black controller, GTIN 0711719827399, read 74.48 GBP in the buy box, In stock with free delivery, from 3 sellers with totals of 74.48 to 77.62 GBP, rated 5 from 24 ratings). 4 endpoints, 1 credit each; usually 1 to 5 s, allow 30 s. No review texts, seller store pages, search suggestions, other storefronts or ordering.
version: 1.0.0
tags: onbuy, onbuy-api, onbuy-com, onbuy-marketplace, onbuy-uk, onbuy-ireland, onbuy-search, onbuy-category, onbuy-brand, onbuy-product, onbuy-product-data, onbuy-prices, onbuy-was-price, onbuy-sellers, onbuy-offers, onbuy-gtin, onbuy-filters, uk-marketplace, ireland-marketplace, online-marketplace, marketplace-sellers, seller-offers, product-search, category-listings, brand-pages, was-price, saving-label, gtin, product-matching, product-data, gb, ie, gbp, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 30
    throttle: 1
    homepage: https://scavio.dev/onbuy-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=onbuy-api

---

# OnBuy API (onbuy.com) - UK Marketplace Search, Category and Brand Listings, Every Seller's Price, GTIN, GBP and EUR

Read OnBuy, a UK online marketplace where business sellers list their products: home and garden, electronics, toys and games, clothing, jewellery and more. Search by keywords, list one category or one brand's page with the site's own filters and sorts, and read one product with every seller the site lists for it. All four endpoints return structured JSON and cost 1 credit each.

**Two storefronts.** `country` picks the storefront, and with it the currency and the listings:

| `country` | Storefront | Currency |
|---|---|---|
| `gb` (default; `uk` is accepted) | United Kingdom | GBP |
| `ie` | Ireland, with its own listings | EUR |

An OnBuy link (`https://www.onbuy.com/gb/...` or `https://www.onbuy.com/ie/...`) sets the storefront by itself. Other storefronts are not offered.

OnBuy is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by OnBuy; Scavio fetches the public page on request.

**The job this skill is for: catalog and price research on OnBuy - what a product costs on OnBuy today as the site shows it, its was price and the site's saving label where it prints them, what a category or a brand's page lists and how the site's own filters split it, and for one product every seller the site lists with their price, delivery and total, plus the GTIN to match it to the same item elsewhere.** Listing rows carry `product_id`, `listing_id`, `sku`, `name`, `brand`, `url`, `image`, `price`, `was_price`, `saving_label`, `condition`, `delivery_label`, `free_delivery`, `delivery_price`, `rating`, `badges` and `category_path`. `/product` adds `gtin`, `breadcrumb`, `conditions`, `stock_label`, `delivery_line`, `returns`, `seller`, `offers`, `options`, `rating`, `features` and `details`.

Six limits shape every answer, so say them plainly:
- **1 credit per call, every endpoint.** `credits_used` in the response is the truth. A not-found (`404`: an unknown category, brand page or product) and a search that matches nothing are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 1 to 5 s; allow 30 s.** Set a client timeout of 30 s, or slower calls will be cut off before they answer.
- **Prices as shown on onbuy.com, in GBP or EUR.** `price` is the price shown; `was_price` and `saving_label` (e.g. "50% off!") are the site's own previous price and saving label, each only where the site prints them (else null). Savings are never computed. On `/product`, `price` is the buy box price for the condition shown and each seller in `offers` has its own price, delivery and total as shown.
- **60 products a page, at most 10 pages.** `total` is the site's own count where it shows an exact one. Where the site shows "600+", `total` is null and `total_label` is "600+": that is the most the site lists for one request (10 pages of 60), not a count of matching products. Never report it as a number of products.
- **Seller store names are businesses.** A store name that reads like a person's name is withheld: `name` is null and `name_withheld` is true.
- **Stars, not reviews.** Listing rows carry the product's stars (`rating`) with no count; `/product` returns the average, the count and the breakdown by stars. Review texts are not returned.

Not available: review texts, seller store pages, search suggestions, storefronts other than the United Kingdom and Ireland, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `ebay-product-data` for eBay, `amazon-product-data` for Amazon, `argos-stock-checker-api` for Argos, `currys-prices-api` for Currys and `ebid-auction-api` for eBid - match the same item across them by its GTIN.

## When to trigger

Use this skill when the user asks to:
- Search OnBuy by keywords (a kettle, a games controller, a LEGO set) with each product's price, was price and saving label as shown, delivery label, stars and badges
- List one OnBuy category (Kettles, Headphones, Toy Building Sets) or one brand's page (LEGO, Sony, Russell Hobbs), sorted by price or in the site's own order
- Narrow an OnBuy listing by the site's own filters - condition, price, stars, delivery time, Hot, brand, category and features such as colour - and see each filter's values and counts
- Read one OnBuy product by its id or link: GTIN, category path, the buy box (stock label, price, delivery, returns, the selling store), the condition tabs with their "from" prices, options and the rating breakdown
- See every seller OnBuy lists for a product, new or refurbished, with each seller's price, delivery charge, estimated delivery, total, returns, warranty and stars
- Read the same listing or product on the Ireland storefront in EUR

Do not use it for review texts, seller store pages, search suggestions, OnBuy storefronts other than the UK and Ireland, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=onbuy-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=onbuy-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every OnBuy call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every endpoint: usually 1 to 5 s; allow 30 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/onbuy/search` | One page of OnBuy products for keywords (e.g. `kettle`), 60 a page and up to 10 pages, in the site's own order or by price, narrowed by the site's own filters: each product's id, listing id, OnBuy product code, name, brand, link, image, price, was price and saving label as shown, condition, delivery label and charge, stars, badges and category path, with the site's total or its "600+" label as shown, every filter with its values and counts, and the site's price span for the listing | 1 |
| `POST /api/v1/onbuy/category` | One OnBuy category by its name (`slug~c<id>`, e.g. `kettles~c2584`), id or link, with its name and breadcrumb: the products the category page shows, with the same fields, sorts and filters as search (brand instead of category) | 1 |
| `POST /api/v1/onbuy/brand` | One brand's page on OnBuy by its page name (e.g. `lego`) or link, with the brand's name and id: the brand's products, with the same fields, sorts and filters as search (category instead of brand) | 1 |
| `POST /api/v1/onbuy/product` | One OnBuy product by its id or link, new (default) or refurbished: OnBuy product code, name, brand and brand page, GTIN, category path and breadcrumb, the buy box (condition, stock label, price, was price and saving label as shown, delivery label and line, returns, cashback label, the selling store with its orders figure), the condition tabs with their "from" prices, every seller the site lists for the condition (store, stars and reviews figure as shown, dispatch country, warranty, returns, price, delivery charge, estimated delivery, total, the site's Recommended tag), options, the rating average, count and breakdown, features and details | 1 |

## Workflow

1. **Find products.** `/search` with `query` (keywords as typed in the site's search box), `/category` with `category` (e.g. `kettles~c2584`, `headphones~c3241`, the id alone such as `2584`, or a category link), or `/brand` with `brand` (e.g. `lego`, `russell-hobbs`, `sony`, or a brand link). A product's `breadcrumb[].category` and `brand_page` give these.
2. **Read the count honestly.** `total` is the site's exact count where it shows one. When `total` is null and `total_label` is "600+", the site lists at most 10 pages of 60 for the request and gives no exact count: say "the site shows 600+ results", never "600 products".
3. **Sort and narrow.** `sort` `price_asc` or `price_desc` (default `relevance`, the site's own order). Send a filter value back in the field its facet's `param` names: `brand_ids` (e.g. `["4032"]` for Tefal; not on `/brand`), `category_id` (e.g. `2584` for Kettles; not on `/category`), `features` (e.g. `["1-122"]` for the colour Black), `min_rating`, `condition`, `delivery_days`, `hot`; or set `min_price` and `max_price` in the storefront's currency. Several filters narrow the list together.
4. **Page.** `page` 2 to 10 while `has_next_page` is true.
5. **Read a product.** `/product` with `product_id` set to an item's `product_id`, or `url` set to its `url`. Add `condition` `refurbished` for the refurbished sellers where `conditions` lists that tab. `offers` holds every seller the site lists for the condition shown.
6. **Answer.** Quote prices, was prices and saving labels "as shown on OnBuy" in GBP (or EUR for `ie`); give `stock_label`, `delivery_label` and `delivery_estimate` as the site writes them; add the `fetched_at` time. To compare with another store, match by `gtin`, not by name.

## Parameters

### Search (`/search`), category (`/category`) and brand (`/brand`)

| Parameter | Description |
|---|---|
| `query` | `/search` only, required. Keywords as typed in the site's search box, e.g. `kettle`; up to 150 characters and 15 words, plain words only (send a category link to `/category`, a product link to `/product`) |
| `category` | `/category` only, required. A category as the site names it (`slug~c<id>`, e.g. `kettles~c2584` or `headphones~c3241`), its id alone (e.g. `2584`), or an OnBuy category link such as `https://www.onbuy.com/gb/kettles~c2584/`. A top-level department without `~c<id>` lists no products: use one of its categories |
| `brand` | `/brand` only, required. A brand page name as the site's brand links give it (e.g. `sony`, `russell-hobbs`, `lego`) or an OnBuy brand link such as `https://www.onbuy.com/gb/brands/sony/` |
| `page` | Page number, 1 (default) to 10; 60 products a page |
| `sort` | `relevance` (default, the site's own order), `price_asc` or `price_desc` |
| `brand_ids` | Brand ids as the Brand facet gives them (`facets[].values[].value`, e.g. `4032` for Tefal), as a list or one comma-separated string; up to 10. Not on `/brand` |
| `category_id` | A category id as the Category facet gives it (e.g. `2584` for Kettles). Not on `/category` (send the category itself) |
| `condition` | `new` or `refurbished` |
| `min_price`, `max_price` | Lowest and highest price in the storefront's currency, 0 to 1000000; `min_price` not above `max_price` |
| `min_rating` | `2` to `5`: products rated that many stars and up |
| `delivery_days` | `1` (next day), `3` (within 3 days) or `5` (within 5 days) |
| `hot` | `true`: only products the site tags Hot |
| `features` | Feature values as a feature facet gives them (e.g. `1-122` for the colour Black), as a list or one comma-separated string; up to 10, combined |
| `country` | `gb` (default, GBP; `uk` is accepted) or `ie` (EUR). A link sets it by itself; a `country` that disagrees with the link is refused |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `product_id` | The product id as `items[].product_id` gives it, e.g. `42511267`. Send `product_id` or `url`, not both |
| `url` | An OnBuy product link as `items[].url` gives it, e.g. `https://www.onbuy.com/gb/p/sony-dualsense-midnight-black-wireless-controller-ps5~p42511267/`; the link's storefront (`/gb/` or `/ie/`) is used |
| `condition` | `new` (default) or `refurbished`: the sellers of that condition. A link copied from a refurbished tab keeps its condition unless one is sent |
| `country` | `gb` (default) or `ie`, with `product_id`; a link sets it by itself |

Ids can be sent as strings or numbers.

## Examples

All captured on 2026-12-13 on the United Kingdom storefront (GBP). Some rows and some fields are left out.

### Search

`/search` with `{"query": "kettle"}`: `url` "https://www.onbuy.com/gb/search/?query=kettle", `page` 1, `per_page` 60, `count` 60, `total` null, `total_label` "600+", `pages` 10, `has_next_page` true, `sort` "relevance", `price_range` {`min` 1.38, `max` 2000.33}, and 10 filters in `facets` (Category, Brand, Colour, Features, Material, Type, Product Rating, Condition, Delivery Time, Product Tags). Two rows, as shown on OnBuy:

```json
[
  {
    "product_id": "155598525",
    "listing_id": "185941438",
    "sku": "PK6JXDQ",
    "name": "Fast Boil 1.8L Electric Kettle with Auto Shut-Off and Boil-Dry Protection",
    "brand": "Living And Home",
    "url": "https://www.onbuy.com/gb/p/fast-boil-18l-electric-kettle-with-auto-shut-off-and-boil-dry-protection~p155598525/",
    "price": 13.05,
    "was_price": null,
    "saving_label": null,
    "condition": "new",
    "delivery_label": "FREE Delivery",
    "free_delivery": true,
    "delivery_price": null,
    "rating": 5,
    "badges": ["Hot"],
    "has_options": false,
    "category_path": ["Home & Garden", "Kitchen & Home Appliances", "Small Kitchen Appliances", "Kettles"],
    "category_ids": ["2161", "13492", "2575", "2584"]
  },
  {
    "product_id": "168914679",
    "listing_id": "192657011",
    "sku": "PM9PKTH",
    "name": "Electric Kettle 2 Liter Quiet Fast Boil Glass Kettle with LED, Easy Clean",
    "brand": "Unbranded",
    "url": "https://www.onbuy.com/gb/p/electric-kettle-2-liter-quiet-fast-boil-glass-kettle-with-led-easy-clean~p168914679/",
    "price": 14.49,
    "was_price": 28.98,
    "saving_label": "50% off!",
    "condition": "new",
    "delivery_label": "FREE Delivery",
    "free_delivery": true,
    "delivery_price": null,
    "rating": 5,
    "badges": ["Hot"],
    "has_options": false,
    "category_path": ["Home & Garden", "Kitchen & Home Appliances", "Small Kitchen Appliances", "Kettles"],
    "category_ids": ["2161", "13492", "2575", "2584"]
  }
]
```

Two filters, as `facets` gives them (send a `value` in the field `param` names):

```json
[
  {
    "name": "Condition",
    "param": "condition",
    "values": [
      {"name": "New", "value": "new", "count": 6678, "selected": false},
      {"name": "Refurbished", "value": "refurbished", "count": 15, "selected": false}
    ]
  },
  {
    "name": "Delivery Time",
    "param": "delivery_days",
    "values": [
      {"name": "Next Day", "value": 1, "count": 26, "selected": false},
      {"name": "Within 3 Days", "value": 3, "count": 1182, "selected": false},
      {"name": "Within 5 Days", "value": 5, "count": 2735, "selected": false}
    ]
  }
]
```

Report it as "OnBuy shows 600+ results for kettle (the most it lists for one request, 10 pages of 60). A 1.8L fast-boil kettle shows 13.05 GBP with free delivery, tagged Hot; a 2-litre glass kettle shows 14.49 GBP next to a was price of 28.98 GBP and the site's '50% off!' label. Prices as shown on OnBuy". On the same page 15 of the 60 rows carried a was price; the Russell Hobbs Purity Brita 1L kettle showed 29 GBP with free delivery, rated 4.5.

### Category

`/category` with `{"category": "headphones~c3241", "sort": "price_desc"}`: `name` "Headphones", `category_id` "3241", `breadcrumb` Electronics & Technology > TV & Audio > Headphones & Accessories > Headphones (the last entry with `category` "headphones~c3241"), `total` null, `total_label` "600+", `pages` 10, `sort` "price_desc", 9 filters, rows with the same fields as search. The Brand filter, as given (6 of 25 values):

```json
{
  "name": "Brand",
  "param": "brand_ids",
  "values": [
    {"name": "Apple", "value": "274", "count": 64, "selected": false},
    {"name": "Bose", "value": "8059", "count": 96, "selected": false},
    {"name": "Samsung", "value": "82", "count": 73, "selected": false},
    {"name": "Sony", "value": "871", "count": 253, "selected": false},
    {"name": "Sennheiser", "value": "1351", "count": 27, "selected": false},
    {"name": "beyerdynamic", "value": "1357", "count": 89, "selected": false}
  ]
}
```

Sending `{"category": "headphones~c3241", "brand_ids": ["871"]}` narrows the category to Sony. The same category answers to `{"category": 3241}` or its link.

### Brand

`/brand` with `{"brand": "lego"}`: `name` "LEGO", `brand_id` "111", `url` "https://www.onbuy.com/gb/brands/lego/", `total_label` "600+", `pages` 10, and a Category filter counting Toys & Games 839, Clothing, Shoes & Accessories 25 and Home & Garden 17 (send `category_id` "2164" to keep Toys & Games). Two rows:

```json
[
  {
    "product_id": "131934318",
    "name": "LEGO Star Wars 75400 Plo Koon's Jedi Starfighter Microfighter Age 6+ 89pcs - LEGO Building Set",
    "brand": "LEGO",
    "price": 16.99,
    "was_price": null,
    "delivery_label": "FREE Delivery",
    "free_delivery": true,
    "delivery_price": null,
    "rating": 5,
    "category_path": ["Toys & Games", "Toys", "Building & Construction Toys", "Toy Building Sets"]
  },
  {
    "product_id": "131934304",
    "name": "LEGO Minecraft 21276 The Creeper Age 10+ 665pcs - LEGO Building Set",
    "brand": "LEGO",
    "price": 38.99,
    "was_price": null,
    "delivery_label": "+£3.95 Delivery",
    "free_delivery": false,
    "delivery_price": 3.95,
    "rating": 5,
    "category_path": ["Toys & Games", "Toys", "Building & Construction Toys", "Toy Building Sets"]
  }
]
```

### Product

`/product` with `{"product_id": "42511267"}` (the same as its `url`; breadcrumb and notes shortened):

```json
{
  "store": "OnBuy",
  "country": "gb",
  "currency": "GBP",
  "site": "www.onbuy.com",
  "product_id": "42511267",
  "sku": "P7N2RJS",
  "name": "Sony DualSense Midnight Black Wireless Controller PS5",
  "url": "https://www.onbuy.com/gb/p/sony-dualsense-midnight-black-wireless-controller-ps5~p42511267/",
  "brand": "Playstation",
  "brand_page": "https://www.onbuy.com/gb/brands/playstation/",
  "gtin": ["0711719827399"],
  "mpn": null,
  "category_path": ["Electronics & Technology", "Computing & Gaming", "Video Games, Consoles & Accessories", "Video Game Controllers"],
  "breadcrumb": [
    {"name": "Controllers", "url": "https://www.onbuy.com/gb/video-game-controllers~c28791/", "category": "video-game-controllers~c28791", "category_id": "28791"}
  ],
  "condition": "new",
  "conditions": [
    {"condition": "new", "label": "New", "from_price": 74.48, "from_label": "from £74.48", "selected": true, "url": "https://www.onbuy.com/gb/p/sony-dualsense-midnight-black-wireless-controller-ps5~p42511267/"}
  ],
  "price": 74.48,
  "was_price": null,
  "saving_label": null,
  "stock_label": "In stock",
  "availability": "InStock",
  "delivery_label": "FREE Delivery",
  "free_delivery": true,
  "delivery_price": null,
  "delivery_line": "Standard (Free) | Mon 21st - Tue 22nd Dec",
  "returns": "30 days",
  "cashback_label": "1%",
  "seller": {"name": "Electric Travels LTD", "store_url": "https://www.onbuy.com/gb/shop/electric-travels-ltd/", "name_withheld": false, "orders_label": null, "professional_seller": false, "rating": null},
  "sellers_count": 3,
  "offers": [
    {"listing_id": "84002774", "seller": {"name": "Electric Travels LTD", "store_url": "https://www.onbuy.com/gb/shop/electric-travels-ltd/", "name_withheld": false}, "seller_rating": 5, "seller_reviews_label": "78 reviews", "dispatched_from": null, "condition": "new", "warranty": null, "returns": "30 Days", "price": 74.48, "delivery_label": "Free Delivery", "free_delivery": true, "delivery_price": null, "delivery_estimate": "21st-22nd Dec", "total": 74.48, "recommended": true},
    {"listing_id": "118646198", "seller": {"name": "MUB3", "store_url": "https://www.onbuy.com/gb/shop/mub3/", "name_withheld": false}, "seller_rating": 4.5, "seller_reviews_label": "51 reviews", "dispatched_from": null, "condition": "new", "warranty": null, "returns": "30 Days", "price": 67.89, "delivery_label": "£6.78 Delivery", "free_delivery": false, "delivery_price": 6.78, "delivery_estimate": "21st-23rd Dec", "total": 74.67, "recommended": false},
    {"listing_id": "147373069", "seller": {"name": "LittleBigEssentialsLimited", "store_url": "https://www.onbuy.com/gb/shop/littlebigessentialslimited/", "name_withheld": false}, "seller_rating": 4, "seller_reviews_label": "1.0k reviews", "dispatched_from": null, "condition": "new", "warranty": null, "returns": "30 Days", "price": 77.62, "delivery_label": "Free Delivery", "free_delivery": true, "delivery_price": null, "delivery_estimate": "19th-22nd Dec", "total": 77.62, "recommended": false}
  ],
  "options": [],
  "rating": {"average": 5, "count": 24, "breakdown": {"1": 0, "2": 0, "3": 0, "4": 1, "5": 23}},
  "features": [{"name": "Keywords", "value": "PlayStation 5"}],
  "tags": ["Black", "PS5"]
}
```

Report it as "The Sony DualSense Midnight Black controller (OnBuy product 42511267, GTIN 0711719827399) on OnBuy UK: 74.48 GBP in the buy box from Electric Travels LTD, In stock with free delivery (estimated Mon 21st - Tue 22nd Dec), 30-day returns, as shown. OnBuy lists 3 sellers for it new: 74.48 GBP with free delivery (Recommended), 67.89 GBP plus 6.78 GBP delivery for a total of 74.67 GBP, and 77.62 GBP with free delivery. Rated 5 from 24 ratings". To find the same controller at another store, search there by the GTIN.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def onbuy(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/onbuy/{endpoint}", headers=HEADERS, json=body, timeout=30)
    if r.status_code in (502, 503):
        # not charged: the site is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()["data"]

# 1. Keywords in the site's own order (1 credit; usually 1 to 5 s, allow 30 s)
s = onbuy("search", {"query": "kettle"})
print(s["total"], s["total_label"], s["pages"], s["has_next_page"])  # total None with "600+": not a count
for f in s["facets"][:3]:
    print(f["name"], f["param"], [(v["name"], v["value"], v["count"]) for v in f["values"][:3]])
for i in s["items"][:5]:
    print(i["product_id"], i["brand"], i["price"], i["was_price"], i["saving_label"], i["delivery_label"])

# 2. A category by price, high to low, narrowed to one brand (1 credit)
c = onbuy("category", {"category": "headphones~c3241", "sort": "price_desc", "brand_ids": ["871"]})
print(c["name"], c["total"], c["total_label"], [(i["name"], i["price"]) for i in c["items"][:5]])

# 3. A brand's page, Toys & Games only, rated 4 stars and up (1 credit)
b = onbuy("brand", {"brand": "lego", "category_id": "2164", "min_rating": 4})
print(b["name"], b["brand_id"], b["count"], b["has_next_page"])

# 4. One product with every seller for the condition (1 credit)
p = onbuy("product", {"product_id": s["items"][0]["product_id"]})
print(p["name"], p["gtin"], p["price"], p["stock_label"], p["sellers_count"])
for o in p["offers"]:
    name = o["seller"]["name"] or "(store name withheld)"
    print(name, o["price"], o["delivery_price"], o["total"], o["delivery_estimate"], o["recommended"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("OnBuy"), `country`, `currency` (GBP or EUR), `site` ("www.onbuy.com") and `notes` that restate the limits.

- **search, category, brand** - `store`, `country`, `currency`, `site`, `query`, `category`, `category_id`, `brand`, `brand_id`, `name`, `breadcrumb` [{`name`, `url`, `category`, `category_id`}], `url`, `page`, `per_page`, `sort`, `filters`, `total`, `total_label`, `pages`, `count`, `has_next_page`, `items` [{`product_id`, `listing_id`, `sku`, `name`, `brand`, `url`, `image`, `price`, `was_price`, `saving_label`, `condition`, `condition_label`, `delivery_label`, `free_delivery`, `delivery_price`, `rating`, `badges`, `has_options`, `category_path`, `category_ids`}], `facets` [{`name`, `param`, `values` [{`name`, `value`, `count`, `selected`}]}], `price_range` {`min`, `max`, `selected_min`, `selected_max`}, `notes`.
- **product** - `store`, `country`, `currency`, `site`, `product_id`, `sku`, `name`, `url`, `brand`, `brand_page`, `image`, `gtin`, `mpn`, `category_path`, `breadcrumb` [{`name`, `url`, `category`, `category_id`}], `condition`, `conditions` [{`condition`, `label`, `from_price`, `from_label`, `selected`, `url`}], `price`, `was_price`, `saving_label`, `price_valid_until`, `stock_label`, `availability`, `delivery_label`, `free_delivery`, `delivery_price`, `delivery_line`, `returns`, `cashback_label`, `seller` {`name`, `store_url`, `name_withheld`, `orders_label`, `professional_seller`, `rating`}, `sellers_count`, `offers` [{`listing_id`, `seller`, `seller_rating`, `seller_reviews_label`, `professional_seller`, `dispatched_from`, `condition`, `condition_notes`, `warranty`, `returns`, `free_returns`, `price`, `delivery_label`, `free_delivery`, `delivery_price`, `delivery_estimate`, `total`, `recommended`}], `options` [{`name`, `values` [{`value`, `selected`, `available`}]}], `rating` {`average`, `count`, `breakdown`}, `features`, `details`, `tags`, `notes`.

Prices are numbers in the storefront's `currency`. `was_price` and `saving_label` are null unless the site prints them; `saving_label` is the site's own text, never a computed figure. `delivery_price` is the delivery charge where the site shows one (null with `free_delivery` true). `total` on a listing is the site's exact count, null where the site shows "600+" (`total_label`); `pages` is at most 10 and `count` is the rows on this page. `sku` is OnBuy's product code; `listing_id` is the listing shown. `rating` on a row is the product's stars with no count. `facets[].param` names the request field a value goes in; `count` is null where the site prints none. `gtin` is a list. On `/product`, `seller` is the store the buy box shows; `offers` are the sellers the site lists for the condition shown, in the site's order, each with its price, delivery and `total` as shown and the site's `recommended` tag; `conditions` are the site's condition tabs with their "from" prices. A store name that reads like a person's name comes back as `name` null with `name_withheld` true. `stock_label`, `delivery_line`, `delivery_estimate`, `returns` and `warranty` are the site's text as shown. Review texts are not returned.

## Guardrails

- Name the site "OnBuy" with the storefront where it matters ("OnBuy UK", "OnBuy Ireland"), and give every price in the storefront's currency. Never call this an official OnBuy API, and never suggest that OnBuy is involved: Scavio is not affiliated with, endorsed by or sponsored by OnBuy.
- Counts: never present 600 as a total. When `total_label` is "600+", say the site shows 600+ results (the most it lists for one request), not that there are 600 products. Quote `total` only where it is a number.
- Prices: quote `price`, `was_price` and `saving_label` "as shown on OnBuy" at the `fetched_at` time. Never compute a saving, a percentage or a difference yourself; a seller's `total` is the site's own figure. Never convert a GBP price into EUR or back: each storefront has its own listings and prices.
- Sellers: refer to a seller by the store name the API returns. When `name_withheld` is true, say "a seller" - never guess or reconstruct the name. Do not describe sellers beyond the fields returned.
- Matching: match an OnBuy product to the same item at another store by `gtin`, and say so. A similar name is not the same item.
- Use: keep every use descriptive - answering the user's own question about a product, its sellers or a listing at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for a price or a seller to change. Scavio does not store OnBuy data: each call fetches the public page at the moment the request asks for it, with no response cache. OnBuy's own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name and id; do not republish listings, feature lists or details at length.
- Read-only: this skill never signs in and never orders anything.
- Never fabricate prices, was prices, labels, sellers, ids, GTINs, ratings or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("OnBuy is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("OnBuy is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a category the storefront does not have (`OnBuy has no category ... on the gb storefront now.`), a brand page it does not have (`OnBuy has no brand page ... on the gb storefront now.`) or a product it does not list (`OnBuy has no product ... on the gb storefront now.`). Take categories, brand page names and product ids from a previous answer rather than guessing them.
- A search or filter set that matches nothing answers an empty page (`count` 0, a note `OnBuy shows no products for this ... with these filters now.`), and is charged. Loosen the filters or try other keywords.
- On `/product`, a note says when the site shows no refurbished offer for the product (the answer is the condition the site shows) or lists no seller for it now.
- `400` means a missing or invalid parameter, and it is not charged: no `query` on `/search`, or one with a link, markup or more than 15 words; a `category` that is not `slug~c<id>`, an id or an OnBuy category link (a top-level department without `~c<id>`, a product link or a brand link is refused with a pointer); a `brand` that is not a brand page name or brand link; `brand_ids` on `/brand` or `category_id` on `/category`; ids, feature values or `delivery_days` not in the form `facets` gives them; more than 10 `brand_ids` or `features`; `min_price` above `max_price`; a `min_rating` outside 2 to 5; a `page` outside 1 to 10; an unknown `sort` or `condition`; a `country` other than `gb` or `ie`, or one that disagrees with the link's storefront; on `/product`, neither or both of `product_id` and `url`, or a link that is not an OnBuy product link.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=onbuy-api).
- Allow a client timeout of 30 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; every OnBuy call allows 30 s
const { data: kettles } = await scavio.onbuy.search({ query: "kettle", sort: "price_asc", delivery_days: 1 });
const { data: headphones } = await scavio.onbuy.category({ category: "headphones~c3241", brand_ids: ["871"] });
const { data: lego } = await scavio.onbuy.brand({ brand: "lego", category_id: "2164", page: 2 });
const { data: controller } = await scavio.onbuy.product({ product_id: "42511267" });
const { data: ireland } = await scavio.onbuy.search({ query: "kettle", country: "ie" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.onbuy.search(...)`, `client.onbuy.category(...)`, `client.onbuy.brand(...)` and `client.onbuy.product(...)`, with the first value positional and the other parameters as keyword arguments: `client.onbuy.search("kettle", sort="price_asc", delivery_days=1)`, `client.onbuy.category("headphones~c3241", brand_ids=["871"])`, `client.onbuy.brand("lego", category_id="2164", page=2)`, `client.onbuy.product(product_id="42511267")` or `client.onbuy.product("https://www.onbuy.com/gb/p/sony-dualsense-midnight-black-wireless-controller-ps5~p42511267/")`. Both SDKs allow 30 s on every OnBuy call.

## MCP

The Scavio MCP server exposes the four endpoints as tools: `search_onbuy`, `get_onbuy_category`, `get_onbuy_brand` and `get_onbuy_product`. OnBuy is opt-in: add `onbuy` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 30 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,onbuy"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/onbuy-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=onbuy-api), [category](https://scavio.dev/docs/onbuy-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=onbuy-api), [brand](https://scavio.dev/docs/onbuy-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=onbuy-api), [product](https://scavio.dev/docs/onbuy-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=onbuy-api). Platform page: [scavio.dev/onbuy-api](https://scavio.dev/onbuy-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=onbuy-api).
