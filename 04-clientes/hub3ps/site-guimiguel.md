---
tipo: site
cliente: hub3ps
atualizado: 2026-12-16
autor: claude
---
# Site guimiguel.site

> **Estado atual:** desde 16/12/2026 a home é a bio, com três botões (cliente, agente de WhatsApp e consultoria); o site de captação fica em `/servicos/` e na home só para quem vem de anúncio. No ar desde 29/10/2026 e revisado para captação em 30/11. Todo lead vai para a planilha, com UTM, e o Pixel dispara `Lead` e `Contact`. Desde 30/11 o formulário também registra o funil (quem abriu, onde parou) nas abas Funil, Visitas (uma linha por pessoa) e Resumo. Testado em produção em 30/11.

Site pessoal do Guilherme e link da bio do @guimiguelmkt. É **o site de captação de clientes** (decisão do Guilherme em 27/11/2026). O `hub3ps.com` é outro site, fora da Vercel, com fonte em `hub3ps-site`.

## Onde fica
- **Fonte:** `agencia_marketing/clients/hub3ps/site-guimiguel/` no repo `hub3ps/agencia_marketing` (desde 30/11; antes ficava em `~/Desktop/site-guimiguelmkt`, sem Git). HTML estático, configurações em `config.js`. A `dist/` é gerada e fica fora do Git
- **Publicar:** `python3 build.py --deploy`, dentro da pasta do site, que gera a `dist/` e publica em produção. O push no repo **não** publica: a Vercel deste site não está ligada ao Git
- **Vercel:** projeto `bio-guimiguelmkt` (time hub3psmarketing), em `www.guimiguel.site`, `guimiguel.site` (redireciona) e `bio.hub3ps.com`
- **Link de anúncio:** `https://www.guimiguel.site/?aplicar&utm_...` abre o formulário direto

