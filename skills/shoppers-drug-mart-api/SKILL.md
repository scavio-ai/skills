---
name: shoppers-drug-mart-api
description: Shoppers Drug Mart API for Shoppers Drug Mart (shoppersdrugmart.ca, the Canadian retail and drugstore chain; Canada only, Shoppers Drug Mart's English site, prices in Canadian dollars as shown on Shoppers Drug Mart, with no store chosen) - products with the price as shown on Shoppers Drug Mart, the price as written (a range on items with several sizes), the was price only where the page shows one, the tax note, the offer label (e.g. Sale or Gift With Purchase), the PC Optimum text the item shows, badges, online availability and Shoppers Drug Mart's own rating and review count, and one product's regular and sale price as shown, online stock level, the most one order can hold and its PC Optimum base and bonus points (on 2026-12-18 the search "shampoo" showed 500 results, about the most Shoppers Drug Mart's search counts, its first page holding 36 products from $6.29 to $19.49 as shown, 5 of them with a Gift With Purchase offer; "sunscreen" narrowed to Neutrogena, in stock online and lowest price first showed 39 results; the Skin Care category with its PC Optimum Offer filter and highest price first held 58 products, each with its PC Optimum text, 5 of them 5000 bonus points; the CeraVe brand page held 67 products; a CeraVe Gentle Hydrating Conditioner read $14.99 plus tax as shown, an online stock level of 300, at most 6 per order and 210 PC Optimum base points). Search by words, or list one category, brand or curated list page by its code or link, with Shoppers Drug Mart's filters (brands, promotions such as Sale, Clearance, Gift with Purchase and PC Optimum Offer, price bands, curated sets such as Luxury or Thoughtful Choices, Shop Canadian, concern, skin and hair type, preferences, ratings, in stock) and its 5 sorts (relevance, price low to high or high to low, newest, top rated), 36 results a page up to page 200, with the result count as shown, the facets with their counts and, on a category, its breadcrumbs, parent and sub-categories; and one product in full by item code or link with UPC, prices, tax note, online availability and stock level, badges, PC Optimum points and offers with their dates as shown, rating, size, description, features, ingredients and images. 3 endpoints, 2 credits each. Usually 2 to 6 s; allow 90 s. Ratings and review counts are Shoppers Drug Mart's own; review text and reviewer details are never returned. No stores or store stock, flyer, search suggestions, review text, a product's category path or list of sizes, French site, PC Optimum accounts or anything behind sign-in.
version: 1.0.0
tags: shoppers-drug-mart, shoppers-drug-mart-api, shoppersdrugmart, shoppersdrugmart-ca, shoppers-drug-mart-search, shoppers-drug-mart-products, shoppers-drug-mart-product-data, shoppers-drug-mart-prices, shoppers-drug-mart-categories, shoppers-drug-mart-brands, shoppers-drug-mart-offers, pc-optimum, pc-optimum-points, pc-optimum-offers, gift-with-purchase, canada, canadian-retail, canadian-retailer, drugstore-chain, beauty, skin-care, hair-care, cosmetics, product-search, product-data, online-availability, upc, cad, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 90
    throttle: 1
    homepage: https://scavio.dev/shoppersdrugmart-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=shoppers-drug-mart-api

---

# Shoppers Drug Mart API - Canada Product Search, Prices, PC Optimum Offers

Read Shoppers Drug Mart (shoppersdrugmart.ca), the Canadian retail and drugstore chain. Search products by words, list one category, brand or curated list page with Shoppers Drug Mart's filters and sorts, and read one product in full with its prices, online availability, PC Optimum points and offers, rating, size, description, features and ingredients. All 3 endpoints return structured JSON and cost 2 credits each.

**One site, prices in Canadian dollars, no store chosen.** Every answer is Shoppers Drug Mart's English site, prices in Canadian dollars as shown on Shoppers Drug Mart with no store chosen. There is no `country`, `currency`, `language` or store parameter; the French site is not served.

Shoppers Drug Mart is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by Shoppers Drug Mart; Scavio fetches the public page on request.

**The job this skill is for: what Shoppers Drug Mart lists for a search, a category or a brand, at what price as shown on Shoppers Drug Mart, with which offer label and PC Optimum text, and whether it shows the item as available online.** Search and category rows carry `code`, `name`, `brand`, `price`, `price_text`, `was_price`, `valued_at_text`, `tax_note`, `deal`, `pc_optimum_offer`, `badge`, `in_stock_online`, `stock_text`, `has_variants`, `package_sizing`, `max_order_quantity`, `rating` and `review_count`, with the result line and result count as shown, the page count, the facets with their counts and, on a category, its breadcrumbs, parent and sub-categories. The product adds the UPC, the regular price, the sale price with its end date, the online stock level, the purchasable flag, badges, PC Optimum base and bonus points with the offers and their dates, size, description, features, ingredients and images.

