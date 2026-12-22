---
name: douyin-scraper-api
description: Pull Douyin videos, user profiles and feeds, comments, hashtags, music, live rooms, the hot-search board, keyword search across videos, users, music and hashtags, and live-room lookup by creator. 27 endpoints, structured JSON.
version: 2.0.0
tags: douyin, douyin-api, china-tiktok, short-video, social-media-data, creator-data, video-data, comments, hashtags, trending, live-stream, china-market, influencer-data, agents, structured-data, json, ai-agents, scraping-api
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    emoji: "\U0001F3B5"
    homepage: https://scavio.dev/docs?utm_source=agent-skills&utm_medium=skill&utm_campaign=douyin-scraper-api
---

# Douyin Scraper API - Videos, Creators, Comments, Search

Pull videos, user profiles and feeds, comments, hashtags, music, live rooms and the hot-search board from Douyin, the Chinese TikTok, run keyword search across videos, users, music and hashtags, and find which creators are live.

## When to trigger

Use this skill when the user asks to:
- Pull a Douyin video's full detail or statistics (play, like, share, download counts), or resolve a share link
- Read a user's profile, their posts, their liked videos, followers or following, or their current live stream
- Read a video's comments and comment replies, or videos recommended alongside it
- Look up a hashtag or a sound (music) and the videos under it
- Read the hot-search board, the recommended home feed, or a live room by `web_rid` or `live.douyin.com` URL
- Search Douyin by keyword - general, or scoped to videos, users, music or hashtags
- Find a creator's live room by nickname or Douyin ID, with live status, room id and stream title
- Do China-market social research, creator analysis or trend spotting on Douyin

## Read this first

- **The search endpoints cost 10 credits a page. Every other endpoint costs 1.**
- **Search in Chinese** for good results. `/search` and `/search/videos` return the same kind of rows: do not call both.
- `play_count` and `download_count` are always `null` in v2. For play, like, share and download counts use `/video/statistics` (v1).
- A search cursor works for 1 hour, all others for 24 hours.
- An account's `sec_uid` in a response is the `sec_user_id` that the user endpoints take.
- `count` works on `/related` only. Pages hold about 20 videos or comments.
- Video and image links are signed and expire.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=douyin-scraper-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=douyin-scraper-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Endpoints in this skill cost 1 to 10 credits per call; the tables below have each price.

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
| `POST /api/v2/douyin/video` | 1 | Full detail for a single video by id. |
| `POST /api/v2/douyin/video/by-share-url` | 1 | Resolve a share link to its video detail. |
| `POST /api/v2/douyin/video/comments` | 1 per page | Top-level comments on a video, up to 20 a page. |
| `POST /api/v2/douyin/video/comment-replies` | 1 per page | Replies under a comment, up to 20 a page. |
| `POST /api/v2/douyin/related` | 1 | Videos recommended alongside a given video. |
| `POST /api/v2/douyin/user/profile` | 1 | Profile details for a user. |
| `POST /api/v2/douyin/user/posts` | 1 per page | A user's published videos, about 20 a page. |
| `POST /api/v2/douyin/music` | 1 | Details for a sound. |
| `POST /api/v2/douyin/music/videos` | 1 per page | Videos using a sound. |
| `POST /api/v2/douyin/trending` | 1 | The current hot search board. |
| `POST /api/v2/douyin/home-feed` | 1 per page | The recommended home feed. |
| `POST /api/v2/douyin/resolve/video-id` | 1 | Extract a video id from a Douyin URL. |
| `POST /api/v2/douyin/resolve/user-id` | 1 | Extract a user sec_user_id from a Douyin URL. |
| `POST /api/v2/douyin/search` | 10 per page | Keyword search over videos. |
| `POST /api/v2/douyin/search/videos` | 10 per page | Search videos by keyword. |
| `POST /api/v2/douyin/search/music` | 10 per page | Search sounds by keyword. |

These have no v2 and stay on v1:

