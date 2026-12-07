---
name: safeway-grocery-data
description: Grocery data API for Albertsons, Safeway, Vons, Jewel-Osco and 8 more Albertsons Companies banners (Pavilions, ACME Markets, Shaw's, Star Market, Tom Thumb, Randalls, Carrs, Haggen; one banner param, Safeway by default; US only, USD) - what an item costs at one store, as shown by the banner's site to a visitor who is not signed in - the price, the regular price, unit prices, the Club Card, Member or Sale price with the site's own label, text and end date, UPC, aisle and shelf, the units shown for delivery, pickup and in store, SNAP eligibility, nutrition, ingredients, allergens, the rating and the first page of reviews (on 2026-12-06 Oatly Full Fat Oatmilk 64 oz, product 960536091, showed USD 4.99 as a Club Card Price ending 2026-12-29 against a regular USD 5.99 at Safeway's default store, 39 units in store; Nature Valley Oats n Honey granola bars showed a USD 2.99 Club Card Price at Safeway store 1635, Aisle 5) with a department's own product carousels at the store you name, up to 14 products each with the carousel's total, and the department's aisles; the departments menu; the banner's grocery stores near a US ZIP with hours, holiday hours, services and the business phone; the current weekly ad of the banner's default store and its division, each item as the ad prints it with its valid dates (Vons SoCal, 205 items); search box suggestions. 6 endpoints, 1 credit each. Product prices are the banner's default store's; no keyword search, deals listings or coupons; no reviewer names.
version: 1.0.0
tags: safeway, safeway-grocery-data, safeway-prices, safeway-weekly-ad, safeway-club-card-price, albertsons, albertsons-api, albertsons-prices, albertsons-weekly-ad, albertsons-companies, vons, vons-prices, vons-weekly-ad, jewel-osco, jewel-osco-prices, jewel-osco-weekly-ad, acme-markets, shaws, star-market, tom-thumb, randalls, pavilions, carrs, haggen, club-card-price, member-price, grocery, grocery-prices, store-prices, price-per-store, weekly-ad, store-locator, nutrition, ingredients, allergens, upc, aisle-location, product-data, us-grocery, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/albertsons-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=safeway-grocery-data
---

# Safeway Grocery Data API - Albertsons, Vons, Jewel-Osco, ACME, Store Prices, Weekly Ad

Read the grocery sites of Albertsons, Safeway, Vons, Jewel-Osco and 8 more Albertsons Companies banners: one product with its price, promotion, aisle, stock, nutrition and reviews; a department's own product carousels at one store's prices; the departments menu; grocery stores near a ZIP; the current weekly ad; and the search box suggestions. All 6 endpoints return structured JSON and cost 1 credit each.

One `banner` parameter picks the site on every endpoint (default `safeway`). The banners sell in the US only, in USD.

**The job this skill is for: what an item costs at one store of an Albertsons Companies banner, as shown by that banner's site.** `/product` takes a `product_id` and returns the price, the regular price, unit prices, the promotion exactly as the site shows it (`promo` with its own label, text and end date), the UPC, the aisle, the units shown for delivery, pickup and in store, nutrition, ingredients, allergens and the review summary. `/department` returns the same item fields for the products in a department's carousels, priced at the store you name.

