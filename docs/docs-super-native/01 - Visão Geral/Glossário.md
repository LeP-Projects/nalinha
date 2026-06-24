---
title: Glossário
aliases:
  - Glossário
  - Termos
  - Dicionário
  - NativePHP Mobile
  - Edge
tags:
  - visão-geral
  - referência
created: 2026-06-22
---

# 📖 Glossário

> [!tip] Como usar
> Termos aqui aparecem como [[Glossário#NativePHP Mobile|wikilinks]] pelo resto da documentação. Sempre que cruzar um nome estranho, volte aqui.

## NativePHP Mobile
Framework que permite construir apps móveis **nativos** escrevendo PHP. Embute um runtime PHP no app e traduz componentes Blade em widgets nativos. Site: [nativephp.com](https://nativephp.com).
^nativephp-mobile

## Edge
O **motor de renderização** do NativePHP Mobile (`Native\Mobile\Edge\*`). Contém a classe-base [[NativeComponent]] e a lógica de layout. É a peça que converte sua árvore Blade em instruções nativas.

## NativeComponent
Classe-base de toda tela do app. Análoga a um componente Livewire, mas renderiza nativo. Detalhes em [[NativeComponent]].

## Element / Sistema de Elements
A "linguagem" de tags `<native:*>` (`<text>`, `<row>`, `<column>`, `<native:icon>`...) que descreve UI nativa em Blade. Ver [[Sistema de Elementos Nativos]].

## Chrome
Termo de UI para a "moldura" da tela: barra de título (top bar), barra de abas (tab bar), botão de voltar. No projeto, o chrome é definido por [[Layouts e Navegação|Layouts]].

## NativeLayout
Classe-base de um layout (`Native\Mobile\Edge\Layouts\NativeLayout`). Define `navBar()` e `tabBar()`. Exemplos: `StackLayout`, `TabsLayout`. Ver [[Layouts e Navegação]].

## Native Chrome vs. Custom Chrome
- **Custom chrome:** barra desenhada por elementos `<native:*>` (HStack manual).
- **Native chrome:** `usesNativeChrome() = true` → a barra é renderizada pelo `NavigationStack`/`TabView` do **SwiftUI**, ganhando *Liquid Glass* no iOS 26+. Ver [[Layouts e Navegação|NativeStackLayout]].

## Liquid Glass
Material translúcido introduzido no **iOS 26+** (efeito "vidro líquido"). No projeto, classes como `glass:clear:interactive` e o demo [[Clones de Apps|Glass]] exercitam isso.

## Bridge
A ponte de comunicação **PHP ↔ código nativo** (via JNI no Android / FFI). Carrega eventos do toque para o PHP e instruções de UI de volta.

## Yoga
Engine de layout *flexbox* (criada pelo Facebook) usada para posicionar elementos nativos a partir de classes utilitárias como `flex-1`, `justify-center`, `gap-4`.

## SF Symbols
Biblioteca oficial de ícones da Apple (iOS). Mapeada no enum [[Trabalhando com Ícones|App\Icons\Ios]].

## Concern
Aqui, uma **trait** em `app/NativeComponents/Concerns/` que fornece dados mock estáticos (usuários, posts, produtos) reutilizáveis entre telas. Ver [[Concerns de Dados]].

## Fortify
Pacote de autenticação *headless* do Laravel (login, registro, 2FA) sem views próprias. Ver skill [[fortify-development]].

## Kitchen Sink
Expressão em inglês ("pia da cozinha") para uma demo que mostra **tudo de uma vez**. É o apelido do projeto.

## MOC (Map of Content)
Padrão Obsidian: uma nota-índice que organiza links para outras notas. Aqui é o [[00 - Index]].

---
**Relacionado:** [[00 - Index]] · [[Arquitetura]] · [[Sobre o Projeto]]
