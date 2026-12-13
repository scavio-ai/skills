---
name: the-works-uk-api
description: The Works API for The Works (www.theworks.co.uk), the UK books, toys, games, jigsaws, stationery and crafts store, an in-store retailer with 500+ stores in the UK and Ireland whose site shows the range and its prices, in GBP - what an item costs at The Works today as the site shows it - search by keywords (a title, author, brand, kind of item or EAN / ISBN) or list one category (e.g. Jigsaw Puzzles, Fiction Books, Art Paper) by path, id or link, up to 100 items a page, in the site's own order or by best selling, new arrivals, name or price, narrowed by category, price band or the site's own filters (brand, multi-buy offer, product type, genre, age, number of pieces) with their counts, each item with its EAN, name, price, RRP or was price and "Save" line as shown, a multi-buy badge flag, the site's in-stock flag, stars and review count; one item by EAN / ISBN, ISBN-10, item number or link with the format and authors of a book, brand, price, RRP, was price and "Save" line as shown, the multi-buy offers the page names, the site's in-stock flag and stock line, stars and review count, the Product Information list, the category trail and images; The Works stores within 15 to 300 miles of a latitude and longitude, nearest first, with address, postcode, coordinates, the distance shown and the week's opening hours (on 2026-12-13 the search notebook counted 104 items over 6 pages of 20, from a Works Essentials Shorthand Notebook at 1.50 GBP with 4.6 stars from 24 reviews to a casebound A3 sketchbook at 10 GBP; the Jigsaw Puzzles category counted 243 items, its Offer filter listing 2 for £12 Jigsaw Puzzles on 85 items and 2 for £16 Jigsaw Puzzles on 76; the Teatime Trouble 1000 Piece Jigsaw Puzzle, EAN 5052089426665, read 9 GBP beside a was price of 12 GBP with the offer 2 for £16 Jigsaw Puzzles; 14 stores lay within 15 miles of central Leeds, the nearest in the Merrion Centre). 4 endpoints, 1 credit each; usually 1 to 8 s, allow 45 s. No stock per store, store search by postcode or town, review texts, other countries or ordering.
version: 1.0.0
tags: theworks, the-works, the-works-uk, the-works-uk-api, theworks-co-uk, theworks-api, the-works-books, the-works-toys, the-works-jigsaws, the-works-stationery, the-works-crafts, the-works-search, the-works-category, the-works-product, the-works-ean, the-works-isbn, the-works-prices, the-works-rrp, the-works-was-price, the-works-multi-buy, the-works-offers, the-works-stores, the-works-store-finder, the-works-opening-hours, uk-books, uk-toys, jigsaw-puzzles, stationery, arts-and-crafts, ean-lookup, isbn-lookup, store-finder, opening-hours, gb, gbp, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 45
    throttle: 1
    homepage: https://scavio.dev/theworks-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=the-works-uk-api

---

# The Works UK API (theworks.co.uk) - Book, Toy, Jigsaw, Stationery and Craft Prices, Multi-Buy Offers, EAN Lookup, Store Finder

Read The Works, the UK books, toys, games, jigsaws, stationery and crafts store. Search by keywords or an EAN / ISBN, list one category with the site's own filters and sorts, read one item by EAN / ISBN, and find the The Works stores near a point with their addresses and opening hours. All four endpoints return structured JSON and cost 1 credit each.

**An in-store retailer, one market.** The Works describes itself as an in-store retailer with 500+ stores in the UK and Ireland: theworks.co.uk shows the range and its prices, and its product pages ask shoppers to check stock with their local store. Prices are in GBP. `country` is optional and only `gb` (or `uk`) is accepted.

The Works is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by The Works; Scavio fetches the public page on request.

