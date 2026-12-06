---
name: entertainment-earth-api
description: Entertainment Earth API for Entertainment Earth (entertainmentearth.com, the US online store for action figures, vinyl figures and collectibles; USD) - what an item costs on Entertainment Earth and when a pre-order is estimated to arrive, as shown by Entertainment Earth - the price, a struck price when one is shown, the site's own stock words (In Stock, Sold Out, Estimated to Arrive in February 2027), the pre-order arrival month exactly as shown (never a day), low-stock words (Just 1 Left), tile ribbons (Hot Off The Truck, New Pre-Orders), the free US shipping flag, UPC, company, theme, product type, character, collection, studio, age, country of origin and package size (on 2026-12-06 the Godzilla ULTIMATES! Wave 09 King Ghidorah (Minus Zero) Action Figure, item SUP82734Z, showed USD 195 "Estimated to Arrive in February 2027") with keyword search and theme, product type, company, character, collection and shop listings, 60, 99 or 198 a page, in the site's seven sorts with the site's own filters and their counts (theme, product type, company, character, collection, ETA month, price band, special feature) and an in-stock or pre-order switch; the site's A-Z lists of companies, themes, product types and characters with item counts; the deals page and the discounted Not Mint listing; the Drop Zone launch calendar; search box suggestions. 7 endpoints, 1 credit each. US store only, no reviews, no stores.
version: 1.0.0
tags: entertainment-earth, entertainmentearth, entertainmentearth-com, entertainment-earth-api, entertainment-earth-prices, entertainment-earth-pre-orders, entertainment-earth-search, entertainment-earth-stock, entertainment-earth-deals, entertainment-earth-not-mint, entertainment-earth-drop-zone, action-figures, action-figure-pre-orders, vinyl-figures, funko-pop, star-wars-black-series, marvel-legends, collectibles, toys, pre-order, pre-order-arrival, launch-calendar, product-search, product-data, us-retail, usd, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/entertainmentearth-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=entertainment-earth-api
---

# Entertainment Earth API - Action Figure Prices, Pre-Order Arrival Months, Drop Zone, Deals

Read Entertainment Earth (entertainmentearth.com), the US online store for action figures, vinyl figures, collectibles and toys: keyword search, theme, product type, company, character, collection and shop listings, one product, the site's A-Z category lists, its deals page and discounted Not Mint listing, its Drop Zone launch calendar and the search box's suggestions. All 7 endpoints return structured JSON and cost 1 credit each.

This skill covers the US Entertainment Earth store only, in USD (`country` accepts `us` only). Scavio is not affiliated with or endorsed by Entertainment Earth; this skill reads the public pages of the store on request.

**The job this skill is for: what an item costs on Entertainment Earth, whether it is in stock or a pre-order, and the month the site estimates a pre-order to arrive, as shown by Entertainment Earth.** Grid rows carry `sku` (the Entertainment Earth item number), `name`, `url`, `price`, `was_price`, `availability`, `arrival_month`, `pre_order`, `stock_note`, `ribbons`, `variants`, `free_usa_shipping` and the site's own labels (`company`, `theme`, `product_type`, `collection`, `character`, `studio`, `special_feature`). `/product` adds the UPC, age, country of origin, package size and weight, the shipping words, the mint-condition badge and the site's related-item lists.

Five limits shape every answer, so say them plainly:
- **Prices are as shown by Entertainment Earth.** `price` is the price the site shows and `was_price` a struck price shown next to it (null when none is shown). `savings_text` on `/product` is the site's own savings words. Scavio computes no saving and no percentage.
- **Pre-order arrival is a month, as shown.** `arrival_month` (e.g. "February 2027") is the month and year the site estimates a pre-order to arrive, exactly as shown in its stock words ("Estimated to Arrive in February 2027"). The site gives no day and none is added; the site's own shipping note says the estimate can change.
- **Filters are the grid's own.** `filters` is an object of a facet's `attribute` (e.g. `Theme`, `Product Type`, `ETA`) to one of its `options[].value` or an array of them, in plain text exactly as the facets show them. A value with a comma, such as `Monsters, Inc.`, is one value. `applied_filters` is the site's own echo of what it applied; a value the grid does not offer is ignored by the site and the answer's `notes` say so.
- **Some keywords land elsewhere.** The site answers some keywords with one of its landing pages: the answer names it in `landing_page` ({`path`, `url`}) and its items are that page's, with your sort, filters and page applied. An item number typed as a keyword can go straight to its product: the answer then carries it in `product` ({`sku`, `url`}) and no items.
- **Suggestion counts are the site's own field.** A suggestion's `count` is not always the listing's total; send its `path` to `/listing` for the real `total`.

