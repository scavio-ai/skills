---
name: otto-de-api
description: OTTO API for OTTO (otto.de, the German online store and marketplace; Germany only, EUR, content in German) - prices with the UVP (recommended retail price), OTTO's own discount label and deal tags exactly as shown by OTTO, who sells each product (OTTO or a marketplace seller with its legal entity, VAT id and registry), delivery and shipping costs, ratings, energy labels and full specs, as otto.de shows them to a visitor who is not signed in (on 2026-12-05 the search "kaffeevollautomat" for the brand De'Longhi matched 131 products; a Samsung 55-inch 4K TV read 349 EUR with a UVP of 749 EUR as shown by OTTO, 4.6 stars from 112 reviews, sold by OTTO; 191 products were in the Deal der Woche campaign) with search with OTTO's own sorts and filters, the filter panel, category menu and category listings, deals, one product in full, customer reviews (30 a page, by stars), search box suggestions and one marketplace seller's business details. 9 endpoints, 1 credit each; product 2. No price history, no Q&A, no reviewer names.
version: 1.0.0
tags: otto, otto-de, otto-api, otto-prices, otto-marketplace, otto-sellers, otto-deals, otto-reviews, germany, german-ecommerce, german-marketplace, ecommerce, marketplace, marketplace-sellers, electronics, home-appliances, furniture, fashion, product-search, product-data, product-prices, uvp, recommended-retail-price, deals, reduced, energy-label, specs, ean, reviews, ratings, search-suggestions, seller-details, vat-id, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/otto-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=otto-de-api
---

# OTTO API - otto.de Search, Prices, Deals, Reviews, Sellers

Read OTTO (otto.de, the German online store and marketplace): search, the filter panel, the category menu, a category's products, deals, one product in full, customer reviews, search box suggestions and one marketplace seller. All 9 endpoints return structured JSON. Every call costs 1 credit except product, which costs 2.

