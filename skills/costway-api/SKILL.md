---
name: costway-api
description: Costway API for Costway, the online home, furniture, appliance, outdoor and baby store, on two storefronts - costway.com in USD (the default) and costway.ca in CAD, each with its own listings and prices - what an item costs on Costway today as the site shows it - search by keywords (a kind of item, a room, a material or a product name), 48 items a page on costway.com and 36 on costway.ca, up to 200 pages, sorted by relevance, price, rating or best sellers, each item with its name, link, price, the compare figure ("Comp. Value" on costway.com) and the saving line as printed, the card's tags (Clearance, New Arrivals, Bestseller), offer line, limited time offer badge, stock line, "sold recently" line, free shipping and 2-Day Delivery flags, colour swatch count, size line and review count; one item by link or page name with SKU, item number, brand, price, compare figure and saving line as printed, the sale label, the coupon line and code, availability, rating and review count, shipping terms (free shipping, handling and transit days), return terms, the option selectors (colour, set or size) with the values offered, the Specifications table, the category path and the main image (on 2026-12-13 the search office chair on costway.com counted 85 pages of 48, the 500 LBS Ergonomic Big and Tall Office Chair showing 194.99 USD with Comp. Value 199.99 USD, the line "Save $5.00 (2%)" and "Only 9 left in stock - order soon" as printed; the Criss Cross Home Office Chair with Airbag Lumbar Support read 119.99 USD, in stock, SKU JV14775, free shipping with 0 to 1 handling days and 2 to 5 transit days, 30-day free returns by mail, 3 colours, not yet reviewed). 2 endpoints, 1 credit each; usually 2 to 9 s, allow 45 s. No category listings, filters, review texts, other-language storefronts or the UK store.
version: 1.0.0
tags: costway, costway-api, costway-com, costway-ca, costway-canada, costway-search, costway-product, costway-prices, costway-furniture, costway-home, costway-outdoor, costway-appliances, costway-baby, costway-office-chair, costway-clearance, costway-sku, furniture-prices, home-furniture, office-chairs, patio-furniture, home-appliances, baby-gear, product-specifications, shipping-terms, return-terms, product-options, product-data, us, ca, usd, cad, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 45
    throttle: 1
    homepage: https://scavio.dev/costway-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=costway-api

---

# Costway API (costway.com, costway.ca) - Furniture, Home and Outdoor Prices in USD and CAD, Search, SKU, Specs, Shipping

Read Costway, the online home, furniture, appliance, outdoor and baby store, on costway.com (United States) and costway.ca (Canada). Search by keywords and read one item by link or page name with its Specifications table, options, shipping and return terms. Both endpoints return structured JSON and cost 1 credit each.

**Two markets, each with its own listings and prices.** `country` `us` (the default) reads costway.com with prices in USD; `ca` reads costway.ca (English) with prices in CAD. Each price is the one that storefront shows; nothing is converted.

Costway is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by Costway; Scavio fetches the public page on request.

**The job this skill is for: catalogue and price lookups on Costway - what an item costs on costway.com or costway.ca today as the site shows it, with the compare figure and the saving line the site prints, what a search holds and in which order, and the full detail of one item: SKU and item number, availability, rating, the option selectors, shipping and return terms and the Specifications table (dimensions, materials, weight capacity, package contents).** Search rows carry `name`, `url`, `price`, `compare_price`, `compare_label`, `save_text`, `tags`, `offer_text`, `limited_time_offer`, `stock_label`, `sold_recently`, `free_shipping`, `two_day_delivery`, `colors_shown`, `sizes_label` and `review_count`. `/product` adds `sku`, `item_no`, `brand`, `sale_label`, `coupon`, `availability`, `rating`, `shipping`, `returns`, `options`, `specifications`, `categories` and `image`.

