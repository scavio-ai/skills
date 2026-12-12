---
name: ugg-api
description: UGG API for UGG's own US shop (www.ugg.com; boots, slippers, sandals, shoes and clothing for women, men and kids; USD) - what an UGG boot or slipper costs today as shown by UGG, the price it shows now (a range on some listing tiles) and the higher price it shows struck through during a sale with the site's own percent-off label, the site's badge (bestseller, new markdown, sale exclusive, collaboration) and its UGG Rewards member exclusive flag, the colors of each style, and for one product in one color every size with its status as shown (in stock, selling fast, backorder with the site's estimated shipping text, out of stock; no unit counts), the colors with their availability, the widths, description, features, details, fit note and item number (on 2026-12-12 the search "slippers" counted 134 items, the Elea Slip-On at 89.99 USD beside a struck-through 130 with the label 31% off; the women's slippers listing counted 49 tiles, one per color of a style; the Men's Ascot read 120 USD in Chestnut with 12 sizes in stock or on backorder, sizes 7, 15 and 16 on backorder with the text Estimated Shipping Dec 29 to Jan 13). Keyword search and one listing by id or link, 36 tiles a page, in the site's own order or sorted by price or rating, with the site's total; one product by id or link, with a color code to read another color. 3 endpoints, 2 credits each; usually 5 to 15 s, allow 60 s. No ratings or reviews, store locator, store stock, filters, other countries or ordering.
version: 1.0.0
tags: ugg, ugg-api, ugg-com, ugg-boots, ugg-slippers, ugg-sandals, ugg-shoes, ugg-clothing, ugg-prices, ugg-sale, ugg-search, ugg-sizes, ugg-colors, ugg-product-data, ugg-classic-mini, ugg-tasman, ugg-tazz, ugg-ascot, ugg-women, ugg-men, ugg-kids, sheepskin-boots, boots, slippers, sandals, clogs, footwear, shoes, clothing, sizes, colors, widths, product-search, category-listing, product-data, fashion, ecommerce, usd, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/ugg-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=ugg-api

---

# UGG API - Boot and Slipper Prices, Colors, Sizes, Stock Status

Read UGG's own US shop (www.ugg.com): boots, slippers, sandals, shoes and clothing for women, men and kids. Keyword search, one listing and one product in full. All three endpoints return structured JSON and cost 2 credits each.

**One market: the US, in USD.** The US shop is the one served here. `country` is optional and accepts only `us`. Every answer carries `store` "UGG", `country` "us" and `currency` "USD".

UGG is a trademark of its owner. Scavio is not affiliated with or endorsed by UGG or Deckers; this skill reads public pages of the shop on request.

**The job this skill is for: what an UGG boot, slipper or sandal costs today, the struck-through price and percent-off label the site shows beside it during a sale, and for one product in one color every size with its status as UGG shows it.** Search and listing tiles carry `id`, `variant_id`, `name`, `group`, `url`, `color`, `price`, `price_max`, `list_price`, `discount_text`, `badge`, `member_exclusive`, `color_count`, `colors` and `image`. `/product` adds `full_name`, `availability`, `color`, `colors` with availability, `size_label`, `sizes` with their status and message, `available_sizes`, `width`, `widths`, `description`, `features`, `details`, `fit`, `item_no` and `images`.

