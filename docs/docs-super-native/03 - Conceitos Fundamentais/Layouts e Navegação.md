---
title: Layouts e Navegação
aliases:
  - Layouts
  - Navegação
  - StackLayout
  - TabsLayout
  - NativeStackLayout
  - Chrome
tags:
  - conceito
  - fundamento
created: 2026-06-22
---

# 🧭 Layouts e Navegação

> [!abstract] O que é
> Um **Layout** define o [[Glossário#Chrome|chrome]] da tela — barra de título, botão de voltar e barra de abas. Telas ([[NativeComponent]]) cuidam só do **conteúdo**; o layout cuida da **moldura**. Layouts estendem `Native\Mobile\Edge\Layouts\NativeLayout`.

## Analogia 🧠

O Layout é a **moldura de um quadro**: a tela é a pintura (muda em cada quadro), a moldura (barra/abas) é reaproveitada por vários quadros e dá o acabamento. Trocar de moldura não repinta o quadro.

## Os layouts do projeto

```mermaid
graph TD
    NL["NativeLayout (base do framework)"] --> SL["StackLayout"]
    NL --> TL["TabsLayout"]
    NL --> NSL["NativeStackLayout<br/>usesNativeChrome = true"]
    NL --> NTL["NativeTabsLayout"]
    NL --> SUT["SyncUpTabsLayout"]
    NL --> SUN["SyncUpNativeTabsLayout"]

    class SL,TL,NSL,NTL,SUT,SUN internal-link;
```

### StackLayout
Tela **empurrada** (detalhe) com barra de título + voltar automático. Sem abas.

```php title="app/NativeComponents/Layouts/StackLayout.php"
class StackLayout extends NativeLayout
{
    public function navBar(NativeComponent $screen): ?NavBar
    {
        return NavBar::make()
            ->title($screen->navTitle())   // título vem da própria tela
            ->back();                       // seta de voltar
    }
}
```

### TabsLayout
Três telas-raiz (Home / Browse / Profile) compartilham a **mesma barra de abas inferior**.

```php title="app/NativeComponents/Layouts/TabsLayout.php"
public function tabBar(NativeComponent $screen): ?TabBar
{
    return TabBar::make()
        ->add(Tab::link('Home',    '/tabs',         ios: Ios::House,           android: Android::Home))
        ->add(Tab::link('Browse',  '/tabs/browse',  ios: Ios::Magnifyingglass, android: Android::Search))
        ->add(Tab::link('Profile', '/tabs/profile', ios: Ios::Person,          android: Android::Person));
}
```

> [!info] `Tab::link()` aponta para rotas
> Cada aba é um link para uma rota nativa, com ícone por plataforma. A aba ativa é destacada automaticamente.

### NativeStackLayout — *native chrome*
Clone do `StackLayout` que vira a chave `usesNativeChrome() = true`. A barra passa a ser renderizada pelo **`NavigationStack` do SwiftUI**, ganhando [[Glossário#Liquid Glass|Liquid Glass]] no iOS 26+.

```php title="app/NativeComponents/Layouts/NativeStackLayout.php"
class NativeStackLayout extends NativeLayout
{
    public function usesNativeChrome(): bool
    {
        return true;   // ⭐ barra desenhada pelo SwiftUI, não por elementos
    }

    public function navBar(NativeComponent $screen): ?NavBar
    {
        // Telas podem esconder o voltar expondo showsNavBack(): false
        $showBack = ! method_exists($screen, 'showsNavBack')
            || $screen->showsNavBack();

        return NavBar::make()->back($showBack)->title($screen->navTitle());
    }
}
```

> [!tip] Custom chrome vs. Native chrome
> | | Custom (StackLayout) | Native (NativeStackLayout) |
> |---|---|---|
> | Quem desenha a barra | Elementos `<native:*>` (HStack manual) | SwiftUI `NavigationStack` |
> | Liquid Glass iOS 26+ | ❌ | ✅ automático |
> | Controle fino do visual | Total | Padrão do sistema |
> | Quando usar | Visual muito customizado | Aparência nativa "de fábrica" |

## Como uma tela ganha um layout

Há **duas formas** (ver [[Roteamento Nativo]] para detalhes):

```php
// 1) Por grupo — várias rotas compartilham o layout
Route::nativeGroup(StackLayout::class, function () {
    Route::native('/counter', Counter::class)->name('counter');
    Route::native('/glass', Glass::class)->name('glass');
});

// 2) Por rota — uma rota específica
Route::native('/item/{id}', ItemDetail::class)
    ->layout(StackLayout::class)
    ->name('item.detail');
```

> [!example] Telas sem chrome
> Telas de entrada (ex.: `SyncUpLogin`) são registradas **fora** de qualquer grupo de layout — assim entram "sem moldura", ideais para uma tela de login cheia.

## Receita: esconder o botão voltar na tela raiz

O `DemoLauncher` é a raiz: não há para onde voltar. Ele declara:

```php
public function showsNavBack(): bool
{
    return false;   // o NativeStackLayout lê isso e omite a seta
}
```

---
**Relacionado:** [[Roteamento Nativo]] · [[NativeComponent]] · [[Criando um Layout]] · [[Trabalhando com Ícones]]