**Data rules are built in.** Ratings and review counts are Shoppers Drug Mart's own figures on its page; review text and reviewer details are never returned. Prices, offers and online availability are Shoppers Drug Mart's own with no store chosen. Product names, descriptions, features and ingredients come back as Shoppers Drug Mart gives them.

Eight limits shape every answer, so say them plainly:
- **2 credits per call.** Every endpoint costs 2 credits. `credits_used` in the response is the truth. A not-found (`404`) and an empty answer are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 6 s; allow 90 s.** Set a client timeout of 90 s on every call, or slower calls will be cut off before they answer.
- **Prices as shown, with no store chosen.** `price` is the price shown and `price_text` the price as written: on an item with several sizes `price_text` can be a range (e.g. "$44 - $49"), and `price` is then null. `was_price` is the higher price the page shows beside it, set only where shown, and `valued_at_text` the set value the page writes on gift sets. On `/product`, `regular_price` is the regular price the page gives, and `sale_price` with `sale_ends_at` are set while a sale price is shown. Savings are never computed.
- **Offers and PC Optimum as written.** `deal` is the offer label shown on the item (`{"type": "gift_with_purchase", "text": "Gift With Purchase"}` or `{"type": "sale", "text": "Sale"}`) and `pc_optimum_offer` the PC Optimum text the item shows (a bonus points figure such as 5000 bonus points, or PC Optimum Offer). `/product` gives `pc_optimum` with the base and bonus points and the offers with their dates as shown.
- **Online availability, not store stock.** `in_stock_online` is false when the item shows as out of stock online, and `stock_badge` and `stock_text` are the page's own wording (e.g. Out of Stock Online). `/product` adds `online_stock_level` and `max_order_quantity`. Whether a store has an item is not part of any answer.
- **36 a page, up to page 200; about 500 results at most.** `total` is the result count the page shows. Shoppers Drug Mart's search counts about 500 results at most, so a total near 500 means at least that many, never every match. The search ranks every item by how well it matches, so the last results can match the words loosely. A page past the last is an empty list with a note.
- **Facets differ by page.** The filter codes and values a listing takes are the ones its `facets` list (brands, promotions, price bands, curated sets, Shop Canadian, concern, skin and hair type, preferences, ratings, in stock, depending on the page). Send them back in `filters`, brands also as `brand` and promotions as `deals`. A value the page does not show as applied comes back with a note, and the results may not be narrowed by it.
- **`code` is the product key.** `/product` takes a row's `code` (the item code, the UPC or EAN on most items). `product_code` is the code in the item's own link (BB_ and the item code, or an older code such as LR21): it is not an input.

Not available: stores and store stock, the flyer, search suggestions, review text, a product's category path and its list of sizes, the French site, PC Optimum accounts, signing in and ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `london-drugs-api` for London Drugs, `canadian-tire-api` for Canadian Tire, `sephora-product-data` for Sephora (its Canada store in CAD), and `walgreens-product-data` and `cvs-product-data` for the US drugstores. Compare prices only within one currency, each with its date.

## When to trigger

Use this skill when the user asks to:
- Search Shoppers Drug Mart by words (shampoo, sunscreen, conditioner)
- List one Shoppers Drug Mart category (e.g. Skin Care, 57129), brand page (e.g. CeraVe, CERAVE) or curated list by its code or link, with its breadcrumbs and sub-categories
- Narrow by brand, a promotion (Sale, Clearance, Gift with Purchase, Purchase with Purchase, PC Optimum Offer), a price band, Shop Canadian, in stock online or another facet the page shows
- Order the results by price low to high or high to low, newest or top rated
- Read one Shoppers Drug Mart product in full by item code or link: its prices as shown with the tax note, online availability and stock level, the most one order can hold, badges, PC Optimum points and offers, rating, size, description, features and ingredients

Do not use it to place orders, sign in, use a PC Optimum account, check stock at a given store, read the flyer or read review text. None of that is possible through this API. Product names, descriptions, features and ingredients are Shoppers Drug Mart's own words as shown, never a check of a product.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=shoppers-drug-mart-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=shoppers-drug-mart-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Shoppers Drug Mart call costs 2 credits, so 50 credits cover 25 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Response time on every endpoint: Usually 2 to 6 s; allow 90 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/shoppersdrugmart/search` | Products for the words typed, with the filters and sort asked: 36 results a page, each with its position, item code, name, brand, image, price, the price as written, the was price and the gift-set value as shown, the tax note, the offer label, the PC Optimum text, badge, online availability with the page's own stock wording, whether it comes in several sizes, unit, the most one order can hold, rating, review count and the sponsored flag, plus the result line and result count as shown, the page count, the facets with their counts and the filters the page shows as applied | 2 |
| `POST /api/v1/shoppersdrugmart/category` | The products of one category, brand or curated list page by its code or link, with the same filters, sorts, paging and rows as search, plus the page's name, breadcrumbs, parent and sub-categories with their codes | 2 |
| `POST /api/v1/shoppersdrugmart/product` | One product by item code or link: name, brand, item code and UPC, price, the price as written, regular price, was price, sale price with its end date as shown, tax note, online availability and online stock level, the purchasable flag, the most one order can hold, badges, PC Optimum base and bonus points with the offers and their dates as shown, rating, review count, size, description, features, ingredients and images | 2 |