**The job this skill is for: catalogue and price lookups on The Works - what an item costs at The Works today as the site shows it, with the RRP or the was price and the site's "Save" line where it prints them, which multi-buy offers an item is in, what a search or a category lists and how the site's own filters narrow it, the full detail of one item by its EAN or ISBN, and where the nearest The Works stores are and when they open.** Listing rows carry `ean`, `name`, `url`, `image`, `price`, `rrp`, `was_price`, `saving_label`, `has_offer`, `in_stock`, `rating` and `rating_count`. `/product` adds `item_number`, `format`, `authors`, `brand`, `offers`, `availability`, `stock_label`, `details`, `features`, `breadcrumb`, `category` and `images`. `/stores` returns `stores` with `store_id`, `name`, `address`, `latitude`, `longitude`, `distance_label`, `distance_miles`, `phone`, `opening_hours` and `special_hours`.

Six limits shape every answer, so say them plainly:
- **1 credit per call, every endpoint.** `credits_used` in the response is the truth. A not-found (`404`: an unknown EAN or category, or a page past the last), a search that matches nothing and a point with no store in range are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 1 to 8 s; allow 45 s.** Set a client timeout of 45 s, or slower calls will be cut off before they answer.
- **Prices as shown on theworks.co.uk, in GBP.** `price` is the price shown. `rrp` is the recommended retail price the site prints beside a price ("RRP") and `was_price` the earlier price it prints ("Was"): they are different things, each null where the site shows none. `saving_label` is the site's own "Save" line where it shows one. Savings are never computed.
- **The site's own count.** `total` is the site's count of matching items and `pages` follows from it at the `per_page` asked for (1 to 100, 20 by default; pages up to 500).
- **The site's in-stock flag, not store stock.** `in_stock` is the flag the site sets and `stock_label` the line its page shows (e.g. "We may have this product in stock at your local store"). Stock at a given store is not returned.
- **Stores by coordinates only.** `/stores` takes a latitude and longitude, not a postcode or a town name.

Not available: stock at a store, a store search by postcode or town, review texts, other countries, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `waterstones-api` for Waterstones (the same edition shares its ISBN) and `five-below-store-stock-api` for Five Below in the US.

## When to trigger

Use this skill when the user asks to:
- Search The Works by keywords - a title, an author, a brand, a kind of item (notebook, jigsaw, paint set) or an EAN / ISBN - with each item's price and the RRP or was price as shown, the site's in-stock flag, stars and review count
- List one The Works category (Books, Fiction Books, Jigsaw Puzzles, Art Paper) in the site's own order or by best selling, new arrivals, name or price
- Narrow a The Works listing by the site's own filters - category, brand, multi-buy offer (e.g. 2 for £16 Jigsaw Puzzles), product type, number of pieces, genre, age, price band - with the site's count on every value
- Read one The Works item by EAN, ISBN or link: brand, the format and authors of a book, price, RRP, was price and "Save" line, the multi-buy offers it is in, the Product Information list, the category trail
- Find the The Works stores near a point with the distance shown, address, postcode and the week's opening hours

