---
name: threads-net-api
description: "Threads (threads.net) API: read a profile, page a user's posts and replies, fetch a single post by id or threads.net URL, walk its comment tree, and search Threads people, all as structured JSON. 6 endpoints, 4 credits for the ones that take a username and 2 for the rest. People search only, there is no keyword or hashtag content search."
version: 2.0.0
tags: threads, threads-api, threads-net, meta-threads, social-media, profiles, posts, replies, comments, people-search, social-listening, competitor-research, agents, langchain, crewai, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    emoji: "\U0001F9F5"
    homepage: https://scavio.dev/docs/threads-profile?utm_source=agent-skills&utm_medium=skill&utm_campaign=threads-net-api
---

# Threads API - Profiles, Posts, Replies, Comments

Read a Threads profile, page through a user's posts and replies, get a single post by id or link, read its comments, and search Threads for people.

## When to trigger

Use this skill when the user asks to:
- Look up a Threads profile and its follower/post counts
- Pull a Threads user's recent posts or their replies
- Read a single Threads post by id or by a threads.net URL
- Read the replies under a Threads post
- Find Threads accounts by name or handle
- Research a creator, brand or competitor's Threads presence
- Monitor what an account is posting on Threads

## Read this first

- **There is no content search.** Threads posts cannot be searched by keyword, topic or hashtag. `/search/users` finds people only.
- **`/profile`, `/user/posts` and `/user/replies` take a `username`** and cost 4 credits a page. A `user_id` is not accepted. `/post`, `/post/comments` and `/search/users` cost 2.
- About 10 posts a page. `/user/replies` returns each reply after the post it answers, so a page holds both.
- `biography` is filled on `/profile` only.
- `/post/comments` and `/search/users` take 9 to 15 seconds.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=threads-net-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=threads-net-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Endpoints in this skill cost 2 to 4 credits per call; the tables below have each price.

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
| `POST /api/v2/threads/profile` | 4 | Profile details for a Threads user. |
| `POST /api/v2/threads/user/posts` | 4 per page | A user's Threads posts, 10 per page. |
| `POST /api/v2/threads/user/replies` | 4 per page | A user's replies, each after the post it answers. |
| `POST /api/v2/threads/post` | 2 | A single post by id or threads.net link. |
| `POST /api/v2/threads/post/comments` | 2 per page | Replies to a post, including replies to replies, 10 per page. |
| `POST /api/v2/threads/search/users` | 2 | Search Threads profiles by name or handle. |

On v2, a call that finds nothing costs 0 credits. `credits_used` in the answer is the exact charge.

