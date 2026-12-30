---
name: deviantart-api
description: "DeviantArt API: keyword search, popular works by category, an artist's gallery, one work with its tags and counts, and artist profiles. DeviantArt (deviantart.com) is a community where artists publish digital art, drawings, photography and writing. 5 endpoints, 1 or 2 credits each (2 or 4 from January 31, 2027), structured JSON. No account on DeviantArt needed."
version: 1.0.0
tags: deviantart, deviantart-api, digital-art, artwork, artists, art-search, illustration, photography, fan-art, creative, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/deviantart-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=deviantart-api
---

# DeviantArt API - Art Search, Popular Works, Galleries, Artists

DeviantArt (deviantart.com) is a community where artists publish digital art, drawings, photography and writing. This skill reads keyword search, popular works by category, an artist's gallery, one work with its tags and counts, and artist profiles. All 5 endpoints return structured JSON, with no DeviantArt account.

## When to trigger

Use this skill when the user asks to:
- Search DeviantArt for works by keyword and category
- See popular works
- Read an artist's gallery or profile
- Get the views, favorites and tags of one work

See also: `behance-api`, `dribbble-api` and `pinterest-api` for other design and image sources.

## Limits to know first

- **The list calls are slow:** 15 to 28 seconds measured.
- Lists carry no counts or tags; `/post` has them.
- `/popular` with a `category` also returns works of earlier years.
- Image links are signed and can expire: download soon. Some works have no image link.
- Artists keep the copyright of their works: the API gives no licence to reuse them.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=deviantart-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=deviantart-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. DeviantArt calls cost 1 to 2 credits (2 to 4 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/deviantart/search` | 1 per page (2 from January 31, 2027) | Works that match a keyword, 30 a page, with title, description, image links and the artist. |
| `POST /api/v1/deviantart/popular` | 1 per page (2 from January 31, 2027) | Popular works on DeviantArt, up to 30 a page. With a category, the list also holds works from earlier years. |
| `POST /api/v1/deviantart/user/posts` | 1 per page (2 from January 31, 2027) | The newest works in an artist's gallery, 30 a page and up to 100. |
| `POST /api/v1/deviantart/post` | 2 (4 from January 31, 2027) | One work: image links, size, tags, content rating, and view, favorite, comment and download counts. |
| `POST /api/v1/deviantart/profile` | 2 (4 from January 31, 2027) | An artist or group: tagline, avatar, watcher, watching and work counts, page views, favorites and when the account was created. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/search` or `/popular`, optionally with `category`.
2. `/post` with a work's `url` for tags, content rating, and view, favorite, comment and download counts (2 credits, 4 from January 31, 2027).
3. `/profile` for the artist, `/user/posts` for the gallery.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `keyword` | yes | `/search` | What to search for. Example: `landscape` |
| `category` | no | `/search`, `/popular` | Only works of this category. Default all. One of `digital_art`, `traditional_art`, `photography`, `fan_art`, `literature`, `film_animation`, `designs` |
| `username` | yes | `/user/posts`, `/profile` | DeviantArt username, with or without @, or a profile link. Example: `yuumei` |
| `url` | yes | `/post` | Link of a DeviantArt artwork (deviantart.com/<artist>/art/...). Example: `https://www.deviantart.com/yuumei/art/Star-Projector-Kickstarter-now-live%21-1322836704` |
| `cursor` | no | `/search`, `/popular`, `/user/posts` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/deviantart/profile \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "yuumei"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/deviantart/profile",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"username": "yuumei"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value DeviantArt does not show is `null`.

### `/profile`

Body `{"username": "yuumei"}`, `data`, abridged:

```json
{
  "user_id": "391409",
  "username": "yuumei",
  "url": "https://www.deviantart.com/yuumei",
  "tagline": "She who must not be named",
  "avatar_url": "https://a.deviantart.net/avatars-big/y/u/yuumei.jpg?6",
  "user_type": "senior",
  "is_group": false,
  "follower_count": 398508,
  "following_count": 196,
  "post_count": 852,
  "view_count": 22807186,
  "favorite_count": 2560,
  "comment_count": 36191,
  "created_at": "2003-04-18T04:32:35Z"
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/search`**: `posts[]` {`id`, `url`, `title`, `description`, `image_url`, `thumbnail_url`, `created_at`, `author` {`username`, `display_name`, `url`, `avatar_url`}}, `next_cursor`, `has_more`.
- **`/popular`**: `posts[]` {`id`, `url`, `title`, `description`, `image_url`, `thumbnail_url`, `created_at`, `author` {`username`, `display_name`, `url`, `avatar_url`}}, `next_cursor`, `has_more`.
- **`/user/posts`**: `posts[]` {`id`, `url`, `title`, `description`, `image_url`, `thumbnail_url`, `created_at`, `author` {`username`, `display_name`, `url`, `avatar_url`}}, `next_cursor`, `has_more`.
- **`/post`**: `id`, `url`, `title`, `description`, `image_url`, `thumbnail_url`, `created_at`, `author` {`username`, `display_name`, `url`, `avatar_url`}, `width`, `height`, `content_rating`, `tags[]`, `view_count`, `like_count`, `comment_count`, `download_count`. Empty in our capture: `description`, `author.display_name`, `author.avatar_url`.
- **`/profile`**: `user_id`, `username`, `url`, `tagline`, `avatar_url`, `user_type`, `is_group`, `follower_count`, `following_count`, `post_count`, `view_count`, `favorite_count`, `comment_count`, `created_at`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: DeviantArt has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=deviantart-api).
- `502` / `503`: DeviantArt did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
