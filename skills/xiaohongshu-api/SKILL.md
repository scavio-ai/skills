---
name: xiaohongshu-api
description: "Xiaohongshu (RedNote) API: note search with sort, type and date filters, user search, search suggestions, shop product search, profiles, notes, followers and following, one note in full, the video file of a video note, comments and replies, hashtag topics, the explore feed, the hot search list, and shop products with buyer reviews. Xiaohongshu (xiaohongshu.com, called RedNote outside China) is a Chinese social network for lifestyle notes, photo and video posts, with its own shop. 18 endpoints, 4 credits each (8 from January 31, 2027), structured JSON. No account on Xiaohongshu needed."
version: 1.0.0
tags: xiaohongshu, xiaohongshu-api, rednote, rednote-api, xhs, little-red-book, china-social-media, kol-data, influencer-marketing, china-market, social-commerce, product-reviews, trending, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/xiaohongshu-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=xiaohongshu-api
---

# Xiaohongshu (RedNote) API - Note Search, Profiles, Comments, Products

Xiaohongshu (xiaohongshu.com, called RedNote outside China) is a Chinese social network for lifestyle notes, photo and video posts, with its own shop. This skill reads note search with sort, type and date filters, user search, search suggestions, shop product search, profiles, notes, followers and following, one note in full, the video file of a video note, comments and replies, hashtag topics, the explore feed, the hot search list, and shop products with buyer reviews. All 18 endpoints return structured JSON, with no Xiaohongshu account.

## When to trigger

Use this skill when the user asks to:
- Research how a brand or a product is discussed on Xiaohongshu
- Find Chinese influencers (KOLs) by keyword, verification and follower range
- Read a note with its likes, collects, comments and shares
- Read the comments on a note
- See the hot searches in China's lifestyle audience
- Check prices, units sold and reviews in the Xiaohongshu shop

See also: `weibo-scraper-api`, `douyin-scraper-api`, `zhihu-api` and `wechat-official-accounts-api` for other Chinese platforms.

## Limits to know first

