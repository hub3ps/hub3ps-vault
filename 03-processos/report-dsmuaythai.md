---
tipo: processo
cliente: dsmuaythai
status: em-uso
versao: v2
atualizado: 2026-12-21
autor: claude
---
# Report dos anúncios para o grupo · DS Muay Thai

**Toda segunda, às 9h30 de Brasília (7h30 em Boston no inverno), a rotina agendada `report-dsmuaythai` envia sozinha no grupo os números da semana passada, de segunda a domingo.** O Guilherme dispensou a aprovação em 21/12/2026, só para este report, neste modelo e neste grupo. Qualquer outra mensagem ao grupo continua pedindo o OK dele.

**Primeiro envio automático: 28/12/2026, com a semana de 21 a 27/12.** Se a rotina rodar antes dessa data, não envia nada: o report de 01 a 21/12 já cobriu o período.

**Grupo:** "DS Muay Thai - Marketing" (`120363414031061151@g.us`).

Quando ele pedir um report avulso, o período é o que ele disser. Sem período, do dia 1º do mês até agora.

## Como fazer
1. **Período:** na rotina, segunda a domingo da semana anterior, no horário de Boston (`America/New_York`).
2. **Gasto e seguidores:** MCP da Meta, `ads_get_ad_entities`, conta `800990442489726`, nível campanha, com `time_range`, campos `amount_spent` e `instagram_profile_follow_v2`. Somar as campanhas que começam com `Seguidores` e, à parte, as que começam com `Agendamento`. Nunca pelo Gerenciador no navegador.
3. **Aulas agendadas:** MCP do Calendly, usuário `https://api.calendly.com/users/0d16da81-a56a-4f77-b22a-11c1178a5481`, evento `Muay Thai Trial Classes – $29.99`. Listar os eventos com aula a partir do começo do período e abrir os invitees de cada um. Contar as **pessoas** ativas pela **data em que agendaram** (`created_at` convertido para Boston). A aula é em grupo: a data do evento é a da primeira pessoa, não a de cada uma. Não contar remarcação (`old_invitee` preenchido).
4. **Contas:**
   - Custo por seguidor = gasto das campanhas de Seguidores ÷ seguidores dessas campanhas.
   - Custo por aula agendada = gasto das campanhas de Agendamento ÷ **todas** as aulas agendadas no período.
   - Com zero aulas ou zero seguidores, a linha do custo sai do texto. Nunca dividir por zero nem escrever custo inventado.
5. **Conferir** o gasto por dia (`time_increment` 1). Se uma campanha não rodou o período todo, dizer desde quando.
6. **Enviar uma vez só:** se o período já está no histórico como enviado, não mandar de novo.
7. **Registrar** a linha no histórico, com a data do envio, e uma entrada no log do cliente.

## Quando NÃO enviar ao grupo
Avisar só o Guilherme (`enviar.py guilherme <arquivo>`, em `~/ferramentas/whatsapp-mcp/rotina`), sem mandar nada ao grupo, se:
- o MCP da Meta ou o do Calendly não responder, ou faltar algum dado;
- uma das duas campanhas ficou a semana inteira sem gasto;
- a conta não fechar, ou a soma por dia não bater com o total.

## Regras decididas pelo Guilherme (21/12/2026)
- **Toda aula agendada conta como resultado do tráfego**, tenha vindo do anúncio, do perfil do Instagram ou da bio. Vale por enquanto.
- Bem resumido. Valores em dólar.

## Cuidados
- O custo por aula deste report **não se compara** com a referência de US$ 72,08 (agosto/2026), que contava só o que a Meta atribuiu ao anúncio.
- A campanha de Agendamento também traz alguns seguidores. Eles ficam fora do report; avisar o Guilherme à parte.
- No texto do grupo, sem nome de aluno e sem termo técnico.

## Modelo do texto (WhatsApp)

O "(ativa desde ...)" só entra quando a campanha não rodou o período todo. Os números abaixo são exemplo.

```
📊 *Resumo dos anúncios · DS Muay Thai*
Semana de 14/12 a 20/12

👥 *Campanha de seguidores* (ativa desde 16/12)
Investimento: US$ 35,64
Novos seguidores: 55
Custo por seguidor: US$ 0,65

🥊 *Campanha de aulas experimentais*
Investimento: US$ 157,44
Aulas agendadas: 6
Custo por aula agendada: US$ 26,24

💰 *Investimento total:* US$ 193,08
```

## Histórico

| Período | Seguidores: gasto | Novos | Custo | Aulas: gasto | Agendadas | Custo | Total | Enviado em |
|---|---|---|---|---|---|---|---|---|
| 01 a 21/12/2026 (parcial) | US$ 35,64 | 55 | US$ 0,65 | US$ 157,44 | 6 | US$ 26,24 | US$ 193,08 | 21/12/2026 |
