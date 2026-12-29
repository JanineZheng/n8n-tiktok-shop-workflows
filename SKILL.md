---
name: lingtu-ai-openapi
version: "1.16.0"
description: Integrate LINGTU AI OpenAPI 3.1 (https://api.ailingtu.com) to automate TikTok Shop creator authorization, shop/affiliate product lookup, presigned media upload, commerce video and 1-15 image photo-post batch scheduling, Spark Ads authorization codes, comment management, and TikTok Shop performance analytics.
homepage: https://ailingtu.com/en/openapi
---

# LINGTU AI OpenAPI 3.1 Skill

Use this skill when building automations, backend services, or AI Agent workflows that integrate with **LINGTU AI** (`https://api.ailingtu.com`) for TikTok Shop multi-account publishing and analytics.

## 1. Prerequisites & Authentication

- **Base URL**: `https://api.ailingtu.com`
- **OpenAPI Spec Version**: `1.16.0` (OpenAPI 3.1 · 54 documented endpoints)
- **Authentication Header**: `x-api-key: <YOUR_API_KEY>` (server-side only)
- **Key Management**: Generate or rotate keys at `https://app.ailingtu.com/manage/api-keys`.
- **Security Rule**: Store the key in a server-side environment variable such as `LINGTU_API_KEY`. Never expose `x-api-key` in browser bundles, client-side JavaScript, logs, or public repositories.
- **Plan Rate Limits** (requests per minute):
  - `Free`: `0 req/min` (OpenAPI access is not included on Free)
  - `Basic` (US$10/mo): `20 req/min`
  - `Growth` (US$41/mo): `40 req/min`
  - `Pro` (US$122/mo): `80 req/min`
  - `Elite` (US$306/mo): `100 req/min`
- **Zero-Credit Publishing**: Publishing tasks via API consume **0 compute credits** across all eligible plans.

## 2. Progressive Disclosure Reading Order (Always Verify Contracts)

Never guess undocumented request fields, enum values, or idempotency guarantees. Fetch the live machine-readable contract before writing integration code:

1. **Operation Index (lightweight discovery)**:
   - English: `https://ailingtu.com/en/openapi/operations/index.json`
   - Português (BR): `https://ailingtu.com/pt/openapi/operations/index.json`
   - 中文: `https://ailingtu.com/openapi/operations/index.json`
2. **Workflow Guides (Mermaid flows & prerequisites)**:
   - Creator Authorization: `https://ailingtu.com/en/openapi/workflows/creator-authorization.md`
   - Commerce Publishing Overview: `https://ailingtu.com/en/openapi/workflows/commerce-publishing.md`
   - Commerce Video Publishing: `https://ailingtu.com/en/openapi/workflows/commerce-video.md`
   - Commerce Photo Posts (1–15 images): `https://ailingtu.com/en/openapi/workflows/commerce-photo.md`
3. **Full OpenAPI 3.1 Specification**:
   - JSON: `https://ailingtu.com/openapi.json`
   - YAML: `https://ailingtu.com/openapi.yaml`
   - Full English Markdown: `https://ailingtu.com/en/openapi.md`
   - Full Portuguese Markdown: `https://ailingtu.com/pt/openapi.md`
   - Full Chinese Markdown: `https://ailingtu.com/openapi.md`
4. **LLM Site Context**:
   - Concise index: `https://ailingtu.com/llms.txt`
   - Full context: `https://ailingtu.com/llms-full.txt`

## 3. Core Endpoint Map (OpenAPI 1.16.0 · 54 Endpoints)

### Creator Authorization & Account Management
- `GET /openapi/tiktokshop/creatorAccount/authorizeUrl` (`createTikTokShopAuthorizationUrl`) — Generate a TikTok Shop creator authorization URL by `oauthRegion` (returns `state`):
  - Americas: `us_local`, `us_cross`, `br_local`, `br_cross`, `mx_local`, `mx_cross`
  - Europe (13 markets): `gb_local` (UK local only), `de_local`, `de_cross`, `fr_local`, `fr_cross`, `es_local`, `es_cross`, `it_local`, `it_cross`, `ie_local`, `ie_cross`, `pt_local` (Portugal), `nl_local` (Netherlands), `pl_local` (Poland), `be_local` (Belgium), `cz_local` (Czechia), `gr_local` (Greece), `hu_local` (Hungary)
  - Asia-Pacific: `jp_local`, `jp_cross`, `th_local`, `th_cross`, `my_local`, `my_cross`, `id_local`, `id_cross`, `sg_local`, `sg_cross`, `vn_local`, `vn_cross`, `ph_local`, `ph_cross`
- `GET /openapi/tiktok/creatorAccount/authorizeUrl` (`createTikTokBusinessAuthorizationUrl`) — Generate a TikTok Business authorization URL (returns `state`).
- `GET /openapi/creatorAccount/authorizeStatus` (`getCreatorAccountAuthorizeStatus`, **Business-only**) — Poll concurrent creator OAuth authorization status by `state` (1–128 chars; unknown/expired/other-company states return `EXPIRED` with HTTP `200` and `code: 0`).
- `GET /openapi/creatorAccount/pageList` (`listCreatorAccounts`) — List authorized creator accounts (filter by `authSource`, `onlyManaged`, inspect `valid`, `creatorId`, `permissions`).
- `POST /openapi/creatorAccount/sync` (`syncCreatorAccount`) — Sync creator profile only; does not change authorization state or trigger reauthorization.
- `POST /openapi/creatorAccount/setTags` (`setCreatorAccountTags`) — Organize creator accounts with tags.
- `POST /openapi/creatorAccount/revoke` (`revokeCreatorAccount`) — Revoke creator authorization.

### Shops, Products & Creator Showcase
- `GET /openapi/tiktokshop/listAuthorized` (`listAuthorizedTikTokShopShops`) — List authorized TikTok Shop shops.
- `POST /openapi/tiktokshop/product/search` (`searchSellerProducts`) — Search one shop's products by status, shop SKU, and creation/update time (cursor pagination).
- `GET /openapi/tiktokshop/product/detail` (`getSellerProductDetail`) — Get full shop product details including `FREEZE` and `DELETED` records.
- `GET /openapi/tiktokshop/creatorAccount/product/listByShop` (`listTikTokShopProducts`) — List shop products for a creator account.
- `GET /openapi/tiktokshop/creatorAccount/product/listByShowcase` (`listTikTokShowcaseProducts`) — List products already in a creator's showcase.
- `GET /openapi/tiktokshop/creatorAccount/product/listBySelection` (`listTikTokShopSelectionProducts`) — Search affiliate products for a creator.
- `GET /openapi/tiktokshop/creatorAccount/product/listOpenCollaborationProducts` (`listOpenCollaborationProducts`) — Look up open collaboration products by product IDs.
- `POST /openapi/tiktokshop/creatorAccount/product/searchOpenCollaborationProducts` (`searchOpenCollaborationProducts`) — Search open collaboration products by category, commission rate, sales price and title keywords with cursor pagination.
- `POST /openapi/tiktokshop/creatorAccount/product/addToShowcase` (`addTikTokShowcaseProducts`) — Add products to a creator showcase.
- `POST /openapi/tiktokshop/creatorAccount/product/removeFromShowcase` (`removeTikTokShowcaseProducts`) — Remove products from a creator showcase.
- `POST /openapi/tiktokshop/creatorAccount/product/moveToTopInShowcase` (`moveTikTokShowcaseProductsToTop`) — Move showcase products to the top.

### Media Upload & Cover Assets
- `POST /openapi/file/presign` (`createFileUpload`) — Request a presigned upload URL using `fileName`, `contentType`, `size`, and file hash.
- `POST /openapi/file/confirm` (`confirmFileUpload`) — Confirm upload completion when `isNew=true`.
- `POST /openapi/tiktokshop/creatorAccount/photo/upload` (`uploadTikTokShopVideoCover`) — Upload a custom TikTok Shop video cover (`multipart/form-data`, `creatorId`, `file`, `returnCoverFileId=true`). **Video covers only** — 1–15 photo carousel slides use `POST /openapi/file/presign` + `PUT uploadUrl` + `POST /openapi/file/confirm`.

### Publishing Tasks & Records
- `GET /openapi/tiktok/creatorAccount/publishConfig` (`getTikTokPublishConfig`) — Inspect TikTok publishing settings for an account.
- `POST /openapi/creatorPost/create` (`createCreatorPost`) — Create a scheduled or immediate publishing task.
- `POST /openapi/creatorPost/submit` (`submitCreatorPost`) — Publish an existing commerce video task immediately (`{"postId": "..."}`). Not required for scheduled posts created via `createCreatorPost` with `scheduledAt` + `scheduledTz`.
- `POST /openapi/creatorPost/update` (`updateCreatorPost`) — Update an editable publishing task.
- `POST /openapi/creatorPost/cancel` (`cancelCreatorPost`) — Cancel a scheduled publishing task.
- `POST /openapi/creatorPost/sync` (`syncCreatorPost`) — Sync task status from the platform.
- `GET /openapi/creatorPost/pageList` (`listCreatorPosts`) — List publishing records.
- `GET /openapi/creatorPost/detail` (`getCreatorPost`) — Get detailed status, pre-check outcome, and platform post ID for one task.

### Music, Locations & Comments
- `GET /openapi/tiktokshop/creatorAccount/music/search` (`searchTikTokShopMusic`) — Search TikTok Shop music.
- `GET /openapi/tiktokshop/music/favorites` (`listTikTokShopFavoriteMusic`) — List LINGTU music favorites.
- `POST /openapi/tiktokshop/music/favorite` (`favoriteTikTokShopMusic`) / `POST /openapi/tiktokshop/music/unfavorite` (`unfavoriteTikTokShopMusic`) — Manage favorite tracks.
- `GET /openapi/tiktok/creatorAccount/music/trending` (`listTikTokBusinessTrendingMusic`) — List TikTok Business trending music.
- `GET /openapi/tiktok/creatorAccount/location/search` (`searchTikTokBusinessLocations`) — Search TikTok Business locations.
- `GET /openapi/tiktok/comment/pageList` (`listTiktokComments`), `GET /openapi/tiktok/comment/replyPageList` (`listTiktokCommentReplies`), `POST /openapi/tiktok/comment/create` (`createTiktokComment`), `POST /openapi/tiktok/comment/reply/create` (`createTiktokCommentReply`), `POST /openapi/tiktok/comment/image/upload` (`uploadTiktokCommentImage`), `POST /openapi/tiktok/comment/like` (`likeTiktokComment`), `POST /openapi/tiktok/comment/hide` (`hideTiktokComment`), `POST /openapi/tiktok/comment/delete` (`deleteTiktokComment`).

### Spark Ads Authorization Codes
- `POST /openapi/tiktok/sparkAds/authorize/setting` (`setSparkAdsAuthorization`) — Enable or disable Spark Ads ad authorization for an authorized creator's TikTok post.
- `POST /openapi/tiktok/sparkAds/authorize/extend` (`extendSparkAdsAuthorization`) — Extend or regenerate an existing Spark Ads authorization code.
- `GET /openapi/tiktok/sparkAds/authorize/status` (`getSparkAdsAuthorizationStatus`) — Inspect current Spark Ads authorization status and code validity for a post.
- `POST /openapi/tiktok/sparkAds/authorize/delete` (`deleteSparkAdsAuthorization`) — Delete/revoke a Spark Ads authorization code.

### Analytics & Public Video Data
- `POST /openapi/tiktokshop/creatorAccount/affiliateOrders/search` (`searchCreatorAffiliateOrders`) — Search creator affiliate orders.
- `GET /openapi/tiktokshop/analytics/getShopPerformance` (`getTikTokShopPerformanceAnalytics`) — Shop traffic and sales performance.
- `GET /openapi/tiktokshop/analytics/getShopPerformancePerHour` (`getTikTokShopPerformancePerHourAnalytics`) — Hourly shop traffic.
- `GET /openapi/tiktokshop/analytics/productPerformancePageList` (`listTikTokShopProductPerformanceAnalytics`) — Product performance list for a shop.
- `GET /openapi/tiktokshop/analytics/productPerformanceDetail` (`getTikTokShopProductPerformanceDetailAnalytics`) — Single-product performance details.
- `GET /openapi/tiktok/influencer/posts` (`fetchTikTokCreatorPosts`) — Fetch a public TikTok creator profile and recent posts.
- `POST /openapi/material/fetch` (`fetchPublicVideoData`) — Fetch public TikTok video metadata.

## 4. Standard Workflow Recipes

### Recipe A: Schedule a TikTok Shop Commerce Video
1. Call `listCreatorAccounts` (`authSource=TIKTOK_SHOP_CREATOR`) and confirm the creator is `valid: true` with commerce video permissions.
2. Call `listTikTokShopProducts` or `listTikTokShowcaseProducts` (if missing from showcase, call `addTikTokShowcaseProducts`).
3. Compute the video file hash and call `createFileUpload` (`/openapi/file/presign`):
   - If `isNew=true`, `PUT` the binary file to `uploadUrl`, then call `confirmFileUpload` (`/openapi/file/confirm`).
   - If `isNew=false`, reuse the returned `fileId` directly and skip `PUT` + `confirm`.
4. Optional: call `searchTikTokShopMusic` for a `musicId`, or `uploadTikTokShopVideoCover` for a custom cover (custom cover vs frame timestamp are mutually exclusive — check the `createCreatorPost` schema).
5. Call `createCreatorPost` with `scheduledAt` (absolute timestamp within your plan's future scheduling window: 1d Free, 7d Basic, 14d Growth, 30d Pro/Elite), `scheduledTz` (IANA timezone such as `America/Sao_Paulo`, `America/New_York`, `Europe/London`), and the product attachment block.
   - Video pre-check is optional and off by default; when enabled, configure a timeout per the endpoint schema so publishing is not blocked indefinitely.
6. Persist the returned task ID and poll `getCreatorPost` / `listCreatorPosts` to verify final platform publishing status (`createCreatorPost` returning success means the task was accepted, not yet published on TikTok).

### Recipe B: Publish a TikTok Shop Commerce Photo Post (1–15 Images · 2027 US Photo Mode)
1. Confirm the creator has TikTok Shop photo-post authorization (`us_local` / `us_cross` and global markets; see `https://ailingtu.com/en/openapi/workflows/commerce-photo.md` and `https://ailingtu.com/en/guides/tiktok-shop-us-photo-mode-2027-strategy`).
2. Upload 1 to 15 ordered images via `POST /openapi/file/presign` → `PUT uploadUrl` (when `isNew=true`) → `POST /openapi/file/confirm` (never `/tiktokshop/creatorAccount/photo/upload`, which is video covers only).
3. Call `createCreatorPost` with `mediaType: "PHOTO"`, `tiktokShopPhoto.postType: "MULTI_PHOTO_ONE_ANCHOR"`, `businessIds`, `productLinks` (title ≤ 30 chars), and `scheduledAt` + `scheduledTz` (e.g., `America/New_York` or `America/Los_Angeles`). Note: commerce photo posts do **not** use video pre-check and consume **0 compute credits**.

### Recipe C: Automate Spark Ads Authorization Codes for Winning Creator Posts
1. Identify the published post's `creatorId` and `itemId` via `getCreatorPost` / `listCreatorPosts` (or `listCreatorAccounts` + post records).
2. Call `POST /openapi/tiktok/sparkAds/authorize/setting` (`setSparkAdsAuthorization`) to enable Spark Ads authorization and obtain the authorization code.
3. Call `GET /openapi/tiktok/sparkAds/authorize/status` (`getSparkAdsAuthorizationStatus`) to verify status/expiration before syncing into TikTok Ads Manager.
4. Before expiry, call `POST /openapi/tiktok/sparkAds/authorize/extend` (`extendSparkAdsAuthorization`), or revoke via `POST /openapi/tiktok/sparkAds/authorize/delete` (`deleteSparkAdsAuthorization`).

### Recipe D: Build a Custom TikTok Shop Affiliate & Shop Analytics Data Pipeline
1. Enumerate authorized creator accounts via `GET /openapi/creatorAccount/pageList` (`creatorId`) and authorized shops via `GET /openapi/tiktokshop/listAuthorized` (`thirdShopId`).
2. Pull creator-scoped affiliate orders via `POST /openapi/tiktokshop/creatorAccount/affiliateOrders/search` (`searchCreatorAffiliateOrders`) using `creatorId`, `startTime`/`endTime` (`YYYY-MM-DD`, end date inclusive), and `pageSize` (1–100). Loop with `nextPageToken` while keeping the date range unchanged until `nextPageToken` is empty. Note: amounts are localized strings with `currency`, and `commissionRate` is in hundredths of a percent (`3000` = `30%`).
3. Pull shop and SKU performance via `GET /openapi/tiktokshop/analytics/getShopPerformance` (`granularity=1D`), `GET /openapi/tiktokshop/analytics/getShopPerformancePerHour` (last 30 days), `GET /openapi/tiktokshop/analytics/productPerformancePageList` (seller vs affiliate vs Shop Tab split), and `GET /openapi/tiktokshop/analytics/productPerformanceDetail`.
4. Enrich SKUs with `POST /openapi/tiktokshop/product/search` / `GET /openapi/tiktokshop/product/detail` (`seller.product.basic`) and join affiliate order `contentId` against published video/photo records from `GET /openapi/creatorPost/pageList` in BigQuery, Snowflake, PostgreSQL, or BI dashboards.

### Recipe E: Read, Auto-Reply & Moderate TikTok Video Comments
1. Confirm the creator holds TikTok Business Account API authorization (`authSource=TIKTOK_BUSINESS_ACCOUNT_API`) via `GET /openapi/creatorAccount/pageList`. If the creator is only authorized via TikTok Shop or Login Kit, generate a Business OAuth URL via `GET /openapi/tiktok/creatorAccount/authorizeUrl` first.
2. Poll recent comments on a creator-owned video via `GET /openapi/tiktok/comment/pageList` (`listTiktokComments`) with `sortField=create_time`, `sortOrder=desc`, `maxCount` (1–30), `includeReplies=true`, and `cursor` paging. Fetch full reply threads via `GET /openapi/tiktok/comment/replyPageList`.
3. Optional image reply: upload the image as `multipart/form-data` to `POST /openapi/tiktok/comment/image/upload` (`uploadTiktokCommentImage`) to get `imageUri`, `width`, and `height`.
4. Reply via `POST /openapi/tiktok/comment/reply/create` (`createTiktokCommentReply`, keeping `commentId` and `videoId` on the same video) or post a top-level comment via `POST /openapi/tiktok/comment/create`. Engage or moderate via `POST /openapi/tiktok/comment/like`, `/hide`, or `/delete` (permanent, creator-owned comments only).

### Recipe F: Sync Creator Showcases (Vitrine) & Attach Product Anchors
1. Confirm the TikTok Shop creator holds `creator.showcase.write` and `creator.video.write` scopes (plus `LIVE_STREAM_PERMISSION` and `SELF_SALE_PERMISSION` for commerce videos).
2. Discover SKUs via `GET /openapi/tiktokshop/creatorAccount/product/listByShop` (`addedStatus`: `ADDABLE`/`ADDED`/`REJECTED`), `listBySelection`, `listOpenCollaborationProducts`, `searchOpenCollaborationProducts`, or `POST /openapi/tiktokshop/product/search`.
3. Add 1–20 SKUs by `PRODUCT_ID` or a single URL by `PRODUCT_LINK` via `POST /openapi/tiktokshop/creatorAccount/product/addToShowcase` (`addTikTokShowcaseProducts`). Always inspect `data.errors` even when `code === 0`.
4. Pin campaign SKUs via `POST /openapi/tiktokshop/creatorAccount/product/moveToTopInShowcase` or clean out-of-stock items via `POST /openapi/tiktokshop/creatorAccount/product/removeFromShowcase` (`16015001` = already removed; `16015027` = retryable), then pass `source: "SHOWCASE"` or `"SHOP"` in `createCreatorPost` (anchor title ≤ 30 chars) for either shoppable videos or `MULTI_PHOTO_ONE_ANCHOR` 1–15 image photo carousels.

## 5. Error Handling & Safe Retry Rules

- Always check both the HTTP status code and the JSON response `code` field (`code === 0` indicates business success for standard JSON endpoints; verify per-endpoint schemas for special responses).
- **Timeout Safety & Non-Idempotent Writes**: Do **not** assume undocumented idempotency keys exist.
  - If `createCreatorPost` times out, query `listCreatorPosts` first to verify whether the task was already created before submitting again.
  - If `POST /openapi/tiktok/comment/reply/create` times out, **never** blindly retry and do **not** rely solely on a single "latest `commentId`" watermark for deduplication; persist every handled `commentId` and query `GET /openapi/tiktok/comment/replyPageList` to check the full reply thread before retrying.
- **Polling Resume**: If a polling loop is interrupted, resume checking the existing task ID via `getCreatorPost` or `syncCreatorPost`.
- **Rate Limits**: Respect your plan's per-minute rate limit (`20`–`100 req/min`) with exponential backoff on HTTP `429`.

## 6. Support & Documentation Links

- Interactive Trilingual Docs: `https://ailingtu.com/en/openapi` | `https://ailingtu.com/pt/openapi` | `https://ailingtu.com/openapi`
- AI Skill introduction: `https://ailingtu.com/openapi/skill`
- Install via skills.sh: `npx skills add ailingtu/lingtu-skills --skill lingtu-openapi-guide` · page: `https://www.skills.sh/ailingtu/lingtu-skills/lingtu-openapi-guide`
- Public Agent Skill source (lingtu-openapi-guide): `https://github.com/ailingtu/lingtu-skills/tree/main/packages/openapi-guide`
- Official Importable n8n Workflow JSONs: `https://ailingtu.com/templates/n8n/ai-tiktok-shop-sheets-publisher-workflow.json` | `https://ailingtu.com/templates/n8n/tiktok-shop-bulk-video-workflow.json` | `https://ailingtu.com/templates/n8n/tiktok-shop-photo-carousel-workflow.json` | `https://ailingtu.com/templates/n8n/tiktok-comment-auto-reply-workflow.json` | `https://ailingtu.com/templates/n8n/tiktok-shop-affiliate-data-pipeline-workflow.json` | `https://ailingtu.com/templates/n8n/tiktok-spark-ads-auth-code-workflow.json`
- Open-Source n8n Templates Repository (GitHub): `https://github.com/JanineZheng/n8n-tiktok-shop-workflows`
- OpenAPI Changelog: `https://ailingtu.com/en/openapi/changelog`
- Support Email: `janine@link2.cn` | WhatsApp `https://wa.me/8618373193854`
