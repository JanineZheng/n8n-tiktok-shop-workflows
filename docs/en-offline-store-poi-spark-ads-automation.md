# Automating Multi-Location TikTok POI Posts & Spark Ads for Offline Stores (OpenAPI v1.16.0 + n8n)

TikTok is no longer just an online e-commerce channel. Across restaurants, specialty cafes, beauty salons, retail chains, and local showrooms, **location-tagged TikTok videos and multi-photo carousels** consistently drive high-intent neighborhood foot traffic—especially when paired with fast comment replies and radius-targeted **Spark Ads**.

The bottleneck hits once a brand operates **5 to 50+ store branches**: manual posting from individual phones breaks down across local time zones, POI tags get forgotten, high-intent comments ("Where are you located?", "Open on Sunday?") go unanswered, and paid media teams chase store managers for Spark Ads codes.

This engineering guide walks through a **100% official, contract-verified OpenAPI v1.16.0 + n8n workflow** using **LINGTU AI** (`https://api.ailingtu.com`), consuming **0 publishing credits** on every eligible plan.

> **Ready-to-import n8n template (MIT):** [`workflows/tiktok-offline-store-poi-publishing-workflow.json`](../workflows/tiktok-offline-store-poi-publishing-workflow.json)  
> **Full Solution & Playbook:** [TikTok Local Business & Offline Store Foot Traffic Solution](https://ailingtu.com/en/solutions/tiktok-local-business-foot-traffic) · [POI Traffic Playbook](https://ailingtu.com/en/guides/tiktok-offline-store-poi-traffic-playbook)

---

## Architecture Overview (Official TikTok Business API Flow)

All requests authenticate with `x-api-key: <YOUR_API_KEY>` (available on Basic `US$10/mo · 20 req/min` and above; Free tier does not include OpenAPI access).

1. **Verify Authorized Business Accounts** — `GET /openapi/creatorAccount/pageList?authSource=TIKTOK_BUSINESS_ACCOUNT_API`
2. **Search Live Store POI Tag** — `GET /openapi/tiktok/creatorAccount/location/search`
3. **Check Live `privacyLevelOptions`** — `GET /openapi/tiktok/creatorAccount/publishConfig`
4. **Hash-Deduplicated Media Upload** — `POST /openapi/file/presign` → `PUT` (only when `isNew: true`) → `POST /openapi/file/confirm`
5. **Schedule Geo-Tagged Video or Photo Carousel** — `POST /openapi/creatorPost/create` with `platform: "TIKTOK_BUSINESS"` and `locationInfo`
6. **Verify Status & Promote Winners via Spark Ads** — `GET /openapi/creatorPost/detail` → `POST /openapi/tiktok/sparkAds/authorize/setting`

---

## Step 1: Query Live Store POI Tags (No Caching)

```bash
curl -G "https://api.ailingtu.com/openapi/tiktok/creatorAccount/location/search" \
  -H "x-api-key: $LINGTU_API_KEY" \
  --data-urlencode "creatorId=2077242233106595840" \
  --data-urlencode "searchQuery=SoHo New York"
```

Example response:

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "locations": [
      {
        "locationId": "loc-1",
        "locationName": "SoHo, New York, United States",
        "locationAddress": "New York, United States"
      }
    ]
  }
}
```

**Contract guardrail:** This endpoint queries up to **20 live location tags** without local caching. When creating a post, you **must submit both `locationId` and `locationName`** inside `locationInfo`. Passing only one of the two fields fails validation.

---

## Step 2: Check `publishConfig` Before Scheduling Photo Posts

```bash
curl -G "https://api.ailingtu.com/openapi/tiktok/creatorAccount/publishConfig" \
  -H "x-api-key: $LINGTU_API_KEY" \
  --data-urlencode "creatorId=2077242233106595840"
