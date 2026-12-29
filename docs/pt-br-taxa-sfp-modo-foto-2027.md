# Taxa de Serviço SFP no TikTok Shop Brasil + Modo Foto 2027 (1–15 Imagens): Guia de Margem em BRL e Automação OpenAPI v1.15.0

> **Resumo técnico (2026–2027)**: Operações de TikTok Shop no Brasil frequentemente calculam apenas a comissão base da categoria e esquecem de empilhar a **Taxa de Serviço SFP (Shipping Fee Program)** junto com frete, comissão de afiliado e taxa de pagamento. Neste guia técnico mostramos como modelar sua margem líquida real em BRL, validar o ROAS de equilíbrio e automatizar **carrosséis de 1–15 fotos com carrinho amarelo (`MULTI_PHOTO_ONE_ANCHOR`)** usando a **OpenAPI 3.1 (`v1.15.0` · 53 endpoints)** da [LINGTU AI](https://ailingtu.com/pt) — consumindo **0 créditos de publicação** e sem fila de pré-verificação de vídeo.

---

## 1. Por que a Taxa de Serviço SFP altera completamente a margem no TikTok Shop Brasil

No TikTok Shop Brasil, a cobrança padrão da plataforma segue faixas por preço do item (**abaixo de R$ 50: 10% + R$ 4/item**; **a partir de R$ 50: 6% + R$ 6/item**). Lojas inscritas no **Shipping Fee Program (SFP)** pagam ainda **6% de taxa de serviço com teto de R$ 50 por item** (por exemplo, em um item de R$ 1.000, o SFP fica limitado a R$ 50 em vez de R$ 60). Na prática, o custo real por pedido em reais (BRL) segue esta fórmula:

```text
Lucro Líquido por Pedido =
  Preço de Venda
  - (CMV + Frete do Vendedor + Comissão da Plataforma + Taxa Fixa/Item + min(Preço * SFP%, R$ 50) + Comissão de Afiliado + Taxa de Pagamento + Custo de Anúncio/Amostra)

ROAS de Equilíbrio (Break-Even ROAS) =
  Preço de Venda / (Preço de Venda - Custos Totais Antes de Anúncios)
```

### Exemplo prático em BRL (SKU de R$ 89,90 com taxa fixa R$ 6 e SFP 6%)

| Componente do Pedido | Alíquota / Regra | Valor (BRL) |
| :--- | :--- | :--- |
| Preço de venda | ≥ R$ 50 | R$ 89,90 |
| Custo do produto (CMV) | Fixo | R$ 22,00 |
| Frete e logística do vendedor | Fixo *(evite duplicar)* | R$ 14,00 |
| Comissão base da plataforma | 6,0% | R$ 5,39 |
| **Taxa fixa da plataforma** | **R$ 6,00 / item** | **R$ 6,00** |
| **Taxa de Serviço SFP** | **6,0% (teto R$ 50/item)** | **R$ 5,39** |
| Comissão de afiliado | 12,0% | R$ 10,79 |
| Taxa de pagamento | 3,5% | R$ 3,15 |
| Custo de anúncios / amostras | Fixo | R$ 9,00 |
| **Lucro líquido por pedido** | **15,8% (margem apertada)** | **R$ 14,18** |

- **Simule seus números em segundos (100% grátis, sem login)**: [Calculadora de Taxas, Taxa SFP e Lucro TikTok Shop Brasil (BRL)](https://ailingtu.com/pt/tools/tiktok-shop-profit-calculator)
- **Entenda todos os 16 termos oficiais (incluindo Taxa SFP e Modo Foto 2027)**: [Glossário TikTok Shop Brasil (16 Termos)](https://ailingtu.com/pt/glossary#sfp-service-fee)
- **FAQ detalhado de tarifas e comissões no Brasil**: [Guia de Custos e Comissões TikTok Shop Brasil](https://ailingtu.com/pt/guides/tiktok-shop-brazil-commission-and-pricing-faq)

> **Dica de operação multi-conta**: quando a Taxa de Serviço SFP aperta a margem paga em Spark Ads, publicações orgânicas em matrizes de 20 a 200 contas — especialmente em **Modo Foto (1–15 imagens)** — operam com CPA de anúncio igual a zero, preservando integralmente sua margem de contribuição.

---

## 2. Por que o Modo Foto 2027 (1–15 Imagens) é o melhor formato para testar 20+ SKUs/semana

Com o avanço da distribuição orgânica de carrosséis compráveis no TikTok Shop nos EUA e no Brasil rumo a 2027, equipes de afiliados e marcas padronizaram **carrosséis verticais 3:4 de 5 a 8 slides** antes de investir estúdio ou créditos de geração de vídeo:

1. **Zero espera de pré-verificação de vídeo**: no contrato oficial `POST /openapi/creatorPost/create`, `mediaType: "PHOTO"` dispensa a fila de `preCheck` de vídeo.
2. **Título do carrinho validado (≤30 caracteres)**: mantenha `productLinks[0].title` em até 30 caracteres sem colchetes ou símbolos proibidos (`< > { } [ ] | \ ^ ~`).
3. **0 créditos de publicação**: na [LINGTU AI](https://ailingtu.com/pt/tools/post), agendar e publicar carrosséis de 1–15 fotos consome **0 créditos de computação** em todos os planos (do Grátis ao Elite).

Para montar o roteiro dos 5–8 slides e gerar o JSON pronto para colar na API sem login, use nossa nova ferramenta gratuita no navegador:
- **Planejador Grátis de Carrossel de Fotos 2027 & Gerador OpenAPI**: https://ailingtu.com/pt/tools/tiktok-photo-carousel-planner

---

## 3. Pipeline Completo em OpenAPI v1.15.0 (cURL Verificado contra o Contrato Oficial)

Todos os comandos abaixo foram validados automaticamente contra o contrato oficial **OpenAPI 3.1 `v1.15.0` (53 endpoints)** disponível em [ailingtu.com/pt/openapi](https://ailingtu.com/pt/openapi) e [SKILL.md](https://ailingtu.com/SKILL.md). Envie `x-api-key` **apenas no backend** (planos a partir do Basic US$ 10/mês · 20 req/min até Elite 100 req/min).

### Etapa 1 — Gerar link OAuth de criador no Brasil (`oauthRegion=br_local`)

```bash
curl -sS -G "https://api.ailingtu.com/openapi/tiktokshop/creatorAccount/authorizeUrl" \
  -H "x-api-key: $LINGTU_API_KEY" \
  --data-urlencode "oauthRegion=br_local"
```

*(Para contas TikTok Business usadas em Comentários e Spark Ads, a versão `v1.15.0` também oferece polling concorrente por `state` via `GET /openapi/creatorAccount/authorizeStatus`.)*

```bash
curl -sS -G "https://api.ailingtu.com/openapi/creatorAccount/authorizeStatus" \
  -H "x-api-key: $LINGTU_API_KEY" \
  --data-urlencode "state=example_business_oauth_state"
```

### Etapa 2 — Adicionar de 1 a 20 SKUs à Vitrine do Criador (`addToShowcase`)

Exige `creator.showcase.write` e `creator.video.write`. Sempre inspecione `data.errors` mesmo quando `code === 0`:

```bash
curl -sS -X POST "https://api.ailingtu.com/openapi/tiktokshop/creatorAccount/product/addToShowcase" \
  -H "x-api-key: $LINGTU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "creatorId": "2077242233106595840",
    "addType": "PRODUCT_ID",
    "productIds": [
      "1732280564607717841"
    ]
  }'
```

### Etapa 3 — Upload de 1–15 imagens com deduplicação por hash (`presign` + `confirm`)

> **Atenção ao contrato**: para slides de carrossel de fotos, use **sempre** `POST /openapi/file/presign` → `PUT` na `uploadUrl` (somente se `isNew === true`, **sem** header `x-api-key`) → `POST /openapi/file/confirm`. O endpoint `/openapi/tiktokshop/creatorAccount/photo/upload` serve exclusivamente para capa personalizada de vídeo.

```bash
# 3A. Solicitar URL pré-assinada
curl -sS -X POST "https://api.ailingtu.com/openapi/file/presign" \
  -H "x-api-key: $LINGTU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "fileName": "slide-01-capa-br.jpg",
    "contentType": "image/jpeg",
    "size": 215400,
    "hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
  }'
```

```bash
# 3B. Confirmar arquivo após PUT bem-sucedido (pule se isNew=false)
curl -sS -X POST "https://api.ailingtu.com/openapi/file/confirm" \
  -H "x-api-key: $LINGTU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "fileId": "591"
  }'
```

### Etapa 4 — Agendar Carrossel de Fotos no Horário de Pico de Brasília (`America/Sao_Paulo`)

> **Regra importante**: para publicações agendadas (`scheduledAt` + `scheduledTz`), **não** chame `/openapi/creatorPost/submit` — `submit` serve apenas para disparo imediato (`{ "postId": "..." }`).

```bash
curl -sS -X POST "https://api.ailingtu.com/openapi/creatorPost/create" \
  -H "x-api-key: $LINGTU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "businessId": "591",
    "businessType": "FILE",
    "creatorId": "2077242233106595840",
    "title": "Escova Secadora 3 em 1 — seca e modela em 5 min #TikTokShopBrasil #Achadinhos",
    "platform": "TIKTOK_SHOP",
    "mediaType": "PHOTO",
    "scheduledAt": 1798761600000,
    "scheduledTz": "America/Sao_Paulo",
    "oauthRegion": "br_local",
    "tiktokShopPhoto": {
      "postType": "MULTI_PHOTO_ONE_ANCHOR",
      "businessIds": ["591", "592", "593", "594", "595", "596", "597"],
      "isAiGenerated": false,
      "productLinks": [
        {
          "productId": "1732280564607717841",
          "title": "Escova Secadora 3 em 1",
          "source": "SHOWCASE"
        }
      ]
    }
  }'
```

---

## 4. Templates Gratuitos de n8n e Ferramentas Sem Login

- **Planejador Grátis de Carrossel de Fotos 2027 (PT-BR)**: https://ailingtu.com/pt/tools/tiktok-photo-carousel-planner
- **Calculadora de Lucro e Taxa SFP TikTok Shop Brasil (BRL)**: https://ailingtu.com/pt/tools/tiktok-shop-profit-calculator
- **6 Templates JSON MIT para n8n (GitHub)**: https://github.com/JanineZheng/n8n-tiktok-shop-workflows
- **Folha de Cola cURL OpenAPI v1.15.0 (GitHub Gist)**: https://gist.github.com/JanineZheng/fe4ff77b829329a5d6b7576fab4ed7b4
- **Documentação OpenAPI 3.1 em Português**: https://ailingtu.com/pt/openapi
- **Estratégia Completa Modo Foto 2027 (PT-BR)**: https://ailingtu.com/pt/guides/tiktok-shop-us-photo-mode-2027-strategy
