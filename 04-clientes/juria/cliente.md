---
tipo: cliente
slug: juria
nome: JurIA
empresa: Mobiletec Sistemas Ltda
status: ativo
servicos: [trafego-pago, tracking, lp-e-site, criativos-e-audiovisual, social, email-marketing]
inicio: 2026-04-22
contrato: TODO
vigencia: TODO (avaliação de 2026-04-22 a 2026-07-22, sem registro de renovação)
valor-mensal: TODO
meta: "CAC até R$ 500 no plano de entrada e 75 a 90 trials por trimestre (briefing, 11/05/2026)"
contatos: Saulo (time técnico da Mobiletec), Isadora (comercial e revisão de conteúdo, TODO confirmar papel)
drive: https://drive.google.com/drive/folders/1mbqBO3Ti1WEwhq6iFC_zDNSNNMyfiz5i
painel: https://juria.hub3ps.com
repositorios: [hub3ps/agencia_marketing, hub3ps/juria-lps]
proxima-reuniao: TODO
atualizado: 2026-11-27
autor: claude
---
# JurIA

> **Estado atual:** uma campanha Meta no ar (API, 27/11/2026), a de Lead (`juria-leads-9estados-1310`), otimizando pelo `Lead`, que é a criação do escritório. A de vídeos (`2810`) foi pausada em 23/11. O gargalo é a ativação: só 19% dos escritórios importam processos e não houve nenhuma assinatura até 29/10. O site novo em Astro está no ar em `www.juria.app.br` desde 12/11, no lugar das LPs antigas. As três frentes combinadas em 06/11 miram mais escritórios importando processos e leads melhores.

Mesma empresa do cliente [[04-clientes/mobiletec/cliente|Mobiletec]], que tem pasta própria. Decisão do Guilherme em 04/11/2026.

## Quem é
- **Negócio:** a Mobiletec é uma software house de Itajaí/SC fundada em 1999. O JurIA é um produto dela: uma plataforma jurídica com IA (gestão de processos, prazos, financeiro, NFS-e, jurimetria) e com a Jú, uma secretária no WhatsApp.
- **Público:** sócios e gestores de escritórios com 2 a 15 advogados. O trial atrai também advogados solo.
- **Região:** os anúncios rodam em 9 estados: BA, DF, GO, MG, PR, RJ, RS, SC e SP (API, 04/11/2026).
- **Idioma:** português do Brasil.
- **Oferta:** trial de 7 dias sem cartão. Planos Solo R$ 69, Plus R$ 159, Max R$ 499 e Ilimitado sob consulta (desde 29/09/2026, com o Ilimitado alterado em 15/10). A fonte da verdade é `clients/juria/comercial/planos-e-creditos.md` no repo, nunca a LP.

## Escopo
Contrato assinado em 22/04/2026, com período de avaliação até 22/07/2026 (briefing consolidado, 15/05/2026). TODO: confirmar a vigência atual.

- [[trafego-pago]]: só Meta Ads. A campanha de Search do Google aparece no plano do mês 1, mas a situação atual dela está como TODO
- [[tracking]]: GTM, Pixel, CAPI, GA4, consentimento e o painel do funil
- [[lp-e-site]]: as LPs públicas em `juria.app.br` e o site novo em Astro
- [[criativos-e-audiovisual]]: anúncios estáticos, vídeos em Remotion, a influencer virtual Helena e os impressos do evento da OAB
- [[social]]: posts orgânicos do Instagram `@juria.app`
- [[email-marketing]]: a sequência do trial de 7 dias, enviada pela Isadora

**Metas combinadas com a Mobiletec** (briefing, 11/05/2026): CAC máximo de R$ 500 no plano de entrada e 75 a 90 trials por trimestre. Já o CPL de R$ 100 é projeção nossa, não foi acordado.

## Exceções ao padrão

| Serviço | Exceção | Motivo | Desde |
|---|---|---|---|
| tráfego pago | A métrica principal é o escritório que importou processos (R$ 378 por escritório na Meta), não o CPL | Um trial que não usa o sistema não vira assinatura | 30/10/2026 |
| tráfego pago | Concorrentes (Astrea, ADVBOX, Projuris, Tikal Tech) nunca aparecem em anúncio | Regra do briefing | 15/05/2026 |
| tráfego pago | Copy fala da rotina do escritório, não do software | Correção do Guilherme | 14/09/2026 |
| tráfego pago | Uma mudança por etapa do funil, sempre com hipótese, métrica e data de avaliação, registrada no hub | Antes, várias mudanças na mesma semana impediam ler o efeito de cada uma | 29/10/2026 |
| tráfego pago | Relatório e leitura do gestor escritos para leigo | Quem lê é a Mobiletec, não um gestor de tráfego | 14/09/2026 |
| LP e site | Dois repositórios: o site público vem do `juria-lps`, que só recebe o build do site em Astro (`npm run publicar`), e o push no `agencia_marketing` publica o hub e a prévia | O projeto da Vercel precisa poder ser transferido (Guilherme, 12/11) | 08/2026 |
| LP e site | O Solo não tem todas as funções. "Todas as funcionalidades" só vale do Plus em diante | A LP já errou isso em cinco lugares | 29/09/2026 |
| criativos | Vídeo é feito em Remotion, nunca com IA de vídeo | Texto exato e nenhum custo por render | 31/08/2026 |
| tracking | O `ClickTrial` saiu, e a intenção é medida pelo `ViewRegister` | O redirecionamento cortava o evento antes de chegar à Meta | 23/09/2026 |
| tracking | O Consent Mode vai no `<head>`, antes do GTM | Na ordem invertida, as tags disparavam para quem recusou | 08/2026 |

