---
name: reverb-price-guide-api
description: Reverb API for Reverb (reverb.com, the music gear marketplace for guitars, pedals, amps, synths, drums and pro audio, new, used and vintage; one global store, prices in the buyer's currency - USD, GBP, EUR, JPY, AUD or CAD - for a buyer in one shipping country) - what is listed for sale on Reverb and what Reverb's Price Guide shows, as shown by Reverb to a visitor without an account - each listing's price, sale price, condition, specs, shipping to the buyer's country and shop, the estimated value Reverb's Price Guide shows (low / middle / high now and 30 days ago), its dated completed sales (date, condition, item price) and monthly sales with the average price, shops with their rating and return windows, seller feedback and product reviews, with private shops identified by storefront slug and id only (on 2026-12-05 the Boss DS-1 Distortion Price Guide entry showed an estimated value of USD 42-52 in Mint and USD 30-40 in Good condition, 10,534 completed US sales and 52 sales in November 2026 at an average of USD 38.09; Reverb's brand directory listed 995 makes) with listing search by keywords, condition, make, category, price, year, seller location, deals and sold listings, 4 sorts, 60 a page up to 166 pages; one listing; one catalog product and its live listings; Price Guide search, estimated value, completed sales and monthly history; one shop, its live or sold listings and its owner's feedback; product reviews; search suggestions; the brand directory; the category tree. 15 endpoints, 1 credit each; listing, shop and seller feedback 2, product reviews by slug 2. No buyer or reviewer names, no sale dates on sold listings.
version: 1.0.0
tags: reverb, reverb-com, reverb-api, reverb-price-guide, reverb-price-guide-api, reverb-marketplace, reverb-listings, reverb-search, reverb-sold-listings, reverb-shops, reverb-seller-feedback, reverb-reviews, reverb-brands, reverb-categories, music-gear, used-gear, vintage-gear, guitars, electric-guitars, bass-guitars, guitar-pedals, effects-pedals, amps, synths, keyboards, drums, pro-audio, estimated-value, completed-sales, gear-prices, marketplace, multi-currency, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/reverb-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api
---

# Reverb API - Price Guide, Music Gear Listings, Shops, Reviews

Read Reverb (reverb.com, the music gear marketplace for guitars, pedals, amps, synths, drums and pro audio, new, used and vintage): listing search, one listing, one catalog product, a product's live listings, Reverb's Price Guide (product search, estimated value, completed sales, monthly history), one shop, a shop's listings, a shop owner's feedback, product reviews, search suggestions, the brand directory and the category tree. All 15 endpoints return structured JSON and cost 1 credit each, except a listing, a shop and seller feedback at 2 credits, and product reviews by product slug or link at 2 (1 by `product_id`).

**The job this skill is for: what music gear is listed for on Reverb, and what Reverb's Price Guide shows it selling for, as shown by Reverb.** Every listing row carries `listing_id`, `title`, `make`, `model`, `finish`, `condition` {`slug`, `label`}, `state`, `listing_type`, `published_at`, `bumped`, `price`, `currency`, `original_price` and `price_ribbon` (on sale, as shown), `typical_new_price_display`, `reverb_estimate_middle` (Reverb's own estimate, as shown), `shipping`, `offers_enabled`, `product` {`product_id`, `slug`}, `categories` and the `shop`. The Price Guide endpoints add the estimated value per condition, the dated completed sales and the monthly averages Reverb's Price Guide shows.

