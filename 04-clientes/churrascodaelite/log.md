---
tipo: log
---
# Log

A entrada mais recente no topo. Uma por sessão de trabalho.

Formato:
### AAAA-MM-DD · <título curto>
- **O que:** 
- **Resultado em:** 
- **Decisões:** 
- **Próximo passo:** 

### 2026-12-23 · Grupo de 22/12, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 22/12, 10h51 a 18h29. Sem áudio e sem imagem. Link de convite do Base44 omitido da fonte
- **Resultado em:** `fontes/2026-12-23-whatsapp-grupo.md`
- **Base44:** o Guilherme pediu o login (10h51), e o Lucas mandou um link de convite (18h29). A rotina não abriu o link
- **Funil:** o Guilherme disse ao Lucas que o funil "já está quase todo pronto", "Com a IA nova" (17h46)
- **Sem resposta no grupo:** saldo do cartão dos anúncios e vídeo antes do menu
- **Decisões:** nenhuma no grupo
- **Próximo passo:** o Guilherme aceitar o convite do Base44, para levar preços, memória e respostas aprendidas para a estrutura nova

### 2026-12-22 · Sistema preparado para o EasyPanel
- **O que:** código no GitHub em repositório próprio e privado, `hub3ps/churrasco-da-elite`, ramificação `main`, separado do da Apex a pedido do Guilherme. Foi sem o histórico e sem os documentos da Apex. As três imagens foram montadas e testadas em modo de produção no computador, com o Supabase
- **Decisões:** Guilherme mandou subir em 22/12. A lista de preços e pendências ele trata com o Lucas em reunião, sem mensagem antes
- **EasyPanel:** projeto `churrasco` criado em 22/12 com `api`, `worker` e `frontend`. O plano grátis só aceita 3 projetos, por isso o `radar-criadores`, parado havia 2 meses, foi apagado de lá com o OK do Guilherme (as chaves dele não foram guardadas; o código segue no GitHub)
- **No ar em 22/12:** painel em `churrasco.hub3ps.com` e API em `churrasco-api.hub3ps.com` (CNAME para `vps.hub3ps.com` na Cloudflare, com proxy, como a Apex; domínio da agência por decisão do Guilherme). WhatsApp em modo simulado, nenhuma mensagem sai
- **Falta:** trocar o login de teste, plano pago do Supabase antes do uso real, publicar a página do menu, ligar o formulário do site e o número do Lucas
- **Envio de WhatsApp:** simulado até ligar o número dele

### 2026-12-22 · Logo do Churrasco da Elite no painel
- **O que:** a logo dele substitui a da Hub3Ps no menu lateral, na tela de entrada e na aba do navegador. Versão com fundo escuro para o modo claro
- **Resultado em:** banco local e Supabase; troca-se em Ajustes › Marca. Pedido do Guilherme, 22/12
- **Atenção:** o arquivo que temos foi recortado de uma foto e tem pouca definição. Pedir ao Lucas o original em vetor ou PNG grande

### 2026-12-22 · Baixar e compartilhar menus pelo painel
- **O que:** na ficha do pedido, a equipa abre a página do cliente, copia o link, baixa o PDF ou abre o WhatsApp com a mensagem escrita, por enviar. Em Menus e preços, cada ano tem um PDF geral marcado como uso interno, que só abre com login no painel
- **Resultado em:** `~/Desktop/whatsapp-langchain-churrasco`. Testado no computador. Nada publicado, sem commit
- **Decisões:** a opção de baixar e compartilhar é para uso interno (Guilherme, 22/12). O cliente continua sem acesso ao menu geral
- **Próximo passo:** publicar a página do menu, porque até lá o link do cliente não abre fora do computador

### 2026-12-22 · Menu enviado com validade de 30 dias
- **O que:** o menu do cliente fica travado com os preços e os pratos do dia em que lhe chegou. A página e o PDF dizem até quando valem. Ao mudar algo no painel, um aviso diz quantos clientes estão no prazo e não mudam, e quantos já passaram dele e mudam logo
- **Resultado em:** `~/Desktop/whatsapp-langchain-churrasco` e `clients/churrascodaelite/site/src/pages/menu.astro`. Testado no computador, dentro e fora do prazo. Nada publicado, sem commit
- **Prazo por cliente:** na ficha do pedido, no Funil, dá para mudar a data de uma pessoa só (Guilherme, 22/12). Com o prazo já acabado, uma data nova devolve os preços que ela recebeu
- **Decisões:** 30 dias por enquanto, editável em Regras; dentro do prazo o valor não muda (Guilherme, 22/12). Quem fechou fica com o preço que fechou, mesmo depois do prazo (escolha técnica, por validar)
- **Próximo passo:** o mesmo das entradas abaixo

### 2026-12-22 · Menus e preços geridos no painel
- **O que:** item próprio no menu lateral, dividido por ano. Em cada ano, os preços por período, os pratos dos três menus, os acompanhamentos e os textos. Ao lado, extras, localidades com deslocação, e regras (taxa de mão de obra, sinal, validade, antecedência). O que se muda vale logo na página do cliente, no PDF e na IA
- **Resultado em:** `~/Desktop/whatsapp-langchain-churrasco` e banco do Supabase. Testado no computador, editando pelo painel. Nada publicado, sem commit
- **Decisões:** toda a gestão dos menus é feita por dentro do painel, numa página fora do funil e com seleção por ano (Guilherme, 22/12)
- **Confirmar com o Lucas:** valores dos extras, da deslocação e da taxa de mão de obra, que estão vazios; e os preços, que continuam por conferir
- **Próximo passo:** o mesmo das entradas abaixo

### 2026-12-22 · O cliente só vê o menu dele, nunca o geral
- **O que:** o PDF geral de 2027 e 2028 saiu do site, da página de obrigado, da IA e do painel. O botão de descarregar e a IA entregam um PDF feito para aquele cliente, com os mesmos valores da página. O sistema corrige o link se a IA o escrever errado
- **Resultado em:** `~/Desktop/whatsapp-langchain-churrasco` e `clients/churrascodaelite/site/`. Testado com clientes fictícios. Nada publicado, sem commit
- **Decisões:** o cliente não tem acesso ao menu geral do ano (Guilherme, 22/12). A página do menu é exclusiva: sem rodapé nem links para o resto do site (Guilherme, 22/12). Os PDFs originais ficam só no Drive, para uso da equipa
- **Próximo passo:** o mesmo da entrada abaixo

### 2026-12-22 · Menu de cada cliente, calculado pelo formulário
- **O que:** as páginas fixas de 2027 e 2028 saíram. Cada cliente tem o seu link, com o nome dele, o evento e os três menus com o total calculado pela data, local, adultos e crianças. Se o pedido muda, a página acompanha. A IA manda esse link e envia o PDF a quem pedir. Porto e norte, e preço por confirmar, aparecem como "Valor a confirmar"
- **Resultado em:** `clients/churrascodaelite/site/src/pages/menu.astro` e `~/Desktop/whatsapp-langchain-churrasco`. Testado no computador com clientes fictícios. Nada publicado, sem commit
- **Decisões:** uma página modelo, preenchida para cada cliente, e não uma por ano (Guilherme, 22/12)
- **Confirmar com o Lucas:** os preços, porque sem isso a página não mostra valores; quais concelhos contam como Porto e norte
- **Próximo passo:** pôr o sistema no ar, ligar o formulário do site a ele (hoje só grava na planilha) e publicar a página

