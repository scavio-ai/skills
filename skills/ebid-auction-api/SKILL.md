---
name: ebid-auction-api
description: eBid API for eBid (ebid.net, the online auction and buy-now marketplace founded in the UK; 23 country sites and a Europe hub, the translated sites in their own language, one shared listing pool) - what an item is listed at on eBid, as shown by eBid to a visitor without an account - the current or starting bid, the buy-now price, shipping to the site's market, the seller's feedback and eBid's own badges, each price in the seller's currency with eBid's labelled estimate in the site currency (on 2026-12-05 an Australian coin listed in Australian dollars read a buy-now price of AUD 0.50 with eBid's estimate GBP 0.26 on the UK site; the search "lego" counted 1,276 live listings and 375 ended listings on the UK site) with keyword search with eBid's filters (category, condition, price, buy-now only, item location, distance from a postcode, seller feedback), 59 a page, 9 sorts; ended listings (an ended listing did not necessarily sell); one listing in full with its bid times and amounts and the sale outcome as eBid shows it; the category tree with live counts; a member's public profile, feedback and live listings; one store; store search and the store directory; the home page lists. 10 endpoints, 1 credit each. No bidder or buyer names, no shipping calculator, no search suggestions.
version: 1.0.0
tags: ebid, ebid-net, ebid-api, ebid-auctions, ebid-auction-api, ebid-listings, ebid-search, ebid-ended-listings, ebid-sellers, ebid-feedback, ebid-stores, ebid-categories, online-auctions, auction-api, auction-listings, buy-now, bids, bid-history, ended-listings, seller-feedback, marketplace, collectibles, coins, stamps, multi-country, multi-currency, uk, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/ebid-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebid-auction-api
---

# eBid Auction API - Listings, Bids, Ended Listings, Sellers, Stores

Read eBid (ebid.net, the online auction and buy-now marketplace founded in the UK): keyword search with eBid's filters, ended listings, one listing in full, the category tree, a member's public profile, feedback and live listings, one store, store search and the store directory, and the listings on a site's home page, on any of 23 country sites or the Europe hub. All 10 endpoints return structured JSON and cost 1 credit each.

**The job this skill is for: what an item is listed at on eBid, with its bids, buy-now price, shipping and seller, as shown by eBid.** Every listing row carries `listing_id`, `title`, `bid_price` (the current bid, or the starting bid before any bid), `buy_now_price`, `make_offer`, `shipping`, the seller's username, feedback score and eBid's badges, `quantity`, `views` and the time left. `/listing` adds the bid count, the reserve line, the condition, the shipping services to the site's market, the returns line, the category path, the store, the seller's membership and country, the bid history (times and amounts only) and the sale outcome when eBid shows one.

Six limits shape every answer, so say them plainly:
- **Values are as shown by eBid.** Bids, buy-now prices, shipping and counts are eBid's own figures for the site you ask; Scavio computes no saving, value or price. Report them as "as shown by eBid", with the country site, the currency and the `fetched_at` time.
- **One shared listing pool, two currencies.** eBid's country sites show the listings offered to their market from one shared pool, each with its own `total`. A listing keeps the seller's currency: on `/listing`, `price` is in that currency and `buy_now_price`, `bid_price` and `starting_bid` carry eBid's `estimate` in the site currency; in search rows `converted` is true when the amount shown is eBid's estimate converted from the seller's currency; on `/completed`, `price` is the seller's currency and `price_estimate` eBid's estimate. Say "eBid's estimate" whenever you quote a converted amount.
- **Ended is not sold.** `/completed` returns ended listings as eBid lists them, and eBid's ended list includes listings that closed with no bid or no buyer: a listing that ended with 0 bids did not sell. Never call these rows sales or their prices sold prices. For one listing's bid count, bid history and sale outcome, open it with `/listing`: `status` is `live`, `ended` (closed without a sale shown) or `sold` (eBid shows how it sold).
- **No bidder or buyer names.** `bid_history` gives each bid's time and amount (with `reserve_met` and `proxy_bid` as shown); `sale` gives the method, the date and the amount, never the buyer; `questions` gives the question and answer text, never the asker; feedback rows never name the other party. Seller and store owner usernames are returned because they are the public storefront key.
- **The country site sets the market.** `country` (default `uk`) picks the site: its language, the currency estimates are shown in, the listings offered there and the shipping shown. Category paths follow the site's language. Every answer echoes `country` and `site` {`code`, `name`, `currency`, `language`}.
- **Home page recently sold list is UK and US only.** `/home` returns `recently_sold` on the `uk` and `us` sites only (null elsewhere); its seller is the listing's seller, never the buyer.