Six limits shape every answer, so say them plainly:
- **Values are as shown by Reverb, for one buyer.** Reverb is one global store. Each answer is priced in `currency` (USD by default; GBP, EUR, JPY, AUD, CAD) for a buyer in `shipping_region` (one country, default `US_CON`, the Continental U.S.): Reverb converts the seller's price, shipping and totals are Reverb's for that country, and listings that do not ship there are left out, so totals change with the region. The market is echoed on every answer. `language` (en, de, fr, es, it, ja) translates Reverb's condition names and filter labels only; listing titles stay as the seller wrote them. Scavio computes no price, discount or saving.
- **The Price Guide is Reverb's estimate, not ours.** `price_guide` returns the estimated value as shown by Reverb: low / middle / high per used condition, now and 30 days ago. Reverb shows no estimate for products without enough sales (`estimates_shown` false). Never present it as Scavio's figure, an appraisal or what the gear is worth.
- **Sold listings carry no sale date.** `/search` with `sold` true and `/shop-listings` with `status` sold return the list price as shown, not a confirmed sale amount, and no sale date. Dated sales come only from `price_guide_transactions` (date, condition, item price excluding shipping and tax) and monthly totals from `price_guide_history`.
- **Search pages stop at 166.** `/search` returns 60 listings a page, up to 166 pages (about 9,960 results per search, as on Reverb); narrow with filters to reach the rest. Reverb mixes promoted listings (`bumped` true, a seller's Bump) into each page, so a page can hold more rows than `total` counts.
- **Private shops by slug and id only.** Every shop is returned with its storefront slug, shop id, country, badges, feedback count and rating. The shop name, city, region and description come back only for business shops (Preferred Sellers and physical stores). Seller names, avatars and user ids are never returned.
- **No people in feedback or reviews.** Seller feedback rows carry the rating, message, date, item title and role, never the author or the recipient, and the seller's replies are not returned. Product reviews carry title, text, rating, date, helpful votes and the verified-purchase mark, never the reviewer. E-mail addresses and phone numbers in descriptions and messages are removed.

Not available: the "nearest" sort (it needs the buyer's own location), seller feedback by shop id (send the shop slug), the Price Guide by product slug (`/product` returns its `price_guide_ids`), sale dates on sold listings, and buyer, bidder or reviewer names.

Reverb runs a developer API that needs developer registration and an API key. This skill reads the public pages on request instead, with no account.

See also: `discogs-api` for records, CDs and cassettes; `sweetwater-api` for a music gear retailer; `ebay-product-data` for eBay listings.

## When to trigger

Use this skill when the user asks to:
- Search Reverb listings by keywords, optionally by condition, make, category, price, model year, seller location, country of origin, deals, on sale, free shipping, accepts offers, local pickup, Preferred Sellers or handmade, sorted by best match, newest or price
- See what Reverb lists as sold for a search, with the list price as shown
- Read one Reverb listing's price, sale price, condition, specs, description, shipping to the buyer's country, views and watchers, and its shop, as shown by Reverb
- Read a Reverb catalog product (brand, model, finishes, specs, review count) and its live listings, by condition, with prices for a buyer
- Look up the estimated value Reverb's Price Guide shows for a piece of gear, its completed sales by date and condition, or its monthly sales and average price
- Read a Reverb shop's rating, feedback count, return windows and live listing count, its live or sold listings, or the feedback its owner received
- Read the reviews of a Reverb catalog product
- Read Reverb's search suggestions for a few words, look up a make in Reverb's brand directory, or list Reverb's category tree with live listing counts

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Most Reverb calls cost 1 credit (a listing, a shop or seller feedback 2), so 50 credits cover 50 searches or Price Guide lookups.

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
| `POST /api/v1/reverb/search` | Listings for keywords and filters, with facets (each value's count and filter token) and 4 sorts; 60 a page, up to 166 pages; `sold` for listings Reverb shows as sold | 1 |
| `POST /api/v1/reverb/listing` | One listing by id or link: price, sale price, condition, specs, description, shipping, views, watchers, offers, catalog product, Price Guide id, shop | 2 (1 for a sold or ended listing) |
| `POST /api/v1/reverb/product` | One catalog product by slug or link: brand, model, finishes, years, specs, categories, review count and rating, Price Guide ids | 1 |
| `POST /api/v1/reverb/product-listings` | The live listings of one catalog product, by condition, with counts per condition; 30 a page | 1 |
| `POST /api/v1/reverb/price-guide-search` | Catalog products by name for the Price Guide, most sold first, with the estimated value range for Good and Mint condition and their Price Guide ids | 1 |
| `POST /api/v1/reverb/price-guide` | The estimated value Reverb's Price Guide shows for one Price Guide id: low / middle / high per used condition, now and 30 days ago | 1 |
| `POST /api/v1/reverb/price-guide-transactions` | Completed sales in Reverb's Price Guide, newest first: date, condition, item price; 20 a page (up to 50) | 1 |
| `POST /api/v1/reverb/price-guide-history` | Monthly sales and average item price as Reverb's Price Guide chart shows them | 1 |
| `POST /api/v1/reverb/shop` | One shop by storefront slug or link: country, badges, rating, feedback count, return windows, live listing count; business shops also name, city, region, description | 2 |
| `POST /api/v1/reverb/shop-listings` | A shop's live, sold or all listings; 45 a page | 1 |
| `POST /api/v1/reverb/seller-feedback` | Feedback a shop's owner received, newest first: rating, message, date, item title, role; 10 a page (up to 50) | 2 |
| `POST /api/v1/reverb/product-reviews` | Reviews of one catalog product, 5 a page in Reverb's order, with the rating distribution | 1 by `product_id`; 2 by slug or link |
| `POST /api/v1/reverb/suggestions` | The search suggestions Reverb shows for the start of a search | 1 |
| `POST /api/v1/reverb/brands` | Reverb's brand directory, A to Z (about 995 makes), optionally filtered | 1 |
| `POST /api/v1/reverb/categories` | Reverb's category tree with live listing counts for the shipping region | 1 |

## Workflow

1. **Find listings.** `/search` with `query` and filters (`make` slugs from `/brands`, `product_type` and `category` slugs from `/categories`, or the `filter` tokens of the answer's `facets`). Each row carries `listing_id` (the input of `/listing`), `product.slug` (the input of `/product` and `/product-listings`) and `shop.slug` (the input of `/shop`, `/shop-listings` and `/seller-feedback`).
2. **Read one listing.** `/listing` with `id` for the price, condition, specs, shipping and shop, plus its `price_guide_id`. A sold or ended listing answers `live` false with no price (1 credit).
3. **One product.** `/product` with `slug` for the catalog entry and its `price_guide_ids`; `/product-listings` with the same `slug` for its live listings, by `condition`; `/product-reviews` with `product_id` (1 credit) for its reviews.
4. **Price Guide.** `/price-guide-search` with a product name, or the `price_guide_ids` of `/product` or `/listing`; then `/price-guide` for the estimated value, `/price-guide-transactions` for the completed sales and `/price-guide-history` for the monthly averages, all with `price_guide_id`.
5. **Shops.** `/shop` with the storefront `slug`; `/shop-listings` with the same `slug` and `status`; `/seller-feedback` with the same `slug`.
6. **Help with words.** `/suggestions` with the start of a search; `/brands` with part of a make name; `/categories` for the tree.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `currency` | every endpoint except product, seller-feedback, product-reviews, brands | `USD` (default), `GBP`, `EUR`, `JPY`, `AUD`, `CAD`: Reverb converts each price to it |
| `shipping_region` | same | The buyer's country as a 2-letter code (`US`, `GB`, `DE`, `JP`, `AU`, `CA` ...) or `US_CON` (Continental U.S., the default). Shipping and totals are Reverb's for this country. A multi-country region (`EU`, `XX`) is refused (400); use `GB`, not `UK` |
| `language` | same | `en` (default), `de`, `fr`, `es`, `it`, `ja`: Reverb's condition names and filter labels; titles stay as written |
| `query` | search | Keywords, up to 200 characters, e.g. `fender stratocaster`. Optional when a filter is sent |
| `sort` | search | `best_match` (default), `newest`, `price_low`, `price_high` |
| `condition` | search | One of `new`, `used`, `brand-new`, `mint-inventory`, `b-stock`, `mint`, `excellent`, `very-good`, `good`, `fair`, `poor`, `non-functioning` |
| `make` | search | Up to 5 brand slugs (`brands[].slug`), e.g. `fender` |
| `product_type`, `category` | search | A root category slug (`categories[].slug`, e.g. `effects-and-pedals`) and, with it, a subcategory slug (`subcategories[].slug`, e.g. `distortion`) |
| `price_min`, `price_max` | search | Price bounds in `currency` |
| `year_min`, `year_max` | search | Model years, 1800-2100 |
| `item_region` | search | Seller location: a 2-letter country code or `US_CON` |
| `country_of_origin` | search | Where the item was made: a 2-letter country code |
| `deals`, `on_sale`, `free_shipping`, `free_expedited_shipping`, `accepts_offers`, `local_pickup`, `preferred_seller`, `handmade` | search | `true` to keep only those listings (`deals` = Reverb's Deals and Steals) |
| `sold` | search | `true`: listings Reverb shows as sold, with the list price as shown and no sale date |
| `filters` | search | Up to 12 filter tokens exactly as `facets[].values[].filter` gives them (e.g. `decades=1970s`); a field and a token for the same parameter is refused |
| `page` | search | 1-166, 60 listings each |
| `id` | listing (send `id` or `url`) | A listing id (`listings[].listing_id`, digits, e.g. `95766244`) |
| `url` | listing, product, product-listings, shop, shop-listings, seller-feedback, product-reviews | A reverb.com listing, product or shop link, instead of the id or slug |
| `slug` | product, product-listings, product-reviews (send `slug` or `url`) | A product slug (`product.slug`, e.g. `boss-ds-1-distortion`) |
| `condition` | product-listings | `all` (default), `new`, `used` (used and B-Stock), or one condition |
| `sort` | product-listings | `default` (Reverb's own order), `price_low`, `price_high` |
| `page` | product-listings | 30 listings each |
| `query` | price-guide-search (required) | A product name or model, e.g. `boss ds-1` |
| `page`, `page_size` | price-guide-search | Products per page 1-24 (default 9) |
| `price_guide_id` | price-guide, price-guide-transactions, price-guide-history (required) | A Price Guide id (`price_guide_ids` of price-guide-search, product or listing; e.g. `881` = Boss DS-1) |
| `conditions` | price-guide, price-guide-transactions, price-guide-history | Up to 6 of `mint`, `excellent`, `very-good`, `good`, `fair`, `poor` (default the first four, as Reverb's Price Guide shows) |
| `country` | price-guide-search, price-guide, price-guide-transactions, price-guide-history | Seller country of the sales the Price Guide uses, 2 letters (default `US`, where nearly all of its sales are) |
| `since` | price-guide-transactions, price-guide-history | `YYYY-MM-DD` from 2010-01-01; for history the first month (default two years back) |
| `page`, `page_size` | price-guide-transactions | Sales per page 1-50 (default 20) |
| `slug` | shop, shop-listings, seller-feedback (send `slug` or `url`) | A shop's storefront slug (`shop.slug`, e.g. `guitarpedalshoppe`) |
| `status` | shop-listings | `live` (default), `sold` (sold and ended) or `all` |
| `page` | shop-listings | 45 listings each |
| `type` | seller-feedback | `all` (default), `as_seller`, `as_buyer`: feedback the shop's owner received in that role |
| `page`, `page_size` | seller-feedback | Entries per page 1-50 (default 10) |
| `product_id` | product-reviews (send `product_id`, `slug` or `url`) | A product id (`product.product_id`, e.g. `61`); 1 credit instead of 2 |
| `verified_only` | product-reviews | `true`: only reviews Reverb marks as purchased on Reverb |
| `page` | product-reviews | 5 reviews each |
| `query` | suggestions (required) | The start of a search, up to 100 characters, e.g. `fender jazz` |
| `query` | brands | Makes whose name or slug contains this text; without it, the whole directory |

`/categories` takes only the market parameters.

## Examples

### Search

`/search` with `{"query": "fender stratocaster", "condition": "used", "sort": "price_low"}`: `total` 18,589, `total_pages` 166, 60 a page, 15 promoted (`bumped`) rows on page 1, with 13 facet groups (category, deals, condition, location, price, brand, decades, year, show only, buying options, country of origin, ships to, seller location). The cheapest row was a Fender hex wrench that matched the words, not a guitar: add `product_type` `electric-guitars` to keep guitars. That row, abridged, as shown by Reverb:

```json
{
  "position": 1,
  "listing_id": "87495932",
  "make": "Fender",
  "condition": { "slug": "excellent", "label": "Excellent" },
  "state": "live",
  "listing_type": "BUY_IT_NOW",
  "bumped": false,
  "price": 1.99,
  "currency": "USD",
  "original_price": 4.99,
  "price_ribbon": "61% price drop",
  "price_ribbon_reason": "PRICE_DROP",
  "typical_new_price_display": "$3.99",
  "shipping": [{ "method": "SHIPPED", "price": 7.75, "currency": "USD", "carrier_calculated": false }],
  "local_pickup": true,
  "offers_enabled": false,
  "categories": ["accessories", "tools"],
  "shop": { "shop_id": "218385", "slug": "andreas-gear-garage-8", "country": "US", "business": true, "preferred_seller": true, "feedback_count": 2110, "rating_percent": 99 }
}
```

### Listing

`/listing` with `{"id": "95766244"}`. Abridged, as shown by Reverb:

```json
{
  "currency": "USD",
  "shipping_region": "US_CON",
  "live": true,
  "listing_id": "95766244",
  "title": "Fender Stratocaster",
  "state": "live",
  "listing_type": "BUY_IT_NOW",
  "make": "Fender",
  "model": "Stratocaster",
  "condition": { "slug": "very-good", "label": "Very Good" },
  "offers_enabled": false,
  "views": 1613,
  "watchers": 14,
  "product": { "product_id": "94122", "slug": "fender-player-stratocaster-hss-2018", "title": "Fender Player Stratocaster HSS" },
  "price_guide_id": "195788",
  "price": 501.49,
  "original_price": 589.99,
  "price_ribbon": "$88.50 off",
  "price_ribbon_reason": "SALE",
  "typical_new_price_display": "$709.99",
  "reverb_estimate_middle": { "amount": 490, "currency": "USD" },
  "shipping": [{ "method": "SHIPPED", "price": 89.99, "currency": "USD" }],
  "local_pickup": true,
  "shop": { "shop_id": "44156", "slug": "guitarpedalshoppe", "country": "US", "business": true, "preferred_seller": true, "rating_percent": 98, "feedback_count": 11143, "return_policy": { "new_days": 3, "used_days": 3 } }
}
```

USD 501.49 is the sale price and USD 589.99 the price before the sale, both as shown by Reverb; USD 490 is Reverb's own estimate for the listing, as shown. The answer also carries `specs` (25 rows), `categories`, `breadcrumbs`, `signals`, `description` and `images`.

### Price Guide

`/price-guide-search` with `{"query": "boss ds-1"}`: `total` 15 products, 9 a page, most sold first; the first is Boss DS-1 Distortion (`product_id` 61, `price_guide_ids` ["881"]) with an estimated value of USD 30-40 in Good and USD 42-52 in Mint condition, as shown by Reverb.

`/price-guide` with `{"price_guide_id": 881}`. One condition, as shown by Reverb:

```json
{
  "condition": "mint",
  "shown": true,
  "low": 42,
  "middle": 47,
  "high": 52,
  "low_30_days_ago": 49,
  "middle_30_days_ago": 54,
  "high_30_days_ago": 59,
  "currency": "USD"
}
```

The same answer gave Excellent USD 35 / 40 / 44, Very Good USD 34 / 38 / 43 and Good USD 30 / 35 / 40: the estimated value as shown by Reverb, not Scavio's figure.

`/price-guide-transactions` with `{"price_guide_id": 881}`: `total` 10,534 completed US sales in Mint, Excellent, Very Good and Good condition, 20 a page, newest first. One row:

```json
{ "date": "2026-12-03T19:52:02.000Z", "condition": "Excellent", "price": 50, "price_display": "$50", "currency": "USD", "listing_id": "100236713" }
```

`/price-guide-history` with `{"price_guide_id": 881}`: 25 months from 2024-12, from 115 sales at an average of USD 43.91 in December 2024 to 52 sales at USD 38.09 in November 2026 (December 2026 had 5 sales so far). The prices are item prices as Reverb's Price Guide shows them, shipping and tax excluded.

### Product, listings and reviews

`/product` with `{"slug": "boss-ds-1-distortion"}`: Boss DS-1 Distortion, model "DS-1 Distortion (Silver Label)", finish Orange, years 1994 - 2026, category Distortion under effects-and-pedals, `reviews` {`count` 248, `average_rating` 4.7}, `price_guide_ids` [{`price_guide_id` "881"}]. `/product-listings` with `{"slug": "boss-ds-1-distortion", "condition": "used"}`: `total` 217 used of 331 live listings (114 new), counts per condition (Mint 6, Excellent 86, Very Good 99, Good 25, Fair 1), 30 a page. `/product-reviews` with `{"product_id": 61}`: 248 reviews averaging 4.7 (197 five-star, 34 four, 7 three, 3 two, 7 one), 5 a page. One review, abridged:

```json
{ "review_id": "102472", "title": "A Mandatory Pedal", "rating": 5, "date": "2019-08-09T18:11:26Z", "helpful_votes": 27, "verified_purchase": false }
```

### Shops and feedback

`/shop` with `{"slug": "guitarpedalshoppe"}`: a business shop and physical store in the US, Preferred Seller and Quick Shipper, 98% from 11,143 feedback, returns within 3 days for new and used items, 1,091 live listings that ship to the Continental U.S.; as a business shop it also carries its name, city, region and description. `/shop-listings` with the same `slug`: `total` 1,091 live listings, 45 a page. `/seller-feedback` with the same `slug`: `total` 11,143, 10 a page. One row:

```json
{ "rating": 5, "message": "Great seller! And great deal!", "date": "2026-12-04T20:18:25.000Z", "item_title": "Pre-Owned TRex CompNova", "received_as": "seller" }
```

### Directories

`/suggestions` with `{"query": "fender jazz"}`: 7 suggestions (fender jazz bass, fender jazz bass v, fender jazz bass 60s ...), each with the id of a live listing Reverb pairs with it. `/brands` with `{"query": "fender"}`: Fender (slug `fender`) out of 995 makes. `/categories`: 16 root categories with live listing counts for the Continental U.S., from Accessories (665,720) to Recorded Music (1); Effects and Pedals counted 188,007 listings in 28 subcategories.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def reverb(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/reverb/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Find the product in Reverb's Price Guide (1 credit)
p = reverb("price-guide-search", {"query": "boss ds-1"})["data"]["products"][0]
pg_id = p["price_guide_ids"][0]

# 2. The estimated value as shown by Reverb, per condition (1 credit)
for e in reverb("price-guide", {"price_guide_id": pg_id})["data"]["estimates"]:
    print(e["condition"], e["low"], e["middle"], e["high"], e["currency"])

# 3. The latest completed sales in the Price Guide (1 credit)
tx = reverb("price-guide-transactions", {"price_guide_id": pg_id, "page_size": 10})["data"]
print(tx["total"], [(t["date"][:10], t["condition"], t["price"]) for t in tx["transactions"]])

# 4. Used listings of the same product, priced for a UK buyer in pounds (1 credit)
pl = reverb("product-listings", {"slug": p["slug"], "condition": "used", "currency": "GBP", "shipping_region": "GB"})["data"]
print(pl["total"], [(x["condition"]["label"], x["price"]) for x in pl["listings"][:5]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Answers priced for a buyer echo `currency`, `shipping_region` and `language`, and every answer carries `notes` that restate the limits.

- **listing row** (search, product-listings, shop-listings) - `position`, `listing_id`, `title`, `url`, `make`, `model`, `finish`, `upc`, `condition` {`slug`, `label`}, `state` (`live`, `ordered`, `sold_out`, `ended`), `status`, `listing_type`, `published_at`, `bumped` (promoted by its seller), `price`, `price_display`, `currency`, `original_price`, `original_price_display`, `price_ribbon`, `price_ribbon_reason` (on sale or a price drop, as shown), `typical_new_price_display`, `reverb_estimate_middle` {`amount`, `currency`} (Reverb's own estimate, as shown), `shipping[]` {`method`, `price`, `price_display`, `currency`, `carrier_calculated`, `regional`}, `free_expedited_shipping`, `local_pickup`, `local_pickup_only`, `offers_enabled`, `sold_as_is`, `inventory`, `on_preorder`, `product` {`product_id`, `slug`, `url`}, `brand_slug`, `categories`, `image`, `images`, `shop` (search and product-listings).
- **shop** (in rows, listing and `/shop`) - `shop_id`, `slug`, `url`, `country`, `business`, `preferred_seller`, `quick_shipper`, `quick_responder`, `feedback_count`, `rating_percent`, `return_policy` {`new_days`, `used_days`}; business shops also `name`, `city`, `region`. `/shop` adds `physical_store`, `on_vacation`, `description` (business shops), `live_listings`; `/listing` adds `joined`, `on_vacation`.
- **search** - `query`, `executed_query`, `spell_corrected`, `sort`, `applied`, `total`, `page`, `page_size` (60), `total_pages`, `max_page` (166), `has_more`, `count`, `listings[]`, `facets[]` {`key`, `label`, `type`, `values[]` {`slug`, `name`, `count`, `selected`, `filter`, `subcategories`}}, `sorts[]` {`label`, `value`, `selected`} (the sorts Reverb offers).
- **listing** - `requested_id`, `live`, the listing row fields, `max_buyer_quantity`, `description` (the seller's text, e-mail addresses and phone numbers removed), `specs[]` {`name`, `value`, `type`}, `categories[]` {`name`, `slug`, `root_slug`}, `breadcrumbs`, `signals[]` {`name`, `title`, `detail`}, `views`, `watchers`, `offers`, `product` {`product_id`, `slug`, `title`, `url`}, `price_guide_id`, `images`, `shop`, `priced`. A sold or ended listing: `live` false with the title, images and catalog product only.
- **product** - `requested_slug`, `product_id`, `slug`, `title`, `url`, `brand` {`name`, `slug`}, `model`, `finishes`, `year`, `made_in`, `generic`, `categories[]`, `breadcrumbs`, `specs[]`, `price_guide_ids[]` {`price_guide_id`, `name`}, `reviews` {`count`, `average_rating`}, `images`.
- **product-listings** - `slug`, `condition`, `sort`, `total`, `page`, `page_size` (30), `has_more`, `count`, `listings[]`, `condition_counts[]` {`condition`, `label`, `count`}.
- **price-guide-search** - `query`, `country`, `total`, `page`, `page_size`, `has_more`, `count`, `products[]` {`position`, `product_id`, `slug`, `title`, `url`, `brand`, `finishes`, `price_guide_ids`, `image`, `estimated_value[]` {`condition` (good, mint), `low`, `high`, `currency`}}.
- **price-guide** - `price_guide_id`, `country`, `estimates_shown`, `estimates[]` {`condition`, `shown`, `low`, `middle`, `high`, `low_30_days_ago`, `middle_30_days_ago`, `high_30_days_ago`, `currency`}.
- **price-guide-transactions** - `price_guide_id`, `conditions`, `country`, `since`, `total`, `page`, `page_size`, `has_more`, `count`, `transactions[]` {`date`, `condition`, `price`, `price_display`, `currency`, `listing_id`}. No buyer or seller.
- **price-guide-history** - `price_guide_id`, `conditions`, `country`, `since`, `count`, `months[]` {`month`, `sales`, `average_price`, `average_price_display`, `currency`} (months without sales are absent).
- **shop-listings** - `slug`, `status`, `total`, `page`, `page_size` (45), `has_more`, `count`, `listings[]`. With `status` sold or all, Reverb's shop page lists live, sold and ended listings together and `total` counts all of them; `sold` keeps the sold and ended rows of that page, so a page can hold fewer than 45 rows, or none. Each row's `state` says which.
- **seller-feedback** - `slug`, `shop_id`, `type`, `rating_percent`, `feedback_count`, `total`, `page`, `page_size`, `has_more`, `count`, `feedback[]` {`rating` (1-5), `message`, `date`, `item_title`, `received_as` (`seller` or `buyer`)}.
- **product-reviews** - `product_id`, `slug`, `verified_only`, `review_count`, `average_rating`, `ratings[]` {`rating`, `count`}, `total`, `page`, `page_size` (5), `has_more`, `count`, `reviews[]` {`review_id`, `title`, `body`, `rating`, `date`, `helpful_votes`, `verified_purchase`}.
- **suggestions** - `query`, `count`, `suggestions[]` {`query`, `listing_ids`}.
- **brands** - `query`, `total`, `count`, `brands[]` {`name`, `slug`, `url`}.
- **categories** - `count`, `categories[]` {`slug`, `name`, `count`, `filter`, `subcategories[]` {`slug`, `name`, `count`, `filter`}}.

## Guardrails

- Name it "Reverb (reverb.com, the music gear marketplace)" on first mention, and give every price with its currency and the buyer country it was priced for.
- Prices: prices, sale prices, price ribbons, shipping, `typical_new_price_display`, `reverb_estimate_middle`, ratings and counts are "as shown by Reverb" at the `fetched_at` time. Never compute a "real" price, discount or saving, and never call a listing the cheapest, a bargain or underpriced.
- Price Guide: describe `price_guide` values only as "the estimated value as shown by Reverb". Never present them as what the gear is worth, a fair price, an appraisal or Scavio's figure. `price_guide_transactions` rows are completed sales as Reverb's Price Guide shows them (item price, shipping and tax excluded); `price_guide_history` gives monthly counts and averages as Reverb's chart shows them.
- Sold listings: the price of a sold row in `/search` or `/shop-listings` is the list price as shown, not a confirmed sale amount, and carries no sale date. Say so whenever you quote one.
- Lists: say that search stops at 166 pages (about 9,960 results), that promoted (`bumped`) listings are mixed into pages, and that totals and listings depend on the shipping region.
- People: refer to private shops by storefront slug and shop id only. Never try to find a seller's name, location or contact details, never join a shop to a person, and never identify a buyer, a feedback author or a reviewer.
- Use: keep every use descriptive - answering the user's own question about a listing, a product, its Price Guide entry or a shop at the moment they ask. Reverb's terms of use prohibit using any robot, spider, scraper or other automated means to access Reverb without its prior express written permission. Do not store the answers, build a collection of listings, prices or sales from them, republish or resell them, track prices over time, or feed them into any model or dataset. Scavio does not store Reverb data: each call fetches the public page at the moment the request asks for it, with no response cache. Read Reverb's current terms for your use case and get your own advice. This is not legal advice.
- Links and content: refer to listings by title and id, and to shops by slug; do not republish photos, descriptions, feedback messages or review text.
- Never fabricate prices, estimates, sales, ratings, counts, ids or labels. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a `currency`, `language`, `sort`, `condition`, `status` or `type` value not in the lists (the error lists the allowed values); a `shipping_region` that is not one country (`EU`, `XX`, `UK`) or a region Reverb refuses; more than one `condition` on search; `category` without its `product_type`; `price_min` above `price_max`; more than 5 `make`s or 12 `filters`; a filter token not taken from `facets`; a parameter sent both as a field and as a filter token; a `page` or `page_size` out of range; no `id` or `url` on listing; neither or both of `slug` and `url` (or `product_id`) where one is required; an id, slug or link that is not a Reverb listing, product or shop; a `since` that is not `YYYY-MM-DD` from 2010-01-01; a missing `query` on price-guide-search or suggestions; a missing `price_guide_id`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown listing, product, Price Guide entry or shop.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api).
- `502` and `503` mean Reverb data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- A search with no match, a page past the last, an unknown product slug on product-listings or a shop that does not ship to the region returns an empty list, not an error.
- Search, product-listings, the Price Guide, shop-listings, suggestions and categories usually answer in 1-4 seconds; listing, product, shop, seller-feedback, brands and product reviews by slug in 4-18 seconds. Allow a client timeout of at least 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.reverb.search({ query: "fender stratocaster", condition: "used", sort: "price_low" });
const { data: item } = await scavio.reverb.listing({ id: "95766244" });
const { data: guide } = await scavio.reverb.priceGuide({ price_guide_id: 881 });
const { data: sales } = await scavio.reverb.priceGuideTransactions({ price_guide_id: 881 });
const { data: shop } = await scavio.reverb.shopListings({ slug: "guitarpedalshoppe" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.reverb.search(...)`, `listing`, `product`, `product_listings`, `price_guide_search`, `price_guide`, `price_guide_transactions`, `price_guide_history`, `shop`, `shop_listings`, `seller_feedback`, `product_reviews`, `suggestions`, `brands` and `categories`, with the same parameter names as keyword arguments (in JavaScript, `productListings`, `priceGuideSearch`, `priceGuide`, `priceGuideTransactions`, `priceGuideHistory`, `shopListings`, `sellerFeedback` and `productReviews`).

## MCP

The Scavio MCP server exposes all 15 endpoints as tools: `search_reverb`, `get_reverb_listing`, `get_reverb_product`, `get_reverb_product_listings`, `search_reverb_price_guide`, `get_reverb_price_guide`, `get_reverb_price_guide_transactions`, `get_reverb_price_guide_history`, `get_reverb_shop`, `get_reverb_shop_listings`, `get_reverb_seller_feedback`, `get_reverb_product_reviews`, `get_reverb_suggestions`, `get_reverb_brands` and `get_reverb_categories`. Reverb is opt-in: add `reverb` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,reverb"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/reverb-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api), [listing](https://scavio.dev/docs/reverb-listing?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api), [product](https://scavio.dev/docs/reverb-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api), [product listings](https://scavio.dev/docs/reverb-product-listings?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api), [Price Guide search](https://scavio.dev/docs/reverb-price-guide-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api), [Price Guide](https://scavio.dev/docs/reverb-price-guide?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api), [Price Guide transactions](https://scavio.dev/docs/reverb-price-guide-transactions?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api), [Price Guide history](https://scavio.dev/docs/reverb-price-guide-history?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api), [shop](https://scavio.dev/docs/reverb-shop?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api), [shop listings](https://scavio.dev/docs/reverb-shop-listings?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api), [seller feedback](https://scavio.dev/docs/reverb-seller-feedback?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api), [product reviews](https://scavio.dev/docs/reverb-product-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api), [suggestions](https://scavio.dev/docs/reverb-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api), [brands](https://scavio.dev/docs/reverb-brands?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api), [categories](https://scavio.dev/docs/reverb-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api). Platform page: [scavio.dev/reverb-api](https://scavio.dev/reverb-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=reverb-price-guide-api).
