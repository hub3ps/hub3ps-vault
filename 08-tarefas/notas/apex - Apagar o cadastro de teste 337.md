---
title: "Apagar o cadastro de teste 337"
status: feito
completedDate: 2026-12-13
cliente: apex
tags:
  - task
  - agentes-de-ia
  - gui
dateCreated: 2026-12-12T01:00:00.000-03:00
id: 20582a39-6985-4e9d-8535-822ba49a5a54
autor: claude
---
Cadastro da Amanda (a secretária), que sobrou da limpeza do número 47997887251. O SQL foi passado na sessão de 12/12/2026: rodar no console do serviço `db` (`psql -U postgres -d whatsapp_langchain`), conferir que a linha é a dela e só então dar COMMIT.

Feito em 13/12/2026: o Guilherme rodou no console do banco de produção; a linha era a 337 (Amanda marinho Rodrigues, origem whatsapp), DELETE 1 e COMMIT.
