---
tipo: cliente-doc
cliente: juria
atualizado: 2026-12-14
autor: claude
---
# Propostas do hub arquivadas

Propostas que saíram do hub (`juria.hub3ps.com`) sem virar teste. Ficam aqui com o texto como estava no `clients/juria/hub/mudancas.json`, para não se perder o raciocínio. Se alguma voltar, o bloco volta para o `mudancas.json` como estava, com uma atualização no contexto.

## p01 · Cadastro aceita só OAB encontrada

- **Arquivada em 14/12/2026 (Guilherme):** discutida na última reunião com a Mobiletec; não faz sentido por questões técnicas.

```json
{
  "id": "p01",
  "data": "2026-10-29",
  "etapa": "Cadastro",
  "dono": "Mobiletec",
  "status": "proposto",
  "titulo": "Cadastro aceita só OAB encontrada",
  "hipotese": "Hoje, quando a busca não acha a OAB, o cadastro segue com qualquer número, desde que tenha nome, UF e 3 dígitos. Exigir uma OAB encontrada garante que todo cadastro é de advogado e que a importação dos processos pela OAB e a captura de publicações funcionam para todos. Quando a busca falhar por erro técnico, e não por OAB inexistente, o cadastro segue e fica marcado para conferência.",
  "metrica": "Cadastros com OAB confirmada e escritórios que importam processos",
  "meta_valor": "100% com OAB confirmada",
  "contexto": "No Projuris ADV Start e no Astrea, os processos são buscados pela OAB logo no início do uso. No JurIA, a importação pela OAB depende da OAB confirmada nessa etapa. Atualização de 23/11: dos 45 escritórios que concluíram o cadastro vindos da Meta, 16 não mostram nenhum sinal de ser advogado (nem publicações, nem processos). Como a tela da OAB perdeu 6 de cada 10 que chegaram nela desde 09/11, o primeiro passo é a exportação pedida abaixo, antes de deixar a tela mais exigente.",
  "prioridade": 8,
  "o_que": "Na tela da OAB, o cadastro só segue quando o sistema encontra o advogado. Hoje qualquer número passa.",
  "confirmar": "Exportação, por cadastro, do número da OAB, da seccional, do nome informado e se a busca encontrou o advogado. Quem foi encontrado já está validado; conferimos no Cadastro Nacional dos Advogados só quem não foi.",
  "area": "produto",
  "responsavel": "mobiletec",
  "porque": "16 de 45 que concluíram pela Meta não mostram sinal de ser advogado"
}
```

## p11 · Ativar a Jú no WhatsApp logo depois da importação

- **Arquivada em 14/12/2026 (Guilherme):** descartada na reunião com a Mobiletec. Desde 26/11, o cadastro pede o WhatsApp na última tela para o time de suporte, sem ativar a Jú.

```json
{
  "id": "p11",
  "data": "2026-11-06",
  "etapa": "Ativação",
  "dono": "Mobiletec",
  "status": "proposto",
  "titulo": "Ativar a Jú no WhatsApp logo depois da importação",
  "o_que": "Enquanto os processos são importados, o cadastro pede o WhatsApp para ativar a Jú, que avisa quando a importação terminar e manda prazos e intimações. É a tela 4 do onboarding proposto.",
  "hipotese": "Pedir o WhatsApp depois que a carteira já está a caminho, e não no começo do cadastro, dá ao advogado um motivo para informar o número. Com a Jú ativa, os avisos de prazos, intimações e o resumo do dia chegam no celular, onde ele já está, e ele volta ao sistema sem depender de lembrar.",
  "metrica": "Escritórios que importam e ativam a Jú; retorno no segundo e no sétimo dia de quem ativou, contra quem não ativou",
  "meta_valor": "Acompanhar em 2 semanas",
  "contexto": "Na conferência do cadastro em 06/11, o fluxo seguia igual ao mapeado: 7 passos, e o telefone só aparece como opcional, escondido em \"Adicionar mais informações\" na tela da OAB. A Jú já vincula o WhatsApp no sistema, por um código enviado pelo celular, e manda lembretes de prazos, novas intimações e o resumo do dia. Os 80 e-mails da régua para quem não importou, de 28/10 a 23/11, não tiveram nenhuma resposta, e de 29.292 publicações capturadas só 256 foram lidas. Atualização de 23/11: só 1 de 149 contas tem telefone na exportação de contatos, então hoje a equipe só fala por WhatsApp com quem chama primeiro. 10 usuários já abriram a tela da Jú. Atualização de 23/11 (Guilherme): não existe telefone dos cadastros em nenhuma outra base, e os assinantes atuais do JurIA vieram de indicação e networking da Mobiletec, nenhum de campanha. Sem o WhatsApp no cadastro, ninguém da equipe consegue falar com quem se cadastra, e o contato pessoal é o que converte hoje. Atualização de 24/11: a proposta passou do começo do cadastro para logo depois da importação, por sugestão do Guilherme. Os que não importam ficam sem o pedido por enquanto; o que fazer com eles se decide depois.",
  "confirmar": "A promessa da tela, a decidir na reunião de 24/11: só avisos (prazos, intimações e resumo do dia) ou também perguntas sobre os processos importados, conforme o que a Jú já responde hoje. O número informado é só para a Jú; o comercial usa outro.",
  "prioridade": 4,
  "area": "produto",
  "responsavel": "mobiletec",
  "porque": "14 de 20 que importaram não voltaram depois do segundo dia",
  "telas": {
    "imagem": "/propostas/onboarding/telas.jpg",
    "link": "/propostas/onboarding",
    "legenda": "Ver a tela de ativar a Jú (tela 4)"
  }
}
```
