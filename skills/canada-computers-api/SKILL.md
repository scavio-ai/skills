---
name: canada-computers-api
description: Canada Computers API for Canada Computers & Electronics' own online store in Canada (PC components, graphics cards, CPUs, SSDs, laptops, monitors and networking; prices in CAD, store text in English or French) - what a graphics card, CPU, SSD, laptop or monitor costs today as shown by Canada Computers, the price, the struck regular price and the saving it shows, clearance and open box flags, the member deal flag (member prices are shown only after sign-in and are never returned), in-store savings, coupons, promotion text, rating and review count, the online and in-store availability messages as shown, and for one product the saving and sale end shown, the linked open box or new listing with its price, protection plan prices, return and warranty periods, specs, the rating with its star distribution and the units shown online and at each of its 42 stores in Quebec, Ontario, Nova Scotia, Alberta and British Columbia, with store code, address and today's and tomorrow's hours (on 2026-12-13 the search rtx 5070 narrowed to ASUS counted 42 items over 4 pages by Canada Computers' figure; the internal SSDs category 1291 listed 182 items over 16 pages, among them the WD Black SN850X 2TB at 649.99 CAD beside a regular price of 759.99 with a saving of 110 (14%) shown, on clearance; the ASUS Prime GeForce RTX 5070 12GB, id 268300, read 1309.99 CAD, its open box listing 1244.49, 10+ units shown online and units shown at each of the 42 stores, 4 at Montreal). Store search and category listings, 12 items a page, in Canada Computers' best match order or by best selling, rating, price or review count, narrowed by up to 8 of its own filters (in stock at a given store included), a price range or a category, with its total, page count and every filter with its counts; one product by its link or id. 3 endpoints, 1 credit each; usually 2 to 30 s, allow 180 s. No review texts, member prices, delivery estimates, a separate store list, other countries or ordering.
version: 1.0.0
tags: canada-computers, canadacomputers, canada-computers-api, canadacomputers-api, canadacomputers-com, canada-computers-store, canada-computers-prices, canada-computers-search, canada-computers-category, canada-computers-product-data, canada-computers-store-stock, canada-computers-open-box, canada-computers-clearance, canada-computers-specs, graphics-cards, gpu-prices, cpus, ssds, pc-components, pc-parts, laptops, monitors, networking, computer-hardware, electronics, canada, quebec, ontario, french, product-search, product-data, category-listing, specs, store-stock, open-box, clearance, protection-plans, ecommerce, cad, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/canadacomputers-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=canada-computers-api

---

# Canada Computers API (canadacomputers.com) - Graphics Card, PC Part and Laptop Prices, Store Stock, Specs

Read Canada Computers & Electronics' own online store: graphics cards, CPUs, SSDs and other PC components, laptops, monitors and networking gear. Store search and category listings with Canada Computers' own sorts, filters and price range, and one product in full with the units shown online and at each of its stores. All three endpoints return structured JSON and cost 1 credit each.

**One store, Canada only, two languages.** Every price is in CAD. `language` picks the store's language: `en` (the default) or `fr` for the French store, which answers product names, category names, filter values and spec tables in French with the same ids and the same CAD prices. There is no other country.

Canada Computers is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by Canada Computers & Electronics; Scavio fetches the public page on request.

