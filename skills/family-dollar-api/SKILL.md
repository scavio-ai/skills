---
name: family-dollar-api
description: Family Dollar API for Family Dollar (familydollar.com, the US variety store chain; US only, USD) - what an item costs and how many units one Family Dollar store holds, as shown by Family Dollar - each item's online price from one national online price list, the list and sale price during a sale, unit price text, case price, case pack and order minimum, UPCs, clearance, new, SNAP and in-store-only flags, rating and review count, the online stock answer, and for one store the exact units on hand with Family Dollar's own status, the store list and promo price the product page received for that store, and ship-to-store units, whole cases and estimated date from the distribution center Family Dollar names (on 2026-12-06 a search for paper towels listed 36 items, 1 of them in stock online; Snuggle Crystals Morning Breeze, 4/11.5oz showed USD 4 online, and store 23635 in Abilene, TX held 3 units, LIMITED_STOCK, with a store list price of USD 4.20 and a promo price of USD 3.78 as the page received them) with keyword search and category pages, 48 a page, in the site's five sorts with category, sale or clearance, brand, price point, rating, in-store-only, price range and facet filters; the category tree; the 12 nearest stores to a US ZIP with hours, EBT, WIC, ATM and propane flags; the store directory by state and city; the 8 newest reviews with the rating breakdown; the digital coupon list; a store's weekly ad with its price text and dates. 11 endpoints, 1 credit each. Weekly ad prices are regional; no reviewer names, no search suggestions.
version: 1.0.0
tags: family-dollar, familydollar, family-dollar-api, family-dollar-store-stock, family-dollar-stock-checker, family-dollar-inventory, family-dollar-prices, family-dollar-products, family-dollar-weekly-ad, family-dollar-coupons, family-dollar-stores, family-dollar-reviews, family-dollar-clearance, variety-store, dollar-store, household-essentials, paper-towels, laundry-care, cleaning-supplies, case-packs, weekly-ad, digital-coupons, store-stock, store-inventory, store-locator, product-data, upc, us-retail, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/familydollar-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=family-dollar-api
---

# Family Dollar API - Store Stock, Prices, Weekly Ad, Coupons

Read Family Dollar (familydollar.com), the US variety store chain: keyword search, category pages, the category tree, one item, its online stock, the exact units of an item at one store, the stores near a ZIP, the store directory, an item's newest reviews, the digital coupon list and a store's weekly ad. All 11 endpoints return structured JSON and cost 1 credit each.

Family Dollar sells in the US only, in USD, in English.

