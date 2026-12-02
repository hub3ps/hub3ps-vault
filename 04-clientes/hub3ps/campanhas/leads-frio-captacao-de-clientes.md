---
tipo: campanha
cliente: hub3ps
nome-campanha: Leads | Frio | Captação de clientes
plataforma: meta
conta: "655460083083584"
id-campanha: "120253488854880229"
status: ativa
inicio: 2026-11-30
verba-diaria: 120
evento-otimizacao: Lead
destino: https://www.guimiguel.site/
atualizado: 2026-12-02
autor: claude
---
# Leads | Frio | Captação de clientes

Primeira campanha de captação de clientes do Guilherme, criada em 30/11/2026 a pedido dele, para levar dono de negócio ao [[04-clientes/hub3ps/site-guimiguel|guimiguel.site]]. Criada pausada pelo Claude; o Guilherme ajustou o público e ativou em 30/11 às 11h42.

## Configuração
- **Conta:** `655460083083584` ("CONTA 1 - BM P7", BRL), da BM `231412452820049`, usada pela BM Hub3Ps (`1646408873143171`). Pixel `guimiguelmkt` (`1107822155310882`) atribuído à conta pelo Guilherme em 30/11
- **Objetivo:** Leads, conversão no site, otimizando pelo `Lead` do Pixel. Atribuição 7 dias clique e 1 dia visualização. Orçamento por conjunto (sem CBO)
- **Destino:** a home do site, sem abrir o formulário direto (pedido do Guilherme). UTM: `utm_source=meta&utm_medium=paid&utm_campaign=leads-frio-captacao-de-clientes&utm_content=cap-NN&utm_term=aberto-brasil|aberto-portugal|interesses-brasil-ios`. Link de exibição `guimiguel.site`
- **Identidade:** Página "Guilherme" (`1497157753475425`) e @guimiguelmkt (`17841467096635698`)
- **Posicionamentos:** Feed, Stories e Reels do Facebook e do Instagram
- **Botão:** Saiba mais
- **Aprimoramentos:** todos desligados, menos Comentários relevantes (`inline_comment`)
- **Copy:** 5 textos, 5 títulos e 5 descrições em cada anúncio, aprovados pelo Guilherme em 30/11. Escritos a partir da transcrição dos vídeos

| Conjunto | ID | Verba | Público |
|---|---|---|---|
| `Aberto \| Brasil \| Lead` | `120253488856910229` | R$ 70/dia (era 50 até 02/12) | Brasil, 22 a 55 anos, todos os gêneros, sem interesse, sem Advantage+ de público |
| `Aberto \| Portugal \| Lead` | `120253488858620229` | R$ 70/dia (**pausado em 02/12**) | Portugal, mesmo público. Anunciante e pagador (regra da UE): "Guilherme Miguel" |
| `Interesses \| Brasil \| Lead` | `120253523990150229` | R$ 50/dia | Criado pelo Guilherme em 02/12. Brasil, 22 a 55, só iPhone e iPad (iOS). Interesses Empreendedorismo e Negócios; comportamentos pequeno empresário e viajante frequente (inclusive internacional); cargo e empregador de dono, empresário, fundador e diretor. Exclui o público "Seguidores IG". Sem Advantage+ de público |

Público ajustado pelo Guilherme em 30/11 e conferido na API: aberto, 22 a 55, local "mora, está com frequência ou esteve recentemente", celular e computador.

## Anúncios
Teste de 30/11: **só CAP-01 e CAP-05**, nos dois conjuntos (decisão do Guilherme). CAP-02, CAP-03 e CAP-04 foram arquivados por ele e ficam para o próximo teste, com vídeo e criativo já na conta.

| Código | Vídeo | ID do vídeo | Anúncio Brasil | Anúncio Portugal |
|---|---|---|---|---|
| CAP-01 · Por que agência | `IMG_2144` | `1463613518554904` | `120253489095070229` (ativo) | `120253489141990229` (ativo) |
| CAP-05 · Gestor júnior | `IMG_2157` | `2037290163625434` | `120253489099650229` (ativo, criativo `967975236184064` refeito no Ads Manager) | `120253489100470229` (ativo) |
| CAP-02 · Mais um número | `IMG_2148` | `1171346232110171` | `120253489060650229` (arquivado) | `120253489061070229` (arquivado) |
| CAP-03 · Já deu de agência | `IMG_2149` | `2359802578189043` | `120253489096070229` (arquivado) | `120253489097230229` (arquivado) |
| CAP-04 · Relatório comercial | `IMG_2150` | `1671818694482148` | `120253489098360229` (arquivado) | `120253489099290229` (arquivado) |