Five limits shape every answer, so say them plainly:
- **1 credit per call, every endpoint and market.** `credits_used` in the response is the truth. A not-found (`404`: an unknown item, or a page past the last) and a search that matches nothing are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 9 s; allow 45 s.** Set a client timeout of 45 s, or slower calls will be cut off before they answer.
- **Prices as shown on Costway, in the market's currency.** `price` is the price shown; `compare_price` is the second figure the site prints next to it (labelled "Comp. Value" on costway.com, `compare_label` gives the label; unlabelled on costway.ca, where `compare_label` is null); `save_text` is the saving line exactly as printed. Each is null where the site prints none. Savings are never computed.
- **No result count.** The site prints none: `pages` is the last page number the site's pagination shows, 48 items a page on costway.com and 36 on costway.ca, pages 1 to 200.
- **Search and sort only.** Category listings and the site's filters are not offered; narrow a search with sharper keywords and a sort.

Not available: category listings, filters, review texts, the long description, the French costway.ca pages, the UK store and the other European storefronts, ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `wayfair-api` for Wayfair, `vidaxl-api` for vidaXL, `ikea-api` for IKEA and `ashley-furniture-api` for Ashley.

## When to trigger

Use this skill when the user asks to:
- Search Costway by keywords - a kind of item, a room, a material or a product name (office chair, sofa, patio set, mini fridge, crib) - with each item's price, compare figure and saving line as shown, tags, stock line and delivery flags
- Sort a Costway search by price, rating or best sellers, on costway.com or costway.ca
- Read one Costway item by link: price, availability, SKU and item number, rating and review count, the coupon line, shipping and return terms
- See the options of a Costway item (colour, set or size) with the selected value and which values are offered
- Read the Specifications table of a Costway item: dimensions, materials, net weight, weight capacity, assembly, package contents

Do not use it for category pages, filters, review texts, the UK or other European Costway stores, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=costway-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=costway-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Costway call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every endpoint: usually 2 to 9 s; allow 45 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/costway/search` | One page of Costway items for keywords (e.g. `office chair`), 48 a page on costway.com and 36 on costway.ca, sorted by relevance, price, rating or best sellers: each item's name, link, price, compare figure and saving line as printed, tags, offer line, limited time offer badge, stock line, "sold recently" line, free shipping and 2-Day Delivery flags, colour swatch count, size line and review count, with the last page number | 1 |
| `POST /api/v1/costway/product` | One Costway item by link or page name: name, SKU, item number, brand, price, compare figure and saving line as printed, sale label, limited time offer flag, coupon line and code, availability, rating and review count, shipping and return terms, the option selectors with their values, the Specifications table, the category path and the main image | 1 |

## Workflow

1. **Pick the market.** `country` `us` (costway.com, USD; the default) or `ca` (costway.ca, CAD). A product link sets the market by itself.
2. **Find items.** `/search` with `query` (keywords as typed in the site's search box). A search that matches nothing answers `count` 0 with a note, and is charged.
3. **Sort.** `sort` `relevance` (the site's own order; the default), `price_asc`, `price_desc`, `rating` or `best_sellers`.
4. **Page.** `pages` is the last page number the site's pagination shows; send `page` 2 and up while `has_next_page` is true. A page past the last is a charged `404`.
5. **Read an item.** `/product` with `url` set to an item's `url` (a costway.com or costway.ca link), or `path` set to its page name (`<name>.html`) with `country`. Search rows carry no rating, options or specifications; `/product` has them.
6. **Answer.** Quote prices, compare figures and saving lines "as shown on Costway" in the market's currency, with the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. Keywords as typed in the site's search box: a kind of item, a room, a material or a product name (e.g. `office chair`); up to 150 characters, with at least one letter or digit |
| `page` | Page number, 1 (default) to 200; 48 items a page on costway.com, 36 on costway.ca |
| `sort` | `relevance` (the site's own order; the default), `price_asc`, `price_desc`, `rating` or `best_sellers` |
| `country` | `us` (default; costway.com, USD) or `ca` (costway.ca, CAD). `usa`, `united states`, `can` and `canada` are accepted |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `url` | A Costway product link as `items[].url` gives it, e.g. `https://www.costway.com/criss-cross-home-office-chair-with-airbag-lumbar-support.html`. The link sets the market (costway.com = `us`, costway.ca = `ca`). Send `url` or `path`, not both |
| `path` | The product link's page name, e.g. `criss-cross-home-office-chair-with-airbag-lumbar-support.html`, with `country` |
| `country` | `us` (default) or `ca`. With `url`, leave it out or make it match the link |

