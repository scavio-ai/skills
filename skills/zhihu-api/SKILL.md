---
name: zhihu-api
description: "Zhihu API: search across answers and articles, people, columns, topics, papers, ebooks and premium stories, search suggestions and trending searches, the hot list, profiles with their answers, articles and ideas, questions with answers and comments, and comment replies. Zhihu (zhihu.com) is China's largest question and answer site, with answers, articles, columns, short posts (ideas, called pins) and ebooks. 27 endpoints, 1 credit each, structured JSON. No account on Zhihu needed."
version: 1.0.0
tags: zhihu, zhihu-api, zhihu-scraper, china-social-media, chinese-qa, china-market, hot-list, trending, answers, articles, columns, market-research, agents, structured-data, json, ai-agents
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    homepage: https://scavio.dev/zhihu-api?utm_source=agent-skills&utm_medium=skill&utm_campaign=zhihu-api
---

# Zhihu API - Search, Questions, Answers, Articles, Hot List

Zhihu (zhihu.com) is China's largest question and answer site, with answers, articles, columns, short posts (ideas, called pins) and ebooks. This skill reads search across answers and articles, people, columns, topics, papers, ebooks and premium stories, search suggestions and trending searches, the hot list, profiles with their answers, articles and ideas, questions with answers and comments, and comment replies. All 27 endpoints return structured JSON, with no Zhihu account.

## When to trigger

Use this skill when the user asks to:
- Research what people in China say about a brand, a product or a topic
- Read the Zhihu hot list or the trending searches
- Read a Zhihu question with its top answers
- Find Zhihu accounts, columns or topics and read what they publish
- Search Chinese papers or ebooks listed on Zhihu

See also: `xiaohongshu-api`, `weibo-scraper-api`, `douban-api` and `wechat-official-accounts-api` for other Chinese platforms.

## Limits to know first

- **Texts and names come back in Chinese, as on the site.** Latin keywords such as Python work; `/search/premium` needs Chinese keywords.
- `username` is the last part of a profile link, never the display name.
- **`/question/answers` returns only the few answers a visitor sees:** often 3 to 5, never more than 20, no further pages.
- `/search/topics`, `/search/papers`, `/user/articles`, `/post/comments`, `/pin/comments` and `/column/posts` have one page.
- Comment authors carry no username or profile link, except in `/post/comments/replies`.
- `/search/premium` gives the opening lines, never the paid text.
- Video links are not accepted.
- A post, question, idea or profile that does not exist answers an unbilled `503`, not a `404`.

## Setup

Get a free API key at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=zhihu-api) (50 free credits to get started, no card required):

