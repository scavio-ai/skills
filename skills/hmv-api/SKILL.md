---
name: hmv-api
description: HMV API for HMV (hmv.com), the UK music, film and pop-culture retailer, prices in GBP - what an item costs on HMV today as the site shows it - search by keywords (a title, an artist, a film or a kind of item) or list one HMV listing page by path or link (an artist page, the music pre-orders list, a promotion list such as coloured vinyl), 24 items a page, sorted by relevance, price, release date or best sellers, each item with its name, artist, format (vinyl, CD, 4K Ultra HD Blu-ray, Blu-ray, DVD, merchandise), price, availability, release date where the card shows one, the countries it ships to and the offer badge as shown, with the "Was" price only where the badge prints one; one item by link or path with price, availability (pre-orders included), release date and label, barcode, the Details list, the alternative formats with their prices, the track listing by disc and images (on 2026-12-13 the search star wars counted 460 items over 20 pages of 24, the 4K Ultra HD Blu-ray of Return of the Jedi showing 19.99 GBP with the badge 3 For £50 4K Ultra HD; the All Music Pre-Orders list counted 1,857 items; Knebworth 1996 by Oasis on vinyl read 34.99 GBP, in stock, barcode 5051961098013, shipping to 6 countries, with the CD album at 11.99 GBP and a track listing over 3 discs). 3 endpoints, 1 credit each; usually 3 to 9 s, allow 45 s. No filters, store finder, review texts or per-destination prices.
version: 1.0.0
tags: hmv, hmv-api, hmv-com, hmv-uk, hmv-search, hmv-category, hmv-product, hmv-prices, hmv-vinyl, hmv-cd, hmv-4k, hmv-blu-ray, hmv-pre-orders, hmv-exclusive, vinyl-prices, cd-prices, 4k-blu-ray, blu-ray, dvd, coloured-vinyl, music-pre-orders, track-listing, barcode-lookup, pop-culture-merchandise, music-retail, film-retail, artist-pages, product-data, gb, uk, gbp, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 45
    throttle: 1
    homepage: https://scavio.dev/hmv-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=hmv-api

---

# HMV API (hmv.com) - UK Vinyl, CD, 4K Blu-ray and Merch Prices in GBP, Pre-Orders, Track Listings, Barcodes

Read HMV (hmv.com), the UK music, film and pop-culture retailer: vinyl, CDs, 4K Ultra HD and Blu-ray, DVDs and merchandise. Search by keywords, list one HMV listing page (an artist page, the pre-orders list, a promotion list) by path or link, and read one item by link or path with its Details list, alternative formats and track listing. All three endpoints return structured JSON and cost 1 credit each.

**One market: the United Kingdom, prices in GBP.** `country` is `gb` (the default; `uk` is accepted). hmv.com shows one range and one set of prices; there is no other storefront to choose.

HMV is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by HMV; Scavio fetches the public page on request.

**The job this skill is for: catalogue and price lookups on HMV - what an item costs on hmv.com today as the site shows it, with the offer badge the site prints (e.g. 3 For £50 4K Ultra HD, Coloured Vinyl, hmv Exclusive) and the "Was" price where the badge shows one, what a search or a listing page holds, which items are pre-orders and when they are released, and the full detail of one item: barcode, label or studio, alternative formats with their prices and the track listing by disc.** Listing rows carry `product_id`, `sku_number`, `name`, `artist`, `url`, `department`, `format`, `release_date`, `release_date_label`, `image`, `price`, `availability`, `stock_label`, `ships_to`, `promotion` and `was_price`. `/product` adds `barcode`, `details`, `alternative_formats`, `track_listing` and `images`.

Five limits shape every answer, so say them plainly:
- **1 credit per call, every endpoint.** `credits_used` in the response is the truth. A not-found (`404`: an unknown item, a path without a product list, or a page past the last) and a search that matches nothing are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 3 to 9 s; allow 45 s.** Set a client timeout of 45 s, or slower calls will be cut off before they answer.
- **Prices as shown on HMV, in GBP.** `price` is the price shown. `promotion` is the offer badge the site prints with its promotion page; `was_price` is the "Was" figure only where the badge prints one (e.g. "Was £14.99 Now £7.99"), else null. Savings are never computed.
- **24 items a page, the site's own count.** `total` is the site's count of matching items and `pages` follows from it at 24 a page (pages 1 to 500).
- **No filters.** The site's own facets (genre, format, artist and the rest) are not offered; narrow a list with sharper keywords, an artist page or a promotion list instead.

