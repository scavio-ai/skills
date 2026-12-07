---
name: grailed-api
description: Grailed API for Grailed (grailed.com, the menswear and womenswear resale marketplace for designer, streetwear and vintage clothing; one global storefront, prices in US dollars) - what is listed and what has sold on Grailed, as shown by Grailed to a visitor without an account - each listing's price and earlier prices, size, condition, designers, category and shipping price per buyer region, the sold price and shipping of a sold listing, a seller's rated sales with the price as that feed shows it, and sellers' public ratings, sold counts and badges (on 2026-12-05 the search "rick owens geobasket" counted 1,152 listings for sale; the Rick Owens designer page showed 1,320,163 followers and 59,345 listings; the Low-Top Sneakers category had 313,215 listings; the designer directory listed 7,315 designers) with listing search by keyword with designer, category, size, condition, department, market section, ships-from region, badge and price filters and 6 sorts, 40 a page up to 25 pages; one listing; similar listings; a seller's rated sales; a seller's profile stats; a seller's first 30 listings for sale; a designer's page with its first 40 listings; a category's first 40 listings; the designer directory; the category tree with size charts. 10 endpoints, 1 credit each; search pages 6-25 cost 2-5, seller listings by seller id 2. No keyword search of sold listings, no buyer names.
version: 1.0.0
tags: grailed, grailed-com, grailed-api, grailed-listings, grailed-search, grailed-sold-listings, grailed-sold-prices, grailed-sellers, grailed-seller-sales, grailed-designers, grailed-categories, grailed-size-charts, menswear, womenswear, designer-clothing, streetwear, vintage-clothing, archive-fashion, resale, pre-owned-fashion, sold-prices, seller-ratings, marketplace, usd, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/grailed-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=grailed-api
---

# Grailed API - Listings, Sold Prices, Sellers, Designers

Read Grailed (grailed.com, the menswear and womenswear resale marketplace for designer, streetwear and vintage clothing): listing search, one listing, similar listings, a seller's rated sales, a seller's profile stats, a seller's listings for sale, a designer's page, a category's page, the designer directory and the category tree. All 10 endpoints return structured JSON and cost 1 credit each; search pages 6-25 cost 2 to 5, and a seller's listings looked up by seller id cost 2.

**The job this skill is for: what is listed and what has sold on Grailed, and who sells it, as shown by Grailed.** Every listing row carries `id`, `title`, `price` (USD), `price_drops` (earlier prices, as shown), `designers`, `category_path`, `size`, `department`, `condition`, `color`, `strata` (Grailed's market section), `badges`, `location` (where it ships from), `shipping` (the price per buyer region), `created_at`, `bumped_at`, `sold` and a seller summary. `/listing` adds the status (active, sold, expired), the sold price and the shipping the buyer paid on a sold listing, size details, measurements, photos, Grailed's own `was_digitally_authenticated` flag and the seller's public stats.

Six limits shape every answer, so say them plainly:
- **Values are as shown by Grailed.** Grailed is one global storefront in US dollars. Prices, earlier prices, sold prices, shipping prices, ratings, sold counts, followers and totals are Grailed's own figures. Scavio computes no price, value or saving. Report them as "as shown by Grailed", with the `fetched_at` time.
- **Two sold prices, labelled differently.** On a sold `/listing`, `sold_price` is the item price as Grailed shows it, `sold_shipping_price` the shipping the buyer paid and `sold_price_includes_shipping` says whether shipping is in the first figure. In `/seller-sales`, `sold_price_incl_shipping` is the sold price as that feed shows it, shipping included, and `listing.price` is the listing price without shipping. Quote each with its label; never add or compare them as if they were one figure.
- **No keyword search of sold listings.** Grailed shows its sold search only to signed-in members, so it is not returned. Sold prices come one listing at a time from `/listing` and per seller from `/seller-sales`, which lists only the sales a buyer rated, newest first, 25 a page. A sale without a rating does not appear there.
- **Capped lists.** `/search` returns 40 listings a page, up to 25 pages (1,000 results per query, as on Grailed); deeper pages take longer and cost more. `/designer` and `/category` return the first 40 listings in Grailed's default order with the total (designer pages ignore sort: use `/search` with `designers` for other orders and deeper pages). `/seller-listings` returns the first 30 of a seller's listings for sale with the total, and there is no next page. `/similar` returns up to 30. Say "the first 40" or "the first 30" whenever an answer rests on one of these.
- **Shipping per buyer region.** Each listing carries its own shipping price for buyers in the US, Canada, the UK, the EU, Asia, Australia and other regions; `enabled` false means the seller does not ship there. `location` is the region the item ships from.
- **Sellers by username, never buyers.** Sellers are returned by id and public username with Grailed's rating average and count, rating tags, sold count, total bought and sold, listings for sale, followers, badges, trusted-partner and managed-seller flags, vacation status, region and country. A rating carries its stars, note, tags and date, never who left it. No buyer, no real names, no avatars, no addresses, no payment details, and no listing descriptions (sellers' free text is not returned).

