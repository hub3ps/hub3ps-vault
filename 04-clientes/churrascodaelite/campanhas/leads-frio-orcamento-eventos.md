---
tipo: campanha
cliente: churrascodaelite
nome-campanha: Leads | Frio | Orçamento eventos
plataforma: meta
id-campanha: "120251079375200559"
status: no ar desde 12/12, 2 anúncios (EV-03 e EV-04)
inicio: 2026-12-12
fim:
verba-diaria: 10
publico: Aberto 25-65, distritos de Lisboa e Setúbal, sem Advantage+
evento-otimizacao: Lead (Pixel 333549951080063)
lp: https://eventos.churrascodaelite.pt/orcamento
atualizado: 2026-12-12
autor: claude
---
# Leads | Frio | Orçamento eventos

Primeira campanha de teste do funil de captação de clientes de eventos, pedida pelo Guilherme em 11/12. Leva à página de orçamento do site novo ([[../entregas/2026-12-08-funil-captacao-clientes|desenho do funil]]). Conta CA01 `1295259920836612`, Página `111836513679647`, Instagram @churrasco_da_elite `17841403077087483`.

Decisões do Guilherme (11/12): 10 € por dia, Lisboa e arredores, e o pedido cai só na planilha, sem aviso por e-mail.

## Estrutura no ar (lida pela API em 12/12)
- **Campanha:** Leads (`OUTCOME_LEADS`), orçamento da campanha 10 € por dia, menor custo
- **Conjunto** `Aberto 25-65 | Lisboa e Setúbal | Pedido de orçamento` (`120251079375780559`): conversões no site, evento `Lead` do Pixel `333549951080063`. Público: distritos de Lisboa e de Setúbal (quem mora, está ou passa muito por lá), 25 a 65 anos, **Advantage+ do público desligado** (idade, localização e interesses como regra fixa, não sugestão), posicionamentos automáticos
- **Histórico do público:** montado em 11/12 com raio de 80 km de Pêro Pinheiro e Advantage+ ligado. Em 12/12 o Guilherme trocou o raio pelos dois distritos e desligou o Advantage+ ("o público da campanha não quero que seja advantage+"), e o conjunto foi renomeado na convenção `Público | Local | Otimização` (era `Lisboa 80 km | 25+ | Advantage+`)
- **Por que Lisboa e Setúbal:** não há dado de pedidos por cidade. O Lucas mora em Pêro Pinheiro (Sintra) e disse na call de 03/11 que faz eventos em Lisboa, Porto e Algarve. Com 10 € por dia, o teste fica na região dele; Porto e Algarve entram como conjuntos próprios quando a verba subir. O dado real está nas respostas do Google Form antigo dele (campo "local"), a pedir
- **Anúncios** (vídeos do Instagram do Lucas, de 05/12, com texto nosso), botão "Pedir orçamento" (`GET_QUOTE`), link e link de exibição `eventos.churrascodaelite.pt`, UTM `utm_source=meta&utm_medium=paid_social&utm_campaign=orcamento-eventos&utm_content=ev-0N`. No ar só o EV-03 e o EV-04; EV-01 e EV-02 (casamento) saíram antes de publicar, para um conjunto de casamentos depois:

| Anúncio | ID | Vídeo | Título |
|---|---|---|---|
| `EV-01 \| Depoimento casamento` | `120251079379230559` | `2342243293296542` (40 s) | Churrasco de fogo de chão no seu evento |
| `EV-02 \| Churrasco no casamento` | `120251079381120559` | `4294960340638625` (25 s) | Peça o orçamento sem compromisso |
| `EV-03 \| Churrasco no seu evento` | `120251079381340559` | `2381245059341341` (18 s) | Churrasco de fogo de chão no seu evento |
| `EV-04 \| Rodízio no seu evento` | `120251079381350559` | `1181753501295180` (70 s) | Agenda de 2027 aberta |

Aprimoramentos: só "Comentários relevantes" ligado. Sem preço e sem "renda extra" nos textos.

## Publicação (12/12)
Com o OK do Guilherme. Antes, a pedido dele, saíram do rascunho os dois anúncios de casamento (EV-01 e EV-02): casamentos vão ter conjunto próprio depois. A primeira publicação subiu só a campanha, porque a Meta recusou o campo `targeting_optimization`, que o rascunho tinha ganho sozinho; tirado o campo, o conjunto e os anúncios subiram. Conferido pela API: campanha ativa a 10 € por dia, conjunto com raio de 80 km, 25 a 65 anos, público Advantage+ desligado (como o Guilherme deixou na revisão), posicionamentos automáticos, `Lead` do Pixel; EV-03 e EV-04 em análise.

## Pendências antigas (antes de publicar)
1. ~~Planilha, CNAME e teste de ponta a ponta~~: feitos em 12/12 (ver o [[../log|log]])
4. Conferir no Ads Manager: miniaturas dos vídeos (saíram pequenas, 160 px), "Configuração do criativo" desligada, sem catálogo
5. OK do Guilherme para publicar

## Notas
- **13/12, no grupo:** o Guilherme disse que a campanha "já captou 16 leads" e que ia pausá-la até a call com o Lucas, para alinhar o resto da automação do funil (10h52). Número dito pelo Guilherme, não conferido pela API. A rotina WhatsApp diário de 14/12 não conferiu se pausou; o `status` acima segue o de 12/12 até a conferência. Fonte: [[../fontes/2026-12-14-whatsapp-grupo|2026-12-14-whatsapp-grupo]]

- A conversão personalizada por URL (Lead só de `eventos.`) não foi criada: a API da BM deu 403. A campanha otimiza no `Lead` do Pixel, que o curso também usa; como a atribuição é por anúncio, os pedidos contados são os de quem viu ou clicou nestes anúncios. Se quiser separar, criar no Gerenciador de Eventos

- Os nomes dos anúncios (`EV-03 | Churrasco no seu evento`) não seguem a convenção `ID | Formato | Descritor`, que pediria `VID-03 | Vídeo | Costela no fogo`. Ficaram como estão: renomear anúncio no ar pela API pode travar (erro 1885499, ver a memória do Claude) e a UTM já usa `ev-03` e `ev-04`
