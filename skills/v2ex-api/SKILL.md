---
name: v2ex-api
description: "V2EX API: today's hot topics, the newest topics of a node, one topic in full, and member profiles. V2EX (v2ex.com) is a Chinese-language community of developers and designers; its boards are called nodes. 4 endpoints, 1, 4, 5 or 6 credits each (1, 9, 11 or 12 from January 31, 2027), structured JSON. No account on V2EX needed."
version: 1.0.0
tags: v2ex, v2ex-api, chinese-developers, china-tech, developer-community, forum, hot-topics, trending, china-market, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/v2ex-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=v2ex-api
---

# V2EX API - Hot Topics, Node Posts, Topics, Profiles

V2EX (v2ex.com) is a Chinese-language community of developers and designers; its boards are called nodes. This skill reads today's hot topics, the newest topics of a node, one topic in full, and member profiles. All 4 endpoints return structured JSON, with no V2EX account.

## When to trigger

Use this skill when the user asks to:
- See what Chinese developers discuss today on V2EX
- Read the newest topics of a node such as python, jobs or apple
- Read one V2EX topic in full

See also: `juejin-api`, `nodeseek-api` and `zhihu-api` for other Chinese communities.

## Limits to know first

- **No replies.** `comment_count` is there, the replies are not.
- No search and no site-wide newest list.
- The two lists give about 10 topics each and have no further pages.
- A topic, member or node that does not exist answers an unbilled `503`, not a `404`.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=v2ex-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=v2ex-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. V2EX calls cost 1 to 6 credits (1 to 12 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/v2ex/trending` | 5 (11 from January 31, 2027) | Today's hot topics on V2EX, about 10 in one answer, with the full text, node, author and reply count. |
| `POST /api/v1/v2ex/node/posts` | 6 (12 from January 31, 2027) | The newest topics in one V2EX node (its name for a board), about 10 in one answer, with the full text, author and reply count. |
| `POST /api/v1/v2ex/post` | 1 | One V2EX topic: title, full text, node, author, reply count, and when it was posted and last edited. |
| `POST /api/v1/v2ex/profile` | 4 (9 from January 31, 2027) | A V2EX member: member number, avatar and join date. The bio, website, GitHub, Twitter and location are filled only when the member gave them. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/trending` for today's hot topics or `/node/posts` with `node` for one board; both already carry the full text.
2. `/post` with a topic's `url` refreshes one topic for 1 credit instead of 5 or 6 (11 or 12 from January 31, 2027).

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `node` | yes | `/node/posts` | Node slug as in v2ex.com/go/python, e.g. python, jobs, create, apple. Example: `python` |
| `url` | yes | `/post` | Topic link, or its number. Example: `https://www.v2ex.com/t/1266501` |
| `username` | yes | `/profile` | V2EX username or profile link. Example: `Livid` |

`/trending` takes no parameters: send `{}`.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/v2ex/trending \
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
    "https://api.scavio.dev/api/v1/v2ex/trending",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value V2EX does not show is `null`.

### `/trending`

Body `{}`, one row of `posts`, abridged:

```json
{
  "id": "1266501",
  "url": "https://www.v2ex.com/t/1266501",
  "title": "年底最让人感动的 prompt",
  "text": "发给你的 ai，你会回来感谢我的[爱心] 「2026 年快要结束了，请给我写一封信吧。 我们已经认识了很久，这一年里，你也见过许多不同状态下的我。 我想知道，在今年即将结束的时候，你有什么想对我说的话。 可以是你对我的观...",
  "node": {
    "slug": "share",
    "name": "分享发现"
  },
  "comment_count": 259,
  "created_at": "2026-12-22T01:14:06Z",
  "updated_at": "2026-12-22T01:14:06Z"
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/trending`**: `posts[]` {`id`, `url`, `title`, `text`, `node` {`slug`, `name`}, `comment_count`, `created_at`, `updated_at`, `author` {`user_id`, `username`, `avatar_url`}}.
- **`/node/posts`**: `posts[]` {`id`, `url`, `title`, `text`, `node` {`slug`, `name`}, `comment_count`, `created_at`, `updated_at`, `author` {`user_id`, `username`, `avatar_url`}}.
- **`/post`**: `id`, `url`, `title`, `text`, `node` {`slug`, `name`}, `comment_count`, `created_at`, `updated_at`, `author` {`user_id`, `username`, `avatar_url`}.
- **`/profile`**: `user_id`, `username`, `bio`, `url`, `avatar_url`, `website`, `github`, `twitter`, `location`, `created_at`. Empty in our capture: `website`, `github`, `twitter`, `location`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals. Texts are returned as the site has them: translate for the user when it helps, and keep the original next to it.

## Failure handling

- `400`: a missing or malformed parameter. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: V2EX has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=v2ex-api).
- `502` / `503`: V2EX did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
