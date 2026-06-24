---
title: Template - Referência
aliases:
  - Modelo de Referência
tags:
  - template
created: 2026-06-22
---

# 📑 Template — Página de Referência

> [!info] Como usar
> Copie o bloco para `05 - Referência/`. Referências são **orientadas a consulta**: tabelas densas, pouca prosa, fáceis de escanear. Sempre aponte para a "fonte da verdade" (código/comando).

---

```markdown
---
title: {{ Assunto }}
aliases:
  - {{ apelido }}
tags:
  - referência
  - catálogo
created: {{ AAAA-MM-DD }}
---

# 🔤 {{ Assunto }} — Referência

> [!abstract] O que é
> {{ Uma frase + link para o conceito: ver [[Conceito]]. }}

> [!tip] Fonte da verdade
> {{ Comando ou arquivo que gera/define isto, ex.: `php artisan route:list`. }}

## {{ Categoria A }}

| Coluna | Coluna | Coluna |
|---|---|---|
| {{ }} | {{ }} | {{ }} |

## {{ Categoria B }}

| Coluna | Coluna |
|---|---|
| {{ }} | {{ }} |

## Snippet de referência rápida

\`\`\`blade
{{ exemplo copiável }}
\`\`\`

> [!warning] {{ ressalva / lista não exaustiva }}

---
**Relacionado:** [[Conceito]] · [[Outra referência]]
```

---
**Relacionado:** [[Elementos Nativos (Tags)]] · [[Mapa de Rotas]]
