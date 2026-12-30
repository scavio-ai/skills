---
name: youtube-data-api
description: "YouTube data API: search videos, Shorts and channels, then pull video metadata, comments and replies, transcripts, related videos, download streams, channel info, videos and community posts, and a single community post with its comments. Returns title, view count, duration, published time, channel and caption fields as JSON. 17 endpoints, 1-5 credits each (1-6 from January 31, 2027)."
version: 4.0.0
tags: youtube, youtube-api, youtube-data-api, video-search, transcripts, captions, comments, channels, shorts, video-metadata, content-research, rag, langchain, crewai, autogen, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    emoji: "▶"
    homepage: https://scavio.dev/docs?utm_source=agent-skills&utm_medium=skill&utm_campaign=youtube-data-api
---

# YouTube Data API - Search, Videos, Comments, Transcripts, Channels

Search YouTube and retrieve videos, Shorts, search suggestions, video details, comments, transcripts, related videos, download streams, channel data (info, videos, Shorts, community posts), and a single community post with its comments.

## When to trigger

Use this skill when the user asks to:
- Find YouTube videos, shorts, or channels on a topic
- Get a video's details, view count or duration
- Read a video's comments and comment replies
- Pull a full transcript or timed subtitles for a video
- Get related videos or direct download stream URLs
- Look up a channel's info, videos, shorts, or community posts
- Resolve a channel handle or URL to a channel ID
- Read one community post by id or URL, or the comments under it

## Read this first

- **Prices differ:** `/search` and `/shorts` cost 2, `/streams` 3, `/transcript` 5, everything else 1. From January 31, 2027 `/streams` costs 6 and `/channel/videos` 2.
- **The search field is `search`, not `query`.**
- **`/search` finds videos, or channels with `type` `channel`.** Playlists, duration and feature filters (HD, 4K, subtitles, live) are not available and return a free `400`.
- `upload_date` works with `sort_by` `relevance` only. With `type` `channel` neither can be sent.
- `/related` has one page.
- `/channel/videos` has long videos only, newest first, 100 a page. No Shorts and no live streams.
- `chapters`, `keywords` and `captions` of a video are always empty. Ask `/transcript` directly: no transcript in that language is free.
- A `reply_cursor` must be sent with the `video_id` it came from.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=youtube-data-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=youtube-data-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Endpoints in this skill cost 1 to 5 credits per call (1 to 6 from January 31, 2027); the tables below have each price.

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
| `POST /api/v2/youtube/search` | 2 per page | Search YouTube videos, or channels with type channel. |
| `POST /api/v2/youtube/shorts` | 2 per page | Search YouTube Shorts. |
| `POST /api/v2/youtube/suggestions` | 1 | Autocomplete suggestions for a query. |
| `POST /api/v2/youtube/video` | 1 | Full details for a single video. |
| `POST /api/v2/youtube/comments` | 1 per page | Top-level comments for a video. Each comment with replies carries a reply_cursor. |
| `POST /api/v2/youtube/comments/replies` | 1 per page | Replies to a specific comment, by its reply_cursor. |
| `POST /api/v2/youtube/transcript` | 5 | Transcript/captions for a video (plain text or timed srt). |
| `POST /api/v2/youtube/related` | 1 | Videos related to a given video. |
| `POST /api/v2/youtube/channel/search` | 1 per page | Search for channels by name. |
| `POST /api/v2/youtube/channel` | 1 | Channel profile and about info. |
| `POST /api/v2/youtube/channel/videos` | 1 per page (2 from January 31, 2027) | A channel's uploaded videos, newest first, 100 a page. |
| `POST /api/v2/youtube/channel/community` | 1 per page | A channel's community posts. |
| `POST /api/v2/youtube/channel/resolve` | 1 | Resolve a channel @handle or URL to its id. |
| `POST /api/v2/youtube/community/post` | 1 | A single community post: text, author, likes, comment count, attached images, and a cursor for its comments. |
| `POST /api/v2/youtube/community/post/comments` | 1 per page | Comments on a community post, with likes, reply counts and pagination. |

These have no v2 and stay on v1:

| Endpoint | Credits | What it returns |
|---|---|---|
| `POST /api/v1/youtube/streams` | 3 (6 from January 31, 2027) | Direct playable and downloadable stream links |
| `POST /api/v1/youtube/channel/shorts` | 1 | A channel's Shorts |

On v2, a call that finds nothing costs 0 credits. `credits_used` in the answer is the exact charge.

