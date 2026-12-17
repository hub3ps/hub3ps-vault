---
tipo: cliente-doc
cliente: juria
atualizado: 2026-12-17
autor: claude
---
# Roteiro · IG-VID-02, o GPS (prazos e publicações)

**Roteiro, narração (tomada A) e vídeo v1 aprovados pelo Guilherme em 17/12/2026.** Primeiro dos três posts de
dezembro, feitos a partir de três posts da Jusfy para diversificar o feed. Os
outros dois são carrosséis: "Quer começar 2027 com o pé direito?" e um de
novidade.

**Referência:** Reels da Jusfy sobre o JusProcessos
(instagram.com/jusfy/reel/DOOr48vjDZW), que usa a comparação "advogar sem X
é tipo ir na feira sem lista". Daqui só saíram a estrutura (comparação com o
dia a dia, o "sem" contra o "com" e a pergunta no fim) e o formato (narração
com legenda). A analogia, o texto e o visual são nossos. Não citar a
referência em peça nenhuma.

## Locução

> Advogar com tudo espalhado é tipo dirigir sem GPS. Você até chega, mas erra
> a saída, dá a volta no quarteirão e chega atrasado.
>
> No escritório é igual: processo na planilha, compromisso na agenda,
> publicação que ninguém leu. E o prazo aparece quando já está em cima.
>
> Advogar com o JurIA é dirigir com o GPS ligado. As publicações chegam
> sozinhas pela sua OAB, o sistema sugere o prazo e coloca na agenda, e o aviso
> chega no WhatsApp antes de vencer.
>
> Você abre o Meu Dia e já sabe por onde começar.
>
> E aí, qual dos dois é o seu escritório hoje?
>
> Teste o JurIA por 7 dias, sem cartão. Link na bio.

## Fontes das promessas (site no ar)

| Frase | Página do site |
|---|---|
| Publicações pela OAB | Processos e prazos: "Monitoramento das publicações no DJEN pelo número da OAB do advogado" |
| Sugere o prazo e coloca na agenda | Processos e prazos: "O JurIA captura a intimação, sugere o prazo e coloca na agenda" |
| Aviso no WhatsApp antes de vencer | Processos e prazos: "Aviso por e-mail, notificação e WhatsApp antes de o prazo vencer" |
| Meu Dia, por onde começar | Home: "Você abre o sistema e já sabe por onde começar" |
| 7 dias sem cartão | Home e planos |

As dores do segundo parágrafo são nossas. Os nomes das telas (Silva x Banco
Exemplo, Souza x Construtora Exemplo) são os exemplos do próprio site.

## Produção

- 9:16, 1080×1920, Remotion, composição `IgGps9x16` em
  `clients/juria/creatives/_video/src/ig-gps/`.
- **Visual diferente do feed bege, dentro da marca:** fundo navy chapado com a
  grade fina de um mapa, cartões no papel `#F3EFE7`, Inter, e uma rota ciano
  que atravessa o vídeo (perdida no começo, reta depois do JurIA). Sem brilho,
  sem degradê, sem vidro.
- Legenda gravada, frase a frase, no tempo da voz.
- Voz Bianca (`9LwXyqQB0mUwtLRsS227`), `eleven_v4`, tomada A de duas (655
  créditos as duas), "JurIA" escrito "Júri-á" para a voz. Respiros entre as
  frases em `public/vo-ig-gps/montar-locucao.py`.
- Trilha b em volume baixo, estendida para 69 s
  (`public/audio/ju-trilha-b-longa.mp3`), e efeitos de `public/sfx-ref/`.
- Arquivo: `clients/juria/creatives/instagram/IG-VID-02_gps_prazos_v1.mp4`.