Six limits shape every answer, so say them plainly:
- **2 credits per call.** Every endpoint costs 2 credits. `credits_used` in the response is the truth. A not-found (`404`) and an empty page are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 5 to 15 s; allow 60 s.** Set that client timeout.
- **Prices as shown.** `price` is the price UGG shows now and `list_price` the higher price it shows struck through next to it during a sale (null when it shows one price), both in USD. `discount_text` is the site's own label (e.g. "31% off"). A tile that shows a price range gives its lowest price in `price` and its highest in `price_max`. Savings are never computed.
- **Size status, not unit counts.** On `/product`, each size of the color has a `status` as UGG shows it: `in_stock`, `selling_fast`, `backorder` (with the site's estimated shipping text in `message`) or `out_of_stock`. UGG shows no unit counts, so none are returned. `available_sizes` counts the sizes in stock, selling fast or on backorder.
- **One color per product answer.** `/product` answers for one color (`color`); send `color` with a code from `colors` to read another. Listing tiles are one per color of a style, so one style can show more than once (same `id`, another `color`).
- **No filters or facets.** Search and listings take a `sort` and a `page` only: `recommended` (the site's own order, default), `price_asc`, `price_desc` or `top_rated`, 36 tiles a page, pages 1 to 50.

Not available: ratings and reviews, the store locator, store stock, filters and facets, other countries (the Canada, UK, Europe and Japan shops are not served), price history and ordering.

Why this skill: no account or sign-in is needed. It reads the public pages of the shop on request and returns them as structured JSON.

See also: `crocs-api` for Crocs, `zappos-api` for Zappos, `nordstrom-product-data` for Nordstrom, `journeys-shoes-api` for Journeys and `michael-kors-api` for Michael Kors. Compare prices only with each answer's date.

## When to trigger

Use this skill when the user asks to:
- Search UGG for boots, slippers, sandals, clogs, shoes or clothing by name or keyword (e.g. Tasman, Classic Mini, Tazz), with the price, struck-through price and percent-off label as shown
- List one UGG listing (e.g. women's slippers, men's sale, kids' boots) by its id or link, sorted by price or rating, with the site's total
- Read one UGG product in one color: the price as shown, the struck-through price during a sale, the colors with their availability, every size with its status (in stock, selling fast, backorder with the estimated shipping text, out of stock), widths, description, features, details, fit note and item number

Do not use it for ratings or reviews, store addresses or store stock, filtered listings, UGG shops outside the US, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=ugg-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=ugg-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every UGG call costs 2 credits, so 50 credits cover 25 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Usually 5 to 15 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/ugg/search` | What the shop's own search finds for the words typed: 36 tiles a page with the site's total, in the site's order or sorted by price or rating; each tile's name, group (Women's, Men's, Kids'), price as shown (a range on some tiles), the struck-through price and percent-off label during a sale, the site's badge, the member exclusive flag, the color shown and the other colors. A keyword UGG sends straight to one product comes back in `redirect` with no rows | 2 |
| `POST /api/v1/ugg/category` | One listing by its id or link (e.g. women's slippers, men's sale): 36 tiles a page, one per color of a style, with the listing's name and the site's total, the same tile fields and sorts as search | 2 |
| `POST /api/v1/ugg/product` | One product by its id or link, in one color: the price as shown, the struck-through price and percent-off label during a sale, the site's badge, the colors with their availability, every size of the color with its status as shown, widths, description, features, details, fit note, item number and images | 2 |

## Workflow

1. **Find the items.** `/search` with a `query`, or `/category` with a listing `id` (the first part of a listing link, e.g. `women-slippers`) or a listing `url`.
2. **Sort and page.** Add a `sort` (`recommended`, `price_asc`, `price_desc`, `top_rated`) and a `page`; `pages` says how many there are.
3. **Follow a redirect.** If a search answer has `redirect` with `type` "product", UGG sent the keyword straight to that product: send `redirect.id` to `/product`. With `type` "category" the listing's rows are already in the answer.
4. **Read a product.** `/product` with `id` (`items[].id` of search or category) and, to read the color a tile shows, `color` (`items[].color`); or with one product `url`.
5. **Another color.** Send the same `id` with a `color` from `colors[].code` of the product answer.
6. **Answer.** Quote `price`, `list_price` and `discount_text` as UGG shows them in USD, each size's status in the site's own words, and the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. The words typed into the shop's search box, up to 100 characters, with at least one letter or digit, e.g. `classic mini` |
| `sort` | `recommended` (default, the site's own order), `price_asc`, `price_desc` or `top_rated` |
| `page` | The page of results, 1-50 (default 1), 36 tiles a page |
| `country` | Optional: `us`, the only shop served (any other value is refused) |

### Category (`/category`)

| Parameter | Description |
|---|---|
| `id` | A listing id: the first part of a listing link, e.g. `women-slippers` for the women's slippers listing. Send `id` or `url` |
| `url` | Or one listing link on www.ugg.com, e.g. `https://www.ugg.com/men-markdowns/` |
| `sort`, `page`, `country` | As on search |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `id` | UGG's product id: `items[].id` of search or category, or the number before `.html` in a product link, e.g. `1101110` (some ids end in a letter, e.g. `1098494K`). Send `id` or `url` |
| `url` | Or one product link on www.ugg.com; the color it selects is kept |
| `color` | A color code: `colors[].code` of a product answer or `items[].color` of a tile, e.g. `BLK`. Default: the color the page shows first |
| `country` | As on search |

Send the query, ids and color codes as strings and `page` as a number.

## Examples

All captured on 2026-12-12 on the US shop. Links and images are left out.

### Search

`/search` with `{"query": "slippers"}`: `sort` "recommended", `total` 134, `pages` 4, `count` 36, `redirect` null. Two tiles, as shown by UGG:

```json
[
  {
    "id": "1171390",
    "variant_id": "198605265389",
    "name": "Elea Slip-On",
    "group": "Women's",
    "color": "CHE",
    "price": 89.99,
    "price_max": null,
    "list_price": 130,
    "discount_text": "31% off",
    "currency": "USD",
    "badge": null,
    "member_exclusive": false,
    "color_count": 4,
    "colors": [{ "code": "CHE", "name": "CHESTNUT" }, { "code": "BLK", "name": "BLACK" }, { "code": "SAN", "name": "SAND" }, { "code": "SRMY", "name": "STORMY BLUE" }]
  },
  {
    "id": "1174471",
    "variant_id": "198605319518",
    "name": "Tazz II",
    "group": "Women's",
    "color": "CHE",
    "price": 99.99,
    "price_max": 150,
    "list_price": null,
    "discount_text": null,
    "currency": "USD",
    "badge": "bestseller",
    "member_exclusive": false,
    "color_count": 8,
    "colors": [{ "code": "CHE", "name": "CHESTNUT" }, { "code": "WLLC", "name": "WARM LILAC" }, { "code": "SKBL", "name": "SKY BLUE" }, { "code": "PRTBL", "name": "PORTOBELLO" }, { "code": "DDC", "name": "DUSTED COCOA" }, { "code": "BLK", "name": "BLACK" }, { "code": "SAN", "name": "SAND" }]
  }
]
```

Report it as "UGG (ugg.com, US) shows 134 results for slippers; the Women's Elea Slip-On (id 1171390) at 89.99 USD as shown by UGG beside a struck-through 130, with the site's label 31% off, in 4 colors; the Women's Tazz II at 99.99 to 150 USD, badge bestseller". The same page carried Men's, Kids' and All Gender tiles.

### Category

`/category` with `{"id": "women-slippers"}`: `name` "Women’s Slippers", `total` 49, `pages` 2, `count` 36. Tiles are one per color: the Tazz II came back once per color, e.g. in PRTBL at 99.99 USD beside a struck-through 150 with the label 33% off and the badge new markdown. A member exclusive tile:

```json
{
  "id": "1188270",
  "variant_id": "199727555518",
  "name": "Tazz Dotted",
  "group": "Women's",
  "color": "CHE",
  "price": 160,
  "price_max": null,
  "list_price": null,
  "discount_text": null,
  "currency": "USD",
  "badge": "member exclusive",
  "member_exclusive": true,
  "color_count": null,
  "colors": []
}
```

Report it as "Women's Tazz Dotted (id 1188270, color CHE), 160 USD as shown by UGG, flagged as a UGG Rewards member exclusive". Send `page` 2 for the rest of the listing.

### Product

`/product` with `{"id": "1101110"}` (link, images and notes left out, sizes and details shortened):

```json
{
  "store": "UGG",
  "country": "us",
  "currency": "USD",
  "requested": "1101110",
  "requested_color": null,
  "id": "1101110",
  "name": "Ascot",
  "full_name": "Men's Ascot",
  "gender": "men",
  "department": "footwear",
  "price": 120,
  "list_price": null,
  "discount_text": null,
  "availability": "InStock",
  "badge": "Bestseller",
  "member_exclusive": false,
  "color": { "code": "CHE", "name": "CHESTNUT" },
  "colors": [
    { "code": "CHE", "name": "CHESTNUT", "available": true },
    { "code": "BLK", "name": "BLACK", "available": true },
    { "code": "GREY", "name": "GREY", "available": true }
  ],
  "size_label": "US Size",
  "sizes": [
    { "size": "7", "status": "backorder", "message": "Estimated Shipping: Dec 29 – Jan 13" },
    { "size": "7EEE", "status": "out_of_stock", "message": null },
    { "size": "8", "status": "in_stock", "message": "In Stock" },
    { "size": "15", "status": "backorder", "message": "Estimated Shipping: Dec 29 – Jan 13" },
    { "size": "18", "status": "in_stock", "message": "In Stock" }
  ],
  "available_sizes": 12,
  "width": "standard",
  "widths": ["standard", "wide"],
  "description": "A slipper that works as hard as a shoe. Built with a full-grain leather upper and ultra-soft UGGplush lining, grounded on a durable outsole you can wear indoors or outside. Classic, versatile, and built to last.",
  "features": ["Post-Applied Treatment", "UGGplush Lining"],
  "details": ["Protected: Post Applied Treatment", "Topically applied water repellency treatment", "Suede upper", "Foam footbed", "Rubber or TPE outsole"],
  "fit": "regular",
  "item_no": "1101110"
}
```

Report it as "Men's Ascot on UGG (ugg.com, US), Chestnut: 120 USD as shown by UGG, no struck-through price, badge Bestseller; 12 sizes in stock or on backorder (sizes 7, 15 and 16 on backorder, Estimated Shipping: Dec 29 – Jan 13, as the site shows it); also in Black and Grey; fit regular". That answer listed 20 sizes; the wide (EEE) sizes show out of stock while the standard width is selected.

A product or listing the shop does not have is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def ugg(endpoint, body):
    # usually 5 to 15 s; allow 60 s
    r = requests.post(f"{BASE}/api/v1/ugg/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the shop is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Keyword search, price low to high (2 credits)
res = ugg("search", {"query": "slippers", "sort": "price_asc"})["data"]
print(res["total"], res["pages"], res["redirect"])
for i in res["items"]:
    print(i["id"], i["color"], i["group"], i["name"], i["price"], i["price_max"], i["list_price"], i["discount_text"], i["badge"])

# 2. One listing by id, page 2 (2 credits)
cat = ugg("category", {"id": "women-slippers", "page": 2})["data"]
print(cat["name"], cat["total"], cat["count"])

# 3. One product in the color a tile shows (2 credits)
tile = res["items"][0]
p = ugg("product", {"id": tile["id"], "color": tile["color"]})["data"]
print(p["full_name"], p["color"], p["price"], p["list_price"], p["discount_text"], p["available_sizes"])
for s in p["sizes"]:
    print(s["size"], s["status"], s["message"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("UGG"), `country` ("us"), `currency` ("USD") and `notes` that restate the limits.

- **search** - `store`, `country`, `currency`, `query`, `sort`, `page`, `page_size`, `pages`, `total`, `count`, `redirect` {`type`, `id`, `url`}, `items` [{`id`, `variant_id`, `name`, `group`, `url`, `color`, `price`, `price_max`, `list_price`, `discount_text`, `currency`, `badge`, `member_exclusive`, `color_count`, `colors` [{`code`, `name`}], `image`}], `sorts`, `notes`.
- **category** - `store`, `country`, `currency`, `id`, `requested`, `name`, `url`, then as search from `sort` on.
- **product** - `store`, `country`, `currency`, `requested`, `requested_color`, `id`, `name`, `full_name`, `gender`, `department`, `url`, `price`, `list_price`, `discount_text`, `availability`, `badge`, `member_exclusive`, `color` {`code`, `name`}, `colors` [{`code`, `name`, `available`}], `size_label`, `sizes` [{`size`, `status`, `message`}], `available_sizes`, `width`, `widths`, `description`, `features`, `details`, `fit`, `item_no`, `images`, `notes`.

Prices are numbers in USD. `id` on a tile is the product id for `/product` and `color` the color code the tile shows; `variant_id` is the site's id of the variant the tile shows. `color_count` is the site's own count of a style's colors and `colors` the swatches the tile shows (they can be fewer; some tiles show none and a null `color_count`). `group` is the site's own group (Women's, Men's, Kids', All Gender). `badge` is the site's own label as shown (e.g. bestseller, new markdown, sale exclusive, collaboration, member exclusive). `member_exclusive` true means the item is flagged as a UGG Rewards member exclusive. A tile's price is the one the listing shows; the product answer gives the price of one color, which can differ. `redirect` is null unless UGG sends the keyword to one product (`type` "product", no rows) or to a listing (`type` "category", its rows returned). `availability` is the page's own availability word (e.g. "InStock"); `message` on a size is the site's own text. `widths` are the widths the site offers and `width` the one shown. When UGG answers an old id with its replacement product, `id` differs from `requested` and `notes` says so; when it does not show the `color` asked for, the answer is the color it shows and `notes` says so.

## Guardrails

- Name the shop "UGG (ugg.com, US)" on first mention and give every price in USD. Never call this an official UGG API, and never suggest that UGG or Deckers is involved: Scavio is not affiliated with or endorsed by UGG or Deckers.
- Prices: every price is "as shown by UGG" at the `fetched_at` time. Quote `list_price` and `discount_text` only as the site shows them; never compute a saving, never call a price the lowest or a bargain. For a `member_exclusive` item say only that it is flagged as a UGG Rewards member exclusive.
- Sizes: quote each size's `status` and `message` as the site's own words at that moment. Never present them as a unit count or as store stock, never call a size "the last one", and never predict when a size or color will be back; quote a backorder's estimated shipping text exactly as written.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its colors and sizes at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for a size, a color or a price. Scavio does not store UGG data: each call fetches the public page at the moment the request asks for it, with no response cache. UGG's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name, id and color; do not link to UGG pages, and do not republish images, descriptions or details at length.
- Read-only: this skill never signs in, never adds to a bag and never orders anything.
- Never fabricate prices, ids, color codes, sizes, statuses or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("UGG is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("UGG is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a product the shop does not have (`UGG has no product ... (take id from search or category, or a product link).`) or a listing it does not have, or a link that is not a listing (`UGG has no listing ... (take the id from a listing link on www.ugg.com, e.g. women-slippers).`). Take ids from a previous answer rather than guessing them.
- An empty answer is charged too: no results for a search (`UGG shows no results for "...".`), no items in a listing (`UGG shows no items in ... right now.`), no more results past a page ("UGG shows no more results past this page."). `notes` says so.
- `400` means a missing or invalid parameter, and it is not charged: a missing `query`, one over 100 characters or without a letter or digit; a `country` other than `us`; a `sort` outside the four; a `page` outside 1-50; neither or both of `id` and `url`; a listing id that is not one as UGG names it; a `url` that is not a listing link (category) or product link (product) on www.ugg.com, or a link to another UGG shop; a product `id` that is not UGG's product id; a `color` that is not a color code.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=ugg-api).
- Allow a client timeout of 60 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.125.0
npm install scavio@0.126.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.ugg.search({ query: "slippers", sort: "price_asc" });
const { data: list } = await scavio.ugg.category({ id: "women-slippers", page: 2 });
const { data: product } = await scavio.ugg.product({ id: "1101110", color: "BLK" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.ugg.search(...)`, `client.ugg.category(...)` and `client.ugg.product(...)`, with the same parameter names as keyword arguments: `client.ugg.search(query="classic mini", sort="top_rated")`, `client.ugg.category(url="https://www.ugg.com/men-markdowns/")`, `client.ugg.product(id="1101110", color="BLK")`. Allow 60 s.

## MCP

The Scavio MCP server exposes the three endpoints as tools: `search_ugg`, `get_ugg_category` and `get_ugg_product`. UGG is opt-in: add `ugg` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,ugg"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/ugg-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=ugg-api), [category](https://scavio.dev/docs/ugg-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=ugg-api), [product](https://scavio.dev/docs/ugg-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=ugg-api). Platform page: [scavio.dev/ugg-api](https://scavio.dev/ugg-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=ugg-api).
