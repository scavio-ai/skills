---
name: harley-davidson-api
description: Harley-Davidson API for Harley-Davidson's own online store (harley-davidson.com; riding gear, clothing, motorcycle parts and accessories, on the US storefront in USD, the Canadian one in CAD in English or French and the German one in EUR in German) - what a Harley-Davidson jacket, pair of gloves, seat or other part costs on the brand's own store today, as shown by Harley-Davidson - the price and the higher price the site shows next to a sale price, its own badges as written, every size, fit and color of a product with its own price (larger sizes can cost more), the site's own available quantity online where it gives one (none for a size offered for dealer pickup only), the low-stock figure and order limit, backorder and preorder flags with the ship text as written, the delivery methods of each size, the shipping and dealer pickup estimates as written, materials, specs and the rating summary (on 2026-12-07 the Men's Swingarm 3-in-1 Leather Jacket, product 98045-19VM, read $625 in sizes S to XL and $680 in larger and tall sizes, with 13 units online in tall 2XL and no online figure for 7 of its 13 sizes, which are offered for dealer pickup only; the Men's Metropolitan Leather Gloves read $63 with $90 next to it and the site's "Sale" badge; on the German storefront a pair of chore gloves read 75 EUR); keyword or part number search and category lists (mens-motorcycle-gloves, passenger-seats, parts), 48 items per page with paging and the site's total, by relevance, price or average rating, with the site's own filters and their counts (size, color, price range, features, collection, badges). 3 endpoints, 1 credit each; usually 1 to 6 s, allow 120 s. Motorcycles, dealers, dealer stock, which motorcycles a part fits, review text, images and Harley-Davidson's other country storefronts are not offered.
version: 1.0.0
tags: harley-davidson, harley-davidson-api, harleydavidson, harley, harley-davidson-com, harley-davidson-product-data, harley-davidson-prices, harley-davidson-parts, harley-davidson-parts-prices, harley-parts, harley-davidson-accessories, harley-davidson-part-number, harley-davidson-clothing, harley-davidson-apparel, harley-davidson-motorclothes, harley-davidson-jacket, harley-davidson-leather-jacket, harley-davidson-gloves, harley-davidson-riding-gear, harley-davidson-seats, harley-davidson-sale, harley-davidson-stock, harley-davidson-in-stock, harley-davidson-canada, harley-davidson-germany, screamin-eagle, willie-g, motorcycle, motorcycle-parts, motorcycle-accessories, motorcycle-gear, motorcycle-jackets, motorcycle-gloves, motorcycle-seats, riding-gear, product-search, product-data, size-stock, online-stock, ecommerce, usd, cad, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/harleydavidson-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=harley-davidson-api

---

# Harley-Davidson API (harley-davidson.com) - Motorcycle Parts, Riding Gear and Clothing Prices, Online Stock by Size

Read Harley-Davidson's own online store (harley-davidson.com): keyword or part number search and category lists with the site's own filters, and one product with every size, fit and color, each with its own price and, where the site gives one, its available quantity online. The store sells riding gear, clothing, parts and accessories. All 3 endpoints return structured JSON and cost 1 credit each.

`country` picks the storefront on every endpoint: `us` (the default, USD), `ca` (CAD, with `language` `en` by default or `fr`) or `de` (EUR, in German). Each is that storefront's own products, prices and text. Harley-Davidson's other country storefronts are not offered. Scavio is not affiliated with or endorsed by Harley-Davidson; this skill reads the public pages of the store on request.

**The job this skill is for: what a Harley-Davidson jacket, pair of gloves, seat or part costs on the brand's own store today, size by size, and what the site says about getting it, as shown by Harley-Davidson.** Search and category rows carry `product_id`, `name`, `price`, `list_price`, `rating`, `review_count`, `badges` and `colors`. `/product` adds every variant with its own price, `online_units`, order limit, backorder and preorder flags and delivery methods, the shipping and dealer pickup estimates, materials and specs.

