---
title: Índice — SuperNative Docs
aliases:
  - Home
  - MOC
  - Mapa de Conteúdo
  - Início
tags:
  - moc
  - índice
  - nativephp
  - laravel
  - livewire
cssclasses:
  - index-page
created: 2026-06-22
---

# 🧭 SuperNative — Documentação

> [!abstract] O que é este projeto?
> **SuperNative** (ou *NativePHP UI Kitchen Sink*) é um app de demonstração que renderiza **interface 100% nativa** (iOS/Android) a partir de **PHP + Blade**, usando [[NativePHP Mobile]] — **sem JavaScript, sem WebView**. É um catálogo vivo ("kitchen sink") de cada primitivo de UI nativo e vários clones de apps reais (Twitter, IKEA, Spotify, etc.).

> [!warning] Não é para produção
> Este é um **app de referência** para explorar o sistema de renderização *Element* do NativePHP. Use-o para aprender padrões, não como base de produto.

---

## 🚀 Por onde começar

> [!tip] Trilha recomendada
> Se é sua primeira vez, siga nesta ordem:
> 1. [[Sobre o Projeto]] — o panorama geral
> 2. [[Instalação]] → [[Rodando o App]]
> 3. [[Arquitetura]] — como tudo se conecta
> 4. [[NativeComponent]] — o coração do projeto
> 5. [[Sistema de Elementos Nativos]] — a "linguagem visual"

---

## 🗂️ Mapa da documentação

### 01 — Visão Geral
- [[Sobre o Projeto]] — propósito, escopo e filosofia
- [[Arquitetura]] — visão de alto nível e fluxo de renderização
- [[Stack Tecnológica]] — versões e papéis de cada pacote
- [[Glossário]] — termos do mundo NativePHP traduzidos

### 02 — Primeiros Passos
- [[Instalação]] — pré-requisitos e setup
- [[Rodando o App]] — emulador, device e hot-reload
- [[Estrutura de Pastas]] — onde mora cada coisa

### 03 — Conceitos Fundamentais
- [[NativeComponent]] — a classe-base de toda tela
- [[Sistema de Elementos Nativos]] — as tags `<native:*>`
- [[Layouts e Navegação]] — `StackLayout`, `TabsLayout`, chrome nativo
- [[Roteamento Nativo]] — `Route::native()` e `Route::nativeGroup()`
- [[Reatividade]] — `#[Computed]`, `#[Poll]`, `#[Lazy]`, `native:model`
- [[Concerns de Dados]] — traits que fornecem dados de demonstração

### 04 — Guias Práticos
- [[Criando um NativeComponent]] — passo a passo
- [[Criando um Layout]] — chrome customizado vs. nativo
- [[Trabalhando com Ícones]] — enums `Ios` / `Android`
- [[Formulários e Inputs]] — `native:model` e modificadores
- [[Otimizando Performance]] — `key`, memo, virtual list, benchmark

### 05 — Referência
- [[Catálogo de Componentes]] — tabela de todos os `NativeComponents`
- [[Elementos Nativos (Tags)]] — dicionário das tags
- [[Mapa de Rotas]] — todas as rotas registradas
- [[Comandos e Scripts]] — Artisan, Composer e NativePHP CLI

### 06 — Mini-Apps (Demos)
- [[Visão Geral dos Demos]] — o launcher e a galeria
- [[SyncUp — App de Mensagens]] — estudo de caso completo
- [[Clones de Apps]] — Twitter, IKEA, Spotify, YouTube...

### 99 — Templates (Obsidian)
- [[Template - NativeComponent]]
- [[Template - Guia]]
- [[Template - Referência]]
- [[Template - ADR (Decisão de Arquitetura)]]

---

## 🧩 Diagrama do ecossistema

```mermaid
graph TD
    Dev["👩‍💻 Você escreve PHP + Blade"] --> NC["NativeComponent"]
    NC --> View["Blade com tags &lt;native:*&gt;"]
    View --> Edge["NativePHP Edge<br/>(motor de renderização)"]
    Edge --> Bridge["Bridge PHP ↔ Nativo"]
    Bridge --> iOS["SwiftUI (iOS)"]
    Bridge --> Android["Jetpack/Views (Android)"]

    class NC,View internal-link;
```

> [!info] Como ler os diagramas
> Os retângulos com borda destacada são *notas internas* — clique para navegar. Os diagramas usam **Mermaid**, renderizado nativamente pelo Obsidian.

---

## 🔎 Navegação por tags

Use a busca do Obsidian para filtrar por assunto:

- `#conceito` — fundamentos
- `#guia` — tutoriais práticos
- `#referência` — tabelas e catálogos
- `#template` — modelos reutilizáveis
- `#demo` — mini-apps

---

> [!quote] Filosofia do projeto
> *"UI nativa de verdade, escrita em PHP. Um componente por vez."*
