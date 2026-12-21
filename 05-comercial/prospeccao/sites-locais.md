---
tipo: comercial
atualizado: 2026-12-15
autor: claude
---
# Sites para negócio local

> **Estado atual:** em 14/12/2026 o projeto de prévias foi montado (Vercel `hub3ps-previas`), primeira prévia no ar: RSA Pintura Automotiva. Em 04/12/2026 o Instagram de todos os leads foi conferido e 3 saíram da lista (Amanda Patrício, Clínica Biavatti e Art Physio). Ficam 17. Dos 3 primeiros, seguem Israela e Gabriela, e falta o Guilherme escolher a terceira. Ninguém foi abordado.

Frente de caixa rápido escolhida pelo Guilherme em 03/12/2026. Vender site pronto, feito com IA, para negócio local sem site ou com site ruim. O site é a porta de entrada: o cliente que fecha vira candidato ao agente de WhatsApp montado sobre a base da [[04-clientes/apex/cliente|Apex]] (agenda, qualifica, vende pacote e reduz falta).

## Prévias dos sites · desde 14/12/2026
Meta do Guilherme: fazer caixa nesta semana. Ele manda o briefing de cada empresa e o Claude monta o site de demonstração.

- **Onde fica:** projeto Vercel `hub3ps-previas` (time hub3psmarketing), `https://hub3ps-previas.vercel.app/<slug>/`. A raiz não lista empresa nenhuma.
- **Código:** `agencia_marketing/prospeccao-sites/`, README com como adicionar empresa e publicar (`npm run publicar`).
- **Regras:** fora do índice (meta, cabeçalho e robots), sem Pixel, sem formulário, contato só por WhatsApp, telefone e mapa. Nada inventado: o que falta aparece como etiqueta amarela "PENDENTE" no site.

