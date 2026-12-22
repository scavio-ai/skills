---
name: tiktok-ad-library-api
description: Search ads running on TikTok by keyword and/or industry, pull the top-performing ads by country and period, and open one ad in full with its objective, engagement, the countries it ran in, its landing page and a playable video. 3 endpoints, 1 credit each, structured JSON.
version: 2.0.0
tags: tiktok-ads, tiktok-ad-library, tiktok-creative-center, ad-library-api, competitor-ads, ad-creative, ad-intelligence, top-ads, paid-social, marketing-research, creative-research, social-ads, langchain, crewai, autogen, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    emoji: "\U0001F4E2"
    homepage: https://scavio.dev/docs?utm_source=agent-skills&utm_medium=skill&utm_campaign=tiktok-ad-library-api
---

# TikTok Ad Library API - Search Ads, Top Ads, Ad Detail

Search the ads running on TikTok by keyword and/or industry, pull the top-performing ads of a country over 7, 30 or 180 days, and open one ad in full with its objective, engagement, the countries it ran in, its landing page and a playable video. All endpoints return structured JSON.

## When to trigger

Use this skill when the user asks to:
- Find TikTok ads for a brand, keyword, product or industry
- See what ads a competitor is running on TikTok and how they perform
- Pull the top-performing TikTok ads of a country for creative research or swipe files
- Get one ad in full: objective, click-through rate, likes, the countries it ran in, its landing page and the video
- Do paid-social / creative research or ad-intelligence work on TikTok

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=tiktok-ad-library-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=tiktok-ad-library-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Endpoints in this skill cost 1 credit each unless the table below says otherwise.

When the balance runs out the API answers `402` with a JSON body carrying
`billing_url`. Topping up needs no code change - the same key keeps working.
Paid plans start with Hobby at $15 per month for 3,000 credits; on Growth,
1,000 credits cost $1.

Every request is a `POST` with a JSON body and:

```
Authorization: Bearer $SCAVIO_API_KEY
```

## Endpoints

Base URL: `https://api.scavio.dev`. Every TikTok Ads endpoint costs **1 credit**. `ads/top` is on v2; `ads/search` and `ads/detail` are on v1.

| Endpoint | Credits | What it returns |
|---|---|---|
| `POST /api/v1/tiktok/ads/search` | 1 | Ads matching a keyword and/or industry: `ad_id`, title, brand, objective, click-through rate, likes, and a video cover, with pagination |
| `POST /api/v2/tiktok/ads/top` | 1 per page | The top ads in one country over 7, 30 or 180 days, about 20 per page: title, industry, objective, budget level, click-through percentile, likes, cover and video links. Nothing found is free |
| `POST /api/v1/tiktok/ads/detail` | 1 | One ad in full: title, brand, objective, click-through rate, likes, comments, shares, the countries it ran in, its landing page, and a playable video URL |

