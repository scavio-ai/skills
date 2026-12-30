---
name: kuaishou-scraper-api
description: "Kuaishou (China) public data: creator profiles, posts, live status, single and batched videos, comment threads and replies, hashtag feeds, leaderboards, and video, user and live search. 14 endpoints at 1, 2, 10 or 40 credits each. Kuaishou.com only - Kwai international is not covered."
version: 2.0.0
tags: kuaishou, kuaishou-api, kuaishou-scraper, china, chinese-social-media, short-video, creator-data, video-data, comments, live-streaming, trending, social-listening, langchain, crewai, autogen, ai-agents, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    emoji: "\U0001F3AC"
    homepage: https://scavio.dev/docs/kuaishou-profile?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api
---

# Kuaishou Scraper API - Profiles, Videos, Comments, Search

Read public data from Kuaishou, the Chinese short-video platform: profiles, posts and live status, single videos and batches, comment threads, hashtag feeds, the leaderboards, and search for videos, users and live streams.

## When to trigger

Use this skill when the user asks to:
- Look up a Kuaishou creator's profile, posts or current live status
- Turn a Kuaishou share link into a user id
- Read a Kuaishou video by photo id or URL, or several at once
- Read the comments on a Kuaishou video, or the replies under one comment
- Search Kuaishou for videos, users, live streams, or all of them at once
- Pull the posts under a Kuaishou hashtag
- Read the Kuaishou hot, live, shopping or brand leaderboards
- Research Chinese short-video creators or trends

## Read this first

- **This is Kuaishou in China (kuaishou.com), not Kwai.** kwai.com links and ids do not work.
- **Prices run from 1 to 40 credits.** Read the table before every call. Every search page costs 10.
- `/search` and `/search/videos` return the same videos. Do not call both.
- **`user_id` has two forms:** videos carry the short id (`3x...`), search and leaderboards the numeric id. `/user/posts` takes both, `/user/live` the numeric id only.
- `/user/posts` is slow: 10 to 40 seconds a page. When `count` is far below the author's `video_count` and `has_more` is false, ask again.
- `comment_count` and `share_count` are `null` in lists. `/video` fills them.
- `v.kuaishou.com` share links are refused by `/video`: use the full `kuaishou.com/short-video/<id>` link. For a profile share link use `/user/resolve` (v1).
- `play_url` is a signed link that expires.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Endpoints in this skill cost 1 to 40 credits per call; the tables below have each price.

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
| `POST /api/v2/kuaishou/search` | 10 per page | Search Kuaishou by keyword: up to 20 videos per page. |
| `POST /api/v2/kuaishou/search/videos` | 10 per page | Search Kuaishou videos by keyword, up to 20 per page. |
| `POST /api/v2/kuaishou/search/users` | 10 per page | Search Kuaishou accounts by keyword: numeric user id, Kuaishou id, name, bio, gender, verified flag and follower count. Up to 30 per page. |
| `POST /api/v2/kuaishou/user/posts` | 1 per page (2 from January 31, 2027) | An account's videos, newest first, 20 per page. The author carries follower and video counts. |
| `POST /api/v2/kuaishou/user/live` | 1 | Whether a Kuaishou account is live right now, with its live stream id, whether it is a shopping stream, and the account's name, bio and avatar. |
| `POST /api/v2/kuaishou/video` | 2 | One Kuaishou video by id or link: description, time, duration, view, like, comment and share counts, cover, play link and author. play_url is a signed file link that expires. |
| `POST /api/v2/kuaishou/trending` | 1 | A whole Kuaishou leaderboard, about 50 rows: hot (topics with heat and label), live (streamers with stream title), shopping (selling streamers) or brand (brand accounts). |

These have no v2 and stay on v1:

| Endpoint | Credits | What it returns |
|---|---|---|
| `POST /api/v1/kuaishou/profile` | 10 | Profile details for a user |
| `POST /api/v1/kuaishou/user/resolve` | 1 | Turns a share link into a user id |
| `POST /api/v1/kuaishou/video/comments` | 1 | Comments on a video |
| `POST /api/v1/kuaishou/video/sub-comments` | 1 | Replies under one comment |
| `POST /api/v1/kuaishou/videos/batch` | 40 | Up to 20 videos in one call. Same price as 20 single `/video` calls |
| `POST /api/v1/kuaishou/search/live` | 10 | Live streams by keyword |
| `POST /api/v1/kuaishou/tag/feed` | 1 | Posts under a hashtag |