| Empresa | Slug | Link da prévia | Estado | Pendências |
|---|---|---|---|---|
| RSA Pintura Automotiva (Cidade Nova, Itajaí), @rsa.pinturaautomotiva | `rsa-pintura-automotiva` | [prévia](https://hub3ps-previas.vercel.app/rsa-pintura-automotiva/) | publicada em 14/12/2026; visual refeito no mesmo dia a pedido do Guilherme (fundo animado de tinta, antes e depois, animações); conferida em desktop e celular; enviada ao lead em 14/12 às 17h10, sem resposta ainda | logo original; fotos em alta (as do site são do Instagram, 640 px); se o "a partir de R$ 450" segue; se os 16 anos são da empresa ou do pintor; marcas de tinta; serviços ativos; pagamento, prazo, garantia e seguradora; avaliações reais. Sem ficha no Google: o mapa mostra a rua, sem pino. |
| RedLine Estética Automotiva Premium (Dos Estados, Balneário Camboriú), @redline.bc, loja em obras | `redline` | [prévia](https://hub3ps-previas.vercel.app/redline/) | publicada em 14/12/2026 no estilo do modelo de referência que o Guilherme escolheu (webild, sports-car-brand), em preto e vermelho; refeita no mesmo dia com carro 3D a pedido dele (modelo "Car Concept" da Khronos, CC BY 4.0, crédito no rodapé, sem logos), câmera guiada pela rolagem; conferida em desktop e celular. **Em standby desde 14/12**: o Guilherme quer um Porsche 911 em 3D no lugar do carro conceito; falta ele baixar o modelo no Sketchfab (sugerido: "Porsche 911 with interior", CC BY, https://sketchfab.com/3d-models/877b1bc1739f4a2bb65d62fd7ffd9f75) e tirar escudo e letras da Porsche. Ainda não enviada | data de inauguração; número do WhatsApp em algarismos (o link da bio não mostra); horário; logo original; fotos reais da loja e de carros atendidos (Ferrari e Porsche podem ser arte promocional); vitrificação e proteção cerâmica são serviços diferentes?; garantia, prazos, pagamento, preços e marcas; experiência anterior (sinais de Infinitycar, Novo Hamburgo/RS, a confirmar) |
| By Juan Estética Automotiva (Nações, Balneário Camboriú), @byjuanbc, dono Juan Carlos | `by-juan` | [prévia](https://hub3ps-previas.vercel.app/by-juan/) | publicada em 14/12/2026: preto, branco e dourado, assinatura animada na abertura, polimento interativo (arrasta e a pintura do GT4 RS ganha brilho), serviços com foto que segue o cursor, projetos em trilho horizontal; capas dos reels com o play removido por script; conferida em desktop e celular; enviada em 14/12 e o Juan respondeu que achou "muito top" | foto do Juan em boa resolução (a do Instagram tem o play no rosto); fotos e vídeos originais; logo; horário; bairro (Nações ou Centro); garantias, marcas de PPF e coating, pagamento; cardápio atual; modelo da Raptor; avaliações |

## Oferta do site · definida pelo Guilherme em 15/12/2026
- **R$ 550 + R$ 50/mês**, com domínio incluso e tudo entregue pronto. Substitui a sugestão de R$ 1.700 + R$ 50/mês, que nunca foi aprovada.
- **Relatório mensal** (era semanal, mudou em 15/12) no WhatsApp do cliente com os números do site, automatizado com IA. Ainda não construído.
- **Hospedagem: Vercel gratuita por enquanto, com migração para o Cloudflare Pages** (Guilherme, 21/12/2026; substitui a decisão de 15/12 pelo Pro). Plano em [[hub3ps - Migrar os sites da Vercel para o Cloudflare Pages]]. Cliente que fecha sai do `hub3ps-previas` e ganha projeto próprio, com o domínio dele. Franquia do gratuito, somada no time todo: 1 milhão de requisições, 100 GB de tráfego por mês e 10 GB de armazenamento.
- **Incluso:** uma rodada de ajustes antes de publicar. Na mensalidade: hospedagem, renovação do domínio, relatório e, uma vez por mês, ajustes pequenos de texto, foto e horário (Guilherme, 15 e 16/12/2026).

Entregas em imagem para o cliente: `agencia_marketing/prospeccao-sites/material/o-que-recebe.png`. Ela já diz uma rodada de ajustes, domínio incluso na mensalidade e pequenas atualizações por mês (confirmado pelo Guilherme em 15/12/2026).

### Para onde o projeto vai (rascunho, 15/12/2026)
Imagem para mandar ao lead: `agencia_marketing/prospeccao-sites/material/mapa-projeto.png`. Na conversa se vende só o site, e o resto é mostrado como caminho.

Ideia do Guilherme: uma consultoria acessível para pequenas e médias empresas que não conseguem pagar agência. Sequência dele: 1) site; 2) Instagram, Facebook e Perfil do Google; 3) controle simples de clientes, para vender de novo; 4) auxílio no tráfego pago. Sugestão do Claude, sem decisão: levar o Perfil do Google para o passo 1.

## Critérios do perfil
1. **Região:** Itajaí primeiro. Depois Balneário Camboriú, Navegantes e Camboriú.
2. **Vive de agenda pelo WhatsApp:** clínica e consultório de saúde, estética e bem-estar (fisioterapia, pilates, estética, odontologia, nutrição, podologia, veterinária). É o mesmo fluxo que a Amanda já faz na Apex.
3. **Tem demanda:** nota 4,5 ou mais e pelo menos 20 avaliações no Google.
4. **Sem site ou com site fraco:** nenhum site, só Instagram, Facebook ou Linktree, ou página de construtor gratuito (Canva, Google Sites). **Conferir também o link da bio do Instagram**, não só a ficha do Google: em 04/12 a Amanda Patrício tinha um site bom na bio que a ficha não mostrava.
5. **Dono decide:** profissional autônomo ou clínica pequena. Franquia e rede ficam de fora (site e atendimento são da marca).
6. **Não concorre com a Apex:** fica de fora quem vende liberação miofascial, acupuntura para dor ou recovery em Itajaí.

## Primeiros 3 · 04/12/2026
Critério do Guilherme: começar por quem dá para falar direto com quem decide. São a própria profissional, atendem pelo próprio WhatsApp e cuidam do próprio Instagram.

