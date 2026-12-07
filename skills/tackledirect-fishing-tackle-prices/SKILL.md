---
name: tackledirect-fishing-tackle-prices
description: TackleDirect API for TackleDirect (tackledirect.com, the US online fishing tackle store; one US store; USD) - what a rod, reel, line, lure or hook costs at TackleDirect, as shown by TackleDirect - the grid's Our Price, the struck-through MSRP, the price range of a group whose models differ, the site's own on-sale flag and sale percent figure, and on the product page the price with the site's own label (Now), the Was price, the site's own '% Off' text, MSRP and 'You save' text, with the site's own stock code and words (In-Stock, Available at its vendors, Pre-Order), in-stock and purchasable flags (on 2026-12-07 the OTI Raptor Lure Hooks 10/0 - 3 Pack, SKU OTI-5106-10, showed $4.49 labeled Now, Was $8.99 and '50% Off'); keyword search or a browse of the whole store by filters, 50 a page up to page 200, in the site's seven sorts with the site's own filters and their counts (brand, tackle type, price, rating, sale percent off, classification, target species, fishing location, special and more), the items on sale and closeouts as search filters, SKU, child SKUs, free shipping, new flag, rating and the site's own labels (Best Sellers); one product by link or SKU with UPC, MPN, GTIN, rating and count, the Prop 65 text and breadcrumbs; every model of a group page (rods in several lengths and powers, line in several tests) with its SKU, price and availability; the review rollup with the 1-5 star breakdown, the recommend share and the first 10 reviews with pros and cons; search box suggestions. 5 endpoints, 1 credit each. US store only, no unit counts, no category endpoint, no stores, no review paging, no reviewer names, no member prices.
version: 1.0.0
tags: tackledirect, tackle-direct, tackledirect-com, tackledirect-api, tackle-direct-api, tackledirect-prices, tackledirect-sale, tackledirect-closeout, tackledirect-reviews, tackledirect-search, fishing-tackle, fishing-tackle-prices, fishing-gear, fishing-rods, fishing-reels, fishing-line, fishing-lures, fishing-hooks, terminal-tackle, saltwater-fishing, freshwater-fishing, fly-fishing, outdoor, product-search, product-data, product-reviews, search-suggestions, upc, gtin, us-retail, usd, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/tackledirect-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=tackledirect-fishing-tackle-prices
---

# TackleDirect API - Fishing Tackle Prices, Sale and Closeout, Reviews

Read TackleDirect (tackledirect.com), the US online fishing tackle store: keyword search or a browse of the whole store by its own filters, one product, every model of a group page, a product's reviews, and the search box suggestions. All 5 endpoints return structured JSON and cost 1 credit each.

This skill covers the one US store, in USD (`country` accepts `us` only). TackleDirect sells online; it has no stores, so there is no store or store stock endpoint. Scavio is not affiliated with or endorsed by TackleDirect; this skill reads the public pages of the store on request.