Code that calls the older `/api/v1/threads/` paths of the first table keeps working until March 22, 2027. What changes per endpoint: [migration guide](https://scavio.dev/docs/social-v1-to-v2-migration?utm_source=agent-skills&utm_medium=skill&utm_campaign=threads-net-api).

## Workflow

Paths are short here: take the full path, v2 or v1, from the tables above.

1. **Find the account:** `/search/users` with a name (2 credits), or go straight to `/profile` when you know the handle (4).
2. **Posts and replies:** `/user/posts` and `/user/replies` with `username`.
3. **One post:** `/post` with a `post_id` or a post link.
4. **Comments:** `/post/comments` with the `post_id`.
5. **A topic:** pull the posts of accounts that write about it and filter the text yourself.

## Parameters

"One of" means that the endpoint needs one of the parameters marked so.

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `username` | yes | `/profile`, `/user/posts`, `/user/replies` | A Threads handle, with or without the @. Example: `natgeo` |
| `post_id` | one of | `/post` | Numeric post id, or the shortcode from the post link. Example: `3959219802799869824` |
| `url` | one of | `/post` | A post link. Example: `https://www.threads.net/@natgeo/post/Dbx-W8NlA-A` |
| `post_id` | yes | `/post/comments` | Numeric post id, or the shortcode from the post link. Example: `3959219802799869824` |
| `query` | yes | `/search/users` | Name or handle; the first 50 characters are used. Example: `national geographic` |
| `cursor` | no | `/user/posts`, `/user/replies`, `/post/comments` | Next page. See Paging |

**Paging.** Lists return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours. Leave `cursor` out for the first page. A v1 cursor is refused with a free `400`.

## Examples

```bash
curl -s -X POST https://api.scavio.dev/api/v2/threads/profile \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "natgeo"}'
```

```python
import requests

BASE = "https://api.scavio.dev/api"
# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

def call(path, body):
    r = requests.post(f"{BASE}/{path}", headers=HEADERS, json=body, timeout=120)
    r.raise_for_status()
    return r.json()["data"]

profile = call("v2/threads/profile", {"username": "natgeo"})      # 4 credits
print(profile["username"], profile["follower_count"])

page = call("v2/threads/user/posts", {"username": "natgeo"})        # 4 credits a page
if page["next_cursor"]:
    page2 = call("v2/threads/user/posts", {"username": "natgeo", "cursor": page["next_cursor"]})

# One post and its comments: 2 credits each
post = call("v2/threads/post", {"post_id": "3959219802799869824"})
comments = call("v2/threads/post/comments", {"post_id": "3959219802799869824"})["comments"]
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. A value the platform does not show is `null`.

### `/profile`

Body `{"username": "natgeo"}`, `data`, abridged, emoji removed:

```json
{
  "user_id": "63269174602",
  "username": "natgeo",
  "full_name": "National Geographic",
  "biography": "Step into wonder and find your inner explorer with National Geographic",
  "profile_pic_url": "https://scontent-lax3-1.cdninstagram.com/v/t51.82787-19/684235167_17961318525110603_2950335531617183679_n.jpg?...",
  "follower_count": 18525078,
  "is_verified": true,
  "is_private": false
}
```

### `/user/posts`

Body `{"username": "natgeo"}`, one row of `posts`, abridged:

```json
{
  "post_id": "4057266306324181020",
  "code": "DhOTjWTnTAc",
  "text": "Color-changing concoctions and plenty of fizz! These young scientists are putting chemistry into action with t...",
  "taken_at": 1797883855,
  "like_count": 90,
  "reply_count": 1,
  "repost_count": 0,
  "media_type": 2,
  "cover_url": "https://scontent-lax7-1.cdninstagram.com/v/t51.71878-15/971769632_1180750841212390_7776068056602887966_n.jpg?s...",
  "video_url": "https://scontent-lax3-1.cdninstagram.com/o1/v/t16/f2/m84/AQNsuZy2jhTshpTd_o5tcHmoaGTzWICt6j-W2k2W6ZdJtubfW9e-1...",
  "user": {
    "user_id": "63269174602",
    "username": "natgeo",
    "full_name": "National Geographic",
    "biography": null,
    "profile_pic_url": "https://scontent-lax3-1.cdninstagram.com/v/t51.82787-19/684235167_17961318525110603_2950335531617183679_n.jpg?...",
    "follower_count": 18525078,
    "is_verified": true,
    "is_private": false
  }
}
```

### Shared objects

These come back on several v2 endpoints with the same fields. Which fields are filled depends on the endpoint.

- **account**: `user_id`, `username`, `full_name`, `biography`, `profile_pic_url`, `follower_count`, `is_verified`, `is_private`.
- **post**: `post_id`, `code`, `text`, `taken_at`, `like_count`, `reply_count`, `repost_count`, `media_type`, `cover_url`, `video_url`, `user` (account).

### Fields of `data` per v2 endpoint

Taken from captured answers. A name in brackets is a shared object. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/profile`**: (account).
- **`/user/posts`**: `posts[]` (post), `next_cursor`, `has_more`.
- **`/user/replies`**: `posts[]` (post), `next_cursor`, `has_more`.
- **`/post`**: (post).
- **`/post/comments`**: `comments[]` (post), `next_cursor`, `has_more`.
- **`/search/users`**: `users[]` (account).

## Guardrails

- If the user asks to search Threads for a term, say plainly that this is not possible and offer the posts of known accounts instead.
- Say the cost before you page: ten pages of a user's posts are 40 credits.
- Only report what the API returned. Never invent names, texts, counts, prices or links, and never fill a `null` with a guess.
- Public data only. Posts, comments and reviews are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: no such item. Not charged on v2. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=threads-net-api).
- `502` / `503`: temporarily unavailable. Not charged. Wait a few seconds and retry once or twice.
- An empty list is a normal answer.

## Docs

- [Threads profile](https://scavio.dev/docs/threads-profile?utm_source=agent-skills&utm_medium=skill&utm_campaign=threads-net-api)
- [Threads user posts](https://scavio.dev/docs/threads-user-posts?utm_source=agent-skills&utm_medium=skill&utm_campaign=threads-net-api)
- [Threads user replies](https://scavio.dev/docs/threads-user-replies?utm_source=agent-skills&utm_medium=skill&utm_campaign=threads-net-api)
- [Threads post](https://scavio.dev/docs/threads-post?utm_source=agent-skills&utm_medium=skill&utm_campaign=threads-net-api)
- [Threads post comments](https://scavio.dev/docs/threads-post-comments?utm_source=agent-skills&utm_medium=skill&utm_campaign=threads-net-api)
- [Threads user search](https://scavio.dev/docs/threads-user-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=threads-net-api)
