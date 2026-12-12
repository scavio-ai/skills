---
name: dyson-api
description: Dyson API for Dyson's own online shops (dyson.com and its country shops; vacuums, hair care, air purifiers, fans and heaters, lighting, refurbished machines, accessories and spare parts; 17 countries - the US, the UK, Canada in English or French, Ireland, Germany, France, Italy, Spain, the Netherlands, Belgium in French or Dutch, Switzerland in German, French or Italian, Austria, Denmark, Sweden, Norway, Finland and Portugal, each in its own language and currency) - what a Dyson machine, accessory or spare part costs today as shown by Dyson, the price it asks now, the price it shows struck through next to it and its own savings text, its stock status and stock band code, new and discontinued flags, highlights, the star rating with its count and 1-5 star split, warranty text and the shop's offer text, and for one product what is in the box, the other versions, accessories and spare parts Dyson links to it (on 2026-12-12 the US search "cordless vacuum" for machines, biggest discount first, counted 160 items; the Dyson V15 Detect, code 626417-01, read 599.99 USD beside a struck-through 849.99 with the savings text $250.00, in stock, 4.5 stars from 29,688 ratings; the UK search "hair dryer" counted 461 items in GBP; the Dyson Big Ball Turbine read 249 EUR beside 299 in Germany). Keyword search or a whole category by filters, up to 48 items a page with the site's total, eight sorts and the site's filters with counts (type, category, color, compatibility); one product by Dyson code or product link. 2 endpoints, 1 credit each; usually 2 to 8 s, allow 60 s. No search suggestions, review text, store stock, prices or stock of linked items, or other countries.
version: 1.0.0
tags: dyson, dyson-api, dyson-com, dyson-prices, dyson-search, dyson-product-data, dyson-stock-status, dyson-spare-parts, dyson-accessories, dyson-refurbished, dyson-uk, dyson-canada, dyson-germany, dyson-france, dyson-europe, vacuums, cordless-vacuums, stick-vacuums, robot-vacuums, wet-dry-vacuums, hair-care, hair-dryers, hair-stylers, air-purifiers, fans, heaters, humidifiers, lighting, spare-parts, accessories, refurbished, home-appliances, product-ratings, product-search, product-data, ecommerce, usd, gbp, cad, eur, chf, dkk, sek, nok, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/dyson-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=dyson-api

---

# Dyson API - Vacuum, Hair Care and Air Purifier Prices, Stock Status, Spare Parts

Read Dyson's own online shops (dyson.com and its country shops): cordless, robot and wet and dry vacuums, hair dryers and stylers, air purifiers, fans and heaters, lighting, refurbished machines, accessories and spare parts. Keyword search (or a whole category by filters) and one product in full. Both endpoints return structured JSON and cost 1 credit each.

**17 countries.** `country` picks the shop, and with it the language and currency; `language` matters only in Canada, Belgium and Switzerland:

| `country` | Shop | `language` | Currency |
|---|---|---|---|
| `us` (default) | United States | `en` | USD |
| `gb` | United Kingdom | `en` | GBP |
| `ca` | Canada | `en` (default) or `fr` | CAD |
| `ie` | Ireland | `en` | EUR |
| `de` | Germany | `de` | EUR |
| `fr` | France | `fr` | EUR |
| `it` | Italy | `it` | EUR |
| `es` | Spain | `es` | EUR |
| `nl` | Netherlands | `nl` | EUR |
| `be` | Belgium | `fr` (default) or `nl` | EUR |
| `ch` | Switzerland | `de` (default), `fr` or `it` | CHF |
| `at` | Austria | `de` | EUR |
| `dk` | Denmark | `da` | DKK |
| `se` | Sweden | `sv` | SEK |
| `no` | Norway | `nb` | NOK |
| `fi` | Finland | `fi` | EUR |
| `pt` | Portugal | `pt` | EUR |

No other Dyson shop is offered (not Japan, Australia, New Zealand, Asia, the Middle East or Eastern Europe). Product names and the site's texts come in the shop's language ("Dyson Big Ball Turbine Staubsauger" in Germany, "Aspirateur sans fil Dyson V15 Detect Absolute" in Belgium in French).

Dyson is a trademark of its owner. Scavio is not affiliated with or endorsed by Dyson; this skill reads the public pages of its shops on request.

