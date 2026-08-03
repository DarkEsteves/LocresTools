---
id: gruvbox-dark-default
title: "Gruvbox Dark como tema padrão"
category: decision
status: active
tags: [themes]
created: "2026-07-01T20:41:21"
updated: "2026-07-01T20:42:24"
---

## compiled_truth

## O que foi decidido

O tema **Gruvbox Dark** é o tema padrão desde as primeiras versões. É o primeiro tema carregado, o fallback se outro tema falhar, e o referencial para todas as 50+ keys de cor (bg, fg, accent, blue, green, red, orange, cyan, etc.).

## Rationale

- Paleta quente e contrastante, confortável para longas sessões de tradução
- Ampla cobertura de cores de destaque (accent, blue, green, red, orange) que mapeiam bem aos estados da UI (modificado, novo, vazio, erro)
- Base para todos os outros temas — a estrutura de keys deriva do Gruvbox Dark

## Blast radius

O tema padrão está hardcoded em load_settings() e em Settings.ini. Alterá-lo afectaria o arranque da app para novos utilizadores.


## timeline

- time: 2026-07-01T20:41:21
  kind: decision
  summary: "Created this page: Gruvbox Dark como tema padrão"
  source: "análise do projecto"
  affects: [gruvbox-dark-default]

- time: 2026-07-01T20:42:24
  kind: decision
  summary: "Gruvbox Dark escolhido como tema padrão do LocresTools"
  source: brain update-truth
  affects: [gruvbox-dark-default]
