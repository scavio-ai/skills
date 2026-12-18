---
name: tradera-api
description: Tradera API for Tradera (tradera.com, Sweden's online marketplace for auctions, fixed-price and second-hand items; Sweden only, SEK, values in Swedish as Tradera gives them, or Tradera's English site with language en) - auctions, fixed-price and shop items with the current price as shown on Tradera (the leading bid, the opening bid or the fixed price), the bid count, the buy now (Köp nu) price, the end time, a discount and earlier price only where the page shows one, and the price an ended item sold for as shown by Tradera (on 2026-12-18 the search "klocka", auctions from company sellers with the most bids first, showed 500+ results, its first page holding 80 auctions from 55 to 8,621 SEK with 28 to 68 bids each; an auction of 830 silver cutlery read 60 bids, a leading bid of 1,420 SEK and a next valid bid of 1,460 SEK with the reserve price reached; a 6 kg lot of LEGO pieces read sold for 1,339 SEK by auction after 34 bids, as shown by Tradera). Search by words, a category or both, with auction, fixed-price or contact-only items, private or company sellers, active, sold or unsold listings, Tradera's pickup county, condition and a price band in SEK, in Tradera's 10 sorts (relevance, ending soon, newest, price, price with shipping, most or fewest bids, popular), 80 items a page up to page 125, with the result count and the filter counts the page shows; one listing in full by id or link with the category path, condition and attributes, quantity, start and end time, time left, visits, opening bid, leading bid, next valid bid, reserve price reached, the active, ended and sold state as Tradera sets it, shipping options with SEK costs and pickup, payment options, the buyer protection fee as shown, the description and the seller; and Tradera's category list with ids. 3 endpoints, 1 credit each; usually 1 to 6 s, allow 60 s. Bidder and buyer data is never returned, and private sellers' names are never returned (a member id, seller type, town and rating only); phone numbers, emails and IBANs written into listings are replaced. No bid history, member or shop item lists, search suggestions, saved searches, messages or other countries.
version: 1.0.0
tags: tradera, tradera-api, tradera-com, tradera-search, tradera-auctions, tradera-auktion, tradera-items, tradera-listings, tradera-prices, tradera-sold, tradera-sold-prices, tradera-ended-listings, tradera-categories, tradera-kop-nu, auktion, auktioner, begagnat, second-hand, used-goods, sweden, sverige, swedish-marketplace, online-auctions, auction-api, auction-listings, bids, bid-count, buy-now, fixed-price, ended-listings, sold-listings, marketplace, sek, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/tradera-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=tradera-api

---

# Tradera API - Sweden Auctions, Sold Prices, Items, Categories

Read Tradera (tradera.com), Sweden's online marketplace for auctions, fixed-price and second-hand items, from private sellers and companies. Search items by words, category and Tradera's filters, see ended listings with the price each sold for where Tradera shows it, read one listing in full with its bids, shipping and seller, and list Tradera's categories with their ids. All 3 endpoints return structured JSON and cost 1 credit each.

**Sweden only.** Prices are in SEK. Titles, descriptions, categories, conditions and attributes come in Swedish exactly as Tradera writes them ("Klockor", "Gott använt skick", "Antal bitar"). Quote those values as returned; translate them for the user only in your own words around the data, never inside it. Every endpoint takes `language`: `sv` (the default) or `en` for Tradera's English site, where titles are Tradera's own translations and prices stay in SEK. There is no `country` parameter, and no other country is offered.

Tradera is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by Tradera; Scavio fetches the public page on request.

**The job this skill is for: what is listed on Tradera now, at what price or bid, and how an ended listing closed as shown by Tradera.** Search rows carry `item_type`, `active`, `end_time`, `price`, `bid_count`, `buy_now_price`, `discount_rate`, `price_before_discount`, `sold_price`, `category_id`, `images` and `seller`, with the result count and the filter counts. The item adds the category path, the condition and every attribute, quantity, start time, `seconds_left`, `visits`, `opening_bid`, `leading_bid`, `next_valid_bid`, `reserve_price_reached`, the `active`, `ended` and `sold` state, the shipping and payment options, the buyer protection fee as shown, the description and the seller.