**The job this skill is for: what a Dyson machine, accessory or spare part costs today in one of its shops, the struck-through price and savings text the site shows beside it, whether the site shows it in stock, and what one product comes with.** Search rows carry `id`, `type`, `name`, `price`, `price_text`, `was_price`, `was_price_text`, `savings_text`, `in_stock`, `stock_status`, `stock_band`, `new`, `discontinued`, `notify_me`, `category`, `highlights`, `rating`, `warranty` and `promotion`. `/product` adds `main_claim`, what is in the box (`included_text`, `included_items`) and the `other_versions`, `compatible_accessories` and `compatible_spare_parts` Dyson links to it, each as id and name.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** Search and product cost 1 credit each, by code or by link. `credits_used` in the response is the truth. A not-found (`404`) and an empty answer are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 8 s; allow 60 s.** Set that client timeout.
- **Prices as shown.** `price` is the price Dyson asks now and `was_price` the price it shows struck through next to it, both in the shop's currency; `price_text`, `was_price_text` and `savings_text` are the site's own text. Where Dyson hides its was / now pricing for an item, only the price it asks is returned and `was_price` and `savings_text` are `null`. Savings are never computed.
- **Stock is the site's own status.** `stock_status` is the site's word (`inStock`, `lowStock`, `outOfStock`), `in_stock` is true for `inStock` or `lowStock`, and `stock_band` is the site's own stock code, returned as shown. `new`, `discontinued` and `notify_me` (the page offers a back-in-stock email) are the site's own flags. Dyson shows no unit counts.
- **Linked items are id and name only.** `included_items`, `other_versions`, `compatible_accessories` and `compatible_spare_parts` carry no price or stock: send an `id` to `/product` for its own.
- **A rating can belong to a family.** `rating` is the average, the number of ratings and the count per star as Dyson shows them; one product family can share one rating. Review text is not returned.

Not available: search suggestions, review text, store stock, prices or stock of linked items, other countries, price history and orders.

Why not the official API: Dyson offers no public API for its shops' prices and stock. This skill reads the shops' public pages on request instead, with no account.

See also: `sharkninja-api` for Shark and Ninja, `best-buy-product-data` for Best Buy, `currys-prices-api` for Currys (UK), `mediamarkt-api` for MediaMarkt, `amazon-product-data` for Amazon and `walmart-product-data` for Walmart. Compare prices only with each answer's date.

## When to trigger

Use this skill when the user asks to:
- Search a Dyson shop for vacuums, hair dryers, stylers, air purifiers, fans, lighting, accessories or spare parts by keyword, with prices, struck-through prices and savings text
- List a whole Dyson category without words, e.g. every air purifier or every cordless vacuum, through the site's filters
- Find the accessories and spare parts that fit one machine (the `compatibility` filter, or `compatible_accessories` and `compatible_spare_parts` of a product)
- Sort by biggest discount or by name, or put machines, accessories or spare parts first
- Read one Dyson product by its code or link: price, struck-through price, stock status, warranty, offer text, what is in the box and its rating
- Compare what one Dyson product costs in two of the 17 countries, each in its own currency

Do not use it for search suggestions, review text, store stock, other countries, or to sign in or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=dyson-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=dyson-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Dyson call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Usually 2 to 8 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/dyson/search` | Items for the words typed, or a whole category when only filters are sent: up to 48 a page (20 by default) with the site's total and page count, price, struck-through price and savings text, stock status and stock band, new, discontinued and notify-me flags, category, highlights, rating with its star split, warranty and the shop's offer text; the site's filters with counts (type, category, color, compatibility) and its eight sorts | 1 |
| `POST /api/v1/dyson/product` | One product by Dyson code or product link: the same fields, plus the main claim, what is in the box, and the other versions, accessories and spare parts Dyson links to it (id and name each) | 1 |

## Workflow

1. **Pick the shop.** `country` from the table above (and `language` in Canada, Belgium or Switzerland). Keep the same `country` and `language` for every call that follows from one answer.
2. **Find items.** `/search` with a `query`, or with `filters` only to list a whole category. Narrow with `filters` taken from an answer's `facets`, and send a `sort`.
3. **Page.** While `has_more` is true, send `page` 2, 3 ... with the same inputs.
4. **Read a product.** `/product` with `id` (`items[].id` of an answer, or an id from `included_items`, `other_versions`, `compatible_accessories` or `compatible_spare_parts`) and the same `country`, or with one product page `url`.
5. **Answer.** Quote `price_text`, `was_price_text`, `savings_text` and `stock_status` as Dyson shows them, with the shop and the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | The words typed into Dyson's search box, or a product code, up to 100 characters, e.g. `cordless vacuum`. May be left out when `filters` are sent: that lists a whole category |
| `country` | The shop: `us` (default), `gb`, `ca`, `ie`, `de`, `fr`, `it`, `es`, `nl`, `be`, `ch`, `at`, `dk`, `se`, `no`, `fi` or `pt` |
| `language` | Only where the shop has several: `ca` `en` (default) or `fr`; `be` `fr` (default) or `nl`; `ch` `de` (default), `fr` or `it` |
| `sort` | `relevance` (default), `discount` (biggest discount first), `name_asc`, `name_desc`, `machines_first`, `accessories_first`, `spare_parts_first` or `content_first` |
| `filters` | The site's own filters, `{facet: value}` or `{facet: [values]}`, from `facets[].id` and `facets[].options[].value` of an answer. Facets: `type` (`machines`, `accessories`, `spare_parts`, `content`), `category` (e.g. `Cordless vacuums`), `color`, `compatibility` (e.g. `Dyson V15 Detect vacuums`). Up to 10 values a facet; several values of one facet match any of them |
| `page` | The page of results, 1-100 (default 1) |
| `page_size` | Items a page, 1-48 (default 20, as on Dyson's own page) |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `id` | Dyson's product code: `items[].id` of an answer or a linked item's `id`, e.g. `626417-01` (machines, accessories and spare parts alike). Send `id` or `url` |
| `url` | Or one product link on a Dyson shop served here, e.g. `https://www.dyson.com/vacuum-cleaners/cordless/v15/detect-yellow`; its country and language are read from the link |
| `country`, `language` | As on search, with `id`. With a `url` they must match the link's shop when sent |

