---
tipo: referencia
tema: stack
ferramenta: WhatsApp Cloud API em Coexistência
autor: claude
atualizado: 2026-12-11
rever-quando: a cada virada de trimestre (a Meta só muda preço em 1º de jan, abr, jul e out) ou quando a Meta mudar a página de Coexistência
---
# Coexistência do WhatsApp: como funciona, vantagens, limites e custos

A Coexistência é o modo que a Hub3Ps usa para ligar o agente de IA ao número de um cliente pela API oficial da Meta (Cloud API) **sem tirar o número do celular**. O mesmo número fica, ao mesmo tempo, no app WhatsApp Business do celular e na API. A equipe continua atendendo pelo celular, e o agente atende pela API.

Na Apex, o botão "Conectar WhatsApp" do painel faz essa conexão (ADR 0014 e 0015 do repo `whatsapp-langchain`).

**Fontes oficiais, lidas em 11/12/2026:**
- Meta, [Onboard WhatsApp Business app users](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-business-app-users), a página da Coexistência.
- Meta, [Pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing).
- A tabela oficial de preços em reais, que está linkada na página de Pricing e vale desde 01/10/2026.

Nenhuma das duas páginas mostra data de atualização. A página da Coexistência avisa que as versões 2 e 3 do Cadastro Incorporado foram descontinuadas em 15/10/2026, então o texto é recente.

Quando um ponto vem de parceiro (360dialog, Infobip, Telnyx) e não da Meta, ele está marcado como **(parceiro, não confirmado na Meta)**.

## Como funciona

1. O cliente clica em "Conectar WhatsApp" no painel e digita o número que já usa no app WhatsApp Business.
2. A Meta reconhece o número e pede a confirmação no celular. No app, o cliente toca em "Conectar à Plataforma Business", autoriza compartilhar o histórico e confirma o código.
3. A conta do WhatsApp Business do cliente vira uma conta de mensagens compartilhada com a Hub3Ps. Ela continua no portfólio da Meta do cliente.
4. Dali em diante:
   - toda mensagem, recebida ou enviada, aparece nos dois lados;
   - o que a equipe digita no celular chega ao sistema como "eco" (`smb_message_echoes`);
   - no nosso sistema, esse eco faz a Amanda pausar a conversa, como prevê a ADR 0016.

**Requisitos:**
- **Versão do app:** WhatsApp Business 2.24.17 ou mais nova.
- **Tipo de número:** só número que já está em uso no app WhatsApp Business.
- **Número já na API:** não se converte. **(parceiro, não confirmado na Meta)**

## Vantagens

- **O número não muda e não sai do celular.** O paciente continua falando com o mesmo WhatsApp de sempre.
- **A equipe segue no app do celular.** Respostas manuais, etiquetas, respostas rápidas, catálogo e chamadas continuam funcionando lá.
- **O que sai do celular não tem custo de API e não tem janela de 24h.** Pela Meta, mensagem enviada pelo app Business é grátis e não abre, não estende e não interfere na janela da API.
- **É a API oficial.** O risco de banimento do Evolution, que é uma conexão não oficial (Baileys), deixa de existir. Os templates aprovados também ficam disponíveis, para lembrete, campanha e reabrir conversa depois de 24h.
- **Contatos e histórico podem vir junto.** O histórico cobre até 180 dias, com mídia só dos últimos 14 dias e sem grupos.
- **O agente e a equipe veem a mesma conversa.** É o que permite a pausa automática quando alguém da equipe responde pelo celular.

## Limitações

### Da Meta, para qualquer cliente