**Privacy is built in. Bidder and buyer data is never returned, and private sellers' names are never returned.** There is no bidder, buyer or winner field: bids are counts and amounts only, as shown. A private seller comes back as a Tradera member id, seller type, the town and country the page shows, the verified flag and the rating average and count: never a name, alias, picture, postcode, street address or map point. A company seller adds its business name, `has_shop` and its Tradera shop link. Phone numbers, email addresses and IBANs written into titles and descriptions are replaced with `[phone removed]`, `[email removed]` and `[iban removed]`.

Seven limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty answer are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 1 to 6 s; allow 60 s.** Set a client timeout of 60 s on every call, or slower calls will be cut off before they answer.
- **Prices and bids as shown.** On a search row `price` is the current price: the leading bid on an auction with bids (`bid_count` above 0), the opening bid on an auction without bids, and the fixed price on fixed-price, shop and contact-only items. `buy_now_price` is the Köp nu (buy now) price where the item offers one. `discount_rate` and `price_before_discount` are set only where the page shows a discount. Savings are never computed.
- **Sold and ended listings as shown by Tradera.** `status` `sold` or `unsold` returns ended listings as Tradera shows them. `sold_price` is set only where Tradera shows the price an item sold for, and is null on active and unsold items. On `/item`, `sold` is Tradera's own sold flag, with `sold_price` and `sold_via` (`Auction`, or `Bin` for buy now).
- **80 items a page, at most 125 pages.** Tradera shows at most 125 pages per search, so `page` runs from 1 to 125 and a higher page is a refused `400`. `total` is the result count the page shows: above 500 results a search page shows 500+, so `total` is 500 and `total_capped` is true, while a search with a `category_id` shows the exact count. To reach more items, narrow the search by category, filters or price.
- **Words, a category or both.** Search needs `query`, `category_id` or both. Category ids come from `/categories` and, one level deeper, from a search's `facets.categories`.
- **Removed items.** An item Tradera no longer has is a charged `404`, the same as an id Tradera never had.

Not available: bid history, a member's or a shop's item list, search suggestions, saved searches, messages, other countries, placing bids, buying and listing items.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `ebid-auction-api` for eBid, `kleinanzeigen-api` for Kleinanzeigen in Germany, `marktplaats-api` for Marktplaats in the Netherlands and 2dehands / 2ememain in Belgium, `olx-api` for the OLX Europe classifieds sites, and `vinted-api` for second-hand fashion.

## When to trigger

Use this skill when the user asks to:
- Search Tradera by words (klocka, lego, iphone 13) across Sweden, or within one Tradera category
- Find auctions, fixed-price items or contact-only listings, items from private or company sellers, items in one condition (Oanvänt, Mycket gott skick, Gott skick, Okej skick, Defekt), items in a price band in SEK, or items offered for pickup in one county
- Order the results by ending soon, newest, price, price with shipping, most or fewest bids, or popular
- See ended Tradera listings, sold or unsold, with the price each sold for where Tradera shows it
- Read one Tradera listing in full by link or id: the current bid, bid count, next valid bid, reserve price, buy now price, end time, condition, attributes, category path, shipping options, payment options, buyer protection fee, description and seller
- Look up Tradera's category ids, or the sub-categories and counts for a search

