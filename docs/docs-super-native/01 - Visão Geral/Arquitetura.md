---
title: Arquitetura
aliases:
  - Visão de Arquitetura
  - Como funciona
tags:
  - visão-geral
  - conceito
  - arquitetura
created: 2026-06-22
---

# 🏛️ Arquitetura

> [!abstract] Resumo
> O SuperNative segue a espinha dorsal do **Laravel**, mas troca o "frontend web" por um **pipeline de renderização nativa**. Telas são classes [[NativeComponent]] (parecidas com componentes Livewire) cujo Blade usa tags `<native:*>` que o **NativePHP Edge** converte em widgets nativos.

## Camadas

```mermaid
graph TD
    subgraph App["Seu código (app/)"]
        Routes["routes/web.php<br/>Route::native()"]
        NC["NativeComponents/*.php"]
        Layouts["NativeComponents/Layouts/*"]
        Views["resources/views/native/*.blade.php"]
        Concerns["Concerns/* (dados mock)"]
        Icons["Icons/Ios · Android (enums)"]
    end

    subgraph Engine["NativePHP (vendor + binário)"]
        Edge["Edge / NativeComponent base"]
        Bridge["Bridge PHP ↔ Nativo (JNI / FFI)"]
    end

    subgraph OS["Sistema Operacional"]
        Swift["SwiftUI (iOS)"]
        Droid["Android Views (Jetpack)"]
    end

    Routes --> NC
    NC --> Views
    NC -.usa.-> Concerns
    NC -.usa.-> Layouts
    Views -.referencia.-> Icons
    NC --> Edge
    Views --> Edge
    Layouts --> Edge
    Edge --> Bridge
    Bridge --> Swift
    Bridge --> Droid

    class NC,Layouts,Views,Concerns,Icons,Routes internal-link;
```


## O fluxo de uma tela (passo a passo)

> [!example] Do toque ao pixel nativo
> 1. O usuário toca um item no [[Visão Geral dos Demos|launcher]] → dispara `navigate('/counter')`.
> 2. O [[Roteamento Nativo]] resolve `/counter` para a classe `Counter` ([[NativeComponent]]).
> 3. A classe roda `mount()`, expõe estado público (`$count`) e métodos (`increment()`).
> 4. `render()` devolve uma view Blade (`native.counter`).
> 5. O Blade contém tags como `<text>`, `<row>`, `<native:icon>` — **não HTML**.
> 6. O **Edge** transforma essa árvore em uma descrição de UI e a envia pela **Bridge**.
> 7. iOS monta `Text`/`HStack` (SwiftUI); Android monta as Views equivalentes.
> 8. Interações (`@press="increment"`) voltam pela Bridge, mudam o estado PHP e **re-renderizam a tela inteira** (igual ao Livewire).

## Princípios de design observados no código

> [!tip] Padrões que se repetem
> - **Uma tela = uma classe** em `app/NativeComponents/` + **uma view** em `resources/views/native/`.
> - **Chrome (barra/topo/tabs) vive em [[Layouts e Navegação|Layouts]]**, separado do conteúdo.
> - **Dados de demo vivem em [[Concerns de Dados|Concerns]]** (traits estáticas reutilizáveis).
> - **Ícones são enums type-safe** (`Ios`, `Android`) — ver [[Trabalhando com Ícones]].
> - **Reatividade declarativa** via atributos PHP (`#[Computed]`, `#[Poll]`, `#[Lazy]`).

## Comparação com Livewire

| Conceito Livewire (web) | Equivalente NativePHP (este projeto) |
|---|---|
| `Livewire\Component` | [[NativeComponent]] (`Native\Mobile\Edge\NativeComponent`) |
| `wire:click="metodo"` | `@press="metodo"` |
| `wire:model.live` | `native:model.live` |
| `wire:poll` | `#[Poll]` / `native:poll="3s"` |
| `#[Computed]` (Livewire) | `#[Computed]` (Native\Mobile\Attributes) |
| Renderiza **HTML** | Renderiza **widgets nativos** |
| Roteia com `Route::get` | Roteia com `Route::native()` |

> [!info] Mesma cabeça, alvo diferente
> Se você já conhece Livewire, 80% da mentalidade se transfere. A grande diferença é o **alvo de renderização**: em vez de DOM, são componentes nativos.

## A fronteira nativa (camada Android)

A pasta `nativephp/android/` contém o **projeto Gradle/Kotlin gerado**, incluindo um *bridge* em C (`cpp/php_bridge.c`, `PHP.c`) que embute o runtime PHP 8.4 dentro do app. Você raramente edita isso — é o "motor" empacotado pelo CLI.

> [!warning] Não comite artefatos de build
> Pastas como `nativephp/android/.gradle/` e `app/.cxx/` são geradas. Trate-as como `node_modules` do mundo Android.

---
**Relacionado:** [[Sobre o Projeto]] · [[Stack Tecnológica]] · [[Estrutura de Pastas]] · [[NativeComponent]]
