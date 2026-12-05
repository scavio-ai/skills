---
name: curtsy-api
description: Curtsy API for Curtsy (curtsyapp.com, the US women's fashion resale marketplace, app-first; US listings, prices in US dollars) - what is listed for sale on Curtsy, as shown by Curtsy to a visitor without an account - each listing's price, the price with Curtsy's buyer fee as shown by Curtsy, the retail price as entered on the listing, shipping, size, condition, brand, badges and price drops, the listings Curtsy shows as similar, and a seller's closet, public stats and reviews, with sellers identified by id only (on 2026-12-05 the brand directory listed 5,086 brands; the category tree had 14 top-level categories and 498 categories in all; Curtsy showed 10 trending searches) with listing search by keyword with category, brand, size, color, price, new-with-tags, free-shipping, occasion, formality, length and sleeve filters and 5 sorts, 24 a page up to 100 pages; one listing with optional comments; similar listings; a brand's, a category's or an editorial collection's listings; a seller's closet; a seller's reviews; the brand directory; the category tree; search suggestions; trending searches. 12 endpoints, 1 credit each; product with comments 2. No sold listings or sold prices, no seller names.
version: 1.0.0
tags: curtsy, curtsyapp, curtsy-api, curtsy-listings, curtsy-search, curtsy-closet, curtsy-sellers, curtsy-seller-reviews, curtsy-brands, curtsy-categories, curtsy-collections, curtsy-trending, womens-fashion, womens-clothing, resale, pre-owned-fashion, secondhand-clothing, seller-reviews, marketplace, usd, ecommerce, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 180
    throttle: 1
    homepage: https://scavio.dev/curtsy-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api
---

# Curtsy API - Listings, Closets, Seller Reviews, Brands

Read Curtsy (curtsyapp.com, the US women's fashion resale marketplace, app-first): listing search, one listing, similar listings, a brand's listings, a category's listings, an editorial collection's listings, a seller's closet, a seller's reviews, the brand directory, the category tree, search suggestions and trending searches. All 12 endpoints return structured JSON and cost 1 credit each; a listing read with its comments costs 2.

**The job this skill is for: what is listed for sale on Curtsy, and how its sellers are rated, as shown by Curtsy.** Every listing row carries `id`, `title`, `brand`, `size`, `size_category`, `nwt` (new with tags), `price`, `price_with_fees` (the price with Curtsy's buyer fee, as shown by Curtsy), `retail_price` (the original retail price as entered on the listing), `shipping_price`, `free_shipping`, `loves`, `posted_at`, `badges`, `price_drop` (when Curtsy shows its price-drop badge) and `seller_id`. `/product` adds the condition, color, description, `buyer_fee`, `discount_percent`, Curtsy's badges, whether offers are allowed, availability, images and the seller's public stats.

Six limits shape every answer, so say them plainly:
- **Values are as shown by Curtsy.** Curtsy is a US marketplace in US dollars. Prices, the price with Curtsy's buyer fee, retail prices, shipping, badges, price drops, `discount_percent`, loves and seller stats are Curtsy's own figures. Scavio computes no price, discount or saving. Report them as "as shown by Curtsy", with the `fetched_at` time.
- **Listings for sale only.** Curtsy does not show sold listings or sold prices to a visitor without an account, so none are returned. The only sales figure is a seller's `sales` count. There is no price history.
- **No result totals.** Curtsy shows no totals. `/search`, `/brand`, `/category` and `/collection` return 24 listings a page, pages 1-100; `has_more` is true when a page came back full or nearly full (20 or more rows), because Curtsy leaves out listings that sold or were hidden after the page was built, so a page that is not the last can hold a few under 24. `/closet` returns 50 a page, pages 1-50. `/similar` returns up to 50. `/seller-reviews` returns all the reviews Curtsy shows for the seller in one answer.
- **A brand word opens the brand page.** When the search words are a brand, Curtsy opens that brand's page: `page_type` is `brand`, `brand` names it and the rows carry `price_with_fees` and `retail_price`. On a plain text search (`page_type` `search`), rows carry `price`, `shipping_price` and `attributes` (category levels, color, sleeve, length, formality, occasion, season, style, tags); `price_with_fees` and `retail_price` are null there and come from `/product`.
- **Sizes follow the category.** `size` is sent as a shoe size on footwear and as a pant size on bottoms (pants, jeans, skirts, shorts), the way Curtsy filters them; `filters.size_sent_as` says where it went and `size_filter` says which size filter a brand or category page takes. `shoe_size` and `pant_size` can also be sent directly.
- **Sellers by id only.** Every Curtsy seller is a private individual. A seller is returned as `seller_id` with the closet's public stats (joined, last seen, sales, purchases, positive ratings, time to ship, response time, loves, item and review counts) and nothing else: no name, handle, photo, birthday, location, bio or body measurement. A title, description, comment or review that names a person, carries a social handle or a height or weight is withheld (listed in `withheld`). A review never carries its reviewer, and reviews Curtsy marks private are dropped (`private_dropped`).

Not available: sold listings and sold prices (only a seller's sold count shows), price history, markets other than the US, and reviewer or commenter names.

Curtsy publishes no public API. This skill reads the public pages on request instead, with no account.

See also: `poshmark-api`, `depop-api`, `mercari-api`, `thredup-api` and `vinted-api` for other clothing resale marketplaces; `grailed-api` for menswear and womenswear resale.

## When to trigger

Use this skill when the user asks to:
- Search Curtsy listings by keyword, optionally within a category or brands, with size, shoe size, pant size, color, price range, new-with-tags, free-shipping, occasion, formality, length or sleeve filters, sorted featured, most recent, most popular or by price
- Read one Curtsy listing's price, the price with Curtsy's buyer fee, the retail price as entered, shipping, size, condition, brand, category, badges, photos and the seller's public stats, as shown by Curtsy, optionally with its comments
- Find the listings Curtsy shows as similar to one listing
- Browse one brand's, one category's or one of Curtsy's editorial collections' listings, with sort and filters
- Read a Curtsy seller's closet (public stats and listings for sale) or reviews, by seller id
- Look up a brand in Curtsy's brand directory, list Curtsy's category tree, read Curtsy's search suggestions for a few letters, or its trending searches

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Curtsy call costs 1 credit (a listing with its comments 2), so 50 credits cover 50 searches or listing lookups.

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
| `POST /api/v1/curtsy/search` | Listings for sale for keywords, optionally within a category or brands, with filters and 5 sorts; 24 a page, up to 100 pages | 1 |
| `POST /api/v1/curtsy/product` | One listing by id or link: price, price with Curtsy's buyer fee, buyer fee, retail price as entered, discount percent, shipping, condition, size, brand, category, badges, availability, images, seller stats; optional comments | 1; with `include_comments` 2 (1 when the comments do not answer) |
| `POST /api/v1/curtsy/similar` | The listings Curtsy shows as similar to one listing, up to 50 | 1 |
| `POST /api/v1/curtsy/brand` | One brand's listings by route or name, optionally within a category, with filters and sort; 24 a page | 1 |
| `POST /api/v1/curtsy/category` | One category's listings by route or path, with its subcategories, filters and sort; 24 a page | 1 |
| `POST /api/v1/curtsy/collection` | One of Curtsy's editorial collections: name, description, listings; 24 a page | 1 |
| `POST /api/v1/curtsy/closet` | One seller's closet by seller id: public stats and listings for sale; 50 a page | 1 |
| `POST /api/v1/curtsy/seller-reviews` | All the reviews Curtsy shows for one seller: rating, label, text, date, shipped label, compliments, problems | 1 |
| `POST /api/v1/curtsy/brands` | Curtsy's brand directory (about 5,000 brands), optionally one letter | 1 |
| `POST /api/v1/curtsy/categories` | Curtsy's category tree, 3 levels | 1 |
| `POST /api/v1/curtsy/suggestions` | The suggestions Curtsy's search box shows for the start of a search | 1 |
| `POST /api/v1/curtsy/trending` | The searches Curtsy shows as trending | 1 |

## Workflow

1. **Find listings.** `/search` with `query`, optionally `category` (a path from `/categories`) or `brand_id` (ids from `/brands` or `/suggestions`). Each row carries `id` (the input of `/product` and `/similar`) and `seller_id` (the input of `/closet` and `/seller-reviews`).
2. **Browse.** `/brand` with a `route` from `/brands` (or a brand name), optionally with a category `route`; `/category` with a `route` or `path` from `/categories`; `/collection` with a collection's `id` and `slug`. All take `sort`, `page` and the filters.
3. **Read one listing.** `/product` with `id` for the price, the price with Curtsy's buyer fee, the retail price as entered, condition, badges and the seller's stats; add `include_comments` for the comments (text and date only). `/similar` with the same `id` for the listings Curtsy shows next to it.
4. **Sellers.** `/closet` with `seller_id` for the public stats and the listings for sale; `/seller-reviews` with the same `seller_id` for the reviews.
5. **Help with words.** `/suggestions` with the first letters of a search; `/trending` for the searches Curtsy shows as trending.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | Keywords as typed in the Curtsy search box, 1-120 characters, e.g. `red dress`. A brand name opens that brand's page |
| `category` | search | A category path as `/categories` spells it (`categories[].path`), e.g. `footwear` or `clothing > dresses, jumpsuits & sets > dress` |
| `brand_id` | search | Up to 5 Curtsy brand ids (`brands[].id`), e.g. `atwxW4EuDt` |
| `brand` | brand (required) | A brand route (`brands[].route`, e.g. `free-people`), a brand name (`Free People`) or a brand link |
| `category` | brand | A category route (`categories[].route`), e.g. `/jeans-and-denim` |
| `category` | category (required) | A category route (`/footwear`, `/activewear/activewear-tops/sports-bras`), its path (`activewear > activewear tops > sports bras`) or a category link |
| `id`, `slug` | collection (send `id` with its `slug`, or `url`) | A collection id (10 letters and digits, e.g. `NJWfxwpxrH`) and its slug as in its link (`hiking-layers`) |
| `sort` | search, brand, category, collection | `featured` (default), `recent`, `popularity`, `price_asc`, `price_desc` |
| `page` | search, brand, category, collection | 1-100, 24 listings each (default 1) |
| `size` | search, brand, category | `XXS`, `XS`, `S`, `M`, `L`, `XL`, `XXL`, `1X`-`5X`, petite sizes (`XS petite`); on footwear it is sent as a shoe size, on bottoms as a pant size |
| `shoe_size` | search, brand, category | `5` to `13.5` in half sizes |
| `pant_size` | search, brand, category | `XS`-`XL` or `23` to `34` |
| `color` | search, brand, category | `black`, `gray`, `white`, `silver`, `gold`, `tan`, `brown`, `red`, `orange`, `yellow`, `green`, `blue`, `purple`, `pink` |
| `price_min`, `price_max` | search, brand, category | Listing price bounds in US dollars, 0-100,000 |
| `nwt` | search, brand, category | `true`: new with tags only |
| `free_shipping` | search, brand, category | `true`: free shipping only |
| `occasion` | search, brand, category | `gameday`, `gala`, `prom`, `wedding`, `cocktail party`, `work / interview`, `day party`, `vacation` |
| `formality` | search, brand, category | `casual`, `semi-formal`, `business casual`, `very formal` |
| `length` | search, brand, category | `mini`, `knee`, `midi`, `maxi`, `hi-lo` |
| `sleeve` | search, brand, category | `strapless`, `spaghetti straps`, `sleeveless`, `short`, `3/4`, `long` |
| `id` | product, similar (send `id` or `url`) | A listing id (`items[].id`, 10 letters and digits, e.g. `XKLVmgckr0`) |
| `url` | product, similar, collection | A curtsyapp.com listing or collection link, instead of the id |
| `include_comments` | product | `true`: add the listing's comments (type, text, date; 2 credits) |
| `seller_id` | closet, seller-reviews (required) | A seller id (`items[].seller_id`, 10 letters and digits, e.g. `0C7Dv1HWNQ`) or a closet link |
| `page` | closet | 1-50, 50 listings each (default 1) |
| `letter` | brands | One letter `a`-`z`, or `#` for brands starting with a digit or symbol; without it, the whole directory |
| `query` | suggestions (required) | The start of a search, 1-80 characters, e.g. `lulu` |

List filters (up to 6 values) take an array or a comma-separated string. `/categories` and `/trending` take no parameters.

## Examples

### Search

`/search` with `{"query": "red dress", "sort": "price_asc"}`: `page_type` `search`, `count` 24, `has_more` true. Text-search rows carry `price`, `shipping_price` and `attributes`, with `price_with_fees` and `retail_price` null. The second row, abridged, as shown by Curtsy:

```json
{
  "position": 2,
  "id": "VJ0PZX7Yz9",
  "title": "Red old navy long sleeve",
  "brand": "Old Navy",
  "size": "M",
  "price": 2,
  "price_with_fees": null,
  "retail_price": null,
  "shipping_price": 4.95,
  "loves": 9,
  "seller_id": "fnFsIW3kKp",
  "attributes": { "category_l1": "clothing", "category_l2": "tops", "category_l3": "tees", "color": "red", "sleeve": "long", "formality": "casual", "season": ["colder weather"] }
}
```

### Product

`/product` with `{"id": "XKLVmgckr0", "include_comments": true}`. Abridged, as shown by Curtsy:

```json
{
  "id": "XKLVmgckr0",
  "title": "Free people barrel flare jeans",
  "brand": { "id": "atwxW4EuDt", "name": "Free People", "route": "free-people" },
  "category": { "id": "jeans", "name": "Jeans & Denim", "route": "/jeans-and-denim" },
  "size": "26",
  "condition": "Never Worn",
  "nwt": false,
  "price": 35,
  "price_with_fees": 39.5,
  "buyer_fee": 4.5,
  "retail_price": 98.01,
  "discount_percent": 64,
  "shipping_price": 0,
  "badges": [{ "type": "cart_adds", "value": 3 }, { "type": "popular_in_brand", "value": null }],
  "offers_allowed": true,
  "sold": false,
  "availability": "InStock",
  "loves": 38,
  "seller": { "seller_id": "LDL7hcjOtk", "joined": "Dec 2022", "last_seen": "3 days ago", "sales": 0, "purchases": 5, "positive_ratings": "97%", "response_time": "2.6 days", "loves": 14 },
  "comments_read": true
}
```

USD 39.50 is the price with Curtsy's buyer fee and USD 4.50 the buyer fee, both as shown by Curtsy on the listing; USD 98.01 is the retail price as entered on the listing. A list row's `price_with_fees` is the figure that feed shows; for one listing, quote `/product`, with its `fetched_at`.

### Closet and seller reviews

`/closet` with `{"seller_id": "0C7Dv1HWNQ"}`:

```json
{
  "seller_id": "0C7Dv1HWNQ",
  "joined": "Mar 2025",
  "last_seen": "4 days ago",
  "sales": 4,
  "purchases": 1,
  "positive_ratings": "100%",
  "time_to_ship": "1.2 days",
  "response_time": "7 hours",
  "loves": 8,
  "item_count": 15,
  "review_count": 4
}
```

The closet answer carries that `seller` block, `count` 15 listings for sale and `has_more` false.

`/seller-reviews` with `{"seller_id": "vY8q0ubhYQ"}`: `review_count` 88 (Curtsy's own count), `count` 82 returned and `private_dropped` 6; 78 rated 5, 3 rated 4 and 1 rated 3 (`rating_label` "Needs improvement", `problems` ["item condition"]). One row:

```json
{
  "position": 2,
  "id": "b12CEJ61X6",
  "rating": 5,
  "rating_label": "Positive",
  "text": null,
  "date": "07/13/24",
  "shipped_label": "Shipped in 1 day",
  "compliments": [],
  "problems": [],
  "automated": false
}
```

### Browsing and directories

`/brand` with `{"brand": "free-people"}`: brand Free People (id `atwxW4EuDt`), `size_filter` `size`, 24 listings, `has_more` true. `/category` with `{"category": "/footwear", "size": "8"}`: category Footwear with 9 subcategories, `size_filter` `shoe_size`, the size sent as a shoe size (`filters.size_sent_as` `shoe_size`), 24 listings. `/collection` with `{"id": "NJWfxwpxrH", "slug": "hiking-layers"}`: the collection "Hiking Layers", `curated_by_curtsy` true, 24 listings. `/similar` with `{"id": "XKLVmgckr0"}`: 50 similar listings. `/brands` with `{"letter": "f"}`: 176 brands under F out of 5,086. `/categories`: 14 top-level categories, 498 in all. `/suggestions` with `{"query": "lulu"}`: 10 suggestions of type `brand` (lulus, lululemon), `query` and `brand_category` (lululemon leggings, with its category path). `/trending`: 10 searches, led by patagonia, western and zara.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def curtsy(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/curtsy/{endpoint}", headers=HEADERS, json=body, timeout=180)
    r.raise_for_status()
    return r.json()

# 1. Free People jeans in pant size 26, most recent first (1 credit)
row = curtsy("brand", {"brand": "free-people", "category": "/jeans-and-denim", "size": "26", "sort": "recent"})["data"]["items"][0]

# 2. Read the listing (1 credit)
p = curtsy("product", {"id": row["id"]})["data"]
print(p["title"], p["condition"], p["price"], p["price_with_fees"], p["shipping_price"])

# 3. The seller's reviews, by seller id (1 credit)
r = curtsy("seller-reviews", {"seller_id": p["seller"]["seller_id"]})["data"]
print(r["review_count"], [(x["rating"], x["date"], x["shipped_label"]) for x in r["reviews"][:5]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `country` "us", `currency` "USD" and `notes` that restate the limits.

- **listing row** (search, similar, brand, category, collection, closet) - `position`, `id`, `title`, `url`, `brand`, `size`, `size_category`, `nwt`, `price`, `price_with_fees` (the price with Curtsy's buyer fee, as shown by Curtsy), `retail_price` (as entered on the listing), `shipping_price`, `free_shipping`, `loves`, `posted_at`, `posted_ago`, `image`, `image_count`, `seller_id`, `badges` {`hot`, `steal`, `new`, `just_listed`}, `price_drop` {`percent`, `amount`} (when Curtsy shows its price-drop badge), `attributes` (text-search rows: `category_l1`-`category_l3`, `color`, `sleeve`, `length`, `formality`, `occasion`, `season`, `style`, `tags`), `withheld`. In a closet, `brand` is often null; the title usually names it.
- **feed pages** (brand, category, collection) and **search** - `page`, `page_size` (24), `count`, `has_more`, `items[]`, `sort`, `filters` (as applied, with `size_sent_as`). Search adds `query`, `page_type` (`search` or `brand`), `redirected_to` (the Curtsy page the search opened), `brand`, `category`, `brand_id`. Brand adds `brand` {`id`, `name`, `route`, `url`}, `category`, `size_filter`. Category adds `category` {`name`, `path`, `route`}, `subcategories[]` {`name`, `route`}, `size_filter`. Collection adds `collection` {`id`, `slug`, `name`, `description`, `curated_by_curtsy`, `url`}.
- **product** - `requested_id`, `id`, `url`, `title`, `brand` {`id`, `name`, `route`}, `category` {`id`, `name`, `route`}, `size`, `size_category`, `condition`, `nwt`, `color`, `description`, `price`, `price_with_fees`, `buyer_fee`, `retail_price`, `discount_percent`, `shipping_price`, `badges[]` {`type`, `value`} (new, trending, great_deal / good_deal, cart_adds, as shown by Curtsy), `offers_allowed`, `sold`, `available`, `availability`, `item_condition`, `loves`, `listed_ago`, `images`, `image_count`, `seller`, `withheld`; with `include_comments`: `comments[]` {`type`, `text`, `date`, `withheld`} and `comments_read`.
- **seller** (product, closet, seller-reviews) - `seller_id`, `joined`, `last_seen`, `sales`, `purchases`, `positive_ratings`, `time_to_ship`, `response_time`, `loves`, `item_count`, `review_count`, `closet_url`. Nothing else about a seller is returned.
- **similar** - `id`, `count` (up to 50), `items[]`.
- **closet** - `seller_id`, `seller`, `page`, `page_size` (50), `count`, `has_more` (true until the closet's own listing count is reached), `items[]`.
- **seller-reviews** - `seller_id`, `seller`, `review_count` (Curtsy's own count; it can differ from the reviews returned), `count`, `private_dropped`, `reviews[]` {`position`, `id`, `rating` (5 = positive), `rating_label`, `text`, `date`, `created_at`, `shipped_label`, `compliments`, `problems`, `reasons`, `automated` (an order canceled before the buyer reviewed it), `automated_text`, `item_image`, `withheld`}.
- **brands** - `letter`, `total_brands`, `count`, `brands[]` {`position`, `letter`, `id`, `name`, `route`, `url`}.
- **categories** - `top_level`, `count`, `categories[]` {`name`, `singular_name`, `plural_name`, `path`, `route`, `level`, `children[]`}.
- **suggestions** - `query`, `count`, `suggestions[]` {`position`, `type` (`brand`, `query`, `brand_category`), `text`, `brand_id`, `brand_name`, `category_path`}.
- **trending** - `count`, `searches[]` (in Curtsy's order).

Dates are as Curtsy gives them: ISO timestamps on listings and comments, `MM/DD/YY` on reviews, relative text (`3 days ago`) for `posted_ago`, `listed_ago` and `last_seen`.

## Guardrails

- Name it "Curtsy (curtsyapp.com, the US women's fashion resale marketplace)" on first mention, and give every price in US dollars.
- Prices and fees: prices, shipping, badges, price drops, `discount_percent` and seller stats are "as shown by Curtsy" at the `fetched_at` time. Describe `price_with_fees` only as "the price with Curtsy's buyer fee, as shown by Curtsy" and `buyer_fee` as Curtsy's buyer fee as shown on the listing; describe `retail_price` as "the retail price as entered on the listing". Never call a fee hidden or extra, never compute a "real" price or discount, never call a listing the cheapest, a bargain or a saving, and never comment on Curtsy's fees. Badges such as `steal`, `great_deal` or `hot` are Curtsy's own labels: quote them as Curtsy's.
- Sold data: never give a sold price, a last sale or a price history: Curtsy does not show them to visitors, and this skill does not return them. Do not infer them from listing prices or price drops.
- Lists: say that Curtsy shows no totals and that `has_more` is read from how full the page came back; say similar listings are the ones Curtsy shows (up to 50), not every comparable listing.
- People: refer to sellers by `seller_id` only. Never try to find a seller's name, handle, photo, location or contact details, never join a seller id to a person, and never identify a reviewer or commenter. Do not quote withheld text or try to recover it.
- Use: keep every use descriptive - answering the user's own question about a listing, a brand, a category or a seller at the moment they ask. Curtsy's terms of service prohibit using bots, scraping tools or other automated methods to access its services except as expressly authorized by Curtsy. Do not store the answers, build a collection of listings, prices or sellers from them, republish or resell them, track prices over time, or feed them into any model or dataset. Scavio does not store Curtsy data: each call fetches the public page at the moment the request asks for it, with no response cache. Read Curtsy's current terms for your use case and get your own advice. This is not legal advice.
- Links and content: refer to listings by title and id; do not republish photos, descriptions, comments or review text.
- Never fabricate prices, fees, ratings, counts, ids or labels. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: search with no `query`; a `sort`, `size`, `shoe_size`, `pant_size`, `color`, `occasion`, `formality`, `length` or `sleeve` value not in the lists (the error lists the allowed values); a size not taken by the category (a letter size on footwear); more than 6 values in a list filter or more than 5 `brand_id`s; `price_min` above `price_max`; a `page` out of range; no `id` or `url` on product and similar; an id that is not 10 letters and digits; a link that is not a curtsyapp.com link of the right kind; a `category` that is not a Curtsy route or path; a collection `slug` that is not lower-case letters, digits and hyphens; a `letter` that is not one letter or `#`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: an unknown listing, brand, category, collection or seller id, or a closet that is private or gone.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api).
- `502` and `503` mean Curtsy data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`. Sorting the largest brands by price (`price_asc`, `price_desc`) can take Curtsy over a minute and end in an uncharged `502`; `recent`, `popularity` and `featured` answer in seconds.
- With `include_comments`, a comments read that fails still returns the listing, with `comments_read` false and 1 credit charged.
- A search with no match, or a page past the last, returns an empty list, not an error.
- Most calls answer in 1-6 seconds. Allow a client timeout of at least 180 s.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.122.0
npm install scavio@0.123.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.curtsy.search({ query: "red dress", sort: "price_asc" });
const { data: item } = await scavio.curtsy.product({ id: "XKLVmgckr0" });
const { data: closet } = await scavio.curtsy.closet({ seller_id: "0C7Dv1HWNQ" });
const { data: reviews } = await scavio.curtsy.sellerReviews({ seller_id: "vY8q0ubhYQ" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.curtsy.search(...)`, `product`, `similar`, `brand`, `category`, `collection`, `closet`, `seller_reviews`, `brands`, `categories`, `suggestions` and `trending`, with the same parameter names as keyword arguments (in JavaScript, `sellerReviews`).

## MCP

The Scavio MCP server exposes all 12 endpoints as tools: `search_curtsy`, `get_curtsy_product`, `get_curtsy_similar`, `get_curtsy_brand`, `get_curtsy_category`, `get_curtsy_collection`, `get_curtsy_closet`, `get_curtsy_seller_reviews`, `get_curtsy_brands`, `get_curtsy_categories`, `get_curtsy_suggestions` and `get_curtsy_trending`. Curtsy is opt-in: add `curtsy` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.124.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,curtsy"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/curtsy-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api), [product](https://scavio.dev/docs/curtsy-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api), [similar](https://scavio.dev/docs/curtsy-similar?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api), [brand](https://scavio.dev/docs/curtsy-brand?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api), [category](https://scavio.dev/docs/curtsy-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api), [collection](https://scavio.dev/docs/curtsy-collection?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api), [closet](https://scavio.dev/docs/curtsy-closet?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api), [seller reviews](https://scavio.dev/docs/curtsy-seller-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api), [brands](https://scavio.dev/docs/curtsy-brands?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api), [categories](https://scavio.dev/docs/curtsy-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api), [suggestions](https://scavio.dev/docs/curtsy-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api), [trending](https://scavio.dev/docs/curtsy-trending?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api). Platform page: [scavio.dev/curtsy-api](https://scavio.dev/curtsy-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=curtsy-api).
