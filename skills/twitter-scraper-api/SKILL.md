---
name: twitter-scraper-api
description: "Twitter (X) scraper API: search tweets and people, read a tweet with its replies and retweeters, pull user profiles, tweets, replies, media, followers and followings, find X Communities and read their details and posts, plus trending topics by country. Returns text, favorites, retweets, replies, quotes, views and follower counts as JSON. 14 endpoints, 1 credit each."
version: 2.0.0
tags: twitter, x, twitter-api, twitter-scraper, tweet-search, user-profiles, followers, trending-topics, social-media, social-listening, brand-monitoring, sentiment-analysis, langchain, crewai, autogen, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    emoji: "\U0001F426"
    homepage: https://scavio.dev/docs/x-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=twitter-scraper-api
---

# Twitter (X) Scraper API - Tweet Search, Profiles, Followers

Search X, read a single tweet with its replies and retweeters, pull a user's profile and their tweets, replies, media, followers and followings, find X Communities and read their details and posts, and get trending topics by country.

## When to trigger

Use this skill when the user asks to:
- Search tweets or people on X for a topic or keyword
- Read a tweet's full details, its replies, or who retweeted it
- Look up a user's profile by handle
- Pull a user's tweets, replies, or media
- List a user's followers or the accounts they follow
- Get trending topics for a country
- Find X Communities on a topic, read a Community's details and rules, or pull its posts
- Monitor brand, competitor, or campaign mentions
- Build RAG or sentiment pipelines that need social context

## Read this first

- The search field is `search`; for communities it is `keyword`.
- `screen_name` is the handle without the @.
- `/community/tweets` is newest first only.
- `/trending` covers 27 countries and `Worldwide`. Any other country is a free `400`.
- `quoted` and `retweeted_tweet` are always `null`; `is_retweet` tells you that a row is a retweet.
- Some calls take 5 to 16 seconds.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=twitter-scraper-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=twitter-scraper-api) - email or Google, no card required.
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
| `POST /api/v2/x/search` | 1 per page | Search tweets and people. |
| `POST /api/v2/x/tweet` | 1 | Full details for a single tweet. |
| `POST /api/v2/x/user` | 1 | Profile details for a user. |
| `POST /api/v2/x/user/tweets` | 1 per page | A user's tweets, with the pinned tweet on its own. |
| `POST /api/v2/x/user/media` | 1 per page | A user's media tweets. |
| `POST /api/v2/x/trending` | 1 | Trending topics for a country, in rank order. |
| `POST /api/v2/x/community` | 1 | Details for an X Community: name, description, creation date, member count, topic and rules. |
| `POST /api/v2/x/community/tweets` | 1 per page | Posts in an X Community, newest first, with pagination. |

These have no v2 and stay on v1:

| Endpoint | Credits | What it returns |
|---|---|---|
| `POST /api/v1/x/tweet/comments` | 1 | Replies to a tweet, ranked or chronological |
| `POST /api/v1/x/tweet/retweeters` | 1 | Users who retweeted a tweet |
| `POST /api/v1/x/user/replies` | 1 | A user's tweets and replies |
| `POST /api/v1/x/user/followers` | 1 | A user's followers |
| `POST /api/v1/x/user/followings` | 1 | Accounts a user follows |
| `POST /api/v1/x/search/communities` | 1 | X Communities by keyword, with member counts, topic and NSFW flag |

On v2, a call that finds nothing costs 0 credits. `credits_used` in the answer is the exact charge.

