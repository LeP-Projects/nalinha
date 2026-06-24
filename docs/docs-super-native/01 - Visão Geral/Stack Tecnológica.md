---
title: Stack Tecnológica
aliases:
  - Stack
  - Tecnologias
  - Dependências
tags:
  - visão-geral
  - referência
created: 2026-06-22
---

# 🧰 Stack Tecnológica

> [!abstract] Visão rápida
> Backend **Laravel 13 + PHP 8.4**, camada reativa **Livewire 4**, UI nativa via **NativePHP Mobile**, estilo com **Tailwind CSS v4**, autenticação **Fortify**, testes **Pest 4**.

## Dependências de runtime (`composer.json`)

| Pacote | Versão | Papel |
|---|---|---|
| `php` | `^8.4` | Linguagem base (enums, property promotion, atributos) |
| `laravel/framework` | `^13.0` | Framework HTTP, container, roteamento |
| `livewire/livewire` | `^4.0` | Modelo mental de componentes reativos |
| `nativephp/native-ui` | `*` | Tags `<native:*>` e builders de layout — ver [[Sistema de Elementos Nativos]] |
| `nativephp/mobile` | `dev-element` | Núcleo Edge / [[NativeComponent]] / bridge nativa |
| `nativephp/mobile-device` | `^1.0` | Acesso a recursos do device |
| `nativephp/mobile-dialog` | `^1.0` | Diálogos nativos |
| `laravel/fortify` | `^1.30` | Autenticação headless (login, 2FA, registro) |
| `laravel/tinker` | `^3.0` | REPL para debug |

> [!info] Repositórios customizados
> O `composer.json` adiciona *VCS repositories* apontando para `github.com/nativephp/*` e o repositório Composer `plugins.nativephp.com`. É assim que pacotes ainda não publicados no Packagist (como `dev-element`) são resolvidos.

## Dependências de desenvolvimento

| Pacote | Papel |
|---|---|
| `pestphp/pest` `^4.4` | Framework de testes (ver [[pest-testing]]) |
| `laravel/boost` `^2.0` | MCP server + guidelines para agentes IA |
| `laravel/pint` `^1.24` | Formatador de código (PSR + estilo Laravel) |
| `laravel/pail` `^1.2` | Tail de logs em tempo real |
| `laravel/sail` `^1.41` | Ambiente Docker |
| `fakerphp/faker` | Geração de dados fake |
| `mockery/mockery` | Mocks em testes |
| `nunomaduro/collision` | Erros bonitos no terminal |

## Front-end build (`package.json`)

| Pacote | Papel |
|---|---|
| `tailwindcss` `^4.0` + `@tailwindcss/vite` | Classes utilitárias (mapeadas para estilo nativo) |
| `vite` `^7.0` | Bundler de assets |
| `laravel-vite-plugin` | Integração Vite ↔ Laravel |
| `axios` | Cliente HTTP (web) |
| `concurrently` | Roda múltiplos processos no `composer dev` |

> [!warning] Tailwind aqui é "tradutível", não CSS puro
> No contexto nativo, classes como `text-orange-600`, `rounded`, `gap-8` são **interpretadas** pelo NativePHP e convertidas em propriedades nativas (cor, raio, espaçamento). Nem toda classe web tem equivalente — ver [[Sistema de Elementos Nativos]].

## Configuração do runtime nativo

```json title="nativephp.json"
{
    "php": {
        "version": "8.4",
        "icu": false
    }
}
```

> [!note] `icu: false`
> Mantém o binário PHP embarcado mais leve, abrindo mão da extensão ICU (internacionalização avançada). Suficiente para um app de demonstração.

## Ferramentas de IA / agentes

| Arquivo | Função |
|---|---|
| `boost.json` | Habilita Boost MCP e lista [[Stack Tecnológica#Skills do Boost\|skills]] |
| `AGENTS.md` / `CLAUDE.md` | Guidelines idênticas para agentes (Junie, Claude Code) |
| `.mcp.json`, `.ai/`, `.junie/` | Configs de MCP e skills por agente |

### Skills do Boost
`fortify-development`, `laravel-best-practices`, `livewire-development`, `pest-testing`, `tailwindcss-development`.

---
**Relacionado:** [[Arquitetura]] · [[Comandos e Scripts]] · [[Instalação]]
