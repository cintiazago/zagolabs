# Deploy: ZagoLabs (site estático)

Data: 2026-11-28 · Host: Vercel · Repo: github.com/cintiazago/zagolabs (branch main)

## Preflight
| Check | Resultado |
|---|---|
| Testes Playwright | n/a: página estática sem fluxos com estado |
| Build de produção | n/a: sem build, Vercel serve index.html direto |
| Brand sweep (nome, domínio e cor do site de referência) | Limpo (exit 0) |
| Placeholders de número/contato | Trocados (e-mail e WhatsApp reais) |
| LinkedIn no rodapé | PENDENTE: ainda aponta para linkedin.com genérico |
| Favicon, título | Próprios (SVG inline, "ZagoLabs") |
| Cookies / política de privacidade | Nenhum cookie, sem analytics, sem formulário: não é obrigatório agora |
| replica/ fora do site | Sim, via .vercelignore |

## Domínio (quando houver)
| Registro | Nome | Valor |
|---|---|---|
| A | @ | 76.76.21.21 (confirmar o valor exibido em Vercel > Domains) |
| CNAME | www | cname.vercel-dns.com |
Canônico: apex, com www redirecionando (configurar em Vercel > Domains).

## Primeira semana
- Abrir o site no celular e no desktop, testar os botões de e-mail e WhatsApp.
- Opcional: Vercel Web Analytics (não usa cookies).

## Status 2026-11-28
- No ar: https://zagolabs.vercel.app (conteúdo idêntico ao commit em main, headers ativos, replica/ e vercel.json dão 404).
- Domínio zagolabs.dev.br registrado em 2026-11-28 no Registro.br (expira 2028-11-28), status "waiting publication".
- Pendente: trocar DNS no Registro.br para ns1/ns2.vercel-dns.com e adicionar o domínio em Vercel > Settings > Domains.
- Pendente: link do LinkedIn no rodapé ainda é genérico.

## Status 2026-11-28 22:30
- No ar: https://www.zagolabs.dev.br (canônico). zagolabs.dev.br e http:// redirecionam com 308.
- DNS: ns1/ns2.vercel-dns.com. HTTPS: Let's Encrypt, renovação automática pela Vercel.