Not available: reviews (the site shows none), stores and store stock (the site sells online only), member pricing, price history, other countries, orders, carts and checkout.

Why not the official API: Entertainment Earth offers no public developer API for product data. This skill reads the public pages of entertainmentearth.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Entertainment Earth by keyword with prices, struck prices, stock words, pre-order arrival months and the site's ribbons
- Browse an Entertainment Earth theme, product type, company, character, collection or shop page (e.g. Godzilla, Vinyl Figures, Hasbro), sorted by best sellers, price, newly added, hot off the truck or name, narrowed by the site's own filters (theme, product type, company, character, collection, ETA month, price band, special feature) or to in-stock or pre-order items
- Read one Entertainment Earth item by item number: price, stock words, pre-order arrival month, UPC, company, theme, character, studio, age, country of origin, package size and weight, sizes for apparel
- List Entertainment Earth's companies, themes, product types or characters A-Z, with the site's item counts
- Read the Entertainment Earth deals page or its discounted Not Mint listing
- Read the Entertainment Earth Drop Zone launch calendar
- Get the search box's suggestions for what the user has typed

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=entertainment-earth-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=entertainment-earth-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. An Entertainment Earth call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/entertainmentearth/search` | Keyword search: sorted, filtered and paged (60, 99 or 198 a page), with total, the site's filters with counts and the site's echo of what it applied | 1 |
| `POST /api/v1/entertainmentearth/listing` | The items of one listing page (a theme, product type, company, character, collection or shop page, or a combination) by path or link, with the same controls | 1 |
| `POST /api/v1/entertainmentearth/product` | One item by item number or link: price, stock words, pre-order arrival month, UPC, the site's labels, package size, shipping words, related items | 1 |
| `POST /api/v1/entertainmentearth/categories` | The site's A-Z lists of companies, themes, product types or characters, with item counts and the path to send to listing | 1 |
| `POST /api/v1/entertainmentearth/deals` | The deals page (its current offers and the items each shows), or the discounted Not Mint listing with struck prices | 1 |
| `POST /api/v1/entertainmentearth/drop-zone` | The Drop Zone calendar of upcoming launches: date and time (Pacific Time) as shown | 1 |
| `POST /api/v1/entertainmentearth/suggestions` | The search box's suggestions: shops, themes, collections, characters, companies and items | 1 |

## Workflow

1. **Find the item.** `/search` with `query`, or `/listing` with a `path` from `/categories`, `/suggestions` or a product's `specs`, `breadcrumbs` or `see_all` (e.g. `/s/godzilla/t`, `/s/vinyl-figures/p`, `/s/hasbro/c`).
2. **Narrow.** Send a facet's `attribute` and one or more of its `options[].value` back in `filters`; add `availability` (`in_stock` or `pre_order`), `sort`, `page` and `page_size`.
3. **Read one item.** `/product` with a row's `sku` (the item number, e.g. `SUP82734Z`) or `url`.
4. **Deals and launches.** `/deals` for the current offers (or `section` `not_mint` for the Not Mint listing); `/drop-zone` for upcoming launches.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required), suggestions (required) | Keywords or an item number, 1-100 characters, e.g. `black series`. On suggestions, what has been typed so far, e.g. `godz` |
| `path` | listing (send `path` or `url`) | A listing path as the site links it: a theme (`/s/godzilla/t`), product type (`/s/vinyl-figures/p`), company (`/s/hasbro/c`), character (`/s/ghidorah/h`), collection (`.../o`) or shop (`/s/not-mint/s`), or a combination (`/s/godzilla/action-figures/tp`) |
| `url` | listing | Or an entertainmentearth.com listing link. Its own filters, page size, page and sort are kept unless you send your own |
| `sort` | search, listing, deals (`not_mint`) | `best_sellers`, `price_asc`, `price_desc`, `newly_added`, `hot_off_the_truck`, `name_asc` or `name_desc` (the site's seven sorts). Omitted: the site's own default order |
| `page` | search, listing, deals (`not_mint`) | Page 1-200 |
| `page_size` | search, listing, deals (`not_mint`) | Items per page: `60` (default), `99` or `198` (the site's own page sizes) |
| `filters` | search, listing, deals (`not_mint`) | An object of a facet's `attribute` to one value or an array of up to 10 values (several values of one facet match any of them), e.g. `{"Theme": "Monsters, Inc.", "Product Type": "Vinyl Figures"}` or `{"ETA": ["February 2027", "March 2027"]}`. Attributes and values come from an answer's `facets`, in plain text as shown (e.g. `Theme`, `Product Type`, `Company`, `Character`, `Collection`, `ETA`, `Price`, `Special Feature`); a price band is a `Price` value such as `"Under $25"`. At most 8 attributes |
| `availability` | search, listing, deals (`not_mint`) | `in_stock` or `pre_order` (the site's own In-Stock / Pre-Order switch). Omitted: all |
| `sku` | product (send `sku` or `url`) | An Entertainment Earth item number as a string: `items[].sku`, or the code ending a product link, e.g. `"SUP82734Z"`. A sized item (apparel) adds its size after a space, as `sizes[].sku` gives it |
| `url` | product | Or an entertainmentearth.com product link, as `items[].url` gives it |
| `kind` | categories | `company` (default), `theme`, `product_type` or `character` |
| `letter` | categories | `top` (the site's Top 100, default), `all`, one letter `a`-`z`, or `#` (names starting with a digit) |
| `section` | deals | `deals` (default): the deals page, one page, no other controls; `not_mint`: the discounted Not Mint listing, where `sort`, `page`, `page_size`, `filters` and `availability` apply |
| `country` | every endpoint | Optional, `us` only (the default) |

