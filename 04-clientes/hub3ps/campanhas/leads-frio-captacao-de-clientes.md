---
tipo: campanha
cliente: hub3ps
nome-campanha: Leads | Frio | Captação de clientes
plataforma: meta
conta: "655460083083584"
id-campanha: "120253488854880229"
status: ativa
inicio: 2026-11-30
verba-diaria: 100
evento-otimizacao: Lead
destino: https://www.guimiguel.site/
atualizado: 2026-11-30
autor: claude
---
# Leads | Frio | Captação de clientes

Primeira campanha de captação de clientes do Guilherme, criada em 30/11/2026 a pedido dele, para levar dono de negócio ao [[04-clientes/hub3ps/site-guimiguel|guimiguel.site]]. Criada pausada pelo Claude; o Guilherme ajustou o público e ativou em 30/11 às 11h42.

## Configuração
- **Conta:** `655460083083584` ("CONTA 1 - BM P7", BRL), da BM `231412452820049`, usada pela BM Hub3Ps (`1646408873143171`). Pixel `guimiguelmkt` (`1107822155310882`) atribuído à conta pelo Guilherme em 30/11
- **Objetivo:** Leads, conversão no site, otimizando pelo `Lead` do Pixel. Atribuição 7 dias clique e 1 dia visualização. Orçamento por conjunto (sem CBO)
- **Destino:** a home do site, sem abrir o formulário direto (pedido do Guilherme). UTM: `utm_source=meta&utm_medium=paid&utm_campaign=leads-frio-captacao-de-clientes&utm_content=cap-NN&utm_term=aberto-brasil|aberto-portugal`. Link de exibição `guimiguel.site`
- **Identidade:** Página "Guilherme" (`1497157753475425`) e @guimiguelmkt (`17841467096635698`)
- **Posicionamentos:** Feed, Stories e Reels do Facebook e do Instagram
- **Botão:** Saiba mais
- **Aprimoramentos:** todos desligados, menos Comentários relevantes (`inline_comment`)
- **Copy:** 5 textos, 5 títulos e 5 descrições em cada anúncio, aprovados pelo Guilherme em 30/11. Escritos a partir da transcrição dos vídeos

| Conjunto | ID | Verba | Público |
|---|---|---|---|
| `Aberto \| Brasil \| Lead` | `120253488856910229` | R$ 50/dia | Brasil, 22 a 55 anos, todos os gêneros, sem interesse, sem Advantage+ de público |
| `Aberto \| Portugal \| Lead` | `120253488858620229` | R$ 50/dia | Portugal, mesmo público. Anunciante e pagador (regra da UE): "Guilherme Miguel" |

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

Vídeos editados em `Hub3Ps/Criativos captação 26-11/` no Drive. Os originais estão em `~/Downloads/Criativos captação 26-11/originais/`.

## Como foi montada (e o que deu errado)
- Criativo pelo MCP da Meta (usa o acesso do Guilherme à Página). Anúncio pela Marketing API, com o token da BM. O usuário do sistema não tem função na Página, então ele não cria criativo novo, mas cria anúncio com criativo pronto
- O `ads_create_ad` do MCP, nesta conta, só cria **rascunho** no Ads Manager. O primeiro CAP-01 do Brasil ficou como rascunho (`120253488888740229`), e o criativo dele não pôde mais ser usado pela API. O primeiro CAP-01 de Portugal (`120253488892930229`) ficou com o erro `2446289` ("post indisponível") e foi arquivado. Os dois CAP-01 foram refeitos com criativo novo
- Os anúncios CAP-01 do Brasil e CAP-03 a CAP-05 saíram com "·" no lugar de "|" no nome. A UTM não muda

## Histórico
- 2026-11-30 · campanha, conjuntos e 10 anúncios criados, tudo com a campanha pausada · pedido do Guilherme, que ajusta o público e ativa
- 2026-11-30 · ativada pelo Guilherme às 11h42, com público aberto de 22 a 55 nos dois países e só CAP-01 e CAP-05; CAP-02 a CAP-04 arquivados · testar primeiro dois vídeos
