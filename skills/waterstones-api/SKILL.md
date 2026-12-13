---
name: waterstones-api
description: Waterstones API for Waterstones (www.waterstones.com), the UK bookseller (books, signed and exclusive editions, stationery, games and gifts, and its bookshops), in GBP - what a book costs at Waterstones today as the site shows it - search by keywords, title, author, subject or ISBN, one category (e.g. Science Fiction) or one collection (e.g. Signed & Special Editions), 24 items a page and up to 100 pages, sorted by relevance, bestselling, price, rating or publication date and narrowed by the site's own filters (format, category, publisher, price, stars, age, language, edition type), each item with its ISBN, product id, title, authors, format, price and RRP as shown, the card's stock label and stars; one item by ISBN-13, ISBN-10 or link with its contributors and their roles, publisher, publication date, pages, language, dimensions, weight, price, RRP and "Save" line as shown, availability and dispatch labels, stars and review count, and category paths; the 10 Waterstones bookshops nearest a town, city or postcode with the distance in miles, or the A-Z shop directory, and one bookshop with its address, coordinates, facilities and opening times with the site's notes for special days (on 2026-12-13 the search dune answered the site's "2400 items" label, the most it lists for one listing (100 pages of 24) and not a count, with Dune in paperback at 10.99 GBP and The Great Dune Trilogy in hardback at 35 GBP, In stock online; the Signed & Special Editions collection ran to 21 pages, with Strange Pictures in paperback at 8.49 GBP beside an RRP of 9.99 GBP; Dune, ISBN 9780340960196, read 10.99 GBP, Available, usually dispatched within 6 days, 4.5 stars from 36 reviews; the nearest shop to Leeds was Waterstones Leeds on Albion Street, 0.2 miles away). 5 endpoints, 1 credit each; usually 3 to 20 s, allow 60 s. No stock per shop, author pages, review texts, other countries or ordering.
version: 1.0.0
tags: waterstones, waterstones-api, waterstones-com, waterstones-books, waterstones-search, waterstones-isbn, waterstones-product, waterstones-category, waterstones-collections, waterstones-signed-editions, waterstones-special-editions, waterstones-prices, waterstones-rrp, waterstones-bookshops, waterstones-shop-finder, waterstones-opening-times, uk-bookseller, uk-books, book-prices, book-search, isbn-lookup, book-data, signed-editions, exclusive-editions, bookshop-finder, opening-times, gb, gbp, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/waterstones-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=waterstones-api

---

# Waterstones API (waterstones.com) - UK Book Prices, ISBN Lookup, Signed and Special Editions, Bookshop Finder and Opening Times

Read Waterstones, the UK bookseller: books, signed and exclusive editions, stationery, games and gifts, and its bookshops. Search by keywords, title, author, subject or ISBN, list one category or one collection with the site's own filters and sorts, read one item by ISBN, find the Waterstones shops nearest a town or postcode and read one shop's address, facilities and opening times. All five endpoints return structured JSON and cost 1 credit each.

**One market.** Waterstones sells online in the United Kingdom, prices in GBP. `country` is optional and only `gb` (or `uk`) is accepted. The shop finder can list Waterstones shops in Ireland as well; the online store and its prices are the UK's.

Waterstones is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by Waterstones; Scavio fetches the public page on request.

**The job this skill is for: catalogue and price lookups on Waterstones - what a book costs at Waterstones today as the site shows it, with the RRP and the site's "Save" line where it prints them, what a search, a category or a collection lists and how the site's own filters narrow it, the full detail of one item by its ISBN, and where the nearest Waterstones shop is and when it opens.** Listing rows carry `isbn`, `product_id`, `name`, `url`, `authors`, `image`, `price`, `rrp`, `format`, `stock_label` and `rating`. `/product` adds `contributors` with their roles, `publisher`, `published`, `pages`, `language`, `dimensions_mm`, `weight_g`, `saving_label`, `availability`, `orderable`, `availability_label`, `dispatch_label`, `rating_count`, `categories`, `category_paths`, `images` and `other_formats_query`. `/bookshops` returns `shops` with `shop`, `name`, `address`, `distance_miles`, `opening_label` and `facilities`; `/bookshop` adds `shop_id`, `latitude`, `longitude`, `opening_times` and `phone`.

