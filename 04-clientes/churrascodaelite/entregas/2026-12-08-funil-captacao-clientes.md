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

## Decisões do Guilherme (08/12)
1. **Formulário antes do WhatsApp.** Por enquanto o número sai da frente: nenhum botão de WhatsApp ou telefone antes do formulário. O contato pelo WhatsApp só entra depois do formulário preenchido. A escolha entre migrar o `936 608 889` do Kapso ou abrir número novo fica para quando o agente entrar
2. **Os anúncios vão para a página de orçamento**, dentro de um site único do Churrasco da Elite, com eventos e orçamento, curso e produtos
3. **Verba depois:** primeiro estruturar o funil; a verba se define quando as campanhas forem subir

## Site único: avaliação (08/12)
Boa opção, com quatro cuidados.

**Por que vale:**
- Uma marca e um domínio concentram a autoridade no Google e na busca por IA, que era o plano do site novo na call de 03/12 (trajetória, treinamentos, blog)
- O perfil do Google, a bio e os anúncios passam a apontar para o mesmo lugar, com um Pixel só e um rastreio só
- Hoje são cinco endereços soltos: loja Shopify em `www`, bio e curso na Vercel, página antiga do curso em `churracodaelitept.com` e um app com login em `churrascodaelite.com`. Some a confusão de três preços e dois telefones

**Cuidados:**
1. **Eventos é a página principal.** É o negócio que paga as contas; curso e loja entram no menu como secundários. Hoje o `www` abre numa loja de dropshipping, o que derruba a confiança de quem procura catering para casamento
2. **O anúncio cai direto na página de orçamento**, sem menu para fugir, nunca na home. A navegação completa fica para quem chega pelo Google ou pela bio
3. **Checkout fica onde está.** Curso na Hotmart e produtos na Shopify. A loja vira `loja.churrascodaelite.pt` (a Shopify aceita subdomínio) ou só o catálogo dentro do site com o botão de compra da Shopify. O curso pode ir para `/curso`, com `curso.churrascodaelite.pt` redirecionando
4. **Conversões separadas por caminho da URL:** `Lead` de orçamento só em `/orcamento`, as do curso só em `/curso`, para uma campanha não aprender com o público da outra

**Domínio:** `www.churrascodaelite.pt` e a raiz apontam hoje para a Shopify; `bio.` e `curso.` já estão na Vercel; o DNS é do dominios.pt (`host-redirect.com`). Para o site único, `www` vai para a Vercel e a loja para `loja.`, com redirecionamento das URLs de produto. Mexer no `www` é decisão do Lucas, porque mexe na loja dele.

**Proposta de mapa do site:**
| Caminho | Conteúdo |
|---|---|
| `/` | eventos: fogo de chão, buffet, menus, extras, fotos e vídeos, avaliações do Google, "como funciona", chamada para o orçamento |
| `/orcamento` | landing page completa, sem o menu do site (destino dos anúncios e da bio): promessa e passo 1 do formulário no topo, fotos e vídeo reais, "+1.000 eventos" e "visto na TV", serviços e extras, como funciona, avaliações do Google, perguntas frequentes e o formulário de novo no fim. Não é só o formulário: quem vem do anúncio ainda não conhece a empresa (dúvida do Guilherme, 08/12) |
| `/obrigado` | confirmação e, só aqui, o botão para continuar no WhatsApp |
| `/casamentos`, `/empresas` | páginas por tipo de evento, para busca e para anúncios específicos |
| `/sobre` | a trajetória do Lucas |
| `/curso` | curso online e workshop presencial |
| `/loja` | produtos, com compra na Shopify |
| `/blog` | conteúdo semanal (casamento, fogo de chão) |

A bio (`bio.churrascodaelite.pt`) tem hoje cinco botões de WhatsApp e um "Ligar agora". Com a decisão 1, eles passam a levar para `/orcamento` quando o site entrar.

**Link da bio (recomendação, 08/12):** o site principal, com UTM `utm_source=instagram&utm_medium=bio`. Quem vem do Instagram já conhece o Lucas e chega com intenções misturadas (evento, curso, workshop, produto), ao contrário do anúncio, que traz só quem quer orçamento. A home abre com eventos e o botão de orçamento no topo, e leva ao curso e à loja logo abaixo. O segundo link do Instagram vai direto para `/curso`. Com o site no ar, a página `bio.churrascodaelite.pt` deixa de ser preciso e redireciona para a home.

**Atualização (09/12):** a pedido do Guilherme, a bio ganhou página própria, `/bio` no site único, em vez de levar à home: botão de orçamento no topo, atalhos por tipo de evento, mesa de Natal, curso, workshop, loja e opiniões. O link do Instagram vai para `www.churrascodaelite.pt/bio` e o `bio.` redireciona para lá. Ver o [[log]] de 09/12.
