---
tipo: log
autor: claude
---
# Log

A entrada mais recente fica no topo, uma por sessão de trabalho.

### 2026-12-12 · Desconexão, edições e a sequência do go-live
- **O que foi feito:** fechadas as duas lacunas que faltavam na Coexistência (ADR 0028, merge `4e7839d`). Se o número sair da API (desconectado pelo celular ou desligado pela Meta), o painel mostra uma faixa vermelha em toda tela, com o motivo. Mensagem editada pelo paciente chega à Amanda com o texto novo; mensagem apagada fica registrada sem resposta; o que a equipe edita ou apaga pelo celular é corrigido no painel. CI com 892 testes e 190 de banco; faixa conferida no navegador, no computador e no celular.
- **Decisões do Guilherme (12/12):** o redeploy das ADR 0024, 0026 e 0027 já foi feito; o `MESSAGING_PROVIDER` duplicado foi removido; trocar as três chaves expostas fica para depois; a Hub3Ps escreve o termo LGPD; a Beatriz revisa os textos no fim de semana; pagamento: a Amanda manda o link e confirma, e o paciente paga antes ou na hora (já é o que o sistema faz); saldo de pacote e membership depois da primeira semana de testes; agenda do Matheus, Amanda para todos e chaves da InfinitePay ficam para o último passo.
- **Próximo passo:** redeploy de `api`, `worker` e `frontend` (migração 023); backup (bucket, monitor e serviço); apagar o cadastro 337; escrever o termo LGPD; testes T1 a T14.

### 2026-12-11 · Histórico do WhatsApp para a Amanda
- **O que fiz:** ao conectar o número pela Coexistência, as conversas dos últimos 180 dias do celular passam a ser guardadas no banco, por paciente. A IA faz um resumo curto de cada conversa útil (tratamentos, pacote, preferência de horário, pendências) e a Amanda lê esse resumo quando o paciente escreve. Na conversa do painel aparece o bloco "Antes da Amanda", com o resumo e as mensagens antigas; em Ajustes › WhatsApp, quanto do histórico chegou.
- **Resultado em:** repo `whatsapp-langchain`, ADR 0027, merge `31f3a01`
- **O que achei:** a Meta manda o histórico uma vez só, em até 24h depois de conectar, e só se o celular aceitar compartilhar. Por isso precisa estar no ar antes de conectar o número da Apex. O resumo é por telefone, então trocar de número (o de teste da Hub3Ps pelo da clínica) apaga o histórico do anterior, para nenhum paciente herdar conversa com outra empresa. As mídias antigas não são baixadas, viram só "[foto]" e afins.
- **Próximo passo:** redeploy de `api`, `worker` e `frontend` antes de conectar o número; conferir o campo `history` assinado no app da Meta; teste T13.

### 2026-12-11 · Horário de atendimento pelo painel
- **O que fiz:** aba Ajustes › Horários. A equipe muda o horário de cada dia, cria pausa de almoço e fecha a agenda em feriado e férias. A Amanda passa a dizer o horário salvo e avisa dos dias fechados (sem o motivo). Ao salvar, a tela mostra as sessões já marcadas que ficaram fora, que continuam marcadas.
- **Resultado em:** repo `whatsapp-langchain`, ADR 0026, merge `6f4cae5`
- **O que achei:** a marcação não conferia o expediente nem os bloqueios; quem garantia era a Amanda usar só o que a consulta devolvia. Agora o banco recusa pela conversa; o painel continua podendo encaixar. Sem migração: as tabelas já existiam.
- **Próximo passo:** redeploy de `api`, `worker` e `frontend`; teste T12.

### 2026-12-11 · Pesquisa da Coexistência do WhatsApp
- **O que fiz:** li a doc oficial da Meta (Coexistência e preços, com a tabela em reais) e montei a nota de referência com vantagens, limites, custos e o checklist de cliente novo.
- **Resultado em:** [[whatsapp-coexistencia]]
- **O que achei:** do lado da Meta, a resposta da Amanda é mensagem de serviço: 1.000 grátis por número por mês, depois R$ 0,035; template de utilidade R$ 0,035 (cobrado mesmo dentro da janela desde 01/10/2026); marketing R$ 0,3217; o que a equipe manda pelo celular é grátis. Do nosso lado, três lacunas: o histórico de 180 dias é pedido na conexão mas descartado; o sistema não percebe a desconexão feita pelo celular; edição e exclusão de mensagem não são tratadas.
- **Próximo passo:** Guilherme decidir se corrige as três lacunas. (A primeira, o histórico, foi corrigida no mesmo dia, ADR 0027.)