Do not use it to place bids, contact sellers, find out who bid on, won or bought an item, find who a private seller is, gather phone numbers, emails or bank details, list items or buy anything. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=tradera-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=tradera-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Tradera call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every endpoint: usually 1 to 6 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/tradera/search` | Items for the words, category, filters and sort asked: 80 a page, each with its item type, active flag, end time, current price, bid count, buy now price, the discount and earlier price only as shown, the sold price where Tradera shows it, the category id, images and the seller type, plus the result count the page shows and the filter counts (category path, categories, seller types, conditions) | 1 |
| `POST /api/v1/tradera/item` | One listing by id or link: title, item type, the category path with ids, condition and every attribute, quantity, start and end time, seconds left, visits as shown, opening bid, leading bid, next valid bid, bid count, reserve price reached, buy now price, the discount as shown, the active, ended and sold state with the sold price and sale type as shown by Tradera, current price and availability, images, shipping options with SEK costs and pickup, payment options, the buyer protection fee as shown, the description and the seller | 1 |
| `POST /api/v1/tradera/categories` | Tradera's own category list: the top categories with their sub-categories (34 and 491 on 2026-12-18, 525 in all), each with the id to send to search as `category_id` | 1 |

## Workflow

1. **Settle the category.** Skip it to search all of Tradera. Otherwise call `/categories` once and send a category's or sub-category's `id` as `category_id`, e.g. `302571` (Leksaker), `19` (Klockor) or `2601` (Mobiltelefoner). Deeper categories and the item count per category come with a search: read `facets.categories`. Send `query`, `category_id` or both.
2. **Search and page.** `/search` with the filters and a `sort`. Raise `page` while `has_more` is true, up to page 125.
3. **Ended listings.** Send `status` `sold` for ended listings that sold, with `sold_price` where Tradera shows it, or `unsold` for ended listings that did not.
4. **Read one item.** `/item` with a row's `id` (or its `url`) for the bids, the reserve, the shipping and payment options, the buyer protection fee, the description and the seller.
5. **Answer.** Quote prices and bids "as shown on Tradera" in SEK with the `fetched_at` time and the `end_time`, sold prices "as shown by Tradera" with the end date, and the seller as "a private seller" or by its business name.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | The words typed into Tradera's search box, up to 100 characters with at least one letter or digit, e.g. `klocka`. Send `query`, `category_id` or both |
| `category_id` | A category id as `/categories` lists it (`categories[].id` or `children[].id`) or as `facets.categories` gives it, e.g. `302571` (Leksaker), `1804` (LEGO), `340186` (iPhone iOS). Default: all categories |
| `item_type` | `all` (default), `auction` (auctions, with or without a buy now price), `fixed_price` or `contact_only` |
| `seller_type` | `all` (default), `private` or `company`: Tradera's own seller filter |
| `status` | `active` (default), `sold` or `unsold`: sold and unsold are ended listings as shown by Tradera |
| `county` | Tradera's pickup (Avhämtning) filter, one of the 21 counties: `blekinge`, `dalarna`, `gavleborg`, `gotland`, `halland`, `jamtland`, `jonkoping`, `kalmar`, `kronoberg`, `norrbotten`, `skane`, `sodermanland`, `stockholm`, `uppsala`, `varmland`, `vasterbotten`, `vasternorrland`, `vastmanland`, `vastra_gotaland`, `orebro`, `ostergotland`. Swedish spellings (Västra Götaland, Skåne) are accepted. Default: all of Sweden |
| `condition` | `unused` (Oanvänt), `very_good` (Mycket gott skick), `good` (Gott skick), `okay` (Okej skick) or `defective` (Defekt), or the value Tradera shows. Default: every condition |
| `min_price`, `max_price` | A price band in whole SEK; `min_price` not above `max_price` |
| `sort` | `relevance` (the default, Tradera's own order), `ending_soon`, `newest`, `price_desc`, `price_asc`, `price_with_shipping_desc`, `price_with_shipping_asc`, `most_bids`, `fewest_bids` or `popular` (Tradera's Popularitet order) |
| `language` | `sv` (default) or `en` (Tradera's English site: Tradera's translated titles, the same SEK prices) |
| `page` | Page number, 1-125 (default 1); 80 items a page |

### Item (`/item`)

| Parameter | Description |
|---|---|
| `id` | `items[].id` of a search: the item number in a Tradera link, e.g. `766757854` (5 to 12 digits). Send `id` or `url`, not both |
| `url` | Or an item link on tradera.com as `items[].url` gives it, e.g. `https://www.tradera.com/item/180405/766244105/lego-6285-black-seas-barracuda`. An `/en/` link answers in English unless `language` is sent |
| `language` | `sv` (default) or `en` |