| Recurso                                                                                         | O que acontece na Coexistência                                                                                                                                                                                             |
| ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Aparelhos vinculados (WhatsApp Web, Desktop, tablet)                                            | **Todos são desconectados na hora da conexão.** Depois dá para religar até 4, menos WhatsApp para Windows e para WearOS. O Evolution conta como aparelho vinculado, então conectar derruba o Evolution                     |
| Mensagem recebida num aparelho não suportado                                                    | Não gera webhook. O agente não vê essa mensagem                                                                                                                                                                            |
| Grupos                                                                                          | Não são sincronizados nem atendidos pela API                                                                                                                                                                               |
| Lista de transmissão                                                                            | Desativada. As antigas ficam só leitura e não se cria nova                                                                                                                                                                 |
| Mensagem temporária, visualização única, localização em tempo real                              | Desativadas em todas as conversas individuais                                                                                                                                                                              |
| Chamadas de voz e vídeo                                                                         | Seguem no app, mas não passam pela API                                                                                                                                                                                     |
| Catálogo, pedidos, status, canais, saudação, mensagem de ausência, respostas rápidas, etiquetas | Seguem no app, mas a API não enxerga nem usa                                                                                                                                                                               |
| Perfil da empresa (nome, endereço, site)                                                        | Só se edita no app, não pela API                                                                                                                                                                                           |
| Velocidade                                                                                      | Fixa em 20 mensagens por segundo, sem aumento. Na prática não limita uma clínica                                                                                                                                           |
| Sincronizar contatos e histórico                                                                | Uma vez só por conexão e em até 24h. Passou do prazo, só desconectando e conectando de novo                                                                                                                                |
| Desconectar                                                                                     | Só pelo celular: Configurações › Conta › Plataforma Business › Desconectar. Não dá para desconectar pela API                                                                                                               |
| Celular parado                                                                                  | A Meta desconecta se o app principal ficar inativo por cerca de 14 dias. Um aparelho vinculado cai com cerca de 30 dias. Parceiros dizem para abrir o app pelo menos a cada 13 dias **(parceiro, não confirmado na Meta)** |
| Primeira mensagem de um anúncio Click to WhatsApp                                               | Às vezes chega como "mensagem não suportada" (erro 131060) e se resolve em segundos. Nesse caso, a equipe confere no app                                                                                                   |
| Verificação da empresa clássica                                                                 | Não disponível para contas em Coexistência **(parceiro, não confirmado na Meta)**                                                                                                                                          |

**A janela de 24h vale para a API.** Ela abre quando o paciente manda mensagem depois da conexão, e cada nova mensagem dele renova as 24h. Fora da janela, a API só manda template aprovado, que é pago. Se o paciente escreveu pouco antes da conexão, a primeira resposta pela API já precisa ser template.

### Do nosso sistema hoje (11/12/2026)

Não são limites da Meta. São coisas que ainda não construímos.

1. **O histórico não entra no sistema.** Na conexão pedimos o histórico, mas o webhook descarta os pacotes que chegam. A Amanda começa sem os 180 dias de conversa anterior. Corrigir depois só é possível reconectando, porque o pedido vale uma vez por conexão. **Corrigido em 11/12/2026** (ADR 0027, merge `31f3a01` no repo `whatsapp-langchain`): o histórico é guardado por paciente e a Amanda lê um resumo de cada um. Vale só depois do redeploy, e precisa estar no ar antes de conectar o número.
2. **O sistema não percebe quando o cliente desconecta pelo celular.** O aviso que a Meta manda nesse caso não é tratado, então o painel continuaria mostrando "conectado". **Corrigido em 12/12/2026** (ADR 0028, merge `4e7839d` no repo `whatsapp-langchain`): o aviso `account_update` marca a conexão como caída e o painel mostra uma faixa vermelha em toda tela, com o motivo.
3. **Mensagem editada ou apagada não é tratada.** A Meta avisa a edição até 15 minutos depois do envio e a exclusão até 2 dias depois, mas o sistema ignora os dois avisos. **Corrigido em 12/12/2026** (ADR 0028, mesmo merge): a edição do paciente vai para a Amanda com o texto novo, a exclusão fica registrada sem resposta, e o que a equipe edita ou apaga pelo celular é corrigido no painel.

## Custos

### O que a Meta cobra (tabela em reais para o Brasil, em vigor desde 01/10/2026)

| Tipo de mensagem | Quando usa | Preço por mensagem entregue |
|---|---|---|
| **Serviço** | Resposta sem template dentro da janela de 24h. São as respostas da Amanda | **1.000 grátis por número por mês**, depois **R$ 0,035** |
| **Utilidade** (template) | Lembrete de sessão, confirmação, pagamento | **R$ 0,035**. Desde 01/10/2026 é cobrada mesmo dentro da janela |
| **Autenticação** (template) | Código de verificação. Não usamos | R$ 0,035 |
| **Marketing** (template) | Campanha, novidade, promoção | **R$ 0,3217** |
| Mensagem do paciente para a empresa | Sempre | Grátis |
| **Mensagem enviada pelo app do celular** | Equipe respondendo pelo WhatsApp Business | **Grátis** (página da Coexistência) |

