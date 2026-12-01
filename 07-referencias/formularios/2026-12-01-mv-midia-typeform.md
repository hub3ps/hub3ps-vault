---
tipo: referencia
assunto: formulario-de-captacao
atualizado: 2026-12-01
autor: claude
---
# Formulário de captação da MV Mídia (Typeform)

Mapeado em 01/12/2026 a pedido do Guilherme, para comparar com o formulário do [[04-clientes/hub3ps/site-guimiguel|guimiguel.site]]. Fonte: o Typeform público `mvmidia.typeform.com/to/ZRcwSl3k` ("MV Mídia - BIO INSTAGRAM 10072025"), link da bio do @mineirodasvendas (Rodrigo Duarte). Lido pela estrutura pública da página, sem preencher nada.

## Sequência (12 telas + abertura e finais)
**Abertura:** "Empresário, você está a poucos passos de tornar o seu negócio muito mais lucrativo...". Botão "Começar".

| # | Tipo | Pergunta | Obrigatória |
|---|---|---|---|
| 1 | texto | Primeiramente, qual o seu nome? | sim |
| 2 | telefone (padrão BR) | Qual o seu WhatsApp? "Não iremos enviar mensagens desnecessárias" | sim |
| 3 | e-mail | E qual o seu e-mail? | sim |
| 4 | texto | "Muito bom, {nome}! Qual o ramo de atuação da sua empresa?" (ex.: transportes, delivery, loja de roupas) | sim |
| 5 | texto | Qual o perfil da sua empresa no Instagram? | sim |
| 6 | texto | Qual o site da sua empresa? (pode pular) | não |
| 7 | tela com imagem | Apresentação: quem é a agência, o fundador, o diferencial ("ajudamos no comercial"), "você só se preocupa em atender" | |
| 8 a 11 | telas com imagem | 4 cases com print e número: loja do zero a 400 vendas/mês em 7 meses; revendedor de celular, 176 aparelhos com R$ 5 mil; ROAS 8 partindo de R$ 1.500/mês; clínica animal de 20 para 600 banhos/mês | |
| 12 | sim/não, com imagem | Lista de serviços (tráfego, social media, agente de IA, automação, CRM, design, sites) e "Está preparado para ter a MV Mídia como parceira?" | sim |

**Finais:**
- **Sim:** "obrigado, vamos entrar em contato pelo WhatsApp em poucos minutos" e botão "Ver agora", que leva a uma página de depoimentos
- **Não:** "Uma pena. Ficamos à disposição", com o @ do Instagram
- Existem mais dois finais montados (redirecionar direto ao WhatsApp e "Contratar consultoria"), sem uso na lógica atual

**Lógica:** uma só. Respondeu Sim na última pergunta, vai para o final do contato; qualquer outra coisa, para o "Uma pena".

**Campos ocultos (rastreio):** utm_source, utm_medium, utm_campaign, utm_content, utm_term, nome, e-mail e telefone (pré-preenchidos de outra ferramenta), `manychat_contact_id` e `first_meta_campaign_id`, `first_meta_adset_id`, `first_meta_ad_id`.

## O que ele faz e o nosso não
1. **Pede o contato primeiro** (nome, WhatsApp e e-mail nas telas 1 a 3). Quem desiste depois ainda deixou o contato
2. **Pede o Instagram e o site da empresa**, para o comercial estudar o lead antes de ligar
3. **Prova social dentro do formulário**: 5 telas com imagem e número de cliente, entre as perguntas e o fim
4. **Pergunta de compromisso no fim** ("está preparado?"), que separa quem quer de quem só olhou
5. **Promete contato rápido** ("em poucos minutos") e manda para depoimentos enquanto isso
6. **Guarda os IDs da campanha, do conjunto e do anúncio** da Meta e o contato do ManyChat

## O que o nosso faz e o dele não
1. **Qualifica por faturamento, verba e prazo.** O dele não pergunta dinheiro nenhum: todo mundo que diz "Sim" vai para o comercial
2. **É curto** (6 telas contra 12) e com botões, sem digitar até o fim
3. **Mede o funil** por pergunta (abas Funil, Visitas e Resumo)
4. **Separa Brasil e Portugal** em moeda e telefone
