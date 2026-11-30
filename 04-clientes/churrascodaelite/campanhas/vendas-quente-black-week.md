---
tipo: campanha
cliente: churrascodaelite
nome-campanha: Vendas | Quente | Black Week
plataforma: meta
id-campanha: "120250866939150559"
status: no ar desde 29/11 (publicada pelo Guilherme no Ads Manager)
inicio: 2026-11-29
verba-diaria: 10
evento-otimizacao: InitiateCheckout (Pixel 333549951080063)
lp: https://curso.churrascodaelite.pt/black/
atualizado: 2026-11-29
autor: claude
---
# Vendas | Quente | Black Week

Carrinho aberto da Black Week, só para quem segue o @churrasco_da_elite. Pedida pelo Guilherme em 29/11 ("urgente"), com os últimos vídeos do Lucas no grupo (27/11). Montada pelo Claude pelo MCP em rascunho, na CA01 `1295259920836612`.

## No ar (API, 29/11)
O Guilherme corrigiu o rascunho no Ads Manager e publicou em 29/11, por volta das 14h UTC. Campanha `120250866939150559`, `ACTIVE`.

| Conjunto | ID do conjunto | Anúncio | ID do anúncio | Criativo | Vídeo |
|---|---|---|---|---|---|
| `Seguidores IG \| Portugal \| InitiateCheckout \| VL-14` | `120250866941170559` | `VL-14 \| Vídeo \| Abriu as vagas longo` | `120250867402900559` | `1701731241524062` | `1155223757374160` |
| `Seguidores IG \| Portugal \| InitiateCheckout \| VL-15` | `120250866942600559` | `VL-15 \| Vídeo \| Abriu as vagas curto` | `120250866948450559` | `1152512174455649` | `1472905521652133` |

Na leitura, os anúncios estavam em análise (`IN_PROCESS` e `PENDING_REVIEW`).

### Revisão do Claude na API (29/11)
- **Certo:** só o público `Seguidores IG`, Portugal, 18 a 65, Advantage+ público desligado (`advantage_audience = 0`). Vendas, otimizando pelo `InitiateCheckout` do Pixel `333549951080063`, 5 € por dia em cada conjunto, sem data de fim, sem catálogo. Os 5 textos, títulos e descrições são os da copy abaixo. Link `https://curso.churrascodaelite.pt/black` (sem a barra final, abre igual e carrega fotos e script), link de exibição `churrascodaelite.pt`. Comentários relevantes ligado
- **Fora da regra de montagem:**
  - **Expansão do público ligada nos dois conjuntos** (`targeting_relaxation_types.custom_audience = 1`; no VL-15 também `targeting_optimization: expansion_all`). Entrega além dos seguidores, contra o item 6 da regra. **Fica ligada por decisão do Guilherme (30/11)**
  - **UTM do VL-14 errada:** `utm_content=vl-15`. Na Hotmart, as vendas dos dois anúncios vão aparecer como `vl-15`. Corrigir exige criativo novo, e o anúncio volta para análise
  - **"image_animation" ligado nos dois** (sem efeito em vídeo, como na campanha da lista) e `pac_relaxation` ligado no VL-14
- **Mudou à mão, sem problema:** botão "Saiba mais" (`LEARN_MORE`), no lugar de "Comprar agora". Capas trocadas (`f9743c0a…` e `f55e00c7…`)

### Campanha duplicada, pausada
`120250867134260559`, com o mesmo nome, foi criada pelo Claude pela Marketing API em 29/11, quando o rascunho aparecia sem o público no Ads Manager do perfil do Gustavo. Conjuntos `120250867134400559` e `120250867135000559` e anúncios `120250867136600559` e `120250867137950559`, tudo pausado, com expansão desligada e UTM certa. Não roda. Continua lá: arquivar só com o OK do Guilherme