Not available: a shipping calculator for other destinations (`shipping.calculate` true means eBid asks for a destination), search suggestions, price history, a member's town or profile text, watching, bidding, making an offer or contacting a seller.

eBid runs a developer portal that needs registration and a token. This skill reads the public pages on request instead, with no account.

See also: `ebay-product-data` for eBay listings; `nellis-auction-api`, `liquidation-com-api` and `b-stock-api` for liquidation auctions; `bring-a-trailer-api` for car auctions; `tcgplayer-api` for trading card prices; `vinted-api`, `depop-api`, `poshmark-api` and `mercari-api` for other second-hand marketplaces.

## When to trigger

Use this skill when the user asks to:
- Search eBid by keywords or category, with condition, price, buy-now only, item location, distance from a postcode or seller feedback filters
- Check an eBid listing's current bid, buy-now price, shipping, condition, bid count, time left and seller, as shown by eBid
- Read an ended eBid listing's bid times and amounts, and its sale outcome when eBid shows one
- See the ended listings eBid lists for a search or category, with the clear note that ended does not mean sold
- Look up an eBid member's public profile (feedback score and percentage, account tier, member since, listings running, country), their feedback comments or their live listings
- Open an eBid store, find stores by name or owner, or browse the store directory
- List eBid's category tree with its live listing counts, or the listings on a country site's home page

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebid-auction-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebid-auction-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. An eBid call costs 1 credit, so 50 credits cover 50 searches or listing reads.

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
| `POST /api/v1/ebid/search` | Live listings for keywords and / or a category, with eBid's filters, 59 a page, 9 sorts, plus the category counts for the search | 1 |
| `POST /api/v1/ebid/completed` | Ended listings for keywords and / or a category (ended is not sold), 59 a page, with the closing time | 1 |
| `POST /api/v1/ebid/listing` | One listing by id or link, live, ended or sold: prices with eBid's estimates, bids, reserve line, condition, shipping services, returns, category, store, seller, bid history (times and amounts), sale outcome, questions and answers, description | 1 |
| `POST /api/v1/ebid/categories` | The category tree with live listing counts; with `path`, one category with its subcategories and the stores featured there | 1 |
| `POST /api/v1/ebid/seller` | A member's public profile: feedback score and percentage, comment counts, account tier, member since, listings running, country, badges, stores, listings by category | 1 |
| `POST /api/v1/ebid/seller-feedback` | A member's feedback, newest first, 50 a page: rating, role, listing, date, comment, reply | 1 |
| `POST /api/v1/ebid/seller-listings` | A member's live listings offered to the site's market, with search's sorts | 1 |
| `POST /api/v1/ebid/store` | One store by slug or link: description, owner, store categories, the owner's other stores, its live listings | 1 |
| `POST /api/v1/ebid/stores` | Stores whose name matches, the stores of one username, or (without a query) the store directory | 1 |
| `POST /api/v1/ebid/home` | A site's home page lists: featured, closing soon, new listings, recently sold (uk and us only), featured stores | 1 |

## Workflow

