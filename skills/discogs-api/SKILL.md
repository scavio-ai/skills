---
name: discogs-api
description: Discogs API for Discogs (discogs.com, the music database and record marketplace for vinyl, CDs and cassettes; one global site, visitor figures in US dollars, each offer in the seller's own currency) - what a release is and what it is listed at on the Discogs marketplace, as shown by Discogs to a visitor without an account - the tracklist, formats, labels and catalogue numbers, barcodes and matrix runouts, credits, have / want and rating, the Statistics box of the release page (last sold date, lowest / median / highest sold, as shown by Discogs) and the offers with media and sleeve grade, price, shipping and seller (on 2026-12-05 the UK 7-inch of Rick Astley's Never Gonna Give You Up, release 249504, showed 117 copies for sale from USD 0.65 and a Statistics box of USD 0.45 lowest, USD 2.58 median and USD 11.69 highest sold; the master release of Nirvana's Nevermind counted 893 versions and 3,506 copies for sale) with database search by keywords, type, format, genre, style, country, year and decade, 25 a page; one release; one master release with its first 40 versions; the offers for one release with sort, grade, ships-from and currency filters; one marketplace listing; marketplace search (the first 25 listings with the total); one artist or label with the first 25 of its discography; a seller's storefront; a seller's feedback. 10 endpoints, 1 credit each. No sales history, no price-history chart, no buyer names.
version: 1.0.0
tags: discogs, discogs-com, discogs-api, discogs-marketplace, discogs-marketplace-api, discogs-releases, discogs-search, discogs-master-releases, discogs-artists, discogs-labels, discogs-listings, discogs-sellers, discogs-feedback, discogs-statistics, vinyl, vinyl-records, records, cds, cassettes, record-prices, music-database, record-marketplace, tracklists, catalogue-numbers, barcodes, media-condition, seller-feedback, marketplace, usd, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/discogs-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=discogs-api
---

# Discogs API - Record Prices, Marketplace Listings, Releases, Sellers

Read Discogs (discogs.com, the music database and record marketplace for vinyl, CDs and cassettes): database search, one release, one master release, the offers for one release, one marketplace listing, marketplace search, one artist, one label, a seller's storefront and a seller's feedback. All 10 endpoints return structured JSON and cost 1 credit each.

**The job this skill is for: what a record is - the exact pressing - and what it is listed at on the Discogs marketplace, as shown by Discogs.** `/release` carries the tracklist, formats, labels with catalogue numbers, identifiers (barcode, matrix / runout, label code), credits, `community` {`have`, `want`, `rating_average`, `rating_count`}, `marketplace` {`for_sale_count`, `lowest_price`} and `statistics` {`last_sold`, `lowest_sold`, `median_sold`, `highest_sold`}, the release page's Statistics box. `/release-listings` lists the offers for that release, each with `media_condition`, `sleeve_condition`, `price` and `currency` (the seller's own), `shipping`, `about_total_usd` and the seller's username and rating.

Six limits shape every answer, so say them plainly:
- **Values are as shown by Discogs.** Discogs shows a visitor without an account its figures in US dollars: `lowest_price`, the Statistics box and every USD conversion are Discogs' own. Each offer is priced in the seller's own currency; `about_total_usd` and `price_usd` are Discogs' conversions. Scavio computes no price, value or saving. Report them as "as shown by Discogs", with the `fetched_at` time.
- **The Statistics box is a summary, not a sales history.** `statistics` is the last sold date and the lowest, median and highest sold price exactly as the release page shows them. The full sales history needs a Discogs login and is not returned; there is no price-history chart either.
- **Master versions: the first 40.** `/master` returns the first 40 versions (oldest first) with `versions_total`. For later versions, use `/search` with `type` `release` and the title.
- **Discography: the first 25.** `/artist` and `/label` return the first 25 of the discography (artist: main releases, oldest first; label: by catalogue number) with the total. For more, use `/search` with `type` `release` and the artist or label name.
- **Marketplace search: the first 25 listings only.** `/marketplace-search` returns the first 25 listings of the result with the `total`; later pages are not available. Narrow with filters, or use `/release-listings` for every offer on one release (paged, up to 250 a page). Its rows can be other releases that match the words: check `release.title` on each row.
- **Sellers by username only, never buyers.** Sellers are returned by their public Discogs username and id with Discogs' rating figures, payment methods and ships-from country; the business name and registration id only when Discogs shows its Business Seller block. Feedback rows carry the rating, comment and dates, never the buyer. No avatars, no seller location text, no seller terms, no street address or phone.

