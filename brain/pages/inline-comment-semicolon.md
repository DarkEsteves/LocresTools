---
id: inline-comment-semicolon
title: "ConfigParser sempre com ; como prefixo de comentário inline"
category: decision
status: active
tags: [themes, config]
created: "2026-07-01T20:41:24"
updated: "2026-07-01T20:42:38"
---

## compiled_truth

## O que foi decidido

Em todas as chamadas ao ConfigParser para ler ficheiros INI de temas, usar `inline_comment_prefixes=(";",)` — o `#` **nunca** é usado como comentário inline.

## Rationale

- As cores nos ficheiros de tema podem conter `#` como parte do valor (ex: `bg = #32302f`)
- Usar `#` como comment prefix faria o parser cortar o valor de cor a meio
- `;` não aparece em valores de cor, é seguro como marcador de comentário

## Blast radius

Aplica-se a load_themes() e load_theme() — são as duas funções que criam ConfigParsers. Se um novo tema copiar um formato que use `#` para comentários, o parser falha silenciosamente.


## timeline

- time: 2026-07-01T20:41:24
  kind: decision
  summary: "Created this page: ConfigParser sempre com ; como prefixo de comentário inline"
  source: PROJECT_KNOWLEDGE.md
  affects: [inline-comment-semicolon]

- time: 2026-07-01T20:42:38
  kind: decision
  summary: "ConfigParser usa sempre ; como inline_comment_prefix — nunca #"
  source: brain update-truth
  affects: [inline-comment-semicolon]
