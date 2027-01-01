# n8n TikTok Shop Automation Workflows (Official API via LINGTU AI)

Official, production-ready n8n workflow templates for multi-account **TikTok Shop** commerce video & **1–15 image photo carousel** scheduling, **AI copywriting & compliance guardrails (Google Sheets + OpenAI + Slack)**, **TikTok video comment auto-reply**, **Spark Ads authorization codes**, and **affiliate order & shop analytics pipelines** using **LINGTU AI OpenAPI 3.1 (v1.16.0 · 54 endpoints)** — zero browser scraping, zero device farms, and **0 publishing credits**.

> **Install the Official AI Coding Agent Skill (`skills.sh`)**: `npx skills add ailingtu/lingtu-skills --skill lingtu-openapi-guide` · [Skill Guide](https://ailingtu.com/en/openapi/skill) | [skills.sh](https://www.skills.sh/ailingtu/lingtu-skills/lingtu-openapi-guide)

**Português (Brasil):** Templates oficiais de automação n8n para **TikTok Shop Brasil** e **Europa (13 países incl. Portugal)** via OpenAPI 3.1 da LINGTU AI — agendamento em lote de vídeos com carrinho e carrosséis de 1–15 fotos no fuso `America/Sao_Paulo`, geração de legendas com IA + Google Sheets + Slack, resposta automática a comentários e pipeline de pedidos de afiliados com **0 créditos para publicar**.

## Included Templates (1-Click Import into n8n)

| Template | Use Case | Workflow File / Direct Import URL (`n8n → Import from URL`) |
| :--- | :--- | :--- |
| **1. AI-Powered Video & 1–15 Photo Publisher (Google Sheets + OpenAI + Slack)** | Scheduled `CampaignQueue` reader → OpenAI `gpt-4o-mini` structured localization & compliance scoring → JS guardrails → Auto-sync affiliate showcase → Dual-format router (1–15 photo carousel vs. hash-deduplicated MP4 video) → Async poll → Sheet writeback & Slack alerts | `workflows/ai-tiktok-shop-sheets-publisher-workflow.json` · https://ailingtu.com/templates/n8n/ai-tiktok-shop-sheets-publisher-workflow.json |
| **2. Commerce Video Bulk Scheduler** | Verify authorized creators → Lookup shop products → Presign & confirm binary upload → Schedule shoppable video → Poll final status | `workflows/tiktok-shop-bulk-video-workflow.json` · https://ailingtu.com/templates/n8n/tiktok-shop-bulk-video-workflow.json |
| **3. 1–15 Image Photo Carousel Scheduler** | Verify photo-enabled creator → Schedule multi-image TikTok Shop photo post with product anchor (no video pre-check wait) → Poll status | `workflows/tiktok-shop-photo-carousel-workflow.json` · https://ailingtu.com/templates/n8n/tiktok-shop-photo-carousel-workflow.json |
| **4. TikTok Comment Monitor & Auto-Reply** | Verify `TIKTOK_BUSINESS_ACCOUNT_API` creator → Poll latest comments → Filter unanswered buyer questions (`price`, `link`, `size`, `shipping`, `frete`, `cupom`) → Auto-reply & like | `workflows/tiktok-comment-auto-reply-workflow.json` · https://ailingtu.com/templates/n8n/tiktok-comment-auto-reply-workflow.json |
| **5. Affiliate Orders & Shop Analytics Pipeline** | List authorized shops → Extract creator-scoped affiliate orders (`nextPageToken`) → Pull daily shop performance → Normalize `commissionRate / 100` for Sheets / SQL / BI | `workflows/tiktok-shop-affiliate-data-pipeline-workflow.json` · https://ailingtu.com/templates/n8n/tiktok-shop-affiliate-data-pipeline-workflow.json |
| **6. Spark Ads Authorization Code Automation** | Verify creator → List published shop posts (`platformPostId`) → Generate Spark Ads `authCode` (`7/30/60/365` days) → Check `authCodeStatus` & UTC+0 expiry → Auto-extend active codes before expiry | `workflows/tiktok-spark-ads-auth-code-workflow.json` · https://ailingtu.com/templates/n8n/tiktok-spark-ads-auth-code-workflow.json |
| **7. Offline Store Multi-Location POI & Spark Ads Publisher** | Verify `TIKTOK_BUSINESS_ACCOUNT_API` branch account → Live POI lookup (`location/search`) → Check `privacyLevelOptions` → Schedule geo-tagged store photo/video (`locationInfo`) → Verify status & optional Spark Ads `authCode` | `workflows/tiktok-offline-store-poi-publishing-workflow.json` · https://ailingtu.com/templates/n8n/tiktok-offline-store-poi-publishing-workflow.json |

## Quickstart (3 Steps)

1. **Generate an API Key** at https://app.ailingtu.com/manage/api-keys (API access starts on Basic `US$10/mo · 20 req/min` up to Elite `US$306/mo · 100 req/min`; publishing consumes **0 compute credits**).
2. **Import into n8n**: Open **Workflows → Add workflow → Menu (...) → Import from URL** and paste any template URL above (or download the JSON from `workflows/`).
3. **Add Header Auth credential**:
   - Credential type: `Header Auth`
   - Header Name: `x-api-key`
   - Header Value: `<YOUR_LINGTU_API_KEY>` *(never commit keys to git or expose them client-side)*

## Verified OpenAPI v1.16.0 Endpoints Covered (54 Total Endpoints · 22 Global Markets)

- `GET /openapi/creatorAccount/pageList` & `GET /openapi/creatorAccount/authorizeStatus` — List authorized TikTok Shop & TikTok Business creator accounts and poll concurrent OAuth `state` tokens directly
- `POST /openapi/tiktokshop/creatorAccount/product/searchOpenCollaborationProducts` *(new in v1.16.0)* — Cursor-paginated open collaboration affiliate product search by category, commission rate range, sales price range, and title keywords
- `GET /openapi/tiktokshop/creatorAccount/product/listByShop` & `POST /openapi/tiktokshop/creatorAccount/product/addToShowcase` — Query shop products & sync creator showcases (1–20 SKUs by ID or product link)
- `POST /openapi/file/presign` → `PUT` → `POST /openapi/file/confirm` — Hash-deduplicated presigned media uploads
- `POST /openapi/creatorPost/create` & `GET /openapi/creatorPost/detail` — Schedule TikTok Shop commerce videos or 1–15 image photo posts (`MULTI_PHOTO_ONE_ANCHOR`) and poll final status
- `GET /openapi/tiktok/comment/pageList`, `POST /openapi/tiktok/comment/reply/create`, `POST /openapi/tiktok/comment/like` — Read, auto-reply, and moderate TikTok Business video comments
- `POST /openapi/tiktokshop/creatorAccount/affiliateOrders/search` & `GET /openapi/tiktokshop/analytics/getShopPerformance` — Build custom TikTok Shop affiliate & shop data pipelines
- `GET /openapi/tiktok/creatorAccount/location/search` & `GET /openapi/tiktok/creatorAccount/publishConfig` — Query live TikTok Business POI location tags (`locationInfo`) and `privacyLevelOptions` for multi-branch offline store publishing
- `POST /openapi/tiktok/sparkAds/authorize/setting`, `GET /openapi/tiktok/sparkAds/authorize/status` & `POST /openapi/tiktok/sparkAds/authorize/extend` — Automate Spark Ads authorization code generation, status checks, and proactive renewal

## Verified Engineering Guides (Contract-Tested Against OpenAPI v1.16.0)

- **English**: [TikTok Shop Affiliate Data Pipeline & Spark Ads Code Workflow (OpenAPI 3.1 + n8n)](docs/en-affiliate-spark-ads-pipeline.md)
- **English (Offline Stores & Local POI)**: [Automating Multi-Location TikTok POI Posts & Spark Ads for Offline Stores (OpenAPI v1.16.0 + n8n)](docs/en-offline-store-poi-spark-ads-automation.md)
- **Português (Brasil · Lojas Físicas e POI)**: [Como Automatizar Posts com Localização (POI) e Spark Ads para Lojas Físicas no TikTok (OpenAPI v1.16.0 + n8n)](docs/pt-br-lojas-fisicas-poi-spark-ads.md)
- **English (2027 US Photo Mode)**: [2027 US TikTok Shop Photo Mode Automation: 1–15 Image Shoppable Carousels (OpenAPI 3.1 + n8n)](docs/en-us-tiktok-shop-photo-mode-2027.md)
- **Português (Brasil · Taxa SFP + Modo Foto 2027)**: [Taxa de Serviço SFP no TikTok Shop Brasil + Modo Foto 2027 (1–15 Imagens, OpenAPI v1.15.0)](docs/pt-br-taxa-sfp-modo-foto-2027.md)
- **Português (Brasil)**: [Pipeline de Pedidos de Afiliados e Códigos Spark Ads no TikTok Shop Brasil (OpenAPI 3.1 + n8n)](docs/pt-br-affiliate-spark-ads-pipeline.md)

## Official Resources & Support

- **Free 2027 Photo Carousel Planner & OpenAPI JSON Generator (No Login)**: [English](https://ailingtu.com/en/tools/tiktok-photo-carousel-planner) | [Português (Brasil)](https://ailingtu.com/pt/tools/tiktok-photo-carousel-planner)
- **Free TikTok Shop Profit, SFP Fee & ROAS Calculator (US / BRL / UK)**: [English](https://ailingtu.com/en/tools/tiktok-shop-profit-calculator) | [Português (Brasil)](https://ailingtu.com/pt/tools/tiktok-shop-profit-calculator)
- **Offline Store & Local Business Foot Traffic Solution & Playbook**: [Solution](https://ailingtu.com/en/solutions/tiktok-local-business-foot-traffic) | [POI Traffic Playbook](https://ailingtu.com/en/guides/tiktok-offline-store-poi-traffic-playbook) | [Português (Brasil)](https://ailingtu.com/pt/solutions/tiktok-local-business-foot-traffic)
- **2027 Buyer Comparisons**: [Best TikTok Shop API & Automation Platforms (EN)](https://ailingtu.com/en/compare/best-tiktok-shop-api-automation-platforms) | [PT-BR](https://ailingtu.com/pt/compare/best-tiktok-shop-api-automation-platforms) · [Best Multi-Location TikTok Store Schedulers (EN)](https://ailingtu.com/en/compare/best-tiktok-multi-location-store-schedulers) | [PT-BR](https://ailingtu.com/pt/compare/best-tiktok-multi-location-store-schedulers)
- **2027 US Photo Mode Playbook & Photo vs. Video Decision Matrix**: [Strategy](https://ailingtu.com/en/guides/tiktok-shop-us-photo-mode-2027-strategy) | [Photo vs. Video](https://ailingtu.com/en/guides/tiktok-shop-photo-mode-vs-video-2027)
- **Verified OpenAPI v1.15.0 cURL Cheat Sheet (GitHub Gist)**: https://gist.github.com/JanineZheng/fe4ff77b829329a5d6b7576fab4ed7b4
- **n8n Automation Blueprint**: [English](https://ailingtu.com/en/guides/n8n-tiktok-shop-automation-blueprint) | [Português (Brasil)](https://ailingtu.com/pt/guides/n8n-tiktok-shop-automation-blueprint)
- **TikTok Comment API Guide**: [English](https://ailingtu.com/en/guides/tiktok-comment-api-read-and-auto-reply) | [Português (Brasil)](https://ailingtu.com/pt/guides/tiktok-comment-api-read-and-auto-reply)
- **Showcase & Product Anchor API Guide**: [English](https://ailingtu.com/en/guides/tiktok-shop-showcase-product-anchor-api) | [Português (Brasil)](https://ailingtu.com/pt/guides/tiktok-shop-showcase-product-anchor-api)
- **Affiliate Data Pipeline REST API Guide**: [English](https://ailingtu.com/en/guides/tiktok-shop-affiliate-data-pipeline-rest-api) | [Português (Brasil)](https://ailingtu.com/pt/guides/tiktok-shop-affiliate-data-pipeline-rest-api)
- **TikTok Shop Brazil 2026 Costs & Fees FAQ**: [Português (Brasil)](https://ailingtu.com/pt/guides/tiktok-shop-brazil-commission-and-pricing-faq) | [English](https://ailingtu.com/en/guides/tiktok-shop-brazil-commission-and-pricing-faq)
- **Trilingual OpenAPI 3.1 Docs**: [EN](https://ailingtu.com/en/openapi) | [PT-BR](https://ailingtu.com/pt/openapi) | [中文](https://ailingtu.com/openapi)
- **AI Coding Agent Skill (`SKILL.md`)**: https://ailingtu.com/SKILL.md
- **Official API Compliance & Trust Center**: https://ailingtu.com/en/trust
- **International Support (EN / PT-BR)**: janine@link2.cn | [WhatsApp](https://wa.me/8618373193854)

- **2027 US TikTok Shop Photo Mode Carousels Engineering Guide (Hashnode)**: [Automating 1–15 Image Carousels with OpenAPI 3.1 & n8n](https://lingtuai.hashnode.dev/automating-2027-us-tiktok-shop-photo-mode-carousels-at-scale-with-openapi-3-1-n8n)
- **Multi-Location Brick-and-Mortar TikTok POI Engineering Guide (Hashnode)**: [Automating Store POI Campaigns with OpenAPI 3.1](https://lingtuai.hashnode.dev/automating-multi-location-brick-and-mortar-tiktok-poi-campaigns-with-openapi-3-1)
- **TikTok Shop Brazil 2027 Fees & R$50 Pricing Cliff Guide**: [Português (Brasil)](https://ailingtu.com/pt/guides/tiktok-shop-brazil-2027-fees-and-pricing-trap) | [English](https://ailingtu.com/en/guides/tiktok-shop-brazil-2027-fees-and-pricing-trap) | [Free Profit Calculator](https://ailingtu.com/pt/tools/tiktok-shop-profit-calculator)

- **US & Brazil TikTok Shop API, 2027 Photo Mode & Multi-Account Matrix FAQ**: [English](https://ailingtu.com/en/guides/tiktok-shop-api-photo-matrix-faq) | [Português (Brasil)](https://ailingtu.com/pt/guides/tiktok-shop-api-photo-matrix-faq) | [中文](https://ailingtu.com/guides/tiktok-shop-api-photo-matrix-faq)
- **Open-Source Brazil 2027 Fee & SFP Calculator (TypeScript / n8n Code Node)**: [JanineZheng/tiktok-shop-brazil-fee-calculator](https://github.com/JanineZheng/tiktok-shop-brazil-fee-calculator) · [Hashnode Engineering Guide](https://lingtuai.hashnode.dev/calculating-tiktok-shop-brazil-2027-fees-sfp-caps-programmatically-before-publishing)