Send the query, code and filter values as strings and `page` and `page_size` as numbers.

## Examples

All captured on 2026-12-12.

### Search

`/search` with `{"query": "cordless vacuum", "sort": "discount", "filters": {"type": "machines"}}` on the US shop: `total` 160, `total_pages` 8, `count` 20, `has_more` true, `unmatched_filters` {}. Two rows, as shown by Dyson:

```json
{
  "id": "586179-01",
  "type": "machines",
  "name": "Dyson Spot+Scrub™ Ai",
  "price": 799.99,
  "price_text": "$799.99",
  "was_price": 1199.99,
  "was_price_text": "$1,199.99",
  "savings_text": "$400.00",
  "in_stock": true,
  "stock_status": "inStock",
  "stock_band": "A",
  "new": false,
  "discontinued": false,
  "notify_me": false,
  "category": "Robots",
  "categories": ["Vacuum cleaners", "Robots", "Spot Scrub AI"],
  "highlights": ["Eliminates hidden stains using advanced Ai.¹ Hygienically.", "Wet roller cleans itself on every rotation."],
  "rating": { "average": 3.9, "count": 2149, "distribution": { "1": 284, "2": 131, "3": 236, "4": 469, "5": 1029 } },
  "warranty": "Dyson 2 Year Limited Warranty",
  "promotion": null
}
```

```json
{
  "id": "473814-02",
  "type": "machines",
  "name": "Refurbished Dyson V15s Detect Submarine™ Wet and Dry Vacuum Cleaner (Yellow/Nickel)",
  "price": 349.99,
  "price_text": "$349.99",
  "was_price": 749.99,
  "was_price_text": "$749.99",
  "savings_text": "$400.00",
  "in_stock": false,
  "stock_status": "outOfStock",
  "stock_band": "H",
  "category": "Refurbished Sticks",
  "rating": null,
  "warranty": "Dyson 6-month warranty"
}
```

Report them as "Dyson Spot+Scrub Ai, 799.99 USD as shown by Dyson (US shop) beside a struck-through 1,199.99, savings text $400.00; in stock; 3.9 stars from 2,149 ratings" and "a refurbished Dyson V15s Detect Submarine, 349.99 USD beside 749.99, shown out of stock, 6-month warranty".

The `type` facet on that answer, as Dyson gives it:

```json
{ "id": "type", "name": "Type", "options": [{ "value": "spare_parts", "name": "spare_parts", "count": 377, "selected": false }, { "value": "machines", "name": "machines", "count": 160, "selected": true }, { "value": "content", "name": "content", "count": 90, "selected": false }, { "value": "accessories", "name": "accessories", "count": 68, "selected": false }] }
```

