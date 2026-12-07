---
name: blains-farm-and-fleet-api
description: Blain's Farm & Fleet API for Blain's Farm & Fleet (farmandfleet.com, one US store; USD; stores in Wisconsin, Illinois, Iowa and Michigan) - what an item costs at Farm & Fleet and how many units Blain's itself shows on hand at one store, with the aisle, as shown by Blain's Farm & Fleet - the price as shown with the site's own label (Today's Price, Clearance), regular price, the was price and the site's own savings words next to a sale price, promotional prices with the site's own start and end times, the site's EXACT online units and online status, and at one store the site's EXACT units on hand, units offered for store pickup, the aisle, the site's not-carried flag, the store it names as nearest with stock and the incoming stock it lists (on 2026-12-07 the Men's Mid Chore Waterproof Insulated Rubber Boots by The Original Muck Boot Company, Blain number 725537, showed $124.99 labeled Today's Price with 56 units online, and 2 units on hand in aisle B10 at the Madison, WI store 22); keyword search, category pages and the site's Today's Deals page by its own Current Offers (clearance, on sale, rewards offer, special offer, free shipping), 60 items per page up to page 200, in the site's six sorts with the site's own filters and their counts (category, brand, current offers, size, price range, color, rating, gender and more), Blain number, manufacturer item number, rating, review count and the site's own best seller, new, clearance and sponsored flags; one product with GTIN, specifications, key attributes, promotions, every size or color as its own Blain number, the 10 newest reviews the page carries and the site's own popularity figures exactly as shown (for example 5+ in carts now); every store (45) by state or nearest a US ZIP code with address, published phone and the store's weekly hours. 6 endpoints, 2 credits each. US store only, no review paging, no reviewer names, no search suggestions, no questions and answers; a price the page hides is never returned.
version: 1.0.0
tags: blains-farm-and-fleet, blains, farm-and-fleet, farmandfleet, farmandfleet-com, farm-and-fleet-api, blains-farm-and-fleet-api, farm-and-fleet-store-stock, farm-and-fleet-stock-checker, farm-and-fleet-inventory, farm-and-fleet-aisle, farm-and-fleet-prices, farm-and-fleet-deals, farm-and-fleet-clearance, farm-and-fleet-search, farm-and-fleet-stores, farm-and-fleet-store-locator, farm-and-fleet-store-hours, farm-store, farm-supply, pet-food, animal-feed, work-boots, outdoor-power-equipment, automotive, hardware, store-stock, store-inventory, store-locator, product-search, product-data, gtin, us-retail, usd, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/farmandfleet-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=blains-farm-and-fleet-api
---

# Blain's Farm & Fleet API - Store Stock Units, Aisle, Prices, Deals

Read Blain's Farm & Fleet (farmandfleet.com), the US farm, home and outdoor store with stores in Wisconsin, Illinois, Iowa and Michigan: keyword search, category pages, the site's Today's Deals page, one product, an item's units at one store with the aisle, and every store. All 6 endpoints return structured JSON and cost 2 credits each.

This skill covers the one US store, in USD (`country` accepts `us` only). Scavio is not affiliated with or endorsed by Blain's Farm & Fleet; this skill reads the public pages of the store on request.

**The job this skill is for: what an item costs at Blain's Farm & Fleet, and how many units the site itself shows on hand at one store and in which aisle, as shown by Blain's Farm & Fleet.** Grid rows carry `blain_number`, `name`, `brand`, `mfg_item_number`, `current_price`, `regular_price`, `price_label`, `original_price`, `savings_text`, the site's `clearance`, `on_sale`, `best_seller`, `new` and `sponsored` flags, `rating`, `review_count` and the site's exact `online_units`. `/product` adds `gtin13`, specifications, key attributes, promotions, `online_status`, the item's sizes and colors as `variants`, up to 10 reviews and the site's `popularity` figures. `/store-stock` returns, at one store, the site's exact `store_units` on hand, `store_pickup_units`, the `aisle`, `not_carried_in_store`, `nearest_in_stock` and `incoming_stock`, with the store's own record.

