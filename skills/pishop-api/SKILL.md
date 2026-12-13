---
name: pishop-api
description: PiShop API for PiShop's own online stores for Raspberry Pi boards, kits and accessories (Raspberry Pi 5 and Compute Module boards, Pico boards, HATs, displays, cases, power supplies and other maker parts), www.pishop.us in USD and www.pishop.ca in CAD - what a Raspberry Pi board, kit or accessory costs today as shown by PiShop, the price, the struck regular price shown next to a sale price, whether each listing shows the item in stock or out of stock, and for one product its SKU, MPN, UPC / GTIN, brand and condition, the exact units shown as available to sell and on hand, PiShop's in-stock and purchasable flags, its stock wording and backorder figures, the Essential extras add-ons with their own ids, SKUs and in-stock flags, the spec lists, the category path and the star rating, review count and reviews the page shows, without reviewer names (on 2026-12-13 the US search raspberry pi 5 counted 419 items over 21 pages by PiShop's figure, the Raspberry Pi 5/4GB first at 110 USD out of stock and the Raspberry Pi 5/8GB at 175 USD in stock; the raspberry-pi/pi-boards category in its featured order listed 20 items with a further page and 9 brands to filter on; the Raspberry Pi 5/8GB product page, MPN SC1432, showed 1,173 units available to sell, 6 Essential extras (5 in stock) and a 5-star rating from 2 reviews). Store search and category listings, 20 items a page, in PiShop's relevance or category order or by name, price, newest, best selling or rating, narrowed to items in stock, one brand or (search) one category, with PiShop's total and page count on a search; one product by slug or link. 3 endpoints, 1 credit each; usually 2 to 15 s, allow 60 s. No images, reviews beyond the product page, multi-brand or spec filters, brand pages, the Mexico store, other countries or ordering.
version: 1.0.0
tags: pishop, pishop-api, pishop-us, pishop-ca, pishop-store, pishop-prices, pishop-search, pishop-category, pishop-product-data, pishop-sku, raspberry-pi, raspberry-pi-5, raspberry-pi-prices, raspberry-pi-pico, raspberry-pi-compute-module, raspberry-pi-hat, raspberry-pi-kits, raspberry-pi-accessories, single-board-computers, development-boards, maker, electronics, product-search, product-data, category-listing, stock-units, add-ons, mpn, gtin, upc, specs, multi-country, usd, cad, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/pishop-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=pishop-api

---

# PiShop API (pishop.us, pishop.ca) - Raspberry Pi Board, Kit and Accessory Prices, Units Shown, Add-ons, Specs

Read PiShop, PiShop's own online stores for Raspberry Pi boards, kits and accessories: Raspberry Pi 5 and Compute Module boards, Pico boards, HATs, displays, cases, power supplies and other maker parts. Store search, category listings and one product in full with its ids, the units shown as available, its Essential extras add-ons, spec lists and the reviews the page shows. All three endpoints return structured JSON and cost 1 credit each.

**Two stores, each its own.** `country` picks the store: `us` (www.pishop.us, prices in USD, the default) or `ca` (www.pishop.ca, prices in CAD). Each store has its own products, ids, category paths, prices and stock, so ids, slugs and paths from one store do not carry over to the other. A store link sent as `url` or `category` sets the store by itself. There is no language parameter, and the Mexico store is not offered.

PiShop and Raspberry Pi are trademarks of their owners. Scavio is not affiliated with, endorsed by or sponsored by PiShop or Raspberry Pi; Scavio fetches the public page on request.

**The job this skill is for: what a Raspberry Pi board, kit or accessory costs today at PiShop, whether the listing shows it in stock, and for one product its ids, the units PiShop shows as available, its add-ons, specs and rating.** Search and category rows carry `id`, `name`, `slug`, `url`, `price`, `regular_price`, `summary`, `availability` and `has_add_ons`. `/product` adds `sku`, `mpn`, `upc`, `gtin`, `brand`, `condition`, `details`, `features`, `retail_price`, `stock`, `on_hand`, `in_stock`, `stock_label`, `purchasable`, the backorder fields, `add_ons`, `breadcrumb`, `rating_stars`, `review_count` and `reviews`.

Six limits shape every answer, so say them plainly:
- **1 credit per call, every endpoint.** `credits_used` in the response is the truth. A not-found (`404`, such as an unknown category or product), a search that matches nothing and a page past the last are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 15 s; allow 60 s.** Set a client timeout of 60 s on every endpoint.
- **Prices as shown by PiShop, before tax.** `price` is the price PiShop shows, in the store's currency; `regular_price` the struck price it shows next to a sale price (null when it shows none); on a product, `retail_price` a retail price it shows (null when it shows none). Savings are never computed. A product that shows no price has every price field null.
- **Units as shown, on the product only.** A listing row's `availability` is `in_stock` or `out_of_stock` as the listing shows the item (out of stock where it offers only Notify Me); `has_add_ons` marks an item listed with options to choose. On `/product`, `stock` is the units the page gives as available to sell and `on_hand` the units it gives as on hand, with PiShop's own `in_stock` and `purchasable` flags, `stock_label` (its stock wording, e.g. IN STOCK) and its backorder figures. They are the units shown at the moment of the call.
- **20 items a page.** Search and category answer one page of up to 20 items; `page` runs 1 to 100. A search carries `total`, PiShop's own count of matching products, and `pages` at 20 a page; a page can hold fewer than 20 items because PiShop's count includes products it does not list. A category shows no total: `total` and `pages` are null and `has_next_page` says whether a further page exists. A page past the last answers no items with a note.
- **PiShop's own filters, one of each.** `filters` takes up to 3 ids from `facets[].values[].id`: `in_stock=1`, one brand (e.g. `brand=38`) and, on search only, one category (e.g. `category=24`). Where a filter has more values than the page lists, its `more` is true. PiShop shows no counts on its filter values.

Not available: images, reviews beyond those the product page shows, several brands at once or spec filters, brand pages, the Mexico store, other countries, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `sparkfun-api` for SparkFun, `digikey-api` for DigiKey, `mouser-api` for Mouser, `micro-center-api` for Micro Center and `canada-computers-api` for Canada Computers.

## When to trigger

Use this skill when the user asks to:
- Find PiShop products for some words, a model or a part number (e.g. raspberry pi 5, pico 2 w, compute module 5, nvme hat, SC1432), with each item's price, regular price and whether the listing shows it in stock
- List a PiShop category (e.g. Raspberry Pi boards, power supplies) in its own order or by name, price, newest, best selling or rating
- Narrow a search or category to items in stock, one brand or (search) one category
- Read one PiShop product by its slug or link: price, SKU, MPN, UPC / GTIN, brand, the units shown as available to sell and on hand, stock flags, Essential extras add-ons, spec lists, category path, star rating and review count
- Compare what several Raspberry Pi boards or accessories cost at PiShop, in the US store or the Canadian store (one search or category call, or one product call each)

Do not use it for images, other countries, or to sign in, add to a cart or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=pishop-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=pishop-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every PiShop call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every endpoint: usually 2 to 15 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/pishop/search` | One page of PiShop's store search for some words, in its relevance order or by name, price, newest, best selling or rating, narrowed to items in stock, one brand or one category: each item's id, name, slug, link, price and regular price as shown, short description, listing stock state and add-ons flag, with PiShop's total and page count, `no_match`, the filters on offer and the sorts | 1 |
| `POST /api/v1/pishop/category` | One page of a PiShop category by its path or link (e.g. `raspberry-pi/pi-boards`, `power`), in the category's own order or the same sorts as search, narrowed to items in stock or one brand, with the same item fields as search, the category name, its path (`breadcrumb`) and `has_next_page` | 1 |
| `POST /api/v1/pishop/product` | One product by its slug or link: id, SKU, MPN, UPC, GTIN, brand, condition, info table, summary, spec lists, price, regular and retail price as shown, units shown as available to sell and on hand, in-stock and purchasable flags, stock wording, backorder figures, Essential extras add-ons, category path, star rating, review count and the reviews the page shows | 1 |

## Workflow

1. **Pick the store.** Leave `country` out for the US store (USD) or send `ca` for the Canadian store (CAD). Keep it the same for every follow-up call: ids, slugs and paths belong to one store.
2. **Search or browse.** `/search` with `query` set to product words, a model or a part number (e.g. `raspberry pi 5`, `pico 2 w`, `SC1432`), or `/category` with a path such as `raspberry-pi/pi-boards` or `power/power-supplies`. Send a `breadcrumb[].path` from an answer as `category` to move along the category path.
3. **Sort and narrow.** `sort` picks PiShop's order (`relevance` default on search; on category leave it out for the category's own order; also `featured`, `newest`, `bestselling`, `name_asc`, `name_desc`, `rating`, `price_asc`, `price_desc`). `filters` takes ids from `facets[].values[].id`, e.g. `in_stock=1` or `brand=38` (Raspberry Pi).
4. **Page.** `page` for further pages: up to `pages` on a search, while `has_next_page` is true on a category.
5. **Read a product.** `/product` with `slug` set to an item's `slug`, or `url` set to its `url`, for the ids, the units shown as available, add-ons, specs and rating.
6. **Answer.** Quote `price` and `regular_price` as PiShop shows them, in the store's currency and before tax; give `availability` or `stock` as PiShop shows it at that moment; add the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. Search words as typed in PiShop's own store search (e.g. `raspberry pi 5`, `pico 2 w`, `compute module 5`, `nvme hat`, `SC1432`); up to 100 characters, with letters or digits |
| `sort` | `relevance` (default), `featured`, `newest`, `bestselling`, `name_asc`, `name_desc`, `rating`, `price_asc` or `price_desc`: the sorts of PiShop's own sort menu |
| `filters` | Up to 3 filter ids as `facets[].values[].id` gives them, as a list or comma-separated: `in_stock=1` (items PiShop lists as in stock), one brand (e.g. `brand=38`) and one category (e.g. `category=24`) |
| `page` | Page number, 1 (default) to 100; 20 items a page |
| `country` | Optional: `us` (www.pishop.us, USD, default) or `ca` (www.pishop.ca, CAD) |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `category` | Required. A category path as `breadcrumb[].path` gives it (e.g. `power`, `raspberry-pi/pi-boards`, `power/power-supplies`) or a PiShop category link such as `https://www.pishop.us/product-category/power/`. Each store has its own category paths |
| `sort` | `featured`, `newest`, `bestselling`, `name_asc`, `name_desc`, `rating`, `price_asc` or `price_desc`; leave it out for the category's own default order, which PiShop sets per category (the answer's `sort` names the order applied) |
| `filters` | Up to 2 filter ids: `in_stock=1` and one brand (e.g. `brand=38`). A category filter is for search; send the category itself as `category` |
| `page`, `country` | As for search |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `slug` | A product page name as `items[].slug` gives it (the part of the link after `/product/`, e.g. `raspberry-pi-5-8gb`). Send `slug` or `url` |
| `url` | A PiShop product link as `items[].url` gives it, e.g. `https://www.pishop.us/product/raspberry-pi-5-8gb/` (the store of the link sets `country`) |
| `country` | Optional: `us` (default) or `ca`. Leave it out with a link, or send the link's own store |

