---
tipo: cliente-doc
cliente: juria
atualizado: 2026-12-16
autor: claude
---
# Roteiro · INST-VID-04, a Jú no WhatsApp (anúncio)

**Status:** v1 aprovada pelo Guilherme em 16/12/2026. Voz gerada, vídeo ainda não montado. Pronto, vai para a Isadora só com o OK dele.

**Onde parou (16/12):** narração da Bianca (tomada 2 de 2, 34s) em `clients/juria/creatives/_video/public/vo-anuncio-ju/`, com `locucao.mp3` nivelada, `bruto.mp3` e `locucao-palavras.json` (tempo de cada palavra). Ainda não foi ouvida por ninguém. A tomada 1 está no flow `xabp3q5TJvTyzUnsHz9a` da ElevenLabs. Falta: criar as cenas em `src/anuncio-ju/` reaproveitando `src/ju/Whatsapp.tsx`, `src/ju/Chat.tsx` e `src/movimento.ts`, registrar a composição no `Root.tsx`, conferir quadros, renderizar, nivelar para -14 LUFS e salvar em `meta-ads/institucional/`. A fonte Inter não está instalada no Mac: carregar no projeto antes de renderizar.

**Referência interna, não citar em peça nenhuma:** reel de lançamento de aplicativo de um concorrente (52s), mandado pelo Guilherme. Aproveitamos só a ordem: gancho digitado na tela, pilha de avisos, pergunta, revelação, funções uma a uma, chamada. Texto, visual, cores e promessa são nossos.

**O que muda da referência:** eles vendem um aplicativo para baixar. Não há registro de aplicativo do JurIA em `comercial/funcionalidades.md`. O argumento vira o contrário: a Jú atende no WhatsApp que o advogado já usa.

## Locução (cerca de 32 a 35 segundos)

| # | Fala | Tela |
|---|---|---|
| 1 | Advogado, quantas vezes você já abriu o WhatsApp hoje? | A frase é digitada na tela, fundo claro |
| 2 | Cliente, grupo do escritório, áudio de três minutos. | Três avisos de WhatsApp caem e empilham |
| 3 | Mas pra saber o prazo de amanhã, ainda precisa ligar o computador? | Os avisos somem e fica só a pergunta |
| 4 | Com a Jú, não. Ela é a secretária da sua equipe no JurIA, e atende no WhatsApp. | Retrato da Jú entra e vira o topo da conversa no celular |
| 5 | Pergunte como está o seu dia, e ela responde com a pauta, os prazos e as publicações. | Mensagem digitada, Jú responde com o resumo do dia |
| 6 | Peça uma reunião, e ela marca na agenda. | Pedido na conversa e o compromisso aparece marcado |
| 7 | Tem audiência ou prazo? O alerta chega sozinho. | Tela bloqueada, alerta da Jú chega |
| 8 | Sem baixar mais um aplicativo. | Três palavras: Pergunte. Agende. Consulte. |
| 9 | Teste o JurIA grátis por sete dias, sem cartão de crédito. | Botão com clique e cartão final: logo e www.juria.app.br |

## Produção
- 9:16, 1080×1920, Remotion, com legenda na tela (boa parte assiste sem som).
- Fundo claro, navy e ciano da marca, Inter. Conversas ilustrativas, com nomes de exemplo do site.
- Voz Bianca (`9LwXyqQB0mUwtLRsS227`), `eleven_v4`, "JurIA" falado como "Júri-á".
- Nome: `INST-VID-04_inst_video_ju_whatsapp_v1.mp4`.

## Fontes das promessas
- Pauta, prazos, agenda, consulta de processo e alertas: `comercial/funcionalidades.md` §3.1 e bloco da Jú no site. "Publicações" no lugar de "intimações" segue a revisão da Isadora de 26/10.
- Jú em todos os planos: site. Teste de 7 dias sem cartão: `comercial/planos-e-creditos.md`.

## Para a Isadora decidir
- Quem chega por este vídeo vai procurar a Jú, e hoje ela se ativa em Configurações > Integrações, fora do cadastro.
