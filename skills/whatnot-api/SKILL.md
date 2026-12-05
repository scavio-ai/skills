---
name: whatnot-api
description: Whatnot API for Whatnot (whatnot.com, the live-shopping marketplace where sellers run live auction shows and also list buy-it-now items) - what is listed and on air on Whatnot, as shown by Whatnot to a visitor without an account - each listing's price in the seller's own currency (the starting price of an auction, the buy-it-now price), condition and attributes and the show it is sold in, live and upcoming shows with viewers, categories and tags, a show's shop with its flash sales and giveaways, and sellers' public ratings, reviews, followers and items sold (on 2026-12-05 the search "charizard" counted 16,749 buy-it-now and 511 live-auction listings; the Pokemon Cards category had 435 live and 88,691 upcoming shows; the business seller clovrcards showed rating 5 from 31,690 reviews and 126,054 items sold) with listing search by keyword with format, price, condition, category, ship-from and Premier Shop filters and 4 sorts, as a visitor in the US, UK, Canada, Germany, Australia, France, the Netherlands or Austria; one listing; show search, live or upcoming; one category's shows; one show with its shop; the category list; a seller's profile, shop and reviews; seller search. 10 endpoints, 1 credit each; search and listing outside the US 2. First page of every list only. No sold prices, no live bids, no buyer names.
version: 1.0.0
tags: whatnot, whatnot-com, whatnot-api, whatnot-live-shopping, whatnot-shows, whatnot-live-shows, whatnot-listings, whatnot-search, whatnot-sellers, whatnot-seller-reviews, whatnot-categories, whatnot-auctions, whatnot-buy-it-now, live-shopping, live-auctions, live-commerce, trading-cards, pokemon-cards, sports-cards, sneakers, collectibles, seller-ratings, seller-reviews, marketplace, usd, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/whatnot-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=whatnot-api
---

# Whatnot API - Live Shopping Shows, Listings, Sellers, Reviews

Read Whatnot (whatnot.com, the live-shopping marketplace): listing search, one listing, show search, one category's shows, one show with its shop, the category list, a seller's profile, a seller's shop, a seller's reviews and seller search. All 10 endpoints return structured JSON and cost 1 credit each; search and listing read as a visitor outside the US cost 2.

**The job this skill is for: what is listed and on air on Whatnot, and who sells it, as shown by Whatnot.** Every listing row carries `id`, `title`, `subtitle` (such as size and condition), `format` (`buy_it_now`, `auction` or `giveaway`), `price` {`amount`, `currency`}, `price_type`, `status`, `quantity`, `show_id` (the show the item is sold in, when it is) and the seller. `/listing` adds the seller's description, condition and attributes (size, grading service, grade), whether the seller accepts offers, the shows an item is scheduled in, Whatnot's conversion for the visitor's market and more listings from the seller. Show rows carry `status` (live or upcoming), `start_time`, `viewers`, `watchlist_count`, categories and tags.

