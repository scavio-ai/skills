---
name: wallapop-api
description: Wallapop API for Wallapop (wallapop.com, the second-hand marketplace of Spain, Italy and Portugal; EUR, text in the language of each site as Wallapop gives it) - second-hand listings with the asking price as shown by Wallapop, condition, brand, model, every attribute the listing gives (size, colour, storage; year, km, engine and gearbox on cars), categories, photos, city and postal code, the reserved and sold flags, views and favourites as shown, and Wallapop's own delivery options with their cost and delivery days (on 2026-12-12 the search "iphone 13" within 30 km of Sevilla, newest first, opened on an iPhone 13 Pro Max 512GB at 350 EUR; an iPhone 13 128 GB "Como nuevo" in Sevilla asked 350 EUR, with delivery to a carrier office at 2.59 EUR or to the door at 3.75 EUR in 3 to 7 days). Search by keyword, category and subcategory, around a main city or a latitude and longitude with a distance in km, in Wallapop's sorts (relevance, newest, closest, price low or high), with a price band, condition, shippable-only and a posted-within filter, 40 listings a page with a next_page cursor; one listing in full by slug, id or link; Wallapop's category tree with the ids to search by; a seller's listings and a seller's reviews (rating, comment, date, buy or sell, shipped) by user id. 5 endpoints, 1 credit each; usually 1 to 8 s, allow 60 s. Sellers come back as a Wallapop user id with the site's own top-profile and professional flags (a professional seller keeps the shop name Wallapop shows), reviewers never, and phone numbers and emails typed into listings and reviews are replaced. No total counts, seller profiles, saved searches, chat or sold prices.
version: 1.0.0
tags: wallapop, wallapop-api, wallapop-search, wallapop-listings, wallapop-items, wallapop-sellers, wallapop-reviews, wallapop-categories, wallapop-spain, wallapop-italy, wallapop-portugal, wallapop-es, wallapop-it, wallapop-pt, segunda-mano, second-hand, used-goods, usato, usados, classifieds, classifieds-api, marketplace, second-hand-marketplace, spain, espana, italy, italia, portugal, used-cars, coches-segunda-mano, asking-price, seller-reviews, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/wallapop-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=wallapop-api

---

# Wallapop API - Spain, Italy, Portugal Second-Hand Listings, Items, Sellers

Read Wallapop, the second-hand marketplace of Spain, Italy and Portugal. Search listings by keyword, category and place, read one listing in full, list Wallapop's category tree, and read a seller's listings and a seller's reviews. All 5 endpoints return structured JSON and cost 1 credit each.

**Three markets, one currency.** `country` is `es` (Spain, the default), `it` (Italy) or `pt` (Portugal). Prices are in EUR everywhere. Titles, descriptions, categories, conditions and attributes come in the language of that Wallapop site exactly as Wallapop writes them ("Como nuevo", "Capacidad de almacenamiento", "Biciclette", "Carros"). Quote those values as returned; translate them for the user only in your own words around the data, never inside it. No other Wallapop market exists.

**The job this skill is for: what is listed on Wallapop now, where, and what it asks.** Search rows carry `price` (the asking price as shown by Wallapop), `title`, `description`, `categories`, `images`, `reserved`, `shipping`, `location` (city, region, province, postal code), `created_at`, `modified_at` and `seller`. The item adds condition, brand, model, every attribute, the sold and expired flags, views and favourites as shown, and Wallapop's own delivery options with their cost and delivery days.

**Privacy is built in.** A seller comes back as a Wallapop user id with the site's own `is_top_profile` and `is_professional` flags only. A professional seller keeps the shop name Wallapop shows (`business_name`, on the item). A seller's name, picture, profile link, join date and location are never returned, and neither is any reviewer. No map point of a listing or a seller is returned: places stop at the city and postal code. Phone numbers and email addresses typed into titles, descriptions and review comments are replaced with `[phone removed]` and `[email removed]`.