## Marcos do projeto
Consolidado em 06/11/2026 a partir do log, do `brief.md`, das fichas de campanha, dos commits do `agencia_marketing` e das memórias. TODO é o que não está registrado em lugar nenhum.

| Data | Marco | Fonte |
|---|---|---|
| TODO | Envio do briefing à Mobiletec | não registrado |
| TODO | Kickoff ou primeira reunião com a Mobiletec | não registrado |
| 22/04/2026 | Contrato assinado, com período de avaliação até 22/07/2026 | `brief.md` |
| 11/05/2026 | Mobiletec devolve o briefing preenchido (v6) | `brief.md` |
| 15/05/2026 | Briefing consolidado pela Hub3Ps | `brief.md` |
| 24/05/2026 | Início do repositório do projeto | commits |
| 27/05/2026 | Primeiras LPs para aprovação | commits |
| 02/06/2026 | GTM instalado nas LPs | commits |
| 24/06/2026 | Verificação do tracking | commits |
| 26/06/2026 | Data no nome da primeira campanha (`sul-2606`). TODO: por que ela só foi ao ar em 14/08 | ficha da campanha |
| 09/07/2026 | Payload da CAPI entregue ao desenvolvedor | commits |
| 14/07/2026 | Botões das LPs apontando para o portal | commits |
| 20/07/2026 | Apresentação institucional para a OAB Itajaí | commits |
| 22/07/2026 | Fim do período de avaliação. TODO: renovação e vigência atual | `brief.md` |
| 28 e 29/07/2026 | Caminho da venda validado no Pixel | painel do funil |
| 12/08/2026 | LP e flyer da oferta da OAB Brusque | log |
| 14/08/2026 | Primeiras campanhas no ar: nicho no Sul, trabalhista e previdenciário | log |
| 16/08/2026 | Espelho automático de CAPI ligado pela Meta (não era a CAPI real) | memória |
| 31/08/2026 | Campanha institucional Brasil, com o primeiro vídeo da conta | log |
| 14/09/2026 | Campanha institucional em 9 estados | log |
| 17/09/2026 | Reunião com a Mobiletec sobre o ciclo de 27/08 a 15/09 | [[2026-09-17-mobiletec]] |
| 18/09/2026 | CAPI real no ar | memória |
| 22/09/2026 | Espelho de CAPI desligado | memória |
| 29/09/2026 | Planos novos, teste de 7 dias e início do site em Astro | log |
| 30/09/2026 | Campanhas antigas desligadas | log |
| 01/10/2026 | Campanha de chegada no cadastro no ar | log |
| 06/10/2026 | Começa o registro de cada pessoa no funil de cadastro | painel do funil |
| 13/10/2026 | Campanha da conta criada no ar | log |
| 14/10/2026 | Site novo publicado em `site.juria.hub3ps.com`, com `noindex` | log |
| 19/10/2026 | Campanha de chegada no cadastro encerrada | registro do hub |
| 22 e 23/10/2026 | Mobiletec revisa o site novo | log |
| 26/10/2026 | Revisão da Isadora nos posts e criativos | log |
| 28/10/2026 | Campanha de vídeos no ar | log |
| 29/10/2026 | Leitura do funil e propostas no hub | log |
| 30/10/2026 | Hub novo no ar | log |
| 02/11/2026 | Conjunto do vídeo com música pausado | `CLAUDE.md` |
| 05/11/2026 | Hub atualizado com as exportações de 04/11 | log |
| 06/11/2026 | Hub revisado para a reunião com a Mobiletec | log |
| 06/11/2026 | Reunião com a Mobiletec: informativos de segurança no cadastro, site novo em produção e pessoa para gravar conteúdo | [[2026-11-06-mobiletec]] |
| 09/11/2026 | Informativos de segurança no ar no cadastro, em teste até 23/11 | [[2026-11-09-whatsapp-saulo-seguranca]] |
| 12/11/2026 | Site novo em Astro no ar em `www.juria.app.br`, no lugar das LPs antigas | log |
| 23/11/2026 | Campanha de vídeos (`2810`) pausada; só a de Lead segue no ar | Meta (API) |

## Depende do cliente
Pedidos abertos com a Mobiletec, conforme o registro do hub (`clients/juria/hub/mudancas.json`, de 29 e 30/10/2026):

