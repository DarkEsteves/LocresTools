---
id: style-2-icon-mode
title: "Style 2 — Modo visual alternativo com ícones"
category: decision
status: active
tags: [ui, themes]
created: "2026-07-01T20:41:19"
updated: "2026-07-01T20:42:11"
---

## compiled_truth

## O que foi decidido

Oferecer dois modos visuais: **Style 1** (tabs tradicionais ttk.Notebook com texto) e **Style 2** (sidebar de botões-ícone + tabs ocultas). O Style 2 pode ainda ter sub-opção **Modo Botão Transparente** (sem fundo nos botões, hover subtil).

## Alternativas consideradas

- Apenas um modo visual — rejeitado por falta de flexibilidade
- Apenas Style 2 como modo único — rejeitado porque alguns utilizadores preferem texto nas tabs

## Rationale

- O utilizador trabalha muitas horas com a app — ter um modo compacto reduz fadiga visual
- Style 2 liberta espaço vertical (sidebar fina vs tabs largas)
- O sistema _reg/_reg_lbl/_reg_radio cobre toda a UI, garantindo tooltips automáticos

## Blast radius

Toda a UI tem de suportar toggle entre os dois modos: _rebuild(), _apply_icon_mode(), e os 30+ temas têm chaves de cor para ambos os estilos.


## timeline

- time: 2026-07-01T20:41:19
  kind: decision
  summary: "Created this page: Style 2 — Modo visual alternativo com ícones"
  source: release notes v1.7
  affects: [style-2-icon-mode]

- time: 2026-07-01T20:42:11
  kind: decision
  summary: "Introdução do Style 2 (Modo Ícone) como alternativa visual ao Style 1 tradicional"
  source: brain update-truth
  affects: [style-2-icon-mode]