**The job this skill is for: what a graphics card, CPU, SSD, laptop or monitor costs today at Canada Computers, the regular price and saving it shows, whether the item is on clearance or open box, and for one product its specs, warranty, protection plan prices and the units shown online and per store.** Search and category rows carry `id`, `item_code`, `name`, `url`, `summary`, `image`, `price`, `regular_price`, `save_amount`, `save_percent`, `price_from`, `clearance`, `open_box`, `member_deal`, `member_price_badge`, `in_store_only`, `in_store_saving`, `coupon`, `promotion_label`, `rating`, `free_shipping`, `online`, `in_store`, `available_for_order`, `preorder`, `backorder`, `special_order` and `limit_per_customer`. `/product` returns the price block, `other_condition`, `availability`, `delivery`, `rating_distribution`, `protection_plans`, `returns_and_warranty`, `specs`, `images`, `online_stock` and `store_stock`.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`, such as an unknown category or product id) and a search Canada Computers matches nothing for are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 30 s; allow 180 s.** Set a client timeout of 180 s on every endpoint, or slower calls will be cut off before they answer.
- **Prices as shown to a visitor who is not signed in.** `price` is the price Canada Computers shows, in CAD; `regular_price` the struck price it shows next to a discount and `save_amount` / `save_percent` the saving it shows (null when it shows none). Savings are never computed.
- **Member prices are never returned.** A member deal or door crasher shows its member price only after sign-in: `member_deal` names it ("Member Deal" or "Door Crasher") and the member price stays out of the answer. `member_price_badge` marks an item Canada Computers badges with a member price.
- **Units as shown.** On `/product`, `online_stock` and each `store_stock[]` entry carry `units_shown`, the figure exactly as Canada Computers shows it, and `units`, the same figure as a number, or null when the page shows a capped figure such as `10+`. They are the units shown at the moment of the call.
- **12 items a page.** Search and category answer 12 items a page in the sort asked for, with Canada Computers' own `total` and `pages`; use `page` for further pages.

Not available: review texts (rating figures only), member prices, delivery estimates, a separate store list endpoint (every product answer lists all 42 stores), other countries, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `best-buy-product-data` for Best Buy (US and Canada), `newegg-api` for Newegg, `micro-center-api` for Micro Center, `canadian-tire-api` for Canadian Tire, `corsair-api` for Corsair and `dell-api` for Dell.

## When to trigger

Use this skill when the user asks to:
- Search Canada Computers for graphics cards, CPUs, SSDs, laptops, monitors or networking gear, with each item's price, regular price and saving as shown, clearance and open box flags, member deal flag, coupon, promotion text, rating and the online and in-store availability messages
- Narrow a Canada Computers search or category by brand, current offers (on sale, clearance, open box, free shipping), customer rating, spec filters such as GPU, capacity or form factor, in stock at a given store or online, a price range in CAD or a category, sorted by best match, best selling, rating, price or review count
- List one Canada Computers category (for example 914 graphics cards or 1291 internal SSDs) with its category path, subcategories and every filter with its counts
- Read one Canada Computers product by its link or id: price, saving and sale end as shown, the open box or new listing of the same item, part number, GTIN, specs, warranty, protection plan prices, the rating with its star distribution, and the units shown online and at each of the 42 stores with store code, address and hours
- Read the store in French (`language` `fr`)

Do not use it for review texts, member prices, delivery estimates, stores outside Canada, or to sign in, add to a cart or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=canada-computers-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=canada-computers-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Canada Computers call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every endpoint: usually 2 to 30 s; allow 180 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/canadacomputers/search` | One page of 12 items of Canada Computers' store search for the words typed, in its best match order or by best selling, rating, price or review count, narrowed by up to 8 of its own filters, a price range in CAD or a category, with Canada Computers' total and page count, every filter with its value counts, the categories of the results with counts and price-band counts: each item's id, item code, name, link, summary, image, price, regular price and saving as shown, clearance, open box, member deal flag, in-store saving, coupon, promotion text, rating, free shipping and the online and in-store availability messages | 1 |
| `POST /api/v1/canadacomputers/category` | One page of 12 items of a category (an id such as `914` for graphics cards or `1291` for internal SSDs, or a category link) with the same sorts, filters and price range as search, the same item fields, Canada Computers' total and page count, every filter with its counts, the category path and its subcategories with counts | 1 |
| `POST /api/v1/canadacomputers/product` | One product by its link or id: name, item code, part number, GTIN, brand, category path, price with the saving and sale end shown, clearance badge, member deal flag, open box status and the open box or new listing of the same item with its price, condition, availability, delivery status, rating with its star distribution, protection plans with prices, return and warranty periods, specs, weight, images, and the units shown online and at each of the 42 stores with store code, province, address and today's and tomorrow's hours | 1 |

## Workflow

