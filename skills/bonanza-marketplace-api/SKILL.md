---
name: bonanza-marketplace-api
description: Bonanza API for Bonanza (bonanza.com, the US online marketplace of independent sellers; fixed-price listings with Best Offer, no auctions, prices in US dollars) - what an item is listed at on Bonanza, as shown by Bonanza to a visitor without an account - the price, shipping, the variations and their prices, the seller's booth with Bonanza's own rating, transactions and badges, and the price the seller states on eBay (labelled as the seller's statement) (on 2026-12-05 the search "nintendo switch" counted 765 listings; a Terranigma Super Nintendo game in booth RetroGamersUS read USD 29.99, variations USD 29.99 to 36.99, with USD 5.50 shipping to the United States; the search "pokemon" showed 61 listings sold in the last year) with keyword and category search, 60 a page plus Featured rows, 5 sorts, price, free-shipping and item-specific filters; listings Bonanza marks as sold in the last year (the price shown, no sale date); the filters with counts; one listing in full; the category list; one category's listings; a seller's booth and its listings; a seller's feedback with the star breakdown; search suggestions; coupons. 10 endpoints, 1 credit each; listing with description 2, booth with profile 2. Optional display currency at Bonanza's own stated rate. No sale dates, no price history, no buyer names.
version: 1.0.0
tags: bonanza, bonanza-com, bonanza-api, bonanza-marketplace, bonanza-marketplace-api, bonanza-listings, bonanza-search, bonanza-sold, bonanza-sold-listings, bonanza-booths, bonanza-sellers, bonanza-feedback, bonanza-categories, bonanza-coupons, online-marketplace, fixed-price, best-offer, sold-listings, seller-feedback, item-specifics, coupons, collectibles, video-games, marketplace, us, usd, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/bonanza-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=bonanza-marketplace-api
---

# Bonanza Marketplace API - Search, Sold Listings, Listings, Booths, Feedback

Read Bonanza (bonanza.com, the US online marketplace of independent sellers): keyword and category search, the listings Bonanza marks as sold in the last year, the filters for a search, one listing in full, the category list, one category's listings, a seller's booth and its listings, a seller's feedback, search suggestions and coupons. All 10 endpoints return structured JSON and cost 1 credit each; a listing with its description and a booth with its seller profile cost 2.

**The job this skill is for: what an item is listed at on Bonanza, with its shipping, variations and seller, as shown by Bonanza.** Every listing row carries `listing_id`, `title`, `price`, `shipping` {`text`, `cost`, `free`, `calculated`}, `featured`, `has_variations`, `seller_user_id` and `bcredits_price`. `/listing` adds the status (available or sold), the condition, brand, quantity, UPC and MPN, the category path, the item specifics, the variations with their prices, shipping with the estimated arrival and handling days, the offer and return policies, the posted line, and the seller's booth, Bonanza rating, transactions and badges.

Six limits shape every answer, so say them plainly:
- **Values are as shown by Bonanza.** Prices, shipping, counts, ratings and badges are Bonanza's own figures in US dollars; Scavio computes no saving, value or price. Report them as "as shown by Bonanza", with the `fetched_at` time.
- **Sold has no sale dates.** `/sold` returns the listings Bonanza marks as sold in the last year, with the price shown on the sold listing (the listing page reads "Sold for"). Bonanza shows no sale date, so none is returned: never give a date or an order to the sales, and quote the price only as the price shown on the sold listing.
- **Filtered searches have one page.** With `min_price`, `max_price`, `free_shipping` or `traits`, Bonanza serves only page 1 of the results: the answer says `first_page_only` true and `has_more` false, and asking for page 2 is a `400` that is not charged. Some categories are served only on page 1 too (Video Games, 139973): a later page then comes back empty with a `note`, although `total` is larger. Without filters Bonanza serves at most 167 pages (10,000 listings).
- **The eBay price is the seller's statement.** `ebay_price_stated_by_seller` on `/listing` is the price the seller states the item sells for on eBay, as Bonanza shows it; neither Bonanza nor Scavio checked it. Quote it only as "the price the seller states on eBay".
- **Feedback includes imported ratings.** A booth's `feedback_count` is Bonanza's "all" figure, which includes ratings the seller imported from other marketplaces. `/seller-feedback` splits it into `on_bonanza` and `imported_from_other_sites`; `bonanza_transactions` is Bonanza's own transaction count, the figure listings show.
- **Sellers by booth name only, never buyers.** Sellers are returned by booth name and user id with Bonanza's ratings, counts, badges and dates; `booth_title` only when it is a custom store name. Feedback rows say whether a buyer or a seller left them, never who. No avatars, no contact links; emails and phone numbers in descriptions and about texts are replaced by `[removed]`.

Not available: sale dates and price history (Bonanza shows none), auctions (Bonanza has none), making an offer, a cart or item alerts.

Bonanza's API needs developer registration. This skill reads the public pages on request instead, with no account.

See also: `ebay-product-data` for eBay listings; `ebid-auction-api` for eBid auctions; `etsy-product-data` for Etsy; `mercari-api`, `poshmark-api` and `offerup-api` for other marketplaces of independent sellers.

## When to trigger

Use this skill when the user asks to:
- Search Bonanza by keywords or category, sorted by relevance, price, newest or seller rating, with a price range, free shipping or item-specific filters (condition, brand, platform, colour)
- Check a Bonanza listing's price, variations, shipping, condition, quantity, item specifics and seller, as shown by Bonanza
- See the listings Bonanza marks as sold in the last year for a search or category, with the price shown and the clear note that Bonanza shows no sale date
- List the filters Bonanza shows for a search, with listing counts per category, item specific and price range
- Browse Bonanza's category list or one category's listings
- Open a seller's booth (store) and its listings, search inside it, or read the seller's profile (joined, last active, badges, about text)
- Read a seller's feedback: the star breakdown, Bonanza and imported counts, and the dated rows with the item
- Get Bonanza's search suggestions for a partial term, or the coupons Bonanza features and the listings that have a seller coupon

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=bonanza-marketplace-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=bonanza-marketplace-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Bonanza call costs 1 credit, so 50 credits cover 50 searches or listing reads.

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
| `POST /api/v1/bonanza/search` | Listings for keywords and / or a category, 60 a page plus Featured rows, 5 sorts, price / free-shipping / item-specific filters | 1 |
| `POST /api/v1/bonanza/sold` | Listings Bonanza marks as sold in the last year, with the price shown (no sale date); same sorts, filters and paging as search | 1 |
| `POST /api/v1/bonanza/filters` | The refinements for a keyword and / or category with counts: categories, item specifics (traits) and price ranges | 1 |
| `POST /api/v1/bonanza/listing` | One listing by item number or link: status, price, variations, condition, item specifics, shipping, policies, the seller's stated eBay price, seller; with `include_description` the description too | 1 (2 with description) |
| `POST /api/v1/bonanza/categories` | Bonanza's category list: top-level categories and their subcategories | 1 |
| `POST /api/v1/bonanza/category` | Listings in one category, with sort and paging | 1 |
| `POST /api/v1/bonanza/booth` | A seller's booth (store) and its listings, 24 a page, with search inside the booth; with `include_profile` the seller profile too | 1 (2 with profile) |
| `POST /api/v1/bonanza/seller-feedback` | A user's feedback: star breakdown, Bonanza and imported counts, transactions, badges, dated rows with the item | 1 |
| `POST /api/v1/bonanza/suggestions` | What Bonanza's search box suggests for a partial term: search terms and listings | 1 |
| `POST /api/v1/bonanza/deals` | Without a query: the coupons Bonanza features; with a query or category: listings that have a seller coupon | 1 |

## Workflow

1. **Find listings.** `/search` with `query`, `category_id` or both. Each row carries `listing_id` (the input of `/listing`) and `seller_user_id` (the input of `/seller-feedback`).
2. **Narrow.** `/filters` with the same `query` / `category_id` gives `traits[]` {`trait_id`, `values[]` {`value_id`}} and price ranges; send them back to `/search` as `traits` or `min_price` / `max_price`, knowing Bonanza then serves page 1 only.
3. **Read one listing.** `/listing` with `listing_id` for the variations, shipping, item specifics and seller; add `include_description: true` for the description (2 credits).
4. **Sold listings.** `/sold` with the same query and filters for the listings Bonanza marks as sold in the last year; `/listing` on a row still reads it (`status` "sold", `sold_price`).
5. **Sellers.** `/booth` with `seller.booth` from `/listing` for the booth's listings and categories (`include_profile: true` for joined, last active, badges and about text); `/seller-feedback` with `seller.user_id` for the feedback.
6. **Browse.** `/categories` for the ids, then `/category` with `category_id`; `/deals` for the coupons Bonanza features; `/suggestions` for search terms.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search, sold, filters, deals (send `query`, `category_id` or both); booth (search inside the booth) | Keywords as typed in the Bonanza search box, 1-200 characters, e.g. `nintendo switch` |
| `category_id` | search, sold, filters, deals; category (required); booth (a category of the booth, `categories[].id`) | A Bonanza category id from `/categories` (digits, e.g. `1249` Video Games & Consoles) |
| `sort` | search, sold, category, deals | `relevance` (default), `price_desc`, `price_asc`, `newest`, `seller_rating` |
| `sort` | booth | `popularity` (default), `price_desc`, `price_asc`, `newest`, `title`, `sku` |
| `min_price`, `max_price` | search, sold, deals | Price bounds in USD (0-1,000,000). Bonanza then serves page 1 only |
| `free_shipping` | search, sold, deals | `true`: only listings with free shipping. Bonanza then serves page 1 only |
| `traits` | search, sold, deals | Item-specific filters from `/filters` `traits[]`: `{"trait_id": "...", "value_id": "..."}` or `"trait_id:value_id"`, up to 10. Bonanza then serves page 1 only |
| `page` | search, sold, category, deals (60 a page, 1-167); booth (24 a page, 1-500); seller-feedback (about 20 rows a page, 1-1000) | Page number |
| `listing_id` | listing | A Bonanza item number (`items[].listing_id`, 3-12 digits, e.g. `776539556`) |
| `url` | listing | A bonanza.com listing link, instead of `listing_id` (send one of the two, not both) |
| `include_description` | listing | `true`: also return the seller's description as plain text, up to 5,000 characters (2 credits) |
| `booth` | booth (required) | A booth name as in its link (`seller.booth`, e.g. `RetroGamersUS`) or the bonanza.com booth link |
| `include_profile` | booth | `true`: also return the seller profile (joined, last active, badges, about text, booth item count) (2 credits) |
| `user_id` | seller-feedback (required) | A Bonanza user id (`seller.user_id` of `/listing`, `user_id` of `/booth`, e.g. `32059770`) |
| `rating` | seller-feedback | 1-5: only rows with this many stars |
| `role` | seller-feedback | `all` (default), `as_seller` (feedback received from buyers), `as_buyer` (feedback received from sellers) |
| `term` | suggestions (required) | What the shopper has typed so far, 1-100 characters, e.g. `kitchenaid` |
| `currency` | search, sold, category, listing, booth; deals with a query or category | `USD` (default), `CAD`, `GBP`, `EUR`, `MXN`, `AUD`, `BRL`, `INR` |

Bonanza lists every item in US dollars. Another `currency` is Bonanza's own display conversion at the rate it states (`currency.rate_usd`, with a `note`): search rows then carry only `converted_price` (with `price` null), and `/listing` returns both the USD price and `converted_price`. `bcredits_price` (the price Bonanza says is possible with bCredits) is on USD pages only.

## Examples

### Search

`/search` with `{"query": "nintendo switch", "sort": "price_asc"}`: `total` 765 listings over 13 pages, `count` 64 on page 1 (60 listings plus Featured rows, `featured_count` 8). One organic row, abridged, as shown by Bonanza:

```json
{
  "listing_id": "1694235337",
  "title": "OEM Official Nintendo Wii Console System Stand Base Variations RVL-017 RVL-019",
  "price": 9.37,
  "converted_price": null,
  "shipping": { "text": "calc ship", "cost": null, "free": false, "calculated": true },
  "featured": true,
  "has_variations": false,
  "position": null,
  "seller_user_id": "9208870",
  "bcredits_price": 8.34
}
```

A Featured row Bonanza places on top has `featured` true; `position` null means it is not also one of the 60 organic rows (when it is, the two are merged into one row with its `position`).

### Listing

`/listing` with `{"listing_id": "776539556", "include_description": true}` (2 credits). Abridged, as shown by Bonanza:

```json
{
  "listing_id": "776539556",
  "title": "Terranigma - (Game + Case) English Translation Super Nintendo (SNES) NTSC - RPG",
  "status": "available",
  "price": 29.99,
  "sold_price": null,
  "price_range": "$29.99 - $36.99",
  "condition": "Brand New",
  "brand": "Nintendo",
  "quantity": 999,
  "stock_text": "999 in stock",
  "category": { "id": "139973", "name": "Video Games", "path": ["Video Games & Consoles", "Video Games"] },
  "shipping": {
    "text": "$5.50 via USPS Ground Advantage (1 to 10 business days) to United States",
    "cost": 5.5, "currency": "USD", "free": false, "calculated": false,
    "estimated_arrival": "Wed, Dec 16th", "handling_time": null, "handling_days_max": 2, "ships_from": null
  },
  "best_offer": false,
  "return_policy": "Replacement product available within 30 days",
  "posted": "More than a week ago",
  "ebay_price_stated_by_seller": { "amount": 32.99, "currency": "USD" },
  "bcredits_price": 26.99,
  "variations": [
    { "variation_id": "1133969445", "name": "Game + Case", "price": { "amount": 36.99, "currency": "USD" }, "was_price": null, "quantity": 499, "discounted": false },
    { "variation_id": "1133969446", "name": "Game Only", "price": { "amount": 29.99, "currency": "USD" }, "was_price": { "amount": 32.99, "currency": "USD" }, "quantity": 500, "discounted": true }
  ],
  "recent_views": 88,
  "seller": { "booth": "RetroGamersUS", "booth_title": null, "user_id": "32059770", "rating": 5, "transactions": 2070, "badges": ["Top-Rated Seller", "Premium Seller"] },
  "currency": { "code": "USD", "converted": false, "rate_usd": null, "note": "Prices in USD as shown by Bonanza." },
  "description_truncated": false,
  "description_status": "ok"
}
```

`ebay_price_stated_by_seller` USD 32.99 is what the seller states the item sells for on eBay, not a price Bonanza or Scavio checked.

### Sold, filters, categories, booths, feedback, suggestions and coupons

`/sold` with `{"query": "pokemon"}`: `total` 61 listings Bonanza marks as sold in the last year, 60 on page 1; the first, a graded Japanese promo Pikachu card, shows `price` USD 478 with USD 10.00 shipping - the price shown on the sold listing, with no sale date. `/filters` with `{"query": "nintendo switch"}`: 5 categories (Video Games & Consoles 546, Art 133), 10 item specifics (Color, Brand, Model, Platform, Condition and more) and 5 price ranges (Under $20: 393). `/categories`: 35 top-level categories with 496 subcategories. `/category` with `{"category_id": "139973", "sort": "newest"}`: `total` 18,527 listings in Video Games; Bonanza serves this category on page 1 only, so page 2 comes back empty with a `note`. `/booth` with `{"booth": "RetroGamersUS", "query": "zelda", "include_profile": true}` (2 credits): 35 matching listings, 24 a page; rating 5, `feedback_count` 3,146, `membership` "Bonanza Gold Pro Member", joined 2018-05-03, last active 2026-12-04, 456 booth items. `/seller-feedback` with `{"user_id": "32059770"}`: `feedback` {`all` 3,146, `on_bonanza` 164, `imported_from_other_sites` 2,983}, stars 5: 3,128 and 1: 7, `bonanza_transactions` 2,070; 19 rows on page 1 of 9, each the stars, `left_by` (buyer), the item, the date and the seller's response when there is one. `/suggestions` with `{"term": "kitchenaid"}`: 9 search terms and 6 suggested listings. `/deals` without a query: 18 coupon categories and 10 featured coupons ("10% off", "$1 off"), each with the booth and sample listings.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def bonanza(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/bonanza/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search, cheapest first (1 credit)
row = bonanza("search", {"query": "nintendo switch", "sort": "price_asc"})["data"]["items"][0]

# 2. Read the listing (1 credit)
l = bonanza("listing", {"listing_id": row["listing_id"]})["data"]
print(l["title"], l["status"], l["price"], l["shipping"]["text"], l["seller"]["booth"])

# 3. The seller's feedback (1 credit)
fb = bonanza("seller-feedback", {"user_id": l["seller"]["user_id"]})["data"]
print(fb["rating"], fb["feedback"], fb["stars"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`.

- **listing row** (search, sold, category, deals with a query) - `listing_id`, `url`, `title`, `price` (USD as shown; null when another currency was asked; Bonanza shows 0 on a few cards, such as listings priced per variation, and 0 is returned as shown), `converted_price` {`amount`, `currency`}, `shipping` {`text`, `cost`, `free`, `calculated`} (as the card shows it: a flat amount, free, calc ship or unknown ship), `featured`, `has_variations` (the card shows one variation's price), `position`, `seller_user_id`, `bcredits_price`, `image`.
- **search, sold, category, deals with a query** - `query`, `category_id`, `sort`, the filters sent, `currency` {`code`, `converted`, `rate_usd`, `note`}, `page`, `page_size` (60), `total` (Bonanza's count), `total_pages`, `first_page_only`, `has_more`, `note` (page 1 only, or a page Bonanza served empty), `count`, `featured_count`, `items[]`. Sold adds `sold` and `sold_note`; deals adds `mode` "coupon_listings".
- **filters** - `query`, `category_id`, `category_count`, `trait_count`, `categories[]` {`id`, `name`, `count`, `children[]` {`id`, `name`, `count`}}, `traits[]` {`trait_id`, `name`, `values[]` {`value_id`, `name`, `count`}}, `price_ranges[]` {`label`, `min`, `max`, `count`}.
- **listing** - `listing_id`, `url`, `title`, `status` (available or sold), `price`, `sold_price` (a sold listing's "Sold for"), `price_range`, `converted_price`, `condition`, `brand`, `quantity`, `stock_text`, `upc`, `mpn` (null when the seller wrote "Does not apply" or similar), `category` {`id`, `name`, `path`}, `item_specifics`, `shipping` {`text`, `cost`, `currency`, `free`, `calculated`, `estimated_arrival`, `handling_time`, `handling_days_max`, `ships_from` (a country, or null)}, `best_offer`, `offer_policy`, `return_policy`, `posted`, `ebay_price_stated_by_seller`, `bcredits_price`, `variations[]` {`variation_id`, `name`, `price`, `was_price`, `quantity`, `discounted`}, `images`, `recent_views`, `catalog_product` {`id`, `name`}, `seller` {`booth`, `booth_url`, `booth_title`, `user_id`, `rating`, `transactions`, `badges`}, `currency`; with `include_description`: `description`, `description_truncated`, `description_status` (ok, none or unavailable).
- **categories** - `count`, `child_count`, `categories[]` {`id`, `name`, `children[]` {`id`, `name`}}.
- **booth** - `booth`, `booth_url`, `booth_title` (custom store names only), `user_id`, `rating`, `feedback_count`, `top_rated`, `membership`, `sort`, `query`, `category_id`, `currency`, `page`, `page_size` (24), `total`, `total_pages`, `has_more`, `count`, `categories[]` {`id`, `name`}, `items[]` {`listing_id`, `url`, `title`, `price`, `converted_price`, `position`, `image`}; with `include_profile`: `profile` {`joined`, `last_active`, `rating`, `feedback_count`, `top_rated`, `membership`, `profile_badges`, `about`, `booth_item_count`} and `profile_status`.
- **seller-feedback** - `user_id`, `role`, `rating_filter`, `member_since`, `rating`, `feedback` {`all`, `on_bonanza`, `imported_from_other_sites`}, `stars` {5..1}, `bonanza_transactions`, `badges`, `page`, `last_page`, `has_more`, `count`, `rows[]` {`rating`, `text`, `left_by` (buyer or seller), `listing_id`, `item_title`, `date`, `seller_response`}.
- **suggestions** - `term`, `count`, `terms[]`, `listings[]` {`listing_id`, `title`, `price` (USD), `url`}.
- **deals** (no query) - `mode` "coupons", `category_count`, `coupon_count`, `categories[]` {`name`, `offer`, `coupon_count`}, `coupons[]` {`coupon_id`, `discount`, `categories[]` {`id`, `name`}, `booth`, `booth_url`, `booth_title`, `sample_listings[]` {`listing_id`, `title`, `price`}, `more_listings`}.

Dates are ISO dates as Bonanza shows them; `posted` and `estimated_arrival` keep Bonanza's own wording.

## Guardrails

- Name it "Bonanza (bonanza.com, the US online marketplace)" on first mention, and give every price in US dollars, or in the converted currency with Bonanza's stated rate when one was asked.
- Prices: prices, shipping and counts are "as shown by Bonanza" at the `fetched_at` time. A `converted_price` is Bonanza's own conversion: say so and give the rate from `currency.rate_usd`. If you convert a currency yourself, say so, with the rate and its date.
- Sold: call `/sold` rows listings Bonanza marks as sold in the last year, with the price shown on the sold listing. Never give a sale date, an order of sales or a trend: Bonanza shows no sale date.
- eBay price: quote `ebay_price_stated_by_seller` only as the price the seller states on eBay, as Bonanza shows it; never as an eBay price Scavio or Bonanza checked.
- Feedback: say that a booth's feedback count includes ratings imported from other marketplaces, and give the `on_bonanza` split when it matters.
- People: refer to sellers by booth name only. No buyer or reviewer is ever returned; never try to identify one. Do not look for a seller's contact details.
- Use: keep every use descriptive - answering the user's question about a listing, a seller, a category or a coupon at the moment they ask. Bonanza's user agreement bars copying, distributing or publicly displaying its content without its written permission: do not use this skill to republish or resell Bonanza content, and do not store the answers to build a collection of listings.
- Links and content: refer to listings by title and item number; do not republish sellers' photos or descriptions.
- Terms: Scavio does not store Bonanza data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Bonanza's user agreement covers how its site may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, sale outcomes, ratings, feedback, booth names or item numbers. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: no `query` and no `category_id` on search, sold or filters; `page` above 1 with a price range, `free_shipping` or `traits`; `min_price` above `max_price`; more than 10 `traits` or one in the wrong form; both `listing_id` and `url`, or neither; a `listing_id` that is not 3-12 digits; a link that is not a bonanza.com listing or booth link; a `booth` or `user_id` in the wrong form; a `sort`, `role`, `currency` or `rating` not in the lists; `page`, `sort`, filters or `currency` on deals without a `query` or `category_id`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown item number, booth or user id.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=bonanza-marketplace-api).
- `502` and `503` mean Bonanza data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`. A description or profile that could not be read comes back with `description_status` or `profile_status` "unavailable" and is not charged.
- A search with no match returns an empty `items` list, not an error.
- Calls usually answer in 2-15 seconds. Allow a client timeout of at least 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.bonanza.search({ query: "nintendo switch", sort: "price_asc" });
const { data: item } = await scavio.bonanza.listing({ listing_id: "776539556" });
const { data: sold } = await scavio.bonanza.sold({ query: "pokemon" });
const { data: feedback } = await scavio.bonanza.sellerFeedback({ user_id: "32059770" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.bonanza.search(...)`, `sold`, `filters`, `listing`, `categories`, `category`, `booth`, `seller_feedback`, `suggestions` and `deals`, with the same parameter names as keyword arguments (in JavaScript, `sellerFeedback`).

## MCP

The Scavio MCP server exposes all 10 endpoints as tools: `search_bonanza`, `get_bonanza_sold`, `get_bonanza_filters`, `get_bonanza_listing`, `get_bonanza_categories`, `get_bonanza_category`, `get_bonanza_booth`, `get_bonanza_seller_feedback`, `get_bonanza_suggestions` and `get_bonanza_deals`. Bonanza is opt-in: add `bonanza` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,bonanza"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/bonanza-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=bonanza-marketplace-api), [sold](https://scavio.dev/docs/bonanza-sold?utm_source=agent-skills&utm_medium=skill&utm_campaign=bonanza-marketplace-api), [filters](https://scavio.dev/docs/bonanza-filters?utm_source=agent-skills&utm_medium=skill&utm_campaign=bonanza-marketplace-api), [listing](https://scavio.dev/docs/bonanza-listing?utm_source=agent-skills&utm_medium=skill&utm_campaign=bonanza-marketplace-api), [categories](https://scavio.dev/docs/bonanza-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=bonanza-marketplace-api), [category](https://scavio.dev/docs/bonanza-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=bonanza-marketplace-api), [booth](https://scavio.dev/docs/bonanza-booth?utm_source=agent-skills&utm_medium=skill&utm_campaign=bonanza-marketplace-api), [seller feedback](https://scavio.dev/docs/bonanza-seller-feedback?utm_source=agent-skills&utm_medium=skill&utm_campaign=bonanza-marketplace-api), [suggestions](https://scavio.dev/docs/bonanza-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=bonanza-marketplace-api), [deals](https://scavio.dev/docs/bonanza-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=bonanza-marketplace-api). Platform page: [scavio.dev/bonanza-api](https://scavio.dev/bonanza-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=bonanza-marketplace-api).
