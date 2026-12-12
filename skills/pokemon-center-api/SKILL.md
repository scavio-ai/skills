---
name: pokemon-center-api
description: Pokémon Center API for Pokémon Center's own online stores (pokemoncenter.com; the US in USD, Canada in CAD, the UK in GBP, Australia in AUD, New Zealand in NZD and Germany in EUR, in German or English) - the current price and availability of Pokémon TCG elite trainer boxes, booster packs, boxed sets and tins, plush, figures, pins, clothing and home items as shown by Pokémon Center, with release dates and pre-order status and what is in stock now. Keyword search and category pages, 32 items per page with the store's total and its in-stock count, in five sorts (relevance, price low to high, price high to low, newest, best sellers) and the store's own filters (category, Pokémon, type, region, gender, size, legendary, mythical, starter, fossil, in stock, price band); the store's main menu of categories; one product with price and list price as shown, the store's availability word (AVAILABLE, OUT_OF_STOCK, NOT_AVAILABLE), quantity limit per order, release date, pre-order, the store's own new, back in stock, limited edition and final sale flags, and each size or color with its own price and availability (on 2026-12-12 the Pikachu 30th Celebration Plush Key Chain, id 72-10815-101, read 16.99 USD in the US, AVAILABLE with a limit of 3, and 19.99 EUR in Germany; the US trading card game category held 1,013 items, 163 of them in stock). 4 endpoints, 1 credit each, a category on the US store 2; usually 5 to 20 s, allow 120 s. When the store holds visitors in a queue the answer is an uncharged 503 that says to try again later. Pokémon Center Japan, unit counts, reviews, search suggestions and stores are not offered.
version: 1.0.0
tags: pokemon-center, pokemon-center-api, pokemoncenter, pokemoncenter-com, pokemon-center-prices, pokemon-center-price, pokemon-center-product-data, pokemon-center-in-stock, pokemon-center-availability, pokemon-center-new-releases, pokemon-center-release-dates, pokemon-center-pre-order, pokemon-center-us, pokemon-center-canada, pokemon-center-uk, pokemon-center-australia, pokemon-center-new-zealand, pokemon-center-germany, pokemon-center-original, pokemon-tcg, pokemon-tcg-prices, pokemon-cards, pokemon-trading-card-game, pokemon-elite-trainer-box, pokemon-booster-packs, pokemon-booster-bundle, pokemon-boxed-sets, pokemon-tins, pokemon-plush, pokemon-figures, pokemon-pins, pokemon-clothing, pokemon-merchandise, pokemon-gifts, pikachu, pikachu-plush, eevee, eevee-plush, charizard, trading-card-game, plush, figures, collectibles, toys, release-dates, pre-order, availability, product-search, product-data, ecommerce, usd, cad, gbp, aud, nzd, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/pokemoncenter-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=pokemon-center-api

---

# Pokémon Center API (pokemoncenter.com) - Pokémon TCG, Plush and Figure Prices, Availability, Release Dates

Read Pokémon Center's own online stores (pokemoncenter.com): keyword search, category pages, the store's main menu of categories, and one product with its price, availability word, quantity limit, release date and pre-order status. All 4 endpoints return structured JSON and cost 1 credit each; a category on the US store costs 2.

`country` picks the store. Each is that store's own products, prices and text:

| `country` | Store | Currency | Language |
|---|---|---|---|
| `us` (default) | United States | USD | English |
| `ca` | Canada | CAD | English |
| `gb` | United Kingdom | GBP | English |
| `au` | Australia | AUD | English |
| `nz` | New Zealand | NZD | English |
| `de` | Germany | EUR | German (default) or English with `language` `en` |

No other country is offered. Pokémon Center Japan is a separate site and is not offered.

Pokémon, Pokémon Center and Poké Ball are trademarks of Nintendo, Creatures Inc., GAME FREAK inc. and The Pokémon Company. Scavio is not affiliated with or endorsed by any of them; this skill reads the public pages of the store on request.

**The job this skill is for: the current price and availability of an item as shown by Pokémon Center, its release date and pre-order status, and what is in stock now.** Search and category rows carry `id`, `name`, `price`, `list_price`, `price_range`, `available` and `release_date`. `/product` adds the store's availability word, the quantity limit, pre-order, the store's own flags and each size or color with its own price and availability.

