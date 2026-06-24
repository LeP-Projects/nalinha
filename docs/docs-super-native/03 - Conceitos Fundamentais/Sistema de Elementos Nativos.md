---
title: Sistema de Elementos Nativos
aliases:
  - Elements
  - Tags nativas
  - native:*
  - Linguagem visual
tags:
  - conceito
  - fundamento
created: 2026-06-22
---

# 🎨 Sistema de Elementos Nativos

> [!abstract] O que é
> O conjunto de **tags Blade** (`<text>`, `<row>`, `<column>`, `<native:icon>`, `<slider>`...) que descreve UI. O [[Glossário#Edge|Edge]] traduz cada tag num **widget nativo** real. É o substituto do HTML neste mundo.

## Analogia 🧠

Se o HTML é o vocabulário do **navegador**, os Elements são o vocabulário do **sistema operacional**. Você escreve `<column>` e o iOS entende `VStack`, o Android entende um `LinearLayout` vertical. Mesma palavra, sotaque nativo em cada plataforma.

## Anatomia de uma tag

```blade
<native:icon
    @press="increment"                    {{-- evento → método PHP --}}
    :size="40"                            {{-- prop dinâmica (PHP) --}}
    class="text-white px-8 py-4 rounded"  {{-- estilo via Tailwind --}}
    :ios="App\Icons\Ios::ChevronUp"       {{-- ícone por plataforma --}}
    :android="App\Icons\Android::ArrowDropUp" />
```

| Sintaxe | Significado |
|---|---|
| `<native:icon>` ou `<icon>` | Nome do elemento (o prefixo `native:` é opcional em muitos casos) |
| `class="..."` | Estilo via [[Sistema de Elementos Nativos#Estilo com Tailwind\|Tailwind traduzido]] |
| `:prop="expr"` | Valor **dinâmico** (avalia PHP) — igual ao Blade/Vue |
| `prop="texto"` | Valor **literal** |
| `@press="metodo"` | Liga um gesto/toque a um método da [[NativeComponent]] |
| `native:model="campo"` | *Two-way binding* com uma propriedade (ver [[Reatividade]]) |

## Elementos de layout (os mais usados)

| Tag | Equivale a | Uso |
|---|---|---|
| `<column>` | VStack / coluna flex | Empilha filhos verticalmente |
| `<row>` | HStack / linha flex | Alinha filhos horizontalmente |
| `<native:stack>` | ZStack (camadas) | Sobrepõe filhos (badges, overlays) |
| `<native:scroll-view>` | ScrollView | Conteúdo rolável (`axis="both"` p/ 2 eixos) |
| `<text>` | Text / Label | Texto |
| `<native:image>` | Image | Imagem remota (`src`, `:fit`) |
| `<native:icon>` | SF Symbol / Drawable | Ícone (ver [[Trabalhando com Ícones]]) |
| `<native:button>` | Button | Botão nativo |
| `<slider>` | Slider | Controle deslizante (ver [[Formulários e Inputs]]) |
| `<toggle>` | Switch | Liga/desliga |
| `<divider>` | Separador | Linha divisória |

> [!info] `<native:...>` vs. forma curta
> No projeto você vê as duas formas: `<native:column>` e `<column>`, `<native:text>` e `<text>`. Ambas funcionam. As views mais novas tendem a usar a forma curta dentro do conteúdo e `<native:...>` no nível externo (ex.: `<native:scroll-view>`).

## Estilo com Tailwind

Classes utilitárias são **interpretadas e convertidas** em propriedades nativas (cor, espaçamento, raio, sombra), posicionadas via [[Glossário#Yoga|Yoga]] (flexbox).

```blade
<column class="w-full h-full items-center justify-center bg-white gap-8">
```

| Classe | Vira |
|---|---|
| `w-full h-full` | Ocupa todo o espaço disponível |
| `items-center justify-center` | Centraliza no eixo cruzado e principal |
| `gap-8` | Espaçamento entre filhos |
| `bg-white` / `bg-cyan-500` | Cor de fundo (paleta Tailwind) |
| `rounded` / `rounded-2xl` / `rounded-full` | Raio da borda |
| `shadow` / `shadow-2xl` | Elevação/sombra |
| `text-[120]` | Tamanho de fonte arbitrário (120pt) |
| `flex-1` | Cresce para preencher o espaço restante |

> [!warning] Nem toda classe web existe
> O Tailwind aqui é um **dialeto**: cobre cor, espaçamento, tipografia, flex e bordas. Recursos exclusivamente web (grid complexo, pseudo-classes raras) podem não ter equivalente. Quando em dúvida, copie um padrão de uma view existente.

### Tokens de tema

Além da paleta crua, o projeto usa **tokens semânticos** que respeitam claro/escuro:

- `text-theme-on-background`, `text-theme-on-surface`, `text-theme-on-surface-variant`
- `bg-theme-background`, `bg-theme-surface-variant`

> [!tip] Prefira tokens de tema
> Para texto e superfícies, `text-theme-on-surface` adapta-se ao dark mode automaticamente. Use cores cruas (`text-orange-600`) para acentos intencionais.

### Modificadores especiais

- `glass:clear:interactive` — aplica [[Glossário#Liquid Glass|Liquid Glass]] (iOS 26+) com fallback para material translúcido em iOS antigos.
- `dark-color="#94A3B8"` (em `<native:icon>`) — cor alternativa no modo escuro.

## Exemplo composto (do launcher)

```blade title="resources/views/native/demo-launcher.blade.php"
<native:scroll-view class="w-full h-full bg-theme-background">
    <native:column class="w-full p-5 gap-3">
        @foreach ($demos as $demo)
            <native:row
                @press="navigate('{{ $demo['url'] }}')"
                class="items-start gap-4 p-4 bg-theme-surface-variant rounded-xl"
            >
                <native:column class="w-[44] h-[44] rounded-full items-center justify-center bg-[{{ $demo['color'] }}]">
                    <native:icon :name="$demo['icon']" :size="22" color="#FFFFFF" />
                </native:column>
                <native:column class="flex-1 gap-0.5">
                    <native:text class="text-base font-semibold text-theme-on-surface">{{ $demo['title'] }}</native:text>
                    <native:text class="text-sm text-theme-on-surface-variant">{{ $demo['subtitle'] }}</native:text>
                </native:column>
                <native:icon name="chevron_right" :size="20" color="#9CA3AF" dark-color="#94A3B8" />
            </native:row>
        @endforeach
    </native:column>
</native:scroll-view>
```

> [!success] Tudo que você já sabe de Blade continua valendo
> `@foreach`, `{{ }}`, `@if`, includes e *partials* (`resources/views/native/partials/`) funcionam normalmente — o que muda são as **tags de saída**.

---
**Relacionado:** [[NativeComponent]] · [[Trabalhando com Ícones]] · [[Formulários e Inputs]] · [[Elementos Nativos (Tags)]]
