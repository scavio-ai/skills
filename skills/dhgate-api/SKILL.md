---
name: dhgate-api
description: DHgate API for DHgate (dhgate.com, the cross-border wholesale and retail marketplace; DHgate's English site, prices in US dollars as shown on DHgate for the ship-to country, 192 countries and regions, us by default) - items from business storefronts with the price range per unit as shown on DHgate, the struck-through price, discount and promotion window only where the card shows them, the minimum order, free shipping, rating, review count, the sold figure as shown and the store, and one item's quantity price tiers, lot size and shipping line for the destination (on 2026-12-18, shipped to the United States, the search "led strip lights" showed 900,442 results, of which DHgate pages through 3,000, its first page holding 40 results and 10 ads; a lace front wig read 5 quantity tiers from US $18.31 a piece for 1 to 4 down to US $15.73 for 30 and up during a store-wide discount as shown, with free shipping from China in 10-20 days; an LED strip sold in lots of 5 meters read 6 tiers per lot from US $9.76 down to US $7.30). Search by words, a category or both, shipped to the country chosen, with DHgate's filters (a price range in US dollars, Free Shipping, 4 & Up, Buyers' Picks, Free Samples, Customizable, Ship From, minimum order) and its 6 sorts (best match, bestselling, price up or down, recently listed, customer review), 40 results a page plus the ads the page mixes in (flagged), up to page 75, with the result count and the category, brand, attribute, related keyword and Ship From facets; one item in full by item code or link with its category path, unit, lot size and order unit, minimum and maximum order, sold count, quantity price tiers, promotion, options, specifications, the shipping line (method, cost, delivery days and dates as shown), the return window, the store with its feedback and transactions, the rating breakdown and the reviews the page carries; and one store with its positive feedback, transactions, location, opening date, service scores and Top Selling list, 24 a page. 3 endpoints, 1 credit each; usually 2 to 20 s, allow 90 s. Sellers are business storefronts (name, id, link); reviewer names, ids, avatars and countries are never returned, review photos are counted only, and coupon codes are never returned. No DHgate sites in other languages, per-option prices, more reviews than the product page carries, similar products, search inside a store, coupons or app prices.
version: 1.0.0
tags: dhgate, dhgate-api, dhgate-com, dhgate-search, dhgate-products, dhgate-product-data, dhgate-prices, dhgate-wholesale, dhgate-price-tiers, dhgate-min-order, dhgate-shipping, dhgate-stores, dhgate-store-data, dhgate-top-selling, wholesale, wholesale-prices, wholesale-marketplace, cross-border, cross-border-ecommerce, b2b, b2b-marketplace, quantity-price-tiers, tiered-pricing, bulk-pricing, minimum-order, moq, lot-size, shipping-cost, ship-to-country, marketplace, online-marketplace, product-search, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 90
    throttle: 1
    homepage: https://scavio.dev/dhgate-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=dhgate-api

---

# DHgate API - Wholesale Product Search, Quantity Price Tiers, Shipping, Stores

Read DHgate (dhgate.com), the cross-border wholesale and retail marketplace, where business storefronts list items with quantity price tiers, minimum orders and shipping to buyers in many countries. Search items by words, category and DHgate's filters, read one item in full with its price tiers, lot size, options, specifications and the shipping line for a destination, and open a store with its Top Selling list. All 3 endpoints return structured JSON and cost 1 credit each.

**One site, prices in US dollars for the ship-to country.** Every answer is DHgate's English site, prices in US dollars as shown on DHgate. `search` and `product` take `ship_to`, a two-letter code from DHgate's ship-to list of 192 countries and regions (`us` by default; `uk` is the United Kingdom, `gb` is accepted): prices and shipping are as DHgate shows them for that destination, and the currency stays US dollars. `store` is always as shown for the United States. DHgate's sites in other languages are not served, and there is no `country`, `currency` or `language` parameter.

DHgate is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by DHgate; Scavio fetches the public page on request.

**The job this skill is for: what DHgate lists for a search, at what price per unit, quantity tier or lot, with what minimum order and shipping to a country, from which store, as shown on DHgate.** Search rows carry `item_code`, `title`, `ad`, `price`, `price_text`, `new_buyer_price`, `member_price`, `price_before_discount`, `discount_percent`, the promotion window, `unit`, `min_order`, `free_shipping`, `seller_coupons`, `rating`, `review_count`, `feedback_percent`, the sold figure and the `store`, with the result count and the facets. The product adds the category path, `unit`, `lot_size`, `order_unit`, `min_order`, `max_order`, `sold_count`, `price_range`, `price_tiers`, the promotion, the options, the specifications, the shipping line, the return window, the store with its feedback and transactions, the rating breakdown and the reviews the page carries.

**Data rules are built in.** Sellers are business storefronts: the store name, id and link come back as DHgate shows them, and product and store add the store's positive feedback, transactions, location and opening date. Reviews come back as the product page carries them (rating, date, text, the options bought, the helpful count): reviewer names, ids, avatars and countries are never returned, and review photos are counted (`photo_count`), not returned. Coupon codes, visitor ids and internal hashes are never returned; `seller_coupons` are only the store's coupon lines as the card shows them (e.g. "$3 off $10+").