Eight limits shape every answer, so say them plainly:
- **1 credit per call, a US category 2.** Search, categories and product cost 1 credit in every store; category costs 2 on the US store and 1 on the others. `credits_used` in the response is the truth. A not-found (`404`) and an empty list are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Usually 5 to 20 s. Allow a client timeout of 120 s on every call.
- **Queue.** When the store holds visitors in a queue, the answer is an uncharged `503` that says to try again later. Tell the user so and stop.
- **Availability is a word, not a count.** `availability` is the store's own word (`AVAILABLE`, `OUT_OF_STOCK`, `NOT_AVAILABLE`) and `available` is true only for `AVAILABLE`. The store gives no unit counts.
- **Prices as shown.** `price` is what the store asks now and `list_price` the higher list price it shows next to it, `null` when there is none, in the store's currency. Where sizes or versions have different prices, `price` is `null` and `price_range` gives the lowest and highest. Savings are never computed.
- **Filters take one value each.** Send a value the answer's `facets` lists, in the store's language. `legendary`, `mythical`, `starter`, `fossil` and `in_stock` take `true`.
- **Stores differ.** Each store has its own range, prices and text. Not every product is sold in every store: a product id the store does not have is a charged `404`.
- **Invitation-only and protected checkout items.** `requires_invitation` and `requires_recaptcha` are the store's own flags. Say only that the site marks this item as invitation-only, or as protected checkout.

Not available: Pokémon Center Japan and every other country, unit counts, reviews and ratings, search suggestions, stores and stock in stores (the store is online only), price history and orders.

Why not the official API: we know of no public Pokémon Center product API. This skill reads the public pages of the store on request instead, with no account.

See also: `tcgplayer-api` for card listings and prices on TCGplayer, and `nintendo-eshop-api` for Nintendo eShop games. Compare prices only within one country and currency, each with its date.

## When to trigger

Use this skill when the user asks to:
- Search Pokémon Center by keyword (pikachu, eevee, charizard, elite trainer box), with prices and what is in stock now
- Read a Pokémon Center category (trading card game, plush, figures, new releases) by newest, best sellers or price
- Narrow a list by the store's own filters: a Pokémon, its type or region, legendary or mythical, size, in stock, a price band
- Read one product: its current price and availability as shown by Pokémon Center, quantity limit, release date and pre-order status
- Read the same product in Canada, the UK, Australia, New Zealand or Germany, in that store's currency