Narrowed further the same day, `{"query": "cordless vacuum", "sort": "discount", "filters": {"type": "machines", "category": "Cordless vacuums"}}` counted 11 items, the Dyson V12 Detect Slim first at 399.99 USD beside 729.99. Without words, `{"filters": {"category": "Air purifiers"}}` listed the whole category: 20 items. Parts for one machine: `{"query": "v15", "filters": {"type": ["accessories", "spare_parts"]}}` counted 73, the Fluffy Optic cleaner head at 109.99 USD first, with a `compatibility` facet (Dyson V15 Detect vacuums 65, Dyson V11 vacuums 44 ...).

On other shops the same day: `{"query": "hair dryer", "country": "gb"}` counted 461 items in GBP, the Dyson Supersonic r hair dryer (Amber Silk) at £349.99 beside £399.99.

### Product

`/product` with `{"id": "626417-01"}` (the `included_items` list shortened here):

```json
{
  "store": "Dyson",
  "country": "us",
  "language": "en",
  "currency": "USD",
  "requested": "626417-01",
  "product": {
    "id": "626417-01",
    "type": "machines",
    "name": "Dyson V15 Detect™",
    "url": "https://www.dyson.com/vacuum-cleaners/cordless/v15/detect-yellow",
    "price": 599.99,
    "price_text": "$599.99",
    "was_price": 849.99,
    "was_price_text": "$849.99",
    "savings_text": "$250.00",
    "in_stock": true,
    "stock_status": "inStock",
    "stock_band": "A",
    "new": false,
    "discontinued": false,
    "notify_me": false,
    "category": "Sticks",
    "categories": ["Vacuum cleaners", "Sticks", "V15 Detect"],
    "rating": { "average": 4.5, "count": 29688, "distribution": { "1": 1449, "2": 694, "3": 1508, "4": 4495, "5": 21542 } },
    "warranty": "Dyson 2 Year Limited Warranty",
    "promotion": null,
    "main_claim": "Best for: All floor types, Pets, Medium-Large homes",
    "included_text": "5 attachments included",
    "included_items": [{ "id": "970011-02", "name": "Docking station" }, { "id": "967479-07", "name": "Mini motorized tool" }, { "id": "972522-01", "name": "Fluffy Optic™ cleaner head" }],
    "other_versions": [],
    "compatible_accessories": [],
    "compatible_spare_parts": []
  }
}
```

Report it as "Dyson V15 Detect (code 626417-01), 599.99 USD as shown by Dyson (US shop) beside a struck-through 849.99, savings text $250.00; in stock; 2-year limited warranty; 4.5 stars from 29,688 ratings; 6 items in the box (docking station, mini motorized tool, Fluffy Optic cleaner head ...)".

In Germany the same day, `{"id": "640998-01", "country": "de"}` read the Dyson Big Ball Turbine Staubsauger at `price_text` "249,00 €" beside "299,00 €", savings text "50,00 €", warranty "5 Jahre Garantie", with 3 `included_items`, 1 compatible accessory and 7 compatible spare parts, all in German. The shop's offer text comes back as written: in Switzerland in German, `{"id": "494719-01", "country": "ch"}` returned `promotion` "Nur dieses Wochenende: Jetzt inklusive Möbelreinigungsset im Wert von CHF 69." beside CHF 449.00 (was CHF 799.00).

