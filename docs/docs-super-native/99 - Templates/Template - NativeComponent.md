---
title: Template - NativeComponent
aliases:
  - Modelo de Tela
tags:
  - template
created: 2026-06-22
---

# 🧩 Template — Documentar um NativeComponent

> [!info] Como usar este template
> Copie o bloco abaixo da linha `---` para uma nota nova em `05 - Referência/` (ou junto da feature). Substitua tudo entre `{{ }}`. Mantenha os wikilinks para os conceitos.

---

```markdown
---
title: {{ Nome da Tela }}
aliases:
  - {{ apelido }}
tags:
  - referência
  - componente
created: {{ AAAA-MM-DD }}
---

# 🧱 {{ Nome da Tela }}

> [!abstract] Resumo
> {{ Em uma frase: o que esta tela faz. }}

- **Classe:** `app/NativeComponents/{{ Classe }}.php`
- **View:** `resources/views/native/{{ view }}.blade.php`
- **Rota:** `{{ /caminho }}` → nome `{{ rota.nome }}`
- **Layout:** [[Layouts e Navegação|{{ Layout }}]]
- **Concern(s):** [[Concerns de Dados|{{ HasXData }}]]

## Estado público

| Propriedade | Tipo | Descrição |
|---|---|---|
| `{{ $prop }}` | `{{ tipo }}` | {{ para quê }} |

## Ações (métodos)

| Método | Disparado por | Efeito |
|---|---|---|
| `{{ metodo() }}` | `@press` / `native:model` | {{ o que muda }} |

## Hooks de ciclo de vida

> [!note] Comportamento
> - `mount()`: {{ ... }}
> - `onResume()`: {{ ... ou "não usa" }}

## Reatividade

> [!tip] Recursos usados
> {{ #[Computed] / #[Poll] / #[Lazy] / native:model.* — ver [[Reatividade]] }}

## Trecho-chave

\`\`\`php
{{ cole o método mais ilustrativo }}
\`\`\`

---
**Relacionado:** [[NativeComponent]] · [[Sistema de Elementos Nativos]] · [[Catálogo de Componentes]]
```

---
**Relacionado:** [[Criando um NativeComponent]] · [[NativeComponent]]