Eight limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty answer are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 20 s; allow 90 s.** Set a client timeout of 90 s on every call, or slower calls will be cut off before they answer. Product pages are the slowest.
- **Prices as shown.** On search and store, `price` is the price range per `unit` the card shows (`price_text` is the figure as the card writes it, e.g. "US $6.98 - 14.33"). `price_before_discount`, `discount_percent` and the promotion window (`promotion_starts_at`, `promotion_ends_at`, DHgate's China time, UTC+8) are set only where the card shows them. `new_buyer_price` is DHgate's price for an account's opening order and `member_price` a promotion price for DHgate members: neither is ever the price, and a row or tier with `new_buyer_price` has `price` null. Savings are never computed.
- **Units, lots and tiers as shown.** Search shows the price per unit. On `/product`, `order_unit` is `lot` when the item is sold in lots of `lot_size` units (`unit_plural`): its tier prices, `min_order` and `max_order` then count lots and are never divided. `price_tiers` are the quantity tiers of the one option the page loads (`tiers_option`); prices for other options are shown on DHgate once an option is chosen and are not part of the answer. `price_range` is the lowest and highest price across options and tiers as the page gives it.
- **40 results a page, at most 75 pages.** `total` is the result count the page shows; DHgate pages through at most 3,000 of them (`total_reachable`, `page_count`), 40 results a page plus the ads the page mixes in (`ad` true). `page` runs from 1 to 75, a higher page is a refused `400`, and a page past `page_count` is an empty list with a note. To reach more items, narrow the search by category, filters or price.
- **Words, a category or both.** Search needs `query`, `category_id` or both. Category ids come from a search's `facets.categories`, with their leading zeros (`002`, `117`, `130001`, `105005019`); there is no category list endpoint.
- **Sold figures as shown.** `recently_sold` is set where the card shows an exact count; `recently_sold_text` is the figure as shown, and an abbreviated one such as "1.4K+" comes back with `recently_sold` null. Never turn "1.4K+" into a number.
- **Store lists for the United States.** `/store` returns a store's Top Selling list as shown for the United States, 24 items a page in DHgate's order, with no `ship_to` and no search inside the store.

Not available: DHgate's sites in other languages, a price per option, more reviews than the product page carries, similar products, search inside a store, coupons and coupon codes, app or mobile prices, signing in and ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `aliexpress-product-data` for AliExpress, `alibaba-wholesale-api` for Alibaba.com quantity price tiers and minimum orders, and `1688-api` for 1688.com.

## When to trigger

Use this skill when the user asks to:
- Search DHgate by words (led strip lights, bluetooth earbuds, lace front wigs), or within one DHgate category
- Find items in a price range in US dollars, with free shipping, rated 4 stars and up, among DHgate's Buyers' Picks, with free samples, customizable, from one warehouse country (Ship From) or with a minimum order of at most a given quantity
- Order the results by bestselling, price up or down, newest (Recently Listed) or top rated (Customer Review)
- See prices and shipping as DHgate shows them for a destination country
- Read one DHgate item in full by link or item code: the quantity price tiers, lot size, minimum and maximum order, options, specifications, the shipping method, cost and delivery estimate, the return window, the store, the rating breakdown and the reviews the page carries
- Open a DHgate store: its positive feedback, transactions, location, opening date, service scores and Top Selling list

Do not use it to place orders, contact a store, get coupon codes or sign in, or to find out who wrote a review. None of that is possible through this API. Titles, specifications and reviews are the stores' and buyers' own words as shown, never a check of an item.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=dhgate-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=dhgate-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every DHgate call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/dhgate/search` | Items for the words, category, filters and sort asked, shipped to `ship_to`: 40 results a page plus the ads the page mixes in (flagged), each with its item code, title, image, the price range per unit as shown, the struck-through price, discount and promotion window only as shown, the new-buyer and member prices apart, the minimum order, free shipping, the store's coupon lines, rating, review count, feedback percent, the sold figure as shown and the store's name, id and link, plus the result count the page shows, how many DHgate pages through, and the category, brand, attribute, related keyword and Ship From facets | 1 |
| `POST /api/v1/dhgate/product` | One item by item code or link, priced and shipped for `ship_to`: the item code and the canonical item code, title, category path, availability, unit and lot size, order unit, minimum and maximum order, sold count, the price range across options and tiers, the quantity price tiers of the option the page loads with the pre-discount and tax-included figures where shown, the promotion and its window, the options with their values, every specification, the shipping line (method, cost, free shipping, delivery days and dates as shown), the return window, images, the store with its feedback, transactions, product count, opening date and location, the rating with its breakdown and the reviews the page carries (up to 20) | 1 |
| `POST /api/v1/dhgate/store` | One store by id or link: its name, positive feedback, transactions, location, opening date and DHgate's service scores as shown, with its Top Selling list as shown for the United States, 24 items a page in DHgate's order, each with its item code, title, image, discount, price range per unit and the sold figure | 1 |

## Workflow

1. **Search.** `/search` with `query` (and `ship_to` for a destination other than the United States). Read `facets.categories` for the category ids and counts, and `facets.ship_from` for the warehouse countries the page offers.
2. **Narrow.** Add a `category_id` from `facets.categories` (send it as a string to keep its leading zeros, e.g. `"117"` Lights & Lighting or `"105005019"` Cell Phone Earphones), DHgate's filters and a `sort`. Raise `page` while `has_more` is true, up to page 75.
3. **Read one item.** `/product` with a row's `item_code` (or its `url`) and the same `ship_to` for the quantity tiers, lot size, options, specifications, shipping line, return window, store and reviews.
4. **Open the store.** `/store` with `store.id` from a row or the product for the store's feedback, transactions, service scores and Top Selling list.
5. **Answer.** Quote prices "as shown on DHgate" in US dollars with the unit or lot, the quantity tier, the `ship_to` country and the `fetched_at` time, promotion windows with their dates, and the store by its name.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | The words typed into DHgate's search box, up to 100 characters with at least one letter or digit, e.g. `led strip lights`. Send `query`, `category_id` or both |
| `category_id` | A category id as `facets.categories` lists it (`id` or `children[].id`): 3, 6, 9 or 12 digits with their leading zeros, e.g. `117` (Lights & Lighting), `130001` (Hair Wigs) or `105005019` (Cell Phone Earphones). Send it as a string; a number is padded back to its leading zeros. Default: all categories |
| `ship_to` | Ship-to country, a two-letter code from DHgate's ship-to list of 192 countries and regions, e.g. `us` (default), `ca`, `uk` (the United Kingdom; `gb` is accepted), `de`, `au`. Prices and shipping are as DHgate shows them for that destination, in US dollars |
| `min_price`, `max_price` | A price range in US dollars with up to 2 decimals (DHgate's price filter); `min_price` not above `max_price`, `max_price` above 0 |
| `free_shipping` | `true` for Free Shipping items only |
| `rating_4_up` | `true` for items rated 4 stars and up (DHgate's 4 & Up filter) |
| `buyers_picks` | `true` for DHgate's Buyers' Picks filter |
| `free_samples` | `true` for DHgate's Free Samples filter |
| `customizable` | `true` for DHgate's Customizable filter |
| `ship_from` | DHgate's Ship From filter, the warehouse country: a code `facets.ship_from` lists for the search and `ship_to`, e.g. `us` or `cn` for US orders, `de` for German orders. Default: every warehouse |
| `max_min_order` | Items whose minimum order is at most this many units (DHgate's Min. Order filter), a whole number from 1 |
| `sort` | `best_match` (the default, DHgate's own order), `bestselling` (Bestselling), `price_asc`, `price_desc`, `newest` (Recently Listed) or `top_rated` (Customer Review) |
| `page` | Page number, 1-75 (default 1); 40 results a page plus the ads the page mixes in |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `item_code` | `items[].item_code` of a search: the number in a DHgate product link, 6 to 12 digits, e.g. `1044406541`. Send `item_code` or `url`, not both |
| `url` | Or a product link on dhgate.com as `items[].url` gives it, e.g. `https://www.dhgate.com/product/brazilian-water-wave-13x6-lace-front-wigs/1044406541.html` |
| `ship_to` | The ship-to country, as on search (default `us`) |

### Store (`/store`)

| Parameter | Description |
|---|---|
| `store_id` | `store.id` of a search row or a product, 4 to 12 digits, e.g. `21866484`. Send `store_id` or `url`, not both |
| `url` | Or a store link on dhgate.com as `store.url` gives it, e.g. `https://www.dhgate.com/store/21866484` |
| `page` | Page number, 1-500 (default 1); 24 items a page. `page_count` gives the store's last page |

Send ids as strings (or numbers), prices as numbers, the filters as `true` or `false` and `page` as a whole number.

## Examples

Captured on 2026-12-18 on dhgate.com (US dollars, `ship_to` `us`). Some rows and some fields are left out.

### Search

`/search` with `{"query": "led strip lights", "ship_to": "us"}`: `total` 900,442 as the page shows it, `total_reachable` 3,000 (`page_count` 75), `has_more` true, `count` 50 (40 results and the 10 ads the page mixed in, flagged with `ad` true), from US $0.96 to $36.55 per unit as shown, from 15 stores. Two rows, abridged (`url`, `image` and the store links left out), as shown on DHgate:

```json
[
  {
    "item_code": "1095737808",
    "title": "Led Strip 5050 RGB 12V 24V 5m 10m 20m 30m 50m 100m Flexible Light 6mm 10mm Tape 60LED/m High Brightness Ribbon Waterprof Decor Z260227",
    "ad": true,
    "price": { "min": 9.87, "max": 20.25 },
    "price_text": "US $9.87 - 20.25",
    "new_buyer_price": null,
    "member_price": null,
    "price_before_discount": { "min": 21, "max": 43.08 },
    "discount_percent": 53,
    "promotion_starts_at": "2026-12-01T00:00:00+08:00",
    "promotion_ends_at": "2026-12-31T23:59:00+08:00",
    "unit": "Piece",
    "min_order": { "quantity": 1, "text": "1 Piece" },
    "free_shipping": true,
    "seller_coupons": ["$1 off $10+"],
    "rating": null,
    "review_count": null,
    "feedback_percent": 100,
    "recently_sold": null,
    "recently_sold_text": null,
    "store": { "name": "meadow01", "id": "22278865" }
  },
  {
    "item_code": "668298580",
    "title": "DC12V LED Strip Light 5054 Waterproof Flexible Ribbon 60LEDs/m Brighter than 5050 12V RGB Diode Tape 5m/lot",
    "ad": false,
    "price": { "min": 1.46, "max": 1.95 },
    "price_text": "US $1.46 - 1.95",
    "new_buyer_price": null,
    "member_price": null,
    "price_before_discount": null,
    "discount_percent": null,
    "promotion_starts_at": null,
    "promotion_ends_at": null,
    "unit": "Meter",
    "min_order": { "quantity": 5, "text": "5 Meters" },
    "free_shipping": false,
    "seller_coupons": [],
    "rating": 5,
    "review_count": 1,
    "feedback_percent": 100,
    "recently_sold": 1,
    "recently_sold_text": "1",
    "store": { "name": "lighting1617", "id": "21652924" }
  }
]
```

Report the first one as "a 5050 RGB LED strip at US $9.87 - 20.25 a piece as shown on DHgate, shown struck through at US $21.00 - 43.08 with a 53% discount on the card during a promotion from December 1 to December 31, 2026 (China time), free shipping to the United States, minimum order 1 piece, from the store meadow01 (an ad on the page)". The second is sold in lots: search shows US $1.46 - 1.95 per meter with a minimum order of 5 meters, and `/product` gives its lot prices (below).

The same answer carried the facets, abridged (`children`, `selected` and the other facet lists left out):

```json
{
  "categories": [
    { "id": "002", "name": "Wedding , Party & Events", "count": 140010 },
    { "id": "014", "name": "Apparel", "count": 124218 },
    { "id": "117", "name": "Lights & Lighting", "count": 114339 }
  ],
  "ship_from": [
    { "code": "us", "name": "United States" },
    { "code": "cn", "name": "China" }
  ]
}
```

Send `"117"` as `category_id` to keep the search in Lights & Lighting, or `"ship_from": "us"` for items that ship from the United States.

### Filters and a sort

`/search` with `{"query": "bluetooth earbuds", "ship_to": "us", "rating_4_up": true, "sort": "bestselling"}` (rated 4 stars and up, bestselling first): `total` 510 and `total_reachable` 510 on 13 pages, `count` 40, `has_more` true. Two rows, abridged (`url`, `image`, the store links and some empty fields left out):

```json
[
  {
    "item_code": "1011590264",
    "title": "TWS Wireless Bluetooth Headset LED Display Gamer Earbuds with Mic Wireless Headphones Noise Cancelling Bluetooth Earphones X15",
    "ad": false,
    "price": { "min": 10.41, "max": 10.68 },
    "price_text": "US $10.41 - 10.68",
    "new_buyer_price": null,
    "price_before_discount": null,
    "unit": "Piece",
    "min_order": { "quantity": 1, "text": "1 Piece" },
    "free_shipping": true,
    "rating": 5,
    "review_count": 148,
    "feedback_percent": 100,
    "recently_sold": 203,
    "recently_sold_text": "203",
    "store": { "name": "top_top1", "id": "21978803" }
  },
  {
    "item_code": "1088683447",
    "title": "New Headsets, Headphones, long range,Wireless Bluetooth Earphones TUES",
    "ad": false,
    "price": null,
    "price_text": null,
    "new_buyer_price": { "min": 19.9, "max": 19.9 },
    "price_before_discount": { "min": 39.39, "max": 39.39 },
    "promotion_starts_at": "2026-12-03T14:00:00+08:00",
    "promotion_ends_at": "2026-12-31T15:59:00+08:00",
    "unit": "Piece",
    "min_order": { "quantity": 1, "text": "1 Piece" },
    "free_shipping": true,
    "rating": 4.8,
    "review_count": 84,
    "feedback_percent": 96.5,
    "recently_sold": 176,
    "recently_sold_text": "176",
    "store": { "name": "dh_fusion_06", "id": "22022364" }
  }
]
```

Report the first one as "wireless earbuds with an LED display at US $10.41 - 10.68 a piece as shown on DHgate, rated 5 from 148 reviews, 203 sold as shown, free shipping, from the store top_top1". The second card shows only a new-buyer price, so `price` is null: report it as "a new-buyer price of US $19.90 for an account's opening order, as shown on DHgate", never as the item's price. Category facets for this search were `105` Cell Phones & Accessories with `105005019` Cell Phone Earphones (290) and `103` Electronics with `103029` Headphones & Earphones (220).

### Product

`/product` with `{"item_code": "1044406541", "ship_to": "us"}`, an item sold per piece. Abridged (`url`, `canonical_url`, `images`, `options`, `features`, the store link, most specifications, 19 of the 20 reviews and `notes` left out), as shown on DHgate:

```json
{
  "requested": "1044406541",
  "item_code": "1044406541",
  "canonical_item_code": "1044406541",
  "title": "Brazilian Water Wave 13x6 Lace Front Wigs Human Hair Wet and Wavy Wigs for Women Deep Curly Lace Front Wigs Pre Plucked with Baby Hair",
  "category": {
    "id": "130001001",
    "name": "Synthetic Wigs",
    "path": [
      { "id": "130", "name": "Hair Products" },
      { "id": "130001", "name": "Hair Wigs" },
      { "id": "130001001", "name": "Synthetic Wigs" }
    ]
  },
  "ship_to": "us",
  "availability": "InStock",
  "sold_out": false,
  "unit": "Piece",
  "unit_plural": "Pieces",
  "lot_size": 1,
  "order_unit": "unit",
  "min_order": 1,
  "max_order": 80,
  "sold_count": 865,
  "sold_text": "865",
  "price_range": { "min": 15.73, "max": 41.56 },
  "price_range_before_discount": { "min": 33.47, "max": 88.43 },
  "discount_percent": 53,
  "new_buyer_price_shown": false,
  "promotion": { "name": "Store-wide Discount", "starts_at": "2026-12-14T16:00:00.000Z", "ends_at": "2026-12-18T15:59:00.000Z" },
  "price_tiers": [
    { "min_quantity": 1, "max_quantity": 4, "price": 18.31, "price_before_discount": 38.95, "new_buyer_price": null, "price_incl_tax": null },
    { "min_quantity": 5, "max_quantity": 9, "price": 17.76, "price_before_discount": 37.78, "new_buyer_price": null, "price_incl_tax": null },
    { "min_quantity": 10, "max_quantity": 19, "price": 16.84, "price_before_discount": 35.84, "new_buyer_price": null, "price_incl_tax": null },
    { "min_quantity": 20, "max_quantity": 29, "price": 16.48, "price_before_discount": 35.06, "new_buyer_price": null, "price_incl_tax": null },
    { "min_quantity": 30, "max_quantity": null, "price": 15.73, "price_before_discount": 33.47, "new_buyer_price": null, "price_incl_tax": null }
  ],
  "tiers_option": [{ "name": "Options", "value": "14inches" }, { "name": "Color", "value": "Wig" }],
  "specifications": [
    { "name": "Style", "value": "Curly" },
    { "name": "Lace Wig Type", "value": "Lace Front" },
    { "name": "Density", "value": "250%" }
  ],
  "shipping": {
    "to_country": "us",
    "from_country": "cn",
    "ships_from": ["cn"],
    "can_deliver": true,
    "method": "Seller-Defined STD Logitstics",
    "free_shipping": true,
    "cost": 0,
    "cost_text": null,
    "delivery_days": "10-20",
    "estimated_delivery": "Jan. 14 - Jan. 18"
  },
  "return_policy": { "days": 21, "method": "ReturnByMail" },
  "store": {
    "name": "sexyladyhair22",
    "id": "20961758",
    "feedback_percent": 92.1,
    "transactions": 14021,
    "product_count": 2356,
    "open_since": "Jan 2018",
    "location": "China"
  },
  "rating": 4.4,
  "review_count": 256,
  "rating_breakdown": { "five": 213, "four": 2, "three": 2, "two": 4, "one": 35, "with_photos": 84 },
  "reviews": [
    {
      "rating": 5,
      "date": "2026-12-12T05:14:38.000Z",
      "text": "I absolutely love it, very soft, the lace is easy to melt. minimal shedding. it is true to length. amazing quality hair.",
      "options": [{ "name": "Color", "value": "Wig" }, { "name": "Options", "value": "26inches" }],
      "helpful_count": 0,
      "photo_count": 3
    }
  ],
  "review_pages": 13
}
```

Report it as "a lace front wig listed as Brazilian Water Wave 13x6 (Hair Products > Hair Wigs > Synthetic Wigs), sold per piece, at US $18.31 a piece for 1 to 4 pieces down to US $15.73 for 30 and up, as shown on DHgate for the option the page loads (14inches, Wig), during DHgate's Store-wide Discount ending December 18, 2026 at 15:59 UTC, the pre-discount figures shown alongside; minimum order 1, maximum 80; free shipping to the United States from China in 10-20 days (estimated Jan. 14 - Jan. 18); a 21-day return window; 865 sold as shown; rated 4.4 from 256 reviews; from the store sexyladyhair22 in China (92.1% positive feedback, 14,021 transactions, open since Jan 2018)". The answer carried 20 reviews, the ones the page shows, with no reviewer data.

An item sold in lots reads differently. `/product` with `{"item_code": "668298580"}`, the LED strip from the search above, came back with `unit` "Meter", `unit_plural` "Meters", `lot_size` 5, `order_unit` "lot", `min_order` 1, `max_order` 100000, `tiers_option` Emitting Color Warm White, Voltage 12V, Options No Waterproof, and 6 tiers per lot (the empty fields left out):

```json
[
  { "min_quantity": 1, "max_quantity": 3, "price": 9.76 },
  { "min_quantity": 4, "max_quantity": 9, "price": 9.27 },
  { "min_quantity": 10, "max_quantity": 37, "price": 8.79 },
  { "min_quantity": 38, "max_quantity": 59, "price": 8.02 },
  { "min_quantity": 60, "max_quantity": 137, "price": 7.57 },
  { "min_quantity": 138, "max_quantity": null, "price": 7.3 }
]
```

Report it as "sold in lots of 5 meters: US $9.76 a lot for 1 to 3 lots down to US $7.30 a lot for 138 lots and up, as shown on DHgate for Warm White, 12V, No Waterproof; minimum order 1 lot; shipping US $0.57 by China Post Air from China in 11-40 days (estimated Jan. 4 - Feb. 2)". Never divide a lot price into a price per meter: the price per meter is the one search shows (US $1.46 - 1.95). Its one review read "Default 5-star ratings by platform because the buyer did not leave timely reviews.": that is DHgate's default rating as shown, not a buyer's words, so say so.

An item DHgate no longer has is a charged `404`.

### Store

`/store` with `{"store_id": "21866484"}`: the store queenhair321 and the first page of its Top Selling list. Abridged (`url` and `image` left out):

```json
{
  "store": {
    "id": "21866484",
    "name": "queenhair321",
    "feedback_percent": 92.3,
    "transactions": 11978,
    "location": "China",
    "open_since": "Feb 2023",
    "service_scores": [
      { "name": "On-time Delivery Rate", "value": "Above Average" },
      { "name": "Dispute rate", "value": "Below Average" },
      { "name": "Repurchase rate", "value": "Below Average" }
    ]
  },
  "total": 1588,
  "page_count": 67,
  "has_more": true,
  "count": 24,
  "items": [
    {
      "item_code": "913294814",
      "title": "40 Inch Curly Lace Front Human Hair Wigs For Black Women Pre Plucked Brazilian 13x4 Deep Wave Frontal Wig Synthetic Black Hd Lace Wig",
      "discount_percent": 53,
      "price": { "min": 17.76, "max": 39.58 },
      "price_text": "US $17.76 - 39.58",
      "unit": "Piece",
      "recently_sold": null,
      "recently_sold_text": "1.4K+"
    },
    {
      "item_code": "904819451",
      "title": "40 Inch Brazilian Glueless Reddish Brown Deep Wave Frontal Wig 250 Density Copper Red Curly Simulation Human Hair Wig 13x4 HD Lace Frontal Wig",
      "discount_percent": 53,
      "price": { "min": 15.54, "max": 39.58 },
      "price_text": "US $15.54 - 39.58",
      "unit": "Piece",
      "recently_sold": 749,
      "recently_sold_text": "749"
    }
  ]
}
```

Report it as "queenhair321, a store in China open since Feb 2023, with 92.3% positive feedback and 11,978 transactions as shown on DHgate, and DHgate's service scores On-time Delivery Rate Above Average, Dispute rate Below Average and Repurchase rate Below Average; 1,588 products on 67 pages of 24". The first item's sold figure is "1.4K+ as shown", never a number.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from the Scavio dashboard (API Keys). Load it from your environment or
# secret store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def dhgate(endpoint, body):
    # Usually 2 to 20 s; allow 90 s
    r = requests.post(f"{BASE}/api/v1/dhgate/{endpoint}", headers=HEADERS, json=body, timeout=90)
    if r.status_code in (502, 503):
        # not charged: try once more after a few seconds, then tell the user
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()["data"]

# 1. Search, shipped to the United States (1 credit)
res = dhgate("search", {"query": "led strip lights", "ship_to": "us"})
print(res["total"], res["total_reachable"], res["page_count"], res["count"], res["has_more"])
for i in res["items"]:
    print(i["item_code"], i["ad"], i["price"], i["unit"], i["min_order"]["text"], i["free_shipping"], i["store"]["name"])
print([(c["id"], c["name"], c["count"]) for c in res["facets"]["categories"]][:3], res["facets"]["ship_from"])

# 2. Filters and a sort (1 credit)
rated = dhgate("search", {"query": "bluetooth earbuds", "ship_to": "us", "rating_4_up": True, "sort": "bestselling"})
print(rated["total"], rated["page_count"], [(i["item_code"], i["price"], i["new_buyer_price"]) for i in rated["items"]][:5])

# 3. One item with its quantity tiers and shipping (1 credit)
item = dhgate("product", {"item_code": "1044406541", "ship_to": "us"})
print(item["order_unit"], item["lot_size"], item["min_order"], item["max_order"], item["tiers_option"])
for t in item["price_tiers"]:
    print(t["min_quantity"], t["max_quantity"], t["price"], t["price_before_discount"])
print(item["shipping"]["free_shipping"], item["shipping"]["delivery_days"], item["return_policy"]["days"])

# 4. An item sold in lots: the tiers count lots, never divide them (1 credit)
lot = dhgate("product", {"item_code": "668298580"})
print(lot["order_unit"], lot["lot_size"], lot["unit_plural"], [t["price"] for t in lot["price_tiers"]])

# 5. One store and its Top Selling list (1 credit)
shop = dhgate("store", {"store_id": "21866484"})
print(shop["store"]["name"], shop["store"]["feedback_percent"], shop["store"]["transactions"], shop["total"], shop["page_count"])
print([(i["item_code"], i["price"], i["recently_sold_text"]) for i in shop["items"]][:3])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `site` ("dhgate.com"), `language` ("en"), `currency` ("USD") and `notes` that restate the limits; search and product also carry `ship_to`.

- **search** - `ship_to`, `query`, `category_id`, `min_price`, `max_price`, `free_shipping`, `rating_4_up`, `buyers_picks`, `free_samples`, `customizable`, `ship_from`, `max_min_order`, `sort`, `page`, `total`, `total_reachable`, `page_count`, `has_more`, `url`, `count`, `items` [item row], `facets`, `notes`.
- **item row** - `item_code`, `url`, `title`, `image`, `ad`, `price` {`min`, `max`}, `price_text`, `new_buyer_price`, `member_price`, `price_before_discount`, `discount_percent`, `promotion_starts_at`, `promotion_ends_at`, `unit`, `min_order` {`quantity`, `text`}, `free_shipping`, `seller_coupons`, `rating`, `review_count`, `feedback_percent`, `recently_sold`, `recently_sold_text`, `store` {`name`, `id`, `url`}.
- **facets** - `categories` [{`id`, `name`, `count`, `selected`, `children` [{`id`, `name`, `count`, `selected`}]}], `brands` (names as the page lists them), `attributes` [{`name`, `values` [{`name`, `count`}]}], `related_keywords`, `ship_from` [{`code`, `name`}].
- **product** - `requested`, `item_code`, `canonical_item_code`, `url`, `canonical_url`, `title`, `category` {`id`, `name`, `path` [{`id`, `name`}]}, `ship_to`, `availability`, `sold_out`, `unit`, `unit_plural`, `lot_size`, `order_unit`, `min_order`, `max_order`, `sold_count`, `sold_text`, `price_range` {`min`, `max`}, `price_range_before_discount`, `discount_percent`, `new_buyer_price_shown`, `promotion` {`name`, `starts_at`, `ends_at`}, `price_tiers` [{`min_quantity`, `max_quantity`, `price`, `price_before_discount`, `new_buyer_price`, `price_incl_tax`}], `tiers_option` [{`name`, `value`}], `options` [{`name`, `values` [{`name`, `image`}]}], `specifications` [{`name`, `value`}], `features`, `shipping` {`to_country`, `from_country`, `ships_from`, `can_deliver`, `method`, `free_shipping`, `cost`, `cost_text`, `delivery_days`, `estimated_delivery`}, `return_policy` {`days`, `method`}, `images`, `store` {`name`, `id`, `url`, `feedback_percent`, `transactions`, `product_count`, `open_since`, `location`}, `rating`, `review_count`, `rating_breakdown` {`five`, `four`, `three`, `two`, `one`, `with_photos`}, `reviews` [{`rating`, `date`, `text`, `options`, `helpful_count`, `photo_count`}], `review_pages`, `notes`.
- **store** - `store_id`, `page`, `store` {`id`, `name`, `url`, `feedback_percent`, `transactions`, `location`, `open_since`, `service_scores` [{`name`, `value`}]}, `total`, `page_count`, `has_more`, `url`, `count`, `items` [{`item_code`, `url`, `title`, `image`, `discount_percent`, `price` {`min`, `max`}, `price_text`, `unit`, `recently_sold`, `recently_sold_text`}], `notes`.

Prices are numbers in US dollars. Search rows come in the order DHgate shows them, ads mixed in and flagged with `ad` true. `unit` is DHgate's own (Piece, Meter, Set); `min_order.text` is the minimum order as the card writes it. `item_code`, `store.id` and category ids are strings; category ids keep their leading zeros. On `/product`, `item_code` is the item the page shows and `canonical_item_code` the item DHgate's own canonical link names, which can differ when DHgate groups duplicate listings. `price_tiers` give the price per order unit for each quantity band (`max_quantity` null on the last band); `price_before_discount` is set during a promotion, `new_buyer_price` where the tier shows one (its `price` is then null) and `price_incl_tax` where DHgate gives a tax-included figure for the destination (EU and UK orders under its threshold). `shipping` is the page's shipping line for `ship_to`: `cost` 0 with `free_shipping` true, `cost_text` as written, `delivery_days` and `estimated_delivery` as shown, and `can_deliver` false when DHgate shows no shipping to that country for the item. `reviews` are the reviews the page carries (up to 20), `review_pages` counts DHgate's review pages, and `rating_breakdown.with_photos` is the count of reviews with photos. Promotion times are ISO strings as returned: search rows carry DHgate's China time offset (+08:00). On `/store`, `total` is the product count the page shows and `page_count` the pages it makes at 24 a page. A page past the last is an empty list and `notes` says so.

## Guardrails

- Name the site on first mention as "DHgate (dhgate.com)" and give every price in US dollars "as shown on DHgate" with its unit or lot, its quantity tier where it has one, the `ship_to` country and the `fetched_at` time. Never call this an official DHgate API, and never suggest that DHgate is involved: Scavio is not affiliated with, endorsed by or sponsored by DHgate.
- Prices: quote `price` as a range per `unit` and tier prices per order unit. `price_before_discount` and `discount_percent` are shown only where the card or page shows them: never compute a saving, a percentage or a difference, never divide a lot price into a unit price or multiply a unit price into a lot, and never present a `new_buyer_price` or `member_price` as the item's price. Prices for other options are not in the answer: say so rather than guessing them.
- Items: quote titles, specifications and features as DHgate gives them, as the store's own words. Never vouch for an item, its maker, its materials or its quality, and never describe an item as something other than its title says.
- Stores: sellers are business storefronts; name a store by its `store.name`, with its feedback, transactions and service scores as shown. Never rate a store yourself.
- Reviews: reviewer names, ids, avatars and countries are never returned, so never say or guess who wrote a review. Quote review text briefly and as shown; a review that is DHgate's default rating line is reported as that, not as a buyer's opinion.
- Use: keep every use descriptive - answering the user's own question about what DHgate lists, at what price, tier, minimum order or shipping, at the moment they ask. One question needs one or a few calls. Do not call on a schedule, do not repeat a call to watch a price or a promotion, and do not page through whole categories or stores to copy the listings. Scavio does not store DHgate data: each call fetches the public page at the moment the request asks for it, with no response cache. DHgate's own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by title and item code and to stores by name; do not link to DHgate pages, and do not republish photos, reviews or listing text at length.
- Read-only: this skill never signs in, never orders, never contacts a store and never applies a coupon.
- Never fabricate prices, tiers, minimum orders, shipping costs, delivery dates, sold figures, ratings, ids or store details. Only return what the API returned.

## Failure handling

- `404` means not found, and it is charged: an item DHgate does not have ("DHgate has no item ... now (it may have been removed)."), a store DHgate does not have ("DHgate has no store ... now."), a `category_id` DHgate does not have ("DHgate has no category ... now.") or a search DHgate has no result page for ("DHgate has no result page for this search now."). Take ids from earlier answers rather than guessing them.
- An empty answer is charged too: a search with no items ("DHgate lists no items for this search."), a search page past `page_count` ("DHgate shows ... pages for this search; page ... has no results."), a store page the store does not have ("DHgate shows no page ... for this store") or a store with no items ("DHgate lists no items in this store now."). `notes` says which.
- `502` means the page could not be read right now ("DHgate is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds, then tell the user.
- `503` means requests are busy right now ("DHgate is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Wait for `Retry-After` and try once more.
- `400` means a missing or invalid parameter, and it is not charged: on search, neither `query` nor `category_id` ("send query, category_id or both."), a `query` over 100 characters or without a letter or digit, a `category_id` that is not 3, 6, 9 or 12 digits, a `ship_to` or `ship_from` that is not on DHgate's list, a price that is not a number in US dollars with at most 2 decimals, `min_price` above `max_price` or a `max_price` of 0, a filter that is not true or false, a `max_min_order` that is not a whole number from 1, a `sort` outside its list, or a `page` outside 1-75 (above 75 the message names the cap of 3,000 results and says to narrow the search by category, filters or price); on product, none or both of `item_code` and `url`, an `item_code` that is not 6 to 12 digits, or a link that is not a DHgate product link; on store, none or both of `store_id` and `url`, a `store_id` that is not 4 to 12 digits, a link that is not a DHgate store link, or a `page` outside 1-500.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=dhgate-api).
- Allow a client timeout of 90 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.130.0
npm install scavio@0.130.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; every DHgate call usually takes 2 to 20 s, so allow 90 s
const scavio = new Scavio({ timeout: 90_000 });
const { data: res } = await scavio.dhgate.search({ query: "led strip lights", ship_to: "us" });
const { data: rated } = await scavio.dhgate.search({ query: "bluetooth earbuds", ship_to: "us", rating_4_up: true, sort: "bestselling" });
const { data: item } = await scavio.dhgate.product({ item_code: "1044406541", ship_to: "us" });
const { data: shop } = await scavio.dhgate.store({ store_id: "21866484" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=90)`) the same methods are `client.dhgate.search(...)`, `product` and `store`. The words, the item code and the store id are the first positional value of each method and every other parameter a keyword argument with the same name: `client.dhgate.search("led strip lights", ship_to="us")`, `client.dhgate.search("bluetooth earbuds", ship_to="us", rating_4_up=True, sort="bestselling")`, `client.dhgate.product("1044406541", ship_to="us")` (or `product(url=...)`) and `client.dhgate.store("21866484")` (or `store(url=...)`, `page=2` for the next 24). Both SDKs also raise the request timeout to at least 90 s on every DHgate call; a longer timeout is never lowered.

## MCP

The Scavio MCP server exposes all 3 endpoints as tools: `search_dhgate`, `get_dhgate_product` and `get_dhgate_store`. DHgate is opt-in: add `dhgate` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 90 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.134.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,dhgate"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/dhgate-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=dhgate-api), [product](https://scavio.dev/docs/dhgate-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=dhgate-api), [store](https://scavio.dev/docs/dhgate-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=dhgate-api). Platform page: [scavio.dev/dhgate-api](https://scavio.dev/dhgate-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=dhgate-api).
