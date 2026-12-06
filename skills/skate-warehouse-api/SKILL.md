---
name: skate-warehouse-api
description: Skate Warehouse API for Skate Warehouse (skatewarehouse.com, the US online skate shop; US only, USD, online only) - what a skateboard part, deck, shoe or piece of clothing costs at Skate Warehouse and whether each size is in stock, as shown by Skate Warehouse - the price, the struck-through MSRP and the site's own You Save line, sale badge and deal line as shown, every SKU with its size, color, price, GTIN-13 and the site's In Stock value exactly as shown ("Yes", a number or "6+"), the brand, style number, season, description bullets, the rating, the star distribution and the product's reviews (on 2026-12-06 an Independent Stage 11 Standard Truck in Silver, code INELSTR, showed USD 20.95 for the 7.75 inch truck up to USD 30.95 for the 9 inch, each size "6+" in stock as shown; the clearance shoes category SALESHOE listed 34 items, an Adidas Campus ADV at USD 40.00 with a struck-through MSRP of USD 100.00 and the badge "Clearance -60%") with keyword search and category, brand and clearance listings, 20, 50 or 100 a page, in five sorts with the site's own filters (brand, size, color, price range, new, clearance, best seller and type filters such as wheel durometer or sole type) and their counts; every review of one product; 149 brands; the category menu. 6 endpoints, 1 credit each. No store prices or store stock; no search suggestions; no reviewer names.
version: 1.0.0
tags: skate-warehouse, skatewarehouse, skate-warehouse-api, skatewarehouse-api, skate-warehouse-product-data, skate-warehouse-prices, skate-warehouse-clearance, skateboard, skateboarding, skateboard-parts, skateboard-decks, complete-skateboards, skateboard-trucks, skateboard-wheels, skateboard-bearings, griptape, skate-shoes, skate-clothing, skate-shop, msrp, in-stock, gtin, product-search, product-data, product-reviews, us-retail, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/skatewarehouse-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=skate-warehouse-api
---

# Skate Warehouse API - Skateboard Parts, Decks, Shoes, Prices, Stock, Reviews

Read Skate Warehouse (skatewarehouse.com), the US online skate shop: keyword search, category, brand and clearance listings, one product with every size and its stock as shown, a product's reviews, the brand list and the category menu. All 6 endpoints return structured JSON and cost 1 credit each.

Skate Warehouse sells online, in the US, in USD. There are no store prices and no store stock. This skill covers skatewarehouse.com only.

