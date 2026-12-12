---
title: "Passar o site novo de eventos.churrascodaelite.pt para o domínio principal (www)"
status: a-fazer
cliente: churrascodaelite
tags:
  - task
  - lp-e-site
dateCreated: 2026-12-12T12:00:00.000-03:00
autor: claude
---

Pedido do Guilherme em 12/12 ("deixa anotado, pra depois ajustarmos isso, e jogar pro domínio normal, principal"). Hoje o site único está em `eventos.churrascodaelite.pt` (projeto Vercel `churrascodaelite-eventos`), porque o `www` e a raiz `churrascodaelite.pt` são a loja Shopify do Lucas. Fonte do site: `agencia_marketing/clients/churrascodaelite/site/`.

Passos, na ordem:
1. **OK do Lucas**: mexer no `www` mexe na loja dele
2. **Loja para `loja.churrascodaelite.pt`**: subdomínio na Shopify (ou só o catálogo do `/loja` do site, com a compra na Shopify). Redirecionar as URLs de produto antigas
3. **DNS no dominios.pt**: `www` e a raiz para a Vercel, no projeto `churrascodaelite-eventos`, com o domínio adicionado pela CLI (`npx vercel@latest domains add`)
4. **No site**: `site.url` em `src/data/site.ts` e `site` em `astro.config.mjs` para `https://www.churrascodaelite.pt`; `loja` em `src/data/produtos.ts` para o endereço novo da loja; `config.indexar` para `true`
5. **`eventos.` redireciona para o `www`** (301, caminho a caminho), para os anúncios no ar não quebrarem. Depois, trocar o link dos anúncios para o `www` (anúncio novo, porque criativo não se edita)
6. **Bio**: link do Instagram para `www.churrascodaelite.pt/bio`, e o `bio.churrascodaelite.pt` redireciona para lá
7. **Busca**: Search Console e Bing com o mapa do site, e o link do site no perfil do Google
8. **Meta**: verificar o domínio na BM, se ainda não estiver, e conferir que o `Lead` segue chegando com o domínio novo

Ligada a [[churrascodaelite - Site institucional novo]].