### Categories (`/categories`)

| Parameter | Description |
|---|---|
| `language` | `sv` (default) or `en` for Tradera's own English category names. Send `{}` for the Swedish list |

Send ids as strings or numbers, prices and `page` as whole numbers.

## Examples

Captured on 2026-12-18 on tradera.com (SEK, `language` `sv`). Some rows and some fields are left out.

### Search

`/search` with `{"query": "klocka", "item_type": "auction", "seller_type": "company", "sort": "most_bids"}` (auctions from company sellers, most bids first): `total` 500 with `total_capped` true (the page showed 500+), `has_more` true, `count` 80, from 55 to 8,621 SEK with 28 to 68 bids each. Two rows, abridged (`url` and `images` left out), as shown on Tradera:

```json
[
  {
    "id": "765506808",
    "title": "Hermès 'La Cité Cavalière' Sidensjal Blå/Gul 87x87 cm",
    "category_id": 341723,
    "item_type": "Auction",
    "active": true,
    "end_time": "2026-12-20T18:10:30.000Z",
    "price": 1120,
    "bid_count": 68,
    "buy_now_price": null,
    "discount_rate": null,
    "price_before_discount": null,
    "sold_price": null,
    "seller": { "type": "company", "name": "StockholmsStadsmission" }
  },
  {
    "id": "766757854",
    "title": "Silver 830 Bestick (238 g) Stämplade Kattfot",
    "category_id": 202203,
    "item_type": "Auction",
    "active": true,
    "end_time": "2026-12-27T20:53:30.000Z",
    "price": 1420,
    "bid_count": 60,
    "buy_now_price": null,
    "discount_rate": null,
    "price_before_discount": null,
    "sold_price": null,
    "seller": { "type": "company", "name": "StockholmsStadsmission" }
  }
]
```

Report the first one as "a Hermès silk scarf, La Cité Cavalière, 87x87 cm (Sidensjal), at 1,120 SEK after 68 bids as shown on Tradera, an auction ending December 20, 2026 at 18:10 UTC, from the company seller StockholmsStadsmission". 1,120 SEK is the leading bid at that moment, not a price the item sold for.

The same answer carried the filter counts the page showed, abridged (`url` left out):

```json
{
  "category_path": [],
  "categories": [
    { "id": 19, "name": "Klockor", "count": 755 },
    { "id": 20, "name": "Antikt & Design", "count": 153 },
    { "id": 24, "name": "Smycken & Ädelstenar", "count": 95 }
  ],
  "seller_types": { "all": 1242, "private": null, "company": 1242 },
  "conditions": [
    { "condition": "good", "value": "Gott skick", "name": "Gott använt skick", "count": 560 },
    { "condition": "okay", "value": "Okej skick", "name": "Okej använt skick", "count": 270 },
    { "condition": "very_good", "value": "Mycket gott skick", "name": "Mycket gott skick", "count": 186 }
  ]
}
```

`seller_types` are the counts of Tradera's seller filter as the page shows them: 1,242 company items, while `total` stays at 500 because the page shows 500+.

### Sold listings

`/search` with `{"query": "lego", "status": "sold", "seller_type": "company"}`: `count` 80 ended listings that sold (40 `PureBin`, 30 `Auction`, 10 `AuctionBin`), each with `sold_price` as shown by Tradera, from 3 to 3,100 SEK. Two rows, abridged:

```json
[
  {
    "id": "762352745",
    "title": "Lego, Lego figurer, blandat.",
    "category_id": 340801,
    "item_type": "Auction",
    "active": false,
    "end_time": "2026-11-29T18:09:22.947Z",
    "price": 3100,
    "bid_count": 66,
    "buy_now_price": null,
    "sold_price": 3100,
    "seller": { "type": "company", "name": "Myrorna" }
  },
  {
    "id": "744222238",
    "title": "Lego The Lego Movie Emmet",
    "category_id": 340801,
    "item_type": "PureBin",
    "active": false,
    "end_time": "2026-08-22T05:14:37.280Z",
    "price": 18,
    "bid_count": 0,
    "buy_now_price": 18,
    "sold_price": 18,
    "seller": { "type": "company", "name": "PrelovedBricks" }
  }
]
```

Report the first one as "a mixed lot of LEGO minifigures (Lego figurer, blandat), sold for 3,100 SEK by auction after 66 bids, ended November 29, 2026, as shown by Tradera". The second was a fixed-price item that sold at its 18 SEK price. No buyer is ever returned.

### Item

`/item` with `{"id": "766757854"}`, an active auction from a company seller. Abridged (`url`, `images`, `description`, `notes`, the links and the path counts left out), as shown on Tradera:

```json
{
  "requested": "766757854",
  "id": "766757854",
  "title": "Silver 830 Bestick (238 g) Stämplade Kattfot",
  "original_language": "sv",
  "item_type": "Auction",
  "category": {
    "id": 202203,
    "name": "Svenskt silver",
    "path": [
      { "id": 20, "name": "Antikt & Design" },
      { "id": 2022, "name": "Silver" },
      { "id": 202203, "name": "Svenskt silver" }
    ]
  },
  "condition": { "value": "Okej skick", "name": "Okej använt skick", "description": "Synliga tecken på slitage" },
  "attributes": [{ "field": "condition", "name": "Skick", "values": ["Okej använt skick"] }],
  "quantity": 1,
  "start_time": "2026-12-14T20:53:30.000Z",
  "end_time": "2026-12-27T20:53:30.000Z",
  "seconds_left": 850710,
  "visits": 113,
  "active": true,
  "ended": false,
  "finalized": false,
  "sold": false,
  "sold_price": null,
  "sold_via": null,
  "opening_bid": 1,
  "buy_now_price": null,
  "bid_count": 60,
  "leading_bid": 1420,
  "next_valid_bid": 1460,
  "reserve_price_reached": true,
  "make_an_offer": false,
  "current_price": 1420,
  "availability": "in_stock",
  "shipping": [
    { "provider": "SchenkerPrivpak", "cost": 55, "from_country": "SE", "to_country": "SE", "pickup": false },
    { "provider": "Takeaway", "cost": 0, "from_country": "SE", "to_country": "SE", "pickup": true }
  ],
  "payment_options": ["SwishHandel", "VisaMasterCard", "Klarna", "ApplePay", "GooglePay", "Trustly"],
  "buyer_protection": { "available": true, "mandatory": false, "fee_for_buy_now": null, "total_for_buy_now": null, "availability": "Optional" },
  "seller": {
    "member_id": "2338784",
    "type": "company",
    "name": "StockholmsStadsmission",
    "has_shop": true,
    "city": "Västerhaninge",
    "country": "SE",
    "verified": false,
    "rating_average": 5,
    "rating_count": 85188
  }
}
```

Report it as "830 silver cutlery, 238 g, stamped, Kattfot pattern (Svenskt silver), condition Okej använt skick (okay, used), an auction from an opening bid of 1 SEK now at a leading bid of 1,420 SEK after 60 bids, next valid bid 1,460 SEK, reserve price reached, as shown on Tradera, ending December 27, 2026 at 20:53 UTC; 113 visits as shown; shipping 55 SEK or pickup; listed by the company seller StockholmsStadsmission in Västerhaninge (rating 5 from 85,188 ratings)".

