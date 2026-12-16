---
tipo: entrega
cliente: dsmuaythai
atualizado: 2026-12-16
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

## O que a ajuda do Gymdesk confirma (lido em 16/12)
A opção de reserva de uma aula tem os campos que o trial precisa ([booking](https://docs.gymdesk.com/en/help/docs/booking)). O exemplo da própria ajuda é uma aula experimental no widget do site.
- **Fee:** Free Booking, Charge Everyone, **Non-Members** (cobra só quem não é aluno) ou Website Booking. O preço é por opção de reserva.
- **Others can book for free:** aluno reserva sem pagar, não aluno paga.
- **Visibility:** **Website only** mostra a opção só no widget do site.
- **Capacity:** limite de vagas por aula.
- **Save booking as a lead:** a primeira reserva entra como lead.

## O que só um teste confirma
1. **O pagamento na prática**, na conta do David: se o cartão é cobrado no ato. A ajuda fala em fatura enviada na confirmação para quem sai da lista de espera.
2. **O aviso ao pixel.** A ajuda diz que a página recebe o evento `gymdesk:conversion` a cada reserva. Esse nome não aparece no `widgets.js` público, conferido em 30/11 e 16/12; o arquivo só roda um código que vem do formulário de reserva. Falta ver chegar.
3. **PayPal não aparece** na lista de pagamentos do Gymdesk. Os 5 agendamentos de dezembro (até 14/12) passaram pelo PayPal do Calendly.

## Teste proposto, isolado (revisto em 16/12, precisa do OK do David)
Nada do que o David montou é editado: só se cria coisa nova, e no fim ela é apagada.
1. **Agenda nova**, separada, `TEST Hub3Ps`, visível só no site / widget e sem marcar como padrão. Nenhum site da DS usa o Gymdesk hoje (conferido em 16/12). A aula pode aparecer na página `ds-muay-thai-squad.gymdesk.com/book`, que abre por link direto.
2. **Uma aula só nessa agenda**, sem repetição, `TEST, do not book`, 1 vaga, fora da grade pública, sem controle de presença, cobrança de não aluno a **US$ 1**.
3. **Etapa A, sem pagar:** abrir o widget numa página local, escolher a aula como visitante e parar na tela do cartão. Confirma preço, campos e formas de pagamento.
4. **Etapa B, pagando US$ 1:** o Guilherme digita o próprio cartão e reserva. A página local mostra se o evento chega. Sem pixel real, para não sujar a conta de anúncios.
5. **Limpeza:** cancelar a reserva, apagar o lead de teste, a aula e a agenda. Conferir que a grade está igual à de antes.

**O que sobra ou aparece para o David:** um e-mail de nova reserva (a conta avisa instrutor e academia), o registro do pagamento de US$ 1 e, talvez, do estorno. O login do Gustavo não abre as páginas de cobrança, então o estorno pode depender do David.

## Resultado da etapa A, sem pagar (16/12)
**Criado no Gymdesk, para apagar no fim:** agenda `TEST Hub3Ps` (id 39272, só site / widget, avisos desligados) e a aula `TEST, do not book` (domingo 20/12, 7h, 1 vaga, US$ 1 só para não aluno). Nada do David foi editado: grade de 13 a 19/12 igual à de antes, nenhuma reserva e nenhum lead criados.
- **Passou:** o widget embutido numa página nossa mostra a aula e o preço, pede nome, e-mail e telefone e chega ao formulário de cartão para um visitante.
- **Passou no código, falta ver numa reserva real:** ao concluir, o widget manda para a página de fora a mensagem `gymdesk-conversion` (`kind: booking`). O evento `gymdesk:conversion` da ajuda dispara dentro do quadro do Gymdesk; o `widgets.js` público não o repassa. Na LP, basta escutar a mensagem e conferir a origem.
- **Problema:** ao lado do cartão há a aba **Manual Payment** ("Please provide payment before you show up"), que sugere reservar sem pagar no ato. Não há opção para desligar nas configurações de reserva nem no formulário. Pode estar em Settings > Billing, que o login do Gustavo não abre. Confirmar com o David ou com o suporte do Gymdesk antes de migrar.
- **Detalhe:** o visual padrão do widget é escuro e pouco legível. `attr-theme="light"` no código não mudou nada (testado). As cores parecem vir de Website > Settings, configuração do David: só com o OK dele.
- **Detalhe:** numa das tentativas o widget voltou ao passo 1 ao escolher o horário; na segunda foi normal. Testar no celular.

## Migração, se o teste passar
1. **Gymdesk:** abrir para reserva só as aulas de iniciante que o Calendly oferece hoje, com limite de vagas de trial por aula. Ligar lembrete por e-mail e e-mail de falta. Configurar o número de SMS, que hoje não existe (o lembrete por SMS está ligado mas não sai). Criar 2 automações: quem foi recebe a oferta de matrícula; quem faltou recebe convite para remarcar.
2. **LP:** trocar o popup do Calendly pelo widget e disparar `Schedule` no pixel.
3. **Campanha:** trocar o evento de otimização de `invitee_meeting_scheduled` para o novo evento, no mesmo dia da troca da LP. O aprendizado recomeça. Só com o OK do Guilherme.
4. **Hub:** `ferramentas/montar-hub.py` conta agendamento pelo Calendly. Passa a contar pelo Gymdesk ou pelo pixel.
5. **Calendly:** manter umas 2 semanas para quem já agendou, depois cancelar.

## Custos que faltam
- O plano atual do Calendly, para saber a economia.
- O custo do SMS no Gymdesk.
