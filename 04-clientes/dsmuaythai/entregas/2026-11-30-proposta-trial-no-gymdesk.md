---
tipo: entrega
cliente: dsmuaythai
atualizado: 2026-11-30
autor: claude
status: rascunho, falta o teste e o OK do David
---
# Proposta: levar a aula experimental do Calendly para o Gymdesk

Base: [[04-clientes/dsmuaythai/fontes/2026-11-30-gymdesk|2026-11-30-gymdesk]], com consulta só de leitura na conta do David em 30/11.

## Por que
- Corta a mensalidade do Calendly: o Gymdesk o David já paga.
- O trial passa a viver no mesmo sistema da matrícula. Dá para ver quem agendou, quem foi, quem faltou e quem virou aluno, por canal.
- Lembrete, aviso de falta e follow-up automáticos, que hoje não existem.

## O que está confirmado (visto na conta ou no código)
1. **Pagamento ativo** no Gymdesk (provedor Forward, base do Gymdesk Payments), com cartão e débito bancário.
2. **Plano "3 Day Trial" a $29,99** já existe. A oferta da LP é "3 aulas por $29,99", e o plano é de 3 dias: precisa alinhar.
3. **Aula pode virar reservável** ("Available for booking"), com visibilidade "site / widget only".
4. **Widget externo pronto** (`gym A1dKV`, `form lQ3wv`). O código do widget repassa UTMs e `fbclid` e roda o código de conversão **na página que hospeda o widget**. Então o pixel dispara em `trial.dsmuaythaisquad.com`, domínio que as conversões personalizadas aceitam.
5. **Reserva vira lead com status "Booked"**, confirmação por e-mail para todos, prazo de 12 h antes da aula.
6. **Google Agenda** pode receber as reservas.

## O que só um teste confirma (e por que não deu para ver)
1. **Cobrar $29,99 na reserva de quem não é aluno.** A ajuda descreve "Charge Everyone" com taxa por sessão, mas essas opções só aparecem depois de marcar a aula como reservável, o que seria alteração. Há ainda um aviso no botão de preço extra ("To add additional pricing options, please update your branded app"), que pode limitar as opções.
2. **O evento chegar ao pixel** numa reserva real.
3. **PayPal não existe** no Gymdesk. Quem paga por PayPal no Calendly hoje perde a opção.

## Teste proposto (precisa do OK do David, porque altera o Gymdesk)
1. Criar uma aula de teste escondida ("site / widget only"), com taxa de $29,99.
2. Embutir o widget numa página de teste nossa sob `dsmuaythaisquad.com`, com o pixel e o código de conversão.
3. Reservar com cartão real e estornar ("Refund paid bookings" existe no cancelamento).
4. Conferir: cobrança, lead "Booked", e-mail de confirmação e o evento no Gerenciador de Eventos.

## Migração, se o teste passar
1. **Gymdesk:** abrir para reserva só as aulas de iniciante que o Calendly oferece hoje, com limite de vagas de trial por aula. Ligar lembrete por e-mail e e-mail de falta. Configurar o número de SMS, que hoje não existe (o lembrete por SMS está ligado mas não sai). Criar 2 automações: quem foi recebe a oferta de matrícula; quem faltou recebe convite para remarcar.
2. **LP:** trocar o popup do Calendly pelo widget e disparar `Schedule` no pixel.
3. **Campanha:** trocar o evento de otimização de `invitee_meeting_scheduled` para o novo evento, no mesmo dia da troca da LP. O aprendizado recomeça. Só com o OK do Guilherme.
4. **Hub:** `ferramentas/montar-hub.py` conta agendamento pelo Calendly. Passa a contar pelo Gymdesk ou pelo pixel.
5. **Calendly:** manter umas 2 semanas para quem já agendou, depois cancelar.

## Custos que faltam
- O plano atual do Calendly, para saber a economia.
- O custo do SMS no Gymdesk.