1. **Pick the site.** Send `country` on every call (`uk` by default). The site sets the language, the currency estimates are shown in and the listings offered there.
2. **Find listings.** `/search` with `query`, or with `category` alone. Each row carries `listing_id` (the input of `/listing`) and `seller.username`. The answer's `categories[]` gives the category counts for the search, with `category_id` for the `category` filter.
3. **Read one listing.** `/listing` with `id` for the bids, reserve line, condition, shipping services, seller and, once it has closed, the bid history and the sale outcome as shown.
4. **Ended listings.** `/completed` with the same query and filters; then `/listing` on a row to see whether it had bids and whether eBid shows a sale.
5. **Sellers and stores.** `/seller`, `/seller-feedback` and `/seller-listings` with `seller.username`; `/stores` with `query` to find a store, then `/store` with `stores[].slug`; `/categories` for the tree and the stores featured in a category.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search, completed (required unless `category` is set); stores (store name words, or a username with `by: "owner"`) | Keywords as typed in the eBid search box, 1-200 characters (stores: 1-100), e.g. `lego` |
| `category` | search, completed | An eBid category id (`categories[].category_id`, e.g. `642` Coins & Banknotes) |
| `condition` | search, completed | `new`, `used`, `refurbished`, `unused` or `parts` (eBid's condition filter) |
| `min_price`, `max_price` | search, completed | Price bounds in the site's currency |
| `buy_now_only` | search, completed | `true`: only listings with a buy-now price |
| `located_in` | search, completed | Only items located in this country, as a country site code (e.g. `us`; `gb` is read as `uk`) |
| `postcode`, `distance` | search, completed | Together: only items within `distance` (5, 10, 25, 100, 200, 500 or 1000; miles on the English sites) of this postcode or ZIP |
| `min_feedback` | search, completed | Only sellers with at least this feedback score |
| `search_descriptions` | search, completed | `true`: match the query in listing descriptions too |
| `sort` | search, seller-listings | `ending_soonest` (default), `ending_latest`, `title_asc`, `title_desc`, `price_asc`, `price_desc`, `newest`, `used_first`, `new_first` |
| `sort` | completed | `closed_newest` (default), `closed_oldest`, `title_asc`, `title_desc`, `price_asc`, `price_desc`, `newest_start`, `used_first`, `new_first` |
| `sort` | stores | `title_asc`, `title_desc`, `listings_asc`, `listings_desc` (store name search only) |
| `id` | listing | An eBid listing id (`items[].listing_id`, 5-12 digits, e.g. `230666573`) |
| `url` | listing | An ebid.net listing link from any country site, instead of `id` (send one of the two, not both) |
| `path` | categories | A category path as the site's links give it (`subcategories[].path`, e.g. `coins-banknotes/banknotes`; paths follow the site's language). Without it: the top-level tree |
| `username` | seller, seller-feedback, seller-listings (required) | An eBid username (`items[].seller.username`, e.g. `gusfirefly`) or an ebid.net member link |
| `store` | store (required) | A store slug as in its link (`stores[].slug`, e.g. `CoinOtter`) or an ebid.net store link |
| `by` | stores | `title` (default): stores whose name matches; `owner`: the stores of one username |
| `page` | search, completed, seller-listings, store (59 a page); seller-feedback (50 a page); stores (20 a page, name search only) | 1-500 |
| `country` | every endpoint | The eBid site (default `uk`; `gb` is read as `uk`): `uk`, `us`, `au`, `ca`, `ie`, `nz`, `in`, `hk`, `my`, `sg`, `za`, `eu` (Europe hub), `de`, `at`, `fr`, `es`, `it`, `nl`, `be`, `dk`, `se`, `no`, `pt`, `br` |

The English-language sites are `uk`, `us`, `au`, `ca`, `ie`, `nz`, `in`, `hk`, `my`, `sg`, `za` and `eu`; the others are eBid's translated sites, so category names, category paths and eBid's own labels come back in that site's language. The `hk` site shows its estimates in US dollars.

## Examples

### Search

`/search` with `{"query": "lego", "sort": "price_asc"}` on the UK site: `total` 1,276 live listings, 59 a page over 22 pages; the category counts start with Toys & Hobbies (680, `category_id` 17). One row, abridged, as shown by eBid:

```json
{
  "position": 1,
  "listing_id": "245529179",
  "title": "LEGO Star Wars AT-AT Walker Building Set guide",
  "buy_now_price": { "amount": 14.65, "currency": "GBP", "text": "£14.65", "converted": true },
  "bid_price": null,
  "make_offer": false,
  "shipping": { "amount": null, "currency": null, "converted": false, "text": "Free", "calculate": false },
  "seller": { "username": "huntec", "feedback_score": 36, "address_verified": false, "new_member": false, "registered_business": true, "has_store": true },
  "quantity": 1,
  "views": 59,
  "time_left": "Run Until Sold",
  "time_left_seconds": null,
  "run_until_sold": true
}
```