Leave `filters` out rather than sending an empty object. Never join several values into one string: send them as an array.

## Examples

### Search

`/search` with `{"query": "black series", "sort": "price_desc", "page_size": 99}`: `site_sort` "price_desc", `total` 721, `count` 99, `has_more` true, 11 facets, `landing_page` null. The first row, as shown by Entertainment Earth:

```json
{
  "sku": "FT408403",
  "name": "Men in Black Noisy Cricket Limited Edition 1:1 Scale Prop Replica",
  "url": "https://www.entertainmentearth.com/product/men-in-black-noisy-cricket-limited-edition-11-scale-prop-replica/ft408403",
  "price": 494.99,
  "was_price": null,
  "price_label": null,
  "availability": "Estimated to Arrive in January 2027",
  "arrival_month": "January 2027",
  "pre_order": true,
  "stock_note": null,
  "ribbons": [],
  "variants": [],
  "free_usa_shipping": true,
  "company": "Factory Entertainment",
  "theme": "Men in Black",
  "product_type": "Prop Replicas",
  "collection": null,
  "character": null,
  "studio": null,
  "special_feature": null
}
```

Another row on that page, abridged, with the site's own ribbon (no year is shown on the ribbon date):

```json
{ "sku": "HSG4460A", "name": "Star Wars The Black Series 50th 6-Inch Action Figures Wave 1 Case of 6", "price": 179.99, "availability": "Estimated to Arrive in February 2027", "arrival_month": "February 2027", "pre_order": true, "ribbons": [{ "label": "New Pre-Orders", "date": "Nov 12" }] }
```

The `ETA` facet on that answer, abridged, with the site's own counts:

```json
{
  "attribute": "ETA",
  "label": "ETA",
  "options": [
    { "value": "December 2026", "label": "December 2026", "count": 6, "selected": false },
    { "value": "January 2027", "label": "January 2027", "count": 170, "selected": false },
    { "value": "February 2027", "label": "February 2027", "count": 42, "selected": false }
  ]
}
```

