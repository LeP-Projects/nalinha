---
title: Reatividade
aliases:
  - Reatividade
  - Computed
  - Poll
  - Lazy
  - native:model
tags:
  - conceito
  - fundamento
created: 2026-06-22
---

# ⚡ Reatividade

> [!abstract] O que é
> O conjunto de mecanismos que mantém a UI nativa **em sincronia com o estado PHP**, sem você escrever JavaScript. Os mesmos conceitos do Livewire, com atributos PHP: `#[Computed]`, `#[Poll]`, `#[Lazy]` e binding via `native:model`.

## Analogia 🧠

A reatividade é como um **termostato**: você define a temperatura desejada (estado), e o sistema reage sozinho — sem você abrir/fechar a janela manualmente. Mude `$count`, e a tela "se reaquece" (re-render) para refletir o novo valor.

> [!warning] Re-render é da tela inteira
> Como no Livewire, qualquer mudança de estado **remonta a tela toda**. Isso é simples, mas tem custo — daí a importância de [[Otimizando Performance|otimizações como key e memo]].

## `native:model` — binding bidirecional

Liga um campo de input a uma propriedade pública, com **modificadores** que controlam *quando* o PHP é atualizado.

```blade title="resources/views/native/explore/forms.blade.php"
{{-- Atualiza só ao soltar (blur) --}}
<slider native:model.blur="slideBlur" :min="0" :max="100" class="w-full"/>
<text>Value: {{ $slideBlur }}</text>

{{-- Atualiza com debounce de 150ms --}}
<slider native:model.debounce.150ms="slideDebounced" :min="0" :max="100" class="w-full"/>

{{-- Atualiza a cada movimento (live) --}}
<slider native:model.live="slideValue" :min="0" :max="100" class="w-full"/>
<text>Value: {{ number_format($slideValue, 2) }}</text>
```

| Modificador | Quando sincroniza | Custo |
|---|---|---|
| `.live` | A cada interação (cada tick do slider) | Alto (muitos re-renders) |
| `.debounce.150ms` | Após 150ms de inatividade | Médio |
| `.blur` | Só ao perder o foco / soltar | Baixo |

> [!tip] Escolha pelo trade-off
> Use `.live` quando o feedback imediato é a estrela (ex.: prévia que segue o dedo). Use `.blur`/`.debounce` para campos onde re-render a cada tecla é desperdício.

## `#[Computed]` — valor derivado

Propriedade calculada a partir de outras, memoizada por frame. Lida na view como `$this->metodo`.

```php title="app/NativeComponents/ReactivityDemo.php"
use Native\Mobile\Attributes\Computed;

public int $count = 0;

#[Computed]
public function doubled(): int
{
    return $this->count * 2;   // recalculado quando $count muda
}
```

> [!info] Por que usar Computed?
> Evita duplicar lógica na view e recalcular à toa. É a "fórmula da planilha": a célula derivada se atualiza sozinha quando a origem muda.

## `#[Poll]` — atualização periódica

Faz um método rodar em intervalo fixo, **sem interação** do usuário — como `wire:poll`.

```php
use Native\Mobile\Attributes\Poll;

public int $seconds = 0;

#[Poll('3s')]
public function tick(): void
{
    $this->seconds++;   // roda a cada 3s e dispara re-render
}
```

> [!warning] O menor intervalo vence
> Se houver vários pollers (no PHP e no Blade `native:poll="3s"`), **o mais rápido domina** e mascara os mais lentos. O projeto mantém todos no mesmo cadência (3s) de propósito. Mesmo comportamento do `wire:poll`.

## `#[Lazy]` — carregamento preguiçoso

Classe marcada com `#[Lazy]` pinta um **placeholder instantâneo** enquanto o `mount()` (potencialmente lento) roda em segundo plano.

```php title="app/NativeComponents/ReactivityDemo.php"
use Native\Mobile\Attributes\Lazy;

#[Lazy]
class ReactivityDemo extends NativeComponent
{
    public function mount(): void
    {
        sleep(5);   // simula carga lenta (fetch, query pesada...)
    }

    protected function placeholder(): View
    {
        return view('native.reactivity-demo-placeholder');  // skeleton
    }
}
```

```mermaid
graph LR
    Open["Tela aberta"] --> PH["placeholder() → skeleton<br/>(instantâneo)"]
    PH --> Mount["mount() roda (5s)"]
    Mount --> Real["render() → conteúdo real"]
```

> [!success] Por que importa
> Sem `#[Lazy]`, a tela ficaria **congelada 5s** antes de aparecer. Com ele, o usuário vê estrutura na hora e o conteúdo "preenche" depois — percepção de app rápido.

## Eventos: `@press`

O gesto mais comum. Liga toque → método:

```blade
<native:icon @press="increment" ... />
<native:row  @press="navigate('/counter')"> ... </native:row>
```

## Resumo — kit de reatividade

| Ferramenta | Análogo Livewire | Para quê |
|---|---|---|
| `native:model.live/.blur/.debounce` | `wire:model.*` | Binding de input |
| `#[Computed]` | `#[Computed]` | Valor derivado memoizado |
| `#[Poll('3s')]` | `wire:poll` | Atualização periódica |
| `#[Lazy]` + `placeholder()` | `#[Lazy]` | Skeleton instantâneo |
| `@press` | `wire:click` | Evento de toque |

> [!example] Tudo junto
> A tela `ReactivityDemo` combina `#[Lazy]` (skeleton), `#[Poll]` (relógio que avança sozinho) e `#[Computed]` (`doubled`) num único exemplo — vale abrir o demo **Reactivity** no launcher.

---
**Relacionado:** [[NativeComponent]] · [[Formulários e Inputs]] · [[Otimizando Performance]] · [[Sistema de Elementos Nativos]]
