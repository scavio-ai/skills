---
name: snapchat-api
description: "Snapchat API: public profiles with subscriber counts, the snaps in a current public story, a profile's latest Spotlight videos, and one Spotlight video with its counts. Snapchat is a photo and video app; this skill reads its public profiles, public stories and Spotlight videos. 4 endpoints, 1 credit each (2 from January 31, 2027), structured JSON. No account on Snapchat needed."
version: 1.0.0
tags: snapchat, snapchat-api, snapchat-scraper, snapchat-stories, spotlight, public-profiles, short-video, influencer-marketing, creator-data, brand-monitoring, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/snapchat-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=snapchat-api
---

# Snapchat API - Public Profiles, Stories, Spotlight Videos

Snapchat is a photo and video app; this skill reads its public profiles, public stories and Spotlight videos. This skill reads public profiles with subscriber counts, the snaps in a current public story, a profile's latest Spotlight videos, and one Spotlight video with its counts. All 4 endpoints return structured JSON, with no Snapchat account.

## When to trigger

Use this skill when the user asks to:
- Look up a brand's or a creator's public Snapchat profile and subscriber count
- Read the snaps in a public story
- List a profile's latest Spotlight videos
- Get the views and shares of one Spotlight video

See also: `tiktok-scraper-api` and `instagram-scraper-api` for other short-video networks.

## Limits to know first

- **Public profiles only.** Private accounts and friends-only stories cannot be read.
- `/user/stories` can be empty even when a profile says `has_story: true`; an empty answer is free.
- **Rows of `/user/posts` carry no `id`, `url`, duration or share count**, and a view count on some rows only, so they cannot be passed to `/post`.
- `text` on `/user/posts` is Snapchat's description of the clip. Story rows carry no date.
- No search and no comments.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=snapchat-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=snapchat-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Snapchat call costs 1 credit (2 from January 31, 2027), so 50 credits cover 50 calls (25 from that date).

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
| `POST /api/v1/snapchat/profile` | 1 (2 from January 31, 2027) | A public Snapchat profile: name, bio, subscriber count, verification, category, website, images, related accounts, and how many lenses, highlights and Spotlight videos it shows. |
| `POST /api/v1/snapchat/user/stories` | 1 (2 from January 31, 2027) | The snaps in a profile's current public story, with media and thumbnail links. Empty when the profile has no public story to show. |
| `POST /api/v1/snapchat/user/posts` | 1 (2 from January 31, 2027) | The latest Spotlight videos on a profile in one answer, newest first, with description, date, media links and view counts where Snapchat shows them. |
| `POST /api/v1/snapchat/post` | 1 (2 from January 31, 2027) | One Spotlight video by link: text, hashtags, view and share counts, duration, date, author and media links. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/profile` with `username` for the subscriber count and what the profile shows.
2. `/user/stories` for the current public story, `/user/posts` for the latest Spotlight videos.
3. `/post` with a Spotlight link the user already has, for its view and share counts.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `username` | yes | `/profile`, `/user/stories`, `/user/posts` | Snapchat username of a public profile, with or without @, or a profile link. Example: `nba` |
| `url` | yes | `/post` | Link of a Spotlight video. Example: `https://www.snapchat.com/@nba/spotlight/W7_EDlXWTBiXAEEniNoMPwAAYbGh5aGVzc3JiAZat0fvOAZataWKlAAAAAw` |

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/snapchat/profile \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "nba"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/snapchat/profile",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"username": "nba"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Snapchat does not show is `null`.

### `/profile`

Body `{"username": "nba"}`, `data`, abridged:

```json
{
  "id": "ea71b19b-5eb1-4dda-afb8-13ced485f180",
  "username": "nba",
  "display_name": "NBA",
  "bio": "30 teams, 1 goal.",
  "url": "https://www.snapchat.com/add/nba",
  "website": "https://nba.com/",
  "address": null,
  "category": "business-group",
  "subcategory": "sports-league",
  "is_verified": true,
  "has_story": true,
  "subscriber_count": 3545800,
  "lens_count": 16,
  "highlight_count": 24,
  "spotlight_count": 32,
  "avatar_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvQ1dyd2o4SjBGQ0ZESzZzdkk5WUJiP2JvPUVna3lB...",
  "banner_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvRE5BQXJzZ0JFUWhSazlndVA5d1FmP2JvPUVna3lB...",
  "snapcode_url": "https://gcp.api.snapchat.com/web/deeplink/snapcode?username=nba&type=SVG&bitmoji=enable",
  "related_accounts": [
    "warriors",
    "nfl"
  ],
  "created_at": "2018-05-17T22:48:15Z"
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/profile`**: `id`, `username`, `display_name`, `bio`, `url`, `website`, `address`, `category`, `subcategory`, `is_verified`, `has_story`, `subscriber_count`, `lens_count`, `highlight_count`, `spotlight_count`, `avatar_url`, `banner_url`, `snapcode_url`, `related_accounts[]`, `created_at`. Empty in our capture: `address`.
- **`/user/stories`**: `stories[]` {`id`, `story_id`, `story_title`, `media_url`, `thumbnail_url`, `created_at`, `author` {`username`, `display_name`, `url`}}. Empty in our capture: `stories[].created_at`.
- **`/user/posts`**: `posts[]` {`id`, `url`, `title`, `text`, `media_url`, `thumbnail_url`, `duration_ms`, `view_count`, `share_count`, `comment_count`, `created_at`, `author` {`username`, `display_name`, `url`}}. Empty in our capture: `posts[].id`, `posts[].url`, `posts[].title`, `posts[].duration_ms`, `posts[].share_count`, `posts[].comment_count`, `posts[].author.display_name`, `posts[].author.url`.
- **`/post`**: `id`, `url`, `text`, `hashtags[]`, `media_url`, `thumbnail_url`, `duration_ms`, `view_count`, `share_count`, `created_at`, `author` {`username`, `display_name`, `url`, `avatar_url`}.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Snapchat has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=snapchat-api).
- `502` / `503`: Snapchat did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
