---
name: books-a-million-api
description: Books-A-Million API for Books-A-Million (booksamillion.com, the US bookstore chain; US only, USD) - what a book costs at Books-A-Million online and in its stores, and how many copies each store near a ZIP has on hand, as shown by Books-A-Million - our price, online price, in-store price, the Millionaire's Club member price, the retail price and the site's own savings figures as shown, ISBN-13, ISBN-10, UPC, format, publisher, dates, dimensions, pages, other formats and subject paths, the exact units on hand per store within 50 miles of a US ZIP with the store's address, hours, phone and distance (on 2026-12-06 Frank Herbert's Dune Saga 6-Book Boxed Set, ISBN 9780593201886, showed an online price of USD 89.60 and an in-store price of USD 112.00 against a retail price of USD 112.00, "Save 20%" as shown; Dune, ISBN 9780441172719, showed 3, 4, 3 and 3 copies on hand at four stores near Orlando ZIP 32801 and 0 at a fifth) with keyword, title, author or ISBN search, 20 a page, in five sorts with the site's own filters (product type, subject, author, format, series, price range, age range, language, new releases, available in stores) and their counts; bargain books; stores near a ZIP; bestseller, coming soon and curated lists; customer reviews 10 a page with the rating summary. 7 endpoints, 1 credit each. No 2nd & Charles, no search suggestions, no reviewer names.
version: 1.0.0
tags: books-a-million, booksamillion, booksamillion-com, books-a-million-api, booksamillion-api, bam-books, bam, books-a-million-prices, books-a-million-book-prices, books-a-million-store-stock, books-a-million-stock-checker, books-a-million-in-store-availability, books-a-million-stores, books-a-million-bestsellers, books-a-million-bargain-books, books-a-million-reviews, millionaires-club, book-prices, book-data, isbn-lookup, isbn-13, isbn-10, book-search, bestseller-lists, bargain-books, bookstore, bookstore-locator, store-stock, store-inventory, units-on-hand, us-retail, usd, product-data, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/booksamillion-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=books-a-million-api
---

# Books-A-Million API - Book Prices, Store Stock by ZIP, ISBN Lookup, Bestsellers, Reviews

Read Books-A-Million (booksamillion.com), the US bookstore chain: keyword, title, author or ISBN search, the bargain books, one product with its online, in-store and member prices, the copies on hand at each store near a ZIP, the stores near a ZIP, the bestseller and curated lists, and a product's customer reviews. All 7 endpoints return structured JSON and cost 1 credit each.

Books-A-Million sells in the US, in USD. This skill covers booksamillion.com only; 2nd & Charles, run by the same company, is not covered.

**The job this skill is for: what a book costs at Books-A-Million, online and in its stores, and which store near a ZIP has copies on hand, as shown by Books-A-Million.** Search rows carry `id`, `isbn13`, `title`, `format`, `authors`, `price` (the online price), `retail_price` (when the listing shows one) and the online `availability_text`. `/product` takes an ISBN-13, an ISBN-10, the site's id or a product link and gives `our_price`, `online_price`, `store_price`, `club_price`, `retail_price` and the site's own `savings_pct` / `savings_amt`. `/store-stock` takes the same id and a ZIP and gives `units_on_hand` per store.

