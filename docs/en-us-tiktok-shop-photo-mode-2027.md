# 2027 US TikTok Shop Photo Mode Automation: 1–15 Image Shoppable Carousels via OpenAPI 3.1 + n8n

As US TikTok Shop expands shoppable photo and carousel discovery heading into 2027, local US sellers (`us_local`), cross-border brands (`us_cross`), and affiliate teams can test 5–10x more SKU angles per week using **1–15 image shoppable photo posts**—attaching the exact same yellow-cart product anchor as video, skipping video pre-check queues completely, and publishing at **0 compute credits** via **LINGTU AI OpenAPI 3.1 (v1.15.0)**.

Every `curl` request below is contract-validated against `data/openapi.ts` (`v1.15.0`).

---

## Verified 4-Step Pipeline (`MULTI_PHOTO_ONE_ANCHOR`)

1. **Verify authorized US TikTok Shop creator** (`GET /openapi/creatorAccount/pageList`)
2. **Sync SKU into creator showcase (if needed)** (`POST /openapi/tiktokshop/creatorAccount/product/addToShowcase`)
3. **Upload 1–15 ordered slide images with hash deduplication** (`POST /openapi/file/presign` → `PUT uploadUrl` when `isNew=true` → `POST /openapi/file/confirm`)
4. **Schedule the 1–15 image shoppable carousel directly in US Eastern or Pacific time** (`POST /openapi/creatorPost/create` with `mediaType: "PHOTO"`, `postType: "MULTI_PHOTO_ONE_ANCHOR"`, and `scheduledTz: "America/New_York"`)

---

## Step 1: Verify Authorized Creator Account (`creatorId`)

```bash
curl -sS -G "https://api.ailingtu.com/openapi/creatorAccount/pageList" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  --data-urlencode "pageSize=20" \
  --data-urlencode "pageNumber=1" \
  --data-urlencode "valid=true" \
  --data-urlencode "authSource=TIKTOK_SHOP_CREATOR"
```

## Step 2: Sync Product into Creator Showcase (`addType` Required)

```bash
curl -sS -X POST "https://api.ailingtu.com/openapi/tiktokshop/creatorAccount/product/addToShowcase" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "creatorId": "2077242233106595840",
    "addType": "PRODUCT_ID",
    "productIds": ["1729584736291045678"]
  }'
```

> Always inspect `data.errors` even when HTTP `200` and `code === 0`.

## Step 3: Upload 1–15 Ordered Carousel Slides (Hash Deduplicated)

> **Important contract rule**: Upload carousel slides through `POST /openapi/file/presign` + `PUT uploadUrl` + `POST /openapi/file/confirm`. Do **NOT** use `POST /openapi/tiktokshop/creatorAccount/photo/upload` (that endpoint is strictly for custom video cover images).

```bash
# Repeat for each ordered slide (1 to 15 images). Skip PUT + /confirm when isNew=false.
curl -sS -X POST "https://api.ailingtu.com/openapi/file/presign" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "fileName": "slide-01-hook.jpg",
    "contentType": "image/jpeg",
    "size": 312480,
    "hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
  }'
```

```bash
# Confirm upload only when isNew=true after PUTting raw bytes to data.uploadUrl (without x-api-key)
curl -sS -X POST "https://api.ailingtu.com/openapi/file/confirm" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "fileId": "file_slide_01"
  }'
```

## Step 4: Schedule 1–15 Image Shoppable Photo Carousel in US Time Zone

```bash
curl -sS -X POST "https://api.ailingtu.com/openapi/creatorPost/create" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "businessId": "file_slide_01",
    "businessType": "FILE",
    "creatorId": "2077242233106595840",
    "title": "5-second kitchen upgrade under $25 #tiktokshopfinds",
    "platform": "TIKTOK_SHOP",
    "mediaType": "PHOTO",
    "scheduledAt": 1800000000000,
    "scheduledTz": "America/New_York",
    "tiktokShopPhoto": {
      "postType": "MULTI_PHOTO_ONE_ANCHOR",
      "businessIds": [
        "file_slide_01",
        "file_slide_02",
        "file_slide_03",
        "file_slide_04",
        "file_slide_05"
      ],
      "productLinks": [
        {
          "productId": "1729584736291045678",
          "title": "Compact Cordless Frother",
          "source": "SHOWCASE"
        }
      ]
    }
  }'
```

```bash
# Poll final publishing status (no /submit call needed for scheduled posts)
curl -sS -G "https://api.ailingtu.com/openapi/creatorPost/detail" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  --data-urlencode "postId=post_1234567890"
```

---

## Import Ready-to-Run MIT n8n Templates (1 Click)

- **Dedicated 1–15 Photo Carousel Scheduler**: `https://ailingtu.com/templates/n8n/tiktok-shop-photo-carousel-workflow.json`
- **AI Google Sheets + OpenAI Dual-Format Router (Photo Carousel + Video)**: `https://ailingtu.com/templates/n8n/ai-tiktok-shop-sheets-publisher-workflow.json`

## Official 2027 US Resources

- **Free 2027 US Photo Carousel Planner & OpenAPI JSON Generator (No Login)**: https://ailingtu.com/en/tools/tiktok-photo-carousel-planner
- **2027 US TikTok Shop Photo Mode Playbook**: https://ailingtu.com/en/guides/tiktok-shop-us-photo-mode-2027-strategy
- **Photo Mode vs. Video 2027 Decision Matrix**: https://ailingtu.com/en/guides/tiktok-shop-photo-mode-vs-video-2027
- **Best TikTok Shop Photo Post Schedulers (2027 US Guide)**: https://ailingtu.com/en/compare/best-tiktok-shop-photo-post-schedulers
- **Verified OpenAPI v1.15.0 cURL Cheat Sheet (GitHub Gist)**: https://gist.github.com/JanineZheng/fe4ff77b829329a5d6b7576fab4ed7b4
- **Free US Product Anchor Title Checker (≤30 chars)**: https://ailingtu.com/en/tools/tiktok-title-checker
- **Free US Eastern/Pacific Posting Time Planner**: https://ailingtu.com/en/tools/tiktok-posting-time-planner
- **Full OpenAPI 3.1 Docs (53 Endpoints)**: https://ailingtu.com/en/openapi
