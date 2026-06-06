# SDD — Sessão 28: PWA + Mobile

## 1. Contexto e Problema

O ContratoIA é uma SPA Angular acessada apenas via browser desktop. Freelancers e MEIs frequentemente usam celular para trabalhar. Sem PWA, a experiência mobile é ruim — sem offline, sem install, sem push notifications.

## 2. Escopo da Correção

### O que muda

| Componente | Mudança |
|---|---|
| Angular app | MODIFICAR — habilitar `@angular/pwa` |
| `manifest.webmanifest` | CRIAR — ícones, nome, cores, display standalone |
| Service Worker | CONFIGURAR — caching strategy, offline fallback |
| `ngsw-config.json` | CRIAR — cache de assets e API calls |
| Responsive CSS | MODIFICAR — ajustar breakpoints e touch targets |

### O que NÃO muda

- Backend (PWA é 100% frontend)
- Autenticação (Keycloak já funciona em mobile browser)
- Infraestrutura

## 3. Design da Solução

- `ng add @angular/pwa` scaffolds tudo
- Cache strategy: assets (cache-first), API (network-first)
- Offline: mostrar página "Sem conexão" com dados cacheados
- Install prompt customizado
- Ícones 192x192 e 512x512

## 5. Arquivos a modificar/criar

| Arquivo | Tipo |
|---|---|
| `manifest.webmanifest` | CRIAR |
| `ngsw-config.json` | CRIAR |
| Icons (192, 512) | CRIAR |
| `app.component.ts` | MODIFICAR — install prompt |
| CSS/SCSS responsivos | MODIFICAR |

## 6. Critérios de Aceite

- [ ] Lighthouse PWA score ≥ 90
- [ ] App instalável no celular (A2HS)
- [ ] Funciona offline (mostra dados cacheados)
- [ ] Touch targets ≥ 48px
- [ ] Sem scroll horizontal em mobile
- [ ] Service worker atualiza automaticamente