Five limits shape every answer, so say them plainly:
- **Product prices are the banner's default store's.** `/product` answers for the banner's default store only; the product page does not take a store. The answer names that store in `store_id` and says `price_scope` `banner_default_store`. For another store's prices, use `/department` with that store's `store_id`.
- **Values are as shown by the banner's site.** `price` is the price shown; `regular_price` is the store's regular price; `promo` carries the promotion exactly as shown: its `label` (Club Card Price, Member Price, Sale Price), the amount its text shows, the `text` verbatim and its `ends_at` date. Prices are those shown to a visitor who is not signed in. Scavio computes no difference, percentage or saving from any of them. Report every figure "as shown by Safeway" (or the banner asked about), with the `fetched_at` time.
- **Not sold there means no price.** Where the store does not sell a product, `available` is false and every price is null. A 0 price is never returned as a price.
- **No keyword search.** Keyword search and the deals listings are not offered for these banners. Find products through `/categories`, then `/department` (a store's own carousels, up to 14 products each), the weekly ad, or a `product_id` you already have. `/suggestions` returns what the search box suggests, not products.
- **The weekly ad is the default store's.** `/weekly-ad` answers for the banner's default store and its division; it does not take a store (a `store_id` is refused with a `400`). Its items are returned as the ad prints them.

Not available: keyword search, deals listings, coupons, product prices at a store other than the banner's default store (use department), weekly ads for another store, full review paging (the first page of reviews only), reviewer names, price history, orders and checkout.

Why not the official API: Albertsons offers no public developer API for product or price data. This skill reads the banners' public pages on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Read one Safeway, Vons, Jewel-Osco, Albertsons, ACME Markets or other Albertsons Companies banner product: its price, regular price, unit price, Club Card or Member price as shown, aisle and units in store
- Read the nutrition facts, ingredients, allergens, UPC or review summary of a product at one of these banners
- List the products a department shows at one store (breakfast and cereal, dairy, snacks and more) with that store's prices and stock
- List the departments and aisles of a banner's site
- Find Safeway, Vons, Jewel-Osco or other banner grocery stores near a US ZIP, with hours, holiday hours, services and the business phone
- Read the current weekly ad of a banner: each item's price line as the ad prints it, its deal line and valid dates
- See what a banner's search box suggests for a few typed letters

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=safeway-grocery-data) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=safeway-grocery-data) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. An Albertsons call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Banners

Send `banner` on any endpoint; it defaults to `safeway`. Each banner is its own site with its own default store and prices.

| `banner` | Banner |
|---|---|
| `safeway` | Safeway (default) |
| `vons` | Vons |
| `pavilions` | Pavilions |
| `albertsons` | Albertsons |
| `jewelosco` | Jewel-Osco |
| `acmemarkets` | ACME Markets |
| `shaws` | Shaw's |
| `starmarket` | Star Market |
| `tomthumb` | Tom Thumb |
| `randalls` | Randalls |
| `carrsqc` | Carrs |
| `haggen` | Haggen |

A `product_id` is the same on every banner. A `store_id` belongs to one banner: use the `store_id` that `/stores` returned for the same banner.

## Endpoints

Base URL: `https://api.scavio.dev`.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/albertsons/product` | One product at the banner's default store: price, regular price, unit prices, promotion as shown, UPC, aisle, units for delivery, pickup and in store, nutrition, ingredients, allergens, images, rating and the first page of reviews | 1 |
| `POST /api/v1/albertsons/department` | One department at one store: the department page's own product carousels (up to 14 products each, with the carousel's total) at that store's prices and stock, and the department's aisles | 1 |
| `POST /api/v1/albertsons/categories` | The departments with their aisles; with a `store_id`, each department's id | 1 |
| `POST /api/v1/albertsons/stores` | A banner's grocery stores near a US ZIP, nearest first, with address, business phone, distance, coordinates, hours, holiday hours and services | 1 |
| `POST /api/v1/albertsons/weekly-ad` | The current weekly ad of the banner's default store and its division, with each item as the ad prints it, and the other ads the page lists | 1 |
| `POST /api/v1/albertsons/suggestions` | The suggestions the banner's search box shows for what a shopper has typed | 1 |

## Workflow

1. **Pick the banner.** The one the user shops at (`safeway` by default, `vons`, `jewelosco`, `acmemarkets`, ...).
2. **Find a store.** `/stores` with a 5-digit `zip` and the `banner`. Each row's `store_id` goes to `/department`.
3. **Find a department.** `/categories` with the `banner` (and the `store_id` for department ids). Each row's `department` (e.g. `breakfast-cereal`) goes to `/department`.
4. **Store prices.** `/department` with `department`, `store_id` and the same `banner`: the department's carousels at that store's prices, aisles and stock.
5. **One product.** `/product` with a `product_id` (an item's `product_id`, e.g. `960536091`) for its nutrition, ingredients, allergens and reviews, priced at the banner's default store.
6. **This week's ad.** `/weekly-ad` with the `banner`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `banner` | all | One of `safeway` (default), `vons`, `pavilions`, `albertsons`, `jewelosco`, `acmemarkets`, `shaws`, `starmarket`, `tomthumb`, `randalls`, `carrsqc`, `haggen` |
| `product_id` | product (send `product_id` or `url`) | A product id, 6-12 digits: an item's `product_id`, e.g. `960536091`. The same id works on every banner |
| `url` | product | Or a product link on a banner's site, `https://www.<banner>.com/shop/pd/<name>/<product id>`; the banner is read from the link (a different `banner` is refused) |
| `department` | department (send `department` or `url`) | A department as `/categories` gives it (`departments[].department`), e.g. `breakfast-cereal` |
| `url` | department | Or a department link, `https://www.<banner>.com/shop/mf/aisles/<department>?loc=<store id>`; `loc` stands in for `store_id` |
| `store_id` | department (required unless the link carries `loc`) | The store whose prices and stock to show: `stores[].store_id`, 1-5 digits, e.g. `1635` |
| `store_id` | categories (optional) | With a store, each department carries its `department_id` |
| `zip` | stores (required) | A 5-digit US ZIP code, e.g. `60657` |
| `query` | suggestions (required) | What a shopper has typed so far, 2-50 letters, digits, spaces or common punctuation, e.g. `chees` |

