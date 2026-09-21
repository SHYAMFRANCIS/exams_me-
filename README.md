# Exams Hub — Source-Grounded Study Materials

> One repo. Every unit. Exam-ready. Single-file, source-faithful Markdown study guides engineered for **15-mark answers, reproducible diagrams, and last-hour revision**.

[![Exam Ready](https://img.shields.io/badge/Exam-Ready-2B8A3E?style=flat-square)](#contents)
[![Source First](https://img.shields.io/badge/Source-PDF%20First-1C7ED6?style=flat-square)](#source--fidelity)
[![No Build](https://img.shields.io/badge/Format-Pure%20Markdown-lightgrey?style=flat-square)](#quick-start)
[![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)](#license)

## Contents

- [What this is](#what-this-is)
- [Study materials](#study-materials)
- [Source PDFs](#source-pdfs)
- [Quick start](#quick-start)
- [How to use for exams](#how-to-use-for-exams)
- [Source & fidelity](#source--fidelity)
- [Contributing](#contributing)
- [License](#license)

## What this is

A collection of **large, self-contained Markdown study files** (70–215 KB each) at the repo root. Each file is a complete revision system for one subject's units: full 15-mark answers, exam-reproducible ASCII/Mermaid diagrams, comparison tables, workflows, 2-mark banks, and revision checklists.

There is **no build step, no code, and no toolchain**. Every `.md` renders directly on GitHub, VS Code, and Obsidian.

## Study materials

| File | Subject & coverage | Size |
|------|--------------------|------|
| [`shyam_cn_cat3_unit4.md`](./shyam_cn_cat3_unit4.md) | **Computer Networks — Unit IV Routing.** Routing protocols, RIP, Bellman-Ford, distance vector, link-state, OSPF, BGP/path vector, multicast, DVMRP, PIM-DM/SM | ~71 KB |
| [`UNIT_V_DATA_LINK_AND_PHYSICAL_LAYERS_STUDY_MATERIAL.md`](./UNIT_V_DATA_LINK_AND_PHYSICAL_LAYERS_STUDY_MATERIAL.md) | **Computer Networks — Unit V Data Link & Physical.** Framing, error control (ARQ, GBN/SR), HDLC, PPP, MAC/ALOHA, Ethernet, CSMA/CD, VLAN, WLAN 802.11, transmission media, switching | ~111 KB |
| [`BDA_Unit_IV_Unit_V_Complete_15_Mark_Study_Material.md.md`](./BDA_Unit_IV_Unit_V_Complete_15_Mark_Study_Material.md.md) | **Big Data Analytics — Units IV & V.** Hadoop ecosystem + streaming/real-time tools | ~115 KB |
| [`Business_Analytics_Practical_Study_Material.md`](./Business_Analytics_Practical_Study_Material.md) | **Business Analytics — Practical.** MS Excel, statistics, Power BI Desktop/Service, DAX, stock-market case study; 15 experiments with aims, procedures, formulas, viva bank | ~213 KB |
| [`DEV_DATA_ANALYSIS_PRACTICAL_STUDY_MATERIAL.md`](./DEV_DATA_ANALYSIS_PRACTICAL_STUDY_MATERIAL.md) | **Data Analysis & Visualization — Practical.** Python (Pandas/NumPy), EDA, grouping, time series, Matplotlib/Folium/Plotly maps; Experiments 1–9 | ~148 KB |
| [`Statistical_Analysis_Complete_Study_Material.md`](./Statistical_Analysis_Complete_Study_Material.md) | **Statistical Analysis — Units IV & V** | ~68 KB |
| [`Unit4_Unit5_15Mark_Study_Material.md`](./Unit4_Unit5_15Mark_Study_Material.md) | **Deep Learning — Units 4 & 5.** Advanced applications | ~69 KB |
| [`Units_IV_V_Study_Material.md`](./Units_IV_V_Study_Material.md) | **Business Analytics (AD8551) — Units IV & V.** HR & supply-chain analytics; marketing and sales analytics | ~95 KB |
| [`UNIT_4_UNIT_5_COMPLETE_STUDY_MATERIAL.md`](./UNIT_4_UNIT_5_COMPLETE_STUDY_MATERIAL.md) | **Disaster Management — Units 4 & 5.** Tools & technology, early warning, relief components, GIS/IT, damage assessment, response SOPs | ~144 KB |

> Note: the double extension in `BDA_Unit_IV_Unit_V_Complete_15_Mark_Study_Material.md.md` is intentional — do not rename it; links may depend on it.

## Source PDFs

Primary sources kept alongside the guides. The `.md` files are the deliverable; the PDFs are the authority.

| File | Used by |
|------|---------|
| [`Unit V Notes.pdf`](./Unit%20V%20Notes.pdf) | CN Unit V guide (Sections 5.1–5.13.3) |
| [`UNIT IV CN -ROUTING[1].pdf`](./UNIT%20IV%20CN%20-ROUTING%5B1%5D.pdf) | CN Unit IV guide |

## Quick start

```powershell
# 1. Clone
git clone https://github.com/SHYAMFRANCIS/exams_me-.git
Set-Location exams_me-

# 2. Open the unit you need (files are at the repo root)
code UNIT_V_DATA_LINK_AND_PHYSICAL_LAYERS_STUDY_MATERIAL.md
# or: code shyam_cn_cat3_unit4.md

# 3. Export to PDF from VS Code via Markdown Preview -> Print
```

No installation, no dependencies, no build.

## How to use for exams

**For a 15-mark question (handwritten):**

1. Start with the quoted definition from the source section.
2. Draw the classification tree first — the examiner sees structure.
3. List components with exact values (flag `01111110`, address `11111111`, control `11000000`, payload `1500`).
4. Write the step-by-step working verbatim from the notes.
5. Add the vertical workflow (`INPUT → PROCESS → DECISION → OUTPUT`).
6. Draw the frame/diagram centered, labeled, titled.
7. Add the comparison table at full width.
8. Close with keywords + a two-line conclusion.

**For last-hour revision:** open the file's last-hour checklist — Top 5 questions, must-practice diagrams, comparison tables, and flag/frequency facts in ~30 minutes.

**For 2-marks:** use the 2-mark bank (expansions such as HDLC, PPP, LCP; frame fields; frequency ranges such as `3KHz–400THz`).

Each guide also ships **1-day / 3-day / last-hour** revision plans and a faculty-priority map where one was provided — follow faculty order over textbook order.

## Source & fidelity

- **Source-First rule:** terminology, frame fields, flag patterns, and frequency ranges are preserved verbatim from the source PDFs/records.
- Gaps are tagged `[NOT FOUND IN SOURCE]`; supplements are tagged `[SUPPLEMENTARY KNOWLEDGE]`, `Additional Concept`, or `Additional Explanation` (wording varies per file — match the file you edit).
- Where sources disagree with themselves, the inconsistency is kept verbatim with a `[SOURCE NOTE / POSSIBLE INCONSISTENCY]` marker rather than silently corrected.
- Diagrams are ASCII/Mermaid, black-ink reproducible. No decorative graphics, no external image dependencies.

## Contributing

Adding a new unit? Follow the pipeline used for the existing guides:

```text
SOURCE EXTRACTION -> STRUCTURE ANALYSIS -> FACULTY PRIORITY -> QUESTION RANKING
-> STUDY MATERIAL -> DIAGRAMS/WORKFLOWS -> COMPARISONS -> 2-MARK BANK -> KEYWORDS -> AUDIT -> FINAL MD
```

1. Place the source PDF next to the guides (repo root, flat layout).
2. Create `UNIT_*_..._STUDY_MATERIAL.md` at the root using the section structure of the CN Unit V guide.
3. Keep Source-First tagging, verbatim values, and a faculty priority map.
4. Keep diagrams exam-reproducible. Pull requests welcome.

See [`AGENTS.md`](./AGENTS.md) for agent-oriented repo conventions.

## License

MIT — free for academic use. Attribution appreciated.

---

<p align="center">
  <strong>Write definitions first, diagrams centered, tables full-width.</strong><br/>
  <sub>Maintained by <a href="https://github.com/SHYAMFRANCIS">SHYAMFRANCIS</a></sub>
</p>
