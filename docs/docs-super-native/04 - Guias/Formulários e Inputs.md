---
title: Formulários e Inputs
aliases:
  - Formulários
  - Inputs
  - Slider
  - Toggle
tags:
  - guia
  - tutorial
created: 2026-06-22
---

# 📝 Guia: Formulários e Inputs

> [!abstract] O que você vai aprender
> Como capturar entrada do usuário em telas nativas com `native:model` e seus modificadores, usando o demo **Forms** (`/explore/forms`) como referência.

> [!info] Base teórica
> Este guia é a aplicação prática de [[Reatividade#native:model — binding bidirecional|native:model]]. Leia aquele trecho antes se quiser o "porquê".

## O elemento de entrada + o estado PHP

Todo input liga-se a uma **propriedade pública** da [[NativeComponent]]:

```php title="classe da tela"
public float $slideValue = 0;
public float $slideBlur = 0;
public float $slideDebounced = 0;
```

```blade title="resources/views/native/explore/forms.blade.php"
<slider native:model.live="slideValue" :min="0" :max="100" class="w-full"/>
<text class="text-[20]">Value: {{ number_format($slideValue, 2) }}</text>
```

## Modificadores de sincronização

```blade
{{-- Live: atualiza a cada movimento do dedo --}}
<slider native:model.live="slideValue" :min="0" :max="100" class="w-full"/>

{{-- Debounce: espera 150ms parado antes de sincronizar --}}
<slider native:model.debounce.150ms="slideDebounced" :min="0" :max="100" class="w-full"/>

{{-- Blur: só sincroniza ao soltar --}}
<slider native:model.blur="slideBlur" :min="0" :max="100" class="w-full"/>
```

> [!tip] Qual escolher? (árvore de decisão)
> ```mermaid
> graph TD
>     Q{Precisa de feedback<br/>a cada instante?}
>     Q -->|Sim, ex.: prévia ao vivo| Live[".live"]
>     Q -->|Não, mas quero parcial| Deb[".debounce.150ms"]
>     Q -->|Só o valor final importa| Blur[".blur"]
> ```

## Inputs disponíveis

| Elemento | Liga a | Observação |
|---|---|---|
| `<slider>` | `float`/`int` | `:min`, `:max` |
| `<toggle>` | `bool` | `label="..."`, `disabled` |
| `<outlined-text-input>` | `string` | `label`, `placeholder`, `keyboard`, `secure`, `multiline` |
| `<filled-text-input>` | `string` | `prefix`, `suffix`, `leading-icon` |
| Checkbox/Select/Radio | vários | Ver o demo Forms |

> [!example] Toggle e text input (do projeto)
> ```blade
> <toggle native:model="notificationsOn" label="Notifications" class="w-full"/>
>
> <outlined-text-input class="w-full" label="Email" keyboard="email"
>                      leading-icon="email" native:model="email" />
> <outlined-text-input class="w-full" label="Password" secure leading-icon="lock"/>
> ```

## Validação (autenticação web)

Para os formulários **web** (registro, perfil), o projeto reaproveita regras via traits em `app/Concerns/`:

```php title="app/Concerns/PasswordValidationRules.php (uso)"
use App\Concerns\PasswordValidationRules;

class CreateNewUser
{
    use PasswordValidationRules;
    // ...regras de senha centralizadas
}
```

> [!info] Onde isso roda
> Essas validações pertencem ao fluxo [[Glossário#Fortify|Fortify]] (`app/Actions/Fortify/`), das telas web em `resources/views/pages/auth/`. As **telas nativas** de formulário (`/explore/forms`) são showcases visuais, sem submit real.

## Erros comuns

> [!failure] Cuidado com
> - Esquecer de declarar a propriedade pública → o binding não tem onde gravar.
> - Usar `.live` em campos pesados → muitos re-renders ([[Otimizando Performance|veja performance]]).
> - Confundir `native:model` (nativo) com `wire:model` (web/Livewire).

---
**Relacionado:** [[Reatividade]] · [[Sistema de Elementos Nativos]] · [[NativeComponent]] · [[fortify-development]]
