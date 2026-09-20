# Business Analytics Practical Study Material

A complete practical exam guide for Business Analytics covering MS Excel, Statistical Analysis, Power BI Desktop, Power BI Service, DAX, and a stock-market case study — with aims, procedures, workflows, formulas, outputs, interpretations, viva banks, and revision sheets for all 15 experiments.

> **Source Note:** Source = Business Analytics practical record PDF (83 pages). **Additional Explanation** blocks add exam-oriented clarification, while **Source Note** lines preserve fidelity to the original record. Exact cell ranges, dataset sizes, and formula values below are kept as in the source.

## Table of Contents

- [1. Practical Syllabus Overview](#1-practical-syllabus-overview)
- [2. Software and Tools](#2-software-and-tools)
- [3. Experiment-wise Study Material](#3-experiment-wise-study-material)
  - [Experiment 1 — Explore Features of MS Excel](#3-experiment-wise-study-material)
  - [Experiment 2(a)(i) — Numerical Operators](#3-experiment-wise-study-material)
  - [Experiment 2(a)(ii) — Data Import / Export](#3-experiment-wise-study-material)
  - [Experiment 3 — Statistical Operations](#3-experiment-wise-study-material)
  - [Experiment 4 — Z-test, T-test and ANOVA](#3-experiment-wise-study-material)
  - [Experiment 5 — Data Pre-processing](#3-experiment-wise-study-material)
  - [Experiment 6 — PCA, KPCA and SVD](#3-experiment-wise-study-material)
  - [Experiment 7 — Bivariate and Multivariate Analysis](#3-experiment-wise-study-material)
  - [Experiment 8 — Plotting Functions](#3-experiment-wise-study-material)
  - [Experiment 9 — Power BI Desktop Features](#3-experiment-wise-study-material)
  - [Experiment 10 — Load Transformed Data](#3-experiment-wise-study-material)
  - [Experiment 11 — Data Model](#3-experiment-wise-study-material)
  - [Experiment 12 — DAX Calculations](#3-experiment-wise-study-material)
  - [Experiment 13 — Design a Report](#3-experiment-wise-study-material)
  - [Experiment 14 — Dashboard and Performance Analysis](#3-experiment-wise-study-material)
  - [Experiment 15 — Case Study: Apple Stock](#3-experiment-wise-study-material)
- [Formula and Function Master Sheet](#formula--function-master-sheet)
- [Important Definitions Bank](#important-definitions-bank)
- [Viva Master Bank](#viva-master-bank)
- [Rapid-Fire Viva — One-Line Answers](#rapid-fire-viva--one-line-answers)
- [Common Errors and Troubleshooting](#common-errors--troubleshooting)
- [Final Practical Revision Sheet](#final-practical-revision-sheet)

# 1. Practical Syllabus Overview

| Exp. No. | Experiment | Main Tool | Major Concepts |
|---|---|---|---|
| 1 | Explore Features of MS Excel | MS Excel | Ribbon, workbook, formulas, charts, filter |
| 2(a)(i) | Numerical Operators | MS Excel | SUM AVERAGE COUNT MAX MIN SQRT ROUND range B2:B7 |
| 2(a)(ii) | Data Import/Export | MS Excel | Get Data Text/CSV, Export delimited formats |
| 3 | Statistical Operations | Excel + ToolPak | Descriptive Statistics |
| 4 | Z-test T-test & ANOVA | Excel + ToolPak | Z.TEST, paired t, one-way / two-way ANOVA |
| 5 | Data Pre-processing | Excel + XLMINER | missing data, normalization |
| 6 | PCA KPCA SVD | Excel + XLSTAT | dimensionality reduction |
| 7 | Bivariate & Multivariate | Excel | 2-var vs 3+ var techniques |
| 8 | Plotting Functions | Excel | Insert charts, Chart Wizard |
| 9 | Power BI Desktop Features | Power BI Desktop | 12 feature areas |
| 10 | Load Transformed Data | PBI + Power Query | Sales query 5 cols 15 rows |
| 11 | Data Model | PBI Desktop | relationships 1:*, Single, Active |
| 12 | DAX Calculations | PBI + DAX | tables, Year, MonthKey |
| 13 | Design a Report | PBI Desktop + Service | publish, slicers, cross-filter |
| 14 | Dashboard & Performance Analysis | PBI + Service | key influencers, pin dashboard |
| 15 | Case Study Apple Stock | Power BI | OHLCV trends dashboard story |

# 2. SOFTWARE AND TOOLS

## 2.1 Microsoft Excel

- **Definition:** Spreadsheet application with grid-based workbooks, formulas, and charts.
- **Purpose in this practical:** Perform numerical, statistical, preprocessing, and plotting experiments (Exp 1–8).
- **Important features:** Ribbon tabs, formula bar, cell ranges, functions library, Sort and Filter, Insert Charts, Get Data.
- **Where it is used:** Exp 1, 2(a)(i), 2(a)(ii), 3, 4, 5, 6, 7, 8.

## 2.2 Excel Data Analysis ToolPak

- **Definition:** Free Excel add-in for statistical analysis tools.
- **Purpose in this practical:** Generate Descriptive Statistics, Z-tests, t-tests, and ANOVA outputs without manual formulas.
- **Important features:** Descriptive Statistics, z-Test Two Sample for Means, t-Test Paired Two Sample for Means, Anova Single Factor, Anova Two-Factor.
- **Where it is used:** Exp 3, Exp 4.

## 2.3 Power Query

- **Definition:** Data connection and transformation engine inside Excel and Power BI (Power Query Editor).
- **Purpose in this practical:** Import, clean, reshape, and load query data before modeling.
- **Important features:** Get Data connectors, applied steps, remove columns, change types, merge/append queries.
- **Where it is used:** Exp 10 (Sales query 5 cols 15 rows), Exp 11–12 data preparation.

## 2.4 Power BI Desktop

- **Definition:** Free desktop application for data modeling, DAX measures, and interactive report design.
- **Purpose in this practical:** Build data models, calculated columns, visuals, reports, and publish to the Service.
- **Important features:** 12 feature areas — Home, Insert, Modeling, View, Help ribbons; Fields, Visualizations, Filters panes; Data, Model, Report views.
- **Where it is used:** Exp 9, 10, 11, 12, 13, 14, 15.

## 2.5 Power BI Service

- **Definition:** Cloud service for sharing, collaborating, dashboards, and scheduled refresh.
- **Purpose in this practical:** Publish reports, create dashboards from pinned visuals, share and analyze performance.
- **Important features:** Workspaces, Publish, Pin to dashboard, Key influencers visual, Q&A, sharing links.
- **Where it is used:** Exp 13, Exp 14.

## 2.6 DAX (Data Analysis Expressions)

- **Definition:** Formula language for calculated columns, measures, and tables in Power BI.
- **Purpose in this practical:** Create Year and MonthKey columns and business calculations from date tables.
- **Important features:** Row context, YEAR(), MONTH(), IF(), string concatenation with &, calculated columns vs measures.
- **Where it is used:** Exp 12, Exp 13–15 calculations.

## 2.7 XLSTAT

- **Definition:** Statistical add-in for Excel for multivariate and dimensionality-reduction analysis.
- **Purpose in this practical:** Run PCA / KPCA / SVD dimensionality reduction workflows.
- **Important features:** PCA wizard, eigenvalue tables, scree plots, factor scores, variable loadings.
- **Where it is used:** Exp 6.

## 2.8 XLMINER

- **Definition:** Data-mining add-in for Excel for preprocessing and predictive modeling helpers.
- **Purpose in this practical:** Handle missing data and normalize variables before analysis.
- **Important features:** Missing-data handling, min-max normalization, standardization options, data partitioning helpers.
- **Where it is used:** Exp 5.

# 3. EXPERIMENT-WISE STUDY MATERIAL

> The experiment-wise content below is assembled from the source parts (partA–partE) without modification, except for this header. Each experiment retains its Aim, Procedure, Workflow, Formulas, Output, Interpretation, Result, Viva, Mistakes, and Checklist sections.

# EXPERIMENT 1 — EXPLORE THE FEATURES OF MICROSOFT EXCEL

## 1. Aim
To explore the basic features of **Microsoft Excel** — workbook, data entry, formatting, formulas, functions, charts, filtering and saving.

## 2. Objective
- Understand **Ribbon, Tabs, Workbook, Worksheets, Cells**.
- Create workbook via `File → New`, enter data, format cells.
- Use formulas, functions, **AutoFill**, **AutoSum**, charts, styles, filter, save.

## 3. Software-Tools Required
| Tool | Purpose |
|------|---------|
| **Microsoft Excel** | Data entry, calculation, charts |
| **Windows OS** | Run Excel application |
| **Storage** | Save via `File → Save As` |

## 4. Core Concepts
- **Workbook:** Definition: Excel file with worksheets. / Purpose: store related data. / Key idea: `File → New`. / Example: `Book1.xlsx`. / Exam: Workbook > Worksheet > Cell.
- **Worksheet / Cell:** Definition: Grid; Cell = row+column intersection. / Purpose: data entry unit. / Key idea: click, type, **Enter**. / Example: `B2`. / Exam: Address = Column+Row.
- **Ribbon / Tabs:** Definition: Top toolbar grouped commands. / Purpose: access Home, Insert, Formulas, Data. / Key idea: all tasks menu-driven. / Example: `Home → AutoSum`. / Exam: name tabs used.
- **Formatting / Styles:** Definition: numbers, alignment, fonts, borders, fill. / Purpose: readability. / Key idea: right-click `Format Cells`; `Home → Styles`. / Example: bold, fill color. / Exam: formatting changes display, not value.
- **Formula / Function:** Definition: Formula = `=` expression; Function = pre-built formula. / Purpose: calculation. / Key idea: operators `+ - * /`; `Formulas → Insert Function`. / Example: `=SUM(B2:B7)`, `=AVERAGE`, `=IF`. / Exam: every formula starts with `=`.
- **AutoFill / AutoSum / Chart / Filter:** Definition: copy pattern / quick total / visual plot / show matching rows. / Purpose: speed + analysis. / Key idea: fill handle bottom-right; `Insert → Column/Line/Pie`; `Data → Filter`. / Example: drag handle. / Exam: handle location.

## 5. Important Definitions
> **Workbook:** Excel file containing one or more worksheets.
> **Worksheet:** Row-column grid where data is entered.
> **Cell:** Intersection of row and column, e.g., B2.
> **Ribbon:** Top toolbar organizing commands under Tabs.
> **Formula:** `=` expression using operators and cell refs.
> **Function:** Pre-defined formula like SUM, AVERAGE, IF.
> **AutoFill:** Copy pattern by dragging fill handle at bottom-right corner.
> **Filter:** `Data → Filter` to show only selected rows.

## 6. Important Concepts to Remember
- Window = **Ribbon + Tabs + Workbook + Worksheets + Cells**.
- New: `File → New`.
- Entry: click + type + **Enter**.
- Format: right-click → **Format Cells**.
- Formula starts with **`=`**, operators `+ - * /`.
- Functions: `Formulas → Insert Function` — **SUM, AVERAGE, IF**.
- Handle: **bottom-right corner**; AutoSum: `Home → AutoSum`.
- Charts: `Insert → Column/Line/Pie`; Styles: `Home → Styles`.
- Filter: `Data → Filter`; Save: `File → Save As`.

## 7. Input-Dataset
- **Source Note:** No specific values given in source.
- Input = user-typed data in cells for practice.

## 8. DETAILED PROCEDURE
1. Open Excel application.
2. Observe window: **Ribbon, Tabs, Workbook, Worksheets, Cells**.
3. Create workbook: `File → New`.
4. Enter data: click cell, type, press **Enter**.
5. Format: select cells, right-click `Format Cells` — numbers, alignment, fonts, borders.
6. Formulas: type `=` + expression with `+ - * /` and refs, press **Enter**.
7. Functions: `Formulas → Insert Function` — select **SUM, AVERAGE, IF**.
8. AutoFill/AutoSum: drag **fill handle** bottom-right; use `Home → AutoSum`.
9. Charts: select data, `Insert → Column/Line/Pie`.
10. Styles: select cells, `Home → Styles` — font/fill colors.
11. Filter: select range, `Data → Filter`.
12. Save/Close: `File → Save As` — location + name + **Save**.

## 9. PRACTICAL WORKFLOW
```text
Start -> Open Excel -> File -> New
-> Enter Data -> Format Cells
-> Formulas (=) / Formulas -> Insert Function
-> Home -> AutoSum + Fill Handle
-> Insert -> Charts -> Home -> Styles
-> Data -> Filter -> File -> Save As -> End
```

## 10. ALGORITHM or Operational Workflow
1. START. 2. OPEN Excel. 3. IDENTIFY window parts. 4. CREATE via `File → New`. 5. INPUT data. 6. FORMAT. 7. COMPUTE via `=` and Functions. 8. APPLY AutoFill/AutoSum. 9. INSERT chart. 10. APPLY styles. 11. FILTER. 12. SAVE via `File → Save As`. 13. END.

## 11. FORMULAS
| Formula | Purpose | Example |
|---------|---------|---------|
| `=A1+B1` | Add | `=B2+C2` |
| `=A1-B1` | Subtract | `=B2-C2` |
| `=A1*B1` | Multiply | `=B2*C2` |
| `=A1/B1` | Divide | `=B2/C2` |
| `=SUM(range)` | Total | `=SUM(B2:B7)` |
| `=AVERAGE(range)` | Mean | `=AVERAGE(B2:B7)` |
| `=IF(cond,t,f)` | Condition | `=IF(B2>10,"High","Low")` |

Syntax:
```excel
=SUM(B2:B7)
=AVERAGE(B2:B7)
```
All start with **`=`** + function/operator + cell refs.

## 12. PARAMETERS
Not specified in source.

## 13. OUTPUT
Formatted workbook with data, formulas, chart, filtered view; saved file. **Source Note:** No numeric values specified.

## 14. RESULT INTERPRETATION
Correct window naming = environment understood; calculated cells = logic correct; chart matches data; filter shows matching rows only.

## 15. RESULT
Explored MS Excel features — creation, entry, formatting, formulas, functions, AutoFill, AutoSum, charts, styles, filtering, saving — successfully.

## 16. IMPORTANT VIVA QUESTIONS
**Basic:**
- Q1. What is Workbook? Answer: Excel file with one or more worksheets.
- Q2. What is Cell? Answer: Row-column intersection, e.g., B2.
**Practical:**
- Q3. How to create new workbook? Answer: `File → New`.
- Q4. How to enter data? Answer: Click cell, type, Enter.
- Q5. Where is fill handle? Answer: Bottom-right corner; drag to AutoFill.
- Q6. How to make chart? Answer: Select data, `Insert → Column/Line/Pie`.
**Formula:**
- Q7. Starting symbol of formula? Answer: `=`.
- Q8. Which functions via Insert Function? Answer: SUM, AVERAGE, IF.
- Q9. Operators used? Answer: `+ - * /`.
**Conceptual:**
- Q10. Formula vs Function? Answer: User-built `=` expression vs pre-built like SUM.
**Output:**
- Q11. How to save? Answer: `File → Save As`.
**Troubleshooting:**
- Q12. Formula shows as text? Answer: Missing `=`; add it. Filter inactive? Answer: Select range first, then `Data → Filter`.

## 17. IMPORTANT EXAM QUESTIONS
**Very Important:**
- Explain Ribbon, Tabs, Workbook, Worksheets, Cells.
- Steps for `=` formulas and SUM/AVERAGE/IF.
**Important:**
- AutoFill/AutoSum + handle location; charts via Insert tab.
- Format Cells + Styles + Filter + Save steps.
**Additional:**
- Workbook vs Worksheet vs Cell; list 12 steps in order.

## 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---------|-------|----------|
| No calculation | Missing `=` | Add `=` first |
| AutoSum not found | Wrong tab | Use `Home → AutoSum` |
| Function not found | Wrong tab | Use `Formulas → Insert Function` |
| AutoFill fails | Not using handle | Drag bottom-right corner |
| Blank chart | No selection | Select data, then `Insert → Charts` |
| Filter inactive | No range | Select range, then `Data → Filter` |

## 19. PRACTICAL CHECKLIST
- [ ] Identified Ribbon, Tabs, Workbook, Worksheets, Cells
- [ ] Created via `File → New`
- [ ] Entered data + formatted via Format Cells
- [ ] Used `=` formula + `Formulas → Insert Function`
- [ ] Used handle + `Home → AutoSum`
- [ ] Created `Insert → Chart`, applied `Home → Styles`
- [ ] Applied `Data → Filter`
- [ ] Saved via `File → Save As`

## 20. QUICK REVISION
Purpose→Explore Excel→Input→Typed cells→Tool→Excel→Main→Format+`=`+Functions+Chart+Filter→Formula→`SUM/AVERAGE/IF`→Output→Saved workbook→Key viva→`=` start; handle bottom-right; `Home→AutoSum`; `Data→Filter`.

---

# EXPERIMENT 2(a)(i) — NUMERICAL OPERATORS

## 1. Aim
To perform numerical operations using **SUM, AVERAGE, COUNT, MAX, MIN, SQRT, ROUND**.

## 2. Objective
- Use `Home → AutoSum` dropdown for SUM, AVERAGE, MAX, MIN, COUNT NUMBERS.
- Fix range to **B2:B7**; use `=SQRT`+Tab and `=ROUND` correctly.

## 3. Software-Tools Required
| Tool | Purpose |
|------|---------|
| **Microsoft Excel** | Calculations |
| `Home → AutoSum` | SUM, AVERAGE, MAX, MIN, COUNT NUMBERS |
| `Formulas → Function Library` | Alternate for SQRT |

## 4. Core Concepts
- **SUM:** Definition: adds numerics. / Purpose: total. / Key: bottom cell, `Home → AutoSum → SUM`. / Example: `=SUM(B2:B7)`. / Exam: verify auto range.
- **AVERAGE:** Definition: mean. / Purpose: monthly distance avg. / Key: select **B8**. / Example: `=AVERAGE(B2:B7)`. / Exam: B8 + B2:B7.
- **MAX / MIN:** Definition: largest / smallest. / Purpose: longest/tallest/largest; shortest/lowest/smallest. / Key: **B9=MAX, B10=MIN**, fix B2:B7. / Example: `=MAX(B2:B7)`. / Exam: cell positions.
- **COUNT:** Definition: counts numeric cells only. / Purpose: how-many. / Key: **B11**, `COUNT NUMBERS`. / Example: `=COUNT(B2:B7)`. / Exam: ignores text.
- **SQRT:** Definition: square root, single argument. / Purpose: root of ref cell. / Key: `=SQRT`+**Tab**; B2 refs A2, drag down. / Example: `=SQRT(A2)`. / Exam: one argument only.
- **ROUND:** Definition: round to digits; >=5 up, <5 same. / Purpose: decimals. / Key: 1 digit in C2, drag C2→C7. / Example: `=ROUND(B2,1)`. / Exam: rule + digits arg.

## 5. Important Definitions
> **SUM:** Adds values, e.g., `=SUM(B2:B7)`.
> **AVERAGE:** Mean, e.g., `=AVERAGE(B2:B7)` in B8.
> **MAX:** Largest value, e.g., in B9.
> **MIN:** Smallest value, e.g., in B10.
> **COUNT:** Counts numeric cells only, e.g., in B11.
> **SQRT:** Single-arg root, `=SQRT`+Tab.
> **ROUND:** Rounds; >=5 up, <5 unchanged.
> **AutoSum:** `Home → AutoSum` quick function menu.

## 6. Important Concepts to Remember
- All except SQRT/ROUND via `Home → AutoSum`.
- Standard range **B2:B7** — fix with mouse.
- **B8=AVERAGE, B9=MAX, B10=MIN, B11=COUNT**.
- MAX=largest, MIN=smallest, COUNT=how-many numeric only.
- SQRT single arg; ROUND to **1 digit**, drag.
- Press **Enter** to confirm.

## 7. Input-Dataset
- **Source Note:** Values not given.
- Numeric column **B2:B7** (e.g., monthly distance); SQRT numbers in A2→B2; ROUND in C2→C7.

## 8. DETAILED PROCEDURE
1. SUM: select bottom cell, `Home → AutoSum → SUM`, Enter.
2. AVERAGE: select **B8**, `Home → AutoSum → AVERAGE`, range B2:B7, Enter.
3. MAX: select **B9**, `Home → AutoSum → MAX`, fix **B2:B7** with mouse, Enter.
4. COUNT: select **B11**, `Home → AutoSum → COUNT NUMBERS`, range B2:B7, Enter.
5. MIN: select **B10**, `Home → AutoSum → MIN`, range B2:B7, Enter.
6. SQRT: type `=SQRT`+**Tab**; or `Formulas → Function Library`; formula in **B2** refs **A2**, drag down.
7. ROUND: type `=ROUND` to 1 digit in **C2**, drag **C2** to **C7**.

## 9. PRACTICAL WORKFLOW
```text
B2:B7 Input -> Home -> AutoSum -> SUM
-> B8 AVERAGE -> B9 MAX -> B10 MIN -> B11 COUNT
-> =SQRT+Tab [B2 ref A2, drag]
-> =ROUND 1-digit [C2 to C7] -> Verify -> End
```

## 10. ALGORITHM or Operational Workflow
1. START. 2. INPUT B2:B7. 3. SELECT result cell. 4. CLICK `Home → AutoSum`. 5. CHOOSE function. 6. FIX B2:B7. 7. ENTER. 8. SQRT via `=SQRT`+Tab, drag. 9. ROUND 1-digit, drag C2→C7. 10. END.

## 11. FORMULAS
| Formula | Purpose | Example |
|---------|---------|---------|
| `=SUM(B2:B7)` | Total | Bottom cell total |
| `=AVERAGE(B2:B7)` | Mean | In B8 |
| `=MAX(B2:B7)` | Largest | In B9 |
| `=MIN(B2:B7)` | Smallest | In B10 |
| `=COUNT(B2:B7)` | Count numerics | In B11 |
| `=SQRT(A2)` | Root | In B2, drag down |
| `=ROUND(B2,1)` | 1-digit round | In C2 to C7 |

Syntax:
```excel
=SUM(B2:B7)
=AVERAGE(B2:B7)
=MAX(B2:B7) / =MIN(B2:B7) / =COUNT(B2:B7)
=SQRT(A2)
=ROUND(B2,1)
```
SQRT one arg; ROUND second arg = digits; >=5 up.

## 12. PARAMETERS
| Parameter | Meaning | Source value |
|-----------|---------|--------------|
| Range | Data | **B2:B7** |
| B8 | AVERAGE cell | `=AVERAGE(B2:B7)` |
| B9 | MAX cell | `=MAX(B2:B7)` |
| B10 | MIN cell | `=MIN(B2:B7)` |
| B11 | COUNT cell | `=COUNT(B2:B7)` |
| SQRT ref | Root target | A2 in B2 |
| ROUND digits | Precision | 1 digit, C2→C7 |

## 13. OUTPUT
Totals, average, max, min, count, roots, rounded values in respective cells. **Source Note:** No numeric results given.

## 14. RESULT INTERPRETATION
SUM=total; AVERAGE=mean; MAX=largest; MIN=smallest; COUNT=how-many numerics; SQRT=root; ROUND=1-digit value per >=5 rule.

## 15. RESULT
Performed SUM, AVERAGE, COUNT, MAX, MIN, SQRT and ROUND using AutoSum and manual entry successfully.

## 16. IMPORTANT VIVA QUESTIONS
**Basic:**
- Q1. List numerical operators? Answer: SUM, AVERAGE, COUNT, MAX, MIN, SQRT, ROUND.
- Q2. Where is AutoSum? Answer: `Home → AutoSum` dropdown.
**Practical:**
- Q3. Range used? Answer: B2:B7, fixed with mouse.
- Q4. Cells for AVERAGE/MAX/MIN/COUNT? Answer: B8/B9/B10/B11.
- Q5. How SQRT entered? Answer: `=SQRT`+Tab; or `Formulas → Function Library`.
**Formula:**
- Q6. SQRT args? Answer: Single argument, e.g., `=SQRT(A2)`.
- Q7. ROUND syntax? Answer: `=ROUND(B2,1)` — number, digits.
- Q8. COUNT vs COUNTA? Answer: Source COUNT NUMBERS counts numeric only.
**Conceptual:**
- Q9. MAX vs MIN use? Answer: Longest/largest vs shortest/smallest.
**Output:**
- Q10. ROUND rule? Answer: >=5 up, <5 unchanged.
- Q11. COUNT ignores? Answer: Text/blanks; counts numerics only.
**Troubleshooting:**
- Q12. AutoSum wrong range? Answer: Re-select B2:B7 with mouse, Enter.

## 17. IMPORTANT EXAM QUESTIONS
**Very Important:**
- Steps for SUM/AVERAGE via AutoSum with B2:B7.
- MAX/MIN/COUNT procedure with B9/B10/B11.
**Important:**
- SQRT manual method + drag; ROUND 1-digit + rule.
**Additional:**
- Why fix range? What does COUNT count?

## 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---------|-------|----------|
| Wrong total | Auto range wrong | Fix to B2:B7 with mouse |
| COUNT=0/low | Text in range | COUNT counts numerics only |
| SQRT error | Missing Tab/arg | Type `=SQRT`+Tab, one arg |
| ROUND wrong | Wrong digits | Use `,1` for 1 digit |
| Not confirmed | No Enter | Press Enter after AutoSum |
| Overwrite | Wrong result cell | Use B8/B9/B10/B11 as per source |

## 19. PRACTICAL CHECKLIST
- [ ] Data in B2:B7
- [ ] SUM via `Home → AutoSum`
- [ ] AVERAGE in B8, MAX in B9
- [ ] MIN in B10, COUNT in B11
- [ ] Range fixed to B2:B7
- [ ] SQRT via `=SQRT`+Tab, dragged
- [ ] ROUND 1-digit C2→C7
- [ ] All confirmed with Enter

## 20. QUICK REVISION
Purpose→Numerics→Input→B2:B7→Tool→`Home→AutoSum`→Main→SUM/AVG/MAX/MIN/COUNT+SQRT/ROUND→Formula→`=SUM/AVERAGE/MAX/MIN/COUNT/SQRT/ROUND`→Output→Totals+roots→Key viva→B8/B9/B10/B11; >=5 rule.

---

# EXPERIMENT 2(a)(ii) — PERFORM DATA IMPORT/EXPORT OPERATIONS FOR DIFFERENT FILE FORMATS

## 1. Aim
To perform **data import/export** operations for different file formats in Excel.

## 2. Objective
- Import **Text/CSV** via Data tab with delimiter preview.
- Export to **Text (Tab delimited), CSV (Comma delimited), Formatted Text (Space delimited)**.

## 3. Software-Tools Required
| Tool | Purpose |
|------|---------|
| **Microsoft Excel** | Import/Load and Export/Save As |
| **Text/CSV file** | Source import file |
| **Storage** | Export location |

## 4. Core Concepts
- **Import / Get Data:** Definition: bring external file into Excel. / Purpose: reuse outside data. / Key: `Data → Get Data → From File → From Text/CSV`. / Example: select CSV → Import. / Exam: full import path.
- **Preview / Delimiter:** Definition: check parse before load. / Purpose: ensure comma split correct. / Key: verify preview, delimiter comma. / Example: OK on security notice → Load. / Exam: delimiter = comma.
- **Export / Change File Type:** Definition: save workbook in other format. / Purpose: share with other apps. / Key: `File → Export → Change File Type`. / Example: CSV, Tab-delimited. / Exam: list 3 types.
- **CSV vs Tab vs Space:** Definition: comma vs tab vs space delimited. / Purpose: format choice. / Key: CSV=comma, Text=tab, Formatted=space. / Example: `Save As → CSV`. / Exam: match type-delimiter.
- **Feature loss warning:** Definition: dialog warns features lost. / Purpose: alert format limits. / Key: click Yes. / Example: Yes on prompt. / Exam: why warning appears.

## 5. Important Definitions
> **Import:** Loading external Text/CSV into Excel via `Data → Get Data → From File`.
> **Delimiter:** Separator defining columns; comma in preview.
> **Load:** Final step inserting previewed data into worksheet.
> **Export:** Saving workbook as another type via `File → Export → Change File Type`.
> **CSV:** Comma delimited text format.
> **Tab delimited Text:** Text format using tabs.
> **Formatted Text:** Space delimited text format.

## 6. Important Concepts to Remember
- Import: `Data → Get Data → From File → From Text/CSV` → Import → OK → Load.
- Verify **preview + delimiter comma**.
- Export: `File → Export → Change File Type → Other File Types`.
- Types: **Text=Tab, CSV=Comma, Formatted=Space** + Save as Another File Type.
- Export: specify location → Save → **Yes** to feature-loss warning.

## 7. Input-Dataset
- **Source Note:** File name/values not given.
- Input = existing **Text/CSV file** selected in import dialog.

## 8. DETAILED PROCEDURE
1. Import: click `Data → Get Data → From File → From Text/CSV`.
2. Select file, click **Import**.
3. Click **OK** on security notice.
4. Verify preview (delimiter **comma**).
5. Click **Load**.
6. Export: click `File → Export → Change File Type`.
7. Under Other File Types choose **Text (Tab delimited) / CSV (Comma delimited) / Formatted Text (Space delimited) / Save as Another File Type**.
8. Click **Save As**, specify location, click **Save**.
9. Click **Yes** when warned features may be lost.

## 9. PRACTICAL WORKFLOW
```text
Start -> Data -> Get Data -> From File -> From Text/CSV
-> Import -> OK -> Preview[comma] -> Load
-> File -> Export -> Change File Type
-> Choose Tab/CSV/Space -> Save As -> Save -> Yes -> End
```

## 10. ALGORITHM or Operational Workflow
1. START. 2. GOTO `Data → Get Data → From File → From Text/CSV`. 3. SELECT+Import. 4. OK notice. 5. VERIFY preview comma. 6. LOAD. 7. GOTO `File → Export → Change File Type`. 8. CHOOSE type. 9. SAVE AS location. 10. CONFIRM Yes. 11. END.

## 11. FORMULAS
| Formula | Purpose | Example |
|---------|---------|---------|
| Not applicable | No formulas in source | — |

```text
No formula syntax — menu-driven import/export only.
```

## 12. PARAMETERS
Not specified in source.

## 13. OUTPUT
Imported worksheet data + exported files in chosen delimited formats. **Source Note:** No file names specified.

## 14. RESULT INTERPRETATION
Preview correct = delimiter right; loaded sheet = import success; saved file + Yes = export done despite limits.

## 15. RESULT
Imported Text/CSV data and exported to Tab-delimited, CSV, Space-delimited formats successfully.

## 16. IMPORTANT VIVA QUESTIONS
**Basic:**
- Q1. What is import? Answer: Bring Text/CSV via `Data → Get Data → From File`.
- Q2. What is export? Answer: Save as other type via `File → Export → Change File Type`.
**Practical:**
- Q3. Full import path? Answer: `Data → Get Data → From File → From Text/CSV` → Import → OK → Load.
- Q4. Full export path? Answer: `File → Export → Change File Type` → Save As → Save → Yes.
- Q5. Delimiter in preview? Answer: Comma.
**Conceptual:**
- Q6. CSV vs Tab vs Formatted? Answer: Comma vs Tab vs Space delimited.
- Q7. Why feature-loss warning? Answer: Some workbook features unsupported in text formats.
**Formula:**
- Q8. Any formula? Answer: None; menu-driven.
**Output:**
- Q9. Output after Load? Answer: Data in worksheet.
- Q10. After Save? Answer: External file in chosen format.
**Troubleshooting:**
- Q11. Preview columns merged? Answer: Check delimiter = comma.
- Q12. Export fails to keep formatting? Answer: Expected; text formats lose features, click Yes.

## 17. IMPORTANT EXAM QUESTIONS
**Very Important:**
- Import steps with exact menu path + preview + Load.
- Export types + exact path.
**Important:**
- CSV vs Tab vs Space mapping; security OK + Yes dialogs.
**Additional:**
- Why Load after preview? Why feature-loss warning?

## 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---------|-------|----------|
| Wrong menu | Confuse Data/File | Import=Data; Export=File |
| No Load | Stop at preview | Verify comma, click Load |
| Wrong delimiter | Not checked | Verify preview comma |
| Export type wrong | Mis-match | Text=Tab, CSV=Comma, Formatted=Space |
| Panic at warning | Misunderstood | Click Yes; features may be lost |
| No location | Skipped Save As | Specify location, Save |

## 19. PRACTICAL CHECKLIST
- [ ] Used `Data → Get Data → From File → From Text/CSV`
- [ ] Clicked Import + OK
- [ ] Verified preview comma + Load
- [ ] Used `File → Export → Change File Type`
- [ ] Chose Tab/CSV/Space type
- [ ] Used Save As + location + Save + Yes

## 20. QUICK REVISION
Purpose→Import/Export→Input→Text/CSV file→Tool→`Data→Get Data` / `File→Export`→Main→Preview[comma]→Load; Change Type→Save→Yes→Formula→None→Output→Loaded sheet+exported file→Key viva→Tab/Comma/Space mapping.

# Business Analytics Practical Study Guide
> **Source Note:** Strictly from source summary. No datasets invented. Missing = "Not specified in source".
---
## EXP 3 — STATISTICAL OPERATIONS (Descriptive Statistics via ToolPak)
### 1. Aim
To perform statistical operations via Descriptive Statistics using Data Analysis ToolPak.
### 2. Objective
Compute summary for single column e.g. `A1:A10` (example: book publisher sales: col A SRP, col B units sold); avoid typing individual functions.
### 3. Software-Tools
MS Excel + Data Analysis ToolPak; `Data` > `Data Analysis` > `Descriptive Statistics`.
### 4. Core Concepts
- **Descriptive Statistics:** Definition: one-click summary routine. Purpose: avoid manual functions. Key idea: one Input Range → full table. Example: `A1:A10`. Exam point: needs ToolPak loaded.
- **Summary Statistics:** Definition: output when checked. Purpose: centre+spread+size together. Key idea: sum,count,maximum,minimum,mean,median,mode,SD,variance+others. Example: run per column for SRP/units. Exam point: needs two adjacent empty columns.
### 5. Important Definitions
> **Descriptive Statistics:** ToolPak tool returning sum,count,maximum,minimum,mean,median,mode,standard deviation,variance+other stats.
> **Summary Statistics:** Checkbox to check then `OK`.
> **ToolPak:** Add-in required for `Data` > `Data Analysis`.
### 6. Concepts to Remember
Single column `A1:A10`; Output `C1` (two cols empty); `Labels in first row`; `Summary Statistics` > `OK`.
### 7. Input-Dataset
Single column e.g. `A1:A10`; context col A SRP, col B units sold. Values: Not specified in source.
### 8. DETAILED PROCEDURE
1. Type data e.g. `A1:A10`. 2. `Data` > `Data Analysis`. 3. Highlight `Descriptive Statistics` > `OK`. 4. Input Range e.g. `A1:A10`. 5. Check `Labels in first row`. 6. Output Range e.g. `C1` (two adjacent columns empty). 7. Check `Summary Statistics` > `OK`.
### 9. WORKFLOW
```text
[A1:A10] -> [Data -> Data Analysis -> Descriptive Statistics OK]
-> [Input A1:A10 + Labels] -> [Output C1 + Summary Statistics OK]
-> [sum,count,max,min,mean,median,mode,SD,variance+others]
```
### 10. ALGORITHM
1.Start 2.Load ToolPak 3.Enter `A1:A10` 4.Open `Data` > `Data Analysis` > `Descriptive Statistics` 5.Set Input/Labels/Output 6.Check Summary 7.`OK` 8.Stop.
### 11. FORMULAS
| Item | Equivalent | Note |
|---|---|---|
| Mean/Median/Mode | `=AVERAGE/=MEDIAN/=MODE.SNGL` | auto by ToolPak, no typing |
| SD/Variance | `=STDEV.S/=VAR.S` | sample versions in output |
| Count/Sum/Max/Min | `=COUNT/=SUM/=MAX/=MIN` | size/total/extremes |
```text
ToolPak computes all; no manual formula needed.
```
### 12. PARAMETERS
| Parameter | Value |
|---|---|
| Input | `A1:A10` (col A SRP, col B units sold example) |
| Path | `Data` > `Data Analysis` > `Descriptive Statistics` |
| Labels | `Labels in first row` |
| Output | `C1` + two adjacent columns empty |
| Option | `Summary Statistics` > `OK` |
| Returns | sum,count,maximum,minimum,mean,median,mode,standard deviation,variance+other stats |
### 13. OUTPUT
Table at `C1` with sum,count,maximum,minimum,mean,median,mode,SD,variance+others. Numbers: Not specified in source.
### 14. RESULT INTERPRETATION
- **H0/H1:** Not applicable (no test). **Statistic/p/alpha/critical:** Not applicable. **Decision rule:** If p<α reject H0 (for Exp 4 reference). **Interpretation:** count=size; mean/median/mode=centre; SD/variance=spread.
### 15. RESULT
Descriptive Statistics for `A1:A10` at `C1` obtained, yielding sum,count,maximum,minimum,mean,median,mode,SD,variance+others.
### 16. VIVA
**Q1[Basic]:** Aim? **A:** Descriptive Statistics via ToolPak.
**Q2[Practical]:** Input/Output? **A:** `A1:A10` / `C1`.
**Q3[Practical]:** Path? **A:** `Data` > `Data Analysis` > `Descriptive Statistics`.
**Q4[Formula]:** Type `=AVERAGE`? **A:** No, avoids individual functions.
**Q5[Practical]:** Checkboxes? **A:** `Labels in first row` + `Summary Statistics` > `OK`.
**Q6[Conceptual]:** Empty cols? **A:** Two adjacent columns empty at `C1`.
**Q7[Conceptual]:** Example data? **A:** Book publisher sales col A SRP col B units sold.
**Q8[Output]:** Outputs? **A:** sum,count,maximum,minimum,mean,median,mode,SD,variance+others.
**Q9[Troubleshooting]:** `Data Analysis` missing? **A:** Load Data Analysis ToolPak.
**Q10[Basic]:** Labels use? **A:** Check if first row is header.
### 17. EXAM QUESTIONS
**Very Important:** Steps `A1:A10`→`C1`; use of Labels+Summary; list outputs. **Important:** Why 2 empty cols? ToolPak prerequisite? Single-column example. **Additional:** ToolPak vs manual; if unloaded?
### 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---|---|---|
| No `Data Analysis` | ToolPak unloaded | Load Analysis ToolPak |
| Overwrite | No empty cols at `C1` | Keep two cols empty |
| Labels wrong | Checkbox mismatch | Match to header presence |
| No table | Summary unchecked | Check `Summary Statistics` > `OK` |
### 19. CHECKLIST
- [ ] `A1:A10` entered; ToolPak loaded; `Data` > `Data Analysis` > `Descriptive Statistics`; Input `A1:A10`; Labels set; Output `C1` empty; Summary > `OK`.
### 20. QUICK REVISION
`Data` > `Data Analysis` > `Descriptive Statistics`; Input `A1:A10`; Output `C1`; Labels+Summary > `OK` → sum,count,max,min,mean,median,mode,SD,variance+others.
---
## EXP 4(i) — One-Sample Z-test (Medication on IQ)
### 1. Aim
Test if medication affects IQ vs μ=100 (σ=15, n=20).
### 2. Objective
Use `=Z.TEST(A2:A21,100,15)`; compare p one-tail 0.181587 / two-tail 0.363174 vs α=0.05 → fail to reject.
### 3. Software-Tools
MS Excel `Z.TEST`.
### 4. Core Concepts
- **One-sample Z:** Definition: sample vs known μ with known σ. Purpose: test medication vs 100. Key idea: σ=15 n=20. Example: `=Z.TEST(A2:A21,100,15)`=0.181587. Exam: two-tail ×2=0.363174.
- **p vs α:** Definition: p observed, α=0.05. Purpose: If p<α reject H0. Key idea: 0.181587/0.363174 not <0.05. Example: no effect. Exam: fail to reject.
### 5. Important Definitions
> **One-sample Z:** Compares `A2:A21` n=20 to μ=100 σ=15.
> **Z.TEST:** `=Z.TEST(array,x,sigma)` returns one-tail p; two-tail ×2.
> **α=0.05:** If p<α reject H0 else fail to reject.
### 6. Concepts to Remember
μ=100 σ=15 n=20; `=Z.TEST(A2:A21,100,15)`; 0.181587 →0.363174; α0.05 fail to reject.
### 7. Input-Dataset
IQ n=20 on medication in `A2:A21`; μ=100 σ=15. Values: Not specified in source.
### 8. DETAILED PROCEDURE
1. Enter IQ in `A2:A21`. 2. Type `=Z.TEST(A2:A21,100,15)` →0.181587. 3. Two-tail ×2=0.363174. 4. Compare α0.05. 5. If p<α reject H0 else fail → fail to reject.
### 9. WORKFLOW
```text
[A2:A21 n20 mu100 sigma15] -> [=Z.TEST(A2:A21,100,15)]
-> [0.181587 -> x2=0.363174] -> [vs 0.05 If p<α reject] -> [fail to reject]
```
### 10. ALGORITHM
1.Start 2.Read `A2:A21`,100,15 3.One-tail p 4.×2 5.Vs 0.05 6.Decide 7.Stop.
### 11. FORMULAS
| Formula | Explanation |
|---|---|
| `=Z.TEST(A2:A21,100,15)` | array `A2:A21`,x100,sigma15 →0.181587 |
| Two-tail ×2 | 0.181587×2=0.363174; If p<α reject H0 α0.05 |
```text
Z.TEST(array,x,sigma); Two-tail=Z.TEST(...)*2
```
### 12. PARAMETERS
| Parameter | Value |
|---|---|
| μ/σ/n | 100 / 15 / 20 on medication |
| Array/Formula | `A2:A21` / `=Z.TEST(A2:A21,100,15)` |
| p one-tail/two-tail | 0.181587 / 0.363174 |
| α | 0.05 |
### 13. OUTPUT
One-tail 0.181587; two-tail 0.363174.
### 14. RESULT INTERPRETATION
- **H0:** No effect (mean=100). **H1:** Affects IQ (≠100). **Statistic:** Z via `Z.TEST` (value Not specified in source). **p:** 0.181587/0.363174. **Alpha:** 0.05. **Critical:** Not specified in source. **Rule:** If p<α reject H0. **Decision:** Not <0.05 → fail to reject.
### 15. RESULT
p not <0.05 → fail to reject H0; medication does not significantly affect IQ.
### 16. VIVA
**Q1[Basic]:** Test? **A:** Medication vs μ100.
**Q2[Practical]:** μσn? **A:** 100,15,20.
**Q3[Formula]:** Formula? **A:** `=Z.TEST(A2:A21,100,15)`.
**Q4[Formula]:** Returns? **A:** One-tail 0.181587.
**Q5[Conceptual]:** Two-tail? **A:** ×2=0.363174.
**Q6[Output]:** α? **A:** 0.05.
**Q7[Conceptual]:** Rule? **A:** If p<α reject H0.
**Q8[Conceptual]:** Decision? **A:** Fail to reject, no significant effect.
**Q9[Troubleshooting]:** Why Z? **A:** σ15 known.
**Q10[Basic]:** Array? **A:** `A2:A21`.
### 17. EXAM QUESTIONS
**Very Important:** From 0.181587 find two-tail, decide at 0.05; H0/H1. **Important:** Syntax `A2:A21,100,15`; why ×2? **Additional:** Meaning p not <0.05?
### 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---|---|---|
| Use sample SD | Confuse Z/t | Use σ15 |
| Only one-tail | Forget ×2 | Report 0.363174 |
| Wrong decision | Ignore rule | 0.363174>0.05 fail to reject |
### 19. CHECKLIST
- [ ] `A2:A21`,100,15; `=Z.TEST(A2:A21,100,15)`; 0.181587; ×2 0.363174; vs0.05; fail to reject.
### 20. QUICK REVISION
`=Z.TEST(A2:A21,100,15)`→0.181587→0.363174 α0.05 fail to reject; no effect.
---
## EXP 4(ii) — Two-Sample Z-test (City A vs City B)
### 1. Aim
Compare City A vs City B IQ means (known σ).
### 2. Objective
Run `Data` > `Data Analysis` > `z-Test: Two Sample for Means` (σ15 n20 each); stat -1.71817 p0.085765 α0.05 fail to reject.
### 3. Software-Tools
Excel ToolPak; load Analysis ToolPak if missing.
### 4. Core Concepts
- **Two-sample Z:** Definition: two independent normal means known σ. Purpose: A vs B. Key idea: σ15 n20 each. Example: -1.71817 p0.085765. Exam: path `Data` > `Data Analysis` > `z-Test: Two Sample for Means`.
- **Decision:** Definition: p0.085765 vs 0.05. Purpose: significance. Key idea: not <0.05 fail to reject. Example: not different. Exam: If p<α reject.
### 5. Important Definitions
> **z-Test: Two Sample for Means:** ToolPak test with known variances (σ15 n20 each).
> **Output:** statistic -1.71817 p0.085765 vs α0.05.
### 6. Concepts to Remember
Each normal σ15 n20 each; -1.71817 0.085765 α0.05 fail to reject; not significantly different.
### 7. Input-Dataset
City A n20 + City B n20 σ15 each. Values/ranges: Not specified in source.
### 8. DETAILED PROCEDURE
1. Enter A(n20) B(n20). 2. `Data` > `Data Analysis` > `z-Test: Two Sample for Means` > `OK`. 3. Enter Variable ranges+variances. 4. Alpha 0.05+Output > `OK`. 5. Note -1.71817 0.085765 → fail to reject.
### 9. WORKFLOW
```text
[A n20 s15 + B n20 s15] -> [Data -> Data Analysis -> z-Test: Two Sample]
-> [z -1.71817 p0.085765 a0.05] -> [If p<α reject] -> [fail to reject]
```
### 10. ALGORITHM
1.Start 2.Read samples 3.Run z-Test 4.Get -1.71817/0.085765 5.Vs0.05 6.Fail to reject 7.Stop.
### 11. FORMULAS
| Formula | Explanation |
|---|---|
| z=(x̄1-x̄2)/sqrt(σ1²/n1+σ2²/n2) | σ15 n20 each → -1.71817; If p<α reject p0.085765 α0.05 |
```text
z=(mean1-mean2)/SQRT(sigma1^2/n1+sigma2^2/n2)
```
### 12. PARAMETERS
| Parameter | Value |
|---|---|
| Groups | City A vs B, each normal σ15 n20 each |
| Tool | `Data` > `Data Analysis` > `z-Test: Two Sample for Means` |
| Stat/p/α | -1.71817 / 0.085765 / 0.05 |
| Ranges/critical | Not specified in source |
### 13. OUTPUT
-1.71817, p0.085765.
### 14. RESULT INTERPRETATION
- **H0:** Means equal. **H1:** Means differ. **Statistic:** -1.71817. **p:** 0.085765. **Alpha:** 0.05. **Critical:** Not specified in source. **Rule:** If p<α reject H0. **Decision:** Not <0.05 fail to reject.
### 15. RESULT
0.085765 not <0.05 fail to reject; means not significantly different.
### 16. VIVA
**Q1[Basic]:** Compare? **A:** City A vs B.
**Q2[Practical]:** nσ? **A:** 20 each 15.
**Q3[Practical]:** Path? **A:** `Data` > `Data Analysis` > `z-Test: Two Sample for Means`.
**Q4[Output]:** Stat/p? **A:** -1.71817/0.085765.
**Q5[Conceptual]:** H0/H1? **A:** Equal/differ.
**Q6[Conceptual]:** Rule? **A:** If p<α reject.
**Q7[Output]:** Decision? **A:** Fail to reject.
**Q8[Conceptual]:** Conclusion? **A:** Not significantly different.
**Q9[Troubleshooting]:** Missing tool? **A:** Load Analysis ToolPak.
**Q10[Formula]:** Why Z? **A:** Known σ15 normal.
### 17. EXAM QUESTIONS
**Very Important:** Decide -1.71817/0.085765 at 0.05; steps. **Important:** Assumptions; interpret 0.085765. **Additional:** If ToolPak missing?
### 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---|---|---|
| Pick t-test | Ignore σ | Pick `z-Test: Two Sample for Means` |
| Missing | Unloaded | Load ToolPak |
| Wrong decision | Miscompare | 0.085765>0.05 fail to reject |
### 19. CHECKLIST
- [ ] n20 σ15; path; α0.05; -1.71817/0.085765; If p<α; fail to reject.
### 20. QUICK REVISION
A vs B σ15 n20 z-1.71817 p0.085765 α0.05 fail to reject.
---
## EXP 4(iii) — Paired t-test (Pre vs Post, 20 students)
### 1. Aim
Test 2-week program effect pre vs post (20 students).
### 2. Objective
Run `Data` > `Data Analysis` > `t-Test: Paired Two Sample for Means` > `OK`; Var1 `$B$2:$B$21` pre Var2 `$C$2:$C$21` post Hyp0 Output `$E$2` α0.05; t-2.78095 P0.011907 crit2.093024 reject.
### 3. Software-Tools
Excel ToolPak paired t.
### 4. Core Concepts
- **Paired t:** Definition: same 20 pre/post difference. Purpose: program effect. Key idea: df19. Example: `$B$2:$B$21`/`$C$2:$C$21`. Exam: Hyp0 α0.05 `$E$2`.
- **Agreement:** Definition: p and critical same decision. Purpose: validate. Key idea: 0.011907<0.05 reject; |−2.78095|>2.093024 reject. Example: means 85.4/87.2 corr0.918741. Exam: both agree.
### 5. Important Definitions
> **Paired Two Sample:** `Data` > `Data Analysis` test for `$B$2:$B$21` vs `$C$2:$C$21` Hyp0.
> **df19:** n-1=19. **Rules:** If p<α reject; if |t|>crit reject.
### 6. Concepts to Remember
20 students 2-week; `$B$2:$B$21`/`$C$2:$C$21` Hyp0 `$E$2` α0.05; 85.4/87.2 51.51579/36.06316 20/20 0.918741 df19 t-2.78095 P0.011907 crit2.093024 both reject.
### 7. Input-Dataset
Pre `$B$2:$B$21` post `$C$2:$C$21` 20 students 2-week program. Scores: Not specified in source.
### 8. DETAILED PROCEDURE
1. Enter pre `$B$2:$B$21` post `$C$2:$C$21`. 2. `Data` > `Data Analysis` > `t-Test: Paired Two Sample for Means` > `OK`. 3. Var1 `$B$2:$B$21` Var2 `$C$2:$C$21`. 4. Hypothesized Mean Difference 0. 5. Output `$E$2` Alpha 0.05 > `OK`. 6. Note results → reject.
### 9. WORKFLOW
```text
[Pre B2:B21 Post C2:C21 n20 Hyp0] -> [Data -> Data Analysis -> Paired t OK]
-> [$B$2:$B$21/$C$2:$C$21/$E$2/0.05] -> [t-2.78095 P0.011907 crit2.093024]
-> [P<0.05 & |t|>crit -> reject]
```
### 10. ALGORITHM
1.Start 2.Read pairs 3.Hyp0 α0.05 4.Run to `$E$2` 5.Read t/p/crit 6.Both rules 7.Reject 8.Stop.
### 11. FORMULAS
| Item | Explanation |
|---|---|
| t=d̄/(sd/√n) | → -2.78095; df19; P0.011907<0.05 reject; |t|>2.093024 reject |
```text
t=mean_diff/(sd_diff/SQRT(n)); df=20-1=19
If P<0.05 reject; If ABS(t)>crit reject
```
### 12. PARAMETERS
| Parameter | Value |
|---|---|
| Context | 20 students pre/post 2-week program |
| Path | `Data` > `Data Analysis` > `t-Test: Paired Two Sample for Means` > `OK` |
| Var1/Var2/Hyp/Out/α | `$B$2:$B$21` / `$C$2:$C$21` / 0 / `$E$2` / 0.05 |
| Mean/Var | 85.4/87.2 / 51.51579/36.06316 |
| Obs/Corr/df | 20/20 / 0.918741 / 19 |
| t/P two-tail/crit | -2.78095 / 0.011907 / 2.093024 |
### 13. OUTPUT
Mean 85.4/87.2 var 51.51579/36.06316 obs20/20 corr0.918741 df19 t-2.78095 P0.011907 crit2.093024.
### 14. RESULT INTERPRETATION
- **H0:** Diff=0 no effect. **H1:** Diff≠0 significant. **Statistic:** -2.78095 df19. **p:** 0.011907. **Alpha:** 0.05. **Critical:** 2.093024. **Rule:** If p<α reject; if |t|>crit reject. **Decision:** 0.011907<0.05 reject; 2.78095>2.093024 reject; agree.
### 15. RESULT
P0.011907<0.05 and |t|>crit → reject H0; significant difference 85.4 vs 87.2.
### 16. VIVA
**Q1[Basic]:** Aim? **A:** 2-week program pre/post n20.
**Q2[Practical]:** Ranges? **A:** `$B$2:$B$21` pre `$C$2:$C$21` post.
**Q3[Practical]:** Hyp/Out/α? **A:** 0/`$E$2`/0.05.
**Q4[Practical]:** Path? **A:** `Data` > `Data Analysis` > `t-Test: Paired Two Sample for Means` > `OK`.
**Q5[Output]:** Mean/var? **A:** 85.4/87.2 51.51579/36.06316.
**Q6[Output]:** Obs/corr/df? **A:** 20/20 0.918741 19.
**Q7[Formula]:** t/P/crit? **A:** -2.78095/0.011907/2.093024.
**Q8[Conceptual]:** df? **A:** 20-1=19.
**Q9[Conceptual]:** Agree? **A:** P<0.05 and |t|>crit both reject.
**Q10[Troubleshooting]:** Swapped? **A:** Sign flips, two-tail same; keep Var1 pre.
### 17. EXAM QUESTIONS
**Very Important:** Interpret -2.78095/0.011907/2.093024 with `$B$2:$B$21`/`$C$2:$C$21` Hyp0 `$E$2` α0.05; prove agreement. **Important:** Why df19? Means/corr? Steps. **Additional:** Hyp0 meaning?
### 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---|---|---|
| Unpaired | Ignore same 20 | Pick Paired Two Sample |
| Swapped | Mix pre/post | `$B$2:$B$21` pre `$C$2:$C$21` post |
| Hyp blank | Forget 0 | Set 0; α0.05 `$E$2` |
| One-tail | Wrong col | Use two-tail 0.011907/2.093024 |
### 19. CHECKLIST
- [ ] `$B$2:$B$21`/`$C$2:$C$21` Hyp0 `$E$2` α0.05; 85.4/87.2 51.51579/36.06316 20/20 0.918741 df19; -2.78095 0.011907 2.093024; both reject.
### 20. QUICK REVISION
`$B$2:$B$21`/`$C$2:$C$21` Hyp0 `$E$2` α0.05 →85.4/87.2 t-2.78095 P0.011907 crit2.093024 reject agree.
---
## EXP 4(iv) — One-Way ANOVA (Tensile, 3 Tests)
### 1. Aim
One-way ANOVA for 3 tensile tests mean difference.
### 2. Objective
Enable `File` > `Options` > `Add-ins` > `Manage Excel Add-ins` > `Go` > check `Analysis ToolPak` > `OK`; run `Data` > `Analysis group` > `Data Analysis` > `ANOVA: Single Factor`; Input `$A$1:$C$9` Columns Labels α0.05 Out `$F$1`; F0.00121 crit3.4668 p0.99879 fail to reject.
### 3. Software-Tools
Excel ToolPak `ANOVA: Single Factor` (one-way); refs `Two-Factor With/Without Replication`.
### 4. Core Concepts
- **One-way:** Definition: one factor 3 groups. Purpose: Test1/2/3 differ? Key idea: Total=Between+Within. Example: `$A$1:$C$9` Columns Labels. Exam: α0.05 `$F$1`.
- **F decision:** Definition: F vs crit p vs α. Purpose: H0 equal. Key idea: 0.00121<3.4668 0.99879>0.05 fail. Example: 865.625/866.25/862.5 n8. Exam: both give same.
### 5. Important Definitions
> **Single Factor:** `Data` > `Data Analysis` one-way for `$A$1:$C$9`.
> **SS/df/MS:** Between 64.5833/2/32.2917 Within 559209/21/26629 Total 559274/23.
> **Rule:** If p<α reject; if F>Fcrit reject.
### 6. Concepts to Remember
Enable path above; `$A$1:$C$9` (verify screenshot) Columns Labels α0.05 `$F$1`; n8 each 865.625/22153.1 866.25/28626.8 862.5/29107.1; Between64.5833/2/32.2917 Within559209/21/26629 Total559274/23 F0.00121 crit3.4668 p0.99879(text0.998) fail to reject.
### 7. Input-Dataset
Tensile 3 tests `$A$1:$C$9` labels first row n8 each. Values: Not specified in source.
### 8. DETAILED PROCEDURE
1. Enable via `File` > `Options` > `Add-ins` > `Manage Excel Add-ins` > `Go` > check `Analysis ToolPak` > `OK`. 2. Data `$A$1:$C$9`. 3. `Data` > `Analysis group` > `Data Analysis` > `ANOVA: Single Factor` > `OK`. 4. Input `$A$1:$C$9` `Grouped By` > `Columns` check `Labels in first row` Alpha0.05 Output `$F$1` > `OK`.
### 9. WORKFLOW
```text
[$A$1:$C$9 Labels] -> [File->Options->Add-ins->Go->ToolPak]
-> [Data->Analysis group->Data Analysis->Single Factor]
-> [Input $A$1:$C$9 Columns 0.05 $F$1] -> [F0.00121<3.4668 p0.99879>0.05 fail]
```
### 10. ALGORITHM
1.Start 2.Enable ToolPak 3.Read `$A$1:$C$9` Columns Labels 4.α0.05 `$F$1` 5.Run 6.MS=SS/df F=MSB/MSW 7.Compare 8.Fail 9.Stop.
### 11. FORMULAS
| Formula | Explanation |
|---|---|
| MS=SS/df | 32.2917=64.5833/2; 26629=559209/21 |
| F=MSB/MSW; Total=Sum | 0.00121=32.2917/26629; 559274≈64.5833+559209; 23=2+21; If p<α/F>Fcrit reject |
```text
MS=SS/df; F=MS_Between/MS_Within; If p<0.05 reject; If F>Fcrit reject
```
### 12. PARAMETERS
| Parameter | Value |
|---|---|
| Enable | `File` > `Options` > `Add-ins` > `Manage Excel Add-ins` > `Go` > check `Analysis ToolPak` > `OK` |
| Run | `Data` > `Analysis group` > `Data Analysis` > `ANOVA: Single Factor` |
| Input/Group/Labels/α/Out | `$A$1:$C$9` / Columns / checked / 0.05 / `$F$1` |
| n/avg/var | 8 each; 865.625/22153.1; 866.25/28626.8; 862.5/29107.1 |
| Between/Within/Total | 64.5833/2/32.2917; 559209/21/26629; 559274/23 |
| F/crit/p | 0.00121 / 3.4668 / 0.99879 (text 0.998) |
### 13. OUTPUT
SUMMARY n8 avg865.625/866.25/862.5 var22153.1/28626.8/29107.1; ANOVA Between64.5833/2/32.2917 Within559209/21/26629 Total559274/23 F0.00121 crit3.4668 p0.99879.
### 14. RESULT INTERPRETATION
- **H0:** Means equal. **H1:** ≥1 differs. **Statistic:** F0.00121. **p:** 0.99879 (text0.998). **Alpha:** 0.05. **Critical:** 3.4668. **Rule:** If p<α reject; if F>Fcrit reject. **Decision:** F<crit p>α fail to reject.
### 15. RESULT
F0.00121<3.4668 p0.99879>0.05 fail to reject; means not significantly different.
### 16. VIVA
**Q1[Basic]:** Use? **A:** 3 tensile means one factor.
**Q2[Practical]:** Enable? **A:** `File` > `Options` > `Add-ins` > `Manage Excel Add-ins` > `Go` > check `Analysis ToolPak` > `OK`.
**Q3[Practical]:** Run? **A:** `Data` > `Analysis group` > `Data Analysis` > `ANOVA: Single Factor`.
**Q4[Practical]:** Input? **A:** `$A$1:$C$9` Columns Labels α0.05 `$F$1`.
**Q5[Output]:** Avg/n? **A:** 865.625/866.25/862.5 n8.
**Q6[Output]:** Var? **A:** 22153.1/28626.8/29107.1.
**Q7[Formula]:** SS/df/MS? **A:** 64.5833/2/32.2917 559209/21/26629 559274/23.
**Q8[Output]:** F/crit/p? **A:** 0.00121/3.4668/0.99879(text0.998).
**Q9[Conceptual]:** Rule? **A:** If p<α or F>Fcrit reject.
**Q10[Conceptual]:** Decision? **A:** Fail to reject not different.
### 17. EXAM QUESTIONS
**Very Important:** Run `$A$1:$C$9` Columns Labels α0.05 `$F$1` interpret 0.00121/3.4668/0.99879; H0/H1. **Important:** Enable steps; Between/Within. **Additional:** Why both agree?
### 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---|---|---|
| Wrong type | Pick Two-Factor | Pick `ANOVA: Single Factor` |
| Wrong range | Not `$A$1:$C$9` | Verify screenshot `$A$1:$C$9` |
| Rows | Default | `Grouped By` > `Columns` + Labels |
| p confusion | 0.998 vs0.99879 | Both >0.05 same decision |
### 19. CHECKLIST
- [ ] Enabled; `Data` > `Analysis group` > `Data Analysis` > `Single Factor`; `$A$1:$C$9` Columns Labels α0.05 `$F$1`; verified table; fail to reject.
### 20. QUICK REVISION
`$A$1:$C$9` Columns Labels α0.05 `$F$1` →F0.00121<3.4668 p0.99879>0.05 fail to reject.
---
## EXP 4(v) — Two-Way ANOVA (Diet/Exercise/Weight, Five Men)
### 1. Aim
Two-way ANOVA with replication for diet/exercise/weight loss (five men).
### 2. Objective
Run `Data` > `Data Analysis` > `ANOVA: Two-Factor With Replication`; Input A2:D12 Rows per sample5 Alpha0.05 Output G1.
### 3. Software-Tools
Excel ToolPak `ANOVA: Two-Factor With Replication` (also `Without Replication` / `Single Factor` options).
### 4. Core Concepts
- **Two-way with replication:** Definition: two factors + replicates. Purpose: diet intake/exercise/weight loss for five men. Key idea: Rows per sample5. Example: A2:D12 G1. Exam: α0.05.
- **Vs one-way:** Definition: Single Factor one-way vs Two-Factor With/Without Replication two-way. Purpose: choose correctly. Key idea: replication needs Rows per sample. Example: 5 here. Exam: path `Data` > `Data Analysis`.
### 5. Important Definitions
> **Two-Factor With Replication:** ToolPak two-way with replicates; here Input A2:D12 Rows per sample5 Alpha0.05 Output G1.
> **Rows per sample 5:** Replicates per cell for five men data.
### 6. Concepts to Remember
Diet/exercise/weight five men; `ANOVA: Two-Factor With Replication` Input A2:D12 Rows5 Alpha0.05 Output G1.
### 7. Input-Dataset
Diet intake/exercise/weight loss for five men in A2:D12. Values: Not specified in source.
### 8. DETAILED PROCEDURE
1. Data A2:D12. 2. `Data` > `Data Analysis` > `ANOVA: Two-Factor With Replication` > `OK`. 3. Input Range A2:D12. 4. Rows per sample5. 5. Alpha0.05 Output G1 > `OK`.
### 9. WORKFLOW
```text
[A2:D12 diet/exercise/weight 5 men] -> [Data->Data Analysis->Two-Factor With Replication]
-> [Input A2:D12 Rows5 Alpha0.05 Output G1] -> [OK]
```
### 10. ALGORITHM
1.Start 2.Read A2:D12 3.Set Rows5 α0.05 G1 4.Run With Replication 5.Stop.
### 11. FORMULAS
| Item | Explanation |
|---|---|
| Two-way F (row/col/interaction) | Each MS/ MSE; If p<α reject H0 |
```text
F_row=MS_row/MSE; F_col=MS_col/MSE; F_int=MS_int/MSE
If p<0.05 reject H0
```
### 12. PARAMETERS
| Parameter | Value |
|---|---|
| Context | diet intake/exercise/weight loss five men |
| Tool | `Data` > `Data Analysis` > `ANOVA: Two-Factor With Replication` |
| Input/Rows/α/Out | A2:D12 / 5 / 0.05 / G1 |
| F/p/crit | Not specified in source |
### 13. OUTPUT
ANOVA table at G1 for A2:D12. Numbers: Not specified in source.
### 14. RESULT INTERPRETATION
- **H0:** No row / column / interaction effects. **H1:** Significant effect exists. **Statistic:** F row/col/interaction (Not specified in source). **p:** Not specified in source. **Alpha:** 0.05. **Critical:** Not specified in source. **Rule:** If p<α reject H0. **Decision:** Apply per source output; Source Note: values not given, do not invent.
### 15. RESULT
Two-way ANOVA with replication executed for A2:D12 (Rows5 α0.05 G1); interpret per output using If p<α reject H0. Values: Not specified in source.
### 16. VIVA
**Q1[Basic]:** Aim? **A:** Two-way diet/exercise/weight five men.
**Q2[Practical]:** Tool? **A:** `ANOVA: Two-Factor With Replication`.
**Q3[Practical]:** Path? **A:** `Data` > `Data Analysis`.
**Q4[Practical]:** Input/Rows? **A:** A2:D12 Rows per sample5.
**Q5[Practical]:** α/Out? **A:** 0.05/G1.
**Q6[Conceptual]:** With vs Without? **A:** With needs Rows per sample.
**Q7[Conceptual]:** H0? **A:** No row/col/interaction effect.
**Q8[Conceptual]:** Rule? **A:** If p<α reject H0.
**Q9[Troubleshooting]:** Wrong type? **A:** Must pick With Replication not Single Factor.
**Q10[Basic]:** Data? **A:** Diet intake/exercise/weight loss five men.
### 17. EXAM QUESTIONS
**Very Important:** Steps A2:D12 Rows5 α0.05 G1; H0/H1. **Important:** With vs Without Replication; Rows per sample meaning. **Additional:** Single vs Two-factor choice?
### 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---|---|---|
| Wrong ANOVA | Pick Single/Without | Pick `Two-Factor With Replication` |
| Wrong Rows | Not 5 | Set Rows per sample5 |
| Wrong range/out | Not A2:D12/G1 | Use A2:D12 G1 α0.05 |
### 19. CHECKLIST
- [ ] A2:D12; `Data` > `Data Analysis` > `Two-Factor With Replication`; Rows5 α0.05 G1; If p<α rule.
### 20. QUICK REVISION
A2:D12 Rows5 α0.05 G1 via `Data` > `Data Analysis` > `ANOVA: Two-Factor With Replication`; If p<α reject H0.

# EXP 5 — PERFORM DATA PRE-PROCESSING OPERATIONS: I) HANDLING MISSING DATA, II) NORMALIZATION

## 1. Aim
To perform **data pre-processing operations** in Excel: **I) Handling Missing Data** and **II) Normalization**, strictly as per source practical record.

## 2. Objective
- Identify **columns with missing data**.
- Apply **missing data handling** options: **delete rows with missing data**, **impute with mean/median/mode**, **regression imputation**.
- Identify **numerical columns** for normalization.
- Apply **normalization** methods: **min-max**, **z-score**, **decimal scaling**.
- Use Excel formulas and `XLMINER → Transform → Missing data handling` as per source.

## 3. Software-Tools
- **Microsoft Excel** — formulas and worksheet operations.
- **XLMINER add-in** — `XLMINER → Transform → Missing data handling`.
> Source Note: Excel version, XLMINER version, and dataset filename are **Not specified in source**.

## 4. Core Concepts

### Concept 1 — Handling Missing Data
- **Definition:** Process of identifying **columns with missing data** and applying **delete rows**, **impute with mean/median/mode of column**, or **regression imputation**.
- **Purpose:** To prepare dataset for analysis by addressing blank entries.
- **Key idea:** Replace blanks or remove incomplete rows before further processing.
- **Example:** If `A2` is blank, replace it with `AVERAGE(A:A)` using `=IF(ISBLANK(A2),AVERAGE(A:A),A2)` — per source.
- **Important exam point:** Mean-imputation formula syntax and XLMINER path `XLMINER → Transform → Missing data handling`.

### Concept 2 — Normalization
- **Definition:** Scaling of **numerical columns (height, weight, age)** per source.
- **Purpose:** To bring numerical columns to a common scale for analysis.
- **Key idea:** Three methods listed in source: **min-max (scales smallest to 0, largest to 1)**, **z-score (mean 0, std dev 1)**, **decimal scaling (largest decimal place is 2 — per source)**.
- **Example:** Min-max normalization of `A2` using `=(A2-MIN(A:A))/(MAX(A:A)-MIN(A:A))` — per source.
- **Important exam point:** Min-max scales smallest to **0** and largest to **1**; z-score is **mean 0, std dev 1**; decimal scaling note must be reproduced as in source.

## 5. Important Definitions
> **Missing data handling:** Identifying columns with missing data and applying delete rows with missing data, impute with mean/median/mode of column, or regression imputation (more sophisticated).
> **Mean-imputation:** Replacing a blank cell with the column average, per source formula `=IF(ISBLANK(A2),AVERAGE(A:A),A2)`.
> **Normalization:** Scaling numerical columns such as height, weight, age using min-max, z-score, or decimal scaling.
> **Min-max normalization:** Method that scales smallest value to 0 and largest value to 1.
> **Z-score normalization:** Method described in source as mean 0, std dev 1.
> **Decimal scaling:** Method described in source as largest decimal place is 2. Source Note: exact meaning/context not elaborated in source; reproduce as-is.

## 6. Concepts to Remember
- **Missing data** must first be identified at **column level**.
- Options order in source: **delete rows**, **impute with mean/median/mode**, **regression imputation**.
- **Regression imputation** is described only as **more sophisticated** — Source Note: no steps/formula in source.
- **Normalization** applies to **numerical columns** — source examples: **height, weight, age**.
- Memorize two formulas exactly for exam.
- **XLMINER** is alternative route for missing data handling only — per source.

## 7. Input-Dataset
- Excel dataset containing columns with **missing data** (blank cells).
- **Numerical columns** including **height, weight, age** for normalization.
- Cell reference in source formulas: `A2` and column range `A:A`.
> Source Note: Dataset name, row count, and cell values are **Not specified in source**. Do not invent data.

## 8. DETAILED PROCEDURE
1. Open dataset in **Excel**.
2. **I) HANDLING MISSING DATA:**
   1. Identify **columns with missing data** by scanning for blank cells.
   2. Choose one option per source:
      - **Delete rows with missing data**, OR
      - **Impute with mean/median/mode of column**, OR
      - **Regression imputation (more sophisticated)**.
   3. For mean-imputation via formula, in a new cell enter:
      - `=IF(ISBLANK(A2),AVERAGE(A:A),A2)`
   4. OR via add-in: click `XLMINER → Transform → Missing data handling` and follow dialog.
3. **II) NORMALIZATION:**
   1. Identify **numerical columns (height, weight, age)**.
   2. Choose method per source: **min-max**, **z-score**, **decimal scaling**.
   3. For min-max via formula, in a new cell enter:
      - `=(A2-MIN(A:A))/(MAX(A:A)-MIN(A:A))`
> Source Note: Exact dialog options/steps inside XLMINER and formulas for median/mode, regression imputation, z-score, decimal scaling are **Not specified in source**.

## 9. WORKFLOW
```text
Open Dataset
   |
   +--> Identify columns with missing data
   |       |
   |       +--> Delete rows with missing data
   |       +--> Impute with mean/median/mode
   |       |       e.g., =IF(ISBLANK(A2),AVERAGE(A:A),A2)
   |       +--> Regression imputation (more sophisticated)
   |       OR via XLMINER -> Transform -> Missing data handling
   |
   +--> Identify numerical columns (height, weight, age)
           |
           +--> min-max (smallest to 0, largest to 1)
           |       e.g., =(A2-MIN(A:A))/(MAX(A:A)-MIN(A:A))
           +--> z-score (mean 0, std dev 1)
           +--> decimal scaling (largest decimal place is 2 - per source)
```

## 10. ALGORITHM or Operational Workflow
1. **Input** Excel column with blanks / numerical column.
2. **If** handling missing data:
   - Detect `ISBLANK(A2)` = TRUE/FALSE.
   - If TRUE, return `AVERAGE(A:A)`; else return `A2`.
   - OR delete row; OR regression imputation per source.
3. **If** normalization (min-max):
   - Compute `MIN(A:A)` and `MAX(A:A)`.
   - Compute `(A2-MIN)/(MAX-MIN)`.
4. **Output** imputed value / normalized value in new cell.
5. Copy formula down column as needed. Source Note: fill-down step is standard Excel practice; not explicitly stated in source summary.

## 11. FORMULAS
| Purpose | Formula | Meaning in Source |
|---|---|---|
| Mean-imputation | `=IF(ISBLANK(A2),AVERAGE(A:A),A2)` | If A2 blank, use column mean; else keep A2 |
| Min-max normalization | `=(A2-MIN(A:A))/(MAX(A:A)-MIN(A:A))` | Scale A2 to 0–1 range |

**Syntax explanation:**

```excel
=IF(ISBLANK(A2),AVERAGE(A:A),A2)
```
- `ISBLANK(A2)` — checks if **A2 is blank**.
- `AVERAGE(A:A)` — **mean of column A**.
- `IF(...)` — if blank, return column mean; otherwise return original `A2`.

```excel
=(A2-MIN(A:A))/(MAX(A:A)-MIN(A:A))
```
- `MIN(A:A)` — **smallest value** in column A.
- `MAX(A:A)` — **largest value** in column A.
- Numerator `A2-MIN` — distance from minimum.
- Denominator `MAX-MIN` — total range.
- Result scales smallest to **0**, largest to **1** per source.

> Source Note: No formulas given in source for **median/mode imputation**, **regression imputation**, **z-score**, or **decimal scaling**.

## 12. PARAMETERS
| Parameter | Setting / Meaning in Source |
|---|---|
| `A2` | Example cell to check/normalize |
| `A:A` | Entire column A reference for `AVERAGE`, `MIN`, `MAX` |
| `ISBLANK` | Test for missing data |
| `AVERAGE` | Mean of column for imputation |
| `MIN` / `MAX` | Minimum / maximum for min-max |
| Median / Mode value | Imputation alternative; value definition **Not specified in source** |
| Regression imputation model | Described only as more sophisticated; **Not specified in source** |
| Z-score mean / std dev | **0** / **1** per source; formula **Not specified in source** |
| Decimal scaling place | **2** per source; formula **Not specified in source** |
| Numerical columns | **height, weight, age** |

## 13. OUTPUT
- Imputed column where blanks replaced, or dataset with rows deleted.
- Normalized column with scaled values (for min-max: range **0 to 1**).
> Source Note: Output location/new worksheet details for Exp 5 are **Not specified in source**.

## 14. RESULT INTERPRETATION
- If formula returns `AVERAGE(A:A)`, then `A2` was blank and **mean-imputation** was applied.
- If formula returns `A2`, then no missing data in that cell.
- If min-max result = **0**, it was the smallest value; if **1**, it was the largest value.
- Z-score interpretation per source: centered at **mean 0, std dev 1**; no further thresholds in source.

## 15. RESULT
Data pre-processing operations for **handling missing data** and **normalization** were performed using Excel formulas and `XLMINER → Transform → Missing data handling` as per source record.

## 16. VIVA
**Basic:**
- Q: What are the two parts of Exp 5? A: **I) Handling missing data, II) Normalization**.
- Q: What is the first step in handling missing data? A: **Identify columns with missing data**.

**Practical:**
- Q: What is the XLMINER path for missing data handling? A: `XLMINER → Transform → Missing data handling`.
- Q: Which numerical columns are named in source for normalization? A: **height, weight, age**.
- Q: How do you delete missing data per source? A: **Delete rows with missing data**.

**Formula:**
- Q: Write the mean-imputation formula from source. A: `=IF(ISBLANK(A2),AVERAGE(A:A),A2)`.
- Q: What does `ISBLANK(A2)` check? A: Whether **A2 is blank**.
- Q: What does `AVERAGE(A:A)` compute? A: **Mean of column A**.
- Q: Write the min-max formula from source. A: `=(A2-MIN(A:A))/(MAX(A:A)-MIN(A:A))`.
- Q: What do `MIN(A:A)` and `MAX(A:A)` represent? A: **Smallest and largest values** in column A.

**Conceptual:**
- Q: What are the three missing-data options in source? A: **Delete rows, impute with mean/median/mode, regression imputation**.
- Q: How is regression imputation described? A: As **more sophisticated**; no further detail in source.
- Q: What are the three normalization methods? A: **Min-max, z-score, decimal scaling**.

**Output:**
- Q: What does min-max do to smallest and largest values? A: Scales smallest to **0**, largest to **1**.

**Troubleshooting:**
- Q: If source gives no formula for z-score/decimal scaling, what should you answer in exam? A: State definition as in source and add **Source Note: formula not specified in source**.

## 17. EXAM QUESTIONS
**Very Important:**
- Explain handling missing data options with mean-imputation formula.
- Explain normalization methods with min-max formula and 0–1 scaling.
- Write and explain `=IF(ISBLANK(A2),AVERAGE(A:A),A2)` and `=(A2-MIN(A:A))/(MAX(A:A)-MIN(A:A))`.

**Important:**
- What is the XLMINER path for missing data handling?
- Which columns are normalized? Name min-max vs z-score outcomes.
- What is regression imputation as per record?

**Additional:**
- What is decimal scaling per source note?
- Differentiate delete-rows vs impute.

## 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---|---|---|
| Formula returns error / wrong column | Used wrong range instead of `A:A` / `A2` | Use exact source references `A2` and `A:A` |
| Blanks remain after imputation | Checked wrong column; did not identify columns with missing data first | First identify columns with missing data, then apply formula/path |
| Normalization applied to non-numeric column | Did not identify numerical columns (height, weight, age) | Restrict to numerical columns per source |
| Using invented z-score/decimal formula | Source gives no formula | Write Source Note: not specified; give only mean 0/std 1 and place 2 |
| Missing XLMINER step | Forgetting alternative path | Recall `XLMINER → Transform → Missing data handling` |

## 19. CHECKLIST
- [ ] Identified columns with missing data
- [ ] Applied delete / mean-median-mode / regression option
- [ ] Wrote `=IF(ISBLANK(A2),AVERAGE(A:A),A2)` correctly
- [ ] Noted `XLMINER → Transform → Missing data handling` path
- [ ] Identified height, weight, age for normalization
- [ ] Wrote `=(A2-MIN(A:A))/(MAX(A:A)-MIN(A:A))` correctly
- [ ] Recalled min-max 0–1, z-score mean 0/std 1, decimal place 2 per source

## 20. QUICK REVISION
- Missing: **identify columns → delete / mean-median-mode / regression**.
- Formula: `=IF(ISBLANK(A2),AVERAGE(A:A),A2)`; Path: `XLMINER → Transform → Missing data handling`.
- Normalize: **height, weight, age**; **min-max 0–1**, **z-score mean 0 std 1**, **decimal place 2**.
- Formula: `=(A2-MIN(A:A))/(MAX(A:A)-MIN(A:A))`.

# EXP 6 — DIMENSIONALITY REDUCTION USING PCA, KPCA & SVD

## 1. Aim
To perform **dimensionality reduction** using **PCA**, **KPCA** and **SVD** in Excel as per source practical record.

## 2. Objective
- Open dataset in Excel.
- Perform **PCA** via `Data → Data Analysis → Principal Component Analysis → OK`.
- Perform **KPCA** via XLSTAT plugin using `XLSTAT → Data Analysis → Kernel PCA → OK` with data range + kernel type.
- Perform **SVD** via `Data → Data Analysis → Singular Value Decomposition → OK`.
- Obtain output in **new worksheet** for each technique.

## 3. Software-Tools
- **Microsoft Excel** — `Data → Data Analysis`.
- **XLSTAT plugin** — required for KPCA per source: `XLSTAT → Data Analysis`.
> Source Note: Excel ToolPak has no native PCA/KPCA/SVD entries — record describes them as dialog options (likely via add-ins); do not correct silently, flag as Source Note. Versions and dataset names **Not specified in source**.

## 4. Core Concepts

### Concept 1 — PCA (Principal Component Analysis)
- **Definition:** Listed in source as **Principal Component Analysis**, used for **dimensionality reduction**; dialog option under `Data → Data Analysis`.
- **Purpose:** Perform dimensionality reduction on dataset; output in new worksheet.
- **Key idea:** Select data range → OK → new worksheet output showing standardized features, covariance, eigenvalues/eigenvectors, scatter.
- **Example:** Source screenshot: **PCA_calculation** workbook with **features A/B/C**, samples, **mean 0.00, std dev 1.00 (standardized)**, covariance blocks **AA/AB/AC, BB/BC/CC**, **eigenvalues λ 1.52/0.48/0.00**, **eigenvectors v columns**, **A vs B scatter**.
- **Important exam point:** Exact menu path and 5-step sequence; screenshot elements.

### Concept 2 — KPCA (Kernel PCA)
- **Definition:** Listed in source as **Kernel PCA**, used for **dimensionality reduction**; requires **Install XLSTAT plugin**.
- **Purpose:** Perform kernel-based dimensionality reduction with kernel type selection.
- **Key idea:** `XLSTAT → Data Analysis → Kernel PCA → OK` → select **data range + kernel type** → OK → new worksheet.
- **Example:** Source screenshot/dialog: **Samples X/Y table**, **Scatter Plot (concentric rings)**, Settings: **Analysis Method Covariance**, **Center in Feature Space**, **Gaussian Kernel Sigma 10.0000**, **Polynomial Kernel Degree 2 Constant 0.0000**.
- **Important exam point:** XLSTAT requirement and kernel-type selection step distinguishes KPCA from PCA.

### Concept 3 — SVD (Singular Value Decomposition)
- **Definition:** Listed in source as **Singular Value Decomposition**, used for **dimensionality reduction**; dialog option under `Data → Data Analysis`.
- **Purpose:** Perform dimensionality reduction on dataset; output in new worksheet.
- **Key idea:** Same 5-step pattern as PCA but select **Singular Value Decomposition**.
- **Example:** Source gives steps only; no screenshot details for SVD — Source Note.
- **Important exam point:** Exact menu path `Data → Data Analysis → Singular Value Decomposition → OK`.

**Required Comparison Table (source-supported only):**
| Feature | PCA | KPCA | SVD |
|---|---|---|---|
| Full Form | **Principal Component Analysis** | **Kernel PCA** | **Singular Value Decomposition** |
| Purpose | Dimensionality reduction (per title) | Dimensionality reduction (per title) | Dimensionality reduction (per title) |
| Type | **Not specified in source** | Kernel-based; requires kernel type selection | **Not specified in source** |
| Input | Dataset in Excel; select data range | Dataset; select data range + kernel type; XLSTAT plugin required | Dataset in Excel; select data range |
| Output | New worksheet; per screenshot: standardized A/B/C, mean 0.00/std 1.00, covariance, eigenvalues 1.52/0.48/0.00, eigenvectors, A vs B scatter | New worksheet; per screenshot: Samples X/Y, concentric-rings scatter, Covariance method, Center in Feature Space, Gaussian Sigma 10.0000, Polynomial Degree 2 Constant 0.0000 | New worksheet |
| Important Point | Path `Data → Data Analysis → Principal Component Analysis → OK` | Path `XLSTAT → Data Analysis → Kernel PCA → OK`; install XLSTAT | Path `Data → Data Analysis → Singular Value Decomposition → OK` |

## 5. Important Definitions
> **PCA — Principal Component Analysis:** Dimensionality reduction option selected via `Data → Data Analysis → Principal Component Analysis → OK` with output in new worksheet.
> **KPCA — Kernel PCA:** Dimensionality reduction option selected via `XLSTAT → Data Analysis → Kernel PCA → OK` after installing XLSTAT plugin, with data range + kernel type selection.
> **SVD — Singular Value Decomposition:** Dimensionality reduction option selected via `Data → Data Analysis → Singular Value Decomposition → OK` with output in new worksheet.
> Source Note: Excel ToolPak has no native PCA/KPCA/SVD entries — record describes them as dialog options (likely via add-ins).

## 6. Concepts to Remember
- All three are grouped under **dimensionality reduction**.
- **PCA:** 5 steps; `Data → Data Analysis`.
- **KPCA:** 7 steps; requires **Install XLSTAT plugin**; uses `XLSTAT → Data Analysis`; needs **kernel type**.
- **SVD:** 5 steps; `Data → Data Analysis`.
- Output always in **new worksheet**.
- Memorize screenshot values only as listed; do not invent additional numbers.

## 7. Input-Dataset
- **PCA:** Dataset opened in Excel with **features A/B/C** and **samples** per screenshot.
- **KPCA:** Dataset with **Samples X/Y table** per screenshot; requires **kernel type** selection.
- **SVD:** **Open dataset in Excel**; select data range.
> Source Note: Actual data values, file names, row counts are **Not specified in source** beyond screenshot labels.

## 8. DETAILED PROCEDURE
**PCA:**
1. Open dataset in **Excel**.
2. Click `Data → Data Analysis`.
3. Select `Principal Component Analysis → OK`.
4. Select **data range** `→ OK`.
5. Output in **new worksheet**.

**KPCA:**
1. Open dataset.
2. Install **XLSTAT plugin**.
3. Click `XLSTAT → Data Analysis`.
4. Select `Kernel PCA → OK`.
5. Select **data range + kernel type**.
6. Click `OK`.
7. Output in **new worksheet**.

**SVD:**
1. Open dataset.
2. Click `Data → Data Analysis`.
3. Select `Singular Value Decomposition → OK`.
4. Select **data range** `→ OK`.
5. Output in **new worksheet**.

> Source Note: Excel ToolPak has no native PCA/KPCA/SVD entries — record describes them as dialog options (likely via add-ins).

## 9. WORKFLOW
```text
Open dataset in Excel
   |
   +-- PCA: Data -> Data Analysis -> Principal Component Analysis -> OK
   |         -> Select data range -> OK -> Output in new worksheet
   |         [A/B/C, mean 0.00, std 1.00, covariance AA/AB/AC/BB/BC/CC,
   |          eigenvalues 1.52/0.48/0.00, eigenvectors, A vs B scatter]
   |
   +-- KPCA: Install XLSTAT plugin
   |         -> XLSTAT -> Data Analysis -> Kernel PCA -> OK
   |         -> Select data range + kernel type -> OK
   |         -> Output in new worksheet
   |         [Samples X/Y, concentric-rings scatter, Covariance,
   |          Center in Feature Space, Gaussian Sigma 10.0000,
   |          Polynomial Degree 2 Constant 0.0000]
   |
   +-- SVD: Data -> Data Analysis -> Singular Value Decomposition -> OK
             -> Select data range -> OK -> Output in new worksheet
```

## 10. ALGORITHM or Operational Workflow
1. **Input** dataset.
2. **If PCA:** `Data → Data Analysis → Principal Component Analysis → OK` → select range → `OK`.
3. **If KPCA:** ensure **XLSTAT installed** → `XLSTAT → Data Analysis → Kernel PCA → OK` → select range + kernel type → `OK`.
4. **If SVD:** `Data → Data Analysis → Singular Value Decomposition → OK` → select range → `OK`.
5. **Output** to **new worksheet**; verify per screenshot elements for PCA/KPCA.
6. **Stop**.

## 11. FORMULAS
| Purpose | Formula in Source |
|---|---|
| PCA | No formulas in source |
| KPCA | No formulas in source |
| SVD | No formulas in source |

```text
Source Note - Exp 6: No formulas in source.
Only values shown are screenshot outputs:
PCA: mean 0.00, std dev 1.00, eigenvalues 1.52 / 0.48 / 0.00
KPCA: Gaussian Sigma 10.0000, Polynomial Degree 2 Constant 0.0000
Do not derive or invent equations.
```

**Syntax explanation:** Not applicable — source records only dialog steps and screenshot values, no Excel formulas.

## 12. PARAMETERS
| Parameter | Meaning / Setting in Source |
|---|---|
| Data range | Input selection for PCA/KPCA/SVD; exact range **Not specified in source** |
| Kernel type | Required input for KPCA; specific choice **Not specified in source** beyond dialog showing Gaussian/Polynomial settings |
| Analysis Method | **Covariance** (KPCA screenshot) |
| Center in Feature Space | Checked/enabled per KPCA screenshot; Source Note: exact checkbox state wording per screenshot |
| Gaussian Kernel Sigma | **10.0000** per screenshot |
| Polynomial Kernel Degree | **2** per screenshot |
| Polynomial Constant | **0.0000** per screenshot |
| Features | **A/B/C** (PCA screenshot) |
| Mean / Std dev | **0.00** / **1.00 (standardized)** (PCA screenshot) |
| Covariance blocks | **AA/AB/AC, BB/BC/CC** labels per screenshot |
| Eigenvalues λ | **1.52 / 0.48 / 0.00** per screenshot |
| Eigenvectors v | Columns per screenshot; values **Not specified in source** |
| Scatter | **A vs B scatter** (PCA); **concentric rings Scatter Plot** (KPCA) |

## 13. OUTPUT
- **PCA:** Output in **new worksheet**; **PCA_calculation** workbook view with standardized features, covariance, eigenvalues/eigenvectors, A vs B scatter.
- **KPCA:** Output in **new worksheet**; Kernel PCA dialog/software view with Samples X/Y, concentric-rings scatter, settings listed above.
- **SVD:** Output in **new worksheet**; details **Not specified in source**.

## 14. RESULT INTERPRETATION
- New worksheet appearance confirms successful execution.
- **PCA screenshot:** mean **0.00** and std dev **1.00** indicates **standardized** features; eigenvalues **1.52/0.48/0.00** and eigenvectors shown; covariance blocks and A vs B scatter visible.
- **KPCA screenshot:** Samples X/Y table plus concentric-rings scatter with Covariance method and Gaussian/Polynomial settings visible.
- **SVD:** Interpretation details **Not specified in source** beyond new-worksheet output.
> Source Note: Do not add textbook interpretation of eigenvalues/variance; not in source.

## 15. RESULT
Dimensionality reduction using **PCA, KPCA & SVD** was performed via described Excel/XLSTAT dialog steps with output in new worksheet, as per source record.

## 16. VIVA
**Basic:**
- Q: What is the full form of PCA? A: **Principal Component Analysis**.
- Q: What is KPCA? A: **Kernel PCA**.
- Q: What is SVD? A: **Singular Value Decomposition**.
- Q: What is the common goal of all three in this experiment? A: **Dimensionality reduction**.

**Practical:**
- Q: What is the PCA menu path? A: `Data → Data Analysis → Principal Component Analysis → OK`, then select data range → `OK`.
- Q: What is the SVD menu path? A: `Data → Data Analysis → Singular Value Decomposition → OK`, then select data range → `OK`.
- Q: What is the KPCA menu path? A: `XLSTAT → Data Analysis → Kernel PCA → OK` after installing XLSTAT plugin.
- Q: What extra input does KPCA need vs PCA? A: **Data range + kernel type**.
- Q: Where is output placed? A: In a **new worksheet** for all three.

**Formula:**
- Q: Are there any formulas to write for Exp 6? A: **No formulas in source**; only dialog steps and screenshot values.

**Conceptual:**
- Q: Why is XLSTAT needed for KPCA? A: Per source, **install XLSTAT plugin** before using XLSTAT tab.
- Q: What Source Note must you add about ToolPak? A: **Excel ToolPak has no native PCA/KPCA/SVD entries — record describes them as dialog options (likely via add-ins)**.

**Output:**
- Q: What does PCA screenshot show? A: **Features A/B/C, mean 0.00, std 1.00, covariance AA/AB/AC/BB/BC/CC, eigenvalues 1.52/0.48/0.00, eigenvectors, A vs B scatter**.
- Q: What does KPCA screenshot show? A: **Samples X/Y, concentric-rings Scatter Plot, Covariance method, Center in Feature Space, Gaussian Sigma 10.0000, Polynomial Degree 2 Constant 0.0000**.

**Troubleshooting:**
- Q: If PCA option not visible under Data Analysis, what to say? A: Add **Source Note: likely requires add-in; record describes it as dialog option**.

## 17. EXAM QUESTIONS
**Very Important:**
- Write steps for PCA, KPCA, SVD with exact menu paths and output location.
- Differentiate PCA vs KPCA inputs (kernel type + XLSTAT).
- Reproduce screenshot elements for PCA and KPCA.

**Important:**
- Full forms: PCA, KPCA, SVD.
- KPCA settings: Covariance, Center in Feature Space, Gaussian Sigma 10.0000, Polynomial Degree 2 Constant 0.0000.
- PCA outputs: standardized mean/std, covariance blocks, eigenvalues/eigenvectors, scatter.

**Additional:**
- State Source Note about Excel ToolPak native entries.
- Number of steps: PCA 5, KPCA 7, SVD 5.

## 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---|---|---|
| Selecting `Data` instead of `XLSTAT` for KPCA | Confusing PCA and KPCA paths | Use `XLSTAT → Data Analysis → Kernel PCA` and install XLSTAT first |
| Forgetting kernel type selection | Missing KPCA step 5 | Select **data range + kernel type** before `OK` |
| Expecting output in same sheet | Ignoring source step | Verify output in **new worksheet** |
| Writing invented PCA/SVD equations | Source has no formulas | State **No formulas in source** |
| Silently correcting ToolPak issue | Overlooking Source Note | Flag: **no native PCA/KPCA/SVD entries; described as dialog options (likely via add-ins)** |
| Mixing screenshot values | Confusing PCA vs KPCA | PCA: 1.52/0.48/0.00; KPCA: Sigma 10.0000, Degree 2 |

## 19. CHECKLIST
- [ ] Opened dataset in Excel
- [ ] PCA: `Data → Data Analysis → Principal Component Analysis → OK` → range → `OK` → new worksheet
- [ ] KPCA: Installed XLSTAT → `XLSTAT → Data Analysis → Kernel PCA → OK` → range + kernel type → `OK` → new worksheet
- [ ] SVD: `Data → Data Analysis → Singular Value Decomposition → OK` → range → `OK` → new worksheet
- [ ] Recalled PCA screenshot values and KPCA settings exactly
- [ ] Added Source Note on ToolPak and No-formulas note

## 20. QUICK REVISION
- **PCA:** `Data → Data Analysis → Principal Component Analysis → OK` → range → `OK` → new sheet.
- **KPCA:** Install XLSTAT → `XLSTAT → Data Analysis → Kernel PCA → OK` → range + kernel type → `OK` → new sheet.
- **SVD:** `Data → Data Analysis → Singular Value Decomposition → OK` → range → `OK` → new sheet.
- PCA shot: **A/B/C, 0.00/1.00, AA/AB/AC/BB/BC/CC, λ 1.52/0.48/0.00, A vs B scatter**.
- KPCA shot: **X/Y, rings scatter, Covariance, Center, Sigma 10.0000, Degree 2 Constant 0.0000**.
- **No formulas in source; ToolPak Source Note required.**

# EXP 7 — PERFORM BIVARIATE AND MULTIVARIATE ANALYSIS

## 1. Aim
To perform **bivariate and multivariate analysis** in Excel as per source practical record.

## 2. Objective
- Open dataset and **identify variables**.
- Choose **appropriate technique**.
- Perform using **corresponding Excel function**.
- Interpret results.
- Distinguish **bivariate (TWO variables)** vs **multivariate (THREE or more variables)**.

## 3. Software-Tools
- **Microsoft Excel** — corresponding Excel function per technique.
> Source Note: Excel version, function names, and dataset name are **Not specified in source** beyond generic steps.

## 4. Core Concepts

### Concept 1 — Bivariate Analysis
- **Definition:** Analysis of relationship between **TWO variables**.
- **Purpose:** To find **patterns, correlations, trends** between two variables.
- **Key idea:** **Bivariate → 2 variables → Relationship**.
- **Example:** Techniques listed: **scatter plots, correlation coefficients, linear regression** — per source.
- **Important exam point:** Always **TWO variables**; three techniques by name.

### Concept 2 — Multivariate Analysis
- **Definition:** Analysis of **THREE or more variables**.
- **Purpose:** To find **patterns not visible individually** when three or more variables interact.
- **Key idea:** **Multivariate → 3+ variables → Patterns not visible individually**.
- **Example:** Techniques listed: **PCA, factor analysis, cluster analysis** — per source.
- **Important exam point:** Always **THREE or more variables**; three techniques by name.

## 5. Important Definitions
> **Bivariate analysis:** Relationship between TWO variables to identify patterns, correlations, trends using scatter plots, correlation coefficients, linear regression.
> **Multivariate analysis:** Analysis of THREE or more variables to identify patterns not visible individually using PCA, factor analysis, cluster analysis.
> **Generic workflow:** Open dataset, identify variables, choose appropriate technique, perform using corresponding Excel function, interpret results.

## 6. Concepts to Remember
- **Bivariate = 2 variables = Relationship (patterns, correlations, trends).**
- **Multivariate = 3+ variables = Patterns not visible individually.**
- Bivariate tools: **scatter plots, correlation coefficients, linear regression**.
- Multivariate tools: **PCA, factor analysis, cluster analysis**.
- Generic 5-step procedure applies to both.

## 7. Input-Dataset
- Excel dataset with variables to identify.
- For bivariate: dataset with **TWO variables**.
- For multivariate: dataset with **THREE or more variables**.
> Source Note: Variable names, values, file name are **Not specified in source**.

## 8. DETAILED PROCEDURE
1. Open dataset.
2. Identify **variables** (check if two vs three or more).
3. Choose **appropriate technique** (bivariate: scatter plots / correlation coefficients / linear regression; multivariate: PCA / factor analysis / cluster analysis).
4. Perform using **corresponding Excel function**.
5. Interpret results.
> Source Note: Specific Excel function names, menu clicks, and dialog options are **Not specified in source** beyond generic wording.

## 9. WORKFLOW
```text
Open dataset
   |
   +--> Identify variables
           |
           +--> Bivariate -> 2 variables -> Relationship
           |       [scatter plots, correlation coefficients, linear regression]
           |       -> Corresponding Excel function -> Interpret results
           |       (patterns, correlations, trends)
           |
           +--> Multivariate -> 3+ variables -> Patterns not visible individually
                   [PCA, factor analysis, cluster analysis]
                   -> Corresponding Excel function -> Interpret results
```

## 10. ALGORITHM or Operational Workflow
1. **Input** dataset.
2. **Count variables:** if **2** → bivariate branch; if **≥3** → multivariate branch.
3. **Select technique** from source list for that branch.
4. **Execute** corresponding Excel function.
5. **Interpret** patterns/correlations/trends (bivariate) or hidden patterns (multivariate).
6. **Stop**.

## 11. FORMULAS
| Purpose | Formula in Source |
|---|---|
| Bivariate | No formulas in source |
| Multivariate | No formulas in source |

```text
Source Note - Exp 7: No formulas in source.
Only technique names are given; corresponding Excel function names not specified.
```

## 12. PARAMETERS
| Parameter | Meaning in Source |
|---|---|
| Number of variables | **2** for bivariate; **3 or more** for multivariate |
| Bivariate techniques | **scatter plots, correlation coefficients, linear regression** |
| Multivariate techniques | **PCA, factor analysis, cluster analysis** |
| Corresponding Excel function | Technique-specific; **Not specified in source** |
| Interpretation focus | **patterns, correlations, trends** (bivariate); **patterns not visible individually** (multivariate) |

## 13. OUTPUT
- Result of corresponding Excel function plus interpretation.
> Source Note: Output location, chart/table format, and example values are **Not specified in source**.

## 14. RESULT INTERPRETATION
- **Bivariate:** Describe relationship between two variables in terms of **patterns, correlations, trends** from scatter/correlation/regression output.
- **Multivariate:** Describe **patterns not visible individually** from PCA/factor/cluster output.
> Source Note: Thresholds and reading rules **Not specified in source**.

## 15. RESULT
Bivariate and multivariate analysis were performed by identifying variables, choosing appropriate technique, using corresponding Excel function, and interpreting results, as per source record.

## 16. VIVA
**Basic:**
- Q: What is bivariate analysis? A: Relationship between **TWO variables**.
- Q: What is multivariate analysis? A: Analysis of **THREE or more variables**.

**Practical:**
- Q: What are generic steps? A: **Open dataset → Identify variables → Choose appropriate technique → Perform using corresponding Excel function → Interpret results**.
- Q: How do you choose technique? A: By **number of variables** and goal.

**Formula:**
- Q: Any formula to write for Exp 7? A: **No formulas in source**; only function concept.

**Conceptual:**
- Q: What does bivariate reveal? A: **Patterns, correlations, trends**.
- Q: What does multivariate reveal? A: **Patterns not visible individually**.
- Q: Name bivariate techniques. A: **Scatter plots, correlation coefficients, linear regression**.
- Q: Name multivariate techniques. A: **PCA, factor analysis, cluster analysis**.
- Q: State the two diagrams. A: **Bivariate→2 variables→Relationship** and **Multivariate→3+ variables**.

**Output:**
- Q: How to interpret bivariate output? A: In terms of **relationship/patterns/correlations/trends** between two variables.

**Troubleshooting:**
- Q: If asked for exact Excel function name, what to answer? A: Add **Source Note: corresponding Excel function not specified in source**.

## 17. EXAM QUESTIONS
**Very Important:**
- Define bivariate vs multivariate with variable count and purpose.
- List techniques for each and 5-step procedure.
- Draw/describe Bivariate→2→Relationship and Multivariate→3+ diagrams.

**Important:**
- How to choose appropriate technique?
- How to interpret results for each type?

**Additional:**
- Why is multivariate needed if bivariate exists? Answer per source: to see **patterns not visible individually**.

## 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---|---|---|
| Calling 3-variable study bivariate | Ignoring count rule | Bivariate = **2 only**; 3+ = multivariate |
| Listing wrong techniques | Mixing branches | Bivariate: **scatter, correlation, regression**; Multivariate: **PCA, factor, cluster** |
| Inventing Excel function names | Source gives generic phrase only | Write **corresponding Excel function — Not specified in source** |
| Skipping identify-variables step | Jumping to technique | Follow 5 steps in order |
| Missing interpretation | Stopping at execution | Always **interpret results** per step 5 |

## 19. CHECKLIST
- [ ] Opened dataset
- [ ] Identified variables (2 vs 3+)
- [ ] Chose appropriate technique from source list
- [ ] Performed using corresponding Excel function
- [ ] Interpreted patterns/correlations/trends or hidden patterns
- [ ] Reproduced both diagrams

## 20. QUICK REVISION
- **Bivariate → 2 variables → Relationship → scatter, correlation, regression → patterns, correlations, trends.**
- **Multivariate → 3+ variables → PCA, factor, cluster → patterns not visible individually.**
- Steps: **Open → Identify → Choose → Excel function → Interpret.**
- **No formulas in source.**

# EXP 8 — APPLY AND EXPLORE VARIOUS PLOTTING FUNCTIONS

## 1. Aim
To apply and explore **various plotting functions** (chart/graph types) in Excel as per source practical record.

## 2. Objective
- Open workbook and **select data**.
- Use `Insert → chart/graph type`.
- Use **Chart Wizard dialog → options**.
- Click **Finish** to create chart/graph.

## 3. Software-Tools
- **Microsoft Excel** — `Insert → chart/graph type`, **Chart Wizard**.
> Source Note: Excel version, chart types, dataset name are **Not specified in source**.

## 4. Core Concepts

### Concept 1 — Plotting Functions / Charts-Graphs
- **Definition:** Creation of **chart/graph** from selected data via **Insert tab**.
- **Purpose:** To visualize data by exploring various plotting functions.
- **Key idea:** **Select data → Insert → chart/graph type → Chart Wizard options → Finish**.
- **Example:** Per source generic: open workbook, select data, `Insert → chart/graph type`, Chart Wizard dialog, `Finish` — no specific chart type named in source.
- **Important exam point:** Exact 5-step sequence and terms **Chart Wizard** and **Finish**.

## 5. Important Definitions
> **Plotting functions:** Various chart/graph types selected via `Insert → chart/graph type` to visualize selected data.
> **Chart Wizard:** Dialog where chart/graph options are set before clicking Finish to create chart/graph.

## 6. Concepts to Remember
- Order: **Open workbook → Select data → Insert → Chart Wizard → Finish**.
- Data must be **selected before** Insert.
- Options are set in **Chart Wizard dialog**.
- Creation completes on **Finish**.

## 7. Input-Dataset
- Excel **workbook** with data to select.
> Source Note: Data content, range, sheet name are **Not specified in source**.

## 8. DETAILED PROCEDURE
1. Open **workbook**.
2. Select **data**.
3. Click `Insert → chart/graph type`.
4. In **Chart Wizard dialog**, set options.
5. Click `Finish` to create **chart/graph**.
> Source Note: Specific chart types and Wizard options are **Not specified in source**.

## 9. WORKFLOW
```text
Open workbook
   |
   +--> Select data
           |
           +--> Insert -> chart/graph type
                   |
                   +--> Chart Wizard dialog -> options
                           |
                           +--> Finish -> chart/graph created
```

## 10. ALGORITHM or Operational Workflow
1. **Input** workbook.
2. **Select** data range.
3. **Invoke** `Insert → chart/graph type`.
4. **Configure** options in **Chart Wizard dialog**.
5. **Confirm** with `Finish`.
6. **Output** chart/graph; **Stop**.

## 11. FORMULAS
| Purpose | Formula in Source |
|---|---|
| Plotting | No formulas in source |

```text
Source Note - Exp 8: No formulas in source.
Plotting is dialog-driven, not formula-driven.
```

## 12. PARAMETERS
| Parameter | Meaning in Source |
|---|---|
| Workbook | File to open; name **Not specified in source** |
| Data selection | Range to plot; exact range **Not specified in source** |
| Chart/graph type | Various plotting functions; specific types **Not specified in source** |
| Chart Wizard options | Dialog options; details **Not specified in source** |
| Finish | Confirmation to create chart/graph |

## 13. OUTPUT
- **Chart/graph** created in workbook.
> Source Note: Placement (same sheet/new sheet) and style are **Not specified in source**.

## 14. RESULT INTERPRETATION
- Successful creation of chart/graph from selected data confirms correct Wizard completion.
> Source Note: Interpretation rules for chart types are **Not specified in source**.

## 15. RESULT
Various plotting functions were applied and explored to create chart/graph via `Insert → chart/graph type` and Chart Wizard with `Finish`, as per source record.

## 16. VIVA
**Basic:**
- Q: What is the aim of Exp 8? A: To **apply and explore various plotting functions**.
- Q: What is created? A: **Chart/graph**.

**Practical:**
- Q: What is step 1? A: **Open workbook**.
- Q: What is step 2? A: **Select data**.
- Q: What is the Insert path? A: `Insert → chart/graph type`.
- Q: Where are options set? A: In **Chart Wizard dialog**.
- Q: How to complete creation? A: Click `Finish`.

**Formula:**
- Q: Any formula for plotting? A: **No formulas in source**.

**Conceptual:**
- Q: Why select data before Insert? A: Per source order, **select data** precedes **Insert**.
- Q: What does Chart Wizard do? A: Provides **options/dialog** before creation.

**Output:**
- Q: What is the output? A: **Chart/graph** created.

**Troubleshooting:**
- Q: If chart is empty/wrong, likely cause per source steps? A: **Wrong/no data selection** before Insert; re-select data and repeat Wizard.
- Q: If asked for specific chart type? A: Answer **Source Note: specific types not specified in source; record says chart/graph type generally**.

## 17. EXAM QUESTIONS
**Very Important:**
- Write 5 steps for plotting functions with exact UI terms.
- Explain role of Select data, Insert, Chart Wizard, Finish.

**Important:**
- What is Chart Wizard dialog used for?
- What is output of experiment?

**Additional:**
- Why explore various plotting functions? Answer strictly: as per record to **apply and explore**; details not specified.

## 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---|---|---|
| Empty/wrong chart | Did not select data first | **Select data** before `Insert → chart/graph type` |
| Wizard closed without chart | Did not click `Finish` | Complete dialog with `Finish` |
| Skipping options | Ignoring Chart Wizard dialog | Set **options** in Chart Wizard dialog |
| Naming invented chart types | Source says generally chart/graph type | Add **Source Note: specific types not specified** |
| Opening wrong file | Confusing dataset/workbook | Start with **Open workbook** per source |

## 19. CHECKLIST
- [ ] Opened workbook
- [ ] Selected data
- [ ] Used `Insert → chart/graph type`
- [ ] Set options in Chart Wizard dialog
- [ ] Clicked `Finish` to create chart/graph

## 20. QUICK REVISION
- **Open workbook → Select data → `Insert → chart/graph type` → Chart Wizard options → `Finish` → chart/graph.**
- **No formulas in source; types not specified.**

# Business Analytics Practical Study Guide — Power BI Desktop (EXP 9–12)

# EXP 9 — EXPLORE THE FEATURES OF POWER BI DESKTOP

## 1. Aim
To explore the features of Power BI Desktop.

## 2. Objective
To identify and describe the 12 feature areas of Power BI Desktop as listed in the source practical record: Data Connectivity, Data Transformation, Data Visualization, Report Authoring, Data Insights, Data Sharing/Distribution, Collaboration, Data Security, Data Refresh, Advanced Analytics, Mobile Support, and Themes and Branding.

## 3. Software-Tools
- `Power BI Desktop`
- `Power BI Service`
- `Power Query Editor`
- `DAX`
- `Visuals SDK` (for custom visuals)
- `R` / `Python` (for Advanced Analytics integration)
- `Azure AD` (for Data Security integration)
- `Azure` / `AWS` (as cloud data sources)
- Mobile app for Power BI (for Mobile Support)

## 4. Core Concepts
### Power BI Desktop
- **Definition:** The desktop authoring tool for connecting, transforming, modeling, visualizing and authoring reports.
- **Purpose:** To build datasets, models, visuals and reports before publishing/sharing.
- **Key idea:** Single canvas covering Get Data → Power Query → Model → DAX → Visuals → Report → Publish.
- **Example:** As per source: open report, transform data, model relationships, create visuals, publish to Service.
- **Important exam point:** Desktop is for authoring; Service is for sharing/distribution/collaboration.

### Power Query (Power Query Editor)
- **Definition:** Data transformation engine to clean/transform/shape data.
- **Purpose:** To prepare source data before loading into the model.
- **Key idea:** Query steps, column management, filtering, merging.
- **Example:** Used in EXP 10 to rename, choose columns, filter, merge.
- **Important exam point:** Query name becomes model table name.

### Data Model
- **Definition:** Collection of tables with relationships, calculated columns and DAX measures.
- **Purpose:** To enable filter propagation and correct aggregation in visuals.
- **Key idea:** Relationships connect dimension tables to fact tables.
- **Example:** EXP 11: `Product` → `Sales` on `ProductKey`.
- **Important exam point:** Without relationships there is no filter propagation.

### Relationships
- **Definition:** Links between tables on key columns with cardinality, cross-filter direction and active/inactive status.
- **Purpose:** To propagate filters from one table to related tables.
- **Key idea:** One-to-Many, Single cross-filter, Active relationship.
- **Example:** `Product[ProductKey]` (One) → `Sales[ProductKey]` (Many).
- **Important exam point:** Solid line = active; dashed line = inactive.

### DAX
- **Definition:** Data Analysis Expressions language for calculated tables, calculated columns and measures.
- **Purpose:** To extend the model with custom tables/columns/measures.
- **Key idea:** Table-returning vs single-value-returning expressions.
- **Example:** EXP 12 calculated table and calculated columns.
- **Important exam point:** Calculated table increases model size and is recomputed on refresh.

### Report
- **Definition:** Authored canvas of visuals with interactivity, bookmarking and navigation.
- **Purpose:** To present insights with drill-through/drill-down/cross-filtering.
- **Key idea:** Drag-and-drop canvas in Desktop.
- **Example:** EXP 11 table visual showing categories vs sales.
- **Important exam point:** Interactivity includes drill-through, drill-down, cross-filtering.

### Dashboard
- **Definition:** Service-level consolidated view built from published reports.
- **Purpose:** To monitor and share key visuals after publishing.
- **Key idea:** Publish → Service → Dashboard (where relevant in PBI workflow).
- **Example:** General PBI workflow: Report → Publish → Dashboard.
- **Important exam point:** Dashboard is associated with Service, not Desktop authoring alone.

### Power BI Service
- **Definition:** Cloud service for sharing, distribution, co-authoring, comments and refresh.
- **Purpose:** To share/co-author reports and collaborate.
- **Key idea:** Publish to Service; export `PDF` / `PowerPoint` / `Excel`; embed in websites/apps.
- **Example:** Source feature steps 6–7.
- **Important exam point:** Sharing, co-authoring and comments occur in Service.

## 5. Important Definitions
> **Data Connectivity:** Ability to connect to databases, spreadsheets, cloud (`Azure`/`AWS`) and web services using `Import` + `DirectQuery`.

> **Data Transformation:** Cleaning/transforming/shaping in Power Query Editor; Data Modelling with relationships, calculated columns and DAX measures.

> **Data Visualization:** Charts, tables, maps, matrices, cards; custom visuals + Visuals SDK.

> **Report Authoring:** Drag-and-drop canvas; interactivity drill-through/drill-down/cross-filtering; bookmarking/navigation.

> **Data Insights:** Quick Insights auto trends; Q&A natural language.

> **Data Sharing/Distribution:** Publish to Power BI Service; export `PDF`/`PowerPoint`/`Excel`; embed in websites/apps.

> **Collaboration:** Service sharing/co-authoring; comments on visuals.

> **Data Security:** Row-level security roles; Azure AD integration.

> **Data Refresh:** Scheduled refresh; DirectQuery/live connection.

> **Advanced Analytics:** `R`/`Python` integration; AI Insights pre-built ML.

> **Mobile Support:** Mobile app; responsive design.

> **Themes and Branding:** Themes/colors/fonts; branding.

## 6. Concepts to Remember
- 12 features in order: Connectivity → Transformation → Visualization → Authoring → Insights → Sharing → Collaboration → Security → Refresh → Advanced Analytics → Mobile → Themes/Branding.
- `Import` + `DirectQuery` are the two connectivity modes named in source.
- Transformation = Power Query; Modelling = relationships + calculated columns + DAX measures.
- Custom visuals use `Visuals SDK`.
- Interactivity = drill-through / drill-down / cross-filtering.
- Insights = Quick Insights + Q&A natural language.
- Sharing = Publish to Service + export `PDF`/`PowerPoint`/`Excel` + embed.
- Security = row-level security roles + Azure AD.
- Refresh = scheduled refresh + DirectQuery/live connection.
- Advanced Analytics = `R`/`Python` + AI Insights.

## 7. Input-Dataset
- No specific dataset/file named for EXP 9 in source.
- Input is Power BI Desktop feature set itself.
- **Source Note:** No `D:\` path or table is listed for EXP 9 in the source summary.

## 8. DETAILED PROCEDURE
1. Explore `Data Connectivity` — verify connections to databases, spreadsheets, cloud `Azure`/`AWS`, web services; note `Import` + `DirectQuery`.
2. Explore `Data Transformation` — open `Home → Transform Data` to launch Power Query Editor; note clean/transform/shape; note Data Modelling: relationships, calculated columns, DAX measures.
3. Explore `Data Visualization` — check charts, tables, maps, matrices, cards; note custom visuals + `Visuals SDK`.
4. Explore `Report Authoring` — use drag-and-drop canvas; check interactivity drill-through/drill-down/cross-filtering; check bookmarking/navigation.
5. Explore `Data Insights` — check Quick Insights auto trends; check Q&A natural language.
6. Explore `Data Sharing/Distribution` — check `File → Publish → Publish to Power BI Service`; check export `PDF`/`PowerPoint`/`Excel`; check embed in websites/apps.
7. Explore `Collaboration` — check Service sharing/co-authoring; check comments on visuals.
8. Explore `Data Security` — check row-level security roles; check `Azure AD` integration.
9. Explore `Data Refresh` — check scheduled refresh; check `DirectQuery`/live connection.
10. Explore `Advanced Analytics` — check `R`/`Python` integration; check AI Insights pre-built ML.
11. Explore `Mobile Support` — check mobile app; check responsive design.
12. Explore `Themes and Branding` — check themes/colors/fonts; check branding.

## 9. WORKFLOW
```text
Get Data → Power Query → Clean → Load → Model → Relationships → DAX → Visuals → Report → Publish → Dashboard
  (Databases/Spreadsheets/Azure/AWS/Web; Import/DirectQuery)
  → Transform (Power Query)
  → Visualize (Charts/Tables/Maps/Matrices/Cards + Custom Visuals)
  → Author (Canvas + Drill-through/Drill-down/Cross-filter + Bookmarks)
  → Insights (Quick Insights + Q&A)
  → Share (Service + PDF/PowerPoint/Excel + Embed)
  → Collaborate + Secure (RLS + Azure AD) + Refresh (Scheduled/DirectQuery)
  → Advanced (R/Python + AI) + Mobile + Themes
```

## 10. Operational Workflow
| Step | Operation | Source Feature |
|---|---|---|
| 1 | Connect data | Data Connectivity |
| 2 | Clean/transform/shape + model | Data Transformation |
| 3 | Build charts/tables/maps/matrices/cards | Data Visualization |
| 4 | Author canvas with interactivity | Report Authoring |
| 5 | Generate auto insights / ask Q&A | Data Insights |
| 6 | Publish/export/embed | Data Sharing/Distribution |
| 7 | Share/co-author/comment | Collaboration |
| 8 | Apply RLS roles + Azure AD | Data Security |
| 9 | Schedule refresh / use live connection | Data Refresh |
| 10 | Use R/Python + AI Insights | Advanced Analytics |
| 11 | View responsive mobile layout | Mobile Support |
| 12 | Apply theme/branding | Themes and Branding |

## 11. FORMULAS/DAX
| # | Item | Formula / Detail | Syntax | Functions / Refs | Expected Result | Where Created |
|---|---|---|---|---|---|---|
| — | No DAX/table/column/measure listed | None in source for EXP 9 | — | — | — | — |

**Source Note:** No DAX formula is given for EXP 9 in the source summary.

## 12. PARAMETERS
| Parameter | Value / Options (per source) |
|---|---|
| Connectivity sources | databases, spreadsheets, cloud `Azure`/`AWS`, web services |
| Connectivity modes | `Import`, `DirectQuery` |
| Transformation tool | Power Query Editor |
| Modelling objects | relationships, calculated columns, DAX measures |
| Visual types | charts, tables, maps, matrices, cards |
| Custom visual method | custom visuals + Visuals SDK |
| Interactivity | drill-through, drill-down, cross-filtering |
| Navigation aids | bookmarking, navigation |
| Insights | Quick Insights auto trends; Q&A natural language |
| Sharing outputs | Publish to Power BI Service; export `PDF`/`PowerPoint`/`Excel`; embed in websites/apps |
| Collaboration | sharing/co-authoring; comments on visuals |
| Security | row-level security roles; Azure AD integration |
| Refresh | scheduled refresh; DirectQuery/live connection |
| Advanced | `R`/`Python` integration; AI Insights pre-built ML |
| Mobile | mobile app; responsive design |
| Themes | themes/colors/fonts; branding |

## 13. OUTPUT
- Feature-wise identification of all 12 Power BI Desktop capabilities as listed in source.
- Ability to locate each feature: connectivity, transformation, visuals, authoring, insights, sharing, collaboration, security, refresh, advanced analytics, mobile, themes.

## 14. RESULT INTERPRETATION
- If all 12 features can be named with their sub-points (e.g., `Import` + `DirectQuery`, `PDF`/`PowerPoint`/`Excel`), the exploration is complete.
- Desktop = author/model/visualize; Service = publish/share/collaborate.

## 15. RESULT
Explored the features of Power BI Desktop covering the 12 feature steps strictly as per source.

## 16. VIVA
**Basic:**
- Q: What is Power BI Desktop used for? Answer: For connecting, transforming, modeling, visualizing and authoring reports before publishing/sharing.
- Q: What are the two connectivity modes named in source? Answer: `Import` and `DirectQuery`.
- Q: What cloud sources are named? Answer: `Azure` and `AWS`, plus databases, spreadsheets and web services.

**Practical:**
- Q: Where is data cleaned/transformed/shaped? Answer: In Power Query Editor.
- Q: What visuals are named in source? Answer: Charts, tables, maps, matrices and cards.
- Q: How are custom visuals extended? Answer: With custom visuals + Visuals SDK.

**Formula:**
- Q: What modelling objects are named under Data Transformation? Answer: Relationships, calculated columns and DAX measures.
- Q: Is any DAX formula given for EXP 9? Answer: No DAX formula is listed for EXP 9 in source.

**Conceptual:**
- Q: What interactivity is supported in Report Authoring? Answer: Drill-through, drill-down and cross-filtering, plus bookmarking/navigation.
- Q: What are Quick Insights and Q&A? Answer: Quick Insights auto trends; Q&A natural language querying per source.
- Q: What is row-level security? Answer: Per source, Data Security via row-level security roles and Azure AD integration.

**Output:**
- Q: How is a report shared/distributed? Answer: Publish to Power BI Service; export `PDF`/`PowerPoint`/`Excel`; embed in websites/apps.

**Troubleshooting:**
- Q: Scheduled refresh vs DirectQuery/live connection? Answer: Per source, Data Refresh includes scheduled refresh and DirectQuery/live connection.
- Q: What enables mobile viewing? Answer: Mobile app and responsive design.
- Q: What controls look-and-feel? Answer: Themes/colors/fonts and branding.

## 17. EXAM QUESTIONS
**Very Important:**
- List and explain the 12 features of Power BI Desktop.
- Differentiate `Import` vs `DirectQuery` as named connectivity modes.
- Explain Data Transformation vs Data Modelling components.

**Important:**
- Explain Report Authoring interactivity (drill-through/drill-down/cross-filtering).
- Explain Sharing/Distribution vs Collaboration.
- Explain Data Security and Data Refresh options.

**Additional:**
- Write short notes on Quick Insights, Q&A, R/Python integration, AI Insights, Mobile Support, Themes and Branding.

## 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---|---|---|
| Confusing Desktop with Service | Mixing authoring vs sharing | Remember: author in Desktop; publish/share/collaborate via Service |
| Omitting export formats | Forgetting listed outputs | Recall: `PDF` / `PowerPoint` / `Excel` + embed |
| Missing Visuals SDK | Listing only built-in visuals | Include custom visuals + Visuals SDK |

## 19. CHECKLIST
- [ ] Data Connectivity (`Import` + `DirectQuery`) covered
- [ ] Data Transformation + Modelling objects covered
- [ ] Visuals + custom visuals covered
- [ ] Report Authoring interactivity + bookmarking covered
- [ ] Quick Insights + Q&A covered
- [ ] Publish/export/embed covered
- [ ] Collaboration + comments covered
- [ ] RLS + Azure AD covered
- [ ] Scheduled refresh + DirectQuery/live covered
- [ ] R/Python + AI Insights covered
- [ ] Mobile + Themes covered

## 20. QUICK REVISION
- 12 features: Connect → Transform → Visualize → Author → Insights → Share → Collaborate → Secure → Refresh → Advanced → Mobile → Theme.
- Modes: `Import` + `DirectQuery`.
- Visuals: charts, tables, maps, matrices, cards + SDK.
- Interactivity: drill-through/drill-down/cross-filter + bookmarks.
- Share: Service + `PDF`/`PowerPoint`/`Excel` + embed.
- Secure: RLS + Azure AD. Refresh: scheduled + live. Advanced: `R`/`Python` + AI.

# EXP 10 — LOAD TRANSFORMED DATA IN POWER BI DESKTOP

## 1. Aim
To load transformed data in Power BI Desktop.

## 2. Objective
To open the given `Sales Analysis` report, save a working copy in `MySolution`, configure the `DimEmployee` query in Power Query Editor by renaming, choosing columns, filtering to salespeople only, merging first/last name, renaming headers, and verifying `5 columns` and `15 rows`.

## 3. Software-Tools
- `Power BI Desktop`
- `Power Query Editor`
- Source report file: `Sales Analysis`
- Folders (preserve exactly): `D:\BusinessAnalytics\Labs\Sales`, `D:\Business Analytics\MySolution`

## 4. Core Concepts
### Power BI Desktop
- **Definition:** Authoring tool where reports are opened, transformed and saved.
- **Purpose:** To open `Sales Analysis`, dismiss popups, and `Save As` a solution copy.
- **Key idea:** `File → Open Report → Browse Reports` + `File → Save As`.
- **Example:** Open from `D:\BusinessAnalytics\Labs\Sales`, save to `D:\Business Analytics\MySolution`.
- **Important exam point:** Dismiss Getting Started/sign-in popup, info windows and yellow warning (queries not applied) via `X`.

### Power Query (Power Query Editor)
- **Definition:** Editor launched via `Home → Transform Data` for query-level cleaning.
- **Purpose:** To configure the `DimEmployee` query.
- **Key idea:** `Queries` pane selects query; `Query Settings` renames; `Applied Steps` tracks steps.
- **Example:** Rename, Choose Columns, Filtered Rows, Merge Columns.
- **Important exam point:** Query name = model table name; keep concise user-friendly.

### Data Model
- **Definition:** Model tables derived from queries after Load/Apply.
- **Purpose:** To reflect transformed `customer name` table in the model.
- **Key idea:** Renaming query renames model table.
- **Example:** `DimEmployee` renamed to customer name.
- **Important exam point:** If prompted, use `Apply Later` to continue configuration before applying.

### Relationships
- **Definition:** Not created in EXP 10; model preparation only.
- **Purpose:** To ensure clean keys/columns for later modelling (EXP 11).
- **Key idea:** Correct `CustomerID` key and `Customer Name` support joins.
- **Example:** `Customer Code` → `CustomerID`.
- **Important exam point:** Do not confuse EXP 10 column prep with EXP 11 relationship creation.

### DAX
- **Definition:** Not used in EXP 10 per source.
- **Purpose:** No calculated table/column/measure in this experiment.
- **Key idea:** Transformation is via Power Query UI, not DAX.
- **Example:** Merge Columns with `Space` separator instead of DAX concatenation.
- **Important exam point:** EXP 10 operations are Power Query steps, visible in `Applied Steps`.

### Report
- **Definition:** The `Sales Analysis` report file opened and re-saved.
- **Purpose:** To preserve original lab file and work on `MySolution` copy.
- **Key idea:** `File → Save As`.
- **Example:** Save As to `D:\Business Analytics\MySolution`.
- **Important exam point:** Close info windows and dismiss yellow warning before Save As sequence per source order.

### Dashboard
- **Definition:** Not built in EXP 10.
- **Purpose:** Out of scope; focus is Load/Transform.
- **Key idea:** PBI workflow stops at Clean → Load → Model prep.
- **Example:** —.
- **Important exam point:** Do not mention Publish → Dashboard as EXP 10 output.

### Power BI Service
- **Definition:** Not used in EXP 10 per source.
- **Purpose:** Out of scope.
- **Key idea:** Work is local in Desktop + Power Query.
- **Example:** —.
- **Important exam point:** No publish/share step in EXP 10 procedure.

## 5. Important Definitions
> **Transform Data:** `Home → Queries → Transform Data` icon opens Power Query Editor.

> **Query Settings — Name:** `Name` box rename to customer name + `Enter`; query name = model table name, concise user-friendly.

> **Choose Columns:** `Home → Manage Columns → Choose Columns` then `Go to Column`; sort `A-Z`, select columns, `OK`.

> **Filtered Rows:** `Applied Steps → Filtered Rows` after filtering `SalesPersonFlag` to `TRUE` only (salespeople).

> **Merge Columns:** `Ctrl`+select `First Name` + `Last Name` → right-click → `Merge Columns` → Separator `Space` → New Column Name `Customer Name`.

> **Status bar verification:** Status bar must show `5 columns` and `15 rows`.

## 6. Concepts to Remember
- Open path: `D:\BusinessAnalytics\Labs\Sales` → `Sales Analysis` file.
- Save path: `D:\Business Analytics\MySolution`.
- Dismiss: Getting Started/sign-in popup, info windows, yellow warning via `X`.
- If prompted: `Apply Later`.
- Query: `DimEmployee` in `Queries` pane.
- **Source Note:** Source has naming inconsistency around the query/table (DimEmployee vs customer name) — flagged; follow rename instruction literally.
- Filter `SalesPersonFlag` to `TRUE` only.
- Merge with `Space`; new column `Customer Name`.
- Rename `Customer Code` → `CustomerID`; `Quality` → `Qty`.
- Verify `5 columns 15 rows`.

## 7. Input-Dataset
- File: `Sales Analysis` from `D:\BusinessAnalytics\Labs\Sales`.
- Query: `DimEmployee` in Power Query Editor.
- Columns referenced: `Name`, `SalesPersonFlag`, `First Name`, `Last Name`, plus final columns listed as `Customer Code`, `Product Code`, `Invoice Date`, `Sales Amount`, `Quality`.
- **Source Note:** Source claims six columns (`check six columns`) but only five names are visible (`Customer Code`, `Product Code`, `Invoice Date`, `Sales Amount`, `Quality`); sixth name is missing in source summary. Also source has naming inconsistency for the query — flagged as Source Note.

## 8. DETAILED PROCEDURE
1. Open `Power BI Desktop` (dismiss `Getting Started`/sign-in popup).
2. `File → Open Report → Browse Reports → D:\BusinessAnalytics\Labs\Sales` folder → `Sales Analysis` file.
3. Close info windows; dismiss yellow warning (queries not applied) via `X`.
4. `File → Save As → D:\Business Analytics\MySolution` folder; if prompted `Apply Later`.
5. `Home → Queries → Transform Data` icon to open Power Query Editor.
6. In `Queries` pane select `DimEmployee` query. **Source Note:** Source has naming inconsistency here — follow `DimEmployee` selection as written.
7. In `Query Settings` pane → `Name` box rename to customer name + `Enter`.
8. `Home → Manage Columns → Choose Columns → Go to Column`; sort `A-Z`, select `Name` and `SalesPersonFlag` → `OK` (or scroll).
9. Filter `SalesPersonFlag` to `TRUE` only (salespeople); verify `Applied Steps → Filtered Rows`.
10. `Home → Manage Columns → Choose Columns` icon; uncheck `Select All`; check six columns — source lists: `Customer Code`, `Product Code`, `Invoice Date`, `Sales Amount`, `Quality` (only five names visible; six claimed — flag Source Note).
11. Merge `First Name` + `Last Name` (`Ctrl`+select) → right-click → `Merge Columns` → Separator `Space` → New Column Name `Customer Name`.
12. Double-click `Customer Code` header rename to `CustomerID`; rename `Quality` to `Qty`.
13. Status bar verify `5 columns 15 rows`.

## 9. WORKFLOW
```text
Get Data → Power Query → Clean → Load → Model → Relationships → DAX → Visuals → Report → Publish → Dashboard
Relevant subset for EXP 10:
Open Report (D:\BusinessAnalytics\Labs\Sales\Sales Analysis)
 → Dismiss Popups / Yellow Warning (X)
 → Save As (D:\Business Analytics\MySolution)
 → Transform Data (Power Query)
 → Select DimEmployee → Rename Query
 → Choose Columns → Filter (TRUE) → Choose Columns (six; Source Note)
 → Merge Columns (Space → Customer Name)
 → Rename Headers (CustomerID, Qty)
 → Verify (5 columns, 15 rows) → Load/Apply
```

## 10. Operational Workflow
| Step | Operation | UI Path |
|---|---|---|
| 1 | Open Desktop | Dismiss Getting Started/sign-in popup |
| 2 | Open report | `File → Open Report → Browse Reports → D:\BusinessAnalytics\Labs\Sales → Sales Analysis` |
| 3 | Clear warnings | Close info windows; yellow warning → `X` |
| 4 | Save copy | `File → Save As → D:\Business Analytics\MySolution` (`Apply Later` if prompted) |
| 5 | Launch editor | `Home → Queries → Transform Data` |
| 6 | Select + rename query | `Queries → DimEmployee`; `Query Settings → Name` + `Enter` |
| 7 | Choose columns | `Home → Manage Columns → Choose Columns → Go to Column → OK` |
| 8 | Filter | `SalesPersonFlag → TRUE`; check `Applied Steps → Filtered Rows` |
| 9 | Re-choose columns | Uncheck `Select All`; check six (Source Note) |
| 10 | Merge + rename | Merge `First Name`+`Last Name` (`Space` → `Customer Name`); rename `CustomerID`, `Qty` |
| 11 | Verify | Status bar: `5 columns 15 rows` |

## 11. FORMULAS/DAX
| # | Item | Formula / Detail | Syntax | Functions / Refs | Expected Result | Where Created |
|---|---|---|---|---|---|---|
| — | No DAX in source for EXP 10 | Power Query UI steps only | — | — | Transformed loaded table | Power Query Editor |

**Source Note:** No DAX/table/column/measure formula is listed for EXP 10. Operations are `Choose Columns`, filter, `Merge Columns`.

## 12. PARAMETERS
| Parameter | Value (preserve exactly) |
|---|---|
| Open folder | `D:\BusinessAnalytics\Labs\Sales` |
| Open file | `Sales Analysis` |
| Save folder | `D:\Business Analytics\MySolution` |
| Editor entry | `Home → Queries → Transform Data` |
| Query | `DimEmployee` (Source Note: naming inconsistency) |
| Rename | to customer name + `Enter` |
| Choose Columns dialog | `Go to Column`; sort `A-Z`; select `Name` and `SalesPersonFlag`; `OK` |
| Filter | `SalesPersonFlag` to `TRUE` only |
| Applied Steps check | `Filtered Rows` |
| Second Choose Columns | Uncheck `Select All`; check six columns (Source Note: only five names visible) |
| Listed columns | `Customer Code`, `Product Code`, `Invoice Date`, `Sales Amount`, `Quality` |
| Merge | `First Name` + `Last Name` (`Ctrl`+select); right-click `Merge Columns`; Separator `Space`; New Column Name `Customer Name` |
| Renames | `Customer Code` → `CustomerID`; `Quality` → `Qty` |
| Verification | `5 columns 15 rows` |
| Prompt handling | `Apply Later` if prompted; yellow warning dismissed via `X` |

## 13. OUTPUT
- Working copy saved in `D:\Business Analytics\MySolution`.
- Transformed query with `Customer Name` merged column, `CustomerID` and `Qty` headers, filtered to salespeople.
- Status bar shows `5 columns 15 rows`.

## 14. RESULT INTERPRETATION
- `Filtered Rows` in `Applied Steps` confirms `TRUE`-only filter applied.
- `5 columns 15 rows` confirms correct column selection and salesperson filtering; any deviation indicates missed filter or wrong columns.

## 15. RESULT
Loaded transformed data in Power BI Desktop with verified `5 columns` and `15 rows` as per source.

## 16. VIVA
**Basic:**
- Q: What file and folders are used? Answer: Open `Sales Analysis` from `D:\BusinessAnalytics\Labs\Sales`; `Save As` to `D:\Business Analytics\MySolution`.
- Q: How is Power Query Editor opened? Answer: `Home → Queries → Transform Data` icon.
- Q: What query is configured? Answer: `DimEmployee` in the `Queries` pane (Source Note: naming inconsistency flagged).

**Practical:**
- Q: What does renaming the query do? Answer: Query name becomes model table name; use concise user-friendly name + `Enter`.
- Q: How are columns chosen? Answer: `Home → Manage Columns → Choose Columns → Go to Column`; sort `A-Z`, select `Name` and `SalesPersonFlag` → `OK`.
- Q: How are only salespeople kept? Answer: Filter `SalesPersonFlag` to `TRUE` only; check `Applied Steps → Filtered Rows`.
- Q: How is `Customer Name` created? Answer: `Ctrl`+select `First Name` + `Last Name` → right-click → `Merge Columns` → Separator `Space` → New Column Name `Customer Name`.

**Formula:**
- Q: Is DAX used here? Answer: No; transformations are Power Query steps, not DAX.
- Q: What renames are required? Answer: `Customer Code` → `CustomerID`; `Quality` → `Qty` (double-click header).

**Conceptual:**
- Q: Why `Apply Later`? Answer: To continue configuration before applying queries when prompted, per source.
- Q: What is the six-column issue? Answer: Source claims six columns but lists five names; flagged as Source Note — follow source literally and verify status bar.

**Output:**
- Q: What is the final verification? Answer: Status bar shows `5 columns 15 rows`.

**Troubleshooting:**
- Q: Yellow warning “queries not applied”? Answer: Dismiss via `X`; use `Apply Later` if prompted on Save.
- Q: Getting Started/sign-in popup blocks start? Answer: Dismiss it before `File → Open Report`.

## 17. EXAM QUESTIONS
**Very Important:**
- Explain the full load-transform procedure for the `DimEmployee` query.
- What is the effect of renaming a query in `Query Settings`?
- How do you filter to salespeople and verify it?

**Important:**
- Explain `Choose Columns` with `Go to Column` and `Select All` handling.
- Explain `Merge Columns` with `Space` to create `Customer Name`.
- Why verify `5 columns 15 rows`?

**Additional:**
- What popups/warnings must be dismissed and how?
- What are the exact open/save paths?
- What Source Notes apply (naming inconsistency; six vs five columns)?

## 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---|---|---|
| Editing original lab file | Skipping `Save As` | `File → Save As → D:\Business Analytics\MySolution` first |
| Query name not updating model | Forgetting `Enter` after rename | Type customer name in `Name` + `Enter` |
| Non-salespeople remain | Filter not set to `TRUE` only | Re-filter `SalesPersonFlag`; check `Applied Steps → Filtered Rows` |
| Wrong merge result | Wrong separator or column name | Use Separator `Space`; New Column Name `Customer Name` |
| Count mismatch | Wrong columns / missed filter | Recheck Choose Columns; verify `5 columns 15 rows` |

## 19. CHECKLIST
- [ ] Dismissed Getting Started/sign-in popup
- [ ] Opened `D:\BusinessAnalytics\Labs\Sales → Sales Analysis`
- [ ] Closed info windows; dismissed yellow warning via `X`
- [ ] `Save As → D:\Business Analytics\MySolution` (`Apply Later` if prompted)
- [ ] `Home → Queries → Transform Data`
- [ ] Selected `DimEmployee`; renamed in `Query Settings → Name` + `Enter`
- [ ] `Choose Columns → Go to Column` (`Name`, `SalesPersonFlag`) → `OK`
- [ ] Filtered `SalesPersonFlag → TRUE`; checked `Filtered Rows`
- [ ] Unchecked `Select All`; checked required columns (Source Note)
- [ ] Merged `First Name`+`Last Name` (`Space` → `Customer Name`)
- [ ] Renamed `CustomerID`, `Qty`
- [ ] Verified `5 columns 15 rows`

## 20. QUICK REVISION
- Open: `D:\BusinessAnalytics\Labs\Sales → Sales Analysis`; Save: `D:\Business Analytics\MySolution`.
- Editor: `Home → Queries → Transform Data`; Query: `DimEmployee` → rename + `Enter`.
- Columns: `Choose Columns → Go to Column → OK`; Filter `SalesPersonFlag → TRUE` → `Filtered Rows`.
- Merge: `First Name`+`Last Name` → `Space` → `Customer Name`; Rename → `CustomerID`, `Qty`.
- Verify: `5 columns 15 rows`. Source Notes: naming inconsistency; six claimed vs five listed.

# EXP 11 — DEVELOP THE DATA MODEL

## 1. Aim
To develop the data model.

## 2. Objective
To manually create relationships in the `Sales Analysis` model (auto-detect OFF), specifically `Product → Sales` on `ProductKey` with `One to Many (1:*)`, `Single` cross-filter, `Active`, plus the easier drag method `Customer → Sales` on `CustomerCode`, arrange tables, and verify filter propagation in a table visual.

## 3. Software-Tools
- `Power BI Desktop`
- `Model view` icon (left)
- `Report view` icon
- `Modeling → Relationships → Manage Relationships → New`
- `Data` pane (right-click empty → `Expand All`)
- Folders (preserve exactly): open `D:\Business Analytics\Lab` folder → `Sales Analysis`; save `D:\Business Analytics\MySolution`

## 4. Core Concepts
### Power BI Desktop
- **Definition:** Tool where Model view and Report view are used to build and test the model.
- **Purpose:** To arrange 7 tables, create relationships and validate with visuals.
- **Key idea:** Left icons switch Model view / Report view.
- **Example:** Arrange 7 tables; Report view table visual with `Product Category` + `Sales Sales` fields.
- **Important exam point:** File configured to NOT auto-identify relationships (non-default) to practice manual creation.

### Power Query (Power Query Editor)
- **Definition:** Prior-stage preparation; not the focus of EXP 11.
- **Purpose:** Data already loaded; focus shifts to modelling.
- **Key idea:** Get Data → Power Query → Clean → Load precedes Model.
- **Example:** —.
- **Important exam point:** EXP 11 starts from loaded `Sales Analysis`, not from Get Data.

### Data Model
- **Definition:** 7 tables arranged with Sales center, related around, disconnected aside.
- **Purpose:** To enable correct filtering via relationships.
- **Key idea:** Arrange for readability: `Sales` center, related around, disconnected aside.
- **Example:** 7 tables arranged in Model view.
- **Important exam point:** Report view table before relationship shows 4 categories with same unfiltered sales.

### Relationships
- **Definition:** Manual links with cardinality, cross-filter direction and active status.
- **Purpose:** To propagate filters (e.g., Product → Sales).
- **Key idea:** `ProductKey` auto-selected (same name+type); `One to Many (1:*)`; `Single`; `Mark This Relationship Active`.
- **Example:** First dropdown `Product`, second `Sales`; `OK → Close`.
- **Important exam point:** Connector: `1`/`*` cardinality, arrowhead = filter direction, solid = active, dashed = inactive, hover highlights columns.

### DAX
- **Definition:** Referenced only for inactive-relationship activation.
- **Purpose:** Inactive relationships (multiple paths) are activated via DAX.
- **Key idea:** Active propagates; inactive for multiple paths, activated via DAX.
- **Example:** Statement per source; no DAX formula written in EXP 11.
- **Important exam point:** Check `Mark This Relationship Active` for the Product–Sales path.

### Report
- **Definition:** Report view table visual to test propagation.
- **Purpose:** Before: 4 categories same sales; After: different values per category.
- **Key idea:** `Data` pane right-click empty → `Expand All`; check `Product → Category` + `Sales → Sales`.
- **Example:** Table visual showing category-wise sales.
- **Important exam point:** Different values per category prove filters propagate.

### Dashboard
- **Definition:** Not built in EXP 11.
- **Purpose:** Out of scope.
- **Key idea:** Workflow stops at Model → Relationships → Visuals → Report → Save.
- **Example:** —.
- **Important exam point:** Save file at end; no publish step in source.

### Power BI Service
- **Definition:** Not used in EXP 11 per source.
- **Purpose:** Out of scope.
- **Key idea:** Local Desktop modelling only.
- **Example:** —.
- **Important exam point:** Do not add publish/share steps.

### Cardinality
- **Definition:** `One to Many (1:*)` (`Product` code unique).
- **Purpose:** To define one-side vs many-side.
- **Key idea:** Product code unique → One side.
- **Example:** `Product (1)` → `Sales (*)`.
- **Important exam point:** Connector shows `1` and `*`.

### Cross Filter Direction
- **Definition:** `Single` (one→many: Product filters propagate to Sales, not reverse).
- **Purpose:** To control filter flow direction.
- **Key idea:** Arrowhead shows filter direction.
- **Example:** Product filters Sales.
- **Important exam point:** Single vs Both; source uses Single.

### Active vs Inactive
- **Definition:** Active propagates; inactive for multiple paths, activated via DAX.
- **Purpose:** To resolve multiple paths between tables.
- **Key idea:** Solid = active; dashed = inactive; check `Mark This Relationship Active`.
- **Example:** Product–Sales marked Active.
- **Important exam point:** Hover highlights columns; solid/dashed indicates status.

## 5. Important Definitions
> **Manage Relationships:** `Modeling → Relationships → Manage Relationships` (none defined) → `New`; first dropdown `Product`, second `Sales`; `ProductKey` auto-selected (same name+type).

> **Cardinality One to Many (1:\*):** `Product` code unique; `Product (1)` → `Sales (*)`.

> **Cross Filter Direction Single:** One→many: `Product` filters propagate to `Sales`, not reverse.

> **Mark This Relationship Active:** Active propagates; inactive for multiple paths, activated via DAX; `OK → Close`.

> **Connector reading:** `1`/`*` cardinality, arrowhead filter direction, solid=active dashed=inactive, hover highlights columns.

> **Easier method:** Drag `Customer` table `CustomerCode` onto `Sales` `CustomerCode`.

## 6. Concepts to Remember
- Auto-identify OFF (non-default) to practice manual creation.
- 7 tables; arrange Sales center, related around, disconnected aside.
- Test visual: `Product Category` + `Sales Sales` → 4 categories same sales before relationship.
- `Manage Relationships` shows none defined initially.
- `ProductKey` auto-selected (same name+type).
- Cardinality `One to Many (1:*)`; Cross Filter `Single`; check Active.
- Drag method for Customer–Sales on `CustomerCode`.
- After: different values per category; Save file.

## 7. Input-Dataset
- File: `Sales Analysis` from `D:\Business Analytics\Lab` folder.
- Save: `D:\Business Analytics\MySolution`.
- Tables: 7 tables (names per source: `Product`, `Sales`, `Customer` explicitly; others not named — Source Note if needed).
- Keys: `ProductKey` (`Product` ↔ `Sales`); `CustomerCode` (`Customer` ↔ `Sales`).
- Fields for test visual: `Product → Category`, `Sales → Sales`.

## 8. DETAILED PROCEDURE
1. Open `Power BI Desktop`; `File → Open Report → Browse Reports → D:\Business Analytics\Lab` folder → `Sales Analysis`; close popups.
2. `File → Save As → D:\Business Analytics\MySolution`.
3. Note: file configured to NOT auto-identify relationships (non-default, to practice manual creation).
4. Click `Model view` icon (left); arrange 7 tables.
5. Click `Report view` icon; `Data` pane right-click empty → `Expand All`; check `Product → Category` + `Sales → Sales` fields to build table visual showing 4 categories with same unfiltered sales (no relationship → no filter propagation).
6. `Modeling → Relationships → Manage Relationships` (none defined) → `New`.
7. First dropdown `Product` table, second `Sales` table; `ProductKey` auto-selected (same name+type).
8. Set Cardinality `One to Many (1:*)` (`Product` code unique).
9. Set Cross Filter Direction `Single` (one→many: `Product` filters propagate to `Sales`, not reverse).
10. Check `Mark This Relationship Active` (active propagates; inactive for multiple paths, activated via DAX).
11. `OK → Close`.
12. Read connector: `1`/`*` cardinality, arrowhead filter direction, solid=active dashed=inactive, hover highlights columns.
13. Easier method: drag `Customer` table `CustomerCode` onto `Sales` `CustomerCode`.
14. Arrange `Sales` center, related around, disconnected aside.
15. `Report view` table now shows different values per category (filters propagate).
16. Save file.

## 9. WORKFLOW
```text
Get Data → Power Query → Clean → Load → Model → Relationships → DAX → Visuals → Report → Publish → Dashboard
Relevant subset for EXP 11:
Open (D:\Business Analytics\Lab\Sales Analysis) → Save As (D:\Business Analytics\MySolution)
 → Model view (arrange 7 tables)
 → Report view (Category + Sales → 4 categories SAME sales = no propagation)
 → Manage Relationships → New (Product → Sales on ProductKey; 1:*; Single; Active)
 → Drag (Customer.CustomerCode → Sales.CustomerCode)
 → Arrange (Sales center)
 → Report view (different values per category = propagation OK) → Save
```

## 10. Operational Workflow
| Step | Operation | UI Path / Detail |
|---|---|---|
| 1 | Open + Save | `File → Open Report → Browse Reports → D:\Business Analytics\Lab → Sales Analysis`; `File → Save As → D:\Business Analytics\MySolution` |
| 2 | Arrange | `Model view`; arrange 7 tables |
| 3 | Pre-test | `Report view`; `Data → Expand All`; check `Category` + `Sales` → same values |
| 4 | Create relationship | `Modeling → Relationships → Manage Relationships → New → Product + Sales → ProductKey` |
| 5 | Set properties | Cardinality `1:*`; Cross Filter `Single`; check Active; `OK → Close` |
| 6 | Drag method | Drag `Customer[CustomerCode]` → `Sales[CustomerCode]` |
| 7 | Layout | Sales center, related around, disconnected aside |
| 8 | Post-test + Save | Report shows different values; Save file |

## 11. FORMULAS/DAX
| # | Item | Formula / Detail | Syntax | Functions / Refs | Expected Result | Where Created |
|---|---|---|---|---|---|---|
| — | No DAX formula written in EXP 11 | Inactive relationships activated via DAX (statement only) | — | — | — | — |

**Source Note:** EXP 11 mentions DAX only as the mechanism to activate inactive relationships when multiple paths exist; no DAX code is given.

## 12. PARAMETERS
| Parameter | Value (preserve exactly) |
|---|---|
| Open folder | `D:\Business Analytics\Lab` |
| Open file | `Sales Analysis` |
| Save folder | `D:\Business Analytics\MySolution` |
| Auto-detect | NOT auto-identify (non-default) |
| Tables count | 7 tables |
| Test fields | `Product → Category` + `Sales → Sales` |
| Pre-result | 4 categories, same unfiltered sales |
| Manage path | `Modeling → Relationships → Manage Relationships → New` |
| First / Second table | `Product` / `Sales` |
| Key | `ProductKey` auto-selected (same name+type) |
| Cardinality | `One to Many (1:*)` (`Product` code unique) |
| Cross Filter | `Single` (Product → Sales, not reverse) |
| Active flag | Check `Mark This Relationship Active` |
| Connector | `1`/`*`; arrowhead direction; solid=active, dashed=inactive; hover highlights |
| Drag method | `Customer[CustomerCode]` onto `Sales[CustomerCode]` |
| Layout | Sales center, related around, disconnected aside |
| Post-result | Different values per category |
| Final | Save file |

## 13. OUTPUT
- Manual `Product → Sales` relationship (`1:*`, `Single`, Active) + drag-created `Customer → Sales` relationship.
- Model layout with `Sales` center.
- Report table visual changing from same values to different values per category.

## 14. RESULT INTERPRETATION
- Same sales across 4 categories = no relationship, no filter propagation.
- Different sales per category = relationship active, Product filters propagate to Sales.
- Solid connector = active; dashed = inactive; arrowhead = direction.

## 15. RESULT
Developed the data model with manual relationships and verified filter propagation in the report visual; file saved.

## 16. VIVA
**Basic:**
- Q: What file paths are used? Answer: Open `D:\Business Analytics\Lab → Sales Analysis`; Save to `D:\Business Analytics\MySolution`.
- Q: Why is auto-identify OFF? Answer: File configured to NOT auto-identify (non-default) to practice manual creation.
- Q: How many tables? Answer: 7 tables arranged in Model view.

**Practical:**
- Q: How is the pre-test visual built? Answer: `Report view`; `Data` right-click empty → `Expand All`; check `Product → Category` + `Sales → Sales`.
- Q: What is the pre-result and why? Answer: 4 categories with same unfiltered sales; no relationship → no filter propagation.
- Q: Exact relationship creation steps? Answer: `Modeling → Relationships → Manage Relationships → New`; first `Product`, second `Sales`; `ProductKey` auto-selected; set `1:*`, `Single`, check Active; `OK → Close`.
- Q: What is the easier method? Answer: Drag `Customer[CustomerCode]` onto `Sales[CustomerCode]`.

**Formula:**
- Q: When is DAX needed for relationships? Answer: Inactive relationships for multiple paths are activated via DAX.
- Q: Any DAX written in EXP 11? Answer: No DAX code is written in source for EXP 11.

**Conceptual:**
- Q: Why `One to Many`? Answer: `Product` code unique (One) to `Sales` Many.
- Q: What does `Single` mean? Answer: Filters propagate one→many (`Product` → `Sales`), not reverse.
- Q: How to read the connector? Answer: `1`/`*` = cardinality, arrowhead = filter direction, solid = active, dashed = inactive, hover highlights columns.

**Output:**
- Q: Post-result after relationship? Answer: Table shows different values per category; filters propagate.

**Troubleshooting:**
- Q: Still same values after creation? Answer: Check Active (solid), correct keys (`ProductKey`), `Single` direction, then `Close` + Save.
- Q: How to arrange model? Answer: `Sales` center, related around, disconnected aside.

## 17. EXAM QUESTIONS
**Very Important:**
- Create `Product → Sales` relationship with cardinality, cross-filter and active status; interpret connector symbols.
- Explain filter propagation using the 4-category table visual before/after.
- Differentiate Single vs Both, Active vs Inactive.

**Important:**
- Why is auto-relationship detection turned OFF here?
- Explain the drag method for `Customer → Sales`.
- How should tables be arranged and why?

**Additional:**
- What does hover on connector show?
- When are inactive relationships used and how activated?
- List exact open/save paths.

## 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---|---|---|
| Same sales per category remains | Relationship missing/inactive or wrong key | Recreate on `ProductKey`; check Active; `OK → Close`; Save |
| Reverse filter expected | Misunderstanding `Single` | Remember: `Single` = Product → Sales only |
| Confusing solid/dashed | Ignoring active status | Solid = active; dashed = inactive |
| Messy model layout | Not arranging | Place Sales center, related around, disconnected aside |
| Expecting auto-relationships | Assuming default detection | File is set to NOT auto-identify; create manually |

## 19. CHECKLIST
- [ ] Opened `D:\Business Analytics\Lab → Sales Analysis`; Saved to `MySolution`
- [ ] Noted auto-identify OFF
- [ ] Arranged 7 tables in `Model view`
- [ ] Built pre-test visual (`Category` + `Sales` → same values)
- [ ] `Manage Relationships → New → Product + Sales → ProductKey`
- [ ] Set `One to Many (1:*)`, `Single`, checked Active → `OK → Close`
- [ ] Verified connector (`1`/`*`, arrowhead, solid, hover)
- [ ] Dragged `CustomerCode → Sales CustomerCode`
- [ ] Arranged Sales center
- [ ] Verified different values per category; Saved

## 20. QUICK REVISION
- Paths: open `Lab → Sales Analysis`; save `MySolution`; auto-detect OFF.
- Pre: 4 categories same sales = no propagation.
- New: `Product → Sales` on `ProductKey`; `1:*`; `Single`; Active; `OK → Close`.
- Connector: `1`/`*`, arrowhead, solid/dashed, hover.
- Drag: `CustomerCode → CustomerCode`; Layout: Sales center; Post: different values; Save.

# EXP 12 — CREATE DAX CALCULATIONS IN POWER BI DESKTOP

## 1. Aim
To create DAX calculations in Power BI Desktop.

## 2. Objective
To create a calculated table (`Sales Analysis` copy of `Sales`), manage its relationship and hidden fields/descriptions, create calculated columns (`Year`, `Quarter`, `Month`, `MonthKey`) in the `Date` table, and validate chronological sorting with a matrix visual.

## 3. Software-Tools
- `Power BI Desktop`
- `Modeling`/`Modelling` ribbon → `Calculations` → `New Table` / `New Column`
- `Table Tools` contextual ribbon → `Calculations` → `New Column`
- `Column Tools` contextual ribbon → `Sort` → `Sort by Column`
- `Model view`, `Report view`, `Data view`
- `Visualizations` → matrix visual
- Snippets file at `D:\Business Analytics\Lab\`
- Folders (preserve exactly): open `D:\Business Analytic\lab → Sales Analysis`; save `D:\Business Analytics\MySolution`

## 4. Core Concepts
### Power BI Desktop
- **Definition:** Desktop tool for DAX authoring across Modeling, Model, Report and Data views.
- **Purpose:** To create tables/columns, relate/hide/describe, and validate with visuals.
- **Key idea:** `File → Open Report → Browse Reports` + `File → Save As` + yellow warning `X` + `Apply Later` if prompted.
- **Example:** Open `D:\Business Analytic\lab → Sales Analysis`; Save to `D:\Business Analytics\MySolution`.
- **Important exam point:** Preserve paths exactly; dismiss yellow warning via `X`.

### Power Query (Power Query Editor)
- **Definition:** Prior ETL stage; not used for EXP 12 calculations.
- **Purpose:** Out of scope; calculations are DAX, not Power Query.
- **Key idea:** Get Data → Power Query → Clean → Load precedes DAX.
- **Example:** —.
- **Important exam point:** Do not confuse Power Query `Merge Columns` with DAX columns.

### Data Model
- **Definition:** Extended by calculated tables/columns; refined via relationships, hidden fields and descriptions.
- **Purpose:** To support salesperson vs region alternatives and fiscal time analysis.
- **Key idea:** Blue table icon = calculated table; increases size; recomputed on refresh.
- **Example:** `Sales Analysis` copy; `Sales` ↔ `Sales Analysis` relationship; hide keys/amounts; descriptions/tooltips.
- **Important exam point:** Calculated tables are data only, no model properties carried over.

### Relationships
- **Definition:** Link for the new calculated table; cleanup of old path.
- **Purpose:** To connect `Sales Analysis` to `Sales` and remove ambiguity.
- **Key idea:** Create `Sales Customer Code` → `Sales Analysis Customer Code`; delete inactive `Sales(Performance)–Sales` relationship (`Yes`).
- **Example:** Per source relationship steps in Model view.
- **Important exam point:** Inactive = multiple paths; delete inactive path as instructed.

### DAX
- **Definition:** Language with `TableName = DAX returning table` and `ColumnName = DAX single value` syntax.
- **Purpose:** To create tables and columns for analysis.
- **Key idea:** New Table vs New Column entry points and formula bar usage.
- **Example:** `Sales Analysis`, `Year`, `MonthKey` formulas below.
- **Important exam point:** Know where created (table vs column) and expected result.

### Calculated Table vs Calculated Column vs Measure (EXP 12 focus)
- **Calculated Table — Definition:** `TableName = DAX returning table`; created via `Modeling/Modelling → Calculations → New Table`.
- **Calculated Table — Purpose:** Full-table copy/derived set (data only).
- **Calculated Table — Key idea:** Blue table icon; increases model size; recomputed on refresh.
- **Calculated Table — Example:** `Sales Analysis = 'Sales'` copy of Sales/Performance table.
- **Calculated Table — Important exam point:** No model properties carried; needs manual relationship + hide/describe.
- **Calculated Column — Definition:** `ColumnName = DAX single value` row-by-row; created via `Table Tools → Calculations → New Column` (or Modeling → New Column).
- **Calculated Column — Purpose:** Row-level derivation (e.g., fiscal `Year`, `MonthKey`).
- **Calculated Column — Key idea:** Evaluated per row; stored in model.
- **Calculated Column — Example:** `Year`, `MonthKey` in `Date` table; `Quarter`/`Month` via snippets.
- **Calculated Column — Important exam point:** Text months sort alphabetically by default; fix with numeric `Sort by Column`.
- **Measure — Definition:** Not created in EXP 12 per source (aggregation evaluated in visual context).
- **Measure — Purpose:** Out of scope for this experiment.
- **Measure — Key idea:** Distinguish from stored columns/tables.
- **Measure — Example:** —.
- **Measure — Important exam point:** EXP 12 outputs are tables + columns only.

### Report
- **Definition:** Validation surface with new page + matrix visual.
- **Purpose:** To show `Year` → `Month` hierarchy and verify sorting.
- **Key idea:** `+` next to `Page 1`; `Visualizations → matrix`; `Data → Date → Year` then `Month` into `Rows`; forked-double-arrow expands years.
- **Example:** Months initially alphabetical (text default).
- **Important exam point:** Fix via `Sort by Column → MonthKey`.

### Dashboard
- **Definition:** Not built in EXP 12.
- **Purpose:** Out of scope.
- **Key idea:** Workflow stops at DAX → Visuals → Report → Save.
- **Example:** —.
- **Important exam point:** No publish/dashboard step.

### Power BI Service
- **Definition:** Not used in EXP 12 per source.
- **Purpose:** Out of scope.
- **Key idea:** Local validation only.
- **Example:** —.
- **Important exam point:** Do not add Service steps.

## 5. Important Definitions
> **New Table syntax:** `TableName = DAX returning table` via `Modeling/Modelling → Calculations → New Table`.

> **Salesperson table:** Copy of `Sales`/`Performance` table, data only, no model properties; blue table icon = calculated table; increases model size, recomputed on refresh.

> **New Column syntax:** `ColumnName = DAX single value` via `Table Tools → Calculations → New Column`.

> **Properties Description tooltips:** `Sales` table `Sales related to Sales`, `Sales(Performance)` table `Sales related to region(s)`; tooltips in `Data` pane; two alternatives: by salesperson vs by region.

> **Is Hidden:** Hide in `Sales` table: `Customer Code`, `Product Code`, `Qty`, `Sales Amount` (`Is Hidden Yes`).

> **Sort by Column:** `Report view` select `Month` → `Column Tools → Sort → Sort by Column → MonthKey` for chronological months.

## 6. Concepts to Remember
- Open `D:\Business Analytic\lab → Sales Analysis` (preserve exactly); yellow warning → `X`; Save to `D:\Business Analytics\MySolution`; `Apply Later` if prompted.
- `New Table` in `Modeling`/`Modelling → Calculations`.
- `Sales Analysis` is copy of `Sales`/`Performance`; blue icon; size↑; refresh recompute.
- Model view: relate `Sales Customer Code` → `Sales Analysis Customer Code`; delete inactive `Sales(Performance)–Sales` (`Yes`).
- Hide 4 fields; add 2 descriptions.
- `Year` fiscal logic: `+1` when month after June.
- Snippets at `D:\Business Analytics\Lab\` for `Quarter` and `Month`.
- Matrix: `Year` then `Month` in `Rows`; expand via forked-double-arrow; months alphabetical until `MonthKey` sort.
- `MonthKey = (YEAR × 100) + MONTH` e.g. `201707` July 2017.

## 7. Input-Dataset
- File: `Sales Analysis` from `D:\Business Analytic\lab` (preserve exactly as in source).
- Tables: `Sales` / `Sales(Performance)` (source uses both names), `Sales Analysis` (new), `Date`.
- Columns: `'Date'[Date]`; `Sales[Customer Code]`; hidden: `Customer Code`, `Product Code`, `Qty`, `Sales Amount`.
- Snippets file at `D:\Business Analytics\Lab\` for `Quarter` and `Month`.
- **Source Note:** Source alternates `Sales` vs `Sales(Performance)` for the source table; preserve both names as written. `Quarter`/`Month` DAX text is not quoted in source (via snippets) — flagged.

## 8. DETAILED PROCEDURE
1. `File → Open Report → Browse Reports → D:\Business Analytic\lab → Sales Analysis`; yellow warning → `X`.
2. `File → Save As → D:\Business Analytics\MySolution`; `Apply Later` if prompted.
3. `Modeling`/`Modelling → Calculations → New Table`; in formula bar create salesperson table (syntax `TableName = DAX returning table`).
4. Create relationship in `Model view`: `Sales Customer Code` → `Sales Analysis Customer Code`.
5. Delete inactive `Sales(Performance)`–`Sales` relationship (`Yes`).
6. Hide in `Sales` table: `Customer Code`, `Product Code`, `Qty`, `Sales Amount` (`Is Hidden Yes`).
7. In `Properties → Description`: `Sales` table `Sales related to Sales`; `Sales(Performance)` `Sales related to region(s)` (tooltips in `Data` pane; alternatives: by salesperson vs by region).
8. `Table Tools → Calculations → New Column`; create `Date` table `Year` column (syntax `ColumnName = DAX single value`).
9. From snippets file at `D:\Business Analytics\Lab\` create `Quarter` and `Month` columns. **Source Note:** Snippet DAX text not provided in source.
10. Validate: `Report view` → new page (`+` next to `Page 1`) → `Visualizations` → matrix visual.
11. `Data` pane `Date` table drag `Year` then `Month` into `Rows`; forked-double-arrow expands years; months sort alphabetically (text default).
12. Fix: `Data view` → add `MonthKey` column; `Report view` select `Month` field → `Column Tools → Sort → Sort by Column → MonthKey`; months chronological.

## 9. WORKFLOW
```text
Get Data → Power Query → Clean → Load → Model → Relationships → DAX → Visuals → Report → Publish → Dashboard
Relevant subset for EXP 12:
Open (D:\Business Analytic\lab\Sales Analysis) → Save As (D:\Business Analytics\MySolution)
 → New Table (Sales Analysis copy) → Model (relate + delete inactive + hide + describe)
 → New Column (Year + Quarter + Month via snippets)
 → Report (new page + matrix Year→Month Rows; alphabetical issue)
 → Data (MonthKey) → Sort by Column (Month by MonthKey → chronological) → Save
```

## 10. Operational Workflow
| Step | Operation | UI Path |
|---|---|---|
| 1 | Open + Save | `File → Open Report → Browse Reports → D:\Business Analytic\lab → Sales Analysis`; yellow `X`; `File → Save As → D:\Business Analytics\MySolution` |
| 2 | Calculated table | `Modeling/Modelling → Calculations → New Table` → formula bar |
| 3 | Relate + cleanup | `Model view`: create `Sales → Sales Analysis`; delete inactive `Sales(Performance)–Sales` (`Yes`) |
| 4 | Hide + describe | Hide 4 fields (`Is Hidden Yes`); `Properties → Description` (2 tooltips) |
| 5 | Calculated columns | `Table Tools → Calculations → New Column` → `Year`; snippets → `Quarter`, `Month` |
| 6 | Validate | `Report view → + → Visualizations → matrix`; `Date[Year]` then `Date[Month]` → `Rows` |
| 7 | Fix sort | `Data view → New Column → MonthKey`; `Report view → Column Tools → Sort → Sort by Column → MonthKey` |

## 11. FORMULAS/DAX
| # | Name | Type | Formula (copyable) | Syntax | Each Function | Each Column Ref | Expected Result | Where Created |
|---|---|---|---|---|---|---|---|---|
| 1 | `Sales Analysis` | Calculated table | ```dax<br>Sales Analysis = 'Sales'<br>``` | `TableName = DAX returning table` | — (table reference) | `'Sales'` (source Sales/Performance table) | Full copy of Sales/Performance data only, no model properties; blue table icon; increases size; recomputed on refresh | `Modeling/Modelling → Calculations → New Table` (formula bar; `Shift+Enter` for new line, `Enter` to commit per source) |
| 2 | `Year` | Calculated column (`Date` table) | ```dax<br>Year = "FY" & YEAR('Date'[Date]) + IF(MONTH('Date'[Date]) > 6, 1)<br>``` | `ColumnName = DAX single value` | `YEAR()` returns year of date; `MONTH()` returns month 1–12; `IF()` adds 1 when month after June; `&` concatenates `"FY"` prefix; `+` numeric addition before concatenation | `'Date'[Date]` (date column, used twice: once in `YEAR`, once in `MONTH`) | Fiscal year text e.g. `FY2018` for July 2017–June 2018 (month > 6 adds 1) | `Table Tools → Calculations → New Column` in `Date` table |
| 3 | `Quarter` | Calculated column (`Date` table) | Snippet-based (see Source Note) | `ColumnName = DAX single value` | Per snippet file | Per snippet file | Quarter value per date row | `New Column` in `Date` table; snippets at `D:\Business Analytics\Lab\` |
| 4 | `Month` | Calculated column (`Date` table) | Snippet-based (see Source Note) | `ColumnName = DAX single value` | Per snippet file | Per snippet file | Month name/text per date row; sorts alphabetically by default | `New Column` in `Date` table; snippets at `D:\Business Analytics\Lab\` |
| 5 | `MonthKey` | Calculated column (`Date` table) | ```dax<br>MonthKey = (YEAR('Date'[Date]) * 100) + MONTH('Date'[Date])<br>``` | `ColumnName = DAX single value` | `YEAR()` ×100 plus `MONTH()` builds numeric `YYYYMM` | `'Date'[Date]` | Numeric e.g. `201707` for July 2017; enables chronological `Sort by Column` | `Data view → New Column` in `Date` table; used via `Column Tools → Sort → Sort by Column` |

**Source Note:** `Quarter` and `Month` DAX text is not quoted in the source summary (created via snippets file at `D:\Business Analytics\Lab\`); do not invent. Salesperson table entry uses `Shift+Enter` then `'Sales'` then `Enter` exactly as described in source.

Additional DAX detail for `Year`:
```dax
Year = "FY" & YEAR('Date'[Date]) + IF(MONTH('Date'[Date]) > 6, 1)
```

Additional DAX detail for `MonthKey`:
```dax
MonthKey = (YEAR('Date'[Date]) * 100) + MONTH('Date'[Date])
```

## 12. PARAMETERS
| Parameter | Value (preserve exactly) |
|---|---|
| Open path | `D:\Business Analytic\lab → Sales Analysis` |
| Save path | `D:\Business Analytics\MySolution` |
| Warning/prompt | Yellow warning → `X`; `Apply Later` if prompted |
| New Table path | `Modeling`/`Modelling → Calculations → New Table` |
| Table formula entry | `Sales Analysis = Shift+Enter 'Sales' Enter` |
| Table traits | Copy of `Sales`/`Performance`; data only; blue icon; size↑; recomputed on refresh |
| New relationship | `Sales Customer Code` → `Sales Analysis Customer Code` |
| Delete | Inactive `Sales(Performance)`–`Sales` → `Yes` |
| Hide (`Is Hidden Yes`) | `Customer Code`, `Product Code`, `Qty`, `Sales Amount` in `Sales` table |
| Descriptions | `Sales`: `Sales related to Sales`; `Sales(Performance)`: `Sales related to region(s)` |
| Alternatives meaning | By salesperson vs by region; tooltips in `Data` pane |
| New Column path | `Table Tools → Calculations → New Column` |
| Snippets path | `D:\Business Analytics\Lab\` for `Quarter`, `Month` |
| Matrix | New page (`+` next to `Page 1`); `Visualizations → matrix`; `Rows`: `Year` then `Month`; forked-double-arrow expands |
| Sort issue | Months alphabetical (text default) |
| Sort fix | Select `Month` → `Column Tools → Sort → Sort by Column → MonthKey` |

## 13. OUTPUT
- Calculated table `Sales Analysis` with relationship, hidden fields and descriptions.
- Calculated columns `Year`, `Quarter`, `Month`, `MonthKey` in `Date`.
- Matrix visual `Year → Month` in `Rows` with chronological months after `MonthKey` sort.

## 14. RESULT INTERPRETATION
- Blue table icon confirms calculated table; tooltips confirm descriptions; hidden fields disappear from `Data` pane display as available fields.
- Matrix expansion confirms `Year` hierarchy; alphabetical months confirm text sort; chronological months after `Sort by Column → MonthKey` confirm numeric sort key works (e.g., `201707`).

## 15. RESULT
Created DAX calculations (calculated table + calculated columns + sort key) and validated chronological month sorting in a matrix visual.

## 16. VIVA
**Basic:**
- Q: What paths are used? Answer: Open `D:\Business Analytic\lab → Sales Analysis`; Save to `D:\Business Analytics\MySolution`; snippets at `D:\Business Analytics\Lab\`.
- Q: What is New Table syntax? Answer: `TableName = DAX returning table` via `Modeling/Modelling → Calculations → New Table`.
- Q: What is New Column syntax? Answer: `ColumnName = DAX single value` via `Table Tools → Calculations → New Column`.

**Practical:**
- Q: How is the salesperson table created? Answer: Formula bar type `Sales Analysis = Shift+Enter 'Sales' Enter`; copy of Sales/Performance, data only.
- Q: How is it integrated? Answer: Model view relate `Sales Customer Code` → `Sales Analysis Customer Code`; delete inactive `Sales(Performance)–Sales` (`Yes`).
- Q: What is hidden and described? Answer: Hide `Customer Code`, `Product Code`, `Qty`, `Sales Amount` (`Is Hidden Yes`); Descriptions `Sales related to Sales` and `Sales related to region(s)`.
- Q: How are time columns validated? Answer: New page (`+`), matrix visual, drag `Year` then `Month` into `Rows`, expand via forked-double-arrow.

**Formula:**
- Q: Explain `Year` formula. Answer: ```dax Year = "FY" & YEAR('Date'[Date]) + IF(MONTH('Date'[Date]) > 6, 1) ``` — fiscal year adds 1 when month after June.
- Q: Explain `MonthKey`. Answer: ```dax MonthKey = (YEAR('Date'[Date]) * 100) + MONTH('Date'[Date]) ``` — e.g. `201707`; numeric chronological key.
- Q: Where are `Quarter`/`Month` from? Answer: Snippets file at `D:\Business Analytics\Lab\` (Source Note: text not quoted).

**Conceptual:**
- Q: Calculated table vs column vs measure? Answer: Table = `TableName = DAX returning table` (blue icon, size↑, refresh recompute); Column = row-wise single value stored; Measure = not created here (aggregation in context).
- Q: Why hide fields? Answer: To simplify `Data` pane (`Is Hidden Yes`) per source.
- Q: Why descriptions? Answer: Tooltips in `Data` pane distinguishing by salesperson vs by region.

**Output:**
- Q: Why months alphabetical initially? Answer: Text default sort; fixed by `Sort by Column → MonthKey`.

**Troubleshooting:**
- Q: Months still alphabetical? Answer: Select `Month` → `Column Tools → Sort → Sort by Column → MonthKey`.
- Q: Multiple paths error? Answer: Delete inactive relationship (`Yes`) as instructed.

## 17. EXAM QUESTIONS
**Very Important:**
- Create and explain `Sales Analysis` calculated table with traits and relationship cleanup.
- Explain `Year` DAX with each function and fiscal logic.
- Explain `MonthKey` and `Sort by Column` fix with example `201707`.

**Important:**
- Differentiate calculated table vs calculated column vs measure.
- Explain hide (`Is Hidden Yes`) and descriptions/tooltips with exact texts.
- Explain matrix validation steps.

**Additional:**
- What are exact open/save/snippets paths?
- What does blue table icon signify?
- What Source Notes apply (Sales naming; snippets missing)?

## 18. COMMON MISTAKES
| Problem | Cause | Solution |
|---|---|---|
| Table carries no formatting/props | Expecting full clone | Remember: data only, no model properties; re-relate/hide/describe |
| Ambiguous paths remain | Not deleting inactive | Delete inactive `Sales(Performance)–Sales` → `Yes` |
| Cluttered fields | Skipping hide | Set `Is Hidden Yes` for 4 listed fields |
| Wrong fiscal year | Misreading `IF(MONTH>6,1)` | Add 1 only when month after June; keep `"FY" &` prefix |
| Alphabetical months persist | Missing sort key | Create `MonthKey`; `Column Tools → Sort → Sort by Column → MonthKey` |
| `Quarter`/`Month` mismatch | Inventing DAX | Use snippets at `D:\Business Analytics\Lab\` only |

## 19. CHECKLIST
- [ ] Opened `D:\Business Analytic\lab → Sales Analysis`; dismissed yellow `X`; Saved to `MySolution`
- [ ] `New Table → Sales Analysis = 'Sales'` (`Shift+Enter`/`Enter`); noted blue icon/size/refresh
- [ ] Created `Sales → Sales Analysis` relationship on `Customer Code`
- [ ] Deleted inactive `Sales(Performance)–Sales` (`Yes`)
- [ ] Hid 4 fields (`Is Hidden Yes`)
- [ ] Added 2 descriptions (exact texts)
- [ ] Created `Year` via `New Column` (exact DAX)
- [ ] Created `Quarter`, `Month` via snippets (`D:\Business Analytics\Lab\`)
- [ ] New page + matrix; `Year` then `Month` in `Rows`; expanded
- [ ] Created `MonthKey`; `Sort by Column → MonthKey`; verified chronological

## 20. QUICK REVISION
- Table: `Sales Analysis = 'Sales'`; blue icon; relate + delete inactive (`Yes`); hide 4; describe 2.
- Columns: `Year = "FY" & YEAR('Date'[Date]) + IF(MONTH('Date'[Date]) > 6, 1)`; `Quarter`/`Month` via snippets; `MonthKey = (YEAR('Date'[Date]) * 100) + MONTH('Date'[Date])` e.g. `201707`.
- Validate: new page + matrix; `Rows: Year → Month`; fix alpha sort via `Column Tools → Sort → Sort by Column → MonthKey`.

# Business Analytics Practical Study Guide

> **Source Note:** This guide is written **STRICTLY** from the provided source summary for **EXP 13, EXP 14, EXP 15** plus the specified closing-section formula list. No additional source data was used. Where wording is generalized, it is marked as **Source Note**.

---

# EXP 13 — Design a Report in Power BI Desktop

## 1. Aim

To design, publish, and explore an interactive **Sales Analysis** report in **Power BI Desktop** and **Power BI Service**.

## 2. Objective

- Open the starter **Sales Analysis** report and save a personal solution copy.
- Publish the report from **Power BI Desktop** to **My Workspace**.
- Explore report interaction in **Power BI Service**: **slicers**, **cross-filtering**, **tooltips**, **filters**, **Focus mode**, **drill-down**, **Full Screen**.

## 3. Software-Tools

- **Power BI Desktop**
- **Power BI Service** (`https://app.powerbi.com`)
- **Microsoft Edge** browser
- Source report: Starter **Sales Analysis** file
- Workspace: **My Workspace**

## 4. Core Concepts

- **Definition — Report:** A multi-page collection of visuals in Power BI. **Purpose:** Interactive analysis. **Key idea:** In EXP 13, pages are **Overview**, **Profit**, **My Performance**.
- **Definition — Dataset:** The data model published with the report. **Purpose:** Feeds all visuals. **Key idea:** Model is published as a **dataset**.
- **Definition — Slicer:** A visual that filters other visuals. **Purpose:** Select **Regions**. **Example:** **Regions slicer** with **Ctrl + multi-select**. **Important exam point:** On **Profit** page, **Region slicer selection differs — slicers not synchronized**.
- **Definition — Cross-filtering:** Selecting data in one visual filters others. **Purpose:** Interactive exploration. **Example:** Select month column in **column/line chart** to cross-filter; **Ctrl + another month** for multiple. **Important exam point:** Cross-filtering filters all other visuals by default.
- **Definition — Bar chart highlighting:** Filtered vs unfiltered display. **Key idea:** **Bold = filtered months**.
- **Definition — Filter icon / Tooltip:** Hover feedback. **Purpose:** See applied filters and values. **Example:** Hover visual top-right **filter icon** shows applied filters (**slicers + cross filters**); hover bar shows **tooltip**.
- **Definition — Focus mode:** Zoom a visual to full page. **Purpose:** Detailed inspection. **Example:** Stacked column visual top-right **Focus mode** icon; top-left **Back to Report** to return.
- **Definition — Ellipsis (…) menu:** Per-visual options. **Key idea:** Try all except **Chat in Teams**.
- **Definition — Filters pane:** Right-side pane for detailed filtering. **Purpose:** Apply filters beyond slicers. **Example:** Expand card; matrix visual + button drills into **Fiscal hierarchy**.
- **Definition — Publishing:** Sending Desktop report to Service. **Purpose:** Share and view online. **Key idea:** `Home ribbon > Share group > Publish` > **My Workspace** > **Select** > **Got It**.
- **Definition — Full Screen:** Distraction-free view mode. **Purpose:** Presentation/interaction. **Example:** Menu bar `View > Full Screen`; bottom commands change page/navigate/exit; right icon exits full screen.
- **Important exam point:** Four item types incl. **reports + datasets**; refresh **Edge** if **dataset** invisible.

## 5. Definitions

> **Report:** A Power BI collection of pages with interactive visuals; here **Sales Analysis** with **Overview**, **Profit**, **My Performance**.
> **Dataset:** The published data model that powers the report; requires Edge refresh if invisible in **My Workspace**.
> **Slicer:** A filter visual; e.g., **Regions slicer** supporting **Ctrl + multi-select**; not synchronized across pages by default in source.
> **Cross-filtering:** Selecting a data point in one visual filters all other visuals by default.
> **Focus mode:** Full-page zoom of a single visual, with **Back to Report** to return.

## 6. Concepts to Remember

- Starter path vs solution path are different drives/folders.
- Must select **Overview page** and **save** before **Publish**.
- **Sign in if needed** during publish.
- Explore in Service via **Navigation pane > expand My Workspace**.
- Views: **All / Content / Datasets+dataflows**.
- Click **empty area** of column/line chart to **undo cross filter**.
- **Pages pane** navigates **Overview / Profit / My Performance**.
- **Filters pane (right)** holds more filters than fit as slicers.

## 7. Input-Dataset

- Starter report: `D:\BUSINESS ANALYSIST\Labs\06-designreport-in-power-bi-desktop\Starter` > **Sales Analysis** file.
- **Source Note:** Exact tables/columns inside Sales Analysis not listed in source summary.
- Solution save location: `D:\PL300\MySolution`.

## 8. PROCEDURE

1. In **Power BI Desktop**, go to `File → Open report → Browse Reports` > navigate to `D:\BUSINESS ANALYSIST\Labs\06-designreport-in-power-bi-desktop\Starter` > open **Sales Analysis** file.
2. Go to `File → Save As` > save to `D:\PL300\MySolution`.
3. Select **Overview** page in **Pages pane**, then save the report.
4. On `Home ribbon → Share group → Publish` (sign in if needed).
5. In **Publish to Power BI** window > select **My Workspace** > **Select**.
6. On success message > click **Got It**.
7. Open **Edge** > go to `https://app.powerbi.com`.
8. In **Navigation pane** > expand **My Workspace**; check views **All / Content / Datasets+dataflows**; identify four item types incl. reports + datasets; if dataset invisible, refresh **Edge**.
9. Select **Sales Analysis** report > in **Pages pane** > open **Overview** page.
10. In **Regions slicer**, use **Ctrl + multi-select**.
11. In column/line chart, select a month column to **cross-filter**; use **Ctrl + another month** for multi-select.
12. Hover visual top-right **filter icon** to see applied filters; hover bar to see **tooltip**.
13. Click **empty area** of column/line chart to undo cross filter.
14. On stacked column visual, click top-right **Focus mode** icon to zoom full page; hover segments for tooltips; click top-left **Back to Report**.
15. Click visual top-right ellipsis **(…)** menu; try all options except **Chat in Teams**.
16. In **Pages pane** > open **Profit** page; observe **Region slicer** selection differs; in **Filters pane (right)** expand card and apply filters; use matrix visual + button to drill into **Fiscal hierarchy**.
17. Open **My Performance** page; go to menu bar `View → Full Screen`; interact with slicer + cross-filter; use bottom commands to change page/navigate/exit; use right icon to exit full screen.

## 9. WORKFLOW

```text
Open Starter Sales Analysis -> Save As to D:\PL300\MySolution
-> Select Overview page + Save
-> Home > Share > Publish -> My Workspace > Select -> Got It
-> Edge > app.powerbi.com > Navigation pane > My Workspace
-> All / Content / Datasets+dataflows (refresh if needed)
-> Open Sales Analysis report
-> Overview: Regions slicer (Ctrl+multi) + column/line chart cross-filter
   -> Check filter icon + tooltips -> Click empty area to undo
   -> Stacked column Focus mode -> Back to Report -> (...) menu (except Chat in Teams)
-> Profit: Check unsynced slicer + Filters pane + matrix drill into Fiscal hierarchy
-> My Performance: View > Full Screen -> Interact -> Exit via bottom/right controls
-> RESULT: Published + explored interactive report
```

## 10. Operational Workflow

| Step | Operation | Verification |
|---|---|---|
| 1 | Open + Save As solution | File at `D:\PL300\MySolution` |
| 2 | Publish Overview | Success + **Got It** |
| 3 | Locate in Service | Report + dataset visible in **My Workspace** |
| 4 | Interact Overview | Slicer + cross-filter + tooltips work |
| 5 | Focus + menu | Full-page zoom + back; **(…)** explored |
| 6 | Profit + My Performance | Filters, drill, Full Screen tested |

## 11. FORMULAS

**No formulas in source** for EXP 13.

## 12. PARAMETERS

- File paths: Starter vs `D:\PL300\MySolution`.
- Publish target: **My Workspace**.
- Pages: **Overview**, **Profit**, **My Performance**.
- Controls: **Regions slicer**, column/line chart months, stacked column segments, matrix + Fiscal hierarchy button.
- Service views: **All / Content / Datasets+dataflows**.
- Full Screen navigation: bottom commands + right exit icon.

## 13. OUTPUT

- Saved solution report at `D:\PL300\MySolution`.
- Published report + dataset in **My Workspace**.
- Interacted visuals with filtering, highlighting, tooltips, Focus mode, drill-down, Full Screen.

## 14. INTERPRETATION

- **Cross-filtering** filters all other visuals by default.
- Bar chart **bold** indicates filtered months.
- **Filter icon** reveals combined slicer + cross-filter context.
- **Profit** page slicer independence shows **slicers not synchronized**.
- **Filters pane** allows deeper filtering than slicers alone.

## 15. RESULT

Published **Sales Analysis** report to **My Workspace** and successfully explored Overview, Profit, and My Performance interactions including slicers, cross-filtering, tooltips, Focus mode, drill into Fiscal hierarchy, and Full Screen. **Source Note:** Exact result wording not quoted in source summary; this is a faithful paraphrase.

## 16. VIVA

**Publishing / Files:**

- Q: What starter file is opened in EXP 13? A: **Sales Analysis** from Starter folder.
- Q: Where is the solution saved? A: `D:\PL300\MySolution` via `File → Save As`.
- Q: What must be selected before Publish? A: **Overview** page, then save.
- Q: What is the publish path? A: `Home ribbon → Share group → Publish` → **My Workspace** → **Select** → **Got It**.

**Service / Items:**

- Q: Where is the report explored? A: In **Edge** at `https://app.powerbi.com`.
- Q: What views exist in My Workspace navigation? A: **All / Content / Datasets+dataflows**.
- Q: What is published as a dataset? A: The report model.
- Q: What to do if dataset is invisible? A: Refresh **Edge**.

**Interaction:**

- Q: How to multi-select slicer values? A: **Ctrl + multi-select** in **Regions slicer**.
- Q: What does selecting a month column do? A: **Cross-filters** all other visuals by default.
- Q: How to undo cross filter? A: Click **empty area** of column/line chart.
- Q: What does bold mean in bar chart? A: Filtered months.
- Q: What does hover on filter icon show? A: Applied **slicers + cross filters**.
- Q: What is Focus mode? A: Full-page zoom via top-right icon; return via **Back to Report**.
- Q: Which ellipsis option is excluded? A: **Chat in Teams**.
- Q: Are slicers synchronized to Profit page? A: No; **Region slicer selection differs**.
- Q: Where are extra filters applied? A: **Filters pane (right)**.
- Q: What does matrix + button do? A: Drills into **Fiscal hierarchy**.
- Q: How to enter/exit Full Screen? A: `View → Full Screen`; exit via bottom commands or right icon.

## 17. EXAM QUESTIONS

1. Write steps to open Sales Analysis and Save As to `D:\PL300\MySolution`.
2. Explain publish workflow to **My Workspace** with success confirmation.
3. Describe how to locate report and dataset in Power BI Service.
4. Explain slicer multi-select and cross-filtering with undo.
5. Differentiate slicers vs Filters pane; explain unsynchronized slicers.
6. Explain Focus mode, tooltips, filter icon, and ellipsis menu.
7. Describe Fiscal hierarchy drill and Full Screen interaction.

## 18. MISTAKES

| Problem | Cause | Solution |
|---|---|---|
| Wrong file opened | Missed Starter path | Use `File → Open report → Browse Reports` to exact Starter folder |
| Publish fails / no target | Overview not saved / not signed in | Select Overview, save, sign in, then Publish to My Workspace |
| Dataset invisible | Service not refreshed | Refresh **Edge** |
| Cross-filter won't clear | Clicked on data not empty area | Click **empty area** of column/line chart |
| Confused by Profit slicer | Assumed sync | Remember slicers not synchronized |
| Can't exit Focus / Full Screen | Missed navigation | Use **Back to Report** / bottom commands / right icon |

## 19. CHECKLIST

- [ ] Title: Design a Report in Power BI Desktop
- [ ] Aim and software listed
- [ ] Input paths noted
- [ ] Procedure with `Menu → Path`
- [ ] Workflow diagram included
- [ ] Output and interpretation written
- [ ] Definitions and viva revised
- [ ] Errors reviewed

## 20. QUICK REVISION

- Open Starter **Sales Analysis** → Save As solution → Publish Overview → **My Workspace**.
- Service: Navigation pane → All/Content/Datasets+dataflows → refresh if needed.
- Interact: **Ctrl+multi slicer**, cross-filter months, tooltips, filter icon, empty-area undo, Focus mode, **(…)** except Teams, unsynced Profit slicer, Filters pane, Fiscal drill, Full Screen.

---

# EXP 14 — Create a Dashboard and Performance Data Analysis

## 1. Aim

To connect, transform, visualize, and publish performance data and create a **dashboard** in Power BI.

## 2. Objective

- Connect an **Excel** dataset via **Get Data**.
- Transform unstructured/redundant data in **Power Query**.
- Build **key influencers** and **custom column chart** visuals.
- Publish report and **pin** a visual to a new **dashboard**.

## 3. Software-Tools

- **Power BI Desktop**
- **Power BI Service** (browser)
- **Power Query editor**
- **Excel** sample workbook as source

## 4. Core Concepts

- **Definition — Get Data:** Connection entry point. **Purpose:** Load Excel dataset and preview columns/rows. **Key idea:** Dialog shows columns/rows; choose **Transform or Load**.
- **Definition — Transformation:** Cleaning unstructured/redundant data. **Purpose:** Make data report-ready. **Example:** Rename rows/columns, delete null rows, change types, relate variables. **Important exam point:** Must transform before visualizing if data is unstructured/redundant.
- **Definition — Power Query editor:** Transformation workspace. **Purpose:** Open via `Home tab → Transform Data`. **Key idea:** Add **Custom Columns**, then **Close & Apply**.
- **Definition — Custom Column:** New calculated column. **Purpose:** Extend model. **Example:** `Add Columns → Custom Columns` dialog (rename + formula) > **OK**.
- **Definition — Hide in report view:** Model cleanup. **Purpose:** Hide unneeded columns from Fields.
- **Definition — Key influencers visual:** AI insight visual. **Purpose:** Analyze **Profit** by drivers. **Example:** Drag **Profit** (Fields) to **Analyze By**; check **Product, Units Sold, Discounts, Segment** etc.
- **Definition — Custom column chart:** Comparison visual on new page. **Purpose:** Multi-measure analysis. **Example:** New page (bottom-left); drag **Product** to **Shared Axis**, **Profit** to **Line values**, others to **Column values**.
- **Definition — Publish Report:** Move Desktop report to Service. **Purpose:** Enable dashboard creation. **Example:** `Home tab ribbon → Publish Report` opens browser Power BI Service.
- **Definition — Pin / Dashboard:** Dashboard creation from visual. **Purpose:** Monitor key visual. **Example:** Page 2 pin icon (upper-right of column chart visual); pin to **new dashboard + name**.
- **Important exam point:** Repeat visual creation for more visuals; save report locally before publish.

## 5. Definitions

> **Power Query:** The editor opened by **Transform Data** for renaming, deleting nulls, changing types, relating variables, and adding **Custom Columns**.
> **Key influencers:** A visual analyzing a metric (**Profit** in **Analyze By**) against explanatory fields (**Product, Units Sold, Discounts, Segment**).
> **Dashboard:** A pinned-visual collection in Power BI Service; created here by pinning the column chart to a new named dashboard.

## 6. Concepts to Remember

- **Transform or Load** choice after preview.
- Unstructured/redundant data **must be transformed**.
- Steps: rename, delete null rows, change types, relate variables.
- **Close & Apply** returns to report.
- Use **Hide in report view** to declutter.
- **Analyze By** holds **Profit** for key influencers.
- Column chart mapping: **Shared Axis / Line values / Column values**.
- Pin icon is **upper-right** of visual.

## 7. Input-Dataset

- **Excel** sample workbook located via **Get Data**.
- Dialog preview shows **columns/rows**.
- Fields used: **Profit, Product, Units Sold, Discounts, Segment** etc.
- **Source Note:** Exact workbook name and row counts not in source summary.

## 8. PROCEDURE

1. On `Home tab ribbon → Get Data`; select **Excel** dataset, locate sample workbook; in dialog review columns/rows; choose **Transform or Load**.
   - **Source Note:** If unstructured/redundant, choose Transform: rename rows/columns, delete null rows, change types, relate variables.
2. Go to `Home tab → Transform Data` to open **Power Query editor**.
3. Go to `Add Columns → Custom Columns`; in **Custom Columns** dialog rename + enter formula > **OK**.
4. Click **Close & Apply**.
5. Hide unneeded columns via **Hide in report view**.
6. In **Visualizations** panel select **key influencers** visual; drag **Profit** (Fields) to **Analyze By**; check **Product, Units Sold, Discounts, Segment** etc.
7. Create **new page** (bottom-left) + custom column chart; drag **Product** to **Shared Axis**, **Profit** to **Line values**, others to **Column values**.
8. Repeat for more visuals; **save report locally**.
9. On `Home tab ribbon → Publish Report` (opens browser **Power BI Service**).
10. On page 2, click **pin icon** (upper-right of column chart visual); pin to **new dashboard + name**.

## 9. WORKFLOW

```text
Home > Get Data > Excel > Preview columns/rows > Transform or Load
-> [If unstructured] Rename / Delete nulls / Change types / Relate variables
-> Home > Transform Data (Power Query)
-> Add Columns > Custom Columns (rename+formula) > OK > Close & Apply
-> Hide in report view
-> Visualizations > Key influencers (Profit to Analyze By + Product/Units/Discounts/Segment)
-> New page > Custom column chart (Product>Shared Axis, Profit>Line values, others>Column values)
-> Repeat visuals -> Save locally
-> Home > Publish Report -> Browser Service
-> Page 2 pin icon (upper-right) -> Pin to new dashboard + name
-> RESULT: Dashboard + performance analysis
```

## 10. Operational Workflow

| Step | Operation | Verification |
|---|---|---|
| 1 | Connect Excel | Preview correct |
| 2 | Transform + Custom Column | Applied via Close & Apply |
| 3 | Hide columns | Cleaner Fields |
| 4 | Key influencers + column chart | Profit analyzed; axis mapping correct |
| 5 | Save + Publish + Pin | New named dashboard created |

## 11. FORMULAS

**No formulas in source** for EXP 14 (Custom Column formula content not specified; **Source Note:** exact formula not provided).

## 12. PARAMETERS

- Source type: **Excel**.
- Transform actions: rename, delete nulls, change types, relate variables.
- Custom Column dialog: name + formula.
- Visual fields: **Profit, Product, Units Sold, Discounts, Segment**.
- Chart slots: **Shared Axis, Line values, Column values**.
- Dashboard: new dashboard name; pin from page 2 column chart.

## 13. OUTPUT

- Transformed model with custom column.
- Key influencers visual + custom column chart(s) (+ repeated visuals).
- Locally saved report.
- Published report + new **dashboard** with pinned column chart.

## 14. INTERPRETATION

- Transformation ensures clean types and no null-distorted analysis.
- **Key influencers** shows which drivers (**Product, Units, Discounts, Segment**) affect **Profit**.
- Column chart with line vs columns separates **Profit** trend from volume drivers.
- Pinned dashboard enables at-a-glance performance monitoring.

## 15. RESULT

Report published and column chart pinned to a new named dashboard, completing performance data analysis. **Source Note:** Exact result wording implied only in source.

## 16. VIVA

**Connect / Transform:**

- Q: How to connect Excel data? A: `Home tab ribbon → Get Data` → select Excel and locate workbook.
- Q: What does the dialog show? A: Columns/rows preview with **Transform or Load**.
- Q: When must data be transformed? A: When **unstructured/redundant**.
- Q: Name four transform actions. A: Rename rows/columns, delete null rows, change types, relate variables.
- Q: How to open Power Query? A: `Home tab → Transform Data`.
- Q: How to add a custom column? A: `Add Columns → Custom Columns` → rename + formula → **OK** → **Close & Apply**.
- Q: How to hide columns? A: **Hide in report view**.

**Visualize / Dashboard:**

- Q: Which visual analyzes Profit drivers? A: **Key influencers** visual.
- Q: Where is Profit dragged? A: To **Analyze By**.
- Q: Which fields are checked? A: **Product, Units Sold, Discounts, Segment** etc.
- Q: How is column chart built? A: New page + drag **Product** to **Shared Axis**, **Profit** to **Line values**, others to **Column values**.
- Q: When to save locally? A: After creating visuals, before publish.
- Q: How to publish? A: `Home tab ribbon → Publish Report` (opens Service).
- Q: How to create dashboard? A: Click page 2 column chart **pin icon (upper-right)** → pin to **new dashboard + name**.

## 17. EXAM QUESTIONS

1. Explain Get Data + Transform or Load decision.
2. List transformation steps for unstructured data.
3. Write steps for Custom Column + Close & Apply + Hide.
4. Explain key influencers setup with Profit and drivers.
5. Explain column chart axis mapping.
6. Describe Publish + Pin to new dashboard workflow.

## 18. MISTAKES

| Problem | Cause | Solution |
|---|---|---|
| Nulls/wrong types in visual | Skipped Transform | Rename, delete null rows, change types before Load |
| Custom column missing | Forgot Close & Apply | Click **Close & Apply** after OK |
| Cluttered Fields | Unused columns visible | Use **Hide in report view** |
| Key influencers empty | Profit not in Analyze By | Drag **Profit** to **Analyze By** + check driver fields |
| Wrong chart mapping | Mixed Line/Column values | Keep **Profit** in Line, others in Column, Product in Shared Axis |
| No dashboard | Pinned to existing / missed pin | Use upper-right pin icon → **new dashboard + name** |

## 19. CHECKLIST

- [ ] Title: Dashboard and Performance Data Analysis
- [ ] Aim and software listed
- [ ] Input fields noted
- [ ] Procedure with `Menu → Path`
- [ ] Workflow diagram included
- [ ] Output and interpretation written
- [ ] Definitions and viva revised
- [ ] Errors reviewed

## 20. QUICK REVISION

- **Get Data Excel** → Transform if unstructured → **Power Query Custom Column** → Close & Apply → Hide.
- **Key influencers (Profit → Analyze By)** + column chart (**Product→Shared Axis, Profit→Line, others→Column**).
- Save → **Publish Report** → pin icon → **new dashboard + name**.

---

# EXP 15 — Presentation of a Case Study (Apple Stock)

## 1. Aim

To present a full **Apple stock** case study from collection to dashboard presentation.

## 2. Objective

- Collect Apple OHLCV data, clean/transform in Power BI, explore with line/bar/candlestick charts, analyze trends with annotations, and build a storytelling **dashboard**.

## 3. Software-Tools

- **Power BI** (import, transform, visuals, dashboard)
- Data source: **Kaggle / reliable source** (**Source Note:** exact dataset link not in source)
- Fields: **date, open, close, high, low, volume**

## 4. Core Concepts

- **Definition — Data Collection:** Gathering stock data. **Purpose:** Foundation for analysis. **Example:** Kaggle/reliable source with **date, open, close, high, low, volume**.
- **Definition — Data Cleaning/Transformation:** Preparing data. **Purpose:** Remove errors. **Example:** Import to Power BI; handle missing, remove duplicates, convert types.
- **Definition — Data Exploration:** Initial visual probing. **Purpose:** See patterns. **Example:** **Line charts (price trends), bar charts (volume), candlestick (OHLC)**.
- **Definition — Stock Price Trends:** Time-based analysis. **Purpose:** Identify events/periods. **Example:** Daily/weekly/monthly line charts; **annotations explaining key events**.
- **Definition — Dashboard Creation:** Storytelling compilation. **Purpose:** User-friendly insights. **Example:** Dashboard with all visuals, insights, explanations; tell compelling story.
- **Full workflow — Key idea:** **Problem → Dataset → Collection → Cleaning → Transformation → Exploration → Visualization → Insights → Dashboard → Presentation**. **Important exam point:** Must present stages in order.
- **Important exam point:** Candlestick encodes **OHLC**; volume bars complement price lines; annotations link visuals to events.

## 5. Definitions

> **Case Study:** An end-to-end narrative from **Problem** to **Presentation**, here applied to **Apple stock (date, open, close, high, low, volume)**.
> **OHLC Candlestick:** A chart showing **open, high, low, close** per period for price action.
> **Dashboard Story:** A user-friendly collection of all visuals, insights, and explanations that tells a compelling story.

## 6. Concepts to Remember

- Fields must include **date + OHLC + volume**.
- Cleaning = missing + duplicates + types.
- Exploration trio: line (trend), bar (volume), candlestick (OHLC).
- Trends at three grains: **daily / weekly / monthly**.
- Annotations explain key events/periods.
- Dashboard = visuals + insights + explanations.

## 7. Input-Dataset

- Apple stock dataset from **Kaggle / reliable source**.
- Columns: **date, open, close, high, low, volume**.
- **Source Note:** Date range, rows, and file name not in source summary.

## 8. PROCEDURE

1. **Data Collection:** Obtain Apple stock data from `Kaggle / reliable source` with fields **date, open, close, high, low, volume**.
2. **Data Cleaning / Transformation:** `Import to Power BI`; handle missing values, remove duplicates, convert data types.
3. **Data Exploration:** Create **line charts (price trends)**, **bar charts (volume)**, **candlestick (OHLC)**.
4. **Stock Price Trends:** Build **daily / weekly / monthly line charts**; identify key events/periods; add **annotations explaining them**.
5. **Dashboard Creation:** Build user-friendly **dashboard** with all visuals, insights, explanations; tell compelling story.
6. Present in full workflow order: `Problem → Dataset → Collection → Cleaning → Transformation → Exploration → Visualization → Insights → Dashboard → Presentation`.

## 9. WORKFLOW

```text
Problem -> Dataset (date,open,close,high,low,volume)
-> Collection (Kaggle/reliable source)
-> Cleaning (missing, duplicates) -> Transformation (convert types, import to Power BI)
-> Exploration (line=trend, bar=volume, candlestick=OHLC)
-> Visualization (daily/weekly/monthly lines + annotations for key events)
-> Insights -> Dashboard (all visuals + insights + explanations)
-> Presentation (compelling story)
```

## 10. Operational Workflow

| Step | Operation | Verification |
|---|---|---|
| 1 | Collect OHLCV | All six fields present |
| 2 | Clean + Transform | No missing/duplicates; correct types |
| 3 | Explore | Three chart types created |
| 4 | Trend + Annotate | Daily/weekly/monthly + event notes |
| 5 | Dashboard + Present | Storytelling dashboard delivered |

## 11. FORMULAS

**No formulas in source** for EXP 15.

## 12. PARAMETERS

- Dataset fields: **date, open, close, high, low, volume**.
- Chart types: line, bar, candlestick.
- Time grains: daily, weekly, monthly.
- Annotation content: key events/periods explanations.
- Dashboard content: visuals + insights + explanations.

## 13. OUTPUT

- Cleaned Apple stock model in Power BI.
- Line, bar, candlestick visuals + daily/weekly/monthly trend charts with annotations.
- User-friendly storytelling **dashboard** and presentation.

## 14. INTERPRETATION

- Line charts reveal price trend direction and volatility.
- Volume bars show trading activity backing price moves.
- Candlesticks detail OHLC action per period.
- Annotations connect visual spikes/drops to key events/periods.
- Dashboard converts visuals into insights and story.

## 15. RESULT

Completed Apple stock case-study workflow from Problem to Presentation with dashboard. **Source Note:** Exact result wording not quoted; faithful paraphrase.

## 16. VIVA

**Collection / Cleaning:**

- Q: Where is Apple data collected from? A: **Kaggle / reliable source**.
- Q: List dataset fields. A: **date, open, close, high, low, volume**.
- Q: How is data cleaned? A: Import to Power BI; handle missing, remove duplicates, convert types.
- Q: Why convert types? A: To ensure dates/prices/volumes analyze correctly.

**Exploration / Trends:**

- Q: Which chart shows price trends? A: **Line charts**.
- Q: Which chart shows volume? A: **Bar charts**.
- Q: Which chart shows OHLC? A: **Candlestick**.
- Q: What does OHLC mean? A: **Open, high, low, close**.
- Q: At what grains are trends analyzed? A: **Daily / weekly / monthly**.
- Q: What identifies key events? A: Trend inspection + **annotations explaining them**.

**Dashboard / Workflow:**

- Q: What makes a dashboard user-friendly? A: All visuals + insights + explanations telling a compelling story.
- Q: Recite full case-study workflow. A: **Problem → Dataset → Collection → Cleaning → Transformation → Exploration → Visualization → Insights → Dashboard → Presentation**.
- Q: What is the final stage? A: **Presentation**.
- Q: What is the first stage? A: **Problem**.

## 17. EXAM QUESTIONS

1. List Apple stock fields and collection source.
2. Explain cleaning/transformation steps in Power BI.
3. Compare line vs bar vs candlestick uses.
4. Explain daily/weekly/monthly trend analysis with annotations.
5. Describe storytelling dashboard contents.
6. Recite and explain the 10-stage case-study workflow.

## 18. MISTAKES

| Problem | Cause | Solution |
|---|---|---|
| Missing fields | Incomplete download | Ensure **date, open, close, high, low, volume** |
| Duplicates/gaps distort trend | Skipped cleaning | Handle missing, remove duplicates, convert types after import |
| Wrong chart for OHLC | Used line/bar only | Use **candlestick** for OHLC |
| Trend unclear | Single grain only | Build **daily/weekly/monthly** lines |
| Dashboard is visuals-only | No insights/explanations | Add insights + annotations + story |
| Presentation out of order | Missed workflow | Follow 10-stage order to Presentation |

## 19. CHECKLIST

- [ ] Title: Presentation of a Case Study (Apple stock)
- [ ] Aim and software listed
- [ ] Input fields noted
- [ ] Procedure with `Menu → Path` / stages
- [ ] Workflow diagram included
- [ ] Output and interpretation written
- [ ] Definitions and viva revised
- [ ] Errors reviewed

## 20. QUICK REVISION

- Collect OHLCV (Kaggle) → Clean (missing/duplicates/types) → Explore (line/bar/candlestick) → Trends (daily/weekly/monthly + annotations) → Dashboard (visuals+insights+story) → Present via 10-stage workflow.

---

# FORMULA & FUNCTION MASTER SHEET

## Excel

| Formula | Meaning | Use |
|---|---|---|
| `=SUM(B2:B7)` | Adds values in range B2:B7 | Exp 2(a)(i) total of a numeric column |
| `=AVERAGE(B2:B7)` | Mean of values in B2:B7 | Exp 2(a)(i) average / imputation reference |
| `=MAX(B2:B7)` | Largest value in B2:B7 | Exp 2(a)(i) range maximum |
| `=MIN(B2:B7)` | Smallest value in B2:B7 | Exp 2(a)(i) range minimum |
| `=COUNT(B2:B7)` | Count of numeric cells in B2:B7 | Exp 2(a)(i) count of observations |
| `=SQRT(A2)` | Square root of cell A2 | Exp 2(a)(i) numerical operator demo |
| `=ROUND(B2,1)` | Rounds B2 to 1 decimal place | Exp 2(a)(i) rounding results |

## Statistics

| Formula | Meaning | Use |
|---|---|---|
| `=Z.TEST(A2:A21,100,15)` | One-sample Z-test p-value for data A2:A21 vs mean 100 with sigma 15 | Exp 4(i): returns 0.181587 one-tailed |
| `0.181587 * 2 = 0.363174` | Two-tailed p from one-tailed Z.TEST | Exp 4(i): two-tailed significance check |
| `Z.TEST` vs ToolPak z-Test | Function returns p-value; ToolPak returns z statistic + critical values | Exp 4: compare quick function vs full ToolPak output |
| `t-Test: Paired Two Sample for Means` | Tests mean difference of paired observations | Exp 4: before/after or matched-pair designs |
| `Anova: Single Factor` | One-way ANOVA F-test for 3+ group means | Exp 4: compares group means via F-test |
| `Anova: Two-Factor` | Two-way ANOVA with replication / without replication | Exp 4: two categorical factors and interaction |

## Normalization

| Formula | Meaning | Use |
|---|---|---|
| `=IF(ISBLANK(A2),AVERAGE(A:A),A2)` | If A2 is blank use column mean, else keep A2 | Exp 5: mean imputation for missing data |
| `=(A2-MIN(A:A))/(MAX(A:A)-MIN(A:A))` | Min-max normalization to 0–1 range | Exp 5: rescales a variable for comparability |
| `=(A2-AVERAGE(A:A))/STDEV(A:A)` | Z-score standardization | Exp 5: alternative normalization reference |

## PCA-KPCA-SVD

| Formula | Meaning | Use |
|---|---|---|
| `Eigenvalue / Total variance` | Proportion of variance explained by a component | Exp 6: select number of PCs |
| `Scree plot elbow` | Point where eigenvalues level off | Exp 6: visual rule for component retention |
| `KPCA kernel trick` | Nonlinear mapping via kernel before PCA | Exp 6: separable structure in high dimensions |
| `A = U S Vt (SVD)` | Matrix factorization into singular vectors and values | Exp 6: dimensionality reduction / compression basis |

## DAX

| Formula | Meaning | Use |
|---|---|---|
| `"FY " & YEAR('Date'[Date]) + IF(MONTH('Date'[Date]) > 6, 1)` | Fiscal-year label: FY + year, rolling over after June | Exp 12: Year calculated column |
| `(YEAR('Date'[Date]) * 100) + MONTH('Date'[Date])` | Numeric YearMonth key e.g. 202401 | Exp 12: MonthKey calculated column for sorting |
| `YEAR('Date'[Date])` | Calendar year of a date | Exp 12: building block for Year / MonthKey |
| `MONTH('Date'[Date])` | Month number 1–12 of a date | Exp 12: building block for fiscal logic and MonthKey |

# IMPORTANT DEFINITIONS BANK

| Term | Definition |
|---|---|
| Workbook | Excel file containing one or more worksheets. |
| Worksheet | Grid of rows and columns where data and formulas are entered. |
| Ribbon | Tabbed toolbar in Excel with Home, Insert, Formulas, Data, and other command groups. |
| Formula | Expression starting with `=` that computes values from cell references and functions. |
| Function | Built-in operation such as SUM, AVERAGE, or SQRT. |
| Range B2:B7 | Cell block from B2 to B7 used for numerical-operator practice. |
| SUM | Adds all numbers in a range. |
| AVERAGE | Arithmetic mean of numbers in a range. |
| COUNT | Counts numeric entries in a range. |
| MAX / MIN | Largest / smallest value in a range. |
| SQRT | Square root of a number. |
| ROUND | Rounds a number to a stated number of digits. |
| Get Data / Text-CSV | Import path for loading external text or CSV files into Excel. |
| Delimited export | Saving data as comma/tab-delimited text for exchange. |
| ToolPak | Excel add-in providing Descriptive Statistics, Z/t tests, and ANOVA tools. |
| Descriptive Statistics | Summary of count, mean, median, mode, standard deviation, variance, range, min, max. |
| Z-test | Tests a mean when population variance is known; uses Z distribution. |
| T-test | Tests means when population variance is unknown; paired t handles matched pairs. |
| ANOVA | Compares means of three or more groups via F-test; one-way uses one factor, two-way uses two factors. |
| F-test | Ratio of between-group to within-group variance used in ANOVA. |
| P-value | Probability of the observed result under the null hypothesis; reject H0 when p < 0.05. |
| Missing data | Absent values handled by deletion or imputation such as column-mean substitution. |
| Min-max normalization | Rescales values to 0–1 using (x − min) / (max − min). |
| PCA | Projects correlated variables onto uncorrelated principal components ordered by variance. |
| KPCA | Kernel-based PCA for nonlinear dimensionality reduction. |
| SVD | Factorizes a matrix into U, S, Vt for compression and latent-structure analysis. |
| Bivariate analysis | Analysis of exactly two variables (e.g. correlation, cross-tab, scatter). |
| Multivariate analysis | Analysis of three or more variables together. |
| Power BI Desktop | Desktop tool for modeling, DAX, and interactive reports. |
| Power Query | Engine for connecting, transforming, and loading data (5 cols, 15 rows Sales query in Exp 10). |
| Relationship | Link between tables; Exp 11 uses one-to-many (1:*), Single direction, Active status. |
| DAX | Formula language for calculated columns and measures. |
| Slicer | Report filter visual enabling cross-filtering of other visuals. |
| Dashboard | Single-page Service canvas of pinned visuals from one or more reports. |
| OHLCV | Open, High, Low, Close, Volume fields used in the Apple stock case study. |

# VIVA MASTER BANK

## Basic Definitions

1. Q: What is business analytics? A: Data-driven decision-making using statistics, models, and visualization.
2. Q: What is a workbook? A: An Excel file containing worksheets.
3. Q: What is a worksheet? A: A grid of rows and columns for data and formulas.
4. Q: What is the Ribbon? A: Excel's tabbed command toolbar.
5. Q: What is a cell range? A: A rectangular block of cells such as B2:B7.
6. Q: What is a formula? A: An expression starting with `=` that calculates a value.
7. Q: What is a function? A: A built-in formula such as SUM or AVERAGE.
8. Q: What is a dashboard? A: A single-page view of key visuals and KPIs.
9. Q: What is a report? A: A multi-page set of Power BI visuals with filters and slicers.
10. Q: What is OHLCV? A: Open, High, Low, Close, Volume fields for stock data.

## Excel Viva

11. Q: What does `=SUM(B2:B7)` do? A: Adds all values from B2 to B7.
12. Q: What does `=AVERAGE(B2:B7)` do? A: Returns the mean of B2:B7.
13. Q: What does `=COUNT(B2:B7)` count? A: Only numeric cells in B2:B7.
14. Q: What does `=MAX(B2:B7)` return? A: The largest value in B2:B7.
15. Q: What does `=MIN(B2:B7)` return? A: The smallest value in B2:B7.
16. Q: What does `=SQRT(A2)` compute? A: The square root of A2.
17. Q: What does `=ROUND(B2,1)` do? A: Rounds B2 to one decimal place.
18. Q: Where is Get Data in Excel? A: On the Data tab for Text/CSV and other sources.
19. Q: What is a delimited file? A: Text with commas, tabs, or other separators between fields.
20. Q: What do Sort and Filter do? A: Order rows and show only matching rows.

## Statistics Viva

21. Q: What is descriptive statistics? A: Summary measures of central tendency, spread, and range.
22. Q: When is a Z-test used? A: When population standard deviation is known and n is large.
23. Q: What does `=Z.TEST(A2:A21,100,15)` return? A: One-tailed p-value 0.181587 for mean 100, sigma 15.
24. Q: What is the two-tailed p for Exp 4(i)? A: 0.363174, double the one-tailed value.
25. Q: When is a t-test used? A: When population variance is unknown or samples are small.
26. Q: What is a paired t-test? A: A test on matched-pair differences such as before/after.
27. Q: What does ANOVA test? A: Equality of three or more group means via an F-test.
28. Q: What is one-way ANOVA? A: ANOVA with one categorical factor.
29. Q: What is two-way ANOVA? A: ANOVA with two factors, including possible interaction.
30. Q: What is the p-value rule? A: Reject H0 if p < 0.05; otherwise fail to reject H0.

## Preprocessing Viva

31. Q: What is missing data? A: Absent or blank values in a dataset.
32. Q: What is mean imputation? A: Replacing blanks with the column mean.
33. Q: What does `=IF(ISBLANK(A2),AVERAGE(A:A),A2)` do? A: Mean-imputes A2 when blank.
34. Q: What is normalization? A: Rescaling variables to a common range.
35. Q: What is min-max normalization? A: (x − min) / (max − min), mapping values to 0–1.
36. Q: What does `=(A2-MIN(A:A))/(MAX(A:A)-MIN(A:A))` do? A: Min-max normalizes A2.
37. Q: Why normalize before modeling? A: To stop large-scale variables dominating distances and weights.
38. Q: What is standardization? A: Converting values to z-scores with mean 0 and SD 1.
39. Q: What is XLMINER used for here? A: Missing-data handling and normalization in Exp 5.
40. Q: Deletion vs imputation? A: Deletion drops rows; imputation fills values and preserves sample size.

## Dimensionality Reduction Viva

41. Q: What is PCA? A: Linear projection onto variance-ordered uncorrelated components.
42. Q: What is KPCA? A: Kernel-based nonlinear PCA.
43. Q: What is SVD? A: Factorization A = U S Vt used for reduction and compression.
44. Q: What is an eigenvalue in PCA? A: Variance captured by that principal component.
45. Q: What is a scree plot? A: Eigenvalues plotted to find the elbow for component retention.
46. Q: What are factor scores? A: Observations projected onto principal components.
47. Q: What are loadings? A: Variable contributions to each component.
48. Q: What is XLSTAT used for here? A: PCA/KPCA/SVD analysis in Exp 6.
49. Q: Why reduce dimensions? A: To remove redundancy, noise, and visualization difficulty.
50. Q: PCA vs feature selection? A: PCA creates new components; selection keeps original variables.

## Bivariate-Multivariate Viva

51. Q: What is bivariate analysis? A: Joint analysis of exactly two variables.
52. Q: What is multivariate analysis? A: Joint analysis of three or more variables.
53. Q: Give two bivariate techniques. A: Correlation and scatter plots.
54. Q: Give two multivariate techniques. A: Multiple regression and PCA.
55. Q: What is correlation? A: Strength and direction of linear association between two variables.
56. Q: What is a scatter plot? A: Bivariate chart showing paired x-y observations.
57. Q: What is cross-tabulation? A: Frequency table of two categorical variables.
58. Q: What is multiple regression? A: Modeling one outcome from several predictors.
59. Q: What is multicollinearity? A: High correlation among predictors destabilizing estimates.
60. Q: How to choose bivariate vs multivariate? A: Use bivariate for pairs and multivariate for 3+ variables jointly.

## Power BI Viva

61. Q: What is Power BI Desktop? A: Free tool for modeling, DAX, and report design.
62. Q: What is Power BI Service? A: Cloud platform for publishing, sharing, and dashboards.
63. Q: What is Power Query? A: Data connection and transformation engine.
64. Q: What was the Exp 10 Sales query size? A: 5 columns and 15 rows.
65. Q: What are the three Power BI views? A: Report, Data, and Model views.
66. Q: What is a relationship? A: A join path between two tables on key columns.
67. Q: What cardinality is used in Exp 11? A: One-to-many (1:*).
68. Q: What filter direction is used in Exp 11? A: Single cross-filter direction.
69. Q: What relationship status is used in Exp 11? A: Active.
70. Q: What is a slicer? A: A visual filter that cross-filters other report visuals.

## DAX Viva

71. Q: What is DAX? A: Data Analysis Expressions for columns, measures, and tables.
72. Q: Calculated column vs measure? A: Column is row-wise stored; measure is aggregated at query time.
73. Q: What does YEAR() do? A: Extracts the calendar year from a date.
74. Q: What does MONTH() do? A: Extracts the month number 1–12.
75. Q: What is the Year DAX in Exp 12? A: `"FY " & YEAR('Date'[Date]) + IF(MONTH('Date'[Date]) > 6, 1)`.
76. Q: What is the MonthKey DAX in Exp 12? A: `(YEAR('Date'[Date]) * 100) + MONTH('Date'[Date])`.
77. Q: Why build MonthKey? A: To get a sortable YearMonth number like 202401.
78. Q: What does IF() do in DAX? A: Returns one value for TRUE and another for FALSE.
79. Q: What does & do in DAX? A: Concatenates text strings.
80. Q: Where are DAX columns created? A: In Data view or Modeling tab as New Column.

## Dashboard Viva

81. Q: How is a report published? A: From Power BI Desktop via Publish to a Service workspace.
82. Q: How is a dashboard created? A: By pinning visuals from reports in the Service.
83. Q: What does Pin do? A: Adds a visual tile to a dashboard.
84. Q: What is cross-filtering? A: Selecting one visual filters the other visuals.
85. Q: What is a Key influencers visual? A: Chart explaining which factors drive a metric.
86. Q: What is drill-through? A: Jumping from a summary visual to a filtered detail page.
87. Q: Dashboard vs report? A: Dashboard is one page of pinned tiles; a report has many interactive pages.
88. Q: What is a workspace? A: A Service container for datasets, reports, and dashboards.
89. Q: What is scheduled refresh? A: Automatic dataset updates in the Service.
90. Q: How is a dashboard shared? A: Via Share link or workspace access in the Service.

## Case Study Viva

91. Q: What dataset is used in Exp 15? A: Apple stock OHLCV data.
92. Q: What does Open mean? A: First traded price of the period.
93. Q: What does Close mean? A: Last traded price of the period.
94. Q: What does Volume show? A: Number of shares traded.
95. Q: Which visuals suit trends? A: Line and area charts over time.
96. Q: Which visuals suit OHLC? A: Candlestick-style, high-low-close, or clustered comparisons.
97. Q: What is the case-study story? A: Trend dashboard linking price, range, volume, and insights.
98. Q: Why add slicers to the case study? A: To filter by year, month, or date range interactively.
99. Q: What is volatility in this context? A: Size of High–Low price swings.
100. Q: Final takeaway of Exp 15? A: Power BI turns OHLCV history into an interactive investment story.

# RAPID-FIRE VIVA — ONE-LINE ANSWERS

- Q: Full form of CSV? A: Comma-Separated Values.
- Q: Excel function for total of B2:B7? A: `=SUM(B2:B7)`.
- Q: Excel function for mean of B2:B7? A: `=AVERAGE(B2:B7)`.
- Q: Excel function for square root? A: `=SQRT(A2)`.
- Q: Round B2 to 1 decimal? A: `=ROUND(B2,1)`.
- Q: ToolPak path? A: File > Options > Add-ins > Analysis ToolPak.
- Q: Z.TEST result in Exp 4(i)? A: One-tailed 0.181587; two-tailed 0.363174.
- Q: Z-test vs t-test? A: Z needs known sigma; t is for unknown sigma or small n.
- Q: Paired t-test use? A: Matched pairs such as before/after.
- Q: ANOVA in one line? A: F-test comparing means of 3+ groups.
- Q: One-way vs two-way ANOVA? A: One factor vs two factors plus interaction.
- Q: Missing-data formula? A: `=IF(ISBLANK(A2),AVERAGE(A:A),A2)`.
- Q: Min-max formula? A: `=(A2-MIN(A:A))/(MAX(A:A)-MIN(A:A))`.
- Q: PCA in one line? A: Variance-ordered uncorrelated projection.
- Q: KPCA in one line? A: Kernel-based nonlinear PCA.
- Q: SVD in one line? A: A = U S Vt factorization.
- Q: Bivariate vs multivariate? A: Two variables vs three or more.
- Q: Power BI building block? A: Visuals fed by model, filtered by slicers.
- Q: Exp 10 query size? A: 5 columns, 15 rows.
- Q: Exp 11 relationship? A: 1:*, Single direction, Active.
- Q: DAX Year column? A: `"FY " & YEAR('Date'[Date]) + IF(MONTH('Date'[Date]) > 6, 1)`.
- Q: DAX MonthKey? A: `(YEAR('Date'[Date]) * 100) + MONTH('Date'[Date])`.
- Q: Publish path? A: Power BI Desktop > Publish > Service workspace.
- Q: Dashboard creation? A: Pin report visuals in the Service.
- Q: OHLCV stands for? A: Open, High, Low, Close, Volume.

# COMMON ERRORS & TROUBLESHOOTING

| Problem | Cause | Solution |
|---|---|---|
| `#NAME?` in SUM/AVERAGE | Typo in function name | Retype `=SUM(B2:B7)` / `=AVERAGE(B2:B7)` exactly |
| `#DIV/0!` in AVERAGE | Empty or text-only range | Check B2:B7 contains numbers; use COUNT to verify |
| SQRT returns `#NUM!` | Negative input | Ensure A2 >= 0 before `=SQRT(A2)` |
| ROUND wrong digits | Wrong second argument | Use `=ROUND(B2,1)` for one decimal |
| CSV columns merged | Wrong delimiter on import | In Get Data specify comma delimiter and Text/CSV type |
| ToolPak missing | Add-in not enabled | File > Options > Add-ins > Enable Analysis ToolPak |
| Descriptive Statistics blank | No input range selected | Select numeric range and tick Summary statistics |
| Z.TEST `#VALUE!` | Non-numeric cells in A2:A21 | Clean text/blanks; verify sigma 15 and mean 100 |
| Misreading 0.181587 | Confusing tails | One-tailed 0.181587; two-tailed 0.363174; compare with 0.05 |
| Paired t wrong layout | Unpaired columns | Place pairs in adjacent columns with equal row counts |
| ANOVA misinterpretation | Reading F as p | Compare p-value with 0.05; ANOVA compares group means via F-test |
| Mean imputation not applied | Formula not filled down | Copy `=IF(ISBLANK(A2),AVERAGE(A:A),A2)` down the column |
| Normalization > 1 or < 0 | Wrong min/max scope | Use full-column `MIN(A:A)` / `MAX(A:A)` in `=(A2-MIN(A:A))/(MAX(A:A)-MIN(A:A))` |
| PCA add-in path error | XLSTAT not loaded | Enable XLSTAT; follow PCA wizard variable selection |
| Power Query type errors | Wrong column types | Set Date/Whole Number/Decimal types in Power Query Editor |
| Relationship inactive | Wrong keys or duplicates | Check key columns; set 1:*, Single, Active in Model view |
| DAX syntax error | Wrong quotes or brackets | Use `'Date'[Date]` with single quotes and square brackets |
| MonthKey unsorted | Text sorting | Keep numeric `(YEAR('Date'[Date]) * 100) + MONTH('Date'[Date])` for sorting |
| Publish fails | Not signed in / no workspace | Sign in, select a workspace, then Publish |
| Pin option missing | Reading view instead of Service | Open the report in Power BI Service, then Pin visual |
| Case-study dates as text | Import type wrong | Convert to Date in Power Query before visuals |

# FINAL PRACTICAL REVISION SHEET

## 1. Experiments at a Glance

| Exp | Topic | Tool | Main Operation |
|---|---|---|---|
| 1 | Explore Features of MS Excel | MS Excel | Ribbon, workbook, formulas, charts, filter |
| 2(a)(i) | Numerical Operators | MS Excel | SUM AVERAGE COUNT MAX MIN SQRT ROUND on B2:B7 |
| 2(a)(ii) | Data Import/Export | MS Excel | Get Data Text/CSV import, delimited export |
| 3 | Statistical Operations | Excel + ToolPak | Descriptive Statistics summary |
| 4 | Z-test T-test & ANOVA | Excel + ToolPak | Z.TEST, paired t, one-way / two-way ANOVA |
| 5 | Data Pre-processing | Excel + XLMINER | Mean imputation, min-max normalization |
| 6 | PCA KPCA SVD | Excel + XLSTAT | Dimensionality reduction, scree, scores |
| 7 | Bivariate & Multivariate | Excel | 2-var vs 3+ var techniques |
| 8 | Plotting Functions | Excel | Insert charts via Chart Wizard |
| 9 | Power BI Desktop Features | Power BI Desktop | 12 feature areas tour |
| 10 | Load Transformed Data | PBI + Power Query | Sales query 5 cols 15 rows |
| 11 | Data Model | PBI Desktop | Relationships 1:*, Single, Active |
| 12 | DAX Calculations | PBI + DAX | Year and MonthKey columns |
| 13 | Design a Report | PBI Desktop + Service | Publish, slicers, cross-filter |
| 14 | Dashboard & Performance Analysis | PBI + Service | Key influencers, pin dashboard |
| 15 | Case Study Apple Stock | Power BI | OHLCV trends dashboard story |

## 2. Most Important Formulas

- `=SUM(B2:B7)`, `=AVERAGE(B2:B7)`, `=MAX(B2:B7)`, `=MIN(B2:B7)`, `=COUNT(B2:B7)`
- `=SQRT(A2)` and `=ROUND(B2,1)`
- `=Z.TEST(A2:A21,100,15)` = 0.181587; two-tailed 0.363174
- `=IF(ISBLANK(A2),AVERAGE(A:A),A2)` for missing data
- `=(A2-MIN(A:A))/(MAX(A:A)-MIN(A:A))` for normalization
- Year: `"FY " & YEAR('Date'[Date]) + IF(MONTH('Date'[Date]) > 6, 1)`
- MonthKey: `(YEAR('Date'[Date]) * 100) + MONTH('Date'[Date])`

## 3. Most Important Definitions

- Mean, median, mode, standard deviation, variance, range
- Z-test (known sigma), t-test (unknown sigma), paired t (matched pairs)
- ANOVA: F-test comparing 3+ group means; one-way = one factor, two-way = two factors
- P-value < 0.05 rejects H0
- Normalization, PCA, KPCA, SVD, bivariate vs multivariate
- Power Query, relationship (1:*, Single, Active), DAX, slicer, dashboard, OHLCV

## 4. Most Important Workflows

- Excel: Enter data > Apply formula on B2:B7 > Verify > Chart > Filter
- ToolPak: Enable add-in > Data > Data Analysis > Descriptive Statistics / z-Test / t-Test / Anova > Set ranges > Read p-value
- Preprocessing: Find blanks > `IF(ISBLANK...)` > Normalize with min-max > Verify 0–1
- PCA: Load XLSTAT > Select variables > Eigenvalues > Scree elbow > Scores and loadings
- Power BI: Get Data > Power Query (5 cols, 15 rows) > Model (1:*, Single, Active) > DAX Year/MonthKey > Visuals > Slicers > Publish > Pin dashboard

## 5. Most Important Procedures

1. Exp 1–2: Explore Ribbon, practice SUM/AVERAGE/COUNT/MAX/MIN/SQRT/ROUND, import/export CSV.
2. Exp 3: Run ToolPak Descriptive Statistics and read mean, median, SD, min, max.
3. Exp 4: Run Z.TEST, paired t-test, one-way and two-way ANOVA; interpret p vs 0.05.
4. Exp 5: Impute blanks with column mean; normalize with min-max formula.
5. Exp 6: Run PCA/KPCA/SVD in XLSTAT; retain components by eigenvalue and scree.
6. Exp 7–8: Apply bivariate vs multivariate techniques; plot with Insert Charts.
7. Exp 9–11: Tour 12 Power BI areas; load Sales query; set 1:*, Single, Active relationships.
8. Exp 12: Create Year and MonthKey DAX columns.
9. Exp 13–14: Build report with slicers, publish, pin dashboard, check key influencers.
10. Exp 15: Build Apple OHLCV trend dashboard and story.

## 6. Most Important Viva Questions

- Difference between workbook and worksheet?
- What do SUM, AVERAGE, COUNT, SQRT, ROUND do?
- Z-test vs t-test vs paired t vs ANOVA?
- What is the Exp 4 Z.TEST result and its two-tailed value?
- How do you handle missing data and normalize a column?
- What are PCA, KPCA, and SVD?
- Bivariate vs multivariate with examples?
- What were the Sales query size and relationship settings?
- Write the Year and MonthKey DAX expressions.
- How do you publish a report and create a dashboard?

## 7. Common Errors

- Formula typos, wrong ranges, text in numeric ranges
- ToolPak disabled, wrong ANOVA choice, confusing one/two-tailed p
- Forgetting to fill imputation/normalization formulas down
- Wrong Power Query types, inactive relationships, DAX quote errors
- Publish without sign-in/workspace; pin from wrong view; dates left as text

## 8. Last-Minute Checklist

- [ ] Titles — all 15 experiment titles memorized
- [ ] Aims — one-line aim for each experiment
- [ ] Software — Excel, ToolPak, Power Query, Power BI Desktop/Service, DAX, XLSTAT, XLMINER uses
- [ ] Input — ranges B2:B7, A2:A21, Sales 5 cols 15 rows, OHLCV fields
- [ ] Procedure — step order for ToolPak, preprocessing, PCA, modeling, DAX, publish/pin
- [ ] Formulas — SUM/AVERAGE/COUNT/MAX/MIN/SQRT/ROUND, Z.TEST, IF(ISBLANK), min-max, Year/MonthKey DAX
- [ ] Workflow — input > transform > model > visual > interpret chain
- [ ] Output — statistics tables, p-values, normalized columns, reports, dashboards
- [ ] Interpretation — p < 0.05 rule, ANOVA F logic, scree elbow, cross-filter behavior
- [ ] Definitions — 30-term bank revised
- [ ] Viva — 100 Q/A plus rapid-fire one-liners revised
- [ ] Errors — master troubleshooting table revised
