# Como Montar um Pipeline de Pedidos de Afiliados e Códigos Spark Ads no TikTok Shop Brasil com OpenAPI 3.1 + n8n (2026)

Para operações brasileiras de **TikTok Shop**, agências MCN/TSP e times de afiliados que escalam de 10 a 500+ contas de criadores no Brasil (BRL) e na Europa (Portugal, Espanha, Alemanha, França, Itália e Reino Unido), dois gargalos operacionais consomem horas todos os dias:

1. **Atribuição real de pedidos de afiliados em BRL**: exportar planilhas manuais do Seller Center, dividir manualmente o inteiro `commissionRate` e cruzar qual vídeo ou carrossel de 1–15 fotos (`contentId`) gerou GMV e lucro líquido depois de descontar taxas da plataforma e serviço SFP.
2. **Gestão de códigos Spark Ads (`authCode`)**: cobrar criadores no WhatsApp para ativar a autorização de anúncio em vídeos orgânicos vencedores, copiar códigos de 30 dias em planilhas e descobrir tarde demais que o código expirou no TikTok Ads Manager.

Neste guia prático em português, montamos um **pipeline completo de dados de afiliados + automação de códigos Spark Ads** usando **LINGTU AI OpenAPI 3.1 (v1.14.0)** e **n8n** — com todos os 9 exemplos `curl` validados programaticamente contra o contrato oficial OpenAPI (`https://ailingtu.com/pt/openapi`).

---

## Arquitetura do Fluxo (OpenAPI 3.1 + n8n)

```text
[Cron / Schedule Trigger no n8n]
   ├── 1. GET  /openapi/tiktokshop/listAuthorized                       → listar lojas autorizadas (thirdShopId)
   ├── 2. GET  /openapi/creatorAccount/pageList                         → listar criadores válidos (creatorId)
   ├── 3. POST /openapi/tiktokshop/creatorAccount/affiliateOrders/search → extrair pedidos de afiliados (loop pageToken)
   ├── 4. GET  /openapi/tiktokshop/analytics/getShopPerformance         → GMV diário e tráfego em BRL (currency=LOCAL)
   ├── 5. GET  /openapi/tiktokshop/analytics/productPerformancePageList → ranking de SKUs por GMV
   ├── 6. GET  /openapi/creatorPost/pageList                            → mapear publicações para platformPostId (itemId)
   └── 7. Vídeo vencedor atingiu meta de pedidos/GMV?
          ├── POST /openapi/tiktok/sparkAds/authorize/setting           → gerar authCode Spark Ads (7/30/60/365 dias)
          ├── GET  /openapi/tiktok/sparkAds/authorize/status            → auditar authCodeStatus (NOT_USED/IN_USE/EXPIRED)
          └── POST /openapi/tiktok/sparkAds/authorize/extend            → renovar antes de authCodeEndTime (UTC+0)
```