On v2, a call that finds nothing costs 0 credits. `credits_used` in the answer is the exact charge.

Code that calls the older `/api/v1/kuaishou/` paths of the first table keeps working until March 22, 2027. What changes per endpoint: [migration guide](https://scavio.dev/docs/social-v1-to-v2-migration?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api).

## Workflow

Paths are short here: take the full path, v2 or v1, from the tables above.

1. **Creator:** find the account with `/search/users` (10 credits) or `/user/resolve` for a share link (1), then `/user/posts` (1 a page, 2 from January 31, 2027).
2. **Live check:** `/user/live` with the numeric `user_id`.
3. **Video:** `/video` with a `photo_id` or `url` (2 credits). The `video_id` of a list row is the `photo_id`.
4. **Comments:** `/video/comments`, then `/video/sub-comments` with a `root_comment_id` (both v1).
5. **Cheap discovery:** `/trending` and `/tag/feed`, 1 credit each.
6. **Search:** in Chinese, 10 credits a page.

## Parameters

"One of" means that the endpoint needs one of the parameters marked so.

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `keyword` | yes | `/search`, `/search/videos`, `/search/users` | What to search for. Example: `美食` |
| `user_id` | yes | `/user/posts` | The account's user id: the 3x... id or the numeric id. Example: `3xhvdbqizd2mpqq` |
| `user_id` | yes | `/user/live` | The numeric user id, as search/users and trending return it. Example: `40300058` |
| `photo_id` | one of | `/video` | The video id: 3x... or numeric. Example: `3xtdqvdnqd3psuc` |
| `url` | one of | `/video` | A kuaishou.com video link, instead of photo_id. Example: `https://www.kuaishou.com/short-video/3xyfdezjct3snck` |
| `board` | no | `/trending` | Which leaderboard to read (default hot). One of `hot`, `live`, `shopping`, `brand` |
| `cursor` | no | `/search`, `/search/videos`, `/search/users`, `/user/posts` | Next page. See Paging |

**Paging.** Lists return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours. Leave `cursor` out for the first page. A v1 cursor is refused with a free `400`. The v1-only endpoints page as their table below says.

### v1-only endpoints

| Endpoint | Parameter | Required | Description |
|---|---|---|---|
| `/profile` | `user_id` | yes | Kuaishou user id, for example `5518803932` |
| `/user/resolve` | `share_link` | yes | A `kuaishou.com` or `v.kuaishou.com` link |
| `/video/comments` | `photo_id` | yes | Kuaishou photo id |
| `/video/comments` | `cursor` | no | `next_cursor` of the previous response |
| `/video/sub-comments` | `photo_id` | yes | Kuaishou photo id |
| `/video/sub-comments` | `root_comment_id` | yes | The id of the comment |
| `/video/sub-comments` | `cursor` | no | `next_cursor` of the previous response |
| `/video/sub-comments` | `count` | no | Replies per page, 1 to 50 |
| `/videos/batch` | `photo_ids` | yes | List of 1 to 20 photo ids |
| `/search/live` | `keyword` | yes | Search keyword, 1 to 200 characters |
| `/search/live` | `cursor` | no | `next_cursor` of the previous response |
| `/tag/feed` | `tag` | yes | Hashtag text, 1 to 200 characters |
| `/tag/feed` | `cursor` | no | `next_cursor` of the previous response |

These return Kuaishou's own field names, which differ per endpoint. A missing identifier is a `422`, and a rejected id or link can come back as a `502`: check the id before you retry.

## Examples

```bash
curl -s -X POST https://api.scavio.dev/api/v2/kuaishou/search \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "美食"}'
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

# Leaderboard: 1 credit for about 50 rows
for row in call("v2/kuaishou/trending", {"board": "hot"})["entries"]:
    print(row["rank"], row["title"], row["popularity"])

# A creator's newest videos: 1 credit a page
page = call("v2/kuaishou/user/posts", {"user_id": "3xhvdbqizd2mpqq"})
for v in page["videos"]:
    print(v["created_at"], v["view_count"], v["url"])

# One video with comment and share counts: 2 credits
video = call("v2/kuaishou/video", {"photo_id": page["videos"][0]["video_id"]})

# Search: 10 credits a page
found = call("v2/kuaishou/search/videos", {"keyword": "美妆"})["videos"]
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. A value the platform does not show is `null`.

### `/trending`

Body `{}`, one row of `entries`, abridged:

```json
{
  "rank": 3,
  "title": "今日冬至",
  "popularity": 12103557,
  "label": null,
  "subtitle": null,
  "live_stream_id": null,
  "user": null
}
```

### Shared objects

These come back on several v2 endpoints with the same fields. Which fields are filled depends on the endpoint.

- **video**: `video_id`, `url`, `description`, `created_at`, `duration_seconds`, `cover_url`, `play_url`, `view_count`, `like_count`, `comment_count`, `share_count`, `author` (account). Empty in every capture: `share_count`.
- **account**: `user_id`, `kwai_id`, `display_name`, `url`, `avatar_url`, `bio`, `gender`, `is_verified`, `follower_count`, `video_count`.

### Fields of `data` per v2 endpoint

Taken from captured answers. A name in brackets is a shared object. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/search`**: `keyword`, `count`, `videos[]` (video), `next_cursor`, `has_more`.
- **`/search/videos`**: `keyword`, `count`, `videos[]` (video), `next_cursor`, `has_more`.
- **`/search/users`**: `keyword`, `count`, `users[]` (account), `next_cursor`, `has_more`.
- **`/user/posts`**: `user_id`, `count`, `videos[]` (video), `next_cursor`, `has_more`.
- **`/user/live`**: `is_live`, `is_shop_live`, `live_stream_id`, `user` (account). Empty in our capture: `live_stream_id`.
- **`/video`**: (video).
- **`/trending`**: `board`, `count`, `entries[]` {`rank`, `title`, `popularity`, `label`, `subtitle`, `live_stream_id`, `user`}, `next_cursor`, `has_more`. Empty in our capture: `entries[].subtitle`, `entries[].live_stream_id`, `entries[].user`.

## Guardrails

- Quote the price per endpoint, never one price for the platform. Ten pages of search are 100 credits.
- Call it Kuaishou, never Kwai. When the user gives a kwai.com link, say that only Kuaishou in China is covered, before you spend credits.
- Live status is a snapshot. A stream can end seconds later.
- Only report what the API returned. Never invent names, texts, counts, prices or links, and never fill a `null` with a guess.
- Public data only. Posts, comments and reviews are written by real people: summarise them, and do not build profiles of private individuals.
- Texts are returned in Chinese. Translate for the user when it helps, and keep the original next to it.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: no such item. Not charged on v2. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api).
- `502` / `503`: temporarily unavailable. Not charged. Wait a few seconds and retry once or twice.
- An empty list is a normal answer.

