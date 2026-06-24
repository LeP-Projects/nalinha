---
title: SyncUp — App de Mensagens
aliases:
  - SyncUp
  - Mensagens
tags:
  - demo
  - estudo-de-caso
created: 2026-06-22
---

# 💬 SyncUp — App de Mensagens

> [!abstract] O que é
> O demo mais completo do projeto: um app de mensagens com **5 telas** (login, chats, chat, amigos, perfil). Existe em **duas variantes** para comparar abordagens de chrome — um excelente estudo de caso de tudo que a documentação cobre.

## As duas variantes 🪞

| Variante | Componentes | Chrome | Layout |
|---|---|---|---|
| **Custom** | `SyncUp*` | Desenhado com elementos `<native:*>` | `SyncUpTabsLayout` |
| **Native** | `SyncUpNative*` | Renderizado pelo SwiftUI | `SyncUpNativeTabsLayout` |

> [!tip] Por que duas?
> A mesma UI com chrome **custom** vs. **nativo** mostra na prática a escolha de [[Layouts e Navegação#NativeStackLayout — native chrome|native chrome]]. Compare lado a lado no app para sentir a diferença (Liquid Glass, comportamento de scroll, safe areas).

## Mapa de telas

```mermaid
graph TD
    Login["SyncUpLogin /syncup/login<br/>(sem chrome)"] --> Chats

    subgraph Tabs["SyncUpTabsLayout (abas)"]
        Chats["SyncUpChats /syncup"]
        Friends["SyncUpFriends /syncup/friends"]
        Profile["SyncUpProfile /syncup/profile"]
    end

    Chats -->|navigate + SlideFromRight| Chat["SyncUpChat /syncup/chat/{id}<br/>StackLayout"]

    class Login,Chats,Friends,Profile,Chat internal-link;
```

## Dados: um Concern compartilhado

Todas as telas usam `use HasSyncUpData` ([[Concerns de Dados]]):

```php
$users         = self::suUsers();          // pessoas
$conversations = self::suConversations();  // lista de conversas
$messages      = self::suMessages($id);    // mensagens de um chat
```

> [!example] Decoração de dados na render()
> `SyncUpChats::render()` **junta** conversa + usuário antes de mandar à view — cada linha ganha `displayName`, `avatarUrl`, `status`:
> ```php
> foreach ($conversations as $c) {
>     $u = self::suUser($c['userId']);
>     $rows[] = $c + ['displayName' => $u['name'], 'avatarUrl' => $u['avatarUrl']];
> }
> return view('syncup.chats', ['rows' => $rows, /* ... */]);
> ```
> Padrão útil: **monte o "view model" no PHP**, deixe a Blade só apresentar.

## Layout rico: a "matriz de verificação"

O `SyncUpTabsLayout` exercita **propositalmente** quase toda a API de builders — ótimo como referência viva:

```php title="app/NativeComponents/Layouts/SyncUpTabsLayout.php"
public function navBar(NativeComponent $screen): ?NavBar
{
    return NavBar::make()
        ->title($screen->navTitle())
        ->subtitle('All caught up')
        ->back()
        ->backgroundColor('#0891b2')
        ->textColor('#FFFFFF')
        ->elevation(8)
        ->action(NavAction::make('search')
            ->icon(ios: Ios::Magnifyingglass, android: Android::Search)
            ->press('openSearch'));
}

public function tabBar(NativeComponent $screen): ?TabBar
{
    return TabBar::make()
        ->activeColor('#0891b2')
        ->labelVisibility('labeled')
        ->add(Tab::link('Chats',   '/syncup',         ios: Ios::Message, android: Android::ChatBubble)->badge('2'))
        ->add(Tab::link('Friends', '/syncup/friends', ios: Ios::Person3, android: Android::Group)->news())
        ->add(Tab::link('Profile', '/syncup/profile', ios: Ios::Person,  android: Android::Person));
}
```

| Recurso de builder | Visto aqui |
|---|---|
| Subtítulo na barra | `->subtitle('All caught up')` |
| Cores da barra | `->backgroundColor()` / `->textColor()` |
| Sombra | `->elevation(8)` |
| Ação na barra | `NavAction::make('search')->icon(...)->press('openSearch')` |
| Badge numérico na aba | `->badge('2')` |
| Indicador "novo" | `->news()` |
| Cor da aba ativa | `->activeColor()` |

## Transições de navegação

`SyncUpChats` usa transições explícitas ao abrir um chat:

```php
public function openChat(int $id): void
{
    $this->navigate("/syncup/chat/{$id}")
        ->transition(Transition::SlideFromRight);
}
```

> [!info] `Transition::*`
> O enum `Native\Mobile\Edge\Transition` oferece animações de empilhamento (`SlideFromRight`, `SlideFromBottom`...). Telas tipo "compose" costumam usar `SlideFromBottom` (efeito de modal subindo) — ver [[Clones de Apps|Twitter compose]].

## O que o SyncUp ensina (resumo)

> [!success] Lições transferíveis
> - **Separar variantes** (custom vs. native chrome) para comparar abordagens.
> - **Concern como fonte única** de dados entre telas relacionadas.
> - **Montar view model no PHP**, manter a Blade declarativa.
> - **Layouts ricos** com ações, badges, cores e transições.
> - **Telas sem chrome** (login) registradas fora de grupos.

---
**Relacionado:** [[Layouts e Navegação]] · [[Concerns de Dados]] · [[Clones de Apps]] · [[Catálogo de Componentes]]
