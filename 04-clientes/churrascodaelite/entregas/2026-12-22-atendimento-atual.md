---
tipo: entrega
cliente: churrascodaelite
status: leitura feita, falta confirmar com o Lucas
atualizado: 2026-12-22
autor: claude
---
# Atendimento do Churrasco da Elite, como é hoje

Conversa completa e perguntas repetidas: [[2026-12-22-fluxo-atual-passo-a-passo|fluxo passo a passo]]. Mapa visual: [[2026-12-22-mapa-atendimento-atual.canvas|mapa do atendimento atual]]. Lido na Kapso e no Genspark em 22/12/2026, só leitura, nada foi alterado. Horas de Portugal. Serve de base para a estrutura nova, que segue o [[2026-12-08-funil-captacao-clientes|funil de captação]].

## Resolver já
1. **Crédito da Kapso em 1,21 US$** (era 1,33 no começo da manhã). Em zero, a IA para de responder. Recarga automática desligada.
2. **Mensagens de follow-up falhando.** De 112 enviadas, 52 falharam. O erro aberto hoje é o 131042 da Meta, "Business eligibility payment issue": a conta do WhatsApp tem problema de pagamento. O número aparece na Kapso como "Payment issue". É o cartão da conta do WhatsApp; se é o mesmo dos anúncios, falta conferir.
3. **Oferta vencida do curso.** A IA ainda responde "Black Friday, 49,90 €" com o link da página da Black.
4. **Formulário novo sem ligação com a IA.** O pedido de `eventos.churrascodaelite.pt` só entra na planilha.

## Quem faz o quê
| Peça | Papel hoje | Certeza |
|---|---|---|
| WhatsApp +351 936 608 889 | API oficial da Meta pela Kapso, e o Lucas também responde pelo aplicativo do celular | confirmado |
| Kapso | recebe a mensagem e chama a IA. Fluxo de 2 peças, sem follow-up dentro | confirmado |
| Heloísa | IA que atende, Claude Sonnet 5.5, com 8 ferramentas | confirmado |
| Base44, "Churrasco Calculadora" | calcula e gera o PDF do orçamento, guarda memória, etapa, estado do evento e mais de 50 respostas aprendidas | confirmado pelo código; o app pede login do Lucas |
| Script do Google | consulta a agenda (até 3 eventos por dia), envia o menu por e-mail e alerta oportunidades | confirmado pelo código; não vi o script |
| Formulário do Google | lista de pedidos. A IA preenche pelo cliente | confirmado |
| Claude do Lucas | ligado à Kapso por MCP, com o login dele. Lê a memória dos clientes aos :12 de toda hora e aos :26 desde as 9h26 | ligação confirmada; ser rotina agendada e enviar os follow-ups é dedução |
| Genspark | "cérebro" do e-mail e agente que marca reunião com link do Meet | só o que o Lucas contou e o WhatsApp mostra |

**Por que o follow-up parece vir do Claude:** o fluxo da Kapso não envia nada sozinho, não há transmissões nem webhooks no número, o log de API das últimas 24 h está vazio e o Claude é a única ligação externa ativa, com uma leitura de memória no mesmo minuto dos follow-ups de hoje (12h20 e 12h21).

**O Base44 é separado da Kapso:** é outro site, com login próprio e plano próprio. A Kapso só o chama pela internet, de dentro da função `aguardar_antes_menu`. Sair da Kapso não apaga o Base44, mas a estrutura nova precisa se ligar a ele ou trazer de lá preços, memória e respostas.

## O caminho do cliente
1. **Recebe:** a IA lê a memória, se apresenta e separa evento, curso, parceria ou outro assunto
2. **Dados:** tipo, data, hora de servir, local, pessoas, crianças com idade, vegetarianos, nome e e-mail. Sem isso não fala de preço
3. **Data:** confere a agenda. Dia com 3 eventos só passa com o Lucas
4. **Menu:** resumo, PDF do ano certo e registro no formulário
5. **Escolha:** menu 1, 2 ou 3 e 5 acompanhamentos
6. **Orçamento:** PDF do Base44, válido por 15 dias
7. **Extras:** entradas, sobremesas, bar, foto, bolo, decoração, aluguel
8. **Sinal:** 60% e o resto até 1 dia antes (em dezembro, 1 semana). O comprovante passa para a equipe
9. **Equipe:** confirma o pagamento e segue à mão. Com evento fechado, a IA só avisa que a equipe responde

**Passa para a equipe:** sinal enviado, desconto, reclamação, mudança de data, hora ou menu, menu especial, feijoada, Porto, parceria, imprensa, cliente antigo. Mais de 150 pessoas também gera alerta. **Concorrente:** resposta educada, sem menu nem preço. Foi o que calou o teste do Guilherme em 08/12, segundo o Lucas.