Six limits shape every answer, so say them plainly:
- **Values are as shown by Whatnot.** Each price is the amount in the listing's own currency (the seller's), as Whatnot shows it: for an auction it is the starting price, for buy it now the buy-it-now price. Ratings, review counts, followers, items sold and viewer counts are Whatnot's own figures. Scavio computes no price, value or saving. Report them as "as shown by Whatnot", with the `fetched_at` time.
- **No sold prices, no live bids.** Whatnot shows a visitor without an account no sold prices, no last sale and no price history, so none is returned. The current bid, bid count, timer and winner of a live auction are shown only to signed-in viewers inside the live show, so they are not returned either: an auction row carries its starting price only. Never present a starting price as what an item sold for.
- **First page only.** Whatnot loads more results by scrolling, with no page parameter, so every list is its first page: 24 listings, shows, reviews or sellers, 20 items of a seller's shop. `has_more` says when there are more; narrow with filters, sorts or price bands to reach other listings. Totals are Whatnot's own counts; for very broad listing searches Whatnot's counts stop at 600,000 and `total_note` says so.
- **Markets change the visitor, not the listings' currency.** `country` on `/search` and `/listing` reads Whatnot as a visitor in the US (default, 1 credit), the UK (`gb`), Canada, Germany, Australia, France, the Netherlands or Austria (2 credits). With the default best-match sort Whatnot ranks that market's local sellers first; with an explicit sort the rows come from all sellers, many in US dollars. Each item keeps its seller's currency; `/listing` adds `localized_price`, Whatnot's labelled conversion for the visitor's market. Price filters and price sorts compare each listing's own amount in its own currency, with no conversion. The other endpoints are read as a US visitor.
- **Shows: live first, then upcoming.** `/shows` returns live shows, upcoming shows or both, with Whatnot's live and upcoming totals. `/category-shows` lists a category's shows as its page does: live shows first; when fewer than a page are live, Whatnot fills the page with upcoming shows, and each row carries its status. A show's shop is the first items as the page loads them, with its flash sales and giveaways as listed. Breaks are a Whatnot show format and giveaways are listings Whatnot labels so: report both only as listed, with no comment.
- **Sellers by username only, never buyers.** Sellers are returned by their public Whatnot username with Whatnot's rating, review count, followers, items sold, average ship days, Premier Shop and verified flags and badges. Display name and bio only for accounts Whatnot itself marks as business sellers (`business_seller` true). Reviews carry the ratings, text, seller response and date, never the reviewer. Seller search returns only accounts with sales (an account without sales is a buyer). No bidder, buyer, viewer or chat names, no avatars, no pickup addresses.

Not available: sold prices, last sale and price history (not shown to visitors), live bids, timers and winners (signed-in viewers only), shipping cost (Whatnot prices it for a buyer address), a seller's show schedule, and any page past the first.

Whatnot's Seller API covers a seller's own data, uses a per-seller token and is not accepting new applicants. This skill reads the public pages on request instead, with no account.

See also: `tcgplayer-api` for trading card prices on TCGplayer; `ebay-product-data` for eBay listings; `tiktok-shop-api` for TikTok Shop; `mercari-api`, `poshmark-api` and `depop-api` for other marketplaces of independent sellers.

## When to trigger

Use this skill when the user asks to:
- Search Whatnot listings by keyword, buy it now or auction, with a price range, condition, category, ship-from country or Premier Shop filter, sorted by best match, price or newest
- Read a Whatnot listing's price, format, condition, attributes, description, the show it is sold in and the seller, as shown by Whatnot
- See a listing as a visitor in the UK, Canada, Germany, Australia, France, the Netherlands or Austria, with Whatnot's own conversion
- Find Whatnot live shows or upcoming shows for a keyword or a category, with viewers, start times, tags and show formats
- List the shows of one Whatnot category (Pokemon Cards, Sneakers, Sports Cards and more), live first
- Open one show: its title, status, start time, viewers, tags, the seller's language and the show's shop with flash sales and giveaways
- Browse Whatnot's categories and subcategories with their show counts
- Look up a Whatnot seller's rating, reviews, followers, items sold, average ship days and badges, their shop or their latest reviews
- Find Whatnot sellers by part of a username

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=whatnot-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=whatnot-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Whatnot call costs 1 credit (search and listing outside the US 2), so 50 credits cover 50 US searches or seller lookups.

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
| `POST /api/v1/whatnot/search` | Listings for keywords, buy it now and auction, 4 sorts, format / price / condition / category / ship-from / Premier Shop filters, facets; first 24 | 1 (2 outside the US) |
| `POST /api/v1/whatnot/listing` | One listing by id, listing number or link: price, format, condition, attributes, description, offers, scheduled shows, seller, more from the seller | 1 (2 outside the US) |
| `POST /api/v1/whatnot/shows` | Live and / or upcoming shows for keywords, category filter, 3 sorts, live and upcoming totals, facets; first 24 | 1 |
| `POST /api/v1/whatnot/category-shows` | One category's shows as its page lists them: live first, then upcoming; the category and its parent | 1 |
| `POST /api/v1/whatnot/show` | One show: title, status, start time, viewers, tags, seller, the show's shop with flash sales and giveaways, the seller's show notes | 1 |
| `POST /api/v1/whatnot/categories` | Whatnot's top-level categories with viewers, show counts and subcategories | 1 |
| `POST /api/v1/whatnot/seller` | A seller profile: rating, review count, followers, items sold, average ship days, flags, badges, live now | 1 |
| `POST /api/v1/whatnot/seller-shop` | The listings in a seller's shop with facets; first 20 | 1 |
| `POST /api/v1/whatnot/seller-reviews` | A seller's latest reviews: rating, sub-ratings, text, seller response, date; first 24 | 1 |
| `POST /api/v1/whatnot/seller-search` | Sellers whose username matches a query (accounts with sales only); first 24 | 1 |