Not available: the sales history (login only), the price-history chart, versions past the first 40, discography past the first 25, marketplace search past its first 25 listings, a display currency other than USD, and a period filter on feedback (the 3 / 6 / 12-month counts come back in `recent`).

Discogs runs a developer API that needs a registered app for most uses, with per-minute limits. This skill reads the public pages on request instead, with no account.

See also: `ebay-product-data` for eBay listings; `bonanza-marketplace-api` and `ebid-auction-api` for other marketplaces of independent sellers.

## When to trigger

Use this skill when the user asks to:
- Search the Discogs database by artist, title, label, catalogue number or barcode, filtered by type (release, master, artist, label), format, genre, style, country, year or decade
- Identify a pressing: one release's tracklist, formats, labels and catalogue numbers, barcode and matrix / runout identifiers, credits and notes
- Read a release's have / want, rating, copies for sale, lowest price and Statistics box (last sold, lowest / median / highest sold), as shown by Discogs
- Open a master release and its versions, with have / want, rating and copies for sale
- List the marketplace offers for one release, sorted by price, grade, listing date or seller, filtered by ships-from country, media grade or seller currency
- Read one marketplace listing: grades, price, shipping, listing date, the seller's comments and the release it belongs to
- Search the marketplace across sellers by keywords, format, media grade, ships-from country or style
- Read an artist's or a label's profile and the first 25 of its discography
- Open a seller's storefront and inventory, or read a seller's feedback counts and comments

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=discogs-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=discogs-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Discogs call costs 1 credit, so 50 credits cover 50 searches or release reads.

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
| `POST /api/v1/discogs/search` | The Discogs database by keywords and filters (type, format, genre, style, country, year, decade), 7 sorts, 25 a page, with facets. No prices on search rows | 1 |
| `POST /api/v1/discogs/release` | One release: tracklist, formats, labels and catalogue numbers, identifiers, credits, notes, have / want, rating, copies for sale with the lowest price, and the Statistics box as shown by Discogs | 1 |
| `POST /api/v1/discogs/master` | One master release (all versions of a recording): tracklist, have / want, rating, copies for sale with the lowest price, the key release and the first 40 versions | 1 |
| `POST /api/v1/discogs/release-listings` | The marketplace offers for one release: grades, price in the seller's currency, shipping, Discogs' USD estimate, seller; 8 sorts, 25-250 a page, ships-from / grade / currency filters | 1 |
| `POST /api/v1/discogs/listing` | One marketplace listing: grades, price, shipping, listed date, comments, availability, seller, the release with its identifiers, and the seller's latest feedback | 1 |
| `POST /api/v1/discogs/marketplace-search` | Items for sale from every seller by keywords and filters (format, grade, ships from, style): the first 25 listings with the total, facets and price / year buckets | 1 |
| `POST /api/v1/discogs/artist` | One artist: profile, real name, aliases, members, groups, name variations, copies for sale, discography counts and the first 25 main releases | 1 |
| `POST /api/v1/discogs/label` | One label: profile, business contacts as Discogs lists them, parent and sub-labels, copies for sale and the first 25 releases by catalogue number | 1 |
| `POST /api/v1/discogs/seller` | A seller's storefront: rating, ratings count, payment methods, ships from, Business Seller name, inventory total and listings (25-250 a page), 14 sorts, format / genre / style filters | 1 |
| `POST /api/v1/discogs/seller-feedback` | A seller's feedback: all / positive / neutral / negative counts, 3 / 6 / 12-month counts, 50 rows a page with rating, comment and dates; filter by rating | 1 |

## Workflow

