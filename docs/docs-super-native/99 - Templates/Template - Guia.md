---
title: Template - Guia
aliases:
  - Modelo de Guia
tags:
  - template
created: 2026-06-22
---

# 📘 Template — Guia / Tutorial

> [!info] Como usar
> Copie o bloco abaixo para `04 - Guias/`. Guias são **orientados a tarefa**: o leitor quer *fazer algo*. Use passos numerados, callouts `tip`/`warning` e um checklist final.

---

```markdown
---
title: {{ Título começando com verbo: "Criando...", "Configurando..." }}
aliases:
  - {{ apelido }}
tags:
  - guia
  - tutorial
created: {{ AAAA-MM-DD }}
---

# 🛠️ Guia: {{ Título }}

> [!abstract] O que você vai fazer
> {{ Resultado concreto ao final. Tempo estimado. }}

> [!todo] Pré-requisitos
> - [ ] {{ leu [[Conceito]] }}
> - [ ] {{ ferramenta instalada }}

## Passo 1 — {{ ação }}

\`\`\`php
{{ código }}
\`\`\`

> [!tip] {{ dica do passo }}

## Passo 2 — {{ ação }}

{{ ... }}

## Receitas comuns

> [!example] {{ variação útil }}
> \`\`\`php
> {{ snippet }}
> \`\`\`

## Erros comuns

> [!failure] Cuidado com
> - {{ armadilha }}

## Checklist final

> [!todo]
> - [ ] {{ critério de pronto }}

---
**Relacionado:** [[Conceito relacionado]] · [[Outro guia]]
```

---
**Relacionado:** [[Criando um NativeComponent]] · [[Otimizando Performance]]
