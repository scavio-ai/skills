---
name: similarweb-traffic-api
description: Similarweb traffic API for Similarweb (similarweb.com, the website traffic and digital market intelligence platform; any public domain, one site per call, as Similarweb estimates it on its free public page) - a website's estimated monthly visits with the change on the month before and the months the page charts, bounce rate, pages per visit and average visit duration, its global, country and category rank with the month before, the rank history and the sites ranked next to it, the site's category, description and the company profile Similarweb shows (year founded, employee and revenue ranges, headquarters, industry), the traffic channels in Similarweb's order with the leading channel's share, top countries by share of visits, audience age and gender, similar sites with their affinity, organic and paid search shares with the keyword count and top keywords, social networks, audience interests, technologies, referring and outgoing sites and display ad publishers, each with the totals the page gives (on 2026-12-18, for the month 2026-11, Similarweb estimated walmart.com at 704,038,420 visits, up 21.2% on the month before, a bounce rate of 48.3% and 4.42 pages per visit, and ranked it 44 globally (55 the month before), 14 in the United States and 2 in Marketplace, with Direct the leading channel at 35.1% and the United States at 95.4% of visits among 105 countries; a link to one of rei.com's pages was looked up as rei.com, at 41,965,985 estimated visits and global rank 851). Look up a domain, a subdomain Similarweb estimates on its own, or any link to the site, for competitor and market research, sizing a store or marketplace before selling there, lead scoring and account research, keyword discovery and month-over-month benchmarks. 1 endpoint, 2 credits a call. Usually 2 to 8 s; allow 90 s. Every figure is Similarweb's own estimate, never a measured count; the free page shows the share of the leading traffic channel only, and rows it hides are left out with the totals kept. A domain Similarweb shows no estimate for (unknown to it, or too little traffic) is a charged 404. No shares of the other channels, months before the ones charted, ad images, anything behind a Similarweb sign-in or more than one domain per call.
version: 1.0.0
tags: similarweb, similarweb-api, similarweb-traffic, similarweb-traffic-api, similarweb-data, similarweb-rank, website-traffic, website-traffic-api, website-traffic-estimates, traffic-estimates, site-traffic, monthly-visits, global-rank, country-rank, category-rank, traffic-sources, traffic-channels, top-countries, audience-demographics, similar-sites, competitor-analysis, competitor-research, market-research, keyword-research, organic-search, paid-search, referring-sites, display-ads, technographics, lead-scoring, account-research, domain-analysis, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 90
    throttle: 1
    homepage: https://scavio.dev/similarweb-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=similarweb-traffic-api

---

# Similarweb Traffic API - Website Traffic Estimates, Ranks, Similar Sites, Keywords

Read Similarweb (similarweb.com), the website traffic and digital market intelligence platform, for one website at a time. Send a domain or any link to the site and get back, as structured JSON, Similarweb's estimate of its monthly visits with the months it charts, bounce rate, pages per visit and visit duration; its global, country and category rank with the month before; the traffic channels; top countries; audience age and gender; similar sites; search shares and top keywords; the company profile Similarweb shows; social networks, interests, technologies, referring and outgoing sites and display ads. One endpoint, 2 credits a call.

**Every figure is Similarweb's own estimate.** The answer is what Similarweb's free public page for the domain shows for the month in `snapshot_month`, never a measured count of the site's traffic. Quote every number as "Similarweb estimates" with that month.

Similarweb is a trademark of its owner. Scavio is not affiliated with, endorsed by or sponsored by Similarweb; Scavio fetches the public page on request.

**The job this skill is for: how much traffic Similarweb estimates a site gets, where Similarweb ranks it, where its visits come from and which sites Similarweb lists next to it, one domain per call.** The answer carries `snapshot_month`, `category`, `description`, `company` (name, year founded, employee and annual revenue ranges, `revenue_currency` as given, headquarters, industry), `ranks` (global, country and category, each with `rank`, `previous_rank`, `change`, `history` and `neighbours`), `traffic` (`visits`, `visits_change`, `bounce_rate`, `pages_per_visit`, `average_visit_duration` and the months charted), `traffic_sources`, `top_countries`, `demographics`, `similar_sites`, `search` (`organic_share`, `paid_share`, `keywords_total`, `top_keywords`), `social_networks`, `interests`, `technologies`, `referrals`, `outgoing_links`, `display_ads`, `no_data` and `notes`.

Use it for competitor and market research, sizing a store or marketplace before selling there, lead scoring and account research for sales agents, keyword discovery, and benchmarking a site month over month.

Eight limits shape every answer, so say them plainly:
- **2 credits per call.** `credits_used` in the response is the truth. A not-found (`404`) is charged; a refused input (`400`) and a failed call (`502`, `503`) are not.
- **Usually 2 to 8 s; allow 90 s.** Set a client timeout of 90 s on every call, or slower calls will be cut off before they answer.
- **Estimates for one month.** Every figure is Similarweb's own estimate for `snapshot_month` (e.g. "2026-11"). `traffic.history` and `ranks.*.history` list the months the page charts (3 in the captures below); earlier months are not offered. Two calls in different months can return different figures.
- **Fractions, not percentages.** Shares, rates and changes are fractions (0.25 = 25%): `visits_change` 0.212 is up 21.2% on the month before, `bounce_rate` 0.483 is 48.3%.
- **The leading channel's share only.** `traffic_sources` lists Similarweb's channels in its order with the place it gives each (top 3 at most). The free page shows the share of the leading channel only, so every other channel's `share` is null.
- **Hidden rows left out, totals kept.** Rows Similarweb hides on its free page (some referring, outgoing and publisher sites) are left out; `sites_total`, `publishers_total` and every other total stay as the page gives them. Recent display ads give size and active days; their images are not returned.
- **One not-found for two cases.** A domain Similarweb shows no estimate for is a charged `404`: one answer covers a domain it does not know and a site with too little traffic for an estimate (its page shows no data under about 5,000 monthly visits).
- **One site per call, by its hostname.** `domain` takes a domain, a subdomain or any link to the site, looked up as the hostname, lower case, without the scheme, www., port, path or query. A subdomain is kept, since Similarweb gives some subdomains their own estimate (e.g. careers.walmart.com). `requested` is the domain looked up, with a note when the input carried more.

Not available: the shares of channels other than the leading one, months before the ones the page charts, the rows the free page hides, ad images, anything behind a Similarweb sign-in, and more than one domain per call.

Why this skill: no Similarweb account or sign-in is needed. Scavio fetches the public page on request and returns it as structured JSON.

See also: `company-enrichment-api` for the emails, phones and social profiles a business publishes on its website, `google-search-api` for where a site shows on Google for a keyword, `google-ads-transparency-api` and `meta-ad-library-api` for the ads a brand runs, and `website-crawler-api` to map a site's pages.

## When to trigger

Use this skill when the user asks to:
- Estimate a website's monthly traffic (e.g. "how much traffic does walmart.com get?"), with its change on the month before and the months charted
- Read a site's bounce rate, pages per visit or average visit duration as Similarweb estimates them
- Find where Similarweb ranks a site globally, in its top country and in its category, and which sites rank next to it
- See a site's leading traffic channel, its top countries by share of visits, or its audience age and gender
- List the sites Similarweb finds similar to a domain, or the organic and paid search shares and top keywords Similarweb shows for it
- Read the company profile Similarweb shows for a domain (year founded, employee and revenue ranges, headquarters, industry) for account research or lead scoring
- See a site's social networks, audience interests, technology groups, referring and outgoing sites, or display ad publishers and recent ad sizes
- Compare a few sites side by side, or one site across months, each with its `snapshot_month`

Do not use it to sign in to Similarweb, read anything behind a Similarweb account, get the shares of every traffic channel, months before the ones the page charts or ad images, or look up many domains in one call. None of that is possible through this API.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=similarweb-traffic-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=similarweb-traffic-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Similarweb call costs 2 credits, so 50 credits cover 25 calls.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Response time: Usually 2 to 8 s; allow 90 s.

| Endpoint | What it returns | Credits |
|---|---|---|
| `POST /api/v1/similarweb/website` | One site's traffic overview as Similarweb estimates it on its free public page for the month in `snapshot_month`: estimated visits with the change on the month before and the months charted, bounce rate, pages per visit and average visit duration; global, country and category rank, each with the month before, its change, history and the sites ranked next to it; the site's category, description and company profile; the traffic channels in Similarweb's order with the leading channel's share (the free page shows no other share); top countries by share of visits; audience age and gender; similar sites with their affinity; organic and paid search shares, the keyword count and top keywords; social networks, interests, technologies, referring and outgoing sites and display ads, each with the totals the page gives; `no_data` and `notes` | 2 |

## Workflow

1. **Look up the site.** `/website` with `domain`: a domain (`walmart.com`), a subdomain (`careers.walmart.com`) or any link to the site (`https://www.rei.com/c/camping-and-hiking`).
2. **Check what came back.** `requested` is the domain looked up and `domain` the one Similarweb answered for (a note says so when they differ). `no_data` names the sections Similarweb shows no data for (null in the answer), and `notes` restate the limits.
3. **Read the sections the user asked about.** `traffic` for visits and engagement, `ranks` for the ranks and their neighbours, `traffic_sources` for the leading channel, `top_countries` and `demographics` for the audience, `similar_sites` and `search` for the market, `company` for account research, and `referrals`, `outgoing_links` and `display_ads` for where visits come from and go.
4. **Answer.** Quote every figure as Similarweb's estimate for `snapshot_month`, fractions as percentages, ranks with the month before, and the `fetched_at` time. To compare sites, call each once and keep each answer's month beside its figures.

## Parameters

### Website (`/website`)

| Parameter | Description |
|---|---|
| `domain` | The site to look up: a domain (e.g. `walmart.com`), a subdomain (e.g. `careers.walmart.com`) or a link to it (e.g. `https://www.rei.com/c/camping-and-hiking`), up to 1,000 characters. Looked up as the hostname, lower case, without the scheme, www., port, path or query; a subdomain is kept, since Similarweb gives some subdomains their own estimate. An IP address, localhost or anything that is not a public hostname is refused. Required |

There is no country, language, month or page parameter: the answer is the latest month Similarweb shows for the domain.

## Examples

Captured on 2026-12-18 (`snapshot_month` 2026-11; every figure is Similarweb's own estimate). Some rows and some fields are left out (`icon` and `top_technology_icon` everywhere).

### A site by its domain

`/website` with `{"domain": "walmart.com"}`, abridged (`description`, `company` and the later sections shown further down; the country and category ranks without their history and neighbours; 4 of the 10 traffic channels and 3 of the 5 top countries), as Similarweb estimates it:

```json
{
  "site": "similarweb.com",
  "requested": "walmart.com",
  "domain": "walmart.com",
  "snapshot_month": "2026-11",
  "category": {
    "id": "e-commerce_and_shopping/marketplace",
    "name": "Marketplace",
    "parent": "Ecommerce & Shopping"
  },
  "traffic": {
    "visits": 704038420,
    "visits_change": 0.212034353356022,
    "bounce_rate": 0.4829078650827174,
    "pages_per_visit": 4.418258961534635,
    "average_visit_duration": "00:04:40",
    "average_visit_duration_seconds": 280,
    "chart_scale": "<1B",
    "history": [
      { "month": "2026-09", "visits_change": -0.052126861545330104, "chart_height": 0.546206207 },
      { "month": "2026-10", "visits_change": 0.05356600043497642, "chart_height": 0.5727859889 },
      { "month": "2026-11", "visits_change": 0.212034353356022, "chart_height": 0.683634578 }
    ]
  },
  "ranks": {
    "global": {
      "rank": 44,
      "previous_rank": 55,
      "change": 11,
      "history": [
        { "month": "2026-09", "rank": 59 },
        { "month": "2026-10", "rank": 55 },
        { "month": "2026-11", "rank": 44 }
      ],
      "neighbours": [
        { "rank": 42, "domain": "threads.com" },
        { "rank": 43, "domain": "ebay.com" },
        { "rank": 44, "domain": "walmart.com" },
        { "rank": 45, "domain": "discord.com" },
        { "rank": 46, "domain": "booking.com" }
      ]
    },
    "country": {
      "country_code": "US",
      "country": "United States",
      "rank": 14,
      "previous_rank": 16,
      "change": 2
    },
    "category": {
      "category": {
        "id": "e-commerce_and_shopping/marketplace",
        "name": "Marketplace",
        "parent": "Ecommerce & Shopping"
      },
      "rank": 2,
      "previous_rank": 3,
      "change": 1
    }
  },
  "traffic_sources": [
    { "source": "direct", "name": "Direct", "rank": 1, "share": 0.35064185105779927 },
    { "source": "paid", "name": "Paid Search", "rank": 2, "share": null },
    { "source": "organic", "name": "Organic Search", "rank": 3, "share": null },
    { "source": "ads", "name": "Display", "rank": null, "share": null }
  ],
  "top_countries": {
    "total": 105,
    "countries": [
      {
        "country_code": "US",
        "country": "United States",
        "share": 0.9535207792182774,
        "change": 0.21223516148303045
      },
      {
        "country_code": "CA",
        "country": "Canada",
        "share": 0.009966344833676687,
        "change": 0.15480366527498313
      },
      {
        "country_code": "MX",
        "country": "Mexico",
        "share": 0.008840278960517863,
        "change": 0.2880724175184315
      }
    ]
  },
  "no_data": []
}
```

Report it as "Similarweb estimates walmart.com at 704,038,420 visits in 2026-11, up 21.2% on the month before, with a bounce rate of 48.3%, 4.42 pages per visit and 4 min 40 s per visit. Similarweb ranks it 44 globally (55 the month before), 14 in the United States (16 before) and 2 in Marketplace (3 before), behind amazon.com. Direct is the leading channel at 35.1%; Paid Search and Organic Search come second and third, with no share shown. The United States takes 95.4% of visits, among 105 countries." The other 6 channels (Affiliate, Mail, Referrals, Organic Social, Paid Social, Gen AI) came back with `rank` and `share` null. `chart_height` is the height of a month's bar in Similarweb's chart as a fraction of `chart_scale`, never a visit count; quote the months charted by their `visits_change` (-5.2% in 2026-09, +5.4% in 2026-10, +21.2% in 2026-11).

### Company, similar sites and search

The same answer's `company`, 3 of its 10 `similar_sites` and `search` with 3 of its 5 `top_keywords`:

```json
{
  "company": {
    "name": "Walmart",
    "year_founded": 1962,
    "employees_min": 10001,
    "employees_max": null,
    "annual_revenue_min": 1000000000,
    "annual_revenue_max": null,
    "revenue_currency": "USD",
    "headquarters": {
      "city": "Bentonville",
      "state": "Arkansas",
      "country_code": "US",
      "country": "United States"
    },
    "industry": {
      "id": "e-commerce_and_shopping/marketplace",
      "name": "Marketplace",
      "parent": "Ecommerce & Shopping"
    },
    "main_domain": "walmart.com"
  },
  "similar_sites": [
    {
      "domain": "amazon.com",
      "category": {
        "id": "e-commerce_and_shopping/marketplace",
        "name": "Marketplace",
        "parent": "Ecommerce & Shopping"
      },
      "category_rank": 1,
      "affinity": 1
    },
    {
      "domain": "target.com",
      "category": {
        "id": "e-commerce_and_shopping/marketplace",
        "name": "Marketplace",
        "parent": "Ecommerce & Shopping"
      },
      "category_rank": 15,
      "affinity": 0.9684210526315791
    },
    {
      "domain": "ebay.com",
      "category": {
        "id": "e-commerce_and_shopping/marketplace",
        "name": "Marketplace",
        "parent": "Ecommerce & Shopping"
      },
      "category_rank": 4,
      "affinity": 0.9263157894736842
    }
  ],
  "search": {
    "organic_share": 0.6833836914467019,
    "paid_share": 0.31661630855329814,
    "keywords_total": 2328548,
    "top_keywords": [
      { "keyword": "walmart", "volume": null, "cpc": 0.45, "estimated_value": null },
      { "keyword": "walmart careers", "volume": null, "cpc": 0.63, "estimated_value": null },
      { "keyword": "walmart.com", "volume": null, "cpc": 0.62, "estimated_value": null }
    ]
  }
}
```

Report the company as "Similarweb's profile for walmart.com: Walmart, founded 1962, 10,001+ employees and annual revenue of 1,000,000,000 USD or more (Similarweb's ranges, revenue in USD as given), headquartered in Bentonville, Arkansas". A null `employees_max` or `annual_revenue_max` is an open range. The 10 similar sites ran from amazon.com (affinity 1, the closest) to kohls.com (0.695). `organic_share` (68.3%) and `paid_share` (31.7%) split the site's search traffic, not all its visits; Similarweb counts 2,328,548 keywords. `volume` and `estimated_value` were null and `cpc` set on every keyword in this capture: quote `cpc` as Similarweb gives it, never a figure the page did not show.

### Audience, social networks, referrals and display ads

The same answer's `demographics`, 3 of its `social_networks`, `referrals` with 2 of its `top_categories`, and `display_ads`:

```json
{
  "demographics": {
    "age": [
      { "min_age": 18, "max_age": 24, "share": 0.11439127729992649 },
      { "min_age": 25, "max_age": 34, "share": 0.22298935583191642 },
      { "min_age": 35, "max_age": 44, "share": 0.19941192429847843 },
      { "min_age": 45, "max_age": 54, "share": 0.18840734356361644 },
      { "min_age": 55, "max_age": 64, "share": 0.16258503001075297 },
      { "min_age": 65, "max_age": null, "share": 0.1122150689953092 }
    ],
    "gender": { "male": 0.44183435520560244, "female": 0.5581656447943976 }
  },
  "social_networks": {
    "networks_total": 29,
    "networks": [
      { "name": "Youtube", "share": 0.3952110811387478 },
      { "name": "Facebook", "share": 0.18765306978518248 },
      { "name": "X-twitter", "share": 0.1613280340692246 }
    ]
  },
  "referrals": {
    "sites_total": 903,
    "top_sites": [
      { "domain": "hackneynews.com", "share": 0.046482551389787005 },
      { "domain": "yahoo.com", "share": 0.04222119311973088 },
      { "domain": "amazon.com", "share": 0.036188115628680656 }
    ],
    "top_categories": [
      {
        "category": {
          "id": "e-commerce_and_shopping/marketplace",
          "name": "Marketplace",
          "parent": "Ecommerce & Shopping"
        },
        "share": 0.1883907245528665
      },
      {
        "category": {
          "id": "computers_electronics_and_technology/search_engines",
          "name": "Search Engines",
          "parent": "Computers Electronics and Technology"
        },
        "share": 0.08637521367385279
      }
    ]
  },
  "display_ads": {
    "publishers_total": 338,
    "ad_networks_total": 15,
    "top_publishers": [
      { "domain": "msn.com", "share": 0.0727036036690793 },
      { "domain": "crazygames.com", "share": 0.06029664114712196 },
      { "domain": "clarkdeals.com", "share": 0.0477060404519531 }
    ],
    "recent_ads": [
      { "width": 300, "height": 250, "active_days": 97 },
      { "width": 728, "height": 90, "active_days": 92 },
      { "width": 300, "height": 250, "active_days": 82 }
    ],
    "more_recent_ads": true
  }
}
```

Report the audience as "Similarweb estimates walmart.com's audience at 55.8% female and 44.2% male, the largest age band 25 to 34 (22.3%)". The oldest band has `max_age` null (65 and over). Similarweb counts 29 social networks, YouTube first (named "Youtube" as given) with a share of 39.5%, and 903 referring sites, 866 outgoing sites, 338 display ad publishers and 15 ad networks; the totals are the page's own even where its free page shows only the top rows. `recent_ads` give each ad's size and active days, with `more_recent_ads` true when the page has more; ad images are not returned. The same answer carried `interests` (10 sites, 5 shown, with topics and categories) and `technologies` (125 technologies in 18 groups, each group with its top technology, e.g. Payment & Currencies with Cart Functionality and 27 technologies). Some list entries are left out of these samples; every total is the capture's own.

### A site by a link

`/website` with `{"domain": "https://www.rei.com/c/camping-and-hiking"}`, abridged (most sections left out and `notes` cut to its last entry):

```json
{
  "requested": "rei.com",
  "domain": "rei.com",
  "snapshot_month": "2026-11",
  "traffic": {
    "visits": 41965985,
    "visits_change": 0.48882752785823075,
    "bounce_rate": 0.358676468835236,
    "pages_per_visit": 5.39852331563249,
    "average_visit_duration": "00:04:10"
  },
  "ranks": {
    "global": { "rank": 851, "previous_rank": 1511, "change": 660 },
    "category": {
      "category": { "id": "sports/sports", "name": "Sports - Other", "parent": "Sports" },
      "rank": 4,
      "previous_rank": 6,
      "change": 2
    }
  },
  "traffic_sources": [
    { "source": "direct", "name": "Direct", "rank": 1, "share": 0.3099369386121646 }
  ],
  "company": {
    "name": "REI",
    "year_founded": 1938,
    "annual_revenue_min": 1000000000,
    "annual_revenue_max": null,
    "revenue_currency": null
  },
  "display_ads": { "recent_ads": [], "more_recent_ads": false },
  "no_data": [],
  "notes": ["Looked up as rei.com (the site's hostname, without www., path or query)."]
}
```

Report it as "Similarweb estimates rei.com at 41,965,985 visits in 2026-11, up 48.9% on the month before; it ranks it 851 globally (1511 the month before) and 4 in Sports - Other, with Direct the leading channel at 31.0%". `revenue_currency` is null as given: quote the revenue range without a currency, never assume one. No recent display ads were shown. The calls answered in 4.3 s (walmart.com) and 2.1 s (the rei.com link).

A domain Similarweb shows no estimate for answers a charged `404`; a small site can also come back with some sections null and named in `no_data`, with a note.

### Python

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from the Scavio dashboard (API Keys). Load it from your environment or
# secret store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def similarweb(domain):
    # Usually 2 to 8 s; allow 90 s.
    r = requests.post(f"{BASE}/api/v1/similarweb/website", headers=HEADERS, json={"domain": domain}, timeout=90)
    if r.status_code == 404:
        # charged: Similarweb shows no estimate for this domain
        return None
    if r.status_code in (502, 503):
        # not charged: try once more after a few seconds, then tell the user
        raise RuntimeError(r.json().get("error"))
    r.raise_for_status()
    return r.json()["data"]

# 1. A site by its domain (2 credits)
site = similarweb("walmart.com")
print(site["domain"], site["snapshot_month"], site["category"]["name"], site["no_data"])
t = site["traffic"]
print(t["visits"], t["visits_change"], t["bounce_rate"], t["pages_per_visit"], t["average_visit_duration"])
print([(m["month"], m["visits_change"]) for m in t["history"]])
g = site["ranks"]["global"]
print(g["rank"], g["previous_rank"], g["change"], site["ranks"]["country"]["rank"], site["ranks"]["category"]["rank"])
lead = site["traffic_sources"][0]
print(lead["name"], lead["share"])  # the leading channel: the free page shows no other share
print([(c["country"], c["share"]) for c in site["top_countries"]["countries"]])
print([(s["domain"], s["affinity"]) for s in site["similar_sites"]][:3])
print(site["search"]["organic_share"], site["search"]["keywords_total"])
print(site["company"]["name"], site["company"]["employees_min"], site["company"]["revenue_currency"])

# 2. A site by a link: looked up as its hostname (2 credits)
rei = similarweb("https://www.rei.com/c/camping-and-hiking")
print(rei["requested"], rei["traffic"]["visits"], rei["notes"][-1])
```

## Response shapes

Every response uses the envelope `{ data, response_time, fetched_at, credits_used, credits_remaining }`.

- **website** - `site` ("similarweb.com"), `requested`, `domain`, `snapshot_month`, `description`, `icon`, `category` {`id`, `name`, `parent`}, `company` {`name`, `year_founded`, `employees_min`, `employees_max`, `annual_revenue_min`, `annual_revenue_max`, `revenue_currency`, `headquarters` {`city`, `state`, `country_code`, `country`}, `industry`, `main_domain`}, `ranks` {`global`, `country` (with `country_code`, `country`), `category` (with `category`): each {`rank`, `previous_rank`, `change`, `history` [{`month`, `rank`}], `neighbours` [{`rank`, `domain`, `icon`}]}}, `traffic` {`visits`, `visits_change`, `bounce_rate`, `pages_per_visit`, `average_visit_duration`, `average_visit_duration_seconds`, `chart_scale`, `history` [{`month`, `visits_change`, `chart_height`}]}, `traffic_sources` [{`source`, `name`, `rank`, `share`}], `top_countries` {`total`, `countries` [{`country_code`, `country`, `share`, `change`}]}, `demographics` {`age` [{`min_age`, `max_age`, `share`}], `gender` {`male`, `female`}}, `similar_sites` [{`domain`, `icon`, `category`, `category_rank`, `affinity`}], `search` {`organic_share`, `paid_share`, `keywords_total`, `top_keywords` [{`keyword`, `volume`, `cpc`, `estimated_value`}]}, `social_networks` {`networks_total`, `networks` [{`name`, `share`, `icon`}]}, `interests` {`websites_total`, `websites` [{`domain`, `icon`}], `topics`, `categories`}, `technologies` {`categories_total`, `technologies_total`, `categories` [{`category` {`id`, `name`}, `top_technology`, `top_technology_icon`, `technologies_total`}]}, `referrals` and `outgoing_links` {`sites_total`, `top_sites` [{`domain`, `icon`, `share`}], `top_categories` [{`category`, `share`}]}, `display_ads` {`publishers_total`, `ad_networks_total`, `top_publishers` [{`domain`, `icon`, `share`}], `recent_ads` [{`width`, `height`, `active_days`}], `more_recent_ads`}, `no_data`, `notes`.

Every figure is Similarweb's own estimate for `snapshot_month` (a year and month, e.g. "2026-11"). Shares, rates and changes are fractions (0.25 = 25%). `traffic.visits` is the estimated visits in that month and `visits_change` its change on the month before; `average_visit_duration` is as shown (e.g. "00:04:40") with `average_visit_duration_seconds` beside it; `history` lists the months the page charts, each with its `visits_change`, and `chart_height` is the height of that month's bar as a fraction of `chart_scale` (the scale of Similarweb's chart, e.g. "<1B"), not a visit count. In `ranks`, `rank` and `previous_rank` are Similarweb's ranks for this month and the month before; `change` is `previous_rank` minus `rank` (a positive change is a move up); `neighbours` are the sites ranked next to it (the site itself among them in the captures); `country` is the country Similarweb ranks the site in. `category` is the site's own category; a site Similarweb gives no category has no category rank, and a note says so. `company` is Similarweb's company profile for the domain: employee and annual revenue figures are its ranges (a null maximum is an open range, e.g. 10,001+), and `revenue_currency` is as given (null where the page names none). `traffic_sources` lists Similarweb's channels (direct, organic and paid search, display, affiliate, mail, referrals, organic and paid social, Gen AI) in its order, `rank` the place it gives each (top 3 at most) and `share` set only on the leading channel. `top_countries.total` is the number of countries Similarweb counts. `similar_sites` carry their `affinity` (1 is the closest) and their own category and `category_rank`. `search` gives the organic and paid shares of search traffic, the number of keywords Similarweb counts and the top keywords with the figures the free page shows (null where it shows none). `interests` lists other sites and topics the site's audience visits. `referrals` are the sites that send visits to the domain and `outgoing_links` the sites it sends visits to, with their categories; `display_ads` are the sites showing the domain's display ads, and its recent ads by size and active days. Rows Similarweb hides on its free page are left out; every total stays as the page gives it. A section Similarweb shows no data for is null and named in `no_data` (`[]` when every section is there). `notes` restate these rules and add a line where the input was more than a hostname ("Looked up as ... (the site's hostname, without www., path or query)."), where Similarweb's page for the domain leads to another one ("Similarweb answers for ...: its page for ... leads there."), where sections are missing, where the site has no category, where Similarweb marks the figures as coming from the site's own connected analytics, or where Similarweb flags the site's traffic data as invalid.

## Guardrails

- Name the source on first mention as "Similarweb (similarweb.com)" and label every figure as Similarweb's estimate for `snapshot_month`, with the `fetched_at` time. Never present an estimate as a measured count. Where a note says Similarweb marks the figures as coming from the site's own connected analytics, pass that on as Similarweb's note.
- Never present this as Similarweb's own API, and never suggest that Similarweb is involved: Scavio is not affiliated with, endorsed by or sponsored by Similarweb.
- Fractions: quote shares, rates and changes as percentages, each as Similarweb's estimate. Say what a share is of only where the answer says so: `top_countries` shares are of visits, and `organic_share` and `paid_share` split search traffic.
- Traffic channels: quote the leading channel's share and the order of the others. Never fill in, guess or work out the shares the free page does not show, and never derive channel shares from the search split.
- Ranks: quote each rank with the month before, as Similarweb's rank. `neighbours` and `similar_sites` are the sites Similarweb lists; call them that, never a ranking of your own.
- Company: quote the employee and revenue ranges as Similarweb's, open ranges as "or more", and the currency only where `revenue_currency` gives one. Never present the profile as figures the company itself published.
- Comparing: keep each figure beside its domain and `snapshot_month`. Compare sites only within the same month, and compare one site's months only as the snapshots Similarweb showed.
- Use: keep every use descriptive - answering the user's own question about a site, or a short list of sites, at the moment they ask. Call once per site; for a month-over-month benchmark, one call per site per snapshot month is enough. Do not call on a schedule, and do not loop over long domain lists to build a copy of Similarweb's data. Scavio does not store Similarweb data: each call fetches the public page at the moment the request asks for it, with no response cache.
- Links and content: refer to sites by domain. The `icon` links are image links as Similarweb's page gives them; do not republish Similarweb's pages or charts at length.
- Read-only: this skill never signs in to Similarweb and never uses a Similarweb account.
- Never fabricate visits, ranks, shares, keywords, company figures or domains. Only return what the API returned.

## Failure handling

- `404` means not found, and it is charged (2 credits): "Similarweb shows no traffic estimate for ... now: it does not know the domain, or the site has too little traffic for an estimate." One answer covers both cases; Similarweb's page shows no data for sites under about 5,000 monthly visits. Check the spelling of the domain before trying another one.
- A site with thin data can come back with some sections null, named in `no_data`, and a note ("Similarweb shows no data for ... in: ... (null here)."). Say which sections Similarweb has no data for rather than reading a null as zero.
- `502` means Similarweb could not be reached right now ("Similarweb is temporarily unavailable. Please try again."). It is not charged. Try once more after a few seconds, then tell the user.
- `503` means requests are busy right now ("Similarweb is busy right now. Please retry in a few seconds.", `Retry-After` 5 seconds). It is not charged. Wait for `Retry-After` and try once more.
- `400` means a missing or invalid `domain`, and it is not charged: no `domain` or an empty one, a `domain` that is not text, or one that is not a public hostname or a link to one (an IP address, localhost, a single word, a link with a user name or password, a scheme other than http or https, spaces, or more than 1,000 characters). `error` names the problem, e.g. "domain must be a domain such as amazon.com or a link to the site (e.g. https://www.bunnings.com.au/our-range)."
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `402` means the balance is out of credits. The body carries `billing_url`.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=similarweb-traffic-api).
- Allow a client timeout of 90 s before treating a call as failed.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.

## SDKs

```bash
pip install scavio==0.131.0
npm install scavio@0.131.0
```

```js
import { Scavio } from "scavio";

// reads SCAVIO_API_KEY. Every Similarweb call: Usually 2 to 8 s; allow 90 s.
const scavio = new Scavio({ timeout: 90_000 });
const { data: site } = await scavio.similarweb.website({ domain: "walmart.com" });
const { data: rei } = await scavio.similarweb.website({ domain: "https://www.rei.com/c/camping-and-hiking" });
```

In Python (`from scavio import ScavioClient`, `client = ScavioClient(timeout=90)`) the same method is `client.similarweb.website(domain="walmart.com")` (or `client.similarweb.website(domain="https://www.rei.com/c/camping-and-hiking")`), with `domain` also accepted as the first positional value. Both SDKs also raise the request timeout to at least 90 s on every Similarweb call; a longer timeout is never lowered.

## MCP

The Scavio MCP server exposes the endpoint as the tool `get_similarweb_website`. Similarweb is opt-in: add `similarweb` to `SCAVIO_PLATFORMS`. Give the MCP client a tool timeout of 90 s.

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server@0.135.0"],
      "env": {
        "SCAVIO_API_KEY": "sk_live_your_key",
        "SCAVIO_PLATFORMS": "default,similarweb"
      }
    }
  }
}
```

## Docs

Full reference: [website](https://scavio.dev/docs/similarweb-website?utm_source=agent-skills&utm_medium=skill&utm_campaign=similarweb-traffic-api). Platform page: [scavio.dev/similarweb-api](https://scavio.dev/similarweb-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=similarweb-traffic-api).
