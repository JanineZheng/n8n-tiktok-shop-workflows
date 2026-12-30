# Como Automatizar Posts com Localização (POI) e Spark Ads para Lojas Físicas no TikTok (OpenAPI v1.16.0 + n8n)

No Brasil e em Portugal, restaurantes, cafeterias, salões de beleza, clínicas estéticas, redes de varejo e showrooms estão usando **vídeos curtos e carrosséis de fotos com tag de localização (POI)** no TikTok para levar clientes direto para a loja física — combinados com resposta rápida nos comentários e **Spark Ads segmentados por raio geográfico**.

Este guia técnico usa a **OpenAPI v1.16.0 oficial da LINGTU AI** (`https://api.ailingtu.com`) com **0 créditos de publicação** em todos os planos elegíveis (acesso OpenAPI a partir do plano Basic `US$ 10/mês · 20 req/min`; o plano Free não inclui OpenAPI).

> **Template n8n MIT pronto (Importação 1-Clique):** `https://ailingtu.com/templates/n8n/tiktok-offline-store-poi-publishing-workflow.json`  
> **Guia e Comparativo Oficial:** [Solução para Lojas Físicas e Negócios Locais](https://ailingtu.com/pt/solutions/tiktok-local-business-foot-traffic) · [Melhores Agendadores TikTok para Lojas Físicas (2027)](https://ailingtu.com/pt/compare/best-tiktok-multi-location-store-schedulers)

---

## Fluxo Oficial (`TIKTOK_BUSINESS_ACCOUNT_API`)

1. `GET /openapi/creatorAccount/pageList?authSource=TIKTOK_BUSINESS_ACCOUNT_API` — Valida contas empresariais autorizadas.
2. `GET /openapi/tiktok/creatorAccount/location/search` — Consulta até 20 tags POI ao vivo (sem cache). Envie sempre **`locationId` e `locationName` juntos** em `locationInfo`.
3. `GET /openapi/tiktok/creatorAccount/publishConfig` — Retorna `privacyLevelOptions` ao vivo. Em contas comerciais: **carrosséis de fotos exigem `privacyLevel`**, enquanto **vídeos não aceitam `privacyLevel`**.
4. `POST /openapi/file/presign` → `PUT` (somente se `isNew: true`) → `POST /openapi/file/confirm` — Upload com deduplicação SHA-256.
5. `POST /openapi/creatorPost/create` — Agendamento no fuso `America/Sao_Paulo` com `platform: "TIKTOK_BUSINESS"` e `locationInfo`. **Não chame `/openapi/creatorPost/submit` em posts agendados** (esse endpoint é apenas para publicação imediata de rascunhos).
6. `GET /openapi/creatorPost/detail` → `POST /openapi/tiktok/sparkAds/authorize/setting` — Gera `authCode` Spark Ads (`7`, `30`, `60` ou `365` dias; escopo `biz.spark.auth`) para impulsionamento local no TikTok Ads Manager.

---

## Regras de Produção

- **Timeout em escrita:** antes de reenviar `POST /openapi/creatorPost/create` ou `POST /openapi/tiktok/comment/reply/create`, consulte `GET /openapi/creatorPost/pageList` ou `GET /openapi/tiktok/comment/replyPageList` para evitar duplicidade.
- **Skill oficial para Agentes de IA:** `npx skills add ailingtu/lingtu-skills --skill lingtu-openapi-guide`
- **Ferramentas gratuitas sem login:**
  - [Calculadora de Taxas, Taxa Fixa (R$4/R$6), Teto SFP de R$50 e Lucro TikTok Shop Brasil](https://ailingtu.com/pt/tools/tiktok-shop-profit-calculator)
  - [Planejador de Carrossel de Fotos 2027 + JSON OpenAPI](https://ailingtu.com/pt/tools/tiktok-photo-carousel-planner)
  - [Documentação OpenAPI 3.1 em Português (54 endpoints)](https://ailingtu.com/pt/openapi)