- **Autenticação**: cabeçalho `x-api-key: <SUA_CHAVE_API>` apenas no servidor/n8n (nunca exponha no frontend). A OpenAPI 3.1 começa no plano Basic (US$ 10/mês · 20 req/min) até Elite (US$ 306/mês · 100 req/min), com **0 créditos consumidos** para publicação.
- **Template n8n gratuito (importação em 1 clique)**: `https://ailingtu.com/templates/n8n/tiktok-shop-affiliate-data-pipeline-workflow.json` (mais 4 templates prontos no repositório MIT [`JanineZheng/n8n-tiktok-shop-workflows`](https://github.com/JanineZheng/n8n-tiktok-shop-workflows)).

---

## Passo 1: Descobrir Lojas (`thirdShopId`) e Criadores (`creatorId`) Autorizados

Antes de puxar pedidos ou métricas diárias, liste suas lojas autorizadas e confirme os criadores válidos (`valid=true`):

```bash
# 1a. Listar lojas TikTok Shop autorizadas (obter thirdShopId)
curl -sS "https://api.ailingtu.com/openapi/tiktokshop/listAuthorized" \
  -H "x-api-key: YOUR_LINGTU_API_KEY"
```

```bash
# 1b. Listar contas de criadores TikTok Shop válidas (obter creatorId)
curl -sS -G "https://api.ailingtu.com/openapi/creatorAccount/pageList" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  --data-urlencode "pageSize=20" \
  --data-urlencode "pageNumber=1" \
  --data-urlencode "valid=true" \
  --data-urlencode "authSource=TIKTOK_SHOP_CREATOR"
```

> **Checagem de contrato**: o identificador oficial de criador em toda a OpenAPI v1.14.0 é `creatorId` (nunca `creatorAccountId` ou `accountId`).

---

## Passo 2: Extrair Pedidos de Afiliados por Criador (Paginação por Cursor)

Use `POST /openapi/tiktokshop/creatorAccount/affiliateOrders/search` com janela de datas inclusiva no formato `YYYY-MM-DD`:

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

### 3 Cuidados Essenciais de Normalização no Banco / BI

1. **Não altere `startTime` nem `endTime` durante a paginação**: passe o `nextPageToken` retornado como `pageToken` na próxima chamada até `nextPageToken` vir vazio.
2. **Divida `commissionRate` por `100`**: a API retorna a taxa em centésimos de ponto percentual (`3000` = `30%`, `1250` = `12,5%`).
3. **Respeite valores monetários + `currency`**: os valores chegam como strings localizadas acompanhadas de `currency` (`BRL`, `USD`, `EUR`, `GBP`). Para simular margem líquida, taxas, serviço SFP e ROAS de equilíbrio em reais, use gratuitamente nossa [Calculadora de Taxas, Tarifas e Lucro TikTok Shop Brasil (2026)](https://ailingtu.com/pt/tools/tiktok-shop-profit-calculator).

---

## Passo 3: Puxar Desempenho Diário da Loja e Ranking de SKUs em BRL (`currency=LOCAL`)

Combine os pedidos de afiliados com o desempenho diário da loja e dos produtos usando `thirdShopId` e `currency=LOCAL` (retorna diretamente em **BRL** para lojas no Brasil ou **EUR** para Europa):

```bash
# GMV diário, pedidos e tráfego da loja (granularity=1D, moeda local BRL)
curl -sS -G "https://api.ailingtu.com/openapi/tiktokshop/analytics/getShopPerformance" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  --data-urlencode "thirdShopId=7495123456789012345" \
  --data-urlencode "startDate=2026-12-01" \
  --data-urlencode "endDate=2026-12-25" \
  --data-urlencode "granularity=1D" \
  --data-urlencode "currency=LOCAL"
```

```bash
# Produtos com maior GMV no período
curl -sS -G "https://api.ailingtu.com/openapi/tiktokshop/analytics/productPerformancePageList" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  --data-urlencode "thirdShopId=7495123456789012345" \
  --data-urlencode "startDate=2026-12-01" \
  --data-urlencode "endDate=2026-12-25" \
  --data-urlencode "pageSize=20" \
  --data-urlencode "sortField=gmv" \
  --data-urlencode "sortOrder=DESC" \
  --data-urlencode "currency=LOCAL"
```

---

## Passo 4: Obter o `itemId` (`platformPostId`) dos Vídeos Publicados

Para cruzar o `contentId` dos pedidos de afiliados com o registro publicado na LINGTU e obter o `itemId` do TikTok exigido pelos endpoints de Spark Ads, consulte `GET /openapi/creatorPost/pageList`:

```bash
curl -sS -G "https://api.ailingtu.com/openapi/creatorPost/pageList" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  --data-urlencode "pageSize=20" \
  --data-urlencode "pageNumber=1" \
  --data-urlencode "platform=TIKTOK_SHOP" \
  --data-urlencode "status=SUCCESS"
```

O campo `platformPostId` de cada registro com status `SUCCESS` corresponde ao `itemId` utilizado no passo seguinte.

---

## Passo 5: Automatizar Códigos Spark Ads (`setting` → `status` → `extend`)

Quando um vídeo orgânico cruzar a sua regra de vencedor (por exemplo, `>= 5` pedidos ou `>= R$ 2.500` de GMV em 48h), dispare a autorização Spark Ads automaticamente e envie o `authCode` para o time de tráfego pago:

```bash
# 5a. Ativar Spark Ads e gerar authCode (7, 30, 60 ou 365 dias)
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
# 5b. Consultar status atual (NOT_USED / IN_USE / EXPIRED) e validade UTC+0
curl -sS -G "https://api.ailingtu.com/openapi/tiktok/sparkAds/authorize/status" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  --data-urlencode "creatorId=2077242233106595840" \
  --data-urlencode "itemId=7300000000000000000"
```

```bash
# 5c. Estender um código ativo antes da expiração (authCodeEndTime)
curl -sS -X POST "https://api.ailingtu.com/openapi/tiktok/sparkAds/authorize/extend" \
  -H "x-api-key: YOUR_LINGTU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "creatorId": "2077242233106595840",
    "itemId": "7300000000000000000",
    "authorizationDays": 60
  }'
```

### Regras de Segurança em Produção

- **Valores válidos para `authorizationDays`**: apenas os inteiros `7`, `30`, `60` ou `365` (padrão `30` quando omitido).
- **Renovação proativa**: rode um cron diário no n8n verificando `authCodeEndTime` (`YYYY-MM-DD HH:MM:SS` em UTC+0) e `authCodeStatus === "IN_USE"` para estender automaticamente qualquer criativo escalado antes que falte menos de 7 dias para vencer.
- **Segurança em timeout (sem assumir idempotência não documentada)**: valide sempre HTTP `2xx` + JSON `code === 0`. Em caso de timeout de rede em escrita, consulte primeiro o estado atual via `GET /openapi/tiktok/sparkAds/authorize/status` antes de reenviar e aplique backoff exponencial em HTTP `429`.

---

## Importe o Template n8n Oficial em 1 Clique

No seu n8n, abra **Workflows → Add workflow → Menu (`...`) → Import from URL** e cole:

```text
https://ailingtu.com/templates/n8n/tiktok-shop-affiliate-data-pipeline-workflow.json
```

### Recursos Oficiais em Português (Brasil)

- **Guia completo de Pipeline de Afiliados (PT-BR)**: https://ailingtu.com/pt/guides/tiktok-shop-affiliate-data-pipeline-rest-api
- **Guia de Automação de Códigos Spark Ads (PT-BR)**: https://ailingtu.com/pt/guides/tiktok-spark-ads-authorization-code-automation
- **Calculadora Gratuita de Taxas, Tarifas e Lucro TikTok Shop Brasil (BRL)**: https://ailingtu.com/pt/tools/tiktok-shop-profit-calculator
- **Documentação OpenAPI 3.1 Completa (52 Endpoints REST)**: https://ailingtu.com/pt/openapi
- **Repositório MIT com 5 Templates n8n Prontos**: https://github.com/JanineZheng/n8n-tiktok-shop-workflows
- **Arquivo `SKILL.md` para Agentes de IA**: https://ailingtu.com/SKILL.md
