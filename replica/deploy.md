# Deploy: ZagoLabs (site estático)

Data: 2026-11-28 · Host: Vercel · Repo: github.com/cintiazago/zagolabs (branch main)

## Preflight
| Check | Resultado |
|---|---|
| Testes Playwright | n/a: página estática sem fluxos com estado |
| Build de produção | n/a: sem build, Vercel serve index.html direto |
| Brand sweep (Rocketseat, rocketseat.com.br, #8257E5) | Limpo (exit 0) |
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
