---
title: Clones de Apps
aliases:
  - Clones
  - Mini-apps
  - Twitter
  - IKEA
  - Spotify
tags:
  - demo
  - estudo-de-caso
created: 2026-06-22
---

# 📱 Clones de Apps

> [!abstract] O que é
> Réplicas funcionais de UIs reais que demonstram **composição** de UI nativa. Cada clone segue o mesmo molde: uma **tela raiz** (feed/home) + **telas internas** (detalhe, perfil, busca), alimentadas por um [[Concerns de Dados|Concern]].

## O molde comum 🧩

```mermaid
graph LR
    Concern["HasXData (dados mock)"] --> Root["Tela raiz (feed/home)"]
    Root -->|navigate + Transition| Detail["Detalhe / Perfil / Busca"]
    Root -.usa.-> Layout["StackLayout (chrome)"]

    class Concern,Root,Detail,Layout internal-link;
```

| App | Concern | Raiz | Internas |
|---|---|---|---|
| Twitter/X | `HasTweetData` | `TwitterFeed` `/twitter` | `TweetDetail`, `TwitterProfile`, `ComposeTweet` |
| IKEA | `HasIkeaData` | `IkeaHome` `/ikea` | `IkeaProduct`, `IkeaCart`, `IkeaSearch` |
| Facebook | `HasFacebookData` | `FacebookFeed` `/facebook` | `FacebookPost`, `FacebookProfile`, `FacebookCreate` |
| Instagram | `HasInstagramData` | `InstagramFeed` `/instagram` | `InstagramPost`, `InstagramProfile`, `InstagramSearch` |
| Spotify | `HasSpotifyData` | `SpotifyHome` `/spotify` | `SpotifyPlaylist`, `SpotifyArtist`, `SpotifySearch` |
| YouTube | `HasYouTubeData` | `YouTubeHome` `/youtube` | `YouTubeVideo`, `YouTubeChannel`, `YouTubeSearch` |
| iHerb | `HasIHerbData` | `IHerbStore` | `IHerbCategory`, `IHerbProduct`, `IHerbCart` |

## Estudo de caso: Twitter/X

```php title="app/NativeComponents/TwitterFeed.php (essência)"
class TwitterFeed extends NativeComponent
{
    use HasTweetData;

    public int $selectedTab = 0;
    /** @var array<int, bool> */
    public array $likedTweets = [];

    public function viewTweet(int $index): void
    {
        $this->navigate($this->route('twitter.tweet', $index))   // rota nomeada
            ->transition(Transition::SlideFromRight);
    }

    public function composeTweet(): void
    {
        $this->navigate($this->route('twitter.compose'))
            ->transition(Transition::SlideFromBottom);            // efeito modal
    }

    public function toggleLike(int $index): void
    {
        isset($this->likedTweets[$index])
            ? $this->unsetLike($index)
            : $this->likedTweets[$index] = true;                  // estado local de UI
    }
}
```

> [!tip] Três padrões a notar
> 1. **`$this->route('nome', $param)`** — navegação por rota nomeada ([[Roteamento Nativo]]), não string crua.
> 2. **`Transition::SlideFromBottom`** para compose — convenção de "modal sobe".
> 3. **Estado de UI local** (`$likedTweets`) — curtir não persiste, só reflete na tela. Coerente com o escopo de demo.

## Por que clones?

> [!info] Valor pedagógico
> Um botão isolado não mostra **como** elementos se combinam num feed rolável com cabeçalho fixo, avatares, abas e ações. Os clones provam que a UI nativa via PHP escala para **telas reais e densas**, não só exemplos de brinquedo.

## Diferenças de chrome entre raiz e internas

> [!example] Padrão raiz vs. interna
> - **Raízes** (`/twitter`, `/ikea`...) ficam em `Route::nativeGroup(StackLayout::class, ...)` → ganham barra + voltar padronizados ([[Mapa de Rotas]]).
> - **Internas** (`/twitter/tweet/{id}`...) são registradas **soltas**, mantendo chrome customizado em Blade quando precisam de um header específico (ex.: barra de perfil com capa).

## Reaproveitando o molde para um app novo

> [!todo] Receita
> - [ ] Criar `HasMeuAppData` em `Concerns/` ([[Concerns de Dados]])
> - [ ] Criar `MeuAppHome` (raiz) + telas internas ([[Criando um NativeComponent]])
> - [ ] Registrar raiz no grupo `StackLayout` e internas soltas ([[Roteamento Nativo]])
> - [ ] Navegar com `$this->route(...)` + `Transition::*`
> - [ ] (Opcional) Adicionar ao [[Visão Geral dos Demos|launcher]]

---
**Relacionado:** [[Concerns de Dados]] · [[SyncUp — App de Mensagens]] · [[Roteamento Nativo]] · [[Catálogo de Componentes]]
