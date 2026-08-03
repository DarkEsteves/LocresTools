---
slug: stack
title: Tech stack
role: tech-stack choices
updated: "2026-07-01T20:36:09"
---

# Tech stack

## Technology choices

| domain | candidates | decision | rationale |
|---|---|---|---|
| Linguagem | Python 3.11+ | Python | tkinter stdlib, rápida prototipagem de UI desktop |
| UI Framework | tkinter, PyQt, wxPython | **tkinter** | stdlib, sem dependências externas; suficiente para o layout necessário |
| Locres parsing | pylocres (custom) | **pylocres** | Única lib que lê/escreve .locres UE4; desenvolvida pela comunidade |
| Configuração | INI, JSON, YAML | **INI** | ConfigParser nativo do Python, legível por humanos, sem dependências extra |
| Temas | INI com ConfigParser | **INI (50 keys)** | Sistema completo com 30+ temas, carregamento dinâmico |
| Lang files | INI | **INI** | Chaves aninhadas por secção, suporte a formatação com placeholders |
| Build | PyInstaller, Nuitka | **PyInstaller** | One-file exe, suporte a hidden imports, UPX compression |
| Discord RPC | pypresence | **pypresence** | Suporte Rich Presence oficial do Discord |
| Imagens | Pillow (PIL) | **Pillow** | Necessário para .ico e futuros PNGs por tema |
| Versionamento | Git | **Git** | Repositório local em Source/ |
| Distribuição | GitHub Releases | **GitHub Releases** | Auto-update integrado |

## Decision mindmap

```mermaid
graph LR
  UI[UI Framework] --> Tk[tkinter]
  Config[Config] --> INI
  Build[Build] --> PyI[PyInstaller]
  Locres[Locres Parser] --> Pyl[pylocres]
  RPC[Rich Presence] --> Pp[pypresence]
```

## Open items

- **Ícones PNG por tema** — substituir ícones Unicode por imagens reais (ToDo #2)
- **Outline buttons** — estilo ghost/outline para botões (ToDo #8)
- **Controlo de tamanho de ícones** — configuração de tamanho de fonte dos ícones (ToDo #3)