- **Every endpoint costs 4 credits (8 from January 31, 2027)**, so say the total before you page.
- `/user/posts` and `/hashtag/posts` carry only the like count and often no text. `/post` has every count.
- Send note links from our answers unchanged, with their `xsec_token`.
- Many accounts hide followers or following: the answer is empty and free.
- In `/post/comments/replies`, `user_id` is null because Xiaohongshu masks it; `red_id` and the name are there.
- Texts come back in Chinese, as on the site.
- A product that does not exist answers an unbilled `503`, not a `404`.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=xiaohongshu-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=xiaohongshu-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Xiaohongshu call costs 4 credits (8 from January 31, 2027), so 50 credits cover 12 calls (6 from that date).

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
| `POST /api/v1/xiaohongshu/search` | 4 per page (8 from January 31, 2027) | Xiaohongshu (RedNote) notes that match a keyword, up to 20 a page, with like, collect, comment and share counts, images and author. The text can be cut short: post has it in full. |
| `POST /api/v1/xiaohongshu/search/users` | 4 per page (8 from January 31, 2027) | Accounts that match a keyword, up to 20 a page, with their verification. |
| `POST /api/v1/xiaohongshu/search/suggestions` | 4 (8 from January 31, 2027) | What the Xiaohongshu search box suggests for a text, usually 12 to 15 rows. A row of type user is a suggested account and carries it in user. |
| `POST /api/v1/xiaohongshu/search/products` | 4 per page (8 from January 31, 2027) | Products in the Xiaohongshu shop that match a keyword, up to 20 a page, with price, stock, units sold and shop. |
| `POST /api/v1/xiaohongshu/profile` | 4 (8 from January 31, 2027) | An account: name, bio, avatar, region, follower, following and post counts, and the likes and collects its notes received. |
| `POST /api/v1/xiaohongshu/user/posts` | 4 per page (8 from January 31, 2027) | An account's notes, pinned ones first, 20 or more a page, with title, cover, date and like count. Xiaohongshu leaves the other counts and the text out of this list: post has them. |
| `POST /api/v1/xiaohongshu/user/followers` | 4 per page (8 from January 31, 2027) | Accounts that follow an account, up to 20 a page. Many accounts hide this list, and the answer is then empty. |
| `POST /api/v1/xiaohongshu/user/following` | 4 per page (8 from January 31, 2027) | Accounts an account follows, up to 20 a page, with bio and verification. Many accounts hide this list, and the answer is then empty. |
| `POST /api/v1/xiaohongshu/post` | 4 (8 from January 31, 2027) | One note in full: text, images, topics, like, collect, comment and share counts, and author. For the video file use post/video. |
| `POST /api/v1/xiaohongshu/post/video` | 4 (8 from January 31, 2027) | A link to the video file of a video note, with its length. |
| `POST /api/v1/xiaohongshu/post/comments` | 4 per page (8 from January 31, 2027) | Top-level comments on a note, up to 15 a page, with like and reply counts, region, images and the first replies. The default order changes between calls, so pages can repeat or miss a comment: newest is stable. |
| `POST /api/v1/xiaohongshu/post/comments/replies` | 4 per page (8 from January 31, 2027) | Replies to one comment on a note, up to 10 a page. Xiaohongshu hides the user ids here, so authors carry their red_id and name. |
| `POST /api/v1/xiaohongshu/hashtag` | 4 (8 from January 31, 2027) | A hashtag topic: name, description, view count and how many notes discuss it. |
| `POST /api/v1/xiaohongshu/hashtag/posts` | 4 per page (8 from January 31, 2027) | Notes under a hashtag topic, up to 20 a page, with title, images, date and like count. Other counts and the text are often missing here: post has them. |
| `POST /api/v1/xiaohongshu/trending` | 4 per page (8 from January 31, 2027) | Notes Xiaohongshu recommends on its explore page right now, about 20 a page, with title, cover and author name. Use post for the counts and the text. |
| `POST /api/v1/xiaohongshu/trending/searches` | 4 (8 from January 31, 2027) | The Xiaohongshu hot search list: usually 20 terms in rank order, with the heat figure the site shows. The list can stay the same for a day. |
| `POST /api/v1/xiaohongshu/product` | 4 (8 from January 31, 2027) | One product in the Xiaohongshu shop: price, stock, units sold, category, images, attributes, and the shop with its rating and sales. |
| `POST /api/v1/xiaohongshu/product/reviews` | 4 per page (8 from January 31, 2027) | Buyer reviews of a product, 20 a page, with product, service and delivery ratings, text, images, tags and the variant bought. created_at is exact to the day. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/search` with `keyword`, and `sort`, `type` or `published` to narrow; rows carry the counts.
2. `/post` with a note's `url` for the full text and `topics`; `/post/video` for the video file.
3. `/post/comments` with `sort: newest` when you page: the default order changes between calls.
4. `/search/users` finds a `user_id` for `/profile` and `/user/posts`.
5. `/hashtag` and `/hashtag/posts` take a `topic_id` from `topics` of a note, not a hashtag name.
6. `/search/products`, `/product` and `/product/reviews` for the shop.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `keyword` | yes | `/search`, `/search/users`, `/search/suggestions`, `/search/products` | What to search for. Example: `starbucks` |
| `sort` | no | `/search` | One of `relevance`, `newest`, `most_liked`, `most_commented`, `most_collected`. Default `relevance` |
| `type` | no | `/search` | Image notes, video notes or both. One of `all`, `image`, `video`. Default `all` |
| `published` | no | `/search` | When the note was published. One of `any_time`, `last_24_hours`, `last_7_days`, `last_30_days`, `last_6_months`, `last_1_year`. Default `any_time` |
| `account_type` | no | `/search/users` | Unverified accounts, verified people or verified businesses. All when left out. One of `general`, `verified_individual`, `business` |
| `follower_range` | no | `/search/users` | One of `under_100`, `100_to_1k`, `1k_to_10k`, `10k_to_100k`, `over_100k` |
| `user_id` | yes | `/profile`, `/user/posts`, `/user/followers`, `/user/following` | User id or profile link. Example: `5c908b6d00000000100287d3` |
| `url` | yes | `/post`, `/post/video`, `/post/comments`, `/post/comments/replies` | Note link, share link (xhslink.com) or note id. Send a link from our responses unchanged, with its xsec_token. Example: `https://www.xiaohongshu.com/explore/6b0a6ee3000000002501d310` |
| `sort` | no | `/post/comments` | One of `default`, `newest`, `most_liked`. Default `default` |
| `comment_id` | yes | `/post/comments/replies` | id of a comment from post/comments of the same note. Example: `6b0a6ef4000000002d01218d` |
| `topic_id` | yes | `/hashtag`, `/hashtag/posts` | Topic id from the topics of a post, or a topic link. Example: `5a438d9d800086066172097e` |
| `sort` | no | `/hashtag/posts` | One of `newest`, `popular`. Default `newest` |
| `product_id` | yes | `/product`, `/product/reviews` | Product id from search/products, or a product link. Example: `67f24b49ee8f09000139bcd8` |
| `cursor` | no | `/search`, `/search/users`, `/search/products`, `/user/posts`, `/user/followers`, `/user/following`, `/post/comments`, `/post/comments/replies`, `/hashtag/posts`, `/trending`, `/product/reviews` | next_cursor from the previous response, sent with the same parameters within 24 hours |