**The job this skill is for: what an item costs at TackleDirect and whether the site shows it in stock, as shown by TackleDirect.** Search rows carry `sku`, `name`, `brand`, `price` (the grid's Our Price), `msrp`, `price_from` / `price_to` for a group, the site's `on_sale` flag and `sale_percent_off` figure, the site's `stock_code` and `stock_text`, `free_shipping`, `new`, `rating`, `has_options`, `child_skus` and the site's own `labels`. `/product` adds the price with the site's own `price_label` (`Now`), the `was_price`, the site's own `percent_off_text`, `msrp`, `you_save_text`, `in_stock`, `purchasable`, `availability`, UPC, MPN, GTIN, `rating_count`, the Prop 65 text and breadcrumbs. `/product-group` lists each model of a group page with its SKU, price and availability. `/reviews` returns the rollup and the first 10 reviews.

Six limits shape every answer, so say them plainly:
- **Prices are as shown by TackleDirect.** `price` is the price the site shows, `msrp` the MSRP it shows struck through, `was_price` the Was price on the product page, and `price_label` (`Now`), `percent_off_text` (`50% Off`), `you_save_text` and `sale_percent_off` the site's own words and figures. Scavio computes no saving and no percentage.
- **No unit counts.** The site publishes none. Stock is the site's own `stock_code` and `stock_text` in search (1 `In-Stock` at TackleDirect, 2 `Available` at its vendors, 3 `Pre-Order`; 0 shows no status), and the page's own `in_stock`, `purchasable` and `availability` on a product.
- **A group page has no price of its own.** A search row with `has_options` true is a page for several models (a rod in several lengths, a line in several tests): its `price` is null and `price_from` / `price_to` give the range when the models differ. `/product` on such a page answers `item_type` `group` with every price field null; send its `url` to `/product-group` for each model's SKU, price and availability.
- **Sale and closeout items are search filters.** There is no category endpoint and no sale page endpoint. Send `{"nt_item_availability": "On Sale"}` (or `"Closeout"`) in `filters`, with or without keywords.
- **Reviews are the first 10 only.** `/reviews` returns the rollup and up to the first 10 reviews the product page shows, in its own order. Later reviews are not offered, and reviewer names and locations are never returned. Models of one product family share their reviews (`review_family`).
- **Anonymous view only.** Items the site sells to its members only are not offered, and no member price is ever returned.

Not available: other countries, category pages, stores and store stock, unit counts, member prices, review paging, questions and answers, the long marketing description, price history, orders, carts and checkout. `/product` carries no image; use `items[].image` of search or `image` of `/product-group`.

Why not the official API: TackleDirect offers no public developer API for product data. This skill reads the public pages of tackledirect.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search TackleDirect by keyword with prices as shown, MSRP, the site's on-sale flag, stock status and ratings
- Browse TackleDirect by its own filters (brand, tackle type, price, rating, sale percent off, target species, fishing location and more) in the site's seven sorts
- List the items TackleDirect shows on sale or as closeouts
- Read one TackleDirect product by link or SKU: the price with the site's own label, Was price, '% Off' text, MSRP, stock flags, UPC, MPN and GTIN
- List every model of a TackleDirect group page (rod lengths and powers, line tests) with its SKU, price and availability
- Read a TackleDirect product's review rollup and its first 10 reviews
- Get the searches the TackleDirect search box suggests for a few letters

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=tackledirect-fishing-tackle-prices) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=tackledirect-fishing-tackle-prices) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A TackleDirect call costs 1 credit, so 50 credits cover up to 50 calls.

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
| `POST /api/v1/tackledirect/search` | Keyword search, or a browse of the whole store by filters: 50 items per page in one of the site's seven sorts, with the site's own filters and their counts, prices as shown and the site's stock status | 1 |
| `POST /api/v1/tackledirect/product` | One product by link or SKU: price with the site's own label, Was price, '% Off' text, MSRP, stock flags, UPC, MPN, GTIN, rating and count, Prop 65 text and breadcrumbs | 1 |
| `POST /api/v1/tackledirect/product-group` | Every model of a group page: SKU, name, link, price, availability and image | 1 |
| `POST /api/v1/tackledirect/reviews` | The review rollup (rating, count, 1-5 star breakdown, recommend share) and the first 10 reviews with pros and cons | 1 |
| `POST /api/v1/tackledirect/suggestions` | The searches the site's search box suggests for a few letters | 1 |

## Workflow

