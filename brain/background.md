---
slug: background
title: Project background
role: project background
updated: "2026-07-01T20:35:02"
---

# Project background

## Why

O LocresTools nasceu da necessidade de traduzir ficheiros `.locres` (Unreal Engine 4) do jogo **Icarus** para **Português Europeu (PT-PT)**. As ferramentas existentes eram limitadas ou inexistentes para o fluxo LOCRES → CSV → tradução → LOCRES, obrigando o utilizador a editar ficheiros binários manualmente.

## Goals

- Exportar ficheiros `.locres` para CSV editável (com as colunas key, source, target)
- Importar CSV traduzido de volta para `.locres` preservando a estrutura original
- Fornecer um editor CSV visual com suporte a pesquisa, substituição, filtros e sincronização bidirecional com ficheiro de referência
- Suportar comparação entre dois CSVs para detectar diferenças
- Suportar merge de dois ficheiros `.locres` num só
- Manter um sistema de temas visual completo (30+ temas) com lang files PT/EN
- Oferecer auto-update via GitHub Releases

## Non-goals

- **Não** é um editor de tradução genérico — é especificamente para ficheiros `.locres` da UE4
- **Não** substitui o workflow de localização do Unreal Engine — é uma ferramenta auxiliar para tradutores
- **Não** suporta outros formatos de localização (resx, xliff, po)
- **Não** é uma ferramenta colaborativa — uso local por um único tradutor

## Target user

Tradutores e modders que trabalham com jogos baseados em Unreal Engine 4, especificamente localização de texto do jogo **Icarus** para PT-PT. Utilizador técnico mas não necessariamente programador — a interface é gráfica (tkinter) com botões e tabelas.
