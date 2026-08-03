---
slug: roadmap
title: Roadmap
role: milestones
updated: "2026-07-28T07:45:00"
---

# Roadmap

## Concluído

| Versão | Data | Destaques |
|--------|------|-----------|
| v1.0 | — | Lançamento inicial |
| v1.1 | — | Info window, i18n, versão constante |
| v1.2 | — | Discord RPC, icon, banner |
| v1.3 | — | Primeira versão não-open-source; export LOCRES → CSV, Compare tab, botões temáticos |
| v1.4 | 2026-05-16 | Editor CSV com edição inline, toolbar, 14 temas, auto-update, Discord RPC |
| v1.5 | 2026-05-18 | Lang files PT/EN, Merge tab, indicadores de cor, painel de referência |
| v1.6 | 2026-05-21 | Remodelação Import tab, grid layout, temas expandidos |
| v1.7 | 2026-05-22 | Style 2 (Modo Ícone), sidebar, tooltips temáticos, crash log |
| v1.8 | 2026-05-22 | Modo Botão Transparente, sidebar com cores por aba |
| v1.9 | 2026-05-24 | Refinamentos de UI, correcções de sincronização |
| v2.0 | 2026-05-24 | Substituir, Opções de Lista, estado inteligente botões, logs de sessão, validação LOCRES/CSV |

## v2.0 — Concluído

```mermaid
gantt
  title v2.0 — Progresso
  dateFormat 2026-05-24
  axisFormat %d-%m

  section Novo
  Diálogo Substituir         :done, a1, 2026-05-24, 1d
  Opções de Lista            :done, a2, 2026-05-24, 4d
  clonarX                    :done, a3, 2026-05-25, 1d
  Validação CSV/LOCRES       :done, a4, 2026-05-24, 2d
  Log de sessão              :done, a5, 2026-05-24, 1d
  Cores tabela por tema      :done, a6, 2026-05-24, 2d
  Estado inteligente botões  :done, a7, 2026-05-25, 1d
  Ordem CSV no Importar      :done, a8, 2026-05-25, 1d

  section UI
  Janelas sem barra OS       :done, b1, 2026-05-24, 2d
  Toolbar dentro card Editor :done, b2, 2026-05-24, 1d
  Filtros Comparar           :done, b3, 2026-05-24, 1d
```

### Itens concluídos (do ToDo original)

- ✅ **#1 · Style 2** (2026-05-22) — só ícones nos botões, radiobuttons e checkboxes. Toggle nas Definições → Aparência. Sistema _reg / _reg_lbl / _reg_radio. Tooltips automáticos.
- ✅ **#4 · Tooltips** (2026-05-22) — add_tip() chamado automaticamente em _reg/_reg_lbl. Tooltip segue a ponta do rato.
- ✅ **#9 · Sistema de logs centralizado** (2026-05-24) — ficheiros diários, MAX_LOGS=20, pasta Data/Logs/, formato crash_YYYY-MM-DD_HH-MM-SS.log.
- ✅ **#10 · Validação de CSV** (2026-05-24) — verifica colunas obrigatórias (key, source, target), encoding, separador, células vazias. Bloqueia save com erros.
- ✅ **#11 · Validação de LOCRES** (2026-05-30) — try/except robusto em pylocres. Intercepção em _i_run(), _m_run(), _m_save(), load_locres_table(). Crash logs individuais.
- ✅ **#12 · Log de operações por sessão** (2026-05-30) — ficheiro separado de crashlogs. Regista LOAD/SAVE CSV/LOCRES, MERGE, COMPARE. Máx. 10 ficheiros. Pasta Data/Logs/.
- ✅ **#13 · Janela "Opções de Lista"** (v2.0) — configurar cores de linhas, cabeçalhos e colunas. Ver PROJECT_KNOWLEDGE.md secção "JANELA OPÇÕES DE LISTA" e Changelog #223.

## Próximos passos (pós-v2.0)

### UI / Experiência de Utilizador

