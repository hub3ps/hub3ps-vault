---
title: "Ligar a cobrança com a conta da Apex, depois de rodar `scripts/testar_infinitepay.py`"
status: a-fazer
cliente: apex
tags:
  - task
  - agentes-de-ia
  - gui
dateCreated: 2026-11-18T00:00:00.000-03:00
id: 9f169d9a-d4ca-49fa-8081-d28441b8e04d
---

**Antes de ligar, conferir que a conta InfinitePay da Apex tem chave Pix cadastrada.** Sem chave, o link abre, mas o Pix falha na hora de gerar o QR Code ("Algo deu errado" ou "Não foi possível gerar o QR Code Pix"). Descoberto em 2026-12-01 no teste do Matheus, com a conta de teste do Guilherme.

**Pix abaixo de R$ 1,00 não gera QR Code** (confirmado em 2026-12-01: R$ 0,96 falha, R$ 1,00 funciona). Por isso o valor de teste fica em `INFINITEPAY_VALOR_TESTE_CENTAVOS=200` (cartão R$ 2,00, Pix R$ 1,91). Os preços reais não são afetados.