**The job this skill is for: what a deck, truck, wheel, shoe or tee costs at Skate Warehouse, and whether each size is in stock, as shown by Skate Warehouse.** Search and category rows carry `code`, `name`, `price`, `price_high`, `price_text`, `msrp`, `flags` (the site's badges, e.g. "Best Seller", "Clearance -60%"), `deal_text`, `rating`, `review_count` and `vendor`. `/product` takes a `code` and adds the brand, style number, season, the site's own `you_save_text`, and every SKU with its size, color, price, `gtin13` and `in_stock_text`.

Five limits shape every answer, so say them plainly:
- **Values are as shown by Skate Warehouse.** `price` is the online price in USD as the site shows it; `price_high` is the top of the item's price range when its sizes cost different amounts. `msrp` is the struck-through price as shown: Skate Warehouse's own footnote says its price comparisons are based on the MSRP or original selling price and that actual sales may not have occurred at that price. `you_save_text`, `sale_flag_text`, `flags` and `deal_text` are the site's own lines. Scavio computes no discount or saving. Report every figure "as shown by Skate Warehouse", with the `fetched_at` time.
- **Stock is the site's In Stock value, as shown.** `skus[].in_stock_text` is "Yes", a number, or "6+" (the site shows no more than that). `in_stock_units` is set only when the site shows a plain number; "6+" stays "6+", never a count. An item with one SKU shows no stock line.
- **Filters go back as an array of objects.** `facets` lists the site's filter panel for a list with its counts; send a value's `filter` back in `filters` as an array, e.g. `[{"facet": "Brand", "value": "Adidas"}]`. Values can contain commas, so never split them. Values of one facet widen the list together; different facets narrow it.
- **Search lists every match.** `/search` returns the site's filtered results for the words: every match, with the filter panel. Where the site's quick search box would send a word straight to a category page, this endpoint still lists the full set of matches.
- **Some categories have no filter panel.** A few categories (Nike SB, for one) are listed as their page shows them, without facets or filters; the answer's `notes` say so. `category.name` is null for a category sent by code: names are in `/categories` and `/brands`.

Not available: store prices or store stock (online only), search suggestions (the site has none), reviewer names or places, shipping estimates, price history, orders and checkout.

Why not the official API: Skate Warehouse offers no public developer API for product data. This skill reads the public pages of skatewarehouse.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Skate Warehouse for decks, trucks, wheels, bearings, griptape, skate shoes or clothing by keyword, with prices, MSRP as shown and badges
- List a Skate Warehouse category, a brand's items or a clearance listing, sorted by price or name and filtered by brand, size, color, price range, new, clearance or best seller
- Read one Skate Warehouse product: price, MSRP and You Save line as shown, every size and color with its price, GTIN-13 and In Stock value as shown
- Read the reviews of a Skate Warehouse product, with the rating and star distribution
- List the brands Skate Warehouse carries, or its category menu

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=skate-warehouse-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=skate-warehouse-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Skate Warehouse call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/skatewarehouse/search` | Keyword search: every match, sorted, filtered and paged (20, 50 or 100 a page), with total, pages and the site's filter panel | 1 |
| `POST /api/v1/skatewarehouse/category` | One category, brand or clearance listing by code or category page, sorted, filtered and paged like search, with the page's sub-category links | 1 |
| `POST /api/v1/skatewarehouse/product` | One product: price, MSRP and You Save line as shown, every SKU with size, color, price, GTIN-13 and In Stock value, brand, style number, rating, inline reviews | 1 |
| `POST /api/v1/skatewarehouse/reviews` | Every review of one product in one answer, with the rating and star distribution | 1 |
| `POST /api/v1/skatewarehouse/brands` | Every brand on the site's brands page, with its code | 1 |
| `POST /api/v1/skatewarehouse/categories` | The category menu: group, sub-group, code and page of each category | 1 |

## Workflow

1. **Find items.** `/search` with `query`, or `/category` with a `category`: a code (`SALESHOE`, `BONESBR`, `INDEPENDENT`) or a category page (`decks.html`, `wheels.html`). `/categories` and `/brands` list the codes and pages.
2. **Narrow.** Send `facets[].values[].filter` (or a flag facet's `facets[].filter`) back in `filters`. On a category, send `product_type` (e.g. `Shoes`, `Wheels`, `Decks`; a category page's answer gives it in `category.product_type`) for the filters the site offers within one product type (e.g. Upper Material, Pro Model, Sole Type).
3. **Read one product.** `/product` with a row's `code` (e.g. `INELSTR`) and, optionally, its `color_code` as `color`, or the row's `url`.
4. **Reviews.** `/reviews` with the same `code` for every review of the product.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords, 1-100 characters, e.g. `bones reds bearings` |
| `category` | category (send `category` or `url`) | A category code (`categories[].code` or `brands[].code`, e.g. `SALESHOE`, `BONESBR`, `INDEPENDENT`) or a category page (`categories[].path`, e.g. `decks.html`, `wheels.html`, `Clearance_Skate_Shoes/catpage-SALESHOE.html`) |
| `url` | category | Or a skatewarehouse.com category link, e.g. `https://www.skatewarehouse.com/Clearance_Skate_Shoes/catpage-SALESHOE.html` |
| `product_type` | category | Optional: the site's product type (`category.product_type` of an earlier answer, e.g. `Shoes`, `Wheels`, `Decks`), adding the filters the site offers within that type |
| `page` | search, category | Page 1-200 |
| `page_size` | search, category | `20`, `50` (default) or `100`: the site's own page sizes |
| `sort` | search, category | `relevance` (default), `price_asc`, `price_desc`, `name_asc` or `name_desc`: the sorts the site's filtered results offer |
| `filters` | search, category | Up to 8 filters, as an array of `{facet, value}` objects exactly as `facets[].values[].filter` or `facets[].filter` gives them, e.g. `[{"facet": "Brand", "value": "Adidas"}]`, `[{"facet": "Price", "value": "[40 TO 49.99]"}]`, `[{"facet": "Clearance", "value": "true"}]` |
| `code` | product, reviews (send `code` or `url`) | A product code: `items[].code`, e.g. `INELSTR`, `SFBNWH` |
| `url` | product, reviews | Or a product link: `items[].url`, e.g. `https://www.skatewarehouse.com/Independent_Stage_11_Standard_Truck/descpage-INELSTR.html` |
| `color` | product | Optional: a color code (`items[].color_code`, or the `?color=` of a product link), e.g. `SI` |

`/brands` and `/categories` take an empty body, `{}`.

## Examples

### Search

`/search` with `{"query": "bones reds bearings", "sort": "price_asc", "page_size": 20}`: `total` 7, `total_pages` 1, `has_more` false, 7 rows and 3 facets (Bestseller, Brand, Price). The second row, as shown by Skate Warehouse:

```json
{
  "position": 2,
  "code": "BSSWRBR",
  "color_code": null,
  "name": "Bones Reds Single Wheel Replacement Bearings 2 Pack",
  "url": "https://www.skatewarehouse.com/Bones_Reds_Single_Wheel_Replacement_Bearings_2_Pack/descpage-BSSWRBR.html",
  "image": "https://img.skatewarehouse.com/watermark/rs.php?path=BSSWRBR-1.jpg&nw=210",
  "price": 6.95,
  "price_high": null,
  "price_text": "$6.95",
  "msrp": null,
  "msrp_text": null,
  "flags": ["Best Seller"],
  "deal_text": null,
  "options_text": null,
  "rating": 4,
  "review_count": 1,
  "vendor": "Skate One",
  "product_category": "Bearings"
}
```

`vendor` is the brand or its distributor as the listing tags the item; `/product` gives the brand. The facets, as the site's filter panel showed them:

```json
[
  { "name": "Bestseller", "type": "flag", "count": 5, "filter": { "facet": "Bestseller", "value": "true" } },
  { "name": "Brand", "type": "values", "values": [{ "value": "Bones Bearings", "label": "Bones Bearings", "count": 7, "filter": { "facet": "Brand", "value": "Bones Bearings" } }] },
  { "name": "Price", "type": "values", "values": [{ "value": "[* TO 9.99]", "label": "$0.00 - $9.99", "count": 2, "filter": { "facet": "Price", "value": "[* TO 9.99]" } }] }
]
```

(The price facet is abridged here; it listed three ranges.) A search with no matches answers 200 with `total` 0.

### Category

`/category` with `{"category": "SALESHOE", "sort": "price_asc", "page_size": 20}`: `category` {`code` SALESHOE, `name` null, `product_type` null, `path` catpage-SALESHOE.html}, `total` 34, `total_pages` 2, `has_more` true, 20 rows and 5 facets (Clearance, Size, Brand, Color, Price). The first row, as shown by Skate Warehouse:

```json
{
  "position": 1,
  "code": "ADCACB",
  "color_code": null,
  "name": "Adidas Campus ADV Shoes Cardboard/Black/White",
  "url": "https://www.skatewarehouse.com/Adidas_Campus_ADV_Shoes/descpage-ADCACB.html",
  "image": "https://img.skatewarehouse.com/watermark/rs.php?path=ADCACB-1.jpg&nw=210",
  "price": 40,
  "price_high": null,
  "price_text": "$40.00",
  "msrp": 100,
  "msrp_text": "$100.00",
  "flags": ["Clearance -60%"],
  "deal_text": null,
  "options_text": null,
  "rating": null,
  "review_count": null,
  "vendor": "Adidas",
  "product_category": "Shoes / Men's"
}
```

The Brand facet listed Adidas (15), Converse Skateboarding (5) and IPath (4), among others; `{"category": "SALESHOE", "filters": [{"facet": "Brand", "value": "Adidas"}]}` narrows the list to one brand. A category page (`decks.html`) also returns its `product_type` and, in `categories`, the sub-category and brand links it shows. An unknown category code answers 200 with no items (the `notes` say so).

### Product

`/product` with `{"code": "INELSTR", "color": "SI"}`. Abridged, as shown by Skate Warehouse:

```json
{
  "requested_code": "INELSTR",
  "requested_color": "SI",
  "code": "INELSTR",
  "name": "Independent Stage 11 Standard Truck",
  "style_name": "Silver",
  "full_name": "Independent Stage 11 Standard Truck Silver",
  "brand": "Independent",
  "product_category": "Trucks",
  "season": "26Q2-C1",
  "style_number": "33131982",
  "price": 20.95,
  "price_high": 30.95,
  "sale_flag_text": null,
  "msrp": null,
  "msrp_text": null,
  "you_save_text": null,
  "deal_text": null,
  "free_shipping_text": null,
  "notices": ["Trucks sold individually. For a pair (2 trucks) please select Quantity 2."],
  "skus": [
    {
      "sku": "INELSTRSIF",
      "name": "Indy Stage 11 Standard 129mm Truck 7.75\" Silver",
      "price": 20.95,
      "in_stock_text": "6+",
      "in_stock_units": null,
      "gtin13": "0659641857834",
      "attributes": [
        { "name": "Color", "value": "Silver", "code": "SI" },
        { "name": "Truck Sizes", "value": "7.75\"", "code": "K" }
      ]
    },
    {
      "sku": "INELSTRSIN",
      "name": "Indy Stage 11 Standard 169mm Truck 9\" Silver",
      "price": 30.95,
      "in_stock_text": "6+",
      "in_stock_units": null,
      "gtin13": "0659641857889",
      "attributes": [
        { "name": "Color", "value": "Silver", "code": "SI" },
        { "name": "Truck Sizes", "value": "9\"", "code": "W" }
      ]
    }
  ],
  "description_bullets": ["356 T6 aluminum", "4140 chromoly steel axles", "Grade 8 kingpins"],
  "rating": null,
  "review_count": 0,
  "rating_distribution": [],
  "reviews": []
}
```

The answer listed 6 SKUs (7.75 to 9 inch, USD 20.95 to 30.95), each "6+" as shown. `in_stock_units` stays null for "6+" and for "Yes"; it is a number only where the site shows a plain number. On an item on sale, `msrp`, `sale_flag_text` and `you_save_text` carry the site's struck-through price, badge and savings line, verbatim. The answer also carries `brand_category` (the brand's own category code, for `/category`), `url`, `image`, `image_count` and `has_360_view`. An unknown product code is a charged `404`.