**The one fact to get right: a listing page carries full detail for its top 18 rows only.** OTTO serves 120 rows a page in its own order and gives price, UVP, rating and availability (`detail` "full") for the top 18 of them, about 14 organic plus the sponsored rows OTTO places among them; the other rows (`detail` "basic") carry id, name and link. To get full detail on every row, page with `offset` (the answer's `next_offset`), 1 credit a call. `full_detail_count` says how many rows are full.

Five limits shape every answer, so say them plainly:
- **UVP and discount labels are as shown by OTTO.** `uvp` (the manufacturer's recommended retail price), `uvp_text`, `discount_label` (e.g. -80%) and `comparative_price` are returned exactly as the page shows them; Scavio computes no saving. Report them as "as shown by OTTO", never as a real saving.
- **Conditional prices are not the price.** `benefit_prices` are voucher or campaign prices with the condition OTTO names (members only, app only, until a date).
- **Seller scope.** A product is sold by OTTO (`seller.id` 1000000, `is_otto` true) or by a marketplace seller named by its business name. OTTO shows no seller rating.
- **Germany only, EUR, German text.** Prices are euros as numbers; names, specs and labels stay in German. Search is OTTO's own relevance search: an EAN or a misspelled term can still match many products.
- **Credits.** 1 credit a call; `/product` 2. `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.

OTTO offers a Market API to registered marketplace partners and service providers; it is not a public product API. This skill reads the public pages on request instead, with no account.

See also: `mediamarkt-api` for MediaMarkt and Saturn, `cdiscount-prices-api` for Cdiscount in France, `bol-com-api` for bol.com.

## When to trigger

Use this skill when the user asks to:
- Search OTTO and read prices, the UVP and discount label as shown by OTTO, availability and ratings
- Filter an OTTO listing by brand, category, seller, price range or any facet OTTO lists (screen size, colour, energy class)
- List the products in an OTTO deal campaign (Deal der Woche, Deal des Tages, Topmarken reduziert) or every reduced product
- Read one OTTO product's EAN, delivery time, shipping cost, return terms, energy label, specs and variations
- Read OTTO customer reviews, 30 a page, newest or by stars, with the rating histogram
- Look up an OTTO marketplace seller's legal entity, country, VAT id, trade registry and shipping methods

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=otto-de-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=otto-de-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. An OTTO call costs 1 credit (product 2), so 50 credits cover 50 searches.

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
| `POST /api/v1/otto/search` | Products for keywords, 120 a page (full detail for the top 18), with OTTO's sorts and filters | 1 |
| `POST /api/v1/otto/filters` | The filter panel of a search or category listing: every facet with its values and product counts | 1 |
| `POST /api/v1/otto/category` | One category's products by rule or category path, with the same sorts and filters | 1 |
| `POST /api/v1/otto/categories` | OTTO's category menu, one level at a time | 1 |
| `POST /api/v1/otto/deals` | Products in an OTTO campaign and / or every product marked reduced | 1 |
| `POST /api/v1/otto/product` | One product (one variation) in full: price, UVP, seller, delivery, shipping, returns, specs, energy labels, variations | 2 |
| `POST /api/v1/otto/reviews` | Customer reviews of one product, 30 a page, sorted and filtered by stars, with the histogram | 1 |
| `POST /api/v1/otto/suggestions` | The search box suggestions for typed text | 1 |
| `POST /api/v1/otto/seller` | One marketplace seller (or OTTO itself): legal entity, country, VAT id, registry, shipping methods, returns | 1 |

## Workflow

1. **Find products.** `/search` with `query` (German works best), or `/categories` then `/category` with an entry's `rule`, or `/deals` with a `deal` campaign.
2. **Narrow.** `/filters` with the same `query` or `rule` lists every facet; send a facet back with the parameter its `use` names (`brand`, `seller`, `category`, `reduced`, `price_min` / `price_max`, or `filters.<name>`).
3. **Get full detail on more rows.** Repeat the listing with `offset` set to the answer's `next_offset`.
4. **Read one product.** `/product` with `product_id` (and `variation_id` for a colour or size) for delivery, shipping, seller and specs (2 credits).
5. **Reviews and seller.** `/reviews` with the product's `reviews_id`; `/seller` with `seller.id`.

## Parameters

| Parameter | Endpoint | Description |
|---|---|---|
| `query` | search (required), filters, category, deals | Keywords, e.g. `kaffeevollautomat`. On filters, one of `query`, `rule`, `category`, `deal` or `reduced` is required |
| `sort` | search, filters, category, deals | `topseller` (default), `preis-aufsteigend` (price low to high), `preis-absteigend`, `hoechste-reduzierung` (largest reduction as shown), `neuheiten` (newest), `bewertung` (rating) |
| `page` | search, category, deals | 1-200, 120 rows a page (`last_page` in the answer) |
| `offset` | search, category, deals | Instead of `page`: the organic position to start at (0-based); rows from there carry full detail. Continue with `next_offset` |
| `brand` | search, filters, category, deals | Brand value(s) as `/filters` lists them (facet marke), e.g. `samsung`, `de-longhi`; up to 10 |
| `category` | search, filters, category, deals | Category path value(s) (facet kategorien), e.g. `kaffeemaschinen>kaffeevollautomaten`. On category: `rule` or `category` is required |
| `seller` | search, filters, category, deals | Seller value(s) (facet verkaeufer), e.g. `otto`, `vidaxl-de` |
| `deal` | search, filters, category, deals | Campaign value(s): `deal-des-tages`, `deal-der-woche`, `deal-des-monats`, `angebote-der-woche`, `top-deal`, `topmarken-reduziert`, `unser-tipp`, `cashback`, `black-friday`, `super-brand-weeks`. On deals: `deal` or `reduced` is required |
| `reduced` | search, filters, category, deals | `true`: products OTTO marks as reduced |
| `price_min`, `price_max` | search, filters, category, deals | Price range in whole euros |
| `filters` | search, filters, category, deals | Any other facet: `facets[].name` to value(s), at most 10 facets, e.g. `{"bildschirmgroesse": "55-59-zoll"}` |
| `rule` | filters, category | A category's rule (`categories[].rule`) |
| `menu_path` | categories | `categories[].menu_path` of an earlier answer: opens that entry one level down. Without it: the top-level menu |
| `product_id` | product, reviews | `items[].product_id` (e.g. `2094820830` or `C1701057556`). Send `product_id` or `url` |
| `url` | product, reviews | An otto.de product link, instead of `product_id` |
| `variation_id` | product | One variation (colour / size): `items[].variation_id` or `variations[].variation_id` |
| `sort` | reviews | `default`, `newest`, `most_helpful`, `highest_rating`, `lowest_rating` |
| `stars` | reviews | 1-5: reviews with this many stars |
| `page` | reviews | 30 reviews a page (`total_pages` in the answer) |
| `query` | suggestions (required) | What a visitor has typed, 1-100 characters, e.g. `waschm` |
| `seller_id` | seller | `seller.id` of a product answer (e.g. `1138073`). Send `seller_id` or `variation_id` |
| `variation_id` | seller | A variation id: returns the seller of that variation |

## Examples

### Search with a brand filter

`/search` with `{"query": "kaffeevollautomat", "brand": "de-longhi", "sort": "preis-aufsteigend"}`: `total` 131, `last_page` 2, 120 rows with `full_detail_count` 18, `next_offset` 18. First row, abridged:

```json
{
  "position": 1,
  "placement": "organic",
  "detail": "full",
  "product_id": "S0PL302A",
  "variation_id": "SZH2P3GCSCJ3",
  "name": "De'Longhi Wassertank Wassertankdichtung für Kaffeemaschinen der De'Longhi ESAM-Serie (53321",
  "brand": "De'Longhi",
  "price": 4.51,
  "currency": "EUR",
  "uvp": null,
  "discount_label": null,
  "availability": { "state": "AVAILABLE", "text": "bis Fr., 11. Dez. bei dir" }
}
```

### One product

`/product` with `{"product_id": "2094820830"}`: Samsung GU55U7099HU LED-Fernseher (138 cm/55 Zoll), `ean` 8806097961345, `price` 349, `uvp` 749 (`uvp_text` "UVP 749,00 €", as shown by OTTO), sold by OTTO, `delivery` "bis Dienstag, 8. Dezember bei dir" (1-2 days), `shipping` 4.95 EUR with free shipping from 59.95 EUR, 30-day free returns, `rating` 4.6 from 112, an energy label and 68 specs.

### Deals

`/deals` with `{"deal": "deal-der-woche", "sort": "hoechste-reduzierung"}`: `total` 191. A full row, as shown by OTTO: an OTTO home duvet at 27.99 EUR, `uvp` 139.95, `discount_label` -80%, `deal` {`highlight` "nur bis Dienstag"}.

### Reviews and a seller

`/reviews` with `{"product_id": "C1701057556", "sort": "newest"}`: a Levi's polo shirt, `rating` 4.7 from 201, `recommend_percent` 96, histogram {5: 166, 4: 23, 3: 7, 2: 4, 1: 1}, 7 pages; each review has rating, date, verified purchase, variant and seller, never a name. `/seller` with `{"seller_id": "1138073"}`: vidaXL DE, `legal_name` Vida XL Commerce Europe B.V., `seller_country` NLD, `vat_id` and `registry` (Kamer van Koophandel), free parcel and freight shipping, 30-day free returns.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def otto(endpoint, body):
    r = requests.post(f"{BASE}/api/v1/otto/{endpoint}", headers=HEADERS, json=body, timeout=120)
    r.raise_for_status()
    return r.json()

# 1. Full detail on the first 36 rows: two calls, 1 credit each
body = {"query": "fernseher", "filters": {"bildschirmgroesse": "55-59-zoll"}, "sort": "preis-aufsteigend"}
first = otto("search", body)["data"]
more = otto("search", {**body, "offset": first["next_offset"]})["data"]
rows = [i for i in first["items"] + more["items"] if i["detail"] == "full" and i["placement"] == "organic"]
print([(i["name"][:40], i["price"], i["uvp"]) for i in rows[:5]])

# 2. One product with its seller (2 + 1 credits)
p = otto("product", {"product_id": "2094820830"})["data"]
print(p["price"], p["uvp_text"], p["seller"]["name"], p["delivery"]["text"])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `country` (DE), `language` (de), `currency` (EUR), `site` (otto.de) and, on most endpoints, `notes`.

- **item** (search, category, deals) - `position`, `placement` (organic, sponsored, similar), `detail` (full or basic), `product_id`, `variation_id`, `article_number`, `name`, `url`; full rows add `brand`, `price`, `price_is_from`, `currency`, `uvp`, `comparative_price`, `discount_label`, `on_sale`, `unit_price`, `installments`, `availability` {`state`, `text`}, `rating` {`average`, `count`}, `deal` {`deal_id`, `highlight`}, `benefit` (a conditional campaign tag), `colors[]` {`variation_id`, `name`, `base_color`, `hex`, `selected`}, `multiple_sizes`, `key_facts`, `energy_labels`, `otto_up`, `image`; sponsored rows add `sponsor` {`advertiser`, `funder`} (company names).
- **lists** (search, category, deals) - `sort`, `filters_applied`, `rule`, `page`, `per_page` (120), `offset`, `last_page`, `total`, `has_more`, `next_offset`, `dominant_category`, `count`, `full_detail_count`, `items[]`; search adds `query`.
- **filters** - `query`, `rule`, `filters_applied`, `count`, `facets[]` {`name`, `title`, `group`, `type` (checkbox, switch, radio, rating, colorTile, range), `values[]` {`value`, `title`, `count`, `selected`} or `range` {`min`, `max`, `unit`, `presets`}, `use`}.
- **categories** - `level`, `menu_path`, `title`, `rule`, `url`, `count`, `categories[]` {`title`, `has_children`, `menu_path`, `rule`, `url`}.
- **product** - `product_id_requested`, `variation_id_requested`, `product_id`, `page_product_id`, `reviews_id`, `variation_id`, `ean`, `article_number`, `name`, `brand`, `breadcrumbs`, `price`, `uvp`, `uvp_text`, `deal_id`, `benefit_prices[]` {`price`, `benefit_id`, `name`, `type`, `value`, `unit`, `members_only`, `app_only`, `active_until`, `conditional`}, `sold_out`, `availability`, `condition`, `delivery` {`text`, `min_days`, `max_days`}, `shipping` {`text`, `cost`, `free_shipping_note`, `methods[]` {`method`, `cost`, `handling_days`, `transit_days`}}, `returns` {`days`, `free`, `country`}, `add_ons[]` {`name`, `price`, `description`, `provider`}, `seller` {`id`, `name`, `is_otto`}, `rating` {`average`, `count`, `structured_data_average`, `structured_data_count`}, `energy_labels[]` {`class`, `color`, `component`, `scale`, `label_image`, `datasheet`}, `specs[]` {`group`, `name`, `value`}, `dimensions[]`, `variations[]` {`variation_id`, `label`, `size`, `url`}, `images`, `url`.
- **reviews** - `product_id`, `product` {`brand`, `name`, `subtitle`, `url`}, `rating` {`average`, `count`}, `recommend_percent`, `histogram`, `pages_by_filter`, `sort`, `stars`, `page`, `per_page` (30), `total_pages`, `has_more`, `count`, `reviews[]` {`review_id`, `product_id`, `rating`, `title`, `text`, `date`, `age_days`, `verified_purchase`, `helpful_votes`, `total_votes`, `variant`, `seller`, `has_images`}.
- **suggestions** - `query`, `count`, `suggestions[]` {`position`, `term`, `type`, `url`}.
- **seller** - `seller_id`, `name`, `legal_name`, `is_otto`, `seller_country` (ISO alpha-3), `vat_id`, `registry`, `weee_number`, `shipping_methods[]` {`tier`, `method`, `cost`, `cost_text`, `carrier`}, `returns` {`days`, `free`}, `coupons_redeemable`, `url`.

## Guardrails

- Name it "OTTO (otto.de, Germany)" on first mention.
- Prices: the UVP, discount labels and deal tags are "as shown by OTTO". Never call them a real discount, a true saving or the lowest price. Conditional `benefit_prices` are not the price. Give the `fetched_at` time.
- Seller scope: name the seller (`seller.name`) next to a product's price; marketplace sellers are named by business name.
- Listing rows with `detail` "basic" have no price: page with `offset` instead of guessing.
- No personal names: reviewer names and towns are never returned; a seller's representatives, phone numbers, e-mails and street addresses are never returned.
- Use: keep any use descriptive - looking up products, prices, delivery terms, reviews and sellers for a shopping decision.
- Links and content: refer to products by name and id; do not republish the site's photos or product copy, and do not use the answers to copy or rebuild OTTO's catalogue.
- Terms: Scavio does not store OTTO data: each call fetches the public page at the moment the request asks for it and returns what it shows as JSON, with no response cache. OTTO's terms of use license its site for private use; read the current terms for your use case and get your own advice. This is not legal advice.
- Never fabricate prices, product ids, variation ids or seller ids. Only return what the API returned.

## Failure handling

- `400` means a missing or invalid parameter, and it is not charged: a missing `query`; none of the inputs an endpoint requires (`rule` or `category`, `deal` or `reduced`, `product_id` or `url`, `seller_id` or `variation_id`); a `sort` not listed; both `page` and `offset`; more than 10 facets in `filters`; a `page` past 200.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `404` means not found, and it is charged: a delisted product or an unknown seller.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=otto-de-api).
- `502` and `503` mean OTTO data was temporarily unavailable. They are not charged; a `503` carries `Retry-After`.
- Allow a client timeout of at least 120 seconds.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.121.0
npm install scavio@0.122.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: res } = await scavio.otto.search({ query: "kaffeevollautomat", brand: "de-longhi" });
const { data: facets } = await scavio.otto.filters({ query: "fernseher" });
const { data: product } = await scavio.otto.product({ product_id: "2094820830" });
const { data: reviews } = await scavio.otto.reviews({ product_id: "C1701057556", sort: "newest" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.otto.search(...)`, `filters`, `category`, `categories`, `deals`, `product`, `reviews`, `suggestions` and `seller`, with the same parameter names as keyword arguments.

## MCP

The Scavio MCP server exposes all 9 endpoints as tools: `search_otto`, `get_otto_filters`, `get_otto_category`, `get_otto_categories`, `get_otto_deals`, `get_otto_product`, `get_otto_reviews`, `get_otto_suggestions` and `get_otto_seller`. OTTO is opt-in: add `otto` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.123.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,otto"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/otto-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=otto-de-api), [filters](https://scavio.dev/docs/otto-filters?utm_source=agent-skills&utm_medium=skill&utm_campaign=otto-de-api), [category](https://scavio.dev/docs/otto-category?utm_source=agent-skills&utm_medium=skill&utm_campaign=otto-de-api), [categories](https://scavio.dev/docs/otto-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=otto-de-api), [deals](https://scavio.dev/docs/otto-deals?utm_source=agent-skills&utm_medium=skill&utm_campaign=otto-de-api), [product](https://scavio.dev/docs/otto-product?utm_source=agent-skills&utm_medium=skill&utm_campaign=otto-de-api), [reviews](https://scavio.dev/docs/otto-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=otto-de-api), [suggestions](https://scavio.dev/docs/otto-suggestions?utm_source=agent-skills&utm_medium=skill&utm_campaign=otto-de-api), [seller](https://scavio.dev/docs/otto-seller?utm_source=agent-skills&utm_medium=skill&utm_campaign=otto-de-api). Platform page: [scavio.dev/otto-api](https://scavio.dev/otto-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=otto-de-api).