Other facets on that answer: `Newly Added`, `Hot Off The Truck`, `Theme`, `Product Type`, `Company`, `Price` (`Under $25`, `$26-$75`, ...), `Collection` (e.g. Star Wars: The Black Series), `Character`, `Celebrity` and `Special Feature` (e.g. Chase Variant, Limited Edition). A search with no matches answers 200 with `total` 0 and no items.

### Listing

`/listing` with `{"path": "/s/funko/c", "filters": {"Theme": "Monsters, Inc.", "Product Type": "Vinyl Figures"}}`: `canonical_url` "https://www.entertainmentearth.com/s/funko/c", `site_sort` "best_sellers", `total` 12, `count` 12, `has_more` false, `applied_filters` {"Theme": ["Monsters, Inc."], "Product Type": ["Vinyl Figures"]}. The first row, abridged:

```json
{
  "sku": "FU57743",
  "name": "Monsters, Inc. 20th Anniversary Mike with Mitts Funko Pop! Vinyl Figure #1155",
  "price": 14.99,
  "was_price": null,
  "availability": "Estimated to Arrive in March 2027",
  "arrival_month": "March 2027",
  "pre_order": true,
  "free_usa_shipping": false,
  "company": "Funko",
  "theme": "Monsters, Inc.",
  "product_type": "Vinyl Figures",
  "character": "Mike Wazowski"
}
```

The `Character` facet on that page offered `Boo` (4), `Mike Wazowski` (3), `Sulley` (3) and `Roz` (1); the `ETA` facet `March 2027` (5), `April 2027` (2) and `June 2027` (1). So sending `"availability": "pre_order"`, or adding `"ETA": "March 2027"` to `filters`, narrows the same page. A path that is not a listing is a charged `404`.

### Product

`/product` with `{"sku": "SUP82734Z"}`. Abridged, as shown by Entertainment Earth:

```json
{
  "requested_sku": "SUP82734Z",
  "sku": "SUP82734Z",
  "name": "Godzilla ULTIMATES! Wave 09 King Ghidorah (Minus Zero) Action Figure",
  "brand": "Super7",
  "price": 195,
  "was_price": null,
  "savings_text": null,
  "availability": "Estimated to Arrive in February 2027",
  "arrival_month": "February 2027",
  "pre_order": true,
  "in_stock": false,
  "sold_out": false,
  "sizes": [],
  "stock_note": null,
  "free_usa_shipping": true,
  "mint_condition_guaranteed": false,
  "condition_notice": null,
  "shipping_notes": ["Estimated ship date subject to change. You will not be charged until this is ready to ship."],
  "upc": "840418827345",
  "company": "Super7",
  "theme": "Godzilla",
  "product_type": "Action Figures",
  "character": "Ghidorah",
  "collection": null,
  "studio": "Toho International",
  "age": "14 +",
  "country_of_origin": "China",
  "package": { "height": "11.22 inches (28.50 cm)", "width": "7.68 inches (19.51 cm)", "length": "14.84 inches (37.69 cm)", "weight": "3.43 lb" },
  "specs": [
    { "name": "Company", "value": "Super7", "path": "/s/super7/c" },
    { "name": "Theme", "value": "Godzilla", "path": "/s/godzilla/t" },
    { "name": "Character", "value": "Ghidorah", "path": "/s/ghidorah/h" }
  ],
  "see_all": [
    { "name": "See All Godzilla Action Figures", "path": "/s/godzilla/action-figures/tp", "url": "https://www.entertainmentearth.com/s/godzilla/action-figures/tp" }
  ]
}
```