## Bio, a home do site (no ar desde 16/12/2026)
Pedido do Guilherme em 15/12: deixar o site atual "arquivado" e ter uma bio com botões bonitos e diferentes, com formulário para clientes e formulário para consultoria. Publicada em 16/12.
- **Fonte:** `bio/` dentro da pasta do site (`index.html`, `bio.css`, `bio.js`). Ver no Mac: servidor `site-guimiguel` do `.claude/launch.json`, em `http://localhost:4340/bio/?teste`
- **Visual:** os dois botões são chaves de liga/desliga, como a que ativa uma campanha. Toque ou arraste liga, e a cor da chave toma a tela com o formulário dentro. A ideia foi aprovada pelo Guilherme em 15/12; a primeira paleta (cinza, azul e laranja) foi recusada
- **Paleta: preto e branco**, escolhida pelo Guilherme em 15/12. Cada chave tem um tom: branco (cliente), cinza claro (agente) e cinza escuro (consultoria)
- **Topo (pedido do Guilherme em 15/12, "mais completo"):** foto, mini bio, 4 países com bandeira desenhada em SVG (emoji de bandeira não aparece no Windows), Tech Provider da Meta, +R$ 15 milhões investidos e link para o [case do app fitness](https://www.guimiguel.site/cases/app-fitness/). Só número já liberado em [[04-clientes/hub3ps/perfil/resultados|resultados]]
- **Sem "operação inteira rodando em IA"** (Guilherme, 15/12): ele não quer passar a ideia de que a IA faz a maior parte; ela ajuda no operacional
- **Agente de WhatsApp como produto:** terceira chave, "Quero IA no WhatsApp". Tech Provider fica no topo como credencial. Sugestão do Claude em 15/12, a validar. Abre o formulário de cliente com o serviço já escolhido (`data-open-form="agente"`)
- **Formulário de cliente:** o mesmo do site, com as mesmas perguntas, a qualificação e a agenda
- **Formulário de consultoria:** perfil, no que quer ajuda, investimento (só para quem já anuncia), quando quer começar e contato. Termina no WhatsApp, sem agenda. Perguntas propostas pelo Claude, a validar
- **Código:** um `form.js` só para o site e a bio. `data-open-form="consultoria"` abre o ramo novo; sem valor, abre o de cliente, como antes. `?consultoria` no link abre direto
- **Planilha:** sem mudar o Apps Script, o lead de consultoria cai na aba Leads com a coluna Serviço "Consultoria · perfil · ajuda". No Funil, a coluna Botão traz `bio-cliente`, `bio-agente` ou `bio-consultoria`
- **Bio na home** (decisão do Guilherme em 15/12). `guimiguel.site` abre a bio; o site de captação vai para `/servicos/` e continua aparecendo na home só para quem vem de anúncio, pela `utm_medium=paid` do link. Nenhum anúncio precisa mudar. **Anúncio novo sem `utm_medium=paid` cai na bio**
- **Como funciona:** `rewrites` do `vercel.json`, gerado no `build.py`. Só vale porque não existe `index.html` na raiz da `dist/`
- **Prévia:** `python3 build.py --previa` sobe na Vercel sem mexer na produção (abre com o login da Vercel).
- **SEO:** a home leva os dados de pessoa e serviço; as perguntas frequentes ficam em `/servicos/`, com canônica própria e no sitemap
- TODO: formato, preço e público da consultoria

## Formulário e destino do lead
- **Perguntas por serviço (desde 01/12, aprovado pelo Guilherme):** serviço primeiro, depois um ramo próprio
  - Automações com IA: o que quer automatizar (várias opções: atendimento, vendas e CRM, cobrança, operação, conteúdo) e clientes por mês (até 30, 30 a 100, 100 a 500, 500+)
  - Agente de IA no WhatsApp: atendimentos por dia (até 10, 10 a 50, 50 a 200, 200+) e canais (várias opções)
  - Estrutura completa e Ainda não sei: atendimentos por dia
  - Depois, para todos: segmento, faturamento, investimento em anúncios (só para tráfego, estrutura completa e ainda não sei), quando quer começar e contato
- **Faixas do Brasil:** faturamento até R$ 30 mil, 30 a 100 mil, 100 a 400 mil, 400 mil a 1 milhão, acima de 1 milhão; investimento ainda não, até R$ 3 mil, 3 a 10 mil, 10 a 30 mil, acima de 30 mil. Sem etapa de preço do serviço (decisão do Guilherme em 01/12, "por enquanto")
- **Qualificação (`qualify(lead)` no `config.js`):** não qualifica quem só está pesquisando, nem quem fatura na menor faixa e ao mesmo tempo não investe ou investe na menor faixa, ou tem o menor volume (atendimentos ou clientes)
- **Contato (desde 02/12): só nome e WhatsApp obrigatórios.** Nome basta ter 2 letras; WhatsApp válido (DDD real e celular com 9 no Brasil, 9 dígitos em Portugal), gravado no formato internacional. E-mail, Instagram e site são opcionais e só conferidos se preenchidos. Motivo: em 02/12 um lead do CAP-02 desistiu depois de três erros de uma vez (nome, e-mail, site), e a Liiah travou duas vezes no site. E-mail, quando vem: formato, bloqueio de endereço de mentira (`teste@`, `asdf@`, `exemplo.com`) e domínio com servidor de e-mail (MX no dns.google; deixa passar se a consulta falhar). Domínio parecido com provedor (gmal.com, sol.com.br) só gera aviso "não seria @gmail.com?": enviando de novo, passa, para não barrar domínio próprio da empresa. Caixa inventada em domínio real não dá para barrar no navegador. Quem é qualificado e não deu e-mail informa na agenda, antes de confirmar; nesse caso o e-mail fica só na aba Agendamentos
- **Planilha Leads:** colunas novas E-mail, Instagram, Site (vazias quando a pessoa não preenche), O que quer automatizar, Clientes por mês, Canais de atendimento. A "Pergunta nº" do Funil varia conforme o serviço; o Resumo conta as etapas pelo nome da pergunta
- **Planilha:** todo lead, qualificado ou não, vai para [Leads | guimiguel.site](https://docs.google.com/spreadsheets/d/1Zr94Ohehb4PTlZbJvDJ-fptOlNcOU52TciNznz_Xkik/edit), na pasta da Hub3Ps no Drive, pelo Apps Script `integracoes/google-sheets-leads.gs`, implantado pelo Guilherme em 30/11
- **WhatsApp:** o qualificado vê o botão com as respostas na mensagem. O não qualificado é levado ao Instagram
- **Nada interno no que o lead vê:** mensagem de WhatsApp e convite da agenda levam só as respostas dele. A linha `Ref:` (campanha e anúncio) saiu da mensagem em 02/12, depois de aparecer na conversa do Italo; a origem do lead fica só na planilha
- **UTM e `fbclid`:** guardados na sessão e gravados na planilha (desde 30/11)

## Funil do formulário (desde 30/11)
Pedido do Guilherme em 30/11: saber quem começou a preencher e onde parou.
- **Aba Funil:** uma linha por evento, com código da visita, UTMs, idioma, celular ou computador e o botão que abriu o formulário (`hero`, `menu`, a seção, `rodape` ou `link-aplicar`). Eventos: `abriu`, `respondeu` (pergunta nº e resposta), `voltou`, `erro_contato` (campo com erro, sem o valor), `enviou` (qualificado ou não), `whatsapp` e `abandonou` (fechou ou saiu da página, com a pergunta em que parou)
- **Aba Visitas:** uma linha por pessoa, a mais recente no topo: início, anúncio, conjunto, botão, aparelho, idioma, vezes que abriu, última pergunta respondida (com a resposta), onde parou, se enviou, se é qualificado, se clicou no WhatsApp e o nome, quando virou lead (pedido do Guilherme em 30/11, para não misturar as ações de pessoas diferentes)
- **Antes do envio a visita é anônima.** Nome e WhatsApp digitados e não enviados não são gravados
- **Aba Resumo:** visitas únicas por etapa e, por anúncio (`utm_content`), quantas abriram, chegaram ao contato e enviaram. Calculada pelo script, sem fórmula (as fórmulas deram `#ERROR!` na planilha em pt-BR)
- **Aba Leads:** ganhou as colunas `Teste` e `Visita`; a visita liga o lead às linhas dele no Funil
- **Pixel:** `AbriuFormulario` e `RespondeuPergunta` (personalizados), para público de quem abriu e não enviou
- **Modo teste:** `?teste` no link não carrega o Pixel e marca as linhas com `Teste: Sim`, que ficam fora do Resumo. Use sempre que testar com a campanha no ar
- **Ordem de publicação:** mudança no Apps Script vai **antes** do site, senão o evento novo cai como lead na aba Leads. Copiar o código com `LANG=en_US.UTF-8 pbcopy`, senão os acentos quebram (aconteceu em 30/11)
- **Gravação primeiro:** o envio grava a linha com uma trava curta (até 30 s de espera) e libera. Visitas e Resumo só são recalculados quando ninguém está gravando; se estiver, o próximo envio recalcula. Para atualizar na mão: menu **Funil > Atualizar Visitas e Resumo** na planilha

## Agenda de chamada (ligada para todos desde 01/12)
Pedido do Guilherme em 01/12: o lead qualificado agenda uma chamada de vídeo direto no formulário. Estrutura própria, sem Calendly ou Cal.com (decisão dele).
- **Como funciona:** depois do envio, o qualificado vê dias e horários livres no fuso dele, informa o e-mail e confirma. O Apps Script lê a agenda `guitrafegopago@gmail.com` (Freebusy), confere de novo o horário, cria o evento "Conversa com Guilherme · Nome" com Google Meet e convida a pessoa. A descrição leva as respostas e o contato; o convidado vê essa descrição, então nada de campanha ou anúncio nela
- **Regras:** segunda a sexta, 9h às 11h30 e 13h às 18h (Brasília), 30 min, antecedência mínima de 1h30, até 7 dias à frente, 30 min livres em volta de qualquer compromisso, no máximo 4 por dia. Constante `AGENDA` no Apps Script
- **Registro:** aba Agendamentos; evento `agendou` no Funil e coluna "Agendou" em Visitas e Resumo; Pixel `Schedule` só quando agenda de verdade. Sem horário livre ou com erro, cai no botão do WhatsApp
- **Ligada:** `agenda: true` no `config.js` desde 01/12, a pedido do Guilherme depois de revisar a prévia. Para desligar, `false` e publicar: o qualificado volta a ver só o botão do WhatsApp
- **Visual:** "1. Escolha o dia" em cartões numa linha (semana, número, mês) e "2. Horários livres na <dia>" num painel separado; botão centralizado. O primeiro desenho (dias em pílulas logo acima dos horários) confundiu o Guilherme: parecia que cada horário era de um dia
- **O que bloqueia horário:** só evento da agenda principal marcado como "Ocupado", mais 30 min antes e depois. Evento de dia inteiro vem "Disponível" e não bloqueia; evento em outra agenda da conta também não
- **Permissão:** o Apps Script precisa do serviço avançado Google Calendar API e da permissão da agenda, dada rodando `testarAgenda` no editor (01/12)

## Idiomas (desde 30/11)
- **pt-BR** (padrão, o texto do HTML) e **pt-PT**, com seletor de bandeiras no topo. Abre no idioma do aparelho (pedido do Guilherme em 30/11): vale a escolha salva no seletor; sem ela, o primeiro português da lista do aparelho (pt-PT ou pt-BR); se o aparelho diz só "pt" ou não está em português, o fuso de Portugal decide; no resto, pt-BR
- A tradução está em `i18n.js`, frase por frase. **Texto novo no HTML precisa da versão pt-PT lá**, senão aparece em pt-BR para quem está em Portugal
- **Mercado é separado do idioma (desde 01/12):** o formulário trata como Portugal quem vem do conjunto de Portugal (`utm_term` com "portugal"), quem está no fuso de Portugal ou quem tem o site em pt-PT. Para essa pessoa: faixas em euro próprias, telefone com +351 acrescentado sozinho em número de 9 dígitos, mesmo com o aparelho em pt-BR. Motivo: o primeiro lead de Portugal (Ronaldo, 01/12) tinha o celular em pt-BR, viu os valores em reais e saiu como não qualificado
- **Faixas de Portugal** (refeitas em 01/12 junto com as do Brasil, mesmas chaves): faturação até 10 mil €, 10 a 30 mil €, 30 a 100 mil €, 100 a 300 mil €, acima de 300 mil €; investimento ainda não, até 1.000 €, 1.000 a 3.000 €, 3.000 a 10.000 €, acima de 10.000 €
- Em pt-PT, "Infoprodutos" aparece como "Cursos e produtos digitais"

## SEO e busca por IA (desde 01/12/2026)
Pedido do Guilherme em 30/11: o site preparado para o Google e para buscas e indicações por IA.
- **Título:** "Guilherme Miguel · Gestor de tráfego pago e IA". Canônica em `https://www.guimiguel.site/`, que junta o sem www, o `bio.hub3ps.com` e os links com `?aplicar` e UTM
- **Dados estruturados (schema.org):** `Person`, `ProfessionalService` (serviços, países atendidos, Instagram) e `WebSite` no `index.html`. O `FAQPage` é gerado pelo `build.py` a partir das perguntas da página: pergunta nova no FAQ entra sozinha no schema
- **`robots.txt`** libera por nome os robôs de busca e de IA (Google, Bing, GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended e outros) e aponta o sitemap. **`sitemap.xml`** gerado no build, com a data do dia
- **`llms.txt`:** resumo do site para IAs, na raiz da fonte. **Texto novo no site que mude o que está nele precisa ser atualizado lá também**, só com o que está no site
- **Compartilhamento:** OG e card do X com URL e imagem absolutas. A foto tem 288 px: a prévia sai pequena; uma imagem 1200x630 melhoraria
- **Falta:** cadastrar no Google Search Console e no Bing Webmaster Tools (o Bing alimenta a busca do ChatGPT), com o login do Guilherme ([[08-tarefas/notas/hub3ps - Cadastrar o guimiguel.site no Google Search Console e no Bing|tarefa]]). O pt-PT troca o texto por JavaScript e não é visto pelos buscadores: para ranquear em Portugal, precisaria de URL própria (`/pt-pt/`)

## Pixel
`guimiguelmkt` (`1107822155310882`), na BM Hub3Ps (`1646408873143171`). Só navegador, sem CAPI.

| Evento | Quando |
|---|---|
| `PageView` | ao carregar |
| `Lead` | formulário enviado por lead qualificado |
| `LeadNaoQualificado` (personalizado) | formulário enviado por lead não qualificado |
| `Contact` | clique em "Falar no WhatsApp" (desde 30/11) |
| `AbriuFormulario` (personalizado) | abriu o formulário, com o botão (desde 30/11) |
| `RespondeuPergunta` (personalizado) | respondeu uma pergunta, com o número (desde 30/11) |

Até 27/11 o Pixel nunca tinha recebido um `Lead`. O primeiro foi o teste de 30/11.

## Prova social no site
- Bandeiras do Brasil, EUA, Portugal e Nova Zelândia, "clientes em 4 países" (pedido do Guilherme em 27/11)
- "Tech Provider da Meta, com a API oficial do WhatsApp": o app da Hub3Ps foi aprovado em 17/11/2026 ([[08-tarefas/notas/apex - App da Hub3Ps aprovado pela Meta como Tech Provider|tarefa]]). **Não chamar de "parceiro da Meta"**: é outro programa da Meta
- Símbolo da Meta, em azul, ao lado da frase do Tech Provider no topo (pedido do Guilherme em 30/11, que consultou as regras de marca da Meta)
- "+R$ 15 milhões investidos": confirmado pelo Guilherme em 27/11
- Cases: [app fitness](https://www.guimiguel.site/cases/app-fitness/), em `cases/app-fitness/index.html`, no ar desde 01/12/2026. Em 02/12 perdeu o nome da MFit, a pedido do Guilherme, para servir em qualquer prospecção; `/cases/mfit` redireciona (308) pelo `vercel.json` gerado no `build.py`. Números do relatório de desempenho da MFit ([[04-clientes/hub3ps/perfil/resultados|resultados]]). Página nova entra na lista `PAGES` do `build.py`, que a copia e põe no sitemap. Só em pt-BR, sem a troca de idioma. A página inicial ainda não tem link para ela
- Depoimentos: TODO, só reais e com autorização

## Histórico
- 2026-12-16 · bio publicada na home e site de captação em `/servicos/`; conferidos no ar a home, o link dos anúncios, case, currículo e os três formulários (com o envio simulado). Versão anterior, para voltar atrás: deploy `bio-guimiguelmkt-9xbha8jvo` na Vercel
- 2026-12-03 · currículo em `/curriculo/`, com PDF de 2 páginas gerado pelo Chrome no `build.py` (lista `PDFS`); o layout de celular vale só na tela (`@media screen`), senão o PDF sai com 4 páginas; publicado e conferido no ar
- 2026-12-02 · case sem o nome do cliente: endereço novo `/cases/app-fitness/`, redirecionamento do antigo, publicado e conferido (commit `f78e162`)
- 2026-12-02 · contato só com nome e WhatsApp obrigatórios; e-mail pedido na agenda quando falta (commit `bd2f74d`)
- 2026-12-02 · tirada a linha `Ref:` da mensagem de WhatsApp e a linha do anúncio do convite da agenda: o lead via dado interno
- 2026-12-01 · case da MFit em `/cases/mfit/`: resultados de Meta e Google, custo mês a mês e a estratégia em 6 pontos; build com `PAGES`; publicado e conferido no ar, no desktop e no celular (commit `11c0d97`)
- 2026-12-01 · agenda ligada para todos; nome sem sobrenome; e-mail mais rígido sem barrar domínio próprio; agenda redesenhada; testado em produção (commit `1bb3bca`)
- 2026-12-01 · formulário refeito: perguntas por serviço (automação e agente com perguntas próprias), faixas maiores de faturamento e investimento, contato obrigatório e conferido com e-mail, Instagram e site; Apps Script e site publicados, lead de teste conferido na planilha com as colunas novas
- 2026-12-01 · agenda de chamada para o qualificado, em prévia (`?agenda`); agendamento real de teste conferido na agenda e na planilha e apagado em seguida
- 2026-12-01 · formulário de Portugal pelo país, não pelo idioma: faixas em euro próprias, +351 automático; testado como visitante de Portugal com aparelho pt-BR
- 2026-12-01 · SEO e busca por IA: schema.org (Person, ProfessionalService, WebSite e FAQPage gerado), canônica, OG e card do X, `robots.txt`, `sitemap.xml` e `llms.txt`; publicado e conferido no ar
- 2026-11-30 · aba Visitas e gravação que não espera o recálculo; menu Funil na planilha; testado em produção com `?teste`
- 2026-11-30 · funil do formulário na planilha (Funil e Resumo) e no Pixel, modo `?teste`; testado em produção sem Pixel (commit `e732f32`)
- 2026-11-30 · fonte movida para `agencia_marketing/clients/hub3ps/site-guimiguel/` e versionada (commit `d6a8834`)
- 2026-10-29 · site publicado
- 2026-11-30 · pt-PT com seletor de idioma, telefone internacional e valores em euro; símbolo da Meta no Tech Provider
- 2026-11-30 · revisão para captação: planilha, UTM, `Contact`, bandeiras e Tech Provider. Lead de teste em produção chegou na planilha com as UTMs, e o Pixel enviou `Lead` e `Contact`
