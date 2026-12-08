---
tipo: entrega
cliente: churrascodaelite
status: rascunho para o Guilherme
atualizado: 2026-12-08
autor: claude
---
# Funil de captação de clientes de eventos, do zero (rascunho)

Pedido do Guilherme em 08/12: estruturar do zero, sem depender da automação atual do Lucas (Kapso e Genspark, sem acesso útil). Parte do [[2026-12-08-mapa-servicos-e-contatos|mapa de serviços e contatos]] e da [[fontes/2026-12-03-reuniao-lucas|reunião de 03/12]]. Modelo de atendimento: o mesmo do [[04-clientes/apex/cliente|Apex]] (agente na API oficial, painel com atendimento humano, templates e campanhas), que o Guilherme mostrou ao Lucas na call.

## O funil em uma linha
Anúncio ou orgânico → página de orçamento com formulário curto → WhatsApp com o agente de IA, que manda menu e orçamento → reunião → sinal pago → evento → avaliação no Google e reativação. Cada etapa vira um estágio no CRM e um evento no Pixel.

## Etapas

### 1. Atração
| Fonte | O que roda | Público |
|---|---|---|
| Meta Ads, eventos privados | vídeo real de evento (fogo de chão, roda gigante, equipa), destino a página de orçamento | Portugal nas regiões atendidas, 25 a 55, interesses de casamento, noivado, batizado. Um conjunto por tipo: casamento e festa privada |
| Meta Ads, empresas | prova de volume (+1.000 eventos, até 500 pessoas), festa de Natal, team building | Portugal, cargos de RH, gestão, eventos corporativos |
| Remarketing | quem viu 50% dos vídeos, engajou no Instagram ou abriu a página e não pediu orçamento | 30 a 90 dias |
| Orgânico | bio, Google (4,8 com 81 opiniões), Facebook, indicações | já existe, só passa a cair no mesmo lugar |

Verba inicial: o Lucas falou em cerca de 300 € por mês (call, 00:18:49). A conta: um evento médio paga o mês inteiro.

### 2. Captura (página de orçamento nova)
Uma página só, no domínio dele (ex.: `eventos.churrascodaelite.pt`), substituindo o Google Form "ORÇAMENTO CHURRASCO" e virando o destino da bio, do site e dos anúncios.

Formulário em 2 passos, curto no começo:
1. Tipo de evento, data, distrito, número de convidados
2. Nome, WhatsApp, e-mail (opcional) e "como nos conheceu"

Campos escondidos: UTMs e `fbclid`. Ao enviar: grava no CRM, dispara `Lead` (Pixel e CAPI) e abre o WhatsApp com a mensagem já preenchida com os dados, para o agente não perguntar de novo.

### 3. Atendimento (agente de IA no WhatsApp oficial)
- Responde na hora, 24h, como pessoa da equipa
- Confere o que falta (data, local, convidados, crianças), manda o **menu certo para o tipo de evento** e a faixa de preço por pessoa
- Oferece os extras: bar móvel, mesa de entradas, decoração, pipoca e, para casamento, as tendas e estruturas que o Lucas vai revender
- Marca a reunião (online ou presencial) direto na agenda
- Passa para humano quando: pedido fora do padrão, negociação de preço, mais de X convidados ou cliente pede pessoa
- Qualifica: fora da região, data já ocupada ou abaixo do mínimo de convidados recebe resposta educada e sai do funil sem tomar tempo da equipa

### 4. CRM (estágios)
`Novo` → `Em atendimento` → `Menu enviado` → `Orçamento enviado` → `Reunião marcada` → `Negociação` → `Fechado (sinal pago)` → `Evento realizado` → `Pós-evento`. E `Perdido`, sempre com o motivo (preço, data, sem resposta, fechou com outro).

### 5. Follow-up
Por template aprovado na Meta, para não depender da janela de 24h:
- Orçamento sem resposta: D+1, D+3 e D+7, depois `Perdido (sem resposta)`
- Reunião marcada: lembrete na véspera
- Fechado: confirmação, checklist do evento 7 dias antes

### 6. Fechamento
Proposta com o menu, o número de pessoas e os extras, sinal por MB WAY ou transferência. O sinal pago é a conversão de venda: entra no CRM com o valor e volta para a Meta como `Purchase` (conversão offline pela CAPI).

### 7. Pós-evento
- Pedido de avaliação no Google 1 dia depois, com link direto
- Pedido de fotos e vídeos do cliente, que viram anúncio e post
- Reativação: aniversário do evento, Natal (a mesa de entradas), verão. Lista para disparo por template

## Medição
| Etapa | Evento | Onde se vê |
|---|---|---|
| Visitou a página | `PageView`, `ViewContent` | Meta |
| Pediu orçamento | `Lead` | Meta e CRM |
| Reunião marcada | `Schedule` | CRM, e Meta pela CAPI |
| Sinal pago | `Purchase` com valor | CRM, e Meta pela CAPI |

Painel do cliente (no padrão dos hubs): investimento, leads, custo por lead, % atendidos em até 5 min, orçamentos, reuniões, fechados, ticket médio, custo por evento fechado e retorno.

## O que precisa do Lucas
1. Os menus em PDF e o preço por pessoa de cada um (e o que muda com crianças)
2. Mínimo de convidados, regiões atendidas e taxa de deslocação
3. Extras com preço: bar móvel, mesa de entradas, decoração, pipoca
4. Capacidade: quantos eventos por dia e por fim de semana, e as datas de 2027 já ocupadas
5. Regra do sinal (valor ou %) e forma de pagamento
6. Quem da equipa assume quando o agente passa para humano
7. Os últimos orçamentos fechados e perdidos, se tiver, para calibrar o agente e a meta

## Correções que entram junto
Do [[2026-12-08-mapa-servicos-e-contatos#Inconsistências para corrigir|mapa]]: um telefone só em todo lado, a página de contato da loja com a empresa e a morada certas, Pixel na bio, e a página antiga do curso a 97 € tirada do ar quando o curso voltar.

## Ordem de implantação
| Fase | Quando | Entrega |
|---|---|---|
| 1 | até a call de acompanhamento (antes do Natal) | este desenho aprovado, insumos do Lucas, página de orçamento com Pixel e CAPI, CRM com os estágios |
| 2 | dezembro | agente no WhatsApp oficial, templates aprovados, follow-up, teste com o Lucas fazendo de cliente |
| 3 | começo de janeiro | campanhas de eventos e remarketing no ar, painel |
| 4 | janeiro e fevereiro | pós-evento (avaliação, reativação) e o site novo |

## Decisões do Guilherme
1. **Número do WhatsApp:** migrar o `936 608 889` do Kapso para o nosso sistema (o Lucas perde a automação atual, e ganha uma ferramenta só, como pediu) ou abrir um número novo só para o funil
2. **Entrada dos anúncios:** página de orçamento (recomendado: qualifica antes e mede melhor) ou clique direto para o WhatsApp
3. **Verba e começo das campanhas:** 300 € por mês a partir de janeiro, ou um teste ainda em dezembro para a agenda do verão de 2027
