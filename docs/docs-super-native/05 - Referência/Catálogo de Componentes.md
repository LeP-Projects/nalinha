---
title: Catálogo de Componentes
aliases:
  - Catálogo
  - Lista de telas
  - NativeComponents
tags:
  - referência
  - catálogo
created: 2026-06-22
---

# 📇 Catálogo de Componentes

> [!abstract] O que é
> Tabela de referência de **todas as telas** (`NativeComponents`) do projeto, agrupadas por finalidade. Cada uma tem uma classe em `app/NativeComponents/` e (na maioria) uma view em `resources/views/native/`.

## 🚪 Núcleo & Navegação

| Componente | Rota | Papel |
|---|---|---|
| `DemoLauncher` | `/` | Tela raiz; lista e busca todos os demos |
| `Home` / `Browse` / `Profile` | `/tabs*` | Demo de [[Layouts e Navegação#TabsLayout\|TabsLayout]] |
| `ItemDetail` | `/item/{id}` | Detalhe empilhado (StackLayout) |
| `TestLayout` | `/layout-test` | Sandbox de layout |

## 🧪 Showcases de primitivos

| Componente | Rota | Demonstra |
|---|---|---|
| `Counter` | `/counter` | Estado + `@press` mínimo |
| `ReactivityDemo` | `/reactivity` | `#[Lazy]`, `#[Poll]`, `#[Computed]` ([[Reatividade]]) |
| `Animate` | `/animate` | Animações nativas |
| `MailDemo` | `/mail-demo` | Pull-to-refresh + swipe actions |
| `RefreshableDemo` | `/refreshable-demo` | Pull-to-refresh em cards |
| `Glass` | `/glass` | [[Glossário#Liquid Glass\|Liquid Glass]] |
| `ExploreButtons` | `/explore/buttons` | Variantes de botão |
| `ExploreForms` | `/explore/forms` | Inputs ([[Formulários e Inputs]]) |
| `ExploreTypography` | `/explore/typography` | Tipografia + cores |
| `ExploreCards` | `/explore/cards` | Cards, chips, badges |
| `ExploreIcons` | `/explore/icons` | Catálogo de [[Trabalhando com Ícones\|ícones]] |
| `ExploreLayout` | `/explore/layout` | Flex, stack, canvas |
| `ExploreSheets` | `/explore/sheets` | Bottom-sheets e modais |
| `ExploreMenus` | `/explore/menus` | Dropdowns/menus |
| `ButtonsForm` | `/buttons-form` | Botões em form agrupado |

## ⚡ Performance & testes de fase

| Componente | Rota | Demonstra ([[Otimizando Performance]]) |
|---|---|---|
| `Phase1KeyTest` | `/phase1-key-test` | `key` estável |
| `Phase2MemoTest` | `/phase2-memo-test` | Memoização |
| `Phase4VirtualListTest` | `/phase4-virtual-list-test` | Virtual list (10k itens) |
| `PerfShowdown` | `/perf-showdown` | HUD ao vivo |
| `PerfDemo` | `/perf` | Comparativo |
| `BenchmarkComponent` | `/benchmark` | Benchmark do framework |

## 📱 Mini-apps (clones) — ver [[Clones de Apps]]

| App | Raiz | Telas internas |
|---|---|---|
| Twitter/X | `TwitterFeed` `/twitter` | `TweetDetail`, `TwitterProfile`, `ComposeTweet` |
| IKEA | `IkeaHome` `/ikea` | `IkeaProduct`, `IkeaCart`, `IkeaSearch` |
| Facebook | `FacebookFeed` `/facebook` | `FacebookPost`, `FacebookProfile`, `FacebookCreate` |
| Instagram | `InstagramFeed` `/instagram` | `InstagramPost`, `InstagramProfile`, `InstagramSearch` |
| Spotify | `SpotifyHome` `/spotify` | `SpotifyPlaylist`, `SpotifyArtist`, `SpotifySearch` |
| YouTube | `YouTubeHome` `/youtube` | `YouTubeVideo`, `YouTubeChannel`, `YouTubeSearch` |
| iHerb | `IHerbStore` | `IHerbCategory`, `IHerbProduct`, `IHerbCart` |

## 💬 SyncUp — ver [[SyncUp — App de Mensagens]]

| Variante | Componentes |
|---|---|
| Custom chrome | `SyncUpLogin`, `SyncUpChats`, `SyncUpChat`, `SyncUpFriends`, `SyncUpProfile` |
| Native chrome | `SyncUpNativeLogin`, `SyncUpNativeChats`, `SyncUpNativeChat`, `SyncUpNativeFriends`, `SyncUpNativeProfile` |

## 🧱 Native chrome (SwiftUI)

| Componente | Rota | Papel |
|---|---|---|
| `NativeChromeDemo` / `NativeChromeDetail` | `/native-chrome*` | NavigationStack nativo |
| `NativeTabsHome` / `NativeTabsProfile` | `/native-tabs*` | TabView nativo |

## 🧩 Layouts (chrome) — ver [[Layouts e Navegação]]

`StackLayout` · `TabsLayout` · `NativeStackLayout` · `NativeTabsLayout` · `SyncUpTabsLayout` · `SyncUpNativeTabsLayout`

## 🗃️ Concerns (dados) — ver [[Concerns de Dados]]

`HasTweetData` · `HasIkeaData` · `HasFacebookData` · `HasInstagramData` · `HasSpotifyData` · `HasYouTubeData` · `HasIHerbData` · `HasSyncUpData` · `HasListingData`

> [!note] Telas experimentais
> Alguns componentes (`DoomGame`, `SkiaShowcase`, `ComposeTweet`) dependem de plugins comentados em `NativeServiceProvider::plugins()` — só funcionam se o plugin for habilitado.

---
**Relacionado:** [[Mapa de Rotas]] · [[Elementos Nativos (Tags)]] · [[Estrutura de Pastas]]
