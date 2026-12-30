---
name: wechat-official-accounts-api
description: "WeChat Official Accounts API: article search, account details, an account's latest articles and those it published today, one article in full, its read, like, share and favorite counts, its comments, and comment replies. Official accounts are the public accounts of brands, media and institutions in WeChat; they publish articles on mp.weixin.qq.com. 8 endpoints, 4, 5 or 6 credits each (8, 10 or 12 from January 31, 2027), structured JSON. No account on WeChat Official Accounts needed."
version: 1.0.0
tags: wechat, wechat-api, wechat-official-accounts, wechat-articles, weixin, mp-weixin, china-social-media, china-media, china-market, brand-monitoring, article-metrics, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/wechat-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=wechat-official-accounts-api
---

# WeChat Official Accounts API - Article Search, Reads, Comments

Official accounts are the public accounts of brands, media and institutions in WeChat; they publish articles on mp.weixin.qq.com. This skill reads article search, account details, an account's latest articles and those it published today, one article in full, its read, like, share and favorite counts, its comments, and comment replies. All 8 endpoints return structured JSON, with no WeChat Official Accounts account.

## When to trigger

Use this skill when the user asks to:
- Search WeChat articles about a brand or a topic
- Monitor what an official account publishes, also only today's articles
- Read a WeChat article in full
- Get the read, like, share and favorite counts of an article
- Read the comments under an article

See also: `wechat-channels-api` for WeChat's short videos; `weibo-scraper-api`, `zhihu-api` and `toutiao-api` for other Chinese platforms.

## Limits to know first

- **No account search.** You need the WeChat ID, the `gh_` id or a link to one of the account's articles.
- `/search` returns up to 20 articles and has no further pages.
- `/account/articles` can stop after the first 30 articles.
- **A read count above 100,000 always reads 100001**, as WeChat shows it.
- WeChat publishes no follower counts.
- An account chooses which comments it shows.
- Links with a temporary signature may not open.
- Calls take 12 to 39 seconds. Texts come back in Chinese, as on the site.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=wechat-official-accounts-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=wechat-official-accounts-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. WeChat Official Accounts calls cost 4 to 6 credits (8 to 12 from January 31, 2027); the table below has each price.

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
| `POST /api/v1/wechat/search` | 6 (12 from January 31, 2027) | Articles by WeChat official accounts that match a keyword, up to 20, with title, summary, cover, account name and date. |
| `POST /api/v1/wechat/account` | 6 (12 from January 31, 2027) | An official account: name, original ID, description, avatar and whether it is a subscription or a service account. WeChat publishes no follower counts. |
| `POST /api/v1/wechat/account/articles` | 6 per page (12 from January 31, 2027) | The latest articles of an official account, newest first, up to 30 a page. For some accounts WeChat gives only the first page. position is the article's place in the push it was sent with: 1 is the headline. |
| `POST /api/v1/wechat/account/articles/today` | 6 per page (12 from January 31, 2027) | Articles an official account published today, China time. Empty when it has not published today. |
| `POST /api/v1/wechat/article` | 4 (8 from January 31, 2027) | One article in full: text, HTML, images, author, account, hashtags, date and the region it was published from. |
| `POST /api/v1/wechat/article/metrics` | 4 (8 from January 31, 2027) | Read, like, recommend (Wow), share, favorite and comment counts of an article. WeChat shows a read count above 100,000 as 100001. |
| `POST /api/v1/wechat/article/comments` | 5 (10 from January 31, 2027) | The comments shown under an article, up to 260 in one answer, with like and reply counts, date and the commenter's country and province. An account chooses which comments it shows. |
| `POST /api/v1/wechat/article/comments/replies` | 5 per page (10 from January 31, 2027) | Replies to one comment under an article, with like count, date and the author's country and province. Reply ids count up from 1 inside each comment. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/search` with `keyword`, optionally `category` `latest` or `hot`, for up to 20 articles.
2. `/account/articles` with the account's WeChat ID, `gh_` id or an article link for its latest articles.
3. `/article` for the text, `/article/metrics` for the counts, `/article/comments` for the comments.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `keyword` | yes | `/search` | What to search for. Example: `Tesla` |
| `category` | no | `/search` | WeChat's own search tabs: all, latest or hot articles. One of `all`, `latest`, `hot`. Default `all` |
| `account` | yes | `/account` | WeChat ID of the official account, its original ID (gh_...), or a link to one of its articles. Not a personal WeChat ID. Example: `rmrbwx` |
| `account` | yes | `/account/articles`, `/account/articles/today` | WeChat ID of the official account, its original ID (gh_...), its exact full name, or a link to one of its articles. Not a personal WeChat ID. Example: `rmrbwx` |
| `url` | yes | `/article`, `/article/metrics`, `/article/comments`, `/article/comments/replies` | Article link on mp.weixin.qq.com, as returned by search and account/articles. Temporary links that carry a signature and timestamp may not open. Example: `https://mp.weixin.qq.com/s?__biz=MjM5MjAxNDM4MA==&mid=2667051955&idx=1&sn=cd228e040159aeb81a09650fe29bfcd9` |
| `comment_id` | yes | `/article/comments/replies` | id of a comment from article/comments of the same article, with reply_count above 0. Example: `464459030404794990` |
| `cursor` | no | `/account/articles`, `/account/articles/today`, `/article/comments/replies` | next_cursor from the previous response, sent with the same parameters within 24 hours |

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/wechat/article/metrics \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://mp.weixin.qq.com/s?__biz=MjM5MjAxNDM4MA==&mid=2667051955&idx=1&sn=cd228e040159aeb81a09650fe29bfcd9"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/wechat/article/metrics",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"url": "https://mp.weixin.qq.com/s?__biz=MjM5MjAxNDM4MA==&mid=2667051955&idx=1&sn=cd228e040159aeb81a09650fe29bfcd9"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value WeChat Official Accounts does not show is `null`.

