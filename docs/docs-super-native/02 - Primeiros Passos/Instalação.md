---
title: Instalação
aliases:
  - Setup
  - Instalar
tags:
  - primeiros-passos
  - guia
created: 2026-06-22
---

# ⚙️ Instalação

> [!abstract] Objetivo
> Deixar o ambiente pronto para compilar e rodar o app nativo a partir do código PHP.

## Pré-requisitos

> [!todo] Antes de começar
> - [ ] **PHP 8.4** (com extensões padrão do Laravel)
> - [ ] **Composer**
> - [ ] **Node.js + npm** (para o build de assets via Vite)
> - [ ] **Android Studio** com um **emulador** ou device físico conectado
> - [ ] *(opcional p/ iOS)* macOS + Xcode

## Passos

```bash
# 1. Entrar na pasta do projeto
cd super-native

# 2. Instalar dependências PHP
composer install

# 3. Preparar ambiente (.env, key, migrate, assets)
composer run setup

# 4. Instalar o runtime NativePHP
php artisan native:install
```

> [!info] O que `composer run setup` faz
> Definido em `composer.json`, ele encadeia:
> `composer install` → cria `.env` se não existir → `php artisan key:generate` → `php artisan migrate --force` → `npm install` → `npm run build`.

## Banco de dados

O projeto usa **SQLite** por padrão (arquivo local). O script `post-create-project-cmd` cria `database/database.sqlite` automaticamente e roda as migrations.

> [!tip] Se o migrate falhar
> Garanta que o arquivo existe:
> ```bash
> touch database/database.sqlite
> php artisan migrate
> ```

## Verificando a instalação

```bash
# Lista as rotas nativas registradas
php artisan route:list

# Roda a suíte de testes
php artisan test
```

> [!success] Pronto
> Com o ambiente verde, siga para [[Rodando o App]].

---
**Relacionado:** [[Rodando o App]] · [[Comandos e Scripts]] · [[Stack Tecnológica]]
