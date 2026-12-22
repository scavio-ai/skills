---
name: reddit-search-api
description: Reddit search for posts, comments and subreddits plus post detail, threaded comments and reply expansion, subreddit metadata and feeds, redditor profiles with their posts and comments, the site-wide popular feed and trending searches. 14 endpoints, 1 credit each, structured JSON for sentiment analysis, brand monitoring and RAG.
version: 3.0.0
tags: reddit, reddit-api, reddit-search, subreddits, threaded-comments, social-listening, brand-monitoring, sentiment-analysis, market-research, rag, langchain, crewai, autogen, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    emoji: "\U0001F4AC"
    homepage: https://scavio.dev/docs/reddit-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=reddit-search-api
---

# Reddit Search API - Posts, Comments, Subreddits, Users

Search Reddit posts, comments and subreddits, read a post with its comments, open the replies under a comment, and pull subreddit details and feeds, redditor profiles with their posts and comments, the popular feed and trending searches.

## When to trigger

Use this skill when the user asks to:
- Search Reddit for opinions, discussions, or public sentiment on a topic
- Search Reddit comments (not just posts) for a keyword, tool or brand mention
- Find subreddits about a topic, with subscriber counts
- Fetch the full text and comments of a Reddit post by id or URL
- Expand the reply tree under a specific comment
- Look up a subreddit's metadata or browse its post feed
- Look up a redditor and read their submitted posts or comments
- Browse the site-wide popular feed or current trending searches
- Research how developers or communities talk about a product, library, or issue
- Build RAG pipelines that need discussion-sourced context
- Monitor brand or competitor mentions across Reddit

## Read this first

- Requests take 1 to 15 seconds. Set a client timeout of at least 60 seconds.
- **No sort on comments:** they come in Reddit's own order.
- **A reply cursor belongs to its post:** send a comment's `reply_cursor` as `cursor` together with the same `post_id`. Every comment with a link has one, even when it has no replies; that call returns an empty list and is free.
- `/post/comments/replies` returns one batch, replies to replies included, each with its `depth`.
- `sort` `BEST` gives the same order as `HOT`.
- `is_nsfw` and `upvote_ratio` are always `null`: do not say that a post is safe for work.
- On `/subreddit`, `active_count` is weekly visitors and `public_description` the short description; `description` is `null`.
- Deleted comments stay in the list with `null` text and author.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=reddit-search-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=reddit-search-api) - email or Google, no card required.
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
| `POST /api/v2/reddit/search` | 1 per page | Search Reddit posts, with each post's text. |
| `POST /api/v2/reddit/search/suggestions` | 1 | Autocomplete suggestions for a query. |
| `POST /api/v2/reddit/post` | 1 | Full details for a single post, by id, link or share link. |
| `POST /api/v2/reddit/post/comments` | 1 per page | Comments on a post, in Reddit's own order. Each comment carries a reply_cursor for its replies. |
| `POST /api/v2/reddit/post/comments/replies` | 1 | Replies to a comment, including replies to replies, by the comment's reply_cursor. |
| `POST /api/v2/reddit/subreddit` | 1 | Metadata for a subreddit: members, weekly visitors, description, type, icon and creation date. |
| `POST /api/v2/reddit/subreddit/posts` | 1 per page | A subreddit's post feed. |
| `POST /api/v2/reddit/user` | 1 | A redditor's profile and karma. |
| `POST /api/v2/reddit/user/posts` | 1 per page | A redditor's submitted posts. |
| `POST /api/v2/reddit/popular` | 1 per page | The site-wide popular feed. |
| `POST /api/v2/reddit/trending` | 1 | Current trending search queries. |

These have no v2 and stay on v1:

| Endpoint | Credits | What it returns |
|---|---|---|
| `POST /api/v1/reddit/search/comments` | 1 | Comments by keyword, each with its post and subreddit, about 10 per page |
| `POST /api/v1/reddit/search/subreddits` | 1 | Subreddits by keyword, with subscriber counts, about 10 per page |
| `POST /api/v1/reddit/user/comments` | 1 | A redditor's comments |

On v2, a call that finds nothing costs 0 credits. `credits_used` in the answer is the exact charge.