Six limits shape every answer, so say them plainly:
- **1 credit per call, every endpoint.** `credits_used` in the response is the truth. A not-found (`404`: an unknown ISBN, category, collection or shop, or a page past the last) and a search that matches nothing are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 3 to 20 s; allow 60 s.** Set a client timeout of 60 s, or slower calls will be cut off before they answer.
- **Prices as shown on waterstones.com, in GBP.** `price` is the price shown; `rrp` is the recommended retail price the site prints beside it, only where it prints one (else null). On `/product`, `saving_label` is the site's own "Save" line where it shows one. Savings are never computed.
- **24 items a page, at most 100 pages.** `total` is the site's own count where it is below 2400. Where the site shows "2400 items", `total` is null and `total_label` is "2400 items": that is the most the site lists for one listing (100 pages of 24), not a count of matching items. Never report it as a number of books. A collection shows no total at all (`total` and `total_label` null; `pages` is the site's own page count).
- **Stars, not reviews.** Listing rows carry the stars shown (`rating`, in half stars) with no count; `/product` returns the stars and the number of reviews the page shows (`rating_count`). Review texts are not returned.
- **Shops, not shop stock.** `/bookshops` and `/bookshop` return where a shop is, its facilities and its opening times. Whether a book is in stock at a given shop is not returned.

Not available: stock at a shop, author pages, review texts, other countries, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `barnes-and-noble-api` for Barnes & Noble, `books-a-million-api` for Books-A-Million and `thriftbooks-api` for ThriftBooks - the same edition shares its ISBN.

## When to trigger

