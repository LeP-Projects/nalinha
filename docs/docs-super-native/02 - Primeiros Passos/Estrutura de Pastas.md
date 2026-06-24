---
title: Estrutura de Pastas
aliases:
  - Estrutura
  - Layout do Projeto
  - Onde fica cada coisa
tags:
  - primeiros-passos
  - referência
created: 2026-06-22
---

# 🗂️ Estrutura de Pastas

> [!abstract] Mapa mental
> Tudo que importa para o app nativo vive em dois lugares espelhados: **lógica** em `app/NativeComponents/` e **visual** em `resources/views/native/`. O resto é Laravel padrão.

## Árvore comentada

```text
super-native/
├── app/
│   ├── NativeComponents/        ⭐ Telas nativas (uma classe por tela)
│   │   ├── Layouts/             Chrome: StackLayout, TabsLayout, NativeTabsLayout...
│   │   ├── Concerns/            Traits com dados mock (HasSyncUpData, HasIkeaData...)
│   │   ├── SyncUpNative/        Variante do SyncUp com chrome nativo
│   │   ├── Counter.php          Ex.: contador mínimo
│   │   ├── DemoLauncher.php     Tela raiz (launcher com busca)
│   │   └── ...                  Showcases + clones de apps
│   ├── Icons/                   Enums de ícones: Ios, Android, AndroidOutlined
│   ├── Providers/
│   │   └── NativeServiceProvider.php   ⭐ Registra plugins NativePHP habilitados
│   ├── Jobs/                    FetchUsers, SleepTest (filas/background)
│   ├── Console/Commands/        SyncDataCommand (tarefa de background)
│   ├── Actions/Fortify/         Criação/reset de usuário (auth)
│   ├── Concerns/                Regras de validação (senha, perfil)
│   ├── Livewire/Actions/        Logout
│   └── Models/User.php
│
├── resources/views/
│   ├── native/                  ⭐ Blade das telas nativas (tags <native:*>)
│   │   ├── explore/             buttons, cards, forms, icons, layout, menus...
│   │   ├── partials/            Pedaços reutilizáveis (card-header, demo-nav...)
│   │   ├── syncup/              Views do SyncUp (custom chrome)
│   │   └── syncup-native/       Views do SyncUp (native chrome)
│   ├── pages/                   Telas web (auth, settings) — Livewire/Fortify
│   ├── layouts/                 Layouts web (app, auth)
│   └── components/, flux/       Componentes Blade web
│
├── routes/
│   ├── web.php                  ⭐ Rotas nativas: Route::native() / nativeGroup()
│   ├── settings.php             Rotas web de configurações (auth)
│   └── console.php              Agendamento/comandos
│
├── nativephp/                   Projeto Android gerado + binário PHP (NÃO editar à mão)
│   ├── android/                 Gradle/Kotlin/C bridge
│   └── binaries/                Runtime PHP empacotado
│
├── database/                    Migrations, factories, seeders, sqlite
├── tests/                       Pest (Feature + Unit)
├── config/                      Configs Laravel
│
├── composer.json                Dependências PHP + scripts (setup, dev, test)
├── package.json                 Build de assets (Vite + Tailwind)
├── nativephp.json               Versão do PHP embarcado
├── boost.json                   Config do Laravel Boost (MCP + skills)
└── AGENTS.md / CLAUDE.md        Guidelines para agentes de IA
```

## A regra do espelho 🪞

> [!tip] Convenção mais importante do projeto
> Para cada tela existe um **par**:
> - `app/NativeComponents/Counter.php` ←→ `resources/views/native/counter.blade.php`
>
> A classe expõe estado/métodos; a view consome com tags nativas. Mantenha esse pareamento ao criar telas novas — ver [[Criando um NativeComponent]].

## O que você quase nunca toca

> [!warning] Áreas geradas / de plataforma
> - `nativephp/` (build Android + binário PHP)
> - `app/Icons/Ios.php` e `Android.php` → **gerados** por `php artisan native-ui:generate-icons`
> - `vendor/`, `node_modules/`

## Onde está...?

| Quero mexer em... | Vá para |
|---|---|
| Uma tela existente | `app/NativeComponents/X.php` + `resources/views/native/x.blade.php` |
| A barra/abas de navegação | `app/NativeComponents/Layouts/` ([[Layouts e Navegação]]) |
| Quais rotas existem | `routes/web.php` ([[Mapa de Rotas]]) |
| Dados de demonstração | `app/NativeComponents/Concerns/` ([[Concerns de Dados]]) |
| Ícones disponíveis | `app/Icons/` ([[Trabalhando com Ícones]]) |
| Plugins nativos ativos | `app/Providers/NativeServiceProvider.php` |

---
**Relacionado:** [[Arquitetura]] · [[NativeComponent]] · [[Catálogo de Componentes]]
