---
title: Visão Geral dos Demos
aliases:
  - Demos
  - Launcher
  - DemoLauncher
tags:
  - demo
  - referência
created: 2026-06-22
---

# 🎛️ Visão Geral dos Demos

> [!abstract] O que é
> Toda a experiência começa no **`DemoLauncher`** (rota `/`): uma lista pesquisável de cada demo do app. Tocar num item navega para a tela correspondente.

## O launcher por dentro

```php title="app/NativeComponents/DemoLauncher.php (essência)"
class DemoLauncher extends NativeComponent
{
    private array $allDemos = [ /* lista mestra imutável */ ];
    public array $demos = [];          // lista exibida (filtrável)

    public function mount(): void   { $this->demos = $this->allDemos; }
    public function onResume(): void{ $this->demos = $this->allDemos; }   // reseta filtro ao voltar

    public function navigationOptions(): ?NavBarOptions
    {
        return NavBarOptions::make()
            ->displayMode('large')
            ->searchBar('Find a demo...', 'findADemo')   // busca NATIVA
            ->subtitle('Tap a demo to launch');
    }

    public function findADemo($query): void { /* filtra allDemos → demos */ }
}
```

> [!tip] Padrão "fonte vs. exibição"
> `$allDemos` é a **fonte imutável**; `$demos` é a **cópia exibida**. A busca filtra a fonte para a exibição — limpar a busca restaura tudo. Evita perder dados ao filtrar. Ver [[NativeComponent]].

## Dois grandes grupos de demos

```mermaid
graph TD
    L["DemoLauncher /"] --> Prim["🧪 Showcases de primitivos"]
    L --> Apps["📱 Mini-apps (clones)"]
    Prim --> P1["Counter, Reactivity, Forms,<br/>Cards, Icons, Glass, Sheets..."]
    Apps --> A1["Twitter, IKEA, Facebook,<br/>Instagram, Spotify, YouTube"]
    Apps --> A2["SyncUp (mensagens)"]

    class P1,A1,A2 internal-link;
```

- **Showcases** isolam um recurso de UI por tela → ótimos para aprender uma técnica.
- **Mini-apps** compõem vários recursos numa UI realista → ótimos para ver o todo.

## Como navegar (recap)

| Ação | Mecanismo |
|---|---|
| Abrir um demo | `@press="navigate('{{ $demo['url'] }}')"` na view |
| Buscar | `searchBar(...)` nativo → `findADemo($query)` |
| Voltar | Seta do [[Layouts e Navegação\|NativeStackLayout]] |

## Onde aprofundar

- [[SyncUp — App de Mensagens]] — estudo de caso completo (5 telas, custom + native chrome)
- [[Clones de Apps]] — Twitter, IKEA, Spotify e cia.
- [[Catálogo de Componentes]] — tabela de todas as telas

> [!example] Sugestão de tour
> 1. **Counter** → entender estado + `@press`.
> 2. **Reactivity** → ver `#[Lazy]`/`#[Poll]`/`#[Computed]` juntos.
> 3. **Forms** → modificadores de `native:model`.
> 4. **Twitter** → composição realista.
> 5. **Perf Showdown** → custo do re-render ao vivo.

---
**Relacionado:** [[00 - Index]] · [[Catálogo de Componentes]] · [[Roteamento Nativo]]
