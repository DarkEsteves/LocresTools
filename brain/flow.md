---
slug: flow
title: Key flows
role: key flows
updated: "2026-07-01T20:35:56"
---

# Key flows

## End-to-end path: Traduzir um ficheiro .locres

```mermaid
sequenceDiagram
  participant U as Utilizador
  participant LT as LocresTools
  participant FS as Sistema de Ficheiros
  participant GH as GitHub

  U->>LT: Abre app (locres_csv_importer.py)
  LT->>FS: load_settings() / load_lang() / load_theme()
  LT->>FS: Liga Discord RPC (opcional)
  LT->>GH: Verifica actualizações

  U->>LT: Aba Importar → Abre .locres
  LT->>FS: Lê .locres via pylocres
  LT->>LT: Mostra tabela IL.Treeview (key, source, target)

  U->>LT: Abre CSV de tradução
  LT->>FS: Lê CSV (UTF-8-sig, CRLF)
  LT->>LT: Aplica overlay (entradas novas a laranja, existentes a verde)

  U->>LT: Clica "Exportar CSV" → edita no Excel/LibreOffice
  LT->>FS: Gera CSV com key, source, target

  U->>LT: Aba Editor CSV → Abre CSV traduzido
  LT->>LT: Mostra tabela com edição inline (duplo-clique)
  U->>LT: Edita traduções, usa Ctrl+F para localizar
  U->>LT: Usa diálogo "Substituir" para changes em massa
  U->>LT: Guarda CSV

  U->>LT: Aba Importar → "Gerar LOCRES"
  LT->>LT: Aplica ordem do CSV traduzido
  LT->>FS: Gera .locres com pylocres
  LT-->>U: Ficheiro .locres pronto para usar no jogo
```

## Other important flows

### Comparar dois CSVs
Abrir aba Comparar → carregar CSV A e CSV B → clicar "Comparar" → tabela lado a lado com filtros (Todas / Só A / Só B / Diferentes) → Exportar resultado.

### Merging dois .locres
Abrir aba Merge LOCRES → carregar .locres base (A) e .locres secundário (B) → Run → resultado combinado com entradas de A + B → Guardar.

### Substituição em massa no Editor
Ctrl+H → diálogo "Substituir" → opções: maiúsculas, palavra completa, célula inteira → Substituir / Substituir Tudo.

### Personalização de tabelas
Clique direito em qualquer tabela → "Opções de Lista" → personalizar fonte, tamanho, altura de linha, largura/alinhamento/visibilidade de colunas → persistente entre sessões.
