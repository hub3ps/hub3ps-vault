---
tipo: entrega
cliente: churrascodaelite
status: em construção, só no Mac do Guilherme
atualizado: 2026-12-22
autor: claude
---
# Atendimento novo do Lucas, sobre a base da Apex

Parte de [[2026-12-22-atendimento-atual|como é hoje]] e do [[2026-12-08-funil-captacao-clientes|funil de captação]]. Base conferida no código em 22/12/2026 (`~/Desktop/whatsapp-langchain`), sem alterar nada. Não entrei no servidor da Apex.

## Situação em 22/12/2026
**A estrutura começou, com o sim do Guilherme.** O código está em `~/Desktop/whatsapp-langchain-churrasco` e no repositório privado `hub3ps/churrasco-da-elite`, `main` (22/12). Ainda não está no ar. Kapso, Genspark e Apex não foram tocados.

| Parte | Situação |
|---|---|
| Banco: pedidos, histórico, preços e orçamentos | pronto e testado |
| Painel: funil em quadro, ficha do pedido, orçamento e preços | pronto e testado no navegador, com dados de exemplo |
| Entrada do formulário do site direto no banco | pronta no servidor; o formulário novo do site fica para depois |
| Telefone e fuso de Portugal | pronto |
| Agente do Lucas | testado com modelo real em 4 conversas simuladas em 22/12; menus de 2027 e 2028 já nas instruções; falta o Lucas aprovar o tom |
| Supabase | código adaptado e testado num banco que imita as restrições dele; no ar e ligado ao painel local |

**Decisões do Guilherme em 22/12:** banco no Supabase, porque ele quer ver as tabelas; projeto separado no servidor, sobre a mesma base; a planilha sai do fluxo depois; o formulário do site fica só mapeado.

**Supabase criado em 22/12:** projeto `churrasco-da-elite` (`fpvxcvmabymcaumzolru`), Frankfurt, plano gratuito, 0 por mês. Tabelas criadas pelo Guilherme no mesmo dia e conferidas: 33 da base mais 4 da memória da conversa, todas fechadas para a chave pública. O painel local já usa esse banco. O `circulo-oracao` ficou como estava. Depois disso, o CRM foi para um grupo próprio no banco (`crm`: pedidos, histórico, orçamentos, preços e fichas), a ficha do cliente ganhou as abas Dados, Eventos e Conversa, e os textos da clínica saíram do painel. Os campos da ficha ainda precisam da confirmação do Lucas. Para abrir a vaga, o `hub3ps-ads-ops` foi pausado a pedido dele. Uma rotina ainda gravava lá às 03h, com dados do Google Ads parados em 22/07/2026, e vai passar a falhar. Antes de ir ao ar, rever o plano pago: o gratuito pausa quando fica parado.

**Telas do painel, decisão do Guilherme em 22/12:** entram todas as da Apex, menos a agenda "a princípio". Hoje, Encaminhamentos, Lembretes e Campanhas já estão adaptadas a eventos. Horários e Pagamento ficaram fora: um só serve à agenda, o outro cobra sessões em reais pela InfinitePay. A "Agenda de eventos" da lista abaixo fica suspensa. Os lembretes estão desligados, com textos nossos à espera do Lucas. Template e campanha só saem depois de ligar o número na API oficial.

**TOPHAWKS:** assinatura ativa, confirmada pelo Guilherme em 22/12. A licença exige repositório privado e crédito visível.

**Falta confirmar:** os preços com o Lucas: enquanto a tabela não estiver marcada como conferida no painel, a IA não diz valor.

**Falta construir:** menu em PDF como primeira mensagem, PDF do orçamento, retomada de quem não respondeu e reaproveitamento do texto fixo.

## Resposta
**Dá para replicar.** Aproveita a parte difícil (WhatsApp oficial, conversa, painel, atendimento humano, mensagens prontas). Não é copiar e ligar: o CRM não existe, o orçamento não existe e a base foi escrita para uma clínica no Brasil.

## O que aproveita
API oficial da Meta junto com o aplicativo do celular, histórico do celular, áudio e imagem, memória, ritmo humano de envio, tela de conversas com assumir e devolver, ficha do cliente, mensagens prontas, campanhas com autorização, avisos à equipe, Google Agenda, horários, logo e ligar ou desligar a IA pelo painel.

> As tabelas abaixo são o retrato de antes da construção.