1. **Pick the language.** English is the default; send `language` `fr` for the French store. A category or product link carries its own language (`/en/` English, `/qc/` French), so such a call needs no `language`.
2. **Search.** `/search` with `query` set to the words as typed in Canada Computers' own store search (e.g. `rtx 5070`, `nvme ssd`, `ryzen 7 9800x3d`, `27 inch 1440p`). The answer lists `facets` with every value's `id` and `count`, the `categories` of the results with their `value`, and `price_ranges`.
3. **Sort and narrow.** Add a `sort` (`best_match`, the default; `best_selling`; `best_rating`; `price_asc`; `price_desc`; `most_reviews`), up to 8 `filters` from `facets[].values[].id` (e.g. `brand=ASUS`, `currentOffers=On Sale`, `customerReviews=4 & Up`, `stockAvailability=Ottawa|OD`), `price_min` / `price_max` in CAD, or a `category` from `categories[].value`. Several values of one filter match any of them; values of different filters narrow the results the way Canada Computers' own filter panel does.
4. **List a category.** `/category` with a `category` id from `categories[].id`, `subcategories[].id` or `breadcrumb[].id` (e.g. `914`, `1291`), with the same `page`, `sort`, `filters` and price range.
5. **Read a product.** `/product` with `url` set to an item's `url`, or `id` set to an item's `id`. `other_condition` gives the id of the open box or new listing of the same item; send it to read that listing.
6. **Answer.** Quote `price`, `regular_price` and `save_amount` as Canada Computers shows them in CAD, the availability messages and `units_shown` in Canada Computers' own terms, and the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. Search words, as typed in Canada Computers' own store search (e.g. `rtx 5070`, `nvme ssd`, `ryzen 7 9800x3d`); up to 100 characters |
| `category` | Narrow to a category: a `categories[].value` from a search answer (e.g. `Graphics Cards|914` or `Graphics Cards|914>Desktop Graphics Cards|915`) |
| `page` | Page number, 1 (default) to 500; 12 items a page |
| `sort` | `best_match` (default), `best_selling`, `best_rating`, `price_asc`, `price_desc` or `most_reviews`: the sorts of Canada Computers' own sort menu |
| `filters` | Up to 8 filter ids as `facets[].values[].id` gives them, as a list or comma-separated (e.g. `["brand=ASUS", "currentOffers=On Sale"]`). `stockAvailability` values are the stores, and Online, that show the item in stock (e.g. `stockAvailability=Ottawa|OD`) |
| `price_min` | Lowest price in CAD (Canada Computers' own price filter) |
| `price_max` | Highest price in CAD; must be above `price_min` |
| `language` | `en` (default) or `fr` (French names, descriptions and filter values; prices in CAD) |
| `country` | Optional: `ca`. Canada Computers serves Canada only |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `category` | Required. A category id as `categories[].id`, `subcategories[].id` or `breadcrumb[].id` gives it (e.g. `914` for graphics cards, `1291` for internal SSDs) or a Canada Computers category link such as `https://www.canadacomputers.com/en/914/graphics-cards` (the language is read from the link) |
| `page`, `sort`, `filters`, `price_min`, `price_max` | As for search |
| `language` | As for search. With a category link, leave it out or send the link's own language; another is refused |
| `country` | As for search |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `url` | A Canada Computers product link as `items[].url` gives it, e.g. `https://www.canadacomputers.com/en/powered-by-nvidia/268300/asus-prime-geforce-rtx-5070-12gb-gddr7-graphics-card-prime-rtx5070-12g.html`. The language is read from the link. Send `url` or `id` |
| `id` | A Canada Computers product id as `items[].id` gives it (the number in its product links, e.g. `268300`), looked up in the store of `language` |
| `language` | As for search. With a link, leave it out or send the link's own language; another is refused |
| `country` | As for search |

Send words, ids, filter ids and links as strings; `page`, `price_min`, `price_max` and `id` can also be numbers.

## Examples

All three captured on 2026-12-13 in the English store. Links, summaries and images are left out.

### Search

`/search` with `{"query": "rtx 5070", "filters": ["brand=ASUS"]}`: `total` 42 (Canada Computers' figure), `pages` 4, `per_page` 12, `count` 12, `no_match` false. Two rows, as shown by Canada Computers:

```json
[
  {
    "id": 268300,
    "item_code": "VCASU00607",
    "name": "ASUS Prime GeForce RTX 5070 12GB GDDR7 Graphics Card",
    "price": 1309.99,
    "regular_price": null,
    "save_amount": null,
    "save_percent": null,
    "price_from": false,
    "clearance": false,
    "open_box": false,
    "member_deal": null,
    "member_price_badge": false,
    "in_store_only": false,
    "in_store_saving": null,
    "coupon": null,
    "promotion_label": null,
    "rating": {"average": 5, "count": 4},
    "free_shipping": true,
    "online": {"available": true, "message": "Online - Available to Ship"},
    "in_store": {"available": true, "message": "In Store - Available for Pickup"},
    "available_for_order": true,
    "preorder": false,
    "backorder": false,
    "special_order": false,
    "limit_per_customer": null
  },
  {
    "id": 268301,
    "item_code": "VCASU00608",
    "name": "Prime GeForce RTX 5070 OC Edition 12GB GDDR7",
    "price": 1329.99,
    "regular_price": null,
    "save_amount": null,
    "save_percent": null,
    "price_from": false,
    "clearance": false,
    "open_box": false,
    "member_deal": null,
    "member_price_badge": false,
    "in_store_only": false,
    "in_store_saving": null,
    "coupon": null,
    "promotion_label": "Anniversary Sale",
    "rating": {"average": 4.9, "count": 13},
    "free_shipping": true,
    "online": {"available": true, "message": "Online - Available to Ship"},
    "in_store": {"available": true, "message": "In Store - Available for Pickup"},
    "available_for_order": true,
    "preorder": false,
    "backorder": false,
    "special_order": false,
    "limit_per_customer": 3
  }
]
```

Report it as "Canada Computers lists 42 ASUS items for rtx 5070 (Canada Computers' figure, 4 pages); the ASUS Prime GeForce RTX 5070 12GB GDDR7 Graphics Card at 1,309.99 CAD as shown, available to ship online and for pickup in store; the Prime GeForce RTX 5070 OC Edition at 1,329.99 CAD with the promotion Anniversary Sale, limit 3 per customer". The same answer carried open box rows such as the ASUS Prime GeForce RTX 5070 12GB GDDR7 Graphics Card (Open Box) at 1,244.49 CAD (`open_box` true), `categories` Laptops, Tablet (24), Graphics Cards (15) and Desktop Computers (3), each with the `value` the `category` parameter takes, and 17 `facets`. The `stockAvailability` facet lists Online and each store, for example:

```json
{"id": "stockAvailability", "name": "Availability", "values": [
  {"id": "stockAvailability=Online|HD+OT+BT", "name": "Online", "count": 16, "selected": false},
  {"id": "stockAvailability=Ajax|AJ", "name": "Ajax", "count": 10, "selected": false},
  {"id": "stockAvailability=Barrie|BA", "name": "Barrie", "count": 9, "selected": false}
]}
```

### Category

`/category` with `{"category": "1291", "sort": "best_selling"}`: `total` 182, `pages` 16, `count` 12, `breadcrumb` [{"id": "1290", "name": "SSDs"}], `subcategories` [{"id": "1291", "name": "Desktop/Laptop Internal SSDs", "count": 182}], rows with the same fields as search. One row on clearance:

```json
{
  "id": 226019,
  "item_code": "SSWEE00132",
  "name": "WD Black SN850X 2TB PCIe Gen4 NVMe M.2 SSD",
  "price": 649.99,
  "regular_price": 759.99,
  "save_amount": 110,
  "save_percent": 14,
  "clearance": true,
  "open_box": false,
  "member_deal": null,
  "rating": {"average": 5, "count": 37},
  "free_shipping": true,
  "online": {"available": true, "message": "Online - Available to Ship"},
  "in_store": {"available": true, "message": "In Store - Available for Pickup"}
}
```

Report it as "WD Black SN850X 2TB at 649.99 CAD as shown by Canada Computers, beside a regular price of 759.99 and a saving of 110 (14%) shown, on clearance". The answer carried 7 `facets`: Brands, Current Offers (`currentOffers=Free Shipping` 89, `currentOffers=Open Box` 39, `currentOffers=On Sale` 29, `currentOffers=On Clearance` 20), Availability, Customer Reviews, Form Factor, Capacity and Drive Type, plus `price_ranges` [{`from`, `to`, `count`}] and the six `sorts`.

### Product

`/product` with `{"id": 268300}` (specs and stores shortened, notes left out):

```json
{
  "store": "Canada Computers",
  "country": "ca",
  "language": "en",
  "currency": "CAD",
  "id": 268300,
  "item_code": "VCASU00607",
  "part_number": "PRIME-RTX5070-12G",
  "gtin": "197105870413",
  "name": "ASUS Prime GeForce RTX 5070 12GB GDDR7 Graphics Card",
  "brand": "ASUS",
  "category": "Powered By Nvidia",
  "breadcrumb": [
    {"id": "914", "name": "Graphics Cards"},
    {"id": "915", "name": "Desktop Graphics Cards"},
    {"id": "917", "name": "Powered By Nvidia"}
  ],
  "badge": null,
  "member_deal": null,
  "price": 1309.99,
  "save_amount": null,
  "offer_ends": null,
  "open_box": false,
  "other_condition": {"kind": "open_box", "id": 271337, "price": 1244.49},
  "condition": "new",
  "availability": "in_stock",
  "delivery": "Available to Ship",
  "free_shipping": "Free Shipping",
  "rating": {"average": 5, "count": 4},
  "protection_plan": "Tech Care Replace Protection",
  "protection_plans": [{"term": "2 Year", "price": 196.5}, {"term": "3 Year", "price": 235.8}],
  "returns_and_warranty": [
    {"name": "Return Period", "value": "15 Days"},
    {"name": "Defective Exchange Period", "value": "30 Days"},
    {"name": "Manufacturer Warranty", "value": "3 Years"}
  ],
  "specs": [
    {"name": "Chipset Manufacturer", "value": "NVIDIA"},
    {"name": "GPU", "value": "GeForce RTX 5070"},
    {"name": "Memory Size", "value": "12GB"},
    {"name": "Memory Type", "value": "GDDR7"}
  ],
  "weight": {"value": 1.648, "unit": "kg"},
  "online_stock": {"units": null, "units_shown": "10+"},
  "store_stock": [
    {"store": "Montreal", "code": "MO", "province": "QC", "address": "C11B - 488 Rue Sainte-Catherine Ouest, Montréal, Quebec, H3B 1A6", "units": 4, "units_shown": "4", "hours_today": {"open": "10:00", "close": "20:00"}, "hours_tomorrow": {"open": "10:00", "close": "18:00"}},
    {"store": "Marche Central", "code": "MC", "province": "QC", "address": "Local A8 - 1001 Rue Du Marché Central, Montréal, Quebec, H4N 1J8", "units": 0, "units_shown": "0", "hours_today": {"open": "10:00", "close": "20:00"}, "hours_tomorrow": {"open": "10:00", "close": "18:00"}}
  ]
}
```

Report it as "ASUS Prime GeForce RTX 5070 12GB GDDR7 Graphics Card (part PRIME-RTX5070-12G) at Canada Computers: 1,309.99 CAD as shown, in stock and available to ship; an open box listing of the same card at 1,244.49 CAD; 10+ units shown online; 4 units shown at Montreal and 0 at Marche Central; rated 5 from 4 ratings; protection plans 196.50 CAD for 2 years and 235.80 CAD for 3 years". The captured page listed all 42 stores (27 in Ontario, 6 in Quebec, 5 in British Columbia, 3 in Alberta, 1 in Nova Scotia), 15 spec lines, the five-star `rating_distribution` and 7 images; `other_condition` also carries the open box listing's `url`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def canadacomputers(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/canadacomputers/{endpoint}", headers=HEADERS, json=body, timeout=180)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Search, ASUS only (1 credit; usually 2 to 30 s, allow 180 s)
s = canadacomputers("search", {"query": "rtx 5070", "filters": ["brand=ASUS"]})["data"]
print(s["total"], s["pages"], s["count"], s["no_match"])
for i in s["items"][:5]:
    print(i["id"], i["name"], i["price"], i["regular_price"], i["save_amount"], i["clearance"], i["open_box"], i["online"]["message"])

# 2. A category, best selling, on sale, in a price range (1 credit)
c = canadacomputers("category", {"category": "1291", "sort": "best_selling", "filters": ["currentOffers=On Sale"], "price_min": 100, "price_max": 400})["data"]
print(c["breadcrumb"], c["total"], c["pages"], c["filters"])
for f in c["facets"]:
    print(f["id"], [(v["id"], v["count"]) for v in f["values"]][:5])

# 3. The same category in the French store (1 credit)
fr = canadacomputers("category", {"category": "1291", "language": "fr"})["data"]
print(fr["language"], fr["total"], [i["name"] for i in fr["items"][:3]])

# 4. One product by its id: price, open box listing, units shown per store (1 credit)
p = canadacomputers("product", {"id": s["items"][0]["id"]})["data"]
print(p["name"], p["price"], p["save_amount"], p["offer_ends"], p["other_condition"], p["online_stock"])
for st in p["store_stock"]:
    print(st["province"], st["store"], st["code"], st["units_shown"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Canada Computers"), `country` ("ca"), `language`, `currency` ("CAD") and `notes` that restate the limits.

- **search** - `store`, `country`, `language`, `currency`, `query`, `category`, `no_match`, `sort`, `filters`, `price_min`, `price_max`, `page`, `pages`, `per_page`, `total`, `count`, `items` [{`id`, `item_code`, `name`, `url`, `summary`, `image`, `price`, `regular_price`, `save_amount`, `save_percent`, `price_from`, `clearance`, `open_box`, `member_deal`, `member_price_badge`, `in_store_only`, `in_store_saving`, `coupon` {`discount`, `unit`, `limit_per_order`}, `promotion_label`, `rating` {`average`, `count`}, `free_shipping`, `online` {`available`, `message`}, `in_store` {`available`, `message`}, `available_for_order`, `preorder`, `backorder`, `special_order`, `limit_per_customer`}], `facets` [{`id`, `name`, `values` [{`id`, `name`, `count`, `selected`}]}], `price_ranges` [{`from`, `to`, `count`}], `sorts`, `breadcrumb` [{`id`, `name`}], `categories` [{`id`, `name`, `count`, `value`}], `notes`.
- **category** - `store`, `country`, `language`, `currency`, `category`, `sort`, `filters`, `price_min`, `price_max`, `page`, `pages`, `per_page`, `total`, `count`, `items` (the same item fields as search), `facets`, `price_ranges`, `sorts`, `breadcrumb` [{`id`, `name`}], `subcategories` [{`id`, `name`, `count`}], `notes`.
- **product** - `store`, `country`, `language`, `currency`, `id`, `item_code`, `part_number`, `gtin`, `name`, `title`, `url`, `brand`, `category`, `breadcrumb`, `badge`, `member_deal`, `price`, `save_amount`, `offer_ends`, `open_box`, `other_condition` {`kind`, `id`, `url`, `price`}, `condition`, `availability`, `delivery`, `free_shipping`, `rating`, `rating_distribution` [{`stars`, `count`, `percent`}], `protection_plan`, `protection_plans` [{`term`, `price`}], `returns_and_warranty` [{`name`, `value`}], `specs` [{`name`, `value`}], `weight` {`value`, `unit`}, `images`, `online_stock` {`units`, `units_shown`}, `store_stock` [{`store`, `code`, `province`, `address`, `units`, `units_shown`, `hours_today` {`open`, `close`}, `hours_tomorrow`}], `notes`.

Prices are numbers in CAD. `clearance` and `open_box` are Canada Computers' own flags; an open box listing has its own id and price. `in_store_saving` is an in-store reduction as shown (`in_store_only` true when there is one). `coupon.unit` is `percent` or `CAD`. `promotion_label` is the promotion text shown with the item (e.g. `Anniversary Sale`). `online` and `in_store` carry Canada Computers' own availability flags and messages, as shown. On `/product`, `other_condition.kind` is `open_box` (the open box listing of a new item) or `new` (the new listing of an open box item); `availability` is the page's own stock state (`in_stock`, `out_of_stock`, `preorder`, `backorder`, `limited`, `sold_out`, `discontinued`, `in_store_only` or `online_only`); `offer_ends` is the end of the sale the page shows; `store_stock` lists every store, each with its code, province, address and the opening hours the page shows for today and tomorrow. In the French store names, messages, spec tables and plan terms come in French (e.g. `2 ans`). `no_match` true means Canada Computers found no product for the words. A page past the last answers no items and `notes` says so.

## Guardrails

- Name the store "Canada Computers" on first mention and give every price in CAD. Never call this an official Canada Computers API, and never suggest that Canada Computers & Electronics is involved: Scavio is not affiliated with, endorsed by or sponsored by Canada Computers & Electronics.
- Prices: every price, regular price and saving is "as shown by Canada Computers" at the `fetched_at` time, to a visitor who is not signed in. Quote `regular_price`, `save_amount` and `save_percent` only as shown; never compute a saving and never call a price the lowest or a bargain. A member deal's price is not returned: say the item carries a member deal shown only after sign-in, and never guess the member price.
- Units: quote `units_shown` as Canada Computers shows it online and per store at that moment (`10+` is a capped figure, not an exact count). Never predict when an item will be in stock or how long its units will last.
- Use: keep every use descriptive - answering the user's own question about a product, its price, its specs or the units shown at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item to come into stock or a price to change. Scavio does not store Canada Computers data: each call fetches the public page at the moment the request asks for it, with no response cache. Canada Computers' own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name and id; do not republish images, summaries or spec tables at length.
- Read-only: this skill never signs in, never adds to a cart and never orders anything.
- Never fabricate prices, ids, savings, units, store details, specs or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("Canada Computers is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("Canada Computers is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a category the store does not have (`Canada Computers has no product category ... now.`), a product id the store does not list (`Canada Computers has no product ... now.`) or a search page the store does not have for the words. Take ids and links from a previous answer rather than guessing them.
- A search Canada Computers matches nothing for is charged too: `no_match` true and no items. A category with no items for the filters answers `count` 0 and `notes` says so.
- `400` means a missing or invalid parameter, and it is not charged: a `language` other than `en` or `fr`; a `country` other than `ca`; a `query` without letters or digits; a `sort` outside the six; more than 8 `filters`, a filter that is not a filter id, or a price or category sent as a filter (use `price_min` / `price_max` and `category`); a `price_max` not above `price_min`; a search `category` that is not a `categories[].value`; a `category` that is not an id or a Canada Computers category link; a missing `url` and `id`, or a `url` that is not a Canada Computers product link; a `language` that differs from a link's own.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=canada-computers-api).
- Allow a client timeout of 180 s on every endpoint before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; these calls allow 180 s
const { data: results } = await scavio.canadacomputers.search({ query: "rtx 5070", filters: ["brand=ASUS"] });
const { data: ssds } = await scavio.canadacomputers.category({ category: "1291", sort: "best_selling" });
const { data: fr } = await scavio.canadacomputers.search({ query: "carte graphique", language: "fr" });
const { data: product } = await scavio.canadacomputers.product({ id: "268300" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.canadacomputers.search(...)`, `client.canadacomputers.category(...)` and `client.canadacomputers.product(...)`, with the same parameter names as keyword arguments: `client.canadacomputers.search(query="nvme ssd", sort="price_asc")`, `client.canadacomputers.category(category="914", filters=["currentOffers=On Sale"])`, `client.canadacomputers.product(id="268300")`. Both SDKs allow 180 s on these calls.

## MCP

The Scavio MCP server exposes the three endpoints as tools: `search_canadacomputers`, `get_canadacomputers_category` and `get_canadacomputers_product`. Canada Computers is opt-in: add `canadacomputers` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 180 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,canadacomputers"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/canadacomputers-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=canada-computers-api), [category](https://scavio.dev/docs/canadacomputers-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=canada-computers-api), [product](https://scavio.dev/docs/canadacomputers-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=canada-computers-api). Platform page: [scavio.dev/canadacomputers-api](https://scavio.dev/canadacomputers-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=canada-computers-api).