```bash
export SCAVIO_API_KEY=sk_live_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every
call below. The whole path from nothing to a working key is self-serve:

1. Sign up at [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=zhihu-api) - email or Google, no card required.
2. A key is created for the account automatically at signup. It is on the dashboard under API Keys, ready to copy.
3. A new account starts with 50 credits. Every Zhihu call costs 1 credit, so 50 credits cover 50 calls.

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
| `POST /api/v1/zhihu/search` | 1 per page | Zhihu answers and articles that match a keyword, up to 20 a page, with like, comment and collect counts and the author. Filter by answers or articles and sort by relevance, newest or most liked. |
| `POST /api/v1/zhihu/search/users` | 1 per page | Zhihu accounts that match a name or keyword, 20 a page, with bio, follower, answer and article counts and likes received. |
| `POST /api/v1/zhihu/search/columns` | 1 per page | Zhihu columns (blogs run by one author) that match a keyword, 20 a page, with follower, like and article counts. |
| `POST /api/v1/zhihu/search/topics` | 1 | Up to 20 Zhihu topics that match a keyword, with follower, question and visit counts. |
| `POST /api/v1/zhihu/search/papers` | 1 | Chinese journal papers listed on Zhihu that match a keyword, with abstract, authors, keywords, journal, year, volume and issue. Returns the first page only. |
| `POST /api/v1/zhihu/search/ebooks` | 1 per page | Ebooks on Zhihu, and chapters inside them, that match a keyword, about 20 a page, with an extract. type is publication for a whole book and publication_chapter for a chapter. |
| `POST /api/v1/zhihu/search/premium` | 1 per page | Zhihu's paid stories and columns that match a keyword, 20 a page: title, opening lines, the series it belongs to, likes and comments. The paid text itself is not included. Chinese keywords work best. |
| `POST /api/v1/zhihu/search/suggestions` | 1 | Up to 10 searches Zhihu suggests while a keyword is typed, in Zhihu's order. |
| `POST /api/v1/zhihu/search/trending` | 1 | About 30 searches Zhihu rotates in its search box now, in Zhihu's order, with its hot or new label. |
| `POST /api/v1/zhihu/search/discover` | 1 | About 12 searches from the discover box of Zhihu's search page, in Zhihu's order, with its hot or new label. |
| `POST /api/v1/zhihu/trending` | 1 | The 30 questions on Zhihu's hot list now, in rank order, with the heat score Zhihu shows and answer and follower counts. |
| `POST /api/v1/zhihu/profile` | 1 | A Zhihu account: name, bio, avatar, follower, answer and article counts and likes received. |
| `POST /api/v1/zhihu/user/answers` | 1 per page | Answers a Zhihu account has written, newest first, 20 a page, with the question title, full text and like and comment counts. |
| `POST /api/v1/zhihu/user/articles` | 1 | Up to 20 articles a Zhihu account has published, with an excerpt and like and comment counts. There are no further pages. |
| `POST /api/v1/zhihu/user/pins` | 1 per page | Ideas (pins, Zhihu's short posts) of an account, newest first, 20 a page, with images and like, comment, repost and collect counts. |
| `POST /api/v1/zhihu/post` | 1 | One Zhihu answer or article with its full text, date, like, comment and collect counts and author. |
| `POST /api/v1/zhihu/post/comments` | 1 | The first 20 comments on a Zhihu answer or article, in Zhihu's order, with like and reply counts. There are no further pages: read the replies to a comment with post/comments/replies. |
| `POST /api/v1/zhihu/post/comments/replies` | 1 per page | Replies to one comment on a Zhihu answer or article, 20 a page, with likes and who is answered. |
| `POST /api/v1/zhihu/question` | 1 | A Zhihu question: title, description, topics, answer, follower, visit, comment and like counts, dates and who asked it. |
| `POST /api/v1/zhihu/question/answers` | 1 | Top answers to a Zhihu question with full text, likes, comments, collects and thanks. Zhihu shows visitors only a few, often 3 to 5 and never more than 20, and there are no further pages. |
| `POST /api/v1/zhihu/question/comments` | 1 per page | Comments on a Zhihu question itself, not on its answers, 10 a page, in Zhihu's order. |
| `POST /api/v1/zhihu/question/related` | 1 | Up to 5 questions Zhihu shows beside a question, with answer, follower and comment counts. |
| `POST /api/v1/zhihu/column/posts` | 1 | The 10 newest articles, answers and ideas of a Zhihu column. Zhihu shows visitors no older ones. |
| `POST /api/v1/zhihu/article/related` | 1 per page | Articles Zhihu recommends under an article, up to 12 a page, with an excerpt and like counts. |
| `POST /api/v1/zhihu/article/endorsement` | 1 | The line Zhihu shows under an article about who endorsed it, such as how many people liked it, and what kind of line it is. |
| `POST /api/v1/zhihu/pin` | 1 | One Zhihu idea (pin, a short post): text, images, dates, like, comment, repost and collect counts and author. A video idea also carries its cover image. |
| `POST /api/v1/zhihu/pin/comments` | 1 | The first 20 comments on a Zhihu idea, in Zhihu's order, with like and reply counts. There are no further pages. |

A call that finds nothing costs 0 credits, so `credits_used` in the answer is the exact charge.

## Workflow

1. `/search` with `keyword`, optionally `content_type` and `sort`, for answers and articles.
2. `/trending` for the hot list with heat scores; its `id` or `url` is the `question` of the question endpoints.
3. `/question` for the numbers, `/question/answers` for the top answers.
4. `/search/users` finds the `username` that `/profile`, `/user/answers`, `/user/articles` and `/user/pins` need.
5. `/post/comments` for the first 20 comments, `/post/comments/replies` with a `comment_id` for a thread.

## Parameters

| Parameter | Required | Endpoints | Description |
|---|---|---|---|
| `keyword` | yes | `/search`, `/search/users`, `/search/columns`, `/search/topics`, `/search/papers`, `/search/ebooks`, `/search/premium`, `/search/suggestions` | What to search for. Example: `Python` |
| `content_type` | no | `/search` | One of `all`, `answer`, `article`. Default `all` |
| `sort` | no | `/search` | One of `relevance`, `newest`, `most_liked` (sorts within each page, not across pages). Default `relevance` |
| `username` | yes | `/profile`, `/user/answers`, `/user/articles`, `/user/pins` | Zhihu username: the last part of a profile link, or the link itself. Not the display name: find the username with search/users. Example: `hua-wei-62-16` |
| `url` | yes | `/post`, `/post/comments`, `/post/comments/replies` | Link of an answer or an article. Example: `https://www.zhihu.com/question/314817883/answer/619744795` |
| `comment_id` | yes | `/post/comments/replies` | id of a comment with a reply_count above 0, from post/comments. Example: `606669865` |
| `question` | yes | `/question`, `/question/answers`, `/question/comments`, `/question/related` | Question id or link. A link to one of its answers works too. Example: `https://www.zhihu.com/question/314817883` |
| `sort` | no | `/question/answers` | One of `default`, `newest`. Default `default` |
| `column` | yes | `/column/posts` | Column id or link. Find one with search/columns. Example: `pydatalysis` |
| `article` | yes | `/article/related`, `/article/endorsement` | Article id or link. Example: `https://zhuanlan.zhihu.com/p/582594777` |
| `pin` | yes | `/pin`, `/pin/comments` | Id or link of an idea, Zhihu's short post. Example: `https://www.zhihu.com/pin/2111886344028938886` |
| `cursor` | no | `/search`, `/search/users`, `/search/columns`, `/search/ebooks`, `/search/premium`, `/user/answers`, `/user/pins`, `/post/comments/replies`, `/question/comments`, `/article/related` | next_cursor from the previous response, sent with the same parameters within 24 hours |