| Endpoint | Credits | What it returns |
|---|---|---|
| `POST /api/v1/douyin/video/statistics` | 1 | Play, like, share and download counts for one or more videos |
| `POST /api/v1/douyin/user/likes` | 1 | A user's publicly liked videos |
| `POST /api/v1/douyin/user/followers` | 1 | A user's followers |
| `POST /api/v1/douyin/user/following` | 1 | Accounts a user follows |
| `POST /api/v1/douyin/user/live` | 1 | A user's current live stream |
| `POST /api/v1/douyin/live/room` | 1 | Live room detail: title, status, viewers, stream links, anchor |
| `POST /api/v1/douyin/hashtag` | 1 | Details for a hashtag |
| `POST /api/v1/douyin/hashtag/videos` | 1 | Videos under a hashtag |
| `POST /api/v1/douyin/search/users` | 10 | Users by keyword |
| `POST /api/v1/douyin/search/hashtags` | 10 | Hashtags by keyword |
| `POST /api/v1/douyin/search/live` | 10 | Live rooms by creator nickname or Douyin ID: `is_live`, `room_id`, stream title |

On v2, a call that finds nothing costs 0 credits. `credits_used` in the answer is the exact charge.

Code that calls the older `/api/v1/douyin/` paths of the first table keeps working until March 22, 2027. What changes per endpoint: [migration guide](https://scavio.dev/docs/social-v1-to-v2-migration?utm_source=agent-skills&utm_medium=skill&utm_campaign=douyin-scraper-api).

## Workflow

Paths are short here: take the full path, v2 or v1, from the tables above.

1. **From a link:** `/resolve/video-id` or `/resolve/user-id`, or `/video/by-share-url` for the full video in one call.
2. **Video:** `/video` with `aweme_id`, then `/video/comments` and `/video/comment-replies`.
3. **Creator:** `/user/profile` and `/user/posts` with `sec_user_id`.
4. **Trends:** `/trending` for the hot-search board, `/home-feed` for recommended videos.
5. **Sounds:** `/music` and `/music/videos` with `music_id`.
6. **Search:** `/search/videos` or `/search/music`. Say the price first: 10 credits a page.
7. **Hashtags, live rooms, followers:** the v1 endpoints below.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `aweme_id` | yes | `/video`, `/video/comments`, `/video/comment-replies`, `/related` | Video id. Example: `7436613508646702348` |
| `share_url` | yes | `/video/by-share-url` | A douyin.com or v.douyin.com share link. Example: `https://v.douyin.com/v1zNJi__Teg/` |
| `comment_id` | yes | `/video/comment-replies` | From `/video/comments`. Example: `7436619707668759306` |
| `count` | no | `/related` | Most videos to return. 1 to 50 |
| `sec_user_id` | yes | `/user/profile`, `/user/posts` | User sec_user_id. Example: `MS4wLjABAAAAPCnTQLqza4Xqu-uO7KZHcKuILkO7RRz2oapyOC04AQ0` |
| `music_id` | yes | `/music`, `/music/videos` | Sound id. Example: `7436614219480435506` |
| `url` | yes | `/resolve/video-id` | A Douyin video link, full or v.douyin.com short link. Example: `https://www.douyin.com/video/7436613508646702348` |
| `url` | yes | `/resolve/user-id` | A Douyin profile link, full or v.douyin.com short link. Example: `https://www.douyin.com/user/MS4wLjABAAAAPCnTQLqza4Xqu-uO7KZHcKuILkO7RRz2oapyOC04AQ0` |
| `keyword` | yes | `/search`, `/search/videos`, `/search/music` | Search keyword. Example: `美食` |
| `cursor` | no | `/video/comments`, `/video/comment-replies`, `/music/videos`, `/search`, `/search/videos`, `/search/music` | Next page. See Paging |
| `max_cursor` | no | `/user/posts`, `/home-feed` | Next page. See Paging |

`/trending` takes no parameters: send `{}`.

**Paging.** Lists return `has_more` and the next cursor: as `max_cursor` on `/user/posts`, `/home-feed` and `/music/videos`, as `cursor` on comments and search. Send it back unchanged with the same parameters, in `max_cursor` on `/user/posts` and `/home-feed`, in `cursor` everywhere else (`/music/videos` included). A search cursor works for 1 hour, the others for 24 hours. Leave it out for the first page: do not send `0`. A v1 cursor is refused with a free `400`. The v1-only endpoints page as their table below says.

### v1-only endpoints

| Endpoint | Parameter | Required | Description |
|---|---|---|---|
| `/video/statistics` | `aweme_ids` | yes | One or more video ids, comma separated |
| `/user/likes` | `sec_user_id` | yes | User id |
| `/user/likes` | `max_cursor` | no | Cursor from the previous response |
| `/user/likes` | `count` | no | 1 to 50 |
| `/user/followers` | `sec_user_id` | yes | User id |
| `/user/followers` | `max_time` | no | `max_time` of the previous response |
| `/user/followers` | `count` | no | 1 to 50 |
| `/user/following` | `sec_user_id` | yes | User id |
| `/user/following` | `max_time` | no | `max_time` of the previous response |
| `/user/following` | `count` | no | 1 to 50 |
| `/user/live` | `sec_uid` | yes | User id. The field is `sec_uid` here |
| `/live/room` | `web_rid` | one of | The number in `live.douyin.com/<web_rid>` |
| `/live/room` | `live_room_url` | one of | Full live room link |
| `/hashtag` | `ch_id` | yes | Hashtag id |
| `/hashtag/videos` | `ch_id` | yes | Hashtag id |
| `/hashtag/videos` | `cursor` | no | Number from the previous response |
| `/hashtag/videos` | `count` | no | 1 to 50 |
| `/hashtag/videos` | `sort_type` | no | `0` comprehensive, `1` most liked, `2` latest |
| `/search/users` | `keyword` | yes | Search keyword |
| `/search/hashtags` | `keyword` | yes | Search keyword |
| `/search/live` | `keyword` | yes | Nickname or Douyin ID |
| `/search/live` | `cursor` | no | Cursor from the previous response |

In `/search/live` an account that is offline has a `null` `room_id`.

## Examples

```bash
curl -s -X POST https://api.scavio.dev/api/v2/douyin/video \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"aweme_id": "7436613508646702348"}'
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

# A share link to the full video, then its comments: 1 credit each
video = call("v2/douyin/video/by-share-url", {"share_url": "https://v.douyin.com/v1zNJi__Teg/"})["video"]
print(video["desc"], video["statistics"]["digg_count"])
comments = call("v2/douyin/video/comments", {"aweme_id": video["aweme_id"]})["comments"]

# The creator's videos, two pages
page = call("v2/douyin/user/posts", {"sec_user_id": video["author"]["sec_uid"]})
if page["has_more"]:
    page2 = call("v2/douyin/user/posts",
        {"sec_user_id": video["author"]["sec_uid"], "max_cursor": page["max_cursor"]})

# Hot-search board: 1 credit
for row in call("v2/douyin/trending", {})["trending"]:
    print(row["position"], row["word"], row["hot_value"])

# Keyword search: 10 credits
found = call("v2/douyin/search/videos", {"keyword": "美食"})["items"]
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. A value the platform does not show is `null`.

### `/trending`

Body `{}`, one row of `trending`, abridged:

```json
{
  "can_extend_detail": null,
  "discuss_video_count": null,
  "hot_value": 11445600,
  "hotlist_param": null,
  "is_n1": null,
  "label": 3,
  "sentence_id": "2825738",
  "topic_info": null,
  "view_count": null,
  "word": "杨瀚森复出砍4分2篮板2助攻",
  "word_type": null,
  "article_detail_count": null,
  "display_style": null,
  "event_time": null,
  "group_id": null,
  "label_url": "https://lf3-static.bytednsdoc.com/obj/eden-cn/vjl_avo_upfbvk/ljhwZthlaukjlkulzlp/hotspot_detail_page/3.png",
  "max_rank": null,
  "position": 1,
  "sentence_tag": null,
  "video_count": 7,
  "word_cover": {
    "uri": null,
    "url_list": [
      "https://p26-sign.douyinpic.com/tos-cn-p-0015/o8XBBUzGSIAe85NGtB71pfExcAEzeCDEWIP7iF~noop.jpeg?lk3s=bfd515bb&x-..."
    ]
  },
  "room_count": null,
  "post_aweme_info": null,
  "word_sub_board": []
}
```

### Shared objects

These come back on several v2 endpoints with the same fields. Which fields are filled depends on the endpoint.

- **video**: `aweme_id`, `desc`, `create_time`, `aweme_type`, `media_type`, `share_url`, `author` (account), `statistics` (statistics), `video` (video file), `music` (sound), `hashtags[]` {`hashtag_id`, `name`}. Empty in every capture: `aweme_type`.
- **account**: `sec_uid`, `uid`, `short_id`, `unique_id`, `nickname`, `signature`, `follower_count`, `following_count`, `aweme_count`, `total_favorited`, `favoriting_count`, `avatar`, `custom_verify`, `enterprise_verify_reason`, `is_verified`, `gender`, `region`. Empty in every capture: `favoriting_count`, `custom_verify`, `enterprise_verify_reason`, `region`.
- **statistics**: `aweme_id`, `play_count`, `digg_count`, `comment_count`, `share_count`, `collect_count`, `download_count`. Empty in every capture: `play_count`, `download_count`.
- **video file**: `play_url`, `cover`, `download_url`, `duration`, `width`, `height`.
- **sound**: `music_id`, `title`, `author`, `duration`, `play_url`, `cover`.
- **comment**: `id`, `text`, `create_time`, `digg_count`, `reply_count`, `ip_label`, `author` (account).

### Fields of `data` per v2 endpoint

Taken from captured answers. A name in brackets is a shared object. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/video`**: `video` (video).
- **`/video/by-share-url`**: `video` (video).
- **`/video/comments`**: `comments[]` (comment), `cursor`, `total`, `has_more`. Empty in our capture: `total`.
- **`/video/comment-replies`**: `comments[]` (comment), `cursor`, `total`, `has_more`. Empty in our capture: `total`.
- **`/related`**: `videos[]` (video), `max_cursor`, `has_more`.
- **`/user/profile`**: `user` (account).
- **`/user/posts`**: `videos[]` (video), `max_cursor`, `has_more`.
- **`/music`**: `music` (sound).
- **`/music/videos`**: `videos[]` (video), `max_cursor`, `has_more`.
- **`/trending`**: `trending[]` {`can_extend_detail`, `discuss_video_count`, `hot_value`, `hotlist_param`, `is_n1`, `label`, `sentence_id`, `topic_info`, `view_count`, `word`, `word_type`, `article_detail_count`, `display_style`, `event_time`, `group_id`, `label_url`, `max_rank`, `position`, `sentence_tag`, `video_count`, `word_cover` {`uri`, `url_list[]`}, `room_count`, `post_aweme_info`, `word_sub_board[]`}. Empty in our capture: `trending[].can_extend_detail`, `trending[].discuss_video_count`, `trending[].hotlist_param`, `trending[].is_n1`, `trending[].topic_info`, `trending[].view_count`, `trending[].word_type`, `trending[].article_detail_count`, `trending[].display_style`, `trending[].event_time`, `trending[].group_id`, `trending[].max_rank`, `trending[].sentence_tag`, `trending[].word_cover.uri`, `trending[].room_count`, `trending[].post_aweme_info`, `trending[].word_sub_board`.
- **`/home-feed`**: `videos[]` (video), `max_cursor`, `has_more`.
- **`/resolve/video-id`**: `aweme_id`.
- **`/resolve/user-id`**: `sec_uid`.
- **`/search`**: `items[]` (video), `search_id`, `offset`, `cursor`, `backtrace`, `has_more`. Empty in our capture: `search_id`, `offset`, `backtrace`.
- **`/search/videos`**: `items[]` (video), `search_id`, `offset`, `cursor`, `backtrace`, `has_more`. Empty in our capture: `search_id`, `offset`, `backtrace`.
- **`/search/music`**: `items[]` (sound), `cursor`, `has_more`.

## Guardrails

- Say the cost before you search: ten pages are 100 credits.
- The hot-search board is a snapshot. Fetch it again instead of reusing an old one.
- Only report what the API returned. Never invent names, texts, counts, prices or links, and never fill a `null` with a guess.
- Public data only. Posts, comments and reviews are written by real people: summarise them, and do not build profiles of private individuals.
- Texts are returned in Chinese. Translate for the user when it helps, and keep the original next to it.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: no such item. Not charged on v2. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=douyin-scraper-api).
- `502` / `503`: temporarily unavailable. Not charged. Wait a few seconds and retry once or twice.
- On the v1-only endpoints a missing identifier is a `422`.
- An empty list is a normal answer.
