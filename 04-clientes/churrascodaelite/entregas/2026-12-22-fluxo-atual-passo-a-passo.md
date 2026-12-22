---
tipo: entrega
cliente: churrascodaelite
status: leitura feita, falta confirmar a entrada pelo formulário com o Lucas
atualizado: 2026-12-22
autor: claude
---
# Fluxo atual do lead, do formulário ao sinal

Também no bloco 9 do [[2026-12-22-mapa-atendimento-atual.canvas|mapa]]. Detalhe de [[2026-12-22-atendimento-atual|como é hoje]], para servir de base à IA nova. Só a estrutura antiga (formulário do Google). Fontes: texto da IA e funções da Kapso, lidos em 22/12/2026 sem alterar nada; formulário público; reunião de 03/12 com o Lucas. Não li conversas reais de clientes: isto é o que a IA está instruída a fazer.

## As duas entradas
**A. A pessoa chama no WhatsApp.** A IA atende, pergunta tudo e, depois de enviar o menu, ela mesma preenche o formulário do Google. Confirmado no texto e no código.

**B. A pessoa preenche o formulário do Google** (link da bio e site antigo). Segundo o Lucas em 03/12, uma IA lê o formulário, pega os dados e o tipo de evento e manda o menu; sem resposta, faz follow-up. **Essa parte não está na Kapso.** Deve estar no Genspark ou no Claude dele (dedução), e não sei se o menu sai por e-mail ou WhatsApp. Pista a favor do e-mail: a mensagem pronta `novo_pedido_orcamento_v2` existe e está aprovada, mas não aparece com nenhum envio nas estatísticas.

## Onde a repetição acontece
Quando a pessoa da entrada B escreve no WhatsApp, a IA só consulta a memória do Base44, pelo telefone. Ela não tem ferramenta para ler o formulário, e o texto dela não tem regra para "já preencheu o formulário".
- **Telefone sem memória:** trata como cliente novo e pede tudo outra vez
- **Telefone com memória:** a regra é continuar de onde parou, sem pedir de novo

Falta confirmar se alguma automação copia o formulário para o Base44. Se não copia, a repetição é certa.

| Informação | Formulário do Google | IA pergunta | Situação |
|---|---|---|---|
| Tipo de evento | obrigatório | sim | **repete** |
| Data | obrigatório | sim | **repete** |
| Número de pessoas | obrigatório | sim | **repete** |
| E-mail | obrigatório | sim | **repete** |
| Nome | obrigatório | só se o perfil do WhatsApp não mostrar um nome | pode repetir |
| Local | opcional | sim, e se já tem quinta ou espaço | **repete** e aprofunda |
| Crianças | opcional, quantidade | sim, com idades | **repete** e aprofunda |
| Bar móvel e serviços extras | opcional | sim, depois do orçamento | **repete** mais tarde |
| Como conheceu | opcional | só para número do Brasil | pode repetir |
| Telemóvel | obrigatório | não, usa o do WhatsApp | não repete |
| Contato preferido | obrigatório | não | só no formulário |
| **Hora de servir** | não tem | sempre, obrigatória | só a IA |
| **Idade das crianças** | não tem | sim | só a IA |
| **Vegetarianos e veganos** | não tem | sim | só a IA |
| **Menu 1, 2 ou 3 e os 5 acompanhamentos** | não tem | sim, depois do menu | só a IA |

## A conversa no WhatsApp, passo a passo
Os textos entre aspas são exemplos escritos nas instruções da IA. O resto ela redige na hora.

**Antes de responder:** lê a memória pelo telefone e simula "a escrever" de 4 a 14 segundos.

