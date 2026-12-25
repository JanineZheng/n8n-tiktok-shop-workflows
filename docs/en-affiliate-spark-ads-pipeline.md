# How to Build a TikTok Shop Affiliate Data Pipeline & Spark Ads Code Workflow with OpenAPI 3.1 + n8n (2026)

If you manage 10 to 500+ TikTok Shop creator accounts across the US, Brazil, Europe, UK, or Southeast Asia, two operational loops break down almost immediately when done manually:

1. **Creator-level affiliate attribution**: exporting Seller Center CSVs every morning, manually converting `commissionRate` integers, and trying to join affiliate order `contentId` back to which video or 1–15 photo carousel drove GMV.
2. **Spark Ads authorization code lifecycle**: chasing creators on WhatsApp/Slack to flip the "Ad authorization" toggle on winning organic videos, copying 30-day auth codes into a spreadsheet, and missing expiration windows before TikTok Ads Manager pauses winning ad sets.

In this guide, we build an end-to-end **TikTok Shop Affiliate Data Pipeline + Spark Ads Authorization Workflow** using **LINGTU AI OpenAPI 3.1 (v1.14.0)** and **n8n**—with every `curl` request verified directly against the live OpenAPI 3.1 contract (`https://ailingtu.com/en/openapi`).

---

## Architecture Overview

```text
[Scheduled Trigger (n8n / Cron)]
   ├── 1. GET  /openapi/tiktokshop/listAuthorized                 → discover authorized shops (thirdShopId)
   ├── 2. GET  /openapi/creatorAccount/pageList                   → discover valid creators (creatorId)
   ├── 3. POST /openapi/tiktokshop/creatorAccount/affiliateOrders/search → pull creator affiliate orders (pageToken loop)
   ├── 4. GET  /openapi/tiktokshop/analytics/getShopPerformance   → daily shop GMV, orders & traffic (granularity=1D)
   ├── 5. GET  /openapi/tiktokshop/analytics/productPerformancePageList → top SKUs sorted by GMV
   ├── 6. GET  /openapi/creatorPost/pageList                      → map post records to platformPostId (itemId)
   └── 7. Winning video hits GMV threshold?
          ├── POST /openapi/tiktok/sparkAds/authorize/setting     → generate Spark Ads authCode (7/30/60/365 days)
          ├── GET  /openapi/tiktok/sparkAds/authorize/status      → inspect authCodeStatus (NOT_USED / IN_USE / EXPIRED)
          └── POST /openapi/tiktok/sparkAds/authorize/extend      → extend code before authCodeEndTime (UTC+0)
```