Not available: keyword search of sold listings and seller profile pages (Grailed requires sign-in; `/seller` reads the same public stats from a listing), search suggestions, listing descriptions, and pages past the caps above.

Grailed has no public API. This skill reads the public pages on request instead, with no account.

See also: `goat-sneaker-prices-api` for GOAT and `stockx-market-data-api` for StockX; `vestiaire-collective-api` for pre-owned luxury fashion; `ssense-api` for the SSENSE designer store; `depop-api` and `poshmark-api` for other resale marketplaces.

## When to trigger

Use this skill when the user asks to:
- Search Grailed listings by keyword, designer, category, size, condition, menswear or womenswear, market section, ships-from region, badge or price range, sorted by relevance, latest activity, newest, heat or price
- Read a Grailed listing's price, earlier prices, size, condition, designers, category, shipping per region, photos and seller, as shown by Grailed
- See what a sold Grailed listing sold for and the shipping the buyer paid, as shown by Grailed
- Find listings Grailed shows as similar to one listing
- Read a Grailed seller's rated sales, newest first, with the rating, tags and the sold price as the feed shows it
- Look up a Grailed seller's rating, sold count, listings for sale, followers and badges, or the first 30 of their listings for sale
- Open a designer's page on Grailed (bio, followers, listings for sale, first 40 listings), optionally its menswear, womenswear or category page
- Open a Grailed category page (total listings for sale, first 40 listings)
- Find a designer in Grailed's directory, or list Grailed's categories and size charts

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=grailed-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=grailed-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Grailed call costs 1 credit (search pages 6-25 cost 2 to 5, seller listings by seller id 2), so 50 credits cover 50 first-page searches or listing lookups.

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
| `POST /api/v1/grailed/search` | Listings for sale for keywords and / or filters, 6 sorts, total, facets, price range; 40 a page, up to 25 pages | 1 for pages 1-5, 2 for 6-10, 3 for 11-15, 4 for 16-20, 5 for 21-25 |
| `POST /api/v1/grailed/listing` | One listing by id or link: status, price, earlier prices, sold price and sold shipping, size, condition, designers, shipping per region, measurements, photos, seller stats, the rating left on a sold listing | 1 |
| `POST /api/v1/grailed/similar` | Listings Grailed shows as similar to one listing (sold listings too); up to 30 | 1 |
| `POST /api/v1/grailed/seller-sales` | A seller's rated sales, newest first: rating, note, tags, date and the listing with the sold price as the feed shows it; 25 a page | 1 |
| `POST /api/v1/grailed/seller` | A seller's public profile stats by seller id, listing id or listing link | 1 |
| `POST /api/v1/grailed/seller-listings` | The first 30 of a seller's listings for sale with the total | 1 by listing id or link, 2 by seller id |
| `POST /api/v1/grailed/designer` | A designer's page: bio, followers, total listings for sale, the first 40 listings, facets, related pages | 1 |
| `POST /api/v1/grailed/category` | A category page: total listings for sale, the first 40 listings, facets, price range | 1 |
| `POST /api/v1/grailed/designers` | Grailed's designer directory (about 7,300 designers) with listing counts, optional name filter | 1 |
| `POST /api/v1/grailed/categories` | Grailed's menswear and womenswear category tree with size charts | 1 |