## Preços na IA, por pessoa + IVA
| Período | Menu 1 | Menu 2 | Menu 3 |
|---|---|---|---|
| 2026 | 34,99 € | 44,99 € | 54,99 € |
| 2026, Porto | 38,99 € | 48,99 € | 64,99 € |
| Dezembro de 2026 | 55,90 € | 68,90 € | 88,90 € |
| 2027 | 45,99 € | 57,99 € | 68,99 € |
| 2028 | 48,99 € | 59,99 € | 69,99 € |

Mínimo de 20 pessoas. Até 5 anos não paga, 6 a 11 paga metade. Antecedência de 1 mês, 4 meses de junho a setembro. Confirmar com o Lucas antes de usar na estrutura nova.

## Números
- **7 dias:** 472 mensagens, 60 conversas, 116 execuções dos fluxos
- **Mensagens prontas:** 23 na Meta, 22 aprovadas. Só 5 aparecem com envio; as de check-in do evento, nenhuma

| Mensagem | Enviadas | Entregues | Falharam | Responderam |
|---|---|---|---|---|
| Seguimento depois da reunião | 87 | 44 | 43 | 8 |
| "Fecha hoje com 10%" | 17 | 10 | 7 | 1 |
| Desconto especial | 6 | 6 | 0 | 3 |
| Menu com promoção de 2027 | 1 | 0 | 1 | 0 |
| Orçamento em PDF | 1 | 0 | 1 | 0 |


## Custo por mês
Câmbio de cerca de 1,07 US$ por euro, sem IVA nem taxa de cartão.

| Item | Por mês | Certeza |
|---|---|---|
| Kapso, plano Pro | 25 US$ (23 €) | medido na Kapso |
| Crédito da IA na Kapso | cerca de 43 US$ (40 €) | medido: 38,96 US$ em 27 dias, de 25/11 a 21/12. Nos últimos 7 dias o ritmo subiu para cerca de 66 US$ por mês |
| Mensagens prontas, cobradas pela Meta | cerca de 3 € | estimado: 60 entregues a uns 0,05 € |
| Claude | 20 US$ (19 €) no Pro, 100 US$ no Max | preço de tabela, plano a confirmar |
| Genspark | 25 US$ (23 €) no Plus | preço de tabela, plano a confirmar |
| Base44 | 50 US$ (47 €) no Builder | preço de tabela; suposto porque a função que a IA chama pede esse plano, segundo um guia |
| **Total provável** | **cerca de 155 €** | de 140 € (planos anuais) a 230 € (Claude Max) |

Só a Kapso com a IA dá cerca de 64 €, três vezes os "20 € por mês" que o Lucas disse em 03/12: ele contou o plano e não o crédito. Fora da conta: anúncios, a mensalidade da Hub3Ps, Google e domínio.

## Fraquezas do desenho
- As regras estão em três lugares: no texto da IA, no Base44 e dentro do código. Mudar um preço ou oferta exige lembrar dos três
- Orçamento, memória e pausa da IA dependem de uma única função da Kapso, chamada `aguardar_antes_menu`
- As etapas do cliente existem, mas só na memória da IA. Ninguém vê um funil nem o motivo da perda
- Os dados bancários estão escritos no texto da IA (não copiados para cá)
- Não achei pedido de avaliação nem reativação depois do evento

## Base da Apex: o que aproveita
| Já existe | Precisa adaptar | Falta construir |
|---|---|---|
| Conversa com texto, áudio e imagem | Texto e regras do Lucas, português de Portugal | Funil de vendas com etapa, valor e motivo de perda |
| API oficial da Meta, junto com o aplicativo do celular | Agenda de sessões para "até 3 eventos por dia" | Orçamento com cálculo e PDF |
| Painel, ficha do cliente, assumir e devolver conversa | Lembretes de consulta para follow-up por etapa | Entrada do formulário novo do site |
| Mensagens prontas e campanhas com autorização | Pagamento: hoje é InfinitePay, em real | Sinal em euro e conversão de volta para a Meta |

É uma instalação por cliente, então o Lucas teria a dele, separada da Apex. A API oficial, os lembretes e as campanhas da base ainda não atenderam cliente real. Tirar o número da Kapso é o passo mais delicado: testar antes com outro número.

## Falta confirmar com o Lucas
1. Quais rotinas existem no Claude dele e o texto de cada uma
2. O que o Genspark faz, com a tela aberta
3. Acesso ao Base44 e ao script do Google, para levar preços, memória e respostas aprendidas
4. Qual ferramenta lê o formulário do Google e envia o menu, por onde, e se os dados vão para o Base44. Em 03/12 ele disse que uma IA faz isso; na Kapso não está
5. O plano e o valor do Claude, do Genspark e do Base44
6. Quantos orçamentos fechou e perdeu este ano