**The job this skill is for: what an item costs at Family Dollar, and how many units one store holds, as shown by Family Dollar.** Search and category rows carry `item_id` (Family Dollar's item number, `FD` and digits), `name`, `brand`, `price`, `list_price`, `sale_price`, `case_price`, `case_pack`, `in_stock_online` and `upcs`. `/store-stock` takes an `item_id` with one store's `store_id` and returns that store's `units` and `status`, the store price the page received, and the ship-to-store line.

Six limits shape every answer, so say them plainly:
- **Values are as shown by Family Dollar.** `price` is Family Dollar's online price from one national online price list, in USD. During a sale the site shows `list_price` next to `sale_price`; both are returned exactly as given. `case_price` is the price of `case_pack` units and `minimum_quantity` is the site's own order minimum. Report them as "as shown by Family Dollar", with the `fetched_at` time.
- **Online stock is not store stock.** Most Family Dollar items show out of stock online (`in_stock_online` false, `online_stock.status` `OUT_OF_STOCK`); that is the online inventory only. A store's own units come only from `/store-stock`.
- **Store stock is one store per call, and needs a `store_id`.** A ZIP alone does not pick a store: get `store_id` from `/stores` (by ZIP) or `/store` (a store page). `store_price` is the list and promo price the product page received for that store, as given; it can differ from the online `price`.
- **Weekly ad prices are regional.** `/weekly-ad` needs both the store's `store_number` and `store_id`; the same item can be advertised differently for stores in other areas. Ad text is returned exactly as the ad prints it.
- **Reviews are the 8 newest only.** No other page, sort or star filter. `rating`, `review_count` and `rating_breakdown` cover every rating, so `review_count` can exceed `total`. No reviewer names, locations or photos.
- **Coupons are the list a visitor who is not signed in sees.** Coupons are clipped in Family Dollar's own app or site; `category` and `q` narrow the list on Scavio's side.

Not available: search suggestions, review paging, price history, stores in other countries, orders and checkout.

Why not the official API: Family Dollar offers no public developer API. This skill reads the public pages of familydollar.com and its store directory on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Family Dollar for paper towels, laundry care, cleaning supplies, snacks or other items by keyword, with prices, case packs and online availability
- List the items in one Family Dollar category, or the items its Deals filter marks Sale or Clearance, sorted by price, newest or rating
- Read one Family Dollar item: price, list and sale price, unit price text, case price and case pack, UPCs, flags, rating and online stock
- Check how many units of an item one Family Dollar store holds, the store price its product page received, and when a ship-to-store order could arrive
- Find the Family Dollar stores near a US ZIP with hours and EBT, WIC, ATM or propane flags, or browse the store directory by state and city
- Read an item's newest reviews, the current digital coupons, or the weekly ad for one store

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=family-dollar-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=family-dollar-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Family Dollar call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/familydollar/search` | Keyword search, 48 a page, sorted and filtered, with total, pages and facets | 1 |
| `POST /api/v1/familydollar/category` | One category's items, 48 a page, sorted and filtered like search | 1 |
| `POST /api/v1/familydollar/categories` | The category tree: departments with every sub-category, or one category's sub-categories | 1 |
| `POST /api/v1/familydollar/product` | One item: prices, unit price text, case price and pack, UPCs, flags, rating, online stock, specifications, categories | 1 |
| `POST /api/v1/familydollar/online-stock` | The online stock answer for one item: status, units, orderable units | 1 |
| `POST /api/v1/familydollar/store-stock` | Units on hand at one store with its status, the store price the page received, ship-to-store and delivery lines | 1 |
| `POST /api/v1/familydollar/stores` | The stores near a US ZIP (up to 12) with address, hours, services and pickup flag | 1 |
| `POST /api/v1/familydollar/store` | The store directory: a state's cities, a city's stores, or one store page | 1 |
| `POST /api/v1/familydollar/reviews` | An item's 8 newest reviews with the rating breakdown | 1 |
| `POST /api/v1/familydollar/coupons` | The digital coupon list with offer, terms and dates as shown | 1 |
| `POST /api/v1/familydollar/weekly-ad` | One store's weekly ad: flyers with validity dates and the ad's items with their price text | 1 |

## Workflow

1. **Find items.** `/search` with `q`, or `/categories` then `/category` with a `category` (a `dimension_id`, e.g. `2434039999` for Laundry Care). Send `deals` `clearance` to list clearance items.
2. **Read one item.** `/product` with `item_id` (a row's `item_id`, e.g. `FD3000628`) or a product `url`. UPCs are not item numbers.
3. **Pick a store.** `/stores` with a `zip` (each store has `store_id`, `store_number` and `slug`), or `/store` with a directory `slug` (`tx`, then `tx/abilene`, then a store slug).
4. **Check store stock.** `/store-stock` with the `item_id` and the store's `store_id`.
5. **Weekly ad.** `/weekly-ad` with the same store's `store_number` and `store_id`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `q` | search (required unless `deals` is sent), category, coupons | Keywords, 1-200 characters (coupons 1-100: text in the offer, brand or description), e.g. `paper towels` |
| `category` | category (required), search, categories | A category: `categories[].dimension_id` (digits, e.g. `2434039999`). On category and categories also `categories[].id` (e.g. `fd-laundry-care`) or a familydollar.com category link. Search takes the digits only |
| `page` | search, category | Page 1-200 |
| `page_size` | search, category | 1-48 (default 48, the site's own page size) |
| `sort` | search, category | `relevance` (default), `price_low`, `price_high`, `newest` or `rating`: Family Dollar's sort menu |
| `deals` | search, category | `sale` or `clearance`: only the items Family Dollar's Deals filter marks Sale or Clearance. On search, `deals` alone lists every such item |
| `filters` | search, category | Up to 10 refinement ids exactly as `facets[].values[].id` gives them, e.g. `["3543933063"]`; several are combined |
| `brand` | search, category | Only this brand, as the Brand facet writes it, e.g. `Bounty` |
| `price_point` | search, category | Only items at this price, as the Price facet lists it, e.g. `1.25` |
| `rating` | search, category | 1-4: items rated this many stars and up |
| `in_store_only` | search, category | `true`: only items Family Dollar sells in stores only |
| `min_price`, `max_price` | search, category | Price range in USD |
| `category` | coupons | A department id as `coupons[].categories` gives it, e.g. `fd-household`, or `STOREWIDE` |
| `item_id` | product, online-stock, store-stock, reviews (send `item_id` or `url`) | A Family Dollar item number: `items[].item_id`, e.g. `FD3000628` |
| `url` | product, online-stock, store-stock, reviews | Or a familydollar.com product link: `items[].url` |
| `store_id` | store-stock (required), weekly-ad (required) | A store id: `stores[].store_id` or `store.store_id`, e.g. `21722` |
| `store_number` | weekly-ad (required) | The same store's number: `stores[].store_number`, e.g. `1722` |
| `zip` | stores (required); store-stock, weekly-ad (optional) | A US ZIP code, e.g. `79603`. On store-stock and weekly-ad it is sent along with the store, as the site's own store picker does |
| `state` | store-stock, weekly-ad (optional) | The store's two-letter state, sent along with the store |
| `url` | store (send `url` or `slug`) | A store directory page: a state, a city or a store (`stores[].url`) |
| `slug` | store | Instead of `url`: `tx` (a state: its cities), `tx/abilene` (a city: its stores) or `tx/abilene/866-grape-street` (a store, `stores[].slug`) |
| `country`, `language` | all | `us` and `en`, the defaults and only values |
| (none) | categories, coupons | Send an empty body `{}` for the whole tree or the whole coupon list |

## Examples

### Search

`/search` with `{"q": "paper towels"}`: `total` 36, `total_pages` 1, 36 rows, 10 facets (Category, Product Availability, Average Rating And Up, Price, Brand, Material Base, Deals and three more). One of the 36 rows was in stock online. The first row, abridged, as shown by Family Dollar:

```json
{
  "position": 1,
  "item_id": "FD3099443",
  "name": "Viva Signature Cloth 1-Ply Towels 1 ea",
  "brand": "Viva",
  "price": 2.95,
  "list_price": 2.95,
  "sale_price": null,
  "unit_price_text": "2.95",
  "case_price": 70.8,
  "case_pack": 24,
  "minimum_quantity": 24,
  "rating": 4.5286,
  "review_count": 3441,
  "online_availability": "OUTOFSTOCK",
  "in_stock_online": false,
  "in_store_only": false,
  "clearance": false,
  "new": true,
  "snap_eligible": false,
  "upcs": ["000000036000565287", "000000036000548747"],
  "categories": ["Paper Towels"]
}
```

Each facet is `{key, name, multi_select, values: [{id, label, count}]}`; the Brand facet showed Homeline with 10 and Bounty with 7. Send a value's `id` back in `filters`.

### Category

`/category` with `{"category": "2434039999", "sort": "price_low"}`: `category` "Laundry Care", `total` 336, `total_pages` 7, 48 rows on page 1, starting with Plastic Children's Hangers, 7 pk. at USD 1.15 (in stock online) and Merrick White Plastic Tubular Hangers, 7 ct. at USD 1.15 (out of stock online). Rows have the same shape as search rows.

### Categories

`/categories` with `{"category": "fd-household"}`: `category` Household (`dimension_id` 79348238), `count` 10 sub-categories, `total_categories` 59, each with `id`, `name`, `dimension_id`, `url`, `route` and `children` (Kitchen & Dining, Bedding, Bath, Home Décor, ... Household Essentials).

### Product

`/product` with `{"item_id": "FD3000628"}`. Abridged, as shown by Family Dollar:

```json
{
  "requested_item_id": "FD3000628",
  "item_id": "FD3000628",
  "name": "Sparkle Paper Towel White 6 Double Rolls",
  "brand": "Sparkle",
  "price": 8,
  "list_price": 8,
  "sale_price": null,
  "unit_price_text": "8.00",
  "upcs": ["000000030400222764", "000000030400222382", "000000030400222535"],
  "rating": 4.7454,
  "review_count": 16655,
  "in_store_only": false,
  "store_pickup_eligible": false,
  "shippable": true,
  "clearance": false,
  "snap_eligible": false,
  "online_stock": { "status": "OUT_OF_STOCK", "in_stock": false, "units": null, "orderable_units": null },
  "specifications": [{ "name": "Length", "value": "9.6 in" }, { "name": "Weight", "value": "3.110 lb" }],
  "categories": [{ "id": "fd-paper-towels", "name": "Paper Towels", "dimension_id": "2578150236" }],
  "currency": "USD"
}
```

### Online stock

`/online-stock` with `{"item_id": "FD1402341"}`: `status` "IN_STOCK", `in_stock` true, `units` 1060, `orderable_units` 1060 - Family Dollar's online inventory figures as given.

### Store stock

`/store-stock` with `{"item_id": "FD1402341", "store_id": "23635"}` (store 23635 is 866 Grape Street, Abilene, TX). Abridged:

```json
{
  "item_id": "FD1402341",
  "item": { "name": "Snuggle Crystals Morning Breeze, 4/11.5oz", "online_price": 4 },
  "store": { "store_id": "23635", "units": 3, "status": "LIMITED_STOCK", "in_stock": true, "unit_size": 1 },
  "store_price": { "list_price": 4.2, "promo_price": 3.78 },
  "ship_to_store": { "dc_number": "9560", "available": true, "units": 232, "cases": 58, "case_size": 4, "eta": "2026-12-18" },
  "delivery": { "dc_number": "9560", "available": true, "units": 232, "cases": 58, "case_size": 4, "eta": "2026-12-14", "express_eta": "2026-12-10", "back_order": false }
}
```

`status` is Family Dollar's own (`AVAILABLE`, `LIMITED_STOCK`, `OUT_OF_STOCK`). `ship_to_store` is the distribution center Family Dollar names for that store, with its units, whole cases of `case_size` and estimated date; `delivery_centers` lists every center the page gave.

### Stores and store

`/stores` with `{"zip": "79603"}`: `count` 12 stores, each with `store_id`, `store_number`, address, `phone`, `latitude`, `longitude`, `distance_miles`, weekly `hours`, `services` and `slug`. The first, abridged:

```json
{
  "position": 1,
  "store_id": "33598",
  "store_number": "13598",
  "address": { "line1": "650 Arnold Blvd.", "city": "Abilene", "state": "TX", "zip": "79605", "country": "US" },
  "phone": "+13252617551",
  "distance_miles": 8.39,
  "hours": [{ "day": "monday", "open": "08:00", "close": "22:00", "closed": false }],
  "services": { "ebt": true, "wic": false, "atm": false, "propane": false, "ice": false, "refrigerated_frozen": true, "bill_pay": true, "helium": true },
  "store_pickup": false,
  "pickup_and_delivery": ["Pickup Not Offered", "Same Day Delivery"],
  "slug": "tx/abilene/650-arnold-blvd"
}
```

`/store` with `{"slug": "tx/abilene/866-grape-street"}`: `level` "store", store 23635 (store number 3635), address 866 Grape Street, Merchants Park Shp Ctr, Abilene, TX, weekly hours, services with propane, ice and EBT true, and `nearby_stores`. `{"slug": "tx"}` answers the state's cities with their store counts; `{"slug": "tx/abilene"}` the city's stores.

### Reviews

`/reviews` with `{"item_id": "FD3000628"}`: `rating` 4.75, `review_count` 16656, `total` 16655, `count` 8, `rating_breakdown` 5 stars 13635, 4 stars 2406, 3 stars 266, 2 stars 94, 1 star 255. Each review has `rating`, `title`, `text`, `date`, `recommended`, `syndicated` and `syndication_source` (the site a syndicated review was written on), `helpful_votes` and brand `responses` (text and date only).

### Coupons

`/coupons` with `{"category": "fd-household"}`: `total` 231 coupons listed, `count` 65 in that department. One, as shown by Family Dollar:

```json
{
  "id": "251338",
  "offer": "Save $3",
  "brand": "Rayovac Batteries",
  "description": "16 ct or larger",
  "categories": ["fd-household", "fd-cleaning"],
  "offer_type": "ITEM_LEVEL_OFFER",
  "available_from": "2026-11-28T00:00:00.000Z",
  "available_until": "2027-01-01T00:00:00.000Z",
  "expires": null,
  "retailer_exclusive": true
}
```

`offer`, `description` and `terms` are Family Dollar's own text. Each coupon row also carries an `image` link to the coupon's picture.

### Weekly ad

`/weekly-ad` with `{"store_number": "1722", "store_id": "21722"}`: 4 flyers, the ad shown "Current Ad" valid 2026-12-06 to 2026-12-12, `count` 121 items. One item, exactly as the ad prints it:

```json
{
  "name": "Soules Kitchen Garlic Parmesan Chicken Fries, Southern Style Bites, or Hot Honey BBQ Bites",
  "pre_price_text": "Sale! 2/",
  "price_text": "10.00",
  "post_price_text": null,
  "description": "12 oz.",
  "disclaimer": "Must buy 2.",
  "valid_from": "2026-12-06",
  "valid_to": "2026-12-12",
  "categories": ["Grocery"],
  "page": 3
}
```

A `description` can carry the ad's own "Reg. Price" text; quote it as printed.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def familydollar(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/familydollar/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search Family Dollar (1 credit)
res = familydollar("search", {"q": "paper towels"})["data"]
print(res["total"], [(i["item_id"], i["name"], i["price"]) for i in res["items"][:5]])

# 2. The stores near a ZIP (1 credit)
store = familydollar("stores", {"zip": "79603"})["data"]["stores"][0]

# 3. Units of the first item at that store (1 credit, allow 180 s)
stock = familydollar("store-stock", {"item_id": res["items"][0]["item_id"], "store_id": store["store_id"]})["data"]
print(stock["store"]["units"], stock["store"]["status"], stock["store_price"])

# 4. That store's weekly ad (1 credit)
ad = familydollar("weekly-ad", {"store_number": store["store_number"], "store_id": store["store_id"]})["data"]
print(ad["ad"]["valid_from"], ad["ad"]["valid_to"], ad["count"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `market` {`country`, `language`, `currency`, `locale`} and `notes` that restate the limits.

- **search** - `query`, `corrected_query`, `category`, `deals`, `page`, `page_size`, `total`, `total_pages`, `count`, `sort`, `filters_applied` [{`facet`, `label`, `count`}], `resolved_filters` [{`facet`, `requested`, `id`, `label`, `other_spellings`}], `price_range`, `items` [{`position`, `item_id`, `name`, `brand`, `url`, `image`, `price`, `list_price`, `sale_price`, `deals`, `unit_price_text`, `case_price`, `case_pack`, `minimum_quantity`, `rating`, `review_count`, `online_availability`, `in_stock_online`, `in_store_only`, `clearance`, `new`, `snap_eligible`, `upcs`, `categories`}], `facets` [{`key`, `name`, `multi_select`, `values` [{`id`, `label`, `count`}]}].
- **category** - `category_id`, `query`, and the rest as in search.
- **categories** - `category`, `parents`, `count`, `total_categories`, `categories` [{`id`, `name`, `dimension_id`, `url`, `route`, `children` [...]}].
- **product** - `requested_item_id`, `item_id`, `name`, `brand`, `url`, `image`, `images`, `description`, `long_description`, `price`, `list_price`, `sale_price`, `on_sale`, `deals`, `unit_price_text`, `case_price`, `case_pack`, `minimum_quantity`, `not_for_individual_sale`, `upcs`, `rating`, `review_count`, `in_store_only`, `store_pickup_eligible`, `shippable`, `online_only`, `order_limit`, `clearance`, `new`, `snap_eligible`, `online_stock` {`status`, `in_stock`, `units`, `orderable_units`}, `specifications` [{`name`, `value`}], `categories` [{`id`, `name`, `dimension_id`, `url`}], `currency`.
- **online-stock** - `item_id`, `status`, `in_stock`, `units`, `orderable_units`.
- **store-stock** - `item_id`, `item` {`name`, `url`, `online_price`}, `store` {`store_id`, `units`, `status`, `in_stock`, `unit_size`}, `store_price` {`list_price`, `promo_price`}, `nearby_stores`, `ship_to_store` {`dc_number`, `available`, `units`, `cases`, `case_size`, `eta`}, `delivery` {`dc_number`, `available`, `units`, `cases`, `case_size`, `eta`, `express_eta`, `back_order`}, `delivery_centers` [same as delivery].
- **stores** - `zip`, `total`, `count`, `stores` [{`position`, `store_id`, `store_number`, `name`, `address` {`line1`, `line2`, `city`, `state`, `zip`, `country`}, `phone`, `latitude`, `longitude`, `distance_miles`, `closed`, `timezone`, `hours` [{`day`, `open`, `close`, `closed`}], `holiday_hours`, `amenities`, `services` {`ebt`, `wic`, `atm`, `propane`, `ice`, `refrigerated_frozen`, `bill_pay`, `helium`, `water_machine`, `guest_wifi`, `adult_beverages`, `tobacco`}, `store_pickup`, `pickup_and_delivery`, `slug`, `url`}].
- **store** - `slug`, `level` (`state`, `city` or `store`); a state: `cities` [{`name`, `slug`, `url`, `store_count`}]; a city: `stores`; a store: `store` {`store_id`, `store_number`, `name`, `address`, `phone`, `latitude`, `longitude`, `closed`, `timezone`, `hours`, `holiday_hours`, `amenities`, `services`, `store_pickup`, `pickup_and_delivery`, `slug`, `url`, `nearby_stores` [{`store_number`, `address`, `closed`, `slug`, `url`}]}.
- **reviews** - `item_id`, `item` {`name`, `url`}, `rating`, `review_count`, `rating_breakdown` [{`stars`, `count`}], `recommended_count`, `not_recommended_count`, `total`, `count`, `sort` (`newest`), `reviews` [{`id`, `rating`, `rating_range`, `title`, `text`, `date`, `recommended`, `syndicated`, `syndication_source`, `badges`, `secondary_ratings` [{`name`, `value`, `range`}], `helpful_votes`, `unhelpful_votes`, `has_photos`, `responses` [{`text`, `date`}]}].
- **coupons** - `category`, `query`, `total`, `count`, `coupons` [{`id`, `offer`, `brand`, `description`, `terms`, `categories`, `offer_type`, `state`, `available_from`, `available_until`, `redeemable_from`, `expires`, `retailer_exclusive`, `badges`, `image`}].
- **weekly-ad** - `store_number`, `store` {`store_number`, `address`, `city`, `state`, `zip`}, `flyers` [{`id`, `name`, `type`, `valid_from`, `valid_to`}], `ad` (the flyer shown), `count`, `items` [{`name`, `brand`, `pre_price_text`, `price_text`, `post_price_text`, `sale_story`, `description`, `disclaimer`, `valid_from`, `valid_to`, `categories`, `in_store_only`, `page`}].

Prices are decimals in USD. Hours are 24-hour clock, the store's local time. A case pack, case price or minimum the site gives as 0 is `null`, never computed. `upcs` are zero-padded as Family Dollar gives them.

## Guardrails

- Name the store "Family Dollar (familydollar.com)" on first mention and give every price in USD. Family Dollar is its own company; describe it on its own terms.
- Prices: `price`, `list_price`, `sale_price`, `case_price`, `store_price`, weekly ad text and coupon text are "as shown by Family Dollar" at the `fetched_at` time. Report each figure as the site gave it, side by side when the user asks; do not compute a difference between them, do not apply a coupon or an ad offer to a price, and do not call an item cheap or a bargain beyond the site's own words. Quote ad and coupon text exactly as printed.
- Stock: report units only as `/store-stock` shows them, for the one store asked. Never extend one store's units to other stores, never infer store stock from `in_stock_online`, and give a ship-to-store date only as the `eta` the page gave.
- Weekly ad: say that weekly ad prices are regional and name the store the ad was read for.
- Use: keep every use descriptive - answering the user's own question about an item, a category, a store, its stock, a coupon or the weekly ad at the moment they ask. Family Dollar's terms of use prohibit using any robot, spider or other automatic device to access the site for any purpose, including monitoring or copying any of its material, without prior written consent. Do not store the answers, build a collection of items, prices, stock, coupons or ads from them, republish or resell them, track prices or stock over time, or feed them into any model or dataset. Scavio does not store Family Dollar data: each call fetches the public page at the moment the request asks for it, with no response cache. Read the current terms for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and `item_id`; do not republish photos, product descriptions or review text at length.
- Reviews: never name or describe a reviewer; the API returns none.
- Never fabricate prices, item numbers, UPCs, units, store details, coupon terms or counts. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search, no `q` and no `deals`, or a `category` that is not digits; on category, a missing `category`, or one that is not a `dimension_id`, an `fd-` id or a familydollar.com category link; a `page` outside 1-200, a `page_size` outside 1-48, a `sort` or `deals` not in the list, more than 10 `filters` or a filter that is not digits, a `rating` outside 1-4, a `min_price` above `max_price`, or a `max_price` of 0.05 or less; on product, online-stock, store-stock and reviews, neither or both of `item_id` and `url`, an `item_id` that is not `FD` and digits (a UPC is refused), or a link that is not a familydollar.com product link; on store-stock, a missing `store_id` or one that is not digits; on stores, a missing `zip`; on store, neither or both of `url` and `slug`, or a link that is not a Family Dollar store directory page; on coupons, a `category` that is not an `fd-` department id or `STOREWIDE`; on weekly-ad, a missing `store_number` or `store_id`; a `state` that is not two letters; a `country` other than `us` or a `language` other than `en`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown item number, an unknown category, an unknown item or store on store-stock, a ZIP the store finder does not know, a state, city or store the directory does not list, or a weekly ad store number Family Dollar does not know.
- A `brand` or `price_point` the listing does not offer is not an error: the answer has no items, a note says so, and `resolved_filters[].other_spellings` lists the facet values that contain the word.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=family-dollar-api).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`.
- Search, category, categories, product, online-stock and store answer in 1-5 seconds; store-stock, stores, reviews, coupons and weekly-ad take about 15-30 seconds. Allow a client timeout of 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.familydollar.search({ q: "paper towels" });
const { data: item } = await scavio.familydollar.product({ item_id: "FD3000628" });
const { data: near } = await scavio.familydollar.stores({ zip: "79603" });
const store = near.stores[0];
const { data: units } = await scavio.familydollar.storeStock({ item_id: "FD3000628", store_id: store.store_id });
const { data: ad } = await scavio.familydollar.weeklyAd({ store_number: store.store_number, store_id: store.store_id });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.familydollar.search(...)`, `category`, `categories`, `product`, `online_stock`, `store_stock`, `stores`, `store`, `reviews`, `coupons` and `weekly_ad`, with the same parameter names as keyword arguments except `q`, which Python takes as `query` (search, category, coupons): `client.familydollar.search(query="paper towels")`. In JavaScript the methods are `onlineStock`, `storeStock` and `weeklyAd`, and the key stays `q`.

## MCP

The Scavio MCP server exposes all 11 endpoints as tools: `search_familydollar`, `get_familydollar_category`, `get_familydollar_categories`, `get_familydollar_product`, `get_familydollar_online_stock`, `get_familydollar_store_stock`, `get_familydollar_stores`, `get_familydollar_store`, `get_familydollar_reviews`, `get_familydollar_coupons` and `get_familydollar_weekly_ad`. Family Dollar is opt-in: add `familydollar` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,familydollar"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/familydollar-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=family-dollar-api), [category](https://scavio.dev/docs/familydollar-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=family-dollar-api), [categories](https://scavio.dev/docs/familydollar-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=family-dollar-api), [product](https://scavio.dev/docs/familydollar-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=family-dollar-api), [online stock](https://scavio.dev/docs/familydollar-online-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=family-dollar-api), [store stock](https://scavio.dev/docs/familydollar-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=family-dollar-api), [stores](https://scavio.dev/docs/familydollar-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=family-dollar-api), [store](https://scavio.dev/docs/familydollar-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=family-dollar-api), [reviews](https://scavio.dev/docs/familydollar-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=family-dollar-api), [coupons](https://scavio.dev/docs/familydollar-coupons?utm_source=agent-skills&utm_medium=skill&utm_campaign=family-dollar-api), [weekly ad](https://scavio.dev/docs/familydollar-weekly-ad?utm_source=agent-skills&utm_medium=skill&utm_campaign=family-dollar-api). Platform page: [scavio.dev/familydollar-api](https://scavio.dev/familydollar-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=family-dollar-api).