```

**Critical Business Account difference (`TIKTOK_BUSINESS_ACCOUNT_API`):**
- **Photo posts (`mediaType: "PHOTO"`, `tiktokBusinessPhoto`)**: **require** `privacyLevel`, and the value must come from `privacyLevelOptions` returned by `publishConfig`.
- **Video posts (`mediaType: "VIDEO"`, `tiktokBusiness`)**: **do NOT accept `privacyLevel`** — omit it for Business Account video requests.

---

## Step 3: Schedule a Geo-Tagged Store Post (Photo Carousel or Video)

### Option A: Store Photo Carousel (`mediaType: "PHOTO"`)

```bash
curl -X POST "https://api.ailingtu.com/openapi/creatorPost/create" \
  -H "x-api-key: $LINGTU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "businessId": "591",
    "businessType": "FILE",
    "creatorId": "2077242233106595840",
    "title": "Weekend matcha tasting at our SoHo flagship — walk-ins welcome until 9 PM #nyc #soho",
    "platform": "TIKTOK_BUSINESS",
    "mediaType": "PHOTO",
    "scheduledAt": 1784896665989,
    "scheduledTz": "America/New_York",
    "tiktokBusinessPhoto": {
      "businessIds": [591, 592],
      "privacyLevel": "PUBLIC_TO_EVERYONE",
      "photoCoverIndex": 0,
      "autoAddMusic": false,
      "disableComment": false,
      "brandContentToggle": false,
      "brandOrganicToggle": false,
      "locationInfo": {
        "locationId": "loc-1",
        "locationName": "SoHo, New York, United States"
      }
    }
  }'
```

### Option B: Store Walkthrough Video (`mediaType: "VIDEO"`)

```bash
curl -X POST "https://api.ailingtu.com/openapi/creatorPost/create" \
  -H "x-api-key: $LINGTU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "businessId": "591",
    "businessType": "FILE",
    "coverFileId": 1465137,
    "creatorId": "2077242233106595840",
    "title": "Behind the bar at our London flagship #londoncoffee #coffeetok",
    "platform": "TIKTOK_BUSINESS",
    "mediaType": "VIDEO",
    "scheduledAt": 1787752245233,
    "scheduledTz": "Europe/London",
    "tiktokBusiness": {
      "coverTimestampMs": 1200,
      "disableComment": false,
      "disableDuet": false,
      "disableStitch": false,
      "brandContentToggle": false,
      "brandOrganicToggle": false,
      "aigc": false,
      "locationInfo": {
        "locationId": "loc-1",
        "locationName": "City of London, United Kingdom"
      }
    }
  }'
```

> **Important:** Scheduled posts (`scheduledAt` + `scheduledTz`) publish automatically at the scheduled time. **Do NOT call `POST /openapi/creatorPost/submit`**—that endpoint is only for immediate publishing of draft posts and accepts `{ "postId": "..." }`.

---

## Step 4: Turn Winning Organic Store Posts into Local Spark Ads

Once a store post is live and `GET /openapi/creatorPost/detail` returns its `platformPostId`, generate a Spark Ads authorization code (`7`, `30`, `60`, or `365` days; requires `biz.spark.auth` scope):

```bash
curl -X POST "https://api.ailingtu.com/openapi/tiktok/sparkAds/authorize/setting" \
  -H "x-api-key: $LINGTU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "creatorId": "2077242233106595840",
    "itemId": "7300000000000000000",
    "isAdPromotable": true,
    "authorizationDays": 30
  }'
```

Your media buyer can immediately plug the returned Spark Ads `authCode` into TikTok Ads Manager with a 3–10 km local radius around the store address—preserving all organic likes, comments, and the clickable store POI tag.

---

## Production Reliability Guardrails

1. **Timeout recovery without duplicates:** If `POST /openapi/creatorPost/create` or `POST /openapi/tiktok/comment/reply/create` times out, **never retry blindly**. Query `GET /openapi/creatorPost/pageList` or `GET /openapi/tiktok/comment/replyPageList` first to verify whether the write succeeded.
2. **Hash-deduplicate shared brand footage:** When pushing one seasonal campaign creative to 20 branch accounts, call `POST /openapi/file/presign` with the file SHA-256 hash—when `isNew` is `false`, reuse `fileId` immediately and skip the binary `PUT` and `/confirm` steps.
3. **Install the AI Agent Skill:** If you build automations with Claude Code, Cursor, or Codex, install the official contract skill:
   ```bash
   npx skills add ailingtu/lingtu-skills --skill lingtu-openapi-guide
   ```

---

## Official Links

- **Offline Store Foot Traffic Solution:** https://ailingtu.com/en/solutions/tiktok-local-business-foot-traffic
- **Offline Store POI Traffic Playbook:** https://ailingtu.com/en/guides/tiktok-offline-store-poi-traffic-playbook
- **Search TikTok Business Locations API:** https://ailingtu.com/en/openapi/publishing/tiktok-business-locations
- **Spark Ads Authorization Setting API:** https://ailingtu.com/en/openapi/spark-ads/authorize-setting
- **OpenAPI 3.1 Docs (54 Endpoints):** https://ailingtu.com/en/openapi
