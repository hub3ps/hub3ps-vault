---
tipo: log
autor: claude
---
# Log

A entrada mais recente fica no topo, uma por sessão de trabalho.

### 2026-12-21 · Report dos anúncios de dezembro e modelo fixo
- **O que fiz:** montei o report de 01 a 21/12 para o grupo e salvei o modelo, para repetir sempre igual.
- **Resultado em:** [[report-dsmuaythai]]
- **O que achei:** seguidores a US$ 0,65 (US$ 35,64, 55 seguidores) e aula agendada a US$ 26,24 (US$ 157,44, 6 aulas). A campanha de seguidores não teve gasto de 01 a 15/12.
- **Decisão do Guilherme:** toda aula agendada conta como resultado do tráfego, venha de onde vier, por enquanto.
- **Enviado:** no grupo "DS Muay Thai - Marketing", em 21/12, pelo número da agência, com o OK do Guilherme. No grupo, em 16/12, ele avisou o David que os números iriam toda semana e propôs a reunião do Gymdesk, sem data marcada até a última mensagem.
- **Rotina:** o Guilherme pediu o envio automático toda segunda, com a semana anterior, sem aprovação. Agendada como `report-dsmuaythai`, às 9h30 de Brasília; o primeiro envio é em 28/12, com 21 a 27/12.

### 2026-12-16 · Aviso do recesso de fim de ano nas páginas
- **O que fiz:** incluí na LP de trial e na página da bio o aviso do recesso, com as datas do David de 24/11: última aula em 23/12, fechado de 24/12 a 03/01, volta em 04/01. Some sozinho em 04/01, hora de Boston. Gerei a versão de publicação, testei em computador e celular e simulei a data de sumir.
- **O que achei:** o site principal (`dsmuaythaisquad.com`) é WordPress, com o designer da academia, e não temos acesso registrado. Deixei o código pronto em [[08-tarefas/notas/dsmuaythai - Aviso do recesso no site principal, com o designer|tarefa do site principal]].
- **Publicado:** no ar em trial e bio em 16/12, com o OK do Guilherme (commit `67e0c6f`).
- **Próximo passo:** mandar o código ao designer do site principal. Depois de 04/01, apagar o bloco do código.

### 2026-12-16 · Prévia da LP com reserva pelo Gymdesk, para a reunião com o David
- **O que fiz:** montei uma cópia da LP com calendário próprio, que lê os horários ao vivo do Gymdesk, e criei lá a agenda separada `Trial Classes (preview)`, com 4 turmas a partir de 04/01. Nada do David foi editado, e a LP no ar segue com o Calendly.
- **Resultado em:** [[04-clientes/dsmuaythai/entregas/2026-11-30-proposta-trial-no-gymdesk|proposta de levar o trial para o Gymdesk]], seção "Prévia para a reunião"
- **O que achei:** a página pode disparar os mesmos eventos que o Calendly mandava, o que evita mexer na campanha. O formulário do cartão é do Gymdesk e só muda de cor nas configurações dele.
- **Próximo passo:** mostrar na reunião e decidir os pontos da pauta. Depois, manter ou apagar a agenda da prévia.

### 2026-12-16 · Teste do Gymdesk: reserva paga e aviso de conversão funcionaram
- **O que fiz:** li na ajuda do Gymdesk como cobrar só de não aluno e mostrar a reserva só no widget, e refiz o teste para não tocar em nada que o David montou: agenda nova, uma aula de US$ 1, apagada no fim.
- **Resultado em:** [[04-clientes/dsmuaythai/entregas/2026-11-30-proposta-trial-no-gymdesk|proposta de levar o trial para o Gymdesk]]
- **Etapa A feita, com o OK do Guilherme:** criei a agenda `TEST Hub3Ps` e a aula `TEST, do not book` (20/12, 7h, US$ 1). O widget numa página local chega ao formulário de cartão para não aluno. Nada do David foi editado.
- **O que achei:** existe a aba "Manual Payment", que sugere reservar sem pagar no ato, e não achei onde desligar.
- **Etapa B feita:** o Guilherme reservou pagando US$ 1. O aviso de conversão chegou à página, a reserva e o lead entraram, e o e-mail de confirmação chegou.
- **Problema novo:** a conta do Gymdesk está no fuso de Chicago; o convite de agenda do aluno sai 1 hora atrasado em Boston.
- **Limpeza feita:** reserva cancelada com pedido de estorno; lead, aula e agenda de teste apagados. A grade do David está igual.
- **Próximo passo:** o Guilherme leva os pontos pendentes à próxima reunião com o David, em vez de mandar por mensagem. Pauta em [[08-tarefas/notas/dsmuaythai - Reunião com o David Gymdesk no lugar do Calendly|tarefa da reunião]]. Nada mudou no Calendly nem na campanha.

