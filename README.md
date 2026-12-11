# n8n TikTok Shop Automation Workflows (Official API via LINGTU AI)

> **Official, production-ready n8n workflow templates** for multi-account TikTok Shop commerce video & 1–15 image photo carousel scheduling using **LINGTU AI OpenAPI 3.1 (`v1.13.0`)** — zero browser scraping, zero device farms, and **0 publishing credits**.
>
> **Português (Brasil)**: Templates oficiais de automação **n8n para TikTok Shop Brasil** via OpenAPI 3.1 da [LINGTU AI](https://ailingtu.com/pt/solutions/n8n-tiktok-shop-automation) — agendamento em lote de vídeos com carrinho e carrosséis de 1–15 fotos no fuso `America/Sao_Paulo`, sem senhas compartilhadas e com 0 créditos para publicar.

## Included Templates (1-Click Import into n8n)

| Template | Use Case | Direct Import URL (`n8n → Import from URL`) |
| :--- | :--- | :--- |
| **1. Commerce Video Bulk Scheduler** | Verify authorized creators → Lookup shop products → Presign & confirm binary upload → Schedule shoppable video → Poll final status | `https://ailingtu.com/templates/n8n/tiktok-shop-bulk-video-workflow.json` |
| **2. 1–15 Image Photo Carousel Scheduler** | Verify photo-enabled creator → Schedule multi-image TikTok Shop photo post with product anchor (no video pre-check wait) → Poll status | `https://ailingtu.com/templates/n8n/tiktok-shop-photo-carousel-workflow.json` |

## Quickstart (3 Steps)

1. **Get your API key**: Create a server-side `x-api-key` in [LINGTU AI Workspace](https://app.ailingtu.com/manage/api-keys) (API access starts on **Basic US$10/mo · 20 req/min**, scaling up to **Elite 100 req/min · 2,000 accounts**).
2. **Import into n8n**: Open n8n → **Workflows → Add workflow → Menu (`...`) → Import from URL** and paste either template URL above.
3. **Add Header Auth credential**:
   - Credential type: **Header Auth**
   - Header Name: `x-api-key`
   - Header Value: `<YOUR_LINGTU_API_KEY>` (never commit keys to git or expose them client-side)

## Verified OpenAPI v1.13.0 Endpoints Used

- `GET /openapi/creatorAccount/pageList` — List authorized TikTok Shop creator accounts
- `GET /openapi/tiktokshop/creatorAccount/product/listByShop` — Fetch active shop products
- `POST /openapi/file/presign` → `PUT` → `POST /openapi/file/confirm` — Upload media binaries cleanly
- `POST /openapi/creatorPost/create` — Create scheduled TikTok Shop video or 1–15 image photo posts
- `GET /openapi/creatorPost/detail` & `GET /openapi/creatorPost/pageList` — Poll publishing status & safely check before any timeout retry

## Official Resources & Support

- **Full n8n Blueprint**: [English](https://ailingtu.com/en/guides/n8n-tiktok-shop-automation-blueprint) | [Português (Brasil)](https://ailingtu.com/pt/guides/n8n-tiktok-shop-automation-blueprint)
- **Trilingual OpenAPI 3.1 Docs**: [EN](https://ailingtu.com/en/openapi) | [PT-BR](https://ailingtu.com/pt/openapi) | [中文](https://ailingtu.com/openapi)
- **AI Coding Agent Skill (`SKILL.md`)**: https://ailingtu.com/SKILL.md
- **Official API Compliance & Trust Center**: https://ailingtu.com/en/trust
- **International Support (EN / PT-BR)**: `janine@link2.cn` | [WhatsApp](https://wa.me/8618373193854)