Conferido na API em 30/11: link para a home com a UTM de cada anúncio, link de exibição `guimiguel.site`, 5 textos, 5 títulos e 5 descrições, botão Saiba mais e só Comentários relevantes ligado. O CAP-01 de Portugal com erro (`120253488892930229`) foi arquivado, e o rascunho duplicado do Brasil foi descartado.

Teste de 02/12, no conjunto `Interesses | Brasil | Lead`, montado pelo Guilherme no Ads Manager:

| Código | Anúncio | `utm_content` / `utm_term` |
|---|---|---|
| CAP-02 · Mais um número | `120253523990160229` | `cap-02` / `interesses-brasil-ios` |
| CAP-03 · Já deu de agência | `120253523990140229` | `cap-03` / `interesses-brasil-ios` |

Conferido na API em 02/12: link com a UTM certa, link de exibição `guimiguel.site`, Saiba mais, 5 textos, 5 títulos e 5 descrições, Página e Instagram certos. Em revisão na Meta. **Fora da regra:** além de Comentários relevantes, ficaram ligados tradução de texto (`text_translation`), filtros de vídeo (`video_filtering`) e `pac_relaxation`; avisado ao Guilherme.

Vídeos editados em `Hub3Ps/Criativos captação 26-11/` no Drive. Os originais estão em `~/Downloads/Criativos captação 26-11/originais/`.

## Como foi montada (e o que deu errado)
- Criativo pelo MCP da Meta (usa o acesso do Guilherme à Página). Anúncio pela Marketing API, com o token da BM. O usuário do sistema não tem função na Página, então ele não cria criativo novo, mas cria anúncio com criativo pronto
- O `ads_create_ad` do MCP, nesta conta, só cria **rascunho** no Ads Manager. O primeiro CAP-01 do Brasil ficou como rascunho (`120253488888740229`), e o criativo dele não pôde mais ser usado pela API. O primeiro CAP-01 de Portugal (`120253488892930229`) ficou com o erro `2446289` ("post indisponível") e foi arquivado. Os dois CAP-01 foram refeitos com criativo novo
- Os anúncios CAP-01 do Brasil e CAP-03 a CAP-05 saíram com "·" no lugar de "|" no nome. A UTM não muda

## Leitura de 02/12 (R$ 198 em 2 dias)
| | Brasil | Portugal |
|---|---|---|
| Custo por clique no link | R$ 2,05 | R$ 3,68 |
| Visitas na página | 35 | 21 |
| Leads na planilha | 6 | 1 |
| Qualificados | 2 (Italo e Rodrigo) | 0 |

Brasil com lead a ~R$ 16 e qualificado a ~R$ 49; Portugal sem nenhum `Lead` no Pixel. CAP-01 levou quase toda a verba (CTR de link 4%), CAP-05 quase não entregou. 4 dos 6 leads do Brasil faturam até R$ 30 mil. Recomendação do Claude: pausar Portugal e testar criativos novos no Brasil. O Guilherme pausou Portugal, subiu o aberto do Brasil para R$ 70 e criou o conjunto de interesses com CAP-02 e CAP-03.

## Histórico
- 2026-12-02 · Portugal pausado, aberto do Brasil de R$ 50 para R$ 70, conjunto `Interesses | Brasil | Lead` (R$ 50, iOS) com CAP-02 e CAP-03 · leitura de 2 dias: Brasil com 6 leads e 2 qualificados, Portugal com 1 lead e nenhum qualificado pela mesma verba
- 2026-11-30 · campanha, conjuntos e 10 anúncios criados, tudo com a campanha pausada · pedido do Guilherme, que ajusta o público e ativa
- 2026-11-30 · ativada pelo Guilherme às 11h42, com público aberto de 22 a 55 nos dois países e só CAP-01 e CAP-05; CAP-02 a CAP-04 arquivados · testar primeiro dois vídeos