`converted` true: £14.65 is eBid's estimate converted from the seller's own currency.

### Listing

`/listing` with `{"id": "230666573"}` on the UK site: a 1935 Australian one penny coin listed by a seller in Australia, live, 0 bids, No Reserve. Abridged, as shown by eBid:

```json
{
  "country": "uk",
  "site": { "code": "uk", "name": "United Kingdom", "currency": "GBP", "language": "en-GB" },
  "listing_id": "230666573",
  "title": "Australia One Penny 1935 Used Coin 1d Geo V",
  "status": "live",
  "price": { "amount": 0.5, "currency": "AUD" },
  "buy_now_price": { "amount": 0.5, "currency": "AUD", "text": "A$0.50", "estimate": { "amount": 0.26, "currency": "GBP", "text": "£0.26" } },
  "bid_price": { "amount": 0.45, "currency": "AUD", "text": "A$0.45", "estimate": { "amount": 0.23, "currency": "GBP", "text": "£0.23" } },
  "reserve_text": "No Reserve",
  "bids": 0,
  "condition": "used",
  "item_location": "Australia",
  "close_at": "2026-12-05T20:41:39Z",
  "shipping": {
    "to": "Ship to United Kingdom",
    "cost": { "amount": 6.5, "currency": "AUD", "text": "A$6.50 (£3.32)" },
    "services": [{ "service": "Economy Air", "price": { "amount": 6.5, "currency": "AUD", "text": "A$6.50 (£3.32)" } }]
  },
  "returns": "Returns Not Accepted",
  "store": { "name": "Stevos Coins", "slug": "Stevos-Coins" },
  "seller": { "username": "gonzo45", "feedback_score": 10719, "member_for": "18 Years 6 Months 15 Days", "country": "Australia", "country_code": "au" },
  "bid_history": [],
  "sale": null
}
```

On an ended listing, `bid_history` lists each bid's time and amount and `sale` {`method`, `method_text`, `date`, `amount`} says how it sold when eBid shows it; no bidder or buyer is ever returned.

### Ended listings, categories, sellers, stores and home

`/completed` with `{"query": "lego"}` on the UK site: `total` 375 ended listings, newest closed first; the first, a brick-built camera model listed in US dollars, shows `price` USD 29.00 and eBid's `price_estimate` GBP 22.36, closed 2026-12-05 - an ended listing, not a sale. `/categories` with `{"path": "coins-banknotes"}`: Coins & Banknotes (`category_id` 642) with 31,871 live listings in 10 subcategories (Coins 28,807, Banknotes 1,720) and 9 featured stores. `/seller` with `{"username": "gusfirefly", "country": "us"}`: a registered business in the United States, feedback score 27,718, 100% positive over 27,851 comments, account tier PLATINUM, member since 2010-11-08, 266 listings running; `/seller-feedback` for the same member: 50 rows a page, each a rating, the role (SELLER), the listing, the date and the comment; `/seller-listings`: `total` 265. `/store` with `{"store": "CoinOtter"}`: 322 live listings in 10 store categories. `/stores` with `{"query": "coins"}`: 20 stores whose name matches, each with its listing count. `/home` on the UK site: 10 featured, 10 closing soon, 12 new, 12 recently sold and 4 featured stores.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def ebid(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/ebid/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Search the US site for used items with a buy-now price (1 credit)
row = ebid("search", {"query": "silver dollar", "country": "us", "condition": "used", "buy_now_only": True})["data"]["items"][0]