## O que precisa de ajuste antes de atender em Portugal
| Achado | Efeito se não mexer |
|---|---|
| O cadastro recusa telefone de Portugal (testado: `+351` com 9 dígitos volta vazio) | cliente português sem ficha |
| Número espanhol vira brasileiro (testado: `+34…` virou `+5534…`) | ficha com telefone de outra pessoa |
| Fuso fixo em São Paulo, na agenda e na noção de "hoje" da IA | 3 horas de erro |
| O envio pela API oficial só manda texto | menu e orçamento em PDF não saem |
| O texto fixo da IA é cobrado inteiro a cada chamada, sem reaproveitamento | com o tamanho de hoje, cerca de 300 US$ por mês em vez de 43 |
| Agenda por sessão com profissional, pacotes, CPF e InfinitePay | não serve para eventos |

## O que construir
1. **CRM em quadro**, com as etapas do funil: Novo, Em atendimento, Menu enviado, Orçamento enviado, Reunião marcada, Negociação, Fechado (sinal pago), Evento realizado, Pós-evento, e Perdido com motivo. Cada cartão com data, local, pessoas, valor, origem do lead, próximo passo e conversa
2. **IA move o cartão** conforme a conversa, e a equipe corrige à mão
3. **Orçamento:** conta e PDF, com a tabela de preços editável no painel em vez de escrita em três lugares
4. **Agenda de eventos:** até 3 por dia, com aprovação do Lucas acima disso
5. **Follow-up por etapa:** 1, 3 e 7 dias, com parada automática quando o cliente responde. Substitui as rotinas do Claude
6. **Entrada do formulário novo do site**, direto no CRM e com a IA chamando no WhatsApp já com o menu, sem repetir perguntas (pedido do Guilherme em 22/12, detalhe no [[2026-12-22-fluxo-atual-passo-a-passo|fluxo passo a passo]])
7. **Venda de volta para a Meta:** sinal pago vira `Purchase` com valor, para saber qual anúncio vendeu
8. **Pós-evento:** pedido de avaliação e reativação
9. **Painel do funil:** leads, orçamentos, reuniões, fechados, valor e perda por motivo

## Custo por mês
| Item | Hoje | Novo |
|---|---|---|
| Kapso, plano | 23 € | 0 |
| IA | 40 € | cerca de 40 €, igual a hoje, com o reaproveitamento ligado |
| Mensagens da Meta | 3 € | 3 €, sobe quando as que falham passarem a chegar |
| Claude, Genspark e Base44 | 89 €, preço de tabela | 0, se o Lucas cancelar os três |
| Servidor próprio (Hostinger, 8 GB, preço de renovação) | 0 | 14 € |
| **Total** | **cerca de 155 €** | **cerca de 57 €** |

- **Economia:** perto de 100 € por mês no melhor caso. Se ele ficar com o Claude e o Genspark para uso próprio, perto de 55 €
- Falta confirmar os planos dele. O custo de IA novo é estimativa e só se mede em teste
- Não inclui a manutenção da Hub3Ps

## Como montar
- **Instalação separada da Apex**, com servidor, banco e painel próprios (é a regra da base, ADR 0015). Servidor na Europa, por causa dos dados dos clientes portugueses
- **Mesmo repositório, agente novo** (`churrasco`) ao lado do da clínica: correção no WhatsApp serve aos dois. Trabalhar em ramo separado, porque a Apex lança em janeiro
- **O número `936 608 889` muda por último.** Até lá a Kapso segue no ar e o teste roda em outro número

## Fases
| Fase | Entrega | Trava |
|---|---|---|
| 1 | Telefone, fuso, PDF e reaproveitamento do texto; CRM em quadro com o formulário do site entrando | nada, dá para começar |
| 2 | IA do Lucas: regras, menus, agenda de eventos e orçamento | acesso ao Base44 e preços confirmados pelo Lucas |
| 3 | Follow-up por etapa, mensagens prontas aprovadas e pós-evento | pagamento da conta do WhatsApp e aprovação da Meta |
| 4 | Teste com o Lucas em outro número, depois a virada do número | aprovação do Lucas |

**Esta semana:** fechar o desenho, os acessos e começar a fase 1. Virar o número esta semana não é seguro: dezembro é alta temporada dele e a base ainda não atendeu cliente real nem na Apex.

## Decisões do Guilherme
1. Aprovar o caminho (mesma base, instalação separada, começando pelo CRM)
2. Cobrança: o acordo atual é 350 € por mês sem setup até 12/02/2027. Definir se este projeto entra nele ou é à parte
3. Quem paga o servidor e a IA
