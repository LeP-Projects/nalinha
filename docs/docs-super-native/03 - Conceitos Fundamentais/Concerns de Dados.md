---
title: Concerns de Dados
aliases:
  - Concerns
  - Traits de dados
  - Dados mock
tags:
  - conceito
  - fundamento
created: 2026-06-22
---

# 🗃️ Concerns de Dados

> [!abstract] O que é
> **Traits** em `app/NativeComponents/Concerns/` que fornecem **dados de demonstração estáticos** (usuários, posts, produtos, playlists). Telas que precisam dos mesmos dados apenas dão `use` na trait — sem banco, sem repetição.

## Analogia 🧠

São o **figurino e cenário emprestados de um almoxarifado de teatro**: várias peças (telas) pegam o mesmo conjunto de adereços (dados) do mesmo armário (trait), em vez de cada uma fabricar o seu.

## Por que existem

> [!info] Motivação
> O app é uma **demonstração** — não tem backend real. Em vez de migrations/seeders para Twitter, IKEA, Spotify, etc., cada domínio ganha uma trait com arrays tipados. Isso mantém as telas enxutas e os dados consistentes entre telas relacionadas (ex.: lista → detalhe).

## Inventário

| Concern | Alimenta os demos |
|---|---|
| `HasTweetData` | Twitter/X (feed, tweet, perfil, compose) |
| `HasIkeaData` | IKEA (home, produto, carrinho, busca) |
| `HasFacebookData` | Facebook (feed, post, perfil) |
| `HasInstagramData` | Instagram (feed, post, perfil, busca) |
| `HasSpotifyData` | Spotify (home, playlist, artista) |
| `HasYouTubeData` | YouTube (home, vídeo, canal) |
| `HasIHerbData` | iHerb (loja, categoria, produto, carrinho) |
| `HasSyncUpData` | [[SyncUp — App de Mensagens\|SyncUp]] (usuários, conversas, mensagens) |
| `HasListingData` | Listagens genéricas (browse/detail) |

## Exemplo real

```php title="app/NativeComponents/Concerns/HasSyncUpData.php"
trait HasSyncUpData
{
    /**
     * @return array<int, array{id:int, name:string, avatarUrl:string, status:string, statusText:string}>
     */
    public static function suUsers(): array
    {
        return [
            ['id' => 1, 'name' => 'Sarah Miller', 'avatarUrl' => 'https://i.pravatar.cc/150?u=susarah', 'status' => 'online',  'statusText' => 'Active now'],
            ['id' => 2, 'name' => 'David Chen',   'avatarUrl' => 'https://i.pravatar.cc/150?u=sudavid', 'status' => 'offline', 'statusText' => 'Last seen 1h ago'],
            // ...
        ];
    }

    public static function suConversations(): array { /* ... */ }
    public static function suMessages(int $conversationId): array { /* ... */ }
}
```

> [!tip] Reparar nos detalhes
> - **Métodos `static`** → chamáveis sem instanciar (`HasSyncUpData::suUsers()`), e fáceis de compartilhar entre telas.
> - **Array shapes no PHPDoc** (`array{id:int, name:string, ...}`) → o editor entende a forma do dado, dando autocomplete e checagem.
> - **Prefixo `su`** (`suUsers`, `suMessages`) → evita colisão de nomes ao combinar várias traits numa tela.

## Como uma tela usa

```php title="exemplo de tela do SyncUp"
namespace App\NativeComponents;

use App\NativeComponents\Concerns\HasSyncUpData;
use Native\Mobile\Edge\NativeComponent;

class SyncUpChats extends NativeComponent
{
    use HasSyncUpData;   // ⭐ ganha suUsers(), suConversations()...

    public array $conversations = [];

    public function mount(): void
    {
        $this->conversations = self::suConversations();
    }

    public function render(): \Illuminate\View\View
    {
        return view('native.syncup.chats');
    }
}
```

## Lista → detalhe (consistência)

> [!example] Por que dados compartilhados importam
> A tela de **lista** e a de **detalhe** do mesmo domínio leem da **mesma trait**. Assim, o produto que aparece no feed do IKEA é o mesmo que abre no detalhe — sem divergência. É o ganho de ter uma única fonte de verdade, ainda que mockada.

## Quando migrar para dados reais

> [!warning] Em um app de produção
> Trocaria as traits por **Models Eloquent + repositórios/queries**. A interface das telas mudaria pouco: em vez de `self::suConversations()`, algo como `Conversation::forUser($id)->get()`. Os Concerns são o "andaime" enquanto não há backend.

---
**Relacionado:** [[NativeComponent]] · [[Clones de Apps]] · [[SyncUp — App de Mensagens]] · [[Catálogo de Componentes]]
