---
title: Otimizando Performance
aliases:
  - Performance
  - Otimização
  - key
  - memo
  - Virtual List
tags:
  - guia
  - tutorial
  - performance
created: 2026-06-22
---

# 🚀 Guia: Otimizando Performance

> [!abstract] O problema central
> Como [[Reatividade#native:model — binding bidirecional|vimos]], cada mudança de estado **re-renderiza a tela inteira**. Em listas grandes isso vira gargalo. O projeto traz telas dedicadas que demonstram três técnicas: **`key`**, **memoização** e **virtualização**.

## Analogia 🧠

Re-renderizar tudo é como **reimprimir um livro inteiro** só porque você corrigiu uma vírgula. As otimizações abaixo são formas de **reimprimir só a página alterada** (`key`/memo) ou **imprimir apenas as páginas que o leitor está vendo** (virtual list).

## Telas de demonstração (no launcher)

| Tela | Rota | Demonstra |
|---|---|---|
| `Phase1KeyTest` | `/phase1-key-test` | Identidade estável de itens com `key` |
| `Phase2MemoTest` | `/phase2-memo-test` | Memoização (reuso de nós) |
| `Phase4VirtualListTest` | `/phase4-virtual-list-test` | Virtualização de listas |
| `PerfShowdown` | `/perf-showdown` | HUD ao vivo com números reais |
| `PerfDemo` | `/perf` | Cenário comparativo |
| `BenchmarkComponent` | `/benchmark` | Benchmark do framework |

## Técnica 1 — `key` (identidade estável)

Dê a cada item de lista uma chave única e estável. Assim o motor sabe **qual nó é qual** entre renders, reaproveitando os que não mudaram.

```blade title="resources/views/native/perf-showdown.blade.php"
<column class="w-full p-4 gap-2 bg-slate-800 rounded-xl" key="stats-card">
    ...
</column>

<column class="w-full gap-1" key="static-list">
    @foreach ($rows as $row)
        <column :key="$row['key']"> ... </column>
    @endforeach
</column>
```

> [!tip] Regra de ouro do `key`
> Use um identificador **do dado** (`$row['id']`), nunca o índice do loop se a lista pode reordenar/filtrar. Chave estável = reuso; chave instável = re-render desnecessário. (Mesma lógica do `wire:key` no Livewire e do `key` no React.)

## Técnica 2 — Memoização (reuso de nós)

Com memo **ligado**, só a célula que mudou (e seus ancestrais) re-emite "FULL"; o resto vira marcador "REUSE". Com memo **desligado**, tudo re-emite e a contagem de bytes dispara.

```php title="app/NativeComponents/PerfShowdown.php"
public function tap(): void
{
    $this->counter++;   // só a célula do contador muda
}

public function toggleMemo(): void
{
    $flags = nativephp_runtime_flags();
    nativephp_set_runtime_flags($flags ^ 0x02);   // liga/desliga memo
}
```

> [!example] O que observar no HUD
> No `PerfShowdown`, toque **+1**: apenas a célula do contador emite FULL; as 200 linhas estáticas permanecem REUSE. Desligue o memo e veja os bytes saltarem — prova visível do ganho.

## Técnica 3 — Virtualização de listas

Para listas enormes (milhares de itens), **materialize só a janela visível**. O `Phase4VirtualListTest` tem **10.000** itens lógicos, mas constrói só ~80 por render.

```php title="app/NativeComponents/Phase4VirtualListTest.php"
use Native\Mobile\Edge\Traits\HasVirtualListWindow;
use Nativephp\NativeUi\Elements\NativeVirtualList;

private const TOTAL_ITEMS = 10000;

public function render(): Element
{
    $from = max(0, $this->virtualWindowFrom);
    $to   = min(self::TOTAL_ITEMS - 1, $this->virtualWindowTo);

    $rows = [];
    for ($i = $from; $i <= $to; $i++) {          // só a janela!
        $rows[] = Row::make(
            Text::make("row #{$i}")->fontSize(13)->color('#CBD5E1'),
            Spacer::make()->flexGrow(1),
        )->key("row-{$i}")->fillWidth()->padding(8, 12);
    }

    $list = NativeVirtualList::make(...$rows)->fillWidth()->flexGrow(1);
    $list->applyAttributes([
        'count'            => self::TOTAL_ITEMS,   // total lógico
        'window_from'      => $from,
        'window_to'        => $to,
        'on_window_change' => 'setVirtualWindow',  // nativo avisa ao rolar
    ]);

    // ...monta header + lista
}
```

```mermaid
graph LR
    Scroll["Usuário rola"] --> Native["Nativo dispara<br/>on_window_change(from,to)"]
    Native --> PHP["PHP recalcula a janela"]
    PHP --> Slice["render() emite só [from..to]"]
    Slice --> Scroll
```

> [!success] O sinal que prova o ganho
> O campo `nodes=` (BENCH_C) permanece ~tamanho-da-janela **independente** de TOTAL_ITEMS ou da posição de rolagem. 80 nós em vez de 10.000.

> [!info] API fluente de Elements
> Note que telas de performance montam a UI **em PHP puro** (`Row::make()->key()->padding()`) em vez de Blade. É a API de baixo nível dos [[Sistema de Elementos Nativos|Elements]] — útil para listas geradas e controle fino.

## Medindo

| Ferramenta | Como |
|---|---|
| HUD ao vivo | Tela `PerfShowdown` mostra `nativephp_last_publish_stats()` |
| Flags de runtime | `nativephp_runtime_flags()` / `nativephp_set_runtime_flags()` |
| Benchmark | Tela `/benchmark` (`BenchmarkComponent`) |

## Checklist de performance

> [!todo] Antes de culpar o framework
> - [ ] Itens de lista têm `key` estável (do dado, não do índice)?
> - [ ] Inputs pesados usam `.blur`/`.debounce` em vez de `.live`?
> - [ ] Lista muito grande? Considere `NativeVirtualList`.
> - [ ] Memo está ligado (padrão)?
> - [ ] Computou no PHP o que dá, evitando trabalho repetido na view?

---
**Relacionado:** [[Reatividade]] · [[Sistema de Elementos Nativos]] · [[NativeComponent]] · [[Catálogo de Componentes]]
