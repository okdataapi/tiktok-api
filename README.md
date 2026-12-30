# TikTok API: video search, comments, creators, hashtags, ads and transcripts

**TikTok data API · TikTok video search · TikTok comments · TikTok creator profiles · TikTok Ads Library and Creative Center · TikTok Shop · TikTok transcripts.**

Examples for the [okdata](https://okdata.online/?src=gh-tiktok-api) TikTok API: 56 live endpoints behind one API key, pay per call from $0.0025. No TikTok login, no cookies and no browser, so there is no account to get blocked.

[Sign up free (new accounts usually get $0.20 of trial credit)](https://okdata.online/signup/?src=gh-tiktok-api) · [All TikTok endpoints](https://okdata.online/apis/tiktok/?src=gh-tiktok-api) · [Use it from Claude, Cursor or any MCP client](https://okdata.online/mcp/?src=gh-tiktok-api)

## Endpoints

| Endpoint | What it returns | Price | Path |
|---|---|---|---|
| [TikTok video search](https://okdata.online/apis/tiktok/videos/search/?src=gh-tiktok-api) | Videos matching keywords worldwide, with plays, likes, comments and shares. | $0.0025 a call | `GET /v1/tiktok/search/videos` |
| [TikTok video detail](https://okdata.online/apis/tiktok/videos/get/?src=gh-tiktok-api) | One video by ID or link. | $0.0025 a call | `GET /v1/tiktok/get/video` |
| [TikTok video comments](https://okdata.online/apis/tiktok/videos/comments/list/?src=gh-tiktok-api) | Comments on a video with likes and reply counts. | $0.0025 a call | `GET /v1/tiktok/list/video_comments` |
| [TikTok account profile](https://okdata.online/apis/tiktok/users/get/?src=gh-tiktok-api) | Followers, likes, video count and bio of an account. | $0.0025 a call | `GET /v1/tiktok/get/user` |
| [TikTok Ads Library search](https://okdata.online/apis/tiktok/ads/search/?src=gh-tiktok-api) | Search TikTok's public Ads Library (ads shown in Europe) by keyword or by advertiser name: advertiser, headline, videos and images, first and last day shown and the library's bracket of people reached. A transparency record of all ads, not the Creative Center's showcase. | $0.005 a call | `GET /v1/tiktok/search/ads` |
| [TikTok Creative Center top ads](https://okdata.online/apis/tiktok/creative_center/ads/search/?src=gh-tiktok-api) | Search the Top Ads of TikTok's Creative Center by keyword: the ad's video, caption and brand, for one country over the last 7, 30 or 180 days. With view=full also likes, click-through rate, budget level, objective and industry. A showcase of ads that did well, without run dates. | $0.0025 a call | `GET /v1/tiktok/search/creative_center_ads` |
| [TikTok Shop product search](https://okdata.online/apis/tiktok/shop/products/search/?src=gh-tiktok-api) | Search TikTok Shop products by keyword: title, current and original price, units sold, rating, number of reviews, image and shop. | $0.005 a call | `GET /v1/tiktok/search/shop_products` |
| [TikTok Shop product detail](https://okdata.online/apis/tiktok/shop/products/get/?src=gh-tiktok-api) | One TikTok Shop product by ID or link: title, price and discount, units sold, rating, number of reviews, all images, and the shop with its rating and followers. | $0.005 a call | `GET /v1/tiktok/get/shop_product` |
| [TikTok Shop product reviews](https://okdata.online/apis/tiktok/shop/products/reviews/list/?src=gh-tiktok-api) | Buyers' reviews of a TikTok Shop product: stars, text, the variant bought, photos and whether the purchase is verified. | $0.005 a call | `GET /v1/tiktok/list/shop_product_reviews` |
| [TikTok video transcript](https://okdata.online/apis/tiktok/videos/transcript/get/?src=gh-tiktok-api) | What is said in a TikTok video, by ID or link: the whole text and timed segments, from the video's captions (TikTok's own, often auto-generated). lang picks the captions' language; a video without captions in it comes back not found and is charged like any lookup. | $0.0025 a call | `GET /v1/tiktok/get/video_transcript` |
| [TikTok comment replies](https://okdata.online/apis/tiktok/comments/replies/list/?src=gh-tiktok-api) | The replies to a comment, by the comment's ID and its video's ID, 20 a page: text, replier, likes, time posted and which comment each one answers. A comment that does not exist reads like one without replies: an empty page, not a 404. | $0.0025 a call | `GET /v1/tiktok/list/comment_replies` |
| [TikTok account search](https://okdata.online/apis/tiktok/users/search/?src=gh-tiktok-api) | Find TikTok accounts by keyword, 30 a page: handle, name, avatar, followers, following, video count and likes received. | $0.0025 a call | `GET /v1/tiktok/search/users` |
| [TikTok account videos](https://okdata.online/apis/tiktok/users/videos/list/?src=gh-tiktok-api) | The videos an account posted, by handle, 10 a page, newest or most popular first: caption, plays, likes, comments, shares, saves and time posted. Newest first, the first page starts with the account's pinned videos; view=full marks them (ext.is_pinned). The list can also hold collabs another account posted with this one, as TikTok's profile shows them: their author is that other account (in nasa's list, a video by @whitehouse). To keep only the account's own videos, keep the items whose author.username is the handle you asked for. | $0.0025 a call | `GET /v1/tiktok/list/user_videos` |
| [TikTok Creative Center top ad](https://okdata.online/apis/tiktok/creative_center/ads/get/?src=gh-tiktok-api) | One Top Ad of TikTok's Creative Center by its ID: the ad's video and cover, caption, brand, landing page, and under ext its likes, comments, shares, length, objective, industry and the countries it ran in. A showcase entry, without run dates. | $0.0025 a call | `GET /v1/tiktok/get/creative_center_ad` |
| [TikTok Shop seller products](https://okdata.online/apis/tiktok/shop/sellers/products/list/?src=gh-tiktok-api) | The products a TikTok Shop seller in the United States has on sale, by the seller's ID, a page at a time (TikTok sets the size, often 10 to 20): title, current and original price, rating, number of reviews, units sold and image. | $0.0025 a call | `GET /v1/tiktok/list/shop_seller_products` |
| [TikTok Shop seller ID from a store link](https://okdata.online/apis/tiktok/shop/sellers/resolve/?src=gh-tiktok-api) | Turn a TikTok Shop store link (a vt.tiktok.com or vm.tiktok.com share link, or a tiktok.com store page) into the seller ID and the store's web link, ready for the seller products list. No store name. A product link or a dead link is not found. | $0.0025 a call | `GET /v1/tiktok/resolve/shop_seller` |
| [TikTok hashtag videos](https://okdata.online/apis/tiktok/hashtags/videos/list/?src=gh-tiktok-api) | The videos under a hashtag, by its name, about 20 a page in TikTok's order: caption, author, plays, likes, comments, shares, saves, hashtags and time posted, with length, cover and music under ext. | $0.0035 a call | `GET /v1/tiktok/list/hashtag_videos` |
| [TikTok hashtag detail](https://okdata.online/apis/tiktok/hashtags/get/?src=gh-tiktok-api) | One TikTok hashtag by its name: its ID, link, total views and how many videos carry it. Use the name with tiktok.hashtags.videos.list for its videos. | $0.0025 a call | `GET /v1/tiktok/get/hashtag` |
| [TikTok account reposts](https://okdata.online/apis/tiktok/users/reposts/list/?src=gh-tiktok-api) | The videos a TikTok account reposted, by handle, a page at a time (TikTok sets the size, up to 30): caption, the original author, plays, likes, comments, shares, saves and time posted. | $0.0025 a call | `GET /v1/tiktok/list/user_reposts` |
| [TikTok account playlists](https://okdata.online/apis/tiktok/users/playlists/list/?src=gh-tiktok-api) | The playlists a TikTok account made, by handle: each playlist's ID, name, cover and number of videos, with its link under ext. Use the ID with tiktok.playlists.videos.list for its videos. | $0.0025 a call | `GET /v1/tiktok/list/user_playlists` |
| [TikTok playlist videos](https://okdata.online/apis/tiktok/playlists/videos/list/?src=gh-tiktok-api) | The videos in a TikTok playlist, by its ID, in the playlist's order, up to 30 a page: caption, author, plays, likes, comments, shares, saves and time posted. Videos deleted or made private are left out. | $0.0025 a call | `GET /v1/tiktok/list/playlist_videos` |
| [TikTok LIVE search](https://okdata.online/apis/tiktok/live/rooms/search/?src=gh-tiktok-api) | TikTok LIVE rooms on air now that match a keyword, about 20 a page: the room's title and cover, its host, viewers now and in all, likes, and when it went live. | $0.0025 a call | `GET /v1/tiktok/search/live_rooms` |
| [TikTok photo post search](https://okdata.online/apis/tiktok/image_posts/search/?src=gh-tiktok-api) | TikTok photo posts (slideshows) matching a keyword, about 20 a page: caption, every picture, author, plays, likes, comments, shares, saves, hashtags and time posted. | $0.0025 a call | `GET /v1/tiktok/search/image_posts` |
| [TikTok similar accounts](https://okdata.online/apis/tiktok/users/related/?src=gh-tiktok-api) | Accounts TikTok suggests as similar to an account, by handle, about 30 a page: handle, name, bio, avatar, followers, following, video count and likes received. | $0.0025 a call | `GET /v1/tiktok/related/users` |
| [TikTok search suggestions](https://okdata.online/apis/tiktok/suggestions/list/?src=gh-tiktok-api) | What TikTok's search box suggests for a keyword, about 10 in order: each suggestion with its search link. | $0.0025 a call | `GET /v1/tiktok/list/search_suggestions` |
| [TikTok Shop creator](https://okdata.online/apis/tiktok/shop/creators/get/?src=gh-tiktok-api) | A TikTok Shop creator by handle, as TikTok Shop's affiliate pages show them in one country: name, avatar, followers, the product categories they sell in and, under ext, how many products they promote and their bio. An account that is not a creator in that country is not found. | $0.0025 a call | `GET /v1/tiktok/get/shop_creator` |
| [TikTok Explore videos](https://okdata.online/apis/tiktok/explore/videos/list/?src=gh-tiktok-api) | Videos on TikTok's Explore page in one category, about 16 at a time (each call gives a fresh batch): caption, author, plays, likes, comments, shares, saves and time posted. | $0.0025 a call | `GET /v1/tiktok/list/explore_videos` |
| [TikTok account LIVE status](https://okdata.online/apis/tiktok/live/users/get/?src=gh-tiktok-api) | Whether a TikTok account is LIVE right now, by handle: the room ID, title, start time, people in the room now and people who have come in since it started, the cover and the host with followers. An account that is not live answers with status offline and its last room, where TikTok still shows it. | $0.0025 a call | `GET /v1/tiktok/live/users/get` |
| [TikTok LIVE shopping bag](https://okdata.online/apis/tiktok/live/rooms/products/list/?src=gh-tiktok-api) | What a TikTok LIVE in the US is selling right now, by room ID and host ID (both in tiktok.live.users.get), 15 a page in the order of the room's shopping bag: title, price and list price, units sold, picture and the seller. | $0.0025 a call | `GET /v1/tiktok/live/rooms/products/list` |
| [TikTok LIVE shopping ranking](https://okdata.online/apis/tiktok/live/streamers/trending/?src=gh-tiktok-api) | TikTok's LIVE shopping ranking in the US for the current period: the top 99 live sellers with rank, handle, name, followers, TikTok's points and the room they are live in now, and when the period ends. | $0.0025 a call | `GET /v1/tiktok/live/streamers/trending` |
| [TikTok Shop hot sellers](https://okdata.online/apis/tiktok/shop/products/trending/?src=gh-tiktok-api) | TikTok Shop's hot-selling products in a Southeast Asian country, Japan or Mexico, 20 a page: title, price and original price, units sold, rating, reviews, image and shop. | $0.0025 a call | `GET /v1/tiktok/shop/products/trending` |
| [TikTok Shop categories](https://okdata.online/apis/tiktok/shop/categories/list/?src=gh-tiktok-api) | TikTok Shop's category tree in a country, in one answer: each category's ID, name, English slug, parent, level and whether it has subcategories. The IDs go to the category products endpoint. | $0.0025 a call | `GET /v1/tiktok/shop/categories/list` |
| [TikTok Shop category products](https://okdata.online/apis/tiktok/shop/categories/products/list/?src=gh-tiktok-api) | The products in a TikTok Shop category, about 15 a page: title, price, units sold, rating, reviews, image and shop. | $0.0025 a call | `GET /v1/tiktok/shop/categories/products/list` |
| [TikTok video speech to text](https://okdata.online/apis/tiktok/videos/asr/get/?src=gh-tiktok-api) | What is said in a TikTok video, by video ID or share link, for videos without captions (tiktok.videos.transcript.get reads captions for less): the whole text and timed segments, transcribed from the video's sound by speech recognition. Videos up to 30 minutes; longer ones are refused before anything is charged for recognition. Asking again for the same video returns the transcript already made. | $0.06 a call | `GET /v1/tiktok/videos/asr/get` |
| [TikTok video files](https://okdata.online/apis/tiktok/videos/media/get/?src=gh-tiktok-api) | Where a TikTok post's files can be downloaded, by ID or share link: the video in each rendition (width, height, bitrate, size), the original sound when it is the video's own audio, or a photo post's pictures, with the cover and length. The links expire, mostly within hours: download soon after asking. | $0.0025 a call | `GET /v1/tiktok/get/video_media` |
| [TikTok trending hashtags](https://okdata.online/apis/tiktok/trends/hashtags/list/?src=gh-tiktok-api) | The hashtags rising on TikTok in a country, about 50 in rank order, from TikTok's own trend board: name, link, and as heat the views in the period; ext has the video count and the day-by-day interest curve (0-100). Pick the period (7, 30 or 90 days), and narrow to one industry if you like. | $0.0025 a call | `GET /v1/tiktok/trends/hashtags/list` |
| [TikTok trending hashtags, past days](https://okdata.online/apis/tiktok/trends/hashtags/history/?src=gh-tiktok-api) | TikTok's trend board as it stood on past days, one stored board a day since 2026-12-04: each hashtag with its rank, name, link and views in the period as heat; ext has the day, country, industry, period, video count and interest curve (0-100). Each board holds the top 3 TikTok shows to visitors. Narrow by dates, country, period or industry. | $0.0025 a call | `GET /v1/tiktok/trends/hashtags/history` |
| [TikTok music chart](https://okdata.online/apis/tiktok/trends/music/list/?src=gh-tiktok-api) | The top 10 of TikTok's music chart, Top 50 or Viral 50 (songs taking off on TikTok right now): title, artist, album, length, cover, a playable audio link and how many videos use it; ext has the rank, language and release date. | $0.0025 a call | `GET /v1/tiktok/trends/music/list` |
| [TikTok hashtag search](https://okdata.online/apis/tiktok/hashtags/search/?src=gh-tiktok-api) | TikTok hashtags matching a keyword, about 20 a page: name, link, description, total views and video count. Use the name with tiktok.hashtags.videos.list for its videos. | $0.0025 a call | `GET /v1/tiktok/hashtags/search` |
| [TikTok music search](https://okdata.online/apis/tiktok/music/search/?src=gh-tiktok-api) | TikTok sounds and songs matching a keyword, about 30: title, artist, length, cover, a playable audio link, how many videos use it, and whether it is an original sound from someone's video. | $0.0025 a call | `GET /v1/tiktok/music/search` |
| [TikTok music detail](https://okdata.online/apis/tiktok/music/get/?src=gh-tiktok-api) | One TikTok sound or song by its music ID: title, artist, album, length, cover, a playable audio link, how many videos use it, and whether it is an original sound. | $0.0025 a call | `GET /v1/tiktok/get/music` |
| [TikTok videos using a sound](https://okdata.online/apis/tiktok/music/videos/list/?src=gh-tiktok-api) | The videos made with one TikTok sound, about 15 a page, the most popular first: caption, cover, views, likes, comments, shares, saves, length, hashtags, publish time and the creator. | $0.0025 a call | `GET /v1/tiktok/list/music_videos` |
| [TikTok trending searches](https://okdata.online/apis/tiktok/trends/keywords/list/?src=gh-tiktok-api) | The searches trending on TikTok today, about 20, in the order TikTok suggests them. No heat number is shown. | $0.0025 a call | `GET /v1/tiktok/trends/keywords/list` |
| [TikTok Ads Library ad detail](https://okdata.online/apis/tiktok/ads/get/?src=gh-tiktok-api) | One ad of TikTok's public Ads Library (ads shown in Europe): advertiser and its TikTok account, copy, video and cover, landing page, objective, first and last day shown, and reach by country with the age and gender split. | $0.005 a call | `GET /v1/tiktok/get/ad` |
| [TikTok trending feed](https://okdata.online/apis/tiktok/videos/trending/?src=gh-tiktok-api) | What TikTok's For You feed shows a new viewer in one country right now, about 15 videos and photo posts: caption, author, plays, likes, comments, shares and saves. | $0.005 a call | `GET /v1/tiktok/trending/videos` |
| [TikTok video stats by day](https://okdata.online/apis/tiktok/videos/metrics/?src=gh-tiktok-api) | A video's totals now, by ID or link (views, likes, comments and saves; no shares), and under ext.first_days the views, likes, comments and saves it gained on each of its first 14 days after posting, with TikTok's one-line note on how it did (ext.note). Some videos, older ones especially, come with the totals alone. | $0.0025 a call | `GET /v1/tiktok/metrics/video` |
| [TikTok fake view check](https://okdata.online/apis/tiktok/videos/fake_views/get/?src=gh-tiktok-api) | How much of a video's audience looks fake, by ID or link. A scoring model reads the video's public counts, its first days and its author's account, and gives a score from 0 to 100 (higher is more suspect), a risk level, the views it estimates are fake and the signs behind that (ext.fake_views), with the like, comment, save and share rates (ext.engagement) and the author's account age, followers and trust score (ext.creator). An estimate by a model, not a figure from TikTok. category says what kind of video it is, which sets the rates it is compared with. | $0.022 a call | `GET /v1/tiktok/get/video_fake_views` |
| [TikTok account milestones](https://okdata.online/apis/tiktok/users/milestones/get/?src=gh-tiktok-api) | When a TikTok account started posting and when it reached each follower milestone (10K, 100K, 500K and 1M), by handle or account ID: under ext.milestones each one's date and, where TikTok has them, how many posts came out in the stretch before it, their average views, the three most viewed of them and TikTok's line about them. With the account's name, avatar, followers and likes received. | $0.0025 a call | `GET /v1/tiktok/history/user_milestones` |
| [TikTok place search](https://okdata.online/apis/tiktok/places/search/?src=gh-tiktok-api) | Places TikTok videos can be tagged with, by name: cities, districts, landmarks, hotels, restaurants and shops, about 20 a page. Each has its name, type, address, latitude and longitude, its rating and number of reviews where TikTok shows them, and in ext how many videos are tagged there. | $0.0025 a call | `GET /v1/tiktok/search/places` |
| [TikTok top videos board (US)](https://okdata.online/apis/tiktok/creative_center/videos/trending/?src=gh-tiktok-api) | TikTok Creative Center's board of the 100 most watched videos in the US for a day or a week, 50 a page, by views, engagement rate or 6-second view rate, for all videos or one content category: each video's link, caption, author and their followers, and the views in the period; ext has the rank, the engagement and 6-second view rates, the views without paid promotion, the lifetime figures and the content labels. A day's board comes out about three days later and a week's (ending on a Sunday) about a week later; the newest out is the one returned, its date in ext.board. | $0.0025 a call | `GET /v1/tiktok/trending/creative_center_videos` |
| [TikTok trending hashtag figures](https://okdata.online/apis/tiktok/trends/hashtags/metrics/?src=gh-tiktok-api) | One hashtag from TikTok's trend board in full, by the ID tiktok.trends.hashtags.list gives (ext.id), for the same country and period: views and new videos in the period, and in ext the day-by-day popularity curve (0-100), the share of views by audience age (18-24, 25-34, 35+), the countries where it is watched most above average (100 = average) and ten of its videos. | $0.0025 a call | `GET /v1/tiktok/metrics/trending_hashtag` |
| [TikTok LIVE rooms by category](https://okdata.online/apis/tiktok/live/rooms/recommended/?src=gh-tiktok-api) | The LIVE rooms TikTok recommends in a LIVE category now, about 12 in its order: each room's ID, link, title, game or category, cover, host and host followers, people watching now, people who have come in and likes; ext has the comment and share counts. The category is a name from TikTok's LIVE page, such as Fortnite, Minecraft, Call of Duty, VALORANT, Garena Free Fire, Chats, Talents, Outdoors or Fashion. One page; there is no next page. | $0.0025 a call | `GET /v1/tiktok/list/recommended_lives` |
| [TikTok Shop search suggestions](https://okdata.online/apis/tiktok/shop/suggestions/list/?src=gh-tiktok-api) | What TikTok Shop's search box suggests for a keyword in one shop country, in its order, often 20: the searches shoppers make that start from it. TikTok's own search box is tiktok.suggestions.list's. | $0.0025 a call | `GET /v1/tiktok/list/shop_search_suggestions` |
| [TikTok top ad second by second](https://okdata.online/apis/tiktok/creative_center/ads/metrics/?src=gh-tiktok-api) | One TikTok Creative Center top ad, by the ID tiktok.creative_center.ads.search gives, as its detail page charts it second by second over the last 180 days: viewer retention (the default), click-through rate, conversion rate, clicks or conversions. ext.curve has a value from 0 to 1 for each second of the video (for retention, the share of viewers still watching), ext.highlights the seconds the chart marks, ext.duration_s the video's length and ext.percentile where the ad stands among top ads (0.99: ahead of 99%). The ad's caption, video and figures are tiktok.creative_center.ads.get's. | $0.0025 a call | `GET /v1/tiktok/metrics/creative_center_ad` |
| [TikTok video comment keywords](https://okdata.online/apis/tiktok/videos/comment_keywords/list/?src=gh-tiktok-api) | The words and phrases TikTok picks out of a video's comments, by video ID, up to about 20, the most used first: heat is how many of the comments it read use each one. The comments themselves are not included; tiktok.videos.comments.list gives them. | $0.0025 a call | `GET /v1/tiktok/list/video_comment_keywords` |
| [TikTok account followers by country](https://okdata.online/apis/tiktok/users/audience/get/?src=gh-tiktok-api) | Where a TikTok account's followers are, by country (ext.countries, most first): each country's name and two-letter code, how many of the followers counted are there and their share. Counted over a sample of the followers, not all of them. Counts only: no follower is named. | $0.12 a call | `GET /v1/tiktok/get/user_audience` |

## Quick start

1. Sign up at the [okdata console](https://okdata.online/signup/?src=gh-tiktok-api) with your email and copy the key that starts with `okd_`.
2. Make a call:

```bash
export OKDATA_API_KEY=okd_...
curl -G "https://api.okdata.online/v1/tiktok/search/videos" \
  -H "Authorization: Bearer $OKDATA_API_KEY" \
  --data-urlencode 'query=ai agents'
```

The Python version is [examples/quickstart.py](examples/quickstart.py) (standard library only, and it fetches a second page too): `python3 examples/quickstart.py`.

Every endpoint answers in the same shape: the list is in `data.items`, `page.next_cursor` goes back as `cursor` for the next page, what the call cost is in `meta.billing.amount`, and a field the platform does not provide is null with the reason in `meta.unavailable`.

### Real output (run on 2026-11-23)

The curl above returned 30 videos that day, with a `page.next_cursor` for more. The first three, creator handles replaced:

```console
7710719884514266390  creator_a  82,099 views  Stanford just put its whole course on building AI agents online…
7710572539126254870  creator_b  57,555 views  An Anthropic engineer showed how he runs a team of over 65 Claude agents…
7710691164373945622  creator_b  16,935 views  Google released a free 2-hour course on building AI agents…
cost $0.002
```

The full response is in [examples/tiktok.videos.search.json](examples/tiktok.videos.search.json): 30 videos with views, likes, comments, shares, saves, hashtags and time posted. Search results change; yours reflect the moment you call.

## Use it from AI (MCP)

Claude Code:

```bash
claude mcp add --transport http --scope user okdata https://api.okdata.online/mcp --header "Authorization: Bearer $OKDATA_API_KEY"
```

Cursor, Windsurf, VS Code and other clients with remote MCP:

```json
{
  "mcpServers": {
    "okdata": {
      "url": "https://api.okdata.online/mcp",
      "headers": {
        "Authorization": "Bearer okd_..."
      }
    }
  }
}
```

Then ask in plain words, for example "TikTok video search: ai agents". The agent uses the free `find` and `describe` tools to pick the endpoint and see its price, then `call` to fetch the data.

## FAQ

**Do I need a TikTok account?** No. The data is public content, fetched on the server; your own account is never involved.

**How is it billed?** Each endpoint has its own price, listed above for one call; endpoints billed per item count what comes back. New accounts usually come with $0.20 of trial credit; after that you pay per call, and there is no subscription. Pricing: https://okdata.online/pricing/?src=gh-tiktok-api · Billing details: https://okdata.online/docs/billing/?src=gh-tiktok-api

**Why not TikTok's own APIs?** The Display API reads only the accounts that log in to your app, and the Research API is for approved academic and non-profit researchers. This returns what anyone can see on TikTok: search results, other creators' videos and profiles, comments, hashtags and ads.

**Can I page through results?** Each page of a list is one call: pass `page.next_cursor` back as `cursor` for the next one. A cursor stays valid for 24 hours.

**What happens when a call fails?** Every error has a fixed `code`, a `message`, and says whether you were charged (`charged`) and whether to retry (`retry`). All error codes: https://okdata.online/docs/errors/?src=gh-tiktok-api

## 中文说明

**TikTok 数据 API · TikTok 视频搜索 · TikTok 评论采集 · TikTok 达人数据 · TikTok 广告库 · TikTok 字幕。**

okdata 的TikTok接口示例：56 个接口在线可用，一个 API Key 调用，按次计费（$0.0025 起），不用登录平台账号、不用 Cookie。中文文档：https://okdata.online/zh/apis/tiktok/?src=gh-tiktok-api · 注册：https://okdata.online/zh/signup/?src=gh-tiktok-api · 接入 AI（MCP）：https://okdata.online/zh/mcp/?src=gh-tiktok-api

## License

MIT. The data comes from the okdata API; its terms apply to API use.
