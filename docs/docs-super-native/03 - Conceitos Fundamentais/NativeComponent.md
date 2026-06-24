---
title: NativeComponent
aliases:
  - NativeComponent
  - Componente Nativo
  - Tela
tags:
  - conceito
  - fundamento
created: 2026-06-22
---

# 🧱 NativeComponent

> [!abstract] O que é
> A classe-base de **toda tela** do app. Estende `Native\Mobile\Edge\NativeComponent` e funciona como um **componente Livewire** — estado público, métodos de ação, `render()` — só que renderiza **UI nativa** em vez de HTML.

## Analogia 🧠

Um `NativeComponent` é como o **roteiro de uma peça de teatro**:

- As **propriedades públicas** (`$count`) são o cenário e os adereços — o estado visível.
- Os **métodos** (`increment()`) são as deixas que mudam a cena.
- O **`render()`** é o roteiro entregue ao diretor (o [[Glossário#Edge|Edge]]), que monta o palco nativo.
- Toda vez que uma deixa muda o estado, a cena é **remontada inteira** (re-render).

## Exemplo mínimo (real, do projeto)

```php title="app/NativeComponents/Counter.php"
<?php

namespace App\NativeComponents;

use Native\Mobile\Edge\NativeComponent;

class Counter extends NativeComponent
{
    public function navTitle(): string
    {
        return 'Counter';
    }

    public $count = 0;            // estado público (reativo)

    public function increment()   // ação chamada pela view
    {
        $this->count++;
    }

    public function decrement()
    {
        $this->count--;
    }

    public function render(): \Illuminate\View\View
    {
        return view('native.counter');   // view espelhada
    }
}
```

E a view espelhada:

```blade title="resources/views/native/counter.blade.php"
<column class="w-full h-full items-center justify-center bg-white gap-8">
    <text class="text-[120] font-bold text-orange-600">
        {{ $count * 10 }}
    </text>
    <row class="gap-8">
        <native:icon @press="decrement" :size="40"
                     class="text-white px-8 py-4 shadow rounded bg-cyan-500"
                     :android="App\Icons\Android::ArrowDropDown"
                     :ios="App\Icons\Ios::ChevronDown" />
        <native:icon @press="increment" :size="40"
                     class="text-white px-8 py-4 shadow rounded bg-blue-500"
                     :android="App\Icons\AndroidOutlined::ArrowDropUp"
                     :ios="App\Icons\Ios::ChevronUp" />
    </row>
</column>
```

> [!info] Note o pareamento
> `count` é lido na view como `{{ $count * 10 }}`. `@press="increment"` chama o método PHP. Esse é o ciclo inteiro. Ver [[Sistema de Elementos Nativos]] para as tags.

## Ciclo de vida

```mermaid
graph TD
    Route["Rota nativa resolvida"] --> Mount["mount()"]
    Mount --> Render["render() → view Blade"]
    Render --> Native["Edge monta widgets nativos"]
    Native --> Interact["Usuário interage (@press / native:model)"]
    Interact --> State["Método muda o estado público"]
    State --> Render
    Native -.volta à tela.-> Resume["onResume()"]
    Resume --> Render
```

| Hook | Quando roda | Exemplo no projeto |
|---|---|---|
| `mount()` | Uma vez, ao abrir a tela | `DemoLauncher` popula `$demos`; `ReactivityDemo` simula carga lenta com `sleep(5)` |
| `render()` | A cada (re)render | Sempre retorna `view('native.*')` |
| `onResume()` | Ao voltar para a tela (pop) | `DemoLauncher` reseta o filtro de busca |

## Métodos de "chrome" e navegação

Telas expõem métodos que os [[Layouts e Navegação|Layouts]] consultam:

| Método | Retorno | Para quê |
|---|---|---|
| `navTitle()` | `string` | Título exibido na barra |
| `showsNavBack()` | `bool` | Esconde a seta de voltar (ex.: tela raiz) |
| `navigationOptions()` | `NavBarOptions` | Configura barra nativa (busca, subtítulo, display mode) |

> [!example] Barra nativa com busca (DemoLauncher)
> ```php
> public function navigationOptions(): ?NavBarOptions
> {
>     return NavBarOptions::make()
>         ->displayMode('large')                       // título grande estilo iOS
>         ->searchBar('Find a demo...', 'findADemo')   // campo nativo → chama findADemo()
>         ->subtitle('Tap a demo to launch');
> }
> ```
> O `searchBar` liga o campo de busca **nativo** ao método `findADemo($query)` da classe.

## Navegação a partir da view

Dentro do Blade, dispare navegação com `@press="navigate('/rota')"`:

```blade
<native:row @press="navigate('{{ $demo['url'] }}')"> ... </native:row>
```

> [!tip] É como `wire:navigate`
> `navigate(...)` empurra outra tela na pilha nativa. O botão de voltar aparece automaticamente quando a rota usa um [[Layouts e Navegação#StackLayout|StackLayout]].

## Boas práticas observadas

> [!success] Padrões a seguir
> - **Nomeie estado descritivamente** (`$allDemos` vs. `$demos` no launcher: fonte imutável vs. lista exibida).
> - **Documente o "porquê"** com PHPDoc (o projeto faz isso bastante).
> - **Tipos explícitos** em parâmetros e retornos (`render(): View`).
> - **Mantenha lógica de dados em [[Concerns de Dados|Concerns]]**, não na tela.

---
**Relacionado:** [[Criando um NativeComponent]] · [[Sistema de Elementos Nativos]] · [[Reatividade]] · [[Layouts e Navegação]] · [[Template - NativeComponent]]
