---
title: Mapa de Rotas
aliases:
  - Rotas
  - Lista de rotas
  - Route map
tags:
  - referência
  - catálogo
created: 2026-06-22
---

# 🗺️ Mapa de Rotas

> [!abstract] O que é
> Referência de todas as rotas nativas (`routes/web.php`) e web (`routes/settings.php`). Para os conceitos, ver [[Roteamento Nativo]].

> [!tip] Fonte da verdade
> Rode `php artisan route:list` para o estado atual. Esta tabela reflete `routes/web.php` no momento da documentação.

## Raiz & layout

| Caminho | Componente | Layout | Nome |
|---|---|---|---|
| `/` | `DemoLauncher` | `NativeStackLayout` | `demos` |
| `/tabs` | `Home` | `TabsLayout` | `home` |
| `/tabs/browse` | `Browse` | `TabsLayout` | `browse` |
| `/tabs/profile` | `Profile` | `TabsLayout` | `profile` |
| `/item/{id}` | `ItemDetail` | `StackLayout` | `item.detail` |

## Showcases (grupo `StackLayout`)

| Caminho | Componente | Nome |
|---|---|---|
| `/counter` | `Counter` | `counter` |
| `/reactivity` | `ReactivityDemo` | `reactivity.demo` |
| `/animate` | `Animate` | `animate` |
| `/mail-demo` | `MailDemo` | `mail.demo` |
| `/refreshable-demo` | `RefreshableDemo` | `refreshable.demo` |
| `/perf` | `PerfDemo` | `perf.demo` |
| `/benchmark` | `BenchmarkComponent` | `benchmark` |
| `/phase1-key-test` | `Phase1KeyTest` | `phase1.key.test` |
| `/phase2-memo-test` | `Phase2MemoTest` | `phase2.memo.test` |
| `/phase4-virtual-list-test` | `Phase4VirtualListTest` | `phase4.virtuallist.test` |
| `/perf-showdown` | `PerfShowdown` | `perf.showdown` |
| `/explore/buttons` | `ExploreButtons` | `explore.buttons` |
| `/explore/forms` | `ExploreForms` | `explore.forms` |
| `/explore/typography` | `ExploreTypography` | `explore.typography` |
| `/explore/cards` | `ExploreCards` | `explore.cards` |
| `/explore/icons` | `ExploreIcons` | `explore.icons` |
| `/explore/layout` | `ExploreLayout` | `explore.layout` |
| `/explore/sheets` | `ExploreSheets` | `explore.sheets` |
| `/explore/menus` | `ExploreMenus` | `explore.menus` |
| `/buttons-form` | `ButtonsForm` | `buttons.form` |
| `/glass` | `Glass` | `glass` |
| `/layout-test` | `TestLayout` | `layout.test` |

## Mini-apps — raízes (grupo `StackLayout`)

| Caminho | Componente | Nome |
|---|---|---|
| `/twitter` | `TwitterFeed` | `twitter.feed` |
| `/ikea` | `IkeaHome` | `ikea.home` |
| `/facebook` | `FacebookFeed` | `facebook.feed` |
| `/instagram` | `InstagramFeed` | `instagram.feed` |
| `/spotify` | `SpotifyHome` | `spotify.home` |
| `/youtube` | `YouTubeHome` | `youtube.home` |

## Mini-apps — telas internas (chrome próprio)

| App | Rotas |
|---|---|
| Twitter | `/twitter/tweet/{id}` · `/twitter/profile/{id}` · `/twitter/compose` |
| IKEA | `/ikea/product/{id}` · `/ikea/cart` · `/ikea/search` |
| Facebook | `/facebook/post/{id}` · `/facebook/profile/{id}` · `/facebook/create` |
| Instagram | `/instagram/post/{id}` · `/instagram/profile/{id}` · `/instagram/search` |
| Spotify | `/spotify/playlist/{id}` · `/spotify/artist/{id}` · `/spotify/search` |
| YouTube | `/youtube/video/{id}` · `/youtube/channel/{id}` · `/youtube/search` |

## SyncUp — ver [[SyncUp — App de Mensagens]]

| Caminho | Componente | Layout |
|---|---|---|
| `/syncup` | `SyncUpChats` | `SyncUpTabsLayout` |
| `/syncup/friends` | `SyncUpFriends` | `SyncUpTabsLayout` |
| `/syncup/profile` | `SyncUpProfile` | `SyncUpTabsLayout` |
| `/syncup/chat/{id}` | `SyncUpChat` | `StackLayout` |
| `/syncup/login` | `SyncUpLogin` | (sem chrome) |
| `/syncup-native*` | `SyncUpNative*` | `SyncUpNativeTabsLayout` |

## Native chrome

| Caminho | Componente | Layout |
|---|---|---|
| `/native-chrome` | `NativeChromeDemo` | `NativeStackLayout` |
| `/native-chrome/detail` | `NativeChromeDetail` | `NativeStackLayout` |
| `/native-tabs` | `NativeTabsHome` | `NativeTabsLayout` |
| `/native-tabs/profile` | `NativeTabsProfile` | `NativeTabsLayout` |

## Rotas web (auth/settings)

| Caminho | View | Nome | Middleware |
|---|---|---|---|
| `settings` → redirect | — | — | `auth` |
| `settings/profile` | `pages::settings.profile` | `profile.edit` | `auth` |
| `settings/password` | `pages::settings.password` | `user-password.edit` | `auth`, `verified` |
| `settings/appearance` | `pages::settings.appearance` | `appearance.edit` | `auth`, `verified` |
| `settings/two-factor` | `pages::settings.two-factor` | `two-factor.show` | `auth`, `verified` (+ `password.confirm` condicional) |

---
**Relacionado:** [[Roteamento Nativo]] · [[Catálogo de Componentes]] · [[Layouts e Navegação]]
