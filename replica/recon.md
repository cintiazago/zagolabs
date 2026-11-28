# Recon: rocketseat.com.br (home) -> site da consultoria

Escopo: só o layout da home, web, single page. Clean-room: nenhum texto, logo, imagem ou código do original.
Fonte: https://www.rocketseat.com.br/ (página pública, lida em 2026-11-28).

## Seções do original -> adaptação
| ID | Original | No nosso site |
|---|---|---|
| S01 | Barra de aviso no topo | Opcional: aviso curto (ex.: "Agenda aberta para dez/26") |
| S02 | Header: logo, 3 itens de menu, 2 ações | Logo, links âncora (Serviços, Stack, Sobre, FAQ), botão "Fale conosco" |
| S03 | Hero: badge, H1 grande, subtítulo, CTA, prova social | Hero da consultoria com CTA para contato |
| S04 | Faixa decorativa larga | Faixa em CSS (gradiente/grid), sem imagem |
| S05 | 4 blocos empilhados (ícone, tag, H3, texto, link) | **Serviços**: Dev de software com IA, Consultoria de adoção de IA em times, (+ extras) |
| S06 | Sobre: eyebrow "_", H2, texto, imagem, 5 números | Sobre + faixa de números |
| S07 | Faixa de logos de clientes | **Stack**: grade de tecnologias (texto/ícones SVG próprios) |
| S08 | Faixa de CTA com 2 botões | CTA: "Agendar conversa" + WhatsApp |
| S09 | 4 cards-link em grade | Como trabalhamos (4 etapas) |
| S10 | FAQ com abas + accordion | FAQ com `<details>` (sem JS) |
| S11 | Newsletter inline | Formulário de contato curto (mailto, ou serviço de formulário depois) |
| S12 | Footer 4 colunas | Footer enxuto: logo, contato, redes, copyright |

Elemento visual que vale manter: rótulo "eyebrow" com sublinhado (`Serviços_`) acima de cada H2.

## Fluxo
F01 Visitante vira contato: S03 CTA -> S08/S11 -> e-mail/WhatsApp. 1 clique.

## Fora do escopo (skip)
Login/cadastro, catálogo de cursos, promoções, logos de clientes reais do original, os textos e as imagens dele.

## Tamanho
S: uma página estática, HTML + CSS inline, quase sem JS.
