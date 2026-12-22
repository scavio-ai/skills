---
name: tiktok-scraper-api
description: "TikTok scraper API: look up profiles by username, list a user's videos, read full video detail, transcripts, comments and comment replies, search videos, users and sounds, pull hashtag stats and videos, sound detail and the Top 50 and Viral 50 charts, trending searches and videos, similar creators, playlists, live status and account region, and walk followers and followings. 24 endpoints, all 1 credit, structured JSON."
version: 2.0.0
tags: tiktok, tiktok-scraper, tiktok-api, social-media, short-video, profiles, videos, comments, hashtags, followers, influencer-marketing, social-listening, langchain, crewai, autogen, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    emoji: "\U0001F3B5"
    homepage: https://scavio.dev/docs/tiktok-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=tiktok-scraper-api
---

# TikTok Scraper API - Profiles, Videos, Comments, Hashtags

Search TikTok videos, users and sounds, look up profiles, read comments, replies and transcripts, explore hashtags, sounds and the sound charts, read trending searches and videos, find similar creators, list playlists, check live status and account region, and list followers and followings.

## When to trigger

Use this skill when the user asks to:
- Look up a TikTok creator's profile, follower count, or bio
- Search TikTok for videos by keyword or topic
- Search for TikTok users/creators
- Get details, stats, or engagement metrics for a specific TikTok video
- Read comments or replies on a TikTok video
- Explore a hashtag's stats or trending videos
- List a creator's followers or who they follow
- Analyze TikTok trends, influencer reach, or content performance
- Build RAG pipelines that need short-form video context
- Get the spoken-word transcript of a TikTok video
- See what is trending on TikTok now (searches, videos) or get search autocomplete for a keyword
- Look up a TikTok sound, the videos that use it, sound search, or the Top 50 / Viral 50 sound chart
- Find creators similar to a given account (lookalike influencer discovery)
- List a creator's playlists (series) or the videos in a playlist
- Check whether a creator is live right now, or which country an account is registered in

## Read this first

- **Most endpoints take a plain `username`.** `/user/followers` and `/user/similar` (v1) need a `sec_user_id`: get it with `/user/region` (v1, 1 credit), which takes a `username`. `/profile` often leaves it `null`.
- **There is no `count`.** Each page holds what TikTok gives: about 30 videos for `/user/posts`, 10 to 20 for search, up to 20 comments.
- `/user/posts` pages in newest-first order only. With `sort_type` `1` (popular) there is one page.
- `/search/videos` has no sort and no date filter. Filter on `created_at` yourself.
- `play_url`, `width`, `height` and `image_urls` of a video are filled on `/playlist/videos` only.
- Ads are in the `tiktok-ad-library-api` skill, TikTok Shop in `tiktok-shop-api`.
- `/user/live`: `room` is `null` when the account is not live. An account that has never been live is a free `404`.
- Counts of 10,000 or more can be the rounded figures TikTok shows.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=tiktok-scraper-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=tiktok-scraper-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every endpoint in this skill costs 1 credit per call.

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
| `POST /api/v2/tiktok/profile` | 1 | A TikTok account by username: display name, bio, link in bio, follower, following, like, video and friend counts, verified and private flags, avatar and creation date. |
| `POST /api/v2/tiktok/user/posts` | 1 per page | An account's videos by username, about 30 per page, newest first or most popular. Paging works on the newest-first order only. |
| `POST /api/v2/tiktok/video` | 1 | One TikTok video by id. |
| `POST /api/v2/tiktok/video/transcript` | 1 | The spoken words of a TikTok video as timed segments and full text, in the language it was spoken. has_transcript is false for videos with no captions (music, dance or muted clips). |
| `POST /api/v2/tiktok/video/comments` | 1 per page | Comments on a TikTok video, up to 20 per page, with text, time, likes, reply count and author. |
| `POST /api/v2/tiktok/video/comments/replies` | 1 per page | Replies to one comment, up to 20 per page. |
| `POST /api/v2/tiktok/search/videos` | 1 per page | Search TikTok videos by keyword, about 10 to 20 per page. |
| `POST /api/v2/tiktok/search/users` | 1 per page | Search TikTok accounts by keyword, 10 to 20 per page, with sec_user_id and counts. |
| `POST /api/v2/tiktok/hashtag` | 1 | A TikTok hashtag by name or id: description, video count, view count and cover. |
| `POST /api/v2/tiktok/user/followings` | 1 per page | The accounts a TikTok user follows, up to 20 per page, with bio, country and counts. |
| `POST /api/v2/tiktok/search/suggestions` | 1 | The related searches TikTok shows for a keyword, in its order. Long-tail keywords may return none. |
| `POST /api/v2/tiktok/music` | 1 | A TikTok sound by id: title, artist, album, duration, how many videos use it, original, commercial and copyright flags, play link and cover. |
| `POST /api/v2/tiktok/music/videos` | 1 per page | Videos that use a TikTok sound, up to 20 per page. A short page is not the last one: has_more says when it is. |
| `POST /api/v2/tiktok/user/playlists` | 1 per page | An account's playlists, up to 30 per page, with id, title, video count and cover. Accounts without playlists return an empty list. |
| `POST /api/v2/tiktok/playlist/videos` | 1 per page | The videos in a TikTok playlist, in its order, up to 30 per page. Deleted or private videos are left out. |
| `POST /api/v2/tiktok/user/live` | 1 | Whether a TikTok account is live right now. When it is: room title, start time, current, peak and total viewers, likes, comments, shares, products and stream link. |

