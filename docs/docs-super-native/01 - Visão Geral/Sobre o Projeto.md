---
title: Sobre o Projeto
aliases:
  - SuperNative
  - Kitchen Sink
  - NativePHP UI Kitchen Sink
tags:
  - visão-geral
  - conceito
created: 2026-06-22
---

# 📱 Sobre o Projeto

> [!abstract] Em uma frase
> Um app de demonstração que prova que dá para construir **interfaces 100% nativas** para iOS e Android escrevendo apenas **PHP, Blade e classes Tailwind** — graças ao [[NativePHP Mobile]].

## O problema que ele ilustra

Tradicionalmente, para entregar um app móvel você precisa de:

- **Swift/SwiftUI** (iOS) +
- **Kotlin/Jetpack** (Android), ou
- um framework híbrido (React Native, Flutter) que ainda exige JavaScript/Dart.

> [!question] E se o backend Laravel pudesse *ser* o app?
> O SuperNative responde isso: você descreve a tela em Blade com tags `<native:*>` e o NativePHP traduz para **widgets nativos reais** (SwiftUI no iOS, Views no Android). Não há WebView envolvido.

## Analogia 🧠

Pense no NativePHP como um **tradutor simultâneo em uma reunião internacional**:

- Você fala **PHP/Blade** (sua língua).
- O tradutor ([[NativePHP Mobile|o Edge]]) ouve e fala **SwiftUI/Android** na hora.
- A plateia (o sistema operacional) ouve **idioma nativo puro** — nunca percebe que veio de outra língua.

É diferente de uma WebView, que seria como **passar um folheto traduzido por baixo da porta**: funciona, mas todos sabem que não é uma conversa nativa.

## O que tem dentro

> [!example] Dois grandes blocos
> 1. **Showcases de primitivos** — telas que isolam cada recurso de UI: tipografia, botões, formulários, cards, ícones, layout, canvas, sheets, menus, animações, *pull-to-refresh*, glass (Liquid Glass do iOS 26+).
> 2. **Mini-apps (clones)** — réplicas funcionais de UIs reais para mostrar composição: **Twitter/X, IKEA, Facebook, Instagram, Spotify, YouTube** e o app de mensagens [[SyncUp — App de Mensagens|SyncUp]].

Tudo é acessível por um **launcher central** ([[Visão Geral dos Demos|DemoLauncher]]) com barra de busca nativa.

## Escopo e limites

> [!warning] Reference app, não produto
> - Os dados são **mockados** (ver [[Concerns de Dados]]).
> - O foco é **demonstrar a renderização nativa**, não regras de negócio.
> - Há código comentado e telas experimentais (perf/phase tests) — fazem parte da exploração.

## Próximos passos

- Entenda o desenho geral em [[Arquitetura]]
- Veja as versões em [[Stack Tecnológica]]
- Coloque para rodar: [[Instalação]] → [[Rodando o App]]

---
**Relacionado:** [[00 - Index|Voltar ao Índice]] · [[Glossário]] · [[NativeComponent]]
