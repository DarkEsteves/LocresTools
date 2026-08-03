---
id: python-tkinter-stack
title: "Python + tkinter + INI como stack"
category: decision
status: active
tags: [stack, architecture]
created: "2026-07-01T20:41:18"
updated: "2026-07-01T20:42:04"
---

## compiled_truth

## O que foi decidido

Construir o LocresTools como aplicação desktop Python puro usando **tkinter** para UI, **pylocres** para parsing de .locres, e **INI** (ConfigParser) para todos os ficheiros de configuração (temas, lang, settings).

## Alternativas consideradas

- **PyQt/PySide** — rejeitado por ser dependência pesada e exigir licenciamento GPL para distribuição
- **wxPython** — rejeitado por complexidade adicional sem ganho para o caso de uso
- **JSON/YAML para config** — INI foi preferido por ser legível por humanos, editável manualmente, e suportado nativamente pelo Python sem dependências extra

## Rationale

- tkinter é stdlib — o app precisa de zero instalações extra de UI framework
- pylocres é a única biblioteca que lê/escreve .locres UE4
- INI + ConfigParser permite separar settings, temas e lang em ficheiros independentes
- O ecossistema é leve: dependências = pylocres + pypresence + Pillow
- PyInstaller para build one-file .exe com hidden imports

## Blast radius

Toda a arquitectura do projecto depende desta decisão. Migrar para outra stack (ex: electron, Qt) seria reescrever 100% da app.


## timeline

- time: 2026-07-01T20:41:18
  kind: decision
  summary: "Created this page: Python + tkinter + INI como stack"
  source: "análise do projecto"
  affects: [python-tkinter-stack]

- time: 2026-07-01T20:42:04
  kind: decision
  summary: "Escolha de Python+tkinter+INI como stack tecnológica base"
  source: brain update-truth
  affects: [python-tkinter-stack]