1. **Find the record.** `/search` with `query` (and `type` `release` or `master`, `format` such as `Vinyl`). Each row carries `release_id` or `master_id` (the input of `/release` or `/master`); artist and label rows carry `artist_id` or `label_id`.
2. **Pick the pressing.** `/master` with `master_id` lists the first 40 versions, each with country, date, formats and catalogue numbers; take the `release_id` of the version the user means.
3. **Read the release.** `/release` with `release_id` for the identifiers, the copies for sale with the lowest price and the Statistics box.
4. **See the offers.** `/release-listings` with the same `release_id`, `sort` `price_asc`, and `condition`, `ships_from` or `currency` to narrow. Each offer carries `listing_id` (the input of `/listing`) and `seller.username`.
5. **Sellers.** `/seller` with `seller.username` for the storefront and inventory; `/seller-feedback` with the same username for the feedback.
6. **Across releases.** `/marketplace-search` with keywords and filters for the first 25 items for sale from every seller; `/artist` and `/label` for profiles and the first 25 of a discography.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search, marketplace-search (send `query` or at least one filter) | Keywords as typed in the Discogs search box (artist, title, label, catalogue number, barcode), 1-200 characters, e.g. `nirvana nevermind` |
| `type` | search | `all` (default), `release`, `master`, `artist`, `label` |
| `format` | search, marketplace-search, seller | A format as Discogs lists it in facets, e.g. `Vinyl`, `CD`, `Cassette` |
| `genre` | search, seller | A genre as Discogs lists it, e.g. `Rock`, `Electronic`, `Jazz` |
| `style` | search, marketplace-search, seller | A style as Discogs lists it, e.g. `House`, `Grunge` |
| `country` | search | A release country as Discogs lists it, e.g. `UK`, `US`, `Germany` |
| `year` | search | A release year, 1860-2100 |
| `decade` | search | A decade's first year, e.g. `1990` (1890-2030) |
| `sort` | search | `relevance` (default), `title_asc`, `title_desc`, `year_asc`, `year_desc`, `have_desc` (most collected), `want_desc` (most wanted) |
| `sort` | release-listings | `listed_newest`, `listed_oldest`, `condition_best`, `condition_worst`, `seller_asc`, `seller_desc`, `price_asc`, `price_desc`; without it, Discogs' default order |
| `sort` | seller | The release-listings sorts plus `artist_asc`, `artist_desc`, `title_asc`, `title_desc`, `label_asc`, `label_desc` |
| `sort` | marketplace-search | `price_asc`, `price_desc`, `listed_newest`, `listed_oldest`; without it, newest listings first |
| `page` | search (25 a page, 1-400); release-listings, seller, seller-feedback (1-2000) | Page number |
| `per_page` | release-listings, seller | `25` (default), `50`, `100` or `250` |
| `release_id` | release, release-listings | A Discogs release id (digits, e.g. `249504`), or its discogs.com release link |
| `master_id` | master | A Discogs master release id (e.g. `13814`) |
| `listing_id` | listing | A marketplace listing id (`listings[].listing_id`, e.g. `3742297405`) |
| `artist_id` | artist | A Discogs artist id (e.g. `125246`) |
| `label_id` | label | A Discogs label id (e.g. `281`) |
| `url` | release, master, listing, artist, label, release-listings | The discogs.com link instead of the id (send one of the two) |
| `condition` | release-listings, marketplace-search | A media grade: `mint`, `near_mint`, `very_good_plus`, `very_good`, `good_plus`, `good`, `fair`, `poor` |
| `ships_from` | release-listings, marketplace-search | A seller country as Discogs writes it, e.g. `United Kingdom`, `Germany`, `United States` |
| `currency` | release-listings | Only offers priced in this seller currency: `USD`, `GBP`, `EUR`, `CAD`, `AUD`, `JPY`, `CHF`, `MXN`, `BRL`, `NZD`, `SEK`, `ZAR` |
| `username` | seller, seller-feedback (required) | A Discogs seller username (`seller.username` of an offer, e.g. `recordsale-de`), or the seller's discogs.com link |
| `rating` | seller-feedback | `positive`, `neutral` or `negative`; without it, all feedback |

Filter values for `format`, `genre`, `style`, `country` and `ships_from` are the values Discogs lists in the `facets` of a previous answer.

## Examples

### Release

`/release` with `{"release_id": 249504}`. Abridged, as shown by Discogs:

```json
{
  "release_id": 249504,
  "title": "Never Gonna Give You Up",
  "artists": [{ "name": "Rick Astley", "artist_id": 72872, "name_variation": null, "join": null }],
  "country": "UK",
  "released": "1987-07-00",
  "genres": ["Electronic", "Pop"],
  "styles": ["Euro-Disco"],
  "formats": [{ "name": "Vinyl", "quantity": 1, "descriptions": ["7\"", "45 RPM", "Single", "Stereo"], "text": "CBS Pressing" }],
  "labels": [{ "name": "RCA", "catalog_number": "PB 41447", "role": "LABEL", "label_id": 895 }],
  "identifiers": [
    { "type": "BARCODE", "description": null, "value": "5012394144777" },
    { "type": "LABEL_CODE", "description": null, "value": "LC 0316" }
  ],
  "master_id": 96559,
  "community": { "have": 4200, "want": 598, "rating_average": 3.88, "rating_count": 252 },
  "marketplace": { "for_sale_count": 117, "lowest_price": 0.65, "currency": "USD" },
  "statistics": {
    "last_sold": "2026-12-02T23:48:08-08:00",
    "lowest_sold": 0.45,
    "median_sold": 2.58,
    "highest_sold": 11.69,
    "currency": "USD"
  }
}
```

`statistics` is the release page's Statistics box as shown by Discogs: say "Discogs shows a median sold price of USD 2.58", never "the record is worth".

### Offers for one release

`/release-listings` with `{"release_id": 249504, "sort": "price_asc"}`: `total` 118 offers, 25 on page 1 (facets: 92 ship from the United Kingdom; 94 are priced in GBP). The first offer, abridged, as shown by Discogs:

```json
{
  "listing_id": 3528577817,
  "title": "Rick Astley - Never Gonna Give You Up (7\", Single, CBS)",
  "catalog_number": "PB 41447",
  "media_condition": "Very Good (VG)",
  "sleeve_condition": "No Cover",
  "price": 0.5,
  "currency": "GBP",
  "price_text": "£0.50",
  "shipping": 32,
  "shipping_text": "+£32.00",
  "about_total_usd": 42.21,
  "ships_from": "United Kingdom"
}
```

The lowest price is not the lowest total: this GBP 0.50 copy carries GBP 32.00 shipping, about USD 42.21 in all by Discogs' estimate. When `shipping` is null Discogs showed no shipping amount, and `about_total_usd` then covers the price only.

### Search, master, listing, marketplace, artist, label, seller and feedback

`/search` with `{"query": "nirvana nevermind", "type": "release", "format": "Vinyl"}`: `total` 297 releases over 12 pages, 25 a page; the first, release 7097051, is a 2015 European 180g LP reissue on DGC (424 425-1), with facets for genre, style, format, country, decade and year. `/master` with `{"master_id": 13814}`: Nirvana, Nevermind (1991), have 442,219, want 602,755, rating 4.64 from 41,626 votes, 3,506 copies for sale from USD 0.50, `versions_total` 893 with the first 40 returned. `/listing` with `{"listing_id": 3742297405}`: a 1969 German LP of Can's Monster Movie graded Good (G) / Good (G), EUR 6,585.60 plus EUR 24.90 shipping (USD 27.07 by Discogs' conversion), listed 2026-10-30, offers not allowed, from seller recordsale-de (99.82%, 399,558 ratings) shipping from Germany, with the release's matrix / runout identifiers. `/marketplace-search` with `{"query": "miles davis kind of blue", "format": "Vinyl", "sort": "price_asc"}`: `total` 2,742 items for sale, the first 25 returned, `more_on_discogs` true; price buckets (as Discogs returns them) up to 5: 49, 5 to 25: 525, 26 to 100: 1,519; the cheapest row was a 9-piece compilation box set that matched the words, not the album itself. `/artist` with `{"artist_id": 125246}`: Nirvana, 22,839 copies for sale, 130 releases, 778 appearances and 869 unofficial releases, the first 25 of the 130 main releases returned. `/label` with `{"label_id": 281}`: Blue Note, parent label Capitol Music Group, 263,548 copies for sale, 19,846 releases with the first 25 by catalogue number. `/seller` with `{"username": "recordsale-de"}`: 99.8% from 399,558 ratings, ships from Germany, PayPal, Business Seller "recordsale & musicberlin GmbH", 1,364,066 items in the inventory, 25 a page. `/seller-feedback` with `{"username": "decks.de"}`: 36,269 ratings (36,158 positive, 73 neutral, 38 negative), positive in the last 3 / 6 / 12 months 1,215 / 2,275 / 4,730, 50 rows a page, each the rating, the order date, the item count, the comment and the date it was left.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def discogs(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/discogs/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Find the pressing (1 credit)
row = discogs("search", {"query": "nirvana nevermind", "type": "release", "format": "Vinyl"})["data"]["results"][0]

