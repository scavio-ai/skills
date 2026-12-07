---
name: taylormade-api
description: TaylorMade API for TaylorMade (taylormadegolf.com, the golf club and golf ball brand's own US store in USD, and taylormadegolf.co.uk, its UK store in GBP, for search, category and product; reviews and search suggestions on the US store) - what TaylorMade drivers, fairways, irons, wedges, putters (Spider), golf balls and gear cost on the brand's own store today, as shown by TaylorMade - the price and the struck price the site shows next to it, its own badges and promotion texts as written, the site's stock text for the product, the stock choices (hand, shaft, flex, loft, color, size) with the site's own selectable flag, the custom-build choices (shaft, grip, weights, length and more) with the upcharge the site shows next to each, never added into a price, the loyalty points a purchase earns and the rating line; a price the store hides ("See Price in Cart") is flagged and never returned, and neither is a member price (on 2026-12-07 the Qi4D LS Driver, product DW-TC438, read $649.99, "In Stock", rated 4.8 from 120 ratings, with some custom shafts at "+$420.00" as shown; the Qi Irons read $899.99 with $999.99 struck and the site's "SALE" badge; on the UK store the Kalea Gold Spider S Putter read 249.00 GBP); keyword search and category pages (/drivers/, /irons/, /putters/), 24 items per page with paging and the site's total, in the site's own order or its price sorts, with the site's own filters (family, player type, hand, flex, color, size, sale) and a price band; the first 8 reviews of a product with the site's totals, average, star distribution and recommendation counts, never a reviewer name; what the search box suggests for 3 or more characters (products and searches, no prices). 5 endpoints, 1 credit each; usually 5 to 70 s, allow 180 s. Unit counts, stock per variant, stores, the fitting locator, later reviews and TaylorMade's other country stores are not offered.
version: 1.0.0
tags: taylormade, taylormade-api, taylormade-golf, taylormadegolf-com, taylormade-product-data, taylormade-prices, taylormade-golf-prices, taylormade-sale, taylormade-stock, taylormade-in-stock, taylormade-reviews, taylormade-drivers, taylormade-driver, taylormade-irons, taylormade-fairway-woods, taylormade-wedges, taylormade-putters, taylormade-golf-balls, taylormade-gloves, taylormade-uk, spider-putter, spider-tour, spider-tour-x, spider-zt, qi4d, qi4d-driver, qi4d-ls, qi-max-irons, qi-irons, sim2, kalea, tp5, custom-golf-clubs, shaft-upcharge, golf, golf-balls, golf-clubs, golf-drivers, golf-irons, putters, golf-equipment, product-search, product-data, product-reviews, stock-status, ecommerce, usd, gbp, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/taylormade-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=taylormade-api

---

# TaylorMade API (taylormadegolf.com) - Golf Driver, Iron, Putter and Golf Ball Prices, Custom Shaft Upcharges, Reviews

Read TaylorMade (taylormadegolf.com and its UK store), the golf club and golf ball brand's own store: keyword search and category pages with the site's own filters, one product with its price, stock text, stock choices and custom-build choices, the first reviews of a product with the site's totals, and what the search box suggests. All 5 endpoints return structured JSON and cost 1 credit each.

`country` picks the store: `us` (the default: taylormadegolf.com, USD) or `gb` (taylormadegolf.co.uk, GBP; `uk` is accepted), each with its own catalog, prices and currency. Search, category and product cover both stores; reviews and suggestions cover the US store only. TaylorMade's other country stores (Canada, Korea and others) are not offered. Scavio is not affiliated with or endorsed by TaylorMade; this skill reads the public pages of the store on request.

**The job this skill is for: what a TaylorMade club, ball or piece of gear costs on the brand's own store today, and which choices it comes in, as shown by TaylorMade.** Search and category rows carry `pid`, `name`, the site's own `price` and `list_price` with their texts, `badges`, `promotions` and `colors`. `/product` adds the site's stock text, the stock choices (hand, shaft, flex, loft, color, size), the custom-build choices with their upcharges, loyalty points and the rating line; `/reviews` gives the site's review totals and the first 8 reviews.

Eight limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint on both stores is 1 credit. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Every endpoint usually takes 5 to 70 s, up to about 180 s with a retry: allow a client timeout of 180 s on every call.
- **Prices are as shown by TaylorMade**, in the store's currency. `price` is the price it sells at today, `list_price` the struck price it shows next to it (`null` when none is shown), and `price_text` / `list_price_text` the same prices as written. `price_max` is the high end where the site shows a range. `badges` and `promotions` are the site's own labels as written. Scavio computes no saving and no total.
- **Some items carry no price.** `price_hidden` marks an item whose price the store does not show on the page: every price figure is `null` and `price_message` is what the site shows instead (e.g. "See Price in Cart"). `member_price_shown` marks an item with a separate price for signed-in members: the member price is never returned. A search or category row without a price can also be a page that groups several products.
- **Custom-build upcharges are shown, never added.** `custom_options` lists the custom-build choices (shaft, grip, weights, length and more) with `upcharge` (e.g. `420`) and `upcharge_text` (e.g. "+$420.00") exactly as the site shows them. `price` never includes one. The list is empty for a product without custom choices, and can be empty when the page had not finished loading them: an empty list does not prove there are none.
- **Stock is the site's text for the product, never a count.** `availability` ("In Stock") and `available` describe the product as its page opens, before a hand, loft or size is picked; `availability` can be `null`, as in our UK capture. `options[].values[].selectable` is `false` where the site greys a choice out. No unit counts, no stock per variant and no store stock.
- **Reviews: the first 8.** `/reviews` returns up to 8 reviews in the site's own order with the site's totals. Later pages are not offered. Reviewer names, nicknames and locations are never returned.
- **Some searches lead to one of TaylorMade's own pages** (e.g. `tp5`, `headcover`). A plain search returns that page's items and names the page in `landing_url`; with a sort, a filter, a price band or a later page, the same search is a charged `404` that names the page to send to `/category`.

Not available: unit counts, stock per variant, store stock, stores, the fitting locator, hidden prices, member prices, prices with upcharges added, review pages after the first, review photos, reviewer names, images, TaylorMade's other country stores, price history, orders, carts and checkout.

Why not the official API: TaylorMade offers no public developer API for product or price data. This skill reads the public pages of the store on request instead, with no account.

See also: `titleist-api` for another golf brand's own store, and multi-brand stores where they carry the same TaylorMade model, `dicks-sporting-goods-api`, `amazon-product-data`, `walmart-product-data`, `scheels-api`, `sportchek-api`. Compare only the same model and build, each with its date and currency.

## When to trigger

Use this skill when the user asks to:
- Search TaylorMade by keyword (spider putter, driver, wedge, glove) with prices, struck prices and the site's own badges
- Read a TaylorMade category page (drivers, irons, putters) with the site's own filters, by price in either direction, or within a price band
- Read one TaylorMade product: its price and struck price, the site's stock text, every hand, shaft, flex, loft, color or size it comes in, loyalty points and rating
- See which custom shafts, grips or other build choices TaylorMade shows for a club, and the upcharge shown next to each
- Read an item on the UK store in GBP
- Read the first reviews of a TaylorMade product with the site's average, star distribution and recommendation counts
- See what TaylorMade's search box suggests for a few letters

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=taylormade-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=taylormade-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A TaylorMade call costs 1 credit, so 50 credits cover up to 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Allow 180 s on every endpoint.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/taylormade/search` | The site's search results for the words typed: 24 per page with paging, the site's total, its own filters, a price band and two price sorts | 1 |
| `POST /api/v1/taylormade/category` | One category page by path or link: 24 per page with paging, the site's total, its own filters, a price band and two price sorts | 1 |
| `POST /api/v1/taylormade/product` | One product by pid or link: price and struck price, the site's stock text, badges, stock choices, custom-build choices with upcharges as shown, loyalty points, rating | 1 |
| `POST /api/v1/taylormade/reviews` | The site's review totals, average, star distribution and recommendation counts, with the first 8 reviews (US store) | 1 |
| `POST /api/v1/taylormade/suggestions` | What the search box suggests for 3 or more characters: up to 3 products with their pid, and the searches it proposes, no prices (US store) | 1 |

## Workflow

1. **Find the item.** `/search` with a `query`, or `/category` with a `path` (e.g. `/drivers/`, or a `breadcrumbs[].url` of a product sent as `url`). Narrow with `filters` built from the answer's own `facets`; page with `page` while `has_more` is true.
2. **If `landing_url` is set** and you need a sort, a filter or a later page, send that link to `/category` as `url` with the same fields.
3. **Read one product.** `/product` with a `pid` (e.g. `DW-TC438`), or the product `url`. `redirected` is true when TaylorMade sent that id to the page of another product id.
4. **Read the reviews.** `/reviews` with the same `pid` (US store).
5. **The UK store.** Send search, category or product with `country` `gb`. Each store has its own catalog: take a pid from a search on the same store.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search, suggestions (required) | The words typed into the site's search box, up to 100 characters, e.g. `spider putter`. Suggestions need at least 3 characters |
| `path` | category (send `path` or `url`) | A category path as breadcrumbs and the site's menu link it, e.g. `/drivers/`, `/irons/`, `/putters/`, `/balls-core/` |
| `url` | category | Or a category link on a TaylorMade store, such as `landing_url` of a search; its store picks the country |
| `sort` | search, category | `price_asc` or `price_desc`. Omit for the site's own order |
| `page` | search, category | Page number, 1-60 (default 1); 24 items per page |
| `filters` | search, category | The site's own filters: `facets[].id` of an answer -> one of its `facets[].options[].value` as returned, or an array of them, e.g. `{"tm_player_type": "Game Improvement"}`, `{"tm_enrich_hand": "Left"}`. Up to 6 filters, up to 10 values each. Each list offers its own. A price band goes in `min_price` / `max_price`, not in `filters` |
| `min_price`, `max_price` | search, category | A price band in the store's currency, one or both; the `price` facet's options carry `min_price` / `max_price` to send, e.g. `200` and `400` |
| `pid` | product, reviews (send `pid` or `url`) | A product id: `items[].pid` of search or category, `products[].pid` of suggestions, or the id that ends a product link, e.g. `DW-TC438` |
| `url` | product, reviews | Or a product link on a TaylorMade store; its store picks the country |
| `country` | every endpoint | `us` (default) or `gb`. Reviews and suggestions: `us` only |

Send ids, paths and filter values as strings, and `page`, `min_price` and `max_price` as numbers.

## Examples

All captured on 2026-12-07.

### Search

`/search` with `{"query": "spider", "sort": "price_asc", "filters": {"tm_comfil_size": "34\""}}` (US store): `total` 25, `count` 24, `has_more` true, `landing_url` null, 3 `facets` (`price`, `refinementColor`, `tm_comfil_size`). Two rows, abridged, as shown by TaylorMade:

```json
[
  {
    "pid": "DW-TC904",
    "name": "Spider Ghost White",
    "price": 249.99,
    "price_max": null,
    "price_text": "$249.99",
    "list_price": null,
    "list_price_text": null,
    "price_hidden": false,
    "price_message": null,
    "member_price_shown": false,
    "badges": [],
    "promotions": [],
    "colors": []
  },
  {
    "pid": "DW-TE614",
    "name": "Spider ZT",
    "price": 449.99,
    "price_text": "$449.99",
    "list_price": null,
    "badges": [],
    "colors": [{ "value": "M52000", "name": "Silver/Black" }, { "value": "M36010", "name": "Black/Black" }]
  }
]
```

One facet option of the `price` facet, as returned: `{"value": "$200-$400", "label": "$200-$400", "selected": false, "min_price": 200, "max_price": 400}`. Send it back as `"min_price": 200, "max_price": 400`. TaylorMade shows no count per option. A list row carries no stock field; a badge can say it in the site's own words (one row of this answer has the badge "Sold Out"), so call `/product` for the stock text. A filter value the site does not apply is a charged `404`; words the site finds nothing for answer an empty list, charged as a normal call.

### Category

`/category` with `{"path": "/irons/", "sort": "price_desc", "filters": {"tm_player_type": "Game Improvement"}}`: `title` "Irons", `total` 6, `count` 6, `has_more` false, 7 `facets` (Family, Player Type, Hand, Flex, Price, Customizable, Sale). Two rows, abridged, as shown by TaylorMade:

```json
[
  {
    "pid": "DW-TC675",
    "name": "Qi Max Irons",
    "price": 1099.99,
    "price_text": "$1,099.99",
    "list_price": null,
    "list_price_text": null,
    "badges": [],
    "promotions": ["Qualifies for No Upcharge on Premium Shafts. Exclusions Apply"]
  },
  {
    "pid": "DW-TC557",
    "name": "Qi Irons",
    "price": 899.99,
    "price_text": "$899.99",
    "list_price": 999.99,
    "list_price_text": "$999.99",
    "badges": ["SALE"],
    "promotions": []
  }
]
```

Report the second as "Qi Irons, $899.99 as shown by TaylorMade, with $999.99 struck and the site's 'SALE' badge". The order is the site's own price sort, and its rows are not always in strict order of the shown price (here a $1,099.99 row follows the $899.99 one): compare the `price` values yourself before naming a highest or lowest. A path without a product list, or a filter value the site does not apply, is a charged `404`.

### Product

`/product` with `{"pid": "DW-TC438"}`. Abridged, as shown by TaylorMade:

```json
{
  "requested": "DW-TC438",
  "redirected": false,
  "pid": "DW-TC438",
  "name": "Qi4D LS Driver",
  "brand": "TaylorMade",
  "currency": "USD",
  "price": 649.99,
  "price_text": "$649.99",
  "list_price": null,
  "price_hidden": false,
  "member_price_shown": false,
  "availability": "In Stock",
  "available": true,
  "badges": [],
  "loyalty_points": 1300,
  "breadcrumbs": [{ "name": "TaylorMade Golf" }, { "name": "Clubs" }, { "name": "Drivers" }],
  "options": [
    { "id": "Hand", "name": "Hand", "values": [{ "value": "hand_right", "name": "Right", "selected": false, "selectable": true }, { "value": "hand_left", "name": "Left", "selected": false, "selectable": true }] }
  ],
  "custom_options": [
    { "name": "Shaft Model", "values": [{ "name": "AO2 Blue 55", "upcharge": 420, "upcharge_text": "+$420.00" }] },
    { "name": "Grip Model", "values": [{ "name": "CPX Grey Std", "upcharge": 10, "upcharge_text": "+$10.00" }] }
  ],
  "rating": { "average": 4.8, "count": 120 }
}
```

The full answer also lists Flex (Regular, Stiff, X-Stiff) and Loft (8, 9 and 10.5 degrees) in `options`, and 21 groups in `custom_options`, with 98 shaft models and 74 grip models. Report it as "Qi4D LS Driver, $649.99 as shown by TaylorMade, In Stock; this custom shaft shows +$420.00 on the site". Never add the upcharge into the price. A product the store does not offer is a charged `404`.

On the UK store, `{"pid": "DW-TC893", "country": "gb"}`: `currency` "GBP", `name` "Kalea Gold Spider S Putter", `price` 249, `price_text` "£249.00", `availability` null, `available` true, `custom_options` empty, `loyalty_points` 249 and no rating (the rating line is on the US store only).

### Reviews

`/reviews` with `{"pid": "DW-TC441"}` (Qi4D Driver, US store): `total_reviews` 604 (every rating), `listed_reviews` 604, `average_rating` 4.89, `rating_distribution` {"5": 566, "4": 22, "3": 8, "2": 2, "1": 6}, `recommended_count` 471, `not_recommended_count` 11, `count` 8. One review, abridged, as returned:

```json
{
  "id": "422212665",
  "rating": 5,
  "rating_max": 5,
  "title": "Driver",
  "submitted_at": "2026-11-30T15:59:49.000Z",
  "recommended": true,
  "product_reviewed": "Qi4D Driver",
  "language": "en_US",
  "helpful_votes": 0,
  "unhelpful_votes": 0,
  "verified_purchaser": false,
  "incentivized": false,
  "syndicated": false,
  "photo_count": 0,
  "brand_response": null,
  "loyalty_points_badge": false
}
```

`loyalty_points_badge` is the site's own badge on a review written for loyalty points (6 of these 8 carry it): say so when you quote one. `brand_response` is TaylorMade's own reply where there is one. Review photos are not returned (`photo_count` only). Quote the totals and the average as the site's own figures, and do not write a summary of reviews you were not given.

### Suggestions

`/suggestions` with `{"query": "putter"}`: `count` 5, `product_count` 3, `term_count` 2, `terms` ["spider putter", "putter covers"]. One product, abridged, as returned: `{"pid": "DW-TE674", "name": "Spider Tour X L-Neck"}`. The box shows no prices: send a `pid` to `/product`, or a term to `/search`. Some ids (e.g. `spider-holiday-gifts`) open a page that groups several products.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def taylormade(endpoint, body):
    # Usually 5 to 70 s, up to about 180 s with a retry
    r = requests.post(f"{BASE}/api/v1/taylormade/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search (1 credit)
res = taylormade("search", {"query": "spider putter"})["data"]
print(res["total"], res["landing_url"], [(f["id"], f["name"]) for f in res["facets"]])
print([(i["pid"], i["name"], i["price"], i["list_price"], i["badges"]) for i in res["items"][:5]])

# 2. A category, narrowed by the site's own filter (1 credit)
irons = taylormade("category", {"path": "/irons/", "filters": {"tm_player_type": "Game Improvement"}})["data"]
print(irons["total"], [(i["name"], i["price_text"], i["list_price_text"]) for i in irons["items"]])

# 3. One product with its choices and upcharges as shown (1 credit)
item = taylormade("product", {"pid": "DW-TC438"})["data"]
print(item["name"], item["price"], item["price_message"], item["availability"])
for group in item["custom_options"]:
    print(group["name"], [(v["name"], v["upcharge_text"]) for v in group["values"] if v["upcharge_text"]][:3])

# 4. The review totals and the first 8 reviews, US store (1 credit)
rev = taylormade("reviews", {"pid": "DW-TC441"})["data"]
print(rev["average_rating"], rev["total_reviews"], [(r["rating"], r["title"]) for r in rev["reviews"]])

# 5. A product on the UK store (1 credit)
gb = taylormade("product", {"pid": "DW-TC893", "country": "gb"})["data"]
print(gb["currency"], gb["price_text"], gb["available"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("TaylorMade"), `country`, `language`, `currency` and `notes` that restate the limits.

- **search / category** - `query` and `landing_url` (search) or `path`, `url` and `title` (category), `sort`, `site_sort`, `page`, `page_size`, `total`, `has_more`, `count`, `filters`, `min_price`, `max_price`, `items` [list row], `facets` [{`id`, `name`, `options` [{`value`, `label`, `selected`, and on the price facet `min_price`, `max_price`}]}], `sorts`.
- **list row** - `pid`, `name`, `url`, `price`, `price_max`, `price_text`, `list_price`, `list_price_text`, `price_hidden`, `price_message`, `member_price_shown`, `badges`, `promotions`, `colors` [{`value`, `name`}].
- **product** - `requested`, `redirected`, `pid`, `master_id`, `name`, `brand`, `url`, `price`, `price_max`, `price_text`, `list_price`, `list_price_text`, `price_hidden`, `price_message`, `member_price_shown`, `availability`, `available`, `badges`, `loyalty_points`, `breadcrumbs` [{`name`, `url`}], `options` [{`id`, `name`, `values` [{`value`, `name`, `selected`, `selectable`}]}], `custom_options` [{`name`, `values` [{`name`, `upcharge`, `upcharge_text`}]}], `rating` {`average`, `count`}.
- **reviews** - `requested`, `count`, `name`, `review_product_id`, `total_reviews`, `listed_reviews`, `average_rating`, `rating_distribution`, `recommended_count`, `not_recommended_count`, `reviews` [{`id`, `rating`, `rating_max`, `title`, `text`, `submitted_at`, `recommended`, `product_reviewed`, `language`, `helpful_votes`, `unhelpful_votes`, `verified_purchaser`, `incentivized`, `syndicated`, `secondary_ratings`, `photo_count`, `brand_response` {`text`, `date`}, `pros`, `cons`, `loyalty_points_badge`}].
- **suggestions** - `query`, `count`, `product_count`, `term_count`, `products` [{`pid`, `name`, `url`}], `terms`.

Prices are numbers in the store's currency. `total` is the count TaylorMade shows. `site_sort` is the order the site reports it used. `loyalty_points` are the points the page says a purchase earns.

## Guardrails

- Name the store "TaylorMade (taylormadegolf.com)" or "TaylorMade UK (taylormadegolf.co.uk)" on first mention, and give every price in the answer's `currency`. Never call this an official TaylorMade API, and never suggest that TaylorMade is involved: Scavio is not affiliated with or endorsed by TaylorMade.
- Prices: every price, struck price, badge, promotion and upcharge is "as shown by TaylorMade" at the `fetched_at` time. Do not compute a saving, a percentage or a total with upcharges, and do not describe an item as a bargain in your own words. Quote a badge such as "SALE" as the site's own label. Never convert between currencies.
- Hidden prices: when `price_hidden` is true, say the store does not show the price on the page and quote `price_message`. Never guess a hidden price or a member price.
- Stock: quote `availability` as the site's own text for the product at the `fetched_at` time, not a hold or a guarantee, and not for one hand, loft or size. Never state or estimate a number of units.
- Reviews: quote short passages only, never add or guess who wrote one, and say when a review carries the loyalty points badge.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its choices or its reviews at the moment they ask. Scavio does not store TaylorMade data: each call fetches the public page at the moment the request asks for it, with no response cache. TaylorMade's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name and product id; do not link to TaylorMade pages, and do not republish review or promotion text at length. No images are returned.
- Read-only: this skill never adds to a cart, reserves or buys anything.
- Never fabricate prices, product ids, stock texts, upcharges or reviews. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a `country` other than `us` or `gb`, or reviews or suggestions with `gb`; a missing `query` or one over 100 characters; a suggestions `query` under 3 characters; on search and category, a `sort` other than `price_asc` or `price_desc`, a `page` outside 1-60, `filters` that are not an object of facet ids to a value or an array of values, a `price` filter (send `min_price` / `max_price`), more than 6 filters or 10 values, a value containing "|", or `min_price` above `max_price`; on category, neither or both of `path` and `url`, a path that is not a category path, or a link that is not a TaylorMade category link; on product and reviews, no `pid` or `url`, a pid not in the site's form, or a `pid` and a `url` (or a link and `country`) naming different products or stores.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product, a path without a product list, a filter value TaylorMade did not apply, or a search with a sort, filter, price band or later page that TaylorMade answers with one of its own pages (the error names the page: send it to `/category` as `url` with the same fields). Take product ids, paths and filter values from a previous answer on the same store rather than guessing them.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=taylormade-api).
- `502` and `503` mean the store could not be read right now. They are not charged; a `503` carries `Retry-After`. Scavio already retries a failed attempt once before answering a `502`.
- Every endpoint usually takes 5 to 70 s, up to about 180 s with a retry: allow a client timeout of 180 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.123.0
npm install scavio@0.124.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.taylormade.search({ query: "spider putter" });
const { data: cat } = await scavio.taylormade.category({ path: "/irons/", filters: { tm_player_type: "Game Improvement" } });
const { data: item } = await scavio.taylormade.product({ pid: "DW-TC438" });
const { data: gb } = await scavio.taylormade.product({ pid: "DW-TC893", country: "gb" });
const { data: rev } = await scavio.taylormade.reviews({ pid: "DW-TC441" });
const { data: sug } = await scavio.taylormade.suggestions({ query: "putter" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.taylormade.search(...)`, `category`, `product`, `reviews` and `suggestions`, with the same parameter names as keyword arguments: `client.taylormade.search(query="spider putter")`, `client.taylormade.category(path="/irons/", filters={"tm_player_type": "Game Improvement"})`, `client.taylormade.product(pid="DW-TC893", country="gb")`, `client.taylormade.reviews(pid="DW-TC441")`, `client.taylormade.suggestions(query="putter")`. Allow 180 s on every call.

## MCP

The Scavio MCP server exposes all 5 endpoints as tools: `search_taylormade`, `get_taylormade_category`, `get_taylormade_product`, `get_taylormade_reviews` and `get_taylormade_suggestions`. TaylorMade is opt-in: add `taylormade` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.125.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,taylormade"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/taylormade-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=taylormade-api), [category](https://scavio.dev/docs/taylormade-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=taylormade-api), [product](https://scavio.dev/docs/taylormade-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=taylormade-api), [reviews](https://scavio.dev/docs/taylormade-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=taylormade-api), [suggestions](https://scavio.dev/docs/taylormade-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=taylormade-api). Platform page: [scavio.dev/taylormade-api](https://scavio.dev/taylormade-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=taylormade-api).