- **Auth**: Server-side `x-api-key: <YOUR_LINGTU_API_KEY>` header (never expose keys client-side; OpenAPI starts on Basic US$10/mo · 20 req/min up to Elite US$306/mo · 100 req/min, and publishing consumes **0 compute credits**).
- **1-Click Importable n8n Template**: `https://ailingtu.com/templates/n8n/tiktok-shop-affiliate-data-pipeline-workflow.json` (plus 4 more templates in [`JanineZheng/n8n-tiktok-shop-workflows`](https://github.com/JanineZheng/n8n-tiktok-shop-workflows)).

---

## Step 1: Discover Authorized Shops & Creator Accounts

Before pulling affiliate orders or shop analytics, enumerate your active `thirdShopId` values and valid `creatorId` values:

```bash
# 1a. List authorized TikTok Shops (extract thirdShopId)
curl -sS "https://api.ailingtu.com/openapi/tiktokshop/listAuthorized" \
  -H "x-api-key: YOUR_LINGTU_API_KEY"
```

```bash
# 1b. List valid authorized TikTok Shop creators (extract creatorId)
curl -sS -G "https://api.ailingtu.com/openapi/creatorAccount/pageList" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  --data-urlencode "pageSize=20" \
  --data-urlencode "pageNumber=1" \
  --data-urlencode "valid=true" \
  --data-urlencode "authSource=TIKTOK_SHOP_CREATOR"
```

> **Contract check**: Always use `creatorId` (not `creatorAccountId` or `accountId`). Save both `creatorId` and `thirdShopId` in your workflow state or warehouse config table.

---

## Step 2: Pull Creator-Scoped Affiliate Orders (Cursor Pagination)

Use `POST /openapi/tiktokshop/creatorAccount/affiliateOrders/search` to extract creator-scoped affiliate orders with inclusive `YYYY-MM-DD` date windows:

```bash
curl -sS -X POST "https://api.ailingtu.com/openapi/tiktokshop/creatorAccount/affiliateOrders/search" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "creatorId": "2077242233106595840",
    "startTime": "2026-12-01",
    "endTime": "2026-12-25",
    "pageSize": 100
  }'
```

### Three Data Normalization Traps to Handle in Your Warehouse

1. **Keep `startTime` and `endTime` unchanged during pagination**: Pass the returned `nextPageToken` as `pageToken` on subsequent requests until `nextPageToken` is empty. Changing the date window mid-cursor invalidates pagination.
2. **Normalize `commissionRate`**: TikTok Shop returns `commissionRate` in **hundredths of a percent** (`3000` means `30%`, `1550` means `15.5%`). Always divide by `100` before storing percentage floats in BigQuery, Snowflake, PostgreSQL, or Google Sheets.
3. **Preserve currency strings**: Monetary amounts arrive as localized strings alongside `currency` (`USD`, `BRL`, `GBP`, `EUR`, etc.)—parse with explicit decimal types rather than floating-point guesses.

---

## Step 3: Pull Daily Shop & SKU Performance Analytics

Join creator-level affiliate orders against shop-level GMV and SKU performance using `thirdShopId`:

```bash
# Daily shop GMV, orders & traffic (1D granularity)
curl -sS -G "https://api.ailingtu.com/openapi/tiktokshop/analytics/getShopPerformance" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  --data-urlencode "thirdShopId=7495123456789012345" \
  --data-urlencode "startDate=2026-12-01" \
  --data-urlencode "endDate=2026-12-25" \
  --data-urlencode "granularity=1D" \
  --data-urlencode "currency=USD"
```

```bash
# Top-performing SKUs ranked by GMV
curl -sS -G "https://api.ailingtu.com/openapi/tiktokshop/analytics/productPerformancePageList" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  --data-urlencode "thirdShopId=7495123456789012345" \
  --data-urlencode "startDate=2026-12-01" \
  --data-urlencode "endDate=2026-12-25" \
  --data-urlencode "pageSize=20" \
  --data-urlencode "sortField=gmv" \
  --data-urlencode "sortOrder=DESC" \
  --data-urlencode "currency=USD"
```

> **Tip for Brazil & EU sellers**: Pass `currency=LOCAL` when reporting in `BRL` or `EUR` directly to local operations teams, or `currency=USD` for consolidated multi-market BI dashboards. You can also benchmark SKU unit economics and SFP service fees with our [Free TikTok Shop Fees & Profit Calculator](https://ailingtu.com/en/tools/tiktok-shop-profit-calculator).

---

## Step 4: Map Winning Organic Posts to `itemId` (`platformPostId`)

To connect your affiliate order `contentId` back to published LINGTU tasks and locate the TikTok `itemId` needed for Spark Ads authorization, query `GET /openapi/creatorPost/pageList`:

```bash
curl -sS -G "https://api.ailingtu.com/openapi/creatorPost/pageList" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  --data-urlencode "pageSize=20" \
  --data-urlencode "pageNumber=1" \
  --data-urlencode "platform=TIKTOK_SHOP" \
  --data-urlencode "status=SUCCESS"
```

Look for `platformPostId` on each published record—that value is the `itemId` you pass to the Spark Ads endpoints below.

---

## Step 5: Automate Spark Ads Authorization Codes (`setting` → `status` → `extend`)

Once your data pipeline spots a creator post crossing your winning threshold (for example, `>= 5` affiliate orders or `>= $500` GMV in 48 hours), automatically enable Spark Ads authorization and sync the returned `authCode` into your media-buying queue:

```bash
# 5a. Enable Spark Ads authorization and generate an authCode (7, 30, 60, or 365 days)
curl -sS -X POST "https://api.ailingtu.com/openapi/tiktok/sparkAds/authorize/setting" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "creatorId": "2077242233106595840",
    "itemId": "7300000000000000000",
    "isAdPromotable": true,
    "authorizationDays": 60
  }'
```

```bash
# 5b. Check current Spark Ads authCodeStatus (NOT_USED / IN_USE / EXPIRED) and expiry (UTC+0)
curl -sS -G "https://api.ailingtu.com/openapi/tiktok/sparkAds/authorize/status" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  --data-urlencode "creatorId=2077242233106595840" \
  --data-urlencode "itemId=7300000000000000000"
```

```bash
# 5c. Proactively extend an active Spark Ads code before authCodeEndTime expires
curl -sS -X POST "https://api.ailingtu.com/openapi/tiktok/sparkAds/authorize/extend" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "creatorId": "2077242233106595840",
    "itemId": "7300000000000000000",
    "authorizationDays": 60
  }'
```

### Safe Production Guardrails

- **`authorizationDays` enum**: Only `7`, `30`, `60`, or `365` are valid integers (default `30` when omitted).
- **Check `authCodeStatus` before extending**: A daily n8n renewal cron can filter rows where `authCodeEndTime` (UTC+0 `YYYY-MM-DD HH:MM:SS`) is within 7 days and `authCodeStatus` is `IN_USE`, then call `/authorize/extend` and notify your ad buyer in Slack.
- **No undocumented idempotency assumptions**: Always verify both HTTP `2xx` and JSON `code === 0`. On network timeout during a write, inspect current state via `GET /openapi/tiktok/sparkAds/authorize/status` (or `GET /openapi/creatorPost/pageList` for publishing tasks) before retrying, and back off exponentially on HTTP `429`.

---

## Import the Ready-Made n8n Template (Zero Boilerplate)

You can import the official Affiliate Orders & Shop Analytics workflow directly into n8n (**Workflows → Add workflow → Menu (`...`) → Import from URL**):

```text
https://ailingtu.com/templates/n8n/tiktok-shop-affiliate-data-pipeline-workflow.json
```

All 5 official n8n templates (bulk video, 1–15 photo carousel, AI Sheets publisher, comment auto-reply, and affiliate data pipeline) are contract-tested against OpenAPI v1.14.0 and open-sourced under MIT at:

- **GitHub**: https://github.com/JanineZheng/n8n-tiktok-shop-workflows
- **Affiliate Data Pipeline Guide**: https://ailingtu.com/en/guides/tiktok-shop-affiliate-data-pipeline-rest-api
- **Spark Ads Automation Guide**: https://ailingtu.com/en/guides/tiktok-spark-ads-authorization-code-automation
- **Interactive OpenAPI 3.1 Docs (EN / PT-BR / ZH)**: https://ailingtu.com/en/openapi
- **AI Coding Agent Skill (`SKILL.md`)**: https://ailingtu.com/SKILL.md