`/weekly-ad` takes `banner` only.

## Examples

### Product

`/product` with `{"product_id": "960536091"}` (Safeway, the default banner). Abridged, as shown by Safeway on 2026-12-06:

```json
{
  "retailer": "Safeway",
  "banner": "safeway",
  "price_scope": "banner_default_store",
  "product_id": "960536091",
  "upc": "0019064663008",
  "name": "Oatly Full Fat Oatmilk - 64 Oz",
  "store_id": "3132",
  "available": true,
  "in_stock": true,
  "price": 4.99,
  "regular_price": 5.99,
  "unit_price": 0.08,
  "regular_unit_price": 0.09,
  "unit": "fl.oz",
  "size": "64 fl oz",
  "promo": {
    "label": "Club Card Price",
    "price": 4.99,
    "per": null,
    "text": "Club Card Price: $4.99 Save Up To: $1.0",
    "ends_at": "2026-12-29T23:59:00"
  },
  "aisle": {
    "location": "Dairy",
    "department": "Dairy, Eggs & Cheese",
    "aisle": "Milk & Cream",
    "shelf": "Milk Alternatives",
    "department_id": "1_11",
    "aisle_id": "1_11_4",
    "shelf_id": "1_11_4_8"
  },
  "inventory": { "delivery_units": 39, "pickup_units": 39, "in_store_units": 39 },
  "channels": { "pickup": true, "delivery": true, "in_store": true, "shipping": false },
  "snap_eligible": true,
  "max_purchase_qty": 99,
  "rating": { "average": 4.79, "count": 19, "histogram": { "1": 1, "2": 0, "3": 0, "4": 0, "5": 18 } },
  "claims_and_allergens": ["Low Sodium", "Artificial Sweetener Free", "Gluten Free", "Tree Nut Free", "Plant Based", "Vegan", "Vegetarian"],
  "manufacturer": "Oatly",
  "reviews_total": 19
}
```

The answer also carries `ingredients`, `directions`, `warnings`, `images`, `nutrition` (servings per container 8, serving size 1 cup, 160 calories, then each nutrient with `amount`, `unit` and `daily_value_pct`) and the first 6 `reviews`, each `{rating, title, text, date, verified_buyer, helpful_votes, from_banner}`. `from_banner` names the sister banner a review was written on (e.g. "Jewel-Osco"); reviewer names and places are never returned. The `promo.text` is Safeway's own line, verbatim; Scavio computes nothing from it.

### Department

`/department` with `{"department": "breakfast-cereal", "store_id": "1635"}`: `department` {`department_id` "1_7", `name` "Breakfast & Cereal"}, 6 `subcategories` (Breakfast Bars & Bites, Cereal, Pancake & Waffle Mix, Syrup, ...), each `{name, category_id, aisle}`, and 2 carousels, "Trending now" and "Best sellers", each with `total` 813 and 14 items (`count` 28). The first item, as shown by Safeway for store 1635:

```json
{
  "product_id": "111200054",
  "upc": "0001600026460",
  "name": "Nature Valley Oats n Honey Crunchy Granola Bars - 6-1.49 Oz",
  "store_id": "1635",
  "available": true,
  "in_stock": true,
  "price": 2.99,
  "regular_price": 5.99,
  "unit_price": 0.5,
  "regular_unit_price": 1,
  "unit": "count",
  "size": "6 ct",
  "promo": {
    "label": "Club Card Price",
    "price": 2.99,
    "per": null,
    "text": "Club Card Price: $2.99 Save Up To: $3.0",
    "ends_at": "2026-12-08T23:59:00"
  },
  "labels": ["SNAP"],
  "aisle": { "location": "Aisle 5", "department": "Breakfast & Cereal", "aisle": "Breakfast Bars & Bites", "shelf": "Granola Bars" },
  "inventory": { "delivery_units": 22, "pickup_units": 22, "in_store_units": 22 },
  "rating": { "average": 4.5, "count": 3251 }
}
```

The same product can carry a different price, promotion and stock at another store: always say which `store_id` a price came from. There is no paging: a carousel shows up to 14 products and its own `total`.

### Categories

`/categories` with `{"banner": "vons", "store_id": "2053"}`: `count` 20 departments, each `{department_id, name, department, aisles: [{name, aisle}]}`, from `baby-care` and `beverages` to `pet-care` and `wine-beer-spirits`. Without a `store_id` the answer is the menu's departments, with `department_id` null.

### Stores

`/stores` with `{"banner": "jewelosco", "zip": "60657"}`: `count` 27 Jewel-Osco grocery stores, nearest first. The first, as listed (abridged):

```json
{
  "store_id": "3514",
  "name": "Jewel-Osco",
  "location_name": "Broadway & Addison",
  "address": { "street": "3531 N Broadway St", "city": "Chicago", "state": "IL", "zip": "60657" },
  "phone": "(773) 871-1054",
  "distance_miles": 0.57,
  "timezone": "America/Chicago",
  "division": "Jewel Osco",
  "closed": false,
  "pharmacy": true
}
```

Each store also carries `latitude`, `longitude`, `hours` {`week` [{`day`, `closed`, `intervals` [{`open`, `close`}]}], `holiday` [{`date`, `closed`, `intervals`}]}, `services` and `url`. On this store `holiday` listed 2026-12-25 as closed and 2026-12-24 as 06:00-18:00. Pharmacies, store departments and fuel partners are left out. A ZIP with no store of that banner answers 200 with `count` 0.

### Weekly ad

`/weekly-ad` with `{"banner": "vons"}`: `store` {`store_id` "2053", `name` "Vons Midway Dr", San Diego, CA, `division` "SoCal"} and one publication, "Weekly Ad - SoCal", valid 2026-12-02 to 2026-12-08, with 205 items. Two of them, as the ad prints them (abridged):

```json
[
  {
    "name": "CLIF Bars",
    "brand": "Clif",
    "description": "6 ct. Selected varieties",
    "pre_price_text": null,
    "price_text": "7.99",
    "post_price_text": "Member Price",
    "sale_story": "Member Price",
    "valid_from": "2026-12-02",
    "valid_to": "2026-12-08",
    "categories": ["Cookies, Snacks & Candy"],
    "in_store_only": false,
    "page": 5
  },
  {
    "name": "Spangler Candy Canes",
    "brand": "Spangler",
    "description": "5.3 oz. Selected varieties",
    "pre_price_text": "2 for",
    "price_text": "4.00",
    "post_price_text": "Member Price",
    "sale_story": "Member Price",
    "valid_from": "2026-12-02",
    "valid_to": "2026-12-08",
    "categories": ["Cookies, Snacks & Candy"],
    "in_store_only": false,
    "page": 4
  }
]
```

`pre_price_text`, `price_text` and `post_price_text` together read as the ad's price line ("2 for 4.00 Member Price"); `sale_story` is the ad's own deal line. Each item also carries `disclaimer` and an `image`. `other_publications` lists further ads the page shows (name and dates only). Promotion labels are the site's own text, even where an ACME Markets item reads "Safeway Club Price".

### Suggestions

`/suggestions` with `{"query": "chees"}`: `count` 20, starting with `{"text": "cheese", "department": "Dairy, Eggs & Cheese", "brand": "Lucerne"}`, then "cheesecake", "cheese slices", "cheese sticks", ...; `department` and `brand` are the box's own hints where it shows them, null otherwise. This call answers in about 20-60 seconds.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def albertsons(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/albertsons/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Jewel-Osco stores near a ZIP (1 credit, allow 180 s)
stores = albertsons("stores", {"banner": "jewelosco", "zip": "60657"})["data"]["stores"]
store_id = stores[0]["store_id"]