### Reviews

`/reviews` with `{"code": "SFBNWH"}`: `name` "Spitfire Burners Wheels", `rating` 5, `review_count` 2, `count` 2, `rating_distribution` [{`stars` 5, `percent` 100}, {`stars` 4, `percent` 0}, ...]. One of the two reviews, as shown:

```json
{
  "rating": 5,
  "title": "The best wheels I got so far",
  "text": "These are good cruises and great speed if they get rid off these wheels in like 5 years I will be the most sad man in the world (IF YOU ARE LOOKING FOR ALL AROUND WHEELS GET THESE)",
  "date": "June 06, 2024",
  "would_recommend": false
}
```

Every review of the product comes in one answer, in the site's order (no paging). `would_recommend` is the site's own "Would Recommend" mark. No reviewer names or places.

### Brands and categories

`/brands` with `{}`: `count` 149, each `{name, code, path, url, popular}` (`popular` = in the site's Popular Brands block: Independent, Nike SB, Spitfire, Baker, Powell Peralta, Bones Bearings and more). Send a brand's `code` (e.g. `INDEPENDENT`) to `/category`.

`/categories` with `{}`: `count` 47, each `{name, group, subgroup, code, path, url, on_sale}`, grouped Skateboards, Shoes, Clothing and Accessories. Decks is a category page (`code` null, `path` decks.html); Clearance Shoes is `code` SALESHOE with `on_sale` true (the menu's clearance styling). Send `code` or `path` to `/category`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def skatewarehouse(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/skatewarehouse/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search, lowest price first (1 credit, allow 180 s)
res = skatewarehouse("search", {"query": "bones reds bearings", "sort": "price_asc", "page_size": 20})["data"]
print(res["total"], [(i["code"], i["name"], i["price"], i["flags"]) for i in res["items"][:5]])

# 2. Clearance shoes, one brand (1 credit)
cat = skatewarehouse("category", {"category": "SALESHOE", "filters": [{"facet": "Brand", "value": "Adidas"}]})["data"]
print(cat["total"], [(i["name"], i["price"], i["msrp"]) for i in cat["items"][:5]])

# 3. One product: every size with its In Stock value as shown (1 credit)
item = skatewarehouse("product", {"code": "INELSTR", "color": "SI"})["data"]
print(item["brand"], item["price"], item["price_high"], item["msrp"], item["you_save_text"])
print([(s["name"], s["price"], s["in_stock_text"]) for s in item["skus"]])

# 4. Every review of a product (1 credit)
rev = skatewarehouse("reviews", {"code": "SFBNWH"})["data"]
print(rev["rating"], rev["review_count"], [(r["rating"], r["title"], r["date"]) for r in rev["reviews"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `retailer` ("Skate Warehouse"), `country` (`us`), `currency` (`USD`) and `notes` that restate the limits.

- **search** - `query`, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `sort`, `filters_applied`, `items` [{`position`, `code`, `color_code`, `name`, `url`, `image`, `price`, `price_high`, `price_text`, `msrp`, `msrp_text`, `flags`, `deal_text`, `options_text`, `rating`, `review_count`, `vendor`, `product_category`}], `facets` [{`name`, `type`, `count`, `filter`, `values` [{`value`, `label`, `count`, `filter`}]}] (a `flag` facet carries `count` and `filter`; a `values` facet carries `values`).
- **category** - `category` {`code`, `name`, `product_type`, `path`, `url`}, the list fields as in search, and `categories` [{`name`, `code`, `path`, `url`}] (the sub-category and brand links of a category page).
- **product** - `requested_code`, `requested_color`, `code`, `name`, `style_name`, `full_name`, `brand`, `brand_category` {`name`, `code`, `path`, `url`}, `product_category`, `season`, `style_number`, `url`, `image`, `image_count`, `has_360_view`, `price`, `price_high`, `sale_flag_text`, `msrp`, `msrp_text`, `you_save_text`, `deal_text`, `free_shipping_text`, `notices`, `skus` [{`sku`, `name`, `price`, `in_stock_text`, `in_stock_units`, `gtin13`, `attributes` [{`name`, `value`, `code`}]}], `description_bullets`, `rating`, `review_count`, `rating_distribution` [{`stars`, `percent`}], `reviews` [{`rating`, `title`, `text`, `date`, `would_recommend`}].
- **reviews** - `code`, `name`, `rating`, `review_count`, `rating_distribution` [{`stars`, `percent`}], `count`, `reviews` [{`rating`, `title`, `text`, `date`, `would_recommend`}].
- **brands** - `count`, `brands` [{`name`, `code`, `path`, `url`, `popular`}].
- **categories** - `count`, `categories` [{`name`, `group`, `subgroup`, `code`, `path`, `url`, `on_sale`}].

Prices are decimals in USD; `price_text` and `msrp_text` are the site's own text. `style_number` is the manufacturer's style number and `season` the site's season code, as the page tags them.

## Guardrails

- Name the store "Skate Warehouse (skatewarehouse.com)" on first mention and give every price in USD. This skill covers skatewarehouse.com only; do not offer it for other stores or other countries.
- Prices: `price`, `price_high` and `msrp` are "as shown by Skate Warehouse" at the `fetched_at` time. Call `msrp` "the MSRP as shown by Skate Warehouse"; when the user asks what it means, say the site's own footnote bases its comparisons on the MSRP or original selling price and notes that actual sales may not have occurred at that price. Report figures side by side when asked; do not compute a difference or a percentage between them, and do not describe an item as a bargain or a saving in your own words. `you_save_text`, `sale_flag_text`, `flags` and `deal_text` may be quoted only as Skate Warehouse's own words.
- Stock: quote `in_stock_text` exactly as shown. "6+" means the site shows six or more; never turn it into a number. Nothing here is store stock.
- Use: keep every use descriptive - answering the user's own shopping question about a product, a category or a brand at the moment they ask. Skate Warehouse's terms of use bar data mining and automated data gathering and extraction, including to develop or improve any software program, algorithm, or machine learning or artificial intelligence model. Do not store the answers, build a collection of products or prices from them, republish or resell them, track prices over time, or feed them into any model or dataset. Scavio does not store Skate Warehouse data: each call fetches the public page at the moment the request asks for it, with no response cache. Read the current terms for your use case and get your own advice. This is not legal advice.
- Links and content: refer to products by name and `code`; do not republish photos, reviews or product details at length.
- Reviews: no reviewer names or places are returned; quote a review's title or text only as the user's question needs.
- Never fabricate prices, codes, stock values, GTINs, brands or reviews. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search, a missing `query` or one over 100 characters; on category, neither or both of `category` and `url`, a `category` that is not a code, a category page or a category link, or a `product_type` not written as the site writes it; a `page` outside 1-200, a `page_size` other than 20, 50 or 100, a `sort` not in the list, `filters` that are not an array of `{facet, value}` objects, more than 8 of them, a Price value not written like `[40 TO 49.99]`, or a flag facet (New, Clearance, Bestseller) whose value is not `"true"`; on product and reviews, neither `code` nor `url`, a `code` that is not letters and digits, a link that is not a Skate Warehouse product link, a `color` not written like `SI`, or a `code` and `url` that name different products.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product code. A search with no matches, or an unknown category code, is not an error: it answers 200 with no items.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=skate-warehouse-api).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`.
- Most calls answer in about 1-10 seconds. Allow a client timeout of 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.skatewarehouse.search({ query: "bones reds bearings", sort: "price_asc", page_size: 20 });
const { data: cat } = await scavio.skatewarehouse.category({ category: "SALESHOE", filters: [{ facet: "Brand", value: "Adidas" }] });
const { data: item } = await scavio.skatewarehouse.product({ code: "INELSTR", color: "SI" });
const { data: rev } = await scavio.skatewarehouse.reviews({ code: "SFBNWH" });
const { data: brands } = await scavio.skatewarehouse.brands();
const { data: menu } = await scavio.skatewarehouse.categories();
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.skatewarehouse.search(...)`, `category`, `product`, `reviews`, `brands` and `categories`, with the same parameter names as keyword arguments: `client.skatewarehouse.search(query="bones reds bearings")`, `client.skatewarehouse.product(code="INELSTR", color="SI")`, `client.skatewarehouse.reviews(code="SFBNWH")`.

## MCP

The Scavio MCP server exposes all 6 endpoints as tools: `search_skatewarehouse`, `get_skatewarehouse_category`, `get_skatewarehouse_product`, `get_skatewarehouse_reviews`, `get_skatewarehouse_brands` and `get_skatewarehouse_categories`. Skate Warehouse is opt-in: add `skatewarehouse` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,skatewarehouse"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/skatewarehouse-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=skate-warehouse-api), [category](https://scavio.dev/docs/skatewarehouse-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=skate-warehouse-api), [product](https://scavio.dev/docs/skatewarehouse-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=skate-warehouse-api), [reviews](https://scavio.dev/docs/skatewarehouse-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=skate-warehouse-api), [brands](https://scavio.dev/docs/skatewarehouse-brands?utm_source=agent-skills&utm_medium=skill&utm_campaign=skate-warehouse-api), [categories](https://scavio.dev/docs/skatewarehouse-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=skate-warehouse-api). Platform page: [scavio.dev/skatewarehouse-api](https://scavio.dev/skatewarehouse-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=skate-warehouse-api).