Code that calls the older `/api/v1/tiktok/ads/top` keeps working until March 22, 2027. What changes: [migration guide](https://scavio.dev/docs/social-v1-to-v2-migration?utm_source=agent-skills&utm_medium=skill&utm_campaign=tiktok-ad-library-api).

## Parameters

### `ads/search`

Provide a `keyword` or an `industry` (or both).

| Parameter | Type | Default | Description |
|---|---|---|---|
| `keyword` | string | -- | Keyword to match ad copy and creative by |
| `industry` | string | -- | Restrict to a single industry key (e.g. `label_22108000000`) |
| `objective` | string | -- | Campaign objective code: `1` traffic, `3` conversions, `4` video views, `5` reach, `8` lead generation, `15` product sales |
| `period` | number | `180` | Lookback window in days: `7`, `30` or `180` |
| `page` | number | `1` | Page number (1-100) |
| `limit` | number | `20` | Results per page (1-50) |

### `ads/top`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `country` | string | `US` | One of AE, AR, AU, BR, CA, CO, DE, ES, FR, GB, ID, IT, JP, KR, MX, MY, NL, PH, PK, RO, SA, SE, SG, TH, TR, US, VN, ZA |
| `period` | number | `30` | Days to rank over: `7`, `30` or `180` |
| `cursor` | string | -- | `next_cursor` of the previous response, with the same parameters, within 24 hours |

There is no industry filter: filter on `industry_key` in the rows, or use `ads/search` with an `industry`.

### `ads/detail`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `ad_id` | string | required | The ad's numeric id, as carried by every search and top result |

## Scope notes

- `ads/search` **requires a keyword or an industry** - a bare call with neither is rejected.
- `search` rows carry a `video.cover` image but not a playable file: call `ads/detail` with the `ad_id`, which returns `video.url`. `top` rows carry `video_url`, and `video_urls` per quality.
- `ctr_top_percent` on `top` is the ad's click-through **percentile**, not a rate. The click-through rate `ctr` is on `search` and `detail`.
- Video and cover links are directly usable but signed with a **short expiry** - fetch them promptly rather than storing the URL.
- `top` pages with `cursor`; stop when `has_more` is false. `search` pages with `page`.
- `search` is **not limited to one country** and has no sort option. For ads in one country use `ads/top`, or read `countries` from `ads/detail`. `country`, `order_by` and `ad_format` are still accepted on `search`, but have no effect; the response then carries `data.notes`.

## Examples

```python
import requests

BASE = "https://api.scavio.dev"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

# 1. Search ads for a brand in the last 180 days
search = requests.post(f"{BASE}/api/v1/tiktok/ads/search", headers=HEADERS,
    json={"keyword": "nike", "period": 180, "limit": 20}).json()
for ad in search["data"]["ads"]:
    print(ad["ad_id"], ad["ctr"], ad["title"])

# 2. Top-performing ads in the US over the last 30 days
top = requests.post(f"{BASE}/api/v2/tiktok/ads/top", headers=HEADERS,
    json={"country": "US", "period": 30}).json()
for ad in top["data"]["ads"]:
    print(ad["rank"], ad["industry"], ad["ctr_top_percent"], ad["title"])

# 3. One ad in full, including a playable video URL, by an id from search
ad_id = search["data"]["ads"][0]["ad_id"]
detail = requests.post(f"{BASE}/api/v1/tiktok/ads/detail", headers=HEADERS,
    json={"ad_id": ad_id}).json()
d = detail["data"]
print(d["brand"], d["objective"], d["countries"], d["video"]["url"])
```

curl:

```bash
curl -s https://api.scavio.dev/api/v1/tiktok/ads/search \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword":"nike","period":180}'
```

## Response shape

Every response uses the envelope `{ data, response_time, credits_used, credits_remaining }`. On `search`, `data` carries `ads[]` plus a `pagination` block; on `detail`, `data` is the ad object with a nested `video` (`id`, `duration`, `cover`, and a playable `url`).

On `top`, `data` carries `country`, `period`, `count`, `ads[]` {`rank`, `ad_id`, `title`, `brand_name`, `industry`, `industry_key`, `objective`, `objective_key`, `budget_level`, `ctr_top_percent`, `like_count`, `duration_seconds`, `width`, `height`, `url`, `cover_url`, `video_url`, `video_urls[]` {`quality`, `url`}}, `next_cursor`, `has_more`. `brand_name` is often `null`: do not promise it. One row, abridged:

```json
{
  "rank": 1,
  "ad_id": "7720305444510679058",
  "title": "Cozey brought together customers’ most beloved features to create their best sofa to date.",
  "brand_name": null,
  "industry": "Furniture",
  "industry_key": "label_21101000000",
  "objective": "Conversions",
  "objective_key": "campaign_objective_conversion",
  "budget_level": "medium",
  "ctr_top_percent": 37,
  "like_count": 34,
  "duration_seconds": 14.849,
  "width": 720,
  "height": 1280,
  "url": "https://ads.tiktok.com/business/creativecenter/topads/7720305444510679058/pc/en",
  "cover_url": "https://p16-common-sign.tiktokcdn.com/tos-alisg-p-0051c001-sg/ogHANAfiWwka1SGqzIA7mgA56kEUizBaB58hPk~tplv-noop...",
  "video_url": "https://v16m-default.tiktokcdn.com/92d70c3fb1a596528b65efba0b1f8e5e/6b2aa417/video/tos/alisg/tos-alisg-ve-0051...",
  "video_urls": [
    {
      "quality": "720p",
      "url": "https://v16m-default.tiktokcdn.com/92d70c3fb1a596528b65efba0b1f8e5e/6b2aa417/video/tos/alisg/tos-alisg-ve-0051..."
    },
    {
      "quality": "540p",
      "url": "https://v16m-default.tiktokcdn.com/1e99fc4eec6de725e2f6302713c5a096/6b2aa417/video/tos/alisg/tos-alisg-ve-0051..."
    }
  ]
}
```

## Every ad library in one call

When the question spans platforms ("what ads is this brand running anywhere"), three endpoints query the Meta, TikTok, LinkedIn and Google ad libraries together and return one normalized ad schema (`platform`, `ad_id`, `advertiser`, `creative`, `landing_page`, `first_seen`, `last_seen`, `ran_on`, `regions`, `metrics`, `is_active`, `detail_url`):

| Endpoint | What it returns |
|---|---|
| `POST /api/v1/ads/search` | Every ad that mentions a term, from any advertiser (`query`) |
| `POST /api/v1/ads/dossier` | The ads run by one brand, with a cross-platform summary (`brand`) |
| `POST /api/v1/ads/advertisers` | A brand's candidate advertiser ids on each platform, ranked, ids only (`brand`) |

`platforms` picks which libraries to ask (`meta`, `tiktok`, `linkedin`, `google`; default all four), `country` is an ISO2 code (default `US`) and `limit` caps ads per platform (default 30, max 100). Each platform that answers is billed its own rate (Meta 1, TikTok 1, Google 1-2, LinkedIn 6); a platform that errors is reported in `platforms[].status` and not billed. Ask only the platforms you need: `{"query": "running shoes", "platforms": ["meta"]}` costs 1 credit.

## Guardrails

- Every TikTok Ads call is **1 credit**.
- Never fabricate ad copy, brands, click-through figures, likes or landing pages. Only return what the API returned.
- `search` rows do not include a playable video. Do not claim a downloadable video from a search row.
- Video and cover URLs expire quickly - fetch promptly rather than storing the link.

## Failure handling

- `400` means an invalid request - most often `search` called with neither `keyword` nor `industry`. Fix and retry.
- `401` means the API key is invalid or missing. Check `SCAVIO_API_KEY`.
- `404` means the ad id was not found.
- On `ads/top`, a `400` is a country that is not in the list or an expired `cursor`, and it is not charged.
- `429` means rate or usage limit exceeded. Wait before retrying. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=tiktok-ad-library-api).
- `502` / `503` mean the source is temporarily unavailable - wait a few seconds and retry.
- If `SCAVIO_API_KEY` is not set, prompt the user to export it before continuing.
