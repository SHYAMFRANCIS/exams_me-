# AGENTS.md — cn_ex

Docs-only repo. No code, build, test, lint, typecheck, CI, or package manifest. Do not add tooling or scaffolding.

## Layout (flat, at repo root)

- Study materials are large single-file Markdown directly at repo root (70–220 KB each), e.g. `shyam_cn_cat3_unit4.md` (Unit IV Routing), `UNIT_V_DATA_LINK_AND_PHYSICAL_LAYERS_STUDY_MATERIAL.md` (Unit V Data Link & Physical).
- Source PDFs live alongside: `UNIT IV CN -ROUTING[1].pdf`, `Unit V Notes.pdf`. Treat them as primary source of truth.
- Scope is wider than the README claims: also BDA, Business Analytics, Data Analysis/Visualization, Statistical Analysis materials — not just CN Units IV/V.

## README is now accurate — keep it that way

- README links use flat-root `./<file>.md` paths with URL-encoded spaces for PDFs. If you add/rename a study file, update the README coverage table and check sizes with `Get-ChildItem`.
- README coverage table is authoritative as of Sep 2026 (9 study files + 2 PDFs). Do not revert to the old `cn_ex/<file>.md` subdir paths.

## Editing study material

- Preserve the Source-First convention already in the files: verbatim values from PDFs (frame fields, flag `01111110`, frequencies), tag gaps as `[NOT FOUND IN SOURCE]`, extras as `[SUPPLEMENTARY KNOWLEDGE]` / `Additional Concept` / `Additional Explanation` (wording varies per file — match the file you edit).
- Keep diagrams exam-reproducible ASCII/Mermaid only. No decorative graphics, no external image deps.
- New units go as flat `UNIT_*_..._STUDY_MATERIAL.md` at root (follow existing names, including the double-extension wart `BDA_Unit_IV_Unit_V_Complete_15_Mark_Study_Material.md.md` — do not rename; links may depend on it).
- Keep Markdown GitHub/VS Code/Obsidian-renderable with no build step.

## What not to do

- Do not run or add formatters/linters over the .md files (would create huge diffs).
- Do not convert PDFs or extract sources unless asked — the .md files are the deliverable.

                                  ▄
  █▀▀█ █▀▀█ █▀▀█ █▀▀▄ █▀▀▀ █▀▀█ █▀▀█ █▀▀█
  █  █ █  █ █▀▀▀ █  █ █    █  █ █  █ █▀▀▀
  ▀▀▀▀ █▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀

  Session   AGENTS.md creation and update
  Continue  opencode -s ses_f3ae0edadffedDm4d2pt43Sg45
