---
title: Criando um NativeComponent
aliases:
  - Criar tela
  - Nova tela nativa
tags:
  - guia
  - tutorial
created: 2026-06-22
---

# 🛠️ Guia: Criando um NativeComponent

> [!abstract] O que você vai fazer
> Criar uma tela nativa nova do zero — classe + view + rota — seguindo as convenções do projeto. Tempo: ~5 min.

> [!todo] Pré-requisitos
> - [ ] Entendeu [[NativeComponent]]
> - [ ] Conhece o [[Sistema de Elementos Nativos]]
> - [ ] Sabe registrar [[Roteamento Nativo|rotas]]

## Passo 1 — Criar a classe

Crie `app/NativeComponents/Saudacao.php`:

```php title="app/NativeComponents/Saudacao.php"
<?php

namespace App\NativeComponents;

use Illuminate\View\View;
use Native\Mobile\Edge\NativeComponent;

class Saudacao extends NativeComponent
{
    public string $nome = 'Mundo';

    public function navTitle(): string
    {
        return 'Saudação';
    }

    public function gritar(): void
    {
        $this->nome = mb_strtoupper($this->nome);
    }

    public function render(): View
    {
        return view('native.saudacao');
    }
}
```

> [!tip] Convenções
> - Namespace `App\NativeComponents`.
> - `navTitle()` alimenta a barra do [[Layouts e Navegação|Layout]].
> - Tipos explícitos (`string`, `View`, `void`) — exigência do [[Stack Tecnológica|estilo do projeto]].

## Passo 2 — Criar a view espelhada

Crie `resources/views/native/saudacao.blade.php` (note o **kebab-case** espelhando a classe):

```blade title="resources/views/native/saudacao.blade.php"
<column class="w-full h-full items-center justify-center gap-6 bg-theme-background">
    <text class="text-2xl font-bold text-theme-on-background">
        Olá, {{ $nome }}!
    </text>

    <native:button @press="gritar"
                   class="px-6 py-3 rounded-full bg-blue-500 text-white font-semibold">
        Gritar
    </native:button>
</column>
```

> [!info] A regra do espelho
> `Saudacao.php` ←→ `saudacao.blade.php`. Ver [[Estrutura de Pastas#A regra do espelho 🪞|a regra do espelho]].

## Passo 3 — Registrar a rota

Em `routes/web.php`, importe e registre (dentro do grupo `StackLayout` para ganhar o voltar):

```php
use App\NativeComponents\Saudacao;

Route::nativeGroup(StackLayout::class, function () {
    // ... rotas existentes
    Route::native('/saudacao', Saudacao::class)->name('saudacao');
});
```

## Passo 4 — (Opcional) Adicionar ao launcher

Para aparecer na lista inicial, adicione uma entrada em `$allDemos` no [[Visão Geral dos Demos|DemoLauncher]]:

```php
['id' => 'saudacao', 'title' => 'Saudação', 'subtitle' => 'Tela de exemplo do guia',
 'icon' => 'hand.wave', 'color' => '#22C55E', 'url' => '/saudacao'],
```

## Passo 5 — Rodar e testar

```bash
php artisan native:run android -W --no-vite
```

> [!success] Pronto!
> Abra o launcher → toque em **Saudação** → toque em **Gritar**. O nome vira maiúsculas via re-render. Você viu o ciclo [[NativeComponent#Ciclo de vida|completo]].

## Receitas comuns

> [!example] Receber parâmetro de rota
> ```php
> // rota: Route::native('/saudacao/{nome}', Saudacao::class);
> public function mount(string $nome): void
> {
>     $this->nome = $nome;
> }
> ```

> [!example] Usar dados de um Concern
> ```php
> use App\NativeComponents\Concerns\HasIkeaData;
> class MinhaTela extends NativeComponent {
>     use HasIkeaData;
>     public function mount(): void { $this->itens = self::ikeaProducts(); }
> }
> ```
> Ver [[Concerns de Dados]].

## Checklist final

> [!todo] Antes de considerar pronto
> - [ ] Classe em `app/NativeComponents/` com `navTitle()` e `render()`
> - [ ] View espelhada em kebab-case
> - [ ] Rota registrada (com layout)
> - [ ] (Opcional) entrada no launcher
> - [ ] Testado no emulador

---
**Relacionado:** [[NativeComponent]] · [[Template - NativeComponent]] · [[Criando um Layout]] · [[Roteamento Nativo]]