## Workflow

1. **Search or open a page.** `/search` with `query`, or `/category` with a category id (e.g. `57129`, Skin Care), a brand code (e.g. `CERAVE`) or a link. On a search, check `redirect`: when it is set, the words opened one of Shoppers Drug Mart's own pages instead of a product list.
2. **Narrow.** Read `facets` for the filter codes and values with their counts, and on a category `subcategories` for the codes of the pages below. Send them back as `filters` (brands also as `brand`, promotions as `deals`) or a sub-category's `category` as `category`, add a `sort`, and raise `page` while `has_more` is true. Check `applied_filters`, `sort_applied` and `notes` before you quote a narrowed result.
3. **Read one product.** `/product` with a row's `code` (or its `url`) for the regular and sale price, the online stock level, the PC Optimum points and offers, the size, description, features and ingredients.
4. **Answer.** Quote prices "as shown on Shoppers Drug Mart" in Canadian dollars with the tax note and the `fetched_at` time, offer labels and PC Optimum text as written, and availability as "online availability as shown".

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | The words typed into Shoppers Drug Mart's search box, up to 100 characters with at least one letter or digit, e.g. `shampoo` or `sunscreen`. Required |
| `brand` | One brand or a list (any of them), with the codes the `brandName` facet lists, e.g. `SDM_NEUTROGENA` or `["SDM_DOVE", "SDM_GARNIER"]`. A comma is part of a code (e.g. `SDM_LA,ROCHE,POSAY`), never a separator |
| `deals` | Shoppers Drug Mart's Promotions filter, one or a list (any of them): `sale`, `clearance`, `gift_with_purchase`, `purchase_with_purchase`, `pc_optimum_offer` |
| `in_stock` | `true` for Shoppers Drug Mart's Show In Stock filter (items in stock online) |
| `filters` | Facet filters: a facet code to one value or a list (any of them), with the codes and values `facets` lists, e.g. `{"price": "under25"}`, `{"preferences": "SULFATE_FREE"}` or `{"shopByCollection": "Thoughtful Choices"}`; values with spaces may be sent as plain text. Several facets narrow together; up to 8 facets, and at most 20 filter values per request (`brand`, `deals`, `in_stock` and `filters` together) |
| `sort` | `relevance` (the default, Shoppers Drug Mart's own order), `price_low_to_high`, `price_high_to_low`, `newest` or `top_rated` |
| `page` | Page number, 1-200 (default 1); 36 results a page |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `category` | A category id of 3 to 8 digits, e.g. `57129` (Skin Care); a brand code, e.g. `CERAVE`; or a category, brand or curated list link from shoppersdrugmart.ca ending in `/c/<code>`, e.g. `https://www.shoppersdrugmart.ca/shop/categories/beauty/skin-care/c/57129`. A category answer's `subcategories[].category` or `url` and a product answer's `brand_url` work too. Required |
| `brand`, `deals`, `in_stock`, `filters`, `sort`, `page` | As on search |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `code` | `items[].code` of a search or category: the item code (the UPC or EAN on most items), 6 to 14 digits, e.g. `3606000638020`. Send `code` or `url`, not both |
| `url` | Or a product link from shoppersdrugmart.ca as `items[].url` gives it, e.g. `https://www.shoppersdrugmart.ca/cerave-gentle-hydrating-conditioner/p/BB_3606000638020?variantCode=3606000638020`. A link with an older code keeps its `?variantCode=` |

Send codes as strings, `in_stock` as `true` or `false` and `page` as a whole number; a category id may also be a number.

## Examples

Captured on 2026-12-18 on shoppersdrugmart.ca (Canadian dollars, no store chosen). Some rows and some fields are left out.

### Search

`/search` with `{"query": "shampoo"}`: `headline` "500 results for \"shampoo\"", `total` 500 (about the most Shoppers Drug Mart's search counts, so at least that many), `page_count` 14, `count` 36, `has_more` true and `sponsored_count` 0. The 36 rows ran from $6.29 to $19.49 as shown on Shoppers Drug Mart, 5 of them with a Gift With Purchase offer label and 1 shown as out of stock online. Three rows, abridged (`url` and `image` left out, and the second and third without their null fields, `unit`, `has_variants` and `sponsored`), as shown on Shoppers Drug Mart:

```json
[
  {
    "position": 1,
    "code": "079400516442",
    "product_code": "BB_079400516442",
    "name": "Intensive Repair Shampoo for damaged hair, with Liquid Bio-Protein Care 530 ML",
    "brand": "Dove",
    "price": 13.99,
    "price_text": "$13.99",
    "was_price": null,
    "valued_at_text": null,
    "tax_note": "Plus tax",
    "deal": null,
    "pc_optimum_offer": null,
    "badge": null,
    "in_stock_online": true,
    "stock_badge": null,
    "stock_text": null,
    "has_variants": false,
    "package_sizing": null,
    "unit": "pack of 1",
    "max_order_quantity": 6,
    "rating": 4.7,
    "review_count": 27,
    "sponsored": false
  },
  {
    "position": 10,
    "code": "603084491254",
    "product_code": "BB_603084491254",
    "name": "Fructis Sleek & Shine Fortifying Shampoo",
    "brand": "Garnier",
    "price": 6.29,
    "price_text": "$6.29",
    "tax_note": "Plus tax",
    "deal": { "type": "gift_with_purchase", "text": "Gift With Purchase" },
    "in_stock_online": true,
    "max_order_quantity": 6,
    "rating": 4.3,
    "review_count": 3201
  },
  {
    "position": 23,
    "code": "071249383612",
    "product_code": "BB_071249383612",
    "name": "Split End Shampoo Dream Lengths",
    "brand": "L'Oréal Paris",
    "price": 8.99,
    "price_text": "$8.99",
    "tax_note": "Plus tax",
    "in_stock_online": false,
    "stock_badge": "out-of-stock",
    "stock_text": "Out of Stock Online",
    "max_order_quantity": null,
    "rating": 4.4,
    "review_count": 321
  }
]
```

Report the first one as "Dove Intensive Repair Shampoo, 530 ML, at $13.99 plus tax as shown on Shoppers Drug Mart, available online, at most 6 per order, rated 4.7 from 27 reviews (Shoppers Drug Mart's own figures)". The second carries a Gift With Purchase offer label as shown; quote the label, never what the gift is worth. The third shows as out of stock online ("Out of Stock Online", as the page words it) with no order limit given.

The same answer carried 13 facets. Four of them, abridged (most values left out):

```json
[
  { "facet": "brandName", "name": "Brands", "multi_select": true, "values": [
    { "value": "SDM_CERAVE", "name": "CeraVe", "count": 5, "selected": false },
    { "value": "SDM_DOVE", "name": "Dove", "count": 65, "selected": false },
    { "value": "SDM_GARNIER", "name": "Garnier", "count": 64, "selected": false }
  ] },
  { "facet": "promotions", "name": "Promotions", "multi_select": true, "values": [
    { "value": "Gift with Purchase", "name": "Gift with Purchase", "count": 66, "selected": false },
    { "value": "PC Optimum Offer", "name": "PC Optimum Offer", "count": 4, "selected": false },
    { "value": "Clearance", "name": "Clearance", "count": 3, "selected": false },
    { "value": "Sale", "name": "Sale", "count": 3, "selected": false }
  ] },
  { "facet": "price", "name": "Price", "multi_select": true, "values": [
    { "value": "under25", "name": "Under $25", "count": 472, "selected": false },
    { "value": "$25-$50", "name": "$25 - $50", "count": 26, "selected": false },
    { "value": "$50-$100", "name": "$50 - $100", "count": 2, "selected": false }
  ] },
  { "facet": "preferences", "name": "Preferences", "multi_select": true, "values": [
    { "value": "SULFATE_FREE", "name": "Sulfate Free", "count": 12, "selected": false }
  ] }
]
```

Send `"brand": "SDM_DOVE"`, `"deals": "gift_with_purchase"`, `"filters": {"price": "under25"}` or `"filters": {"preferences": "SULFATE_FREE"}` to narrow the same search.

### A brand, in stock online and a sort

`/search` with `{"query": "sunscreen", "brand": "SDM_NEUTROGENA", "in_stock": true, "sort": "price_low_to_high"}`: `headline` "39 results for \"sunscreen\"", `total` 39, `page_count` 2, `count` 36, `has_more` true, `sort_applied` "price_low_to_high", and `filters` and `applied_filters` both `{"brandName": ["SDM_NEUTROGENA"], "showInStock": ["true"]}`. The rows ran from $5.39 to $30.29 as shown, every one with a Gift With Purchase offer label and 13 with the Prepared in Canada badge. 7 of the 36 were make-up removing wipes, 6 of them at the top: the search can match the words loosely, and lowest price first brought those rows up. Two rows, abridged (`url`, `image`, `has_variants`, `sponsored` and the null fields left out):

```json
[
  {
    "position": 1,
    "code": "062600101259",
    "product_code": "LD1395",
    "name": "All-in-One Make-Up Removing Cleansing Wipes, Plant Based and Compostable",
    "brand": "Neutrogena",
    "price": 5.39,
    "price_text": "$5.39",
    "tax_note": "Plus tax",
    "deal": { "type": "gift_with_purchase", "text": "Gift With Purchase" },
    "in_stock_online": true,
    "unit": "pack of 1",
    "max_order_quantity": 6,
    "rating": 4.6,
    "review_count": 31634
  },
  {
    "position": 7,
    "code": "062600338952",
    "product_code": "BB_062600338952",
    "name": "Sunscreen Lightweight dry-touch, SPF 45",
    "brand": "Neutrogena",
    "price": 20.99,
    "price_text": "$20.99",
    "tax_note": "Plus tax",
    "deal": { "type": "gift_with_purchase", "text": "Gift With Purchase" },
    "badge": "Prepared in Canada",
    "in_stock_online": true,
    "unit": "pack of 1",
    "max_order_quantity": 6,
    "rating": 4.5,
    "review_count": 5492
  }
]
```

Report the second one as "Neutrogena Sunscreen Lightweight dry-touch, SPF 45, at $20.99 plus tax as shown on Shoppers Drug Mart, with a Gift With Purchase offer label and the Prepared in Canada badge as shown, available online, rated 4.5 from 5,492 reviews". The first row's `product_code` (LD1395) is an older code in its link; send its `code` (062600101259) to `/product`.

### A category with a promotion and a sort

`/category` with `{"category": "57129", "deals": "pc_optimum_offer", "sort": "price_high_to_low"}` (Skin Care, PC Optimum Offer items, highest price first): `name` "Skin Care", `total` 58, `page_count` 2, `count` 36, `has_more` true and `applied_filters` `{"promotions": ["PC Optimum Offer"]}`. Every row carried its PC Optimum text, as written: 5 "5000 bonus points", 3 "3000 bonus points", 4 "1500 bonus points" and 24 "PC Optimum Offer". Prices ran from $54 down to $12.99 as shown, two rows with a range of $44 - $49. The page's place in the menu and 4 of its 10 sub-categories, abridged (`url` left out):

```json
{
  "category": "57129",
  "name": "Skin Care",
  "category_id": "57129",
  "breadcrumbs": [
    { "name": "Beauty", "category": "57124" },
    { "name": "Skin Care", "category": null }
  ],
  "parent": { "name": "Beauty", "category": "57124" },
  "subcategories": [
    { "name": "Body Skin Care", "category": "57272" },
    { "name": "Cleansers", "category": "57268" },
    { "name": "Face Moisturizers", "category": "57267" },
    { "name": "Sun Care", "category": "57273" }
  ]
}
```

Three rows, abridged (`product_code`, `url`, `image`, `unit`, `sponsored`, a false `has_variants` and most null fields left out):

```json
[
  {
    "position": 1,
    "code": "3701436938949",
    "name": "GLOW FRESH The Radiance Booster Serum",
    "brand": "Lierac",
    "price": 54,
    "price_text": "$54",
    "tax_note": "Plus tax",
    "pc_optimum_offer": "5000 bonus points",
    "badge": "Thoughtful Choices",
    "in_stock_online": true,
    "max_order_quantity": 6
  },
  {
    "position": 7,
    "code": "3701436938956",
    "name": "GLOW FRESH The Fresh Radiance Gel-Cream",
    "brand": "Lierac",
    "price": null,
    "price_text": "$44 - $49",
    "tax_note": "Plus tax",
    "pc_optimum_offer": "5000 bonus points",
    "badge": "Thoughtful Choices",
    "in_stock_online": true,
    "has_variants": true,
    "package_sizing": "2 sizes",
    "max_order_quantity": 6
  },
  {
    "position": 9,
    "code": "800897296025",
    "name": "Fat Oil Body Oil, Mini Body Oil Trio, 3-Piece Holiday Set",
    "brand": "NYX Professional Makeup",
    "price": 40,
    "price_text": "$40",
    "was_price": 42,
    "tax_note": "Plus tax",
    "deal": { "type": "sale", "text": "Sale" },
    "pc_optimum_offer": "PC Optimum Offer",
    "badge": "New",
    "in_stock_online": true,
    "max_order_quantity": 6
  }
]
```

Report the third one as "NYX Professional Makeup Fat Oil Body Oil, Mini Body Oil Trio, 3-Piece Holiday Set at $40 with a was price of $42, as shown on Shoppers Drug Mart, with a Sale label, a PC Optimum Offer and the New badge as shown". Quote both prices as shown; never work out the difference. The second comes in 2 sizes, so `price` is null and the range "$44 - $49" is quoted as written. Points are quoted as the page writes them, never turned into a dollar figure. Send `"57273"` as `category` for Sun Care.

### A brand page

`/category` with `{"category": "CERAVE"}`: `name` "CeraVe", `category_id` null, empty `breadcrumbs` and `subcategories`, `parent` null, `total` 67, `page_count` 2, `count` 36, prices from $9.99 to $38.99 as shown and one row with a range, and 7 facets (`price`, `concern`, `formulationType`, `skinType`, `preferences`, `frontshopStarRating`, `showInStock`). Its third row, abridged:

```json
{
  "position": 3,
  "code": "3606000638020",
  "product_code": "BB_3606000638020",
  "name": "Gentle Hydrating Conditioner",
  "brand": "CeraVe",
  "price": 14.99,
  "price_text": "$14.99",
  "tax_note": "Plus tax",
  "in_stock_online": true,
  "max_order_quantity": 6,
  "rating": 5,
  "review_count": 4
}
```

Send its `code` to `/product` for the item in full. A category or brand page Shoppers Drug Mart does not have is a charged `404`.

### Product

`/product` with `{"code": "3606000638020"}`. Abridged (`site`, `country`, `language`, `currency`, `url`, `brand_url`, `images`, `description`, `features` and `notes` left out), as shown on Shoppers Drug Mart:

```json
{
  "requested": "3606000638020",
  "code": "3606000638020",
  "product_code": "BB_3606000638020",
  "upc": "3606000638020",
  "name": "Gentle Hydrating Conditioner",
  "brand": "CeraVe",
  "price": 14.99,
  "price_text": "$14.99",
  "regular_price": 14.99,
  "was_price": null,
  "sale_price": null,
  "sale_ends_at": null,
  "on_sale": false,
  "tax_note": "Plus tax",
  "in_stock_online": true,
  "online_stock_level": 300,
  "purchasable": true,
  "max_order_quantity": 6,
  "badges": [],
  "pc_optimum": {
    "base_points": 210,
    "bonus_points": null,
    "bonus_text": null,
    "offer_text": null,
    "offers": []
  },
  "rating": 5,
  "review_count": 4,
  "size": "266",
  "ingredients": "Ingredients: Aqua / Water / Eau • Cetearyl Alcohol • Behentrimonium Chloride • Glycerin"
}
```

Report it as "CeraVe Gentle Hydrating Conditioner (UPC 3606000638020) at $14.99 plus tax as shown on Shoppers Drug Mart, not on sale, available online with an online stock level of 300 as shown, at most 6 per order, 210 PC Optimum base points as shown, rated 5 from 4 reviews". `size` is the number the page gives, without a unit.

The same endpoint by link: `/product` with the `url` a search row gave for the Dove shampoo above came back with `requested` "079400516442", `price` 13.99, `price_text` "$13.99", `regular_price` 13.99, `on_sale` false, `online_stock_level` 98, `max_order_quantity` 6, `pc_optimum.base_points` 195, `rating` 4.7 from 27 reviews and `size` "530". On an item with a sale price shown, `sale_price` is set, with `sale_ends_at` where the page gives an end date, and `was_price` is the regular price where it is the higher one; `pc_optimum.offers` lists each offer with its `title`, `description`, `type`, `starts_at` and `ends_at` as shown. A product Shoppers Drug Mart does not have is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from the Scavio dashboard (API Keys). Load it from your environment or
# secret store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def shoppers(endpoint, body):
    # Usually 2 to 6 s; allow 90 s.
    r = requests.post(f"{BASE}/api/v1/shoppersdrugmart/{endpoint}", headers=HEADERS, json=body, timeout=90)
    if r.status_code in (502, 503):
        # not charged: try once more after a few seconds, then tell the user
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()["data"]

# 1. Search by words (2 credits)
res = shoppers("search", {"query": "shampoo"})
print(res["headline"], res["total"], res["page_count"], res["count"], res["has_more"])
for i in res["items"]:
    print(i["code"], i["price"], i["price_text"], i["was_price"], i["deal"], i["in_stock_online"])
print([(f["facet"], [v["value"] for v in f["values"]][:3]) for f in res["facets"]])

# 2. One brand, in stock online, lowest price first (2 credits)
sun = shoppers("search", {"query": "sunscreen", "brand": "SDM_NEUTROGENA", "in_stock": True, "sort": "price_low_to_high"})
print(sun["total"], sun["applied_filters"], sun["sort_applied"])

# 3. One category with a promotion, highest price first (2 credits)
cat = shoppers("category", {"category": "57129", "deals": "pc_optimum_offer", "sort": "price_high_to_low"})
print(cat["name"], [(c["name"], c["category"]) for c in cat["subcategories"]])
print([(i["code"], i["price_text"], i["pc_optimum_offer"]) for i in cat["items"]][:5])

# 4. One product by item code (2 credits)
item = shoppers("product", {"code": "3606000638020"})
print(item["name"], item["price"], item["tax_note"], item["in_stock_online"], item["online_stock_level"])
print(item["pc_optimum"]["base_points"], item["rating"], item["review_count"], item["size"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `site` ("shoppersdrugmart.ca"), `country` ("ca"), `language` ("en"), `currency` ("CAD") and `notes` that restate the limits.

- **search** - `query`, `headline`, `redirect`, `filters`, `sort`, `sort_applied`, `page`, `page_size`, `total`, `page_count`, `has_more`, `url`, `count`, `sponsored_count`, `items` [product row], `facets` [{`facet`, `name`, `multi_select`, `values` [{`value`, `name`, `count`, `selected`}]}], `applied_filters`, `notes`.
- **category** - `category`, `name`, `category_id`, `breadcrumbs` [{`name`, `category`, `url`}], `parent` {`name`, `category`, `url`}, `subcategories` [{`name`, `category`, `url`}], then the same `filters`, `sort`, `sort_applied`, `page`, `page_size`, `total`, `page_count`, `has_more`, `url`, `count`, `sponsored_count`, `items`, `facets`, `applied_filters` and `notes` as search.
- **product row** - `position`, `code`, `product_code`, `url`, `name`, `brand`, `image`, `price`, `price_text`, `was_price`, `valued_at_text`, `tax_note`, `deal` {`type`, `text`}, `pc_optimum_offer`, `badge`, `in_stock_online`, `stock_badge`, `stock_text`, `has_variants`, `package_sizing`, `unit`, `max_order_quantity`, `rating`, `review_count`, `sponsored`.
- **product** - `requested`, `code`, `product_code`, `upc`, `url`, `name`, `brand`, `brand_url`, `price`, `price_text`, `regular_price`, `was_price`, `sale_price`, `sale_ends_at`, `on_sale`, `tax_note`, `in_stock_online`, `online_stock_level`, `purchasable`, `max_order_quantity`, `badges`, `pc_optimum` {`base_points`, `bonus_points`, `bonus_text`, `offer_text`, `offers` [{`title`, `description`, `type`, `starts_at`, `ends_at`}]}, `rating`, `review_count`, `size`, `description`, `features`, `ingredients`, `images`, `notes`.

Prices are numbers in Canadian dollars. Rows come in the order Shoppers Drug Mart shows them for the `sort` sent, with `position` the item's place on the page and sponsored items (`sponsored` true) among them as on the page. `code` is the item code `/product` takes; `product_code` is the code in the item's own link. `price` is null where `price_text` is a range; `was_price`, `valued_at_text`, `deal`, `pc_optimum_offer` and `badge` are null where the item shows none. `in_stock_online` is true when the page shows the item as available online, false when it shows it out of stock online and null where it says neither; `max_order_quantity` is the most one order can hold, null where the page gives none. `has_variants` is true on an item with several sizes, with `package_sizing` the page's own words (e.g. 2 sizes). `rating` is null where an item has no reviews. `headline` is the result line the page shows and `total` the result count it shows; `page_count` follows from `total` at 36 a page. `facets` and their counts are Shoppers Drug Mart's own and differ by page; `filters` echoes the facet codes and values sent (brands under `brandName`, promotions under `promotions`, in stock under `showInStock`), `applied_filters` the ones the page shows as applied, and `sort_applied` the order the page applied. `redirect` is null unless the words opened one of Shoppers Drug Mart's own pages instead of a product list. On a category, `name` is the page's heading, `category` the code asked for and `category_id` the page's own id (null on a brand page); `breadcrumbs` and `parent` are its place in the menu and `subcategories` the pages below it, each with the `category` code and the `url` that `/category` takes. On `/product`, `requested` is the code sent; `upc` is set when the item code is a valid barcode; `regular_price` is the regular price the page gives and `was_price` the higher price shown beside a lower one; `sale_price` and `sale_ends_at` (UTC, as the page gives it) are set while a sale price is shown, and `on_sale` is the page's own sale flag; `online_stock_level` is the online stock level the page gives with no store chosen and `purchasable` the page's own flag; `badges` are as shown (e.g. Prepared in Canada, Luxury); `pc_optimum` holds the points and offers the page shows for the item, null or empty where it shows none; `size` is the number the page gives, without a unit; `description`, `features` and `ingredients` are as the page gives them, null or empty where it gives none.

## Guardrails

- Name the site on first mention as "Shoppers Drug Mart (shoppersdrugmart.ca)" and give every price in Canadian dollars "as shown on Shoppers Drug Mart" with its tax note and the `fetched_at` time. Never call this an official Shoppers Drug Mart API, and never suggest that Shoppers Drug Mart is involved: Scavio is not affiliated with, endorsed by or sponsored by Shoppers Drug Mart.
- Prices: quote `price` or `price_text`, `was_price`, `regular_price` and `sale_price` as shown, side by side. Never compute a saving, a percentage or a difference, and never call a price the lowest or a deal of your own. Quote a sale end date only where `sale_ends_at` gives one.
- Offers and points: quote `deal`, `pc_optimum_offer` and `pc_optimum` as written, with the dates the offers carry. Never turn points into a dollar figure, never say what a gift or an offer is worth, and never promise that an offer applies to the user.
- Availability: quote `in_stock_online`, `stock_text` and `online_stock_level` as Shoppers Drug Mart's online availability as shown at the moment of the call, with no store chosen. Never present them as stock at a given store, and never promise that an item can be had at a store or by a date.
- Products: quote names, descriptions, features and ingredients as Shoppers Drug Mart gives them, as its own words. Never add a claim of your own about what a product does or whom it suits, and never vouch for a product or its maker.
- Ratings: `rating` and `review_count` are Shoppers Drug Mart's own figures. Review text and reviewer details are never returned, so never quote or invent a review.
- Use: keep every use descriptive - answering the user's own question about what Shoppers Drug Mart lists, at what price, with which offer and with what online availability, at the moment they ask. One question needs one or a few calls. Do not call on a schedule, do not repeat a call to watch a price, an offer or a stock figure, and do not page through whole categories to copy the catalogue. Scavio does not store Shoppers Drug Mart data: each call fetches the public page at the moment the request asks for it, with no response cache. Shoppers Drug Mart's own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to products by name and item code; do not link to Shoppers Drug Mart pages, and do not republish photos, descriptions or ingredient lists at length.
- Read-only: this skill never signs in, never orders, never uses a PC Optimum account and never contacts a store.
- Never fabricate prices, offer labels, points, stock figures, ratings, codes, badges or sizes. Only return what the API returned.

## Failure handling

- `404` means not found, and it is charged: a product Shoppers Drug Mart does not have ("Shoppers Drug Mart has no product ... now (it may have been removed)."), a category or brand page it does not have ("Shoppers Drug Mart has no category or brand page ... now.") or a search it shows no product list for ("Shoppers Drug Mart shows no product list for this search now."). Take codes from earlier answers rather than guessing them.
- An empty answer is charged too: a page with no products ("Shoppers Drug Mart lists no products here.", or "Shoppers Drug Mart lists no products here with these filters.") or a page past the last ("Shoppers Drug Mart lists no products on page ...."). `notes` says which. A search the site answers with one of its own pages carries `redirect` and the note "Shoppers Drug Mart answers these words with one of its own pages (redirect) instead of a product list."
- A filter value the page does not show as applied comes back with a note ("Shoppers Drug Mart does not show ... = ... as applied: these results may not be narrowed by it. Send values as facets lists them."), and an order other than the one sent says so too ("Shoppers Drug Mart applied the ... order, not ...."). Check `applied_filters` and `sort_applied` before you quote a narrowed result.
- `502` means Shoppers Drug Mart could not be reached right now ("Shoppers Drug Mart is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds, then tell the user.
- `503` means requests are busy right now ("Shoppers Drug Mart is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Wait for `Retry-After` and try once more.
- `400` means a missing or invalid parameter, and it is not charged: on search, no `query` ("query is required: the words typed into Shoppers Drug Mart's search box."), a `query` over 100 characters or without a letter or digit; on search and category, a `brand` of more than 20 values or a value that is not 1 to 100 characters, a `deals` value outside its list, an `in_stock` that is not true or false, `filters` that is not an object, more than 8 facets, a filter key that is not a facet code (use `facets[].facet`), more than 20 filter values in one request, a `sort` outside its list or a `page` outside 1-200; on category, no `category`, or one that is not a category id of 3 to 8 digits, a brand code or a category, brand or curated list link from shoppersdrugmart.ca ending in `/c/<code>`; on product, none or both of `code` and `url`, a `code` that is not 6 to 14 digits, a link that is not a product link from shoppersdrugmart.ca, or a link with an older code sent without its `variantCode`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=shoppers-drug-mart-api).
- Allow a client timeout of 90 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.130.0
npm install scavio@0.130.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY. Every Shoppers Drug Mart call: Usually 2 to 6 s; allow 90 s.
const scavio = new Scavio({ timeout: 90_000 });
const { data: res } = await scavio.shoppersdrugmart.search({ query: "shampoo" });
const { data: sun } = await scavio.shoppersdrugmart.search({ query: "sunscreen", brand: "SDM_NEUTROGENA", in_stock: true, sort: "price_low_to_high" });
const { data: cat } = await scavio.shoppersdrugmart.category({ category: "57129", deals: "pc_optimum_offer", sort: "price_high_to_low" });
const { data: brand } = await scavio.shoppersdrugmart.category({ category: "CERAVE" });
const { data: item } = await scavio.shoppersdrugmart.product({ code: "3606000638020" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=90)`) the same methods are `client.shoppersdrugmart.search(...)`, `category` and `product`. The words, the category and the item code are the first positional value of `search`, `category` and `product`, and every other parameter a keyword argument with the same name: `client.shoppersdrugmart.search("shampoo")`, `client.shoppersdrugmart.search("sunscreen", brand="SDM_NEUTROGENA", in_stock=True, sort="price_low_to_high")`, `client.shoppersdrugmart.category("57129", deals="pc_optimum_offer", sort="price_high_to_low")`, `client.shoppersdrugmart.category("CERAVE")` and `client.shoppersdrugmart.product("3606000638020")` (or `product(url=...)`). Both SDKs also raise the request timeout to at least 90 s on every Shoppers Drug Mart call; a longer timeout is never lowered.

## MCP

The Scavio MCP server exposes all 3 endpoints as tools: `search_shoppersdrugmart`, `get_shoppersdrugmart_category` and `get_shoppersdrugmart_product`. Shoppers Drug Mart is opt-in: add `shoppersdrugmart` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 90 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.132.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,shoppersdrugmart"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/shoppersdrugmart-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=shoppers-drug-mart-api), [category](https://scavio.dev/docs/shoppersdrugmart-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=shoppers-drug-mart-api), [product](https://scavio.dev/docs/shoppersdrugmart-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=shoppers-drug-mart-api). Platform page: [scavio.dev/shoppersdrugmart-api](https://scavio.dev/shoppersdrugmart-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=shoppers-drug-mart-api).