### 2026-11-30 · Pesquisa do Gymdesk, o sistema novo do David
- **O que fiz:** pesquisei se o Gymdesk substitui o Calendly no trial pago e o que ele acrescenta no controle (lembretes, faltas, funil até virar aluno, tracking no Meta).
- **Resultado em:** [[04-clientes/dsmuaythai/fontes/2026-11-30-gymdesk|2026-11-30-gymdesk]]
- **Conta consultada:** no mesmo dia, só leitura, pelo login do Gustavo no Chrome. Já existe o plano 3 Day Trial a $29,99 e o pagamento está ativo, mas nenhuma aula está aberta para reserva online, não há automação nem lead, e o site Gymdesk não está publicado. Detalhes na nota.
- **Proposta:** [[04-clientes/dsmuaythai/entregas/2026-11-30-proposta-trial-no-gymdesk|proposta de levar o trial para o Gymdesk]], com o que está confirmado e o teste que falta. Faturamento não dá para ler: o login do Gustavo não tem acesso às páginas de cobrança.
- **Próximo passo:** OK do David para o teste de reserva paga. Nada mudou na campanha, no Calendly nem no Gymdesk.

### 2026-11-27 · Documentos de texto migrados do repo para o vault
- **O que fiz:** movi para cá os 10 documentos em texto de `clients/dsmuaythai/` do `agencia_marketing`: briefing, marca, acervo de fotos, histórico da conta Meta até agosto, extração do site, avaliações do Google, análise e estrutura da LP, avaliação do vídeo de depoimentos e o README antigo. Cada um ganhou frontmatter com `origem`, e os links entre eles viraram links do vault. No repo ficou um ponteiro de 2 linhas no lugar de cada um, e o README da pasta passou a descrever só o código.
- **Resultado em:** [[04-clientes/dsmuaythai/cliente|cliente]], seção "Onde está cada coisa"
- **O que ficou no repo:** o código (LPs, hub, artes em HTML, `ferramentas/`), os README de `lps/trial-lp/` e `comercial/instagram/stories/`, que descrevem pasta de código, e os binários, que vão para o Drive pela central.
- **Próximo passo:** as skills de criativo procuram `clients/<slug>/brief.md` e `brand.md` e agora encontram o ponteiro; conferir na próxima vez que rodarem.

### 2026-11-24 · Feriados bloqueados no Calendly
- **O que fiz:** com o OK do Guilherme, bloqueei pelo MCP do Calendly, no evento `Muay Thai Trial Classes – $29.99`, o Thanksgiving (26/11) e o recesso de 24/12 a 03/01, conforme o aviso do David de 24/11. Sexta e sábado já ficam fechados toda semana, então 27 e 28/11 não precisaram de bloqueio. Copiei as regras e os bloqueios antigos sem mudança.
- **O que achei:** conferido na API, não há horário em 26/11 nem de 24/12 a 03/01; 23/12 e 04/01 seguem abertos. Efeito colateral: o evento deixou de seguir a agenda "Working hours" e passou a ter agenda própria, com as mesmas regras. Mudança futura em "Working hours" não chega mais a ele; ajuste de horário passa a ser no evento.
- **Google:** o Guilherme cadastrou o horário especial no Perfil da Empresa em 24/11: fechado em 26 e 28/11 e de 24/12 a 03/01, e 27/11 só das 18:00 às 20:30. Conferi pelo print. Estava pendente de revisão do Google.
- **Próximo passo:** nenhum.

