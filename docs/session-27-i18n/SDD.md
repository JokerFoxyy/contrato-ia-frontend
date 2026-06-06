# SDD — Sessão 27: Internacionalização (i18n)

## 1. Contexto e Problema

O frontend é 100% em português brasileiro. Para expandir o mercado ou atender estrangeiros no Brasil, precisamos de suporte a inglês. O Angular tem suporte nativo a i18n via `@angular/localize` ou via `ngx-translate`.

## 2. Escopo da Correção

### O que muda

| Componente | Mudança |
|---|---|
| Frontend | Configurar i18n, extrair strings, criar translation files |
| Componentes Angular | MODIFICAR — usar translate pipe/directive |
| Backend (respostas de erro) | MODIFICAR — mensagens de erro com i18n (Accept-Language header) |

### O que NÃO muda

- Geração de documentos (contratos continuam em pt-BR por padrão — idioma é do contrato, não da interface)
- Autenticação
- Infraestrutura

## 3. Design da Solução

- Usar `ngx-translate` (mais flexível que @angular/localize para runtime switching)
- Arquivos JSON por idioma: `assets/i18n/pt-BR.json`, `assets/i18n/en.json`
- Language switcher no header
- Persistir preferência no localStorage
- Backend: `GlobalExceptionHandler` retorna mensagens no idioma do Accept-Language

## 5. Arquivos a modificar/criar

| Arquivo | Tipo |
|---|---|
| `assets/i18n/pt-BR.json` | CRIAR |
| `assets/i18n/en.json` | CRIAR |
| Todos os componentes com texto | MODIFICAR |
| Language switcher component | CRIAR |
| `GlobalExceptionHandler.java` | MODIFICAR |
| `messages_pt_BR.properties` | CRIAR |
| `messages_en.properties` | CRIAR |

## 6. Critérios de Aceite

- [ ] Interface funciona em pt-BR e en
- [ ] Language switcher troca idioma sem reload
- [ ] Preferência persistida no localStorage
- [ ] Mensagens de erro do backend em ambos idiomas
- [ ] Todos os textos extraídos (nenhum hardcoded)
- [ ] Testes de componentes com i18n