### `/article/metrics`

Body `{"url": "https://mp.weixin.qq.com/s?__biz=MjM5MjAxNDM4MA==&mid=2667051955&idx=1&sn=cd228e040159aeb81a09650fe29bfcd9"}`, `data`, abridged:

```json
{
  "read_count": 100001,
  "like_count": 18752,
  "recommend_count": 9304,
  "share_count": 93819,
  "favorite_count": 1982,
  "comment_count": 13
}
```

### `/account`

Body `{"account": "rmrbwx"}`, `data`, abridged:

```json
{
  "original_id": "gh_363b924965e9",
  "name": "人民日报",
  "type": "subscription",
  "description": null,
  "avatar_url": null,
  "biz": "MjM5MjAxNDM4MA=="
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/search`**: `articles[]` {`title`, `url`, `summary`, `cover_url`, `created_at`, `is_original`, `account` {`original_id`, `name`}}. Empty in our capture: `articles[].is_original`, `articles[].account.original_id`.
- **`/account`**: `original_id`, `name`, `type`, `description`, `avatar_url`, `biz`. Empty in our capture: `description`, `avatar_url`.
- **`/account/articles`**: `articles[]` {`title`, `url`, `summary`, `cover_url`, `created_at`, `is_original`, `account` {`original_id`, `name`}, `position`, `is_deleted`}, `next_cursor`, `has_more`. Empty in our capture: `articles[].summary`, `articles[].is_original`, `articles[].account.name`, `articles[].is_deleted`.
- **`/account/articles/today`**: `articles[]` {`title`, `url`, `summary`, `cover_url`, `created_at`, `is_original`, `account` {`original_id`, `name`}, `position`, `is_deleted`}, `next_cursor`, `has_more`. Empty in our capture: `articles[].summary`, `articles[].is_original`, `articles[].account.name`, `articles[].is_deleted`.
- **`/article`**: `title`, `url`, `summary`, `cover_url`, `created_at`, `is_original`, `account` {`original_id`, `name`}, `author_name`, `text`, `html`, `media_urls[]`, `hashtags[]`, `region`. Empty in our capture: `summary`, `hashtags`.
- **`/article/metrics`**: `read_count`, `like_count`, `recommend_count`, `share_count`, `favorite_count`, `comment_count`.
- **`/article/comments`**: `comments[]` {`id`, `text`, `created_at`, `like_count`, `country`, `province`, `author` {`display_name`, `avatar_url`}, `reply_count`, `is_pinned`}.
- **`/article/comments/replies`**: `replies[]` {`id`, `text`, `created_at`, `like_count`, `country`, `province`, `author` {`display_name`, `avatar_url`}}, `next_cursor`, `has_more`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals. Texts are returned as the site has them: translate for the user when it helps, and keep the original next to it.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: WeChat Official Accounts has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=wechat-official-accounts-api).
- `502` / `503`: WeChat Official Accounts did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