`/search/trending`, `/search/discover`, `/trending` take no parameters: send `{}`.

**Paging.** Paged endpoints return `next_cursor` and `has_more`. Send `next_cursor` back as `cursor` with the same parameters, within 24 hours, and stop when `has_more` is false. Each page is billed as one call.

## Example

```bash
curl -s -X POST https://api.scavio.dev/api/v1/zhihu/search/users \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "华为"}'
```

```python
import requests

# Your key from https://scavio.dev. Load it from your environment or secret
# store in real code - keep it out of source control.
API_KEY = "sk_your_key_here"

r = requests.post(
    "https://api.scavio.dev/api/v1/zhihu/search/users",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"keyword": "华为"},
    timeout=120,
)
r.raise_for_status()
answer = r.json()
print(answer["data"], answer["credits_used"], answer["credits_remaining"])
```

## Responses

Every answer is `{ data, response_time, credits_used, credits_remaining }`. Dates are ISO 8601, ids are strings, and a value Zhihu does not show is `null`.

### `/search/users`

Body `{"keyword": "华为"}`, one row of `users`, abridged:

```json
{
  "user_id": "ae6f45cb16b4acb11669a8981eba7d1d",
  "username": "hua-wei-62-16",
  "display_name": "华为",
  "url": "https://www.zhihu.com/people/hua-wei-62-16",
  "bio": "全球领先的ICT基础设施和智能终端提供商",
  "avatar_url": "https://picx.zhimg.com/50/v2-e4d64b5e553899079c856727e6f12eae_l.jpg?source=4e949a73",
  "gender": null,
  "follower_count": 71983,
  "answer_count": 62,
  "article_count": 229,
  "received_like_count": 69953,
  "verification_label": "已认证账号"
}
```

### `/trending`

Body `{}`, one row of `questions`, abridged:

