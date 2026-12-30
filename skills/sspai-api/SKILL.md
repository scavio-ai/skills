---
name: sspai-api
description: "SSPAI API: the articles recommended on the front page with title, excerpt, author, cover, like and comment counts, and whether an article is free to read. SSPAI (sspai.com) is a Chinese site with articles about apps, devices and productivity. 1 endpoint at 6 credits (12 from January 31, 2027), structured JSON. No account on SSPAI needed."
version: 1.0.0
tags: sspai, sspai-api, chinese-tech-media, china-tech, app-reviews, productivity, gadgets, tech-articles, china-market, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/sspai-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=sspai-api
---

# SSPAI API - Recommended Tech and App Articles

SSPAI (sspai.com) is a Chinese site with articles about apps, devices and productivity. This skill reads the articles recommended on the front page with title, excerpt, author, cover, like and comment counts, and whether an article is free to read. The endpoint returns structured JSON, with no SSPAI account.

## When to trigger

Use this skill when the user asks to:
- See which app, device and productivity articles SSPAI recommends now
- Follow Chinese tech media coverage of an app or a device

See also: `juejin-api`, `toutiao-api` and `wechat-official-accounts-api` for other Chinese publishing platforms.

## Limits to know first

- **One endpoint, one feed.** No search, no tags, no full article text.
- `is_free` is false for members-only articles.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=sspai-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=sspai-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every SSPAI call costs 6 credits (12 from January 31, 2027), so 50 credits cover 8 calls (4 from that date).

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

| Endpoint | Credits | What it returns |
|---|---|---|
| `POST /api/v1/sspai/recommended` | 6 per page (12 from January 31, 2027) | Articles recommended on the front page of SSPAI, a Chinese site about apps, devices and productivity, about 10 a page: title, excerpt, author, cover, like and comment counts, and whether the article is free to read. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/recommended` without parameters for the first page of about 10 articles; `cursor` for the next.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `cursor` | no | `/recommended` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/sspai/recommended \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/sspai/recommended",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value SSPAI does not show is `null`.

### `/recommended`

Body `{}`, one row of `articles`, abridged:

```json
{
  "id": "121233",
  "url": "https://sspai.com/post/121233",
  "title": "社区速递 171｜iPhone Duo、宜家星星灯与派友们的年度使用数据",
  "excerpt": "除了首页时间流和侧栏的精选展位，少数派Matrix社区还有很多优秀内容因条件所限无法得到有效曝光，因此我们决定重启Matrix周报，并在此基础上添加更多社区内容、作者投稿新玩意呈现给大家。上周社区速递 ...",
  "cover_url": "https://cdnfile.sspai.com/2026/6/30/article/831096df-1239-9d40-8cb1-c42319e8f9f3.png",
  "like_count": 0,
  "comment_count": 0,
  "is_free": true,
  "created_at": "2026-12-22T09:03:00Z"
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/recommended`**: `articles[]` {`id`, `url`, `title`, `excerpt`, `cover_url`, `like_count`, `comment_count`, `is_free`, `created_at`, `author` {`username`, `display_name`, `avatar_url`}}, `next_cursor`, `has_more`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals. Texts are returned as the site has them: translate for the user when it helps, and keep the original next to it.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: SSPAI has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=sspai-api).
- `502` / `503`: SSPAI did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