An ended item reads the same way. Item `753259830`, a 6 kg lot of LEGO pieces under LEGO-bitar, came back with `active` false, `ended` true, `finalized` true, `sold` true, `sold_price` 1339, `sold_via` "Auction", `opening_bid` 100, `bid_count` 34, `leading_bid` 1339, `next_valid_bid` null, `seconds_left` null, `end_time` "2026-10-11T17:15:00.000Z" and `availability` "out_of_stock": report it as "sold for 1,339 SEK by auction after 34 bids from an opening bid of 100 SEK, ended October 11, 2026, as shown by Tradera".

A shop item has no end time. Item `761075234`, a doll's house sofa from a company shop, came back with `item_type` "ShopItem", `end_time` null, `buy_now_price` 45, `bid_count` 0, `reserve_price_reached` null, shipping at 52 SEK with three carriers or pickup, and `buyer_protection` with `fee_for_buy_now` 4 and `total_for_buy_now` 49, the fee and the total the page states for the buy now price.

An item Tradera no longer has is a charged `404`.

### Categories

`/categories` with `{}`: `count` 34 top categories, `total` 525 categories with the 491 sub-categories under them. The start of one, abridged (`url` left out):

```json
{
  "id": 302571,
  "name": "Leksaker",
  "children": [
    { "id": 302572, "name": "Babyleksaker" },
    { "id": 182105, "name": "Barnspel & pussel" },
    { "id": 182102, "name": "BRIO & träleksaker" },
    { "id": 302578, "name": "Byggklossar & LEGO" }
  ]
}
```