# 2. Read the release (1 credit)
rel = discogs("release", {"release_id": row["release_id"]})["data"]
print(rel["title"], rel["country"], rel["marketplace"], rel["statistics"])

# 3. The offers, cheapest first (1 credit)
offers = discogs("release-listings", {"release_id": rel["release_id"], "sort": "price_asc"})["data"]
for o in offers["listings"][:5]:
    print(o["media_condition"], o["price"], o["currency"], o["shipping"], o["about_total_usd"], o["ships_from"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every `data` carries `site`, `host` and `visitor_currency` ("USD") and a `notes` list.

- **release row** (search results of type release, master versions, artist and label discography, `/master` `key_release`) - `release_id`, `title`, `url`, `artists[]` {`name`, `artist_id`, `name_variation`, `join`}, `released`, `country`, `formats[]` {`name`, `quantity`, `descriptions`, `text`}, `labels[]` {`name`, `catalog_number`, `role`, `label_id`}, `master_id`, `image`.
- **search** - `query`, `type`, `filters` {`format`, `genre`, `style`, `country`, `year`, `decade`}, `sort`, `page`, `per_page` (25), `total`, `total_pages`, `has_more`, `count`, `results[]` {`type`, then a release row; a master row (`master_id`, `title`, `url`, `artists`, `released`, `formats`, `labels`, `key_release_id`); or an artist / label row (`artist_id` or `label_id`, `name`, `url`, `profile`, `image`)}, `facets[]` {`name` (genre, style, format_name, format_description, country, decade, year, type), `values[]` {`value`, `count`}}. Search rows carry no prices.
- **release** - the release row fields plus `genres`, `styles`, `identifiers[]` {`type` (BARCODE, MATRIX_RUNOUT, LABEL_CODE, PRICE_CODE, ...), `description`, `value`}, `tracklist[]` {`position`, `title`, `duration_seconds`, `type`, `artists`, `credits`, `sub_tracks`}, `credits[]` {`name`, `role`, `name_variation`, `artist_id`, `tracks`}, `release_notes`, `data_quality`, `blocked_from_sale`, `community` {`have`, `want`, `rating_average`, `rating_count`}, `marketplace` {`for_sale_count`, `lowest_price`, `currency`}, `statistics` {`last_sold`, `lowest_sold`, `median_sold`, `highest_sold`, `currency`}, `image_count`, `videos`, `reviews_count`. `labels` includes the companies (pressed by, distributed by, ...) by `role`.
- **master** - `master_id`, `title`, `url`, `artists`, `year`, `genres`, `styles`, `master_notes`, `key_release`, `tracklist`, `community`, `marketplace` {`for_sale_count`, `lowest_price`, `currency`}, `versions_total`, `versions_count`, `versions[]` (release rows, the first 40, oldest first), `videos`, `reviews_count`.
- **offer** (release-listings, seller) - `listing_id`, `url`, `title`, `release_id`, `labels`, `catalog_number`, `media_condition`, `sleeve_condition`, `comments` (the seller's comments), `price`, `currency` (the seller's own), `price_text`, `shipping`, `shipping_text`, `about_total_usd` (Discogs' "about $X": price plus shipping, converted to USD by Discogs), `seller` {`username`, `seller_id`, `rating_percent`, `ratings_count`}, `ships_from`, `release_community` {`rating_average`, `have`, `want`}.
- **release-listings** - `release_id`, `release_title`, `sort`, `page`, `per_page`, `filters` {`ships_from`, `condition`, `currency`}, `total`, `from`, `to`, `has_more`, `count`, `listings[]` (offers), `facets[]` {`name` (Ships From, Currency, Media Condition, ...), `values[]` {`value`, `count`}}.
- **listing** - `listing_id`, `url`, `media_condition`, `sleeve_condition`, `price`, `currency` (the seller's), `shipping` {`price`, `currency`, `price_usd`, `free_shipping_minimum`}, `listed_at`, `comments`, `offers_allowed`, `is_deal`, `available`, `unavailable_reason`, `photo_count`, `seller` {`username`, `seller_id`, `rating_percent`, `ratings_count`}, `ships_from`, `release` {release row fields, `format_summary`, `community` {`rating_average`, `rating_count`}, `for_sale_count`, `identifiers`}, `tracklist`, `seller_feedback_total`, `seller_recent_feedback[]` {`rating`, `comment`, `date`}.
- **marketplace-search** - `query`, `filters` {`format`, `condition`, `ships_from`, `style`}, `sort`, `total`, `count` (up to 25), `more_on_discogs`, `listings[]` {the listing fields above, `price_usd`, `release` {`release_id`, `title`, `url`, `artists`, `released`, `country`, `format_summary`, `labels`, `image`}}, `facets[]` {`name` (currency, formatName, formatDescription, genre, style, mediaCondition, sleeveCondition, shipsFrom, shipsFromRegion, year, ...), `values[]`}, `price_buckets[]` and `year_buckets[]` {`from`, `to`, `count`}.
- **artist** - `artist_id`, `name`, `real_name`, `url`, `profile`, `urls`, `name_variations`, `aliases[]`, `groups[]`, `members[]` {`artist_id`, `name`, `active`}, `image`, `image_count`, `marketplace` {`for_sale_count`}, `discography_stats` {`releases`, `appearances`, `unofficial`, `credits`: {`count`, `types[]` {`value`, `count`}}}, `discography_total`, `discography_count`, `discography[]` {`release_type`, `versions_count`, `release` (a release row)} (the first 25), `discography_formats`, `videos`.
- **label** - `label_id`, `name`, `url`, `profile`, `contact_info`, `manufacturer_contact`, `manufacturer_eu_contact` (the label's business contacts as Discogs lists them), `parent_label` {`label_id`, `name`}, `sub_labels[]`, `urls`, `data_quality`, `image`, `image_count`, `marketplace` {`for_sale_count`}, `releases_total`, `releases_count`, `releases[]` {`catalog_number`, `versions_count`, `release` (a release row)} (the first 25), `facets` {`country`, `format`, `genre`, `role`, `year`}, `reviews_count`.
- **seller** - `username`, `seller_id`, `rating_percent`, `ratings_count`, `payment_methods`, `ships_from`, `business_seller`, `business_name`, `business_id`, `inventory_total`, `sort`, `page`, `per_page`, `filters` {`format`, `genre`, `style`}, `from`, `to`, `has_more`, `count`, `listings[]` (offers), `facets[]` {`name` (Format, Price Range, Genre, Style, Format Description, Media Condition, Year), `values[]`}.
- **seller-feedback** - `username`, `seller_id`, `rating_percent`, `ratings_count`, `payment_methods`, `ships_from`, `joined`, `joined_text`, `counts` {`all`, `positive`, `neutral`, `negative`}, `recent` {`positive`, `neutral`, `negative`: {`months_3`, `months_6`, `months_12`}} (null on a filtered view), `rating_filter`, `page`, `total`, `from`, `to`, `has_more`, `count`, `feedback[]` {`rating`, `order_date`, `order_date_text`, `item_count`, `comment`, `feedback_date`, `feedback_date_text`}.

Media and sleeve grades are Discogs' own wording ("Near Mint (NM or M-)", "Very Good Plus (VG+)", "Generic", "No Cover"). `released` keeps Discogs' form, with `00` for an unknown month or day.

## Guardrails

- Name it "Discogs (discogs.com, the music database and record marketplace)" on first mention.
- Prices: give each offer in the seller's currency as shown, with Discogs' USD conversion when it matters, at the `fetched_at` time. `lowest_price`, the Statistics box, `about_total_usd` and `price_usd` are Discogs' own figures: say "as shown by Discogs". If you convert a currency yourself, say so, with the rate and its date.
- Statistics: quote the Statistics box as Discogs shows it (last sold date and the lowest, median and highest sold price). Never present it as a valuation, an appraisal or a trend, and never claim a sales history: Scavio returns none.
- Limits: say "the first 40 versions", "the first 25 releases" or "the first 25 listings" whenever an answer rests on a capped list, and give the total next to it.
- People: refer to sellers by their Discogs username only, as returned. No buyer is ever returned; never try to identify one, never join a username to a real name, and do not look for a seller's contact details. A label's contact fields are its business contacts as Discogs lists them.
- Use: keep every use descriptive - answering the user's question about a release, an offer, a seller, an artist or a label at the moment they ask. Discogs' terms of service bar the resale or commercial use of its service and content and the collection and use of its listings, descriptions or prices without its written consent: do not use this skill to republish or resell Discogs content, and do not store the answers to build a collection of listings or prices.
- Links and content: refer to releases and listings by title and id; do not republish images or sellers' comments.
- Terms: Scavio does not store Discogs data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. Discogs' terms of service cover how its site may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, grades, statistics, ratings, feedback, usernames or ids. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: search or marketplace-search with no `query` and no filter; a `decade` that is not a decade's first year; no id and no `url`; an id that is not digits; a link that is not a discogs.com link of the right kind; a `username` in the wrong form; a `sort`, `type`, `condition`, `currency`, `rating` or `per_page` not in the lists; a `page` out of range.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown release, master, artist, label or seller, or a listing that has sold or been removed.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=discogs-api).
- `502` and `503` mean Discogs data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- A search with no match returns an empty list, not an error.
- Calls usually answer in 3-15 seconds; search, listing and marketplace-search are slower (often 8-35 seconds). Allow a client timeout of at least 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.discogs.search({ query: "nirvana nevermind", type: "release", format: "Vinyl" });
const { data: release } = await scavio.discogs.release({ release_id: 249504 });
const { data: offers } = await scavio.discogs.releaseListings({ release_id: 249504, sort: "price_asc" });
const { data: market } = await scavio.discogs.marketplaceSearch({ query: "miles davis kind of blue", format: "Vinyl" });
const { data: feedback } = await scavio.discogs.sellerFeedback({ username: "decks.de" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.discogs.search(...)`, `release`, `master`, `release_listings`, `listing`, `marketplace_search`, `artist`, `label`, `seller` and `seller_feedback`, with the same parameter names as keyword arguments (in JavaScript, `releaseListings`, `marketplaceSearch` and `sellerFeedback`).

## MCP

The Scavio MCP server exposes all 10 endpoints as tools: `search_discogs`, `get_discogs_release`, `get_discogs_master`, `get_discogs_release_listings`, `get_discogs_listing`, `search_discogs_marketplace`, `get_discogs_artist`, `get_discogs_label`, `get_discogs_seller` and `get_discogs_seller_feedback`. Discogs is opt-in: add `discogs` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,discogs"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/discogs-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=discogs-api), [release](https://scavio.dev/docs/discogs-release?utm_source=agent-skills&utm_medium=skill&utm_campaign=discogs-api), [master](https://scavio.dev/docs/discogs-master?utm_source=agent-skills&utm_medium=skill&utm_campaign=discogs-api), [release listings](https://scavio.dev/docs/discogs-release-listings?utm_source=agent-skills&utm_medium=skill&utm_campaign=discogs-api), [listing](https://scavio.dev/docs/discogs-listing?utm_source=agent-skills&utm_medium=skill&utm_campaign=discogs-api), [marketplace search](https://scavio.dev/docs/discogs-marketplace-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=discogs-api), [artist](https://scavio.dev/docs/discogs-artist?utm_source=agent-skills&utm_medium=skill&utm_campaign=discogs-api), [label](https://scavio.dev/docs/discogs-label?utm_source=agent-skills&utm_medium=skill&utm_campaign=discogs-api), [seller](https://scavio.dev/docs/discogs-seller?utm_source=agent-skills&utm_medium=skill&utm_campaign=discogs-api), [seller feedback](https://scavio.dev/docs/discogs-seller-feedback?utm_source=agent-skills&utm_medium=skill&utm_campaign=discogs-api). Platform page: [scavio.dev/discogs-api](https://scavio.dev/discogs-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=discogs-api).