## Examples

Captured on 2026-12-13 on costway.com (USD). Some rows and some fields are left out.

### Search

`/search` with `{"query": "office chair"}`: `country` "us", `currency` "USD", `page` 1, `per_page` 48, `sort` "relevance", `pages` 85, `count` 48, `has_next_page` true. One row:

```json
{
  "name": "500 LBS Ergonomic Big and Tall Office Chair with Faux Leather",
  "url": "https://www.costway.com/400-lbs-ergonomic-big-and-tall-office-chair-with-faux-leather.html",
  "price": 194.99,
  "compare_price": 199.99,
  "compare_label": "Comp. Value",
  "save_text": "Save $5.00 (2%)",
  "tags": [],
  "offer_text": null,
  "limited_time_offer": true,
  "stock_label": "Only 9 left in stock - order soon",
  "sold_recently": null,
  "free_shipping": false,
  "two_day_delivery": true,
  "colors_shown": 3,
  "sizes_label": null,
  "review_count": null
}
```

On the same page, the Ergonomic Mesh Office Chair with Adjustable Back Height and Armrests read `price` 129.99 with the offer line "Spend $400 & Save $45" and 18 reviews; the Kneading Massage Office Chair with Adjustable Headrest read 157.99 with the tag "Clearance".

Report it as "Costway (costway.com) lists 85 pages of results for office chair, 48 a page. The 500 LBS Ergonomic Big and Tall Office Chair with Faux Leather shows 194.99 USD, Comp. Value 199.99 USD, with the line Save $5.00 (2%) and Only 9 left in stock - order soon, as printed. Prices as shown on Costway".

### Product

`/product` with `{"url": "https://www.costway.com/criss-cross-home-office-chair-with-airbag-lumbar-support.html"}` (`image` and `notes` left out, specifications cut to five rows):

```json
{
  "store": "Costway",
  "country": "us",
  "currency": "USD",
  "site": "costway.com",
  "name": "Criss Cross Home Office Chair with Airbag Lumbar Support",
  "url": "https://www.costway.com/criss-cross-home-office-chair-with-airbag-lumbar-support.html",
  "sku": "JV14775",
  "item_no": "12437521",
  "brand": "Costway",
  "price": 119.99,
  "compare_price": null,
  "compare_label": null,
  "save_text": null,
  "sale_label": null,
  "limited_time_offer": false,
  "coupon": {"text": "Click【See More】& Inflate to 13% OFF", "code": "CMDEAL8"},
  "availability": "InStock",
  "rating": null,
  "review_count": 0,
  "shipping": {"free": true, "ships_to": ["US"], "handling_days": {"min": 0, "max": 1}, "transit_days": {"min": 2, "max": 5}},
  "returns": {"days": 30, "free": true, "by_mail": true},
  "options": [
    {"name": "Color", "selected": "Black", "values": [
      {"label": "Black", "selected": true, "available": true},
      {"label": "Gray", "selected": false, "available": true},
      {"label": "Pink", "selected": false, "available": true}
    ]}
  ],
  "specifications": [
    {"name": "Material", "value": "Metal, Chenille Fabric, Sponge, PP"},
    {"name": "Product Dimensions", "value": "32\" x 28.5\" x 35\"-39\""},
    {"name": "Seat Height", "value": "19\"-23\""},
    {"name": "Weight Capacity", "value": "275 lbs"},
    {"name": "Is Assembly Required", "value": "Yes"}
  ],
  "categories": [
    {"name": "Furniture", "url": "https://www.costway.com/furniture.html"},
    {"name": "Home Office", "url": "https://www.costway.com/furniture/office-furniture.html"},
    {"name": "Office Chairs", "url": "https://www.costway.com/furniture/office-chairs.html"}
  ]
}
```