The other top categories include 19 Klockor, 20 Antikt & Design, 26 Telefoni, Tablets & Wearables (with 2601 Mobiltelefoner and 344291 Smartwatches), 10 Fordon, 16 Kläder, 30 TV-spel & Datorspel and 28 Övrigt. The list carries no item counts: send a `category_id` to `/search` and read `facets.categories` for the counts and the next level down.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from the Scavio dashboard (API Keys). Load it from your environment or
# secret store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def tradera(endpoint, body):
    # Usually 1 to 6 s; allow 60 s
    r = requests.post(f"{BASE}/api/v1/tradera/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: try once more after a few seconds, then tell the user
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()["data"]

# 1. The category ids (1 credit)
menu = tradera("categories", {})
print(menu["count"], menu["total"], [(c["id"], c["name"]) for c in menu["categories"]][:5])

# 2. Auctions from company sellers, most bids first (1 credit)
res = tradera("search", {"query": "klocka", "item_type": "auction", "seller_type": "company", "sort": "most_bids"})
print(res["total"], res["total_capped"], res["count"], res["has_more"])
for i in res["items"]:
    print(i["id"], i["title"], i["item_type"], i["price"], i["bid_count"], i["end_time"], i["seller"]["type"])

# 3. Ended listings that sold, with the sold price as shown by Tradera (1 credit)
sold = tradera("search", {"query": "lego", "status": "sold", "seller_type": "company"})
print([(i["id"], i["item_type"], i["sold_price"], i["end_time"]) for i in sold["items"]][:5])

# 4. One item in full (1 credit)
item = tradera("item", {"id": "766757854"})
print(item["title"], item["bid_count"], item["leading_bid"], item["next_valid_bid"], item["reserve_price_reached"], item["end_time"])
print([(s["provider"], s["cost"], s["pickup"]) for s in item["shipping"]])
print(item["seller"]["type"], item["seller"]["city"], item["seller"]["rating_count"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `site` ("tradera.com"), `country` ("se"), `language` ("sv" or "en"), `currency` ("SEK") and `notes` that restate the limits.

- **search** - `query`, `category_id`, `item_type`, `seller_type`, `status`, `county`, `condition`, `min_price`, `max_price`, `sort`, `page`, `total`, `total_capped`, `has_more`, `url`, `count`, `items` [item row], `facets`, `notes`.
- **item row** - `id`, `url`, `title`, `category_id`, `images`, `item_type`, `active`, `end_time`, `price`, `bid_count`, `buy_now_price`, `discount_rate`, `price_before_discount`, `sold_price`, `seller` {`type`, `name`}.
- **facets** - `category_path` [{`id`, `name`, `count`, `url`}], `categories` [{`id`, `name`, `count`, `url`}], `seller_types` {`all`, `private`, `company`}, `conditions` [{`condition`, `value`, `name`, `count`}].
- **item** - `requested`, `id`, `url`, `title`, `original_language`, `item_type`, `category` {`id`, `name`, `path` [{`id`, `name`, `count`, `url`}]}, `condition` {`value`, `name`, `description`}, `attributes` [{`field`, `name`, `values`}], `quantity`, `start_time`, `end_time`, `seconds_left`, `visits`, `active`, `ended`, `finalized`, `sold`, `sold_price`, `sold_via`, `opening_bid`, `buy_now_price`, `discount_rate`, `price_before_discount`, `bid_count`, `leading_bid`, `next_valid_bid`, `reserve_price_reached`, `make_an_offer`, `current_price`, `availability`, `images`, `shipping` [{`provider`, `cost`, `from_country`, `to_country`, `pickup`}], `payment_options`, `buyer_protection` {`available`, `mandatory`, `fee_for_buy_now`, `total_for_buy_now`, `availability`}, `description`, `seller` {`member_id`, `type`, `name`, `has_shop`, `shop_url`, `city`, `country`, `verified`, `rating_average`, `rating_count`}, `notes`.
- **categories** - `count`, `total`, `categories` [{`id`, `name`, `url`, `children` [{`id`, `name`, `url`}]}], `notes`.

Prices are numbers in SEK. `item_type` is Tradera's own: `Auction`, `AuctionBin` (an auction with a buy now price), `PureBin` (fixed price), `ShopItem` (a company shop item) or `ContactOnly` (contact the seller). `end_time` is an ISO time, null on shop items, which Tradera shows without an end time and keeps listed while in stock. On a search row the seller has no id: `seller.type` is `company` on shop items and follows `seller_type` when one is sent, else null, and `seller.name` is the business name on company rows only (null on all others); send the row's `id` to `/item` for the seller's member id, type, town and rating. On `/item`, `leading_bid` is null while there are no bids, `opening_bid`, `leading_bid`, `next_valid_bid` and `reserve_price_reached` are set on auctions, `buy_now_price` is the Köp nu or fixed price, and `current_price` and `availability` (`in_stock` or `out_of_stock`) are what the page states for the item. `seconds_left` is the time left the page states on an active item, `visits` the visit count it shows. `shipping` lists each option as shown, with `pickup` true for collecting from the seller. `buyer_protection.fee_for_buy_now` and `total_for_buy_now` are the fee and the total the page states for the buy now price. `original_language` is the listing's own language; with `language` `en`, titles are Tradera's translations and category names Tradera's English names. Item ids and `member_id` are strings; category ids are numbers; search takes either. A seller's `name`, `has_shop` and `shop_url` are null for a private seller. Past the last page the list is empty and `notes` says so.

## Guardrails

- Name the site on first mention as "Tradera (tradera.com, Sweden)" and give every price in SEK "as shown on Tradera" at the `fetched_at` time. Never call this an official Tradera API, and never suggest that Tradera is involved: Scavio is not affiliated with, endorsed by or sponsored by Tradera.
- Prices and bids: quote a current price with its `bid_count` and `end_time`. A leading bid is the highest bid at that moment, never a price the item sold for. `price_before_discount` and `discount_rate` are shown only where the page shows a discount: never compute a saving, a percentage or a difference.
- Sold and ended listings: say an item sold only when a search row carries `sold_price` or `/item` returns `sold` true, and quote the price "as shown by Tradera" with its end date. An unsold listing did not sell. Never call a sold price, a bid or a listing price a market value, a resale value, a fair price or a real price, and never estimate what an item is worth.
- People: bidder and buyer data is never returned, so never say or guess who bid on, won or bought an item. Private sellers' names are never returned: say "a private seller" (with the town where the answer gives one) or name a company by its `seller.name`. Never try to find out who a private seller is, never ask for or guess contact details, and never put `[phone removed]`, `[email removed]` or `[iban removed]` back together from other text.
- Places: give the seller's town as the answer gives it. Do not look for a street or an exact position.
- Use: keep every use descriptive - answering the user's own question about what is listed, at what price or bid, or how a listing ended, at the moment they ask. One question needs one or a few calls. Do not call on a schedule, do not repeat a call to watch an auction or wait for a price change, and do not page through whole categories to copy the listings. Scavio does not store Tradera data: each call fetches the public page at the moment the request asks for it, with no response cache. Tradera's own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by title and id; do not link to Tradera pages, and do not republish photos or listing text at length.
- Read-only: this skill never signs in, never bids, never contacts a seller, never lists an item and never buys, pays or ships anything.
- Never fabricate prices, bids, sold prices, ids, attributes, places, times or shipping options. Only return what the API returned.

## Failure handling

- `404` means not found, and it is charged: an item that was removed or an id Tradera never had ("Tradera has no item ... now (it may have been removed)."), a `category_id` Tradera does not have ("Tradera has no category ... now."), or a search Tradera has no result page for ("Tradera has no result page for this search now."). Take ids from `/categories`, `facets.categories` and earlier answers rather than guessing them.
- An empty answer is charged too: a search with no items ("Tradera lists no items for this search.") or a page past the last one ("Tradera has no page ... for this search"). `notes` says which.
- `502` means the page could not be read right now ("Tradera is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds, then tell the user.
- `503` means requests are busy right now ("Tradera is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Wait for `Retry-After` and try once more.
- `400` means a missing or invalid parameter, and it is not charged: on search, neither `query` nor `category_id`, a `query` over 100 characters or without a letter or digit, a `category_id` that is not a whole number from 1 to 99,999,999, an `item_type`, `seller_type`, `status`, `county`, `condition` or `sort` outside its list, a price that is not a whole number, `min_price` above `max_price`, or a `page` outside 1-125 (above 125 the message names the cap and says to narrow the search by category, filters or price); on item, none or both of `id` and `url`, an `id` that is not 5 to 12 digits, or a link that is not a Tradera item link; on every endpoint, a `language` other than `sv` or `en`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=tradera-api).
- Allow a client timeout of 60 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.130.0
npm install scavio@0.130.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY; every Tradera call usually takes 1 to 6 s, so allow 60 s
const scavio = new Scavio({ timeout: 60_000 });
const { data: menu } = await scavio.tradera.categories();
const { data: res } = await scavio.tradera.search({ query: "klocka", item_type: "auction", seller_type: "company", sort: "most_bids" });
const { data: sold } = await scavio.tradera.search({ query: "lego", status: "sold", seller_type: "company" });
const { data: item } = await scavio.tradera.item({ id: "766757854" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=60)`) the same methods are `client.tradera.search(...)`, `item` and `categories`. The words are the first positional value of `search` and every other parameter a keyword argument with the same name: `client.tradera.search("klocka", item_type="auction", seller_type="company", sort="most_bids")`, `client.tradera.search("lego", status="sold", seller_type="company")`, `client.tradera.item("766757854")` (or `item(url=...)`) and `client.tradera.categories()` (or `categories(language="en")`). Both SDKs also raise the request timeout to at least 60 s on every Tradera call; a longer timeout is never lowered.

## MCP

The Scavio MCP server exposes all 3 endpoints as tools: `search_tradera`, `get_tradera_item` and `get_tradera_categories`. Tradera is opt-in: add `tradera` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 60 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.134.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,tradera"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/tradera-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=tradera-api), [item](https://scavio.dev/docs/tradera-item?utm_source=agent-skills&utm_medium=skill&utm_campaign=tradera-api), [categories](https://scavio.dev/docs/tradera-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=tradera-api). Platform page: [scavio.dev/tradera-api](https://scavio.dev/tradera-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=tradera-api).