**Regras que mudam a conta:**
- **Só a mensagem entregue é cobrada.** Cada balão conta como uma mensagem. Resposta acima de 4.096 caracteres é quebrada em partes, e cada parte é cobrada.
- **Janela grátis de anúncio.** Quando o paciente chega por anúncio Click to WhatsApp, no celular, e a empresa responde dentro de 24h, todas as mensagens ficam grátis por até 7 dias, templates inclusive.
  - **Divergência:** a página comercial do WhatsApp, em português, fala em 72h. Vale o que a cobrança mostrar.
- **Desconto por volume:** só vale para utilidade e autenticação. No Brasil, o preço cheio vale até 250 mil mensagens de utilidade por mês, então não afeta clínica.
- **Sem forma de pagamento, a API para.** As mensagens de serviço param depois das 1.000 grátis, e os templates falham com o erro 131042. O cartão fica na conta de mensagens do cliente, no Billing Hub da Meta.
- **Moeda:** conta com país de faturamento Brasil (Billing Hub) é faturada em reais pela Facebook Brasil. Conta antiga em dólar tem de migrar até 30/06/2027. Depois disso, a Meta para de entregar.
- **Mudança de preço:** a Meta só muda preço no 1º dia de cada trimestre. A lista de mudanças de 01/01/2027 não cita o Brasil.

### Simulação para uma clínica como a Apex

**Atenção: números hipotéticos.** Servem só para mostrar a ordem de grandeza. Os volumes reais saem do painel depois de um mês rodando na API.

| Item | Volume suposto por mês | Conta | Custo |
|---|---|---|---|
| Respostas da Amanda | 2.500 mensagens | (2.500 − 1.000 grátis) × R$ 0,035 | R$ 52,50 |
| Lembretes de sessão | 400 templates | 400 × R$ 0,035 | R$ 14,00 |
| Uma campanha | 300 contatos com opt-in | 300 × R$ 0,3217 | R$ 96,51 |
| Equipe respondendo pelo celular | qualquer volume | grátis | R$ 0,00 |
| **Total** | | | **R$ 163,01** |

Sem campanha no mês, o total fica em R$ 66,50.

Esse total é só o que a Meta cobra. Ficam fora:
- a IA que gera as respostas (OpenAI/Anthropic);
- o servidor (Hostinger);
- os nossos honorários.

### Comparação com o Evolution, que a Apex usava antes

| | Evolution (não oficial) | Coexistência (oficial) |
|---|---|---|
| Custo por mensagem | Nenhum | Tabela acima |
| Risco de banimento do número | Existe | Não existe por conexão não oficial. As regras de qualidade da Meta continuam valendo |
| Templates, lembrete fora de 24h, campanha com opt-in | Manda qualquer coisa a qualquer hora, por conta e risco | Só por template aprovado e pago |
| Celular e equipe | Funciona, mas como aparelho vinculado | Funciona. A equipe responde de graça pelo celular |
| Os dois juntos | Não. Conectar a Coexistência derruba o Evolution na hora | |

## Para cada cliente novo

1. **App:** conferir que o número está no app WhatsApp Business, versão 2.24.17 ou mais nova, e não no WhatsApp comum.
2. **Pagamento:** cadastrar o cartão do cliente na conta de mensagens dele, no Billing Hub da Meta, **antes** de ligar a Amanda.
3. **Virada:** se ele usa Evolution, conectar e trocar `MESSAGING_PROVIDER=meta` no mesmo momento.
4. **Desconexão:** avisar o cliente de que os aparelhos vinculados caem e de que ele religa o WhatsApp Web depois, menos no Windows.
5. **Uso:** avisar que grupos, listas de transmissão e mensagens temporárias não passam pela IA, e que o app precisa ser aberto pelo menos a cada 13 dias.

Ligações: [[02-playbooks/agentes-de-ia]], [[04-clientes/apex/cliente|apex]], [[01-agencia/stack]].