# 2. The departments, then one department at that store's prices (1 credit each)
deps = albertsons("categories", {"banner": "jewelosco", "store_id": store_id})["data"]["departments"]
dept = albertsons("department", {"banner": "jewelosco", "department": "breakfast-cereal", "store_id": store_id})["data"]
for c in dept["carousels"]:
    print(c["title"], c["total"], [(i["name"], i["price"], i["regular_price"], (i["promo"] or {}).get("label")) for i in c["items"][:3]])

# 3. One product with nutrition and reviews, priced at Safeway's default store (1 credit)
p = albertsons("product", {"product_id": "960536091"})["data"]
print(p["store_id"], p["price"], p["regular_price"], p["promo"], p["inventory"])

# 4. This week's Vons ad (1 credit, about 15-60 s)
ad = albertsons("weekly-ad", {"banner": "vons"})["data"]
for pub in ad["publications"]:
    print(pub["name"], pub["valid_from"], pub["valid_to"], pub["count"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `retailer` (the banner's name, e.g. "Safeway"), `banner`, `site`, `country` (`us`), `currency` (`USD`) and `notes` that restate the limits.

An item (product and department) is: `product_id`, `upc`, `name`, `store_id`, `available`, `in_stock`, `price`, `regular_price`, `unit_price`, `regular_unit_price`, `unit`, `sold_by_weight`, `estimated_weight`, `estimate_text`, `size`, `promo` {`label`, `price`, `per`, `text`, `ends_at`}, `new_low_price`, `badges`, `labels`, `variant_text`, `aisle` {`location`, `department`, `aisle`, `shelf`, `department_id`, `aisle_id`, `shelf_id`}, `inventory` {`delivery_units`, `pickup_units`, `in_store_units`}, `channels`, `snap_eligible`, `max_purchase_qty`, `contains_alcohol`, `rating` {`average`, `count`}, `image`.

- **product** - `requested_product_id`, `price_scope` (`banner_default_store`), the item fields, `url`, `images`, `claims_and_allergens`, `ingredients`, `directions`, `warnings`, `manufacturer`, `nutrition` [{`servings_per_container`, `serving_size`, `calories`, `nutrients` [{`name`, `amount`, `unit`, `daily_value_pct`, `sub`}]}], `rating` {`average`, `count`, `histogram`}, `reviews_total`, `reviews` [{`rating`, `title`, `text`, `date`, `verified_buyer`, `helpful_votes`, `from_banner`}].
- **department** - `store_id`, `department` {`department_id`, `name`, `department`}, `subcategories` [{`name`, `category_id`, `aisle`}], `count`, `carousels` [{`title`, `total`, `count`, `items`}].
- **categories** - `store_id`, `count`, `departments` [{`department_id`, `name`, `department`, `aisles` [{`name`, `aisle`}]}].
- **stores** - `zip`, `count`, `stores` [{`store_id`, `name`, `location_name`, `address` {`street`, `city`, `state`, `zip`}, `phone`, `distance_miles`, `latitude`, `longitude`, `timezone`, `division`, `closed`, `hours` {`week`, `holiday`}, `services`, `pharmacy`, `url`}].
- **weekly-ad** - `store` {`store_id`, `name`, `address`, `division`}, `count`, `publications` [{`name`, `display_name`, `type`, `valid_from`, `valid_to`, `count`, `items` [{`name`, `brand`, `description`, `pre_price_text`, `price_text`, `post_price_text`, `sale_story`, `disclaimer`, `valid_from`, `valid_to`, `categories`, `in_store_only`, `page`, `image`}]}], `other_publications` [{`name`, `display_name`, `type`, `valid_from`, `valid_to`}].
- **suggestions** - `query`, `count`, `suggestions` [{`text`, `department`, `brand`}].

Prices are decimals in USD. `inventory` carries the units the site shows for delivery, pickup and in store at that store.

## Guardrails

- Name the banner the user asked about (Safeway, Vons, Jewel-Osco, ...) on first mention, give every price in USD and say which store it came from (`store_id`). For `/product`, say plainly that the price is the banner's default store's. This skill covers the 12 banners above, in the US only; do not offer it for other stores or countries.
- Prices: `price`, `regular_price`, unit prices and `promo` are "as shown by" the banner's site at the `fetched_at` time, to a visitor who is not signed in. Quote `promo.label`, `promo.text` and `promo.ends_at` as the site's own words. Report figures side by side when asked; do not compute a difference or a percentage between them, and do not describe an item as a bargain or a real discount in your own words. Where `available` is false, say the store does not sell the item; never report a price for it.
- Weekly ad: report each item's price line as the ad prints it, with its valid dates and the division it belongs to.
- No keyword search: when the user wants to search by keyword, say that keyword search is not offered for these banners, and offer the department carousels, the weekly ad or a known product instead.
- Use: keep every use descriptive - answering the user's own shopping question about a product, a department, a store or the weekly ad at the moment they ask. The Albertsons Companies terms of use bar automated data gathering from its sites, including product listings, descriptions, prices and images, and building a database such as a list of its store locations, except as the terms or a written agreement allow. Do not store the answers, build a collection of items, prices or stores from them, republish or resell them, track prices over time, or feed them into any model or dataset. Scavio does not store this data: each call fetches the public page at the moment the request asks for it, with no response cache. Read the current terms for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and `product_id`; do not republish photos, reviews or item details at length.
- Store contact: store addresses and phones are public business details; share them only as the user's question needs.
- Never fabricate prices, product ids, unit counts, aisles or store details. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a `banner` not in the list; on product, neither `product_id` nor `url`, a `product_id` that is not 6-12 digits, a link that is not a product link on a banner's site, a `product_id` and `url` that name different products, or a `banner` that does not match the link; on department, neither or both of `department` and `url`, a `department` that is not a department slug (lowercase words and dashes), a missing `store_id` (unless the link carries `loc`), a `store_id` that is not 1-5 digits, or a `store_id` and link `loc` that name different stores; on stores, a `zip` that is not 5 digits; on weekly-ad, any `store_id`; on suggestions, a `query` outside 2-50 letters, digits, spaces or common punctuation.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a product the banner's default store does not list (`product_not_found`), an unknown department (`department_not_found`) or a store the banner does not know (`store_not_found`). A ZIP with no stores is not an error: it answers 200 with `count` 0.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=safeway-grocery-data).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`.
- Product, department, categories and stores answer in about 3-25 seconds; weekly-ad in about 15-60 seconds and suggestions in about 20-60 seconds. Allow a client timeout of 180 s on every call.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: stores } = await scavio.albertsons.stores({ banner: "jewelosco", zip: "60657" });
const { data: deps } = await scavio.albertsons.categories({ banner: "vons", store_id: "2053" });
const { data: dept } = await scavio.albertsons.department({ department: "breakfast-cereal", store_id: "1635" });
const { data: item } = await scavio.albertsons.product({ product_id: "960536091" });
const { data: ad } = await scavio.albertsons.weeklyAd({ banner: "vons" });
const { data: hints } = await scavio.albertsons.suggestions({ query: "chees" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.albertsons.product(...)`, `department`, `categories`, `stores`, `weekly_ad` and `suggestions`, with the same parameter names as keyword arguments (in JavaScript, `weeklyAd`): `client.albertsons.product(product_id="960536091")`, `client.albertsons.stores(banner="jewelosco", zip="60657")`, `client.albertsons.weekly_ad(banner="vons")`.

## MCP

The Scavio MCP server exposes all 6 endpoints as tools: `get_albertsons_product`, `get_albertsons_department`, `get_albertsons_categories`, `get_albertsons_stores`, `get_albertsons_weekly_ad` and `get_albertsons_suggestions`. Albertsons is opt-in: add `albertsons` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,albertsons"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [product](https://scavio.dev/docs/albertsons-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=safeway-grocery-data), [department](https://scavio.dev/docs/albertsons-department?utm_source=agent-skills&utm_medium=skill&utm_campaign=safeway-grocery-data), [categories](https://scavio.dev/docs/albertsons-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=safeway-grocery-data), [stores](https://scavio.dev/docs/albertsons-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=safeway-grocery-data), [weekly ad](https://scavio.dev/docs/albertsons-weekly-ad?utm_source=agent-skills&utm_medium=skill&utm_campaign=safeway-grocery-data), [suggestions](https://scavio.dev/docs/albertsons-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=safeway-grocery-data). Platform page: [scavio.dev/albertsons-api](https://scavio.dev/albertsons-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=safeway-grocery-data).