- [ ] Exportar, por cadastro, a OAB, a seccional, o nome informado e se a busca encontrou o advogado
- [ ] Separar por motivo o erro na tela de dados do escritório
- [ ] Informar se existe um endereço que abre direto a importação pela OAB e se esse e-mail pode sair pelo mesmo envio das réguas
- [ ] Informar o que acontece quando a importação passa de 50 processos no teste
- [ ] Implementar o `trial_to_paid` no servidor (README do cliente, sem data)
- [ ] Datas do envio do briefing e do kickoff, e a vigência do contrato depois de 22/07 (para os marcos do projeto)
- [ ] Responder Q8, Q9, Q27 e Q28 do briefing: beta testers, lista de espera, quem ativa os trials e o destino final do lead (abertas desde 15/05/2026)

## Acessos
Nunca guarde senha aqui. O token fica em `credenciais.local.md`, na raiz do `agencia_marketing`, fora do git.

- **Meta:** conta de anúncios `1465935581974017` e Pixel `1009120801605718`. O MCP oficial da Meta está liberado
- **Google Ads:** lido pelo Windsor.ai
- **GTM:** `GTM-WHQGLTXC`
- **Domínios:** `www.juria.app.br` (site, desde 12/11), `portal.juria.app.br` (o app, com cadastro e login), `juria.hub3ps.com` (hub), `funil.juria.hub3ps.com` (painel do funil), `site.juria.hub3ps.com` (prévia do site novo)
- **Vercel** (time hub3psmarketing): `juria` (hub), `juria-lps` (produção) e `site-novo-juria` (prévia do site, publicada da branch `feat/site-astro`)

## Onde está cada documento
Desde 27/11/2026 todo texto do JurIA fica aqui no vault; o repo `agencia_marketing` guarda só código e o que um script lê. Cada arquivo migrado deixou no repo um ponteiro de 2 linhas.

| Preciso de | Está em |
|---|---|
| Briefing, persona, dores e objeções | [[04-clientes/juria/brief]] (o original `.docx` está no repo, em `clients/juria/source/`) |
| Identidade visual e verbal | [[04-clientes/juria/marca]] |
| Site em Astro: estado, estrutura e brief | [[04-clientes/juria/site/estado]], [[04-clientes/juria/site/estrutura-home]], [[04-clientes/juria/site/estrutura-site]], [[04-clientes/juria/site/brief-migracao]] |
| Fichas de campanha | `campanhas/` aqui no vault, uma por campanha (`juria-leads-<geo>-<DDMM>`) |
| Copy dos anúncios | `copies/<campanha>/` aqui no vault |
| Diretrizes de copy e prompts de criativo | [[04-clientes/juria/criativos/diretrizes-copy-meta-ads]] e `criativos/` |
| Legendas e roteiros do Instagram | `instagram/` aqui no vault (as peças em HTML ficam no repo, em `clients/juria/creatives/instagram/`) |
| Persona e roteiros da Helena | `helena/` aqui no vault |
| Estratégia da régua de e-mails | [[04-clientes/juria/email/estrategia-trial-7-dias]] |
| Abordagens no WhatsApp para os leads do teste | [[04-clientes/juria/whatsapp/abordagens-onboarding]] (cópia publicada em `juria.hub3ps.com/atendimento/whatsapp`) |
| Definições do funil | [[04-clientes/juria/funil/definicoes]] |
| Relatórios, análises e revisões | `relatorios/`, `analises/` e `fontes/` aqui no vault |
| Reuniões | `reunioes/` aqui no vault |
| Histórico morto (plano do site, rascunhos das páginas, tracking antigo, pendências das LPs antigas) | `_arquivo/juria/` no vault |
| Preço, plano e funções | repo, `clients/juria/comercial/planos-e-creditos.md` e `funcionalidades.md`. Ficam lá porque os scripts do site leem |
| Resumo da régua de e-mails | repo, `clients/juria/email/funil-trial-7-dias-resumo.md`. O gerador do PDF lê |
| Arquitetura, deploy e CTAs | repo, `clients/juria/README.md` |
| Painel do funil | repo, `clients/juria/funil/` (gerado por `ferramentas/gerar-funil.py`) |
| Registro de otimizações e propostas | repo, `clients/juria/hub/mudancas.json` (aparece no hub) |
| Código do site | repo, `juria-site-astro/` |
| Runbooks | `03-processos/` aqui no vault; `docs/processos/atualizar-hub-juria.md` segue no repo porque a rotina da nuvem lê |

## Links
- Tarefas: [[04-clientes/juria/tarefas.base|quadro de tarefas]]
- Log: [[04-clientes/juria/log|log]]
- Reuniões: `reunioes/`
- Campanhas: `campanhas/`
- Fontes: `fontes/`
- Drive: [9. Mobiletec/1. JurIA](https://drive.google.com/drive/folders/1mbqBO3Ti1WEwhq6iFC_zDNSNNMyfiz5i)
- Painel: https://juria.hub3ps.com