1. **Find the item.** `/search` with `query` (or `/suggestions` first for the site's own wording). Narrow with `filters` built from the answer's own `facets`; browse the items on sale with `{"filters": {"nt_item_availability": "On Sale"}}`.
2. **Read one product.** `/product` with a row's `url`, or with a `sku` (a row's `sku` or one of its `child_skus`).
3. **Price every model of a group.** A row with `has_options` true (or a product with `item_type` `group`): `/product-group` with its `url`.
4. **Read the reviews.** `/reviews` with the product's `url`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search | Keywords, 1-100 characters, e.g. `gamakatsu octopus hook`. Optional when `filters` are sent (a browse of the whole store by filters) |
| `sort` | search | `relevance` (default), `most_popular`, `highest_rated`, `best_selling`, `newest`, `price_asc` or `price_desc` (the site's own sorts) |
| `page` | search | Page number, 50 items per page, 1-200 (default 1) |
| `filters` | search | The site's own filters: `facets[].param` of an answer -> one `facets[].options[].value` or a list of them, as returned (plain text), e.g. `{"manufacturer": ["Gamakatsu"], "nt_hooks": ["Circle"]}`. Several values of one facet match any of them. Range facets (`ss_price`, `pd_rating`, `item_on_sale_percent`) take one `"low-high"` value with `*` for an open end (`"10-24.99"`, `"*-10"`), or `{"low": 10, "high": 24.99}`. Items on sale: `{"nt_item_availability": "On Sale"}`; closeouts: `"Closeout"`. Up to 10 facets and 20 values per facet |
| `url` | product (send `url` or `sku`), product-group (required), reviews (required) | A TackleDirect product link (`https://www.tackledirect.com/<product>.html`, `items[].url` of search), or its path, e.g. `/penn-ally-ii-boat-conventional-rods.html` |
| `sku` | product | Or a SKU as the site writes it, `items[].sku` or one of `child_skus`, e.g. `OTI-5106-10`: the page the site's own search box opens for it |
| `query` | suggestions (required) | The letters typed into the site's search box, 2-60 characters, e.g. `penn re` |
| `country` | every endpoint | Optional, `us` only (the default) |

## Examples

### Search

`/search` with `{"query": "gamakatsu octopus hook"}`: `total` 9, `page_size` 50, `total_pages` 1, `has_more` false, 14 `facets`. The first row, abridged, as shown by TackleDirect:

```json
{
  "sku": "GAM-0051-4",
  "product_id": "25967",
  "name": "Gamakatsu Octopus Hooks",
  "brand": "Gamakatsu",
  "url": "https://www.tackledirect.com/gamochook.html",
  "price": null,
  "msrp": null,
  "price_from": 1.99,
  "price_to": 64.99,
  "on_sale": false,
  "sale_percent_off": null,
  "stock_code": 0,
  "stock_text": null,
  "free_shipping": true,
  "new": false,
  "rating": 5,
  "has_options": true,
  "child_skus": ["GAM-0003-1", "GAM-0003-2", "GAM-0003-3"],
  "offers": ["Free Shipping"],
  "labels": ["Best Sellers"],
  "date_added": "2010-05-28"
}
```

This row is a group page (`has_options` true, 70 `child_skus` in the sample): no price of its own, the range the grid shows, and each model's price through `/product-group`. A row with one price, abridged: `{"sku": "GAM-0005-4", "name": "Gamakatsu Walleye & Steelhead Assortment", "price": 12.99, "price_from": null, "price_to": null}`. One facet, as returned:

```json
{ "param": "nt_hooks", "label": "Hooks", "type": "value", "multiple": true, "options": [{ "value": "Octopus", "label": "Octopus", "count": 8, "selected": false }, { "value": "Circle", "label": "Circle", "count": 6, "selected": false }, { "value": "J", "label": "J", "count": 4, "selected": false }] }
```

Send it back as `{"query": "gamakatsu octopus hook", "filters": {"nt_hooks": ["Circle"], "ss_price": "*-10"}}`. A filter value the site does not know is not refused: the items come back without it and a note names it. The first page holds 49 items: its 50th slot is the site's own banner, which `total` counts. A keyword the site's search box sends to a landing page still answers the keyword's own search results, and `redirected_to` names that page.

### Items on sale

`/search` with `{"filters": {"nt_item_availability": "On Sale"}, "sort": "price_asc"}` lists the items the site shows on sale, sorted Price: Low to High, with no keywords; `{"query": "penn reel", "filters": {"nt_item_availability": "Closeout"}}` the closeouts for a keyword. `sale_percent_off` on a row is the site's own figure.

### Product

`/product` with `{"url": "https://www.tackledirect.com/ocean-tackle-international-oti-5106-10-raptor-lure-hooks-10-0-3pk.html"}` (or `{"sku": "OTI-5106-10"}`). Abridged, as shown by TackleDirect:

```json
{
  "name": "OTI Raptor Lure Hooks 10/0 - 3 Pack",
  "brand": "OTI",
  "product_id": "36732",
  "sku": "OTI-5106-10",
  "upc": "810679012385",
  "mpn": "OTI-5106-10",
  "gtin": "810679012385",
  "item_type": "product",
  "price": 4.49,
  "price_text": "$4.49",
  "price_label": "Now",
  "was_price": 8.99,
  "was_price_text": "$8.99",
  "percent_off_text": "50% Off",
  "msrp": null,
  "you_save_text": null,
  "price_hidden": false,
  "in_stock": true,
  "purchasable": true,
  "availability": "instock",
  "rating": 5,
  "rating_count": 15,
  "review_family": "ocean-tackle-international-raptor-lure-hooks",
  "breadcrumbs": [
    { "name": "Saltwater Fishing Tackle", "url": "https://www.tackledirect.com/salfis.html" },
    { "name": "Saltwater Terminal Tackle", "url": "https://www.tackledirect.com/terminal.html" }
  ]
}
```

Say "$4.49 (Now), Was $8.99, 50% Off, as shown by TackleDirect". The product also carries `requested`, `url`, `msrp_text`, `call_for_price_message`, `purchasing_message`, `stock_message` and `prop65_warning` (the page's own Prop 65 text). A group page answers `item_type` `group` with every price field null: send it to `/product-group`. An unknown link or SKU, or a category page link, is a charged `404`.

### Product group

`/product-group` with `{"url": "https://www.tackledirect.com/penn-ally-ii-boat-conventional-rods.html"}`: `name` "Penn Ally II Offshore Boat Conventional Rods", `brand` "Penn", `count` 11. Two of the models, as shown by TackleDirect:

```json
[
  {
    "sku": "PEN-2227",
    "name": "Penn Ally II Offshore Boat ALLYBWII1530C70WM Conventional Rod",
    "url": "https://www.tackledirect.com/penn-allybwii1530c70wm-ally-ii-boat-conventional-rod.html",
    "price": 179.95,
    "currency": "USD",
    "availability": "OutOfStock",
    "in_stock": false
  },
  {
    "sku": "PEN-2230",
    "name": "Penn Ally II Offshore Boat ALLYBWII3050C60RS Conventional Rod",
    "url": "https://www.tackledirect.com/penn-allybwii3050c60rs-ally-ii-boat-conventional-rod.html",
    "price": 279.95,
    "currency": "USD",
    "availability": "InStock",
    "in_stock": true
  }
]
```

`availability` is the page's own code (`InStock`, `OutOfStock`, `PreOrder` ...). Each model also carries its `image`; the answer carries `requested`, `url`, `mpn` and `image`. Send a model's `url` to `/product` for its Was price, MSRP and flags. This is the slowest endpoint: it can take 20 to 60 seconds, so allow a client timeout of 180 seconds. An attempt that fails at the source is retried once by Scavio, then answered as an unbilled `502`. A page with one model answers that one model with a note.

### Reviews

`/reviews` with `{"url": "https://www.tackledirect.com/seaguar-invisx-fluorocarbon-line.html"}`: `name` "Seaguar InvizX Fluorocarbon Fishing Line", `rating` 4.8, `review_count` 29, `recommend_percent_text` "97%", `count` 10. Abridged, as shown by TackleDirect:

```json
{
  "rating_breakdown": [
    { "stars": 5, "percent_text": "86%", "count": 25 },
    { "stars": 4, "percent_text": "10%", "count": 3 },
    { "stars": 3, "percent_text": "0%", "count": 0 },
    { "stars": 2, "percent_text": "0%", "count": 0 },
    { "stars": 1, "percent_text": "3%", "count": 1 }
  ],
  "reviews": [
    {
      "rating": 5,
      "title": "Great line",
      "text": "This is a fluorocarbon and works well in fresh and saltwater. Even the most finicky of fish will bite.",
      "date": "June 26, 2022",
      "verified_buyer": false,
      "pros": ["Small diameter and very strong, nearly invisible"],
      "cons": ["Expensive and doesn?t last long if exposed to lots of sun"]
    }
  ]
}
```

Only the first 10 reviews are returned (29 exist here). `date` is as shown; `verified_buyer` is the site's Verified Buyer badge; `pros` and `cons` are the reviewer's own lists. The answer also carries `requested` and `review_family`: models of one family share their reviews. Reviews usually take 10 to 20 seconds.

### Suggestions

`/suggestions` with `{"query": "penn re"}`: `count` 6, `suggestions` ["penn reel", "penn reels", "reel penn", "penn saltwater spinning reels", "penn pursuit iv spinning reel", "penn authority reel"], in the site's own order. Send one as `query` to search.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def tackledirect(endpoint, body, timeout=60):
    r = requests.post(f"{BASE}/api/v1/tackledirect/{endpoint}", headers=HEADERS, json=body, timeout=timeout)
    r.raise_for_status()
    return r.json()

# 1. Search, then narrow by one facet value from the answer (1 credit each)
res = tackledirect("search", {"query": "gamakatsu octopus hook"})["data"]
print(res["total"], [(f["param"], [o["value"] for o in f["options"][:3]]) for f in res["facets"][:3]])
res = tackledirect("search", {"query": "gamakatsu octopus hook", "filters": {"nt_hooks": ["Circle"]}})["data"]
print([(i["sku"], i["name"], i["price"], i["price_from"], i["price_to"], i["stock_text"]) for i in res["items"][:5]])

# 2. The items on sale, sorted Price: Low to High (1 credit)
sale = tackledirect("search", {"filters": {"nt_item_availability": "On Sale"}, "sort": "price_asc"})["data"]
print(sale["total"], [(i["name"], i["price"], i["msrp"], i["sale_percent_off"]) for i in sale["items"][:5]])

# 3. One product by SKU (1 credit)
item = tackledirect("product", {"sku": "OTI-5106-10"})["data"]
print(item["name"], item["price"], item["price_label"], item["was_price"], item["percent_off_text"], item["in_stock"])

# 4. Every model of a group page: allow 180 s (1 credit)
group = tackledirect("product-group", {"url": "https://www.tackledirect.com/penn-ally-ii-boat-conventional-rods.html"}, timeout=180)["data"]
print([(c["sku"], c["price"], c["availability"]) for c in group["children"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("TackleDirect"), `country` (`us`), `currency` (`USD`) and `notes` that restate the limits.

- **search** - `query`, `sort`, `page`, `page_size` (50), `total`, `total_pages`, `has_more`, `count`, `redirected_to`, `corrected_query`, `did_you_mean`, `filters` [{`param`, `values`}], `applied_filters` [{`param`, `value`, `label`}], `items` [{`sku`, `product_id`, `name`, `brand`, `url`, `image`, `price`, `msrp`, `price_from`, `price_to`, `on_sale`, `sale_percent_off`, `stock_code`, `stock_text`, `free_shipping`, `new`, `rating`, `has_options`, `child_skus`, `offers`, `labels`, `date_added`}], `facets` [{`param`, `label`, `type`, `multiple`, `options` [{`value`, `label`, `count`, `selected`}]}], `sorts` [{`sort`, `label`, `selected`}].
- **product** - `requested`, `name`, `brand`, `url`, `product_id`, `sku`, `upc`, `mpn`, `gtin`, `item_type` (`product` or `group`), `price`, `price_text`, `price_label`, `was_price`, `was_price_text`, `percent_off_text`, `msrp`, `msrp_text`, `you_save_text`, `price_hidden`, `call_for_price_message`, `in_stock`, `purchasable`, `purchasing_message`, `stock_message`, `availability`, `rating`, `rating_count`, `review_family`, `prop65_warning`, `breadcrumbs` [{`name`, `url`}].
- **product-group** - `requested`, `name`, `brand`, `url`, `mpn`, `image`, `count`, `children` [{`sku`, `name`, `url`, `price`, `currency`, `availability`, `in_stock`, `image`}].
- **reviews** - `requested`, `name`, `review_family`, `rating`, `review_count`, `rating_breakdown` [{`stars`, `percent_text`, `count`}], `recommend_percent_text`, `count`, `reviews` [{`rating`, `title`, `text`, `date`, `verified_buyer`, `pros`, `cons`}].
- **suggestions** - `query`, `count`, `suggestions` (strings).

Prices are decimals in USD. A price the product page does not show (a group page, a call-for-price item: `price_hidden`) leaves every price field null.

## Guardrails

- Name the store "TackleDirect (tackledirect.com)" on first mention and give every price in USD. This skill covers the one US online store; do not offer it for other countries, for stores or store stock, or for other retailers. Never call it an official or TackleDirect API, and never suggest that TackleDirect is involved: Scavio is not affiliated with or endorsed by TackleDirect.
- Prices: every price, label, '% Off' text, MSRP, flag and stock status is "as shown by TackleDirect" at the `fetched_at` time. Report a price beside its Was price or MSRP when asked; do not compute a difference or a percentage yourself (quote `percent_off_text`, `you_save_text` or `sale_percent_off` when the site gives one), and do not describe an item as a bargain in your own words.
- Group pages: when `price` is null on a group row or `item_type` is `group`, say the page shows no single price; quote `price_from` / `price_to` as the site's range or the models' own prices from `/product-group`. Never pick one model's price as the group's price.
- Stock: `stock_code`, `stock_text`, `in_stock`, `purchasable` and `availability` are the site's own status, not units. Never state or estimate a quantity, and never treat a status as a hold or a guarantee.
- Reviews: quote ratings and review text as shown; say that only the first 10 are returned; never name a reviewer, and never summarize the reviews into themes of your own as if the site said them.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its models or its reviews at the moment they ask. Scavio does not store TackleDirect data: each call fetches the public page at the moment the request asks for it, with no response cache. TackleDirect's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and SKU; do not link deep into tackledirect.com pages, and do not republish product images, descriptions or review text at length.
- Never fabricate prices, SKUs, stock status, ratings or reviews. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search, neither `query` nor `filters`, a `query` over 100 characters, a `sort` not in the list, a `page` outside 1-200, `filters` that are not an object of facet params to text values, a filter name that is not a facet param, more than 10 facets or 20 values, or a range facet whose value is not one `"low-high"` range; on product, neither or both of `url` and `sku`, a link that is not a TackleDirect product link, or a SKU that is not as the site writes it; on product-group and reviews, a missing `url`, a link that is not a TackleDirect product link, or a `sku`; on suggestions, a `query` under 2 or over 60 characters; any `country` other than `us`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown link or SKU, or a category page link sent as a product.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=tackledirect-fishing-tackle-prices).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`. Wait and ask again.
- Search, suggestions and product usually answer in 1 to 5 seconds and reviews in 10 to 20; a standard client timeout is enough for them. `/product-group` can take 20 to 60 seconds: allow 180 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.tackledirect.search({ query: "gamakatsu octopus hook" });
const { data: sale } = await scavio.tackledirect.search({ filters: { nt_item_availability: "On Sale" }, sort: "price_asc" });
const { data: item } = await scavio.tackledirect.product({ sku: "OTI-5106-10" });
const { data: group } = await scavio.tackledirect.productGroup({ url: "https://www.tackledirect.com/penn-ally-ii-boat-conventional-rods.html" });
const { data: reviews } = await scavio.tackledirect.reviews({ url: "https://www.tackledirect.com/seaguar-invisx-fluorocarbon-line.html" });
const { data: hints } = await scavio.tackledirect.suggestions({ query: "penn re" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.tackledirect.search(...)`, `product`, `product_group`, `reviews` and `suggestions`, with the same parameter names as keyword arguments: `client.tackledirect.search(query="gamakatsu octopus hook")`, `client.tackledirect.product(sku="OTI-5106-10")`, `client.tackledirect.product_group(url="https://www.tackledirect.com/penn-ally-ii-boat-conventional-rods.html")`.

## MCP

The Scavio MCP server exposes all 5 endpoints as tools: `search_tackledirect`, `get_tackledirect_product`, `get_tackledirect_product_group`, `get_tackledirect_reviews` and `get_tackledirect_suggestions`. TackleDirect is opt-in: add `tackledirect` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,tackledirect"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/tackledirect-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=tackledirect-fishing-tackle-prices), [product](https://scavio.dev/docs/tackledirect-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=tackledirect-fishing-tackle-prices), [product group](https://scavio.dev/docs/tackledirect-product-group?utm_source=agent-skills&utm_medium=skill&utm_campaign=tackledirect-fishing-tackle-prices), [reviews](https://scavio.dev/docs/tackledirect-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=tackledirect-fishing-tackle-prices), [suggestions](https://scavio.dev/docs/tackledirect-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=tackledirect-fishing-tackle-prices). Platform page: [scavio.dev/tackledirect-api](https://scavio.dev/tackledirect-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=tackledirect-fishing-tackle-prices).