Five limits shape every answer, so say them plainly:
- **Prices are as shown by Books-A-Million, and online and in-store prices can differ.** `online_price` and `store_price` are separate numbers on the same item (the Dune boxed set above: USD 89.60 online, USD 112.00 in stores). `club_price` is the Millionaire's Club member price as shown; `retail_price` is the retail (list) price as shown. `savings_pct`, `savings_amt`, `club_savings_pct`, `club_savings_amt` and `saving_text` are the site's own figures. A price is null when the page gives none. Scavio computes no discount or saving. Report every figure "as shown by Books-A-Million", with the `fetched_at` time.
- **Store stock is the count the site's store check shows.** `units_on_hand` is the number of copies the site's In-Store Pickup check shows on hand at each store, exactly as it gives it: a store's count, not a guarantee that a copy is on the shelf or can be reserved. `availability` is the site's own status line for the store (e.g. "IN STOCK", "LIMITED STOCK", "OUT OF STOCK"). For some non-book items the site shows no unit counts: `units_on_hand` is null and `availability` is the status it gives.
- **The store locator lists at most 5 stores.** `/store-stock` and `/stores` cover the stores within 50 miles of the ZIP, nearest first. `total_results` is the locator's own count within 50 miles; `count` is the number it lists, and in every check it listed at most 5 even when it counted more (Orlando ZIP 32801: `total_results` 6, `count` 5). Say "the 5 nearest stores the locator lists", never "every store".
- **Search totals stop at 10,000.** The site counts at most 10,000 results; `total_capped` is true when `total` hit that cap. Narrow with filters to reach the rest. Pages run 1-500, 20 items a page.
- **Filters go back as an array of objects.** `facets` lists the site's filter panel with its counts; send a value's `filter` back in `filters` as an array, e.g. `[{"facet": "authors", "value": "Frost, Mark"}]`. Values can contain commas, so never split them. One value per facet, up to 6 filters.