Code that calls the older `/api/v1/youtube/` paths of the first table keeps working until March 22, 2027. On v1, `/transcript` costs 12 credits and `/channel` 3 from January 31, 2027; on v2 they stay at 5 and 1. What changes per endpoint: [migration guide](https://scavio.dev/docs/social-v1-to-v2-migration?utm_source=agent-skills&utm_medium=skill&utm_campaign=youtube-data-api).

## Workflow

Paths are short here: take the full path, v2 or v1, from the tables above.

1. **Find a video:** `/search` with `search`; add `sort_by` `view_count` for the most watched. Read `results[].video_id`.
2. **Details:** `/video` with a video id or watch link.
3. **Text:** `/transcript` with `format` `text`, or `srt` for timed subtitles.
4. **Discussion:** `/comments`, then `/comments/replies` with a comment's `reply_cursor`.
5. **Channel:** `/channel`, `/channel/videos`, `/channel/shorts` (v1) or `/channel/community` with an @handle, link or id.
6. **Community post:** a `post_id` from `/channel/community`, then `/community/post` and `/community/post/comments`.
7. **Download links:** `/streams` (v1).

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `search` | yes | `/search`, `/shorts`, `/suggestions`, `/channel/search` | What to search for. Example: `python tutorial` |
| `upload_date` | no | `/search` | Upload-time filter. Results then come in YouTube's own order, so sort_by other than relevance is refused. One of `last_hour`, `today`, `this_week`, `this_month`, `this_year` |
| `type` | no | `/search` | What to search. Default `video`. One of `video`, `channel` |
| `sort_by` | no | `/search`, `/shorts` | Order. Default `relevance`. One of `relevance`, `date`, `view_count`, `rating` |
| `language` | no | `/suggestions`, `/transcript` | Language code, default `en`. Example: `en` |
| `region` | no | `/suggestions` | Country code, default `US`. Example: `US` |
| `video_id` | yes | `/video`, `/comments`, `/transcript`, `/related` | Video id or watch URL. Example: `dQw4w9WgXcQ` |
| `video_id` | yes | `/comments/replies` | Video id or watch URL the comment is on; for a community post comment, the post id. Example: `dQw4w9WgXcQ` |
| `reply_cursor` | yes | `/comments/replies` | reply_cursor from a comment in the comments or community post comments endpoint |
| `format` | no | `/transcript` | text (plain) or srt (timed). One of `text`, `srt` |
| `channel_id` | yes | `/channel`, `/channel/videos`, `/channel/community` | Channel id, @handle, or URL. Example: `UCX6OQ3DkcsbYNE6H8uQQuVA` |
| `channel` | yes | `/channel/resolve` | A channel @handle or URL to resolve to an id. Example: `@MrBeast` |
| `post_id` | yes | `/community/post`, `/community/post/comments` | Community post id or post URL. Example: `UgkxX6gkDxQ0KRucvyG7NLui0LhjHp0CLlfZ` |
| `cursor` | no | `/search`, `/shorts`, `/comments`, `/comments/replies`, `/channel/search`, `/channel/videos`, `/channel/community`, `/community/post/comments` | Next page. See Paging |

**Paging.** Lists return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours. Leave `cursor` out for the first page. A v1 cursor is refused with a free `400`. The v1-only endpoints page as their table below says.

### v1-only endpoints

| Endpoint | Parameter | Required | Description |
|---|---|---|---|
| `/streams` | `video_id` | yes | Video id |
| `/channel/shorts` | `channel_id` | yes | Channel id, @handle, or URL |
| `/channel/shorts` | `cursor` | no | `next_cursor` of the previous response |

- **`/channel/shorts`**: `channel_id`, `results[]` {`video_id`, `title`, `url`, `thumbnail`, `view_count`}, `next_cursor`, `has_more`, `total_count`.
- **`/streams`**: `video_id`, `title`, `author`, `length_seconds`, `view_count`, `is_live`, `formats[]`, `adaptive_formats[]`, `available_qualities[]`, `expires_in_seconds`. The links expire: use them promptly.

## Examples

```bash
curl -s -X POST https://api.scavio.dev/api/v2/youtube/search \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"search": "python tutorial"}'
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

found = call("v2/youtube/search", {"search": "python tutorial", "sort_by": "view_count"})  # 2 credits
video_id = found["results"][0]["video_id"]

video = call("v2/youtube/video", {"video_id": video_id})
print(video["title"], video["view_count"])

# 5 credits, or free when the video has no transcript in this language
transcript = call("v2/youtube/transcript", {"video_id": video_id, "language": "en", "format": "text"})
print((transcript["content"] or "no transcript")[:500])

# A channel by handle: no need to resolve it to an id first
videos = call("v2/youtube/channel/videos", {"channel_id": "@freecodecamp"})["results"]
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. A value the platform does not show is `null`.

### `/search`

Body `{"search": "python tutorial"}`, one row of `results`, abridged:

```json
{
  "type": "video",
  "video_id": "fWjsdhR3z3c",
  "title": "Learn Python in Less than 10 Minutes for Beginners (Fast & Easy)",
  "url": "https://www.youtube.com/watch?v=fWjsdhR3z3c",
  "thumbnail": "https://i.ytimg.com/vi/fWjsdhR3z3c/hq720.jpg?sqp=-oaymwEcCNAFEJQDSFXyq4qpAw4IARUAAIhCGAFwAcABBg==&rs=AOn4CLDoA...",
  "duration_text": "10:30",
  "view_count": 2046580,
  "published_time": "5 years ago",
  "channel": {
    "id": "UCuudpdbKmQWq2PPzYgVCWlA",
    "name": "Indently",
    "url": "https://www.youtube.com/channel/UCuudpdbKmQWq2PPzYgVCWlA"
  }
}
```

### `/channel`

Body `{"channel_id": "UCX6OQ3DkcsbYNE6H8uQQuVA"}`, `data`, abridged:

```json
{
  "channel_id": "UCX6OQ3DkcsbYNE6H8uQQuVA",
  "title": "MrBeast",
  "description": "SUBSCRIBE FOR A COOKIE! New MrBeast or MrBeast Gaming video every single Saturday at noon eastern time! Accomp...",
  "handle": "@MrBeast",
  "url": "https://www.youtube.com/channel/UCX6OQ3DkcsbYNE6H8uQQuVA",
  "subscriber_count": 532000000,
  "video_count": 1024,
  "view_count": 151281160984,
  "country": "United States",
  "creation_date": "Feb 19, 2012",
  "creation_date_iso": "2012-02-19",
  "verified": true,
  "has_business_email": null,
  "avatar": "https://yt3.googleusercontent.com/nxYrc_1_2f77DoBadyxMTmv7ZpRZapHR5jbuYe7PlPd5cIRJxtNNEYyOC0ZsxaDyJJzXrnJiuDE=...",
  "banner": null,
  "links": []
}
```

### Shared objects

These come back on several v2 endpoints with the same fields. Which fields are filled depends on the endpoint.

- **video row**: `video_id`, `title`, `url`, `thumbnail`, `duration_text`, `view_count`, `published_time`, `channel` {`id`, `name`, `url`}.
- **comment**: `comment_id`, `text`, `like_count`, `reply_count`, `published_time`, `reply_cursor`, `author` (comment author).
- **comment author**: `channel_id`, `name`, `url`, `avatar`, `is_verified`, `is_creator`.

### Fields of `data` per v2 endpoint

Taken from captured answers. A name in brackets is a shared object. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/search`**: `results[]` {`type`, `video_id`, `title`, `url`, `thumbnail`, `duration_text`, `view_count`, `published_time`, `channel` {`id`, `name`, `url`}}, `shorts[]`, `channels[]`, `playlists[]`, `next_cursor`, `has_more`. Empty in our capture: `shorts`, `channels`, `playlists`.
- **`/shorts`**: `results[]` (video row), `next_cursor`, `has_more`.
- **`/suggestions`**: `suggestions[]`, `total_count`.
- **`/video`**: `video_id`, `title`, `author`, `channel_id`, `channel_url`, `published_at`, `description`, `length_seconds`, `view_count`, `keywords[]`, `thumbnail`, `playability_status`, `chapters`, `captions[]`. Empty in our capture: `keywords`, `chapters`, `captions`.
- **`/comments`**: `comments[]` (comment), `next_cursor`, `has_more`.
- **`/comments/replies`**: `replies[]` (comment), `next_cursor`, `has_more`.
- **`/transcript`**: `video_id`, `language_code`, `language_name`, `format`, `content`.
- **`/related`**: `results[]` (video row), `total_count`.
- **`/channel/search`**: `results[]` {`channel_id`, `name`, `handle`, `url`, `thumbnail`, `subscriber_count`, `description`, `verified`}, `next_cursor`, `has_more`, `total_count`.
- **`/channel`**: `channel_id`, `title`, `description`, `handle`, `url`, `subscriber_count`, `video_count`, `view_count`, `country`, `creation_date`, `creation_date_iso`, `verified`, `has_business_email`, `avatar`, `banner`, `links[]`. Empty in our capture: `has_business_email`, `banner`, `links`.
- **`/channel/videos`**: `channel_id`, `results[]` {`video_id`, `title`, `url`, `thumbnail`, `duration_text`, `view_count`, `published_time`, `is_live`}, `next_cursor`, `has_more`. Empty in our capture: `results[].is_live`.
- **`/channel/community`**: `channel_id`, `posts[]` {`post_id`, `url`, `text`, `author_name`, `author_channel_id`, `published_time`, `vote_count`, `comment_count`, `attachment_type`, `images[]`}, `next_cursor`, `has_more`.
- **`/channel/resolve`**: `channel_id`, `channel_url`.
- **`/community/post`**: `post_id`, `url`, `text`, `author_name`, `author_channel_id`, `author_url`, `author_avatar`, `published_time`, `vote_count`, `comment_count`, `attachment_type`, `images[]`, `comments_cursor`.
- **`/community/post/comments`**: `comments[]` (comment), `next_cursor`, `has_more`.

## Guardrails

- Say the cost before a job of many calls: 20 transcripts are 100 credits.
- Only report what the API returned. Never invent names, texts, counts, prices or links, and never fill a `null` with a guess.
- Public data only. Posts, comments and reviews are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: no such item. Not charged on v2. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=youtube-data-api).
- `502` / `503`: temporarily unavailable. Not charged. Wait a few seconds and retry once or twice.
- `400` on `/search`: most often a filter that is not available. Remove it and filter the rows yourself.
- An empty list is a normal answer.

## LangChain

```bash
pip install langchain-scavio==4.0.2
```

```python
from langchain_scavio import ScavioSearchTool
tool = ScavioSearchTool(engine="youtube")
```

`langchain-scavio` 4.0.2 calls the v1 endpoints. Those with a v2 path above work until March 22, 2027.