Send words, paths and links as strings; `page` can also be a number.

## Examples

All three captured on 2026-12-13 in the US store (USD). Summaries, some rows and some fields are left out.

### Search

`/search` with `{"query": "raspberry pi 5"}`: `sort` "relevance", `page` 1, `pages` 21, `per_page` 20, `total` 419, `count` 20, `has_next_page` true, `no_match` false, facets Category, Brand and Availability (`in_stock=1`). The first two rows, as shown by PiShop:

```json
[
  {
    "id": 2202,
    "name": "Raspberry Pi 5/4GB",
    "slug": "raspberry-pi-5-4gb",
    "url": "https://www.pishop.us/product/raspberry-pi-5-4gb/",
    "price": 110,
    "regular_price": null,
    "availability": "out_of_stock",
    "has_add_ons": false
  },
  {
    "id": 2203,
    "name": "Raspberry Pi 5/8GB",
    "slug": "raspberry-pi-5-8gb",
    "url": "https://www.pishop.us/product/raspberry-pi-5-8gb/",
    "price": 175,
    "regular_price": null,
    "availability": "in_stock",
    "has_add_ons": true
  }
]
```

Report it as "PiShop counts 419 results for raspberry pi 5 (21 pages of 20); first, the Raspberry Pi 5/4GB at 110 USD, shown out of stock; the Raspberry Pi 5/8GB at 175 USD, shown in stock, with add-ons to choose". The same page showed the Raspberry Pi 5/1GB at 45 USD in stock, the Raspberry Pi M.2 HAT for Pi 5 at 12 USD in stock and the Raspberry Pi 27W USB-C Power Supply Black US at 12.95 USD in stock, and the category filter `category=24` (Raspberry Pi) among 15 category values with `more` true.