```json
{
  "id": "2118691188056384048",
  "url": "https://www.zhihu.com/question/2118691188056384048",
  "title": "京东集团决定向追觅科技注资，如何看待双方的合作？京东入局能解决追觅面临的问题吗？",
  "text": "12月22日，京东集团发布关于助力追觅科技纾困发展的声明称，京东集团决定向追觅科技注资，帮助这家企业尽可能走出眼下的困境，恢复经营的连续性。（每经记者 王郁彪） 京东集团决定向追觅科技注资 | 每经网京东集团决定向追觅科...",
  "created_at": "2026-12-22T04:55:42Z",
  "updated_at": null,
  "answer_count": 44,
  "follower_count": 85,
  "comment_count": 0,
  "hot_score": 2890000,
  "cover_image_url": "https://picx.zhimg.com/v2-cedb9eac473dd55e237fa095ec0ece2a.png"
}
```

### Fields of `data` per endpoint

Taken from captured answers. "Empty in our capture" lists fields that exist but had no value there: do not promise them.

- **`/search`**: `posts[]` {`id`, `type`, `url`, `question_id`, `title`, `text`, `created_at`, `updated_at`, `like_count`, `comment_count`, `collect_count`, `repost_count`, `thanks_count`, `cover_image_url`, `media_urls[]`, `author` {`user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `follower_count`, `is_verified`, `verification_label`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].updated_at`, `posts[].repost_count`, `posts[].thanks_count`, `posts[].media_urls`, `posts[].author.is_verified`, `posts[].author.verification_label`.
- **`/search/users`**: `users[]` {`user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `gender`, `follower_count`, `answer_count`, `article_count`, `received_like_count`, `verification_label`}, `next_cursor`, `has_more`. Empty in our capture: `users[].gender`.
- **`/search/columns`**: `columns[]` {`id`, `url`, `title`, `description`, `cover_image_url`, `follower_count`, `like_count`, `article_count`, `author` {`user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `follower_count`, `is_verified`, `verification_label`}}, `next_cursor`, `has_more`. Empty in our capture: `columns[].author.bio`, `columns[].author.avatar_url`, `columns[].author.follower_count`, `columns[].author.is_verified`, `columns[].author.verification_label`.
- **`/search/topics`**: `topics[]` {`id`, `url`, `name`, `image_url`, `follower_count`, `question_count`, `visit_count`}.
- **`/search/papers`**: `papers[]` {`id`, `url`, `title`, `abstract`, `author_names[]`, `keywords[]`, `journal`, `year`, `volume`, `issue`}.
- **`/search/ebooks`**: `ebooks[]` {`id`, `type`, `url`, `title`, `text`, `book_title`, `author_name`, `cover_image_url`, `created_at`}, `next_cursor`, `has_more`.
- **`/search/premium`**: `stories[]` {`id`, `type`, `url`, `title`, `text`, `series_title`, `cover_image_url`, `created_at`, `like_count`, `comment_count`}, `next_cursor`, `has_more`.
- **`/search/suggestions`**: `suggestions[]` {`keyword`}.
- **`/search/trending`**: `searches[]` {`keyword`, `label`}.
- **`/search/discover`**: `searches[]` {`keyword`, `label`}.
- **`/trending`**: `questions[]` {`id`, `url`, `title`, `text`, `created_at`, `updated_at`, `answer_count`, `follower_count`, `comment_count`, `hot_score`, `cover_image_url`}. Empty in our capture: `questions[].updated_at`.
- **`/profile`**: `user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `follower_count`, `is_verified`, `verification_label`, `answer_count`, `article_count`, `received_like_count`. Empty in our capture: `is_verified`, `verification_label`.
- **`/user/answers`**: `posts[]` {`id`, `type`, `url`, `question_id`, `title`, `text`, `created_at`, `updated_at`, `like_count`, `comment_count`, `collect_count`, `repost_count`, `thanks_count`, `cover_image_url`, `media_urls[]`, `author` {`user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `follower_count`, `is_verified`, `verification_label`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].collect_count`, `posts[].repost_count`, `posts[].thanks_count`, `posts[].cover_image_url`, `posts[].media_urls`, `posts[].author.follower_count`, `posts[].author.is_verified`.
- **`/user/articles`**: `posts[]` {`id`, `type`, `url`, `question_id`, `title`, `text`, `created_at`, `updated_at`, `like_count`, `comment_count`, `collect_count`, `repost_count`, `thanks_count`, `cover_image_url`, `media_urls[]`, `author` {`user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `follower_count`, `is_verified`, `verification_label`}}. Empty in our capture: `posts[].question_id`, `posts[].updated_at`, `posts[].collect_count`, `posts[].repost_count`, `posts[].thanks_count`, `posts[].media_urls`, `posts[].author.follower_count`, `posts[].author.is_verified`.
- **`/user/pins`**: `posts[]` {`id`, `type`, `url`, `question_id`, `title`, `text`, `created_at`, `updated_at`, `like_count`, `comment_count`, `collect_count`, `repost_count`, `thanks_count`, `cover_image_url`, `media_urls[]`, `author` {`user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `follower_count`, `is_verified`, `verification_label`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].question_id`, `posts[].title`, `posts[].updated_at`, `posts[].thanks_count`, `posts[].cover_image_url`, `posts[].author.bio`, `posts[].author.is_verified`, `posts[].author.verification_label`.
- **`/post`**: `id`, `type`, `url`, `question_id`, `title`, `text`, `created_at`, `updated_at`, `like_count`, `comment_count`, `collect_count`, `repost_count`, `thanks_count`, `cover_image_url`, `media_urls[]`, `author` {`user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `follower_count`, `is_verified`, `verification_label`}. Empty in our capture: `question_id`, `updated_at`, `repost_count`, `thanks_count`, `cover_image_url`, `media_urls`, `author.follower_count`, `author.is_verified`, `author.verification_label`.
- **`/post/comments`**: `comments[]` {`id`, `text`, `created_at`, `like_count`, `dislike_count`, `reply_count`, `parent_id`, `reply_to_id`, `reply_to_name`, `location`, `is_hot`, `is_pinned`, `author` {`user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `follower_count`, `is_verified`, `verification_label`}}. Empty in our capture: `comments[].dislike_count`, `comments[].parent_id`, `comments[].reply_to_id`, `comments[].reply_to_name`, `comments[].location`, `comments[].is_hot`, `comments[].is_pinned`, `comments[].author.username`, `comments[].author.url`, `comments[].author.bio`, `comments[].author.follower_count`, `comments[].author.is_verified`, `comments[].author.verification_label`.
- **`/post/comments/replies`**: `replies[]` {`id`, `text`, `created_at`, `like_count`, `dislike_count`, `reply_count`, `parent_id`, `reply_to_id`, `reply_to_name`, `location`, `is_hot`, `is_pinned`, `author` {`user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `follower_count`, `is_verified`, `verification_label`}}, `next_cursor`, `has_more`. Empty in our capture: `replies[].reply_count`, `replies[].location`, `replies[].is_pinned`, `replies[].author.follower_count`.
- **`/question`**: `id`, `url`, `title`, `text`, `created_at`, `updated_at`, `answer_count`, `follower_count`, `comment_count`, `visit_count`, `like_count`, `topics[]`, `author` {`user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `follower_count`, `is_verified`, `verification_label`}. Empty in our capture: `author.bio`, `author.avatar_url`, `author.follower_count`, `author.is_verified`, `author.verification_label`.
- **`/question/answers`**: `posts[]` {`id`, `type`, `url`, `question_id`, `title`, `text`, `created_at`, `updated_at`, `like_count`, `comment_count`, `collect_count`, `repost_count`, `thanks_count`, `cover_image_url`, `media_urls[]`, `author` {`user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `follower_count`, `is_verified`, `verification_label`}}. Empty in our capture: `posts[].repost_count`, `posts[].cover_image_url`, `posts[].media_urls`, `posts[].author.is_verified`, `posts[].author.verification_label`.
- **`/question/comments`**: `comments[]` {`id`, `text`, `created_at`, `like_count`, `dislike_count`, `reply_count`, `parent_id`, `reply_to_id`, `reply_to_name`, `location`, `is_hot`, `is_pinned`, `author` {`user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `follower_count`, `is_verified`, `verification_label`}}, `next_cursor`, `has_more`. Empty in our capture: `comments[].dislike_count`, `comments[].parent_id`, `comments[].reply_to_id`, `comments[].reply_to_name`, `comments[].location`, `comments[].is_hot`, `comments[].is_pinned`, `comments[].author.username`, `comments[].author.url`, `comments[].author.bio`, `comments[].author.follower_count`, `comments[].author.is_verified`, `comments[].author.verification_label`.
- **`/question/related`**: `questions[]` {`id`, `url`, `title`, `text`, `created_at`, `updated_at`, `answer_count`, `follower_count`, `comment_count`}. Empty in our capture: `questions[].text`.
- **`/column/posts`**: `posts[]` {`id`, `type`, `url`, `question_id`, `title`, `text`, `created_at`, `updated_at`, `like_count`, `comment_count`, `collect_count`, `repost_count`, `thanks_count`, `cover_image_url`, `media_urls[]`, `author` {`user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `follower_count`, `is_verified`, `verification_label`}}. Empty in our capture: `posts[].collect_count`, `posts[].repost_count`, `posts[].thanks_count`, `posts[].media_urls`, `posts[].author.follower_count`, `posts[].author.is_verified`, `posts[].author.verification_label`.
- **`/article/related`**: `posts[]` {`id`, `type`, `url`, `question_id`, `title`, `text`, `created_at`, `updated_at`, `like_count`, `comment_count`, `collect_count`, `repost_count`, `thanks_count`, `cover_image_url`, `media_urls[]`, `author` {`user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `follower_count`, `is_verified`, `verification_label`}}, `next_cursor`, `has_more`. Empty in our capture: `posts[].question_id`, `posts[].comment_count`, `posts[].collect_count`, `posts[].repost_count`, `posts[].thanks_count`, `posts[].media_urls`, `posts[].author.follower_count`, `posts[].author.is_verified`, `posts[].author.verification_label`.
- **`/article/endorsement`**: `id`, `url`, `type`, `text`.
- **`/pin`**: `id`, `type`, `url`, `question_id`, `title`, `text`, `created_at`, `updated_at`, `like_count`, `comment_count`, `collect_count`, `repost_count`, `thanks_count`, `cover_image_url`, `media_urls[]`, `author` {`user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `follower_count`, `is_verified`, `verification_label`}. Empty in our capture: `question_id`, `title`, `thanks_count`, `cover_image_url`, `author.is_verified`, `author.verification_label`.
- **`/pin/comments`**: `comments[]` {`id`, `text`, `created_at`, `like_count`, `dislike_count`, `reply_count`, `parent_id`, `reply_to_id`, `reply_to_name`, `location`, `is_hot`, `is_pinned`, `author` {`user_id`, `username`, `display_name`, `url`, `bio`, `avatar_url`, `follower_count`, `is_verified`, `verification_label`}}. Empty in our capture: `comments[].dislike_count`, `comments[].parent_id`, `comments[].reply_to_id`, `comments[].reply_to_name`, `comments[].location`, `comments[].is_hot`, `comments[].is_pinned`, `comments[].author.username`, `comments[].author.url`, `comments[].author.bio`, `comments[].author.follower_count`, `comments[].author.is_verified`, `comments[].author.verification_label`.

## Guardrails

- Only report what the API returned. Never invent names, texts, counts or links, and never fill a `null` with a guess.
- Say the cost before a job of many calls: price per page x pages. Stop when the user has what they asked for.
- Public data only. Posts and comments are written by real people: summarise them, and do not build profiles of private individuals. Texts are returned as the site has them: translate for the user when it helps, and keep the original next to it.

## Failure handling

- `400`: a missing or malformed parameter, or a `cursor` that is expired or belongs to other parameters. The message says which. Not charged.
- `401`: the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402`: out of credits. Stop and give the user the `billing_url`.
- `404`: Zhihu has no such item. Not charged. Do not retry.
- `429`: too many requests at once for the plan. Wait for a running call to finish. See [rate limits](https://scavio.dev/docs/rate-limits?utm_source=agent-skills&utm_medium=skill&utm_campaign=zhihu-api).
- `502` / `503`: Zhihu did not answer. Not charged. Wait a few seconds and retry once or twice. For a single item it can also mean that the item does not exist: check the id or link.
- An empty list is a normal answer and costs nothing.
