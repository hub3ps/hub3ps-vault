---
tipo: entrega
cliente: dsmuaythai
atualizado: 2026-12-16
autor: claude
status: teste passou em 16/12, com 3 pontos a resolver antes de migrar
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
**Criado no Gymdesk e já apagado:** agenda `TEST Hub3Ps` (id 39272, só site / widget, avisos desligados) e a aula `TEST, do not book` (domingo 20/12, 7h, 1 vaga, US$ 1 só para não aluno). Nada do David foi editado: grade de 13 a 19/12 igual à de antes, nenhuma reserva e nenhum lead criados.
- **Passou:** o widget embutido numa página nossa mostra a aula e o preço, pede nome, e-mail e telefone e chega ao formulário de cartão para um visitante.
- **Passou no código, falta ver numa reserva real:** ao concluir, o widget manda para a página de fora a mensagem `gymdesk-conversion` (`kind: booking`). O evento `gymdesk:conversion` da ajuda dispara dentro do quadro do Gymdesk; o `widgets.js` público não o repassa. Na LP, basta escutar a mensagem e conferir a origem.
- **Problema:** ao lado do cartão há a aba **Manual Payment** ("Please provide payment before you show up"), que sugere reservar sem pagar no ato. Não há opção para desligar nas configurações de reserva nem no formulário. Pode estar em Settings > Billing, que o login do Gustavo não abre. Confirmar com o David ou com o suporte do Gymdesk antes de migrar.
- **Detalhe:** o visual padrão do widget é escuro e pouco legível. `attr-theme="light"` no código não mudou nada (testado). As cores parecem vir de Website > Settings, configuração do David: só com o OK dele.
- **Detalhe:** numa das tentativas o widget voltou ao passo 1 ao escolher o horário; na segunda foi normal. Testar no celular.

## Resultado da etapa B, com reserva real (16/12, 10h31 de Brasília)
O Guilherme concluiu a reserva de US$ 1 na página de teste e informou que pagou.
- **Passou, aviso de conversão:** a página recebeu a mensagem `gymdesk-conversion` na hora. O evento `gymdesk:conversion`, que a ajuda manda escutar, não chegou. Na LP, escutar a mensagem (`postMessage`) com origem `https://app.gymdesk.com`.
- **Passou, reserva e lead:** entrou em Bookings, e o contato virou lead com status "Booked" e origem "Booking, Main booking form".
- **Passou, e-mail:** a confirmação chegou no mesmo minuto, com convite de agenda. O e-mail não traz valor nem recibo.
- **Não conferido:** o pagamento no Gymdesk. O login do Gustavo não mostra cobrança; quem confirma é a fatura do cartão ou o David.
- **Estorno:** o cancelamento da reserva oferece "Refund booking fees" também neste login.
- **Problema, fuso horário:** a conta está em `America/Chicago`, e a academia fica em Boston (`America/New_York`). O texto do e-mail diz 7h, mas o convite de agenda sai às 8h de Boston. Com a conta assim, o aluno que usa o convite chega 1 hora atrasado. É configuração geral do David (Settings > Gym): mudar só com o OK dele, conferindo antes se a grade mantém os horários.

## Limpeza (16/12)
Reserva cancelada com "Refund booking fees" marcado; lead, aula e agenda de teste apagados. Conferido depois: grade de 13 a 26/12 igual à de antes, nenhuma reserva, nenhum lead, nada de teste na página pública. O Gymdesk não mostrou confirmação do estorno: o Guilherme confere no cartão e, se não voltar, o David vê na parte de cobrança.

## Antes de migrar, resolver
1. Desligar o "Manual Payment", ou aceitar reserva sem pagamento no ato.
2. Corrigir o fuso da conta.
3. Decidir se a falta do PayPal é aceitável.

## Prévia para a reunião (16/12)
**Página:** `clients/dsmuaythai/lps/trial-lp/index-gymdesk.html` no repo `agencia_marketing`, cópia da LP com a reserva pelo Gymdesk. Não publicada e não commitada: o `publicar-lp.py` só lê o `index.html`. Abre com duplo clique, no Chrome.
- **Calendário nosso**, com a cara da LP: Adults, Teens e Kids, mês, dia e horário. Lê os horários e as vagas ao vivo do Gymdesk. O Gymdesk só aparece no passo de dados e cartão, já na aula escolhida (parâmetros `s` e `date`).
- **Pixel:** a página dispara `invitee_event_type_page`, `invitee_select_day`, `invitee_select_time` e `invitee_meeting_scheduled`, os mesmos nomes do Calendly. Se a Meta aceitar esses eventos nas conversões atuais, a campanha não precisa trocar de otimização. Testado com pixel falso; falta conferir no Gerenciador de Eventos na migração.
- **Limite do visual:** o formulário de dados e cartão é do Gymdesk e não aceita CSS nosso. Na prévia ele fica em cinza. Para ficar âmbar, trocar as cores em Website > Settings, com o OK do David.

**Criado no Gymdesk para a prévia, ainda lá:** agenda `Trial Classes (preview)` (id 39273, só site / widget, avisos desligados), com 4 turmas de 10 aulas, a partir de 04/01/2027, 5 vagas, US$ 29,99 só para não aluno: Adults seg e qua às 9h e às 18h, Kids ter e qui às 17h, Teens ter e qui às 18h.
- **Reserva real:** quem concluir o cartão paga US$ 29,99 de verdade. Na reunião, parar antes de "Confirm booking".
- **O David vê** essas turmas na agenda dele em janeiro, na visão "All Schedules". Os alunos não.
- **Ficou de fora** a terça às 19h, que o Calendly oferece hoje: na grade ela é Strength & Conditioning. Decidir com o David.

## Migração, se o teste passar
1. **Gymdesk:** abrir para reserva só as aulas de iniciante que o Calendly oferece hoje, com limite de vagas de trial por aula. Ligar lembrete por e-mail e e-mail de falta. Configurar o número de SMS, que hoje não existe (o lembrete por SMS está ligado mas não sai). Criar 2 automações: quem foi recebe a oferta de matrícula; quem faltou recebe convite para remarcar.
2. **LP:** trocar o popup do Calendly pelo widget e disparar `Schedule` no pixel.
3. **Campanha:** a LP nova dispara os mesmos nomes de evento do Calendly, então a ideia é não mexer na otimização. Conferir no Gerenciador de Eventos no dia da troca.
4. **Hub:** `ferramentas/montar-hub.py` conta agendamento pelo Calendly. Passa a contar pelo Gymdesk ou pelo pixel.
5. **Calendly:** manter umas 2 semanas para quem já agendou, depois cancelar.

## Custos que faltam
- O plano atual do Calendly, para saber a economia.
- O custo do SMS no Gymdesk.