Eight limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint on every storefront is 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty list are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Usually 1 to 6 s. A failed attempt is tried once more, so allow a client timeout of 120 s on every call.
- **Prices are as shown by Harley-Davidson**, in the storefront's currency. `price` is the price it sells at today, `list_price` the higher price the site shows next to a sale price (`null` when it shows none), and `price_text` / `list_price_text` the same prices as the site writes them. Scavio computes no saving.
- **A list row shows one price.** Larger sizes can cost more. Call `/product` for each variant's own price before quoting a size.
- **Not every size has a unit count.** `online_units` is the site's own available quantity for the variant. It is `null` for a size offered for dealer pickup only. `null` means no online figure, not zero and not out of stock.
- **Units shown do not always mean it can be ordered.** `add_to_cart` can be `false` while units are shown: the site does not sell that variant online at that moment. Read `add_to_cart` and `delivery_methods` together with the units.
- **Filters are per storefront.** Facet ids and values differ by storefront and language. One the storefront does not use gives an empty list, charged as a normal call. Category codes are the same in every language.
- **Motorcycles are not in the lists.** Factory service parts are (`category_code` `service-parts`), with `url` `null`: `/product` still reads them by `product_id`.

Not available: motorcycles and motorcycle inventory, dealers, stock at dealers, which motorcycles a part fits, review text, search suggestions, images, Harley-Davidson's other country storefronts, price history, orders, carts and checkout.

Why not the official API: Harley-Davidson offers no public developer API for product or price data. This skill reads the public pages of the store on request instead, with no account.

See also: multi-brand stores where they carry the same item, `amazon-product-data`, `walmart-product-data`, `ebay-product-data`. Compare only the same part number or the same model and size, each with its date and currency. For car parts use `rockauto-parts-api`, `autozone-api` or `oreilly-auto-parts-api`.

## When to trigger