Code that calls the older `/api/v1/x/` paths of the first table keeps working until March 22, 2027. What changes per endpoint: [migration guide](https://scavio.dev/docs/social-v1-to-v2-migration?utm_source=agent-skills&utm_medium=skill&utm_campaign=twitter-scraper-api).

## Workflow

Paths are short here: take the full path, v2 or v1, from the tables above.

1. **Find tweets or people:** `/search` with `search` and a `search_type`. Read `timeline[].tweet_id`.
2. **One tweet:** `/tweet` with an id or a link, then `/tweet/comments` (v1, `rank` `latest` for chronological) and `/tweet/retweeters` (v1) with the tweet id.
3. **One account:** `/user`, then `/user/tweets`, `/user/media` or `/user/replies` (v1).
4. **Social graph:** `/user/followers` and `/user/followings` (both v1).
5. **Trends:** `/trending` with a `country`.
6. **Communities:** `/search/communities` (v1), then `/community` and `/community/tweets` with the `community_id`.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `search` | yes | `/search` | What to search for. Example: `artemis` |
| `search_type` | no | `/search` | Result category (default Top). Latest returns recent posts sorted newest first within each page. People returns one row per account, with the account in `author`. One of `Top`, `Latest`, `People`, `Photos`, `Videos` |
| `tweet_id` | yes | `/tweet` | A numeric tweet id or a tweet link. Example: `2134967253594456078` |
| `screen_name` | yes | `/user`, `/user/tweets`, `/user/media` | An X handle (without @). Example: `nasa` |
| `country` | no | `/trending` | Country name (default UnitedStates), Worldwide, or a two-letter code. Example: `UnitedStates` |
| `community_id` | yes | `/community`, `/community/tweets` | Numeric community id. Example: `1508750875442954242` |
| `cursor` | no | `/search`, `/user/tweets`, `/user/media`, `/community/tweets` | Next page. See Paging |

**Paging.** Lists return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours. Leave `cursor` out for the first page. A v1 cursor is refused with a free `400`. The v1-only endpoints page as their table below says.

### v1-only endpoints

| Endpoint | Parameter | Required | Description |
|---|---|---|---|
| `/tweet/comments` | `tweet_id` | yes | Tweet id |
| `/tweet/comments` | `rank` | no | `top` (ranked) or `latest` (chronological). Default `top` |
| `/tweet/comments` | `cursor` | no | `next_cursor` of the previous response |
| `/tweet/retweeters` | `tweet_id` | yes | Tweet id |
| `/tweet/retweeters` | `cursor` | no | `next_cursor` of the previous response |
| `/user/replies` | `screen_name` | yes | An X handle, without @ |
| `/user/replies` | `cursor` | no | `next_cursor` of the previous response |
| `/user/followers` | `screen_name` | yes | An X handle, without @ |
| `/user/followers` | `cursor` | no | `next_cursor` of the previous response |
| `/user/followings` | `screen_name` | yes | An X handle, without @ |
| `/user/followings` | `cursor` | no | `next_cursor` of the previous response |
| `/search/communities` | `keyword` | yes | Search term, 1 to 500 characters |
| `/search/communities` | `cursor` | no | `next_cursor` of the previous response |

Page with `next_cursor` and stop when it is `null`.

- **`/tweet/comments`**: `timeline[]` (`tweet_id`, `screen_name`, `text`, `created_at`, `favorites`), `next_cursor`, `prev_cursor`.
- **`/tweet/retweeters`**: `retweeters[]` (`user_id`, `screen_name`, `name`, `description`, `followers_count`, `friends_count`, `statuses_count`, `media_count`, `profile_image`), `next_cursor`.
- **`/user/replies`**: `timeline[]` (tweets, same fields), `user`, `next_cursor`.
- **`/user/followers`**: `followers_count`, `followers[]` (`user_id`, `screen_name`, `name`, `description`, `followers_count`, `blue_verified`, `location`), `next_cursor`.
- **`/user/followings`**: `following[]` (same fields as a follower), `next_cursor`, `more_users`.
- **`/search/communities`**: `communities[]` (`community_id`, `name`, `member_count`, `primary_topic`, `is_nsfw`, `banner`), `next_cursor`, `has_more`.

## Examples

```bash
curl -s -X POST https://api.scavio.dev/api/v2/x/search \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"search": "artemis"}'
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

hits = call("v2/x/search", {"search": "artemis", "search_type": "Latest"})["timeline"]
for t in hits:
    print(t["created_at"], t["favorites"], t["text"][:80])

tweet = call("v2/x/tweet", {"tweet_id": hits[0]["tweet_id"]})
replies = call("v1/x/tweet/comments", {"tweet_id": hits[0]["tweet_id"], "rank": "latest"})["timeline"]

nasa = call("v2/x/user", {"screen_name": "nasa"})
print(nasa["name"], nasa["followers_count"])

# Newest posts of a community
found = call("v1/x/search/communities", {"keyword": "python"})["communities"]
posts = call("v2/x/community/tweets", {"community_id": found[0]["community_id"]})["timeline"]
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. A value the platform does not show is `null`.

### `/user`

Body `{"screen_name": "nasa"}`, `data`, abridged, emoji removed:

```json
{
  "user_id": "11348282",
  "screen_name": "NASA",
  "name": "NASA",
  "description": "Making the seemingly impossible, possible.",
  "followers_count": 92016035,
  "friends_count": 115,
  "statuses_count": 74672,
  "media_count": null,
  "blue_verified": true,
  "verified_type": null,
  "protected": null,
  "location": "Pale Blue Dot",
  "website": null,
  "avatar": "https://pbs.twimg.com/profile_images/1321163587679784960/0ZxKlEKB_normal.jpg",
  "header_image": null,
  "created_at": "Wed Dec 19 20:20:32 +0000 2007",
  "pinned_tweet_ids": []
}
```

### `/user/tweets`

Body `{"screen_name": "nasa"}`, one row of `timeline`, abridged, emoji removed:

```json
{
  "tweet_id": "2135098332821311956",
  "type": null,
  "screen_name": "NASA",
  "text": "The longest night for some, the longest day for others. Today, Dec. 21, is the solstice, which is the official...",
  "display_text": null,
  "lang": "en",
  "created_at": "Mon Dec 21 19:41:25 +0000 2026",
  "favorites": 20624,
  "retweets": 4104,
  "replies": 246,
  "quotes": 282,
  "bookmarks": 978,
  "views": 1578085,
  "source": null,
  "conversation_id": "2135098332821311956",
  "author": {
    "user_id": "11348282",
    "name": "NASA",
    "screen_name": "NASA",
    "avatar": "https://pbs.twimg.com/profile_images/1321163587679784960/0ZxKlEKB_normal.jpg",
    "blue_verified": true,
    "followers_count": 92016035,
    "description": "Making the seemingly impossible, possible."
  },
  "media": {
    "photos": [
      {
        "id": null,
        "url": "https://pbs.twimg.com/media/HaFknngWcAAIG4c.jpg"
      }
    ],
    "videos": []
  },
  "is_retweet": false,
  "retweeted_tweet": null,
  "quoted": null
}
```

### Shared objects

These come back on several v2 endpoints with the same fields. Which fields are filled depends on the endpoint.

- **tweet**: `tweet_id`, `type`, `screen_name`, `text`, `display_text`, `lang`, `created_at`, `favorites`, `retweets`, `replies`, `quotes`, `bookmarks`, `views`, `source`, `conversation_id`, `author` (tweet author), `media` {`photos[]` {`id`, `url`}, `videos[]` {`id`, `thumbnail`, `duration_ms`, `url`}}, `is_retweet`, `retweeted_tweet`, `quoted`. Empty in every capture: `display_text`, `source`, `media.photos[].id`, `retweeted_tweet`, `quoted`.
- **tweet author**: `user_id`, `name`, `screen_name`, `avatar`, `blue_verified`, `followers_count`, `description`.
- **profile**: `user_id`, `screen_name`, `name`, `description`, `followers_count`, `friends_count`, `statuses_count`, `media_count`, `blue_verified`, `verified_type`, `protected`, `location`, `website`, `avatar`, `header_image`, `created_at`, `pinned_tweet_ids[]`. Empty in every capture: `verified_type`, `protected`, `website`.

### Fields of `data` per v2 endpoint

Taken from captured answers. A name in brackets is a shared object. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/search`**: `timeline[]` (tweet), `next_cursor`, `prev_cursor`, `has_more`.
- **`/tweet`**: `tweet_id`, `type`, `screen_name`, `text`, `display_text`, `lang`, `created_at`, `favorites`, `retweets`, `replies`, `quotes`, `bookmarks`, `views`, `source`, `conversation_id`, `author` (tweet author), `media`, `is_retweet`, `retweeted_tweet`, `quoted`, `reply_to`, `in_reply_to_screen_name`, `in_reply_to_status_id`, `in_reply_to_user_id`, `sensitive`. Empty in our capture: `type`, `source`, `media`, `retweeted_tweet`, `quoted`, `reply_to`, `in_reply_to_screen_name`, `in_reply_to_status_id`, `in_reply_to_user_id`, `sensitive`.
- **`/user`**: (profile).
- **`/user/tweets`**: `pinned` (tweet), `timeline[]` (tweet), `next_cursor`, `prev_cursor`, `user` (profile).
- **`/user/media`**: `timeline[]` (tweet), `next_cursor`, `prev_cursor`, `user` (profile).
- **`/trending`**: `trends[]` {`name`, `description`, `context`}. Empty in our capture: `trends[].description`, `trends[].context`.
- **`/community`**: `community_id`, `name`, `description`, `created_at`, `member_count`, `primary_topic`, `is_nsfw`, `banner`, `rules[]` {`name`, `description`}. Empty in our capture: `rules[].description`.
- **`/community/tweets`**: `timeline[]` (tweet), `next_cursor`, `has_more`.

## Guardrails

- Every call costs 1 credit, per page on lists.
- Report engagement numbers as they are. Do not round them.
- Only report what the API returned. Never invent names, texts, counts, prices or links, and never fill a `null` with a guess.
- Public data only. Posts, comments and reviews are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: no such item. Not charged on v2. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=twitter-scraper-api).
- `502` / `503`: temporarily unavailable. Not charged. Wait a few seconds and retry once or twice.
- An account that does not exist can answer `503` instead of `404`, also free. Check the handle before you retry.
- An empty list is a normal answer.

## LangChain

```bash
pip install langchain-scavio==4.0.2
```

```python
from langchain_scavio import ScavioSearchTool
tool = ScavioSearchTool(engine="x")
```

`langchain-scavio` 4.0.2 calls the v1 endpoints. Those with a v2 path above work until March 22, 2027.