1. **Apresentação.** "Olá" com o primeiro nome, diz que é a Heloísa e pergunta que evento a pessoa está a planear. Cliente que volta: "Olá de novo, Ana! Da última vez falámos do teu aniversário de 21/11 em Sintra..."
2. **Dados.** 2 a 3 perguntas por mensagem: tipo, data, hora, local, pessoas, crianças com idades, vegetarianos, nome e e-mail. Exemplo: "E a que horas gostavam de começar a servir o churrasco?" Sem todos os dados, não fala de menu nem de preço
   - Com a data, consulta a agenda sem comentar. Até 2 eventos no dia, segue. Com 3 ou mais, diz que o Lucas confirma
   - Sem e-mail: o texto manda aceitar logo ("Sem problema, envio-te tudo por aqui!"), mas a função do formulário manda pedir outra vez. **As duas regras se contradizem**
3. **Menu.** Resumo dos dados e o PDF. O PDF é fixo: muda só pela data e pela zona. No Porto em 2026 vai escrito, porque o ficheiro é pesado. Se deu e-mail, pergunta se quer receber também por lá. Depois grava o pedido no formulário do Google, com hora e vegetarianos no campo de serviços
4. **Escolha.** Pede o menu 1, 2 ou 3 e os 5 acompanhamentos
5. **Orçamento.** "Excelente escolha! Vou já preparar o teu orçamento, só um momentinho." O Base44 calcula e devolve o PDF, válido por 15 dias. Na mesma mensagem pergunta se quer extras agora ou mais perto da data
6. **Extras.** Entradas, sobremesas, bar ("E para brindar? Temos bar móvel com barman..."), foto, bolo, decoração e aluguel. Extra de comida gera orçamento novo. Serviço de parceiro nunca leva preço
7. **Sinal.** 60% para reservar e 40% até 1 dia antes (em dezembro, 1 semana). Pergunta a forma de pagamento, manda os dados e pede o comprovativo
8. **Equipe.** Recebe o comprovativo, avisa que a equipe confirma e para. Se a pessoa vai pensar, despede-se e guarda a memória

**Follow-up:** não sai do fluxo da Kapso. Nas estatísticas, a mensagem mais usada é a de proposta de reunião (87 envios, 43 falhas).

**Desvios:** curso, parceria, cliente antigo, possível concorrente, número de fora de Portugal, conversa ofensiva, feijoada, menu especial e mudança de evento já fechado têm regra própria e quase todos terminam na equipe.

## O que o Guilherme quer no fluxo novo
Recolher o máximo no formulário do site. Quando a pessoa conclui, a IA chama no WhatsApp já com o menu.

**Dá, e o menu não depende de mais campos:** bastam data e local, que o formulário novo já pede. Quem precisa de mais dados é o orçamento.

| Para enviar | Formulário novo já tem | Falta |
|---|---|---|
| Menu certo | data e local | nada |
| Orçamento em PDF | tipo, data, local, pessoas, nome, telemóvel | hora de servir, crianças por idade (0 a 5 e 6 a 11), vegetarianos, menu e 5 acompanhamentos |

**Proposta:** juntar ao formulário hora de servir, idades das crianças e vegetarianos. Menu e acompanhamentos ficam no WhatsApp, porque a pessoa precisa ver o menu primeiro e o formulário longo derruba conversão.

**Primeira mensagem nova:** resumo do pedido, PDF do menu e uma pergunta só: qual menu e quais acompanhamentos. A seguir já sai o orçamento.

**O que precisa existir para funcionar**
- Mensagem pronta aprovada pela Meta, com o PDF: a empresa não pode iniciar conversa com texto livre
- Pagamento da conta do WhatsApp resolvido: hoje é o que faz essas mensagens falharem
- Autorização de contato por WhatsApp no formulário
- Regra para data cheia, menos de 20 pessoas, Porto e possível concorrente, que hoje mudam o que é enviado
- O vídeo de apresentação antes do menu, ideia do Lucas de 20/12 já aceita. Falta o vídeo

## Perguntas para o Lucas
1. Quando alguém preenche o formulário do Google, qual ferramenta envia o menu, e por onde: e-mail ou WhatsApp?
2. Os dados do formulário vão para o Base44?
3. Quanto tempo leva entre o formulário e o menu?