### 2026-12-22 · Menu por link, com o PDF a pedido
- **O que:** página do menu de 2027 e de 2028 no site, com botão para descarregar o PDF; o mesmo botão na página de obrigado, depois do formulário. A IA manda o link primeiro e envia o PDF pelo WhatsApp a quem pedir. O PDF de cada ano troca-se no painel, em Funil › Preços. Os dois PDFs estão no Drive e no banco do Supabase
- **Resultado em:** [pasta no Drive](https://drive.google.com/drive/folders/1jyrbQ0THDQhNwvuvGxlNcvKvGWfMEVAd); site em `clients/churrascodaelite/site/` e IA em `~/Desktop/whatsapp-langchain-churrasco`. Nada publicado, sem commit
- **Decisões:** menu por link, e não PDF na primeira mensagem (Guilherme, 22/12). O PDF do site vai sem a página 16, que tem os dados bancários; o do WhatsApp vai inteiro
- **Confirmar com o Lucas:** se os preços e os PDFs são os atuais, antes de publicar a página
- **Próximo passo:** publicar a página; ligar o número dele à API oficial, aprovar a mensagem na Meta e ligar o envio, que está desligado

### 2026-12-22 · Menus de 2027 e 2028 na IA
- **O que:** baixei os dois PDFs, com o OK do Guilherme. Os menus 1, 2 e 3 têm as mesmas carnes nos dois anos; só mudam os preços, que batem com a tabela do painel. O conteúdo entrou nas instruções da IA nova. Kapso só lida, nada alterado
- **Resultado em:** `~/Downloads/menus-churrasco-da-elite/` no Mac do Guilherme e no Drive; os links dos PDFs estão nas instruções da IA na Kapso, seção "Envio do menu em PDF"
- **Decisões:** testes da IA com modelo barato e só o necessário (Guilherme, 22/12)
- **Confirmar com o Lucas:** se os PDFs são os atuais; se a taxa de mão de obra vale até 20 ou até 19 pessoas, porque o PDF diz as duas coisas
- **Atenção:** a Kapso avisava 0,90 US$ de crédito restante em 22/12. A zero, a IA atual dele para de responder

### 2026-12-22 · Primeira conversa da IA com modelo real
- **O que:** quatro conversas simuladas, com clientes fictícios e sem WhatsApp. Corrigidos: negar ser robô, ficar sem responder, prometer a equipe sem avisar, perguntar o que o formulário já tinha, tom seco
- **Resultado em:** `scripts/simular_conversa.py` em `~/Desktop/whatsapp-langchain-churrasco` (sem commit)
- **Decisões:** chave do OpenRouter só do Lucas, criada pelo Guilherme. Está sem limite de gasto
- **Próximo passo:** conteúdo dos menus de 2027 e 2028; Lucas confirmar preços e tom; pôr limite na chave

### 2026-12-22 · Telas da Apex de volta no painel do Lucas
- **O que:** Hoje, Encaminhamentos, Lembretes e Campanhas entraram no menu, adaptadas a eventos. Lembretes seguem a data do evento e estão desligados. A IA pergunta uma vez se a pessoa aceita novidades, e avisa a equipe no WhatsApp quando precisa dela
- **Resultado em:** `~/Desktop/whatsapp-langchain-churrasco`, ramo `churrasco/crm-de-eventos` (sem commit); [[entregas/2026-12-22-plano-atendimento-novo|plano]]
- **Decisões:** entram todas as telas da Apex, menos a agenda (Guilherme, 22/12). Horários e Pagamento ficaram fora por só servirem à agenda
- **Próximo passo:** Lucas aprovar os textos dos lembretes e dar o número que recebe os avisos; chave de IA só dele para testar a conversa

### 2026-12-22 · CRM no Supabase e ficha de cliente
- **O que:** banco no Supabase conferido e ligado ao painel; CRM em grupo próprio (`crm`); ficha do cliente com Dados, Eventos e Conversa; textos da clínica fora do painel
- **Resultado em:** `~/Desktop/whatsapp-langchain-churrasco`, ramo `churrasco/crm-de-eventos` (sem commit); [[entregas/2026-12-22-plano-atendimento-novo|plano]]
- **Decisões:** CRM separado no banco; cadastro de cliente próprio do Lucas, diferente do da Apex
- **Próximo passo:** chave de IA só do Lucas para testar a conversa; ele confirmar os campos da ficha e os preços

### 2026-12-22 · Estrutura da IA e do CRM, primeira versão local
- **O que:** adaptei a base da Apex para o Lucas: banco de pedidos, funil em quadro, orçamento, preços e primeira versão do agente. Nada publicado, nada ligado ao WhatsApp
- **Resultado em:** `entregas/2026-12-22-plano-atendimento-novo.md`, seção Situação
- **Decisões:** Supabase no lugar do banco em Docker; formulário do site só mapeado; planilha sai do fluxo depois (Guilherme, 22/12)
- **Próximo passo:** Guilherme decidir o projeto no Supabase; conversar com o agente com um modelo real; Lucas confirmar os preços

### 2026-12-22 · Grupo de 21/12, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 21/12, 08h43 a 13h10. Sem áudio e sem imagem. Nada omitido
- **Resultado em:** `fontes/2026-12-22-whatsapp-grupo.md`
- **Vídeo antes do menu:** o Guilherme topou a ideia do Lucas e perguntou se ele já tem algum vídeo assim pronto (08h43 e 08h44)
- **Cartão:** o Guilherme avisou que "acho que acabou o saldo no cartão de novo" (08h47)
- **Verba:** o Guilherme disse que vai baixar o orçamento dos anúncios no fim do ano, "no máximo 15/dia", enquanto ajeitam tudo (08h47). O Lucas: "Faz isso" (13h10)
- **"To fazendo":** o Lucas escreveu só isso às 13h10, sem dizer a quê. Pode ser o vídeo ou o saldo do cartão
- **Decisões:** verba de no máximo 15 € por dia no fim do ano (Guilherme, com o ok do Lucas, 21/12). A mensagem diz "15/dia", sem a moeda; a conta é em euro. Não está dito como dividir entre as campanhas
- **Próximo passo:** confirmar com o Lucas a que se refere o "To fazendo". Baixar a verba na CA01 e conferir o pagamento. Nada disso foi conferido pela API nesta rodada

### 2026-12-21 · Report dos anúncios enviado no grupo
- **O que:** com o OK do Guilherme, enviei no grupo o resultado de 01/12 a 20/12. Seguidores (01 a 19/12): 205,39 €, 265 seguidores, 0,78 € cada. Pedidos de orçamento (12 a 19/12): 63,41 €, 46 leads, 1,38 € cada. Total das duas: 268,80 €
- **Fora do report, a pedido do Guilherme:** lista de espera do curso e Black Week (19,89 € em 01 e 02/12, por isso a conta mostra 288,69 €)
- **Leitura:** o seguidor encareceu, de cerca de 0,28 € (21 a 30/11: 67,12 €, 237 seguidores) para 0,78 € em dezembro. A planilha tem 59 pedidos contra 46 leads na Meta; um deles, em nome de "Lucas Oliveira" (19/12), parece teste
- **Conta:** a CA01 estava com erro no pagamento em 21/12 (`account_status` 3). Sem gasto em 18/12 e 20/12
- **Conector Meta Ads:** sem ligação na conta do Claude em 21/12. Os números vieram da Marketing API e, os seguidores, do Gerenciador. Religado pelo Guilherme no mesmo dia; a leitura pelo MCP deu os mesmos números
- **Próximo passo:** rever por que o custo por seguidor subiu. O Guilherme disse no grupo que vai baixar a verba para no máximo 15 € por dia no fim do ano (21/12, 08h47)

### 2026-12-21 · Grupo de 18 a 20/12, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 18/12, 09h21, a 20/12, 10h07. Um áudio do Lucas, transcrito. Nada omitido
- **Resultado em:** `fontes/2026-12-21-whatsapp-grupo.md`
- **Site:** no áudio de 18/12, 10h04, o Lucas pediu a foto da parrilla cheia de carne, a loja fora do site por enquanto (uma venda demorou a chegar, o cliente reclamou e pediu reembolso) e atenção ao português de Portugal, porque diz que cerca de 70% do público é português. No resto, "acho que tá bacana". Os três pedidos já foram publicados em 18/12 (entrada abaixo). O aviso ao Lucas de que estão no ar não aparece no grupo
- **Fotos:** o Guilherme perguntou qual era a pasta e pediu acesso (18/12, 14h29 e 14h31). O Lucas confirmou a pasta em 19/12, 18h26
- **Cartão:** o Guilherme avisou que "os anúncios ainda estão pausados" e pediu para o Lucas ver o cartão (18/12, 09h22). O Lucas não disse se pôs saldo. Não conferido pela API
- **Kapso:** o Lucas viu que, quando o pagamento da Meta falha, o fluxo do Kapso também trava (18/12, 10h13). O Guilherme disse que vai verificar (10h14)
- **Bio:** o Lucas ia trocar o link da bio pelo novo e avisou que o formulário novo não é acessível à IA do WhatsApp dele, que ficaria sem responder nem acompanhar o lead (19/12, 18h34). O Guilherme pediu para não trocar ainda
- **Ideia do Lucas:** mandar um vídeo institucional, com o trabalho por trás do evento, antes do menu, para mostrar valor e o cliente não achar caro (20/12, 10h07). Sem resposta no grupo
- **Decisões:** o link da bio só muda quando estiver "tudo 100%" (Guilherme, 19/12, 18h36). O Guilherme disse que acredita terminar tudo "essa semana" e revisar com o Lucas antes de alterar, sem dia marcado
- **Próximo passo:** responder ao Lucas sobre o vídeo e avisar que os ajustes do site estão no ar. Definir como o pedido do formulário novo chega ao atendimento do WhatsApp. Verificar o travamento do Kapso. O resumo de gasto e resultados prometido para 18/12 não aparece no grupo até 20/12. Seguem abertos: saldo do cartão, pagamento de dezembro e decisões da call de 15/12

### 2026-12-18 · Foto da parrilla, loja fora e texto em português de Portugal
- **O que:** publiquei em `eventos.churrascodaelite.pt` os três pedidos do áudio do Lucas de 18/12, 10h04, com o OK do Guilherme. (1) A foto da parrilla com ananás deu lugar à IMG_3091 da pasta do Drive (`12hX_K8whGbVKbcLnmEfwBWB0djSDhpw2`, partilhada em 18/12), recortada. (2) A loja saiu do menu, do rodapé, da home, da bio e do `llms.txt`, e `/loja` redireciona para a home (temporário). (3) Textos revistos: "dobram o faturamento" passou a "duplicam a faturação", "junto com" a "em conjunto com", "na lenha" a "a lenha", entre outros
- **Resultado em:** `clients/churrascodaelite/site/` (`src/assets/fotos/parrilla.jpg`, `src/data/`, `src/pages/`, `secoes/Mais.astro`, `global.css`, `vercel.json`, README). Conferido no desktop, a 375 px e no ar. Sem commit
- **Decisões:** o Lucas não disse o ficheiro da foto; a IMG_3091 foi escolha do Claude, aprovada pelo Guilherme. O bloco "Mais do Churrasco da Elite" da home ficou só com a formação. Para a loja voltar, a página está no commit `8604d0f`. O nome do curso, "Faturando com Churrasco", e as opiniões do Google não foram alterados
- **Próximo passo:** o Guilherme avisar o Lucas para a conferência final. A pasta tem outras fotos para o site (buffet IMG_3837, equipa IMG_7895, entradas IMG_3080 a 3087); fotos com noivos ou convidados precisam de autorização

### 2026-12-18 · Grupo de 17/12 à noite, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 17/12, 19h15 a 20h36. Sem áudio e sem imagem. Nada omitido
- **Resultado em:** `fontes/2026-12-18-whatsapp-grupo.md`
- **Site:** o Guilherme avisou o Lucas que o site de eventos "já está com os ajustes" e que só falta ele subir as fotos mais recentes na pasta do Drive (19h15). O Lucas: "Carreguei mais foto e vídeo lá" (20h36). Ele não comentou o texto
- **Cartão:** o Guilherme avisou que "O cartão dos anúncios está sem saldo também" (19h36). Sem resposta do Lucas sobre isso. Não conferido pela API se a CA01 parou de entregar
- **Promessa:** o Guilherme disse que em 18/12 passa um resumo de quanto se gasta por dia e dos resultados da semana (19h36)
- **Decisões:** nenhuma nova
- **Próximo passo:** puxar da API o gasto diário e os resultados da semana e rascunhar o resumo de 18/12. Abrir a pasta do Drive, ver se a foto da parrilla veio e trocar as fotos do site. Esperar o Lucas pôr saldo no cartão. Seguem abertos: confirmar se dezembro está pago, registrar as decisões da call de 15/12, conferir pela API os 16 leads e se a campanha de orçamento pausou

### 2026-12-17 · Ajustes do Lucas no site de eventos
- **O que:** apliquei e publiquei em `eventos.churrascodaelite.pt` os ajustes pedidos no grupo em 16/12, 18h02. Título da home: "O churrasco brasileiro que os seus convidados não esquecem." O texto acima do título passou de "Churrasco brasileiro · Portugal" para "Eventos em todo o Portugal", para não repetir. Os tipos de evento (topo da home e do orçamento, faixa de fotos, "Para cada ocasião" e descrições) ficaram: casamentos, aniversários, eventos de empresa, despedidas de solteiro e outros eventos. O bloco "E ainda" virou "E ainda, conte com os nossos parceiros", com os 9 serviços da lista dele. A mesa de entradas, que é deles, foi para o texto de "Menu à sua medida"
- **Resultado em:** `clients/churrascodaelite/site/` (`src/pages/index.astro`, `src/pages/orcamento.astro`, `src/data/site.ts`, `secoes/Servicos.astro`, `secoes/Filme.astro`, `schema.ts`, `llms.txt.ts`, `global.css`). Conferido no desktop e a 375 px. Sem commit
- **Decisões:** batizados saíram do texto das páginas e seguem só como opção no formulário. Parceiros ficam fora do schema, porque não são oferta própria. O formulário continua com bar móvel, mesa de entradas e decoração
- **Próximo passo:** trocar a foto da parrilla quando o Lucas subir na pasta do Drive. Correção de 18/12: a pasta do link de 15/12 (`12hX_K8whGbVKbcLnmEfwBWB0djSDhpw2`) não estava vazia, ela não está compartilhada com a conta guitrafegopago (acesso negado no Chrome). O Lucas disse em 17/12, 20h36, que carregou mais fotos e vídeos. No áudio de 18/12, 10h04, ele pediu: foto da parrilla cheia de carne, tirar a loja do site por enquanto e cuidado com o português de Portugal. Mandar o site para o Lucas conferir uma última vez

### 2026-12-17 · Grupo de 16/12 à noite, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 16/12, 17h52 a 21h34. Sem áudio e sem imagem. Nada omitido
- **Resultado em:** `fontes/2026-12-17-whatsapp-grupo.md`
- **Referência:** o Lucas mandou o post https://www.instagram.com/p/Dg7iykpMlJ6/ com "Anúncio do netao / Bom beef rodando aqui em PT" (17h52 e 17h53). A rotina não abriu o post
- **"Feito ✅":** o Lucas escreveu só isso às 17h53, sem dizer a que se refere. Pode ser o pagamento de dezembro (link da Wise de 15/12, 16h50), a pasta de fotos ou outra coisa. Não conferido
- **Texto do site:** o Lucas sugeriu trocar o começo da frase de abertura por algo como "o churrasco brasileiro que seus convidados não esquecem!!", porque a atual passa a impressão de ser só fogo de chão (18h02). Hoje o título da home de `eventos.churrascodaelite.pt` é "O fogo de chão que os seus convidados não esquecem." Ele listou os tipos de evento (eventos, casamentos, aniversários, empresarial e despedida de solteiro, este com "talvez") e os parceiros, num bloco "conte com nossos parceiros": bar móvel, wedding planner, transporte, montagem e desmontagem, aluguer de materiais, limpeza do local, staff para evento, aluguer de carros antigos e decoração. Disse que vai pôr a foto da parrilla na pasta do Drive
- **Decisões:** o Guilherme aceitou os ajustes ("Perfeito, vou ajustar isso") e vai avisar o Lucas para ele conferir uma última vez (16/12, 21h34)
- **Próximo passo:** ajustar o site com o texto do Lucas e mandar para a conferência final. Esperar a foto da parrilla. Confirmar o que foi o "Feito" e se dezembro está pago. Seguem abertos: registrar as decisões da call de 15/12, conferir pela API os 16 leads e se a campanha de orçamento pausou, formulário instantâneo para empresas e público aberto para mulheres nas campanhas de evento

### 2026-12-16 · Grupo de 15/12 à tarde, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 15/12, 14h11 a 16h51. Sem áudio e sem imagem. O link de pagamento da Wise foi omitido
- **Resultado em:** `fontes/2026-12-16-whatsapp-grupo.md`
- **Call:** não saiu de manhã. O Guilherme perguntou às 14h11 se dava para conversar, o Lucas pediu 15 minutos (15h07) e chamou às 15h31 ("Bora"). O Guilherme mandou o link do Meet às 15h32. Pela sequência das mensagens, a call aconteceu entre 15h34 e cerca de 16h50, mas ninguém escreveu isso no grupo. O que foi conversado não está no grupo
- **Site:** o Guilherme mandou ao Lucas o site de eventos (15h53), chamado por ele de "Site principal" (16h40), a página de orçamento e a da bio (16h40 e 16h41). Sem resposta escrita do Lucas sobre as páginas
- **Fotos e vídeos:** o Guilherme mandou o e-mail guitrafegopago@gmail.com (16h42) e o Lucas respondeu com a pasta do Drive (16h48): "VOU ADICIONAR OS DE 2026 PRINCIPAL AQUI, FOTO E VIDEO". A rotina não abriu a pasta
- **Pagamento:** o Guilherme mandou o link da Wise "do pagamento desse mês" e pediu aviso se precisar ajustar algo (16h50 e 16h51). Valor não dito no grupo. Sem confirmação do Lucas até o fim da coleta
- **Decisões:** nenhuma escrita no grupo
- **Próximo passo:** o Guilherme registrar o que ficou decidido na call. Esperar o Lucas completar a pasta com o material de 2026 e pagar dezembro. Seguem abertos: conferir pela API os 16 leads e se a campanha de orçamento pausou, formulário instantâneo para empresas e público aberto para mulheres nas campanhas de evento

### 2026-12-15 · Grupo de 14 e 15/12, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 14/12, 10h40, a 15/12, 07h58. Sem áudio e sem imagem
- **Resultado em:** `fontes/2026-12-15-whatsapp-grupo.md`
- **Call remarcada:** o Guilherme chamou em 14/12 às 10h40 e às 15h50. O Lucas respondeu às 16h23: já em casa, depois de passar o dia devolvendo o material alugado dos eventos, sem ninguém para ajudar. O Guilherme ofereceu deixar para o dia seguinte (16h25). O Lucas: "Amanhã é top", está o dia todo no escritório, "Umas 10h horário daqui já to on" (16h27). O Guilherme: "Combinado então" (16h27). Ou seja, 15/12, 10h de Portugal (7h de Brasília)
- **Em 15/12:** o Guilherme chamou às 07h03 e às 07h58 ("Estou no aguardo aqui"). Até a coleta das 08h08 o Lucas não tinha respondido no grupo
- **Decisões:** call passada de 14/12 para 15/12, por volta das 10h de Portugal (Guilherme e Lucas, 14/12)
- **Próximo passo:** fazer a call em 15/12, quando o Lucas responder, para revisar o funil de clientes e a automação. Seguem abertos: conferir pela API os 16 leads e se a campanha de orçamento pausou, formulário instantâneo para empresas, pasta de fotos e público aberto para mulheres nas campanhas de evento

### 2026-12-14 · Grupo de 11 a 13/12, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 11/12, 09h21, a 13/12, 18h24, com um áudio do Lucas transcrito
- **Resultado em:** `fontes/2026-12-14-whatsapp-grupo.md`
- **Call:** em 11/12 o Guilherme pediu para conversar (09h21). O Lucas, em áudio (09h22): topa, mas só por chamada, porque estava na rua. O Guilherme achou que pelo celular o Lucas não veria a tela e disse que ia subir a página de captura de clientes e dar o start nas campanhas, com uma call rápida depois, no mesmo dia ou no fim de semana, para revisar tudo (09h27). Cobrou em 12/12 (09h44) e 13/12 (10h04). O Lucas, em 13/12, 17h16: "amanhã mano", "Depois das 13h, horário daqui" (Portugal), "a gente faz". O Guilherme: "Beleza!!" (18h24). Ou seja, call em 14/12 depois das 13h de Portugal (10h de Brasília)
- **Campanha de teste:** o Guilherme disse no grupo (13/12, 10h52) que a campanha de teste de clientes já captou 16 leads e que ia pausá-la até a call, para alinhar o resto da automação do funil. Número dito pelo Guilherme, não conferido pela API. A rotina não conferiu se a campanha `Leads | Frio | Orçamento eventos` foi pausada
- **Decisões:** pausar a campanha de orçamento até a call (Guilherme, 13/12). Call em 14/12, depois das 13h de Portugal (Lucas, 13/12)
- **Próximo passo:** call com o Lucas em 14/12 para revisar o funil de clientes e a automação. Conferir pela API os leads e se a campanha pausou. Seguem abertos: formulário instantâneo para empresas, pasta de fotos, público aberto para mulheres nas campanhas de evento

### 2026-12-11 · Grupo de 10/12, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 10/12, 09h25 a 15h13. Sem áudio e sem imagem
- **Resultado em:** `fontes/2026-12-11-whatsapp-grupo.md`
- **Captação de clientes:** o Guilherme disse que está com a "estrutura inicial pronta" para dar o start na campanha de captação de clientes e que só precisa aprovar com o Lucas (13h24). O Lucas: "Bora" (13h30)
- **Call:** o Guilherme pediu para falar em 10/12 (09h25), propôs "daqui 1hr" (14h12) e cobrou às 15h12 e 15h13. Até 15h13 o Lucas não respondeu com horário. Não há registro no grupo de que a ligação aconteceu
- **Decisões:** nenhuma nova. A estrutura da campanha espera a aprovação do Lucas
- **Próximo passo:** marcar a ligação com o Lucas para aprovar a estrutura da captação de clientes. Seguem abertos: conferir se o formulário instantâneo para empresas subiu, acesso à pasta de fotos e público aberto para mulheres nas campanhas de evento

### 2026-12-10 · Grupo de 09 e 10/12, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 09/12, 09h18, a 10/12, 07h55, com três áudios (um do Lucas e dois do Guilherme) e um print
- **Resultado em:** `fontes/2026-12-10-whatsapp-grupo.md`. A senha que o Lucas colou às 11h42 foi omitida. O primeiro áudio do Guilherme (09h20) saiu com o mesmo texto do áudio do Lucas: falha provável da ponte, conteúdo não conferido
- **Empresas no fim de ano:** o Lucas perguntou em áudio (09h18) se algum post impulsionado serve para o público empresarial, porque "tem muita empresa agora procurando servir comida para os funcionários", e sugeriu uma campanha para pegar mais 1 a 3 eventos no fim do ano. O Guilherme propôs formulário instantâneo do Facebook, com redirecionamento para o WhatsApp para quem tiver urgência (09h20). O Lucas: já fez um "faz tempo", um carrossel, sem saber se converte, e "Pode ser tbm, mais rápido né" (09h21). O Guilherme: "Já vou subir isso hoje" (09h22). Não conferido se subiu
- **Fotos:** o Guilherme pediu a pasta do Drive com fotos de eventos (10h58). O Lucas tem várias e vai passar o acesso (11h11). O Guilherme quer tudo, para escolher as melhores (11h12)
- **Acesso:** o Lucas colou uma senha às 11h42, sem dizer de qual sistema. Não funcionou: a conta entra pelo login do Google, confirmou o Lucas (11h57). O Guilherme disse que no Genspark não achou muita coisa e que o usuário dele parece ter acesso limitado (12h23)
- **Agente do Lucas:** o Lucas mostrou o "CHURRASCO AGENTE", do Genspark, no WhatsApp: marca as reuniões e manda o resumo com horário e link ao cliente, "tudo pelo zap" (12h10)
- **Teste do formulário:** o Guilherme testou em 08/12 o formulário do Google e o WhatsApp e não recebeu mais mensagem (12h24). O Lucas: chegou um alerta para ele, porque o "teste" escrito no formulário foi lido como concorrente (15h19)
- **Público:** o Lucas acha que o público de evento pode ser aberto, porque em 2025, "90% dos contatos veio por mulheres. Esposas" (10/12, 07h55). Hoje a campanha de seguidores roda só para homens, desde 18/11
- **Call:** o Guilherme pediu uma ligação rápida em 09/12 ou na manhã de 10/12 (15h21 e 16h44). O Lucas, em 10/12, 07h54: "Daqui a pouco"
- **Decisões:** formulário instantâneo para empresas, combinado pelo Guilherme e pelo Lucas em 09/12, com subida prometida para o mesmo dia
- **Próximo passo:** conferir se a campanha de formulário para empresas subiu. Ligação rápida com o Lucas em 10/12. Esperar o acesso à pasta de fotos. Decidir se abre o público para mulheres nas campanhas de evento

### 2026-12-11 · Página de orçamento no ar e campanha de teste em rascunho
- **O que:** a pedido do Guilherme ("publicar a página de orçamento, leads para uma planilha e a primeira campanha de teste"). Site novo publicado no projeto Vercel `churrascodaelite-eventos` (criado pela CLI), com o domínio `eventos.churrascodaelite.pt` adicionado. Pixel `333549951080063` ligado no site, política de privacidade (`/privacidade`) com link no rodapé, no formulário e no aviso de cookies. Script da planilha em `ferramentas/orcamento.gs`, com uma coluna "estado" para o Lucas acompanhar cada pedido. Campanha montada em rascunho ([[campanhas/leads-frio-orcamento-eventos|ficha]])
- **Resultado em:** `https://churrascodaelite-eventos.vercel.app` (até o DNS). Fonte em `agencia_marketing/clients/churrascodaelite/site/`
- **Decisões (Guilherme, 11/12):** endereço `eventos.churrascodaelite.pt`; 10 € por dia; Lisboa e arredores (80 km de Pêro Pinheiro); pedido só na planilha, sem e-mail
- **Planilha e DNS (11 e 12/12):** o Guilherme criou o CNAME `eventos` (domínio configurado, certificado emitido) e a planilha "Churrasco da Elite · Pedidos de orçamento" na pasta do cliente no Drive (conta guitrafegopago). A implantação saiu com "Executar como: usuário com acesso" e "Conta do Google"; corrigi para "Eu" e "Qualquer pessoa" pelo Chrome, e o Guilherme autorizou. URL no `config.endpoint` e site publicado de novo
- **Teste de ponta a ponta (12/12, 00h03):** pedido pelo formulário gravou a linha na planilha com todos os campos e as UTMs (linha "TESTE Claude (apagar)"), o `Lead` saiu no Pixel (`content_category: Casamento`) e o obrigado montou o WhatsApp com o resumo, sem UTM. Feito pelo `churrascodaelite-eventos.vercel.app`, porque o DNS do Mac do Guilherme ainda não resolvia o domínio novo (os DNS públicos já resolvem)
- **Conta travada (12/12):** o Guilherme revisou a campanha, mas a CA01 está `UNSETTLED` (pagamento pendente) e os anúncios pararam, inclusive `Seguidores | Frio | Perfil`. Aviso enviado no grupo com o OK do Guilherme: "⚠️ Aviso · Conta de anúncios", pedindo o pagamento do saldo em aberto
- **Publicada (12/12):** o Guilherme pediu para tirar os dois anúncios de casamento (casamentos terão conjunto próprio depois) e publicar. No ar com EV-03 e EV-04, a 10 € por dia, conferida pela API ([[campanhas/leads-frio-orcamento-eventos|ficha]])
- **Público ajustado (12/12):** o Guilherme trocou no Ads Manager o raio de 80 km pelos distritos de Lisboa e Setúbal e desligou o Advantage+ do público. Conferido pela API: 25 a 65 anos, Advantage+ desligado em idade, localização e interesses. Conjunto renomeado para `Aberto 25-65 | Lisboa e Setúbal | Pedido de orçamento`, na convenção. EV-03 e EV-04 seguem em análise
- **Próximo passo:** acompanhar a análise dos anúncios e os primeiros pedidos na planilha; pedir ao Lucas as respostas do Google Form antigo (cidades); montar o conjunto de casamentos

### 2026-12-09 · Site novo em prévia na Vercel
- **O que:** a pedido do Guilherme, o site único (com a bio) subiu como prévia no projeto Vercel `churrasco-da-elite` (time hub3psmarketing), pela CLI, a partir de uma cópia do build no scratchpad. Sem `--prod`: o `curso.churrascodaelite.pt` e o `churrascodaelite.vercel.app` seguem com a LP da lista, conferido depois
- **Resultado em:** `https://churrasco-da-elite-a9s3l4nyn-hub3psmarketing.vercel.app` (pede login na Vercel, pela proteção do projeto). Link de partilha criado em 09/12, vale até 10/12 às 17h35. As 10 páginas, o robots.txt (fechado), o llms.txt e o mapa do site respondem 200
- **Decisões:** prévia e não produção, porque a produção do projeto é a LP do curso. Segue com `noindex`, sem Pixel e sem gravar o pedido
- **Próximo passo:** ferramenta que recebe os leads; depois, domínio e produção

### 2026-12-09 · Página nova do link na bio
- **O que:** a pedido do Guilherme ("refazer o site do link na bio, uma página top"), a bio foi refeita como `/bio` dentro do site único, no visual do site. Topo com capa, logo no selo que gira, provas (+1.000 eventos, 4,8 no Google, até 500 convidados) e o botão "Pedir orçamento"; atalhos por tipo de evento, que abrem o formulário com o tipo escolhido; mesa de entradas de Natal com contador, que sai sozinha da página depois de 22/12; cartões com foto para casamentos, empresas, curso, loja e a história do Lucas; lista de espera do workshop no mesmo Google Form da bio antiga; galeria, opiniões do Google em carrossel e fecho com orçamento
- **Resultado em:** `agencia_marketing/clients/churrascodaelite/site/src/pages/bio.astro`, conferida em 375 px e no computador. Cada botão leva a origem `utm_source=instagram&utm_medium=bio&utm_content=<botão>`, que agora fica guardada em qualquer página do site (antes só na de orçamento). A mesa de Natal abre o formulário com o extra "Mesa de entradas" marcado
- **Decisões:** sem WhatsApp nem telefone na bio (regra de 08/12): os 5 botões de WhatsApp e o "Ligar agora" da bio antiga viraram links para o formulário. Fora do índice do Google e do mapa do site. Tirados da bio antiga: "renda extra" e o "12 de 30 vagas" fixo. Muda a recomendação de 08/12 (bio para a home): a bio tem página própria
- **Aprovação:** página aprovada pelo Guilherme em 09/12
- **Próximo passo:** vai ao ar junto com o site, porque os botões levam ao `/orcamento`. Na publicação, o link do Instagram passa a `www.churrascodaelite.pt/bio?utm_source=instagram&utm_medium=bio` e o `bio.churrascodaelite.pt` redireciona para lá. A oferta de Natal acaba em 22/12, antes disso, salvo se o site for ao ar antes

### 2026-12-09 · Grupo de 08/12, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 08/12, 08h28 a 18h31. Sem áudio
- **Resultado em:** `fontes/2026-12-09-whatsapp-grupo.md`
- **Curso no grupo:** o Guilherme disse que "hoje já podemos movimentar o grupo, com o valor novo do curso" (08h28). O valor não foi dito no grupo. A fonte da LP no repositório (`lps/lista-black/black/`) ainda mostra 49,90 € + IVA e as datas da Black (conferido pela rotina em 09/12); a Hotmart não foi conferida
- **Funil de clientes:** o Guilherme pediu ao Lucas que inicie a estruturação do funil de captação de clientes, com start dos anúncios "essa semana" (08h28). O Lucas: "Bora meter marcha pra testar" (11h34). O Guilherme revisa tudo e avisa para conversarem e subirem os anúncios novos, "ainda essa semana" (11h35)
- **Obra:** o Lucas disse que a obra vai avançar, para começar em janeiro, e pediu para ver se o Guilherme "dava pra ajudar neste começo até entrar pelo menos 1 trabalho da obra". Vai mandar o Instagram para o Guilherme ver o que melhorar, e propôs uma call para isso (11h36). O Guilherme quer a call antes do fim do ano, para dar o start na primeira semana de janeiro com tudo pronto (11h37). Dia não marcado. O pedido de ajuda no começo não teve resposta no grupo
- **Kapso:** o Guilherme chamou de Kapso o sistema da reunião de 03/12 e pediu o login hoje (14h58). O Lucas mandou o e-mail da conta, churrasco.da.elite@gmail.com, e sugeriu tentar acessar "de outro modo pra ver se manda pro e-mail" (18h31). Sem senha no grupo
- **Decisões:** anúncios do funil de clientes começam nesta semana (Guilherme, 08/12). Call da obra antes do fim do ano e start da obra na primeira semana de janeiro (Guilherme, 08/12, sem dia marcado)
- **Próximo passo:** o Guilherme tenta o acesso ao Kapso com o e-mail do Lucas. Conferir se o preço novo está na Hotmart e na LP antes de o Lucas soltar no grupo. Marcar a call (obra e funis). Resumo de métricas prometido em 04/12 segue sem envio no grupo

### 2026-12-08 · Grupo de 04 a 07/12, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 04/12, 11h35, a 07/12, 09h16, com um áudio do Lucas transcrito
- **Resultado em:** `fontes/2026-12-08-whatsapp-grupo.md`
- **Tráfego:** o Lucas pediu em áudio (04/12, 11h35) para direcionar o tráfego "só para o churrasco, pelo menos por enquanto", até organizar a questão do curso. O Guilherme: só a captação de seguidores está rodando, e os anúncios do curso já foram pausados (11h46)
- **Métricas:** o Lucas pediu as métricas para fazer ele mesmo o abandono de carrinho (11h35). O Guilherme prometeu "um resumo hoje" de tudo que rodou até agora (04/12, 11h46). Não há envio do resumo no grupo até 07/12, 09h16
- **Anúncio:** o Lucas mandou um post do Instagram (`instagram.com/p/DeSSnzAMnWm`) com "Então tá rodando esse anúncio aqui" (16h40). Não diz de quem é o post. O Guilherme: "Vou dar uma olhada no funil dele" (17h12)
- **Grupo:** o Lucas perguntou se dá para converter a galera do grupo neste começo de mês (05/12, 08h26). O Guilherme: "Com certeza", vai ajustar o valor do curso na Hotmart e na LP e então mandar no grupo de novo (07/12, 09h15). O preço novo não foi dito
- **Decisões:** tráfego pago só para captação de seguidores, curso pausado (pedido do Lucas, confirmado pelo Guilherme, 04/12). Nova oferta no grupo depois do ajuste de preço (Guilherme, 07/12)
- **Próximo passo:** mandar ao Lucas o resumo de métricas prometido para 04/12. Definir o preço, ajustar Hotmart e LP e reenviar no grupo. Olhar o funil do post que o Lucas mandou. Registrar as decisões da reunião de 03/12 segue em aberto

### 2026-12-04 · Grupo de 03/12, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 03/12, 09h48 a 19h07, com três áudios transcritos (dois do Lucas e um do Guilherme) e uma imagem
- **Resultado em:** `fontes/2026-12-04-whatsapp-grupo.md`
- **Silêncio de 02/12:** o Lucas explicou em áudio (09h48) que passou mal em 02/12, com dor de cabeça e no olho, e evitou o telefone. "Hoje to on"
- **Reunião:** o Guilherme pediu em áudio (09h56) um horário com o Lucas no computador para ajustar os funis de captação e do curso e organizar o que roda daqui para frente. Às 16h21 perguntou se ele estava livre. O Lucas respondeu "Bora" às 18h20, e o Guilherme mandou o link do Google Meet às 18h22. Pelo grupo, a reunião começou por volta das 18h22. O que se conversou e o que se decidiu não está no grupo
- **Durante a reunião:** o Lucas mandou um número português, +351 936 608 889, sem dizer de quem é (18h51). O Guilherme mandou o e-mail guilherme@hub3ps.com (19h02). O Lucas mandou às 19h07 o print de um menu de aplicativo com o "GenTeam" circulado, sem texto junto
- **Decisões:** nenhuma registrada no grupo
- **Próximo passo:** o Guilherme registra a pauta e as decisões da reunião de 03/12 (IVA, remarketing do começo do mês, data do presencial, funil). Fechamento da Black e relatório ao Lucas seguem em aberto

### 2026-12-03 · Grupo de 02/12, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 02/12, 10h44 a 14h26. Só mensagens do Guilherme
- **Resultado em:** `fontes/2026-12-03-whatsapp-grupo.md`
- **Reunião:** o Guilherme chamou o Lucas duas vezes: "Quando estiver livre, da um toque" (10h44) e "Está corrido por ai hoje?" (14h26). Nenhuma resposta do Lucas no grupo até a coleta. Não há registro no grupo de que a conversa de 02/12 aconteceu
- **Decisões:** nenhuma nova
- **Próximo passo:** fechar a conversa com o Lucas (IVA, remarketing do começo do mês, data do presencial). Fechamento da Black e relatório ao Lucas seguem em aberto

### 2026-12-02 · Grupo de 01/12, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 01/12, 10h14 a 15h05, com um áudio do Lucas transcrito
- **Resultado em:** `fontes/2026-12-02-whatsapp-grupo.md`
- **Reunião:** o Lucas escreveu "Bom dia amanhã" e "Quando quiser mando um alô" (10h14). O Guilherme: "Amanhã já podemos conversar pra ajustar isso" (10h19). A conversa fica para hoje, 02/12, sem horário dito no grupo
- **Demanda:** chega gente perguntando informações no direct, e outros querendo saber quando é o presencial (Lucas, 10h15)
- **IVA:** o Guilherme disse que houve "bastante finalização de compra" e que acha que o IVA está travando o pessoal (10h18). Nenhum número dito no grupo. O Lucas concordou em áudio (10h50): com o IVA entram mais uns 15 € e o preço vai "para 60 e tal euros" (transcrição automática)
- **Começo do mês:** no mesmo áudio, o Lucas acha que as vendas começam a sair depois do começo do mês e sugeriu um remarketing para depois do dia 4, dia 5 de dezembro. O Guilherme: "Isso, já vamos ir ajustando..." (15h05)
- **Decisões:** nenhuma fechada. O remarketing é sugestão do Lucas, sem decisão
- **Próximo passo:** conversa com o Lucas hoje, 02/12, com o IVA, o remarketing do começo do mês e a data do presencial na pauta. Fechamento da Black e relatório ao Lucas seguem em aberto (venciam em 01/12)

### 2026-12-01 · Grupo de 30/11, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 30/11, 10h38 a 17h17, com quatro áudios transcritos (três do Lucas e um do Guilherme)
- **Resultado em:** `fontes/2026-12-01-whatsapp-grupo.md`
- **Pagamento da conta:** o Guilherme avisou às 10h38 que o cartão bloqueou o pagamento na conta de anúncio. O Lucas tentou pagar e achou que já tinha voltado (15h56). O Guilherme pagou de novo e confirmou "Pronto, voltou" às 15h59. A conta não foi dita no grupo (pela nota do cliente, a conta em uso é a CA01)
- **Vendas:** "até agora não saiu o venda" (Lucas, áudio de 30/11, 17h15, transcrição automática). É a única menção a vendas da Black no grupo, no último dia da promoção. Ele disse que tem muita gente chamando; o resto do áudio sai truncado na transcrição
- **Reunião:** o Guilherme perguntou que dia desta semana dá para uma reunião para ajustar o funil de vendas e captação (16h00). O Lucas: 01/12 é feriado em Portugal, e depois disso a qualquer hora (17h15). O Guilherme respondeu em áudio (17h17) que a Black foi uma ação pontual para converter quem está no grupo e medir a demanda, que o funil de tráfego direto precisa ser estruturado, e que manda mensagem para fechar um horário com o Lucas no computador
- **Decisões:** nenhuma nova
- **Próximo passo:** o Guilherme fecha o horário da reunião com o Lucas, a partir de 02/12. Fechamento da Black e relatório ao Lucas, que vence hoje, 01/12

### 2026-11-30 · Grupo de 27 e 28/11, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 27/11, 14h11, a 28/11, 12h34. Os três vídeos de 27/11 são os VL-14 a VL-16, já tratados na [[campanhas/vendas-quente-black-week|ficha da campanha]]
- **Resultado em:** `fontes/2026-11-30-whatsapp-grupo.md`
- **Grupo VIP:** o Lucas mandou um vídeo no grupo (27/11, 14h12) e disse "Já soltei o link" às 17h17, com a mensagem pronta do Guilherme. Saiu depois do meio-dia combinado
- **Vídeos de vagas abertas:** chegaram três (VL-14 a VL-16). O Lucas disse que fez "os outros" para o anúncio, um com uns 20 segundos (15h08). O Guilherme: "quanto mais curto, melhor"
- **Escassez:** o Guilherme pediu, em áudio (27/11, 17h39), 2 ou 3 vídeos no grupo em 28/11 (manhã, tarde e noite) falando de poucas vagas e carrinho fechando, mais story com link na bio. O Lucas achou tarde para postar às 23h dele (19h47). Em 28/11, 12h34, mandou um vídeo no grupo "pra aquecer"
- **Público:** o Lucas mandou print de um interessado que quer o preço da Black, mas só recebe no 5º dia útil (28/11, 12h23). Para ele, a galera é assalariada e só tem dinheiro no começo do mês, "mais tá dando efeito". Disse que ia tentar fechar com esse interessado até 29/11. O Guilherme: mapear isso para ajustar o funil e deixar no perpétuo
- **Vendas:** nenhum número de venda dito no grupo no período
- **Decisões:** nenhuma nova
- **Próximo passo:** a Black acaba hoje, 30/11. Fechamento e relatório ao Lucas em 01/12, com o que o grupo mostrou sobre o dia do pagamento

### 2026-11-27 · Grupo de 25 a 27/11, pela rotina
- **O que:** a rotina WhatsApp diário registrou as mensagens de 25/11, 11h39, a 27/11, 08h13. Os três vídeos de 25/11 são os VL-11 a VL-13, já tratados em [[entregas/2026-11-26-videos-do-lucas]]
- **Resultado em:** `fontes/2026-11-27-whatsapp-grupo.md`
- **Preço:** a baixa para 49,90 € foi sugestão do Lucas (26/11, 15h16): "acho q essa galera vai achar caro", e com o imposto "vai pra 62". O Guilherme aceitou e às 15h28 disse que ajustou a página e o checkout. Ele também disse que o preço mais alto fica para o workshop presencial (15h20)
- **Hotmart:** o Lucas colou no grupo o e-mail e a senha de acesso à Hotmart (26/11, 07h37) e passou um código de verificação a pedido do Guilherme (09h44). Os três ficaram fora da fonte. A senha segue exposta no histórico do grupo
- **Vídeos de vagas abertas:** o Guilherme pediu ao Lucas uns 4 vídeos de vagas abertas, mencionando a Black (26/11, 15h34). O Lucas perguntou se é só falar que vão abrir as vagas da Black (16h14), e o Guilherme confirmou em 27/11, 08h12
- **Mensagem do grupo VIP:** o Guilherme escreveu em 27/11, 08h12, "mandamos a mensagem no grupo hoje ao meio dia", com o link, e colou o texto às 08h13 (49,90 € + IVA até 30/11, link de `/black/` com `utm_source=whatsapp`, `utm_medium=grupo_vip`, `utm_campaign=black_week`). Não foi dito quem envia
- **Outros:** o Guilherme mandou em 25/11, 12h48, o link do Instagram @jccdesign_remodelacoes, sem contexto no grupo. Não há registro no grupo de que a ligação de 25/11 aconteceu
- **Decisões:** preço de 49,90 € + IVA, sugerido pelo Lucas e aceito pelo Guilherme (26/11)
- **Próximo passo:** mensagem de abertura no grupo VIP hoje, 27/11, ao meio-dia. O Lucas grava os 4 vídeos de vagas abertas

### 2026-11-26 · Vídeos de 25/11 e o carrinho aberto
- **O que:** baixei e transcrevi os três vídeos que o Lucas mandou em 25/11 (VL-11 a VL-13) e revi todos os vídeos até hoje para a abertura do carrinho
- **Resultado em:** [[entregas/2026-11-26-videos-do-lucas]]
- **Decisões:** nenhum vídeo é de carrinho aberto. Para a venda servem VL-12, VL-13 e VL-09, com a oferta no texto do anúncio. Sugeri pedir ao Lucas um vídeo de carrinho aberto, com roteiro na entrega, à espera do OK do Guilherme
- **Próximo passo:** o Guilherme pede o vídeo ao Lucas (decidido em 26/11)
- **Drive (26/11):** os originais de VL-11 a VL-13 e os de VL-08 a VL-10 em 4K subiram sem recompressão, conferidos byte a byte. A pasta tem todos os vídeos e o carrossel. As cópias do Mac foram para a Lixeira, a pedido do Guilherme

### 2026-11-26 · Preço da Black baixado para 49,90 €
- **O que:** o Guilherme baixou a oferta de 67 € para 49,90 €. Troquei o preço na lista, no obrigado e na página de vendas (12 menções, mais o valor do `InitiateCheckout`), com espaço fixo entre o número e o "€" para não quebrar no celular. Publicado e conferido no ar: nenhum 67 € sobrou nas três páginas
- **Resultado em:** https://curso.churrascodaelite.pt, `/black/` e `/obrigado/` (fonte `agencia_marketing/clients/churrascodaelite/lps/lista-black/`)
- **Decisões:** preço de 49,90 € + IVA (Guilherme, 26/11). Em Portugal, com 23% de IVA, a conta dá 61,38 €, conferido no checkout. A meta de 12 vendas segue como foi definida, a 67 €, sem revisão registrada
- **Checkout conferido (26/11):** o Guilherme ajustou a oferta na Hotmart e o link continuou o mesmo (`E106463685V?off=2tl4n8g6`). Em Portugal: 49,90 € + 11,48 € de IVA = 61,38 €. No Brasil: R$ 352. As três páginas no ar mostram 49,90 €, sem nenhum 67 €
- **Próximo passo:** commit da troca de preço no repo, com o OK do Guilherme

### 2026-11-26 · Oferta na Hotmart e página de vendas no ar
- **O que:** o Guilherme configurou a oferta de 67 € na Hotmart (checkout `pay.hotmart.com/E106463685V?off=2tl4n8g6`). Montei a página de vendas a partir da LP da lista aprovada pelo Lucas, com o formulário trocado pelo checkout, as UTMs repassadas (mais `src` e `sck` para o relatório da Hotmart) e o `InitiateCheckout` no clique. Também gerei o logo em 600x600 para a imagem do produto na Hotmart
- **Resultado em:** https://curso.churrascodaelite.pt/black/ (fonte `agencia_marketing/clients/churrascodaelite/lps/lista-black/black/`), conferida no ar. A lista segue na raiz até o fim da captação. Logo em `marca/logo-hotmart-600.png`
- **Decisões:** no checkout a Hotmart soma o IVA do país (Portugal: 67 € viram 82,41 €). O Guilherme decidiu manter a oferta e mostrar "67 € + IVA" na página
- **Português de Portugal:** "renda" (em Portugal, aluguel) virou "rendimento" nas duas páginas, a da lista e a de vendas, a pedido do Guilherme, e foi publicado e conferido no ar. Com isso a expressão "renda extra" saiu também da página de destino dos anúncios. O nome do curso, "Faturando com Churrasco", fica como está na Hotmart
- **Próximo passo:** campanha de vendas apontando para `/black/` e Pixel da Hotmart no checkout para medir a compra

### 2026-11-25 · Grupo de 24 e 25/11, pela rotina
- **O que:** a rotina WhatsApp diário registrou as 10 mensagens de 24/11, 09h05, a 25/11, 08h23, com um áudio do Lucas transcrito
- **Resultado em:** `fontes/2026-11-25-whatsapp-grupo.md`
- **Reunião:** o Guilherme perguntou se o Lucas tinha tempo em 24/11 (09h06). O Lucas disse que sim às 11h55, e o Guilherme perguntou o horário às 12h30, sem resposta no grupo em 24/11. Não há registro de que a conversa aconteceu. Em 25/11, 08h22, o Lucas disse em áudio que está online hoje e que é só ligar a hora que o Guilherme quiser. O Guilherme respondeu "Beleza!!!" às 08h23
- **Decisões:** nenhuma nova no grupo
- **Próximo passo:** o Guilherme liga para o Lucas hoje, 25/11. Pauta em aberto: os próximos passos do Lucas no grupo (pedido de 23/11) e a Black, que começa em 27/11

### 2026-11-24 · Grupo de 23/11 à noite, pela rotina
- **O que:** a rotina WhatsApp diário registrou as 4 mensagens de 23/11, 18h24 a 20h17
- **Resultado em:** `fontes/2026-11-24-whatsapp-grupo.md`
- **Do Lucas:** "Depois me explica os próximos passo que tenho de fazer no grupo" (23/11, 18h24). Não diz se é o grupo da Black Week ou este
- **Reunião:** o Guilherme propôs "amanhã no período da tarde", ou seja, 24/11 à tarde (23/11, 20h17). Até a coleta o Lucas não confirmou
- **Decisões:** nenhuma nova no grupo
- **Próximo passo:** o Lucas confirmar a reunião de 24/11 à tarde; o Guilherme explicar a ele os próximos passos no grupo, de preferência na reunião

### 2026-11-24 · VL-08 e VL-10 na biblioteca e no ar
- **O que:** o Claude subiu VL-08 e VL-10 em 1080p na biblioteca da CA01, pela Marketing API, depois que o Guilherme deu ao token acesso de gravação na conta. O Guilherme montou à mão um conjunto e um anúncio para cada vídeo, na campanha da lista, e o Claude conferiu tudo pela API
- **Resultado em:** [[campanhas/leads-quente-lista-de-espera]], na tabela de IDs e no histórico
- **Decisões:** 6 € por dia em cada conjunto novo, e a campanha passa a 28 € por dia até 26/11 (Guilherme)
- **Correção:** a UTM dos dois anúncios novos vinha com `utm_content=vl-05`. O Claude trocou os criativos pelo MCP (VL-08 `1710054940638041`, VL-10 `1475215714703215`), e os dois seguem ativos no ar com `vl-08` e `vl-10`. O `pac_relaxation` ficou ligado, por decisão do Guilherme
- **Próximo passo:** leitura diária até o fim da captação, em 26/11

### 2026-11-23 · Vídeos e carrossel do Lucas, de 20 a 22/11
- **O que:** baixados os 3 vídeos (20 e 21/11) e o carrossel de 7 imagens (22/11) do grupo. A ponte do WhatsApp devolvia 403 em toda mídia, porque cortava a autorização do link. Corrigida a função `extractDirectPathFromURL` em `~/ferramentas/whatsapp-mcp/whatsapp-bridge/main.go`, com o binário antigo em `whatsapp-bridge.bak-20261123`. Vídeos transcritos, convertidos de 4K HDR para 1080p e comprimidos abaixo de 10 MB
- **Resultado em:** [[entregas/2026-11-23-videos-do-lucas]] e na pasta do Drive `Criativos · Captação lista Black`, com os tamanhos conferidos byte a byte
- **Decisões:** nenhuma do Guilherme ainda. A proposta: VL-10 e VL-08 na fila da lista até 26/11; VL-09 para seguidores e venda; carrossel CR-01 só como anúncio depois de tirar "renda extra" dos cards 1 e 5 e corrigir o card 7
- **Próximo passo:** o Guilherme decide se sobe VL-10 e VL-08 na lista e se pede ao Lucas o ajuste do carrossel

### 2026-11-23 · Leitura das campanhas e plano da semana da Black
- **O que:** leitura pela API (MCP e Marketing API) de 16 a 23/11, a pedido do Guilherme, para otimizar e organizar a semana
- **Entrega parada:** o cartão da CA01 falhou. Período de carência em 21/11 (13h54 UTC) e 22/11 (10h08 UTC), depois "Pagamento necessário": nenhuma impressão de 22/11, 16h, até a leitura de 23/11, 12h53 UTC. O Lucas pagou 20,03 € em 23/11, 10h25 UTC, e a conta voltou a Ativa. Era o "travou o pagamento" dele. Às 12h53 UTC a entrega ainda não tinha voltado a aparecer nos números
- **Lista de espera (18 a 22/11):** 54,22 €, 21 `Lead` (2,58 € cada) e 20 `CompleteRegistration` (clique no grupo VIP). VL-07: 23,60 €, 12 leads a 1,97 €, CTR 5,13%. VL-05: 30,62 €, 9 leads a 3,40 €, CTR 3,86%. O custo subiu depois do primeiro dia (20 a 22/11: VL-07 a 3,36 €, VL-05 a 5,33 €). Frequência 1,5, sem saturação. **Verba:** em 20/11 o Guilherme subiu o VL-05 para 10 € por dia quando ele tinha o lead mais barato (19/11: 3,06 € contra 3,37 €), e o custo dele subiu depois. Em 23/11, a pedido dele, inverti pelo MCP: VL-07 para 10 € e VL-05 para 6 €, conferido no ar
- **Seguidores:** os conjuntos IG-01 e IG-02 de 16/11 estão pausados. Roda só `Aberto 23-55 | Homem | Portugal | Visita ao perfil | IG-01` (`120250683957360559`, de 18/11, 7 € por dia, **sem data de fim**): 27,36 €, 925 visitas ao perfil e 111 seguidores pelo campo `instagram_profile_follow_v2` do MCP (cerca de 0,25 € cada), a conferir no Ads Manager
- **Verba:** cerca de 98 € gastos desde 16/11 (110,40 € na vida da conta, menos 12,38 € antigos). No ritmo de 23 € por dia até 26/11, chega a uns 190 €, e sobram uns 260 € dos 450 € de novembro para a Black (cerca de 65 € por dia)
- **Falta para a Black:** campanha de vendas (não existe), página de vendas com o checkout a 67 € (só existe a LP da lista), oferta de 67 € na Hotmart (com o Lucas) e Pixel no checkout da Hotmart para medir a compra
- **Plano da semana:** 23/11 rebalancear a verba da lista, data de fim no Homem IG-01, conferir a volta da entrega e avaliar os vídeos de 22/11. 24/11 reunião com o Lucas (oferta na Hotmart, cartão e roteiro do grupo), contagem da planilha e do grupo. 25/11 página de vendas e campanha de vendas em rascunho, cartão garantido. 26/11 publicar a campanha de vendas e fechar a captação às 23h59. 27 a 30/11 leitura diária. 01/12 fechamento e relatório
- **Tarefas:** 3 fechadas (as duas leituras e o pagamento) e 8 novas em `08-tarefas/notas/`
- **Ajustes do Guilherme em 23/11:** o pagamento da conta foi ajustado, e a entrega voltou (impressões no conjunto às 13h UTC). A página de vendas e a oferta de 67 € na Hotmart, com o Lucas, foram para 24/11
- **Planilha (23/11):** 27 linhas, 26 pessoas (uma inscrição repetida, linha 22), todas da campanha: VL-07 16 (1,48 € cada), VL-05 10 (3,06 €). O Pixel contou 21, por causa de quem recusa os cookies. O Guilherme conta 24 pessoas no grupo
- **WhatsApp da planilha:** 19 das 27 linhas davam `#ERROR!`, porque a LP manda "+351 9..." e a planilha lia como fórmula. Os 27 números foram recuperados da fórmula de cada célula e regravados como texto pelo Chrome, conferidos célula a célula. Na fonte, a LP passou a mandar o WhatsApp com apóstrofo e o `lista-black.gs` ganhou o `comoTexto`, sem commit. LP corrigida publicada na Vercel com o OK do Guilherme (23/11) e conferida no ar. O `.gs` novo só vale depois de reimplantado no Apps Script
- **Resumo no grupo:** aprovado pelo Guilherme e enviado em 23/11, por volta das 10h27 (Brasília), direto pela API da ponte. A ponte estava travada: reiniciada pelo serviço `com.hub3ps.whatsapp-bridge` do launchd, sem QR (a sessão seguia válida). O MCP do WhatsApp desta sessão continua sem alcançar a ponte (connection reset) e precisa ser reconectado no app
- **Próximo passo:** página de vendas e oferta na Hotmart em 24/11. A data de fim do Homem IG-01 segue sem decisão

### 2026-11-23 · Grupo de 20 a 23/11, pela rotina
- **O que:** a rotina WhatsApp diário registrou as 32 mensagens de 20/11 10:08 a 23/11 09:16. Três áudios e dez documentos não baixaram, então o conteúdo deles não está registrado
- **Resultado em:** `fontes/2026-11-23-whatsapp-grupo.md`
- **Do Lucas:** "tá entrando gente" (20/11, 10h08), e o Guilherme respondeu que "compensa chamar esse pessoal" (10h17); o resto do contexto estava no áudio. Em 21/11, 06h54, disse que ia tentar gravar mais dois vídeos. Em 21/11, 08h53, pediu 5 minutos sobre "um outro assunto aqui de urgencia pra 2027", e os dois combinaram de falar às 11h11; o que foi conversado não está no grupo. Em 22/11, 17h23, mandou vídeos e um carrossel para avaliar como criativos e pediu uma reunião nesta semana. Em 23/11, 05h44: "Travou o pagamento não consegui colocar pra pagar"
- **Pagamento:** a mensagem não diz de quê. Na leitura pela API em 23/11, a CA01 `1295259920836612` estava `ACTIVE` e com forma de pagamento, então não é bloqueio da conta de anúncios por dívida. O Guilherme disse "Já vou olhar aqui" (23/11, 09h16)
- **Decisões:** nenhuma nova no grupo
- **Próximo passo:** o Lucas dizer o dia da reunião (o Guilherme perguntou em 23/11, 09h16); baixar e avaliar os vídeos e o carrossel de 22/11; o Guilherme registrar o assunto de 2027 da conversa de 21/11

### 2026-11-19 · Grupo de 18 e 19/11, pela rotina
- **O que:** a rotina WhatsApp diário registrou as 32 mensagens de 18/11 10:57 a 19/11 05:36. Quatro áudios não baixaram e ficaram sem transcrição
- **Resultado em:** `fontes/2026-11-19-whatsapp-grupo.md`
- **Do Lucas (18/11):** chegaram muitos pedidos de orçamento de churrasco (10h57) e "muita mulher seguindo" (10h57). Em Portugal a promoção se chama "Black Week" (15h04). O grupo da Black está enchendo (17h06). Em 19/11, 05h36, acha que o lead pode sair mais barato que no Brasil, com o imposto
- **Decisões:**
  - Público feminino cortado 100% na campanha de seguidores (Guilherme, 18/11, 10h58). Não conferido pela API nesta rotina
  - O Lucas pode gravar vídeos novos no estilo dos que mandou (Guilherme, 18/11, 14h48)
  - Imagem e nome do grupo da promoção passam a "Black Week" (Guilherme, 18/11, 15h08). O Lucas respondeu "Eu vi aqui, perfeito" às 15h26
- **Números ditos no grupo, sem valor:** "Lead tá bem barato" (Guilherme, 18/11, 17h10). Não substitui a leitura pela API
- **Próximo passo:** leitura da lista de espera até sexta, 21/11, como o Guilherme disse no grupo (18/11, 14h47)

### 2026-11-18 · Logo e fotos dos grupos
- **O que:** ajustei a arte do grupo da promoção: "BLACK FRYDER" virou "BLACK WEEK" (nome que o Lucas usa), saíram os 4 cards e a arte foi enquadrada no círculo do WhatsApp. Para a logo, vetorizei primeiro a do site (duas vezes), e o Guilherme reprovou: além de ruim, era outra logo. A que vale é a das artes do Lucas. Recortei essa da arte da Black e ampliei em PNG, sem vetor, para a foto do grupo por enquanto
- **Resultado em:** [[marca/marca]]
- **Pendente:** o arquivo original da logo, com o Lucas ou o designer
- **Próximo passo:** o Guilherme põe `perfil-grupo-operacional.png` no grupo "Churrasco da Elite - Tráfego" e a arte Black Week no grupo da promoção

### 2026-11-18 · Lista de espera no ar
- **O que:** o Guilherme corrigiu à mão no Ads Manager (link, link de exibição, aprimoramentos, configuração do criativo, copy v2 sem preço e sem "renda extra") e publicou `Leads | Quente | Lista de espera`. Conferi pela API
- **Resultado em:** [[campanhas/leads-quente-lista-de-espera]]
- **No ar:** 2 conjuntos `ACTIVE` a 6 € por dia até 26/11, anúncios em análise. Link e textos principais certos, sem catálogo
- **Expansão do público:** estava ligada; desliguei pelo MCP a pedido do Guilherme e conferi no ar
- **Botões:** o Guilherme igualou em "Candidatar-se". O "image_animation" fica: não aparece no Ads Manager e não age em vídeo
- **Regras novas de montagem de anúncio:** registradas em `03-processos/convencoes.md`, seção "Montagem do anúncio"
- **Próximo passo:** primeira leitura de custo por lead em 20/11

### 2026-11-18 · Lista de espera: público quente
- **O que:** a pedido do Guilherme, a campanha da lista passou a rodar só para `seguidores` e `Engajou IG 365d` (criado agora, `120250684886700559`). Renomeada para `Leads | Quente | Lista de espera`, conjuntos renomeados, criativos refeitos com a UTM nova. Segue em rascunho
- **Resultado em:** [[campanhas/leads-quente-lista-de-espera]]
- **Próximo passo:** OK do Guilherme para publicar

### 2026-11-18 · Campanha da lista de espera em rascunho
- **O que:** `Leads | Frio | Lista de espera` montada pelo MCP na CA01, em rascunho: 2 conjuntos a 5 € por dia até 26/11, um com o VL-07 e outro com o VL-05, otimizando pelo `Lead`. 5 textos, 5 títulos e 5 descrições, em português de Portugal, sem promessa de ganho
- **Resultado em:** [[campanhas/leads-quente-lista-de-espera]] (o arquivo trocou de nome com a campanha)
- **Decisões:** verba de 5 € por conjunto (Guilherme, 18/11). Advantage+ público ligado e sem exclusão de seguidores, diferente da de seguidores
- **Achado:** o conjunto IG-01 da `Seguidores | Frio | Perfil` estava pausado na leitura de 18/11. Não fui eu
- **Próximo passo:** OK do Guilherme para publicar

### 2026-11-18 · Vídeos do Lucas analisados para a captação
- **O que:** os 7 vídeos que o Lucas mandou em 09/11, vistos por quadros e transcritos
- **Resultado em:** [[entregas/2026-11-18-videos-do-lucas]]
- **O que achei:** 5 aproveitáveis (VL-01, 02, 03, 06 e 07), 3 deles só com corte, porque prometem de 1.500 € a 5.000 € por mês. VL-04 (fala de 2025) e VL-05 (a promessa é o vídeo inteiro) ficam de fora. Todos chegaram em 576x1024 pelo WhatsApp
- **Cortes (18/11):** feitos a pedido do Guilherme, os 5 em `~/Downloads/churrascodaelite-captacao/`, conferidos por retranscrição. VL-06 com cartela final da lista VIP
- **Decisão do Guilherme (18/11):** VL-07 e VL-05 inteiros, um em cada conjunto. VL-02, VL-03 inteiros e VL-04 sem o "2025" ficam na fila. VL-01 e VL-06 descartados, assim como os cortes da primeira rodada
- **Drive (18/11):** os 5 subidos em `12. Lucas - Churrasco da Elite/Criativos · Captação lista Black`, pelo Chrome, e conferidos pelo tamanho
- **Próximo passo:** montar a campanha de captação da lista com dois conjuntos, otimizando por `Lead`

### 2026-11-18 · Cookies da LP no esquema do JurIA
- **O que:** o aviso de cookies da LP e da página de obrigado passou para o esquema do site do JurIA: o Pixel liga sozinho, e o aviso tem só "Recusar" e "Dispensar". Uma primeira versão com "Preferências" e "Gerir cookies" no rodapé foi feita e desfeita no mesmo dia: o Guilherme não gostou das opções de seleção
- **Resultado em:** `agencia_marketing/clients/churrascodaelite/lps/lista-black/` (comum.js, index.html, obrigado/index.html, README.md), publicado em curso.churrascodaelite.pt, sem commit. O aviso saiu do HTML das páginas e ficou só no `comum.js`
- **Teste no ar:** o PageView sai sem clique nenhum. Depois do "Recusar", um evento de teste não saiu, o cookie `_fbp` foi apagado e a página seguinte nem carrega o Pixel. Só o `SubscribedButtonClick` automático da Meta sai no próprio clique do "Recusar"
- **Decisões:** ligar o Pixel sem esperar o aceite foi pedido do Guilherme (18/11). O RGPD pede consentimento antes, e o risco é do Lucas, como dono da página. Quem recusa não tem como religar
- **Próximo passo:** subir a campanha de captação da lista otimizando por `Lead`

### 2026-11-18 · Pixel na LP da lista
- **O que:** Pixel `333549951080063` (escolhido e ajustado pelo Guilherme) posto em `comum.js`, `noindex` tirado da LP e publicado em curso.churrascodaelite.pt. O clique no botão do grupo VIP passou de `GrupoVIP` (personalizado) para `CompleteRegistration`, com `content_name: grupo_vip`
- **Resultado em:** `agencia_marketing/clients/churrascodaelite/lps/lista-black/` (comum.js, obrigado/index.html, README.md), sem commit
- **Teste no ar:** com o cookie aceito, saíram PageView, `Lead` e `CompleteRegistration` para o `333549951080063`, e a Meta registrou o disparo (18/11, 13h30 UTC). O teste deixou 1 `Lead` e 1 `CompleteRegistration` de mentira no Pixel, sem linha na planilha. A Meta também manda sozinha o `SubscribedButtonClick` no clique
- **Decisões:**
  - O `Lead` continua só para quem chega à página de obrigado pelo formulário, uma vez por inscrição: quem abre o link direto ou recarrega não conta
  - A entrada no grupo não se mede de fora do WhatsApp, então o cadastro concluído é o clique no botão
  - Pelo RGPD, quem recusa os cookies não gera evento nenhum: a planilha segue sendo a contagem verdadeira
- **Próximo passo:** subir a campanha de captação da lista otimizando por `Lead`

### 2026-11-17 · Grupo de 16 e 17/11, pela rotina
- **O que:** a rotina WhatsApp diário registrou as 62 mensagens de 16 e 17/11 do grupo
- **Resultado em:** `fontes/2026-11-17-whatsapp-grupo.md`
- **O que achei:**
  - **LP aprovada pelo Lucas:** "TA PERFEITA" (16/11, 13h39), sobre o link `churrascodaelite.vercel.app` mandado pelo Guilherme às 10h47. O preço de 67 € não foi comentado à parte
  - **WhatsApp em Portugal:** o Lucas disse que o pessoal usa "BASTANTE" (16/11, 13h36)
  - **Cartão na CA01:** o Guilherme passou a conta `1295259920836612` (13h49) e pediu o cadastro em euro, para não pagar os 12% de imposto do Brasil. O Lucas avisou "cartao ja cadastrado" às 15h00. Nenhum dado de cartão foi colado no grupo
  - **Grupo da Black:** o Lucas tem o grupo do primeiro workshop, com 23 pessoas, das quais só 6 foram presencialmente (13h50). O Lucas criou um grupo novo e mandou o link às 14h05. É o mesmo link que já está em `comum.js` da LP
  - **Seguidores:** em 17/11, 06h23, o Lucas disse que estão chegando muitos seguidores (sem número). O áudio dele das 09h05 não baixou. O Guilherme respondeu que vai ver a qualidade desses seguidores, que acha interessante segmentar só para homens e que vai otimizar as campanhas (17/11, 09h06 e 09h07)
  - **Hotmart:** o Lucas pensou em, no futuro, sair da Hotmart para uma página própria com Stripe. O Guilherme disse que compensa quando houver um fluxo bom de vendas (16/11, 15h48)
- **Decisões:**
  - A lista de espera vai para um grupo no WhatsApp, que libera as vagas na Black. Teste nesta semana: se der bom, mantém; se não, ajusta e roda direto para vender na LP (Guilherme, 16/11, 13h48)
  - Grupo novo, só para a Black, em vez do grupo do workshop. Quem foi ao workshop e não comprou se pega pelo Instagram (Guilherme, 16/11, 13h50 a 13h52)
- **Próximo passo:** com a LP aprovada, tirar o `noindex` e pôr o Pixel novo. O Guilherme olha a qualidade dos seguidores e decide a segmentação só para homens

### 2026-11-16 · Campanha de seguidores no ar
- **O que:** o Guilherme publicou à mão os dois conjuntos da `Seguidores | Frio | Perfil`. Conferi na API e registrei os IDs
- **Resultado em:** `campanhas/seguidores-frio-perfil.md` (seção "IDs no ar")
- **Decisões:** o Guilherme excluiu quem já segue o perfil (público `seguidores`) e deixou o Advantage+ público desligado. Os conjuntos subiram sem data de fim. A pedido dele, pus 26/11 às 23h59 pelo MCP e conferi na leitura
- **Próximo passo:** primeira leitura de custo por seguidor em 19/11

### 2026-11-16 · Planilha da lista ligada à LP
- **O que:** o Guilherme criou a planilha com o Apps Script, na conta guitrafegopago@gmail.com, e mandou a URL. Coloquei em `CONFIG.endpoint` (`comum.js`) e publiquei em curso.churrascodaelite.pt
- **Resultado em:** a planilha do Guilherme. O script respondeu `{"ok":true}` a um envio direto, e uma inscrição pelo formulário no ar chegou à página de obrigado. Ficaram linhas "TESTE Claude" a apagar
- **Decisões:** nenhuma. O primeiro teste deu "Você precisa ter acesso" por erro meu no `curl` (mantive POST ao seguir o redirecionamento), e não por falta de acesso
- **Conferido:** o Guilherme viu as linhas de teste na planilha (16/11)
- **Próximo passo:** Lucas aprova a LP; depois, Pixel novo e tirar o `noindex`

### 2026-11-16 · Domínio da LP e página de obrigado
- **O que:** o Guilherme pôs o domínio `curso.churrascodaelite.pt` no projeto Vercel, com o CNAME no dominios.pt. A raiz `churrascodaelite.pt` é a loja Shopify do Lucas, por isso a LP não pode ficar em `/curso`. A pedido dele, criei a página de obrigado com o botão do grupo VIP e passei a configuração do Pixel para `comum.js`, partilhado pelas duas páginas
- **Resultado em:** https://curso.churrascodaelite.pt e https://curso.churrascodaelite.pt/obrigado/, fonte em `agencia_marketing/clients/churrascodaelite/lps/lista-black/`, sem commit
- **Decisões:** o formulário leva à página de obrigado, e não mais direto ao WhatsApp. O `Lead` sai na página de obrigado, só para quem veio do formulário e uma vez só. O clique no botão dispara o `GrupoVIP`. Link do grupo sem os parâmetros de partilha. O endereço provisório `project-6x255.vercel.app` saiu do projeto, e o domínio novo serve a mesma cópia, sem Pixel e com `noindex`
- **Próximo passo:** Lucas aprova a LP. Depois, Pixel novo, Apps Script e tirar o `noindex`

### 2026-11-16 · Campanha de seguidores em rascunho, conjuntos à mão
- **O que:** o Guilherme confirmou a troca para a BM `666930504135899` e mandou subir a campanha de seguidores. Os registros passaram para a BM nova. Criei a campanha `Seguidores | Frio | Perfil` (`120250644049660559`) em rascunho pelo MCP. O conjunto foi recusado: a otimização por visita ao perfil não está disponível pelo MCP nesta conta, como na Marjorie
- **Resultado em:** `campanhas/seguidores-frio-perfil.md`, com a especificação para a subida à mão
- **Decisões:** Guilherme cria os conjuntos à mão, mantendo a visita ao perfil, em vez de otimizar por clique no link. Pixel novo fica para depois, criado pelo Guilherme (16/11)
- **Próximo passo:** Guilherme sobe os conjuntos; Claude confere na API e registra os IDs

### 2026-11-16 · Acessos na conta de anúncios nova
- **O que:** o Guilherme indicou a conta `1295259920836612` para os anúncios. Conferi pelo MCP a conta, a Página e o Instagram
- **Resultado em:** `cliente.md` (Acessos), `campanhas/seguidores-frio-perfil.md` e kanban
- **Decisões:** a conta dos anúncios passa a ser a CA01 - Churrasco da Elite (EUR, ativa, com pagamento), da BM `666930504135899`, e não a CA02. Página `111836513679647` e @churrasco_da_elite `17841403077087483` acessíveis, com os posts IG-01 e IG-02 disponíveis
- **Próximo passo:** subir a campanha de seguidores. Para a campanha da LP falta Pixel nesta conta, e a BM nova ainda não foi auditada

### 2026-11-16 · LP da lista no ar em domínio provisório, para o Lucas aprovar
- **O que:** publiquei a LP no projeto Vercel `churrasco-da-elite` (time hub3psmarketing, criado pelo Guilherme em 16/11), pela CLI, a partir de uma cópia no scratchpad
- **Resultado em:** https://project-6x255.vercel.app/ (público). O outro alias, `churrasco-da-elite-hub3psmarketing.vercel.app`, pede login da Vercel e não serve para mandar ao Lucas
- **Decisões:** a cópia de aprovação vai sem Pixel (`CONFIG.pixel` vazio) e com `noindex`, para os testes do Lucas não sujarem o Pixel `597919442616239`. O formulário ainda não grava (sem `CONFIG.endpoint`) e não leva ao grupo (sem `CONFIG.grupo`). A fonte ganhou uma guarda para carregar o Pixel só se houver ID
- **Próximo passo:** Guilherme manda o link ao Lucas. Depois da aprovação: Apps Script, grupo VIP, Pixel de volta e domínio próprio sob churracodaelitept.com

### 2026-11-16 · LP da lista com preço, cronómetro e seções de volta
- **O que:** a pedido do Guilherme, voltaram à LP as dores, o "o que ganhas" e o caminho da mentoria com eventos pagos (com a FAQ do bónus), com o texto da página do Framer passado para "tu". Entrou o card de preço, de 97 € por 67 €, e uma barra fixa com cronómetro até 27/11, 0h de Lisboa, no modelo da LP da Marjorie. De 27 a 30/11 a barra conta até o fim da Black e depois some
- **Resultado em:** `agencia_marketing/clients/churrascodaelite/lps/lista-black/index.html`, conferido no desktop e no celular, sem commit
- **Decisões:** preço da Black em 67 €, não 67,90 € (Guilherme, 16/11). Com 12 vendas dá 804 €, ainda o empate com os 800 € de fee e mídia, antes da taxa da Hotmart
- **Próximo passo:** Guilherme manda a LP ao Lucas para aprovar

### 2026-11-16 · Revisão da LP da lista antes de ir ao Lucas
- **O que:** comparei a copy da LP nova com a publicada no Framer (churracodaelitept.com, lida em 16/11) e corrigi o selo da garantia, que aparecia esticado (faltava `height: auto`)
- **Resultado em:** `agencia_marketing/clients/churrascodaelite/lps/lista-black/index.html`, sem commit
- **Decisões:** a copy da página de 97 € foi mantida onde serve à lista (módulos, para quem é, equipa, FAQ). Saíram mercado, dores, "o que ganhas", caminho da mentoria, preço, depoimentos sem nome e as FAQs do bónus e da garantia. A experiência do Lucas voltou a "em Portugal e no mundo", como na página dele
- **Próximo passo:** Guilherme decide se o bónus da mentoria volta, e manda a LP ao Lucas para aprovar

### 2026-11-16 · Grupo de 13 e 14/11, pela rotina
- **O que:** a rotina WhatsApp diário registrou as 16 mensagens de 13 e 14/11 do grupo
- **Resultado em:** `fontes/2026-11-16-whatsapp-grupo.md`
- **O que achei:** o Lucas se pôs à disposição para gravar no fim de semana (13/11, 12h38). O Guilherme disse que ia ver se precisava de vídeo e passar para ele gravar no fim de semana (13/11, 13h04). Não há no grupo o envio dos roteiros. Às 18h26, o Guilherme pediu ao Lucas para ser adicionado como ADM da Página do Churrasco da Elite no Facebook. O Lucas respondeu "feito" em 14/11, 11h25, depois de uma imagem que não baixou
- **Decisões:** nenhuma
- **Próximo passo:** conferir na BM se o Guilherme virou ADM da Página e ligar o @churrasco_da_elite à CA02, o bloqueio da campanha de seguidores. Ver com o Guilherme se os roteiros foram ao Lucas, já que o fim de semana de 14 e 15/11 passou

### 2026-11-13 · Campanha de seguidores desenhada e roteiros do fim de semana
- **O que:** ficha da `Seguidores | Frio | Perfil` com dois conjuntos (IG-01 e IG-02, 5 € por dia cada) e quatro roteiros para o Lucas gravar em 14 e 15/11
- **Resultado em:** [[04-clientes/churrascodaelite/campanhas/seguidores-frio-perfil|ficha da campanha]] e [[2026-11-13-roteiros-fim-de-semana|roteiros]]
- **Decisões:** começar pela lista dos 14, com dois conjuntos e um post em cada (Guilherme, 13/11). IG-01 e IG-02 são os dois primeiros, os dois com áudio original. Público e verba são proposta do Claude, a conferir pelo Guilherme
- **Bloqueio:** a campanha não sobe sem o @churrasco_da_elite na CA02 (conferido de novo na API em 13/11)
- **Próximo passo:** ligar o perfil à BM e à CA02, subir a campanha, revisar os roteiros e mandar ao Lucas

### 2026-11-13 · Posts para a captação de seguidores
- **O que:** os 82 posts do @churrasco_da_elite de 13/08 a 12/11 lidos no perfil, com 14 indicados para impulsionar e 7 bons em colab
- **Resultado em:** [[04-clientes/churrascodaelite/entregas/2026-11-13-posts-para-captacao|posts para a captação]]
- **Decisões:** critério é atrair quem quer viver de churrasco, e não quem contrata catering. Sem colab, pela lição de 05/11. Não assisti aos vídeos
- **Bloqueio:** o @churrasco_da_elite não está ligado à CA02 nem à BM; só o @omestredochurraspt está (API, 13/11)
- **Próximo passo:** Guilherme escolhe os posts, e o Lucas liga o @churrasco_da_elite à BM

### 2026-11-13 · LP da lista de espera da Black
- **O que:** LP nova da lista de espera, em HTML, com a copy e as fotos da página atual do Framer (churracodaelitept.com), formulário de nome, e-mail e WhatsApp, Apps Script para a planilha e grupo VIP depois da inscrição
- **Resultado em:** `agencia_marketing/clients/churrascodaelite/lps/lista-black/` (com README) e `ferramentas/lista-black.gs`
- **Decisões:** destino da lista é formulário mais grupo VIP (Guilherme, 13/11). O Pixel `597919442616239` só carrega com o aceite de cookies, por causa do RGPD. Preço da Black não aparece na página: só "preço especial de 27 a 30/11", enquanto os 67,90 € não estão confirmados com o Lucas. Depoimentos da página antiga ficaram de fora, por não terem nome
- **Próximo passo:** Guilherme cria o projeto na Vercel e a planilha, Lucas cria o grupo VIP. Com a URL e o link, a LP vai ao ar

### 2026-11-13 · Fechamento cumprido, escopo ampliado e auditoria da BM
- **O que:** meta, contrato e pagamento definidos pelo Guilherme; tracking e criativos entram no escopo; segunda auditoria da BM pela API
- **Resultado em:** [[04-clientes/churrascodaelite/cliente|cliente]] (frontmatter, escopo e acessos), [[2026-11-13-acordo-guilherme]] e kanban
- **Decisões (Guilherme, 13/11):** conta CA02 em EUR. Meta de 12 vendas na Black Friday a 67,90 €, com cerca de 450 € de anúncio em novembro. Sem contrato. Novembro pago. Briefing assíncrono. LP refeita do zero na Vercel, no domínio que já existe. Tracking e criativos dos anúncios no escopo. Painel na semana de 16/11. Calendário da proposta mantido
- **Auditoria (Claude):** pessoas são o Guilherme e dois perfis "Lucas Oliveira", todos com controle total. Usuário do sistema da CAPI. Um parceiro, "Peach" (`148826077524843`), a confirmar com o Lucas. Na CA02, um administrador sem nome entrou em 09/11 e saiu em 10/11, pelas mãos do Lucas
- **Próximo passo:** plano da Black, verificação de domínio e Pixel, LP na Vercel, criativos e as duas campanhas, ainda em 13/11

### 2026-11-13 · Acesso à BM conferido
- **O que:** a BM do Lucas (`1996641120812552`) já aparece no MCP da Meta, com a CA02 em EUR e a CA01 em BRL, as duas ativas e com forma de pagamento
- **Resultado em:** seção Acessos do [[04-clientes/churrascodaelite/cliente|cliente]] e kanban
- **Decisões:** nenhuma. A conta a usar fica com o Guilherme
- **Próximo passo:** auditoria de pessoas e parceiros da BM e escolha da conta

### 2026-11-13 · Grupo de 10 a 12/11, primeira leitura pela rotina
- **O que:** a rotina WhatsApp diário registrou as 23 mensagens do grupo, desde a criação em 10/11. O link de pagamento da Wise e os dados bancários foram omitidos da fonte
- **Resultado em:** `fontes/2026-11-13-whatsapp-grupo.md`
- **Decisões:** nenhuma nova. Os fatos do período já estavam na nota e no kanban desde 12/11: identidade visual (Lucas, 11/11), IBAN pedido e enviado (12/11), imagem do Lucas às 10h58 que não baixou, e a LP com lista de espera mais os primeiros anúncios prometidos pelo Guilherme para 13/11. O "Valeuu Lucas" das 16h45 não diz se a imagem era o comprovante, então o pagamento segue sem confirmação
- **Próximo passo:** LP com lista de espera e anúncios de seguidores e da base para a LP em 13/11, o que depende do acesso à BM e à conta de anúncios, ainda não registrado

### 2026-11-12 · Fechamento e entrada no vault
- **O que:** proposta marcada como fechada, pasta do cliente criada (nota, kanban e log), grupo do WhatsApp incluído na rotina diária e lembrete dos 3 meses agendado
- **Resultado em:** [[04-clientes/churrascodaelite/cliente|cliente]], [[05-comercial/propostas/churrascodaelite-2026-11|proposta]], [[00-sistema/whatsapp-grupos]] e a tarefa agendada `churrascodaelite-rediscutir-setup` (12/02/2027, 9h)
- **Decisões:** escopo em tráfego pago, estratégia como apoio pontual e ajustes na LP do curso. 350 € por mês, sem setup e sem os 10% nos 3 primeiros meses (Guilherme, 12/11/2026). O grupo entra na rotina desde 10/11, data em que foi criado, para a primeira leitura pegar a conversa inteira
- **Próximo passo:** o Guilherme define a meta, o contrato e a data de início do mês 1, e pede os acessos da BM e da conta de anúncios

## 26/11 · Mensagem de carrinho aberto para o grupo
- **O que:** a pedido do Guilherme, mensagem de abertura da Black para o grupo da promoção, para 27/11, em [[entregas/2026-11-27-mensagem-carrinho-aberto]]. Link com UTM do grupo, que chega à Hotmart como `src=whatsapp`
- **Próximo passo:** Guilherme revisa e manda (ou passa ao Lucas) a 27/11

## 26/11 · O curso tem 3 módulos, não 8
- **O que:** pelos prints da área de membros da Hotmart (Guilherme), o curso tem 3 módulos e 6 aulas: Abertura (apresentação dos parceiros), Churrasco na prática (técnicas para eventos; Lucas com começar do zero, gestão, planeamento, logística e marketing digital; Hélio com raças, idade, alimentação e cortes; Samuel com higiene, HACCP e planeamento) e Mentoria do Lucas (aula final). A LP vinha da página do Framer e dizia 8 módulos
- **Corrigido e publicado** na lista e na página de vendas: grade de 3 módulos, "3 módulos e 6 aulas" nos números e no preço, "6 aulas" nos passos, e o FAQ do equipamento passou a "Preciso de ter tudo montado para começar?". Conferido no ar. A mensagem do grupo foi ajustada igual, sem IA e sem "sem equipamento"
- **Em aberto:** a LP ainda cita IA na dor "Queres crescer rápido" e em "O que ganhas". O título da aula do Lucas aparece cortado na Hotmart ("marketing digital e intr..."), então não dá para confirmar se fala de IA. A descrição do Samuel na equipa ("técnicas de churrasco e gestão de eventos") também difere da aula dele (higiene e HACCP)
- **Próximo passo:** commit da fonte, com o OK do Guilherme
- **Decisão (Guilherme, 26/11):** a IA fica na LP, porque o Lucas fala de IA na aula dele. Voltou também à mensagem do grupo, no item da gestão

## 26/11 · Garantia de 15 dias e o curso como aulas gravadas
- **O que:** o Guilherme corrigiu a garantia, que é de 15 dias, não 7, e explicou que o curso são as aulas gravadas de um workshop presencial. Depois vêm um workshop mais completo e, por último, a mentoria. A LP dizia 7 dias em 5 lugares nas vendas e 3 na lista, e o selo era uma imagem com o "7" desenhado, que virou um selo em texto (HTML e CSS). Publicado e conferido no ar
- **Mensagem do grupo:** ajustada com 15 dias, "aulas gravadas do nosso workshop presencial" e uma linha sobre ser o primeiro passo, sem detalhar os próximos produtos
- **Em aberto:** a seção "Mais do que churrasco" e o FAQ do bónus falam de mentoria logo depois do workshop, sem o workshop completo no meio. Não é falso, mas não mostra a escada nova. Não mexi
- **Próximo passo:** commit da fonte (3 módulos e garantia), com o OK do Guilherme
- **Commit (26/11):** `c5b750a` na main, sem push

## 27/11 · Vendas da Black na Hotmart
- **O que:** a pedido do Guilherme, conferi a conta da Hotmart do Lucas (Chrome, perfil do Gustavo, já logada como Lucas Oliveira) às 17h51. Zero transações de 28/10 a 27/11, com todos os status marcados (aprovada, completa, aguardando pagamento, iniciada, cancelada etc.), e zero em recuperação de vendas

## 29/11 · Campanha de carrinho aberto, só seguidores
- **O que:** a pedido do Guilherme ("urgente"), campanha `Vendas | Quente | Black Week` (`120250866939150559`) montada em rascunho pelo MCP na CA01, com os dois vídeos curtos do Lucas de 27/11 (VL-14 e VL-15), um conjunto por vídeo, só o público `Seguidores IG`. Ficha em [[campanhas/vendas-quente-black-week]]
- **Decisões (Guilherme, 29/11):** 10 € por dia (5 € por conjunto), sem data de fim, ele pausa à mão. Otimiza pelo `InitiateCheckout` da página de vendas
- **Fora:** o VL-16 (`IMG_2915`, 70 s), gravado para o grupo, com preço, "hoje é sexta" e a promessa de um encontro presencial em fevereiro
- **Correção:** 30/11/2026 é segunda-feira, não domingo. A mensagem do grupo de 27/11 dizia "domingo, 30 de novembro", e o Lucas diz "até domingo" no vídeo. A página conta até 30/11 às 24h
- **Próximo passo:** Guilherme confere a "Configuração do criativo" no Ads Manager e publica (ou dá o OK para o Claude publicar)
- **Correção (29/11, Guilherme):** o rascunho aparecia no Ads Manager sem o público de seguidores e com o Advantage+ ativado. A campanha foi refeita pausada pela Marketing API (`120250867134260559`), com público e Advantage+ conferidos na leitura, e os anúncios estão em análise. O rascunho antigo (`120250866939150559`) fica para descartar com o OK do Guilherme. Detalhe na ficha
- **No ar (29/11):** o Guilherme corrigiu o rascunho no Ads Manager e publicou a `120250866939150559`. Revisão do Claude na API: público e Advantage+ certos, mas a expansão do público ficou ligada nos dois conjuntos, a UTM do VL-14 saiu como `vl-15` e o "image_animation" ficou ligado. A campanha que o Claude criou pela API (`120250867134260559`) ficou duplicada e pausada, para arquivar. Detalhe na ficha
- **Expansão do público (30/11):** o Guilherme decidiu deixar ligada nos dois conjuntos. Nada mudou na campanha, e a duplicada pausada segue sem arquivar

## 02/12 · Leitura da captação de seguidores
- **O que:** a pedido do Guilherme, leitura da `Seguidores | Frio | Perfil` e da fila de posts. A `Vendas | Quente | Black Week` está pausada (Guilherme, para rever estratégia e preço do curso)
- **Resultado:** só o `Homem | IG-01` no ar, 0,26 € por seguidor desde 18/11 e 0,29 € nos últimos 7 dias. A lista de 13/11 é a fila: IG-03 não está disponível para anúncio, o próximo é o IG-04
- **Resultado em:** [[campanhas/seguidores-frio-perfil|ficha]] e [[2026-11-13-posts-para-captacao|lista de posts]]
- **Próximo passo:** subir o IG-04 num conjunto novo e comparar em 3 dias
- **Correção (02/12, Guilherme):** o MCP cria, sim, o conjunto de visita ao perfil. Conjunto IG-04 (`120250918933010559`, 5 € por dia) e anúncio (`120250918934560559`) criados em rascunho e validados
- **Publicado (02/12):** com o OK do Guilherme. O orçamento publicou como 7 € e não 5 €; corrigido e conferido na API. Campanha de seguidores agora com 12 € por dia (IG-01 7 €, IG-04 5 €). Leitura de comparação em 05/12

## 04/12 · Report no grupo
A pedido do Lucas, report curto enviado no grupo "Churrasco da Elite - Tráfego" com o OK do Guilherme, números da Meta até 04/12: 303,42 € investidos; seguidores 548 a 0,25 € (135,87 €); Black Week 14 finalizações de compra iniciadas a 2,36 € (33,08 €); lista de espera 37 inscritos a 3,63 € (134,47 €). Finalização é o InitiateCheckout, não venda: as vendas estão na Hotmart.

## 08/12 · Reunião de 03/12 com o Lucas registrada
Transcrição do Gemini (Gmail e Drive do guitrafegopago) salva em [[fontes/2026-12-03-reuniao-lucas|fontes]]. Decisões: dois funis em paralelo, com o de clientes de eventos primeiro; curso a 19,90 € como produto de entrada, relançado em janeiro com tráfego direto para a página de vendas, sem grupo de WhatsApp; 350 € por mês mantidos até janeiro, vencimento todo dia 10; site novo com SEO e otimização para IA. Acesso ao G-Spark já dado; Capsul e WhatsApp de teste pendentes do Lucas. Dez tarefas novas no quadro do cliente.
- **Conflito a decidir:** testar tráfego do curso "em uma semana" (reunião) contra o pedido do Lucas em 04/12 de anunciar só o churrasco por enquanto

## 08/12 · Mapa de serviços e pontos de contato
Lido no navegador, a partir de `bio.churrascodaelite.pt`: serviços de evento, formação e loja, todos os canais de contato e 7 inconsistências (dois telefones, empresa e endereço errados na loja, curso em três páginas com três preços, site oficial que é loja de dropshipping, bio sem rastreio). Resultado em [[entregas/2026-12-08-mapa-servicos-e-contatos]]. O Guilherme decidiu esperar para iniciar o tráfego do curso.

## 08/12 · Funil de captação de clientes, rascunho
A auditoria da estrutura atual parou: o acesso ao Genspark é só contato no GenTeam e o Kapso não veio. O Guilherme decidiu estruturar do zero. Rascunho em [[entregas/2026-12-08-funil-captacao-clientes]], no modelo do Apex, com 3 decisões dele e 7 insumos do Lucas.

## 08/12 · Protótipo da página de orçamento
Decisões do Guilherme: formulário antes do WhatsApp, anúncios para a página de orçamento dentro de um site único (eventos, curso, produtos), verba depois. A página de orçamento é landing completa, e a bio aponta para o site principal. Protótipo em Astro em `agencia_marketing/clients/churrascodaelite/site/`: `/orcamento` (formulário em 2 passos no topo, serviços, extras, tipos de evento, como funciona, Lucas e TV, opiniões do Google, perguntas) e `/obrigado` (resumo e WhatsApp com a mensagem preenchida). Conferido no navegador, computador e celular, e o envio de teste chegou ao obrigado. Sem Pixel, sem planilha e com noindex. Não publicado, não commitado. Rascunho de mensagem ao Lucas pedindo os insumos, à espera do ok.

08/12, depois: o Guilherme achou o design "BEM fraco". Refeito do zero: direção editorial de catering premium, Fraunces com itálico dourado e Manrope, fotos em moldura de arco, faixa de fotos em movimento, carrossel de opiniões, processo com linha dourada, retrato do Lucas com moldura, fecho em tela cheia, grão de papel e brilho de brasa. Celular com o formulário logo após o título e os serviços em carrossel de arrastar. Conferido nos dois tamanhos, envio de teste ok.

08/12, depois: formulário do site comparado com o Google Form do Lucas. Com o ok do Guilherme, entraram no passo 2, opcionais, "Crianças" e as caixinhas "Bar móvel", "Mesa de entradas" e "Decoração"; o resumo do obrigado e a mensagem do WhatsApp levam os dois. Ficaram de fora o "contato preferido" (o canal agora é o WhatsApp) e o campo livre de "serviços adicionais".

08/12, depois: ajuste fino para celular, conferido em 375 e 360 px, sem rolagem lateral. Seções mais curtas (a página caiu de 9.710 para 8.433 px de altura em 375), títulos menores, botões do meio da página tirados no celular (a barra fixa já leva ao formulário, e ela some no fecho, que tem o próprio botão), opiniões e serviços em carrossel de arrastar, processo e retrato compactos, botões do formulário sem quebrar linha.

08/12, depois: dois ajustes de celular pedidos pelo Guilherme. "Visto na TV" virou cartão em pé com a foto grande (largura total, 4:3); os tipos de evento abaixo da faixa de fotos viraram grelha 2x2 de pílulas iguais, sem separadores e sem quebra de linha. Conferido em 375 e 360 px.

08/12, depois: segunda rodada de design com ideias dos modelos do webild.io (Seaside Hotel, Coffee Shop), a pedido do Guilherme, para sair do padrão. Entraram: títulos que sobem palavra por palavra, foto da abertura que abre de uma moldura até a tela cheia, indicador de leitura na lateral (computador), selo redondo girando no retrato do Lucas, "Como funciona" como cúpula com texto na curva, depoimentos do Google em letra grande passando por cima de uma foto fixa (no lugar do carrossel) e rasto de fotos que segue o rato no fecho (só com rato). Tudo desliga com "reduzir movimento". Conferido no computador (1366) e no celular (375), sem rolagem lateral.

08/12, depois: o Guilherme achou o bloco de depoimentos "muito grande e distante" e aprovou o resto. Refeito como cartões: título "Quem já recebeu o nosso fogo.", selo 4,8 com link para o Google, o depoimento da Maria Vaz (batizado) em destaque à esquerda e três cartões à direita, cada um com estrelas, texto, iniciais em círculo dourado e nome. No celular, os cartões empilham. Conferido nos dois tamanhos.

08/12, depois: o Guilherme deixou a planilha para depois ("primeiro estruturar todas as páginas e sites, depois as configurações pós site"). Site único estruturado no protótipo, com menu e rodapé: home de eventos (`/`), `/orcamento` (landing dos anúncios, sem menu), `/obrigado`, `/casamentos` e `/empresas` (botão já leva o tipo ao formulário), `/sobre` (linha do tempo do Lucas), `/curso` (curso online na Hotmart e workshop presencial de março de 2027, lista de espera), `/loja` (9 produtos da Shopify, compra lá) e `/blog` (estrutura vazia). Secções viraram componentes reaproveitados. Conferido no computador e no celular, sem rolagem lateral. Pendentes: preço do curso na Hotmart (a página mostra 19,90 € + IVA, combinado em 03/12), domínio, Pixel, onde gravar o pedido.

08/12, depois: SEO e GEO montados no site. Mapa do site (sem orçamento, obrigado e blog vazio), robots.txt que abre às IAs quando o site for ligado, llms.txt gerado dos dados das páginas, dados estruturados (negócio, migalhas, perguntas frequentes, curso), imagem de partilha e ícone, títulos curtos, URLs sem barra no fim. Um interruptor só (`config.indexar`) tira o noindex ao publicar; testado ligado e desligado, ficou desligado. Fica para a fase de configuração: Search Console e Bing com o mapa do site, link do perfil do Google para o site novo, telefone e morada iguais em todo lado (Facebook e loja estão errados) e um post por semana no blog. O Guilherme vai pedir fotos melhores ao Lucas.

## 22/12 · Mapa do atendimento atual
A pedido do Guilherme, leitura da Kapso e do Genspark, sem alterar nada, para reestruturar o atendimento com a base da Apex e um CRM. Mapa visual em [[entregas/2026-12-22-mapa-atendimento-atual.canvas|canvas]] e detalhe em [[entregas/2026-12-22-atendimento-atual|nota]].
- **Achados:** IA "Heloísa" na Kapso; o Base44 faz o orçamento e guarda memória e etapa; os follow-ups parecem sair de rotinas no Claude do Lucas (dedução)
- **Urgente:** crédito da Kapso em 1,21 US$; 52 de 112 mensagens prontas falharam, com erro de pagamento da Meta (131042); a IA ainda vende o curso como Black Friday a 49,90 €
- **Limite:** o acesso ao Genspark é só um contato no chat, e o Base44 pede login do Lucas
- **Próximo passo:** chamada com o Lucas para ver o Genspark, as rotinas do Claude e o Base44

## 22/12 · Custo atual e plano do atendimento novo
- **Custo de hoje:** cerca de 155 € por mês; só os 64 € da Kapso com a IA são medidos, o resto é preço de tabela
- **Base da Apex:** dá para replicar, com CRM, orçamento em PDF e follow-up por construir. Testado: o cadastro recusa telefone de Portugal e o envio oficial só manda texto
- **Custo previsto:** cerca de 57 € por mês, se o Lucas cancelar Kapso, Claude, Genspark e Base44
- **Aguarda:** o Lucas liberar o Base44, pedido pelo Guilherme em 22/12. Só depois da coleta completa se decide a adaptação da Apex e os custos. Plano guardado em [[entregas/2026-12-22-plano-atendimento-novo|nota]]

## 22/12 · Fluxo atual passo a passo
Conversa da IA mapeada mensagem a mensagem e comparada com o formulário do Google, em [[entregas/2026-12-22-fluxo-atual-passo-a-passo|nota]] e no bloco 9 do mapa. Nada alterado na Kapso.
- **Repetição:** a IA não lê o formulário. Se o telefone não tem memória no Base44, pede de novo tipo, data, pessoas, local, crianças e e-mail
- **Só a IA pergunta:** hora de servir, idade das crianças, vegetarianos, menu e acompanhamentos
- **Direção do Guilherme para o fluxo novo:** recolher o máximo no formulário do site e a IA chamar no WhatsApp já com o menu
- **Falta confirmar com o Lucas:** qual ferramenta lê o formulário do Google e por onde envia o menu

## 22/12 · Perguntas do site, do Google e da IA comparadas
Em [[entregas/2026-12-22-perguntas-formularios-e-ia|nota]]. Google e site novo batem; faltam no site hora de servir, crianças por idade, vegetarianos e se já tem espaço. Menu e acompanhamentos ficam no WhatsApp, depois do PDF. Proposta de formulário em 3 passos aguarda o ok do Guilherme. Nada alterado no site.