Code that calls the older `/api/v1/reddit/` paths of the first table keeps working until March 22, 2027. What changes per endpoint: [migration guide](https://scavio.dev/docs/social-v1-to-v2-migration?utm_source=agent-skills&utm_medium=skill&utm_campaign=reddit-search-api).

## Workflow

Paths are short here: take the full path, v2 or v1, from the tables above.

1. **Find discussions:** `/search` with `query`. Read `results[].post_id`.
2. **Find comments or communities:** `/search/comments` and `/search/subreddits` (both on v1).
3. **Read a post:** `/post` with a `post_id` or any Reddit `url`, share links included.
4. **Comments:** `/post/comments` with `post_id`, then `/post/comments/replies` for a thread.
5. **Subreddit:** `/subreddit` for members and visitors, `/subreddit/posts` for the feed.
6. **Redditor:** `/user`, `/user/posts`, and `/user/comments` (v1).
7. **Discovery:** `/popular` and `/trending`.

## Parameters

"One of" means that the endpoint needs one of the parameters marked so.

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `query` | yes | `/search`, `/search/suggestions` | What to search for. Example: `serpapi alternative` |
| `post_id` | one of | `/post` | Post id, `t3_...` or without the prefix. Example: `t3_1ym8ska` |
| `url` | one of | `/post` | Reddit post link, share links included. Example: `https://www.reddit.com/r/technology/comments/1ym8ska/` |
| `post_id` | yes | `/post/comments`, `/post/comments/replies` | Post id, `t3_...` or without the prefix. Example: `t3_1ym8ska` |
| `cursor` | yes | `/post/comments/replies` | The `reply_cursor` of a comment from `/post/comments` |
| `subreddit` | yes | `/subreddit`, `/subreddit/posts` | Subreddit name, `r/name` or a link. Example: `technology` |
| `sort` | no | `/subreddit/posts` | Order of the posts. One of `HOT`, `NEW`, `TOP`, `BEST`, `RISING`. Default `HOT` |
| `username` | yes | `/user`, `/user/posts` | Redditor name, `u/name` or a profile link. Example: `spez` |
| `sort` | no | `/user/posts` | Order of the posts. One of `NEW`, `HOT`, `TOP`, `BEST`. Default `NEW` |
| `cursor` | no | `/search`, `/post/comments`, `/subreddit/posts`, `/user/posts`, `/popular` | Next page. See Paging |

`/trending` takes no parameters: send `{}`.

**Paging.** Lists return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours. Leave `cursor` out for the first page. A v1 cursor is refused with a free `400`. The v1-only endpoints page as their table below says.

### v1-only endpoints

| Endpoint | Parameter | Required | Description |
|---|---|---|---|
| `/search/comments` | `query` | yes | Search query, 1 to 500 characters |
| `/search/comments` | `sort` | no | `RELEVANCE`, `HOT`, `TOP` or `NEW`. Default `RELEVANCE` |
| `/search/comments` | `cursor` | no | `next_cursor` of the previous response |
| `/search/subreddits` | `query` | yes | Search query, 1 to 500 characters |
| `/search/subreddits` | `cursor` | no | `next_cursor` of the previous response |
| `/user/comments` | `username` | yes | Redditor username, without `u/` |
| `/user/comments` | `sort` | no | `HOT`, `NEW`, `TOP`, `BEST` or `CONTROVERSIAL`. Default `NEW` |
| `/user/comments` | `cursor` | no | `next_cursor` of the previous response |

- **`/search/comments`**: `results[]` {`comment_id`, `text`, `author`, `score`, `created_at`, `edited_at`, `is_op`, `permalink`, `subreddit`, `post` {`post_id`, `title`, `url`, `permalink`, `author`, `score`, `num_comments`, `created_at`, `is_nsfw`}}, `next_cursor`, `has_more`.
- **`/search/subreddits`**: `results[]` {`id`, `name`, `prefixed_name`, `public_description`, `subscribers`, `is_nsfw`, `is_quarantined`, `icon`, `url`}, `next_cursor`, `has_more`.
- **`/user/comments`**: `comments[]` {`comment_id`, `text`, `author`, `post` {`id`, `title`}, `score`, `created_at`}, `next_cursor`.

## Examples

```bash
curl -s -X POST https://api.scavio.dev/api/v2/reddit/search \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "serpapi alternative"}'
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

hits = call("v2/reddit/search", {"query": "serpapi alternative"})["results"]
post_id = hits[0]["post_id"]
post = call("v2/reddit/post", {"post_id": post_id})

# Comments, then the replies under the first one
comments = call("v2/reddit/post/comments", {"post_id": post_id})["comments"]
if comments and comments[0]["reply_cursor"]:
    replies = call("v2/reddit/post/comments/replies",
        {"post_id": post_id, "cursor": comments[0]["reply_cursor"]})["replies"]

# What a community talks about this week
feed = call("v2/reddit/subreddit/posts", {"subreddit": "Python", "sort": "TOP"})["posts"]

# Comment search stays on v1
mentions = call("v1/reddit/search/comments", {"query": "web scraping api", "sort": "NEW"})["results"]
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. A value the platform does not show is `null`.

### `/subreddit`

Body `{"subreddit": "technology"}`, `data`, abridged:

```json
{
  "id": "t5_2qh16",
  "name": "technology",
  "prefixed_name": "r/technology",
  "title": "/r/Technology",
  "description": null,
  "public_description": "Subreddit dedicated to the news and discussions about the creation and use of technology and its surrounding i...",
  "subscribers": 20688701,
  "active_count": 4648687,
  "type": "PUBLIC",
  "is_nsfw": null,
  "icon": "https://b.thumbs.redditmedia.com/J_fCwTYJkoM-way-eaOHv8AOHoF_jNXNqOvPrQ7bINY.png",
  "banner": null,
  "primary_color": null,
  "created_at": "2008-01-25T03:27:55.549000+00:00",
  "url": "https://www.reddit.com/r/technology/"
}
```

### `/trending`

Body `{}`, one row of `trending`, abridged:

```json
{
  "query": "Free Movie Streaming Sites",
  "raw_query": "Free Movie Streaming Sites"
}
```

### Shared objects

These come back on several v2 endpoints with the same fields. Which fields are filled depends on the endpoint.

- **post**: `post_id`, `title`, `text`, `url`, `subreddit`, `author`, `score`, `upvote_ratio`, `num_comments`, `created_at`, `is_nsfw`, `is_video`, `thumbnail`, `media[]`. Empty in every capture: `upvote_ratio`, `is_nsfw`, `media`.
- **comment**: `comment_id`, `text`, `author`, `score`, `created_at`, `depth`, `reply_cursor`.
- **feed post**: `post_id`, `title`, `subreddit`, `author`, `score`, `num_comments`, `url`, `created_at`, `is_nsfw`, `thumbnail`. Empty in every capture: `is_nsfw`.

### Fields of `data` per v2 endpoint

Taken from captured answers. A name in brackets is a shared object. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/search`**: `results[]` (post), `next_cursor`, `has_more`.
- **`/search/suggestions`**: `suggestions[]`, `total_count`.
- **`/post`**: (post).
- **`/post/comments`**: `comments[]` (comment), `next_cursor`, `has_more`.
- **`/post/comments/replies`**: `replies[]` (comment), `next_cursor`, `has_more`.
- **`/subreddit`**: `id`, `name`, `prefixed_name`, `title`, `description`, `public_description`, `subscribers`, `active_count`, `type`, `is_nsfw`, `icon`, `banner`, `primary_color`, `created_at`, `url`. Empty in our capture: `description`, `is_nsfw`, `banner`, `primary_color`.
- **`/subreddit/posts`**: `posts[]` {`post_id`, `title`, `author`, `author_icon`, `subreddit`, `created_at`, `score`, `num_comments`, `share_count`, `url`}, `next_cursor`, `has_more`. Empty in our capture: `posts[].author_icon`, `posts[].share_count`.
- **`/user`**: `id`, `name`, `is_employee`, `is_verified`, `account_type`, `is_accepting_pms`, `is_nsfw`, `avatar`, `karma`, `post_karma`, `comment_karma`, `description`, `created_at`. Empty in our capture: `is_verified`, `account_type`, `is_accepting_pms`.
- **`/user/posts`**: `posts[]` (feed post), `next_cursor`, `has_more`.
- **`/popular`**: `posts[]` (feed post), `next_cursor`, `has_more`.
- **`/trending`**: `trending[]` {`query`, `raw_query`}, `total_count`.

## Guardrails

- Every call costs 1 credit, per page on lists.
- Keep the author's name and the link with a quote, and never change its words.
- Only report what the API returned. Never invent names, texts, counts, prices or links, and never fill a `null` with a guess.
- Public data only. Posts, comments and reviews are written by real people: summarise them, and do not build profiles of private individuals.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: no such item. Not charged on v2. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=reddit-search-api).
- `502` / `503`: temporarily unavailable. Not charged. Wait a few seconds and retry once or twice.
- An empty list is a normal answer.

## LangChain

```bash
pip install langchain-scavio==4.0.2
```

```python
from langchain_scavio import ScavioSearchTool
tool = ScavioSearchTool(engine="reddit")
```

`langchain-scavio` 4.0.2 calls the v1 endpoints. Those with a v2 path above work until March 22, 2027.