Use this skill when the user asks to:
- Search Harley-Davidson by keyword (leather jacket, gloves, passenger seat) or by part number, with prices and the site's own badges
- Read a Harley-Davidson category (men's gloves, passenger seats, parts) by price, by average rating, or narrowed by size, color, price range or the "Sale" badge
- Read one Harley-Davidson product: every size, fit and color with its own price, the units online where the site gives them, order limits and delivery methods
- See what the site says about shipping, dealer pickup, a backorder or a preorder for an item
- Read an item on the Canadian storefront in CAD (English or French) or the German one in EUR

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=harley-davidson-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=harley-davidson-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Harley-Davidson call costs 1 credit, so 50 credits cover up to 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Allow 120 s on every endpoint.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/harleydavidson/search` | The store's results for the words typed or a part number: 48 per page with paging, the site's total, 4 sorts, its own filters with counts and the category codes of the results | 1 |
| `POST /api/v1/harleydavidson/category` | One category by code or link: 48 per page with paging, the site's total, 4 sorts and its own filters with counts | 1 |
| `POST /api/v1/harleydavidson/product` | One product by id or link: every size, fit and color with its own price, units online where the site gives them, order limit, backorder and preorder flags, delivery methods, shipping and dealer pickup estimates, materials, specs, rating summary | 1 |

## Workflow

1. **Find the item.** `/search` with a `query` (words or a part number), or `/category` with a `category` code (e.g. `mens-motorcycle-gloves`), taken from `categories[].code` of a search or `breadcrumbs[].code` of a product.
2. **Narrow it.** Send `filters` built from the answer's own `facets`, and a `sort`. Page with `page` while `has_more` is true.
3. **Check what was searched.** When `corrected_query` is set, Harley-Davidson searched for those words instead of the ones sent: say so.
4. **Read one product.** `/product` with a `product_id` (e.g. `98045-19VM`). Pick the variant by `size`, `fit` and `color`, then read its `price`, `online_units`, `add_to_cart` and `delivery_methods`.
5. **Another storefront.** Send the same call with `country` `ca` or `de`. Not every product is sold in every country.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | The words typed into the site's search box, or a part number, up to 100 characters, e.g. `leather jacket` |
| `category` | category (send `category` or `url`, not both) | A category code, e.g. `mens-motorcycle-gloves`, `passenger-seats`, `parts`. The same in every language |
| `url` | category | Or a category link of an offered storefront, such as a product's `breadcrumbs[].url`; its storefront picks the market |
| `sort` | search, category | `relevance` (default), `price_asc`, `price_desc` or `top_rated`. `top_rated` sorts by average rating alone, whatever the number of reviews |
| `page` | search, category | Page number, 1-200 (default 1); 48 items per page |
| `filters` | search, category | The site's own filters: `facets[].id` of an answer -> one of its `facets[].options[].value` exactly as listed, or an array of them, e.g. `{"priceRange": "$50 - $100"}`, `{"sizeArray": ["M", "L"]}`, `{"badges": "Sale"}`. Up to 6 filters, up to 10 values each |
| `product_id` | product (send `product_id` or `url`) | A product id: `items[].product_id` of search or category, or the id that ends a product link, e.g. `98045-19VM` or `29400459`. A variant's `sku` also works |
| `url` | product | Or a product link of an offered storefront, such as `items[].url`; its storefront picks the market |
| `country` | every endpoint | `us` (default), `ca` or `de` |
| `language` | every endpoint | Only Canada has a choice: `en` (default) or `fr`. The US storefront is in `en`, the German one in `de` |

Send ids, codes and filter values as strings, and `page` as a number.

## Examples

All captured on 2026-12-07.

### Search

`/search` with `{"query": "leather jacket"}` (US storefront): `total` 19, `count` 19, `has_more` false, `corrected_query` null, 10 `facets`, 60 `categories`. Two rows, abridged, as shown by Harley-Davidson:

```json
[
  {
    "product_id": "98045-19VM",
    "name": "Men's Swingarm 3-in-1 Leather Jacket",
    "price": 625,
    "price_text": "$625.00",
    "list_price": null,
    "list_price_text": null,
    "rating": 4.56,
    "review_count": 101,
    "badges": ["In Dealer Exclusive"],
    "product_type": "general_merchandise",
    "category": "Men's",
    "category_code": "mens-motorcycle-clothes",
    "colors": []
  },
  {
    "product_id": "97136-26VM",
    "name": "Men's H-D Operative Mesh Riding Gloves",
    "price": 56,
    "price_text": "$56.00",
    "list_price": 80,
    "list_price_text": "$80.00",
    "rating": 4.67,
    "review_count": 3,
    "badges": ["Sale", "In Dealer Exclusive"]
  }
]
```

The results are the site's own: this search also lists gloves, a mug and a ride bell, so read the names before counting jackets. One option of the `sizeArray` facet, as returned: `{"value": "L", "count": 13, "selected": false}`. Send it back as `"filters": {"sizeArray": "L"}`. One entry of `categories`: `{"code": "mens-motorcycle-clothes", "count": 14}`. Send the code to `/category`. A list row carries no stock field. Words the site finds nothing for answer an empty list, charged as a normal call.

### Category

`/category` with `{"category": "mens-motorcycle-gloves", "sort": "price_asc", "filters": {"priceRange": "$50 - $100"}}`: `total` 17, `count` 17, `has_more` false, 9 `facets`. Two rows, abridged, as shown by Harley-Davidson:

```json
[
  {
    "product_id": "97765-26VM",
    "name": "Men's H-D American Classic Men’s Chore Gloves",
    "price": 55,
    "price_text": "$55.00",
    "list_price": null,
    "rating": null,
    "review_count": 0,
    "badges": ["New Arrival", "In Dealer Exclusive"],
    "colors": [{ "product_id": "97765-26VM", "color": "Harley Black" }, { "product_id": "97766-26VM", "color": "Natural" }]
  },
  {
    "product_id": "98144-22VM",
    "name": "Men's Metropolitan Leather Gloves",
    "price": 63,
    "price_text": "$63.00",
    "list_price": 90,
    "list_price_text": "$90.00",
    "rating": 4.29,
    "review_count": 55,
    "badges": ["Sale", "In Dealer Exclusive", "Best Seller"],
    "colors": []
  }
]
```

Report the second as "Men's Metropolitan Leather Gloves, $63.00 as shown by Harley-Davidson, with $90.00 next to it and the site's 'Sale' badge". Each color has its own `product_id`, and two colors of one item can be two rows. A category without products on the storefront is a charged `404`.

### Product

`/product` with `{"product_id": "98045-19VM"}`. Abridged, with 4 of the 13 variants, as shown by Harley-Davidson:

```json
{
  "requested": "98045-19VM",
  "product_id": "98045-19VM",
  "name": "Men's Swingarm 3-in-1 Leather Jacket",
  "currency": "USD",
  "price": 625,
  "price_text": "$625.00",
  "list_price": null,
  "rating": 4.56,
  "review_count": 101,
  "badges": ["In Dealer Exclusive"],
  "promotion": null,
  "out_of_stock": false,
  "sold_in_store_only": false,
  "inactive": false,
  "vin_required": false,
  "shipping_estimate": "Estimated arrival by: 12/14 - 12/16",
  "dealer_pickup_estimate": "Arrives at store by: 12/14 - 12/16",
  "materials": ["Midweight cowhide leather. Polyester mesh lining."],
  "breadcrumbs": [{ "name": "Men's", "code": "mens-motorcycle-clothes" }, { "name": "Leather Jackets", "code": "mens-leather-jackets" }],
  "variants": [
    { "sku": "98045-19VM/000L", "product_id": "98045-19VM", "size": "L", "fit": "REGULAR", "color": "Black", "price": 625, "online_units": null, "low_stock_remaining": null, "max_per_order": 5, "add_to_cart": false, "backorder": false, "preorder": false, "delivery_methods": ["dealer_pickup"] },
    { "sku": "98045-19VM/052L", "product_id": "98045-19VM", "size": "5XL", "fit": "REGULAR", "color": "Black", "price": 680, "online_units": 5, "low_stock_remaining": 5, "max_per_order": 5, "add_to_cart": true, "backorder": false, "preorder": false, "delivery_methods": ["ship_to_dealer", "dealer_pickup"] },
    { "sku": "98045-19VT/002L", "product_id": "98045-19VT", "size": "XL", "fit": "TALL", "color": "Black", "price": 680, "online_units": null, "low_stock_remaining": null, "max_per_order": 5, "add_to_cart": true, "backorder": false, "preorder": false, "delivery_methods": ["dealer_pickup"] },
    { "sku": "98045-19VT/022L", "product_id": "98045-19VT", "size": "2XL", "fit": "TALL", "color": "Black", "price": 680, "online_units": 13, "low_stock_remaining": null, "max_per_order": 5, "add_to_cart": true, "backorder": false, "preorder": false, "delivery_methods": ["ship_to_dealer", "dealer_pickup"] }
  ]
}
```

Regular S to XL read $625; regular 2XL to 5XL and every tall size read $680. 6 of the 13 sizes carry `online_units`; the other 7 are offered for dealer pickup only and read `null`. Report it as "size L regular, $625.00 as shown by Harley-Davidson, offered for dealer pickup only, no online quantity; tall 2XL, $680.00, 13 units online, shipped to a dealer". The tall fit carries its own `product_id`. A product the storefront does not have is a charged `404`.

On the German storefront, `{"product_id": "97766-26VM", "country": "de"}`: `currency` "EUR", `name` "H-D American Classic Men’s Chore Handschuhe für Herren", `price` 75, `price_text` "75,00 €", `badges` ["NEU EINGETROFFEN"], `shipping_estimate` "Geschätzte Ankunft: 14 Dezember - 15 Dezember", `dealer_pickup_estimate` null, and 12 variants in two colors, each with `delivery_methods` ["ship_to_customer"] and its units (size L in Natural: 24).

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def harleydavidson(endpoint, body):
    # Usually 1 to 6 s; a failed attempt is tried once more
    r = requests.post(f"{BASE}/api/v1/harleydavidson/{endpoint}", headers=HEADERS, json=body, timeout=120)
    r.raise_for_status()
    return r.json()

# 1. Search (1 credit)
res = harleydavidson("search", {"query": "leather jacket"})["data"]
print(res["total"], res["corrected_query"], [(f["id"], f["name"]) for f in res["facets"]])
print([(i["product_id"], i["name"], i["price_text"], i["list_price_text"], i["badges"]) for i in res["items"][:5]])

# 2. A category, narrowed by the site's own filter (1 credit)
gloves = harleydavidson("category", {"category": "mens-motorcycle-gloves", "sort": "price_asc", "filters": {"priceRange": "$50 - $100"}})["data"]
print(gloves["total"], [(i["name"], i["price_text"]) for i in gloves["items"]])

# 3. One product, size by size (1 credit)
item = harleydavidson("product", {"product_id": "98045-19VM"})["data"]
print(item["name"], item["shipping_estimate"], item["dealer_pickup_estimate"])
for v in item["variants"]:
    units = "no online quantity" if v["online_units"] is None else f"{v['online_units']} online"
    print(v["fit"], v["size"], v["color"], v["price_text"], units, v["add_to_cart"], v["delivery_methods"])

# 4. A product on the German storefront (1 credit)
de = harleydavidson("product", {"product_id": "97766-26VM", "country": "de"})["data"]
print(de["currency"], de["price_text"], de["name"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Harley-Davidson"), `country`, `language`, `currency` and `notes` that restate the limits.

- **search / category** - `query`, `corrected_query` and `did_you_mean` (search) or `category` (category), `url`, `sort`, `filters`, `page`, `page_size`, `total`, `has_more`, `count`, `items` [list row], `facets` [{`id`, `name`, `options` [{`value`, `count`, `selected`}]}], `categories` [{`code`, `count`}].
- **list row** - `product_id`, `name`, `url`, `price`, `price_text`, `list_price`, `list_price_text`, `rating`, `review_count`, `badges`, `product_type`, `category`, `category_code`, `colors` [{`product_id`, `color`}].
- **product** - `requested`, `product_id`, `name`, `url`, `price`, `price_text`, `list_price`, `list_price_text`, `rating`, `review_count`, `badges`, `product_type`, `promotion`, `out_of_stock`, `sold_in_store_only`, `inactive`, `not_available_message`, `vin_required`, `shipping_estimate`, `dealer_pickup_estimate`, `materials`, `specs` [{`name`, `values`}], `breadcrumbs` [{`name`, `code`, `url`}], `variants` [variant].
- **variant** - `sku`, `product_id`, `size`, `waist`, `inseam`, `fit`, `color`, `finish`, `price`, `price_text`, `list_price`, `list_price_text`, `online_units`, `low_stock_remaining`, `max_per_order`, `add_to_cart`, `backorder`, `preorder`, `next_ship_text`, `delivery_methods`, `badges`.

Prices are numbers in the storefront's currency. `total` is the site's own product count. `categories` holds up to 60 codes, largest first. `rating` is `null` for an item without reviews. `delivery_methods` are `ship_to_customer`, `ship_to_dealer` and `dealer_pickup`. `next_ship_text` is the site's own wording on a backorder or preorder, e.g. "Ships in 25 week(s)". `vin_required` is `true` where the site asks for a motorcycle's VIN.

## Guardrails

- Name the store "Harley-Davidson (harley-davidson.com)" on first mention, with the storefront's country, and give every price in the answer's `currency`. Never call this an official Harley-Davidson API, and never suggest that Harley-Davidson is involved: Scavio is not affiliated with or endorsed by Harley-Davidson.
- Prices: every price, list price, badge and promotion is "as shown by Harley-Davidson" at the `fetched_at` time. Do not compute a saving or a percentage, and do not describe an item as a bargain in your own words. Quote a price for a size from that variant, not from the list row. Never convert between currencies.
- Badges: quote them as the site's own labels, without explaining them. "In Dealer Exclusive" also sits on items the site sells online, so never use it to say where an item can be bought: read `add_to_cart` and `delivery_methods`.
- Stock: `online_units` is the site's own figure at the `fetched_at` time, not a hold or a guarantee, and never stock at a dealer. When it is `null`, say the site gives no online quantity for that size. Never estimate one.
- Estimates: `shipping_estimate` and `dealer_pickup_estimate` are the site's own words, without an address or a chosen dealer. Quote them, do not promise a date.
- Fit: this skill does not say which motorcycles a part fits. Never state or guess fitment from a name; tell the user to check it with Harley-Davidson or a dealer.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its sizes or its delivery at the moment they ask. Scavio does not store Harley-Davidson data: each call fetches the public page at the moment the request asks for it, with no response cache. Harley-Davidson's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and product id; do not link to Harley-Davidson pages, and do not republish product text at length. No images are returned.
- Read-only: this skill never adds to a cart, reserves or buys anything.
- Never fabricate prices, product ids, sizes, unit counts or estimates. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a `country` other than `us`, `ca` or `de`, or a `language` the storefront does not have; a missing `query` or one over 100 characters; on search and category, a `sort` outside the 4 listed, a `page` outside 1-200, `filters` that are not an object of facet ids to a value or an array of values, or more than 6 filters or 10 values; on category, neither or both of `category` and `url`, a code not in the site's form, or a link that is not a category link of an offered storefront; on product, no `product_id` or `url`, an id not in the site's form, or a `product_id` and a `url` (or a link and `country` / `language`) naming different products or storefronts.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a product the storefront does not have, or a category without products there. Take product ids and category codes from a previous answer on the same storefront rather than guessing them.
- An empty list with a filter can mean the storefront does not use that filter id or value. Send both exactly as `facets` lists them on the same storefront.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=harley-davidson-api).
- `502` and `503` mean the store could not be read right now. They are not charged; a `503` carries `Retry-After`. Scavio already tries a failed attempt once more before answering a `502`.
- Allow a client timeout of 120 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.123.0
npm install scavio@0.124.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.harleydavidson.search({ query: "leather jacket" });
const { data: cat } = await scavio.harleydavidson.category({ category: "mens-motorcycle-gloves", sort: "price_asc", filters: { priceRange: "$50 - $100" } });
const { data: item } = await scavio.harleydavidson.product({ product_id: "98045-19VM" });
const { data: de } = await scavio.harleydavidson.product({ product_id: "97766-26VM", country: "de" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.harleydavidson.search(...)`, `category` and `product`, with the same parameter names as keyword arguments: `client.harleydavidson.search(query="leather jacket")`, `client.harleydavidson.category(category="mens-motorcycle-gloves", sort="price_asc")`, `client.harleydavidson.product(product_id="97766-26VM", country="de")`. Allow 120 s on every call.

## MCP

The Scavio MCP server exposes all 3 endpoints as tools: `search_harleydavidson`, `get_harleydavidson_category` and `get_harleydavidson_product`. Harley-Davidson is opt-in: add `harleydavidson` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.125.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,harleydavidson"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/harleydavidson-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=harley-davidson-api), [category](https://scavio.dev/docs/harleydavidson-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=harley-davidson-api), [product](https://scavio.dev/docs/harleydavidson-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=harley-davidson-api). Platform page: [scavio.dev/harleydavidson-api](https://scavio.dev/harleydavidson-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=harley-davidson-api).