### 2026-11-16 · IG-03 no ar na campanha de Tráfego
- **O que fiz:** conferi na API o conjunto e o anúncio que o Guilherme publicou pelo Gerenciador. Atualizei a ficha do Tráfego, a fila de Reels e o kanban.
- **Resultado em:** [[seguidores-frio-perfil-trafego]] e [[2026-11-11-reels-para-seguidores]]
- **O que achei:** conjunto `... | Visita ao perfil | IG-03` ativo, US$ 7/dia, visita ao perfil, MA, sem `Seguidores IG`. Anúncio `IG-03 | Reels | Holding pads parte 2` em análise, com o post certo (Dcgku5WBbIj) e botão de ver perfil. A campanha passou a US$ 14/dia. O conjunto novo saiu sem Advantage+ e com 18 a 55 fixos; o do IG-02 usa Advantage+.
- **Próximo passo:** conferir a aprovação do IG-03 em 17/11; o conjunto do IG-03 fica sem Advantage+, por decisão do Guilherme. Com o OK dele, renomeei o conjunto original para `... | Visita ao perfil | IG-02`, conferido na API.

### 2026-11-16 · Fim do teste de seguidores e IG-03 na fila do Tráfego
- **O que fiz:** conferi na API que o Guilherme pausou a campanha de Engajamento em 16/11 e li o resultado do teste. Preparei a subida do IG-03 (Holding pads parte 2) na campanha de Tráfego. O Guilherme decidiu que cada anúncio ganha conjunto próprio, duplicado do atual.
- **Resultado em:** [[seguidores-frio-perfil-engajamento]] e [[seguidores-frio-perfil-trafego]]
- **O que achei:** de 11 a 16/11, Engajamento a US$ 2,78 por seguidor (US$ 36,09, 13 seguidores) e Tráfego a US$ 0,90 (US$ 38,70, 43). O anúncio de visita ao perfil não se cria pela API nesta conta, então o IG-03 sobe pelo Gerenciador.
- **Próximo passo:** o Guilherme duplica o conjunto com o IG-03 no Gerenciador; eu confiro na API e marco a fila.

### 2026-11-16 · Revisão dos Reels dos últimos 3 meses para seguidores
- **O que fiz:** listei pelo MCP da Meta os posts do perfil de 16/08 a 16/11: 13 Reels. Propus 6 candidatos novos, além dos 5 da fila de 11/11 que caem na janela.
- **Resultado em:** [[2026-11-11-reels-para-seguidores]]
- **Decisão:** o Guilherme manteve a fila de 11/11 como está; os candidatos não entraram.
- **Próximo passo:** nenhum. Nada muda nas campanhas durante o teste, que vai até 25/11.

### 2026-11-12 · IG-02 do Engajamento aprovado e entregando
- **O que fiz:** conferi na API e no MCP, só leitura, as duas campanhas de seguidores. O `IG-02 | Reels | Holding pads` da campanha de Engajamento saiu da análise e está ativo. As duas campanhas e os dois conjuntos seguem ativos a US$ 7/dia.
- **Resultado em:** [[seguidores-frio-perfil-engajamento]]
- **O que achei:** parcial de 11 e 12/11, Engajamento com US$ 6,15 e 1 seguidor, Tráfego com US$ 8,43 e 6. Amostra pequena demais para ler. O campo de seguidores (`instagram_profile_follow_v2`) volta vazio pela Marketing API direta; só o MCP traz o número.
- **Próximo passo:** primeira leitura do teste em 14/11.

### 2026-11-11 · Teste de seguidores: Engajamento contra Tráfego
- **O que fiz:** abri a campanha `Seguidores | Frio | Perfil | Engajamento`, mesma verba (US$ 7/dia) e mesmo público frio de Massachusetts da de Tráfego, para comparar o custo por seguidor. A de Tráfego ganhou o quarto campo `| Tráfego`. Montei a fila de 7 Reels aprovada pelo Guilherme; nenhuma das duas gira criativo por ora. Conjunto e anúncio foram renomeados pelo MCP e conferidos na API.
- **Resultado em:** [[seguidores-frio-perfil-engajamento]], [[seguidores-frio-perfil-trafego]] e [[2026-11-11-reels-para-seguidores]]
- **O que achei:** a API não cria visita ao perfil nesta conta ("Ad account isn't eligible for Profile Visit ads"), mas o Gerenciador cria. Errei ao concluir que a conta não podia: o Guilherme montou conjunto e anúncio no Gerenciador, e a API só renomeia e lê. A primeira campanha que criei (`120260260783360386`) ficou arquivada; a que roda é a `120260262685740386`, recriada pelo Guilherme.

