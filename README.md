# exams_me — Computer Networks Exam Preparation Hub

> **One repo. Every layer. Exam-ready.** Professional, source-grounded study materials for **Computer Networks — CAT-3** engineered for **15-mark answers, diagrams, workflows, and 2-mark recall.**

[![Unit IV](https://img.shields.io/badge/Unit%20IV-Routing-0B7285?style=for-the-badge)](./cn_ex/shyam_cn_cat3_unit4.md)
[![Unit V](https://img.shields.io/badge/Unit%20V-Data%20Link%20%26%20Physical-862E9C?style=for-the-badge)](./cn_ex/UNIT_V_DATA_LINK_AND_PHYSICAL_LAYERS_STUDY_MATERIAL.md)
[![Exam Ready](https://img.shields.io/badge/Exam-Ready-2B8A3E?style=flat-square)](#)
[![Source Grounded](https://img.shields.io/badge/Source-PDF%20First-1C7ED6?style=flat-square)](#)
[![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)](#license)

---

## 📌 Overview

This repository is a **curated exam preparation system** for **Computer Networks (CN)**, built directly from official class notes/PDFs — not generic summaries.

Each unit is transformed into a **single-file, high-accuracy Markdown system** you can revise without returning to the PDF: full 15-mark answers, reproducible diagrams, comparison tables, 2-mark banks, and last-hour checklists.

**Current coverage:**

| Unit | File | Focus | Size |
|------|------|-------|------|
| **Unit IV — Routing** | [`cn_ex/shyam_cn_cat3_unit4.md`](./cn_ex/shyam_cn_cat3_unit4.md) | Routing Protocols, RIP, Bellman-Ford, Distance Vector, Link-State, OSPF, BGP/Path Vector, Multicast, DVMRP, PIM-DM/SM | 72.5 KB |
| **Unit V — Data Link & Physical Layers** | [`cn_ex/UNIT_V_DATA_LINK_AND_PHYSICAL_LAYERS_STUDY_MATERIAL.md`](./cn_ex/UNIT_V_DATA_LINK_AND_PHYSICAL_LAYERS_STUDY_MATERIAL.md) | Framing, Error Control (ARQ), HDLC, PPP, MAC/ALOHA, Ethernet, CSMA/CD, VLAN, WLAN 802.11, Transmission Media, Switching | 113 KB |

> Both files follow a strict **Source-First** rule: terminology, frame fields, flag patterns, and frequency ranges are preserved verbatim from the PDF. Missing content is tagged `[NOT FOUND IN SOURCE]`, supplements as `[SUPPLEMENTARY KNOWLEDGE]`.

---

## 🎯 Who This Is For

- **B.E / B.Tech CSE/IT** students preparing for **CAT-3 / End-Sem** CN exams
- Anyone who needs **handwritten-exam reproducible** material — ASCII/Mermaid diagrams, vertical workflows, tabular comparisons
- Faculty & peers looking for a **single-file revision system** per unit

---

## ✨ What Makes This Different

- **15-Mark Answer Engine** — Every high-priority topic is a complete answer: Definition → Introduction → Need → Classification → Components → Working → Algorithm → Diagram → Advantages/Disadvantages → Comparison → Keywords → Conclusion
- **Diagram-Rich, Exam-Reproducible** — 25+ ASCII frameworks (Flag `01111110`, HDLC/PPP frames, GBN vs SR windows, ALOHA collisions, VLAN/WLAN topologies) designed for paper
- **Workflow-Rich** — 14+ vertical `INPUT ↓ PROCESS ↓ DECISION ↓ OUTPUT` flows (Bit Stuffing, ARQ, ALOHA, PPP LCP, Switching)
- **Comparison-Rich** — 14 consolidated tables (Go-Back-N vs Selective Repeat, Pure vs Slotted, UTP vs STP, Circuit vs Message vs Packet, Datagram vs Virtual Circuit)
- **2-Mark Bank** — 60 short Q&A (expansions, frame fields, frequency ranges `3KHz–400THz`) prioritized for WAN technologies
- **Revision System** — Faculty-weighted **Top 10** (MUST STUDY / VERY HIGH), **Top 5** emergency list, **1-Day / 3-Day / Last-Hour** plans, and a final audit checklist
- **Source Traceability** — Every major claim tagged `Source: Section 5.x`; diagrams flagged as `PDF diagram — Page X` where applicable

---

## 📂 Repository Structure

```
D:\code / exams_me-.git (root)
├── README.md                # ← you are here
└── cn_ex/
    ├── shyam_cn_cat3_unit4.md                           # Unit IV — Routing (complete)
    ├── UNIT_V_DATA_LINK_AND_PHYSICAL_LAYERS_STUDY_MATERIAL.md  # Unit V — Data Link & Physical (complete)
    ├── Unit V Notes.pdf                                 # source (Unit V)
    └── UNIT IV CN -ROUTING[1].pdf                       # source (Unit IV)
```

> Add new units as `cn_ex/unit_vi_*.md` with the same structure — the README scales automatically.

---

## 🚀 Quick Start (60 seconds)

```powershell
# 1. Clone
git clone https://github.com/SHYAMFRANCIS/exams_me-.git
Set-Location exams_me-

# 2. Open the unit you need
code cn_ex/UNIT_V_DATA_LINK_AND_PHYSICAL_LAYERS_STUDY_MATERIAL.md
# or: code cn_ex/shyam_cn_cat3_unit4.md

# 3. Print / Export to PDF from VS Code (Markdown Preview → Print)
```

**No build step.** Pure Markdown — renders perfectly on GitHub, VS Code, Obsidian, and Notion.

---

## 📖 How to Use for Exams

### For a 15-Mark Question (Handwritten)
1. Start with the **quoted definition** (Source 5.x)
2. Draw the **classification tree** first (top of answer — examiner sees structure)
3. List **components** with sizes/patterns (Flag `01111110`, Address `11111111`, etc.)
4. Write **step-by-step working** verbatim from notes
5. Add the **vertical workflow**
6. Draw the **frame/diagram** centered, labeled, titled
7. Add the **comparison table** (full width)
8. End with **keywords** + 2-line **conclusion**

Detailed strategy → `UNIT_V...md` **Section 28: How to Write a 15-Mark Answer**

### For Last-Hour Revision
Open **Section 27: Last-Hour Checklist** — tick Top 5 questions, 12 Must-Practice diagrams, 6 comparison tables, and flag/frequency facts in 30 minutes.

### For 2-Marks
Memorize **Section 24: 2-Mark Bank (60 Q&A)** — covers expansions (HDLC, PPP, LCP, LAPB/F/D, FHSS, DSSS, CSMA/CD), payload `1500`, control `11000000`, ranges, and WAN terms.

---

## 🗓️ Revision Plans Included

| Plan | When to Use | What You Get |
|------|-------------|--------------|
| **1-Day** (10 hrs) | Day before exam | Hour-by-hour sprint: Error Control → HDLC → PPP → ALOHA → Ethernet → VLAN/WLAN → Media → Switching → 60 Q + diagrams |
| **3-Day** | Weekend prep | Day 1: Data Link Core, Day 2: Protocols & Access, Day 3: Physical + Mock 15M (timed) |
| **Last-Hour** | At the hall | Single-page tick list: Top 5 Q, diagrams, tables, definitions, 2-mark facts |

---

## 🖼️ Diagrams at a Glance

| Must Practice | Topic | Key Labels |
|---------------|-------|------------|
| HDLC Frame | Data Link Protocols | Flag `01111110`, Address 1-many B, Control 1-2 B, FCS 2/4 B CRC |
| PPP Frame | Data Link Protocols | Flag, Address `11111111`, Control `11000000`, Protocol, Payload `1500`, FCS |
| Bit Stuffing | Framing | `01111110` → `011111010` after 5×`1` |
| Go-Back-N vs Selective Repeat | Error Control | Window, NACK, retransmit all vs only missing |
| Pure vs Slotted ALOHA | MAC | 4 stations, slots `|`, collision half |
| Transmission Media Tree | Physical | Guided 5 vs Unguided 3 + frequency ranges |
| Switching Classification | Physical | Circuit 3 phases, Message store-forward, Datagram vs Virtual Circuit |

All diagrams are **ASCII/Mermaid, black-ink reproducible** — no decorative graphics.

---

## 🔍 Faculty Priority Map (Unit V)

| Faculty Rank | Topic | Label | Weight |
|--------------|-------|-------|--------|
| 1 | Error Control (GBN/SR) | MUST STUDY | 35% |
| 3 | HDLC | MUST STUDY | 35% |
| 8 | Transmission Media | MUST STUDY | 35% |
| 9 | Switching | MUST STUDY | 35% |
| 4 | ALOHA | VERY HIGH | 15% |
| 5 | Ethernet | VERY HIGH | 15% |
| 6 | VLAN | VERY HIGH | 10% |
| 7 | WLAN | VERY HIGH | 10% |
| 10 | WAN Tech | 2-MARK ONLY | — |

> Priorities override textbook order — this repo follows faculty order.

---

## 🛠️ Contributing

New unit? Follow the internal pipeline used for Units IV & V:

```
SOURCE EXTRACTION → STRUCTURE ANALYSIS → FACULTY PRIORITY → QUESTION RANKING
→ STUDY MATERIAL → DIAGRAMS/WORKFLOWS → COMPARISONS → 2-MARK BANK → KEYWORDS → AUDIT → FINAL MD
```

1. Place source PDF in `cn_ex/`
2. Create `cn_ex/unit_*.md` using the 29-section structure (see `UNIT_V...md` Sections 1–29)
3. Keep `Source-First` tagging, flag verbatim values, add faculty priority map

Pull requests welcome — keep diagrams exam-reproducible.

---

## 📜 Source & Attribution

- **Sources:** `Unit V Notes.pdf` (Sections 5.1–5.13.3), `UNIT IV CN -ROUTING[1].pdf` — treated as **primary source of truth**
- **Generated:** Via OpenCode harness + Antigravity skills (PDF extraction → academic generation → quality audit)
- **Inconsistency policy:** Preserved verbatim with `[SOURCE NOTE / POSSIBLE INCONSISTENCY]` where needed

---

## 📄 License

MIT — free for academic use. Attribution appreciated.

---

<p align="center">
  <strong>Good luck in CAT-3. Write definitions first, diagrams centered, tables full-width.</strong><br/>
  <sub>Maintained by <a href="https://github.com/SHYAMFRANCIS">SHYAMFRANCIS</a> • Last updated: 31 Aug 2026</sub>
</p>
