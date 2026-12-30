---
name: lemmy-api
description: "Lemmy API: post search by keyword, a server's feed, the posts of a community, and the comments on them, with votes and comment counts. Lemmy is a federated link and discussion network: many servers (lemmy.world, lemmy.ml and others) that share communities and posts. 4 endpoints, 1 credit each (2 from January 31, 2027), structured JSON. No account on Lemmy needed."
version: 1.0.0
tags: lemmy, lemmy-api, fediverse, lemmy-world, federated, reddit-alternative, communities, posts, comments, social-listening, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/lemmy-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=lemmy-api
---

# Lemmy API - Post Search, Feed, Community Posts, Comments

Lemmy is a federated link and discussion network: many servers (lemmy.world, lemmy.ml and others) that share communities and posts. This skill reads post search by keyword, a server's feed, the posts of a community, and the comments on them, with votes and comment counts. All 4 endpoints return structured JSON, with no Lemmy account.

## When to trigger

Use this skill when the user asks to:
- Search Lemmy for posts about a topic or a product
- Read the feed of a Lemmy server
- Follow one community, such as technology or linux@lemmy.ml
- Collect comments from a community

See also: `reddit-search-api`, `lobsters-api` and `mastodon-api` for related networks.

## Limits to know first

- **Every answer is the network as one server sees it** (`instance`, default lemmy.world), not all servers.
- `id` can be null for posts from another server; `url` identifies a post.
- `time_range` works only with `sort: top`.
- **No call for the comments of one chosen post.** `/community/comments` takes them from the community's posts in the order of `sort` (default `most_comments`), so a first page can come from one large, old post.
- A community that does not exist answers an unbilled `503`, not a `404`.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=lemmy-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=lemmy-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Lemmy call costs 1 credit (2 from January 31, 2027), so 50 credits cover 50 calls (25 from that date).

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
| `POST /api/v1/lemmy/search` | 1 per page (2 from January 31, 2027) | Posts that match a keyword, as seen from one Lemmy server, 20 a page, with score, votes and comment count. |
| `POST /api/v1/lemmy/feed` | 1 per page (2 from January 31, 2027) | Posts from all communities a Lemmy server knows, 20 a page. |
| `POST /api/v1/lemmy/community/posts` | 1 per page (2 from January 31, 2027) | Posts of one community, 20 a page, with score, votes and comment count. |
| `POST /api/v1/lemmy/community/comments` | 1 per page (2 from January 31, 2027) | Comments on the posts of one community, 10 a page. Each comment carries its votes, its depth and the post it belongs to. sort orders the posts the comments are taken from. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/search` with `keyword`, or `/community/posts` with `community` (`name@server` for a community of another server).
2. `sort: top` together with `time_range` gives the best posts of a period.
3. `/community/comments` for the comments on a community's posts.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `keyword` | yes | `/search` | What to search for. Example: `linux` |
| `instance` | no | `/search`, `/feed`, `/community/posts`, `/community/comments` | Lemmy server to read from. Default lemmy.world. Example: `lemmy.world` |
| `sort` | no | `/search`, `/community/posts` | Order of the posts. Default hot. One of `hot`, `active`, `new`, `top`, `most_comments`, `new_comments` |
| `time_range` | no | `/search`, `/feed`, `/community/posts`, `/community/comments` | Period for sort top. Default week. One of `hour`, `6_hours`, `12_hours`, `day`, `week`, `month`, `3_months`, `6_months`, `9_months`, `year`, `all` |
| `sort` | no | `/feed` | Order of the posts. Default active. One of `hot`, `active`, `new`, `top`, `most_comments`, `new_comments` |
| `community` | yes | `/community/posts`, `/community/comments` | Community name, name@server for a community of another server, or a community link. Example: `technology` |
| `sort` | no | `/community/comments` | Order of the posts. Default most_comments. One of `hot`, `active`, `new`, `top`, `most_comments`, `new_comments` |
| `cursor` | no | `/search`, `/feed`, `/community/posts`, `/community/comments` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/lemmy/community/posts \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"community": "linux@lemmy.ml", "sort": "top", "time_range": "6_months"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/lemmy/community/posts",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"community": "linux@lemmy.ml", "sort": "top", "time_range": "6_months"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Lemmy does not show is `null`.

### `/community/posts`

Body `{"community": "linux@lemmy.ml", "sort": "top", "time_range": "6_months"}`, one row of `posts`, abridged:

```json
{
  "id": "53335678",
  "url": "https://lemmy.world/post/53335678",
  "title": "Where there's a will...",
  "text": "2024 Kia EV6, stock head unit. Edit with some quick notes because I didn't realize this blew up: This is *NOT*...",
  "external_url": "https://lemmy.world/pictrs/image/50f12322-ad65-4726-a06e-cc477d6f70e5.jpeg",
  "external_title": null,
  "thumbnail_url": "https://lemmy.world/pictrs/image/1fa1f77d-d657-4f92-9d9f-897fcef7b4aa.jpeg",
  "created_at": "2026-10-19T15:17:16Z",
  "updated_at": "2026-10-19T18:52:20Z",
  "score": 1000,
  "upvote_count": 1008,
  "downvote_count": 8,
  "comment_count": 135,
  "is_nsfw": false,
  "is_locked": false,
  "is_featured": false,
  "community": {
    "name": "linux",
    "url": "https://lemmy.ml/c/linux"
  }
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/search`**: `posts[]` {`id`, `url`, `title`, `text`, `external_url`, `external_title`, `thumbnail_url`, `created_at`, `updated_at`, `score`, `upvote_count`, `downvote_count`, `comment_count`, `is_nsfw`, `is_locked`, `is_featured`, `community` {`name`, `url`}, `author` {`username`, `url`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].updated_at`.
- **`/feed`**: `posts[]` {`id`, `url`, `title`, `text`, `external_url`, `external_title`, `thumbnail_url`, `created_at`, `updated_at`, `score`, `upvote_count`, `downvote_count`, `comment_count`, `is_nsfw`, `is_locked`, `is_featured`, `community` {`name`, `url`}, `author` {`username`, `url`}}, `next_cursor`, `has_more`.
- **`/community/posts`**: `posts[]` {`id`, `url`, `title`, `text`, `external_url`, `external_title`, `thumbnail_url`, `created_at`, `updated_at`, `score`, `upvote_count`, `downvote_count`, `comment_count`, `is_nsfw`, `is_locked`, `is_featured`, `community` {`name`, `url`}, `author` {`username`, `url`}}, `next_cursor`, `has_more`.
- **`/community/comments`**: `comments[]` {`id`, `parent_id`, `depth`, `text`, `created_at`, `score`, `upvote_count`, `downvote_count`, `is_deleted`, `author` {`username`, `url`}, `post` {`url`, `title`, `community`}}, `next_cursor`, `has_more`. Empty in our capture: `comments[].parent_id`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Lemmy has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=lemmy-api).
- `502` / `503`: Lemmy did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
