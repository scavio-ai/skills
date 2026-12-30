---
name: nodeseek-api
description: "NodeSeek API: the newest posts, posts by category, one post in full, its replies, and user profiles. NodeSeek (nodeseek.com) is a Chinese forum about servers, hosting and network tools. 5 endpoints, 1 or 4 credits each (1 or 9 from January 31, 2027), structured JSON. No account on NodeSeek needed."
version: 1.0.0
tags: nodeseek, nodeseek-api, vps, hosting, chinese-forum, server-deals, china-tech, forum, discussions, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/nodeseek-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=nodeseek-api
---

# NodeSeek API - Posts, Categories, Replies, Profiles

NodeSeek (nodeseek.com) is a Chinese forum about servers, hosting and network tools. This skill reads the newest posts, posts by category, one post in full, its replies, and user profiles. All 5 endpoints return structured JSON, with no NodeSeek account.

## When to trigger

Use this skill when the user asks to:
- Read the newest NodeSeek posts about servers and hosting
- Watch the trade category for VPS offers
- Read one NodeSeek post with its replies

See also: `lowendtalk-api` for the English-language hosting forum.

## Limits to know first

- `/category/posts` lists title, author and category only: `excerpt` and `created_at` come back null. `/post` has them.
- Category pages can overlap by a few posts: remove duplicates by `id`.
- `/latest` reaches back 100 posts.
- `comment_count` of a post is filled only when all replies fit on one page.
- **No keyword search.**
- A post that does not exist answers an unbilled `503`; a missing user is a `404`.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=nodeseek-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=nodeseek-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. NodeSeek calls cost 1 to 4 credits (1 to 9 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/nodeseek/latest` | 1 per page | The newest posts across NodeSeek, a Chinese forum about servers and hosting, 20 a page and up to 100 in total, with title, excerpt, category, author and date. |
| `POST /api/v1/nodeseek/category/posts` | 1 per page | Posts in one NodeSeek category in the site's order, about 100 a page, pinned posts first. NodeSeek lists only title, author and category here: excerpt and created_at are usually null, and the post endpoint has the full text and date. Pages can overlap by a few posts, so remove duplicates by id. |
| `POST /api/v1/nodeseek/post` | 1 | One NodeSeek post: title, full text, category, author, date, and view and like counts. comment_count is filled only when all replies fit on one page. |
| `POST /api/v1/nodeseek/post/comments` | 1 per page | Replies to a NodeSeek post in floor order, up to 10 a page, with the text, like count and author. The opening post is not among them. |
| `POST /api/v1/nodeseek/profile` | 4 (9 from January 31, 2027) | A NodeSeek user by number: name, bio, level, coin and stardust balances, post, comment, follower and following counts, roles and join date. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/latest` for the newest posts with an excerpt, `/category/posts` with `category` for one board.
2. `/post` with a post's `url` for the full text, `/post/comments` for the replies, 10 a page.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `category` | yes | `/category/posts` | Category slug as in nodeseek.com/categories/trade, e.g. trade, daily, info. Example: `trade` |
| `url` | yes | `/post`, `/post/comments` | Post link, or its number. Example: `https://www.nodeseek.com/post-1148004-1` |
| `user_id` | yes | `/profile` | User number (author.user_id of a post or comment), or a user page link. Example: `1` |
| `cursor` | no | `/latest`, `/category/posts`, `/post/comments` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/nodeseek/latest \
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
    "https://api.scavio.dev/api/v1/nodeseek/latest",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value NodeSeek does not show is `null`.

### `/latest`

Body `{}`, one row of `posts`, abridged:

```json
{
  "id": "1148009",
  "url": "https://www.nodeseek.com/post-1148009-1",
  "title": "8块钱出 Centrixnodes 月付0.64刀 1C1G 10GB 10Gbps 20TB流量",
  "excerpt": "12.29到期，已免费升级10G口，ns邮箱push出",
  "category": {
    "slug": "trade",
    "name": null
  },
  "created_at": "2026-12-22T09:44:48Z"
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/latest`**: `posts[]` {`id`, `url`, `title`, `excerpt`, `category` {`slug`, `name`}, `created_at`, `author` {`username`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].category.name`.
- **`/category/posts`**: `posts[]` {`id`, `url`, `title`, `excerpt`, `category` {`slug`, `name`}, `created_at`, `author` {`username`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].excerpt`, `posts[].category.slug`, `posts[].created_at`.
- **`/post`**: `id`, `url`, `title`, `text`, `category` {`slug`, `name`}, `view_count`, `like_count`, `comment_count`, `created_at`, `author` {`user_id`, `username`}.
- **`/post/comments`**: `comments[]` {`id`, `post_id`, `floor`, `text`, `like_count`, `created_at`, `author` {`user_id`, `username`, `avatar_url`}}, `next_cursor`, `has_more`.
- **`/profile`**: `user_id`, `username`, `bio`, `url`, `level`, `coins`, `stardust`, `post_count`, `comment_count`, `follower_count`, `following_count`, `is_admin`, `roles[]`, `created_at`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals. Texts are returned as the site has them: translate for the user when it helps, and keep the original next to it.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: NodeSeek has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=nodeseek-api).
- `502` / `503`: NodeSeek did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