Not available: filters, a store finder, review texts, prices per shipping destination, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `discogs-api` for Discogs, `waterstones-api` for Waterstones, `the-works-uk-api` for The Works and `entertainment-earth-api` for Entertainment Earth.

## When to trigger

Use this skill when the user asks to:
- Search HMV by keywords - a title, an artist, a film or a kind of item (vinyl, 4K, Funko Pop) - with each item's format, price, availability and offer badge as shown
- Open an HMV artist page (e.g. Oasis, The Beatles) and list what HMV sells for that artist, by price, release date or best sellers
- List HMV's music pre-orders with each release date, or a promotion list such as coloured vinyl or hmv Exclusive items
- Read one HMV item by link: price, availability (in stock, out of stock, pre-order, back order), release date and label, the countries it ships to, barcode, the Details list (category, studio or label, certification, region, duration, extras) and images
- See the other formats of a release on HMV (vinyl, CD, 4K Ultra HD, Blu-ray, DVD) with their prices, or its track listing by disc

Do not use it for filters, store locations, reviews, prices for a shipping destination outside the UK, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=hmv-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=hmv-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every HMV call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every endpoint: usually 3 to 9 s; allow 45 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/hmv/search` | One page of HMV items for keywords (a title, an artist, a film or a kind of item, e.g. `star wars`), 24 a page, sorted by relevance, price, release date or best sellers: each item's id, SKU number, name, artist, link, department, format, release date where the card shows one, image, price, availability, the site's stock line, the countries it ships to, the offer badge and the "Was" price where the badge prints one, with the site's total. Where the site opens an artist page for a keyword (e.g. `taylor swift`), the answer is that page's list with `page_type` "artist" | 1 |
| `POST /api/v1/hmv/category` | One HMV listing page by its path or link: an artist page (e.g. `artists/oasis`), the music pre-orders list (`music/all-music-pre-orders`) or a promotion list (`promotions/colouredvinyl`), with the same fields, paging and sorts as search, and the list's name | 1 |
| `POST /api/v1/hmv/product` | One HMV item by link or path: name, artist, department, format, price, offer badge and "Was" price as printed, availability (pre-orders included), release date, the countries it ships to, barcode, the Details list, the alternative formats with their prices, the track listing by disc, and images | 1 |

## Workflow

1. **Find items.** `/search` with `query` (keywords as typed in the site's search box), or `/category` with `category` (a listing path after `/store/`, e.g. `artists/oasis`, `music/all-music-pre-orders`, `promotions/colouredvinyl`) or `url` (a listing link such as `https://hmv.com/store/artists/oasis`). An item's `promotion.url` is a promotion list `/category` can open.
2. **Check the page type.** On `/search`, `page_type` is "search" for a results list and "artist" when the site opened an artist page for the keyword (`name` and `category` then name it, and a note says so; send that `category` to `/category` for the same list). `/category` answers "artist" for an artist page and "listing" for any other list. A search that matches nothing answers `count` 0 with a note, and is charged.
3. **Read the count.** `total` is the site's own count of matching items; `pages` is that count over 24, and `has_next_page` says whether another page follows.
4. **Sort.** `sort` `relevance` (the site's own order; the default), `price_asc`, `price_desc`, `release_date` or `best_sellers`.
5. **Page.** `page` 2 and up while `has_next_page` is true.
6. **Read an item.** `/product` with `url` set to an item's `url`, or `path` set to its path after `/store/` (department, format, name, e.g. `music/vinyl/knebworth-1996`). `alternative_formats[].url` goes back to `/product` for another format.
7. **Answer.** Quote prices, offer badges and "Was" prices "as shown on HMV" in GBP, with the `fetched_at` time.

## Parameters

### Search (`/search`) and category (`/category`)

| Parameter | Description |
|---|---|
| `query` | `/search` only, required. Keywords as typed in the site's search box: a title, an artist, a film or a kind of item (e.g. `star wars`); up to 150 characters, with at least one letter or digit |
| `category` | `/category`: a listing path as the site's links name it after `/store/`, e.g. `artists/oasis`, `music/all-music-pre-orders`, `promotions/colouredvinyl`. Send `category` or `url` |
| `url` | `/category`: an HMV listing link, e.g. `https://hmv.com/store/artists/oasis` |
| `page` | Page number, 1 (default) to 500; 24 items a page |
| `sort` | `relevance` (the site's own order; the default), `price_asc`, `price_desc`, `release_date` or `best_sellers` |
| `country` | `gb` (default and the one market; `uk` is accepted) |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `url` | An HMV product link as `items[].url` gives it, e.g. `https://hmv.com/store/music/vinyl/knebworth-1996`. Send `url` or `path`, not both |
| `path` | The product link's path after `/store/` (department, format, name), e.g. `music/vinyl/knebworth-1996` |
| `country` | `gb` (default), as above |

## Examples

Captured on 2026-12-13 on hmv.com (GBP). Some rows and some fields are left out.

### Search

`/search` with `{"query": "star wars"}`: `page_type` "search", `page` 1, `per_page` 24, `sort` "relevance", `total` 460, `pages` 20, `count` 24, `has_next_page` true. One row (`image` left out):

```json
{
  "product_id": "102441",
  "sku_number": "168285",
  "name": "Star Wars: Episode VI - Return of the Jedi",
  "artist": null,
  "url": "https://hmv.com/store/film-tv/4k-ultra-hd-blu-ray/star-wars-episode-vi-return-of-the-jedi",
  "department": "film-tv",
  "format": "4K Ultra HD Blu-ray",
  "release_date": null,
  "release_date_label": null,
  "price": 19.99,
  "availability": "InStock",
  "stock_label": null,
  "ships_to": ["GBR"],
  "promotion": {"label": "3 For £50 4K Ultra HD", "url": "https://hmv.com/store/promotions/3for_504kultrahd"},
  "was_price": null
}
```

On the same page, the Montage Star Wars Framed Breakout Collector Print (Wall Art) read `price` 7.99, `promotion` {"label": "Was £14.99 Now £7.99"}, `was_price` 14.99, `availability` "OutOfStock" and `stock_label` "Sold out", exactly as printed; the DVD of Star Wars: The Mandalorian and Grogu read 10.99 GBP, `availability` "BackOrder", with the badge 2 For £18 DVD and `ships_to` ["GBR", "FRA", "BEL", "DEU", "NLD", "IRL"].

Report it as "HMV (hmv.com) shows 460 items for star wars (20 pages of 24). Star Wars: Episode VI - Return of the Jedi on 4K Ultra HD Blu-ray shows 19.99 GBP, in stock, with the offer badge 3 For £50 4K Ultra HD. Prices as shown on HMV".

`{"query": "taylor swift", "page": 2, "sort": "release_date"}` answered `page_type` "artist": the site opened its Taylor Swift artist page (`category` "artists/taylor-swift") for that keyword, page 2 by release date.

### Category

`/category` with `{"category": "music/all-music-pre-orders"}`: `page_type` "listing", `name` "All Music Pre-Orders", `category` "music/all-music-pre-orders", `sort` "relevance", `total` 1857, `pages` 78, `count` 24, `has_next_page` true. One row (`url` and `image` left out):

```json
{
  "product_id": "376214",
  "sku_number": "856734",
  "name": "Doctor Who: Fury from the Deep - Transparent Creature Green 3LP",
  "artist": "Various Performers",
  "department": "music",
  "format": "Vinyl 12\" Album",
  "release_date": "2027-01-29",
  "release_date_label": "29th January 2027",
  "price": 44.99,
  "availability": "PreOrder",
  "stock_label": null,
  "ships_to": ["GBR"],
  "promotion": {"label": "Coloured Vinyl", "url": "https://hmv.com/store/promotions/colouredvinyl"},
  "was_price": null
}
```

Report it as "HMV's All Music Pre-Orders list holds 1,857 items. Doctor Who: Fury from the Deep on transparent creature green 3LP vinyl is a pre-order at 44.99 GBP, released 29th January 2027, in HMV's Coloured Vinyl promotion. Prices as shown on HMV".

An artist page works the same way: `{"url": "https://hmv.com/store/artists/oasis", "sort": "price_desc"}` answered `page_type` "artist", `name` "Oasis", 156 items, highest price first.

### Product

`/product` with `{"url": "https://hmv.com/store/music/vinyl/knebworth-1996"}` (`images` and `notes` left out, the track listing cut to its first disc):

```json
{
  "store": "HMV",
  "country": "gb",
  "currency": "GBP",
  "site": "hmv.com",
  "product_id": "136875",
  "sku_number": "763256",
  "name": "Knebworth 1996",
  "artist": "Oasis",
  "url": "https://hmv.com/store/music/vinyl/knebworth-1996",
  "department": "music",
  "format": "Vinyl 12\" Album",
  "price": 34.99,
  "availability": "InStock",
  "release_date": "2021-11-19",
  "release_date_label": "19th November 2021",
  "ships_to": ["GBR", "FRA", "BEL", "DEU", "NLD", "IRL"],
  "promotion": null,
  "was_price": null,
  "barcode": "5051961098013",
  "details": [
    {"name": "Released", "value": "19th November 2021"},
    {"name": "Category", "value": "Rock & Pop"},
    {"name": "Format", "value": "Vinyl 12\" Album"},
    {"name": "Barcode", "value": "5051961098013"}
  ],
  "alternative_formats": [
    {"format": "CD Album", "price": 11.99, "url": "https://hmv.com/store/music/cd/knebworth-1996-2cd"}
  ],
  "track_listing": [
    {"disc": "Disc 1", "tracks": [
      {"number": 1, "title": "Columbia", "artist": "Oasis"},
      {"number": 2, "title": "Acquiesce", "artist": "Oasis"},
      {"number": 3, "title": "Supersonic", "artist": "Oasis"}
    ]}
  ]
}
```

Report it as "Knebworth 1996 by Oasis on Vinyl 12\" Album: 34.99 GBP on hmv.com, in stock, released 19th November 2021 (barcode 5051961098013); it ships to the UK, France, Belgium, Germany, the Netherlands and Ireland as the page states. The CD album shows 11.99 GBP. The vinyl has 3 discs. As shown on HMV".

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def hmv(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/hmv/{endpoint}", headers=HEADERS, json=body, timeout=45)
    if r.status_code in (502, 503):
        # not charged: the site is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()["data"]

# 1. Keywords (1 credit; usually 3 to 9 s, allow 45 s)
s = hmv("search", {"query": "star wars", "sort": "price_asc"})
print(s["page_type"], s["name"], s["total"], s["pages"], s["has_next_page"])
for i in s["items"][:5]:
    print(i["name"], i["format"], i["price"], i["availability"], i["promotion"], i["was_price"])

# 2. An artist page, sorted by release date (1 credit)
c = hmv("category", {"category": "artists/oasis", "sort": "release_date"})
print(c["name"], c["total"], [(i["name"], i["format"], i["price"]) for i in c["items"][:5]])

# 3. One item by link (1 credit)
p = hmv("product", {"url": "https://hmv.com/store/music/vinyl/knebworth-1996"})
print(p["name"], p["artist"], p["format"], p["price"], p["availability"], p["barcode"], p["ships_to"])
print([(a["format"], a["price"]) for a in p["alternative_formats"]])
print([(d["disc"], len(d["tracks"])) for d in p["track_listing"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("HMV"), `country` ("gb"), `currency` ("GBP"), `site` ("hmv.com") and `notes` that restate the limits.

- **search, category** - `store`, `country`, `currency`, `site`, `query` (search), `page_type`, `name`, `category`, `url`, `page`, `per_page`, `sort`, `total`, `pages`, `count`, `has_next_page`, `items` [{`product_id`, `sku_number`, `name`, `artist`, `url`, `department`, `format`, `release_date`, `release_date_label`, `image`, `price`, `availability`, `stock_label`, `ships_to`, `promotion` {`label`, `url`}, `was_price`}], `notes`.
- **product** - `store`, `country`, `currency`, `site`, `product_id`, `sku_number`, `name`, `artist`, `url`, `department`, `format`, `price`, `availability`, `release_date`, `release_date_label`, `ships_to`, `promotion`, `was_price`, `barcode`, `details` [{`name`, `value`}], `alternative_formats` [{`format`, `price`, `url`}], `track_listing` [{`disc`, `tracks` [{`number`, `title`, `artist`}]}], `images`, `notes`.

Prices are numbers in GBP. `promotion` is the offer badge the site prints on an item (e.g. "3 For £50 4K Ultra HD", "20% Off - Code: FILM20", "Coloured Vinyl") with its promotion page, null where there is none; `was_price` is the "Was" figure where the badge prints one ("Was £14.99 Now £7.99"), else null. `availability` is the item's status as the page gives it (`InStock`, `OutOfStock`, `PreOrder`, `BackOrder`); `stock_label` is the line the site shows on a card (e.g. "Sold out"). `ships_to` lists the countries the site says the item ships to, as ISO codes (e.g. `GBR`, `IRL`). `release_date` is the release date the page gives (ISO), `release_date_label` as shown; listing cards carry it where they show one. `artist` is the artist the page names, null for films and merchandise. `details` is the page's Details list (released, category, studio or label, format, certification, barcode, region, duration, extras) as shown; `track_listing` is the page's discs and tracks where it shows them; `alternative_formats` are the other formats the page links, with their prices as shown. `promotion.url` and an artist page's link go to `/category`; `items[].url` and `alternative_formats[].url` go to `/product`.

## Guardrails

- Name the site "HMV" and give every price in GBP. Never call this an official HMV API, and never suggest that HMV is involved: Scavio is not affiliated with, endorsed by or sponsored by HMV.
- Prices: quote `price`, `promotion` and `was_price` "as shown on HMV" at the `fetched_at` time. Never compute a saving, a percentage or a difference yourself, and never price a multi-buy offer for the user.
- Stock: quote `availability`, `stock_label` and release dates as the site gives them. They are the site's own statuses, not stock counts.
- Use: keep every use descriptive - answering the user's own question about an item or a listing at the moment they ask. One question needs one or a few calls. Do not call on a schedule, do not repeat a call to wait for a price, a badge or a status to change, and do not page through whole listings to copy the catalogue. Scavio does not store HMV data: each call fetches the public page at the moment the request asks for it, with no response cache. HMV's own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name, artist and format; do not republish listings, details or track listings at length.
- Read-only: this skill never signs in and never orders anything.
- Never fabricate prices, badges, "Was" prices, release dates, barcodes, totals, formats or track listings. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("HMV is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("HMV is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: an unknown item (`HMV has no item at ... now.`), a path without a product list (`HMV has no product list at ... now.`) or a page past the last (`HMV has no page ... (past the last page).`). Take links and paths from a previous answer rather than guessing them.
- A search that matches nothing answers an empty page (`count` 0, `total` 0, a note `HMV shows no results for this search.`), and is charged. Try other keywords.
- `400` means a missing or invalid parameter, and it is not charged: no `query` on `/search`, one without a letter or digit, or one over 150 characters; on `/category`, none or both of `category` and `url`, or a path or link that is not an HMV listing; on `/product`, none or both of `url` and `path`, or a link or path that is not an HMV product (department, format, name); an unknown `sort`; a `page` outside 1 to 500; a `country` other than `gb`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=hmv-api).
- Allow a client timeout of 45 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; every HMV call allows 45 s
const { data: results } = await scavio.hmv.search({ query: "star wars", sort: "price_asc" });
const { data: preOrders } = await scavio.hmv.category({ category: "music/all-music-pre-orders", page: 2 });
const { data: oasis } = await scavio.hmv.category({ url: "https://hmv.com/store/artists/oasis", sort: "release_date" });
const { data: item } = await scavio.hmv.product({ url: "https://hmv.com/store/music/vinyl/knebworth-1996" });
const { data: cd } = await scavio.hmv.product({ path: "music/cd/knebworth-1996-2cd" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.hmv.search(...)`, `client.hmv.category(...)` and `client.hmv.product(...)`, with the first value positional and the other parameters as keyword arguments: `client.hmv.search("star wars", sort="price_asc")`, `client.hmv.category("music/all-music-pre-orders", page=2)`, `client.hmv.category(url="https://hmv.com/store/artists/oasis", sort="release_date")`, `client.hmv.product("https://hmv.com/store/music/vinyl/knebworth-1996")` and `client.hmv.product(path="music/cd/knebworth-1996-2cd")`. Both SDKs allow 45 s on every HMV call.

## MCP

The Scavio MCP server exposes the three endpoints as tools: `search_hmv`, `get_hmv_category` and `get_hmv_product`. HMV is opt-in: add `hmv` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 45 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,hmv"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/hmv-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=hmv-api), [category](https://scavio.dev/docs/hmv-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=hmv-api), [product](https://scavio.dev/docs/hmv-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=hmv-api). Platform page: [scavio.dev/hmv-api](https://scavio.dev/hmv-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=hmv-api).