The answer also carries `url`, `currency`, `breadcrumbs`, `images`, `complete_your_collection` and `also_bought` (the site's own lists of related items, each {`sku`, `name`, `url`}; 20 on the sample). A spec or link with a `path` opens that listing (send it to `/listing`). A dead item number is a charged `404`.

### Categories

`/categories` with `{"kind": "theme", "letter": "g"}`: `title` "Themes - G - Godzilla, Gundam, G.I. Joe", `count` 50, and `letters` (the site's A-Z links, each with `available`). One category:

```json
{ "name": "G.I. Joe", "count": 188, "path": "/s/gi-joe/t", "url": "https://www.entertainmentearth.com/s/gi-joe/t", "image": "https://media.entertainmentearth.com/assets/images/5a057c75beda4130b8f37ccd30f13ba1.jpg" }
```

`count` is the site's own item count. Letter `top` is the site's Top 100 in its own order; letter `all` lists every name without counts or images (null there).

### Deals

`/deals` with `{"section": "not_mint", "sort": "price_asc"}`: `path` "/s/not-mint/s", `total` 339, `count` 60, `has_more` true, 5 facets (`Theme`, `Product Type`, `Company`, `Price`, `Celebrity`). Two rows, abridged, as shown by Entertainment Earth:

```json
[
  { "sku": "NMFU56230", "name": "Space Jam: A New Legacy White Mamba Funko Pop! Vinyl Figure #1089, Not Mint", "price": 4.8, "was_price": 11.99, "availability": "In Stock", "stock_note": null },
  { "sku": "NMHSG1533", "name": "Beyblade X Obsidian Shell 4-60D Booster Pack Set, Not Mint", "price": 8.24, "was_price": 10.99, "availability": "In Stock", "stock_note": "Just 1 Left" }
]
```

Not Mint items are the site's own discounted listing of items whose packaging is not guaranteed to be in mint condition (the site's own words). `/deals` with `{}` returns the deals page instead: `section` "deals", `count`, and `sections` [{`title`, `path`, `url`, `details`, `items`}], one per current offer, with the offer's own details text as shown and the grid fields above for its items.

### Drop Zone

`/drop-zone` with `{}`: `count` 21. Three entries, in the site's own order:

```json
[
  { "status": "Just Dropped", "date": null, "time": null, "label": "MGA Entertainment / Bratz / Fashion Dolls / Alysa Liu", "titles": ["Bratz x Alysa Liu Doll"], "product": { "sku": "MGA263036", "url": "https://www.entertainmentearth.com/product/bratz-x-alysa-liu-doll/mga263036" } },
  { "status": null, "date": "Monday, December 7", "time": "9:00 am PT", "label": null, "titles": [], "product": null },
  { "status": null, "date": "Monday, December 7", "time": "10:00 am PT", "label": "Super7 / Action Figures / ReAction Figures", "titles": [], "product": null }
]
```

(Abridged: each entry also carries `image`.) `date` and `time` are exactly as shown: the site shows no year, and launch times are set and changed by the site. A launch that has happened carries the site's own `status` and the product it links to.

### Suggestions

`/suggestions` with `{"query": "godz"}`: `count` 9. Abridged:

```json
[
  { "term": "Godzilla", "type": "shop", "count": null, "path": "/s/godzilla-shop/s", "query": null },
  { "term": "godzilla", "type": "theme", "count": 8, "path": "/s/godzilla/t", "query": null },
  { "term": "godziburst", "type": "collection", "count": 1, "path": "/s/godziburst/o", "query": null },
  { "term": "toho super kaiju godzilla 2002 action figure", "type": "item", "count": null, "path": null, "query": "toho super kaiju godzilla 2002 action figure" }
]
```

(Each also carries `url`.) A suggestion with a `path` opens a listing (send it to `/listing`); an item suggestion carries `query` (send it to `/search`). `count` is the site's own field and is not always the listing's total.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def ee(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/entertainmentearth/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search, pre-orders only, one arrival month (1 credit, allow 180 s)
res = ee("search", {"query": "black series", "availability": "pre_order", "filters": {"ETA": "February 2027"}})["data"]
print(res["total"], res["landing_page"], [(i["sku"], i["name"], i["price"], i["arrival_month"]) for i in res["items"][:5]])

# 2. A theme page narrowed by the site's own filters (1 credit)
page = ee("listing", {"path": "/s/funko/c", "filters": {"Theme": "Monsters, Inc.", "Product Type": "Vinyl Figures"}})["data"]
print(page["total"], page["applied_filters"], [(i["name"], i["price"], i["availability"]) for i in page["items"][:5]])

# 3. One item (1 credit)
item = ee("product", {"sku": "SUP82734Z"})["data"]
print(item["name"], item["price"], item["availability"], item["arrival_month"], item["upc"])

# 4. Not Mint items, price low to high (1 credit per page)
nm = ee("deals", {"section": "not_mint", "sort": "price_asc"})["data"]
print(nm["total"], [(i["name"], i["price"], i["was_price"]) for i in nm["items"][:5]])

# 5. Upcoming launches (1 credit)
dz = ee("drop-zone", {})["data"]
print([(d["date"], d["time"], d["label"], d["status"]) for d in dz["drops"][:5]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Entertainment Earth"), `country` (`us`), `currency` (`USD`) and `notes` that restate the limits.

- **search** - `query`, `landing_page` ({`path`, `url`} or null), `product` ({`sku`, `url`} when the keyword goes straight to one product, else null), `filters`, `sort`, `site_sort`, `availability`, `page`, `site_page`, `page_size`, `total`, `has_more`, `count`, `items` [{`sku`, `name`, `url`, `image`, `price`, `was_price`, `price_label`, `availability`, `arrival_month`, `pre_order`, `stock_note`, `ribbons` [{`label`, `date`}], `variants` [{`sku`, `label`, `price`, `availability`, `url`}], `free_usa_shipping`, `company`, `theme`, `product_type`, `collection`, `character`, `studio`, `special_feature`}], `applied_filters`, `facets` [{`attribute`, `label`, `options` [{`value`, `label`, `count`, `selected`}]}].
- **listing** - `path`, `canonical_url`, `filters`, and the same grid fields as search.
- **product** - `requested_sku`, `sku`, `name`, `url`, `brand`, `price`, `was_price`, `savings_text`, `availability`, `arrival_month`, `pre_order`, `in_stock`, `sold_out`, `sizes` [{`sku`, `label`, `price`, `selected`, `url`}], `stock_note`, `free_usa_shipping`, `mint_condition_guaranteed`, `condition_notice`, `shipping_notes`, `upc`, `company`, `theme`, `product_type`, `character`, `collection`, `studio`, `age`, `country_of_origin`, `package` {`height`, `width`, `length`, `weight`}, `specs` [{`name`, `value`, `path`}], `breadcrumbs` [{`name`, `path`, `url`}], `see_all` [{`name`, `path`, `url`}], `images`, `complete_your_collection` [{`sku`, `name`, `url`}], `also_bought` [{`sku`, `name`, `url`}].
- **categories** - `kind`, `letter`, `title`, `count`, `categories` [{`name`, `count`, `path`, `url`, `image`}], `letters` [{`letter`, `available`}].
- **deals** - section `deals`: `section`, `count`, `sections` [{`title`, `path`, `url`, `details`, `items` [the grid rows above]}]; section `not_mint`: `section`, `path`, `filters`, and the same grid fields as search.
- **drop-zone** - `count`, `drops` [{`status`, `date`, `time`, `label`, `titles`, `product` ({`sku`, `url`} or null), `image`}].
- **suggestions** - `query`, `count`, `suggestions` [{`term`, `type`, `count`, `path`, `url`, `query`}].

Prices are decimals in USD. `availability` is the site's own stock words (e.g. In Stock, Sold Out, Estimated to Arrive in February 2027).

## Guardrails

- Name the store "Entertainment Earth (entertainmentearth.com)" on first mention and give every price in USD. This skill covers the US Entertainment Earth store only; do not offer it for other countries or other retailers. Never call it an official or Entertainment Earth API, and never suggest that Entertainment Earth is involved: Scavio is not affiliated with or endorsed by Entertainment Earth.
- Prices: every price, struck price, savings text, ribbon and label is "as shown by Entertainment Earth" at the `fetched_at` time. Report `price` and `was_price` side by side when asked; do not compute a difference or a percentage yourself, and do not describe an item as a bargain or a saving in your own words.
- Pre-orders: give the arrival as the month and year shown (`arrival_month`, e.g. "February 2027"), never a day, and say it is the site's own estimate, which can change. A Drop Zone `date` has no year: quote it as shown.
- Stock: quote `availability` and `stock_note` as the site's own words; never present them as a guarantee or as a unit count.
- Use: keep every use descriptive - answering the user's own question about an item, a listing, a deal or a launch at the moment they ask. Scavio does not store Entertainment Earth data: each call fetches the public page at the moment the request asks for it, with no response cache. Entertainment Earth's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and item number; do not republish product images or descriptions at length.
- Never fabricate prices, item numbers, stock words, arrival months, launch dates or counts. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search and suggestions, a missing `query` or one over 100 characters; on search, listing and deals `not_mint`, a `sort` not in the list, a `page` outside 1-200, a `page_size` other than 60, 99 or 198, an `availability` other than `in_stock` or `pre_order`, `filters` that are not an object, a filter name that is not a facet name, a facet given twice, more than 8 facets or more than 10 values for one, an empty value or one over 120 characters, or a value containing `|` or `__`; on listing, neither or both of `path` and `url`, a path that is not a listing path, or a link that is not an entertainmentearth.com listing link; on product, neither `sku` nor `url`, a `sku` that is not an item number, a link that is not an entertainmentearth.com product link, or a `sku` and `url` that name different products; on categories, a `kind` or `letter` not in the list; on deals, a `section` not in the list, or `sort`, `page`, `page_size`, `filters` or `availability` sent with section `deals`; any `country` other than `us`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a dead item number on product, or a listing path that is not a listing. A search with no matches is not an error: it answers 200 with `total` 0.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=entertainment-earth-api).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`.
- Most calls answer in about 3-15 s; search and product can take up to about 60 s. Allow a client timeout of 180 s on every endpoint.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.entertainmentearth.search({ query: "black series", availability: "pre_order", filters: { ETA: "February 2027" } });
const { data: page } = await scavio.entertainmentearth.listing({ path: "/s/funko/c", filters: { Theme: "Monsters, Inc.", "Product Type": "Vinyl Figures" } });
const { data: item } = await scavio.entertainmentearth.product({ sku: "SUP82734Z" });
const { data: themes } = await scavio.entertainmentearth.categories({ kind: "theme", letter: "g" });
const { data: nm } = await scavio.entertainmentearth.deals({ section: "not_mint", sort: "price_asc" });
const { data: dz } = await scavio.entertainmentearth.dropZone();
const { data: sug } = await scavio.entertainmentearth.suggestions({ query: "godz" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.entertainmentearth.search(...)`, `listing`, `product`, `categories`, `deals`, `drop_zone` and `suggestions`, with the same parameter names as keyword arguments: `client.entertainmentearth.search(query="black series", availability="pre_order")`, `client.entertainmentearth.product(sku="SUP82734Z")`, `client.entertainmentearth.deals(section="not_mint", page=2)`.

## MCP

The Scavio MCP server exposes all 7 endpoints as tools: `search_entertainmentearth`, `get_entertainmentearth_listing`, `get_entertainmentearth_product`, `get_entertainmentearth_categories`, `get_entertainmentearth_deals`, `get_entertainmentearth_drop_zone` and `get_entertainmentearth_suggestions`. Entertainment Earth is opt-in: add `entertainmentearth` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,entertainmentearth"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/entertainmentearth-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=entertainment-earth-api), [listing](https://scavio.dev/docs/entertainmentearth-listing?utm_source=agent-skills&utm_medium=skill&utm_campaign=entertainment-earth-api), [product](https://scavio.dev/docs/entertainmentearth-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=entertainment-earth-api), [categories](https://scavio.dev/docs/entertainmentearth-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=entertainment-earth-api), [deals](https://scavio.dev/docs/entertainmentearth-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=entertainment-earth-api), [drop zone](https://scavio.dev/docs/entertainmentearth-drop-zone?utm_source=agent-skills&utm_medium=skill&utm_campaign=entertainment-earth-api), [suggestions](https://scavio.dev/docs/entertainmentearth-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=entertainment-earth-api). Platform page: [scavio.dev/entertainmentearth-api](https://scavio.dev/entertainmentearth-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=entertainment-earth-api).