## Configuração
- **Objetivo:** Vendas (`OUTCOME_SALES`), conversão no site, otimizando pelo `InitiateCheckout` do Pixel `333549951080063` (o clique no botão da página de vendas). A `Purchase` não chega a este Pixel (é o da Hotmart), e não há compra para otimizar
- **Catálogo:** nenhum. O MCP vinculou sozinho o catálogo do Shopify (`597402544929215`) ao criar a campanha, e o Claude removeu antes de publicar
- **Orçamento:** por conjunto (ABO), 5 € por dia em cada, 10 € no total (Guilherme). **Sem data de fim:** o Guilherme pausa à mão
- **Público:** só `Seguidores IG` (`120250644113480559`, 18,9 a 22,2 mil), Portugal (mora ou esteve há pouco), 18 a 65. Advantage+ público desligado. Expansão do público ligada nos dois conjuntos, por decisão do Guilherme em 30/11
- **Posicionamentos:** Advantage+. **Atribuição:** 7 dias clique e 1 visualização
- **Botão:** Saiba mais (`LEARN_MORE`, escolha do Guilherme ao publicar; o Claude tinha montado com Comprar agora). URL `https://curso.churrascodaelite.pt/black`, link de exibição `churrascodaelite.pt`
- **UTM:** `utm_source=meta&utm_medium=paid&utm_campaign=vendas-quente-black-week&utm_content=vl-14` (ou `vl-15`) `&utm_term=seguidores-ig`. A página passa a `utm_source` como `src` e a `utm_content` como `sck` para a Hotmart
- **Aprimoramentos:** todos desligados, só Comentários relevantes (`inline_comment`) ligado. Destaques e links de site e extensões de produto desligados no pedido. **Conferir a tela "Configuração do criativo" no Ads Manager antes de publicar** (regra de montagem, item 3)
- **Declaração de IA:** não marcada. Os vídeos são gravações reais do Lucas

## Vídeos (27/11, grupo, como documento)
1080x1920, cores normais (SDR), sem conversão.
- **VL-14** `IMG_2923`, 27 s: "Já abriu as vagas do nosso curso", Black Friday, "cai pra dentro"
- **VL-15** `IMG_2924`, 13 s: na frente da fachada, "já abriu as vagas", chama para o link
- **VL-16** `IMG_2915`, 70 s, **fora da campanha**: foi gravado para o grupo. Diz "sexta-feira hoje vou liberar o link", fala o preço ("de 97 por 49,90"), "até domingo" e promete um encontro presencial em fevereiro para quem comprar

**Atenção:** os três falam "renda extra" na voz do Lucas. A regra vale para o texto do anúncio, que não tem; a fala não dá para tirar sem cortar o vídeo.

## Copy (igual nos dois)
**Textos principais**
1. Abriu! As aulas gravadas do workshop presencial Faturando com Churrasco estão com preço de Black Week. São 3 módulos e 6 aulas para começares a trabalhar com eventos de churrasco em Portugal, com acesso imediato e 15 dias de garantia.
2. Gostas de fazer churrasco e queres transformar isso num negócio? O Churrasco da Elite abriu as vagas do workshop Faturando com Churrasco com condição especial de Black Week. Garante o teu acesso antes que o preço volte ao normal.
3. Sabes grelhar, mas não sabes cobrar? No Faturando com Churrasco aprendes técnicas para eventos, raças e cortes de carne, higiene e HACCP, gestão, planeamento e marketing digital. Vagas abertas com preço de Black Week, por pouco tempo.
4. Casamentos, batizados, aniversários, eventos de empresa: há sempre alguém a precisar de um bom churrasco. Aprende com quem vive de eventos de churrasco em Portugal. As vagas da Black Week estão abertas.
5. Acompanhas o Churrasco da Elite há algum tempo? Este é o momento de passar de quem assiste para quem faz. Workshop Faturando com Churrasco em aulas gravadas, com acesso imediato e 15 dias de garantia. Condição de Black Week por tempo limitado.

**Títulos:** Vagas abertas na Black Week · Workshop Faturando com Churrasco · Transforma a paixão em negócio · Acesso imediato às 6 aulas · 15 dias de garantia

**Descrições:** Aulas gravadas do workshop presencial · Preço especial de Black Week · Acesso imediato e online · 3 módulos e 6 aulas · Garantia de 15 dias

Sem preço, sem data (a campanha não tem fim marcado) e sem "renda extra".

Ads Manager: [campanha](https://adsmanager.facebook.com/adsmanager/manage/adsets?act=1295259920836612&selected_campaign_ids=120250866939150559)
