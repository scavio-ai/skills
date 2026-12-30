---
name: tumblr-api
description: "Tumblr API: blog profiles, a blog's posts with full text, tags and note count, and public posts under a tag, filtered by post type. Tumblr (tumblr.com) is a blogging network where people post, tag and reblog text, photos, videos and links. 3 endpoints, 1 or 9 credits each (2 or 19 from January 31, 2027), structured JSON. No account on Tumblr needed."
version: 1.0.0
tags: tumblr, tumblr-api, tumblr-scraper, blogs, microblog, tag-search, fandom, notes, social-listening, content-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/tumblr-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=tumblr-api
---

# Tumblr API - Blog Posts, Tag Search, Note Counts

Tumblr (tumblr.com) is a blogging network where people post, tag and reblog text, photos, videos and links. This skill reads blog profiles, a blog's posts with full text, tags and note count, and public posts under a tag, filtered by post type. All 3 endpoints return structured JSON, with no Tumblr account.

## When to trigger

Use this skill when the user asks to:
- Read a Tumblr blog's posts
- Find Tumblr posts under a tag
- Follow a fandom or a trend by tag
- Check when a blog last posted

See also: `pinterest-api` and `reddit-search-api` for other interest communities.

## Limits to know first

- **No follower counts:** Tumblr does not publish them.
- `note_count` is likes, reblogs and replies together.
- Posts carry no media links.
- With `post_type` each page of 20 is filtered to that type, so it can hold fewer posts or none. Follow `next_cursor`.
- Post lists cost 9 credits a page (19 from January 31, 2027). There is no keyword search, only tags.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=tumblr-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=tumblr-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Tumblr calls cost 1 to 9 credits (2 to 19 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/tumblr/profile` | 1 (2 from January 31, 2027) | A Tumblr blog: name, description, link and the time of its latest post. Tumblr does not publish follower counts. |
| `POST /api/v1/tumblr/user/posts` | 9 per page (19 from January 31, 2027) | A blog's posts, newest first, up to 20 a page, with full text, tags, type and note count. Notes are likes, reblogs and replies together. |
| `POST /api/v1/tumblr/tag` | 9 per page (19 from January 31, 2027) | Public posts that carry a tag, newest first, up to 20 a page, with full text, tags, type and note count. Notes are likes, reblogs and replies together. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/tag` with `tag` for public posts under a tag, optionally `post_type`.
2. `/profile` (1 credit, 2 from January 31, 2027) for `latest_post_at` before you spend 9 credits (19 from that date) on `/user/posts`.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `username` | yes | `/profile`, `/user/posts` | Blog name, or a blog link such as https://nasa.tumblr.com. Example: `nasa` |
| `post_type` | no | `/user/posts`, `/tag` | Keep only posts of this type. Each page of 20 is filtered, so it holds fewer posts, sometimes none: follow next_cursor. All types when left out. One of `text`, `photo`, `video`, `quote`, `link`, `audio` |
| `tag` | yes | `/tag` | Tag, with or without #. Example: `nasa` |
| `cursor` | no | `/user/posts`, `/tag` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/tumblr/profile \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "nasa"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/tumblr/profile",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"username": "nasa"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Tumblr does not show is `null`.

### `/profile`

Body `{"username": "nasa"}`, `data`, abridged:

```json
{
  "username": "nasa",
  "display_name": "NASA",
  "bio": "Explore the universe and discover our home planet with the official NASA Tumblr account",
  "url": "https://nasa.tumblr.com/",
  "latest_post_at": "2026-12-17T17:20:08Z"
}
```

### `/user/posts`

Body `{"username": "nasa"}`, one row of `posts`, abridged:

```json
{
  "id": "836268728316559360",
  "url": "https://nasa.tumblr.com/post/836268728316559360/adopt-a-pixel-from-the-carina-nebula-complex",
  "type": "photo",
  "text": "Adopt a Pixel from the Carina Nebula Complex These are three pixels that have been adopted — what color will y...",
  "tags": [
    "NASA",
    "astronomy"
  ],
  "note_count": 1701,
  "created_at": "2026-12-17T17:20:07Z",
  "author": {
    "username": "nasa",
    "display_name": "NASA",
    "url": "https://nasa.tumblr.com/"
  }
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/profile`**: `username`, `display_name`, `bio`, `url`, `latest_post_at`.
- **`/user/posts`**: `posts[]` {`id`, `url`, `type`, `text`, `tags[]`, `note_count`, `created_at`, `author` {`username`, `display_name`, `url`}}, `next_cursor`, `has_more`.
- **`/tag`**: `posts[]` {`id`, `url`, `type`, `text`, `tags[]`, `note_count`, `created_at`, `author` {`username`, `display_name`, `url`}}, `next_cursor`, `has_more`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Tumblr has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=tumblr-api).
- `502` / `503`: Tumblr did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
