---
name: instagram-scraper-api
description: "Instagram public data: profiles with follower counts and bio, timeline posts, reels, tagged posts, stories and highlights, single-post detail, comments, replies and likers, follower, following and similar-account lists, and search across users, hashtags, Reels, music and locations. 20 endpoints, 1 or 2 credits per call for most, structured JSON."
version: 2.0.0
tags: instagram, instagram-api, instagram-scraper, social-media, profiles, reels, stories, followers, comments, hashtags, highlights, likers, influencer-marketing, social-listening, langchain, crewai, autogen, ai-agents, structured-data, json
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    emoji: "\U0001F4F8"
    homepage: https://scavio.dev/docs/instagram-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=instagram-scraper-api
---

# Instagram Scraper API - Profiles, Posts, Reels, Stories, Followers

Read public Instagram data as JSON: profiles, timeline posts, reels, tagged posts, live stories and saved highlights, single posts, comment threads, post likers, follower, following and similar-account lists, and search across users, hashtags, Reels, music and locations.

## When to trigger

Use this skill when the user asks to:
- Look up an Instagram profile: follower count, bio, verified status, category
- Pull a creator's recent posts, reels, or the posts they were tagged in
- Read a creator's active stories or the stories saved in their highlights
- Read a specific post: caption, media URLs, like and comment counts
- Mine the comments on a post, the replies under one comment, or who liked a post
- List who follows an account, who it follows, or which accounts are similar to it
- Find accounts, hashtags, Reels, audio tracks or places by keyword
- See which Reels use a given song or sound
- Do influencer vetting, competitor tracking, or creator-discovery research on Instagram

## Read this first

- **Prices are flat:** `/profile`, `/user/reels` and `/music/posts` cost 1 credit, the other v2 endpoints 2. `/user/reels` costs 2 from January 31, 2027. The endpoints still on v1 can cost more, as the second table says.
- **Page sizes are Instagram's:** about 30 posts, 12 reels, 50 accounts. There is no `count`.
- `/user/posts` is slow: 33 seconds measured. Set a client timeout of 120 seconds.
- A single `/post` has no view count, music, location or carousel items. The author's `/user/posts` feed fills them.
- `recent_posts` of `/profile` is filled only when you ask by `username`.
- Instagram shows only part of a large follower list, and about 100 likers per post.
- Media links stop working at `video_url_expires_at`. Download what you need, do not store the link.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=instagram-scraper-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=instagram-scraper-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Endpoints in this skill cost 1 to 2 credits per call; the tables below have each price.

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
| `POST /api/v2/instagram/profile` | 1 | One Instagram account by username or user_id: name, bio, links, follower, following and post counts, verified, private and business flags, and recent posts (by username). |
| `POST /api/v2/instagram/user/posts` | 2 per page | An account's posts, newest first, about 30 per page: caption, counts, media URLs, carousel items, music and location. Page with next_cursor. |
| `POST /api/v2/instagram/user/reels` | 1 per page (2 from January 31, 2027) | An account's Reels, 12 per page: caption, plays, likes, comments, duration, video URL and music. Page with next_cursor. |
| `POST /api/v2/instagram/user/stories` | 2 | An account's stories that are live now (posted in the last 24 hours), with media URLs. |
| `POST /api/v2/instagram/post` | 2 | One Instagram post or reel by url, shortcode or media_id: caption, counts, media URLs, hashtags, author and top comments. |
| `POST /api/v2/instagram/post/comments` | 2 per page | Comments on a post or reel: text, likes, reply count, time and author. Page with next_cursor. |
| `POST /api/v2/instagram/post/comments/replies` | 2 per page | Replies to one comment, by the post's media_id, url or shortcode and the comment_id. Page with next_cursor. |
| `POST /api/v2/instagram/user/followers` | 2 per page | Accounts that follow an account, about 50 per page. Instagram shows only part of a large follower list. Page with next_cursor. |
| `POST /api/v2/instagram/user/followings` | 2 per page | Accounts an account follows, about 50 per page. Page with next_cursor. |
| `POST /api/v2/instagram/user/highlights` | 2 | An account's story highlights: id, title, cover and link. |
| `POST /api/v2/instagram/highlight/stories` | 2 | Every story saved in one highlight, with media URLs, links and duration. |
| `POST /api/v2/instagram/music/posts` | 1 per page | Reels that use one audio track, plus the track's title, artist and total reel count. Page with next_cursor. |
| `POST /api/v2/instagram/post/likers` | 2 per page | Accounts that liked a post (Instagram shows about 100) and its total like count. Page with next_cursor. |