Report it as "The Criss Cross Home Office Chair with Airbag Lumbar Support shows 119.99 USD on costway.com, in stock (SKU JV14775), in Black, Gray or Pink. The page states free shipping, 0 to 1 handling days and 2 to 5 transit days, and 30-day free returns by mail. Weight capacity 275 lbs; assembly required. Not yet reviewed. As shown on Costway".

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def costway(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/costway/{endpoint}", headers=HEADERS, json=body, timeout=45)
    if r.status_code in (502, 503):
        # not charged: the site is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()["data"]

# 1. Keywords on costway.com (1 credit; usually 2 to 9 s, allow 45 s)
s = costway("search", {"query": "office chair", "sort": "price_asc"})
print(s["currency"], s["pages"], s["count"], s["has_next_page"])
for i in s["items"][:5]:
    print(i["name"], i["price"], i["compare_price"], i["save_text"], i["stock_label"])

# 2. The same keywords on costway.ca, prices in CAD (1 credit)
ca = costway("search", {"query": "office chair", "country": "ca"})
print(ca["site"], ca["currency"], ca["per_page"], [(i["name"], i["price"]) for i in ca["items"][:3]])

# 3. One item by link (1 credit)
p = costway("product", {"url": "https://www.costway.com/criss-cross-home-office-chair-with-airbag-lumbar-support.html"})
print(p["name"], p["sku"], p["price"], p["availability"], p["rating"], p["review_count"])
print(p["shipping"], p["returns"])
print([(o["name"], [v["label"] for v in o["values"]]) for o in p["options"]])
print([(x["name"], x["value"]) for x in p["specifications"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Costway"), `country` ("us" or "ca"), `currency` ("USD" or "CAD"), `site` ("costway.com" or "costway.ca") and `notes` that restate the limits.

- **search** - `store`, `country`, `currency`, `site`, `query`, `url`, `page`, `per_page`, `sort`, `pages`, `count`, `has_next_page`, `items` [{`name`, `url`, `price`, `compare_price`, `compare_label`, `save_text`, `tags`, `offer_text`, `limited_time_offer`, `stock_label`, `sold_recently`, `free_shipping`, `two_day_delivery`, `colors_shown`, `sizes_label`, `review_count`}], `notes`.
- **product** - `store`, `country`, `currency`, `site`, `name`, `url`, `sku`, `item_no`, `brand`, `price`, `compare_price`, `compare_label`, `save_text`, `sale_label`, `limited_time_offer`, `coupon` {`text`, `code`}, `availability`, `rating`, `review_count`, `shipping` {`free`, `ships_to`, `handling_days` {`min`, `max`}, `transit_days` {`min`, `max`}}, `returns` {`days`, `free`, `by_mail`}, `options` [{`name`, `selected`, `values` [{`label`, `selected`, `available`}]}], `specifications` [{`name`, `value`}], `categories` [{`name`, `url`}], `image`, `notes`.

Prices are numbers in the market's currency (USD on costway.com, CAD on costway.ca). `tags` are the labels on a card as shown (e.g. Clearance, New Arrivals, Bestseller, On Sale, a holiday deal line); `offer_text` is the card's offer line (e.g. "Spend $400 & Save $45"); `stock_label` is the card's stock line as shown (e.g. "Only 2 left in stock - order soon", "Out of Stock"); `sold_recently` is the card's "sold recently" line as shown (e.g. "700+ sold recently"). `colors_shown` counts the colour swatches on the card (the card shows up to 8); `sizes_label` is the card's size line (e.g. "4 Sizes"). Search rows carry no image. On `/product`, `sale_label` is the label next to the price (e.g. Clearance); `limited_time_offer` marks the page's limited time offer line; `coupon` is the code line the page shows, as shown. `availability` is the item's status as the page gives it (`InStock`, `OutOfStock` ...). `rating` and `review_count` are the page's own review block (null and 0 on an item the page shows as not yet reviewed). `shipping` and `returns` are the terms the page states. `options` are the selectors on the page (e.g. Color, Select) with the selected value and which values are offered; each value is its own item on the site, with no link, SKU or price per value. `specifications` is the page's Specifications table. `items[].url` goes to `/product`.

## Guardrails

- Name the site "Costway" with the storefront (costway.com or costway.ca) and give every price in that market's currency. Never call this an official Costway API, and never suggest that Costway is involved: Scavio is not affiliated with, endorsed by or sponsored by Costway.
- Prices: quote `price`, `compare_price` with its `compare_label`, and `save_text` "as shown on Costway" at the `fetched_at` time. Never compute a saving, a percentage or a difference yourself, never convert between USD and CAD, and never price an offer line or a coupon for the user.
- Stock: quote `availability`, `stock_label` and `sold_recently` as the site gives them. They are the site's own lines, not stock counts.
- Use: keep every use descriptive - answering the user's own question about an item or a search at the moment they ask. One question needs one or a few calls. Do not call on a schedule, do not repeat a call to wait for a price, a label or a status to change, and do not page through whole searches to copy the catalogue. Scavio does not store Costway data: each call fetches the public page at the moment the request asks for it, with no response cache. Costway's own terms apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name; do not republish listings or specifications at length.
- Read-only: this skill never signs in and never orders anything.
- Never fabricate prices, compare figures, saving lines, coupons, ratings, page counts, options or specifications. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("Costway is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("Costway is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: an unknown item (`Costway has no item at ... now.`) or a page past the last (`Costway has no page ... (past the last page).`). Take links from a previous answer rather than guessing them.
- A search that matches nothing answers an empty page (`count` 0, `pages` 0, a note `Costway shows no results for this search.`), and is charged. Try other keywords.
- `400` means a missing or invalid parameter, and it is not charged: no `query` on `/search`, one without a letter or digit, or one over 150 characters; a `page` outside 1 to 200; an unknown `sort`; a `country` other than `us` or `ca`; on `/product`, none or both of `url` and `path`, a link or page name that is not a Costway product page, or a `country` that disagrees with the link's storefront.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=costway-api).
- Allow a client timeout of 45 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; every Costway call allows 45 s
const { data: results } = await scavio.costway.search({ query: "office chair", sort: "price_asc" });
const { data: canada } = await scavio.costway.search({ query: "office chair", country: "ca", page: 2 });
const { data: item } = await scavio.costway.product({ url: "https://www.costway.com/criss-cross-home-office-chair-with-airbag-lumbar-support.html" });
const { data: same } = await scavio.costway.product({ path: "criss-cross-home-office-chair-with-airbag-lumbar-support.html", country: "us" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.costway.search(...)` and `client.costway.product(...)`, with the first value positional and the other parameters as keyword arguments: `client.costway.search("office chair", sort="price_asc")`, `client.costway.search("office chair", country="ca", page=2)`, `client.costway.product("https://www.costway.com/criss-cross-home-office-chair-with-airbag-lumbar-support.html")` and `client.costway.product(path="criss-cross-home-office-chair-with-airbag-lumbar-support.html", country="us")`. Both SDKs allow 45 s on every Costway call.

## MCP

The Scavio MCP server exposes the two endpoints as tools: `search_costway` and `get_costway_product`. Costway is opt-in: add `costway` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 45 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,costway"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/costway-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=costway-api), [product](https://scavio.dev/docs/costway-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=costway-api). Platform page: [scavio.dev/costway-api](https://scavio.dev/costway-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=costway-api).
