---
name: subito-it-api
description: Subito.it API for Subito (subito.it, Italy's largest classifieds site for goods, cars, homes and rentals, and jobs; Italy only, EUR, values in Italian as Subito gives them) - ads with the asking price as shown by Subito, ad type, category, condition, place down to the town, date, photos and every attribute Subito lists (make, model, year, mileage and power on cars; rooms, size, floor and energy class on homes; the stated pay on job ads), plus Subito's own shipping options and costs and the payment-on-Subito flag on one ad (on 2026-12-12 the search "golf" in Auto in the province of Milano, sorted by price, held 470 ads, the first a 2008 Volkswagen Golf 1.6 at 900 EUR from a business seller; a three-room flat for rent in Milano asked 1,950 EUR a month; "iphone 13" across Italy held 9,090 ads). Search by keyword, category or group, ad type (for sale, wanted, free, rent, holiday rent) and place (all of Italy, a region, a province, a town), in Subito's sorts (newest, relevance, price, and year, mileage, power or length on cars), with shippable-only, urgent-only, title-only and a price band, 30 ads a page; one ad in full by id or link; Subito's 43 categories with the ad type each is listed under; and a business's shop with its ads, category filter, two sorts and opening hours. 4 endpoints, 1 credit each; usually 2 to 8 s, allow 60 s. Private sellers come back as a Subito user id only, never a name or contact details, and phone numbers and emails typed into ads are replaced. No radius search, category-specific filters, seller ratings, user profiles, promoted showcase ads or other countries.
version: 1.0.0
tags: subito, subito-it, subito-api, subito-it-api, subito-annunci, subito-annunci-api, subito-search, subito-ads, subito-listings, subito-shops, subito-negozi, subito-auto, subito-immobili, subito-lavoro, annunci, annunci-api, annunci-gratuiti, negozi-e-aziende, tuttosubito, italy, italia, italian-classifieds, classifieds, classifieds-api, classified-ads, second-hand, usato, used-goods, used-cars, auto-usate, motori, real-estate, immobili, rentals, affitto, case-vacanza, jobs, offerte-lavoro, marketplace, asking-price, eur, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 60
    throttle: 1
    homepage: https://scavio.dev/subito-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=subito-it-api

---

# Subito.it API - Italy Classifieds (Annunci) Search, Ads, Categories, Shops

Read Subito (subito.it), Italy's largest classifieds site: goods, cars, homes and rentals, and jobs. Search ads by keyword, category, ad type and place, read one ad in full, list Subito's categories, and read a business's shop on Subito with its ads. All 4 endpoints return structured JSON and cost 1 credit each.

**Italy only.** Prices are in EUR. Titles, categories, conditions, attributes and places come in Italian exactly as Subito writes them ("In vendita", "Usato", "Carburante", "Superficie"). Quote those values as returned; translate them for the user only in your own words around the data, never inside it. No other country is offered.

**The job this skill is for: what is on Subito now and what it asks.** Search rows and the ad carry `price` (the asking price as shown by Subito), `price_text` (the site's own wording), `ad_type`, `category`, `condition`, `location` (region, province, town), `date`, `images`, `attributes`, `shipping` and `advertiser`. The ad adds the description, Subito's own delivery offers with their costs, and whether the page offers payment on Subito.

**Privacy is built in.** A private seller comes back as a Subito user id and `is_business: false` only: never a name, phone number, email, picture or profile. A business keeps its business name and shop id only. Phone numbers and email addresses typed into titles, descriptions and attributes are replaced with `[phone removed]` and `[email removed]`.

Seven limits shape every answer, so say them plainly:
- **1 credit per call.** Every endpoint costs 1 credit. `credits_used` in the response is the truth. A not-found (`404`) and an empty page are charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Speed.** Usually 2 to 8 s. Allow a client timeout of 60 s on every call.
- **Prices as shown.** `price` is the asking price the ad shows, in EUR, `null` where the ad shows none. On job ads it is the pay the ad states. Savings are never computed, and nothing says an item sold or for how much.
- **A filter Subito does not apply is never passed on.** A category, ad type or place Subito has no listing page for is a charged `404`. If Subito ignores `shippable_only`, `urgent_only` or the price band on a page, the call is tried once more and then answers an uncharged `502`. A sort Subito does not offer in that category is named in `notes`, and `sort` in the answer is the order Subito applied.
- **Filters that need a category.** `urgent_only`, `min_price` and `max_price` work inside a category only. The year, mileage, power and length sorts work on the `auto` category only.
- **30 ads a page, Subito's order.** `total` is Subito's count and `total_pages` its page count. The promoted ads Subito shows in a separate showcase block are not mixed in.
- **Removed ads.** An ad that was removed, sold or expired is a charged `404`, the same as an id Subito never had.

Not available: radius search, category-specific filters (car make and model, rooms, size and the like: read them from `attributes` instead), seller ratings, user profiles, the promoted showcase ads, keyword search inside a shop, sold prices, price history and other countries.

See also: `olx-api` for the OLX Europe classifieds sites, `marktplaats-api` for Marktplaats in the Netherlands and 2dehands / 2ememain in Belgium, `vinted-api` for second-hand fashion, and `ebay-product-data` for eBay listings. Compare prices only within one currency, each with its date.

## When to trigger

Use this skill when the user asks to:
- Search Subito by keyword (iphone 13, divano, bicicletta elettrica) across Italy or in a region, province or town
- List a Subito category (Auto, Appartamenti, Offerte di lavoro, Console e Videogiochi) in a place, newest first or by price
- Find ads for rent or holiday rent, wanted ads or free items on Subito
- Narrow a list to ads that can be shipped, urgent ads, words in the title only, or a price band
- Read one Subito ad in full by link or id: description, every attribute, photos, place, date and the shipping it offers
- Read a business's shop on Subito (Negozi e Aziende): its ads, its categories and its opening hours

Do not use it to contact sellers, find who a private seller is, gather phone numbers or emails, post or answer ads, or buy anything. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=subito-it-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=subito-it-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Subito call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/subito/search` | Ads for the words, category, ad type and place asked: 30 a page with price, ad type, category, condition, place, date, photos, attributes, shipping and advertiser, plus Subito's total and page count | 1 |
| `POST /api/v1/subito/ad` | One ad by id or link: everything a search row has, plus the description, Subito's own delivery offers with their costs and delivery days, the payment-on-Subito flag and a business's shop link | 1 |
| `POST /api/v1/subito/categories` | Subito's category menu: 6 groups and their categories (43 in all), each with the slug to send to search and the ad type Subito lists it under | 1 |
| `POST /api/v1/subito/shop` | A business's shop on Subito: its business name, opening hours, ad count, its own category filter and its ads, 30 a page, newest first or by price | 1 |

## Workflow

1. **Settle the category.** Skip it to search all categories. Otherwise call `/categories` and send a category's `slug` (or a group's, e.g. `motori`) as `category`, with the `ad_type` the menu lists it under where that is not `for_sale` (`camere-posti-letto` is `rent`, `case-vacanza` is `holiday_rent`).
2. **Settle the place.** `region` is one of the 20 regions or `italia` (the default, the whole country). `province` and `town` are written as in Subito's own links: lowercase with hyphens (`milano`, `roma`, `monza-e-della-brianza`, `sesto-san-giovanni`). A province needs its region and a town needs its province.
3. **Search and page.** `/search` with `query` and the choices above, a `sort` and the filters. Raise `page` while `has_more` is true.
4. **Read one ad.** `/ad` with the row's `id` (or its `url`). Quote `price`, `price_text`, `condition`, `location`, `date`, the `attributes` the user cares about and `shipping` / `shipping_options`.
5. **A business seller.** When `advertiser.is_business` is true and `shop_id` is set, `/shop` with that `shop_id` lists the business's other ads. A private seller has no shop and nothing more to read.

## Parameters

### Search (`/search`)

| Parameter | Description |
|---|---|
| `query` | The words typed into Subito's search box, up to 100 characters, e.g. `iphone 13`. Leave it out to list a category or a place |
| `category` | A category or group `slug` as `/categories` lists it, e.g. `auto`, `appartamenti`, `telefonia`, `offerte-lavoro`, `motori`. Default: all categories |
| `ad_type` | `for_sale` (default), `wanted`, `free`, `rent` or `holiday_rent`. Default `rent` for `camere-posti-letto` and `holiday_rent` for `case-vacanza` |
| `region` | `italia` (default) or one of `abruzzo`, `basilicata`, `calabria`, `campania`, `emilia-romagna`, `friuli-venezia-giulia`, `lazio`, `liguria`, `lombardia`, `marche`, `molise`, `piemonte`, `puglia`, `sardegna`, `sicilia`, `toscana`, `trentino-alto-adige`, `umbria`, `valle-d-aosta`, `veneto` |
| `province` | A province of the region as Subito writes it in its links, e.g. `milano`. Needs `region` |
| `town` | A town of the province as Subito writes it in its links, e.g. `milano`. Needs `province` |
| `sort` | `newest`, `relevance`, `price_asc` or `price_desc`; on `auto` also `year_asc`, `year_desc`, `mileage_asc`, `mileage_desc`, `power_asc`, `power_desc`, `length_asc`, `length_desc`. Default: Subito's own order |
| `shippable_only` | `true`: only ads that can be shipped |
| `urgent_only` | `true`: only ads marked urgent. Inside a category only |
| `title_only` | `true`: match the words in ad titles only |
| `min_price`, `max_price` | A price band in whole euros. Inside a category only |
| `page` | Page number, 1-500 (default 1); 30 ads a page |

### Ad (`/ad`)

| Parameter | Description |
|---|---|
| `id` | `items[].id` of a search: the number at the end of an ad link, e.g. `665447464`. Send `id` or `url` |
| `url` | Or an ad link of the form `https://www.subito.it/<category>/<title>-<id>.htm` |

### Categories (`/categories`)

No parameters: send `{}`.

### Shop (`/shop`)

| Parameter | Description |
|---|---|
| `shop_id` | `advertiser.shop_id` of a search row or an ad, e.g. `7429`. Send `shop_id` or `url` |
| `url` | Or a shop link of the form `https://impresapiu.subito.it/shops/<id>-<name>`; its category, sort and page are read from it. Do not send those again in the request |
| `category_id` | `categories[].id` of a shop answer: only the shop's ads in that category |
| `sort` | `newest` (default) or `price_asc` |
| `page` | Page number, 1-200 (default 1); 30 ads a page |

There is no keyword search inside a shop: a `query` on `/shop` is refused with `400`. Use `/search` with words instead.

Send ids as strings, `page` and prices as numbers, flags as `true` or `false`.

## Examples

All captured on 2026-12-12.

### Search

`/search` with `{"query": "golf", "category": "auto", "region": "lombardia", "province": "milano", "sort": "price_asc"}`: `category_name` "Auto", `region_name` "Lombardia", `province_name` "Milano", `total` 470, `total_pages` 16, `has_more` true, `count` 30. The first two rows, abridged, as shown by Subito:

```json
[
  {
    "id": "671405912",
    "title": "Volkswagen Golf 1.6 5p. United BiFuel G",
    "price": 900,
    "price_text": "900 €",
    "currency": "EUR",
    "ad_type": { "key": "s", "name": "In vendita" },
    "category": { "id": "2", "name": "Auto", "slug": "auto", "parent_id": "1" },
    "condition": null,
    "date": "2026-12-10 13:40:09",
    "urgent": false,
    "location": { "region": "Lombardia", "province": "Milano", "province_code": "MI", "town": "Milano" },
    "attributes": [
      { "key": "fuel", "name": "Carburante", "value": "Benzina/Gpl" },
      { "key": "mileage_scalar", "name": "Km", "value": "161000 Km" },
      { "key": "power", "name": "Potenza", "value": "75 kW / 102 Cv" },
      { "key": "year", "name": "Anno di immatricolazione", "value": "2008" }
    ],
    "shipping": { "shippable": null, "tuttosubito": false, "method": null, "cost": null, "cost_text": null, "package_size": null, "carriers": [] },
    "advertiser": { "user_id": "112725771", "is_business": true, "business_name": "FLEETWAY S.R.L.", "shop_id": "56076" }
  },
  {
    "id": "660427571",
    "title": "Golf 4",
    "price": 990,
    "price_text": "990 €",
    "date": "2026-09-12 10:51:10",
    "location": { "region": "Lombardia", "province": "Milano", "province_code": "MI", "town": "Arluno" },
    "advertiser": { "user_id": "101857123", "is_business": false, "business_name": null, "shop_id": null }
  }
]
```

Report the first one as "Volkswagen Golf 1.6 5p. United BiFuel G (2008, 161,000 km), 900 EUR as shown by Subito, Milano, listed by a business on December 10, 2026". The second is from a private seller: say "a private seller", never anything more.

Cars carry the make, model and version in one attribute with its `parts` (`Marca`, `Modello`, `Versione`), next to fuel, gearbox, mileage, power, year and emission class. `snippet` on each row is the start of the ad's text, with phone numbers replaced.

Other searches the same day: `{"query": "iphone 13"}` across Italy held 9,090 ads; `{"category": "appartamenti", "ad_type": "rent", "region": "lombardia", "province": "milano", "town": "milano"}` held 2,513 flats for rent in Milano; `{"query": "nintendo switch", "category": "videogiochi", "min_price": 137, "max_price": 263, "sort": "price_desc"}` held 4,980 ads, the first ones at 260 EUR.

A category, ad type or place Subito has no listing page for is a charged `404`, e.g. the province `roma` in the region `lombardia`.

### Ad

`/ad` with `{"id": "665447464"}`, a flat for rent. Abridged, as shown by Subito:

```json
{
  "requested": "665447464",
  "id": "665447464",
  "title": "Trilocale a Milano",
  "price": 1950,
  "price_text": "1950 €",
  "ad_type": { "key": "u", "name": "In affitto" },
  "category": { "id": "7", "name": "Appartamenti", "slug": "appartamenti", "parent_id": "6" },
  "date": "2026-12-12 13:51:57",
  "location": { "region": "Lombardia", "province": "Milano", "province_code": "MI", "town": "Milano" },
  "attributes": [
    { "key": "room", "name": "Locali", "value": "3" },
    { "key": "size", "name": "Superficie", "value": "140 mq" },
    { "key": "floor", "name": "Piano", "value": "3" },
    { "key": "energy_class", "name": "Classe energetica", "value": "E" },
    { "key": "furnished", "name": "Arredato", "value": "Sì" }
  ],
  "advertiser": { "user_id": "1894384", "is_business": true, "business_name": "Radovix Immobiliare", "shop_id": "7429" },
  "shop_url": "https://impresapiu.subito.it/shops/7429-radovix-immobiliare",
  "availability": null,
  "payment_on_subito": false,
  "shipping_options": null
}
```

Report it as "Trilocale a Milano, 3 rooms, 140 m², for rent at 1,950 EUR a month as shown by Subito, listed by the agency Radovix Immobiliare on December 12, 2026".

An item that ships through Subito's own service (TuttoSubito), `{"id": "671625482"}`, an iPhone 13 128 GB from a private seller in Roma at 250 EUR. The shipping part, as shown by Subito:

```json
{
  "availability": "InStock",
  "payment_on_subito": true,
  "shipping": {
    "shippable": true,
    "tuttosubito": true,
    "method": "Spedizione con TuttoSubito",
    "cost": 0.99,
    "cost_text": "0,99 €",
    "package_size": "Piccolo - fino a 2kg",
    "carriers": ["poste_italiane", "ups", "inpost", "bartolini"]
  },
  "shipping_options": {
    "to_door": { "cost": 5.99, "cost_text": "5,99 €", "strikethrough_text": null, "previous_text": null, "starting_from": true, "delivery_days": { "min": 3, "max": 6 } },
    "to_pickup_point": { "cost": 0, "cost_text": "0,00 €", "strikethrough_text": "0,99 €", "previous_text": "2,39 €", "starting_from": true, "delivery_days": { "min": 2, "max": 6 } },
    "couriers": ["Poste Italiane", "UPS", "InPost", "BRT"]
  },
  "advertiser": { "user_id": "106898947", "is_business": false, "business_name": null, "shop_id": null }
}
```

Report the delivery as "Subito shows delivery to the door from 5.99 EUR in 3 to 6 days, and to a pickup point from 0.00 EUR (struck through 0.99 EUR) in 2 to 6 days". A phone number the seller typed into the description came back as `[phone removed]`.

An ad that was removed, sold or expired is a charged `404`.

### Categories

`/categories` with `{}`: `count` 43. The six groups are motori, immobili, lavoro e servizi, elettronica, per la casa e la persona, and sports e hobby. The start of the first, abridged:

```json
{
  "name": "motori",
  "slug": "motori",
  "ad_type": "for_sale",
  "children": [
    { "name": "Auto", "slug": "auto", "ad_type": "for_sale" },
    { "name": "Moto e Scooter", "slug": "moto-e-scooter", "ad_type": "for_sale" },
    { "name": "Caravan e Camper", "slug": "caravan-e-camper", "ad_type": "for_sale" }
  ]
}
```

Under immobili, "Camere/Posti letto" (`camere-posti-letto`) is listed under `rent` and "Case vacanza" (`case-vacanza`) under `holiday_rent`. Other ad types exist only where Subito offers them in a category: search answers a charged `404` when it does not.

### Shop

`/shop` with `{"shop_id": "7429"}`: `name` "Radovix Immobiliare", `total` 46, `has_more` true, `count` 30, `categories` [Ville singole e a schiera (29), Appartamenti (7), Uffici e Locali commerciali (8)], `opening_hours` ["Mo 08:30-12:30", "Mo 14:30-19:00", ..., "Sa 09:00-12:30"]. The first ad, as shown by Subito:

```json
{
  "id": "665447464",
  "title": "Trilocale a Milano",
  "price": 1950,
  "price_text": "1.950 €",
  "currency": "EUR",
  "category_id": "7",
  "specs": ["140 mq", "3 locali"],
  "date": "2026-12-12 13:51:57",
  "town": "Milano",
  "province_code": "MI",
  "photo_count": 30
}
```

`{"shop_id": "7429", "category_id": "7", "sort": "price_asc", "page": 2}`: `total` 34 flats, 4 on page 2. Open any of them with `/ad` for everything else.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def subito(endpoint, body):
    # Usually 2 to 8 s
    r = requests.post(f"{BASE}/api/v1/subito/{endpoint}", headers=HEADERS, json=body, timeout=60)
    r.raise_for_status()
    return r.json()

# 1. The categories, then cars in the province of Milano, cheapest first (1 credit each)
menu = subito("categories", {})["data"]
print([g["name"] for g in menu["categories"]])
res = subito("search", {"query": "golf", "category": "auto", "region": "lombardia", "province": "milano", "sort": "price_asc"})["data"]
print(res["total"], res["total_pages"])
for i in res["items"]:
    print(i["id"], i["title"], i["price"], i["location"]["town"], i["advertiser"]["is_business"])

# 2. One ad in full (1 credit)
ad = subito("ad", {"id": res["items"][0]["id"]})["data"]
print(ad["title"], ad["price_text"], ad["date"], [(a["name"], a["value"]) for a in ad["attributes"]])

# 3. A business seller's shop (1 credit)
shop_id = ad["advertiser"]["shop_id"]
if shop_id:
    shop = subito("shop", {"shop_id": shop_id, "sort": "price_asc"})["data"]
    print(shop["name"], shop["total"], [(i["title"], i["price"]) for i in shop["items"][:5]])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`. Every answer carries `site` ("Subito"), `country` ("it"), `language` ("it"), `currency` ("EUR") and `notes` that restate the limits.

- **search** - `query`, `category`, `category_name`, `ad_type`, `region`, `region_name`, `province`, `province_name`, `town`, `town_name`, `sort`, `title_only`, `shippable_only`, `urgent_only`, `min_price`, `max_price`, `page`, `page_size`, `total`, `total_pages`, `has_more`, `count`, `items` [ad row + `snippet`].
- **ad row** - `id`, `url`, `title`, `price`, `price_text`, `currency`, `ad_type` {`key`, `name`}, `category` {`id`, `name`, `slug`, `parent_id`}, `condition`, `date`, `urgent`, `location` {`region`, `province`, `province_code`, `town`}, `images`, `attributes` [{`key`, `name`, `value`, `parts`}], `shipping` {`shippable`, `tuttosubito`, `method`, `cost`, `cost_text`, `package_size`, `carriers`}, `advertiser` {`user_id`, `is_business`, `business_name`, `shop_id`}.
- **ad** - `requested`, the ad row fields, `description`, `availability`, `shop_url`, `payment_on_subito`, `shipping_options` {`to_door`, `to_pickup_point` (each {`cost`, `cost_text`, `strikethrough_text`, `previous_text`, `starting_from`, `delivery_days` {`min`, `max`}}), `couriers`}.
- **categories** - `count`, `categories` [{`name`, `slug`, `ad_type`, `url`, `children` [same shape]}].
- **shop** - `shop_id`, `name`, `url`, `opening_hours`, `category_id`, `sort`, `page`, `page_size`, `total`, `has_more`, `count`, `categories` [{`id`, `name`}], `items` [{`id`, `url`, `title`, `price`, `price_text`, `currency`, `category_id`, `specs`, `date`, `town`, `province_code`, `image`, `photo_count`}].

Prices are numbers in EUR. `date` is the ad's date in Italian time. `availability` is the page's own word (`InStock` while the ad is listed), `null` where the page gives none. `shipping_options` is `null` on ads without Subito's own delivery. `specs` on a shop row are the listing's own short facts (size, rooms, mileage, year). Past the last page the list is empty and `total` is `null`.

## Guardrails

- Name the site on first mention as "Subito (subito.it, Italy)" and give every price in EUR "as shown by Subito" at the `fetched_at` time. Never call this an official Subito API: Scavio is not affiliated with or endorsed by Subito.
- Prices: `price` is an asking price. Never call it a sold price, a market value or a fair price, and never compute a saving. On job ads it is the pay the ad states. Struck-through and earlier shipping costs are quoted only as Subito shows them.
- Sellers: say "a private seller" or name the business (`business_name`). Never try to find out who a private seller is, never ask for or guess contact details, and never put `[phone removed]` or `[email removed]` back together from other text.
- Places: give the place at the level the answer gives it (town, province, region). Do not look for a street or an exact position.
- Use: keep every use descriptive - answering the user's own question about what is listed, where and at what asking price, at the moment they ask. One question needs one or a few calls. Do not call on a schedule, and do not repeat a call to wait for new ads. Scavio does not store Subito data: each call fetches the public page at the moment the request asks for it, with no response cache. Subito's own terms of use apply; read them for your use case and get your own advice. This is not legal advice.
- Links and content: the links in an answer are there for the next call. Refer to ads by title and id; do not link to Subito pages, and do not republish photos or ad text at length.
- Read-only: this skill never signs in, never contacts a seller, never posts or answers an ad and never pays or ships anything.
- Never fabricate prices, ids, attributes, places, dates or shipping costs. Only return what the API returned.

## Failure handling

- `404` means not found, and it is charged: an ad that was removed, sold or expired (or an id Subito never had), a shop Subito does not have, or a category, ad type or place Subito has no listing page for (a province outside its region, a town outside its province, an ad type Subito does not offer in that category). Take slugs from `/categories` and ids from a previous answer rather than guessing them.
- An empty page is charged too: no ads for the search, or a page past the last one (`total` `null`). `notes` says which.
- `502` means the page could not be read right now, or Subito did not apply a filter that was asked for (`shippable_only`, `urgent_only`, the price band). It is not charged. Try once more after a few seconds, then tell the user.
- `503` means requests are busy right now. It is not charged. Wait for `Retry-After` (5 seconds) and try once more.
- `400` means a missing or invalid parameter, and it is not charged: a `query` over 100 characters; a `category`, `province` or `town` not written as a slug; a `region` outside the 21; a `province` without its `region` (or with `italia`), a `town` without its `province`; an `ad_type` outside the five; a `sort` outside the list, or a car sort outside `auto`; `urgent_only`, `min_price` or `max_price` without a category; `min_price` above `max_price`, or a price that is not a whole number; a flag that is not `true` or `false`; a `page` outside 1-500 (search) or 1-200 (shop); on ad, neither `id` nor `url`, an `id` that is not 6 to 12 digits, a link that is not a Subito ad link, or an `id` and `url` that name different ads; on shop, neither `shop_id` nor `url`, a link that is not a Subito shop link, a `shop_id` and `url` that name different shops, a `category_id` that is not a number, a `sort` other than `newest` or `price_asc`, a value sent both in the link and in the request, or a `query`.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=subito-it-api).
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
const { data: menu } = await scavio.subito.categories({});
const { data: res } = await scavio.subito.search({ query: "golf", category: "auto", region: "lombardia", province: "milano", sort: "price_asc" });
const { data: ad } = await scavio.subito.ad({ id: "665447464" });
const { data: shop } = await scavio.subito.shop({ shop_id: "7429", sort: "price_asc" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient()`) the same methods are `client.subito.search(...)`, `ad`, `categories` and `shop`, with the same parameter names as keyword arguments: `client.subito.search(query="golf", category="auto", region="lombardia", province="milano")`, `client.subito.ad(id="665447464")`. Allow 60 s on every call.

## MCP

The Scavio MCP server exposes all 4 endpoints as tools: `search_subito`, `get_subito_ad`, `get_subito_categories` and `get_subito_shop`. Subito is opt-in: add `subito` to `SCAVIO_PLATFORMS`.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.127.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,subito"
      }
    }
  }
}
```

## Docs

Full reference per endpoint: [search](https://scavio.dev/docs/subito-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=subito-it-api), [ad](https://scavio.dev/docs/subito-ad?utm_source=agent-skills&utm_medium=skill&utm_campaign=subito-it-api), [categories](https://scavio.dev/docs/subito-categories?utm_source=agent-skills&utm_medium=skill&utm_campaign=subito-it-api), [shop](https://scavio.dev/docs/subito-shop?utm_source=agent-skills&utm_medium=skill&utm_campaign=subito-it-api). Platform page: [scavio.dev/subito-api](https://scavio.dev/subito-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=subito-it-api).
