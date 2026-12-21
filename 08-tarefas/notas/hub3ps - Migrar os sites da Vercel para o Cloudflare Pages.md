---
title: "Migrar os sites da Vercel para o Cloudflare Pages"
status: a-fazer
cliente: hub3ps
due: 2027-01-15
tags:
  - task
  - sistema
dateCreated: 2026-12-21T00:00:00.000-03:00
---
Decisão do Guilherme em 21/12/2026: usar a Vercel no plano gratuito por enquanto e ir transferindo tudo para o Cloudflare nos próximos dias, para não pagar os US$ 20 por mês do Pro. Ele sabe que o gratuito (Hobby) é só para uso pessoal ou não comercial e que a Vercel pode tirar site do ar sem aviso, e aceitou o risco até a migração.

**Situação em 21/12:** o time `hub3psmarketing` ainda está no Pro, ciclo de 20/12 a 20/01/2027, com a fatura de US$ 20 de 21/12 em aberto. Quem cancela é o Guilherme: Settings, Billing, Cancel Pro. O prazo desta tarefa é antes da renovação.

**Consumo de 20/11 a 19/12:** 3,6 GB de tráfego (limite do gratuito 100 GB), 124 mil requisições (1 milhão), 3,7 GB de armazenamento de publicações (10 GB). O risco no gratuito é o armazenamento: média de uns 7 GB entre outubro e novembro, puxada pelo hub do JurIA. Acima de 10 GB pode bloquear publicação nova.

**No gratuito, a Vercel só publica commit assinado pelo dono da conta.** Commit com autor "Claude" (sessões e rotinas na nuvem) é barrado. Em 21/12 a rotina "Rotina 1 · Hub interno" passou a assinar como o Guilherme e a publicar o hub do DS pelo `create_deployment`, porque o projeto `dsmuaythai` não é ligado ao GitHub (o hub tinha ficado parado em 06/12). Falta confirmar na rodada de 23/12. A branch da Mobiletec segue com commits do Claude: a prévia dela só atualiza com commit do Guilherme.

**Antes de migrar, confirmar:** a regra de uso comercial do Cloudflare Pages gratuito; quais projetos usam função de servidor; quem controla o DNS de cada domínio.

**Ordem, um por vez, do menor risco para o maior:**

1. `hub3ps-previas`, `site-novo-juria`, `site-mobiletec`, `hus3ps_saas`, `circulo-oracao-automacao`, `circulo-de-oracao-diaria` (ver antes se ainda são usados)
2. Hubs: `juria` (juria.hub3ps.com) e `dsmuaythai` (dsmuaythai.hub3ps.com)
3. `bio-guimiguelmkt` (guimiguel.site)
4. Com anúncio no ar ou cliente, fora do horário de pico: `dsmuaythai-lps` (trial. e bio.), `churrasco-da-elite` (curso.), `churrascodaelite-eventos` (eventos.), `juria-lps` (www.juria.app.br)

**Em cada um:** publicar no Cloudflare em endereço provisório, comparar com o atual (páginas, redirecionamentos, cabeçalhos, formulário, Pixel e GTM), trocar o DNS, conferir no ar e só então desligar na Vercel. Manter o mesmo domínio, porque as conversões do DS filtram por ele. Atualizar os runbooks de publicação e a [[01-agencia/stack|stack]] no mesmo dia.