These have no v2 and stay on v1:

| Endpoint | Credits | What it returns |
|---|---|---|
| `POST /api/v1/instagram/search/users` | 2, or 8 with a `cursor` | Accounts by keyword |
| `POST /api/v1/instagram/search/hashtags` | 2, or 8 with a `cursor` | Hashtags by keyword, with post counts |
| `POST /api/v1/instagram/search/reels` | 2 | Reels by keyword |
| `POST /api/v1/instagram/search/music` | 2 | Audio tracks by song or artist |
| `POST /api/v1/instagram/search/locations` | 2 | Places by name: id, address, coordinates |
| `POST /api/v1/instagram/user/tagged` | 1, or 2 on a username's first lookup | Posts an account was tagged in |
| `POST /api/v1/instagram/user/similar` | 2 | Accounts similar to this one |

On v2, a call that finds nothing costs 0 credits. `credits_used` in the answer is the exact charge.

Code that calls the older `/api/v1/instagram/` paths of the first table keeps working until March 22, 2027. What changes per endpoint: [migration guide](https://scavio.dev/docs/social-v1-to-v2-migration?utm_source=agent-skills&utm_medium=skill&utm_campaign=instagram-scraper-api).

## Workflow

Paths are short here: take the full path, v2 or v1, from the tables above.

1. **Creator:** `/profile` with `username` (1 credit), then `/user/reels` (1, 2 from January 31, 2027) or `/user/posts` (2).
2. **Post:** `/post` with a `url`, `shortcode` or `media_id`.
3. **Discussion:** `/post/comments` with the `url` or `shortcode`; `/post/comments/replies` with the same post plus a `comment_id`.
4. **Stories:** `/user/stories` for the last 24 hours; `/user/highlights`, then `/highlight/stories` for saved ones.
5. **Audience:** `/user/followers`, `/user/followings`, `/post/likers`. Agree on a number of pages first.
6. **Discovery:** accounts, hashtags, Reels, music and places through the v1 searches.
7. **A song:** find the track with `/search/music` (v1), then `/music/posts` with its `id` as `music_id`.

## Parameters

"One of" means that the endpoint needs one of the parameters marked so.

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `username` | one of | `/profile`, `/user/posts`, `/user/reels`, `/user/stories`, `/user/followers`, `/user/followings`, `/user/highlights` | Instagram username, with or without @, or a profile link. Example: `natgeo` |
| `user_id` | one of | `/profile`, `/user/posts`, `/user/reels`, `/user/stories`, `/user/followers`, `/user/followings`, `/user/highlights` | Numeric Instagram user id, instead of username. Example: `787132` |
| `url` | one of | `/post`, `/post/comments`, `/post/comments/replies`, `/post/likers` | Post or reel link. Example: `https://www.instagram.com/p/Dg9JAcch-b6/` |
| `media_id` | one of | `/post`, `/post/comments/replies` | Numeric media id (the post's id), instead of url. Example: `4052434852665353978` |
| `shortcode` | one of | `/post`, `/post/comments`, `/post/comments/replies`, `/post/likers` | Post shortcode, instead of url. Example: `Dg9JAcch-b6` |
| `comment_id` | yes | `/post/comments/replies` | id of a comment from /post/comments. Example: `18176439478419461` |
| `highlight_id` | yes | `/highlight/stories` | Highlight id from /user/highlights (with or without the highlight: prefix). Example: `18194432452421322` |
| `music_id` | yes | `/music/posts` | Audio id, as in the audio link instagram.com/reels/audio/<id>/. Example: `1747512212697470` |
| `cursor` | no | `/user/posts`, `/user/reels`, `/post/comments`, `/post/comments/replies`, `/user/followers`, `/user/followings`, `/music/posts`, `/post/likers` | Next page. See Paging |

**Paging.** Lists return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours. Leave `cursor` out for the first page. A v1 cursor is refused with a free `400`. The v1-only endpoints page as their table below says.

### v1-only endpoints

| Endpoint | Parameter | Required | Description |
|---|---|---|---|
| `/search/users` | `keyword` | yes | Search term, 1 to 500 characters |
| `/search/users` | `cursor` | no | Token from the previous response. Makes the call cost 8 |
| `/search/hashtags` | `keyword` | yes | Search term, 1 to 500 characters |
| `/search/hashtags` | `cursor` | no | `rank_token` of the previous response. Makes the call cost 8 |
| `/search/reels` | `keyword` | yes | Search term |
| `/search/reels` | `cursor` | no | `pagination_token` of the previous response |
| `/search/music` | `keyword` | yes | Song title or artist |
| `/search/locations` | `keyword` | yes | Place name |
| `/user/tagged` | `username` | one of | Handle without the @ |
| `/user/tagged` | `user_id` | one of | Numeric id as a string. Wins over `username` |
| `/user/tagged` | `count` | no | Items per page, 1 to 50. Default `12` |
| `/user/tagged` | `cursor` | no | `next_max_id` of the previous response |
| `/user/similar` | `username` | one of | Handle without the @ |
| `/user/similar` | `user_id` | one of | Numeric id as a string. Wins over `username` |

These keep Instagram's own field names, which differ per endpoint. `credits_used` in the response is the exact charge, never more than 10.

- **`/search/users`**: accounts at `data.users` (`pk`, `username`, `full_name`, `is_verified`).
- **`/search/hashtags`**: hashtags at `data.hashtags` (`id`, `name`, `media_count`).
- **`/search/reels`**: items at `data.data.items` (`code`, `caption.text`, `user`, `play_count`, `like_count`, `comment_count`, `taken_at`, `video_versions`).
- **`/search/music`**: tracks at `data.data.items` (`id`, `title`, `display_artist`, `duration_in_ms`).
- **`/search/locations`**: places at `data.data.items` (`id`, `name`, `address`, `city`, `latitude`, `longitude`).
- **`/user/tagged`**: items at `data.items`. `video_url` is `null`: call `/post` with the item's `code` as `shortcode`.
- **`/user/similar`**: accounts at `data.data.items`. Some brand accounts return none.

## Examples

```bash
curl -s -X POST https://api.scavio.dev/api/v2/instagram/profile \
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

profile = call("v2/instagram/profile", {"username": "natgeo"})          # 1 credit
print(profile["full_name"], profile["follower_count"])

posts = call("v2/instagram/user/posts", {"username": "natgeo"})["posts"]  # 2 credits
for p in posts:
    print(p["posted_at"], p["media_type"], p["like_count"], p["url"])

# Comments on the newest post, then the replies to the first comment that has some
code = posts[0]["shortcode"]
comments = call("v2/instagram/post/comments", {"shortcode": code})["comments"]
first = next((c for c in comments if c["reply_count"]), None)
if first:
    replies = call("v2/instagram/post/comments/replies", {"shortcode": code, "comment_id": first["id"]})["replies"]
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. A value the platform does not show is `null`.

### `/user/reels`

Body `{"username": "natgeo"}`, one row of `posts`, abridged, emoji removed:

```json
{
  "id": "4057375324646770255",
  "shortcode": "DhOsVxiAYZP",
  "url": "https://www.instagram.com/reel/DhOsVxiAYZP/",
  "media_type": "video",
  "is_reel": true,
  "caption": "And all the more satisfying to our ears, too. #EarthMood is streaming on @disneyplus.",
  "hashtags": [
    "EarthMood"
  ],
  "mentions": [],
  "tagged_users": [],
  "coauthors": [],
  "sponsors": [],
  "posted_at": "2026-12-21T23:48:13Z",
  "like_count": 11103,
  "comment_count": 63,
  "view_count": 612578,
  "share_count": null,
  "repost_count": null,
  "likes_hidden": null,
  "comments_disabled": null,
  "is_pinned": null,
  "is_paid_partnership": null,
  "caption_is_edited": null,
  "duration_seconds": 26.581,
  "width": 1080,
  "height": 1920,
  "image_url": "https://scontent-bcn1-1.cdninstagram.com/v/t51.82787-15/958155182_18732662275019133_2191311973078659658_n.jpg?...",
  "video_url": "https://scontent-bcn1-1.cdninstagram.com/o1/v/t2/f2/m86/AQOanZ4Qgy44v91QgSe9bTTi9og1o5OJ6JrZ9Dk1V2RBGOvi0Ap7UR...",
  "video_hd_url": null,
  "audio_url": null,
  "video_url_expires_at": null,
  "accessibility_caption": null,
  "media": [],
  "location": null,
  "music": null,
  "top_comments": [],
  "author": {
    "user_id": "787132",
    "username": "natgeo",
    "full_name": "National Geographic",
    "url": "https://www.instagram.com/natgeo/",
    "avatar_url": null,
    "is_verified": null,
    "is_private": null,
    "follower_count": null
  }
}
```

### Shared objects

These come back on several v2 endpoints with the same fields. Which fields are filled depends on the endpoint.

- **post**: `id`, `shortcode`, `url`, `media_type`, `is_reel`, `caption`, `hashtags[]`, `mentions[]`, `tagged_users[]`, `coauthors[]`, `sponsors[]`, `posted_at`, `like_count`, `comment_count`, `view_count`, `share_count`, `repost_count`, `likes_hidden`, `comments_disabled`, `is_pinned`, `is_paid_partnership`, `caption_is_edited`, `duration_seconds`, `width`, `height`, `image_url`, `video_url`, `video_hd_url`, `audio_url`, `video_url_expires_at`, `accessibility_caption`, `media[]` {`media_type`, `image_url`, `video_url`, `width`, `height`}, `location` {`id`, `name`, `short_name`, `address`, `lat`, `lng`, `url`}, `music` (music), `top_comments[]` {`text`, `author` (account)}, `author` (account).
- **music**: `audio_id`, `title`, `artist`, `url`, `is_original`, `is_trending`.
- **account**: `user_id`, `username`, `full_name`, `url`, `avatar_url`, `is_verified`, `is_private`, `follower_count`.
- **story**: `id`, `url`, `media_type`, `image_url`, `video_url`, `duration_seconds`, `width`, `height`, `posted_at`, `is_paid_partnership`, `links[]`, `shared_post_url`, `author` (account).
- **comment**: `id`, `text`, `posted_at`, `like_count`, `reply_count`, `is_edited`, `liked_by_author`, `reply_to_id`, `url`, `author` (account). Empty in every capture: `is_edited`.

### Fields of `data` per v2 endpoint

Taken from captured answers. A name in brackets is a shared object. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/profile`**: `user_id`, `username`, `full_name`, `url`, `avatar_url`, `is_verified`, `is_private`, `follower_count`, `avatar_hd_url`, `bio`, `external_url`, `bio_links[]` {`url`, `title`}, `following_count`, `post_count`, `highlight_count`, `is_business`, `is_professional`, `account_type`, `has_reels`, `threads_username`, `recent_posts[]`. Empty in our capture: `account_type`, `threads_username`, `recent_posts`.
- **`/user/posts`**: `posts[]` (post), `count`, `has_more`, `next_cursor`.
- **`/user/reels`**: `posts[]` (post), `count`, `has_more`, `next_cursor`.
- **`/user/stories`**: `stories[]` (story), `count`, `has_more`, `next_cursor`.
- **`/post`**: (post).
- **`/post/comments`**: `comments[]` (comment), `count`, `has_more`, `next_cursor`.
- **`/post/comments/replies`**: `replies[]` (comment), `count`, `has_more`, `next_cursor`.
- **`/user/followers`**: `users[]` (account), `count`, `has_more`, `next_cursor`.
- **`/user/followings`**: `users[]` (account), `count`, `has_more`, `next_cursor`.
- **`/user/highlights`**: `highlights[]` {`id`, `title`, `url`, `cover_url`, `author` (account)}, `count`, `has_more`, `next_cursor`.
- **`/highlight/stories`**: `highlight` {`id`, `title`}, `stories[]` (story), `count`, `has_more`, `next_cursor`.
- **`/music/posts`**: `audio` {`audio_id`, `title`, `artist`, `url`, `reels_count`}, `posts[]` (post), `count`, `has_more`, `next_cursor`. Empty in our capture: `audio.reels_count`.
- **`/post/likers`**: `like_count`, `users[]` (account), `count`, `has_more`, `next_cursor`.

## Guardrails

- Say the cost before a job of many calls. Ten pages of followers are 20 credits.
- Private accounts are not readable. Say so, do not work around it.
- Only report what the API returned. Never invent names, texts, counts, prices or links, and never fill a `null` with a guess.
- Public data only. Posts, comments and reviews are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: no such item. Not charged on v2. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=instagram-scraper-api).
- `502` / `503`: temporarily unavailable. Not charged. Wait a few seconds and retry once or twice.
- `500` or `502` can come from the v1-only endpoints. Retry once, then stop.
- An empty list is a normal answer.