## Workflow

1. **Find listings.** `/search` with `query`. Each row carries `id` (the input of `/listing`), `show_id` (the input of `/show`) and `seller.username` (the input of the seller endpoints).
2. **Narrow.** `facets` gives `categories[].value`, `attributes.Condition` and `ship_from[].value`; send them back as `category`, `condition` and `ship_from`, or set `buying_format`, `price_min` / `price_max` or `premier_shop`. Each filter or sort returns its own first page.
3. **Read one listing.** `/listing` with `id`; add `country` to see it as a visitor in another market (2 credits).
4. **Shows.** `/categories` for `name` (the input of `/category-shows`) and `tag_id` (the `category` input of `/shows`); `/shows` with `query` and `status` `live` or `upcoming`; `/show` with a show `id` for the show's shop.
5. **Sellers.** `/seller` with `username` for the profile, `/seller-shop` for the listings, `/seller-reviews` for the latest reviews; `/seller-search` to find a seller by part of a username.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search, shows (required) | Keywords as typed in the Whatnot search box, 1-200 characters, e.g. `charizard` |
| `query` | seller-search (required) | Part of a seller username, 1-100 characters, e.g. `sneakers` |
| `country` | search, listing | Visitor market: `us` (default, 1 credit), `gb`, `ca`, `de`, `au`, `fr`, `nl`, `at` (2 credits). Other endpoints are read as a US visitor and refuse another market |
| `sort` | search | `relevance` (Whatnot's Best Match, default), `price_asc`, `price_desc`, `newest` (Newly Listed) |
| `buying_format` | search | `buy_it_now` or `auction` (items sold by live auction in a show) |
| `price_min`, `price_max` | search | Price bounds in whole units (decimals allowed), 0-10,000,000, compared with each listing's own amount in its own currency |
| `condition` | search | Conditions as Whatnot writes them (`facets.attributes.Condition`, e.g. `New`, `Used`, `Graded`, `Near Mint`), up to 10 |
| `category` | search | Category values from `facets.categories[].value` (e.g. `pokemon_cards`, `sneakers`), up to 10 |
| `ship_from` | search | Two-letter countries the seller ships from (`facets.ship_from[].value`, e.g. `US`, `GB`), up to 10 |
| `premier_shop` | search | `true`: only Premier Shop sellers (Whatnot's own seller programme) |
| `id` | listing (send `id` or `url`) | A listing id (`items[].id`, e.g. `TGlzdGluZ05vZGU6MjY1NDkzNTI5MQ==`) or its listing number (`listing_number`) |
| `url` | listing | A whatnot.com/listing/<id> link, instead of `id` |
| `status` | shows | `live` (on air now) or `upcoming` (scheduled). Default: both |
| `sort` | shows | `recommended` (default), `viewers_desc`, `viewers_asc` |
| `category` | shows | Category tag ids (`categories[].tag_id`, `subcategories[].tag_id` or `facets.categories[].tag_id`, e.g. `907` Pokemon Cards), up to 10 |
| `category` | category-shows (required) | A category name (`categories[].name`, e.g. `pokemon_cards`, `sneakers_streetwear`, `sports_cards`) or a whatnot.com/tag/<name> link |
| `id` | show (send `id` or `url`) | A show id (`shows[].id`, a UUID such as `21a2274f-7e60-4982-abb0-f808b6aa220f`) |
| `url` | show | A whatnot.com/live/<id> link, instead of `id` |
| `username` | seller, seller-shop, seller-reviews (send `username` or `url`) | A seller username (`seller.username`, e.g. `clovrcards`) |
| `url` | seller, seller-shop, seller-reviews | A whatnot.com/user/<username> link, instead of `username` |

`/categories` takes no parameters.

## Examples

### Search

`/search` with `{"query": "charizard", "buying_format": "auction", "sort": "price_desc"}`: `total` 511 live-auction listings (the format facet shows 16,749 buy-it-now listings for the same query), `count` 24, `has_more` true. One row, abridged, as shown by Whatnot:

```json
{
  "id": "TGlzdGluZ05vZGU6MjY4NTU0MzQwNQ==",
  "title": "Charizard Legendary collection",
  "subtitle": "Near Mint",
  "format": "auction",
  "price": { "amount": 12000, "currency": "USD" },
  "price_type": "starting_price",
  "status": "active",
  "quantity": 1,
  "show_id": "a6c6e54f-c2ed-4329-b609-49925b372fc8",
  "is_live": false
}
```

USD 12,000 is the price bidding starts at, not a sale price. On the same page a graded card is priced in JPY: each row keeps its seller's currency, and `price_desc` compares the amounts as they are, without conversion.

### Listing

`/listing` with `{"id": "TGlzdGluZ05vZGU6MjY5MjIwMDYwNg=="}`. Abridged, as shown by Whatnot:

```json
{
  "listing_number": "2692200606",
  "title": "(D4) Size 14m - Jordan 1 Low Travis Reverse Mocha",
  "subtitle": "14M ∙ Used",
  "description": "Used / Has OG everything except cream laces",
  "status": "active",
  "format": "buy_it_now",
  "price": { "amount": 949, "currency": "USD" },
  "price_type": "buy_it_now_price",
  "localized_price": null,
  "discounted_price": null,
  "market": "us",
  "market_currency": "USD",
  "quantity": 1,
  "created_at": "2026-11-30T19:12:09.000Z",
  "condition": "Used",
  "attributes": [{ "label": "Size", "value": "14M" }, { "label": "Condition", "value": "Used" }],
  "accepts_offers": true,
  "auction": null,
  "shows": [],
  "allows_right_of_withdrawal": false
}
```

The answer also carries the seller block (username, rating 4.8 from 7,918 reviews, 16,260 items sold, ship-from country US) and `more_from_seller`, 10 other listings of the seller.

### Shows, categories, the show page and sellers

`/shows` with `{"query": "jordan", "status": "upcoming"}`: `live_total` 127 and `upcoming_total` 4,970, 24 upcoming shows on the first page, each with its start time, watchlist count, categories and tags; `facets.show_formats` as Whatnot names them: Auction 2,895, Singles 1,265, Buy It Now 674, Breaks 100, Surprise Sets 36. `/categories`: 24 top-level categories, such as Trading Card Games (`tag_id` 899, 30,349 shows, 21,463 viewers when read) with Pokemon Cards (`tag_id` 907) among its subcategories. `/category-shows` with `{"category": "pokemon_cards"}`: category Pokemon Cards under Trading Card Games, `live_total` 435, `upcoming_total` 88,691, 24 live shows on the first page with their viewers, and a section "Shop Direct from Japan" (638 shows). `/show` with `{"id": "21a2274f-7e60-4982-abb0-f808b6aa220f"}`: a live Pokemon Cards show by the business seller clovrcards with 111 viewers, `seller_language` en, ship-from US; `shop.total` 404 items with the first 24 returned, 6 flash sales (each with `original_price`, `sale_price` and `ends_at`, such as USD 69 to USD 60) and no giveaways listed; `not_available` says why bids and winners are absent.

`/seller` with `{"username": "clovrcards"}`:

```json
{
  "username": "clovrcards",
  "rating": 5,
  "review_count": 31690,
  "followers": 236269,
  "following": 286,
  "sold_count": 126054,
  "average_ship_days": 1,
  "verified": false,
  "premier_shop": true,
  "badges": [],
  "is_live": true,
  "business_seller": true,
  "display_name": "Clovr Cards",
  "can_go_live": true
}
```

`business_seller` true is Whatnot's own flag, so `display_name` and `bio` are returned (abridged here). `/seller-shop` with the same username: `total` 32 listings, the first 20 returned, all buy it now, with facets (Pokemon Cards; price range USD 35 to 48,000). `/seller-reviews`: `total` 31,690 reviews, the latest 24, each with `rating`, `overall`, `shipping`, `packaging`, `accuracy`, `text`, `seller_response` and `reviewed_at`, never the reviewer. `/seller-search` with `{"query": "sneakers"}`: 23 sellers with their followers, items sold, rating and review count; `accounts_left_out` 1 (an account without sales).

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def whatnot(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/whatnot/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search buy-it-now listings, cheapest first (1 credit)
row = whatnot("search", {"query": "charizard", "buying_format": "buy_it_now", "sort": "price_asc"})["data"]["items"][0]

# 2. Read the listing (1 credit)
l = whatnot("listing", {"id": row["id"]})["data"]
print(l["title"], l["format"], l["price"], l["condition"], l["seller"]["username"])

# 3. The seller's latest reviews (1 credit)
rv = whatnot("seller-reviews", {"username": l["seller"]["username"]})["data"]
print(rv["total"], [r["rating"] for r in rv["reviews"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every `data` carries `store` "whatnot" and `language`; lists carry `paging` (first page only).

- **listing row** (search, seller-shop, more_from_seller) - `id`, `url`, `title`, `subtitle`, `format` (`buy_it_now`, `auction`, `giveaway`), `price` {`amount`, `currency`} (whole units of the listing's own currency, as shown), `price_type` (`starting_price` for an auction, `buy_it_now_price`), `status`, `quantity`, `image_url`, `show_id`, `is_live`, `flash_sale` {`original_price`, `sale_price`, `ends_at`} when the seller runs one, `seller` {`username`, `url`, `rating`, `review_count`, `premier_shop`, `badges`, `is_live`} (search only).
- **search** - `market`, `market_currency`, `query`, `sort`, `filters`, `page_size` (24), `count`, `total` (Whatnot's format counts), `total_note` (counts capped at 600,000), `has_more`, `items[]`, `facets` {`categories[]` {`value`, `label`, `count`, `children`}, `formats`, `seller_ratings`, `premier_shop`, `ship_from`, `price_range` {`min`, `max`}, `attributes` (Condition, Size, Brand, Grade and more, as Whatnot lists them for the query)}.
- **listing** - `listing_number`, `id`, `url`, `title`, `subtitle`, `description` (the seller's text), `status`, `format`, `price`, `price_type`, `localized_price` {`amount`, `currency`, `market`, `note`} (Whatnot's conversion for the visitor's market, when the listing is in another currency), `discounted_price`, `market`, `market_currency`, `quantity`, `created_at`, `condition`, `attributes[]` {`label`, `value`}, `images`, `video_count`, `accepts_offers`, `auction` {`starting_price`, `scheduled_shows[]` {`id`, `title`, `status`, `start_time`, `viewers`, `watchlist_count`, `categories`}, `note`} for auction items, `shows` (buy-it-now items sold in a show), `product` {`id`, `variant_count`}, `allows_right_of_withdrawal`, `seller`, `more_from_seller[]`.
- **seller** (seller; the `seller` block of listing, seller-shop and seller-reviews) - `username`, `url`, `rating`, `review_count`, and where the page carries them `followers`, `following`, `sold_count`, `average_ship_days`, `verified`, `premier_shop`, `badges[]` {`label`, `title`}, `ship_from_country`, `is_live`, `on_vacation`, `business_seller`, `display_name` and `bio` (business sellers only); `/seller` adds `can_go_live`.
- **show row** (shows, category-shows) - `id`, `url`, `title`, `status` (live, upcoming), `start_time`, `viewers`, `watchlist_count`, `categories[]` {`label`, `name`}, `tags`, `thumbnail_url`, `seller` {`username`, `url`, `premier_shop`, `badges`}.
- **shows** - `query`, `status`, `category`, `sort`, `page_size` (24), `count`, `live_total`, `upcoming_total`, `has_more`, `shows[]`, `facets` {`categories[]` {`value`, `label`, `count`, `tag_id`, `children`}, `status`, `show_formats` (auction, breaks, buy_it_now, singles, mystery_bags), `languages`, `ship_from`}.
- **category-shows** - `category` {`name`, `label`, `tag_id`, `parent` {`name`, `label`}}, `live_total`, `upcoming_total`, `count`, `live_count`, `upcoming_count`, `order`, `has_more`, `shows[]`, `sections[]` {`title`, `total`, `count`, `shows`}, `facets`.
- **show** - `id`, `url`, `title`, `status`, `start_time`, `viewers`, `categories`, `tags`, `seller_language`, `ship_from_country`, `pinned_item_id`, `thumbnail_url`, `seller` {`username`, `url`, `rating`, `followers`, `sold_count`, `verified`, `premier_shop`, `badges`}, `shop` {`total`, `count`, `items[]`, `flash_sales[]`, `giveaways[]`}, `notes[]` {`text`, `updated_at`} (the seller's own free text), `not_available`.
- **categories** - `count`, `categories[]` {`name`, `label`, `tag_id`, `viewers`, `url`, `show_count`, `subcategories[]` {`tag_id`, `label`, `show_count`}}, `note`.
- **seller-shop** - `username`, `seller`, `page_size` (20), `count`, `total`, `has_more`, `items[]`, `facets`.
- **seller-reviews** - `username`, `seller`, `page_size` (24), `count`, `total`, `has_more`, `reviews[]` {`rating`, `overall`, `shipping`, `packaging`, `accuracy` (1-5 as given), `text`, `seller_response`, `reviewed_at`}.
- **seller-search** - `query`, `page_size` (24), `count`, `accounts_left_out`, `has_more`, `sellers[]` {`username`, `url`, `followers`, `sold_count`, `rating`, `review_count`, `is_live`, `badges`}, `note`.

Dates are ISO timestamps as Whatnot gives them.

## Guardrails

- Name it "Whatnot (whatnot.com, the live-shopping marketplace)" on first mention, and give every price with its currency.
- Prices: prices, counts, ratings and viewers are "as shown by Whatnot" at the `fetched_at` time. Call an auction's price its starting price. A `localized_price` is Whatnot's own conversion for the visitor's market: say so. If you convert a currency yourself, say so, with the rate and its date.
- Sold and bids: never give a sold price, a last sale, a current bid or a winner: Whatnot does not show them to visitors, and this skill does not return them. Do not infer them from starting prices or flash sales.
- Lists: say that every list is the first page only, and quote totals as Whatnot's counts.
- Breaks and giveaways: report them only as Whatnot lists them (a show format, a labelled listing), with no comment, recommendation or promotion.
- People: refer to sellers by username only, and to a display name only when `business_seller` is true. No buyer, bidder, viewer or reviewer is ever returned; never try to identify one. Do not look for a seller's contact details, including any a seller writes into show notes.
- Use: keep every use descriptive - answering the user's question about a listing, a show, a category or a seller at the moment they ask. Do not use this skill to republish or resell Whatnot content, and do not store the answers to build a collection of listings or sellers.
- Links and content: refer to listings and shows by title and id; do not republish sellers' photos, descriptions or show notes.
- Terms: Scavio does not store Whatnot data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Whatnot's terms of service cover how its site may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, ratings, review counts, viewer counts, usernames or ids. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: no `query` on search, shows or seller-search; both `id` and `url`, or neither, on listing and show; both `username` and `url`, or neither; a listing id, show id (not a UUID), username or category name in the wrong form; a link that is not a whatnot.com listing, live, user or tag link; `price_min` above `price_max`; more than 10 values in a list filter; a `ship_from` that is not a two-letter code; a `country` not in the list, or any `country` other than `us` on shows, category-shows, show, categories or the seller endpoints; a `sort`, `status` or `buying_format` not in the lists.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown listing, show, category or username.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=whatnot-api).
- `502` and `503` mean Whatnot data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- A search with no match returns an empty list, not an error.
- Calls usually answer in 2-10 seconds; a show page takes about 9-12 seconds. Allow a client timeout of at least 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.whatnot.search({ query: "charizard", buying_format: "auction" });
const { data: shows } = await scavio.whatnot.categoryShows({ category: "pokemon_cards" });
const { data: seller } = await scavio.whatnot.seller({ username: "clovrcards" });
const { data: reviews } = await scavio.whatnot.sellerReviews({ username: "clovrcards" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.whatnot.search(...)`, `listing`, `shows`, `category_shows`, `show`, `categories`, `seller`, `seller_shop`, `seller_reviews` and `seller_search`, with the same parameter names as keyword arguments (in JavaScript, `categoryShows`, `sellerShop`, `sellerReviews` and `sellerSearch`).

## MCP

The Scavio MCP server exposes all 10 endpoints as tools: `search_whatnot`, `get_whatnot_listing`, `search_whatnot_shows`, `get_whatnot_category_shows`, `get_whatnot_show`, `get_whatnot_categories`, `get_whatnot_seller`, `get_whatnot_seller_shop`, `get_whatnot_seller_reviews` and `search_whatnot_sellers`. Whatnot is opt-in: add `whatnot` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,whatnot"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/whatnot-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=whatnot-api), [listing](https://scavio.dev/docs/whatnot-listing?utm_source=agent-skills&utm_medium=skill&utm_campaign=whatnot-api), [shows](https://scavio.dev/docs/whatnot-shows?utm_source=agent-skills&utm_medium=skill&utm_campaign=whatnot-api), [category shows](https://scavio.dev/docs/whatnot-category-shows?utm_source=agent-skills&utm_medium=skill&utm_campaign=whatnot-api), [show](https://scavio.dev/docs/whatnot-show?utm_source=agent-skills&utm_medium=skill&utm_campaign=whatnot-api), [categories](https://scavio.dev/docs/whatnot-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=whatnot-api), [seller](https://scavio.dev/docs/whatnot-seller?utm_source=agent-skills&utm_medium=skill&utm_campaign=whatnot-api), [seller shop](https://scavio.dev/docs/whatnot-seller-shop?utm_source=agent-skills&utm_medium=skill&utm_campaign=whatnot-api), [seller reviews](https://scavio.dev/docs/whatnot-seller-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=whatnot-api), [seller search](https://scavio.dev/docs/whatnot-seller-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=whatnot-api). Platform page: [scavio.dev/whatnot-api](https://scavio.dev/whatnot-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=whatnot-api).