### 2026-12-11 · Limite de mensagens, limpeza de número e backup fora da VPS
- **O que fiz:** três itens da lista de go-live. Quem passa do limite de mensagens por hora agora recebe um aviso, uma vez por hora, e as mensagens aparecem em Conversas (antes sumiam); o limite padrão subiu para 60. O script de limpeza de número de teste apaga as tabelas novas, ganhou `--manter-cadastro` e `--sql` (para colar no console do EasyPanel). O backup diário vai cifrado para um bucket fora da VPS, com alerta de falha (serviço `backup`, ADR 0025).
- **Resultado em:** repo `whatsapp-langchain`, merges `f8e4c9c`, `6ed83e1` e `aadbadc`
- **O que achei:** o 429 do limite fazia a Meta reenviar a mensagem, que podia entrar horas depois. O script de limpeza podia travar por causa das divergências de agenda. No script de backup, o bash ignorava o erro de um pg_dump dentro de `if`, e o monitor receberia "ok"; corrigido e testado com falha real. O backup foi decifrado e restaurado no banco local (306 cadastros).
- **Próximo passo:** Guilherme criar o bucket (Cloudflare R2), o monitor (healthchecks.io), guardar a senha da cifra no gerenciador e subir o serviço `backup` (passo 8 do DEPLOY); redeploy de `api`, `worker` e `frontend`.

### 2026-12-11 · Ligar e desligar a Amanda pelo painel
- **O que fiz:** levei para o painel o que antes era variável do EasyPanel. Em Ajustes › Amanda há três modos (ligada, em teste, desligada), com confirmação, aviso no topo de toda tela e histórico de quem mudou. As abas Pagamento e Agenda recebem a chave da InfinitePay e a agenda do Google, cada uma com botão de teste, e o número de encaminhamento fica na aba Amanda. Com a Amanda desligada, as mensagens aparecem em Conversas para a equipe.
- **Resultado em:** repo `whatsapp-langchain`, ADR 0024, merge `f96c938`
- **O que achei:** a biblioteca de cifra só existia no ambiente de desenvolvimento e derrubaria a API no deploy; virou dependência de produção. Trocar a agenda do Google geraria alertas falsos de "removido"; agora a troca recria as sessões futuras na agenda nova. Sem nada salvo no painel, tudo continua lendo as variáveis do servidor, então o deploy não muda o que roda.
- **Próximo passo:** redeploy de `api`, `worker` e `frontend`; teste T11.

### 2026-12-10 · Ajustes da reunião de 30/11 com a Beatriz
- **O que fiz:** li a ata do Gemini (e-mail de 30/11) e comparei com o sistema. Construí os ajustes: a sessão é confirmada sem esperar o pagamento, e o link vale até o horário dela; "Pagamento recebido" quando o link é pago; pagamento na ficha, com o botão para marcar à mão; "Pagamentos a conferir" na tela inicial; a sessão que passou sem atualização vira realizada sozinha; a agenda abre a ficha; o opt-in de novidades aparece na ficha. Decisões do Guilherme: o que passa sem pagamento fica "a conferir", nunca pago sozinho, e o link vale até a sessão.
- **Resultado em:** repo `whatsapp-langchain`, ADR 0023, merge `36cc30c`
- **O que achei:** em 01/12 o link de teste falhou por dois motivos, ambos na InfinitePay: a conta não tinha chave Pix, e Pix abaixo de R$ 1,00 não gera QR Code. O teste agora usa `INFINITEPAY_VALOR_TESTE_CENTAVOS=200`. A InfinitePay não tem API pública de extrato, por isso o que é pago fora do link é marcado à mão.
- **Próximo passo:** redeploy de `api`, `worker` e `frontend`; Beatriz revisar os textos novos de pagamento junto com os templates; teste T10.

