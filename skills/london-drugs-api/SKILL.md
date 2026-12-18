---
name: london-drugs-api
description: London Drugs API for London Drugs (londondrugs.com, the Canadian retail and drugstore chain; Canada only, London Drugs' English site, prices in Canadian dollars as shown on London Drugs, stores in British Columbia, Alberta, Saskatchewan and Manitoba) - products with the price, sale price and list price as shown on London Drugs, the sale label, availability, the online stock units the page gives, the most one order can hold, the ship to home and in-store pickup flags, badges and London Drugs' own rating and review count, one product's quantity price tiers, options and every variant's code, and the stores with their hours and published phone numbers (on 2026-12-18 the search "toothpaste" showed 142 results on 9 pages, its first page holding 16 products from $6.29 to $16.99 as shown, one of them with 1,008 units in online stock and a rating of 4.2137 from 11,328 reviews; the Headphones category narrowed to two brands and sorted by price low to high held 4 products, each with a sale price and a list price as shown; a pair of open-box headphones read a sale price of $229.99 labelled As Advertised and a list price of $469.99; a point in downtown Vancouver answered 31 stores by distance, the nearest 0.189 km away). Search by words or a category, with London Drugs' filters (brand, department, colour, scent, a price range in Canadian dollars, Proudly Canadian and the other facets the page shows) and its 6 sorts (recommended, price low to high or high to low, highest rated, name A-Z or Z-A), 16, 32 or 48 results a page up to page 250, with the total, the page count, the facets with their counts and a category's sub-categories; one product in full by product code or link with UPC, model, prices, quantity price tiers with end dates where given, online stock units, the ship to home, in-store pickup, same-day delivery and special order flags, options with every variant's code, the selected variant, specifications, images, the category path and the protection plans offered; London Drugs' category menu (25 top categories, 901 in all) with the codes search takes; and the store directory (78 stores), one province, or the stores near a point by distance with weekly hours, store, post office and insurance hours as shown, services, published department phones and the same-day delivery flag. 4 endpoints, 1 credit each; usually 2 to 20 s, allow 90 s. Ratings and review counts are London Drugs' own; review text and reviewer details are never returned. No stock at a given store, flyer, pharmacy services, accounts, ship or pickup filters, store search by postal code or review text.
version: 1.0.0
tags: london-drugs, london-drugs-api, londondrugs, londondrugs-com, london-drugs-search, london-drugs-products, london-drugs-product-data, london-drugs-prices, london-drugs-sale-prices, london-drugs-online-stock, london-drugs-categories, london-drugs-stores, london-drugs-store-hours, london-drugs-store-locator, canada, canadian-retail, canadian-retailer, drugstore, drugstore-chain, british-columbia, alberta, saskatchewan, manitoba, vancouver, product-search, product-data, sale-prices, online-stock, upc, store-locator, store-hours, cad, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 90
    throttle: 1
    homepage: https://scavio.dev/londondrugs-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=london-drugs-api

---

# London Drugs API - Canada Product Search, Prices, Online Stock, Stores

Read London Drugs (londondrugs.com), the Canadian retail and drugstore chain with stores in British Columbia, Alberta, Saskatchewan and Manitoba. Search products by words or by category with London Drugs' filters and sorts, read one product in full with its prices, quantity price tiers, online stock units, options and every variant's code, list London Drugs' category menu with its codes, and find stores, the whole directory, one province or the stores near a point with their hours and published phones. All 4 endpoints return structured JSON and cost 1 credit each.

**One site, prices in Canadian dollars.** Every answer is London Drugs' English site, prices in Canadian dollars as shown on London Drugs. There is no `country`, `currency` or `language` parameter; other countries are not served.

London Drugs is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by London Drugs; Scavio fetches the public page on request.

**The job this skill is for: what London Drugs lists for a search or a category, at what price as shown on London Drugs, whether it shows the item as available with how many units in online stock, how it can be had (ship to home, in-store pickup, same-day delivery), and which London Drugs stores are near a place with their hours.** Search rows carry `product_code`, `name`, `brand`, `price`, `sale_price`, `list_price`, `price_range`, `available`, `online_stock_units`, `max_order_quantity`, `ship_to_home`, `in_store_pickup`, the options with every variant's code, `badges`, `proudly_canadian`, `rating` and `review_count`, with the total, the page count, the facets and, on a category, its sub-categories. The product adds the UPC, model, sale label, quantity price tiers, the same-day delivery and special order flags, the selected variant, the description, the specifications, the images, the category path and the protection plans offered. Stores carry the store code, name, address, postal code and phone, and near a point the distance, weekly hours, store, post office and insurance hours as shown, services, department phones and the same-day delivery flag.

**Data rules are built in.** Ratings and review counts are London Drugs' own figures on its page; review text and reviewer details are never returned. Store phones are the stores' published business numbers. Product names and descriptions come back as London Drugs gives them.

Eight limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty answer are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 20 s; allow 90 s.** Set a client timeout of 90 s on every call, or slower calls will be cut off before they answer.
- **Prices as shown.** `price` is the item's price, `sale_price` is set while London Drugs shows a sale price (with its `sale_label` on `/product`, e.g. As Advertised) and `list_price` is the regular price the page gives. Report a sale as the sale price and the list price as shown, side by side. Savings are never computed.
- **Online stock, not store stock.** `online_stock_units` is the online stock count the page gives, set where the page carries it; `available` is the page's own availability flag. On an item with options (an M code) both are null on search until a variant is chosen: send a variant's L code to `/product`. Whether a given store has an item is not part of any answer.
- **Words or a category, not both.** Search takes `query` or `category`. London Drugs shows a category page for many words (e.g. headphones): the answer then says so (`redirected` true, `page_type` "category" and a note) and carries that category's products, with the filters and sort sent applied there.
- **16, 32 or 48 a page, up to page 250.** `total` and `page_count` are as the page shows them. `page` runs from 1 to 250 and `page_size` is 16 (default), 32 or 48; anything else is a refused `400`, and a page past `page_count` is an empty list with a note.
- **Facets differ by page.** The filters a search takes are the ids and values its `facets` list (brand, department, colour, scent, price ranges, Proudly Canadian and other attributes, depending on the page). Send them back in `filters`, brands also as `brand`.
- **Stores in four provinces.** The directory lists every store (78 on 2026-12-18) or one province's (`bc`, `ab`, `sk`, `mb`) with code, name, link, address and phone. Hours, services and department phones come with the stores near a `latitude` and `longitude`; there is no store search by postal code.

Not available: stock at a given store, the flyer, pharmacy services, accounts, the ship and pickup filters (they depend on the visitor's own store), store search by postal code, review text, search suggestions, signing in and ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `canadian-tire-api` for Canadian Tire, `best-buy-product-data` for Best Buy Canada, `loblaws-grocery-prices-api` for PC Express (Superstore, No Frills, Loblaws, Maxi), and `walgreens-product-data` and `cvs-product-data` for the US drugstores.

## When to trigger

Use this skill when the user asks to:
- Search London Drugs by words (toothpaste, headphones, shampoo), or list one London Drugs category by its code or link
- Narrow a search by brand, department, colour, scent, a price range in Canadian dollars, Proudly Canadian or another filter the page shows
- Order the results by price low to high or high to low, highest rated, or name A-Z or Z-A
- Read one London Drugs product in full by product code or link: its prices as shown with the sale label, quantity price tiers, availability, online stock units, the most one order can hold, the ship to home, in-store pickup and same-day delivery flags, options and variants, UPC, model, specifications, the category path and the protection plans offered
- See London Drugs' category menu with its codes
- Find London Drugs stores: the whole directory, one province, or the stores near a point with their distance, hours, services and published phones

Do not use it to place orders, sign in, check stock at a given store, read the flyer or read review text. None of that is possible through this API. Product names, descriptions and specifications are London Drugs' own words as shown, never a check of a product.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=london-drugs-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=london-drugs-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every London Drugs call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every endpoint: usually 2 to 20 s; allow 90 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/londondrugs/search` | Products for the words typed or the category chosen, with the filters and sort asked: 16, 32 or 48 results a page, each with its product code, name, brand, image, price, sale price and list price as shown, the price range across its options where given, availability, online stock units where the page gives them, the most one order can hold, the ship to home and in-store pickup flags, options with every variant's code, badges, the Proudly Canadian flag, rating and review count, plus the total and page count as shown, the facets with their counts, the filters applied and, on a category, its sub-categories with their codes and counts | 1 |
| `POST /api/v1/londondrugs/product` | One product by product code or link: name, brand, UPC, model, price, sale price and list price as shown with the sale label, the price range across options, the quantity price tiers with their end dates where given, availability, online stock units, the most one order can hold, the ship to home, in-store pickup, in-store pickup only, same-day delivery and special order flags, badges, rating and review count, description, specifications, images, the category and its path, the options with every variant's code, the selected variant with its own UPC, prices and stock, and the protection plans offered with their prices | 1 |
| `POST /api/v1/londondrugs/categories` | London Drugs' category menu as the site shows it: the 25 top categories and up to four levels below them, 901 in all on 2026-12-18, each with its code, name, link and sub-categories, the codes search takes as `category` | 1 |
| `POST /api/v1/londondrugs/stores` | The store directory (every store or one province's) with store code, name, link, address, city, province, postal code and phone; or, for a latitude and longitude, the stores near that point as London Drugs' store locator lists them, by distance, with weekly hours, store, post office and insurance hours as shown, services, department phones, fulfilment types and the same-day delivery flag | 1 |

## Workflow

1. **Search.** `/search` with `query`, or `/categories` first and `/search` with a `category` code. Check `redirected`: when true the words landed on a category page and the rows are that category's products.
2. **Narrow.** Read `facets` for the filter ids and values with their counts, and `category.subcategories` for the codes of the levels below. Send them back as `filters` (brands also as `brand`) or as `category`, add a `sort`, and raise `page` while `has_more` is true.
3. **Read one product.** `/product` with a row's `product_code` (or its `url`). For an item with options, send a variant's L code from `variants` to get that variant's price, availability and online stock units.
4. **Find a store.** `/stores` with a `latitude` and `longitude` for the stores near a point with their hours, services and phones, or a `province` for that province's directory.
5. **Answer.** Quote prices "as shown on London Drugs" in Canadian dollars with the sale label and the `fetched_at` time, stock as "online stock as shown", and stores by name and store code.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | The words typed into London Drugs' search box, up to 100 characters with at least one letter or digit, e.g. `toothpaste`. Send `query` or `category`, not both. Many words land on a category page: the answer then says so (`redirected` true) and carries that category |
| `category` | A category code from `/categories` or a search answer's `category.subcategories`, 1 to 6 digits, e.g. `451` (Headphones) or `855` (Shampoo); or a category link from londondrugs.com, e.g. `https://www.londondrugs.com/category/headphones/c/451` |
| `brand` | One brand or a list (any of them), as the `brand` facet lists them, e.g. `apple` or `["audio technica", "beats"]` |
| `filters` | Facet filters: a facet id to one value or a list (any of them), with the ids and values `facets` lists, e.g. `{"department": "noise_cancelling"}` or `{"colour": "black"}`, or `{"price": "[20 TO 50]"}` for a price range as the facet lists it. Several facets narrow together; up to 10 facets of up to 20 values |
| `min_price`, `max_price` | A price range in Canadian dollars with up to 2 decimals (London Drugs' price filter, any range); `min_price` not above `max_price`, `max_price` above 0. Not sent together with `filters.price` |
| `proudly_canadian` | `true` for London Drugs' Proudly Canadian filter (Canadian Made, Canadian Designed and Product of Canada items) |
| `sort` | `recommended` (the default, London Drugs' own order), `price_low_to_high`, `price_high_to_low`, `highest_rated` (London Drugs' Highest Rated order), `name_a_z` or `name_z_a` (by product name) |
| `page` | Page number, 1-250 (default 1) |
| `page_size` | Results per page: 16 (the default, as London Drugs shows them), 32 or 48 |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `product_code` | `items[].product_code` of a search: an L or M followed by 7 digits, e.g. `M0011787` or `L2677794`. M codes are items with options such as a colour or flavour; L codes are one item or one variant. Send `product_code` or `url`, not both |
| `url` | Or a product link from londondrugs.com as `items[].url` gives it, e.g. `https://www.londondrugs.com/products/jbl-endurance-peak-3-true-wireless-earbuds/p/M0011787` |

### Categories (`/categories`)

Takes no input: send an empty JSON body `{}`.

### Stores (`/stores`)

| Parameter | Description |
|---|---|
| `latitude`, `longitude` | A point in Canada, sent together, e.g. `49.2827` and `-123.1207` (downtown Vancouver): the stores near it by distance, with hours, services and department phones |
| `province` | Without a point: the store directory for one province, `bc`, `ab`, `sk` or `mb` (or the province name). Send `province` or a point, not both |

Send nothing (`{}`) for every store in the directory. Send codes as strings, prices as numbers, `proudly_canadian` as `true` or `false` and `page` as a whole number.

## Examples

Captured on 2026-12-18 on londondrugs.com (Canadian dollars). Some rows and some fields are left out.

### Search

`/search` with `{"query": "toothpaste"}`: `page_type` "search", `redirected` false, `total` 142 and `page_count` 9 as the page shows them, `count` 16 and `has_more` true, from $6.29 to $16.99 as shown on London Drugs, 8 rows with `online_stock_units` and 6 items with options. Two rows, abridged (`url`, `image` and `specifications` left out, and 3 of the second row's 5 variants), as shown on London Drugs:

```json
[
  {
    "product_code": "L6634596",
    "name": "Sensodyne Toothpaste - Deep Clean - 100ml",
    "brand": "SENSODYNE",
    "price": 6.29,
    "sale_price": null,
    "list_price": 6.29,
    "price_range": null,
    "available": true,
    "online_stock_units": 1008,
    "max_order_quantity": 6,
    "ship_to_home": true,
    "in_store_pickup": true,
    "has_options": false,
    "options": [],
    "variants": [],
    "badges": [],
    "proudly_canadian": null,
    "rating": 4.2137,
    "review_count": 11328
  },
  {
    "product_code": "M0013470",
    "name": "The Green Beaver 100% Natural Toothpaste",
    "brand": "GREEN BEAVER",
    "price": 7.49,
    "sale_price": null,
    "list_price": 7.49,
    "price_range": null,
    "available": null,
    "online_stock_units": null,
    "max_order_quantity": null,
    "ship_to_home": true,
    "in_store_pickup": true,
    "has_options": true,
    "options": [
      { "name": "Variant Flavor", "values": ["Green Apple", "Zesty Orange", "Frosty Mint", "Natural Spearmint", "Star Anise"] }
    ],
    "variants": [
      { "product_code": "L8983942", "options": [{ "name": "Variant Flavor", "value": "Zesty Orange" }] },
      { "product_code": "L8983959", "options": [{ "name": "Variant Flavor", "value": "Green Apple" }] }
    ],
    "badges": [],
    "proudly_canadian": null,
    "rating": null,
    "review_count": null
  }
]
```

Report the first one as "Sensodyne Toothpaste - Deep Clean - 100ml at $6.29 as shown on London Drugs, available with 1,008 units in online stock as shown, at most 6 per order, ship to home and in-store pickup, rated 4.2137 from 11,328 reviews (London Drugs' own figures)". The second is an item with 5 flavours: its `available` and `online_stock_units` are null until a variant is chosen, so send a variant's L code (e.g. `L8983942`, Zesty Orange) to `/product` for that flavour's stock.

The same answer carried the facets, abridged (the department facet and most brand values left out):

```json
[
  { "id": "proudly_canadian", "name": "Proudly Canadian", "type": "values", "values": [
    { "name": "Canadian Made", "value": "1", "count": 3 },
    { "name": "Product of Canada", "value": "4", "count": 1 }
  ] },
  { "id": "brand", "name": "Brand", "type": "values", "values": [
    { "name": "colgate", "value": "colgate", "count": 25 },
    { "name": "crest", "value": "crest", "count": 36 },
    { "name": "sensodyne", "value": "sensodyne", "count": 37 }
  ] },
  { "id": "price", "name": "Price", "type": "range", "values": [
    { "name": "20 and Under", "value": "[* TO 20]", "count": 140 },
    { "name": "20 to 50", "value": "[20 TO 50]", "count": 2 }
  ] },
  { "id": "productIsVegan", "name": "Product is Vegan", "type": "values", "values": [
    { "name": "Vegan", "value": "1", "count": 4 }
  ] }
]
```

Send `"brand": "crest"`, `"proudly_canadian": true`, `"filters": {"price": "[20 TO 50]"}` or `"filters": {"productIsVegan": "1"}` to narrow the same search.

### A category with brands and a sort

`/search` with `{"category": "451", "brand": ["audio technica", "beats"], "sort": "price_low_to_high"}` (Headphones, two brands, lowest price first): `page_type` "category", `total` 4 on 1 page, `has_more` false, `applied_filters` `[{"id": "brand", "value": "audio technica"}, {"id": "brand", "value": "beats"}]`, every row with a sale price and a list price as shown. The category and two rows, abridged (4 of the 8 sub-categories, `url`, `image`, `specifications`, `variants`, the ship to home and in-store pickup flags and the empty fields left out):

```json
{
  "category": {
    "code": "451",
    "name": "Headphones",
    "subcategories": [
      { "code": "452", "name": "True Wireless Earbuds", "count": 1 },
      { "code": "453", "name": "Wireless Headphones", "count": 1 },
      { "code": "454", "name": "Noise Cancelling Headphones", "count": 1 },
      { "code": "456", "name": "Airpod Cases", "count": null }
    ]
  },
  "items": [
    {
      "product_code": "M0012809",
      "name": "Audio-Technica Wired Headset",
      "brand": "AUDIO TECHNICA",
      "price": 169.99,
      "sale_price": 99.99,
      "list_price": 169.99,
      "available": null,
      "max_order_quantity": 6,
      "has_options": true,
      "options": [{ "name": "Variant Color", "values": ["BLACK", "White"] }]
    },
    {
      "product_code": "L2677802",
      "name": "Beats Solo 4 Bluetooth Headphones - Matte Black - MUW23LL/A",
      "brand": "BEATS",
      "price": 279.99,
      "sale_price": 149.99,
      "list_price": 279.99,
      "available": false,
      "max_order_quantity": 2,
      "has_options": false,
      "rating": 4.9,
      "review_count": 10
    }
  ]
}
```

Report the second one as "Beats Solo 4 Bluetooth Headphones in Matte Black at a sale price of $149.99 with a list price of $279.99, as shown on London Drugs; shown as not available online; rated 4.9 from 10 reviews". Quote both prices as shown; never work out the difference. A sub-category's `count` is null where the page shows none. Send `"452"` as `category` for True Wireless Earbuds.

### Product

`/product` with `{"product_code": "M0011787"}`, an item with two colour variants. Abridged (`url`, `images`, `description`, `price_range`, `proudly_canadian`, the category path links, the variant's `price_tiers` and `image`, and `notes` left out), as shown on London Drugs:

```json
{
  "requested": "M0011787",
  "product_code": "M0011787",
  "name": "JBL Endurance Peak 3 True Wireless Earbuds",
  "brand": null,
  "upc": null,
  "model": null,
  "price": 149.99,
  "sale_price": null,
  "list_price": 149.99,
  "sale_label": null,
  "price_tiers": [
    { "min_quantity": 1, "max_quantity": null, "price": 149.99, "sale_price": null, "sale_ends_at": null }
  ],
  "available": true,
  "online_stock_units": 1,
  "max_order_quantity": 2,
  "ship_to_home": true,
  "in_store_pickup": true,
  "in_store_pickup_only": false,
  "same_day_delivery": null,
  "special_order": false,
  "badges": [],
  "rating": 3.6067,
  "review_count": 89,
  "specifications": [
    { "name": "Device Type", "value": "In-Ear" },
    { "name": "Model", "value": "JBLENDURPEAK3BLKAM" }
  ],
  "category": { "code": "452", "name": "True Wireless Earbuds" },
  "category_path": [
    { "code": "430", "name": "Electronics" },
    { "code": "447", "name": "Portable Audio" },
    { "code": "451", "name": "Headphones" },
    { "code": "452", "name": "True Wireless Earbuds" }
  ],
  "options": [{ "name": "Variant Color", "values": ["BLACK", "White"] }],
  "variants": [
    { "product_code": "L2310834", "options": [{ "name": "Variant Color", "value": "BLACK" }] },
    { "product_code": "L2450820", "options": [{ "name": "Variant Color", "value": "White" }] }
  ],
  "selected_variant": {
    "product_code": "L2310834",
    "name": "JBL ENDURANCE PEAK 3 TWS HP JBLENDURPEA",
    "upc": "050036390095",
    "model": "JBLENDURPEAK3BLKAM",
    "options": [{ "name": "Variant Color", "value": "BLACK" }],
    "price": 149.99,
    "sale_price": null,
    "list_price": 149.99,
    "available": true,
    "online_stock_units": 1,
    "max_order_quantity": 2
  },
  "protection_plans": [
    { "name": "2 Year Replacement Option", "product_code": "L1521058", "price": 24.99 }
  ]
}
```

Report it as "JBL Endurance Peak 3 True Wireless Earbuds (Electronics > Portable Audio > Headphones > True Wireless Earbuds) at $149.99 as shown on London Drugs for the black variant the page shows (L2310834, UPC 050036390095), available with 1 unit in online stock as shown, at most 2 per order, ship to home and in-store pickup; also in White (L2450820); rated 3.6067 from 89 reviews; a 2 Year Replacement Option offered at $24.99". On an item with options the top-level price and stock follow `selected_variant`, and `upc` and `model` sit on the variant.

A product on sale reads differently. `/product` with `{"product_code": "L2677794"}`, a pair of open-box headphones, came back with `badges` ["Open Box"], `available` false, `max_order_quantity` 2, `same_day_delivery` true, a rating of 4.7778 from 18 reviews and these prices:

```json
{
  "name": "Beats Studio Pro Bluetooth Headphones - Black - MQTP3LL/A - Open Box or Display Models Only",
  "price": 469.99,
  "sale_price": 229.99,
  "list_price": 469.99,
  "sale_label": "As Advertised",
  "price_tiers": [
    { "min_quantity": 1, "max_quantity": null, "price": 469.99, "sale_price": 229.99, "sale_ends_at": null }
  ]
}
```

Report it as "open-box Beats Studio Pro headphones at a sale price of $229.99 (As Advertised) with a list price of $469.99, as shown on London Drugs; shown as not available online". Quote the sale end date only where `sale_ends_at` gives one.

A product London Drugs does not have is a charged `404`.

### Categories

`/categories` with `{}`: `top_level` 25, `count` 901. The Electronics branch, abridged (`url` and most branches left out):

```json
{
  "code": "430",
  "name": "Electronics",
  "children": [
    { "code": "436", "name": "Televisions", "children": [] },
    {
      "code": "447",
      "name": "Portable Audio",
      "children": [
        { "code": "449", "name": "Portable Bluetooth Speakers", "children": [] },
        {
          "code": "451",
          "name": "Headphones",
          "children": [
            { "code": "452", "name": "True Wireless Earbuds", "children": [] },
            { "code": "453", "name": "Wireless Headphones", "children": [] }
          ]
        }
      ]
    }
  ]
}
```

Send any `code` to `/search` as `category`.

### Stores

`/stores` with `{"latitude": 49.2827, "longitude": -123.1207}` (downtown Vancouver): `count` 31, by distance, from 0.189 km to 39.032 km. The nearest store, abridged (`url`, `address_2`, the store's own coordinates, the weekly `hours` from Wednesday on, some services and some department phones left out):

```json
{
  "store_code": "002",
  "name": "Granville & Georgia",
  "address": "710 Granville Street",
  "city": "Vancouver",
  "province": "British Columbia",
  "postal_code": "V6Z 1E4",
  "phone": "(604) 448-4802",
  "distance_km": 0.189,
  "hours": [
    { "day": "monday", "opens": "08:00", "closes": "22:00", "closed": false },
    { "day": "tuesday", "opens": "08:00", "closes": "22:00", "closed": false }
  ],
  "store_hours": [
    { "days": "Mon-Fri", "opens": "8:00 AM", "closes": "10:00 PM" },
    { "days": "Sat", "opens": "9:00 AM", "closes": "10:00 PM" },
    { "days": "Sunday & Holidays", "opens": "10:00 AM", "closes": "8:00 PM" }
  ],
  "post_office_hours": [
    { "days": "Mon-Fri", "opens": "8:00 AM", "closes": "9:00 PM" },
    { "days": "Sat-Sun", "opens": "10:00 AM", "closes": "6:30 PM" },
    { "days": "Holidays", "opens": "12:00 PM", "closes": "4:00 PM" }
  ],
  "insurance_hours": [
    { "days": "Mon-Fri", "opens": "9:00 AM", "closes": "9:00 PM" },
    { "days": "Sat", "opens": "9:30 AM", "closes": "6:00 PM" },
    { "days": "Sunday & Holidays", "opens": "10:00 AM", "closes": "6:00 PM" }
  ],
  "services": ["Electronics", "Cameras", "Canada Post", "Computers", "PhotoLab"],
  "phones": [
    { "department": "General Inquiries", "phone": "(604) 448-4802" },
    { "department": "PhotoLab", "phone": "(604) 685-2358" },
    { "department": "Canada Post", "phone": "(604) 685-5276" }
  ],
  "fulfilment": ["In Store Pickup", "Direct Ship"],
  "same_day_delivery": true
}
```

Report it as "London Drugs Granville & Georgia (store 002), 710 Granville Street, Vancouver, 0.189 km from the point, open Mon-Fri 8:00 AM to 10:00 PM, Sat 9:00 AM to 10:00 PM, Sunday and holidays 10:00 AM to 8:00 PM as shown, with Canada Post among its services and same-day delivery, phone (604) 448-4802". Of the 31 stores, 17 listed post office hours, 19 insurance hours and 30 same-day delivery. With no point, `/stores` lists the 78-store directory with each store's link, and `{"province": "ab"}` lists the Alberta stores alone.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from the Scavio dashboard (API Keys). Load it from your environment or
# secret store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def londondrugs(endpoint, body):
    # Usually 2 to 20 s; allow 90 s
    r = requests.post(f"{BASE}/api/v1/londondrugs/{endpoint}", headers=HEADERS, json=body, timeout=90)
    if r.status_code in (502, 503):
        # not charged: try once more after a few seconds, then tell the user
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()["data"]

# 1. Search by words (1 credit)
res = londondrugs("search", {"query": "toothpaste"})
print(res["total"], res["page_count"], res["count"], res["has_more"], res["redirected"])
for i in res["items"]:
    print(i["product_code"], i["price"], i["sale_price"], i["list_price"], i["available"], i["online_stock_units"])
print([(f["id"], [v["value"] for v in f["values"]][:3]) for f in res["facets"]])

# 2. One category, two brands, lowest price first (1 credit)
cat = londondrugs("search", {"category": "451", "brand": ["audio technica", "beats"], "sort": "price_low_to_high"})
print(cat["category"]["name"], [(c["code"], c["name"], c["count"]) for c in cat["category"]["subcategories"]])
print([(i["product_code"], i["sale_price"], i["list_price"]) for i in cat["items"]])

# 3. One product with its variants (1 credit)
item = londondrugs("product", {"product_code": "M0011787"})
print(item["price"], item["available"], item["online_stock_units"], item["max_order_quantity"])
print([v["product_code"] for v in item["variants"]], item["selected_variant"]["product_code"])

# 4. The category menu (1 credit)
menu = londondrugs("categories", {})
print(menu["top_level"], menu["count"], [(c["code"], c["name"]) for c in menu["categories"]][:5])

# 5. Stores near a point in downtown Vancouver (1 credit)
near = londondrugs("stores", {"latitude": 49.2827, "longitude": -123.1207})
for s in near["stores"][:3]:
    print(s["store_code"], s["name"], s["distance_km"], s["store_hours"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `site` ("londondrugs.com"), `country` ("ca"), `language` ("en"), `currency` ("CAD") and `notes` that restate the limits.

- **search** - `query`, `category_code`, `filters`, `price_filter`, `sort`, `page`, `page_size`, `page_type`, `redirected`, `category` {`code`, `name`, `url`, `subcategories` [{`code`, `name`, `count`}]}, `total`, `page_count`, `has_more`, `url`, `count`, `items` [product row], `facets` [{`id`, `name`, `type`, `values` [{`name`, `value`, `count`}]}], `applied_filters` [{`id`, `value`}], `notes`.
- **product row** - `product_code`, `url`, `name`, `brand`, `image`, `price`, `sale_price`, `list_price`, `price_range` {`lower`, `upper`}, `available`, `online_stock_units`, `max_order_quantity`, `ship_to_home`, `in_store_pickup`, `has_options`, `options` [{`name`, `values`}], `variants` [{`product_code`, `options` [{`name`, `value`}]}], `badges`, `proudly_canadian`, `rating`, `review_count`, `specifications` [{`name`, `value`}].
- **product** - `requested`, `product_code`, `url`, `name`, `brand`, `upc`, `model`, `price`, `sale_price`, `list_price`, `sale_label`, `price_range`, `price_tiers` [{`min_quantity`, `max_quantity`, `price`, `sale_price`, `sale_ends_at`}], `available`, `online_stock_units`, `max_order_quantity`, `ship_to_home`, `in_store_pickup`, `in_store_pickup_only`, `same_day_delivery`, `special_order`, `badges`, `proudly_canadian`, `rating`, `review_count`, `description`, `specifications` [{`name`, `value`}], `images`, `category` {`code`, `name`}, `category_path` [{`code`, `name`, `url`}], `options` [{`name`, `values`}], `variants` [{`product_code`, `options`}], `selected_variant` {`product_code`, `name`, `upc`, `model`, `options`, `price`, `sale_price`, `list_price`, `price_tiers`, `available`, `online_stock_units`, `max_order_quantity`, `image`}, `protection_plans` [{`name`, `product_code`, `price`}], `notes`.
- **categories** - `count`, `top_level`, `categories` [{`code`, `name`, `url`, `children` [the same shape]}], `notes`.
- **stores** - `latitude`, `longitude`, `province`, `count`, `stores` [{`store_code`, `name`, `url`, `address`, `address_2`, `city`, `province`, `postal_code`, `phone`, `latitude`, `longitude`, `distance_km`, `hours` [{`day`, `opens`, `closes`, `closed`}], `store_hours` [{`days`, `opens`, `closes`}], `post_office_hours`, `insurance_hours`, `services`, `phones` [{`department`, `phone`}], `fulfilment`, `same_day_delivery`}], `notes`.

Prices are numbers in Canadian dollars. Search rows come in the order London Drugs shows them. Product codes are strings: an L or M followed by 7 digits; an M code is an item with options, listed with every variant's L code. `price_range` (each end with its own `price`, `sale_price` and `list_price`) is the lowest and highest price across an item's options where the page gives one. `price_tiers` are the quantity prices the page lists, `max_quantity` null on the last band, `sale_ends_at` where the page gives an end date. `max_order_quantity` is the most London Drugs lets one order hold. `ship_to_home`, `in_store_pickup`, `in_store_pickup_only`, `same_day_delivery` and `special_order` are London Drugs' own flags for the item, null where the page gives none. On `/product`, `requested` is the code sent and `product_code` the item the page shows: a variant's L code returns its M item with that variant as `selected_variant`, and the top-level price and stock follow the selected variant. `badges` are the site's own flags shown on the product (e.g. Open Box). `facets` and their `count` values are London Drugs' own and differ by page; `price_filter` echoes the price range sent. On `/stores` near a point, `distance_km` is the distance London Drugs gives, `hours` are the weekly opening times on a 24-hour clock in local time, and `store_hours`, `post_office_hours` and `insurance_hours` are the opening hours as the store page shows them (empty where the store shows none); the directory fills the code, name, link, address, city, province, postal code and phone and leaves the rest null.

## Guardrails

- Name the site on first mention as "London Drugs (londondrugs.com)" and give every price in Canadian dollars "as shown on London Drugs" with its sale label where there is one and the `fetched_at` time. Never call this an official London Drugs API, and never suggest that London Drugs is involved: Scavio is not affiliated with, endorsed by or sponsored by London Drugs.
- Prices: quote `price`, `sale_price` and `list_price` as shown, side by side. Never compute a saving, a percentage or a difference, and never call a price the lowest or a deal of your own. A sale end date is quoted only where `sale_ends_at` gives one.
- Stock: quote `online_stock_units` and `available` as London Drugs' online stock as shown at the moment of the call. Never present them as stock at a given store, and never promise that an item can be had at a store or by a date.
- Products: quote names, descriptions and specifications as London Drugs gives them, as London Drugs' own words. Never add a claim of your own about what a product does, never recommend a product for a condition or a symptom, and never vouch for a product or its maker.
- Ratings: `rating` and `review_count` are London Drugs' own figures. Review text and reviewer details are never returned, so never quote or invent a review.
- Stores: name a store by its name and `store_code`, with its address, hours, services and published phones as shown. Quote only the hours the answer carries.
- Use: keep every use descriptive - answering the user's own question about what London Drugs lists, at what price, with what online stock, or which stores are near, at the moment they ask. One question needs one or a few calls. Do not call on a schedule, do not repeat a call to watch a price or a stock figure, and do not page through whole categories to copy the catalogue. Scavio does not store London Drugs data: each call fetches the public page at the moment the request asks for it, with no response cache. London Drugs' own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name and product code and to stores by name and store code; do not link to London Drugs pages, and do not republish photos, descriptions or listing text at length.
- Read-only: this skill never signs in, never orders and never contacts a store.
- Never fabricate prices, sale labels, tiers, stock figures, ratings, codes, store hours or phone numbers. Only return what the API returned.

## Failure handling

- `404` means not found, and it is charged: a product London Drugs does not have ("London Drugs has no product ... now (it may have been removed)."), a category code it does not have ("London Drugs has no category ... now."), a search London Drugs shows no product page for ("London Drugs shows no product page for this search now."), or no category menu, store list or store directory to read ("London Drugs shows no category menu now.", "London Drugs shows no store list for this point now.", "London Drugs shows no store directory now."). Take codes from earlier answers rather than guessing them.
- An empty answer is charged too: a search with no products ("London Drugs lists no products for this search."), a search page past `page_count` ("London Drugs shows ... pages for this search; page ... has no results.") or a point with no store near it ("London Drugs lists no store near this point (its stores are in British Columbia, Alberta, Saskatchewan and Manitoba)."). `notes` says which.
- `502` means the page could not be read right now ("London Drugs is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds, then tell the user.
- `503` means requests are busy right now ("London Drugs is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Wait for `Retry-After` and try once more.
- `400` means a missing or invalid parameter, and it is not charged: on search, neither `query` nor `category` ("send query (the words typed into London Drugs' search box) or category."), both of them ("send query or category, not both: ..."), a `query` over 100 characters or without a letter or digit, a `category` that is not a code of 1 to 6 digits or a London Drugs category link, a `brand` or filter value that is not 1 to 100 characters or a list of more than 20, `filters` that is not an object, more than 10 facets, a filter key that is not a facet id ("... is not a facet id (use the ids facets lists, e.g. brand, department, colour)."), `filters.category` (send the code as `category`), a `filters.price` that is not one range as the facet lists it, a price with more than 2 decimals, `min_price` above `max_price`, a `max_price` of 0, `min_price` / `max_price` sent with `filters.price`, a `proudly_canadian` that is not true or false, a `sort` outside its list, a `page` outside 1-250 or a `page_size` other than 16, 32 or 48; on product, none or both of `product_code` and `url`, a `product_code` that is not a letter followed by 7 digits, or a link that is not a London Drugs product link; on stores, a `latitude` without a `longitude` or the reverse, a point outside Canada, a `province` other than bc, ab, sk or mb (or the province name), or a `province` sent with a point.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=london-drugs-api).
- Allow a client timeout of 90 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.130.0
npm install scavio@0.130.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; every London Drugs call usually takes 2 to 20 s, so allow 90 s
const scavio = new Scavio({ timeout: 90_000 });
const { data: res } = await scavio.londondrugs.search({ query: "toothpaste" });
const { data: cat } = await scavio.londondrugs.search({ category: "451", brand: ["audio technica", "beats"], sort: "price_low_to_high" });
const { data: item } = await scavio.londondrugs.product({ product_code: "M0011787" });
const { data: menu } = await scavio.londondrugs.categories();
const { data: near } = await scavio.londondrugs.stores({ latitude: 49.2827, longitude: -123.1207 });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=90)`) the same methods are `client.londondrugs.search(...)`, `product`, `categories` and `stores`. The words and the product code are the first positional value of `search` and `product`, and every other parameter a keyword argument with the same name: `client.londondrugs.search("toothpaste")`, `client.londondrugs.search(category="451", brand=["audio technica", "beats"], sort="price_low_to_high")`, `client.londondrugs.product("M0011787")` (or `product(url=...)`), `client.londondrugs.categories()`, `client.londondrugs.stores(latitude=49.2827, longitude=-123.1207)` and `client.londondrugs.stores(province="ab")`. Both SDKs also raise the request timeout to at least 90 s on every London Drugs call; a longer timeout is never lowered.

## MCP

The Scavio MCP server exposes all 4 endpoints as tools: `search_londondrugs`, `get_londondrugs_product`, `get_londondrugs_categories` and `get_londondrugs_stores`. London Drugs is opt-in: add `londondrugs` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 90 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.132.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,londondrugs"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/londondrugs-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=london-drugs-api), [product](https://scavio.dev/docs/londondrugs-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=london-drugs-api), [categories](https://scavio.dev/docs/londondrugs-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=london-drugs-api), [stores](https://scavio.dev/docs/londondrugs-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=london-drugs-api). Platform page: [scavio.dev/londondrugs-api](https://scavio.dev/londondrugs-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=london-drugs-api).
