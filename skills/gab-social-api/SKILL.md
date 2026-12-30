---
name: gab-social-api
description: "Gab Social API: account profiles, an account's latest posts, one post, and the replies to it, with like, repost and reply counts. Gab (gab.com) is a US social network for short posts. 4 endpoints, 1 credit each (2 from January 31, 2027), structured JSON. No account on Gab needed."
version: 1.0.0
tags: gab, gab-api, gab-social, gab-social-api, us-politics, political-monitoring, posts, replies, social-listening, research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/gab-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=gab-social-api
---

# Gab Social API - Profiles, Posts, Replies

Gab (gab.com) is a US social network for short posts. This skill reads account profiles, an account's latest posts, one post, and the replies to it, with like, repost and reply counts. All 4 endpoints return structured JSON, with no Gab account.

## When to trigger

Use this skill when the user asks to:
- Read the latest posts of a Gab account
- Get the engagement counts of a Gab post
- Read the replies to a Gab post

See also: `truth-social-api`, `twitter-scraper-api` and `bluesky-api` for the same work on other networks.

## Limits to know first

- **Only an account's latest posts**, usually 8. Older posts are not available.
- `/post/comments` returns up to 20 replies and has no further pages.
- For some accounts Gab shows only name, bio and avatar; the counts are null then.
- A `404` on `/profile` is not always final: try once more before you say an account does not exist.
- **No search.** Calls take 7 to 40 seconds.
- When Gab is slow, a call fails with an unbilled `503` after about 80 seconds: try again.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=gab-social-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=gab-social-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Gab call costs 1 credit (2 from January 31, 2027), so 50 credits cover 50 calls (25 from that date).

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
| `POST /api/v1/gab/profile` | 1 (2 from January 31, 2027) | A Gab account: name, bio, avatar, follower, following and post counts, and when it joined. For some accounts Gab shows only the name, bio and avatar; the other fields are then null. |
| `POST /api/v1/gab/user/posts` | 1 (2 from January 31, 2027) | An account's latest posts, usually 8, with like, repost and reply counts. Older posts are not available. |
| `POST /api/v1/gab/post` | 1 (2 from January 31, 2027) | One Gab post: text, media, author, and like, repost and reply counts. |
| `POST /api/v1/gab/post/comments` | 1 (2 from January 31, 2027) | Replies to a Gab post, up to 20, with their like, repost and reply counts. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/user/posts` with `username` for the latest posts, then `/post` or `/post/comments` with a post's `url`.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `username` | yes | `/profile`, `/user/posts` | Gab username, with or without @, or a profile link. Example: `gab` |
| `url` | yes | `/post`, `/post/comments` | Link of a Gab post. Example: `https://gab.com/gab/posts/117649313363174874` |

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/gab/user/posts \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "gab"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/gab/user/posts",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"username": "gab"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Gab does not show is `null`.

### `/user/posts`

Body `{"username": "gab"}`, one row of `posts`, abridged:

```json
{
  "id": "117649313363174874",
  "url": "https://gab.com/gab/posts/117649313363174874",
  "text": "Check out the God Is My Strength Hoodie from the shop! https:// shop.dissenter.com/product/god-is-my-strength...",
  "created_at": "2026-11-20T14:47:35Z",
  "like_count": 11,
  "repost_count": 2,
  "reply_count": 1,
  "media_urls": [],
  "author": {
    "username": "gab",
    "display_name": "gab"
  }
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/profile`**: `user_id`, `username`, `display_name`, `bio`, `url`, `avatar_url`, `banner_url`, `follower_count`, `following_count`, `post_count`, `is_verified`, `is_pro`, `created_at`.
- **`/user/posts`**: `posts[]` {`id`, `url`, `text`, `created_at`, `like_count`, `repost_count`, `reply_count`, `media_urls[]`, `author` {`username`, `display_name`}}. Empty in our capture: `posts[].media_urls`.
- **`/post`**: `id`, `url`, `text`, `created_at`, `like_count`, `repost_count`, `reply_count`, `media_urls[]`, `author` {`username`, `display_name`}. Empty in our capture: `media_urls`.
- **`/post/comments`**: `comments[]` {`id`, `url`, `text`, `created_at`, `like_count`, `repost_count`, `reply_count`, `media_urls[]`, `author` {`username`, `display_name`}}. Empty in our capture: `comments[].media_urls`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Gab has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=gab-social-api).
- `502` / `503`: Gab did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
