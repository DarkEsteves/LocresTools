---
slug: architecture
title: System architecture
role: system architecture
updated: "2026-07-01T20:35:24"
---

# System architecture

## Overview

Aplicação desktop **Python/tkinter** single-file (`locres_csv_importer.py`) com arquitectura monolítica clássica. Toda a lógica, UI e dados residem no mesmo script (~6000+ linhas), com configuração externalizada em ficheiros INI.

```mermaid
graph TD
  A[locres_csv_importer.py] --> B[Aba Importar]
  A --> C[Aba Comparar]
  A --> D[Aba Editor CSV]
  A --> E[Aba Merge LOCRES]
  A --> F[Sistema de Temas]
  A --> G[Sistema de Lang]
  F --> H[30+ Themes .ini]
  G --> I[lang_pt.ini / lang_en.ini]
  A --> J[Settings.ini]
  A --> K[Discord RPC]
  A --> L[Auto-Update GitHub]
```

## Sequência de arranque

```python
load_settings() → load_lang() → load_theme() → RichPresence() → App(s, rpc) → mainloop()
```

## Classe principal

`class App(tk.Tk)` — contém as 4 tabs (ttk.Notebook):
- **Importar (📦)** — carregar .locres, exportar/importar CSV
- **Comparar (🔍)** — comparar dois CSVs lado a lado
- **Editor CSV (📝)** — editor principal de tradução com edição inline
- **Merge LOCRES (📋)** — fundir dois ficheiros .locres

## Funções utilitárias globais

- `load_themes()` / `load_theme(tid)` — sistema de temas via ConfigParser (50 keys de cor)
- `load_lang(code)` / `T(key, **kw)` — tradução PT/EN por ficheiros INI
- `load_settings()` / `save_settings(d)` — persistência de configurações
- `mkbtn_c()` / `mkradio_c()` — widgets temáticos coloridos
- `add_tip()` — tooltips temáticos com seguimento do rato
- `_validate_csv()` / `_validate_locres()` — validação de ficheiros antes de operações
- `import_csv_into_locres()` / `locres_to_csv()` — conversão entre formatos
- `compare_csvs(pa, pb, mode)` — comparação de dois CSVs

## Sistema de logs

Três tipos de ficheiro diário em `Data/Logs/` (erro, aviso, info) + log de sessão por arranque. Máx. 50 ficheiros por tipo, rotação automática.

## Build

PyInstaller via `build.spec` (one-file exe). Hidden imports: pylocres, pypresence, PIL. Datas incluem Lang/, Themes/, Data/banner.png, Data/LocresToolsIcon.ico.

## Constraints

- **Zero dependências externas de UI** — apenas tkinter (stdlib) + pylocres + pypresence + Pillow
- **INI como formato de configuração** — ConfigParser com `inline_comment_prefixes=(";",)` (nunca #)
- **UTF-8-sig + CRLF** — encoding de todos os ficheiros de dados
- **Windows-first** — embora Python puro, o target é Windows (testado primariamente em Windows 10)
