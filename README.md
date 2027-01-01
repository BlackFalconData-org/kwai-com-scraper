# Kwai Scraper

Extract short videos from [Kwai](https://kwai.com) by keyword, hashtag, creator or video URL. Records include the caption, hashtags, video and cover links, and view, like, comment and share counts. Creator details such as followers and bio are optional.

**[Kwai Scraper on Apify →](https://apify.com/blackfalcondata/kwai-com-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search by keyword or hashtag** — Enter keywords or hashtags, or paste topic, creator and video URLs. Filter by posting date and minimum views.

**Detail enrichment** — Add the creator's followers, video count, total likes, bio and verified status.

**Incremental mode** — Only get new or changed videos since your last run. Content hash per video — no duplicates, no re-processing.

**Change classification** — Optionally include unchanged and expired videos as well as new and changed ones.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Result cap** — Choose how many videos to return. Set to 0 for as many as are available.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Use consistent field names to compare videos across runs.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured videos from Kwai on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor videos, track trends, and analyze market dynamics with structured, deduplicated data from Kwai.

**Change monitoring**
Use incremental mode to monitor new and changed videos across scheduled runs.

**AI / LLM training data**
Structured JSON per video is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "dance",
  "maxResults": 100
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Keywords or hashtags to search on Kwai (e.g. "dance", "futebol", "#viral"). Use a JSON array for several, e.g. ["dance","remix"]. Required if no startUrls or videoIds are provided; ignored when either is set. |
| `maxResults` | integer | `100` | Maximum total results (0 = unlimited). |
| `startUrls` | array | `[]` | Paste Kwai URLs: a topic (https://www.kwai.com/topic/dance), an author (https://www.kwai.com/@handle, returns that author's videos) or a single video (https://www.kwai.com/@handle/video/&lt;id>). Each URL becomes its own task; results are merged and deduped by video ID across all URLs. When provided, startUrls REPLACE the query field (each supported URL becomes one task; unsupported URLs are skipped, and if none is supported the run stops with an input error). |
| `videoIds` | array | `[]` | Specific videos to return: numeric video IDs or video URLs. One row per video that is still public; a video that cannot be found returns no row and is not charged. Can be combined with startUrls; when set, the query field is ignored. Music details are left empty for these rows. |
| `postedAfter` | string | — | Only return videos posted at or after this moment: a date (2026-12-01, from 00:00 UTC) or a datetime (2026-12-01T12:00:00Z; UTC if no time zone is given). Videos with an unknown posting date are left out. Filtered-out videos are not charged and do not count towards Max Results. Empty = no filter. |
| `minViews` | integer | — | Only return videos with at least this many views. Videos with an unknown view count are left out. Videos left out by this filter cost nothing and leave your Max Results room free. Empty or 0 = no filter. |
| `expandSearchWithHashtag` | boolean | `true` | When on, a keyword search also returns videos from the hashtag of the same name. `searchSurface` shows where each video came from. Turn off to get keyword results only. |
| `includeDetails` | boolean | `true` | Also fetch each creator's profile (followers, following, video count, total likes, bio, verified). |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `incrementalMode` | boolean | `false` | Compare against previous run state. stateKey is optional — defaults to a value derived from search inputs (keywords, startUrls, videoIds, filters) so different searches never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search universe. Leave empty to auto-generate from search inputs. |
| `skipReposts` | boolean | `false` | When incremental, skip videos whose content matches a video that disappeared in an earlier run. |
| `emitUnchanged` | boolean | `false` | When incremental mode is on, also return videos that have not changed since the last run. |
| `emitExpired` | boolean | `false` | When incremental mode is on, also return videos that were seen before but are no longer found. |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED listings. Has no effect outside incremental mode. |
| `notificationLimit` | integer | `5` | Maximum number of listings included in each notification message (1–20). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results (including any contact details). Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

The full schema lists 49 fields. Output depends on your settings and the data available for each video.

- `recordType`
- `videoId`
- `url`
- `caption`
- `hashtags`
- `createTime`
- `duration`
- `width`
- `height`
- `viewCount`
- `likeCount`
- `commentCount`
- `shareCount`
- `videoUrl`
- `videoUrlVariants`
- `coverUrl`
- `firstFrameUrl`
- `musicName`
- `musicArtist`
- `musicId`
- `musicUrl`
- `authorId`
- `authorName`
- `authorKwaiId`
- `authorBio`
- `authorAvatar`
- `authorVerified`
- `authorUrl`
- `sourceKeyword`
- `authorFollowers`
- `authorFollowing`
- `authorVideoCount`
- `authorTotalLikes`
- `isAiGenerated`
- `createdAt`
- `durationSec`
- `authorHandle`
- `authorAvatarUrl`
- `listingId`
- `searchQuery`
- `searchSurface`
- `sourceUrl`
- `contentQuality`
- `detailFetched`
- `portalUrl`
- `scrapedAt`
- `source`
- `contentHash`
- `changeType`

---

## Pricing

The table below lists the chargeable events.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.0009 |
| Result | $0.0008 |

See the [actor on Apify](https://apify.com/blackfalcondata/kwai-com-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape Kwai?**
Use this actor on Apify to extract structured data from kwai.com. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get Kwai data as JSON, CSV, or Excel?**
The actor writes each video to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape Kwai?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check Kwai's terms of service for your specific use case.

**How much does it cost?**
Check the pricing table and the current Store listing for all applicable charges, including any start fee.

**How does incremental mode work?**
Each video gets a content hash. On subsequent runs, only new or changed videos are emitted — saving time, compute, and storage. Expired videos can be included too.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [Whatnot Scraper](https://apify.com/blackfalcondata/whatnot-scraper?fpr=1h3gvi) — Whatnot live-shopping (social commerce) listings, sellers and shops
- [Reddit Scraper](https://apify.com/blackfalcondata/reddit-scraper?fpr=1h3gvi) — Reddit posts, comment threads, users and communities
- [Reddit Mention Monitor](https://apify.com/blackfalcondata/reddit-mention-monitor?fpr=1h3gvi) — Brand and product mentions in Reddit posts and replies
- [Reddit Lead Scraper](https://apify.com/blackfalcondata/reddit-lead-scraper?fpr=1h3gvi) — Public contact details and buying intent from Reddit
- [Reddit Email Scraper](https://apify.com/blackfalcondata/reddit-email-scraper?fpr=1h3gvi) — Publicly posted emails from Reddit posts, comments and profiles

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Kwai Scraper](https://apify.com/blackfalcondata/kwai-com-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2027-01*