Do not use it for review texts, stock at a store, a store search by postcode, other countries, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=the-works-uk-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=the-works-uk-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every The Works call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every endpoint: usually 1 to 8 s; allow 45 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/theworks/search` | One page of The Works items for keywords (a title, author, brand, kind of item or EAN / ISBN, e.g. `notebook`), 20 a page by default and up to 100, in the site's own order or by best selling, new arrivals, name or price, narrowed by a category, a price range or the site's other filters: each item's EAN, name, link, image, price, RRP or was price and "Save" line as shown, multi-buy badge flag, the site's in-stock flag, stars and review count, with the site's total and every filter with its values and counts. Where the site opens one of its categories for a keyword (e.g. `jigsaw`), the answer is that category's list with `page_type` "category" | 1 |
| `POST /api/v1/theworks/category` | One The Works category by its path (e.g. `toys-and-games/jigsaws`), its id (e.g. `fiction-books`) or its link: the items it lists with the same fields, sorts and filters as search, the category's name, path and id | 1 |
| `POST /api/v1/theworks/product` | One The Works item by EAN-13 / ISBN-13, 8-digit EAN, ISBN-10, the item number `WKS_<EAN>` or link: name, item number, format and authors for a book, brand, price, RRP, was price and "Save" line as shown, the multi-buy offers the page names, the site's in-stock flag, product status and stock line, stars and review count, the Product Information list (ISBN, publisher, format, brand, pieces, sizes), features, the category trail and images | 1 |
| `POST /api/v1/theworks/stores` | The Works stores within 15, 30, 50, 100 or 300 miles of a latitude and longitude, nearest first: each store's id, name, address with county and postcode, coordinates, the distance the store finder shows, the store's published phone number, the week's opening hours and the site's lines for holiday dates | 1 |

## Workflow

1. **Find items.** `/search` with `query` (keywords as typed in the site's search box, or an EAN / ISBN), or `/category` with `category` (a path such as `books/fiction-books`; a product's `breadcrumb[].category` gives them), `category_id` (e.g. `jigsaws`, as the Categories filter gives it) or `url` (a category link).
2. **Check the page type.** On `/search`, `page_type` is "search" for a results list and "category" when the site opened one of its categories for the keyword (`name`, `category` and `category_id` then name it; send that `category` to `/category` for the same list). A search that matches nothing answers `count` 0 with a note, and is charged.
3. **Read the count.** `total` is the site's own count of matching items; `pages` is that count over `per_page`, and `has_next_page` says whether another page follows.
4. **Sort and narrow.** `sort` `default` (the site's own order), `best_selling`, `new_arrivals`, `a_to_z`, `z_to_a`, `price_asc` or `price_desc`. Each facet's `param` names the field a value goes in: `filters` (under the facet's `key`, e.g. `{"offer": "2 for £16 Jigsaw Puzzles"}` or `{"numOfPieces": ["1000", "500"]}`; several values of one key match any of them), `category_id` (search only: the search within that category) or `price` (send the value's `min_price` and `max_price`). Several filters narrow the list together.
5. **Page.** `page` 2 and up while `has_next_page` is true; `per_page` up to 100 to read more in one call.
6. **Read an item.** `/product` with `ean` set to an item's `ean`, or `url` set to its `url`. `offers` names the multi-buy deals the item is in; the Offer filter on a listing (`filters` key `offer`) lists the other items in the same deal.
7. **Find stores.** `/stores` with `latitude` and `longitude` (e.g. 53.7997 and -1.5492 for central Leeds) and, for a wider area, `radius` 30, 50, 100 or 300. If the user gives a town or a postcode, get its coordinates first: the store finder takes coordinates only.
8. **Answer.** Quote prices, RRPs, was prices and "Save" lines "as shown on The Works" in GBP; give `stock_label`, `distance_label` and the opening hours as the site writes them; add the `fetched_at` time. The Works sells in its stores: never describe an item as orderable online.

## Parameters

### Search (`/search`) and category (`/category`)

| Parameter | Description |
|---|---|
| `query` | `/search` only, required. Keywords as typed in the site's search box: a title, an author, a brand, a kind of item or an EAN / ISBN (e.g. `notebook`); up to 150 characters, with at least one letter or digit |
| `category` | `/category`: a category path as the site's links name it, e.g. `books`, `books/fiction-books`, `toys-and-games/jigsaws`, `art-and-craft/art-supplies/art-paper`. Send one of `category`, `category_id` or `url` |
| `category_id` | `/category`: a category id as the Categories filter gives it (`facets[].values[].value`), e.g. `fiction-books` or `jigsaws`. `/search`: the same id narrows the search to that category |
| `url` | `/category`: a The Works category link, e.g. `https://www.theworks.co.uk/c/toys-and-games/jigsaws` |
| `page` | Page number, 1 (default) to 500 |
| `per_page` | Items a page, 1 to 100 (default 20) |
| `sort` | `default` (the site's own order; the default), `best_selling`, `new_arrivals`, `a_to_z`, `z_to_a`, `price_asc` or `price_desc` |
| `filters` | The site's own filters as an object: a `facets[].key` (e.g. `brand`, `numOfPieces`, `offer`, `type`, `genre`, `interestAge`) to one `facets[].values[].value` or a list of them, e.g. `{"brand": "Corner Piece", "numOfPieces": ["1000", "500"]}`; up to 5 keys and 10 values a key |
| `min_price`, `max_price` | Lowest and highest price in pounds (GBP), as a Price filter value gives them (`min_price`, `max_price`); 0 to 10000, at most 2 decimals, `min_price` below `max_price` |
| `country` | Optional: `gb` (default; `uk` is accepted). No other market |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `ean` | An EAN-13 or ISBN-13 as `items[].ean` gives it (e.g. `5052089426665`), an 8-digit EAN, an ISBN-10 (hyphens and spaces allowed; converted to its ISBN-13) or the item number `WKS_<EAN>`. Send `ean` or `url`, not both |
| `url` | A The Works product link as `items[].url` gives it, e.g. `https://www.theworks.co.uk/p/jigsaws/teatime-trouble-1000-piece-jigsaw-puzzle/5052089426665.html` |

### Stores (`/stores`)

| Parameter | Description |
|---|---|
| `latitude` | Required. Latitude of the point to search from, 49 to 61 (the UK and Ireland), e.g. `53.7997` |
| `longitude` | Required. Longitude of the point, -11 to 2.5, e.g. `-1.5492` |
| `radius` | Miles: `15` (default), `30`, `50`, `100` or `300`, as the site's store finder offers |

Ids and numbers can be sent as strings or numbers.

## Examples

All captured on 2026-12-13 (GBP). Some rows and some fields are left out.

### Search

`/search` with `{"query": "notebook"}`: `page_type` "search", `page` 1, `per_page` 20, `sort` "default", `total` 104, `pages` 6, `count` 20, `has_next_page` true, and 2 filters in `facets` (Categories, Price). Two rows, as shown on The Works:

```json
[
  {
    "ean": "5052089350083",
    "name": "Works Essentials Shorthand Notebook",
    "url": "https://www.theworks.co.uk/p/notebooks/works-essentials-shorthand-notebook/5052089350083.html",
    "price": 1.5,
    "rrp": null,
    "was_price": null,
    "saving_label": null,
    "has_offer": false,
    "in_stock": true,
    "rating": 4.6,
    "rating_count": 24
  },
  {
    "ean": "5052089401976",
    "name": "Jotz! Sticky Notes and Notebook: Football",
    "price": 2,
    "rrp": null,
    "was_price": 3,
    "saving_label": null,
    "has_offer": false,
    "in_stock": true,
    "rating": null,
    "rating_count": null
  }
]
```

The two filters, as `facets` gives them (first values only):

```json
[
  {
    "name": "Categories",
    "param": "category_id",
    "key": null,
    "values": [
      {"name": "Art Paper", "value": "art-paper", "count": 9, "selected": false},
      {"name": "Back to School", "value": "back-to-school", "count": 52, "selected": false}
    ]
  },
  {
    "name": "Price",
    "param": "price",
    "key": null,
    "values": [
      {"name": "£0 - £4.99", "min_price": 0, "max_price": 5, "count": 75, "selected": false},
      {"name": "£5 - £9.99", "min_price": 5, "max_price": 10, "count": 30, "selected": false}
    ]
  }
]
```

Report it as "The Works shows 104 items for notebook (6 pages of 20). The Works Essentials Shorthand Notebook shows 1.50 GBP, 4.6 stars from 24 reviews; Jotz! Sticky Notes and Notebook: Football shows 2 GBP beside a was price of 3 GBP. Prices as shown on The Works". Sending `{"query": "notebook", "category_id": "art-paper"}` narrows the search to Art Paper (the filter counted 9 items).

### Category

`/category` with `{"category": "toys-and-games/jigsaws"}`: `page_type` "category", `name` "Jigsaw Puzzles", `category` "toys-and-games/jigsaws", `category_id` "jigsaws", `sort` "default", `total` 243, `pages` 13, `count` 20, `has_next_page` true, and 5 filters (Product Type, Number of Pieces, Offer, Brand, Price). Two rows:

```json
[
  {
    "ean": "8710126107157",
    "name": "Portapuzzle Standard Jigsaw Storage: 1000 Piece Size",
    "price": 25,
    "rrp": 29.99,
    "was_price": null,
    "saving_label": "Save £4.99 (17% Off RRP)",
    "has_offer": false,
    "in_stock": true,
    "rating": 4.7,
    "rating_count": 4284
  },
  {
    "ean": "5052089426665",
    "name": "Teatime Trouble 1000 Piece Jigsaw Puzzle",
    "url": "https://www.theworks.co.uk/p/jigsaws/teatime-trouble-1000-piece-jigsaw-puzzle/5052089426665.html",
    "price": 9,
    "rrp": null,
    "was_price": 12,
    "saving_label": null,
    "has_offer": true,
    "in_stock": true,
    "rating": null,
    "rating_count": null
  }
]
```

The Offer filter, as given: `{"name": "Offer", "param": "filters", "key": "offer", "values": [{"name": "2 for £12 Jigsaw Puzzles", "value": "2 for £12 Jigsaw Puzzles", "count": 85, "selected": false}, {"name": "2 for £16 Jigsaw Puzzles", "value": "2 for £16 Jigsaw Puzzles", "count": 76, "selected": false}, {"name": "2 for £12 or 4 for £20 Deals", "value": "2 for £12 or 4 for £20 Deals", "count": 2, "selected": false}]}`. The Number of Pieces filter (`key` "numOfPieces") counted 1000 on 95 items and 500 on 82. Sending `{"category": "toys-and-games/jigsaws", "filters": {"offer": "2 for £16 Jigsaw Puzzles"}, "sort": "price_asc"}` keeps the items in that offer, lowest price first.

Report it as "Jigsaw Puzzles on The Works lists 243 items. The Portapuzzle Standard Jigsaw Storage shows 25 GBP beside an RRP of 29.99 GBP with the site's line Save £4.99 (17% Off RRP), 4.7 stars from 4,284 reviews; Teatime Trouble 1000 Piece Jigsaw Puzzle shows 9 GBP beside a was price of 12 GBP and carries a multi-buy badge. Prices as shown on The Works".

### Product

`/product` with `{"ean": "5052089426665"}` (notes and images left out):

```json
{
  "store": "The Works",
  "country": "gb",
  "currency": "GBP",
  "site": "www.theworks.co.uk",
  "ean": "5052089426665",
  "item_number": "WKS_5052089426665",
  "name": "Teatime Trouble 1000 Piece Jigsaw Puzzle",
  "url": "https://www.theworks.co.uk/p/jigsaws/teatime-trouble-1000-piece-jigsaw-puzzle/5052089426665.html",
  "format": null,
  "authors": [],
  "brand": "Corner Piece",
  "price": 9,
  "rrp": null,
  "was_price": 12,
  "saving_label": null,
  "offers": ["2 for £16 Jigsaw Puzzles"],
  "in_stock": true,
  "availability": "in_stock",
  "stock_label": "We may have this product in stock at your local store",
  "rating": null,
  "rating_count": null,
  "details": [
    {"name": "Brand", "value": "Corner Piece"},
    {"name": "Pieces", "value": "1000"},
    {"name": "Puzzle Measures", "value": "68 x 48cm when complete"}
  ],
  "features": ["Teatime Trouble Jigsaw Puzzle"],
  "breadcrumb": [
    {"name": "Toys & Games", "category": "toys-and-games", "url": "https://www.theworks.co.uk/c/toys-and-games"},
    {"name": "Jigsaw Puzzles", "category": "toys-and-games/jigsaws", "url": "https://www.theworks.co.uk/c/toys-and-games/jigsaws"}
  ],
  "category": "toys-and-games/jigsaws"
}
```

Report it as "Teatime Trouble 1000 Piece Jigsaw Puzzle by Corner Piece (EAN 5052089426665), 68 x 48cm when complete: 9 GBP on The Works beside a was price of 12 GBP, in the offer 2 for £16 Jigsaw Puzzles; the page reads 'We may have this product in stock at your local store'. As shown". For a book, `format` and `authors` come from the line under the title and `details` carries the ISBN, publisher and format.

### Stores

`/stores` with `{"latitude": 53.7997, "longitude": -1.5492}`: `radius_miles` 15, `count` 14. One row (`phone`, the store's own published number, left out):

```json
{
  "store_id": "1087",
  "name": "Kirkstall Bridge Shopping Park",
  "url": "https://www.theworks.co.uk/Store?storeId=1087",
  "address": {"line1": "Unit 14A", "line2": "Kirkstall Bridge Shopping Park", "city": "Leeds", "county": null, "postcode": "LS5 3BL", "country": "GB"},
  "latitude": 53.8172251,
  "longitude": -1.6051493,
  "distance_label": "2.6 miles",
  "distance_miles": 2.6,
  "opening_hours": [
    {"day": "Mon", "hours": "09:00 - 20:00"},
    {"day": "Tue", "hours": "09:00 - 20:00"},
    {"day": "Wed", "hours": "09:00 - 20:00"},
    {"day": "Thu", "hours": "09:00 - 20:00"},
    {"day": "Fri", "hours": "09:00 - 20:00"},
    {"day": "Sat", "hours": "09:00 - 19:00"},
    {"day": "Sun", "hours": "10:00 - 16:30"}
  ],
  "special_hours": []
}
```

The nearest store, Leeds in the Merrion Centre (LS2 8NG), showed `distance_label` "less than a mile" with `distance_miles` null; the farthest of the 14 was Huddersfield (New Street) at 14.4 miles.

Report it as "The Works Kirkstall Bridge Shopping Park, Unit 14A, Leeds LS5 3BL, 2.6 miles away: open 09:00 - 20:00 Monday to Friday, 09:00 - 19:00 Saturday, 10:00 - 16:30 Sunday, as the store finder lists them".

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def theworks(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/theworks/{endpoint}", headers=HEADERS, json=body, timeout=45)
    if r.status_code in (502, 503):
        # not charged: the site is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()["data"]

# 1. Keywords (1 credit; usually 1 to 8 s, allow 45 s)
s = theworks("search", {"query": "notebook", "sort": "price_asc"})
print(s["page_type"], s["total"], s["pages"], s["has_next_page"])
for f in s["facets"]:
    print(f["name"], f["param"], f["key"], [(v["name"], v["count"]) for v in f["values"][:3]])
for i in s["items"][:5]:
    print(i["ean"], i["name"], i["price"], i["rrp"], i["was_price"], i["saving_label"], i["in_stock"])

# 2. A category narrowed by one multi-buy offer (1 credit)
c = theworks("category", {"category": "toys-and-games/jigsaws", "filters": {"offer": "2 for £16 Jigsaw Puzzles"}})
print(c["name"], c["total"], [(i["name"], i["price"], i["was_price"]) for i in c["items"][:5]])

# 3. One item by EAN (1 credit)
p = theworks("product", {"ean": "5052089426665"})
print(p["name"], p["brand"], p["price"], p["was_price"], p["rrp"], p["offers"], p["stock_label"])
print([(d["name"], d["value"]) for d in p["details"]])

# 4. Stores near a point (1 credit)
st = theworks("stores", {"latitude": 53.7997, "longitude": -1.5492, "radius": 15})
for x in st["stores"][:3]:
    print(x["name"], x["address"]["postcode"], x["distance_label"], x["opening_hours"][:2])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("The Works"), `country` ("gb"), `site` ("www.theworks.co.uk") and `notes` that restate the limits; the listing and product answers also carry `currency` ("GBP").

- **search, category** - `store`, `country`, `currency`, `site`, `query` (search), `page_type`, `name`, `category`, `category_id`, `url`, `page`, `per_page`, `sort`, `filters` {`category_id` (search), `filters`, `min_price`, `max_price`}, `total`, `pages`, `count`, `has_next_page`, `items` [{`ean`, `name`, `url`, `image`, `price`, `rrp`, `was_price`, `saving_label`, `has_offer`, `in_stock`, `rating`, `rating_count`}], `facets` [{`name`, `param`, `key`, `values` [{`name`, `value`, `min_price`, `max_price`, `count`, `selected`}]}], `notes`.
- **product** - `store`, `country`, `currency`, `site`, `ean`, `item_number`, `name`, `url`, `format`, `authors`, `brand`, `price`, `rrp`, `was_price`, `saving_label`, `offers`, `in_stock`, `availability`, `stock_label`, `rating`, `rating_count`, `details` [{`name`, `value`}], `features`, `breadcrumb` [{`name`, `category`, `url`}], `category`, `images`, `notes`.
- **stores** - `store`, `country`, `site`, `latitude`, `longitude`, `radius_miles`, `count`, `stores` [{`store_id`, `name`, `url`, `address` {`line1`, `line2`, `city`, `county`, `postcode`, `country`}, `latitude`, `longitude`, `distance_label`, `distance_miles`, `phone`, `opening_hours` [{`day`, `hours`}], `special_hours`}], `notes`.

Prices are numbers in GBP. `rrp` ("RRP") and `was_price` ("Was") are null unless the site prints them; `saving_label` is the site's own "Save" text, never a computed figure. `has_offer` is true where the tile carries a multi-buy badge; `offers` (product) names the deals, e.g. "2 for £16 Jigsaw Puzzles". `in_stock` is the site's own in-stock flag, `availability` the page's product status (e.g. `in_stock`, `out_of_stock`, `pre_order`, `in_store_only`) and `stock_label` the line the page shows beside it. `rating` is the site's star rating and `rating_count` its review count; review texts are not returned. `details` and `features` are the page's Product Information list; `authors` are the names on a book's author line (catalogue data). `breadcrumb[].category` is a path for `/category`. `facets[].param` names the request field a value goes in; a Price value carries `min_price` and `max_price` instead of a `value`; `selected` marks a value already applied. On a store, `distance_label` is the distance as the store finder shows it and `distance_miles` the same where it is a figure (null for "less than a mile"); `opening_hours` are the week's hours as shown and `special_hours` the site's lines for holiday dates where it shows any; `phone` is the store's own published number.

## Guardrails

- Name the site "The Works" and give every price in GBP. Never call this an official The Works API, and never suggest that The Works is involved: Scavio is not affiliated with, endorsed by or sponsored by The Works.
- In-store retailer: The Works sells in its stores. Never say an item can be ordered, bought or delivered online through this skill, and never present `in_stock` as stock at a particular store; quote `stock_label` as the page writes it.
- Prices: quote `price`, `rrp`, `was_price` and `saving_label` "as shown on The Works" at the `fetched_at` time. An RRP and a was price are different things: name each as the site does. Never compute a saving, a percentage or a difference yourself.
- People: book authors are catalogue data - name them only as the item's credits. Do not describe them beyond the fields returned.
- Stores: give a store's address, distance and opening hours as the store finder lists them. Do not repeat a store's phone number in an answer unless the user asks for it.
- Use: keep every use descriptive - answering the user's own question about an item, a listing or a store at the moment they ask. One question needs one or a few calls. Do not call on a schedule, do not repeat a call to wait for a price or a label to change, and do not page through whole listings to copy the catalogue. Scavio does not store The Works data: each call fetches the public page at the moment the request asks for it, with no response cache. The Works' own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name and EAN; do not republish listings or item details at length.
- Read-only: this skill never signs in and never orders anything.
- Never fabricate prices, RRPs, was prices, labels, EANs, ratings, totals, offers, stores or opening hours. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("The Works is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("The Works is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: an unknown EAN (`The Works has no item with EAN / ISBN ... now.`), an unknown category (`The Works has no category ... now.`, `The Works has no category id ... now.`) or a page past the last (`The Works has no page ... (past the last page).`). Take EANs and category paths from a previous answer rather than guessing them.
- A search that matches nothing answers an empty page (`count` 0, `total` 0, a note `The Works shows no results for this search.`), and is charged. Loosen the filters or try other keywords.
- A point with no store in range answers an empty `stores` list with a note (`The store finder lists no The Works store within ... miles of this point.`), and is charged. Try a larger `radius`.
- `400` means a missing or invalid parameter, and it is not charged: no `query` on `/search`, or one without a letter or digit; on `/category`, none or more than one of `category`, `category_id` and `url`, a path or link that is not a The Works category; a `category_id` not in the form the Categories filter gives; an unknown `sort`; `filters` that is not an object of filter keys and values, a key that is not a filter key (including `format`), a key given twice, more than 5 keys or more than 10 values a key; a price that is not an amount in pounds from 0 to 10000 with at most 2 decimals, or `min_price` not below `max_price`; a `page` outside 1 to 500 or a `per_page` outside 1 to 100; on `/product`, neither or both of `ean` and `url`, an ISBN-10 with a wrong check digit, or a link that is not a The Works product link; on `/stores`, no `latitude` or `longitude`, a point outside the UK and Ireland, or a `radius` other than 15, 30, 50, 100 or 300; a `country` other than `gb`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=the-works-uk-api).
- Allow a client timeout of 45 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; every The Works call allows 45 s
const { data: notebooks } = await scavio.theworks.search({ query: "notebook", sort: "price_asc" });
const { data: jigsaws } = await scavio.theworks.category({ category: "toys-and-games/jigsaws", filters: { offer: "2 for £16 Jigsaw Puzzles" } });
const { data: fiction } = await scavio.theworks.category({ category_id: "fiction-books", page: 2 });
const { data: item } = await scavio.theworks.product({ ean: "5052089426665" });
const { data: nearby } = await scavio.theworks.stores({ latitude: 53.7997, longitude: -1.5492, radius: 30 });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.theworks.search(...)`, `client.theworks.category(...)`, `client.theworks.product(...)` and `client.theworks.stores(...)`, with the first value positional and the other parameters as keyword arguments: `client.theworks.search("notebook", sort="price_asc")`, `client.theworks.category("toys-and-games/jigsaws", filters={"offer": "2 for £16 Jigsaw Puzzles"})`, `client.theworks.category(category_id="fiction-books", page=2)`, `client.theworks.product("5052089426665")` and `client.theworks.stores(53.7997, -1.5492, radius=30)`. Both SDKs allow 45 s on every The Works call.

## MCP

The Scavio MCP server exposes the four endpoints as tools: `search_theworks`, `get_theworks_category`, `get_theworks_product` and `get_theworks_stores`. The Works is opt-in: add `theworks` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 45 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,theworks"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/theworks-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=the-works-uk-api), [category](https://scavio.dev/docs/theworks-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=the-works-uk-api), [product](https://scavio.dev/docs/theworks-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=the-works-uk-api), [stores](https://scavio.dev/docs/theworks-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=the-works-uk-api). Platform page: [scavio.dev/theworks-api](https://scavio.dev/theworks-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=the-works-uk-api).
