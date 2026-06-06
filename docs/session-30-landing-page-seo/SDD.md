# SDD — Sessão 30: Landing Page + SEO

## 1. Contexto e Problema

O domínio `contratoai.com.br` aponta direto para a app Angular (dashboard). Não existe página pública de marketing — visitantes não-logados não entendem o que é o ContratoIA, não veem preços, e não têm call-to-action claro.

Para conversão, precisamos de uma landing page pública com SEO otimizado que apareça no Google para buscas como "gerar contrato online", "contrato freelancer", "contrato MEI".

## 2. Escopo da Correção

### O que muda

| Componente | Mudança |
|---|---|
| Frontend | CRIAR — rota pública `/` com landing page |
| SEO | CONFIGURAR — meta tags, Open Graph, structured data, sitemap |
| Angular | MODIFICAR — routing para separar público vs autenticado |
| Cloudflare | MODIFICAR — page rules para cache da landing |

### O que NÃO muda

- Backend (landing page é 100% frontend)
- Autenticação (Keycloak login só após clicar "Começar")
- Dashboard (continua em `/dashboard`)

## 3. Design da Solução

### Seções da landing page
1. **Hero** — título + subtítulo + CTA "Gere seu primeiro contrato grátis"
2. **Como funciona** — 3 steps (descreva → IA gera → exporte)
3. **Features** — cards com ícones (PDF, DOCX, assinatura, templates)
4. **Pricing** — 3 planos (FREE, PRO, BUSINESS)
5. **Depoimentos** — social proof (pode ser mock inicial)
6. **FAQ** — perguntas frequentes
7. **Footer** — links, contato, CNPJ

### SEO
- Server-side rendering (Angular Universal) ou prerendering
- Meta tags dinâmicas por rota
- `robots.txt` e `sitemap.xml`
- Structured data (JSON-LD): SoftwareApplication
- Open Graph para compartilhamento social

### Performance
- Lazy loading de imagens
- Core Web Vitals otimizados (LCP < 2.5s, CLS < 0.1)
- Cloudflare cache para assets estáticos

## 5. Arquivos a modificar/criar

| Arquivo | Tipo |
|---|---|
| `landing/` components | CRIAR |
| `app-routing.module.ts` | MODIFICAR |
| `index.html` | MODIFICAR — meta tags |
| `robots.txt` | CRIAR |
| `sitemap.xml` | CRIAR |
| `structured-data.json` | CRIAR |
| Landing page assets (imagens, ícones) | CRIAR |

## 6. Critérios de Aceite

- [ ] Landing page acessível em `https://contratoai.com.br` sem login
- [ ] CTA redireciona para login/signup Keycloak
- [ ] Pricing section com 3 planos e preços
- [ ] Meta tags corretas (title, description, OG)
- [ ] `robots.txt` e `sitemap.xml` acessíveis
- [ ] Lighthouse Performance ≥ 90, SEO ≥ 95
- [ ] Página indexável pelo Google (prerendered ou SSR)
- [ ] Responsiva em mobile
- [ ] Core Web Vitals: LCP < 2.5s, FID < 100ms, CLS < 0.1

## 7. Considerações adicionais

- Angular Universal (SSR) é complexo — considerar prerendering estático como alternativa
- Imagens otimizadas em WebP
- Analytics (Google Analytics ou Plausible) — adicionar tracking básico
- Considerar A/B testing no CTA futuramente
