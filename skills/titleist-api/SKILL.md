---
name: titleist-api
description: Titleist API for Titleist (titleist.com, the golf ball and golf club brand's own store, and its own stores in Canada, the UK, Germany, Japan and Korea; each store in its own currency and language - USD, CAD, GBP, EUR in German, JPY in Japanese, KRW in Korean - for search, category, product, variant and suggestions; the club fitting locator in the US, Canada and the UK) - what Titleist golf balls (Pro V1, Pro V1x, AVX, Tour Soft, Velocity, TruFeel), drivers, irons, wedges, gloves and gear cost on the brand's own store today and whether each color, play number, hand or size is in stock online, as shown by Titleist - the price with the unit the site writes after it (/dozen, /Iron), the site's own badges and promotion callouts with their fine print as written, Team Titleist members-only items flagged with the price text kept, every color, play number, hand and size with the site's own availability flags and words ("Out of Stock Online"), the shipping estimate as written, the product family, and for clubs the build choices (hand, loft, shaft maker, shaft model) with the upcharge the site shows for each, never added into a price; Titleist shows no unit counts (on 2026-12-07 the Pro V1, product 005PV1T, read $58 /dozen with the site's "$5 Off - #1 Gift in Golf" badge, in stock, "Orders are estimated to ship within 3 business days", while play number 12 in White read $59 and "Out of Stock Online"; the GTS2 Driver read $699 for its default build, with some shafts at "(+$375)" as shown; on titleist.co.jp the Pro V1 read 7,370 JPY per dozen); keyword search, 12 items per page, and category pages (/golf-balls/, /golf-clubs/golf-drivers/, /golf-gear/golf-gloves/), 24 items per page, with paging, in the sorts each store offers (featured, best sellers, newest, price), with the site's own filters and their counts (ball feel, flight, short game spin, family, color and more) and a price band; what the search box suggests for a few words (top products with their price text); club fitting centers, fitting partners, fitting events and retail partners near a ZIP or postal code with business name, address, distance, coordinates, fitting features, the website or booking page the locator lists, and event dates; contacts are never returned. 6 endpoints, 1 credit each. Fitters in the US, Canada and the UK only; unit counts, reviews, stores, images and Titleist's other country stores are not offered.
version: 1.0.0
tags: titleist, titleist-api, titleist-com, titleist-product-data, titleist-prices, titleist-golf-balls, titleist-golf-ball-prices, titleist-stock, titleist-in-stock, pro-v1, pro-v1x, pro-v1-price, pro-v1x-price, pro-v1-left-dot, pro-v1x-left-dash, avx, tour-soft, velocity, trufeel, play-numbers, titleist-clubs, titleist-drivers, titleist-irons, titleist-wedges, titleist-gloves, titleist-fitting, titleist-club-fitting, titleist-fitter-locator, golf-club-fitting, titleist-canada, titleist-uk, titleist-germany, titleist-japan, titleist-korea, golf, golf-balls, golf-clubs, golf-equipment, product-search, product-data, stock-status, ecommerce, usd, cad, gbp, eur, jpy, krw, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/titleist-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=titleist-api

---

# Titleist API (titleist.com) - Pro V1 Golf Ball and Golf Club Prices, Stock Status, Club Fitting Locator

Read Titleist (titleist.com and its own country stores), the golf ball and golf club brand's own store: keyword search and category pages with the site's own filters, what the search box suggests, one product with every color, play number, hand or size it comes in, the price and stock status of one selection, and the club fitting locator. All 6 endpoints return structured JSON and cost 1 credit each.

`country` picks the store: `us` (the default: titleist.com, USD), `ca` (titleist.ca, CAD), `gb` (titleist.co.uk, GBP; `uk` is accepted), `de` (titleist.de, EUR, German), `jp` (titleist.co.jp, JPY, Japanese) or `kr` (titleist.co.kr, KRW, Korean), each with its own catalog, prices, currency, language and product ids. Search, category, product, variant and suggestions cover all six stores; the fitter locator covers `us`, `ca` and `gb` only, because the other stores have no locator. Titleist's other country stores are not offered, and the Australia and New Zealand store shows no prices online, so it is not offered either. Scavio is not affiliated with or endorsed by Titleist; this skill reads the public pages of the store on request.

**The job this skill is for: what a Titleist golf ball, club or piece of gear costs on the brand's own store today, and whether each color, play number, hand or size is in stock online, as shown by Titleist.** Search and category rows carry `pid`, `name`, `category`, the site's own `price`, `price_text` and `price_unit`, `badges`, `members_only` and every color swatch with its `variant_id`. `/product` adds the variant the page shows with its availability and shipping estimate, promotions with their fine print, every option value with the site's own flags, ball play numbers, the product family and, for clubs, the build choices with their upcharges; `/variant` gives one selection its own price and stock status.

Eight limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint in every market is 1 credit. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Search and category usually answer in 1 to 10 s, product in 1 to 12 s, and variant, suggestions and fitters in 1 to 6 s.
- **Prices are as shown by Titleist**, in the store's currency. `price` is the price figure, `price_text` the same price as the site writes it and `price_unit` the unit it writes after it (`/dozen` on balls, `/Iron` on irons). `list_price` is a struck price only where the site shows one; Titleist showed none in our 2026-12-07 tests, so expect `null`. `badges` and `promotions` are the site's own labels and callouts as written, with `details` as their fine print. Scavio computes no saving and no total.
- **A selection can cost more than the product.** A tile and the product page show one price; a play number, color, hand or size can have its own. On 2026-12-07 the Pro V1 read $58 for the standard play numbers and $59 for play number 12: call `/variant` for the price of the exact selection.
- **Club upcharges are shown, never added.** For clubs, `custom_options` lists the build choices of the default build (hand, loft, shaft maker, shaft model and more) with `upcharge` (e.g. `375`) and `upcharge_text` (e.g. "(+$375)") exactly as the site shows them. `price` is the default build's price; Scavio never adds an upcharge into it. Shaft length and tipping choices appear on the site only once a shaft is chosen, so they are not returned.
- **Stock is a status, never a count.** `availability` is the page's own status for the variant shown (`in_stock`, `out_of_stock`, and where the site uses them `pre_order`, `back_order`, `limited`, `sold_out` or `discontinued`), `availability_text` the site's own words ("Out of Stock Online") and `ship_estimate` its shipping estimate as written. `play_numbers` marks each ball play number `available` or not, with the site's note. Titleist shows no unit counts, and it runs no stores, so no store stock is returned.
- **Members-only items carry no price figure.** `members_only` marks an item or a color Titleist sells to signed-in Team Titleist members only (`members_type` is the site's own tier, e.g. "free"): `price` is `null` and `price_text` keeps the price the site shows next to the lock. Suggestions give `price_text` only, with no price figure and no members flag.
- **Fitters: places, never people.** `/fitters` lists the fitting centers, fitting partners, fitting events and (when asked) retail partners the locator shows near a location, with business name, address, distance, coordinates, the site's flags and fitting features, the website or booking page the locator lists, and event dates. Contacts are never returned: no contact name, phone or e-mail.

Not available: unit counts, store stock, reviews, images, struck prices the site does not show, prices with upcharges added, shaft length and tipping choices, fitter contacts, the locator outside the US, Canada and the UK, Titleist's other country stores, price history, orders, carts and checkout.

Why not the official API: Titleist offers no public developer API for product, price or fitter data. This skill reads the public pages of the store on request instead, with no account.

See also: multi-brand stores, where they carry the same Titleist model, `dicks-sporting-goods-api`, `amazon-product-data`, `walmart-product-data`, `target-product-data`, `scheels-api`, `sportchek-api`. Compare only the same model, color and pack size, each with its date and currency.

## When to trigger

Use this skill when the user asks to:
- Search Titleist by keyword (pro v1, avx, driver, wedge, glove) with prices and the unit the site shows, the site's own badges, members-only flags and every color of each item
- Read a Titleist category page (golf balls, drivers, wedges, gloves) with the site's own filters and their counts, in one of the store's sorts, or within a price band
- Read one Titleist product: the variant shown with its price, stock status and shipping estimate, every color, play number, hand and size, promotions as written, and for a club its build choices with the upcharges the site shows
- Check the price and stock status of one Titleist selection, such as a Pro V1 dozen in a given color and play number, or a glove in a given hand and size
- Read the same item on the Canadian, UK, German, Japanese or Korean store, in that store's currency and language
- See what Titleist's search box suggests for a few words
- Find Titleist club fitting centers, fitting partners, fitting events or retail partners near a ZIP or postal code in the US, Canada or the UK

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=titleist-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=titleist-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Titleist call costs 1 credit, so 50 credits cover up to 50 calls.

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
| `POST /api/v1/titleist/search` | The site's search results for the words typed: 12 per page with paging, the site's product count, its own filters with counts, the categories it links, a price band, and sorts on the stores that offer them | 1 |
| `POST /api/v1/titleist/category` | One category page by path or link: 24 per page with paging, the site's total, the store's sorts, filters with counts, a price band | 1 |
| `POST /api/v1/titleist/product` | One product by pid or link: the variant shown with its price, unit, availability and shipping estimate, badges, promotions, every option value, play numbers, the product family, and club build choices with upcharges as shown | 1 |
| `POST /api/v1/titleist/variant` | One selection (color, play number, hand, size) by variant id, or by product id and options: its own ids, price, the site's stock status and words, shipping estimate | 1 |
| `POST /api/v1/titleist/suggestions` | What the search box suggests: top products with their pid and price text, and the term lists it shows | 1 |
| `POST /api/v1/titleist/fitters` | Fitting centers, fitting partners, fitting events and retail partners near a location, with the locator's own counts per type (US, Canada, UK) | 1 |

## Workflow

1. **Find the item.** `/search` with a `query`, or `/category` with a `path` (e.g. `/golf-balls/`, or a `breadcrumbs[].url` of a product). Narrow with `filters` built from the answer's own `facets`; page with `page`.
2. **Read one product.** `/product` with a `pid` (e.g. `005PV1T`), or the product `url`. A club's `pid` from search or category names its default build after the model (e.g. `862C:CA-RH:CBW-4410`): send it as is. `options` lists every value with `selected` and `selectable`; `play_numbers` marks each play number available or not.
3. **One selection's price and stock.** `/variant` with a `variant_id` (a `swatches[].variant_id` of search or category, or the `pid` of product or variant), or with `master_id` and `options` built from product's `options[].attribute` and `options[].values[].value`, e.g. `{"color": "WHT", "playNumber": "12"}`.
4. **Another market.** Send the same call with `country` (`ca`, `gb`, `de`, `jp` or `kr`). Each store has its own catalog and ids (e.g. `005PV1T-J` on the Japanese store): take a pid from a search on the same store.
5. **A fitting near the user.** `/fitters` with a `location` (a ZIP or postal code, or a city and state) and `country` `us`, `ca` or `gb`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search, suggestions (required) | The words typed into the site's search box, 1-100 characters, e.g. `pro v1` |
| `path` | category (send `path` or `url`) | A category path as breadcrumbs and the site's menu link it, 1 to 4 lowercase segments with dashes, e.g. `/golf-balls/`, `/golf-clubs/golf-drivers/`, `/golf-gear/golf-gloves/` |
| `url` | category | Or a category link on a Titleist store; its store picks the market |
| `sort` | search (`ca`, `gb`, `de` only), category | `featured`, `best_sellers`, `newest`, `price_desc` or `price_asc`. The Japanese store has no `newest`. The US, Japanese and Korean search pages offer no sort, so a `sort` on search there is refused (`400`). Omit for the site's own default order |
| `page` | search, category | Page number, 1-50 (default 1); 12 items per page on search, 24 on category |
| `filters` | search, category | The site's own filters: `facets[].id` of an answer -> one of its `facets[].options[].value` as returned, or an array of them, e.g. `{"golfBallFeel": "Very Soft"}`, `{"color": ["White", "Yellow"]}`. Up to 6 filters, up to 10 values each. A price band goes in `min_price` / `max_price`, not in `filters` |
| `min_price`, `max_price` | search, category | A price band in the store's currency, sent together; the `price` facet's options carry `min_price` / `max_price` to send, e.g. `50` and `60` |
| `pid` | product (send `pid` or `url`) | A product id: `items[].pid` of search or category, or the id that ends a product link, e.g. `005PV1T`, `005PV1T-J` (Japan), `678C`. A variant id also works: the page opens on that variant |
| `url` | product | Or a product link on a Titleist store (`/product/<name>/<id>.html`); its store picks the market |
| `variant_id` | variant (send `variant_id`, or `master_id` with `options`) | A variant id: `swatches[].variant_id` of search or category, or `pid` of product or variant, e.g. `T2029S-H12` |
| `master_id` | variant | The product id (`master_id` of product), sent with `options`, e.g. `005PV1T` |
| `options` | variant | With `master_id`: attribute -> value as product lists them, e.g. `{"color": "WHT", "playNumber": "12"}` or `{"hand": "Reg Rig", "size": "XL"}`. Up to 6 attributes |
| `location` | fitters (required, or `zip`) | A ZIP or postal code, or a city and state, as the locator's box takes them, e.g. `60601`, `M5V 3L9`, `Austin, TX` |
| `zip` | fitters | Or a ZIP or postal code (the same as `location`; send one of them) |
| `radius` | fitters | `5`, `10`, `25`, `50` (default), `75` or `100`: the locator's own choices, in miles on `us` and `gb`, in km on `ca` |
| `types` | fitters | An array of `fitting_center`, `fitting_event`, `premier_fitting_partner`, `fitting_partner`, `retail_partner`. Default: the four fitting types, as the locator's own default; retail partners only when asked |
| `sort` | fitters | `type` (default, the locator's own order by location type) or `distance` |
| `country` | every endpoint | `us` (default), `ca`, `gb`, `de`, `jp` or `kr`. Fitters: `us`, `ca` or `gb` only |

Send ids, paths, options and filter values as strings, and `page`, `radius`, `min_price` and `max_price` as numbers.

## Examples

### Search

`/search` with `{"query": "pro v1"}` (US store): `total` 20, `page_size` 12, `has_more` true, 5 `facets`, `categories` [{"name": "Balls", ...}, {"name": "Special Editions", ...}]. Two rows, abridged, as shown by Titleist:

```json
[
  {
    "pid": "005PVXT",
    "name": "Pro V1x",
    "category": "Balls",
    "price": 58,
    "price_text": "$58",
    "price_unit": null,
    "list_price": null,
    "badges": ["$5 Off - #1 Gift in Golf", "Customizable"],
    "members_only": false,
    "members_type": null,
    "colors_available": 2,
    "swatches": [
      { "variant_id": "T2049S-L1", "name": "Pro V1x", "color": "WHT", "members_only": false },
      { "variant_id": "T2149S", "name": "Pro V1x Yellow", "color": "YLW", "members_only": false }
    ]
  },
  {
    "pid": "T2049A-LE57",
    "name": "Pro V1x Team Titleist",
    "category": "Balls",
    "price": null,
    "price_text": "$63",
    "badges": ["$5 Off - #1 Gift in Golf"],
    "members_only": true,
    "members_type": "free",
    "swatches": []
  }
]
```

The second row is sold to signed-in Team Titleist members only: report it as "$63 as the site shows it, for Team Titleist members only", with no price figure. One facet, as returned:

```json
{ "id": "gearDesign", "name": "Pro V1 & Pro V1x", "options": [{ "value": "Pro V1", "name": "Pro V1", "count": 8, "selected": false }, { "value": "Pro V1x", "name": "Pro V1x", "count": 11, "selected": false }] }
```

Send it back as `{"query": "pro v1", "filters": {"gearDesign": "Pro V1x"}}`. Other facets on that answer include `color` (the site shows no count per color) and `price` (options carry `min_price` / `max_price`, e.g. "$50 - $100" -> `50` / `100`). A filter value the site does not apply is a charged `404`; words the site finds nothing for answer an empty list, charged as a normal call. When the site sends a search to one of its own pages without products, the list is empty and `redirect_url` names that page: try other words, or `/category`.

### Category

`/category` with `{"path": "/golf-balls/", "sort": "price_asc", "filters": {"golfBallFeel": "Very Soft"}}`: `total` 4, `count` 4, `has_more` false, 7 `facets` (`golfBallFeel`, `golfBallFlight`, `golfBallShortGameSpin`, `color`, `price` and more), 5 `sorts`. One row, abridged, as shown by Titleist:

```json
{
  "pid": "26AVX",
  "name": "AVX",
  "category": "Balls",
  "price": 50,
  "price_text": "$50",
  "list_price": null,
  "badges": ["$5 Off - #1 Gift in Golf", "Customizable"],
  "members_only": false,
  "colors_available": 2,
  "swatches": [
    { "variant_id": "T9015S", "name": "AVX", "color": "WHT", "members_only": false },
    { "variant_id": "T9115S", "name": "AVX", "color": "YLW", "members_only": false }
  ]
}
```

A path the store does not have, or a filter value the site does not apply to the page, is a charged `404`.

### Product

`/product` with `{"pid": "005PV1T"}`. Abridged, as shown by Titleist:

```json
{
  "requested": "005PV1T",
  "pid": "T2029S",
  "master_id": "005PV1T",
  "name": "Pro V1",
  "currency": "USD",
  "price": 58,
  "price_text": "$58",
  "price_unit": "/dozen",
  "list_price": null,
  "availability": "in_stock",
  "availability_text": null,
  "ship_estimate": "Orders are estimated to ship within 3 business days.",
  "badges": ["$5 Off - #1 Gift in Golf"],
  "promotions": [
    { "text": "#1 Gift in Golf - $5 Off", "details": "From November 20 through January 2, enjoy a special holiday offer of $5 off/dozen on Pro V1, Pro V1x, Pro V1x Left Dash and AVX golf balls. Limit of 12 dozen." },
    { "text": "Free Standard Shipping Sitewide", "details": null }
  ],
  "members_only": false,
  "subscription_available": true,
  "options": [
    { "attribute": "playNumber", "label": "Play Number", "selected_value": "Standard Low", "selected_name": "Standard Low", "values": [{ "value": "Standard Low", "name": "Standard Low", "selected": true, "selectable": true, "note": null, "members_only": false }, { "value": "00", "name": "00", "selected": false, "selectable": true, "note": null, "members_only": false }] },
    { "attribute": "color", "label": "Color", "selected_value": "WHT", "selected_name": "White", "values": [{ "value": "WHT", "name": "White", "selected": true, "selectable": true, "note": null, "members_only": false }, { "value": "YLW", "name": "Yellow", "selected": false, "selectable": true, "note": null, "members_only": false }] }
  ],
  "play_numbers": [{ "value": "11", "available": true, "note": null }, { "value": "12", "available": false, "note": "Out of Stock Online" }],
  "custom_options": [],
  "category": "Balls",
  "breadcrumbs": [{ "name": "Balls" }],
  "family": [{ "pid": "005PV1T", "name": "Pro V1", "selected": true }, { "pid": "005PVXT", "name": "Pro V1x", "selected": false }]
}
```

Report it as "Pro V1, $58 /dozen as shown by Titleist, in stock, with the site's '$5 Off - #1 Gift in Golf' badge; the site estimates shipping within 3 business days". `family` lists the 21 balls of the family on that page (Pro V1x, AVX, Tour Soft, Velocity, TruFeel and more). A product the store does not offer is a charged `404`.

A club, `/product` with `{"pid": "678C"}`: `pid` "678C:CA-RH:CBD-90D" (the default build), `name` "GTS2 Driver", `price` 699, `price_text` "$699", `ship_estimate` "Orders are estimated to ship within 2 weeks.", and `custom_options` with `orientation` ("Select Hand": Right Hand, Left Hand), `club-setcomp` ("Select Loft": 8, 9, 10, 11 degrees), `shaft-brand` (10 shaft makers) and `shaft-id` (130 shaft models). One shaft choice, as returned:

```json
{ "value": "CD001:CD-BG6", "name": "Shogun Green 62", "selected": false, "brand": "Accra", "upcharge": 375, "upcharge_text": "(+$375)" }
```

Report it as "$699 for the default build; this shaft shows (+$375) on the site". Never add the upcharge into the price.

On the Japanese store, `{"pid": "005PV1T-J", "country": "jp"}`: `currency` "JPY", `name` "Pro V1", `price` 7370, `price_text` "¥7,370", `price_unit` "/ダース" (per dozen), `availability` "in_stock", and the shipping estimate in Japanese.

### Variant

`/variant` with `{"master_id": "005PV1T", "options": {"color": "WHT", "playNumber": "12"}}`. Abridged, as shown by Titleist:

```json
{
  "requested": { "variant_id": null, "master_id": "005PV1T", "options": { "color": "WHT", "playNumber": "12" } },
  "pid": "T2029S-H12",
  "master_id": "005PV1T",
  "name": "Pro V1",
  "price": 59,
  "price_text": "$59",
  "price_unit": "/dozen",
  "list_price": null,
  "availability": "out_of_stock",
  "availability_text": "Out of Stock Online",
  "ship_estimate": null,
  "badges": ["Out of Stock Online"],
  "members_only": false,
  "subscription_available": true
}
```

Report it as "Pro V1, White, play number 12: Out of Stock Online on titleist.com, $59 /dozen as shown by Titleist". The same answer carries `options`, `play_numbers`, `promotions` and `custom_options`. `{"variant_id": "T2029S-H12"}` names the same selection by its variant id. A selection the store does not offer is a charged `404`.

### Suggestions

`/suggestions` with `{"query": "pro v"}`: `count` 4. One product, abridged, as returned: `{"pid": "005PVXT", "name": "Pro V1x", "price_text": "$58"}`. `term_groups` holds the term lists the box shows under its own headings, where it shows them. Suggestions give the price text only: send a `pid` to `/product` for a price figure and the members-only flag.

### Fitters

`/fitters` with `{"location": "60601"}` (US, 50 miles, the four fitting types): `distance_unit` "miles", `total` 34, `count` 34, and `type_counts` as the locator counts them near that location (Premier Fitting Partner 16, Fitting Partner 14, Fitting Event 5, Fitting Center 0, Retail Partner 319; retail partners are listed only when asked). One place, abridged, as returned:

```json
{
  "id": 180772,
  "name": "Titleist Fitting Center at Smart Golf and Fitness Instruction",
  "address": { "street": "1452 W Willow St", "city": "Chicago", "region": "IL", "postal_code": "60642", "country": "US" },
  "distance": 3.1,
  "latitude": 41.91421,
  "longitude": -87.663635,
  "flags": ["club_fitting"],
  "features": ["Launch Monitor", "Indoor Fitting", "SureFit Cart", "Youth Fitter"],
  "location_attributes": ["Titleist Club Fittings", "Youth Golfer Fitting Heads & Shafts", "Launch Monitor", "Indoor Hitting Area"],
  "rating": null,
  "website": null,
  "booking_url": null,
  "event_count": 12,
  "events": [{ "starts": "12/11/26 10:00 AM", "ends": "12/11/26 4:00 PM" }, { "starts": "12/14/26 10:00 AM", "ends": "12/14/26 4:00 PM" }]
}
```

`events` are the fitting event dates as the locator writes them (month/day/year). Add `"types": ["retail_partner"]` for the stores the locator lists as retail partners, and `"sort": "distance"` for the nearest first. A location with no place of these types nearby answers an empty list, charged as a normal call.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def titleist(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/titleist/{endpoint}", headers=HEADERS, json=body)
    r.raise_for_status()
    return r.json()

# 1. Search, narrowed by the answer's own filters (1 credit)
res = titleist("search", {"query": "pro v1", "filters": {"gearDesign": "Pro V1x"}})["data"]
print(res["total"], [(f["id"], [o["value"] for o in f["options"][:3]]) for f in res["facets"]])
print([(i["pid"], i["name"], i["price"], i["price_text"], i["members_only"]) for i in res["items"][:5]])

# 2. One product with every option and play number (1 credit)
item = titleist("product", {"pid": "005PV1T"})["data"]
print(item["price"], item["price_unit"], item["availability"], item["ship_estimate"])
print([(p["value"], p["available"], p["note"]) for p in item["play_numbers"] if not p["available"]])

# 3. Price and stock status of one selection (1 credit)
v = titleist("variant", {"master_id": "005PV1T", "options": {"color": "WHT", "playNumber": "12"}})["data"]
print(v["pid"], v["price"], v["availability"], v["availability_text"])

# 4. Fitting centers and partners near a ZIP code (1 credit)
fit = titleist("fitters", {"location": "60601", "sort": "distance"})["data"]
print(fit["total"], [(f["name"], f["distance"], f["address"]["city"]) for f in fit["fitters"][:5]])

# 5. The same ball on the Japanese store (1 credit)
jp = titleist("product", {"pid": "005PV1T-J", "country": "jp"})["data"]
print(jp["currency"], jp["price_text"], jp["price_unit"], jp["availability"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Titleist"), `country`, `language`, `currency` and `notes` that restate the limits.

- **search / category** - `query`, `redirect_url` and `categories` [{`name`, `url`}] (search) or `path` and `url` (category), `sort`, `site_sort`, `page`, `page_size`, `total`, `has_more`, `count`, `filters`, `min_price`, `max_price`, `items` [grid row], `facets` [{`id`, `name`, `options` [{`value`, `name`, `count`, `selected`, `min_price`, `max_price`}]}], `sorts` [{`id`, `label`}].
- **grid row** - `pid`, `name`, `url`, `category`, `price`, `price_text`, `price_unit`, `list_price`, `list_price_text`, `badges`, `members_only`, `members_type`, `colors_available`, `swatches` [{`variant_id`, `name`, `color`, `members_only`}].
- **product** - `requested`, `pid`, `master_id`, `sku`, `name`, `price`, `price_text`, `price_unit`, `list_price`, `list_price_text`, `availability`, `availability_text`, `ship_estimate`, `badges`, `promotions` [{`text`, `details`}], `members_only`, `members_type`, `subscription_available`, `options` [{`attribute`, `label`, `selected_value`, `selected_name`, `values` [{`value`, `name`, `selected`, `selectable`, `note`, `members_only`}]}], `play_numbers` [{`value`, `available`, `note`}], `custom_options` [{`id`, `label`, `values` [{`value`, `name`, `selected`, `brand`, `upcharge`, `upcharge_text`}]}], `url`, `category`, `breadcrumbs` [{`name`, `url`}], `family` [{`pid`, `name`, `url`, `selected`}], `customize_url`.
- **variant** - `requested`, `pid`, `master_id`, `sku`, `name`, `price`, `price_text`, `price_unit`, `list_price`, `list_price_text`, `availability`, `availability_text`, `ship_estimate`, `badges`, `promotions`, `members_only`, `members_type`, `subscription_available`, `options`, `play_numbers`, `custom_options`.
- **suggestions** - `query`, `count`, `products` [{`pid`, `name`, `url`, `price_text`}], `term_groups` [{`heading`, `terms`}].
- **fitters** - `location`, `radius`, `distance_unit`, `types`, `sort`, `total`, `count`, `type_counts` [{`type`, `name`, `count`}], `fitters` [{`id`, `name`, `address` {`street`, `city`, `region`, `postal_code`, `country`}, `distance`, `latitude`, `longitude`, `flags`, `features`, `location_attributes`, `rating`, `website`, `booking_url`, `event_count`, `events` [{`starts`, `ends`}]}].

Prices are numbers in the store's currency. `total` is the count Titleist shows, and `has_more` follows the site's own next-page link. `subscription_available` is true where the site offers a repeat-delivery subscription; `customize_url` is the site's own design-your-own page where it offers one.

## Guardrails

- Name the store "Titleist (titleist.com)" or the country store you read (e.g. "Titleist Japan (titleist.co.jp)") on first mention, and give every price in the answer's `currency` with its `price_unit` (a dozen, an iron). Never call this an official Titleist API, and never suggest that Titleist is involved: Scavio is not affiliated with or endorsed by Titleist.
- Prices: every price, badge, promotion and upcharge is "as shown by Titleist" at the `fetched_at` time. Do not compute a saving, a percentage or a total with upcharges, and do not describe an item as a bargain in your own words. Quote a badge such as "$5 Off - #1 Gift in Golf" as the site's own label. Never convert between currencies.
- Selections: quote the price of the exact selection from `/variant` when the user asks about a color, play number, hand or size; a tile or product price can differ from it.
- Stock: quote `availability`, `availability_text` and `ship_estimate` as the site's own status for one selection at the `fetched_at` time, not a hold or a guarantee, and quote the estimate exactly as written. Never state or estimate a number of units: Titleist shows none.
- Members-only items: say the site sells them to signed-in Team Titleist members only and quote `price_text` as the site shows it, without a price figure.
- Fitters: give business names, addresses, distances and event dates only. Never look up, guess or add a person's name, phone or e-mail for a fitter: the API returns none.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its stock status or a fitting location at the moment they ask. Scavio does not store Titleist data: each call fetches the public page at the moment the request asks for it, with no response cache. Titleist's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: refer to items by name, color, play number and product id; do not link deep into Titleist pages, and do not republish product descriptions or promotion text at length. No images are returned.
- Read-only: this skill never adds to a cart, books a fitting, reserves or buys anything.
- Never fabricate prices, product ids, stock statuses, upcharges, fitters or dates. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a `country` not in the list, or a fitter search with a `country` other than `us`, `ca` or `gb`; on search and suggestions, a missing `query` or one over 100 characters; on search, a `sort` on the US, Japanese or Korean store; on search and category, a `sort` the store does not offer, a `page` outside 1-50, `filters` that are not an object of facet ids to a value or an array of values, a `price` filter (send `min_price` / `max_price`), more than 6 filters or 10 values, a value containing "|", only one of `min_price` and `max_price`, or `min_price` above `max_price`; on category, neither or both of `path` and `url`, a path that is not a category path, or a link that is not a Titleist category link; on product, no `pid` or `url`, a pid not in the site's form, or a `pid` and a `url` (or a link and `country`) naming different products or stores; on variant, neither `variant_id` nor `master_id`, `variant_id` with `master_id` or `options`, or `master_id` without `options`; on fitters, a missing `location`, both `location` and `zip`, a `radius` not in the list, an unknown `types` value or a `sort` other than `type` or `distance`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown product or selection, a category path the store does not have, or a filter value Titleist did not apply to the page. Take product ids, option values, paths and filter values from a previous answer on the same store rather than guessing them.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=titleist-api).
- `502` and `503` mean the store could not be read right now. They are not charged; a `503` carries `Retry-After`. Scavio already retries a failed attempt once before answering.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.titleist.search({ query: "pro v1", filters: { gearDesign: "Pro V1x" } });
const { data: cat } = await scavio.titleist.category({ path: "/golf-balls/", sort: "price_asc" });
const { data: item } = await scavio.titleist.product({ pid: "005PV1T" });
const { data: jp } = await scavio.titleist.product({ pid: "005PV1T-J", country: "jp" });
const { data: v } = await scavio.titleist.variant({ master_id: "005PV1T", options: { color: "WHT", playNumber: "12" } });
const { data: sug } = await scavio.titleist.suggestions({ query: "pro v" });
const { data: fit } = await scavio.titleist.fitters({ location: "60601", sort: "distance" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.titleist.search(...)`, `category`, `product`, `variant`, `suggestions` and `fitters`, with the same parameter names as keyword arguments: `client.titleist.search(query="pro v1", filters={"gearDesign": "Pro V1x"})`, `client.titleist.category(path="/golf-balls/")`, `client.titleist.product(pid="005PV1T-J", country="jp")`, `client.titleist.variant(master_id="005PV1T", options={"color": "WHT", "playNumber": "12"})`, `client.titleist.suggestions(query="pro v")`, `client.titleist.fitters(location="60601")`.

## MCP

The Scavio MCP server exposes all 6 endpoints as tools: `search_titleist`, `get_titleist_category`, `get_titleist_product`, `get_titleist_variant`, `get_titleist_suggestions` and `get_titleist_fitters`. Titleist is opt-in: add `titleist` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,titleist"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/titleist-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=titleist-api), [category](https://scavio.dev/docs/titleist-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=titleist-api), [product](https://scavio.dev/docs/titleist-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=titleist-api), [variant](https://scavio.dev/docs/titleist-variant?utm_source=agent-skills&utm_medium=skill&utm_campaign=titleist-api), [suggestions](https://scavio.dev/docs/titleist-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=titleist-api), [fitters](https://scavio.dev/docs/titleist-fitters?utm_source=agent-skills&utm_medium=skill&utm_campaign=titleist-api). Platform page: [scavio.dev/titleist-api](https://scavio.dev/titleist-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=titleist-api).
