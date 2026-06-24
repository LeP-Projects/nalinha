---
title: Comandos e Scripts
aliases:
  - Comandos
  - Scripts
  - CLI
  - Artisan
tags:
  - referência
  - catálogo
created: 2026-06-22
---

# 💻 Comandos e Scripts

> [!abstract] O que é
> Referência dos comandos do dia a dia: Composer scripts, Artisan, NativePHP CLI e o comando customizado do projeto.

## Composer scripts (`composer.json`)

| Comando | O que faz |
|---|---|
| `composer run setup` | install → `.env` → `key:generate` → `migrate` → `npm install` → `npm run build` |
| `composer run dev` | Sobe `serve` + `queue:listen` + `pail` + `vite` em paralelo (via `concurrently`) |
| `composer run lint` | `pint --parallel` (formata o código) |
| `composer run test:lint` | `pint --parallel --test` (checa sem alterar) |
| `composer run test` | `config:clear` → lint → `php artisan test` |

> [!tip] Antes de commitar
> Rode `vendor/bin/pint --dirty` para formatar só o que mudou — alinhado com as guidelines em [[laravel-best-practices]].

## NativePHP CLI

| Comando | O que faz |
|---|---|
| `php artisan native:install` | Instala/prepara o runtime nativo |
| `php artisan native:run android -W --no-vite` | Compila e roda no Android com watch ([[Rodando o App]]) |
| `php artisan native-ui:generate-icons` | Regenera os enums de [[Trabalhando com Ícones\|ícones]] a partir de `resources/icons/*.json` |

## Artisan úteis

| Comando | O que faz |
|---|---|
| `php artisan route:list` | Lista rotas ([[Mapa de Rotas]]). Filtros: `--name=`, `--path=`, `--method=` |
| `php artisan test` | Roda a suíte Pest ([[pest-testing]]) |
| `php artisan test --compact --filter=Nome` | Roda testes filtrados |
| `php artisan migrate` | Aplica migrations (SQLite) |
| `php artisan pail` | Stream de logs em tempo real |
| `php artisan config:show app.name` | Lê config por dot-notation |
| `php artisan tinker` | REPL no contexto da app |

## Comando customizado: `sync:data`

```php title="app/Console/Commands/SyncDataCommand.php"
class SyncDataCommand extends Command
{
    protected $signature = 'sync:data';
    protected $description = 'Background sync task (runs via WorkManager)';

    public function handle(): int
    {
        logger('sync:data fired at ' . now()->toDateTimeString());
        return self::SUCCESS;
    }
}
```

> [!info] Tarefa de background
> Demonstra um job agendável que rodaria via **WorkManager** (Android). O agendamento de exemplo está **comentado** em `routes/console.php`:
> ```php
> // Schedule::command('sync:data')->everyFifteenMinutes()->requiresNetwork();
> ```
> Confirme a execução com `php artisan pail` (ele loga a cada disparo).

## Jobs

| Job | Papel |
|---|---|
| `App\Jobs\FetchUsers` | Busca posts de uma API externa e despacha evento `users-fetched` |
| `App\Jobs\SleepTest` | Job de teste para a fila |

## Build de assets

| Comando | Quando |
|---|---|
| `npm run dev` | Dev server Vite (web) |
| `npm run build` | Build de produção dos assets |

> [!warning] Mudança web não aparece?
> Rode `npm run build` (ou `npm run dev` / `composer run dev`). Para mudanças **nativas**, é o `native:run -W` que recarrega.

---
**Relacionado:** [[Instalação]] · [[Rodando o App]] · [[Stack Tecnológica]]