| Lead | Por que primeiro | Instagram | Bio hoje |
|---|---|---|---|
| Dra. Israela Testoni Dal'Asta, fisioterapia pélvica (#9) | Além do consultório, vende online (Método Maternidade Consciente, cursos e fisio online nos destaques). Não tem site | @fisio.israelatestoni, 4.552 seguidores, 1.172 posts | grupo de WhatsApp e wa.me para agendar |
| Dra. Gabriela Vipych Azevedo, osteopatia pediátrica (#10) | Nicho claro (bebês: assimetria craniana, torcicolo, refluxo). Atende anexo à Clínica Recompor, mas divulga a própria agenda | @fisio.gabrielavipych, 1.767 seguidores, 126 posts | nenhum link, só o endereço |
| Terceira: a escolher | Sugestão: Alessandra Godoy (#7), nutricionista autônoma, 123 avaliações, atende online, em Itajaí e em Ponta Grossa | @nutrialessagodoy, 5.967 seguidores | Lnk.Bio com WhatsApp, Facebook e LinkedIn |

Amanda Patrício saiu em 04/12: tem site bom na bio do Instagram (aviso do Guilherme).

## Lista 1 · Itajaí · 03/12/2026
Ficha do Google em 03/12/2026. Instagram e link da bio conferidos em 04/12/2026, abrindo o perfil. Ticket ainda não conferido.

| # | Empresa | Segmento | Nota | Instagram, seguidores | Link da bio | Bairro | Status |
|---|---|---|---|---|---|---|---|
| 1 | [VetCare clínica veterinária 24hs](https://www.google.com/maps/search/VetCare+cl%C3%ADnica+veterin%C3%A1ria+24hs+Itaja%C3%AD) | veterinária 24h, desde 2006 | 4,8 (708) | @clinica_vetcare, 8.352 | WhatsApp (wa.link) | São Vicente | lista |
| 2 | [Odonto Vergueiro](https://www.google.com/maps/search/Odonto+Vergueiro+Itaja%C3%AD) | odontologia (Dr. Carlos e Dra. Denise Vergueiro) | 5,0 (322) | @odontovergueiro, 546 | WhatsApp; no Google, página no Google Sites | Centro | lista |
| 3 | [Clínica Biavatti](https://www.google.com/maps/search/Cl%C3%ADnica+Biavatti+Itaja%C3%AD) | estética injetável | 5,0 (187) | @clinicabiavatti, 25,1 mil | WhatsApp de Curitiba | Centro | fora: rede com sede em Curitiba |
| 4 | [Espaço Djully Firmo](https://www.google.com/maps/search/Espa%C3%A7o+Djully+Firmo+Itaja%C3%AD) | podologia, cílios, sobrancelha e unhas | 4,9 (129) | @espacodjullyfirmo, 1.775 | WhatsApp | Cordeiros | lista |
| 5 | [Amanda Patrício Nutricionista](https://www.google.com/maps/search/Amanda+Patr%C3%ADcio+Nutricionista+Itaja%C3%AD) | nutrição | 5,0 (125) | não conferido | site bom (aviso do Guilherme) | Centro | fora: já tem site |
| 6 | [Lunni Clinic](https://www.google.com/maps/search/Lunni+Clinic+Itaja%C3%AD) | estética facial e corporal | 5,0 (124) | @lunniclinic, 3.648 | Bio Sites só com WhatsApp | Centro | lista |
| 7 | [Alessandra Godoy Nutricionista](https://www.google.com/maps/search/Alessandra+Godoy+Nutricionista+Itaja%C3%AD) | nutrição clínica e esportiva | 5,0 (123) | @nutrialessagodoy, 5.967 | Lnk.Bio (WhatsApp, Facebook, LinkedIn) | Centro | lista |
| 8 | [Centro de Fisioterapia San Martins](https://www.google.com/maps/search/Centro+de+Fisioterapia+San+Martins+Itaja%C3%AD) | fisioterapia neurológica pediátrica (Marcelo San Martins) | 5,0 (110) | @fisiomarcelosanmartins, 3.551 | WhatsApp | Centro | lista |
| 9 | [Dra. Israela Testoni Dal'Asta](https://www.google.com/maps/search/Israela+Testoni+Fisioterapia+P%C3%A9lvica+Itaja%C3%AD) | fisioterapia pélvica e obstétrica | 5,0 (75) | @fisio.israelatestoni, 4.552 | grupo e WhatsApp | Centro | primeiros 3 |
| 10 | [Dra. Gabriela Vipych Azevedo](https://www.google.com/maps/search/Osteopatia+Pedi%C3%A1trica+Gabriela+Vipych+Itaja%C3%AD) | osteopatia pediátrica | 5,0 (69) | @fisio.gabrielavipych, 1.767 | nenhum link | Centro | primeiros 3 |
| 11 | [Viva Bem Studio de Pilates](https://www.google.com/maps/search/Viva+Bem+Studio+de+Pilates+Itaja%C3%AD) | pilates | 4,9 (68) | @vivabem_studiopilates, 1.800 | WhatsApp | Cordeiros | lista |
| 12 | [Podologia Jucelaine C. Perske](https://www.google.com/maps/search/Podologia+Jucelaine+Perske+Itaja%C3%AD) | podologia | 5,0 (59) | @podologa_jucelaineperske, 2.203 | página no Canva | Itajaí | lista |
| 13 | [Lotus Atividade, Saúde e Consciência](https://www.google.com/maps/search/Lotus+Atividade+Sa%C3%BAde+e+Consci%C3%AAncia+Itaja%C3%AD) | alongamento, artes marciais e fisioterapia | 4,9 (56) | @lotus.at.s.c, 2.400 | vídeo do YouTube | Vila Operária | lista |
| 14 | [FisioUp Pilates e Fisioterapia](https://www.google.com/maps/search/FisioUp+Pilates+e+Fisioterapia+Itaja%C3%AD) | pilates e fisioterapia (Ana e Lisi) | 5,0 (52) | @fisioup.itajai, 1.208 | Sandwiche.me com dois WhatsApp | Centro | lista |
| 15 | [Art Physio](https://www.google.com/maps/search/Art+Physio+Cl%C3%ADnica+de+Osteopatia+Itaja%C3%AD) | osteopatia, pilates, fisioterapia e acupuntura | 4,8 (49) | @artphysioclinica, 2.745 | Linktree | São Vicente | fora: acupuntura e dor, concorre com a Apex |
| 16 | [Ada Odontologia](https://www.google.com/maps/search/Dentista+em+Itaja%C3%AD+Ada+Odontologia) | odontologia (RT Emilly Zerbetti) | 5,0 (48) | @ada_odontologia, 310 | WhatsApp e Facebook | São Vicente | lista |
| 17 | [Dua Pilates e Fisioterapia](https://www.google.com/maps/search/Dua+Pilates+e+Fisioterapia+Itaja%C3%AD) | pilates e atendimento domiciliar | 5,0 (41) | @dua.pilates, 482 | Linktree com WhatsApp | Cidade Nova | lista |
| 18 | [D'Luxe Clínica Biomédica](https://www.google.com/maps/search/D%27Luxe+Clinica+de+Est%C3%A9tica+Itaja%C3%AD) | estética biomédica | 5,0 (35) | @dluxeclinica, 2.617 | WhatsApp | Centro | lista |
| 19 | [Status Pilates](https://www.google.com/maps/search/Status+Pilates+Itaja%C3%AD) | pilates, fisioterapia e massagem | 5,0 (35) | @status_pilates, 1.242 | nenhum link | Centro | lista |
| 20 | [Dra. Mirella Tournier](https://www.google.com/maps/search/Mirella+Tournier+Fisioterapia+P%C3%A9lvica+Itaja%C3%AD) | fisioterapia pélvica e obstétrica | 5,0 (34) | @mirella.pelvica, 7.147 | Linktree com WhatsApp | Centro | lista |

**Reserva, se alguma cair (Instagram ainda não conferido):** Podóloga Quézia Loes (4,9, 150 avaliações, só link de agenda online), MovementClin (5,0, 25, Instagram), Plank Pilates (4,9, 28, Instagram de marca nacional: conferir se é rede), Dra. Andréa Rebello, nutricionista (5,0, 22, nada).

**Ficaram de fora em 03/12:**
- Concorrem com a Apex: Dr. Alexandre do Nascimento (acupuntura para dor crônica), MN Fisioterapia e Performance (recovery) e Rodolfo Terapias Manuais
- Franquia ou rede: Instituto Trata, ITC Vertebral, Dom Sorriso e PodoMedic
- Já têm site próprio: Clínica de Estética Âmissi, Finestética e Estética Danielle

**Saíram em 04/12, depois de conferir o Instagram:**
- Amanda Patrício: site bom na bio
- Clínica Biavatti: unidade de uma rede com sede em Curitiba (25,1 mil seguidores)
- Art Physio: oferece acupuntura e tratamento de dor, concorre com a Apex

Telefone e e-mail das empresas não entram aqui: estão na ficha do Google, pelo link.
