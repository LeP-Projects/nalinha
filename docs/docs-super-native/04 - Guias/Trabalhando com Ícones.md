---
title: Trabalhando com Ícones
aliases:
  - Ícones
  - Icons
  - SF Symbols
  - Material Icons
tags:
  - guia
  - tutorial
created: 2026-06-22
---

# ⭐ Guia: Trabalhando com Ícones

> [!abstract] O que você vai aprender
> Como usar ícones nativos de forma **type-safe**: SF Symbols no iOS e Material Icons no Android, via os enums em `app/Icons/`.

## Analogia 🧠

Cada plataforma tem seu **alfabeto de ícones**: a Apple usa **SF Symbols**, o Google usa **Material Icons**. Os enums `Ios` e `Android` são **dicionários bilíngues**: você escolhe o conceito ("seta para cima") e o app fala o alfabeto certo em cada sistema.

## Os três enums

| Enum | Plataforma | Estilo | `variant()` |
|---|---|---|---|
| `App\Icons\Ios` | iOS | SF Symbols | — |
| `App\Icons\Android` | Android | Material Icons | `filled` |
| `App\Icons\AndroidOutlined` | Android | Material Icons | `outlined` |

```php title="app/Icons/Ios.php (trecho)"
enum Ios: string implements IosSymbol
{
    case ArrowUp      = 'arrow.up';
    case ChevronDown  = 'chevron.down';
    case House        = 'house';
    case Person       = 'person';
    // ...
}
```

> [!warning] Arquivos GERADOS
> `Ios.php`, `Android.php` e `AndroidOutlined.php` trazem o aviso *"GENERATED FILE — do not hand-edit"*. Para regenerar a partir dos snapshots em `resources/icons/*.json`:
> ```bash
> php artisan native-ui:generate-icons
> ```

## Uso 1 — Ícone por plataforma (recomendado)

Forneça `:ios` e `:android` separados para o melhor visual em cada SO:

```blade title="resources/views/native/counter.blade.php"
<native:icon @press="increment" :size="40"
             class="text-white px-8 py-4 shadow rounded bg-blue-500"
             :android="App\Icons\AndroidOutlined::ArrowDropUp"
             :ios="App\Icons\Ios::ChevronUp" />
```

> [!tip] Por que separar?
> "Chevron para cima" no iOS é `chevron.up`; no Android, o equivalente idiomático é `arrow_drop_up`. Separar respeita a linguagem visual de cada plataforma.

## Uso 2 — Ícone por nome (string)

Quando o nome é o mesmo o suficiente ou vem de dados, use `name` / `:name`:

```blade title="resources/views/native/demo-launcher.blade.php"
<native:icon :name="$demo['icon']" :size="22" color="#FFFFFF" />
<native:icon name="chevron_right" :size="20" color="#9CA3AF" dark-color="#94A3B8" />
```

No `DemoLauncher`, cada demo carrega seu ícone como string:

```php
['id' => 'counter', 'title' => 'Counter', 'icon' => 'add', 'color' => '#10B981', ...],
['id' => 'spotify', 'title' => 'Spotify', 'icon' => 'music.note', ...],
```

## Atributos comuns do `<native:icon>`

| Atributo | Exemplo | Função |
|---|---|---|
| `:ios` / `:android` | `:ios="Ios::House"` | Ícone type-safe por plataforma |
| `:name` / `name` | `name="chevron_right"` | Ícone por string |
| `:size` | `:size="22"` | Tamanho em pt |
| `color` | `color="#FFFFFF"` | Cor (também via `class="text-..."`) |
| `dark-color` | `dark-color="#94A3B8"` | Cor alternativa no dark mode |
| `@press` | `@press="increment"` | Torna o ícone tocável |

## Em abas (Tab::link)

Ícones type-safe também alimentam as abas de um [[Layouts e Navegação|Layout]]:

```php title="app/NativeComponents/Layouts/TabsLayout.php"
Tab::link('Home', '/tabs', ios: Ios::House, android: Android::Home)
```

## Como descobrir o ícone certo

> [!example] Fluxo de descoberta
> 1. Abra o demo **Icons** (`/explore/icons`) no app — ele lista o catálogo.
> 2. Ou procure o `case` no enum: abra `app/Icons/Ios.php` e busque (`ChevronUp`, `House`...).
> 3. Para iOS, consulte o app **SF Symbols** da Apple; para Android, o catálogo **Material Symbols**.

## Erros comuns

> [!failure] Cuidado com
> - Editar os enums à mão → será sobrescrito ao regenerar. Atualize os JSON em `resources/icons/`.
> - Usar um `case` que não existe → erro de "constante indefinida". Confira o nome no enum.
> - Esperar que todo SF Symbol exista no Material e vice-versa → nem sempre há 1:1; por isso `:ios`/`:android` separados.

---
**Relacionado:** [[Sistema de Elementos Nativos]] · [[Layouts e Navegação]] · [[Criando um NativeComponent]]
