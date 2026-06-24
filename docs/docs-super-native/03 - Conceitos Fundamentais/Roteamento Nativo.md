---
title: Roteamento Nativo
aliases:
  - Roteamento
  - Route::native
  - nativeGroup
  - Rotas
tags:
  - conceito
  - fundamento
created: 2026-06-22
---

# 🛣️ Roteamento Nativo

> [!abstract] O que é
> O NativePHP estende o roteador do Laravel com `Route::native()` e `Route::nativeGroup()`. Em vez de mapear URL → controller, você mapeia **caminho → [[NativeComponent|tela nativa]]**, opcionalmente envolvida por um [[Layouts e Navegação|Layout]]. Tudo vive em `routes/web.php`.

## Analogia 🧠

Pense nas rotas como o **mapa do metrô do app**: cada estação é uma tela, e as **linhas** (grupos de layout) compartilham o mesmo estilo de plataforma. Mudar de estação dentro da mesma linha mantém a "decoração" (chrome); pular de linha troca a moldura.

## As três formas de registrar

```php
use Illuminate\Support\Facades\Route;

// 1) Rota nativa simples (herda layout do grupo, ou nenhum)
Route::native('/counter', Counter::class)->name('counter');

// 2) Rota com layout explícito
Route::native('/item/{id}', ItemDetail::class)
    ->layout(StackLayout::class)
    ->name('item.detail');

// 3) Grupo: todas as rotas dentro herdam o layout
Route::nativeGroup(StackLayout::class, function () {
    Route::native('/glass', Glass::class)->name('glass');
    Route::native('/animate', Animate::class)->name('animate');
});
```

| Método | Para quê |
|---|---|
| `Route::native($path, $component)` | Registra uma tela nativa |
| `->name('...')` | Nome da rota (use com `route()` ou `navigate()`) |
| `->layout(Layout::class)` | Aplica chrome a **uma** rota |
| `Route::nativeGroup(Layout::class, fn)` | Aplica chrome a **várias** rotas |
| `{id}` | Parâmetro de rota (chega no `mount()` da tela) |

## Mapa real do projeto (resumido)

```mermaid
graph TD
    Root["/  →  DemoLauncher"]:::r
    Root -.NativeStackLayout.-> Root

    subgraph Tabs["TabsLayout"]
        H["/tabs → Home"]
        B["/tabs/browse → Browse"]
        P["/tabs/profile → Profile"]
    end

    subgraph Stack["StackLayout (showcases + clones)"]
        C["/counter"]
        R["/reactivity"]
        Tw["/twitter"]
        Ik["/ikea"]
        Sp["/spotify"]
    end

    subgraph NativeChrome["NativeStackLayout / NativeTabsLayout"]
        NC["/native-chrome"]
        NT["/native-tabs"]
    end

    Root --> Tabs
    Root --> Stack
    Root --> NativeChrome

    classDef r fill:#10b981,color:#fff;
```

> [!info] Padrão "root + detail"
> Telas **raiz** de cada clone (`/twitter`, `/ikea`...) ficam em um `nativeGroup(StackLayout::class)` para ganhar a seta de voltar. As telas **internas** (`/twitter/tweet/{id}`, `/ikea/product/{id}`) são registradas soltas, mantendo seu próprio chrome customizado em Blade.

## Parâmetros de rota

```php
Route::native('/twitter/tweet/{id}', TweetDetail::class)->name('twitter.tweet');
```

O `{id}` é injetado na tela. Em uma `NativeComponent`, recupere-o no `mount()`:

```php
public function mount(string $id): void
{
    $this->tweet = collect($this->tweets())->firstWhere('id', $id);
}
```

## Navegando entre telas

| Contexto | Como |
|---|---|
| Na **view** (Blade) | `@press="navigate('/counter')"` |
| Em **abas** (layout) | `Tab::link('Home', '/tabs', ...)` |
| Por **nome** (PHP) | `route('counter')` resolve `/counter` |

> [!tip] `navigate()` empilha; abas trocam
> `navigate('/x')` **empurra** uma tela na pilha (com voltar). Tocar numa aba **substitui** a raiz da pilha — sem voltar entre abas.

## Rotas web (Fortify / Settings)

Além das nativas, há rotas web tradicionais:

- `routes/settings.php` → `Route::livewire('settings/profile', 'pages::settings.profile')` (perfil, senha, 2FA), protegidas por `auth`/`verified`.
- Autenticação via [[Glossário#Fortify|Fortify]] (ver skill [[fortify-development]]).

> [!warning] Dois mundos de rota
> `Route::native()` = telas **nativas**. `Route::livewire()`/`Route::get()` = telas **web**. Não misture os dois para a mesma tela.

---
**Relacionado:** [[Layouts e Navegação]] · [[NativeComponent]] · [[Mapa de Rotas]]
