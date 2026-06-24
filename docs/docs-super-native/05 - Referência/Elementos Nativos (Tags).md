---
title: Elementos Nativos (Tags)
aliases:
  - Dicionário de tags
  - Referência de Elements
tags:
  - referência
  - catálogo
created: 2026-06-22
---

# 🔤 Elementos Nativos (Tags) — Referência

> [!abstract] O que é
> Dicionário rápido das tags `<native:*>` usadas nas views. Para os conceitos, ver [[Sistema de Elementos Nativos]]. Para a API fluente em PHP (`Row::make()`), ver [[Otimizando Performance]].

## Layout & containers

| Tag | Forma Blade | Equivalente |
|---|---|---|
| Coluna | `<column>` / `<native:column>` | VStack |
| Linha | `<row>` / `<native:row>` | HStack |
| Camadas | `<native:stack>` | ZStack |
| Rolagem | `<native:scroll-view axis="both">` | ScrollView |
| Divisor | `<divider>` | Separator |

## Conteúdo

| Tag | Atributos comuns |
|---|---|
| `<text>` | `class` (tamanho/cor/peso), conteúdo `{{ }}` |
| `<native:image>` | `src`, `:fit`, `class` (w/h) |
| `<native:icon>` | `:ios`, `:android`, `:name`/`name`, `:size`, `color`, `dark-color` |
| `<native:button>` | `@press`, `class` |

## Inputs (ver [[Formulários e Inputs]])

| Tag | Liga a | Atributos |
|---|---|---|
| `<slider>` | número | `native:model.*`, `:min`, `:max` |
| `<toggle>` | bool | `native:model`, `label`, `disabled` |
| `<outlined-text-input>` | string | `label`, `placeholder`, `keyboard`, `secure`, `multiline`, `leading-icon` |
| `<filled-text-input>` | string | `prefix`, `suffix`, `leading-icon` |

## Atributos transversais

| Atributo | Exemplo | Função |
|---|---|---|
| `class` | `class="p-4 gap-2 rounded-xl"` | Estilo Tailwind traduzido |
| `:prop` | `:size="22"` | Valor dinâmico (PHP) |
| `@press` | `@press="metodo"` | Evento de toque |
| `native:model[.mod]` | `native:model.blur="x"` | Binding bidirecional |
| `key` / `:key` | `:key="$row['id']"` | Identidade estável ([[Otimizando Performance]]) |

## Classes Tailwind frequentes

> [!info] Categorias suportadas
> **Tamanho:** `w-full`, `h-full`, `w-[44]`, `flex-1`
> **Espaçamento:** `p-5`, `px-8`, `py-4`, `gap-8`, `mt-8`
> **Alinhamento (flex):** `items-center`, `justify-between`, `justify-evenly`
> **Cor:** `bg-cyan-500`, `text-orange-600`, `bg-[#10B981]`
> **Tipografia:** `text-2xl`, `text-[120]`, `font-bold`, `text-center`
> **Borda/sombra:** `rounded-full`, `rounded-2xl`, `shadow`, `shadow-2xl`, `border`
> **Tema:** `text-theme-on-surface`, `bg-theme-background`
> **Especiais:** `glass:clear:interactive`, `opacity-50`

## Snippet de referência rápida

```blade
<native:scroll-view class="w-full h-full bg-theme-background">
  <column class="p-5 gap-3">
    <row class="items-center gap-4 p-4 bg-theme-surface-variant rounded-xl"
         @press="navigate('/destino')">
      <native:icon :ios="App\Icons\Ios::House" :android="App\Icons\Android::Home" :size="22"/>
      <column class="flex-1">
        <text class="text-base font-semibold text-theme-on-surface">Título</text>
        <text class="text-sm text-theme-on-surface-variant">Subtítulo</text>
      </column>
      <native:icon name="chevron_right" :size="20" color="#9CA3AF"/>
    </row>
  </column>
</native:scroll-view>
```

> [!warning] Lista não exaustiva
> O conjunto de Elements evolui com o pacote `nativephp/native-ui`. Quando uma tag não existir aqui, procure exemplos nas views de `resources/views/native/` ou na API `Native\Mobile\Edge\Elements\*`.

---
**Relacionado:** [[Sistema de Elementos Nativos]] · [[Trabalhando com Ícones]] · [[Formulários e Inputs]] · [[Catálogo de Componentes]]
