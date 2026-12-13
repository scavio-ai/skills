---
name: dell-api
description: Dell API for Dell's own online store in seven markets (laptops, desktops, monitors, accessories and the other brands Dell sells; the US in USD, Canada in CAD, the UK in GBP, Germany and France in EUR, Australia in AUD and Japan in JPY, each its own store with its own prices and language) - what a Dell, XPS or Alienware laptop, desktop or monitor costs today as shown by Dell, the price it asks now and, when Dell shows one, the struck-through compare price with Dell's own label for it (Estimated Value in the US store) and the saving Dell shows, the stock state as Dell marks it, the deal flag, key specs, promo text, rating and review count, and for one product page the configurations the page shows with their prices and specs, the number of configurations Dell offers for the model, GTIN and manufacturer part number for accessories and monitors, the tech specs and the newest reviews the page carries, without reviewer names (on 2026-12-13 the US search laptop counted 353 items over 30 pages by Dell's figure, the first the New Dell 14S Laptop at 749.99 USD; the Dell 16 Laptop configuration dc16250_fixed_16 read 899.99 USD beside an Estimated Value of 1,199.98 with a saving of 299.99 shown, in stock, one of 14 configurations Dell offers for the model, rated 4.6 from 1,155 ratings; the US laptop deals page listed 31 items). Store search, 12 items a page, pages 1 to 50, in Dell's relevance order or by price, narrowed by up to 10 of Dell's own filters, with every filter and its counts; one product page by its link; one of Dell's seven US deals pages, up to 36 items. 3 endpoints, 1 credit each; usually 4 to 15 s, allow 60 s. No category pages, deals outside the US, min or max price parameters, reviews beyond the page, other countries or ordering.
version: 1.0.0
tags: dell, dell-api, dell-com, dell-store, dell-store-api, dell-laptops, dell-desktops, dell-monitors, dell-accessories, dell-prices, dell-deals, dell-search, dell-product-data, dell-configurations, dell-tech-specs, dell-reviews, dell-xps, xps-laptops, alienware, alienware-laptops, dell-pro, dell-pro-max, laptops, laptop-prices, desktops, monitors, docking-stations, pc-accessories, computer-hardware, electronics, product-search, product-data, configurations, tech-specs, stock-status, reviews, ecommerce, usd, cad, gbp, eur, aud, jpy, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/dell-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=dell-api

---

# Dell API (dell.com) - Laptop, Desktop and Monitor Prices, Configurations, Specs, Deals

Read Dell's own online store: Dell's laptops, desktops, monitors and accessories and the other brands Dell sells. Store search, one product page in full and Dell's US deals pages. All three endpoints return structured JSON and cost 1 credit each.

**Seven markets, each its own store.** `country` picks the store, and with it the currency and the language of names, specs and reviews; each store has its own prices:

| `country` | Store | Currency | Language |
|---|---|---|---|
| `us` (default) | United States | USD | English |
| `ca` | Canada | CAD | English |
| `gb` (`uk` is accepted) | United Kingdom | GBP | English |
| `de` | Germany | EUR | German |
| `fr` | France | EUR | French |
| `au` | Australia | AUD | English |
| `jp` | Japan | JPY | Japanese |

Dell, XPS and Alienware are trademarks of their owner. Scavio is not affiliated with, endorsed by or sponsored by Dell, XPS or Alienware; Scavio fetches the public page on request.

**The job this skill is for: what a Dell laptop, desktop, monitor or accessory costs today in one of the seven stores, the compare price and saving Dell shows beside it, the stock state as Dell marks it, and for one product page its configurations, tech specs, rating and newest reviews.** Search and deals rows carry `id`, `name`, `url`, `model_code`, `image`, `price`, `compare_price`, `compare_price_label`, `savings`, `savings_percent`, `price_excluding_tax`, `tax_note`, `availability`, `deal`, `rating`, `review_count`, `specs` and `promo`. `/product` returns `kind`, `name`, `brand`, `model`, `model_code`, `manufacturer_part_number`, `gtin`, `category`, `price`, `compare_price`, `compare_price_label`, `savings`, `availability`, `stock_status`, `hot_deal`, `configurations_offered`, `configurations`, `rating`, `rating_count`, `review_count`, `reviews`, `tech_specs` and `images`.

Six limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`), a search Dell matches nothing for and an empty page are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 4 to 15 s; allow 60 s.** Set a client timeout of 60 s on every endpoint.
- **Prices as shown.** `price` is the price Dell asks now, in the store's currency. `compare_price` is the struck-through price Dell shows next to it (null when it shows none), with Dell's own label for it in `compare_price_label` (Estimated Value in the US store, which Dell describes as its own estimate of value), and `savings` the saving figure Dell shows. Savings are never computed. `price` can be null when Dell shows no price for an item, as on some business systems. Where a card shows an amount without tax next to its tax note, `price_excluding_tax` and `tax_note` carry them as Dell shows them.
- **Dell's own stock state.** On search and deals rows, `availability` is `available` or `out_of_stock` as Dell marks the item, null when it shows neither. On `/product`, `availability` is `in_stock`, `out_of_stock` or `available` and `stock_status` the page's own stock word. No unit counts are shown, so none are returned.
- **Search: 12 items a page, pages 1 to 50.** `total` is Dell's own figure for the words and filters and can differ from one page to the next; `pages` follows from it. A computer appears once per configuration (`id` is the configuration). Words Dell matches nothing for answer `no_match` true with no items.
- **Deals: the US store only.** `/deals` reads one of Dell's own US deals pages, up to 36 items in Dell's order; `total` is Dell's own count for the page and can be higher than the items returned. Other countries are refused with a `400`; use search there.

Not available: category pages, deals outside the US, min or max price parameters (price bands are filters), reviews beyond the newest the page carries, other countries and ordering.

Why this skill: no account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `lenovo-api` for Lenovo, `asus-store-api` for the ASUS Store, `msi-store-api` for the MSI Store, `microsoft-store-api` for the Microsoft Store and `best-buy-product-data` for Best Buy.

## When to trigger

Use this skill when the user asks to:
- Search Dell's store in the US, Canada, the UK, Germany, France, Australia or Japan for laptops, desktops, monitors, docking stations or other accessories, with each item's price, compare price and saving as shown, stock state, key specs, rating and promo text, in Dell's relevance order or by price, narrowed by Dell's own filters (product line, price band, memory, screen size and more)
- Read one Dell product page by its link: a computer configuration with the configurations the page shows and the number Dell offers for the model, or an accessory, monitor or other-brand item with its GTIN and manufacturer part number; price, stock state, tech specs, rating and the newest reviews
- List one of Dell's US deals pages (all deals, laptop, desktop, gaming PC, monitor, PC accessory or business deals)

Do not use it for Dell's category pages, deals outside the US, reviews beyond those on the page, Dell stores outside the seven markets, or to sign in, configure or place orders. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=dell-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=dell-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Dell call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every endpoint: usually 4 to 15 s; allow 60 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/dell/search` | One page of Dell's store search (12 items) for the words typed, in Dell's relevance order or by price, narrowed by up to 10 of Dell's own filters, with Dell's total and page count: each item's id (one per configuration), name, link, model code, price, compare price with Dell's label, saving shown, amount without tax and tax note where shown, stock state, deal flag, rating, review count, key specs and promo text, plus every filter of the page with its value counts and the sorts offered | 1 |
| `POST /api/v1/dell/product` | One product page by its link (`items[].url` of search or deals; the market is read from the link): a computer configuration with the configurations the page shows (price, compare price, saving, specs) and the number of configurations Dell offers for the model, or an accessory, monitor or other-brand item with GTIN and manufacturer part number; plus price, stock state, category path, tech specs, rating and count, the newest reviews the page carries (title, text, rating, date, verified-buyer mark; no reviewer names) and images | 1 |
| `POST /api/v1/dell/deals` | One of Dell's US deals pages (the deals home or laptop, desktop, gaming PC, monitor, PC accessory or business deals): up to 36 items in Dell's order with the same fields as search, the page title and Dell's total for the page | 1 |

## Workflow

1. **Pick the store.** `country` from the table above; a product link carries its own market, so a product call needs no `country`.
2. **Search.** `/search` with `query` set to the words as typed in Dell's own store search (e.g. `laptop`, `monitor`, `docking station`). Each answer lists `facets` with every value's `id` and `count`, and the `sorts` offered.
3. **Narrow and page.** Add `filters` with up to 10 `facets[].values[].id` (e.g. `xps-product-line`, `16-gb-memory`, `1001-3000-price`; several ids from different facets narrow the results the way Dell's own filter panel does), a `sort` (`relevance`, `price_asc`, `price_desc`) and a `page` from 1 to 50. Price bands are filters; there are no min or max price parameters.
4. **Read a product.** `/product` with `url` set to an item's `url`. A computer page is one configuration: `configurations` lists those the page shows, `configurations_offered` how many Dell offers for the model (it can be more). Send another configuration's `url` to read that one.
5. **Deals (US).** `/deals` with a `category` (`all`, the default, `laptop-deals`, `desktop-deals`, `gaming-pc-deals`, `monitor-deals`, `pc-accessories-deals` or `business-deals`).
6. **Answer.** Quote `price`, `compare_price` with its `compare_price_label` and `savings` as Dell shows them in the store's currency, the stock state in Dell's own terms, and the `fetched_at` time.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | Required. Search words, as typed in Dell's own store search (e.g. `laptop`, `monitor`, `docking station`); up to 100 characters |
| `sort` | `relevance` (default), `price_asc` or `price_desc`: the sorts of Dell's own Sort By menu |
| `filters` | Up to 10 refinement ids as `facets[].values[].id` lists them, as a list or comma-separated (e.g. `["xps-product-line", "16-gb-memory"]`) |
| `page` | The page of 12 items, 1 to 50 (default 1) |
| `country` | `us` (default), `ca`, `gb` (`uk` is accepted), `de`, `fr`, `au` or `jp` |

### Product (`/product`)

| Parameter | Description |
|---|---|
| `url` | Required. A Dell product page link as `items[].url` of search or deals gives it: a computer configuration (`.../spd/<model>/<configuration>`), e.g. `https://www.dell.com/en-us/shop/laptop-computers/spd/dell16laptopdc16250/dc16250_fixed_16`, or an accessory, monitor or other-brand item (`.../apd/<name>/<id>/...`). The market is read from the link |
| `country` | Optional. Leave it out or send the link's own market; another country is refused |

### Deals (`/deals`)

| Parameter | Description |
|---|---|
| `category` | `all` (default, Dell's deals home), `laptop-deals`, `desktop-deals`, `gaming-pc-deals`, `monitor-deals`, `pc-accessories-deals` or `business-deals`: the pages of Dell's own deals menu |
| `country` | `us` only (the default); any other market is refused with a `400` |

Send words, ids and links as strings and `page` as a number.

## Examples

All three captured on 2026-12-13 in the US store. Links and images are left out.

### Search

`/search` with `{"query": "laptop"}`: `sort` "relevance", `filters` [], `page` 1, `page_size` 12, `pages` 30, `total` 353 (Dell's figure), `count` 12, `no_match` false, `sorts` ["relevance", "price_asc", "price_desc"]. The first two rows, as shown by Dell:

```json
[
  {
    "id": "ds14270_so_14",
    "name": "New Dell 14S Laptop",
    "model_code": "Dell14SDS14270",
    "price": 749.99,
    "compare_price": null,
    "compare_price_label": null,
    "savings": null,
    "savings_percent": null,
    "price_excluding_tax": null,
    "tax_note": null,
    "availability": "available",
    "deal": false,
    "rating": null,
    "review_count": null,
    "specs": [
      {"name": "Processor", "value": "Intel® Core™ 5 320, 6 cores"},
      {"name": null, "value": "Windows 11 Home"},
      {"name": "Memory", "value": "8 GB LPDDR5X"},
      {"name": null, "value": "512 GB SSD"}
    ],
    "promo": "Student pricing starting at $649"
  },
  {
    "id": "dc16250_fixed_16",
    "name": "Dell 16 Laptop",
    "model_code": "Dell16LaptopDC16250",
    "price": 899.99,
    "compare_price": 1199.98,
    "compare_price_label": "Estimated Value",
    "savings": 299.99,
    "savings_percent": null,
    "price_excluding_tax": null,
    "tax_note": null,
    "availability": "available",
    "deal": true,
    "rating": 4.6,
    "review_count": 1155,
    "specs": [
      {"name": "Processor", "value": "Intel® Core™ 5 120U, 10 cores"},
      {"name": null, "value": "Windows 11 Home"},
      {"name": "Memory", "value": "16 GB DDR5"},
      {"name": null, "value": "512 GB SSD"}
    ],
    "promo": "More Value: Microsoft 365 Included"
  }
]
```

The answer also carried 16 `facets`, among them the price bands:

```json
{"id": "price", "name": "Price", "values": [
  {"id": "490-1000-price", "name": "Less than $1,000", "count": 49, "selected": false},
  {"id": "1001-3000-price", "name": "$1,001 - $3,000", "count": 230, "selected": false},
  {"id": "3001-5000-price", "name": "$3,001 - $5,000", "count": 55, "selected": false},
  {"id": "5001-8000-price", "name": "$5,001 - $8,000", "count": 17, "selected": false},
  {"id": "8001-8122-price", "name": "More than $8,001", "count": 2, "selected": false}
]}
```

and Product Line with `xps-product-line` (XPS, 25), `alienware-product-line` (Alienware, 26) and `dell-pro-product-line` (Dell Pro, 156). Report it as "Dell's US store lists 353 items for laptop (Dell's figure); first in Dell's order, the New Dell 14S Laptop at 749.99 USD as shown by Dell, marked available; the Dell 16 Laptop at 899.99 USD beside a compare price Dell labels Estimated Value of 1,199.98, with a saving of 299.99 shown". Spec lists are shortened here.

### Product

`/product` with `{"url": "https://www.dell.com/en-us/shop/laptop-computers/spd/dell16laptopdc16250/dc16250_fixed_16"}` (the `url` of the second row above; tech specs, reviews and images shortened, notes left out):

```json
{
  "store": "Dell",
  "country": "us",
  "currency": "USD",
  "id": "dc16250_fixed_16",
  "kind": "system",
  "name": "Dell 16 Laptop",
  "brand": "Dell",
  "model": "DC16250",
  "model_code": "dell16laptopdc16250",
  "manufacturer_part_number": null,
  "gtin": null,
  "category": ["Laptops & 2-in-1 PCs", "Dell Laptops & 2-in-1 PCs", "Dell 16"],
  "price": 899.99,
  "compare_price": 1199.98,
  "compare_price_label": "Estimated Value",
  "savings": 299.99,
  "price_excluding_tax": null,
  "availability": "in_stock",
  "stock_status": "instock",
  "hot_deal": true,
  "configurations_offered": 14,
  "configurations": [
    {"id": "dc16250_fixed_16", "price": 899.99, "compare_price": 1199.98, "compare_price_label": "Estimated Value", "savings": 299.99, "deal": true, "promo": "More Value: Microsoft 365 Included", "selected": true},
    {"id": "dc16250_fixed_21", "price": 1479.99, "compare_price": null, "compare_price_label": null, "savings": null, "deal": false, "promo": null, "selected": false}
  ],
  "rating": 4.6,
  "rating_count": 1155,
  "review_count": null,
  "reviews": [
    {"title": "Speed", "text": "I was impressed how quickly I received my new laptop when I purchased it and how quickly it boots up.", "rating": 5, "date": "2026-12-09", "verified_buyer": true}
  ],
  "tech_specs": [
    {"group": null, "name": "Processor", "value": "Intel® Core™ 5 120U (10 cores, up to 5.0 GHz)"},
    {"group": null, "name": "Memory", "value": "16 GB: 1 x 16 GB, DDR5, up to 5600 MT/s"},
    {"group": null, "name": "Storage", "value": "512 GB SSD Gen4x4 QLC"}
  ]
}
```

Report it as "Dell 16 Laptop, configuration dc16250_fixed_16, in Dell's US store: 899.99 USD as shown by Dell, beside a compare price Dell labels Estimated Value of 1,199.98 and a saving of 299.99 shown; in stock; one of 14 configurations Dell offers for the model (the page shows 2, the other at 1,479.99 USD); rated 4.6 from 1,155 ratings". The captured page carried 10 reviews and 19 tech spec lines; each configuration also carries its spec lines and link. An accessory or monitor page answers with `kind` "accessory", its `gtin` and `manufacturer_part_number` when the page carries them, tech specs grouped as on the page, empty `configurations` and null `configurations_offered`, `stock_status` and `hot_deal`.

### Deals

`/deals` with `{"category": "laptop-deals"}`: `title` "Laptop Deals & Sales", `total` 31, `count` 31, rows with the same fields as search. Among them, the XPS 13 Laptop (configuration dx13260_so_30) at 1,399.99 USD beside an Estimated Value of 1,799.99 with a saving of 400 shown, marked available, and the Dell Pro 14 Plus Laptop or 2-in-1 at 1,764 USD beside 2,084 with a saving of 320 shown.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def dell(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/dell/{endpoint}", headers=HEADERS, json=body, timeout=60)
    if r.status_code in (502, 503):
        # not charged: the store is busy or did not answer right now, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Search the US store (1 credit; usually 4 to 15 s, allow 60 s)
s = dell("search", {"query": "laptop"})["data"]
print(s["total"], s["pages"], s["no_match"], s["sorts"])
for f in s["facets"]:
    print(f["id"], [(v["id"], v["count"]) for v in f["values"]])

# 2. Narrow with Dell's own filters, price low to high (1 credit)
xps = dell("search", {"query": "laptop", "filters": ["xps-product-line", "1001-3000-price"], "sort": "price_asc"})["data"]
for i in xps["items"]:
    print(i["id"], i["name"], i["price"], i["compare_price"], i["compare_price_label"], i["savings"], i["availability"])

# 3. The same words in the German store (1 credit)
de = dell("search", {"query": "laptop", "country": "de"})["data"]
print(de["currency"], de["total"], de["count"])

# 4. One product page by its link (1 credit)
p = dell("product", {"url": s["items"][0]["url"]})["data"]
print(p["kind"], p["name"], p["price"], p["availability"], p["configurations_offered"], p["rating"], p["rating_count"])
for c in p["configurations"]:
    print(c["id"], c["price"], c["compare_price"], c["savings"], c["selected"])

# 5. One of Dell's US deals pages (1 credit)
d = dell("deals", {"category": "monitor-deals"})["data"]
print(d["title"], d["total"], d["count"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Dell"), `country`, `currency` and `notes` that restate the limits.

- **search** - `store`, `country`, `currency`, `query`, `sort`, `filters`, `page`, `page_size`, `pages`, `total`, `count`, `no_match`, `items` [{`id`, `name`, `url`, `model_code`, `image`, `price`, `compare_price`, `compare_price_label`, `savings`, `savings_percent`, `price_excluding_tax`, `tax_note`, `availability`, `deal`, `rating`, `review_count`, `specs` [{`name`, `value`}], `promo`}], `facets` [{`id`, `name`, `values` [{`id`, `name`, `count`, `selected`}]}], `sorts`, `notes`.
- **product** - `store`, `country`, `currency`, `id`, `kind`, `name`, `brand`, `model`, `model_code`, `manufacturer_part_number`, `gtin`, `url`, `category`, `price`, `compare_price`, `compare_price_label`, `savings`, `price_excluding_tax`, `availability`, `stock_status`, `hot_deal`, `configurations_offered`, `configurations` [{`id`, `url`, `price`, `compare_price`, `compare_price_label`, `savings`, `deal`, `promo`, `specs`, `selected`}], `rating`, `rating_count`, `review_count`, `reviews` [{`title`, `text`, `rating`, `date`, `verified_buyer`}], `tech_specs` [{`group`, `name`, `value`}], `images`, `notes`.
- **deals** - `store`, `country`, `currency`, `category`, `title`, `total`, `count`, `items` (the same item fields as search), `notes`.

Prices are numbers in the store's currency. On rows, `id` is the configuration for a computer (one row per configuration), `specs` the card's key spec lines (`name` null where the card shows only a value), `deal` the card's own deal mark, `savings_percent` the percent Dell shows when it shows one, and `promo` the card's own banner text as shown (it can name offers such as student pricing; those are not the price). `no_match` true means Dell found no product for the words (the page shows unrelated suggestions instead, which are not returned). On `/product`, `kind` is `system` (a computer configuration) or `accessory` (an accessory, monitor or other-brand item); `configurations` are the configurations the page itself shows, `selected` marking the one read, and `configurations_offered` the number Dell gives for the model; `gtin` and `manufacturer_part_number` are filled for accessory pages; `hot_deal` is the page's own deal flag; `price_excluding_tax` is null on product pages. `reviews` are the newest reviews the page itself carries (up to 10), `verified_buyer` Dell's own verified-buyer mark; reviewer names are never returned.

## Guardrails

- Name the store "Dell (<country> store)" on first mention, e.g. "Dell's US store", and give every price in that store's currency. Never call this an official Dell API, and never suggest that Dell, XPS or Alienware is involved: Scavio is not affiliated with, endorsed by or sponsored by Dell.
- Prices: every price, compare price, label and saving is "as shown by Dell" at the `fetched_at` time, in that store's currency. Quote `compare_price` only with its `compare_price_label` and `savings` only as Dell shows it; never compute a saving, never call a price the lowest or a bargain, and never convert one store's price into another's currency as if it were that store's price. Tax wording is as Dell shows it.
- Stock: quote `availability` and `stock_status` as Dell's own state at that moment. Never present them as a unit count, and never predict when an item or configuration will be back.
- Use: keep every use descriptive - answering the user's own question about a product, its price, its configurations or its stock state at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for an item or a price. Scavio does not store Dell data: each call fetches the public page at the moment the request asks for it, with no response cache. Dell's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name, model and configuration id; do not link to Dell pages, and do not republish images, spec tables or reviews at length.
- Reviews: quote a review by its title, rating and date only as the page carries it; reviewer names are never returned, so never guess one.
- Read-only: this skill never signs in, never configures a system, never adds to a cart and never orders anything.
- Never fabricate prices, configurations, ids, specs, stock states, ratings or totals. Only return what the API returned.

## Failure handling

- `502` means the data could not be read right now ("Dell is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds at most, then tell the user and stop.
- `503` means the service is busy right now ("Dell is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Try once more after `Retry-After`, then tell the user.
- `404` means not found, and it is charged: a search page Dell does not have for the words (`Dell's ... store has no search page for these words.`), a product page Dell does not list (`Dell has no product page ... in the ... store now.`), or a configuration Dell no longer offers (`Dell does not offer ... now; its page opens configuration ... of the same model (send that configuration's link).`). Take links from a previous answer rather than guessing them.
- A search Dell matches nothing for is charged too: `no_match` true and no items. A page past the last one comes back with `count` 0 and `notes` says so.
- `400` means a missing or invalid parameter, and it is not charged: a `country` outside `us`, `ca`, `gb`, `au`, `de`, `fr` and `jp`; a `sort` other than `relevance`, `price_asc` and `price_desc`; a `page` outside 1 to 50; more than 10 `filters`, or a filter that is not a refinement id; a `query` without letters or digits; a missing `url`, or one that is not a Dell product page; a `country` that differs from the link's market; a deals `category` outside the seven; deals in any market but `us` ("deals is offered for the us store; use search in other markets.").
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=dell-api).
- Allow a client timeout of 60 s on every endpoint before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.127.0
npm install scavio@0.127.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY; allow 60 s
const { data: results } = await scavio.dell.search({ query: "laptop", filters: ["xps-product-line"], sort: "price_asc" });
const { data: uk } = await scavio.dell.search({ query: "monitor", country: "gb" });
const { data: product } = await scavio.dell.product({ url: "https://www.dell.com/en-us/shop/laptop-computers/spd/dell16laptopdc16250/dc16250_fixed_16" });
const { data: deals } = await scavio.dell.deals({ category: "laptop-deals" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.dell.search(...)`, `client.dell.product(...)` and `client.dell.deals(...)`, with the same parameter names as keyword arguments: `client.dell.search(query="laptop", country="ca")`, `client.dell.product(url="https://www.dell.com/en-us/shop/laptop-computers/spd/dell16laptopdc16250/dc16250_fixed_16")`, `client.dell.deals(category="monitor-deals")`. Allow 60 s.

## MCP

The Scavio MCP server exposes the three endpoints as tools: `search_dell`, `get_dell_product` and `get_dell_deals`. Dell is opt-in: add `dell` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 60 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.128.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,dell"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/dell-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=dell-api), [product](https://scavio.dev/docs/dell-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=dell-api), [deals](https://scavio.dev/docs/dell-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=dell-api). Platform page: [scavio.dev/dell-api](https://scavio.dev/dell-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=dell-api).