Six limits shape every answer, so say them plainly:
- **Prices are as shown by Blain's Farm & Fleet.** `current_price` and `price_text` are the price the page shows today, `regular_price` its regular price, `original_price` the was price it shows next to a sale price, and `price_label` (`Today's Price`, `Clearance`) and `savings_text` (`You Save 6.44 (50% Off)`) the site's own words. `promo_price` is a promotional price the page data gives with the site's own `promo_start` and `promo_end` times, which can be in the future. Scavio computes no saving and no percentage.
- **A price the page hides is never returned.** For some items the page shows no price and says, for example, `See Price In Cart` or `See Lower Price in Cart`. Then `price_hidden` is true, `price_hidden_text` carries those words, `map_safe_price` is the price the page does show, and every other price field (`current_price`, `price_text`, `regular_price`, `original_price`, the price ranges, `savings_text`, `promo_price`) is null. Scavio does not reveal the hidden price.
- **Units are the site's own figures.** `online_units`, `store_units` and `store_pickup_units` are Blain's own exact figures as the page gives them; `online_status`, `not_carried_in_store`, `nearest_in_stock` and `incoming_stock` (units with the site's own delay in days, never a date) are the site's own. When the site hides an item's stock, the units are null. Scavio derives nothing from them and totals nothing.
- **Every size or color is its own item.** Each has its own Blain number, price and units. `variants` lists the group's items with their options; send one as `blain_number` for its own price and units.
- **Popularity is the site's own figures as shown, never sales.** `popularity.shown` is what the product page shows (`5+ in carts now`, `10+ purchased this week`), with `orders_past_week` and `carts_past_day` as the site's own display values (`5+`). They are not exact counts and not sales figures; null when the page shows none.
- **Reviews are the 10 newest only.** `/product` returns up to the 10 newest reviews the product page carries (date, rating, title, text) with the site's `rating` and `review_count`. Older reviews are not offered, and reviewer names are never returned.

Not available: other countries, search box suggestions, a separate reviews endpoint, review paging, questions and answers, the long marketing description, price history, orders, carts and checkout.

Why not the official API: Blain's Farm & Fleet offers no public developer API for product or store data. This skill reads the public pages of farmandfleet.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Blain's Farm & Fleet by keyword with prices as shown, the site's own price labels, ratings and online units
- Browse a Blain's Farm & Fleet category page (e.g. dog-food, chainsaws, work-boots) by the site's six sorts and its own filters (brand, size, price range, color, rating and more)
- List the site's Today's Deals by its own Current Offers: clearance, on sale, rewards offer, special offer or free shipping
- Read one Blain's Farm & Fleet product: GTIN, manufacturer item number, specifications, promotions, sizes and colors, the 10 newest reviews and the site's own popularity figures
- Check how many units of an item a Farm & Fleet store has on hand, in which aisle, and which store the site names as nearest with stock
- Find Blain's Farm & Fleet stores by state or nearest a ZIP code, with address, published phone and hours

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=blains-farm-and-fleet-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=blains-farm-and-fleet-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Blain's Farm & Fleet call costs 2 credits, so 50 credits cover up to 25 calls.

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
| `POST /api/v1/farmandfleet/search` | Keyword search: 60 items per page in one of the site's six sorts, with the site's own filters and their counts, prices as shown and online units | 2 |
| `POST /api/v1/farmandfleet/category` | The items of one category page by slug or link, with the same pages, sorts and filters | 2 |
| `POST /api/v1/farmandfleet/deals` | The site's Today's Deals page by its own Current Offers (clearance, on sale, rewards offer, special offer, free shipping), with the same pages, sorts and filters | 2 |
| `POST /api/v1/farmandfleet/product` | One item by Blain number or link: GTIN, specifications, key attributes, promotions, prices as shown, online units and status, sizes and colors, the 10 newest reviews and the site's own popularity figures | 2 |
| `POST /api/v1/farmandfleet/store-stock` | At one store: the site's exact units on hand and for pickup and the aisle of one item (or of a search's items), the not-carried flag, nearest store with stock, incoming stock and the store's own record | 2 |
| `POST /api/v1/farmandfleet/stores` | Every store (45), by state or nearest first from a US ZIP code: address, map point and published phone, with the weekly hours the store list gives | 2 |

## Workflow

1. **Find the item.** `/search` with `query`, `/category` with a `slug` (e.g. `dog-food`), or `/deals` with an `offer` (e.g. `clearance`). Narrow with `filters` built from the answer's own `facets`.
2. **Read one product.** `/product` with a row's `blain_number` (e.g. `725537`). Each size or color in `variants` has its own Blain number.
3. **Find a store.** `/stores` with a `state` (`WI`, `IL`, `IA` or `MI`) or a US `zip`, for each store's `store_number`.
4. **Check units at the store.** `/store-stock` with the `store` number and the `blain_number`; or with the `store` and a `query` for a search's items with their units and aisle at that store.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords, 1-100 characters, e.g. `muck boots` |
| `slug` | category (send `slug` or `url`) | A category page's slug as the site links it (`/<slug>/`), e.g. `dog-food`, `chainsaws`, `work-boots` |
| `url` | category | Or a Blain's Farm & Fleet category link (`https://www.farmandfleet.com/<slug>/`). Its sort, page and filters are kept unless you send your own |
| `offer` | deals | `clearance`, `on_sale`, `rewards_offer`, `special_offer` or `free_shipping` (the site's own values `Clearance`, `On Sale`, `Rewards Offer`, `Special Offer`, `Free Shipping` also work), or a list of them: items in any of them. Default: all five, as the site's own Today's Deals link |
| `sort` | search, category, deals, store-stock with `query` | `best_match` (default, the page's own order), `best_sellers`, `highest_rated`, `name_asc`, `price_asc` or `price_desc` (the site's six sorts) |
| `page` | search, category, deals, store-stock with `query` | Page number, 60 items per page, 1-200 (default 1) |
| `filters` | search, category, deals, store-stock with `query` | The site's own filters: `facets[].param` of an answer -> one `facets[].options[].value` or a list of them, as returned (plain text), e.g. `{"brand": ["Royal Canin"], "offer_category": "On Sale"}`. Several values of one facet match any of them. Up to 10 facets and 20 values per facet |
| `blain_number` | product, store-stock (send `blain_number` or `url`) | The item's Blain number, digits only, `items[].blain_number` of a grid or `variants[].blain_number` of a product, e.g. `"725537"` |
| `url` | product, store-stock | Or a Blain's Farm & Fleet product link (`https://www.farmandfleet.com/products/<Blain number>-<name>.html`) |
| `store` | store-stock (required) | A store number, `stores[].store_number` of stores, e.g. `"22"` (Madison, WI) |
| `query` | store-stock | Instead of `blain_number` / `url`: keywords, for a search's items with their units and aisle at the store (`sort`, `page` and `filters` as in search) |
| `state` | stores | Only stores in this state: `WI`, `IL`, `IA` or `MI` |
| `zip` | stores | A 5-digit US ZIP code: stores nearest first, with their straight-line distance |
| `max_stores` | stores | With `zip` only: how many of the nearest stores, 1-50 (default 10) |
| `country` | every endpoint | Optional, `us` only (the default) |

Send Blain numbers, store numbers and ZIP codes as strings. `/stores` with no `state` or `zip` lists every store.

## Examples

### Search

`/search` with `{"query": "muck boots"}`: `total` 16, `page_size` 60, `total_pages` 1, `has_more` false, 11 `facets`. The first row, abridged, as shown by Blain's Farm & Fleet:

```json
{
  "blain_number": "725527",
  "name": "Men's Hi Chore Waterproof Insulated Rubber Boots",
  "brand": "The Original Muck Boot Company",
  "mfg_item_number": "CHH-000A-6",
  "current_price": 129.99,
  "regular_price": 129.99,
  "price_text": "129.99",
  "price_label": null,
  "original_price": null,
  "savings_text": null,
  "price_hidden": false,
  "map_safe_price": 129.99,
  "clearance": false,
  "on_sale": false,
  "promo_price": 119.99,
  "promo_start": "2026-12-10T06:00:00-06:00",
  "promo_end": "2026-12-20T23:59:59-06:00",
  "shipping_message": "$5.99 shipping - limited time only",
  "best_seller": true,
  "sponsored": false,
  "sold_out": false,
  "rating": 4.3,
  "review_count": 492,
  "options_available": ["9 sizes available"],
  "colors": ["Black"],
  "online_units": 72
}
```

The `promo_price` here starts on a later date the page data gives (`promo_start`): today's price is `current_price`. One facet, as returned:

```json
{ "param": "brand", "name": "Brand", "type": "checkbox", "options": [{ "value": "The Original Muck Boot Company", "label": "The Original Muck Boot Company", "count": 5, "selected": false }, { "value": "Northside", "label": "Northside", "count": 4, "selected": false }] }
```

Send it back as `{"query": "muck boots", "filters": {"brand": ["The Original Muck Boot Company"]}}`. Some facet values are the site's codes with a readable `label` (category `0106030602` is "Men's Rubber Boots", price range `4` is "$50 to $100"): send the `value`. A keyword the site sends to a category page answers that page's items with the requested sort, page and filters, and `redirected_to` names the page.

### Category

`/category` with `{"slug": "dog-food", "sort": "price_asc", "page": 2}`: `total` 757, `total_pages` 13, `count` 60, `has_more` true. Five rows on that page have a price the page hides. One of them, abridged:

```json
{
  "blain_number": "1336090",
  "name": "Chicken and Rice Formula Pate Can Dog Food, 13.2 oz, High-Protein Wet Food",
  "brand": "Victor",
  "current_price": null,
  "price_text": null,
  "price_hidden": true,
  "price_hidden_text": "See Lower Price in Cart",
  "map_safe_price": 3.29,
  "online_units": 222
}
```

Report such an item as the page shows it: `$3.29` with the site's note "See Lower Price in Cart". Do not present any other field as the price in the cart. A slug without a product grid is a charged `404`.

### Deals

`/deals` with `{"offer": "clearance", "sort": "price_asc"}`: `offers` ["clearance"], `total` 42, `count` 42. A row with a was price, abridged, as shown by Blain's Farm & Fleet:

```json
{ "blain_number": "520857", "name": "FLEX PIPE KIT", "brand": "Walker Exhaust", "current_price": 6.44, "regular_price": 12.88, "original_price": 12.88, "savings_text": "You Save 6.44 (50% Off)", "clearance": true, "on_sale": true, "online_units": 2 }
```

The deals answer's own `offer_category` facet carries the site's counts for every offer (on 2026-12-07: Clearance 42, On Sale 7874, Rewards Offer 1732, Special Offer 796, Free Shipping 1005). Several offers: `{"offer": ["on_sale", "rewards_offer"]}`. Rewards Offer prices and offers are for members of the site's rewards program.

### Product

`/product` with `{"blain_number": "725537"}`. Abridged, as shown by Blain's Farm & Fleet:

```json
{
  "requested": "725537",
  "blain_number": "725537",
  "name": "Men's Mid Chore Waterproof Insulated Rubber Boots",
  "brand": "The Original Muck Boot Company",
  "mfg_item_number": "CHM-000A-6",
  "gtin13": "0664911300033",
  "department": "Men's Rubber Boots",
  "key_attributes": [{ "name": "Color", "value": "Black" }, { "name": "Footwear Closure Type", "value": "Slip On" }, { "name": "Shoe Size", "value": "6" }],
  "current_price": 124.99,
  "regular_price": 124.99,
  "price_text": "$124.99",
  "price_label": "Today's Price",
  "price_hidden": false,
  "selling_price": 124.99,
  "promotions": [{ "title": "$5.99 Shipping on Clothing & Footwear Orders", "text": "$5.99 Shipping on All Clothing & Footwear Orders", "rewards_offer": false, "bogo": false }],
  "online_units": 56,
  "online_status": "In Stock",
  "ship_message": "Usually ships within 24 hours",
  "pickup_available": true,
  "local_delivery_available": true,
  "prop65_warning": true,
  "rating": 4.3,
  "review_count": 245,
  "reviews": [{ "date": "2026-11-10", "rating": 5, "title": null, "text": "Great for farming and everyday use. Holds up to weather conditions." }],
  "popularity": { "orders_past_week": null, "carts_past_day": "5+", "shown": ["5+ in carts now"] },
  "variant_selectors": [{ "name": "Color", "values": ["Black"] }, { "name": "Shoe Size", "values": ["6", "7", "8", "9", "10", "11", "12", "13", "14"] }],
  "variants": [
    { "blain_number": "725537", "options": { "Shoe Size": "6" }, "requested": true },
    { "blain_number": "725538", "options": { "Shoe Size": "7" }, "requested": false }
  ]
}
```

The sample carries 10 reviews and 9 `variants` (sizes 6 to 14), each with its own Blain number and `url`. The product also carries `group_url`, `image`, `images`, `features`, `specifications`, `warranty`, `available_online`, `in_store_only`, `qty_min`, `qty_max`, `order_by_date` and `arrival_date`. Say "5+ in carts now, as shown by Blain's Farm & Fleet", never a number of sales. An unknown Blain number is a charged `404`.

### Store stock

`/store-stock` with `{"store": "22", "blain_number": "725537"}`. The item at the Madison, WI store, abridged, as shown by Blain's Farm & Fleet:

```json
{
  "store_number": "22",
  "product": {
    "blain_number": "725537",
    "name": "Men's Mid Chore Waterproof Insulated Rubber Boots",
    "current_price": 124.99,
    "price_label": "Today's Price",
    "store_units": 2,
    "store_pickup_units": 2,
    "aisle": "B10",
    "not_carried_in_store": false,
    "nearest_in_stock": null,
    "incoming_stock": [],
    "online_units": 56,
    "online_status": "In Stock",
    "pickup_available": true
  }
}
```

The store's own record comes with it:

```json
{
  "store_number": "22",
  "name": "Blain's Farm & Fleet of Madison",
  "address": "2202 South Stoughton Road",
  "city": "Madison",
  "state": "WI",
  "postal_code": "53716",
  "phone": "(608) 221-3851",
  "auto_center_phone": "(608) 221-3852",
  "hours": [{ "days": "Mon-Sat", "hours": "8:00 AM to 8:00 PM" }, { "days": "Sunday", "hours": "9:00 AM to 6:00 PM" }],
  "auto_center_hours": [{ "days": "Mon-Sat", "hours": "8:00 AM to 6:00 PM" }, { "days": "Sunday", "hours": "9:00 AM to 6:00 PM" }]
}
```

(The product also carries `gtin13`, `regular_price`, `original_price`, `savings_text`, the hidden-price fields, `variants` and more; the store also carries `sub_name`, `address2`, `coming_soon` and `url`.) `incoming_stock` lists the units the site shows on the way as `[{units, delay_in_days}]`; no date is computed. A search's items at one store: `{"store": "22", "query": "muck boots"}` answers the search grid with `store_units`, `store_pickup_units` and `aisle` on every row. An unknown store number or Blain number is a charged `404`.

### Stores

`/stores` with `{"state": "WI"}`: `count` 16 (Dodgeville, Janesville, Watertown, Waukesha, Sturtevant, Platteville, Rice Lake, Chippewa Falls, Madison, Monroe, La Crosse, Baraboo, Oak Creek, Verona, Grafton, Rhinelander). The first store:

```json
{
  "store_number": "2",
  "name": "Blain's Farm & Fleet of Dodgeville, WI",
  "address": "4894 County Road YZ",
  "city": "Dodgeville",
  "state": "WI",
  "postal_code": "53533",
  "latitude": 42.98291,
  "longitude": -90.10555,
  "phone": "(608) 935-2753",
  "url": "https://www.farmandfleet.com/stores/blains-farm-and-fleet-of-dodgeville-wisconsin/"
}
```

The answer's `hours` are the weekly hours the store list gives for its stores (`[{day, opens, closes}]`, e.g. Monday `08:00:00` to `20:00:00`); one store's own hours and its auto center's come with `/store-stock`. Nearest first: `{"zip": "53716", "max_stores": 3}` adds `distance_miles`, the straight-line distance from the ZIP code's center to the store, computed by Scavio.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def farmandfleet(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/farmandfleet/{endpoint}", headers=HEADERS, json=body, timeout=60)
    r.raise_for_status()
    return r.json()

# 1. Search, then narrow by one brand from the answer's own facets (2 credits each)
res = farmandfleet("search", {"query": "muck boots"})["data"]
print(res["total"], [(f["param"], [o["value"] for o in f["options"][:3]]) for f in res["facets"][:3]])
res = farmandfleet("search", {"query": "muck boots", "filters": {"brand": ["The Original Muck Boot Company"]}})["data"]
print([(i["blain_number"], i["name"], i["current_price"], i["price_hidden_text"], i["online_units"]) for i in res["items"][:5]])

# 2. Today's clearance items, lowest price first (2 credits)
deals = farmandfleet("deals", {"offer": "clearance", "sort": "price_asc"})["data"]
print(deals["total"], [(i["name"], i["current_price"], i["original_price"], i["savings_text"]) for i in deals["items"][:5]])

# 3. One product with its sizes and the site's own popularity figures (2 credits)
item = farmandfleet("product", {"blain_number": "725537"})["data"]
print(item["name"], item["current_price"], item["online_units"], item["popularity"], [v["blain_number"] for v in item["variants"]])

# 4. Units on hand and the aisle at the Madison, WI store (2 credits)
stock = farmandfleet("store-stock", {"store": "22", "blain_number": "725537"})["data"]
p = stock["product"]
print(stock["store"]["name"], p["store_units"], p["store_pickup_units"], p["aisle"], p["nearest_in_stock"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Blain's Farm & Fleet"; on store-stock `store` is the store's record), `country`, `currency` (`USD`) and `notes` that restate the limits.

- **search** - `query`, `sort`, `page`, `page_size` (60), `total`, `total_pages`, `has_more`, `count`, `redirected_to`, `list_name`, `heading`, `did_you_mean`, `filters` [{`param`, `values`}], `items` [{`blain_number`, `name`, `brand`, `mfg_item_number`, `upc`, `url`, `image`, `current_price`, `regular_price`, `price_text`, `price_prefix`, `price_suffix`, `price_label`, `original_price`, `savings_text`, `low_price`, `high_price`, `low_regular_price`, `high_regular_price`, `price_hidden`, `price_hidden_text`, `map_safe_price`, `call_store_for_price`, `clearance`, `on_sale`, `some_variants_on_sale`, `promo_price`, `promo_start`, `promo_end`, `promotion`, `flag_text`, `bogo_text`, `shipping_message`, `delivery_message`, `new`, `best_seller`, `highest_rated`, `sponsored`, `coming_soon`, `sold_out`, `discontinued`, `out_for_season`, `rating`, `review_count`, `options_available`, `colors`, `online_units`, `store_units`, `store_pickup_units`, `aisle`, `qty_min`, `qty_max`, `qty_interval`, `order_by_date`, `arrival_date`}], `facets` [{`param`, `name`, `type`, `options` [{`value`, `label`, `count`, `selected`, `path`}]}], `sorts` [{`sort`, `label`, `selected`}].
- **category** - `slug`, `url`, and the same grid fields as search.
- **deals** - `offers`, and the same grid fields as search.
- **product** - `requested`, `blain_number`, `name`, `brand`, `mfg_item_number`, `gtin13`, `url`, `group_url`, `department`, `image`, `images`, `features`, `key_attributes` [{`name`, `value`}], `specifications` [{`name`, `value`}], `warranty`, the price fields of a grid row, `selling_price`, `promotions` [{`title`, `text`, `rewards_offer`, `bogo`}], `flag_text`, `online_units`, `online_status`, `ship_message`, `sold_out`, `coming_soon`, `new`, `discontinued`, `available_online`, `pickup_available`, `local_delivery_available`, `in_store_only`, `stock_message`, `qty_min`, `qty_max`, `qty_interval`, `order_by_date`, `arrival_date`, `prop65_warning`, `rating`, `review_count`, `reviews` [{`date`, `rating`, `title`, `text`}], `popularity` {`orders_past_week`, `carts_past_day`, `shown`} or null, `variant_selectors` [{`name`, `values`}], `variants` [{`blain_number`, `options`, `url`, `requested`}].
- **store-stock (an item)** - `requested`, `store_number`, `store` {`store_number`, `name`, `sub_name`, `address`, `address2`, `city`, `state`, `postal_code`, `phone`, `auto_center_phone`, `hours` [{`days`, `hours`}], `auto_center_hours` [{`days`, `hours`}], `coming_soon`, `url`}, `product` {`blain_number`, `name`, `brand`, `mfg_item_number`, `gtin13`, `url`, `current_price`, `regular_price`, `price_text`, `price_prefix`, `price_label`, `original_price`, `savings_text`, `price_hidden`, `price_hidden_text`, `map_safe_price`, `clearance`, `on_sale`, `store_units`, `store_pickup_units`, `aisle`, `not_carried_in_store`, `nearest_in_stock`, `incoming_stock` [{`units`, `delay_in_days`}], `online_units`, `online_status`, `pickup_available`, `local_delivery_available`, `sold_out`, `coming_soon`, `order_by_date`, `arrival_date`, `variants`}.
- **store-stock (a query)** - `query`, `store_number`, `store`, and the same grid fields as search, with `store_units`, `store_pickup_units` and `aisle` filled on every row.
- **stores** - `state`, `zip`, `count`, `stores` [{`store_number`, `name`, `address`, `city`, `state`, `postal_code`, `latitude`, `longitude`, `phone`, `url`, `distance_miles`}], `hours` [{`day`, `opens`, `closes`}].

Prices are decimals in USD. `distance_miles` appears only when a `zip` is sent. `store_units`, `store_pickup_units` and `aisle` are null outside `/store-stock`.

## Guardrails

- Name the store "Blain's Farm & Fleet (farmandfleet.com)" on first mention ("Farm & Fleet" after that) and give every price in USD. This skill covers the one US store; do not offer it for other countries or other retailers. Never call it an official or Blain's Farm & Fleet API, and never suggest that Blain's Farm & Fleet is involved: Scavio is not affiliated with or endorsed by Blain's Farm & Fleet.
- Prices: every price, label, savings text, promotion and flag is "as shown by Blain's Farm & Fleet" at the `fetched_at` time. Report a price and its was price side by side when asked; do not compute a difference or a percentage yourself (quote `savings_text` when the site gives one), and do not describe an item as a bargain in your own words. A `promo_price` whose `promo_start` is later than `fetched_at` is not today's price.
- Hidden prices: when `price_hidden` is true, say the page shows `map_safe_price` with the site's own `price_hidden_text`. Never state, estimate or hint at the hidden price, and never present `regular_price` or any other field as the price in the cart.
- Figures: `online_units`, `store_units` and `store_pickup_units` are Blain's own figures as given. Quote them as the site's figures; never add them up across stores, items or sizes, and never derive demand or sell-through from them. `incoming_stock` is units with the site's own delay in days: never turn it into a date.
- Popularity: quote `popularity.shown` word for word as Blain's Farm & Fleet's own figures. Never call them sales, never turn `5+` into a number, and never total or compare them as counts.
- Stock: units are a snapshot at the `fetched_at` time, not a hold or a guarantee that an item will be on the shelf.
- Reviews: quote ratings and review text as shown; say that only the 10 newest are returned; never name a reviewer, and never summarize the reviews into themes of your own as if the site said them.
- Use: keep every use descriptive - answering the user's own question about an item, its units and aisle at a store, a store, or today's deals at the moment they ask. Scavio does not store Blain's Farm & Fleet data: each call fetches the public page at the moment the request asks for it, with no response cache. Blain's Farm & Fleet's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and Blain number; do not link deep into farmandfleet.com pages, and do not republish product images, descriptions or review text at length.
- Never fabricate prices, Blain numbers, units, aisles, store details or ratings. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search, a missing `query` or one over 100 characters; on search, category, deals and store-stock with `query`, a `sort` not in the list, a `page` outside 1-200, or `filters` that are not an object of facet params to text values (a value with a comma directly followed by a character must be sent as two values); on category, neither or both of `slug` and `url`, or a link that is not a category link; on deals, an `offer` not in the list or more than 5; on product and store-stock, neither or both of `blain_number` and `url`, a Blain number that is not 3-9 digits, or a link that is not a product link; on store-stock, a missing `store` or one that is not a 1-3 digit store number, neither or both of an item and a `query`, or `sort`, `page` or `filters` sent with an item; on stores, a `state` that is not a 2-letter code, a `zip` that is not a known 5-digit US ZIP code, or `max_stores` without `zip` or outside 1-50; any `country` other than `us`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown Blain number or store number, or a category slug without a product grid.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=blains-farm-and-fleet-api).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`. Wait and ask again.
- Calls usually answer in a few seconds. A standard client timeout of 60 s is enough.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.farmandfleet.search({ query: "muck boots" });
const { data: cat } = await scavio.farmandfleet.category({ slug: "dog-food", sort: "price_asc", page: 2 });
const { data: deals } = await scavio.farmandfleet.deals({ offer: "clearance", sort: "price_asc" });
const { data: item } = await scavio.farmandfleet.product({ blain_number: "725537" });
const { data: stock } = await scavio.farmandfleet.storeStock({ store: "22", blain_number: "725537" });
const { data: near } = await scavio.farmandfleet.stores({ state: "WI" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.farmandfleet.search(...)`, `category`, `deals`, `product`, `store_stock` and `stores`, with the same parameter names as keyword arguments: `client.farmandfleet.search(query="muck boots")`, `client.farmandfleet.product(blain_number="725537")`, `client.farmandfleet.store_stock(store="22", blain_number="725537")`.

## MCP

The Scavio MCP server exposes all 6 endpoints as tools: `search_farmandfleet`, `get_farmandfleet_category`, `get_farmandfleet_deals`, `get_farmandfleet_product`, `get_farmandfleet_store_stock` and `get_farmandfleet_stores`. Blain's Farm & Fleet is opt-in: add `farmandfleet` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,farmandfleet"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/farmandfleet-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=blains-farm-and-fleet-api), [category](https://scavio.dev/docs/farmandfleet-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=blains-farm-and-fleet-api), [deals](https://scavio.dev/docs/farmandfleet-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=blains-farm-and-fleet-api), [product](https://scavio.dev/docs/farmandfleet-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=blains-farm-and-fleet-api), [store stock](https://scavio.dev/docs/farmandfleet-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=blains-farm-and-fleet-api), [stores](https://scavio.dev/docs/farmandfleet-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=blains-farm-and-fleet-api). Platform page: [scavio.dev/farmandfleet-api](https://scavio.dev/farmandfleet-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=blains-farm-and-fleet-api).