## Docs

- [Kuaishou profile](https://scavio.dev/docs/kuaishou-profile?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api)
- [Kuaishou user posts](https://scavio.dev/docs/kuaishou-user-posts?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api)
- [Kuaishou user live](https://scavio.dev/docs/kuaishou-user-live?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api)
- [Kuaishou user resolve](https://scavio.dev/docs/kuaishou-user-resolve?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api)
- [Kuaishou video](https://scavio.dev/docs/kuaishou-video?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api)
- [Kuaishou video comments](https://scavio.dev/docs/kuaishou-video-comments?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api)
- [Kuaishou comment replies](https://scavio.dev/docs/kuaishou-comment-replies?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api)
- [Kuaishou videos batch](https://scavio.dev/docs/kuaishou-videos-batch?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api)
- [Kuaishou search](https://scavio.dev/docs/kuaishou-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api)
- [Kuaishou video search](https://scavio.dev/docs/kuaishou-video-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api)
- [Kuaishou user search](https://scavio.dev/docs/kuaishou-user-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api)
- [Kuaishou live search](https://scavio.dev/docs/kuaishou-live-search?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api)
- [Kuaishou tag feed](https://scavio.dev/docs/kuaishou-tag-feed?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api)
- [Kuaishou trending](https://scavio.dev/docs/kuaishou-trending?utm_source=agent-skills&utm_medium=skill&utm_campaign=kuaishou-scraper-api)