### Category

`/category` with `{"category": "raspberry-pi/pi-boards"}`: `name` "Raspberry Pi Boards", `sort` "featured" (the category's own order), `page` 1, `total` null, `pages` null, `count` 20, `has_next_page` true, `breadcrumb` [{"name": "* Raspberry Pi", "path": "raspberry-pi"}, {"name": "Raspberry Pi Boards", "path": "raspberry-pi/pi-boards"}], and a Brand filter with 9 values (EDATEC, iLabs, Pimoroni, PiShop, Raspberry Pi `brand=38`, SparkFun, StereoPi, Uptime Industries, Waveshare) beside Availability `in_stock=1`. A row with add-ons:

```json
{
  "id": 2705,
  "name": "Raspberry Pi Compute Module 5 Development Kit (US) - Rev 2",
  "slug": "raspberry-pi-compute-module-5-development-kit-us-rev-2",
  "url": "https://www.pishop.us/product/raspberry-pi-compute-module-5-development-kit-us-rev-2/",
  "price": 195,
  "regular_price": null,
  "availability": "in_stock",
  "has_add_ons": true
}
```

Report it as "Raspberry Pi Compute Module 5 Development Kit (US) - Rev 2 at PiShop: 195 USD as shown, in stock, with add-ons to choose". The first row of the category was the Pimoroni Pico LiPo 2 XL W. at 24.95 USD in stock; the Raspberry Pi Compute Module 5 IO Board REV 2 showed 26.95 USD.

### Product

`/product` with `{"slug": "raspberry-pi-5-8gb"}` (features shortened; reviews and notes left out):

```json
{
  "store": "PiShop",
  "country": "us",
  "currency": "USD",
  "site": "www.pishop.us",
  "id": 2203,
  "sku": "8GB-9028",
  "mpn": "SC1432",
  "upc": null,
  "gtin": null,
  "name": "Raspberry Pi 5/8GB",
  "slug": "raspberry-pi-5-8gb",
  "url": "https://www.pishop.us/product/raspberry-pi-5-8gb/",
  "brand": "Raspberry Pi",
  "condition": "New",
  "details": [{"name": "Model", "value": "Pi 5"}],
  "features": [
    "800MHz VideoCore VII GPU — drives two 4Kp60 HDMI displays with HDR at the same time",
    "Dual-band 802.11ac Wi-Fi®",
    "Gigabit Ethernet, with PoE+ support (requires separate PoE+ HAT)",
    "5V/5A DC power via USB-C, with Power Delivery support"
  ],
  "price": 175,
  "regular_price": null,
  "retail_price": null,
  "stock": 1173,
  "on_hand": 1173,
  "in_stock": true,
  "stock_label": "IN STOCK",
  "purchasable": true,
  "backorder_units": null,
  "unlimited_backorder": false,
  "add_ons": [
    {"name": "USB-C PD Power Supply for Raspberry Pi 5, 27W", "product_id": 2354, "sku": "492-2", "in_stock": true},
    {"name": "Raspberry Pi Active Cooler", "product_id": 2204, "sku": "374-1", "in_stock": true},
    {"name": "Micro-HDMI to HDMI cable for Pi 4/5, 3ft, Black", "product_id": 982, "sku": "CS-PID-301", "in_stock": false}
  ],
  "breadcrumb": [
    {"name": "* Raspberry Pi", "path": "raspberry-pi"},
    {"name": "Raspberry Pi Boards", "path": "raspberry-pi/pi-boards"},
    {"name": "Raspberry Pi Boards", "path": "raspberry-pi/raspberry-pi-boards/current-pi-boards"}
  ],
  "rating_stars": 5,
  "review_count": 2
}
```

Report it as "PiShop's Raspberry Pi 5/8GB (MPN SC1432, SKU 8GB-9028): 175 USD as shown, before tax; PiShop shows 1,173 units available to sell and IN STOCK; 6 Essential extras, 5 of them shown in stock (the micro-HDMI cable is not); rated 5 stars from 2 reviews". The captured page carried 31 feature lines and 6 add-ons; its 2 reviews came back with their rating, title, date and text, and no reviewer names.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def pishop(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/pishop/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Search by price, low to high, items in stock only (1 credit; usually 2 to 15 s, allow 60 s)
s = pishop("search", {"query": "raspberry pi 5", "sort": "price_asc", "filters": ["in_stock=1"]})["data"]
print(s["total"], s["pages"], s["no_match"])
for i in s["items"][:5]:
    print(i["id"], i["name"], i["price"], i["regular_price"], i["availability"])

# 2. A category, one brand (Raspberry Pi), newest first (1 credit)
c = pishop("category", {"category": "raspberry-pi/pi-boards", "sort": "newest", "filters": ["brand=38"]})["data"]
print(c["name"], c["has_next_page"], [b["path"] for b in c["breadcrumb"]])

# The same search in the Canadian store (1 credit; prices in CAD; ids, slugs and paths are that store's own)
ca = pishop("search", {"query": "raspberry pi 5", "country": "ca"})["data"]
print(ca["currency"], ca["total"], [(i["name"], i["price"]) for i in ca["items"][:3]])

# 3. One product: ids, units shown as available, add-ons (1 credit)
p = pishop("product", {"slug": s["items"][0]["slug"]})["data"]
print(p["sku"], p["mpn"], p["price"], p["stock"], p["in_stock"], p["stock_label"])
print([(a["name"], a["in_stock"]) for a in p["add_ons"]], p["rating_stars"], p["review_count"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("PiShop"), `country` (`us` or `ca`), `currency` (USD or CAD), `site` (the store's host) and `notes` that restate the limits.

- **search** - `store`, `country`, `currency`, `site`, `query`, `no_match`, `sort`, `filters`, `page`, `pages`, `per_page`, `total`, `count`, `has_next_page`, `items` [{`id`, `name`, `slug`, `url`, `price`, `regular_price`, `summary`, `availability`, `has_add_ons`}], `facets` [{`id`, `name`, `more`, `values` [{`id`, `name`, `selected`}]}], `sorts`, `notes`.
- **category** - `store`, `country`, `currency`, `site`, `category`, `name`, `url`, `sort`, `filters`, `page`, `pages` (null), `per_page`, `total` (null), `count`, `has_next_page`, `items` (the same item fields as search), `facets`, `sorts`, `breadcrumb` [{`name`, `path`}], `notes`.
- **product** - `store`, `country`, `currency`, `site`, `id`, `sku`, `mpn`, `upc`, `gtin`, `name`, `slug`, `url`, `brand`, `condition`, `details` [{`name`, `value`}], `summary`, `features`, `price`, `regular_price`, `retail_price`, `stock`, `on_hand`, `in_stock`, `stock_label`, `purchasable`, `backorder_units`, `unlimited_backorder`, `add_ons` [{`name`, `product_id`, `sku`, `in_stock`}], `breadcrumb` [{`name`, `path`}], `rating_stars`, `review_count`, `reviews` [{`rating`, `title`, `date`, `text`}], `notes`.

Prices are numbers in the store's currency, before tax. `summary` on a listing row is the short description the card shows; on a product it is the description's opening paragraph, and `features` are the lists of the description. `details` is the product's info table (e.g. Model). `add_ons` are the page's Essential extras, each with its own product id, SKU and whether PiShop lists it in stock. `breadcrumb` names keep PiShop's own spelling (some start with `* `). `rating_stars` is the star rating shown (halves possible), null with no reviews; `review_count` is the count PiShop shows; `reviews` are the reviews on the product page (date as YYYY-MM-DD). `no_match` true means PiShop found no product for the words.

## Guardrails

- Name the store "PiShop" and give every price in the store's currency (USD for `us`, CAD for `ca`), before tax. Never call this an official PiShop or Raspberry Pi API, and never suggest that either is involved: Scavio is not affiliated with, endorsed by or sponsored by PiShop or Raspberry Pi.
- Prices: every price is "as shown by PiShop" at the `fetched_at` time. Quote `regular_price` and `retail_price` only as PiShop shows them; never compute a saving and never call a price the lowest or a bargain.
- Units: quote `stock` as the units PiShop shows as available at that moment ("PiShop shows 1,173 units available"), and `availability` on a listing as the listing shows it. Never predict when an item will be in stock or how long its units will last.
- Use: keep every use descriptive - answering the user's own question about a product, its price, its specs or the units shown at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item to come back in stock or a price to change. Scavio does not store PiShop data: each call fetches the public page at the moment the request asks for it, with no response cache. PiShop's own policies apply; read them for your use case and get your own advice. This is not legal advice.
- Reviews: give `rating_stars`, `review_count` and the ratings and dates of the reviews; summarise them in a few words of your own rather than repeating review text. No reviewer names are returned, and none should be guessed.
- Links and content: the links in an answer are there for the next call. Refer to products by name, SKU, MPN and slug; do not republish descriptions or feature lists at length.
- Read-only: this skill never signs in, never adds to a cart and never orders anything.
- Never fabricate prices, ids, units, add-ons, specs, ratings or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("PiShop is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("PiShop is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a category PiShop does not have in that store (`PiShop has no category ... in the us store now.`) or a product it does not list (`PiShop has no product ... in the us store now.`). Take paths, slugs and links from a previous answer of the same store rather than guessing them.
- A search that matches nothing is charged too: `no_match` true and no items. A page past the last answers no items with a note, and is charged.
- `400` means a missing or invalid parameter, and it is not charged: a `country` other than `us` or `ca`, or a link of the other store sent with a `country`; a `query` without letters or digits or over 100 characters; a `sort` outside the list for the endpoint; a `page` outside 1 to 100; a filter that is not a `facets[].values[].id`, more than 3 of them, two different brands or categories, `in_stock` with a value other than 1, or a category filter on `/category`; a `category` that is not a path or a PiShop category link; a missing `slug` and `url`, or a `url` or `slug` that is not a PiShop product page.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=pishop-api).
- Allow a client timeout of 60 s on every endpoint before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; these calls allow 60 s
const { data: results } = await scavio.pishop.search({ query: "raspberry pi 5", sort: "price_asc" });
const { data: inStock } = await scavio.pishop.search({ query: "pico 2 w", filters: ["in_stock=1"] });
const { data: boards } = await scavio.pishop.category({ category: "raspberry-pi/pi-boards", sort: "newest" });
const { data: product } = await scavio.pishop.product({ slug: "raspberry-pi-5-8gb" });
const { data: canada } = await scavio.pishop.search({ query: "raspberry pi 5", country: "ca" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.pishop.search(...)`, `client.pishop.category(...)` and `client.pishop.product(...)`, with the same parameter names as keyword arguments: `client.pishop.search("raspberry pi 5", sort="price_asc")`, `client.pishop.category("raspberry-pi/pi-boards", filters=["in_stock=1"])`, `client.pishop.product("raspberry-pi-5-8gb")` or `client.pishop.product(url="https://www.pishop.us/product/raspberry-pi-5-8gb/")`. Both SDKs allow 60 s on these calls.

## MCP

The Scavio MCP server exposes the three endpoints as tools: `search_pishop`, `get_pishop_category` and `get_pishop_product`. PiShop is opt-in: add `pishop` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 60 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,pishop"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/pishop-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=pishop-api), [category](https://scavio.dev/docs/pishop-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=pishop-api), [product](https://scavio.dev/docs/pishop-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=pishop-api). Platform page: [scavio.dev/pishop-api](https://scavio.dev/pishop-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=pishop-api).
