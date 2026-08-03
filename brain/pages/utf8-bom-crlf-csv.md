---
id: utf8-bom-crlf-csv
title: "Encoding CSV: UTF-8-sig + CRLF"
category: decision
status: active
tags: [csv, encoding]
created: "2026-07-01T20:41:20"
updated: "2026-07-01T20:42:17"
---

## compiled_truth

## O que foi decidido

Todos os ficheiros CSV no LocresTools usam **UTF-8-sig** (com BOM) e **CRLF** como line endings.

## Rationale

- UTF-8-sig garante que o Excel reconhece o encoding correctamente ao abrir o CSV
- CRLF é o standard Windows para line endings
- O formato CSV tem 3 colunas obrigatórias: key, source, target
- Separador: vírgula (configurável para tabulação no export)

## Blast radius

Todas as funções de leitura/escrita CSV (import_csv_into_locres, locres_to_csv, compare_csvs, validate_csv) assumem este encoding.


## timeline

- time: 2026-07-01T20:41:20
  kind: decision
  summary: "Created this page: Encoding CSV: UTF-8-sig + CRLF"
  source: PROJECT_KNOWLEDGE.md
  affects: [utf8-bom-crlf-csv]

- time: 2026-07-01T20:42:17
  kind: decision
  summary: "Padronização do encoding UTF-8-sig + CRLF para todos os ficheiros CSV"
  source: brain update-truth
  affects: [utf8-bom-crlf-csv]