Not available: 2nd & Charles, search suggestions, the New & Used Marketplace listings of third-party sellers (`marketplace_text` gives the page's line only), reviewer names, nicknames, places or photos, same-day delivery, price history, orders and checkout.

Why not the official API: Books-A-Million offers no public developer API for its catalog, prices or store stock. This skill reads the public pages of booksamillion.com on request instead, with no account.

## When to trigger

Use this skill when the user asks to:
- Search Books-A-Million for a book by keyword, title, author or ISBN, with online prices, retail prices as shown and online availability
- Filter or sort a Books-A-Million search by product type, subject, author, format, series, price range, age range, language, new releases or availability in stores
- Look up one book at Books-A-Million by ISBN-13, ISBN-10 or link: online price, in-store price, Millionaire's Club price, retail price, savings as shown, ISBNs, publisher, format and other formats
- Check how many copies of a book the Books-A-Million stores near a US ZIP have on hand
- Find Books-A-Million stores near a ZIP, with address, hours, phone and distance
- List Books-A-Million's bargain books, or read a bestseller, coming soon or curated list
- Read the customer reviews and rating summary of a book at Books-A-Million

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=books-a-million-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=books-a-million-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Books-A-Million call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/booksamillion/search` | Keyword, title, author or ISBN search: sorted, filtered and paged (20 a page), with total, pages and the site's filter panel | 1 |
| `POST /api/v1/booksamillion/deals` | The bargain books: the same as search with the filter product_type = Bargains, bestselling first | 1 |
| `POST /api/v1/booksamillion/product` | One product by ISBN-13, ISBN-10, the site's id or link: our, online, in-store, member and retail price, savings as shown, ISBNs, UPC, format, publisher, dates, other formats, subjects | 1 |
| `POST /api/v1/booksamillion/store-stock` | One product's units on hand at the stores within 50 miles of a US ZIP, with each store's address, hours, phone and distance | 1 |
| `POST /api/v1/booksamillion/stores` | The stores within 50 miles of a US ZIP, nearest first | 1 |
| `POST /api/v1/booksamillion/lists` | One curated list (bestsellers, coming soon, staff and seasonal picks) by name or link, every item in the site's order | 1 |
| `POST /api/v1/booksamillion/reviews` | A product's customer reviews, 10 a page, newest first, with the rating summary | 1 |

## Workflow

1. **Find the book.** `/search` with `query` (keywords, a title, an author or an ISBN), or a list from `/lists` (e.g. `bestfiction`), or `/deals` for bargain books.
2. **Narrow.** Send `facets[].values[].filter` back in `filters`; set `in_stores_only` to true for items the site marks as available in its stores (it does not say which store).
3. **Read one product.** `/product` with a row's `id` (the ISBN-13 for books), an ISBN-10, or the row's `url`.
4. **Check the stores.** `/store-stock` with the same `id` and a US `zip` for the copies on hand per store; `/stores` with a `zip` for the stores alone.
5. **Reviews.** `/reviews` with the same `id`, and `page` for more.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required), deals (optional) | Keywords, a title, an author or an ISBN, 1-120 characters, e.g. `dune`. On deals, words within the bargain books (default `Bargains`) |
| `page` | search, deals | Page 1-500, 20 items a page |
| `sort` | search, deals | `relevance` (search default), `bestseller` (deals default), `release_date`, `price_asc` or `price_desc`: the site's sort menu |
| `filters` | search, deals | 1-6 filters, one value per facet, as an array of `{facet, value}` objects exactly as `facets[].values[].filter` gives them, e.g. `[{"facet": "product_type", "value": "Books"}]`, `[{"facet": "bisac_descriptions", "value": "Fantasy - General"}]`, `[{"facet": "our_price", "value": "10-25"}]`. Facets include `product_type`, `bisac_descriptions` (subject), `authors`, `binding` (format), `series`, `our_price` (price range), `age_range`, `content_lang` and `new_releases`. Deals refuses a `product_type` filter |
| `in_stores_only` | search, deals | Optional `true`: only items the site marks as available in its stores (its "Available In Stores" switch) |
| `id` | product, store-stock, reviews (send `id` or `url`) | An ISBN-13 or ISBN-10 for books (e.g. `9780441172719`, `0441172717`), or the site's id from `items[].id` for other items (a letter plus digits, e.g. `B9780375871085` for a bargain book, `K9337369057699` for a movie). `isbn` is accepted as the same field |
| `url` | product, store-stock, reviews | Or a booksamillion.com product link: `items[].url`, e.g. `https://www.booksamillion.com/p/Dune/Frank-Herbert/9780441172719` |
| `zip` | store-stock (required), stores (required) | A 5-digit US ZIP code, e.g. `32801` |
| `list` | lists (send `list` or `url`) | A list name as the site's links write it (`features?cat=<list>`), e.g. `bestfiction`, `bestnonfiction`, `bestkids`, `bestteen`, `upcoming-kids`, `upcoming-teen`, `manga-boxed` |
| `url` | lists | Or a list link, e.g. `https://www.booksamillion.com/features?cat=bestfiction` |
| `page` | reviews | Review page 1-200, 10 reviews a page (default 1) |

An ISBN-10 is read as its ISBN-13 (`requested_id` keeps what you sent). Leave `filters` out rather than sending an empty array.

## Examples

### Search

`/search` with `{"query": "cookbook", "filters": [{"facet": "product_type", "value": "Books"}, {"facet": "bisac_descriptions", "value": "Courses & Dishes - General"}], "in_stores_only": true}`: `total` 189, `total_capped` false, `total_pages` 10, `has_more` true, 20 rows, `sort` relevance, and 6 facets (New Releases, Format, Series, Author, Price Range, Language). The second row, as shown by Books-A-Million:

```json
{
  "position": 2,
  "id": "9781982186180",
  "isbn13": "9781982186180",
  "title": "Tasting History : Explore the Past Through 4,000 Years of Recipes (a Cookbook)",
  "format": "Hardcover",
  "authors": ["Max Miller", "Ann Volkwein"],
  "availability_text": "In Stock",
  "availability_detail": "In Stock.",
  "price": 32.5,
  "retail_price": null,
  "publish_date": "April 2023",
  "url": "https://www.booksamillion.com/p/Tasting-History/Max-Miller/9781982186180",
  "image": "https://covers1.booksamillion.com/covers/bam/1/98/218/618/1982186186_b.jpg"
}
```

`availability_text` is the online availability as shown (e.g. "In Stock", "Available 12/8/2026", "Unavailable"). One facet, as the site's filter panel showed it:

```json
{
  "name": "Price Range",
  "facet": "our_price",
  "values": [
    { "value": "10-25", "label": "$10 - $25", "count": 70, "filter": { "facet": "our_price", "value": "10-25" } },
    { "value": "25-50", "label": "$25 - $50", "count": 119, "filter": { "facet": "our_price", "value": "25-50" } }
  ]
}
```

(Abridged: it also listed "$50 and up", 10.) A search with no matches answers 200 with `total` 0 and no items.

### Deals

`/deals` with `{"filters": [{"facet": "bisac_descriptions", "value": "Fantasy - General"}]}`: `query` "Bargains", `sort` bestseller, `filters_applied` [product_type Bargains, bisac_descriptions Fantasy - General], `total` 7. The first row, as shown by Books-A-Million:

```json
{
  "position": 1,
  "id": "B9780375871085",
  "isbn13": null,
  "title": "Alliance : The Paladin Prophecy Book 2",
  "format": "Bargain - Paperback",
  "authors": ["Mark Frost"],
  "availability_text": "Unavailable",
  "availability_detail": "Sorry: This item is not currently available.",
  "price": 3.97,
  "retail_price": 9.99,
  "publish_date": "April 2015",
  "url": "https://www.booksamillion.com/p/Alliance/Mark-Frost/B9780375871085",
  "image": "https://covers2.booksamillion.com/covers/bam/0/37/587/108/037587108X_b.jpg"
}
```

A bargain book has its own id (`B` plus the ISBN) and no `isbn13`; send the `id` to `/product`.

### Product

`/product` with `{"id": "9780593201886"}`. Abridged, as shown by Books-A-Million:

```json
{
  "requested_id": "9780593201886",
  "id": "9780593201886",
  "title": "Frank Herbert's Dune Saga 6-Book Boxed Set",
  "authors": ["Frank Herbert"],
  "format": "Paperback",
  "price_text": "$89.60",
  "retail_price_text": "Retail Price $112.00",
  "saving_text": "Save 20%",
  "promotions": [],
  "notices": ["Item may not be eligible for special discounts or coupons."],
  "availability_text": "Earliest ship date: December 7, 2026",
  "isbn13": "9780593201886",
  "isbn10": "0593201884",
  "upc": null,
  "publisher": "Ace Books",
  "publish_date": "August 2020",
  "dimensions": "8.5 x 6.75 x 5.65 inches",
  "shipping_weight": "5.45 pounds",
  "page_count": null,
  "other_formats": [],
  "marketplace_text": null,
  "categories": [
    { "path": ["Books", "Fiction", "Classics"], "subject": "Classics" },
    { "path": ["Books", "Fiction", "Science Fiction - Space Opera"], "subject": "Science Fiction - Space Opera" }
  ],
  "our_price": 89.6,
  "online_price": 89.6,
  "store_price": 112,
  "club_price": 89.6,
  "retail_price": 112,
  "savings_pct": 20,
  "savings_amt": 22.4,
  "club_savings_pct": 20,
  "club_savings_amt": 22.4
}
```

Here the online price and the in-store price differ: report both, as shown. The answer also carries `image`, `url`, `release_date`, `details` [{`name`, `value`}] (the page's details list) and a third category. A `subject` can be sent to search as a `bisac_descriptions` filter. An unknown product is a charged `404`.

### Store stock

`/store-stock` with `{"id": "9780441172719", "zip": "32801"}`: `product` {`title` "Dune", `retail_price` 12.99, `page_count` 896, ...}, `radius_mi` 50, `total_results` 6, `count` 5, `stores_with_units` 4. The stores listed, nearest first, as shown:

```json
[
  { "store_id": "520", "short_name": "Kissimmee (The Loop)", "distance_mi": 14.19, "availability": "OUT OF STOCK", "units_on_hand": 0 },
  { "store_id": "736", "short_name": "Orlando (Posner Commons)", "distance_mi": 25.59, "availability": "IN STOCK", "units_on_hand": 3 },
  { "store_id": "579", "short_name": "Leesburg", "distance_mi": 31.54, "availability": "IN STOCK", "units_on_hand": 4 },
  { "store_id": "624", "short_name": "Merritt Island", "distance_mi": 43.71, "availability": "IN STOCK", "units_on_hand": 3 },
  { "store_id": "927", "short_name": "Viera", "distance_mi": 44.36, "availability": "IN STOCK", "units_on_hand": 3 }
]
```

(Abridged.) Each store also carries `name`, `address` {`line1`, `line2`, `city`, `state`, `postal_code`, `country`}, `latitude`, `longitude`, `phone` (the store's published number), `hours` (e.g. ["Mon-Sat 10:00 AM-8:00 PM", "Sun 11:00 AM-7:00 PM"]), `time_zone` and `availability_details`. The locator counted 6 stores within 50 miles and listed 5.

### Stores

`/stores` with `{"zip": "30303"}`: `total_results` 7, `count` 5. The first store, as shown:

```json
{
  "store_id": "825",
  "name": "#825 Sandy Springs, GA",
  "short_name": "Sandy Springs",
  "address": { "line1": "4600 Roswell Rd", "line2": null, "city": "Sandy Springs", "state": "GA", "postal_code": "30342", "country": "US" },
  "latitude": 33.880944,
  "longitude": -84.379814,
  "phone": "(678) 892-9772",
  "hours": ["Mon-Sun 9:00 AM-8:00 PM"],
  "time_zone": "(GMT-05:00) Eastern Time (US & Canada)",
  "distance_mi": 8.82
}
```

A ZIP with no store within 50 miles answers 200 with `count` 0 and is charged.

### Lists

`/lists` with `{"list": "bestfiction"}`: `name` "Bestselling Fiction", `heading` "Best of Fiction", `count` 63. The first item, as shown by Books-A-Million:

```json
{
  "position": 1,
  "id": "9781639739134",
  "title": "A Court of Splintered Harmony",
  "authors": "Sarah J. Maas",
  "format": "Hardcover",
  "price": 24,
  "saving_text": "Save 25%",
  "url": "https://www.booksamillion.com/p/Court-Splintered-Harmony/Sarah-J-Maas/9781639739134",
  "image": "https://covers3.booksamillion.com/covers/bam/1/63/973/913/1639739130_w.jpg"
}
```

On a list, `authors` is the site's author line as text, and `saving_text` is the list's saving badge as shown. An unknown list name is a charged `404`.

### Reviews

`/reviews` with `{"id": "9780441172719"}`: `total` 43, `total_pages` 5, `has_more` true, `count` 10, `summary` {`average_rating` 4.78, `rating_count` 50, `review_count` 43, `rating_histogram` {"1": 1, "2": 0, "3": 1, "4": 5, "5": 43}, `recommended_ratio` 1, `tags` {"pros": [{"label": "Original Story", "count": 1}]}}. One review, as shown:

```json
{
  "review_id": "555813871",
  "rating": 5,
  "title": "Great book.",
  "text": "Keeps you interested with the depth in the characters.",
  "created_at": "2025-06-24T12:10:08.667Z",
  "would_recommend": true,
  "verified_buyer": true,
  "staff_reviewer": false,
  "disclosure": null,
  "helpful_votes": 0,
  "not_helpful_votes": 0,
  "photo_count": 0
}
```

`verified_buyer` and `staff_reviewer` are the site's own badges; `disclosure` is the site's disclosure code when a review carries one (e.g. "sweepstakes"). A product without reviews answers 200 with `total` 0.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def bam(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/booksamillion/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search, cheapest first, paperbacks only (1 credit, allow 180 s)
res = bam("search", {"query": "dune", "sort": "price_asc", "filters": [{"facet": "binding", "value": "Paperback"}]})["data"]
print(res["total"], res["total_capped"], [(i["id"], i["title"], i["price"], i["retail_price"]) for i in res["items"][:5]])

# 2. One book: online, in-store and member prices as shown (1 credit)
item = bam("product", {"id": "9780593201886"})["data"]
print(item["title"], item["online_price"], item["store_price"], item["club_price"], item["retail_price"], item["saving_text"])

# 3. Copies on hand at the stores near a ZIP (1 credit)
stock = bam("store-stock", {"id": "9780441172719", "zip": "32801"})["data"]
print(stock["total_results"], stock["count"], [(s["short_name"], s["units_on_hand"], s["availability"]) for s in stock["stores"]])

# 4. A bestseller list (1 credit)
top = bam("lists", {"list": "bestfiction"})["data"]
print(top["name"], [(i["position"], i["title"], i["price"]) for i in top["items"][:10]])

# 5. Reviews, page 2 (1 credit)
rev = bam("reviews", {"id": "9780441172719", "page": 2})["data"]
print(rev["summary"]["average_rating"], [(r["rating"], r["title"]) for r in rev["reviews"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `retailer` ("Books-A-Million"), `country` (`us`), `currency` (`USD`) and `notes` that restate the limits.

- **search, deals** - `query`, `page`, `page_size` (20), `total`, `total_capped`, `total_pages`, `has_more`, `count`, `sort`, `filters_applied`, `in_stores_only`, `items` [{`position`, `id`, `isbn13`, `title`, `format`, `authors`, `availability_text`, `availability_detail`, `price`, `retail_price`, `publish_date`, `url`, `image`}], `facets` [{`name`, `facet`, `values` [{`value`, `label`, `count`, `filter`}]}].
- **product** - `requested_id`, `id`, `title`, `authors`, `format`, `image`, `url`, `our_price`, `online_price`, `store_price`, `club_price`, `retail_price`, `savings_pct`, `savings_amt`, `club_savings_pct`, `club_savings_amt`, `price_text`, `retail_price_text`, `saving_text`, `promotions`, `notices`, `availability_text`, `isbn13`, `isbn10`, `upc`, `publisher`, `publish_date`, `release_date`, `dimensions`, `shipping_weight`, `page_count`, `details` [{`name`, `value`}], `other_formats` [{`format`, `id`, `price`, `url`, `current`}], `marketplace_text`, `categories` [{`path`, `subject`}].
- **store-stock** - `requested_id`, `id`, `zip`, `radius_mi`, `product` {`pid`, `sku`, `title`, `authors`, `retail_price`, `page_count`, `publish_date`, `is_isbn`, `url`, `image`}, `total_results`, `count`, `stores_with_units`, `stores` [{`store_id`, `name`, `short_name`, `address` {`line1`, `line2`, `city`, `state`, `postal_code`, `country`}, `latitude`, `longitude`, `phone`, `hours`, `time_zone`, `distance_mi`, `availability`, `availability_details`, `units_on_hand`}].
- **stores** - `zip`, `radius_mi`, `total_results`, `count`, `stores` [the store fields above, without availability and units].
- **lists** - `list`, `url`, `name`, `heading`, `count`, `items` [{`position`, `id`, `title`, `authors`, `format`, `price`, `saving_text`, `url`, `image`}].
- **reviews** - `requested_id`, `id`, `page`, `page_size` (10), `total`, `total_pages`, `has_more`, `count`, `summary` {`average_rating`, `rating_count`, `review_count`, `rating_histogram`, `recommended_ratio`, `tags`}, `reviews` [{`review_id`, `rating`, `title`, `text`, `created_at`, `would_recommend`, `verified_buyer`, `staff_reviewer`, `disclosure`, `helpful_votes`, `not_helpful_votes`, `photo_count`}].

Prices are decimals in USD. `id` is the site's product id: the ISBN-13 for books, or a letter plus the item's number for other items (B bargain books, K movies, F music, L digital audiobooks, Q eBooks). For movies and music, `authors` is the studio or label as the site lists it.

## Guardrails

- Name the store "Books-A-Million (booksamillion.com)" on first mention and give every price in USD. This skill covers booksamillion.com only; do not offer it for 2nd & Charles, other bookstores or other countries.
- Prices: every price and saving is "as shown by Books-A-Million" at the `fetched_at` time. When the user asks what a book costs, say which price it is: online (`online_price`), in its stores (`store_price`), the Millionaire's Club member price (`club_price`) or the retail price (`retail_price`). Report figures side by side when asked; do not compute a difference or a percentage between them, and do not describe a book as a bargain or a saving in your own words. `saving_text`, `savings_pct` and `savings_amt` may be quoted only as Books-A-Million's own figures.
- Stock: quote `units_on_hand` and `availability` exactly as shown, as "copies on hand as the site's store check shows", never as a guarantee that a copy is on the shelf. Say the locator lists up to 5 nearby stores; never claim it covers every store within 50 miles when `total_results` is larger than `count`. Search's `in_stores_only` does not say which store has a copy.
- Use: keep every use descriptive - answering the user's own question about a book, a list or a store at the moment they ask. Do not store the answers, build a collection of books or prices from them, republish or resell them, track prices over time, or feed them into any model or dataset. Scavio does not store Books-A-Million data: each call fetches the public page at the moment the request asks for it, with no response cache. Books-A-Million's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to books by title and ISBN; do not republish cover images, reviews or product details at length.
- Reviews: no reviewer names, nicknames, places or photos are returned; quote a review's title or text only as the user's question needs.
- Never fabricate prices, ISBNs, ids, unit counts, stores or reviews. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: on search, a missing `query` or one over 120 characters; on search and deals, a `page` outside 1-500, a `sort` not in the list, `filters` that are not an array of `{facet, value}` objects, an empty array or more than 6 of them, two different values for one facet, an `available_in_stores` filter whose value is not `"1"`, or (on deals) a `product_type` filter; on product, store-stock and reviews, neither `id` nor `url`, an id that is not an ISBN-13, an ISBN-10 or the site's id, an ISBN-10 whose check digit does not match, a link that is not a Books-A-Million product link, or an `id` and `url` that name different products; a `zip` that is not a 5-digit US ZIP; on lists, neither or both of `list` and `url`, or a `url` that is not a list link; on reviews, a `page` outside 1-200.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product, a ZIP the store locator does not recognise, or an unknown list name. A search with no matches, a ZIP with no store within 50 miles and a product without reviews are not errors: they answer 200 with nothing listed.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=books-a-million-api).
- `502` and `503` mean the site could not be read right now. They are not charged; a `503` carries `Retry-After`.
- Search and lists usually answer in about 5-25 s, product in a few seconds; store stock and stores in about 3-15 s, sometimes up to 50 s; reviews in about 20-35 s. Allow a client timeout of 180 s on every endpoint.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.booksamillion.search({ query: "dune", sort: "price_asc" });
const { data: deals } = await scavio.booksamillion.deals({ filters: [{ facet: "bisac_descriptions", value: "Fantasy - General" }] });
const { data: item } = await scavio.booksamillion.product({ id: "9780593201886" });
const { data: stock } = await scavio.booksamillion.storeStock({ id: "9780441172719", zip: "32801" });
const { data: near } = await scavio.booksamillion.stores({ zip: "30303" });
const { data: top } = await scavio.booksamillion.lists({ list: "bestfiction" });
const { data: rev } = await scavio.booksamillion.reviews({ id: "9780441172719", page: 2 });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.booksamillion.search(...)`, `deals`, `product`, `store_stock`, `stores`, `lists` and `reviews`, with the same parameter names as keyword arguments: `client.booksamillion.search(query="dune")`, `client.booksamillion.store_stock(id="9780441172719", zip="32801")`, `client.booksamillion.reviews(id="9780441172719", page=2)`.

## MCP

The Scavio MCP server exposes all 7 endpoints as tools: `search_booksamillion`, `get_booksamillion_deals`, `get_booksamillion_product`, `get_booksamillion_store_stock`, `get_booksamillion_stores`, `get_booksamillion_list` and `get_booksamillion_reviews`. Books-A-Million is opt-in: add `booksamillion` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,booksamillion"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/booksamillion-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=books-a-million-api), [deals](https://scavio.dev/docs/booksamillion-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=books-a-million-api), [product](https://scavio.dev/docs/booksamillion-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=books-a-million-api), [store stock](https://scavio.dev/docs/booksamillion-store-stock?utm_source=agent-skills&utm_medium=skill&utm_campaign=books-a-million-api), [stores](https://scavio.dev/docs/booksamillion-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=books-a-million-api), [lists](https://scavio.dev/docs/booksamillion-lists?utm_source=agent-skills&utm_medium=skill&utm_campaign=books-a-million-api), [reviews](https://scavio.dev/docs/booksamillion-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=books-a-million-api). Platform page: [scavio.dev/booksamillion-api](https://scavio.dev/booksamillion-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=books-a-million-api).