### 2026-11-19 · Revisão do quadro de tarefas
- **O que fiz:** comparei o quadro com o `ESTADO.md` do repo (17/11). A Fase 6 foi para Feito (virou WA-4b). Quatro tarefas que dependem do Guilherme ganharam `gui`. Criei as tarefas dos testes reais T1 a T9, do go-live com o número real pela API oficial, do logo da Apex e dos fluxos por perfil de lead da Beatriz, e registrei como feito o que entrou em 17 e 18/11. Atualizei o estado e os acessos na nota do cliente.
- **Resultado em:** `08-tarefas/notas/apex - *.md`, `04-clientes/apex/cliente.md`
- **Próximo passo:** testes reais T1 a T9; pedir à Beatriz os fluxos por perfil.

### 2026-11-17 e 18 · Canal oficial, painel novo, templates, lembretes e campanhas
- **O que fiz:** app da Hub3Ps aprovado como Tech Provider; canal oficial e botão Conectar WhatsApp (WA-1 e WA-2), com a instalação da Apex trocada para a API oficial no número Operacional Hub3ps; atendimento pelo painel (WA-3); visual estilo Apple, logo do cliente, menu por tarefa e tela Hoje; templates (WA-4a), lembretes com horário ajustável (WA-4b) e campanhas com opt-in (WA-5).
- **Resultado em:** repo `whatsapp-langchain`, ADRs 0014 a 0022, `ESTADO.md`
- **Próximo passo:** testes reais T1 a T9 listados no `ESTADO.md`.

### 2026-11-04 · Migração do Apex para o vault
- **O que fiz:** criei a nota do cliente, o kanban e este log. As fontes foram o `ESTADO.md` e os docs do repo `whatsapp-langchain` (atualizados em 21/10, sem nada fora da `main`) e o briefing de julho no `agencia_marketing`. Nenhum repositório foi alterado.
- **Resultado em:** `04-clientes/apex/`
- **O que achei:** o `agencia_marketing` parou em 28/07 e ainda fala em "Laura" e em "coleta avançada". O projeto real está no `whatsapp-langchain`, em produção no número de teste, e a agente agora se chama Amanda. O próprio `ESTADO.md` se contradiz sobre a cobrança: numa linha diz que foi ligada em 21/10 com a conta de teste, e em outra que está desligada até chegarem as chaves. Registrei como "testada e à espera das chaves da Apex".
- **Próximo passo:** o Guilherme revisa e define o modelo comercial.

## Histórico anterior ao vault
Resumo do `ESTADO.md`, dos commits do `whatsapp-langchain` e do `agencia_marketing`.

- **21/10/2026:** pagamento antecipado pela InfinitePay (ADR 0012) e depois um link só, com desconto no PIX (ADR 0013): PIX a R$ 220 e cartão a R$ 230, conferidos na página real. Corrigido o nome do paciente no Calendar.
- **13/10/2026:** ajustes de conversa pedidos em 17/09 e 07/10. A atendente vira Amanda, as mensagens da equipe saem literais, o cadastro deixa de pedir endereço e o modelo passa a ser o Claude Sonnet 5.5.
- **07/10/2026:** a Beatriz envia as mensagens padronizadas do atendimento e dois áudios.
- **17/09/2026:** reunião com a clínica, em que a Beatriz pede mensagens mais explicativas. O número tinha sido suspenso e voltou, e a versão do WhatsApp Web foi corrigida.
- **26/08/2026:** agente e painel em produção no número de teste, e os 299 cadastros do Notion migrados para o banco.
- **21/08/2026:** chegam o export de 316 pacientes e a tabela de preços 2026.
- **14 a 27/08/2026:** construção das fases 0 a 5: base, segurança, áudio e imagem, cadastro, agenda, Google Calendar e encaminhamento ao Matheus.
- **28/07/2026:** onboarding do cliente registrado no `agencia_marketing`.
- **27/07/2026:** briefing de 14 blocos e FAQ de 47 itens enviados pelo cliente.