Use this skill when the user asks to:
- Search Waterstones by keywords, a title, an author, a subject or an ISBN, with each item's format, price and RRP as shown, the card's stock label and stars
- List one Waterstones category (Science Fiction, Crime, Food and Drink, Children's) or one collection (Signed & Special Editions, Great Book Deals), by bestselling, price, rating or publication date
- Narrow a Waterstones listing by the site's own filters - format, category, publisher, price band, stars, interest age, language, edition type (signed or exclusive editions)
- Read one Waterstones item by ISBN or link: contributors and their roles, publisher, publication date, pages, language, dimensions, price, RRP and "Save" line, availability and dispatch labels, stars and review count, category paths
- Find the Waterstones shops nearest a UK town, city or postcode with the distance in miles, or page through the A-Z shop directory
- Read one Waterstones shop: address, coordinates, facilities and the opening times for the coming days, with the site's notes for special days (Christmas Eve, late night shopping)

Do not use it for review texts, author pages, stock at a shop, other countries, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=waterstones-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=waterstones-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Waterstones call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every endpoint: usually 3 to 20 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/waterstones/search` | One page of Waterstones items for keywords (a title, author, subject or ISBN, e.g. `dune`), 24 a page and up to 100 pages, sorted by relevance, bestselling, price, rating or publication date, narrowed by the site's own filters (format, category, publisher, price, stars and its other filters such as age, language and edition type): each item's ISBN, product id, title, authors, link, image, format, price and RRP as shown, the card's stock label and stars, with the site's total or its "2400 items" label as shown, the applied filters and every filter with its values. An ISBN or an exact title can open one item's page: `page_type` "product" and that one item | 1 |
| `POST /api/v1/waterstones/category` | One Waterstones category by its path (e.g. `fiction/science-fiction-fantasy-horror/science-fiction`) or one collection by its name (e.g. `special-editions`), or either by link: the items it lists with the same fields as search, the site's filters, and for a category its sub-categories; sorted by bestselling (default), price, rating or publication date | 1 |
| `POST /api/v1/waterstones/product` | One Waterstones item by ISBN-13 / EAN-13, ISBN-10 or link: title as shown, format, contributors with their roles, publisher, publication date, pages, language, dimensions and weight, price, RRP and "Save" line as shown, availability, orderable flag, availability and dispatch labels, stars and review count, the site's subject categories and category paths, images, and the site's own search for the title's other formats and editions | 1 |
| `POST /api/v1/waterstones/bookshops` | The 10 Waterstones shops nearest a town, city or postcode with the distance in miles, or the site's A-Z shop directory a page at a time: each shop's name (`shop` is the value for `/bookshop`), link, address, opening line for today or tomorrow and facilities (Café, Step-free access, Wi-Fi, Toilets) | 1 |
| `POST /api/v1/waterstones/bookshop` | One Waterstones shop by its name or link: shop id, address, latitude and longitude, facilities, today's or tomorrow's opening line, the opening times the shop page lists for about two and a half weeks ahead (opens, closes, closed, the site's note for the day) and the shop's published phone number | 1 |

## Workflow

1. **Find items.** `/search` with `query` (keywords as typed in the site's search box, or an ISBN), or `/category` with `category` (a path such as `fiction/crime-thrillers-mystery`; a product's `category_paths[][].category` and a category's `subcategories[].category` give them), `collection` (e.g. `special-editions`, `great-book-deals`) or `url` (a category or collection link).
2. **Check the page type.** On `/search`, `page_type` is "results" for a list, "product" when the site opened one item's page (an ISBN or an exact title: `items` holds that one item) and "no_results" when nothing matched (`items` empty, charged).
3. **Read the count honestly.** `total` is the site's exact count where it is below 2400. When `total` is null and `total_label` is "2400 items", say "the site shows 2400 items, the most it lists for one listing", never "2400 books". A collection gives no total: give `pages` as the site's page count.
4. **Sort and narrow.** `sort` `relevance` (search default), `bestselling` (category default), `price_asc`, `price_desc`, `rating`, `pub_date_asc` (oldest first) or `pub_date_desc` (newest first). Send a filter value back in the field its facet's `param` names: `format` (e.g. `hardback` or `16`), `category_id` (e.g. `4899` for Fiction), `publisher_id`, `facets` (e.g. `["732"]` for Signed Edition, `["499"]` for Ages 9-12; up to 5), `min_rating`; a Price value (`param` "price") is sent as its `min_price` and `max_price`. Several filters narrow the list together. A category page takes `format`, `facets`, prices and `min_rating` only; a collection and a search take them all.
5. **Page.** `page` 2 to 100 while `has_next_page` is true.
6. **Read an item.** `/product` with `isbn` set to an item's `isbn`, or `url` set to its `url`. For the title's other formats and editions, send `other_formats_query` as `query` to `/search`.
7. **Find a shop.** `/bookshops` with `location` (e.g. `Leeds`, `EH2 2AN`) for the 10 nearest, or with no `location` and a `page` for the A-Z directory; then `/bookshop` with `shop` set to a row's `shop` for the opening times.
8. **Answer.** Quote prices and RRPs "as shown on Waterstones" in GBP; give `stock_label`, `availability_label`, `dispatch_label` and `opening_label` as the site writes them; add the `fetched_at` time.

## Parameters

### Search (`/search`) and category (`/category`)

| Parameter | Description |
|---|---|
| `query` | `/search` only, required. Keywords as typed in the site's search box: a title, an author, a subject or an ISBN (e.g. `dune` or `9780340960196`); up to 150 characters and 15 words, plain words only (send a product link to `/product`, a category or collection link to `/category`) |
| `category` | `/category`: a category path as the site's category links name it, e.g. `fiction/science-fiction-fantasy-horror/science-fiction`, `fiction/crime-thrillers-mystery`, `non-fiction/food-drink`, `childrens-teenage-education`. Send one of `category`, `collection` or `url` |
| `collection` | `/category`: a collection as its link names it, e.g. `special-editions` (Signed & Special Editions) or `great-book-deals` |
| `url` | `/category`: a Waterstones category link (e.g. `https://www.waterstones.com/category/fiction/crime-thrillers-mystery`) or collection link (e.g. `https://www.waterstones.com/campaign/special-editions`) |
| `page` | Page number, 1 (default) to 100; 24 items a page |
| `sort` | `relevance` (default on search; not offered on category), `bestselling` (default on category), `price_asc`, `price_desc`, `rating`, `pub_date_asc` (oldest first) or `pub_date_desc` (newest first) |
| `format` | `paperback`, `hardback`, `board_book`, `spiral_bound`, `game`, `vinyl`, `calendar`, `cards`, or a format id as the Format facet gives it (e.g. `16` for Hardback) |
| `category_id` | A category id as the Category facet gives it (e.g. `4899` Fiction, `4972` Non-Fiction, `2602` Children's, Teenage and Education). Search and collections only: on a category page send the sub-category itself as `category` |
| `publisher_id` | A publisher id as the Publisher facet gives it. Search and collections only |
| `facets` | Ids as the site's other facets give them (e.g. `732` Signed Edition and `733` Exclusive Edition under Edition type, `352` French under Language, `499` Ages 9-12 under Interest age / level), as a list or one comma-separated string; up to 5, combined |
| `min_price`, `max_price` | Lowest and highest price in whole pounds (GBP), 0 to 5000; `min_price` not above `max_price`. A Price facet value gives both |
| `min_rating` | `1` to `5`: items rated that many stars and up |
| `country` | Optional: `gb` (default; `uk` is accepted). No other market |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `isbn` | An ISBN-13 or EAN-13 as `items[].isbn` gives it (hyphens allowed), e.g. `9780340960196`, or an ISBN-10 (converted to its ISBN-13). Waterstones' own exclusive editions carry a 13-digit code beginning `2928`: send it the same way. Send `isbn` or `url`, not both |
| `url` | A Waterstones product link as `items[].url` gives it, e.g. `https://www.waterstones.com/book/dune/frank-herbert/9780340960196` |

### Bookshops (`/bookshops`) and bookshop (`/bookshop`)

| Parameter | Description |
|---|---|
| `location` | `/bookshops`: a town, city or postcode (e.g. `Leeds`, `Piccadilly`, `EH2 2AN`), up to 60 characters: the 10 nearest shops. Leave it out for the A-Z directory |
| `page` | `/bookshops` without `location`: the directory page, 1 (default) to 30; `pages` gives the directory's own page count. Not sent with `location` |
| `shop` | `/bookshop`: a shop as `shops[].shop` gives it, e.g. `leeds-93` or `edinburgh-west-end` |
| `url` | `/bookshop`: a Waterstones bookshop link instead of `shop`, e.g. `https://www.waterstones.com/bookshops/leeds-93` |

Ids can be sent as strings or numbers.

## Examples

All captured on 2026-12-13 (GBP). Some rows and some fields are left out.

### Search

`/search` with `{"query": "dune"}`: `page_type` "results", `url` "https://www.waterstones.com/books/search/term/dune", `page` 1, `per_page` 24, `count` 24, `total` null, `total_label` "2400 items", `pages` 100, `has_next_page` true, `sort` "relevance", and 9 filters in `facets` (Category, Format, Price, Interest age / level, Review ratings, Publisher, Language, Location, Educational qualifications). Two rows, as shown on Waterstones:

```json
[
  {
    "isbn": "9780340960196",
    "product_id": "3552275",
    "name": "Dune",
    "url": "https://www.waterstones.com/book/dune/frank-herbert/9780340960196",
    "authors": [{"name": "Frank Herbert", "url": "https://www.waterstones.com/author/frank-herbert/9127920"}],
    "image": "https://cdn.waterstones.com/bookjackets/medium/9780/3409/9780340960196.jpg",
    "price": 10.99,
    "rrp": null,
    "format": "Paperback",
    "stock_label": null,
    "rating": 4.5
  },
  {
    "isbn": "9781473224469",
    "product_id": "8530174",
    "name": "The Great Dune Trilogy",
    "url": "https://www.waterstones.com/book/the-great-dune-trilogy/frank-herbert/9781473224469",
    "authors": [{"name": "Frank Herbert", "url": "https://www.waterstones.com/author/frank-herbert/9127920"}],
    "price": 35,
    "rrp": null,
    "format": "Hardback",
    "stock_label": "In stock online",
    "rating": 5
  }
]
```

Two filters, as `facets` gives them (the site shows no counts on its filters; a Price value is sent as its `min_price` and `max_price`):

```json
[
  {
    "name": "Format",
    "param": "format",
    "values": [
      {"name": "Paperback", "value": "17"},
      {"name": "Hardback", "value": "16"}
    ]
  },
  {
    "name": "Price",
    "param": "price",
    "values": [
      {"name": "Under £5", "value": null, "min_price": 0, "max_price": 5},
      {"name": "£10 - £20", "value": null, "min_price": 10, "max_price": 20},
      {"name": "Over £50", "value": null, "min_price": 50, "max_price": 5000}
    ]
  }
]
```

Report it as "Waterstones shows 2400 items for dune (the most it lists for one search, 100 pages of 24). Dune in paperback shows 10.99 GBP, 4.5 stars; The Great Dune Trilogy in hardback shows 35 GBP, In stock online, 5 stars. Prices as shown on Waterstones". Sending `{"query": "9780340960196"}` instead answers `page_type` "product" with that one item.

### Category

`/category` with `{"collection": "special-editions"}`: `name` "Special Editions", `url` "https://www.waterstones.com/campaign/special-editions", `sort` "bestselling", `total` null, `total_label` null (a collection shows no total), `pages` 21, `count` 24, `has_next_page` true, and 6 filters (Category, Price, Interest age / level, Review ratings, Format, Gift Books). Two rows:

```json
[
  {
    "isbn": "9781805336907",
    "product_id": "25258376",
    "name": "Strange Pictures",
    "url": "https://www.waterstones.com/book/strange-pictures/uketsu/jim-rion/9781805336907",
    "price": 8.49,
    "rrp": 9.99,
    "format": "Paperback",
    "stock_label": "In stock online",
    "rating": 4.5
  },
  {
    "isbn": "9781911793175",
    "product_id": "28680563",
    "name": "Realmblade",
    "url": "https://www.waterstones.com/book/realmblade/bree-grenwich/parker-lennox/9781911793175",
    "price": 22,
    "rrp": null,
    "format": "Hardback",
    "stock_label": "Pre-order",
    "rating": null
  }
]
```

The Gift Books filter, as given: `{"name": "Gift Books", "param": "facets", "values": [{"name": "Beautiful Books", "value": "819"}, {"name": "Beautiful Books for Children", "value": "820"}, {"name": "Little But Lovely", "value": "821"}]}`. Sending `{"collection": "special-editions", "category_id": "4899", "sort": "price_asc"}` keeps the collection's Fiction, lowest price first. A category path such as `{"category": "fiction/science-fiction-fantasy-horror/science-fiction"}` answers the same fields plus `subcategories`.

Report it as "Signed & Special Editions on Waterstones, by bestselling, runs to 21 pages of 24. Strange Pictures in paperback shows 8.49 GBP beside an RRP of 9.99 GBP, In stock online; Realmblade in hardback shows 22 GBP, Pre-order. Prices as shown on Waterstones".

### Product

`/product` with `{"isbn": "9780340960196"}` (notes left out):

```json
{
  "store": "Waterstones",
  "country": "gb",
  "currency": "GBP",
  "site": "www.waterstones.com",
  "isbn": "9780340960196",
  "product_id": "3552275",
  "name": "Dune",
  "title_shown": "Dune (Paperback)",
  "url": "https://www.waterstones.com/book/dune/frank-herbert/9780340960196",
  "format": "Paperback",
  "contributors": [{"name": "Frank Herbert", "role": "author", "url": "https://www.waterstones.com/author/frank-herbert/9127920"}],
  "publisher": "Hodder & Stoughton",
  "published": "2015-07-16",
  "pages": 592,
  "language": "English",
  "dimensions_mm": {"height": 196, "width": 126, "depth": 42},
  "weight_g": 413,
  "price": 10.99,
  "rrp": null,
  "saving_label": null,
  "availability": "in_stock",
  "orderable": true,
  "availability_label": "Available",
  "dispatch_label": "Usually dispatched within 6 days",
  "rating": 4.5,
  "rating_count": 36,
  "categories": [],
  "category_paths": [
    [
      {"name": "Fiction", "category": "fiction", "url": "https://www.waterstones.com/category/fiction"},
      {"name": "Science Fiction, Fantasy and Horror", "category": "fiction/science-fiction-fantasy-horror", "url": "https://www.waterstones.com/category/fiction/science-fiction-fantasy-horror"},
      {"name": "Science Fiction", "category": "fiction/science-fiction-fantasy-horror/science-fiction", "url": "https://www.waterstones.com/category/fiction/science-fiction-fantasy-horror/science-fiction"}
    ]
  ],
  "images": ["https://cdn.waterstones.com/bookjackets/large/9780/3409/9780340960196.jpg"],
  "other_formats_query": "dune frank herbert"
}
```

Report it as "Dune (Paperback, ISBN 9780340960196), Hodder & Stoughton, published 16 July 2015, 592 pages: 10.99 GBP on Waterstones, Available, usually dispatched within 6 days, 4.5 stars from 36 reviews, as shown". For the hardbacks and other editions, search `dune frank herbert`.

### Bookshops

`/bookshops` with `{"location": "Leeds"}`: `count` 10, `page` null, `has_next_page` false. Two rows:

```json
[
  {
    "shop": "leeds-93",
    "name": "Leeds",
    "url": "https://www.waterstones.com/bookshops/leeds-93",
    "address": "93-97 Albion Street, Leeds, LS1 5AP",
    "distance_miles": 0.2,
    "opening_label": "Opening 08:30 to 19:30 tomorrow",
    "facilities": ["Café", "Step-free access", "Wi-Fi", "Toilets"]
  },
  {
    "shop": "leeds-white-rose",
    "name": "Leeds White Rose",
    "url": "https://www.waterstones.com/bookshops/leeds-white-rose",
    "address": "White Rose Centre, Leeds, LS11 8LU",
    "distance_miles": 3.12,
    "opening_label": "Opening 09:00 to 21:00 tomorrow",
    "facilities": []
  }
]
```

The other eight ran from Bradford (8.3 miles) to Sheffield - Meadowhall - The Arcade (27.24 miles).

### Bookshop

`/bookshop` with `{"shop": "leeds-93"}` (`phone`, the shop's own published number, and most days left out):

```json
{
  "store": "Waterstones",
  "country": "gb",
  "site": "www.waterstones.com",
  "shop": "leeds-93",
  "shop_id": "738",
  "name": "Waterstones Leeds",
  "url": "https://www.waterstones.com/bookshops/leeds-93",
  "address": "93-97 Albion Street, Leeds, LS1 5AP",
  "latitude": 53.7989086,
  "longitude": -1.5451375,
  "facilities": ["Step-free access", "Wi-Fi", "Café", "Toilets"],
  "opening_label": "Opening 08:30 to 19:30 tomorrow",
  "opening_times": [
    {"day": "Sunday", "date_label": "Sunday 13th Dec", "opens": "11:00", "closes": "17:00", "closed": false, "note": null},
    {"day": "Thursday", "date_label": "Thursday 17th Dec", "opens": "08:30", "closes": "20:00", "closed": false, "note": "Late Night Shopping"},
    {"day": "Thursday", "date_label": "Thursday 24th Dec", "opens": "08:30", "closes": "17:00", "closed": false, "note": "Christmas Eve"},
    {"day": "Friday", "date_label": "Friday 25th Dec", "opens": null, "closes": null, "closed": true, "note": "Christmas Day"},
    {"day": "Saturday", "date_label": "Saturday 26th Dec", "opens": "10:00", "closes": "17:00", "closed": false, "note": "Boxing Day"}
  ]
}
```

Report it as "Waterstones Leeds, 93-97 Albion Street, LS1 5AP (café, step-free access, Wi-Fi, toilets): open 08:30 to 19:30 tomorrow; Thursday 17th Dec until 20:00 (Late Night Shopping); Christmas Eve 08:30 to 17:00; closed on Christmas Day; Boxing Day 10:00 to 17:00, as the shop page lists them". The page listed 17 days.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def waterstones(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/waterstones/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the site is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()["data"]

# 1. Keywords (1 credit; usually 3 to 20 s, allow 60 s)
s = waterstones("search", {"query": "dune", "format": "hardback", "sort": "bestselling"})
print(s["page_type"], s["total"], s["total_label"], s["pages"])  # total None with "2400 items": not a count
for f in s["facets"][:3]:
    print(f["name"], f["param"], [(v["name"], v["value"]) for v in f["values"][:3]])
for i in s["items"][:5]:
    print(i["isbn"], i["name"], i["format"], i["price"], i["rrp"], i["stock_label"], i["rating"])

# 2. A collection, Fiction only, lowest price first (1 credit)
c = waterstones("category", {"collection": "special-editions", "category_id": "4899", "sort": "price_asc"})
print(c["name"], c["pages"], [(i["name"], i["price"], i["rrp"]) for i in c["items"][:5]])

# 3. One item by ISBN (1 credit)
p = waterstones("product", {"isbn": "9780340960196"})
print(p["title_shown"], p["publisher"], p["published"], p["price"], p["availability_label"], p["dispatch_label"])
print([(c["name"], c["role"]) for c in p["contributors"]], p["rating"], p["rating_count"])

# 4. The nearest shops, then one shop's opening times (1 credit each)
shops = waterstones("bookshops", {"location": "Leeds"})
for sh in shops["shops"][:3]:
    print(sh["shop"], sh["name"], sh["distance_miles"], sh["opening_label"])
shop = waterstones("bookshop", {"shop": shops["shops"][0]["shop"]})
for d in shop["opening_times"][:7]:
    print(d["date_label"], "closed" if d["closed"] else f'{d["opens"]}-{d["closes"]}', d["note"] or "")
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Waterstones"), `country` ("gb"), `site` ("www.waterstones.com") and `notes` that restate the limits; the listing and product answers also carry `currency` ("GBP").

- **search, category** - `store`, `country`, `currency`, `site`, `query` (search), `category`, `collection` (category), `page_type`, `name`, `url`, `page`, `per_page`, `sort`, `filters`, `applied_filters`, `total`, `total_label`, `pages`, `count`, `has_next_page`, `items` [{`isbn`, `product_id`, `name`, `url`, `authors` [{`name`, `url`}], `image`, `price`, `rrp`, `format`, `stock_label`, `rating`}], `facets` [{`name`, `param`, `values` [{`name`, `value`, `min_price`, `max_price`}]}], `subcategories` [{`name`, `category`, `url`}] (category), `notes`.
- **product** - `store`, `country`, `currency`, `site`, `isbn`, `product_id`, `name`, `title_shown`, `url`, `format`, `contributors` [{`name`, `role`, `url`}], `publisher`, `published`, `pages`, `language`, `dimensions_mm` {`height`, `width`, `depth`}, `weight_g`, `price`, `rrp`, `saving_label`, `availability`, `orderable`, `availability_label`, `dispatch_label`, `rating`, `rating_count`, `categories`, `category_paths` [[{`name`, `category`, `url`}]], `images`, `other_formats_query`, `notes`.
- **bookshops** - `store`, `country`, `site`, `location`, `page`, `pages`, `has_next_page`, `count`, `shops` [{`shop`, `name`, `url`, `address`, `distance_miles`, `opening_label`, `facilities`}], `notes`.
- **bookshop** - `store`, `country`, `site`, `shop`, `shop_id`, `name`, `url`, `address`, `latitude`, `longitude`, `facilities`, `opening_label`, `opening_times` [{`day`, `date_label`, `opens`, `closes`, `closed`, `note`}], `phone`, `notes`.

Prices are numbers in GBP. `rrp` is null unless the site prints one beside the price; `saving_label` (product only) is the site's own "Save" text, never a computed figure. `total` is the site's exact count below 2400, null where the site shows "2400 items" (`total_label`) and on a collection; `pages` is at most 100 and `count` is the rows on this page. `rating` is the stars shown in half stars; listing rows carry no review count. `stock_label` is the card's own label (e.g. "In stock online", "Pre-order"), null where the card shows none. `availability` is the page's own product status (e.g. `in_stock`, `pre_order`, `out_of_stock`) and `orderable` is false where the page shows the item as not available to order; `availability_label` and `dispatch_label` are the labels shown beside the price, with a figure such as "10+ in stock" returned as shown. `contributors` are the names and roles the page lists (author, illustrator, translator). `categories` are the site's subject categories, `category_paths` the trails the page files the item under. `facets[].param` names the request field a value goes in; a Price value carries `min_price` and `max_price` instead of a `value`. `applied_filters` are the filter labels the page shows as set. On a bookshop, `opening_times` cover the days the shop page lists (about two and a half weeks), `note` is the site's note for the day and `phone` is the shop's own published number. Review texts are not returned.

## Guardrails

- Name the site "Waterstones" and give every price in GBP. Never call this an official Waterstones API, and never suggest that Waterstones is involved: Scavio is not affiliated with, endorsed by or sponsored by Waterstones.
- Counts: never present 2400 as a total. When `total_label` is "2400 items", say the site shows 2400 items (the most it lists for one listing), not that there are 2400 books. Quote `total` only where it is a number.
- Prices: quote `price`, `rrp` and `saving_label` "as shown on Waterstones" at the `fetched_at` time. Never compute a saving, a percentage or a difference yourself.
- People: authors and other contributors are catalogue data - name them only as the item's credits. Do not describe them beyond the fields returned.
- Shops: give a shop's address, facilities and opening times as the page lists them. Do not repeat a shop's phone number in an answer unless the user asks for it.
- Use: keep every use descriptive - answering the user's own question about a book, a listing or a shop at the moment they ask. One question needs one or a few calls. Do not call on a schedule, do not repeat a call to wait for a price or a label to change, and do not page through whole listings to copy the catalogue. Scavio does not store Waterstones data: each call fetches the public page at the moment the request asks for it, with no response cache. Waterstones' own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by title and ISBN; do not republish listings or item details at length.
- Read-only: this skill never signs in and never orders anything.
- Never fabricate prices, RRPs, labels, ISBNs, ratings, totals, shops or opening times. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("Waterstones is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("Waterstones is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: an unknown ISBN (`Waterstones has no item with ISBN / EAN ... now.`), category or collection (`Waterstones has no category ... now.`, `Waterstones has no collection ... now.`), shop (`Waterstones has no bookshop page ... now.`), or a page past the last (`Waterstones has no page ... (past the last page).`, `The Waterstones shop directory has no page ... (past the last page).`). Take ISBNs, category paths and shop names from a previous answer rather than guessing them.
- A search that matches nothing answers an empty page (`page_type` "no_results", `count` 0, a note `Waterstones shows no results for this search.`), and is charged. Loosen the filters or try other keywords.
- A place the shop finder cannot find answers an empty `shops` list with the finder's own message in `notes`, and is charged. Try a nearby town or a postcode.
- `400` means a missing or invalid parameter, and it is not charged: no `query` on `/search`, or one with a link, markup or more than 15 words; on `/category`, none or more than one of `category`, `collection` and `url`, a link sent as `category`, or a product or search link sent as `url`; `category_id` or `publisher_id` on a category page (send the sub-category as `category`); an unknown `sort` (`relevance` is search only) or `format`; ids not in the form `facets` gives them; more than 5 `facets`; a price that is not a whole number of pounds from 0 to 5000, or `min_price` above `max_price`; a `min_rating` outside 1 to 5; a `page` outside 1 to 100 (1 to 30 on the shop directory); on `/product`, neither or both of `isbn` and `url`, an ISBN-10 with a wrong check digit, or a link that is not a Waterstones product link; on `/bookshops`, `page` sent with `location`, or a location that is not a town, city or postcode; on `/bookshop`, a value that is not a shop name or bookshop link; a `country` other than `gb`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=waterstones-api).
- Allow a client timeout of 60 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; every Waterstones call allows 60 s
const { data: dune } = await scavio.waterstones.search({ query: "dune", format: "hardback", sort: "bestselling" });
const { data: signed } = await scavio.waterstones.category({ collection: "special-editions", category_id: "4899" });
const { data: scifi } = await scavio.waterstones.category({ category: "fiction/science-fiction-fantasy-horror/science-fiction", page: 2 });
const { data: book } = await scavio.waterstones.product({ isbn: "9780340960196" });
const { data: nearby } = await scavio.waterstones.bookshops({ location: "Leeds" });
const { data: leeds } = await scavio.waterstones.bookshop({ shop: "leeds-93" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.waterstones.search(...)`, `client.waterstones.category(...)`, `client.waterstones.product(...)`, `client.waterstones.bookshops(...)` and `client.waterstones.bookshop(...)`, with the first value positional and the other parameters as keyword arguments: `client.waterstones.search("dune", format="hardback", sort="bestselling")`, `client.waterstones.category(collection="special-editions", category_id="4899")`, `client.waterstones.category("fiction/science-fiction-fantasy-horror/science-fiction", page=2)`, `client.waterstones.product("9780340960196")`, `client.waterstones.bookshops("Leeds")` or `client.waterstones.bookshops(page=2)`, and `client.waterstones.bookshop("leeds-93")`. Both SDKs allow 60 s on every Waterstones call.

## MCP

The Scavio MCP server exposes the five endpoints as tools: `search_waterstones`, `get_waterstones_category`, `get_waterstones_product`, `get_waterstones_bookshops` and `get_waterstones_bookshop`. Waterstones is opt-in: add `waterstones` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 60 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,waterstones"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/waterstones-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=waterstones-api), [product](https://scavio.dev/docs/waterstones-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=waterstones-api), [category](https://scavio.dev/docs/waterstones-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=waterstones-api), [bookshops](https://scavio.dev/docs/waterstones-bookshops?utm_source=agent-skills&utm_medium=skill&utm_campaign=waterstones-api), [bookshop](https://scavio.dev/docs/waterstones-bookshop?utm_source=agent-skills&utm_medium=skill&utm_campaign=waterstones-api). Platform page: [scavio.dev/waterstones-api](https://scavio.dev/waterstones-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=waterstones-api).