These have no v2 and stay on v1:

| Endpoint | Credits | What it returns |
|---|---|---|
| `POST /api/v1/tiktok/hashtag/videos` | 1 | Videos under a hashtag |
| `POST /api/v1/tiktok/search/music` | 1 | Sounds by song, artist or sound name |
| `POST /api/v1/tiktok/music/chart` | 1 | The Top 50 or Viral 50 sound chart. One global chart |
| `POST /api/v1/tiktok/user/followers` | 1 | A user's followers |
| `POST /api/v1/tiktok/user/similar` | 1 | Creators similar to a user, about 30 per page |
| `POST /api/v1/tiktok/user/region` | 1 | The country an account is registered in, plus its `sec_user_id` |
| `POST /api/v1/tiktok/trending/searches` | 1 | Search terms trending now, about 90 per call |
| `POST /api/v1/tiktok/trending/videos` | 1 | A fresh sample of trending videos, about 6 to 15 per call |

On v2, a call that finds nothing costs 0 credits. `credits_used` in the answer is the exact charge.

Code that calls the older `/api/v1/tiktok/` paths of the first table keeps working until March 22, 2027. What changes per endpoint: [migration guide](https://scavio.dev/docs/social-v1-to-v2-migration?utm_source=agent-skills&utm_medium=skill&utm_campaign=tiktok-scraper-api).

## Workflow

Paths are short here: take the full path, v2 or v1, from the tables above.

1. **Creator:** `/profile` with `username`, then `/user/posts` with the same `username`.
2. **Video:** `/video` with `video_id`; `/video/transcript` for the spoken words. Check `has_transcript` before you read `text`.
3. **Comments:** `/video/comments`, then `/video/comments/replies` with a `comment_id`.
4. **Search:** `/search/videos`, `/search/users` or `/search/music` with `keyword`; `/search/suggestions` for related searches.
5. **Hashtag:** `/hashtag` for the counts and the `hashtag_id`, then `/hashtag/videos` (v1) with that `hashtag_id` for videos.
6. **Sounds:** take a sound's `id_str` from `/music/chart` or `/search/music` (both v1), or the `music_id` of a video, and send it as `music_id` to `/music` or `/music/videos`.
7. **Playlists:** `/user/playlists`, then `/playlist/videos` with a `playlist_id`.
8. **Social graph:** `/user/followings` with `username` (its cursor parameter is `page_token`); `/user/followers` with `sec_user_id`.
9. **Trends and lookalikes:** `/trending/searches`, `/trending/videos` and `/user/similar`.

## Parameters

"One of" means that the endpoint needs one of the parameters marked so.

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `username` | yes | `/profile`, `/user/posts`, `/user/live` | TikTok username, with or without the @. Example: `nike` |
| `sort_type` | no | `/user/posts` | `0` latest (default), `1` popular. One of `0`, `1` |
| `video_id` | yes | `/video`, `/video/comments`, `/video/comments/replies` | Numeric video id. Example: `7721030084617866509` |
| `video_id` | one of | `/video/transcript` | Numeric video id. Example: `7721030084617866509` |
| `url` | one of | `/video/transcript` | A TikTok video link, instead of video_id. Example: `https://www.tiktok.com/@nike/video/7721030084617866509` |
| `comment_id` | yes | `/video/comments/replies` | From `/video/comments`. Example: `7663530271593349889` |
| `keyword` | yes | `/search/videos`, `/search/users`, `/search/suggestions` | What to search for. Example: `fitness` |
| `hashtag_name` | one of | `/hashtag` | The hashtag, with or without #. Example: `fitness` |
| `hashtag_id` | one of | `/hashtag` | Numeric hashtag id. Example: `9261` |
| `username` | one of | `/user/followings`, `/user/playlists` | TikTok username, with or without the @. Example: `nike` |
| `sec_user_id` | one of | `/user/followings`, `/user/playlists` | The account's sec_user_id, instead of username. Example: `MS4wLjABAAAA_3ndMt8d_tECTdpKgCxcx238tOnQZX-20wqN01aMui5zQ7hsqSdff-jC5qYC-Cl_` |
| `music_id` | yes | `/music`, `/music/videos` | The sound's numeric id. Example: `6684054500522593030` |
| `playlist_id` | yes | `/playlist/videos` | playlist_id from user/playlists. Example: `7646581660414905119` |
| `cursor` | no | `/user/posts`, `/video/comments`, `/video/comments/replies`, `/search/videos`, `/search/users`, `/music/videos`, `/user/playlists`, `/playlist/videos` | Next page. See Paging |
| `page_token` | no | `/user/followings` | Next page. See Paging |

**Paging.** Lists return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours. Leave `cursor` out for the first page. A v1 cursor is refused with a free `400`. On `/user/followings` the parameter is called `page_token`. The v1-only endpoints page as their table below says.

### v1-only endpoints

| Endpoint | Parameter | Required | Description |
|---|---|---|---|
| `/hashtag/videos` | `hashtag_id` | yes | Numeric id from `/hashtag` |
| `/hashtag/videos` | `cursor` | no | `data.cursor` of the previous response |
| `/hashtag/videos` | `count` | no | Results per page, 1 to 30. Default `20` |
| `/search/music` | `keyword` | yes | Search term, 1 to 500 characters |
| `/search/music` | `cursor` | no | `data.cursor` of the previous response |
| `/search/music` | `count` | no | Sounds per page, 1 to 20. Default `20` |
| `/music/chart` | `chart` | no | `top` is the Top 50, `viral` the Viral 50. Default `top` |
| `/music/chart` | `cursor` | no | `data.cursor` of the previous response |
| `/music/chart` | `count` | no | Sounds per page, 1 to 50. Default `50` |
| `/user/followers` | `sec_user_id` | yes | From `/user/region` |
| `/user/followers` | `count` | no | Results per page, 1 to 20. Default `20` |
| `/user/followers` | `page_token` | no | `data.next_page_token` of the previous response |
| `/user/followers` | `min_time` | no | `data.min_time` of the previous response |
| `/user/similar` | `sec_user_id` | yes | From `/user/region` |
| `/user/similar` | `page_token` | no | `data.next_page_token` of the previous response |
| `/user/region` | `username` | yes | TikTok handle, with or without the @ |
| `/trending/searches` | none | no | Send `{}` |
| `/trending/videos` | `count` | no | Requested videos, 1 to 15. Default `15` |

These return TikTok's own raw JSON. Large numeric ids lose precision there: read `id_str`, `sec_uid`, `secUid` or `sec_user_id`, never a numeric `id` or `user_id`. Videos of `/hashtag/videos` are at `data.aweme_list`. Sounds are at `data.music` on `/search/music` and at `data.music_list[].music_info` on `/music/chart` (`id_str`, `title`, `author`, `album`, `duration`, `user_count`). On these three, stop when `data.has_more` is `0`. `/user/region` returns the country of registration, not the creator's nationality. Trending has no region filter.

## Examples

```bash
curl -s -X POST https://api.scavio.dev/api/v2/tiktok/profile \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "nike"}'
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

profile = call("v2/tiktok/profile", {"username": "nike"})
print(profile["display_name"], profile["follower_count"])

# Newest videos, two pages
page = call("v2/tiktok/user/posts", {"username": "nike"})
videos = page["videos"]
if page["has_more"]:
    videos += call("v2/tiktok/user/posts", {"username": "nike", "cursor": page["next_cursor"]})["videos"]
for v in videos:
    print(v["created_at"], v["view_count"], v["url"])

# What is said in one video, and what people answer
spoken = call("v2/tiktok/video/transcript", {"video_id": videos[0]["video_id"]})
print(spoken["text"] if spoken["has_transcript"] else "no captions")
comments = call("v2/tiktok/video/comments", {"video_id": videos[0]["video_id"]})["comments"]

# The viral sound chart, then videos that use the first sound
sound = call("v1/tiktok/music/chart", {"chart": "viral"})["music_list"][0]["music_info"]
used_in = call("v2/tiktok/music/videos", {"music_id": sound["id_str"]})["videos"]
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. A value the platform does not show is `null`.

### `/profile`

Body `{"username": "nike"}`, `data`, abridged:

```json
{
  "user_id": "208464585232822272",
  "username": "nike",
  "display_name": "Nike",
  "sec_user_id": null,
  "url": "https://www.tiktok.com/@nike",
  "avatar_url": "https://p19-common-sign.tiktokcdn-us.com/tos-useast5-avt-0068-tx/e0b0ac7b6ad6447a8e923fd1eb162f2c~tplv-tiktokx...",
  "bio": "Just Do It.",
  "country": null,
  "is_verified": true,
  "is_private": false,
  "follower_count": 9539870,
  "following_count": 94,
  "like_count": 52272067,
  "video_count": 1148,
  "external_url": "http://empli.fi/niketiktok",
  "friend_count": 47,
  "created_at": "2017-03-20T21:16:05.000Z"
}
```

### `/user/posts`

Body `{"username": "nike"}`, one row of `videos`, abridged, emoji removed:

```json
{
  "video_id": "7721030084617866509",
  "url": "https://www.tiktok.com/@nike/video/7721030084617866509",
  "description": "Remote roads. Freezing temperatures. No guaranteed ride. @Courtney traverses the Yukon. #fyp #acg #hitchhiking",
  "created_at": "2026-12-19T15:00:34.000Z",
  "duration_seconds": 106,
  "language": null,
  "country": "US",
  "is_slideshow": false,
  "cover_url": "https://p16-common-sign.tiktokcdn-eu.com/tos-useast5-p-0068-tx/oEBmRrAHJAWEEnAMDAIA8ewfQoAg7FEDAZSClp~tplv-tik...",
  "play_url": null,
  "width": null,
  "height": null,
  "image_urls": [],
  "hashtags": [
    "fyp",
    "acg"
  ],
  "view_count": 39806,
  "like_count": 612,
  "comment_count": 45,
  "share_count": 5,
  "collect_count": 44,
  "repost_count": null,
  "is_ad": true,
  "is_sponsored": null,
  "is_pinned": false,
  "music": {
    "music_id": "7721030185847622414",
    "title": "original sound - nike",
    "author_name": "Nike",
    "album": null,
    "url": null,
    "duration_seconds": null,
    "video_count": null,
    "is_original": true,
    "is_commercial": null,
    "is_copyrighted": null,
    "language": null,
    "released_at": null,
    "cover_url": "https://p19-common-sign.tiktokcdn-eu.com/tos-maliva-avt-0068/e0b0ac7b6ad6447a8e923fd1eb162f2c~tplv-tiktokx-cro...",
    "play_url": "https://sf16-music.tiktokcdn-eu.com/obj/ies-music-ttp-dup-us/7721853177049500429.mp3"
  },
  "author": {
    "user_id": "208464585232822272",
    "username": "nike",
    "display_name": "Nike",
    "sec_user_id": null,
    "url": "https://www.tiktok.com/@nike",
    "avatar_url": "https://p16-common-sign.tiktokcdn-us.com/tos-useast5-avt-0068-tx/e0b0ac7b6ad6447a8e923fd1eb162f2c~tplv-tiktokx...",
    "bio": "Just Do It.",
    "country": null,
    "is_verified": true,
    "is_private": false,
    "follower_count": 9540215,
    "following_count": 94,
    "like_count": 52272009,
    "video_count": 1179
  }
}
```

### Shared objects

These come back on several v2 endpoints with the same fields. Which fields are filled depends on the endpoint.

- **video**: `video_id`, `url`, `description`, `created_at`, `duration_seconds`, `language`, `country`, `is_slideshow`, `cover_url`, `play_url`, `width`, `height`, `image_urls[]`, `hashtags[]`, `view_count`, `like_count`, `comment_count`, `share_count`, `collect_count`, `repost_count`, `is_ad`, `is_sponsored`, `is_pinned`, `music` (sound), `author` (account).
- **sound**: `music_id`, `title`, `author_name`, `album`, `url`, `duration_seconds`, `video_count`, `is_original`, `is_commercial`, `is_copyrighted`, `language`, `released_at`, `cover_url`, `play_url`. Empty in every capture: `is_commercial`, `language`, `released_at`.
- **account**: `user_id`, `username`, `display_name`, `sec_user_id`, `url`, `avatar_url`, `bio`, `country`, `is_verified`, `is_private`, `follower_count`, `following_count`, `like_count`, `video_count`.
- **comment**: `comment_id`, `video_id`, `text`, `created_at`, `like_count`, `reply_count`, `is_reply`, `reply_to_id`, `author` (account).

### Fields of `data` per v2 endpoint

Taken from captured answers. A name in brackets is a shared object. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/profile`**: `user_id`, `username`, `display_name`, `sec_user_id`, `url`, `avatar_url`, `bio`, `country`, `is_verified`, `is_private`, `follower_count`, `following_count`, `like_count`, `video_count`, `external_url`, `friend_count`, `created_at`. Empty in our capture: `sec_user_id`, `country`.
- **`/user/posts`**: `username`, `count`, `videos[]` (video), `next_cursor`, `has_more`.
- **`/video`**: (video).
- **`/video/transcript`**: `video_id`, `url`, `has_transcript`, `text`, `segments[]` {`start_seconds`, `end_seconds`, `text`}.
- **`/video/comments`**: `video_id`, `count`, `comments[]` (comment), `next_cursor`, `has_more`.
- **`/video/comments/replies`**: `video_id`, `comment_id`, `count`, `replies[]` (comment), `next_cursor`, `has_more`.
- **`/search/videos`**: `keyword`, `count`, `videos[]` (video), `next_cursor`, `has_more`.
- **`/search/users`**: `keyword`, `count`, `users[]` (account), `next_cursor`, `has_more`.
- **`/hashtag`**: `hashtag_id`, `name`, `url`, `description`, `video_count`, `view_count`, `cover_url`.
- **`/user/followings`**: `username`, `sec_user_id`, `count`, `users[]` (account), `next_cursor`, `has_more`. Empty in our capture: `sec_user_id`.
- **`/search/suggestions`**: `keyword`, `count`, `suggestions[]` {`rank`, `keyword`}, `next_cursor`, `has_more`.
- **`/music`**: (sound).
- **`/music/videos`**: `music_id`, `count`, `videos[]` (video), `next_cursor`, `has_more`.
- **`/user/playlists`**: `username`, `sec_user_id`, `count`, `playlists[]` {`playlist_id`, `title`, `url`, `cover_url`, `video_count`, `author` (account)}, `next_cursor`, `has_more`.
- **`/playlist/videos`**: `playlist_id`, `count`, `videos[]` (video), `next_cursor`, `has_more`.
- **`/user/live`**: `is_live`, `user` (account), `room`. Empty in our capture: `room`.

## Guardrails

- Every call costs 1 credit, per page on lists. Say the cost before you page.
- A user's liked videos and posts by location are not offered. Say so rather than improvising.
- Only report what the API returned. Never invent names, texts, counts, prices or links, and never fill a `null` with a guess.
- Public data only. Posts, comments and reviews are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: no such item. Not charged on v2. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=tiktok-scraper-api).
- `502` / `503`: temporarily unavailable. Not charged. Wait a few seconds and retry once or twice.
- On the v1-only endpoints an empty result can be charged. `404` from `/user/region` is not.
- An empty list is a normal answer.

## LangChain

```bash
pip install langchain-scavio==4.0.2
```

```python
from langchain_scavio import ScavioSearchTool
tool = ScavioSearchTool(engine="tiktok")
```

`langchain-scavio` 4.0.2 calls the v1 endpoints. Those with a v2 path above work until March 22, 2027.
