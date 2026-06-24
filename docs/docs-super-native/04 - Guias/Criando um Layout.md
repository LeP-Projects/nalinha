---
title: Criando um Layout
aliases:
  - Criar layout
  - Novo chrome
tags:
  - guia
  - tutorial
created: 2026-06-22
---

# 🧩 Guia: Criando um Layout

> [!abstract] O que você vai fazer
> Criar um [[Layouts e Navegação|Layout]] próprio para padronizar o chrome (barra/abas) de um conjunto de telas.

> [!todo] Pré-requisitos
> - [ ] Leu [[Layouts e Navegação]]
> - [ ] Conhece [[Trabalhando com Ícones|ícones]] (para abas)

## Passo 1 — Decidir o tipo de chrome

```mermaid
graph TD
    Q{Que moldura<br/>você quer?}
    Q -->|Detalhe empilhado<br/>com voltar| Stack["Estender NativeLayout<br/>+ navBar()->back()"]
    Q -->|Abas inferiores| Tabs["+ tabBar()"]
    Q -->|Visual nativo do SO<br/>Liquid Glass| Native["+ usesNativeChrome() = true"]
```

## Passo 2 — Layout só com barra (stack)

```php title="app/NativeComponents/Layouts/PainelLayout.php"
<?php

namespace App\NativeComponents\Layouts;

use Native\Mobile\Edge\Layouts\Builders\NavBar;
use Native\Mobile\Edge\Layouts\NativeLayout;
use Native\Mobile\Edge\NativeComponent;

class PainelLayout extends NativeLayout
{
    public function navBar(NativeComponent $screen): ?NavBar
    {
        return NavBar::make()
            ->title($screen->navTitle())   // título vem da tela
            ->back();                        // seta de voltar
    }
}
```

## Passo 3 — Adicionar abas (opcional)

```php
use App\Icons\Android;
use App\Icons\Ios;
use Native\Mobile\Edge\Layouts\Builders\Tab;
use Native\Mobile\Edge\Layouts\Builders\TabBar;

public function tabBar(NativeComponent $screen): ?TabBar
{
    return TabBar::make()
        ->add(Tab::link('Início', '/painel',        ios: Ios::House,  android: Android::Home))
        ->add(Tab::link('Conta',  '/painel/conta',  ios: Ios::Person, android: Android::Person));
}
```

> [!info] `Tab::link()` precisa de rotas existentes
> Cada aba aponta para uma rota nativa registrada. Crie as telas/rotas antes (ver [[Criando um NativeComponent]]).

## Passo 4 — Chrome nativo (Liquid Glass)

Para que o SwiftUI desenhe a barra (e ganhe Liquid Glass no iOS 26+):

```php
public function usesNativeChrome(): bool
{
    return true;
}
```

> [!tip] Espelhe o NativeStackLayout
> O projeto já tem `NativeStackLayout` como referência exata desse padrão, incluindo o respeito a `showsNavBack()`. Copie-o como ponto de partida.

## Passo 5 — Aplicar o layout às rotas

```php
use App\NativeComponents\Layouts\PainelLayout;

Route::nativeGroup(PainelLayout::class, function () {
    Route::native('/painel',       PainelHome::class)->name('painel.home');
    Route::native('/painel/conta', PainelConta::class)->name('painel.conta');
});
```

## Padrão visto no projeto: telas pedem, layout pergunta

> [!example] Contrato implícito entre tela e layout
> O layout **consulta métodos da tela**:
> - `navBar()` chama `$screen->navTitle()`
> - `NativeStackLayout` checa `method_exists($screen, 'showsNavBack')`
>
> Ou seja, a tela "declara preferências" e o layout decide como aplicá-las. Mantenha esse contrato ao criar layouts novos.

## Checklist

> [!todo]
> - [ ] Classe em `app/NativeComponents/Layouts/`
> - [ ] `navBar()` retornando `NavBar::make()...`
> - [ ] (Opcional) `tabBar()` com `Tab::link()`
> - [ ] (Opcional) `usesNativeChrome()` para visual nativo
> - [ ] Rotas agrupadas com `nativeGroup(SeuLayout::class, ...)`

---
**Relacionado:** [[Layouts e Navegação]] · [[Roteamento Nativo]] · [[Trabalhando com Ícones]]