### 2026-11-11 · Campanhas renomeadas para o padrão novo de nomes
- **O que fiz:** renomeei as duas campanhas atuais no Ads Manager, pelo MCP da Meta, no [[03-processos/convencoes|padrão novo]] decidido pelo Guilherme hoje: `Agendamento | Quente | Aula experimental` e `Seguidores | Frio | Perfil`, com os conjuntos, os anúncios (`VID-01`, `IG-01`, `IG-02`) e os dois públicos do Instagram (`Engajou IG 365d`, `Seguidores IG`). A edição entrou direto, sem rascunho e sem pausar nada. Conferi na API: o IG-01 segue pausado, e o IG-02 e o VID-01 seguem ativos. As fichas ganharam os nomes novos de arquivo e a configuração de hoje.
- **Resultado em:** [[agendamento-quente-aula-experimental]] e [[seguidores-frio-perfil-trafego]]
- **O que achei:** o conjunto ativo do agendamento inclui, na API, quem engajou com o perfil em 365 dias e os seguidores, com local EUA. O Guilherme achava que era só de seguidores; ele decidiu manter a configuração e renomear o conjunto pelo que ela é, `Engajou IG 365d e seguidores | EUA | Escolheu o dia`, conferido na API. O hub troca o texto dos dois Reels impulsionados; a correção fica para o hub novo, por decisão do Guilherme. A ficha do agendamento dizia "pausada", mas a campanha voltou em 05/11.
- **Próximo passo:** corrigir o texto dos Reels no hub novo.

### 2026-11-04 · Migração do DS Muay Thai para o vault
- **O que fiz:** criei a nota do cliente, o kanban, este log e as fichas das duas campanhas recentes. As fontes foram a `origin/main` do `agencia_marketing` (nenhuma branch tem trabalho deste cliente fora dela), o plano do hub e a API da Meta. Conferi que as 4 páginas estão no ar. O repo ficou intocado.
- **Resultado em:** `04-clientes/dsmuaythai/`
- **O que achei:** a campanha de agendamento está pausada desde 27/10 (pausa do Gustavo, segundo o log de atividades), e só a de seguidores roda. A verba de seguidores está a US$ 7/dia, enquanto o plano diz US$ 9. O README do cliente no repo parou em 22/09. A pasta local "Reposicionamento IG" está fora do git.
- **Próximo passo:** o Guilherme decide a campanha de agendamento.

## Histórico anterior ao vault
Resumo do plano do hub, do README e dos commits no `agencia_marketing`.

- **30/10/2026:** e-mail da LP passa a ser o da recepção. A bio do Instagram deixa de citar o perfil pessoal do David.
- **27/10/2026:** campanha de agendamento pausada pelo Gustavo, às 15h58.
- **23/10/2026:** a página passa a enviar a aula paga ao pixel. O hub passa a contar agendamentos direto do Calendly, que registrou 9 aulas pagas desde 29/09.
- **21/10/2026:** grade de terça e quinta corrigida na LP e no destaque Adults, a partir de um áudio do David de 19/10.
- **13/10/2026:** campanha de seguidores no ar e hub publicado em `dsmuaythai.hub3ps.com`. A conta foi liberada no MCP da Meta.
- **09/10/2026:** página da bio no ar em `bio.dsmuaythaisquad.com`.
- **07/10/2026:** reposicionamento do Instagram: bio nova, destaques reduzidos de 11 para 3, fixados em vídeo e stories com a grade, tudo num simulador do perfil.
- **29/09/2026:** campanha de agendamento nova, otimizando para "Escolheu o dia". O público aberto parou em 02/10, e desde então a campanha fala com quem engajou no Instagram.
- **22/09/2026:** LP de trial aprovada. Ela foi ao ar em `trial.dsmuaythaisquad.com` antes da campanha de 29/09 (TODO: a data exata).
- **17/09/2026:** três conversões personalizadas do Calendly criadas.
- **16/09/2026:** primeira rodada de respostas do David: alunos, anos de academia, remarcação e grade.
- **01/09/2026:** diagnóstico: 43% dos cliques chegam ao Calendly, mas só 0,4% agendam. Daí a decisão de uma LP dedicada ao trial.
- **Agosto/2026:** a campanha passa a otimizar para agendamento e fecha 5 agendamentos, a US$ 72,08 cada.
- **Março/2026:** os anúncios passam a levar para o Calendly. Antes, iam para o Messenger.
- **26/08/2025:** início da parceria e primeiros anúncios.