`/trending/searches` takes no parameters: send `{}`.

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/xiaohongshu/search/users \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "starbucks"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/xiaohongshu/search/users",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"keyword": "starbucks"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Xiaohongshu does not show is `null`.

### `/search/users`

Body `{"keyword": "starbucks"}`, one row of `users`, abridged:

```json
{
  "user_id": "5c908b6d00000000100287d3",
  "display_name": "星巴克",
  "red_id": "27769294186",
  "url": "https://www.xiaohongshu.com/user/profile/5c908b6d00000000100287d3",
  "avatar_url": "https://sns-avatar-qc.xhscdn.com/avatar/1040g2jo31ng5m77l5m005n4ghdmk51ujevj46eo?imageView2/2/w/360/format/web...",
  "follower_count": null,
  "is_verified": true,
  "verification_type": "business"
}
```

### `/post`

Body `{"url": "https://www.xiaohongshu.com/explore/6b0a6ee3000000002501d310"}`, `data`, abridged, emoji removed:

```json
{
  "id": "6b0a6ee3000000002501d310",
  "url": "https://www.xiaohongshu.com/explore/6b0a6ee3000000002501d310?xsec_token=ABrYANwFvvbFlIAlzUjxqbYcRuEBaI47ZlKYs_...",
  "title": "宝可梦联名｜金钻会员优先购攻略",
  "text": "一次奇遇，可以从一杯咖啡开始 一段陪伴，也可以从成长记忆延续到日常 星巴克 | 宝可梦联名「芝星萌友」系列 12/1 萌趣登场 以奇趣巧思设计展现熟悉伙伴的独特魅力 让各具特色的萌友…陪你探索街角与远方 把日常的每一次出...",
  "created_at": "2026-11-28T06:04:19Z",
  "updated_at": null,
  "is_video": false,
  "like_count": 1489,
  "collect_count": 604,
  "comment_count": 1135,
  "share_count": 908,
  "cover_url": "https://sns-web-i10.rednotecdn.com/202612221748/0ad2f420de7c923ddb6c4bc8b7e7fb2a/notes_pre_post/1040g3k83283rl...",
  "media_urls": [
    "https://sns-web-i10.rednotecdn.com/202612221748/0ad2f420de7c923ddb6c4bc8b7e7fb2a/notes_pre_post/1040g3k83283rl...",
    "https://sns-web-i10.rednotecdn.com/202612221748/dd69037196e302a0c08a271a31902c96/notes_pre_post/1040g3k83283rl..."
  ],
  "video_url": null,
  "video_expires_at": null,
  "duration_seconds": null,
  "ip_location": null,
  "language": "zh",
  "topics": [
    {
      "topic_id": "6ab48cc3000000002200e3d7",
      "name": "星巴克宝可梦联名"
    },
    {
      "topic_id": "6b0507fa0000000022003095",
      "name": "星巴克芝士醇拿铁进化了"
    }
  ],
  "mentioned_users": []
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/search`**: `posts[]` {`id`, `url`, `title`, `text`, `created_at`, `updated_at`, `is_video`, `like_count`, `collect_count`, `comment_count`, `share_count`, `cover_url`, `media_urls[]`, `video_url`, `video_expires_at`, `duration_seconds`, `ip_location`, `author` {`user_id`, `display_name`, `red_id`, `url`, `avatar_url`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].video_url`, `posts[].video_expires_at`, `posts[].duration_seconds`, `posts[].ip_location`.
- **`/search/users`**: `users[]` {`user_id`, `display_name`, `red_id`, `url`, `avatar_url`, `follower_count`, `is_verified`, `verification_type`}, `next_cursor`, `has_more`. Empty in our capture: `users[].follower_count`.
- **`/search/suggestions`**: `suggestions[]` {`text`, `type`, `user`}. Empty in our capture: `suggestions[].user`.
- **`/search/products`**: `products[]` {`id`, `title`, `url`, `price`, `original_price`, `currency`, `in_stock`, `sold_count`, `image_url`, `shop` {`id`, `name`}}, `next_cursor`, `has_more`.
- **`/profile`**: `user_id`, `display_name`, `red_id`, `url`, `avatar_url`, `bio`, `ip_location`, `verification_text`, `follower_count`, `following_count`, `post_count`, `like_count`, `collect_count`, `like_and_collect_count`. Empty in our capture: `red_id`.
- **`/user/posts`**: `posts[]` {`id`, `url`, `title`, `text`, `created_at`, `updated_at`, `is_video`, `like_count`, `collect_count`, `comment_count`, `share_count`, `cover_url`, `media_urls[]`, `video_url`, `video_expires_at`, `duration_seconds`, `ip_location`, `author` {`user_id`, `display_name`, `red_id`, `url`, `avatar_url`}, `is_pinned`}, `next_cursor`, `has_more`. Empty in our capture: `posts[].text`, `posts[].updated_at`, `posts[].collect_count`, `posts[].comment_count`, `posts[].share_count`, `posts[].media_urls`, `posts[].video_url`, `posts[].video_expires_at`, `posts[].duration_seconds`, `posts[].ip_location`, `posts[].author.red_id`.
- **`/user/followers`**: `followers[]` {`user_id`, `display_name`, `red_id`, `url`, `avatar_url`, `follower_count`, `post_count`}, `next_cursor`, `has_more`. Empty in our capture: `followers[].red_id`.
- **`/user/following`**: `following[]` {`user_id`, `display_name`, `red_id`, `url`, `avatar_url`, `bio`, `is_verified`, `verification_type`}, `next_cursor`, `has_more`. Empty in our capture: `following[].red_id`.
- **`/post`**: `id`, `url`, `title`, `text`, `created_at`, `updated_at`, `is_video`, `like_count`, `collect_count`, `comment_count`, `share_count`, `cover_url`, `media_urls[]`, `video_url`, `video_expires_at`, `duration_seconds`, `ip_location`, `author` {`user_id`, `display_name`, `red_id`, `url`, `avatar_url`}, `language`, `topics[]` {`topic_id`, `name`}, `mentioned_users[]`. Empty in our capture: `updated_at`, `video_url`, `video_expires_at`, `duration_seconds`, `ip_location`, `author.red_id`, `mentioned_users`.
- **`/post/video`**: `id`, `url`, `video_url`, `video_expires_at`, `duration_seconds`, `width`, `height`. Empty in our capture: `video_expires_at`, `width`, `height`.
- **`/post/comments`**: `comments[]` {`id`, `text`, `created_at`, `like_count`, `ip_location`, `media_urls[]`, `is_post_author`, `mentioned_users[]` {`user_id`, `display_name`}, `author` {`user_id`, `display_name`, `red_id`, `avatar_url`}, `is_pinned`, `reply_count`, `replies[]` {`id`, `text`, `created_at`, `like_count`, `ip_location`, `media_urls[]`, `is_post_author`, `mentioned_users[]` {`user_id`, `display_name`}, `author` {`user_id`, `display_name`, `red_id`, `avatar_url`}, `reply_to` {`comment_id`, `user_id`, `display_name`}}}, `next_cursor`, `has_more`. Empty in our capture: `comments[].media_urls`, `comments[].author.red_id`, `comments[].replies[].author.red_id`, `comments[].replies[].reply_to.display_name`.
- **`/post/comments/replies`**: `replies[]` {`id`, `text`, `created_at`, `like_count`, `ip_location`, `media_urls[]`, `is_post_author`, `mentioned_users[]`, `author` {`user_id`, `display_name`, `red_id`, `avatar_url`}, `reply_to` {`comment_id`, `user_id`, `display_name`}}, `next_cursor`, `has_more`. Empty in our capture: `replies[].media_urls`, `replies[].is_post_author`, `replies[].mentioned_users`, `replies[].author.user_id`, `replies[].reply_to.user_id`.
- **`/hashtag`**: `topic_id`, `name`, `url`, `description`, `view_count`, `discussion_count`.
- **`/hashtag/posts`**: `posts[]` {`id`, `url`, `title`, `text`, `created_at`, `updated_at`, `is_video`, `like_count`, `collect_count`, `comment_count`, `share_count`, `cover_url`, `media_urls[]`, `video_url`, `video_expires_at`, `duration_seconds`, `ip_location`, `author` {`user_id`, `display_name`, `red_id`, `url`, `avatar_url`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].text`, `posts[].updated_at`, `posts[].collect_count`, `posts[].comment_count`, `posts[].share_count`, `posts[].video_url`, `posts[].video_expires_at`, `posts[].duration_seconds`, `posts[].ip_location`, `posts[].author.red_id`.
- **`/trending`**: `posts[]` {`id`, `url`, `title`, `is_video`, `cover_url`, `author` {`display_name`}}, `next_cursor`, `has_more`.
- **`/trending/searches`**: `searches[]` {`rank`, `keyword`, `url`, `heat`, `label`, `rank_change`}.
- **`/product`**: `id`, `title`, `url`, `price`, `original_price`, `currency`, `in_stock`, `sold_count`, `image_url`, `shop` {`id`, `name`, `rating`, `sold_count`, `follower_count`, `user_id`}, `category`, `variant_name`, `image_urls[]`, `detail_image_urls[]`, `attributes[]` {`name`, `value`}. Empty in our capture: `shop.follower_count`, `variant_name`.
- **`/product/reviews`**: `reviews[]` {`id`, `text`, `created_at`, `rating`, `rating_scale`, `service_rating`, `delivery_rating`, `like_count`, `reply_count`, `variant`, `tags[]`, `media_urls[]`}, `next_cursor`, `has_more`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals. Texts are returned as the site has them: translate for the user when it helps, and keep the original next to it.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Xiaohongshu has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=xiaohongshu-api).
- `502` / `503`: Xiaohongshu did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