Do not use it for card listings from individual sellers, graded card values, Pokémon Center Japan, or the Pokémon games themselves.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=pokemon-center-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=pokemon-center-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. A Pokémon Center call costs 1 credit (a US category 2), so 50 credits cover up to 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Allow 120 s on every endpoint.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/pokemoncenter/search` | The store's results for a keyword: 32 per page with price, availability and release date, the store's total, its in-stock count and its filters with counts | 1 |
| `POST /api/v1/pokemoncenter/category` | One category by its slug or link: the same rows, totals, sorts and filters | 2 on `us`, 1 on the other stores |
| `POST /api/v1/pokemoncenter/categories` | The store's main menu: sections, groups and category links, each category with the slug to send to category | 1 |
| `POST /api/v1/pokemoncenter/product` | One product: price, list price, availability word, quantity limit, release date, pre-order, the store's own flags, each size or color with its own price and availability, details | 1 |

## Workflow

1. **Settle the store.** Pick `us`, `ca`, `gb`, `au`, `nz` or `de` from where the user shops. If that is Japan or anywhere else, say it is not offered instead of using `us` as a stand-in.
2. **Find the item.** `/search` with a `query`. Or `/categories`, then `/category` with a `slug` it lists (plus its `filters` and `sort` where the menu entry carries them).
3. **Narrow and page.** Send `filters` with values from `facets`, a `min_price` / `max_price` band, a `sort`, and raise `page` while `has_more` is true. `filters: {"in_stock": true}` keeps only what the store shows as in stock.
4. **Read one product.** `/product` with the row's `id` and the same `country`. Quote `price`, `availability`, `quantity_limit`, `release_date` and `preorder`.
5. **Another store.** Send the same `id` with another `country`. A product the store does not sell there is a charged `404`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required) | The words typed into the store's search box, up to 100 characters, e.g. `pikachu` |
| `slug` | category (send `slug` or `url`, not both) | A category as categories lists it (`categories[].slug`), e.g. `trading-card-game`, `plush`, `elite-trainer-box`, `new-releases`, `back-in-stock` |
| `url` | category | Or a category link; its store, filters, sort and page are read from it. Do not send those again in the request |
| `id` | product (send `id` or `url`, not both) | `items[].id` of search or category, the code in a product link, e.g. `72-10815-101` |
| `url` | product | Or a product link; its store is read from it |
| `country` | all | `us` (default), `ca`, `gb`, `au`, `nz` or `de`. When a link is sent, it must be the link's store |
| `language` | all | `de` (default) or `en`, for `country` `de` only; every other store is in English |
| `sort` | search, category | `relevance`, `price_asc`, `price_desc`, `newest` or `best_selling` (default: the store's own order) |
| `page` | search, category | Page number, 1-100 (default 1); 32 items per page |
| `filters` | search, category | The store's own filters, one value each: `category`, `character`, `type`, `region`, `gender`, `size` (an option `value` from `facets`), and `in_stock`, `legendary`, `mythical`, `starter`, `fossil` (`true`). E.g. `{"character": "Mr. Mime"}` |
| `min_price`, `max_price` | search, category | A price band in the store's currency |

Send ids as strings, `page` and prices as numbers.

## Examples

All captured on 2026-12-12, on the US store unless stated.

### Search

`/search` with `{"query": "pikachu", "sort": "price_asc", "filters": {"character": "Mr. Mime"}}`: `total` 4, `in_stock_total` 2, `count` 4, `has_more` false. Three of the rows, abridged, as shown by Pokémon Center:

```json
[
  {
    "id": "710E12243",
    "name": "Mr. Mime Dance Time Pokémon Pins (4-Pack)",
    "price": 24.99,
    "list_price": null,
    "price_range": null,
    "available": true,
    "release_date": "2024-09-27T00:00:00Z",
    "made_on_demand": false
  },
  {
    "id": "710-97687",
    "name": "Pokémon Winter Wonders Bulb Ornaments (12-Pack)",
    "price": 39.99,
    "list_price": null,
    "price_range": null,
    "available": true,
    "release_date": "2023-10-25T00:00:00Z",
    "made_on_demand": false
  },
  {
    "id": "703-09557",
    "name": "Haunted Pokémon Village: Pansage Creeping Vines Tea Shop Figure",
    "price": 39.99,
    "list_price": null,
    "price_range": null,
    "available": false,
    "release_date": "2021-09-13T00:00:00Z",
    "made_on_demand": false
  }
]
```

Report the last one as "Haunted Pokémon Village: Pansage Creeping Vines Tea Shop Figure, $39.99, shown as out of stock on Pokémon Center at that moment".

`facets` held 7 filters for these results: `category`, `character` (shown as "Pokemon"), `type`, `region`, `gender`, `starter` and `in_stock`, each with its options and the store's counts, e.g. `{"value": "Kanto", "count": 4}` under `region`. `did_you_mean` carries the store's own spelling suggestions when it gives any.

The UK store, `{"query": "eevee", "country": "gb", "filters": {"in_stock": true}}`: `currency` "GBP", `total` 242, all in stock; the Eevee Comfy Friends Plush - 15 ½ In. (`72-10025-101`) read 34.99 GBP.

### Categories

`/categories` with `{}`: `count` 153 category links. The top of the menu is New Releases, Holiday, 30th Collection, Plush, Figures & Pins, Trading Card Game, Clothing, Home, Video Game and LEGO® Pokémon™. Under Trading Card Game, abridged:

```json
{
  "name": "TCG Cards",
  "url": "https://www.pokemoncenter.com/category/tcg-cards",
  "slug": "tcg-cards",
  "filters": null,
  "sort": null,
  "children": [
    { "name": "Elite Trainer Box", "slug": "elite-trainer-box", "filters": null, "sort": null, "children": [] },
    { "name": "Booster Packs", "slug": "booster-packs", "filters": null, "sort": null, "children": [] },
    { "name": "Boxed Sets", "slug": "boxed-sets", "filters": null, "sort": null, "children": [] }
  ]
}
```

Some entries carry `filters`: "New Releases > CATEGORIES > Plush" is `{"slug": "new-releases", "filters": {"category": "plush"}}`. Send both to `/category`. Entries without a `slug` (showrooms, collection pages, headings) are listed with their `url` only, or none.

### Category

`/category` with `{"slug": "trading-card-game", "sort": "newest"}` (US store, 2 credits): `total` 1013, `in_stock_total` 163, `count` 32, `has_more` true. The first row, abridged:

```json
{
  "id": "BUNDLE1232",
  "name": "Pokémon TCG: Scarlet & Violet-Prismatic Evolutions 6 Booster Packs & LEGO® Pokémon™ Eevee Bundle",
  "price": 86.93,
  "list_price": null,
  "available": true,
  "release_date": "2026-12-09T00:00:00Z"
}
```

`facets` here held `category` with 66 options and their counts (`tcg-accessories` 417, `card-sleeves` 145, `playmats` 138), `gender` and `in_stock`.

A category slug the store does not have is a charged `404`.

### Product

`/product` with `{"id": "72-10815-101"}`. Abridged, as shown by Pokémon Center:

```json
{
  "country": "us",
  "currency": "USD",
  "id": "72-10815-101",
  "name": "Pikachu 30th Celebration Plush Key Chain",
  "price": 16.99,
  "list_price": null,
  "price_range": null,
  "availability": "AVAILABLE",
  "available": true,
  "offer_type": "Regular Product",
  "preorder": false,
  "released": true,
  "release_date": "2026-05-27T14:00:00.000Z",
  "new": false,
  "back_in_stock": false,
  "limited_edition": false,
  "limited_quantity": false,
  "final_sale": false,
  "requires_invitation": false,
  "requires_recaptcha": false,
  "quantity_limit": 3,
  "quantity_limit_text": "Purchase limit of 3.",
  "variants": [],
  "categories": ["PLUSH > Plush Keychains", "PLUSH > Plush Accessories", "ACCESSORIES > Keychains"],
  "dimensions": "4.1 x 4.5 x 7.1 IN",
  "recommended_age": "4+ Years"
}
```

Report it as "Pikachu 30th Celebration Plush Key Chain, $16.99 on Pokémon Center (US), available, limit 3 per order, released May 27, 2026".

The same item on the German store, `{"id": "72-10815-101", "country": "de"}`: `name` "Pikachu 30 Jahre Pokémon Plüsch-Schlüsselanhänger", `price` 19.99, `currency` "EUR", `availability` "AVAILABLE", `quantity_limit_text` "Einkaufslimit von 3.", `dimensions` "10.4 x 11.4 x 18 cm".

A product the store does not have is a charged `404`.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def pokemoncenter(endpoint, body):
    # Usually 5 to 20 s
    r = requests.post(f"{BASE}/api/v1/pokemoncenter/{endpoint}", headers=HEADERS, json=body, timeout=120)
    if r.status_code == 503:
        # the store is holding visitors in a queue or is busy: not charged, ask again later
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()

# 1. Search, in stock only (1 credit)
res = pokemoncenter("search", {"query": "pikachu", "sort": "price_asc", "filters": {"in_stock": True}})["data"]
print(res["total"], res["in_stock_total"])
for i in res["items"]:
    print(i["id"], i["name"], i["price"] if i["price"] is not None else i["price_range"], i["release_date"])

# 2. The menu, then the plush category on the UK store (1 credit each; a US category is 2)
menu = pokemoncenter("categories", {"country": "gb"})["data"]
print([n["name"] for n in menu["categories"]])
plush = pokemoncenter("category", {"slug": "plush", "country": "gb", "sort": "price_desc"})["data"]
print(plush["total"], plush["currency"], [(i["name"], i["price"], i["available"]) for i in plush["items"][:5]])

# 3. One product in the US and in Germany (1 credit each)
for country in ("us", "de"):
    p = pokemoncenter("product", {"id": "72-10815-101", "country": country})["data"]
    print(country, p["name"], p["price"], p["currency"], p["availability"], p["quantity_limit"], p["preorder"], p["release_date"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `store` ("Pokemon Center"), `country`, `language`, `currency` and `notes` that restate the limits.

- **search / category** - `query` (search), `slug` and `url` (category), `filters`, `min_price`, `max_price`, `sort`, `page`, `page_size`, `total`, `in_stock_total`, `start`, `has_more`, `count`, `did_you_mean`, `items` [list row], `facets` [{`id`, `name`, `options` [{`value`, `name`, `count`, `parent`}]}].
- **list row** - `id`, `name`, `brand`, `url`, `price`, `list_price`, `price_range` {`min`, `max`, `list_min`, `list_max`}, `available`, `release_date`, `made_on_demand`, `image`.
- **categories** - `count`, `categories` [{`name`, `url`, `slug`, `filters`, `sort`, `children` [same shape]}].
- **product** - `requested`, `id`, `sku`, `item_number`, `name`, `brand`, `url`, `price`, `list_price`, `price_range`, `availability`, `available`, `offer_type`, `made_on_demand`, `digital`, `preorder`, `released`, `release_date`, `new`, `back_in_stock`, `limited_edition`, `limited_quantity`, `final_sale`, `requires_invitation`, `requires_recaptcha`, `quantity_limit`, `quantity_limit_text`, `variants` [{`sku`, `size`, `color`, `price`, `list_price`, `availability`, `available`}], `blanks`, `categories`, `features`, `dimensions`, `weight`, `height`, `length`, `width`, `materials`, `care_instructions`, `country_of_origin`, `recommended_age`, `images`.

Prices are numbers in the store's currency. `total` is the store's count and `in_stock_total` how many of them it shows as in stock. Past the last page the list is empty and `total` is `null`. `made_on_demand` items are printed to order on the `blanks` listed, each with its own sizes, colors and prices. `features` are the page's own bullet points. Names, categories and details are in the store's language.

## Guardrails

- Name the store with its country on first mention, e.g. "Pokémon Center (pokemoncenter.com, US)", and give every price in the answer's `currency`. Never call this an official Pokémon Center API, and never suggest that The Pokémon Company, Nintendo, Creatures or GAME FREAK is involved: Scavio is not affiliated with or endorsed by any of them.
- Prices: every price is the current price "as shown by Pokémon Center" at the `fetched_at` time. State a reduction only when `list_price` is there, and quote both figures. Never convert between currencies.
- Availability: say "available" or "shown as out of stock on Pokémon Center at that moment", using the store's own word. Never state a unit count and never predict when an item will be available again. Release dates and pre-order status are the store's own.
- Flags: for `requires_invitation` or `requires_recaptcha`, say only that the site marks this item as invitation-only, or as protected checkout. Do not explain or advise on those steps.
- Use: keep every use descriptive - answering the user's own question about an item, its price, its availability or its release date at the moment they ask. One question needs one or two calls. Do not call on a schedule, and do not repeat a call to wait for an item or for the store to open. Scavio does not store Pokémon Center data: each call fetches the public page at the moment the request asks for it, with no response cache. Pokémon Center's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to items by name and id; do not link to Pokémon Center pages, and do not republish images or product text at length.
- Read-only: this skill never signs in, never joins a waiting line and never orders anything.
- Never fabricate prices, ids, availability words, release dates or quantity limits. Only return what the API returned.

## Failure handling

- `503` with "The store is holding visitors in a queue, try again later." means Pokémon Center is holding visitors in a queue. It is not charged. **Tell the user that the store is holding visitors in a queue and that they can ask again later, then stop.** Do not retry in a loop, and do not try another store or endpoint to get around it. `Retry-After` is 300 seconds: the earliest time for a new call, and only when the user asks again.
- Any other `503` means requests are busy, and `502` means the page could not be read right now. Neither is charged. Try once more after `Retry-After` or a few seconds, then tell the user.
- `400` means a missing or invalid parameter, and it is not charged: a `country` outside the six, `language` other than `de` or `en`, or `de` with another country; a missing `query` or one over 100 characters; a `sort` outside the five or a `page` outside 1-100; a filter that is not one of the store's, a list where one value is expected, or a price band inside `filters`; `min_price` above `max_price`; on category, neither or both of `slug` and `url`, a link that is not a category link, or a value sent both in the link and in the request; on product, neither `id` nor `url`, an `id` that is not a product id, or an `id` and `url` that name different products; a link and a `country` that disagree.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a product or a category slug the store does not have. Take ids and slugs from a previous answer on the same store rather than guessing them.
- An empty list is charged too: no match, a filter value the results do not have, or a page past the last one. `notes` says which.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=pokemon-center-api).
- Allow a client timeout of 120 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.125.0
npm install scavio@0.126.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.pokemoncenter.search({ query: "pikachu", sort: "price_asc", filters: { in_stock: true } });
const { data: menu } = await scavio.pokemoncenter.categories({ country: "gb" });
const { data: cat } = await scavio.pokemoncenter.category({ slug: "trading-card-game", sort: "newest" });
const { data: item } = await scavio.pokemoncenter.product({ id: "72-10815-101", country: "de" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.pokemoncenter.search(...)`, `category`, `categories` and `product`, with the same parameter names as keyword arguments: `client.pokemoncenter.search(query="pikachu", sort="price_asc")`, `client.pokemoncenter.product(id="72-10815-101", country="de")`. Allow 120 s on every call.

## MCP

The Scavio MCP server exposes all 4 endpoints as tools: `search_pokemoncenter`, `get_pokemoncenter_category`, `get_pokemoncenter_categories` and `get_pokemoncenter_product`. Pokémon Center is opt-in: add `pokemoncenter` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,pokemoncenter"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/pokemoncenter-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=pokemon-center-api), [category](https://scavio.dev/docs/pokemoncenter-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=pokemon-center-api), [categories](https://scavio.dev/docs/pokemoncenter-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=pokemon-center-api), [product](https://scavio.dev/docs/pokemoncenter-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=pokemon-center-api). Platform page: [scavio.dev/pokemoncenter-api](https://scavio.dev/pokemoncenter-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=pokemon-center-api).