## Workflow

1. **Find listings.** `/search` with `query`, filters or both. Each row carries `id` (the `listing_id` of `/listing`, `/similar`, `/seller` and `/seller-listings`) and `seller.id` (the `seller_id` of `/seller-sales`, `/seller` and `/seller-listings`).
2. **Narrow.** `facets` gives counts per designer, `category_path`, `category_size`, department, condition, ships-from location, strata, color and badge; send the values back as `designers`, `category`, `size`, `condition`, `department`, `location`, `strata` or `badges`. `/designers` gives designer names, `/categories` category paths and size filters. Use `page` for pages 2-25.
3. **Read one listing.** `/listing` with `listing_id`; on a sold listing it carries the sold price, the sold shipping and the rating the buyer left (without the buyer). `/similar` with the same id for comparable listings.
4. **Sellers.** `/seller` for the public stats, `/seller-sales` with `seller_id` for the rated sales, `/seller-listings` for the first 30 listings for sale. `/seller` and `/seller-listings` by `seller_id` need the seller to have at least one rated sale; otherwise pass any of the seller's `listing_id`s.
5. **Browse.** `/designer` with a `slug` from `/designers` (add `department` or `category` for that page); `/category` with a `slug` from `/categories` (`department` `womenswear` for women's categories).

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search | Keywords, 1-200 characters, e.g. `rick owens geobasket`. Optional when a filter is sent |
| `sort` | search | `most_relevant` (default), `latest_activity` (recently bumped or updated), `new` (newly listed), `heat` (trending), `price_asc`, `price_desc` |
| `designers` | search | Designer names as `/designers` or `facets.designers` list them, e.g. `Rick Owens`; up to 20, listings by any of them |
| `category` | search | Category paths from `/categories`: a top-level path (`footwear`, `womens_tops`) covers all its subcategories, or a subcategory path (`footwear.lowtop_sneakers`); up to 20 |
| `size` | search | Sizes as `<top-level category>.<size value>` (`size_charts[].size_filter` of `/categories`), e.g. `tops.m`, `footwear.10`, `bottoms.32`; up to 20 |
| `condition` | search | `is_new`, `is_gently_used`, `is_used`, `is_worn`, `is_not_specified` |
| `department` | search | `menswear`, `womenswear` |
| `strata` | search | Grailed's market sections: `grailed` (Grails), `hype`, `sartorial`, `basic` |
| `location` | search | Where the listing ships from: `United States`, `Canada`, `United Kingdom`, `Europe`, `Asia`, `Australia/NZ`, `Other` |
| `badges` | search | `staff_pick`, `by_grailed` (listed by Grailed) |
| `price_min`, `price_max` | search | Price bounds in US dollars, 0-1,000,000 |
| `page` | search | 1-25, 40 listings each (default 1). Pages 6-25 cost 2 to 5 credits and take longer |
| `listing_id` | listing, similar (send `listing_id` or `url`); seller, seller-listings (send one of `seller_id`, `listing_id`, `url`) | A listing id (`items[].id`, digits, e.g. `106008416`) |
| `url` | listing, similar, seller, seller-listings | A grailed.com/listings/<id>-<title> link, instead of `listing_id` |
| `seller_id` | seller-sales (required); seller, seller-listings | A seller id (`seller.id` of a listing or a search row, digits, e.g. `11211389`) |
| `page` | seller-sales | 1-400, 25 rated sales each (default 1) |
| `slug` | designer (required) | A designer slug from `/designers` (`designers[].slug`), e.g. `rick-owens`, `maison-margiela` |
| `department` | designer, category | `menswear` or `womenswear`: the designer's department page; for `/category`, `womenswear` for women's categories (default `menswear`) |
| `category` | designer | A category slug from `/categories` (e.g. `footwear`, `tops`, `low-top-sneakers`): the designer's page for that category |
| `slug` | category (required) | A category slug from `/categories` (top-level or subcategory), e.g. `low-top-sneakers`, `tops`, `boots` |
| `query` | designers | Designers whose name contains this text, 1-80 characters, e.g. `margiela` |

List filters take an array or a comma-separated string. `/categories` takes no parameters.

## Examples

### Search

`/search` with `{"query": "rick owens geobasket", "sort": "price_asc"}`: `total` 1,152 listings for sale, `total_pages` 25, `count` 40, `has_more` true, `price_range` USD 162 to 14,321, facets led by Rick Owens (1,137), size `footwear.8` (156) and ships-from Asia (603). The first row, abridged, as shown by Grailed:

```json
{
  "id": 104125375,
  "title": "RICK OWENS - SS15 FAUN METALLIC SILVER GEOBASKET",
  "price": 162,
  "currency": "USD",
  "price_drops": [],
  "designer_names": "Rick Owens",
  "category_path": "womens_footwear.boots",
  "size": "8",
  "department": "womenswear",
  "condition": "is_worn",
  "strata": "grailed",
  "buy_now": true,
  "make_offer": true,
  "location": "Asia",
  "shipping": { "us": { "amount": 40, "enabled": true }, "asia": { "amount": 30, "enabled": true } },
  "sold": false,
  "seller": { "id": 5352897, "username": "Aruruy", "rating_average": 4.809523809523809, "rating_count": 189, "trusted_seller": false }
}
```

The shipping table is abridged here; each row carries all seven buyer regions.

### Listing

`/listing` with `{"listing_id": 106008416}`, a sold listing. Abridged, as shown by Grailed:

```json
{
  "id": 106008416,
  "title": "Eastpak X Walter Van Beirendonck AW26 Walter mini bag",
  "status": "sold",
  "price": 220,
  "currency": "USD",
  "sold": true,
  "sold_at": "2026-10-24T05:51:32.902Z",
  "sold_price": 220,
  "sold_shipping_price": 39,
  "sold_price_includes_shipping": false,
  "designer_names": "Eastpak × Walter Van Beirendonck",
  "collaboration": { "id": 1656, "name": "Eastpak x Walter Van Beirendonck" },
  "category_path": "accessories.bags_luggage",
  "pretty_size": "ONE SIZE",
  "condition": "is_new",
  "country_of_origin": "VN",
  "was_digitally_authenticated": false,
  "seller_rating": { "rating": 5, "note": "", "tags": ["item-as-described", "fast-shipper"], "rated_at": "2026-11-14T16:46:31.726Z" }
}
```

USD 220 is the item price as Grailed shows it, and USD 39 the shipping the buyer paid. The answer also carries the shipping table, photos and the seller block (username 6ixarchivestore, region Europe, country IT, rating 5 from 48 ratings, 158 sold, 359 listings for sale, badges `trusted_seller` and `quick_responder`).

### Seller sales, seller, seller listings and browsing

`/seller-sales` with `{"seller_id": 11211389}`: 25 rated sales on page 1, `has_more` true. The first row, abridged:

```json
{
  "rating": 5,
  "note": "",
  "tags": ["item-as-described", "fast-shipper"],
  "rated_at": "2026-11-14T16:46:31.726Z",
  "listing": {
    "id": 106008416,
    "title": "Eastpak X Walter Van Beirendonck AW26 Walter mini bag",
    "price": 220,
    "sold": true,
    "sold_price_incl_shipping": 259,
    "currency": "USD"
  }
}
```

USD 259 is the sold price as this feed shows it, shipping included; the same sale reads as USD 220 plus USD 39 shipping on `/listing`.

`/seller` with `{"listing_id": 114379905}`:

```json
{
  "id": 1312547,
  "username": "Freemanmerchants",
  "location": "United States",
  "country_code": "US",
  "joined_at": "2018-01-12T02:42:26.800Z",
  "sold_count": 5845,
  "rating_average": 4.9,
  "rating_count": 2328,
  "rating_tags": ["item-as-described", "fast-shipper", "quick-replies"],
  "total_bought_and_sold": 7023,
  "listings_for_sale_count": 3422,
  "badges": ["trusted_seller", "quick_responder", "speedy_shipper", "grailed_verified"],
  "is_trusted_partner": false,
  "is_managed_seller": true,
  "on_vacation": false
}
```

`/seller-listings` with the same `listing_id`: `total` 3,421 listings for sale and the first 30 returned; the listing passed is itself for sale, so Grailed leaves it out of both (`excludes_listing_id`). `/similar` with that listing: 30 similar listings. `/designer` with `{"slug": "rick-owens"}`: designer Rick Owens (menswear and womenswear), the page's bio, `follower_count` 1,320,163, `total` 59,345 listings for sale, the first 40 listings, facets and 18 related pages. `/category` with `{"slug": "low-top-sneakers"}`: Low-Top Sneakers (menswear, path `footwear.lowtop_sneakers`), `total` 313,215, the first 40 listings. `/designers` with `{"query": "margiela"}`: Maison Margiela (slug `maison-margiela`, 48,462 listings) out of 7,315 designers. `/categories`: 14 top-level categories (6 menswear, 8 womenswear) with their subcategories and size charts, such as `footwear` sizes from US 5 / EU 37.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def grailed(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/grailed/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search Rick Owens low-top sneakers in size 10, cheapest first (1 credit)
row = grailed("search", {"designers": ["Rick Owens"], "category": "footwear.lowtop_sneakers", "size": "footwear.10", "sort": "price_asc"})["data"]["items"][0]

# 2. Read the listing (1 credit)
l = grailed("listing", {"listing_id": row["id"]})["data"]
print(l["title"], l["status"], l["price"], l["condition"], l["seller"]["username"])

# 3. The seller's rated sales, newest first (1 credit)
s = grailed("seller-sales", {"seller_id": l["seller"]["id"]})["data"]
print([(x["rating"], x["listing"]["title"], x["listing"]["sold_price_incl_shipping"]) for x in s["sales"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Lists carry `currency` "USD" and a `note` that restates the limits.

- **listing row** (search, similar, seller-listings, designer, category) - `id`, `title`, `url`, `price`, `currency`, `price_drops` (earlier prices, as shown), `dropped`, `price_updated_at`, `designers[]` {`id`, `name`}, `designer_names`, `category`, `category_path`, `size`, `category_size`, `department`, `condition`, `color`, `country_of_origin`, `styles`, `strata`, `badges`, `buy_now`, `make_offer`, `location` (ships from), `shipping` {`us`, `ca`, `uk`, `eu`, `asia`, `au`, `other`: {`amount`, `enabled`}}, `photo_count`, `cover_photo`, `follower_count`, `created_at`, `bumped_at`, `sold`, `sold_at`, `sold_price`, `sold_shipping_price`, `sold_price_includes_shipping`, `seller` {`id`, `username`, `total_bought_and_sold`, `rating_average`, `rating_count`, `trusted_seller`}.
- **search** - `query`, `sort`, `filters` (as applied; a top-level category is echoed with `category_paths`), `page`, `page_size` (40), `total` (Grailed's count of matches), `total_pages` (up to 25), `has_more`, `count`, `items[]`, `facets` {`designers`, `category_path`, `category_size`, `department`, `condition`, `location`, `strata`, `color`, `badges`: [{`value`, `count`}]}, `price_range` {`min`, `max`}.
- **listing** - `id`, `title`, `url`, `status` (active, sold, expired), `price`, `price_drops`, `dropped`, `price_updated_at`, `created_at`, `sold`, `sold_at`, `sold_price`, `sold_shipping_price`, `sold_price_includes_shipping`, `designers[]` {`id`, `name`, `slug`}, `designer_names`, `collaboration` {`id`, `name`}, `category`, `subcategory`, `category_path`, `department`, `size`, `pretty_size`, `exact_size`, `condition`, `color`, `country_of_origin`, `styles`, `strata`, `badges`, `buy_now`, `make_offer`, `was_digitally_authenticated` (Grailed's own flag), `shipping`, `measurements[]`, `photos[]` {`url`, `width`, `height`}, `follower_count`, `seller`, `seller_rating` {`rating`, `note`, `tags`, `rated_at`} (on a sold listing: the rating the buyer left, never who left it).
- **seller** (seller; the `seller` block of listing and seller-listings) - `id`, `username`, `location` (region), `location_code`, `country_code`, `joined_at`, `sold_count`, `rating_average`, `rating_count`, `rating_tags`, `total_bought_and_sold`, `listings_for_sale_count`, `follower_count`, `following_count`, `badges` (`trusted_seller`, `quick_responder`, `speedy_shipper`, `grailed_verified`), `is_trusted_partner`, `is_managed_seller`, `on_vacation`; `/seller` adds `read_from_listing_id`.
- **similar** - `listing_id`, `count` (up to 30), `items[]`.
- **seller-sales** - `seller_id`, `page`, `page_size` (25), `count`, `has_more`, `sales[]` {`id`, `rating` (1-5), `note`, `tags`, `rated_at`, `listing` {`id`, `title`, `url`, `designers`, `designer_names`, `size`, `pretty_size`, `category_path`, `strata`, `price` (without shipping), `price_drops`, `sold`, `sold_price_incl_shipping` (the sold price as this feed shows it, shipping included), `currency`, `created_at`, `cover_photo`}}.
- **seller-listings** - `seller_id`, `seller`, `total` (the seller's listings for sale), `count` (up to 30), `excludes_listing_id` (when the listing passed is itself for sale), `items[]`.
- **designer** - `designer` {`id`, `name`, `slug`, `departments`}, `department`, `category`, `title`, `bio`, `follower_count` (main page), `total`, `page_size` (40), `count`, `items[]`, `facets`, `price_range`, `related_pages[]` {`name`, `path`, `type`}.
- **category** - `category` {`slug`, `title`, `department`, `category_paths`}, `total`, `page_size` (40), `count`, `items[]`, `facets`, `price_range`.
- **designers** - `total` (the whole directory), `query`, `count`, `designers[]` {`id`, `name`, `slug`, `listing_count`}.
- **categories** - `count`, `categories[]` {`path`, `slug`, `name`, `department`, `subcategories[]` {`path`, `slug`, `name`, `department`}}, `size_charts` {<top-level path>: [{`value`, `text`, `short_text`, `size_filter`}]}.

Dates are ISO timestamps as Grailed gives them.

## Guardrails

- Name it "Grailed (grailed.com, the menswear and womenswear resale marketplace)" on first mention, and give every price in US dollars.
- Prices: prices, earlier prices, sold prices, shipping, ratings, sold counts and totals are "as shown by Grailed" at the `fetched_at` time. Quote a sold price with its own label: `sold_price` (item price, shipping apart) on `/listing`, `sold_price_incl_shipping` on `/seller-sales`. Never present a sold price, a listing price or a price range as a market value, a valuation or a trend, and never claim a sold-price history: Scavio returns none.
- Authentication: `was_digitally_authenticated` is Grailed's own flag, reported as shown. Never call an item authentic or verified on Scavio's behalf.
- Limits: say "the first 40" (designer, category), "the first 30" (seller listings) or "up to 25 pages of 40" (search) whenever an answer rests on a capped list, and give the total next to it. Say that sales without a rating do not appear in `/seller-sales`.
- People: refer to sellers by their Grailed username only, as returned. No buyer or rater is ever returned; never try to identify one, never join a username to a real name, and do not look for a seller's contact details.
- Terms: Grailed's terms of service prohibit robots, scrapers, data mining and other automated collection of its content, and the use of artificial intelligence or machine-learning systems, including large language models, to access or extract it. Use this skill only to look up listings, sellers, designers and categories as a person would, answering the user's own question at the moment they ask. Do not store the answers, build a collection of listings, sellers or prices from them, republish or resell them, or feed them into any model or dataset. Scavio does not store Grailed data: each call fetches the public page at the moment the request asks for it, with no response cache. Read Grailed's current terms for your use case and get your own advice. This is not legal advice.
- Links and content: refer to listings by title and id; do not republish photos, designer bios or rating notes.
- Never fabricate prices, sold prices, ratings, counts, usernames or ids. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: search with no `query` and no filter; a `sort`, `condition`, `department`, `strata`, `location` or `badges` value not in the lists; a `category` that is not a Grailed category path, or that covers more than 60 subcategories; a `size` not in the `<top-level category>.<size value>` form; more than 20 values in a list filter; `price_min` above `price_max`; a `page` out of range; both `listing_id` and `url`, or neither, on listing and similar; not exactly one of `seller_id`, `listing_id` or `url` on seller and seller-listings; an id that is not digits; a link that is not a grailed.com listing link; a `slug` that is not lower-case letters, digits and hyphens.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown or removed listing (a removed listing says so), an unknown seller id, an unknown designer or category slug. `/seller` and `/seller-listings` by `seller_id` answer a charged `404` when the seller has no rated sales Grailed shows; send any of the seller's `listing_id`s instead.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=grailed-api).
- `502` and `503` mean Grailed data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- A search with no match, or a page past the last, returns an empty list, not an error.
- Most calls answer in 2-10 seconds; a first listing call can take about 40 seconds, a seller by id about 20 seconds, seller listings about 15-20 seconds, and deep search pages longer. Allow a client timeout of at least 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.grailed.search({ query: "rick owens geobasket", sort: "price_asc" });
const { data: listing } = await scavio.grailed.listing({ listing_id: 106008416 });
const { data: sales } = await scavio.grailed.sellerSales({ seller_id: 11211389 });
const { data: shop } = await scavio.grailed.sellerListings({ listing_id: 114379905 });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.grailed.search(...)`, `listing`, `similar`, `seller_sales`, `seller`, `seller_listings`, `designer`, `category`, `designers` and `categories`, with the same parameter names as keyword arguments (in JavaScript, `sellerSales` and `sellerListings`).

## MCP

The Scavio MCP server exposes all 10 endpoints as tools: `search_grailed`, `get_grailed_listing`, `get_grailed_similar`, `get_grailed_seller_sales`, `get_grailed_seller`, `get_grailed_seller_listings`, `get_grailed_designer`, `get_grailed_category`, `get_grailed_designers` and `get_grailed_categories`. Grailed is opt-in: add `grailed` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,grailed"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/grailed-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=grailed-api), [listing](https://scavio.dev/docs/grailed-listing?utm_source=agent-skills&utm_medium=skill&utm_campaign=grailed-api), [similar](https://scavio.dev/docs/grailed-similar?utm_source=agent-skills&utm_medium=skill&utm_campaign=grailed-api), [seller sales](https://scavio.dev/docs/grailed-seller-sales?utm_source=agent-skills&utm_medium=skill&utm_campaign=grailed-api), [seller](https://scavio.dev/docs/grailed-seller?utm_source=agent-skills&utm_medium=skill&utm_campaign=grailed-api), [seller listings](https://scavio.dev/docs/grailed-seller-listings?utm_source=agent-skills&utm_medium=skill&utm_campaign=grailed-api), [designer](https://scavio.dev/docs/grailed-designer?utm_source=agent-skills&utm_medium=skill&utm_campaign=grailed-api), [category](https://scavio.dev/docs/grailed-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=grailed-api), [designers](https://scavio.dev/docs/grailed-designers?utm_source=agent-skills&utm_medium=skill&utm_campaign=grailed-api), [categories](https://scavio.dev/docs/grailed-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=grailed-api). Platform page: [scavio.dev/grailed-api](https://scavio.dev/grailed-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=grailed-api).
