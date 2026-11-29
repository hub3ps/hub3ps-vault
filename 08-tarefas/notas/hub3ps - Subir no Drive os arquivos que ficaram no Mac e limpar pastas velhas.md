---
title: "Subir no Drive os arquivos que ficaram no Mac e limpar pastas velhas"
status: fazendo
cliente: hub3ps
tags:
  - task
  - sistema
  - gui
dateCreated: 2026-11-27T19:00:00.000-03:00
---
Etapa 5 do [[00-sistema/plano-fechamento-migracao|plano de fechamento da migração]], com o ok do Guilherme em cada grupo.

- `clients/dsmuaythai/Reposicionamento IG/` (4 prints, 8 MB)
- PDFs das propostas da Usivic e da Liliane, e o FAQ em xlsx da Apex
- Peças finais do JurIA e do Churrasco (escolher quais)
- Sobras do Downloads
- Lixeira: `fastapp-main`, `hub3ps-site` e as duas pastas ocultas de edição

## Inventário de 29/11/2026 (nada movido nem apagado)
Conferido contra o Drive pelo conector: nenhum vídeo abaixo tem cópia no Drive. O FAQ da Apex já está lá como planilha (`base_conhecimento_studio_apex`).

- **Não pode ir para a lixeira:** `~/Downloads/hub3ps-site` é a fonte do hub3ps.com (repo `hub3ps/hub3ps.com`). A branch `reposicionamento-ia` (`bad1868`) não está no GitHub, e `_old-site-backup/` e `dist/` são ignorados pelo Git. Antes de qualquer coisa: push da branch, com o ok do Guilherme, e mudar o clone para `~/Desktop/`
- **`fastapp-main`** (210 MB): projeto de curso (TopHawks, Protocolo Genesis), fora do Git, com `backend/.env` e estado local do LangGraph. Decidir se guarda as chaves antes da lixeira
- **`.edicao_IMG_1980`** (55 MB): restos da edição de um vídeo de 15/10 (legendas, áudio, prévias). A outra pasta oculta citada no plano não existe mais
- **Vídeos (cerca de 6 GB):** `Criativos captação 26-11` (3,1 GB: 5 mp4 editados e 5 originais), IMG_2065, IMG_3560, IMG_3625, IMG_3623, IMG_3533, IMG_1395, IMG_8949, IMG_2137, IMG_2138 e os dois legendados, `Miguel espancando Eloi`, `video3-tempo-que-sobra.mp4` e o `copy_0F1D...MOV` em duplicata. Pelo Chrome, em partes de 10 MB, seriam centenas de envios: o caminho é o Google Drive para desktop
- **Pequenos:** `Reposicionamento IG` (4 prints, 8 MB), propostas da Usivic (`clients/usivic/proposta-agente-ia.pdf`) e da Liliane (`proposta-automacao-gabinete.pdf`), `Proposta comercial - Festa do Dia do Advogado 2026.pdf`, `LogoVetor_B.pdf`, anotações do Gemini de 04/08, prints de novembro e `CRIATIVOS` (456 KB)
- **Instalador:** `Edits-457.0.0.32.106.dmg` (199 MB), com o volume ainda montado

## Feito em 29/11/2026 (pelo Chrome, conferido pelo tamanho no conector; vídeos também pelo SHA-256)
- **DS:** 4 prints em `13. DS Muay Thai Squad/Reposicionamento IG (09-10-2026)/` e o quadro de feriados (`WhatsApp Image 2026-11-23...`) na raiz da pasta
- **JurIA:** 4 prints do onboarding de 23/11, a proposta de patrocínio da Festa do Dia do Advogado (OAB Itajaí) e as anotações do Gemini de 04/08 em `Materiais de 2026 (LPs, planos e posts)/`
- **Hub3Ps:** `LogoVetor_B.pdf` e a imagem de 17/06 na raiz; os 5 mp4 editados em `0. Hub3Ps (cliente 0)/Criativos captação 26-11/`
- **Churrasco:** logo (`logo-hotmart-600.png`) na raiz da pasta do cliente
- **Propostas:** Usivic e Liliane em `2 CLIENTES INATIVOS/11. Usivic/` e `12. Liliane Fontenele/` (pastas novas)
- **Referência:** carrossel da Frenet (11 imagens) em `5. Referências de Criativos/Carrossel/Frenet (carrossel checkout)/`
- **Lixeira do Mac** (recuperável), só depois de conferido: tudo acima, o print duplicado de 09/10, a pasta `CRIATIVOS` e `clients/dsmuaythai/Reposicionamento IG/` do repo

## Falta (decisão do Guilherme)
- Push da branch `reposicionamento-ia` do `hub3ps-site` e mudar o clone para o Desktop
- Originais da captação (`Criativos captação 26-11/originais/`, 2,7 GB) e os vídeos brutos do iPhone: confirmar se estão no iCloud Fotos antes de qualquer lixeira
- `fastapp-main` (guardar as chaves do `.env`?), `.edicao_IMG_1980` (o vídeo saiu?), o instalador do Edits, o print do cadastro no Claude Duet (26/11), `takes-video3-previa.png` e `video3-tempo-que-sobra.mp4` (trabalho da sessão de roteiros)
- A proposta da Usivic segue também versionada no repo (`clients/usivic/`): tirar exige commit