# 2. Read the listing on the same site (1 credit)
l = ebid("listing", {"id": row["listing_id"], "country": "us"})["data"]
print(l["title"], l["status"], l["buy_now_price"], l["bids"], l["seller"]["username"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `country` and `site` {`code`, `name`, `currency`, `language`}; most carry `notes`.

- **listing row** (search, seller-listings, store) - `position`, `listing_id`, `title`, `url`, `image`, `buy_now_price` and `bid_price` (each {`amount`, `currency`, `text`, `converted`} or null), `make_offer`, `shipping` {`amount`, `currency`, `converted`, `text` (e.g. Free), `calculate` (eBid asks for a destination)}, `seller` {`username`, `feedback_score`, `address_verified`, `new_member`, `registered_business`, `has_store`}, `quantity`, `views`, `time_left`, `time_left_seconds`, `run_until_sold`, `listed_ago` (newest sort), `distance` (postcode search).
- **paging** (search, completed, seller-listings, store) - `total` (the site's own count), `page`, `page_size` (59), `pages`, `from`, `to`, `count`, `has_more`.
- **search** - `query`, `sort`, `filters`, paging, `items[]`, `categories[]` {`name`, `count`, `category_id`, `children`}.
- **completed** - `query`, `sort`, `filters`, paging, `items[]` {`position`, `listing_id`, `title`, `url`, `image`, `price` (the seller's currency), `price_estimate` (eBid's estimate in the site currency), `seller`, `quantity`, `views`, `closed_at`, `closed_at_text`, `run_until_sold`}.
- **listing** - `requested_id`, `listing_id`, `title`, `url`, `status` (live, ended or sold), `availability`, `ended_at`, `price` {`amount`, `currency`}, `buy_now_price`, `bid_price`, `starting_bid` (each with `estimate` in the site currency), `fixed_price`, `starting_bid_text`, `reserve_text`, `bids`, `auto_extend`, `listing_type`, `condition`, `condition_text`, `dispatch_time`, `brand`, `barcode`, `quantity`, `views`, `item_location`, `start_at`, `close_at`, `run_until_sold`, `time_left_seconds`, `shipping` {`to`, `cost`, `total_buy_now`, `total_bid`, `services[]` {`service`, `price`}}, `payment_methods`, `returns`, `seller_notice`, `category[]` {`name`, `path`}, `store` {`name`, `slug`}, `seller` {`username`, `feedback_score`, eBid's badges, `member_for`, `recent_activity`, `country`, `country_code`}, `bid_history[]` {`time`, `amount`, `reserve_met`, `proxy_bid`}, `sale` {`method`, `method_text`, `date`, `amount`}, `questions[]` {`question`, `answer`}, `description`, `images`.
- **categories** - `path`, `name`, `category_id`, `total_listings`, `count`, `ancestors`, `subcategories[]` {`name`, `count`, `category_id`, `path`, `children`}, `stores[]` {`name`, `slug`, `owner`, `description`}.
- **seller** - `username`, `feedback_score`, `positive_percent`, `total_comments`, `positive`, `neutral`, `negative`, `account_status` (eBid's tier), `member_since`, `member_since_text`, `last_active` (null: eBid shows it on listings and stores, not the profile), `listings_running`, `seller_country`, `seller_country_code`, `address_verified`, `new_member`, `registered_business`, `stores[]` {`name`, `slug`, `listing_count`}, `listing_categories`.
- **seller-feedback** - `username`, `summary` {`feedback_score`, `positive_percent`, `total_comments`, `positive`, `neutral`, `negative`}, `page`, `page_size` (50), `count`, `has_more`, `items[]` {`id`, `rating`, `rating_label`, `role`, `listing` {`listing_id`, `title`, `url`}, `date`, `date_text`, `comment`, `reply`}.
- **store** - `requested_store`, `name`, `slug`, `url`, `owner` {`username`, `feedback_score`, badges}, `recent_activity`, `description`, `store_categories[]`, `more_stores_by_owner[]`, paging, `items[]`.
- **stores** - `query`, `by`, `mode` (search, owner or directory), `sort`, `page`, `page_size`, `total`, `count`, `has_more`, `stores[]` {`name`, `slug`, `url`, `banner`, `owner`, `listing_count`, `description`}; the directory adds `total_stores` and `categories[]` {`name`, `store_count`, `path`, `children`}.
- **home** - `featured`, `closing_soon`, `new_listings`, `recently_sold` (uk and us only; null elsewhere) [{`position`, `listing_id`, `title`, `url`, `image`, `price`, `seller`}], `featured_stores[]` {`name`, `slug`, `owner`, `description`}.

Dates are ISO 8601 in UTC, read from the site's own date and time zone label; the `*_text` fields keep the date as shown.

## Guardrails

- Name it "eBid (ebid.net, the online auction and buy-now marketplace)" on first mention, and name the country site and the currency with every price.
- Prices: bids, buy-now prices and shipping are "as shown by eBid" for one country site, at the `fetched_at` time. When the amount is eBid's conversion (`estimate`, `price_estimate`, or `converted` true), say it is eBid's estimate and give the seller's own currency amount too. If you convert a currency yourself, say so, with the rate and its date.
- Bids: quote `bid_price` with `bids` and the time left; it is the current or starting bid at that moment, not a price the item sold for.
- Ended listings: call `/completed` rows ended listings, never sales or sold prices. A listing that ended with 0 bids did not sell. Say an item sold only when `/listing` returns `status` "sold" with a `sale`, and quote the sale as eBid shows it.
- People: refer to sellers and store owners by username only. No bidder, buyer, asker or feedback counterparty is ever returned; never try to identify one. Do not look up a member's town or personal details.
- Use: keep every use descriptive - answering the user's question about a listing, a seller, a store or a category at the moment they ask. eBid's terms bar resale and unauthorised commercial use of its service: do not use this skill to resell eBid data, and do not store the answers to build a collection of listings.
- Links and content: refer to listings by title and listing id; do not republish sellers' photos or descriptions.
- Terms: Scavio does not store eBid data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. eBid's terms and conditions cover how its service may be used; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate bids, prices, estimates, sale outcomes, feedback, usernames or listing ids. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: no `query` and no `category` on search or completed; both `id` and `url`, or neither, on listing; an id that is not 5-12 digits; a link that is not an ebid.net listing, member or store link; a `country`, `located_in`, `condition` or `sort` not in the lists; `min_price` above `max_price`; `postcode` without `distance` or the reverse; a `distance` not in eBid's list; a `username`, `store` slug or category `path` in the wrong form; `by`, `sort` or `page` on stores without a `query`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown listing id, an unknown username, a member with no live listing offered to the site's market (seller-listings), an unknown store, a category path that does not exist on that country site (paths follow the site's language).
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebid-auction-api).
- `502` and `503` mean eBid data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- A search with no match returns an empty `items` list, not an error.
- Calls usually answer in 2-8 seconds; some take up to about 15. Allow a client timeout of at least 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.ebid.search({ query: "lego", country: "uk" });
const { data: item } = await scavio.ebid.listing({ id: "230666573" });
const { data: ended } = await scavio.ebid.completed({ query: "lego" });
const { data: feedback } = await scavio.ebid.sellerFeedback({ username: "gusfirefly", country: "us" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.ebid.search(...)`, `completed`, `listing`, `categories`, `seller`, `seller_feedback`, `seller_listings`, `store`, `stores` and `home`, with the same parameter names as keyword arguments (in JavaScript, `sellerFeedback` and `sellerListings`).

## MCP

The Scavio MCP server exposes all 10 endpoints as tools: `search_ebid`, `get_ebid_completed`, `get_ebid_listing`, `get_ebid_categories`, `get_ebid_seller`, `get_ebid_seller_feedback`, `get_ebid_seller_listings`, `get_ebid_store`, `get_ebid_stores` and `get_ebid_home`. eBid is opt-in: add `ebid` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,ebid"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/ebid-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebid-auction-api), [completed](https://scavio.dev/docs/ebid-completed?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebid-auction-api), [listing](https://scavio.dev/docs/ebid-listing?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebid-auction-api), [categories](https://scavio.dev/docs/ebid-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebid-auction-api), [seller](https://scavio.dev/docs/ebid-seller?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebid-auction-api), [seller feedback](https://scavio.dev/docs/ebid-seller-feedback?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebid-auction-api), [seller listings](https://scavio.dev/docs/ebid-seller-listings?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebid-auction-api), [store](https://scavio.dev/docs/ebid-store?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebid-auction-api), [stores](https://scavio.dev/docs/ebid-stores?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebid-auction-api), [home](https://scavio.dev/docs/ebid-home?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebid-auction-api). Platform page: [scavio.dev/ebid-api](https://scavio.dev/ebid-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=ebid-auction-api).
