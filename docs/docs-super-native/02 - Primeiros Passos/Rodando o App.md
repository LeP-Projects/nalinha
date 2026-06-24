---
title: Rodando o App
aliases:
  - Run
  - Executar
  - Hot reload
tags:
  - primeiros-passos
  - guia
created: 2026-06-22
---

# ▶️ Rodando o App

> [!abstract] Objetivo
> Compilar e abrir o app nativo num emulador/device, com recarga ao salvar.

## Android (caminho principal)

```bash
php artisan native:run android -W --no-vite
```

| Flag | Significado |
|---|---|
| `android` | Plataforma alvo |
| `-W` | *Watch* — recompila/recarrega ao salvar arquivos |
| `--no-vite` | Não inicia o dev server Vite (UI nativa não depende dele em runtime) |

> [!warning] Emulador ou device primeiro
> O Android Studio precisa ter um **AVD rodando** (ou um aparelho via USB com depuração ativada) **antes** do comando. Sem device, o build não tem onde instalar.

## Não vejo minha mudança na tela

> [!tip] Checklist de recarga
> 1. O comando está rodando com `-W`?
> 2. Salvou o arquivo `.blade.php` **e** a classe `.php`?
> 3. Mudou só assets web? Rode `npm run build` ou `npm run dev`.
> 4. Mudança estrutural (rota nova, plugin)? **Pare e rode de novo** o `native:run`.

## Servidor de desenvolvimento Laravel (web/auth)

As telas web (login, settings, dashboard via [[Roteamento Nativo|rotas Fortify]]) podem ser servidas com o orquestrador:

```bash
composer run dev
```

> [!info] O que `composer run dev` sobe
> Via `concurrently`, quatro processos coloridos:
> - `server` → `php artisan serve`
> - `queue` → `php artisan queue:listen`
> - `logs` → `php artisan pail` (logs em tempo real)
> - `vite` → `npm run dev`

## Logs

```bash
php artisan pail            # stream de logs bonito
```

O comando de demonstração [[Comandos e Scripts|sync:data]] escreve em log via `logger(...)` — útil para confirmar tarefas de background.

## Fluxo recomendado dia a dia

```mermaid
graph LR
    A[Abrir emulador Android] --> B["native:run android -W --no-vite"]
    B --> C[Editar .php / .blade.php]
    C --> D[Salvar]
    D --> E[Recarga automática]
    E --> C
```

---
**Relacionado:** [[Instalação]] · [[Comandos e Scripts]] · [[Estrutura de Pastas]]