Seven limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty page are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Usually 1 to 8 s. Allow a client timeout of 60 s on every call.
- **Prices as shown.** `price` is the asking price the listing shows, in EUR. Sellers type it themselves, so a `price_desc` sort can open on placeholder prices (a 999,999,999 EUR stand was seen on 2026-12-12). Savings are never computed, and nothing says what an item sold for.
- **40 listings a page, no total.** Search and seller_items page with `next_page`, sent back unchanged. A page can hold fewer than 40 while `has_more` is still true; a page with no listings ends the results. Wallapop gives no total count. A search `next_page` expires after about a day.
- **Place.** Search is always centred somewhere: the `city` or `latitude` / `longitude` sent, otherwise the market's default centre (Madrid on `es`, Roma on `it`, Lisboa on `pt`), and `notes` says so. `closest` sorts by distance from that centre.
- **Other markets mix in.** Without `distance_km`, Wallapop mixes listings from its other markets into results (an Italian search can show Spanish listings, and the title may come in the site's language). `location.country_code` is the listing's own country. Send `distance_km` to keep a search local.
- **A filter Wallapop does not apply is never passed on.** If Wallapop answers a search without applying the category, subcategory, shippable-only or the price band, the call is tried once more and then answers an uncharged `502`.

Not available: seller profiles (names, ratings totals, join dates), saved searches, chat, place lookup beyond the built-in main cities (send `latitude` and `longitude` for anywhere else), Wallapop's filter lists, total counts, sold prices and price history.

See also: `subito-it-api` for Subito in Italy, `olx-api` for the OLX Europe classifieds sites (including OLX Portugal), `vinted-api` for second-hand fashion, `marktplaats-api` for the Netherlands and Belgium, and `ebay-product-data` for eBay listings. Compare prices only within one currency, each with its date.

## When to trigger

Use this skill when the user asks to:
- Search Wallapop by keyword (iphone 13, bicicleta, sofá, divano) in Spain, Italy or Portugal, around a city or a point, within a distance
- List a Wallapop category or subcategory (Coches, Bicicletas, Moda y accesorios) newest first, closest first or by price
- Narrow a list by price band, condition (new, as good as new, good, fair, has given it all), shippable-only or listings updated today, this week or this month
- Read one Wallapop listing in full by link, slug or id: description, condition, brand, model, attributes, photos, city, views, favourites, reserved and sold flags, and the delivery Wallapop offers
- List the other listings a seller has on Wallapop, or read the reviews a seller has received
- Read Wallapop's category tree in Spanish, Italian or Portuguese with the ids to search by

Do not use it to contact sellers, find who a seller is, gather phone numbers or emails, post or answer listings, make offers or buy anything. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=wallapop-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=wallapop-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Wallapop call costs 1 credit, so 50 credits cover 50 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Allow 60 s on every endpoint.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/wallapop/search` | Listings for the words, category and place asked: 40 a page with price, title, description, categories, photos, reserved flag, shipping flags, city and postal code, dates and seller id, plus `next_page` for the following 40 | 1 |
| `POST /api/v1/wallapop/item` | One listing by slug, id or link: everything a search row has, plus condition, brand, model, every attribute, sold / expired / on-hold flags, views and favourites as shown, Wallapop's delivery options with cost and delivery days, and the seller's flags | 1 |
| `POST /api/v1/wallapop/categories` | Wallapop's category tree for a market in its language: 17 top categories and 333 nodes in all, each with the `category_id` and `subcategory_id` to send to search | 1 |
| `POST /api/v1/wallapop/seller_items` | A seller's listings by user id: 40 a page with price, condition, attributes, photos and shipping flags, plus `next_page` | 1 |
| `POST /api/v1/wallapop/seller_reviews` | A seller's reviews by user id, newest first, 40 a page: rating, Wallapop's 0 to 100 score, comment, date, buy or sell, shipped, and the item where Wallapop names it | 1 |

## Workflow

1. **Pick the market.** `country` `es`, `it` or `pt`; keep the same `country` for every call that follows from one answer.
2. **Settle the category (optional).** Call `/categories` and send a node's `category_id` (and `subcategory_id` for a deeper node) to search. The ids are the same on all three markets; only the names change. A listing can carry a `category_id` the tree does not list (phones came back under `24200` "Tecnología y electrónica" on 2026-12-12); filter with ids from the tree.
3. **Settle the place.** `city` is one of the market's main cities (province or district capitals and the largest cities: Madrid, Barcelona, Sevilla, Valencia; Milano, Roma, Torino; Lisboa, Porto, Braga and the like). Anywhere else, send `latitude` and `longitude`. Add `distance_km` to keep results within that distance.
4. **Search and page.** `/search` with `query` and/or `category_id`, the place, a `sort` and the filters. While `has_more` is true, send `next_page` back unchanged with the same `country` and nothing else.
5. **Read one listing.** `/item` with the row's `slug` and the same `country`, or its `url`. Quote `price`, `condition`, `attributes`, `location`, `reserved` / `sold`, `views` / `favorites` and `shipping`.
6. **A seller.** `seller.user_id` from a row or an item goes to `/seller_items` (what else they list) and `/seller_reviews` (how their deals were rated). Neither says who the seller is.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | The words typed into Wallapop's search box, up to 100 characters, e.g. `iphone 13`. Send `query`, `category_id` or both |
| `country` | `es` (default), `it` or `pt` |
| `category_id` | `category_id` of a node of `/categories`, e.g. `100` (cars), `17000` (bikes) |
| `subcategory_id` | `subcategory_id` of a deeper node of `/categories`, e.g. `10108`. Needs its `category_id` |
| `city` | A main city of the market, e.g. `Sevilla`, `Milano`, `Porto`. Or send `latitude` and `longitude`, never both |
| `latitude`, `longitude` | The centre of the search, sent together |
| `distance_km` | 1-500: only listings within this many km of the city or point. Needs a place |
| `min_price`, `max_price` | A price band in EUR |
| `condition` | One or more of `new`, `as_good_as_new`, `good`, `fair`, `has_given_it_all` (a list or comma-separated) |
| `shippable_only` | `true`: only listings that can be shipped |
| `posted_within` | `today`, `last_7_days` or `last_30_days`. Wallapop's own date filter, which goes by a listing's last update (`modified_at`) |
| `sort` | `relevance` (default), `newest`, `closest`, `price_asc` or `price_desc` |
| `next_page` | `next_page` of the previous answer, unchanged: the next 40 listings. Send it with `country` only |

### Item (`/item`)

| Parameter | Description |
|---|---|
| `slug` | `items[].slug` of search or seller_items, e.g. `iphone-13-verde-como-nuevo---funda-de-regalo-1333868098`. Send one of `slug`, `id` or `url` |
| `id` | Or `items[].id`, e.g. `pzpkv3wd25j3`. Without `country`, the listing's own market is used |
| `url` | Or an item link of the form `https://es.wallapop.com/item/<slug>` (also `it.` and `pt.`); the link's site sets the market |
| `country` | `es` (default for a slug), `it` or `pt`. Must match the link's site when both are sent |

### Categories (`/categories`)

| Parameter | Description |
|---|---|
| `country` | `es` (default), `it` or `pt`: the language of the names |

### Seller items (`/seller_items`)

| Parameter | Description |
|---|---|
| `user_id` | `items[].seller.user_id` of search or `seller.user_id` of item, e.g. `xzo88yg4ll69` |
| `country` | `es` (default), `it` or `pt` |
| `next_page` | `next_page` of the previous seller_items answer, unchanged. There is no `page` here |

### Seller reviews (`/seller_reviews`)

| Parameter | Description |
|---|---|
| `user_id` | `items[].seller.user_id` of search or `seller.user_id` of item, e.g. `qzm437l2eyzv` |
| `country` | `es` (default), `it` or `pt` |
| `page` | Page number, 1-100 (default 1); 40 reviews a page. There is no `next_page` here |

Send ids as strings, prices, `distance_km`, `latitude`, `longitude` and `page` as numbers, flags as `true` or `false`.

## Examples

All captured on 2026-12-12 in Spain unless noted.

### Search

`/search` with `{"query": "iphone 13", "city": "Sevilla", "distance_km": 30, "sort": "newest"}`: `city` "Sevilla", `latitude` 37.3891, `longitude` -5.9845 (the city's centre), `count` 17, `has_more` true, with a `next_page`. The first row, abridged, as shown by Wallapop:

```json
{
  "id": "qjwrmvvgrg6o",
  "slug": "iphone-13-pro-max-512gb-1333913053",
  "title": "iPhone 13 Pro Max 512GB",
  "description": "Vendo Iphone 13 Pro Max en perfecto estado funciona como nuevo tiene 512gb y batería 75\nNo es negociable",
  "price": 350,
  "currency": "EUR",
  "category_id": "24200",
  "categories": [
    { "id": "24200", "name": "Tecnología y electrónica" },
    { "id": "24201", "name": "Telefonía: móviles y smartwatches" },
    { "id": "9447", "name": "Smartphones" }
  ],
  "reserved": false,
  "shipping": { "shippable": true, "seller_ships": true },
  "location": { "city": "Sevilla", "region": "Andalucía", "province": "Sevilla", "postal_code": "41006", "country_code": "ES" },
  "promoted": null,
  "is_refurbished": false,
  "has_warranty": false,
  "created_at": "2026-12-12T13:51:09.744Z",
  "modified_at": "2026-12-12T13:51:30.863Z",
  "seller": { "user_id": "nz0mdmmxnejo", "is_top_profile": false }
}
```

Report it as "iPhone 13 Pro Max 512GB, 350 EUR as shown by Wallapop, Sevilla (41006), listed on December 12, 2026, can be shipped". The seller is "a seller on Wallapop", nothing more. `promoted` names the promotion Wallapop shows on a listing it features (`zone`, `city`, `country`); such listings sit in the results as on the site.

The same day, in Italy, `{"country": "it", "query": "divano", "city": "Milano"}` (no `distance_km`) answered 40 rows from Milano, Torino, Roma and towns across Italy, the first a dog sofa bed at 80.99 EUR in Milano. In Portugal, `{"country": "pt", "query": "iphone", "city": "Braga", "distance_km": 50}` stayed within 50 km of Braga (Braga, Guimarães, Porto, Viana do Castelo).

### Item

`/item` with `{"slug": "iphone-13-verde-como-nuevo---funda-de-regalo-1333868098"}`. Abridged, as shown by Wallapop:

```json
{
  "requested": "iphone-13-verde-como-nuevo---funda-de-regalo-1333868098",
  "id": "pzpkv3wd25j3",
  "title": "iPhone 13 Verde como nuevo + funda de regalo",
  "type": "consumerGoods",
  "price": 350,
  "financed_price": null,
  "retail_price": null,
  "condition": { "code": "as_good_as_new", "name": "Como nuevo" },
  "brand": "Apple",
  "model": "iPhone 13",
  "color": "Verde",
  "characteristics": "Como nuevo · Apple · iPhone 13 · 128 GB · Verde",
  "attributes": [
    { "key": "storage_capacity", "name": "Capacidad de almacenamiento", "value": "128 GB", "code": "128gb" },
    { "key": "condition", "name": "Estado", "value": "Como nuevo", "code": "as_good_as_new" }
  ],
  "reserved": false,
  "sold": false,
  "expired": false,
  "on_hold": false,
  "views": 1,
  "favorites": 0,
  "location": { "city": "Sevilla", "postal_code": "41003", "country_code": "ES" },
  "modified_at": "2026-12-12T11:49:50.000Z",
  "shipping": {
    "shippable": true,
    "seller_ships": true,
    "options": [
      { "carrier": "correos", "method": "CARRIER_OFFICE", "cost": 2.59, "currency": "EUR", "discounted_cost": null },
      { "carrier": "correos", "method": "BUYER_ADDRESS", "cost": 3.75, "currency": "EUR", "discounted_cost": null }
    ],
    "delivery_days": { "from": 3, "to": 7 },
    "buy_online": true,
    "offers_accepted": true
  },
  "availability": "InStock",
  "item_condition": "UsedCondition",
  "seller": { "user_id": "qzm437l2eyzv", "is_professional": false, "is_top_profile": false, "business_name": null }
}
```

Report it as "iPhone 13 128 GB, green, 'Como nuevo', 350 EUR as shown by Wallapop, Sevilla (41003); Wallapop shows delivery to a carrier office for 2.59 EUR or to the door for 3.75 EUR in 3 to 7 days, buying through Wallapop and offers accepted; 1 view and 0 favourites as shown". `financed_price` is the instalment price Wallapop shows on some listings (cars mostly); `retail_price` the new-item price where the listing shows one.

A listing that was removed, or sold and taken down, is a charged `404`.

### Categories

`/categories` with `{}`: `count` 333, 17 top categories: Coches (`100`), Motos (`14000`), Motor y accesorios (`12800`), Moda y accesorios (`12465`), Inmobiliaria (`200`), Deporte y ocio (`12579`), Bicicletas (`17000`), Hogar y jardín (`12467`), Electrodomésticos (`13100`), Cine, libros y música (`12463`), Niños y bebés (`12461`), Coleccionismo (`18000`), Construcción y reformas (`19000`), Industria y agricultura (`20000`), Empleo (`21000`), Servicios (`13200`), Otros (`12485`). A deeper node, abridged:

```json
{
  "id": "17000",
  "name": "Bicicletas",
  "category_id": "17000",
  "subcategory_id": null,
  "children": [
    {
      "id": "10055",
      "name": "Accesorios para bicicletas",
      "category_id": "17000",
      "subcategory_id": "10055",
      "children": [
        { "id": "10210", "name": "Luces", "category_id": "17000", "subcategory_id": "10210" }
      ]
    }
  ]
}
```

With `{"country": "it"}` the same ids come back as Auto, Moto, Biciclette; with `{"country": "pt"}` as Carros, Moto, Bicicletas.

### Seller items

`/seller_items` with `{"user_id": "xzo88yg4ll69"}`: `count` 40, `has_more` true, with a `next_page`. The first listing, abridged, as shown by Wallapop:

```json
{
  "id": "qzmm2ge2xlzv",
  "slug": "audi-a1-1-6-tdi-90cv-s-tronic-attraction-1329840980",
  "title": "Audi A1 1.6 TDI 90cv S tronic Attraction",
  "price": 10900,
  "currency": "EUR",
  "category_id": "100",
  "condition": null,
  "attributes": [
    { "key": "year", "name": "Año", "value": "2013", "code": "2013" },
    { "key": "km", "name": "Km", "value": "116000 km", "code": "116000" },
    { "key": "engine", "name": "Motor", "value": "Diésel", "code": "gasoil" },
    { "key": "gear_box", "name": "Cambio", "value": "Automático", "code": "automatic" },
    { "key": "eco_label", "name": "Distintivo ambiental", "value": "Etiqueta B", "code": "b" }
  ],
  "shipping": { "shippable": false, "seller_ships": false },
  "promoted": "city",
  "is_refurbished": false,
  "has_warranty": false
}
```

Report it as "Audi A1 1.6 TDI (2013, 116,000 km, diesel, automatic), 10,900 EUR as shown by Wallapop". Send `next_page` back with the same `user_id` for the next 40.

### Seller reviews

`/seller_reviews` with `{"user_id": "qzm437l2eyzv"}` (the seller of the iPhone above): `count` 4, `has_more` false. Two of them, as shown by Wallapop:

```json
[
  {
    "id": "0c468bd2-814c-0018-546a-cdb3461cb638",
    "rating": 5,
    "score": 100,
    "comment": "Muy buena comunicación, todo perfecto.",
    "date": "2025-08-13T17:49:56.000Z",
    "published": "Hace 1 año",
    "type": "buy",
    "shipped": false,
    "item": { "id": null, "title": null, "slug": null, "url": null, "category_id": "12579" }
  },
  {
    "id": "6649254a-b7ce-60b1-8552-2c7dd1ae5844",
    "rating": 2,
    "score": 40,
    "comment": null,
    "date": "2024-02-08T23:37:00.000Z",
    "published": "Hace 2 años",
    "type": "sell",
    "shipped": false,
    "item": { "id": "8z8kggwo0dz3", "title": "Móvil TCL 40 R5G SIN ESTRENAR", "slug": "movil-tcl-40-r5g-sin-estrenar-980521722", "url": "https://es.wallapop.com/item/movil-tcl-40-r5g-sin-estrenar-980521722", "category_id": "16000" }
  }
]
```

Summarise it as "4 reviews on Wallapop, ratings 5, 5, 4 and 2, the latest in October 2026". `type` is Wallapop's own label for the deal; `published` is Wallapop's relative wording in the site's language. Who wrote a review is never returned.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def wallapop(endpoint, body):
    # Usually 1 to 8 s
    r = requests.post(f"{BASE}/api/v1/wallapop/{endpoint}", headers=HEADERS, json=body, timeout=60)
    r.raise_for_status()
    return r.json()

# 1. Listings near Sevilla, newest first, and the next page (1 credit each)
res = wallapop("search", {"query": "iphone 13", "city": "Sevilla", "distance_km": 30, "sort": "newest"})["data"]
for i in res["items"]:
    print(i["id"], i["title"], i["price"], i["location"]["city"], i["shipping"]["shippable"])
if res["has_more"]:
    more = wallapop("search", {"next_page": res["next_page"]})["data"]
    print(more["count"])

# 2. One listing in full (1 credit)
item = wallapop("item", {"slug": res["items"][0]["slug"]})["data"]
print(item["title"], item["price"], item["condition"], item["views"], item["favorites"])
print([(o["method"], o["cost"]) for o in item["shipping"]["options"]], item["shipping"]["delivery_days"])

# 3. The seller's other listings and reviews (1 credit each)
uid = item["seller"]["user_id"]
listed = wallapop("seller_items", {"user_id": uid})["data"]
reviews = wallapop("seller_reviews", {"user_id": uid})["data"]
print(listed["count"], [r["rating"] for r in reviews["reviews"]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `site` ("Wallapop"), `country`, `language` (`es`, `it` or `pt`), `currency` ("EUR") and `notes` that restate the limits.

- **search** - `query`, `category_id`, `subcategory_id`, `city`, `latitude`, `longitude` (the search centre), `distance_km`, `min_price`, `max_price`, `condition`, `shippable_only`, `posted_within`, `sort`, `page_size`, `count`, `has_more`, `next_page`, `items` [row].
- **row** - `id`, `slug`, `url`, `title`, `description`, `price`, `currency`, `category_id`, `categories` [{`id`, `name`}], `images`, `reserved`, `shipping` {`shippable`, `seller_ships`}, `location` {`city`, `region`, `province`, `postal_code`, `country_code`}, `promoted`, `is_refurbished`, `has_warranty`, `created_at`, `modified_at`, `seller` {`user_id`, `is_top_profile`}.
- **item** - `requested`, `id`, `slug`, `url`, `title`, `description`, `type`, `price`, `financed_price`, `retail_price`, `condition` {`code`, `name`}, `brand`, `model`, `color`, `size`, `characteristics`, `attributes` [{`key`, `name`, `value`, `code`}], `category_id`, `categories`, `images`, `reserved`, `sold`, `expired`, `on_hold`, `promoted`, `is_refurbished`, `views`, `favorites`, `location` {`city`, `postal_code`, `country_code`}, `modified_at`, `shipping` {`shippable`, `seller_ships`, `options` [{`carrier`, `method`, `cost`, `currency`, `discounted_cost`}], `delivery_days` {`from`, `to`}, `buy_online`, `offers_accepted`, `installment_methods`}, `availability`, `item_condition`, `seller` {`user_id`, `is_professional`, `is_top_profile`, `business_name`}.
- **categories** - `count`, `categories` [{`id`, `name`, `category_id`, `subcategory_id`, `children` [same shape]}].
- **seller_items** - `user_id`, `page_size`, `count`, `has_more`, `next_page`, `items` [{`id`, `slug`, `url`, `title`, `description`, `price`, `currency`, `category_id`, `condition` {`code`, `name`}, `attributes`, `images`, `shipping` {`shippable`, `seller_ships`}, `promoted`, `is_refurbished`, `has_warranty`}].
- **seller_reviews** - `user_id`, `page`, `page_size`, `count`, `has_more`, `reviews` [{`id`, `rating`, `score`, `comment`, `date`, `published`, `type`, `shipped`, `item` {`id`, `title`, `slug`, `url`, `category_id`}}].

Prices are numbers in EUR. Dates are UTC. `method` on a delivery option is Wallapop's own word (`CARRIER_OFFICE`, `BUYER_ADDRESS`). `availability` and `item_condition` are the page's own product words. `condition` is `null` where the listing gives none (cars, for example).

## Guardrails

- Name the site on first mention as "Wallapop (Spain)", "Wallapop (Italy)" or "Wallapop (Portugal)" and give every price in EUR "as shown by Wallapop" at the `fetched_at` time. Never call this an official Wallapop API: Scavio is not affiliated with or endorsed by Wallapop.
- Prices: `price` is an asking price. Never call it a sold price, a market value or a fair price, and never compute a saving. Treat obvious placeholder prices as what they are rather than averaging them in.
- Sellers: say "a seller on Wallapop", or name the shop only where `business_name` is set on a professional seller. Never try to find out who a seller is, never ask for or guess contact details, and never put `[phone removed]` or `[email removed]` back together from other text. Reviews are about a seller's deals; never present them as anything about a named person.
- Places: give the place at the level the answer gives it (city, postal code, region). Do not look for a street or an exact position.
- Use: keep every use descriptive - answering the user's own question about what is listed, where and at what asking price, at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for new listings. Scavio does not store Wallapop data: each call fetches the public data at the moment the request asks for it, with no response cache. Wallapop's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to listings by title and id; do not link to Wallapop pages, and do not republish photos or listing text at length.
- Read-only: this skill never signs in, never contacts a seller, never makes an offer, never posts a listing and never pays or ships anything.
- Never fabricate prices, ids, attributes, places, dates, ratings or delivery costs. Only return what the API returned.

## Failure handling

- `404` means not found, and it is charged: a listing that was removed, or sold and taken down (or a slug, id or link Wallapop never had), a seller user id Wallapop does not have, or a search `next_page` that has expired (run the search again). Take ids and slugs from a previous answer rather than guessing them.
- An empty page is charged too: no listings for the search, or no more listings for a seller. `notes` says so.
- `502` means the data could not be read right now, or Wallapop did not apply a filter that was asked for (category, subcategory, shippable-only, the price band). It is not charged. Try once more after a few seconds, then tell the user.
- `503` means requests are busy right now. It is not charged. Wait for `Retry-After` (5 seconds) and try once more.
- `400` means a missing or invalid parameter, and it is not charged: on search, neither `query` nor `category_id`; a `query` over 100 characters; a `category_id` or `subcategory_id` that is not 1 to 6 digits, or a `subcategory_id` without its `category_id`; a `city` that is not one of the market's main cities (send `latitude` and `longitude` instead); `city` together with `latitude` / `longitude`, or only one of them; a `distance_km` outside 1-500 or without a place; `min_price` above `max_price`; a `condition`, `posted_within` or `sort` outside its list; a flag that is not `true` or `false`; a `next_page` that is not one from a previous answer, or sent with other search fields. On item, none or more than one of `slug`, `id` and `url`, a malformed slug or id, a link that is not a Wallapop item link, or a link on another site than `country`. On seller_items and seller_reviews, a missing or malformed `user_id`; `page` on seller_items, `next_page` on seller_reviews, or a `page` outside 1-100. Anywhere, a `country` outside `es`, `it` and `pt`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=wallapop-api).
- Allow a client timeout of 60 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.126.0
npm install scavio@0.126.0
```

```js
import { Scavio } from "scavio";

const scavio = new Scavio(); // reads SCAVIO_API_KEY
const { data: tree } = await scavio.wallapop.categories({ country: "es" });
const { data: res } = await scavio.wallapop.search({ query: "iphone 13", city: "Sevilla", distance_km: 30, sort: "newest" });
const { data: item } = await scavio.wallapop.item({ slug: "iphone-13-verde-como-nuevo---funda-de-regalo-1333868098" });
const { data: listed } = await scavio.wallapop.sellerItems({ user_id: "qzm437l2eyzv" });
const { data: reviews } = await scavio.wallapop.sellerReviews({ user_id: "qzm437l2eyzv" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.wallapop.search(...)`, `item`, `categories`, `seller_items` and `seller_reviews`, with the same parameter names as keyword arguments: `client.wallapop.search(query="iphone 13", city="Sevilla", distance_km=30)`, `client.wallapop.seller_reviews(user_id="qzm437l2eyzv")`. Allow 60 s on every call.

## MCP

The Scavio MCP server exposes all 5 endpoints as tools: `search_wallapop`, `get_wallapop_item`, `get_wallapop_categories`, `get_wallapop_seller_items` and `get_wallapop_seller_reviews`. Wallapop is opt-in: add `wallapop` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,wallapop"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/wallapop-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=wallapop-api), [item](https://scavio.dev/docs/wallapop-item?utm_source=agent-skills&utm_medium=skill&utm_campaign=wallapop-api), [categories](https://scavio.dev/docs/wallapop-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=wallapop-api), [seller items](https://scavio.dev/docs/wallapop-seller-items?utm_source=agent-skills&utm_medium=skill&utm_campaign=wallapop-api), [seller reviews](https://scavio.dev/docs/wallapop-seller-reviews?utm_source=agent-skills&utm_medium=skill&utm_campaign=wallapop-api). Platform page: [scavio.dev/wallapop-api](https://scavio.dev/wallapop-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=wallapop-api).
