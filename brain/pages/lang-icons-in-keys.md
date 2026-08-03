---
id: lang-icons-in-keys
title: "Ícones embebidos nas lang keys em vez de hardcoded"
category: decision
status: active
tags: [lang, ui]
created: "2026-07-01T20:41:22"
updated: "2026-07-01T20:42:32"
---

## compiled_truth

## O que foi decidido

Todos os ícones visuais da UI estão nas **lang keys** (lang_pt.ini / lang_en.ini), nunca hardcoded no código Python. Ex: `save_btn = 💾 Guardar Como`

## Alternativas consideradas

- Ícones hardcoded no Python — rejeitado porque obriga a rebuild para mudar ícones
- PNGs por tema (ToDo #2) — ainda não implementado, mas o sistema de lang já separa ícone de texto

## Rationale

- Mudar o ícone de um botão é editar o .ini, não o .py — sem rebuild
- O formato `ícone + texto` na mesma key simplifica a extracção: _reg/_reg_lbl separam o primeiro caracter (ou emoji) como ícone e o resto como texto
- PT e EN podem ter ícones diferentes se necessário

## Blast radius

Toda a UI depende do formato das lang keys. Adicionar ícones PNG implicaria refactorizar mkbtn_c para suportar image=, mantendo o fallback para ícone Unicode.


## timeline

- time: 2026-07-01T20:41:22
  kind: decision
  summary: "Created this page: Ícones embebidos nas lang keys em vez de hardcoded"
  source: PROJECT_KNOWLEDGE.md
  affects: [lang-icons-in-keys]

- time: 2026-07-01T20:42:32
  kind: decision
  summary: "Ícones embebidos nas lang keys em vez de hardcoded no código Python"
  source: brain update-truth
  affects: [lang-icons-in-keys]