A code the shop does not have is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def dyson(endpoint, body):
    # usually 2 to 8 s, allow 60 s
    r = requests.post(f"{BASE}/api/v1/dyson/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the shop is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Search machines, biggest discount first (1 credit)
res = dyson("search", {"query": "cordless vacuum", "sort": "discount", "filters": {"type": "machines"}})["data"]
print(res["total"], res["total_pages"], res["unmatched_filters"])
for i in res["items"]:
    print(i["id"], i["name"], i["price_text"], i["was_price_text"], i["savings_text"], i["stock_status"])

# 2. A whole category, no words, in the UK shop (1 credit)
cat = dyson("search", {"filters": {"category": "Air purifiers"}, "country": "gb", "page_size": 48})["data"]
print(cat["total"], [(i["name"], i["price_text"]) for i in cat["items"][:5]])

# 3. One product with what is in the box (1 credit)
p = dyson("product", {"id": "626417-01"})["data"]["product"]
print(p["name"], p["price_text"], p["was_price_text"], p["stock_status"], p["warranty"])
print([x["name"] for x in p["included_items"]], p["rating"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Dyson"), `country`, `language`, `currency` and `notes` that restate the limits.

- **search** - `store`, `country`, `language`, `currency`, `query`, `sort`, `filters`, `unmatched_filters`, `page`, `page_size`, `total`, `total_pages`, `count`, `has_more`, `items` [{`id`, `type`, `name`, `url`, `image`, `price`, `price_text`, `was_price`, `was_price_text`, `savings_text`, `in_stock`, `stock_status`, `stock_band`, `new`, `discontinued`, `notify_me`, `category`, `categories`, `highlights`, `rating` {`average`, `count`, `distribution`}, `warranty`, `promotion`}], `facets` [{`id`, `name`, `options` [{`value`, `name`, `count`, `selected`}]}], `sorts`, `notes`.
- **product** - `store`, `country`, `language`, `currency`, `requested`, `product` {`id`, `type`, `name`, `short_name`, `url`, `image`, `price`, `price_text`, `was_price`, `was_price_text`, `savings_text`, `in_stock`, `stock_status`, `stock_band`, `new`, `discontinued`, `notify_me`, `category`, `categories`, `highlights`, `main_claim`, `rating`, `warranty`, `promotion`, `included_text`, `included_items` [{`id`, `name`}], `other_versions` [{`id`, `name`}], `compatible_accessories` [{`id`, `name`}], `compatible_spare_parts` [{`id`, `name`}]}, `notes`.

Prices are numbers in the shop's currency; the `_text` fields are the site's own text in the shop's format ("$599.99", "249,00 €", "3 990 kr"). `id` is the key for `/product`. `type` is `machines`, `accessories`, `spare_parts` or `content` (the site's support entries and older models, often without a price or link). `total` is the site's own count. A filter value the site did not apply comes back in `unmatched_filters`, and `notes` name it: take facet ids and values from `facets` of an answer.

## Guardrails

- Name the shop on first mention as "Dyson (<country> shop)" and give every price in that shop's currency. Never call this an official Dyson API, and never suggest that Dyson is involved: Scavio is not affiliated with or endorsed by Dyson.
- Prices: every price is "as shown by Dyson" at the `fetched_at` time. Quote `was_price_text` and `savings_text` only as the site shows them; never compute a saving and never call a price the lowest.
- Stock: quote `stock_status` as the site's own status. Never present it or `stock_band` as unit counts, and never predict when an item will be back.
- Ratings: quote `rating` as Dyson shows it, and say when a figure may cover a product family. No review text is returned.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its stock status or what fits it at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item or a price. Scavio does not store Dyson data: each call fetches the public page at the moment the request asks for it, with no response cache. Dyson's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name and Dyson code; do not link to Dyson pages, and do not republish images or product text at length.
- Read-only: this skill never signs in, never reserves and never orders anything.
- Never fabricate prices, numbers, stock status, ratings or offer text. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("Dyson is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the shop is busy right now ("Dyson is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a code the shop does not have (`Dyson's us shop has no product ... (take id from search or a product link)`), or a product link that leads to no product. Take codes from a previous answer rather than guessing them, and keep the `country` the code came from.
- An empty answer is charged too: no items for a search ("Dyson shows no results for this search here."), no more items past a page. `notes` says so.
- `400` means a missing or invalid parameter, and it is not charged: neither `query` nor `filters`; a `query` over 100 characters or one without a letter or digit; a `country` outside the 17 or a `language` the shop does not have; a `sort` outside the list; `filters` that are not an object, a facet id other than `type`, `category`, `color` or `compatibility`, a `type` value outside the list, more than 10 values a facet, a facet given twice or a value containing `:`; a `page` outside 1-100 or a `page_size` outside 1-48; an `id` that is not a Dyson code (digits, a dash, two digits); both or neither of `id` and `url`; a `url` that is not a product link on a Dyson shop served here; a `country` or `language` that does not match the link's shop.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=dyson-api).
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
const { data: res } = await scavio.dyson.search({ query: "cordless vacuum", sort: "discount", filters: { type: "machines" } });
const { data: uk } = await scavio.dyson.search({ query: "hair dryer", country: "gb" });
const { data: product } = await scavio.dyson.product({ id: "626417-01" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.dyson.search(...)` and `client.dyson.product(...)`, with the same parameter names as keyword arguments: `client.dyson.search(query="cordless vacuum", sort="discount")`, `client.dyson.product(id="640998-01", country="de")`. Allow 60 s.

## MCP

The Scavio MCP server exposes the two endpoints as tools: `search_dyson` and `get_dyson_product`. Dyson is opt-in: add `dyson` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,dyson"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/dyson-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=dyson-api), [product](https://scavio.dev/docs/dyson-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=dyson-api). Platform page: [scavio.dev/dyson-api](https://scavio.dev/dyson-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=dyson-api).
