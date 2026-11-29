---
tipo: decisao
tema: stack
ferramenta: OpenBot
decisao: nao-adotar-agora
decidido-em: 2026-11-29
rever-quando: licença comercial com preço publicado, ou a Anthropic liberar o uso da assinatura em ferramenta de terceiros
autor: claude
atualizado: 2026-11-29
---
# OpenBot: avaliação de 29/11/2026

**Decisão: não adotar como base da operação agora.** Piloto só num caso isolado e com as três condições do fim desta nota.

O Guilherme pediu uma análise imparcial depois de ver um vídeo do Duwe Neto (TikTok, `@duweneto`, vídeo `7713345214953426177`). A análise foi feita pelo Claude, que é parte interessada: cada ponto que pesa contra a ferramenta tem a fonte oficial ao lado, para conferir sem depender dele.

## O que é
App de desktop da Nightly Labs ([openbot.run](https://openbot.run/), [GitHub](https://github.com/nightly-labs/openbot)) que roda vários agentes como "colegas de equipe". Usa as assinaturas que você já tem: Claude Code, Codex, Gemini, Grok e outros por ACP. Roda no Mac, no Windows e no Linux; em servidor, por Docker; na nuvem gerenciada, só no plano Teams.

## O que o vídeo mostra
Agentes por área com um principal que delega aos outros, instruções e memória por agente, modelo reserva quando o plano acaba, webhook que acorda o agente comercial para responder lead, loja de integrações (cita WhatsApp) e permissões diferentes por agente. O autor usava havia 3 ou 4 dias, no próprio computador.

## Comparado com a estrutura de hoje
| Função | Hoje | OpenBot |
|---|---|---|
| Agentes por área com um central | Uma sessão por cliente, comandada pela central | Igual |
| Instruções e memória | `CLAUDE.md`, memória e vault | Igual |
| Rotina com o Mac desligado | Sim, rotina na nuvem | Não: o webhook só chega com o computador ligado. Nuvem só no Teams, pago |
| Modelo reserva quando o limite acaba | Não temos | **Tem.** Em 27/11 duas sessões pararam por limite |
| Codex, Gemini e Claude no mesmo lugar | Só Claude | **Tem** |
| Agente comercial respondendo lead | n8n e o agente de WhatsApp (`agente-whatsapp-hub3ps`) | Sim, mas o canal de WhatsApp não aparece na documentação oficial |

## O que trava
1. **Licença.** PolyForm Noncommercial 1.0.0 desde a versão 0.1.12 (até a 0.1.11 era Apache-2.0). Agência atendendo cliente é uso comercial e precisa de licença paga, sem preço publicado no site
2. **Assinatura do Claude.** O OpenBot roda o Claude como sessão do Claude Agent SDK, com o login local. A página oficial da Anthropic ([legal and compliance](https://code.claude.com/docs/en/legal-and-compliance)) diz que o login da assinatura é para o Claude Code e os apps da Anthropic, e que produto feito com o Agent SDK deve usar chave de API. A Anthropic suavizou o tom depois ([The Register, 20/02/2026](https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access)), mas manteve a orientação. Desde 15/06/2026 o uso pelo SDK na assinatura sai de um crédito mensal separado. Funciona, mas com risco para a conta e consumo de outro saldo
3. **Segurança.** Os agentes rodam com acesso total ao computador, sem confirmação por ação depois do primeiro aceite. O README diz que isso não é uma barreira de segurança. No Mac da agência estão os tokens da BM, o `credenciais.local.md` e as contas de anúncio dos clientes: uma página maliciosa lida por um agente poderia mandá-lo agir. A permissão por agente do vídeo contradiz a documentação

Maturidade: release quase todo dia e mais de 5 mil issues no GitHub em 29/11/2026.

## Condições para um piloto
Um caso só (o candidato é o agente comercial de leads), com:
- licença comercial com preço conhecido
- chave de API, não a assinatura
- computador ou usuário do macOS sem credencial de cliente

Os dois ganhos reais, modelo reserva e multi-provedor, resolvem o problema de limite que bateu em 27/11.

## Fontes
[GitHub](https://github.com/nightly-labs/openbot) · [site](https://openbot.run/) · [explainx, licença e segurança](https://explainx.ai/blog/nightly-labs-openbot-desktop-workspace-codex-claude-grok-agents-danger-full-access-polyform-noncommercial-2026) · [Bitdoze](https://www.bitdoze.com/openbot-review/) · [Anthropic, legal and compliance](https://code.claude.com/docs/en/legal-and-compliance) · [The Register](https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access)
