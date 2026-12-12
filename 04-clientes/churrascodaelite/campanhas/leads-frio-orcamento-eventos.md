---
tipo: campanha
cliente: churrascodaelite
nome-campanha: Leads | Frio | Orçamento eventos
plataforma: meta
id-campanha: "120251079375200559"
status: rascunho no Ads Manager desde 11/12, aguardando planilha, DNS e o OK do Guilherme
inicio:
fim:
verba-diaria: 10
evento-otimizacao: Lead (Pixel 333549951080063)
lp: https://eventos.churrascodaelite.pt/orcamento
atualizado: 2026-12-11
autor: claude
---
# Leads | Frio | Orçamento eventos

Primeira campanha de teste do funil de captação de clientes de eventos, pedida pelo Guilherme em 11/12. Leva à página de orçamento do site novo ([[../entregas/2026-12-08-funil-captacao-clientes|desenho do funil]]). Conta CA01 `1295259920836612`, Página `111836513679647`, Instagram @churrasco_da_elite `17841403077087483`.

Decisões do Guilherme (11/12): 10 € por dia, Lisboa e arredores, e o pedido cai só na planilha, sem aviso por e-mail.

## Estrutura (rascunho, montado pelo MCP em 11/12)
- **Campanha:** Leads (`OUTCOME_LEADS`), orçamento da campanha 10 € por dia, menor custo
- **Conjunto** `Lisboa 80 km | 25+ | Advantage+` (`120251079375780559`): conversões no site, evento `Lead` do Pixel; raio de 80 km de Pêro Pinheiro (Lisboa, Sintra, Cascais, Setúbal, Mafra), 25 anos ou mais, público Advantage+ e posicionamentos automáticos
- **Anúncios** (vídeos do Instagram do Lucas, de 05/12, com texto nosso), botão "Pedir orçamento" (`GET_QUOTE`), link e link de exibição `eventos.churrascodaelite.pt`, UTM `utm_source=meta&utm_medium=paid_social&utm_campaign=orcamento-eventos&utm_content=ev-0N`:

| Anúncio | ID | Vídeo | Título |
|---|---|---|---|
| `EV-01 \| Depoimento casamento` | `120251079379230559` | `2342243293296542` (40 s) | Churrasco de fogo de chão no seu evento |
| `EV-02 \| Churrasco no casamento` | `120251079381120559` | `4294960340638625` (25 s) | Peça o orçamento sem compromisso |
| `EV-03 \| Churrasco no seu evento` | `120251079381340559` | `2381245059341341` (18 s) | Churrasco de fogo de chão no seu evento |
| `EV-04 \| Rodízio no seu evento` | `120251079381350559` | `1181753501295180` (70 s) | Agenda de 2027 aberta |

Aprimoramentos: só "Comentários relevantes" ligado. Sem preço e sem "renda extra" nos textos.

## Pendências antes de publicar
1. Planilha com o Apps Script (`agencia_marketing/clients/churrascodaelite/ferramentas/orcamento.gs`) e a URL `/exec` no `config.endpoint` do site
2. CNAME `eventos` no dominios.pt
3. Teste de um pedido de ponta a ponta (planilha, `Lead` no Pixel, obrigado com WhatsApp)
4. Conferir no Ads Manager: miniaturas dos vídeos (saíram pequenas, 160 px), "Configuração do criativo" desligada, sem catálogo
5. OK do Guilherme para publicar

## Notas
- A conversão personalizada por URL (Lead só de `eventos.`) não foi criada: a API da BM deu 403. A campanha otimiza no `Lead` do Pixel, que o curso também usa; como a atribuição é por anúncio, os pedidos contados são os de quem viu ou clicou nestes anúncios. Se quiser separar, criar no Gerenciador de Eventos