- 🔲 **#2 · Ícones visuais por tema** (adicionado 2026-05-21)
  - Substituir ícones Unicode por imagens reais (PNG), permitindo ícones coloridos independentes do tamanho do texto.
  - Ícones definidos por tema, na pasta do tema.
  - Opção A — ficheiros individuais: `Themes/Gruvbox Dark/icons/save.png` etc.
  - Opção B — sprite sheet: `Themes/Gruvbox Dark/icons.png` (recortado por coordenadas).
  - Pillow (PIL) necessário para sprite sheet e redimensionamento.
  - Fallback para ícone Unicode se a imagem não existir no tema.
  - Tamanho recomendado: 16×16 ou 20×20 px por ícone.

- 🔲 **#3 · Controlo de tamanho dos ícones** (adicionado 2026-05-21, actualizado 2026-05-22)
  - **Variante A (PRIORITÁRIA, simples)** — ícones Unicode maiores. Tamanhos: Normal (10), Médio (14), Grande (20). Separar ícone do texto nos widgets. Configurável nas Definições → Aparência. Guardar em settings.ini (icon_size = normal | medium | large). Independente de Pillow/PNG — só tkinter.
  - **Variante B** — ícones PNG por tema (ver #2). Implementar só depois da Variante A estar estável.
  - Toggle de labels: Mostrar (ícone + texto) / Esconder (só ícone — ver #1, já implementado).

- 🔲 **#6 · Janela Procurar e Substituir** (adicionado 2026-05-22)
  - Botão na toolbar abre janela flutuante de Procurar e Substituir.
  - Entry "Procurar" + Entry "Substituir por" + Checkbox case sensitive.
  - Procura nas 3 colunas: key, source, target.
  - Substituição aplica à coluna target (ou à que tiver match).
  - Botões: Procurar Seguinte · Procurar Anterior · Substituir · Substituir Tudo · Fechar.
  - Destacar/seleccionar linha encontrada na tabela.
  - Janela toplevel não-modal. Single-instance (como Settings e Info).
  - Em Editor: substituição marca a linha como "modified".

### Tabelas / Navegação

- 🔲 **#5 · Campo numérico de linha** (adicionado 2026-05-22)
  - Em todas as abas com tabela (Import, Compare, Editor): Entry que só aceita números. Ao preencher, a tabela faz scroll e selecciona a linha N.
  - Validação com validatecommand — só dígitos. Trace na StringVar para calcular iid e chamar tree.see(iid) + tree.selection_set(iid).
  - Se número > total de linhas, ir para a última. Colocar junto à toolbar de cada aba.

### Modo Botão — Itens em desenvolvimento

- 🔲 **#7 · Sidebar de navegação à esquerda** (adicionado 2026-05-22)
  - Parte do Style 2. Modo normal → tabs ttk no topo. Style 2 → tabs ocultas + sidebar de botões-ícone à esquerda.
  - Sidebar: Frame vertical (~48px), 4 botões (📥🔍📝📦), aba activa destacada com accent.
  - ttk.Notebook em Style 2: tabs ocultas via estilo "HiddenTabs.TNotebook". Notebook continua a gerir o conteúdo.
  - Sincronização: click sidebar → nb.select(tab). TabChanged → actualizar botão activo.

- 🔲 **#8 · Outline buttons** (adicionado 2026-05-22)
  - Estilo ghost/outline: fundo transparente com borda da cor do tema. Ao hover: inverte (fundo cor, texto escuro).
  - Bloqueado por: tk.Button não suporta fundo transparente no Windows.
  - Solução: refactorizar mkbtn_c de tk.Button para Frame+Label com relief="solid", bd=1.
  - Cor do outline guardada no ficheiro de tema (key nova: outline_color).
  - Fazer em conjunto com #3 (tamanho de ícones).

### Opções de Lista — Melhorias futuras

- 🔲 Cor de selecção configurável por tabela (actualmente só via tema)
- 🔲 Reset por secção (só Linhas / só Cabeçalhos / só Colunas)
- 🔲 Pré-visualização ao vivo ao mudar valores (sem clicar Aplicar)
