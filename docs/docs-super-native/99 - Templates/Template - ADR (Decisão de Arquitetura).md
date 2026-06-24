---
title: Template - ADR (Decisão de Arquitetura)
aliases:
  - Modelo de ADR
  - ADR
tags:
  - template
  - arquitetura
created: 2026-06-22
---

# 🏛️ Template — ADR (Architecture Decision Record)

> [!info] Como usar
> Um **ADR** registra uma decisão técnica e o *porquê* dela, para o seu "eu do futuro" entender o contexto. Copie o bloco para uma pasta `Decisões/` (crie se precisar). Numere sequencialmente: `ADR-001 - ...`.

> [!example] Exemplo de decisão deste projeto
> *"Usar `NativeStackLayout` (chrome nativo) em vez de `StackLayout` (chrome custom) para o launcher, para ganhar Liquid Glass no iOS 26+ automaticamente."* — ver [[Layouts e Navegação]].

---

```markdown
---
title: {{ ADR-00X - Título da decisão }}
aliases:
  - {{ apelido }}
tags:
  - adr
  - arquitetura
status: {{ proposta | aceita | substituída | descontinuada }}
date: {{ AAAA-MM-DD }}
---

# 🏛️ {{ ADR-00X }} — {{ Título }}

> [!abstract] Status
> **{{ aceita }}** · {{ AAAA-MM-DD }} · substitui {{ [[ADR-00Y]] ou "—" }}

## Contexto

> [!question] Qual problema motivou a decisão?
> {{ Forças em jogo: requisitos, restrições, trade-offs. }}

## Decisão

> [!success] O que foi decidido
> {{ A escolha, em afirmativo: "Vamos usar X porque..." }}

## Alternativas consideradas

| Opção | Prós | Contras | Veredito |
|---|---|---|---|
| {{ A }} | {{ }} | {{ }} | ✅ escolhida |
| {{ B }} | {{ }} | {{ }} | ❌ |

## Consequências

> [!warning] Implicações
> - **Positivas:** {{ }}
> - **Negativas / custos:** {{ }}
> - **A revisitar quando:** {{ condição }}

---
**Relacionado:** [[Arquitetura]] · [[Conceito afetado]]
```

---
**Relacionado:** [[Arquitetura]] · [[Layouts e Navegação]]
