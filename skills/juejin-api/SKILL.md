---
name: juejin-api
description: "Juejin API: the recommended article feed with title, excerpt, tags, author, and view, like, comment and bookmark counts. Juejin (juejin.cn) is a Chinese developer community and blog platform. 1 endpoint at 10 credits, structured JSON. No account on Juejin needed."
version: 1.0.0
tags: juejin, juejin-api, chinese-developers, china-tech, developer-blog, programming-articles, tech-articles, china-market, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/juejin-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=juejin-api
---

# Juejin API - Recommended Developer Articles

Juejin (juejin.cn) is a Chinese developer community and blog platform. This skill reads the recommended article feed with title, excerpt, tags, author, and view, like, comment and bookmark counts. The endpoint returns structured JSON, with no Juejin account.

## When to trigger

Use this skill when the user asks to:
- See which articles Juejin recommends to Chinese developers now
- Track topics and tags in the Chinese developer community

See also: `v2ex-api` and `zhihu-api` for Chinese developer discussion with full text.

## Limits to know first

- **One endpoint, one feed.** No search, no full article text, no comments.
- The feed ends after about three or four pages.
- It costs 10 credits a page, so read one page and stop unless the user needs more.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=juejin-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=juejin-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Juejin call costs 10 credits, so 50 credits cover 5 calls.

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
| `POST /api/v1/juejin/recommended` | 10 per page | Articles from the recommended feed of Juejin, a Chinese developer community, up to 18 a page: title, excerpt, author, tags, cover, and view, like, comment and bookmark counts. Later pages repeat some articles, so remove duplicates by id; the feed usually ends after three or four pages. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/recommended` without parameters for the first page; `cursor` for the next.
2. Remove duplicates by `id`: later pages repeat some articles.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `cursor` | no | `/recommended` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/juejin/recommended \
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
    "https://api.scavio.dev/api/v1/juejin/recommended",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Juejin does not show is `null`.

### `/recommended`

Body `{}`, one row of `articles`, abridged:

```json
{
  "id": "7720822665620865066",
  "url": "https://juejin.cn/post/7720822665620865066",
  "title": "Claude 这野心有点大啊，连编程语言都自己搞上了！",
  "excerpt": "你好，我是小 G。 Anthropic 最近开源了一门新的系统编程语言，叫 Rattle。 Claude 这野心有点大啊，连编程语言都自己搞上了。 先给大家看个 15 秒的动图。 挖掉一个方块，放上盏",
  "cover_url": null,
  "tags": [
    "GitHub",
    "AI编程"
  ],
  "view_count": 2367,
  "like_count": 22,
  "comment_count": 6,
  "bookmark_count": 13,
  "created_at": "2026-12-20T07:42:03Z"
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/recommended`**: `articles[]` {`id`, `url`, `title`, `excerpt`, `cover_url`, `tags[]`, `view_count`, `like_count`, `comment_count`, `bookmark_count`, `created_at`, `author` {`user_id`, `display_name`}}, `next_cursor`, `has_more`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals. Texts are returned as the site has them: translate for the user when it helps, and keep the original next to it.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Juejin has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=juejin-api).
- `502` / `503`: Juejin did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
