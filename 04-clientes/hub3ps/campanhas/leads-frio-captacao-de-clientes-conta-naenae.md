---
tipo: campanha
cliente: hub3ps
nome-campanha: Leads | Frio | Captação de clientes
plataforma: meta
conta: "466390193858542"
id-campanha: "120249343687540406"
status: ativa
inicio: 2026-12-03
verba-diaria: 40
moeda: NZD
evento-otimizacao: Lead
destino: https://www.guimiguel.site/
atualizado: 2026-12-03
autor: claude
---
# Leads | Frio | Captação de clientes (conta Naenae)

Cópia da campanha que roda na conta `655460083083584` ([[04-clientes/hub3ps/campanhas/leads-frio-captacao-de-clientes]]), subida em 03/12/2026 a pedido do Guilherme na conta `466390193858542` e publicada na hora ("já publica").

## Conta
- "ACCOUNT 01 - Naenae Dental Clinic", da BM Wainui Dental Clinic (`2167453089993497`), em **NZD**, fuso de Auckland, cartão VISA final 3476. O Guilherme confirmou em 03/12 que é a conta certa e que o cartão é dele
- Pixel `guimiguelmkt` (`1107822155310882`) compartilhado com a conta pela BM Hub3Ps em 03/12
- Público "Seguidores IG" recriado na conta (`120249343653020406`, seguidores do @guimiguelmkt), pelo MCP; a API recusou criar esse tipo de público

## O que foi copiado
Só os dois conjuntos que estavam ativos. Portugal (pausado) ficou de fora.

| Conjunto | ID | Verba | Igual ao original |
|---|---|---|---|
| `Aberto \| Brasil \| Lead` | `120249343687750406` | NZ$ 23/dia (≈ R$ 70) | Brasil, 22 a 55, sem interesse, sem Advantage+ de público, exclui Seguidores IG |
| `Interesses \| Brasil \| Lead` | `120249343688050406` | NZ$ 17/dia (≈ R$ 52) | Brasil, 22 a 55, só iOS, mesmos interesses, comportamentos e cargos, exclui Seguidores IG |

Cotação usada: 1 NZD = R$ 3,03 (03/12). Mesmos objetivo (`OUTCOME_LEADS`), evento (`LEAD` do Pixel), atribuição (7 dias clique e 1 dia visualização), lance (menor custo), posicionamentos (Feed, Stories e Reels do Facebook e do Instagram) e orçamento por conjunto.

| Anúncio | ID | Criativo | Vídeo na conta |
|---|---|---|---|
| CAP-01 · Por que agência | `120249343688920406` | `2012731526357775` | `1700391928378158` |
| CAP-05 · Gestor júnior | `120249343689060406` | `1538817704828633` | `1859104501884494` |
| CAP-02 · Mais um número | `120249343689390406` | `992491023508867` | `960386037041341` |
| CAP-03 · Já deu de agência | `120249343689760406` | `1634177814484093` | `1148341834496697` |

Mesma copy (5 textos, 5 títulos, 5 descrições), Saiba mais, link de exibição `guimiguel.site`, Página "Guilherme" e @guimiguelmkt. **Mesmas UTMs da conta original** (`utm_campaign=leads-frio-captacao-de-clientes`, `cap-NN`, `aberto-brasil` ou `interesses-brasil-ios`): na planilha, os leads das duas contas caem juntos; o que separa é o `utm_id` (ID da campanha) na coluna Página. Aprimoramentos: só Comentários relevantes ligado, nos quatro (nos CAP-02 e CAP-03 da conta original ficaram também tradução de texto, filtros de vídeo e `pac_relaxation`).

## Como foi montada
Vídeos copiados pela Marketing API (`advideos` com a URL do vídeo original), criativos pelo MCP (`ads_create_creative`), campanha, conjuntos e anúncios pela Marketing API com o token da BM. Conferido na API em 03/12: tudo ativo, anúncios em análise.

## Histórico
- 2026-12-03 · campanha criada e publicada, com os dois conjuntos ativos da conta original · pedido do Guilherme
