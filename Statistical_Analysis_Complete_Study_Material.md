---
title: Statistical Analysis — Complete Study Material (Unit IV + Unit V)
date: 2026-09-09
tags:
  - study-material
  - statistics
  - unit-IV
  - unit-V
  - bivariate-analysis
  - multivariate-analysis
  - time-series
aliases:
  - Statistical Analysis Complete Notes
---

# Statistical Analysis — Complete Study Material

> **Source: Provided PDFs + Current chat**
> - PDF 1: `UNIT-IV (1) (1).pdf` — 21 slides, UNIT IV Bivariate Analysis (Source: Provided PDF)
> - PDF 2: `DEV Unit V MULTIVARIATE AND TIME SERIES ANALYSIS.pdf` — 28 pages, UNIT V Multivariate and Time Series Analysis, Author: JUSTIN (Source: Provided PDF)
> - Context: Current chat — priority order: (1) Multivariate Analysis, (2) Time Series Analysis, (3) Three-Variable Contingency Tables, (4) Bivariate Analysis, (5) Contingency Tables, (6) Percentage Tables, (7) Crosstab and Pivot Tables.
>
> **External Academic Expansion** blocks are clearly labelled and used ONLY where PDFs were incomplete. They clarify; they do not replace PDF terminology.

## Table of Contents

- [How to Use This Study Material](#how-to-use-this-study-material)
- [UNIT IV](#unit-iv--bivariate-and-two-variable-analysis)
  - [1. Bivariate Analysis 🔥🔥🔥](#1-bivariate-analysis--)
  - [2. Percentage Tables 🔥🔥🔥](#2-percentage-tables--plan)
  - [3. Contingency Tables 🔥🔥🔥](#3-contingency-tables--plan)
  - [4. Crosstab and Pivot Tables 🔥🔥🔥](#4-crosstab-and-pivot-tables--plan)
  - [Scatterplots, Regression Lines, Outliers](#5-scatterplots-regression-lines-and-outliers-context-current-chat--supporting-topic)
- [UNIT V](#unit-v--multivariate-and-time-series-analysis)
  - [5. Multivariate Analysis 🔥🔥🔥🔥🔥](#6-multivariate-analysis--all-sections)
  - [6. Time Series Analysis (TSA) 🔥🔥🔥🔥🔥](#7-time-series-analysis-tsa--all-sections)
  - [7. Three-Variable Contingency Tables 🔥🔥🔥🔥](#8-three-variable-contingency-tables--all-sections)
  - [Causal Explanations + Longitudinal Data](#9-causal-explanations-context-current-chat--supporting-topic-for-mva)
- [Cross-Topic Comparisons](#cross-topic-comparisons-)
- [Important Formula Sheet 🧮](#important-formula-sheet-)
- [Important Definitions](#important-definitions-master-list-)
- [Workflow Diagrams (Master)](#workflow-diagrams-master-)
- [15-Mark Examination Preparation 📝](#15-mark-examination-preparation-)
- [Final Rapid Revision](#final-rapid-revision-)

## How to Use This Study Material

1. **First reading:** Read Unit IV topics 1–4 in order, then Unit V topics 5–7. Each topic follows the same 15-part structure (Definition → Purpose → Concepts → Types → Explanation → Methods → Formulae → Procedure → Example → Interpretation → Applications → Advantages/Limitations → Important Points → 15-mark Question → Answer Framework).
2. **Exam writing:** Use the [15-Mark Examination Preparation](#15-mark-examination-preparation-) section for answer skeletons and keywords.
3. **Last day:** Use only [Final Rapid Revision](#final-rapid-revision-). It repeats nothing new.
4. **Labels to trust:**
   - `Source: Provided PDF` = exam authority; preserve this terminology in answers.
   - `Context: Current chat` = exam-priority guidance.
   - `> **External Academic Expansion**` = reputable-university clarification added because the PDF did not adequately cover the point.

---

# UNIT IV — Bivariate and Two-Variable Analysis

## 1. Bivariate Analysis 🔥🔥🔥

### 1. Definition

> **Definition (Source: Provided PDF, Slide 2):** "The term bivariate analysis refers to the analysis of two variables. It is a methodical statistical technique applied to a pair of variables (features/attributes) of data to determine the empirical relationship between them. In other words, it is meant to determine any concurrent relations (usually over and above a simple correlation analysis)."

**In simple terms:** Study exactly two variables together (denoted X and Y, one often dependent and one independent) to see whether and how they move together.

> **Definition — purpose variant (Source: Provided PDF, Slide 2):** "Bivariate analysis is performed to find the relationship between each variable in the dataset and the target variable of interest (or) using 2 variables and finding the relationship between them."

### 2. Purpose / Objective

- Find the relationship between each variable and the target variable.
- Determine concurrent relations beyond simple correlation.
- Visualise the relationship (scatter plot intuition: plot one variable against another on a Cartesian plane/X–Y axes; if data fit a line or curve, there is a relationship/correlation).
- Example given in PDF: plot caloric intake versus weight.
- Example tools named in PDF: box plot, violin plot.

### 3. Core Concepts

- Variables denoted **X and Y**; changes are analysed between the two to understand the extent of change.
- One variable is typically dependent, the other independent.
- Relationship types named in syllabus line (Slide 1): **Linear, Non-linear**. 📌
- Three common ways to perform bivariate analysis (Slide 3): scatter plots, correlation coefficients, simple linear regression.

### 4. Classification / Types

**A. By variable type (Source: Provided PDF, Slide 4):**

| Combination | PDF description |
|---|---|
| Numerical + Numerical | Both dependent and independent variables have numerical values. |
| Categorical + Categorical | Both variables are in "static" (categorical) form; analysis interprets data and makes statements/predictions; helps determine cause and impact. |
| Numerical + Categorical | One variable numerical, one categorical; one dependent, one independent. |

**B. By method (Slide 3):** Scatter plots | Correlation coefficients | Simple linear regression.

### 5. Detailed Explanation

**Scatter plots (Slide 3):** Graphical first step; shows pattern.

**Correlation coefficients (Slide 3):** Single-number summary.

- Coefficient = 0 → variables not related (per PDF wording).
- Coefficient = +1 or −1 → perfectly correlated.

> **External Academic Expansion — Pearson correlation (added because PDF gives only the 0 / ±1 rule, no formula):**
> The standard Pearson product-moment correlation is $r = \\frac{\\sum(x_i-\\bar{x})(y_i-\\bar{y})}{\\sqrt{\\sum(x_i-\\bar{x})^2\\sum(y_i-\\bar{y})^2}}$, range −1 to +1. Sign = direction; magnitude = strength.
> External Source: NPTEL — Business Statistics / Statistical Inference course family (hypothesis testing, correlation/regression coverage).
> https://onlinecourses.nptel.ac.in/noc20_mg23/preview

**Simple linear regression (Slide 3):** Uses a wide range of tools to determine how the data plot could be related. The plot may follow an exponential curve. Regression analysis gives the equation for the line or curve and helps find the correlation coefficient.

### 6. Methods / Techniques

1. **Scatter-plot reading:** Plot X vs Y; line/curve fit ⇒ relationship; dot pattern ⇒ positive, negative, or non-existent relationship; also reveals clusters and outliers.
2. **Correlation:** Apply coefficient rule above.
3. **Regression:** Fit line/curve; obtain equation; use for prediction.
4. **Large-feature shortcut (Slide 7):** With 30–70+ features, running every pair one-by-one is too slow → use **pair plot / pair grid** from the seaborn library. Each cell is a bivariate graph; PairGrid also allows customisations.

### 7. Formulae

Only one explicit equation is in the Unit IV deck (regression line, Slide 20):

$$y = mx + b$$

where `m` = slope, `b` = y-intercept. (Source: Provided PDF.)

> **Not specified in the provided sources:** No PDF formula for the correlation coefficient, chi-square, Fisher's exact, t-test, ANOVA, or resistant lines. Formulas for those below are labelled External Academic Expansion.

### 8. Step-by-Step Procedure

```mermaid
flowchart TD
    A[Select two variables X and Y] --> B[Identify types: Num-Num, Cat-Cat, Num-Cat]
    B --> C[Choose tool: Scatter / Correlation / Regression OR Crosstab-Pivot / Categorical plots / PairGrid]
    C --> D[Plot or tabulate relationship]
    D --> E[Read pattern: positive, negative, none; clusters; outliers]
    E --> F[Quantify: correlation coefficient; regression equation]
    F --> G[Interpret and conclude for target variable]
```

### 9. Example

- **Caloric intake vs weight** (scatter choice example, Slide 2).
- **Credit-card fraud** (Slide 5): Y = fraud/not; X = customer at hometown / away / outside country.
- **Age vs gender counting; age by segment; income/expenses by loan-repayment status; revenue per month** (Slides 5–6).

### 10. Interpretation

- Line/curve fit ⇒ relationship or correlation exists.
- No pattern ⇒ no evident relationship.
- Always check clusters and outliers before concluding.

### 11. Applications

Target-variable exploration; fraud classification; customer segmentation; loan-status analysis; monthly revenue aggregation; regression prediction.

### 12. Advantages / Limitations

- Advantages: quick visual picture; single-number correlation; predictive equation; PairGrid scales to many features.
- Limitations: correlation 0 (as worded in PDF) means "not related" — but non-linear relations can hide here, so always plot; outliers distort the perceived relationship; pair-by-pair analysis is time-consuming for large data.

### 13. Important Points

- Bivariate = exactly two variables (X, Y).
- Three method pillars: scatter, correlation, simple linear regression.
- Type combination decides the tool (see §4 table).
- PairGrid is the PDF's prescribed shortcut for 30–70+ features.

### 14. 15-Mark Exam Question 📝

> "Define bivariate analysis. Explain the three variable-type combinations with suitable tools, and the three common ways of performing bivariate analysis. Illustrate with the fraud and revenue examples."

### 15. 15-Mark Answer Framework

Introduction (definition) → Variable-type table → Three methods (scatter/correlation/regression + rules) → Python/visual toolkit note → Examples → Interpretation caution (outliers) → Conclusion + keywords (*empirical relationship, X–Y, concurrent relations*).

---

## 2. Percentage Tables 📌

### 1. Definition

> **Definition (Source: Provided PDF, Slide 10):** "A percentage table displays the frequency distribution of two categorical variables, but instead of just showing counts (frequencies), it shows percentages — making it easier to compare proportions across groups."

**In simple terms:** Same cross-tabulation as a contingency table, but cells show % instead of (or alongside) raw counts so groups of different sizes become comparable.

### 2. Purpose / Objective

Compare proportions across groups of unequal size; tell a clear story while still letting readers verify conclusions.

### 3. Core Concepts

- Built from the master dataset in the PDF: **Parental Occupation (NS-SEC) × Main activity at age 19, N = 6161** (Slides 9, 11–13).
- Rows = 7 occupation groups (Higher professional, Lower professional, Intermediate, Lower supervisory, Routine, Other/unclassified, Total).
- Columns = 8 activities (Full-time education, Govt. supported training, Full-time job, Part-time Job, Out of work, Looking after home/family, Other, Total).

### 4. Classification / Types (Source: Provided PDF, Slide 10)

1. **Row Percentage Table** — percentages across rows; each row sums to 100.0.
2. **Column Percentage Table** — percentages down columns; each column sums to 100.0.
3. **Total Percentage Table** — percentages of grand total; all cells sum to 100.0.

### 5. Detailed Explanation

- **Total % (Slide 11):** e.g. Higher-professional + Full-time education = 10.8% of all 6161; bottom row shows 40.8% in full-time education, 35.3% in full-time job overall.
- **Row % (Slide 12):** within-occupation distribution. E.g. Higher professional: 64% full-time education, 24% full-time job; Lower supervisory: 23% education, 48% job — the key contrast the PDF expects you to read.
- **Column % (Slide 13):** composition of each activity. E.g. of those in Full-time education: 26.4% Higher professional + 34.0% Lower professional; of those Out of work: 25.1% Routine.

### 6. Methods / Techniques

Construction rule (implied by Slides 10–13; standard reading preserved):

- Row % = (cell count / row total) × 100
- Column % = (cell count / column total) × 100
- Total % = (cell count / grand total N=6161) × 100

Table-craft rules (Slides 14–17) — the PDF's nine quality principles:

1. **Reproducibility vs clarity:** tell the story AND let readers check it; prefer visuals, omit extraneous detail.
2. **Labelling:** title is the first thing read; short but summarises contents.
3. **Sources:** state source fully — not just "from Social Trends" but volume + year + table/page (even column for complex tables).
4. **Sample data:** give sampling method, achieved N, response/refusal rate, area, frame.
5. **Missing data:** report item non-response, not just overall response rate.
6. **Definitions:** don't overload; if terms explained elsewhere, cite exact section/page.
7. **Opinion data:** always give exact question wording + response categories if read out (PDF example: *"Who do you think is the most powerful person in Britain today?"*).
8. **Reconstructability:** minimum base Ns must allow converting % back to raw frequencies.
9. **Layout:** use space/grid lines effectively; white space preferred, but grid lines help show heading extent in complex tables.

### 7. Formulae 🧮

As in §6 above (Source: Provided PDF structure; formula symbols are standard arithmetic, no external model imported).

### 8. Step-by-Step Procedure

```mermaid
flowchart TD
    A[Start from raw frequency contingency table] --> B{Which comparison?}
    B -->|Within-group profiles| C[Row percentages: divide by row total]
    B -->|Composition of outcomes| D[Column percentages: divide by column total]
    B -->|Share of whole sample| E[Total percentages: divide by N=6161]
    C --> F[Check each row sums to 100.0]
    D --> F
    E --> F
    F --> G[Apply 9 table-craft rules: title, source, sample, missing, definitions, layout, reconstructability]
```

### 9. Example

Master NS-SEC table (Source: Provided PDF): raw counts e.g. Higher professional row = 663, 41, 249, 41, 21, 0, 21, Total 1036; column totals = 2511, 418, 2175, 378, 394, 150, 135; Grand 6161. Row % and column % anchor examples are in §5 above — reproduce two rows/columns in the exam answer.

### 10. Interpretation

- Row % answers: *"Within this parental group, where do young people go?"*
- Column % answers: *"Within this activity, from which background do they come?"*
- Total % answers: *"What share of all 6161 does this cell represent?"*

### 11. Applications

Any two-categorical comparison with unequal group sizes (education × occupation, segment × outcome).

### 12. Advantages / Limitations

- Advantage: comparability across groups.
- Limitation/caution: % hides N — always give base Ns (principle viii); report missing data; exact question wording matters for opinion data.

### 13. Important Points

- Three types; know which sums to 100 (row-wise / column-wise / grand).
- N = 6161 anchor; 40.8% education vs 35.3% full-time job overall.
- Nine table-craft principles are highly examinable as a "well-designed table" question.

### 14. 15-Mark Exam Question 📝

> "Using the Parental Occupation × Main activity (N=6161) data, explain row, column and total percentage tables with interpretation. What makes a well-designed table?"

### 15. 15-Mark Answer Framework

Intro (definition) → Table anatomy (rows/cols) → Three % types with one numeric illustration each → Interpretation rules (three questions) → Nine design principles (condensed) → Conclusion.

---

## 3. Contingency Tables 📌

### 1. Definition

> **Definition (Source: Provided PDF, Slide 8):** "A contingency table does numerically what the three-dimensional bar chart does graphically. The Concise Oxford Dictionary defines contingent as 'true only under existing or specified conditions'. A contingency table shows the distribution of each variable conditional upon each category of the other. The categories of one variable form the rows, and the categories of the other variable form the columns. Each individual case is then tallied in the appropriate pigeonhole depending on its value on both variables."

**In simple terms:** A row × column grid counting how many cases fall into each combination of two categorical variables — each variable's distribution conditional on the other's categories.

### 2. Purpose / Objective

Show conditional distributions numerically; foundation for percentage tables and for chi-square/Fisher testing (syllabus line, Slide 1).

### 3. Core Concepts

- **Anatomy — Fig. 4.4 (Slide 8):** interior **cells**, **row marginals** (right column), **column marginals** (bottom row), **grand total** (bottom-right corner).
- Raw frequency table (Slide 9) is the base; percentage tables (§2) are derived views.

### 4. Classification / Types

- **Two-way (two-variable):** I rows × J columns (I×J matrix). Fully covered in PDF.
- **Three-way:** covered separately in [§8](#8-three-variable-contingency-tables--all-sections) (Unit V).

### 5. Detailed Explanation

Each case tallied into exactly one cell by its value on both variables. Marginals give univariate distributions; cells give joint distribution; conditioning (row/column %) gives conditional distribution.

### 6. Methods / Techniques

- **Construction:** define row categories, column categories, tally, add marginals + grand total.
- **Analysis line from syllabus (Slide 1):** "Analyzing Contingency Tables: Chi-Square Test, Fisher's Exact Test". The deck lists these but provides **no slides elaborating them**.

> **External Academic Expansion — Chi-square / Fisher (added because the PDF names but does not explain these tests):**
> - **Chi-square test of independence:** $\chi^2 = \sum \frac{(O-E)^2}{E}$, where $O$ = observed cell count, $E$ = (row total × column total)/grand total; df = (rows−1)(cols−1). Large $\chi^2$ (small p) ⇒ reject independence.
> - **Fisher's exact test:** exact p-value for 2×2 tables; preferred when expected counts are small (<5). Uses the hypergeometric distribution rather than the chi-square approximation.
> - **Handling several batches (syllabus line): t-tests** compare means of two groups; **ANOVA** compares means across 3+ groups (F-test on between- vs within-group variance).
> External Source: NPTEL — Business Statistics (Chi-square tests, Week 10; ANOVA, Week 9); NPTEL — Applied Statistics and Econometrics (contingency table and chi-squared test).
> https://onlinecourses.nptel.ac.in/noc20_mg23/preview
> https://onlinecourses.nptel.ac.in/noc24_ec03/preview

### 7. Formulae

- PDF: none (raw counts only).
- External (labelled above): chi-square statistic, expected-frequency formula, df rule.

### 8. Step-by-Step Procedure

```mermaid
flowchart TD
    A[Define row and column categories] --> B[Tally each case into one cell]
    B --> C[Add row marginals, column marginals, grand total]
    C --> D[Derive row, column, total percentage views]
    D --> E[Test independence: Chi-square if expected counts adequate, else Fisher exact]
    E --> F[Interpret conditional distributions]
```

### 9. Example

NS-SEC × activity raw table (Slide 9) — see [§2 §9](#2-percentage-tables-); Fig. 4.4 anatomy schematic (Slide 8).

### 10. Interpretation

Read conditionally: rows show outcome profiles per group; columns show group composition per outcome. A three-dimensional bar chart shows the same graphically.

### 11. Applications

Fraud × location; age × gender; occupation × activity; any categorical × categorical question.

### 12. Advantages / Limitations

- Advantage: exact conditional picture; verifiable base for tests.
- Limitation: raw counts mislead when group sizes differ (use %); chi-square needs adequate expected counts (else Fisher).

### 13. Important Points

- Quote the "pigeonhole" + "conditional upon each category" phrasing — examiners reward it.
- Draw Fig. 4.4 anatomy (cells/marginals/grand total).
- Know when chi-square vs Fisher applies (external label).

### 14. 15-Mark Exam Question 📝

> "Define a contingency table with its anatomy. Construct it from the NS-SEC example and explain how row/column/total percentages and chi-square/Fisher tests are used to analyse it."

### 15. 15-Mark Answer Framework

Definition (quote) → Anatomy diagram → Construction steps → NS-SEC illustration → Percentage views → Tests (label external) → Interpretation → Conclusion.

---

## 4. Crosstab and Pivot Tables 📌

### 1. Definition

> **Definition — Crosstabs (Source: Provided PDF, Slide 5):** "It is used to count between categories or get summaries between two categories. Pandas library has this functionality."
> **Definition — Pivots (Source: Provided PDF, Slide 5):** "Another useful functionality that can be applied to Pandas data frames to get Excel like Pivot tables. This can work for 2+ categorical variables when placed in the proper hierarchy."

**In simple terms:** Crosstab = computer-generated contingency count/summary; Pivot = Excel-like multi-variable summary table on a DataFrame hierarchy.

### 2. Purpose / Objective

Count between categories or summarise a third variable/metric (e.g. revenue, cost) across two categories; handle 2+ categorical variables in a hierarchy.

### 3. Core Concepts

- For **categorical + categorical** analysis (Slide 5).
- Visualisation note: crosstabs shown with **heat maps** in Python.
- Summary "shows count or mathematical/logical aggregation of a 3rd variable/metric like revenue or cost."
- Companion tools (Slide 6, categorical + continuous): **categorical plots for aggregates** (totals/counts of a numerical variable, e.g. revenue per month; or counts of another categorical) and **distribution plots** (range/statistics of a numerical variable across categories — e.g. age variance per segment; income/expenses by loan-repayment status).
- Toolkit named: Pandas, Pandas DataFrames, seaborn PairGrid; plots named: box plot, violin plot, swarm plot.

### 4. Classification / Types

| Tool | Handles | Output |
|---|---|---|
| Crosstab | 2 categorical variables | Counts or summaries (+ heat map) |
| Pivot table | 2+ categoricals in hierarchy | Excel-like aggregates of a metric |
| Categorical aggregate plot | Categorical × continuous | Totals/counts per group |
| Distribution plot | Categorical × continuous | Range/statistics per group |

### 5. Detailed Explanation

Use crosstabs/pivots when both variables are categorical; use categorical/distribution plots when one side is continuous. Pivot hierarchy lets you nest variables (e.g. segment → loan status → revenue).

### 6. Methods / Techniques

Python workflow per PDF: DataFrame → `crosstab` (counts/heat map) or `pivot_table` (aggregations in hierarchy) → read summaries.

### 7. Formulae

> **Not specified in the provided sources** (aggregation depends on chosen function — count, sum, mean — per analysis question).

### 8. Step-by-Step Procedure

```mermaid
flowchart TD
    A[Load DataFrame] --> B{Both variables categorical?}
    B -->|Yes| C[Crosstab for counts/summaries + heat map]
    B -->|Yes, 2+ vars| D[Pivot table in hierarchy + aggregate metric]
    B -->|One continuous| E[Categorical aggregate or distribution plot]
    C --> F[Read summaries and compare]
    D --> F
    E --> F
```

### 9. Example

- Age vs gender counts; fraud (Y) vs location (X); revenue for each month (Slide 6).

### 10. Interpretation

Same conditional logic as contingency tables; pivot adds a metric layer (e.g. which segment-location yields highest revenue).

### 11. Applications

Fraud detection, customer counting, monthly revenue reporting, segment-wise age/income analysis.

### 12. Advantages / Limitations

- Advantage: fast summaries; hierarchy scales beyond 2 variables.
- Limitation: aggregation choice (count vs mean vs sum) changes the story — state it explicitly.

### 13. Important Points

- Crosstab = counts between 2 categories; Pivot = Excel-like, 2+ variables in hierarchy.
- Heat maps for crosstabs; box/violin/swarm + PairGrid elsewhere in the toolkit.

### 14. 15-Mark Exam Question 📝

> "Distinguish crosstabs and pivot tables. Explain their construction on Pandas DataFrames with the fraud and revenue examples, and state when categorical aggregate/distribution plots are used instead."

### 15. 15-Mark Answer Framework

Definitions (quote both) → Comparison table → Workflow diagram → Examples → Interpretation → Conclusion.

---

## 5. Scatterplots, Regression Lines and Outliers (Context: Current chat — supporting topic)

### 1. Definition

> **Definition (Source: Provided PDF, Slide 18):** "A scatter plot is a graphical representation of two variables, showing the relationship between them. A regression line, also known as a line of best fit, is drawn on a scatter plot to represent the general trend of the data. Outliers are data points that deviate significantly from the overall pattern or trend of the scatter plot."

### 2. Purpose / Objective

Visualise relationship (or lack thereof) between two continuous variables; summarise trend; predict one variable from the other; flag unusual cases.

### 3. Core Concepts

- Dots = individual cases, one variable per axis (Slide 19).
- Pattern ⇒ positive, negative, or non-existent relationship; also reveals clusters and outliers.
- Regression line = straight line best representing trend; calculated to minimise distance to points; form $y = mx + b$.
- Outliers = points far from main cluster.

### 4. Classification / Types

- Relationship: positive / negative / non-existent.
- Line: line of best fit (PDF covers only straight line; syllabus line mentions "resistant lines" with no elaboration).

> **External Academic Expansion — resistant lines (syllabus gap):**
> A resistant line (e.g. Tukey's resistant line / median-median line) fits the trend using medians of thirds so a few outliers do not pull the line. The PDF names "Resistant Lines" in the syllabus line but provides no method; this one-sentence clarification is added only to define the term.
> External Source: NPTEL — Applied Multivariate Statistical Modeling lecture series (robust/resistant fitting context), NPTEL platform.
> https://onlinecourses.nptel.ac.in/noc21_mg48/preview

### 5. Detailed Explanation

- Scatter figure (Slide 18): x ≈ 20–120, y ≈ 0–160, upward trend with best-fit line ⇒ positive relationship illustration.
- Regression use: predict Y from X.
- Outlier causes (Slide 21): data-collection errors, measurement errors, or genuinely unusual cases.
- Outlier effect: can significantly affect the regression line and distort the perceived relationship.

### 6. Step-by-Step Procedure

```mermaid
flowchart TD
    A[Plot X vs Y as dots] --> B[Read pattern: positive, negative, none + clusters]
    B --> C[Fit regression line y = mx + b minimising distances]
    C --> D[Flag points far from cluster as outliers]
    D --> E[Investigate cause: error vs genuine extreme]
    E --> F[Handle appropriately and re-assess trend + prediction]
```

### 7. Example

Caloric intake vs weight; Slide 18 upward-cloud figure.

### 8. Important Points

- Four bullets each for scatter / regression / outliers (Slides 19–21) are ready-made 5-mark answers.
- Identifying/handling outliers is "an important step" (PDF wording) — always state it.

### 9. 15-Mark Exam Question 📝

> "Explain scatterplots, regression lines and outliers with a diagram. How do outliers affect regression and how should they be handled?"

---

# UNIT V — Multivariate and Time Series Analysis

## 6. Multivariate Analysis 🔥🔥🔥🔥🔥 (All sections)

### 1. Definition

> **Definition (Source: Provided PDF, §5.1):** "The data analysis involving three variables is termed as three variable analyses or more precisely it is termed as multivariate analysis." / "Multivariate analysis is defined as a process of involving multiple dependent variables resulting in one outcome." / "Multivariate analysis (MVA) is a statistical procedure for analysis of data involving more than one type of measurement or observation. It may also mean solving problems where more than one dependent variable is analyzed simultaneously with other variables."

**In simple terms:** Analyse several variables at once — especially several dependents together — because most real-world problems (PDF example: weather depends on pollution, humidity, precipitation, not season alone) are multivariate.

### 2. Purpose / Objective — Five central goals (Source: Provided PDF)

1. **Data reduction / structural simplification:** simplify without sacrificing valuable information; easier interpretation.
2. **Sorting and grouping:** create groups of "similar" objects/variables from measured characteristics.
3. **Investigation of dependence:** are variables mutually independent, or do some depend on others?
4. **Prediction:** determine relationships to predict one or more variables from others.
5. **Hypothesis construction and testing:** test hypotheses in terms of multivariate population parameters; validate assumptions.

### 3. Core Concepts — Five relationships among three variables (X = predictor, Y = response, Z = third variable)

| # | Relationship | Core idea (Source: Provided PDF) | Test |
|---|---|---|---|
| Base | X → Y | One relationship (line/curve); model predictive ability / effect of X on Y; direction can be swapped or two-headed for correlation. Names across fields matter less than (i) relationships answer the analysis questions, (ii) reflect the data. | — |
| 1 | Covariate correlated with X | X–Z not independent ⇒ joint effect on Y; X's coefficient = marginal/unique effect after controlling Z; whole-model fit includes joint + unique effects. | Include X+Z together; rerun without Z, watch X's coefficient change. |
| 2 | Covariate independent of X | Z unrelated to X but predicts Y ⇒ X–Y can become *more* significant; Z explains otherwise-unexplained variance (removed from test denominator). | Hierarchical regression (add predictors in separate steps). |
| 3 | Spurious (confounder) | Z related to both X and Y creates false X–Y link. Classic: ice-cream (X) predicts shark attacks (Y); confounder temperature (Z). | Cannot separate from #1 by testing alone — need substantive theory; question results. |
| 4 | Mediation | X affects Z, Z affects Y; X→Y has direct + indirect (via Z) effects. E.g. stress (X) → hormones (Z) → depression (Y). | Series of regressions / path analysis; modern: test indirect-effect strength. |
| 5 | Moderation | Effect of X on Y differs by Z's value; X predicts Y differently per Z. X–Z may or may not correlate. E.g. depression–health link weak without poverty, strong with poverty (Z = Yes/No). | Include X×Z interaction term. |

Additional PDF notes: multicollinearity — if X–Z correlation too high, estimates break down; soil example (altitude X, moisture Z, potassium Y — water flows downhill so X–Z moderately correlated but separable); finger-dexterity example (manipulation X, response time Y, dexterity Z — significance appears only after control); all relationships can occur with >2 predictors in one model.

### 4. Classification / Types — Dependence vs Interdependence (Source: Provided PDF)

> Guiding question: *Are the involved variables dependent on each other or not?*

**Dependence techniques** (some variables dependent on others; cause→effect; predict dependent from independents; in ML, analyst declares which is which; PDF example: weight predicted by height + age):

1. **Multiple regression** — extend simple regression: predict Y from 2+ Xs; Y = dependent/outcome/target/criterion; multiple x's per case: (x1)1, (x2)1, (x3)1, Y1.
2. **Conjoint analysis** — survey-based; how people value attributes (features/functions/benefits); models end-user choice; marketing, product, operations research.
3. **Multiple discriminant analysis** — determine group membership from predictors via linear combinations maximising group differences; sort objects with minimal error.
4. **Linear probability model (LPM)** — binary outcome regressed on explanatory variables (binary or continuous); use when dependent is binary and independents include non-metric ones.
5. **MANOVA (multivariate ANOVA + covariance)** — extend ANOVA: multiple categorical independents → 2+ metric dependents; compare vectors of group means; general-linear-model extension; ANOVA itself remains one of the most widely used models in academia.
6. **Canonical correlation analysis (CCA)** — linear relations between two *sets* of variables (p-set vs q-set); multivariate extension of correlation; purposes: data reduction + interpretation; summarises p×q correlations into fewer statistics; motivation similar to PCA.
7. **Structural equation modeling (SEM)** — analyse structural relationships; broad flexible family of related methods, not one technique.

**Interdependence techniques** (no dependent/independent split; structure/patterns of the dataset):

1. **Factor analysis** — condense many variables into few ("dimension reduction"); group highly correlated variables; includes PCA and common factor analysis.
2. **Cluster analysis** — classify objects into clusters with no prior membership info; adaptable; singles out distinguishing features.
3. **Multidimensional scaling (MDS)** — map of relative positions from a distance/proximity matrix only; 1–3+ dimensions; metric or non-metric solution; proximities from experiments directly or as correlation matrix.
4. **Correspondence analysis** — visualise rows + columns of non-negative (usually cross-tabulated count) data as points on a map with spatial interpretation; extendable via transformations.

```mermaid
flowchart TD
    MVA[Multivariate Analysis] --> D[Dependence: predict dependents]
    MVA --> I[Interdependence: structure, no dependents]
    D --> D1[Multiple regression]
    D --> D2[Conjoint analysis]
    D --> D3[Discriminant analysis]
    D --> D4[Linear probability model]
    D --> D5[MANOVA]
    D --> D6[Canonical correlation]
    D --> D7[SEM]
    I --> I1[Factor analysis / PCA]
    I --> I2[Cluster analysis]
    I --> I3[MDS]
    I --> I4[Correspondence analysis]
```

### 5. Interpretation of results (Source: Provided PDF)

Hardest part. Summarise in table + text; highlight: multivariate test statistic used; degrees of freedom; appropriate test statistics; calculated p-value (p < x). **Reliability and validity are the most important determining factors.**

Parametric vs non-parametric frame (Source: Provided PDF, §5.1 table):

| S.No | Parametric tests | Non-parametric tests |
|---|---|---|
| 1 | Interval / ratio scale | Nominal / ordinal scale |
| 2 | Outliers absent | Outliers present |
| 3 | Uniformly distributed data | Non-uniform data |
| 4 | Equal variance | Unequal variance |
| 5 | Usually large sample | Small sample |

One-line versions: parametric = assumes fixed distributional parameters; non-parametric = distribution-free.

### 6. Formulae 🧮 (Source: Provided PDF)

- **Discriminant equation:** $F = B_0 + B_1X_1 + B_2X_2 + \\dots + B_pX_p + \\varepsilon$, where F = latent variable (linear combination), $X_1\\dots X_p$ = independents, $B_0\\dots B_p$ = discriminant coefficients, $\\varepsilon$ = error.
- **LPM example:** $Died_i = B_0 + B_1 age_i + \\varepsilon_i$; E[Y|X] = proportion of 1s given X = probability of Y given X; $\\beta_1$ = change in death probability per additional year of age.

### 7. Step-by-Step Procedure

```mermaid
flowchart TD
    A[Frame question: dependence or structure?] --> B[Map X-Y-Z roles: covariate, confounder, mediator, moderator]
    B --> C[Choose family: Dependence 7 vs Interdependence 4]
    C --> D[Fit model: control, hierarchical, path, or interaction as per role]
    D --> E[Check multicollinearity and assumptions: parametric vs non-parametric]
    E --> F[Report: test statistic, df, p-value, reliability-validity]
    F --> G[Conclude: unique vs joint effects; direct vs indirect; group vs structure]
```

### 8. Example

Weather (season + pollution + humidity + precipitation); soil altitude–moisture–potassium; dexterity–manipulation–response time; ice-cream–shark–temperature; stress–hormones–depression; depression–health–poverty.

### 9. Applications

Economics, healthcare, pharma, applied sciences, sociology, policy-making; traditional stronghold in behavioural sciences (psychology, psychiatry, allied fields) due to complexity.

### 10. Important Points

- Five relationships + their distinct tests are the most examinable table in Unit V.
- Dependence (7) vs interdependence (4) with one-line purpose each.
- Five MVA goals; reliability + validity as deciding factors; parametric/non-parametric 5-row table.

### 11. 15-Mark Exam Question 📝

> "Define multivariate analysis and its five objectives. Explain the five three-variable relationships with diagrams, examples and tests. Classify MVA techniques into dependence and interdependence with suitable applications."

### 12. 15-Mark Answer Framework

Definition → Objectives (5) → Five-relationship table with diagrams + examples + tests → Technique tree (7+4) → Interpretation/reporting + parametric table → Applications → Conclusion.

---

## 7. Time Series Analysis (TSA) 🔥🔥🔥🔥🔥 (All sections)

### 1. Definition

> **Definition (Source: Provided PDF, §5.5):** "Time series is collection of observations of well-defined data items obtained through repeated measurements over time. E.g. measuring the value of retail sales each month."
> **Forecasting (Source: Provided PDF):** "use of statistical methods to predict future behavior based on historical data."

**In simple terms:** Ordered observations over time (order matters — reordering changes meaning); analyse patterns to predict future.

### 2. Purpose / Two goals (Source: Provided PDF)

1. Identify patterns explaining behaviour.
2. Use patterns to forecast new values.
Plus modelling uses: predict future outcomes, understand the past, make policy suggestions (same spirit as cross-sectional/panel modelling).

### 3. Core Concepts

- **Decomposition — 3 components:** trend (long-term direction), seasonal (systematic calendar-related), irregular/residual (unsystematic short-term; what remains after trend + seasonal removed).
- **Time-series vs cross-sectional:** time-series = same items at different times; cross-sectional = many units at one time; pooled = combination.
- **Two properties:** measured sequentially; at most one measurement per time unit. Regular (equally spaced) vs irregular (e.g. IoT sensor gaps/missing data).
- **Stock vs flow:** stock = attribute at a point in time ("stocktake", e.g. labour-force survey in reference week). Flow is named as the second type in the PDF list.

> **Not specified in the provided sources:** the PDF names "flow" as a type but gives no definition/example — do not invent one in the exam; state the stock definition and note flow is only named.

- **Examples in action (PDF list):** weather, rainfall, temperature, EKG heart-rate, EEG brain monitoring, quarterly sales, stock prices, automated trading, industry forecasts, interest rates.

### 4. Characteristics — first checks (Source: Provided PDF)

Trend? Seasonality (calendar highs/lows — seasons, quarters, months, weekdays)? Outliers (far from other data)? Long-run non-seasonal cycle? Constant vs non-constant variance? Abrupt level/variance changes? Then classify stock/flow; regular/irregular.

**Patterns in detail:**

- **Trend:** general behaviour; positive long-term slope = upward trend; negative = downtrend.
- **Seasonal effects / adjustment:** fluctuation caused by calendar events (season, time-of-day/week); fixed frequencies; starts/ends in same period. Examples: December retail surge (Christmas); summer water use; trading-day effects (working-day count differs per month); moving holidays (Easter timing shifts effects yearly).
- **Seasonality component:** stable timing/direction/magnitude; sources: natural (seasonal weather; summer snow = irregular, not seasonal), business/administrative (school terms), social/cultural (Christmas), calendar variations (Easter, Chinese New Year).
- **Cycle:** non-seasonal rise/fall, non-fixed magnitude, can exceed a year, non-repetitive, external drivers, harder to predict; forecasting methods exploit these patterns.
- **Time-series graph:** observed values (y) vs time (x); preliminary detector for mean-reversion vs explosive behaviour, trend, seasonality, structural breaks; guides testing/diagnostics/estimation.
- **Mean reversion:** returns over time to a time-invariant mean; must know if model includes non-zero mean (unit-root tests use different regressions/statistics/distributions).
- **Structural breaks:** sudden change at a point; shifts in level; destabilise parameters; need testing; plots give preliminary identification.

> **External Academic Expansion — stationarity wording (PDF states "weak stationarity" conditions; MIT OCW confirms identical definition):**
> Weak/covariance stationarity: constant finite mean, constant finite variance, autocovariances independent of time. MIT OCW Time Series Analysis (14.384) defines 2nd-order stationarity the same way (mean, variance, cov($y_t,y_{t+k}$) free of $t$).
> External Source: MIT OpenCourseWare 14.384 — Lecture Notes 1: Stationarity, Lag Operator, ARMA, and Covariance Structure.
> https://ocw.mit.edu/courses/14-384-time-series-analysis-fall-2013/4f2256b0a9c3157a2676806ed261eb8f_MIT14_384F13_lec1.pdf

### 5. Methods / Techniques

**A. Simple forecast methods (3, Source: Provided PDF):** Average (future = mean of all past) | Moving average (mean of predefined recent window) | Naive (next = most recent). Simple; different assumptions.

**B. TSA model catalogue (Source: Provided PDF — 8 listed):** Classification (assign categories) | Curve fitting (plot along curve; study variable relations) | Descriptive (trends/cycles/seasonality) | Explanative (cause-effect understanding) | Exploratory (visual; main characteristics) | Forecasting (history as model; future plot points/scenarios) | Intervention (how an event changes data) | Segmentation (split into segments; reveal source properties).

**C. Time-domain vs frequency-domain:** two broad approaches. Time-domain = future as function of past + present (regression of present on own past + other variables' past); estimates used for forecasting; popular in econometrics.

**D. Univariate vs multivariate (Source: Provided PDF + table):**

| Univariate examples | Multivariate examples |
|---|---|
| Univariate GARCH | Vector Autoregressive (VAR) |
| SARIMA | Vector Error Correction Model (VECM) |
| Univariate unit-root tests | Multivariate unit-root tests |

Univariate = single dependent series (e.g. heart rate from its own past + exogenous vars). Multivariate = several dependents, each possibly depending on others' past + present (e.g. GDP + inflation + unemployment jointly).

**E. Linear vs nonlinear:** structural breaks diminish constant-parameter reliability ⇒ special nonlinear models: detect breaks, estimate timing, test unit roots with breaks, model behaviour before/after/between breaks.

**F. Stationarity + autocorrelation + Durbin–Watson (Source: Provided PDF):**

- Many models valid only under weak stationarity (same finite mean + variance always; autocovariances time-free). Others = non-stationary.
- **Autocorrelation:** correlation of a series with its own past ⇒ need distinct models. **Consequences:** OLS estimators remain valid but OLS standard errors/tests become invalid. Fix: re-weight before estimation — **generalised least squares** (GLS) on transformed data (needs true autocorrelation parameters); with assumed covariance structure = **weighted least squares** (WLS); or iterative covariance estimation.
- **Detect:** residual-vs-time plot; random scatter about zero ⇒ no autocorrelation; pattern ⇒ likely autocorrelation.
- **Durbin–Watson test:** null = no first-order autocorrelation vs errors correlated with previous period (positive/negative). Steps (PDF order corrected to logical sequence): (1) OLS-estimate model; (2) predict dependent; (3) compute residuals (observed − predicted); (4) square + sum residuals; (5) difference successive residuals, square, sum; (6) DW = (5)/(4); compare with upper/lower critical values (depend on # independents).

**G. Box–Jenkins ARIMA (Source: Provided PDF):**

- **ARIMA = Autoregressive Integrated Moving Average** (fundamental univariate model). AR = current on lagged dependente; I = subtract past from current (differencing) to stationarise; MA = dependence on past stochastic terms. Notation **ARIMA(p,d,q)**: p = AR lags, d = differencing order, q = MA lags.
- **5 Box–Jenkins steps:** (1) transform to stationarity; (2) propose p,d,q; (3) estimate model; (4) evaluate; (5) repeat 2–4 to improve.
- **Stationarising (3 sub-steps):** unit-root test → proper differencing order if non-stationary → retest after differencing.
- **Order identification tools:** ACF + PACF patterns; Box–Pierce and Box–Ljung joint-significance tests; AIC and BIC/SIC (Bayesian/Schwarz) criteria.
- **Estimation methods:** (non)linear least squares; maximum likelihood; generalised method of moments.
- **Cross-correlation / cross-covariance:** autocorrelation = series with own past; cross-correlation = one series vs another's values across lags (scaled −1 to +1; strength + evolution); cross-covariance = unscaled covariance of co-movement (direction + scale).
- **Multivariate Box–Jenkins:** >1 time-dependent variable (e.g. temperature + humidity). **Holt–Winters:** exponential smoothing for seasonal data prediction.

### 6. Workflow Diagrams

**TSA pipeline:**

```mermaid
flowchart TD
    A[Collect ordered observations] --> B[Plot time-series graph: y vs time]
    B --> C[Check: trend, seasonality, cycle, outliers, variance, breaks; stock-flow; regular-irregular]
    C --> D[Clean: time-based indexing, visualising, grouping, resampling]
    D --> E[Test stationarity; difference if needed; retest]
    E --> F[Identify p,d,q via ACF-PACF, Box-Pierce-Ljung, AIC-BIC]
    F --> G[Estimate: LS / ML / GMM]
    G --> H[Diagnose residuals: DW + residual-vs-time]
    H --> I[Forecast: simple, ARIMA, VAR-VECM, Holt-Winters if seasonal]
    I --> J[Interpret and policy-use]
```

**Forecasting workflow (two-goal view):** Identify patterns → Use patterns to predict.

### 7. Examples

Retail sales; December surge; summer water; Easter shift; Ravi 339→390 / Rani 332→355 / Logu 360→438 (longitudinal, but same plotting logic); temperature + humidity (multivariate).

### 8. Important Points

- 3 components; 3 simple methods; 8-model catalogue; 5 ARIMA steps.
- Weak-stationarity conditions; OLS-valid-but-SE-invalid under autocorrelation; GLS/WLS fix.
- DW 6 steps; ACF/PACF + AIC/BIC for order; Holt–Winters ⇔ seasonality.

### 9. 15-Mark Exam Question 📝

> "Define time series and its characteristics. Explain trend, seasonality, cycle and irregular components with examples. Describe stationarity, autocorrelation and the Box–Jenkins ARIMA procedure with order-identification and estimation methods."

### 10. 15-Mark Answer Framework

Definition + goals → Graph + characteristic checks → Components with examples → Simple methods → Stationarity/autocorrelation/DW → ARIMA(p,d,q) + 5 steps + tools + estimation → Multivariate note (VAR/VECM, Holt–Winters) → Conclusion.

---

## 8. Three-Variable Contingency Tables 🔥🔥🔥🔥 (All sections)

### 1. Definition

> **Definition (Source: Provided PDF, §5.3):** "Three-way contingency tables involve three binary or categorical variables." Cross-classification of observations by levels of three categorical variables: X = 1..I, Y = 1..J, Z = 1..K; each sample triplet (X,Y,Z) summarised as a three-dimensional table (n = sample size).

**In simple terms:** A two-way table with a third layer — one two-way table per level of the third variable.

### 2. Purpose / Objective

Reveal whether an X–Y association persists, disappears, or reverses within levels of Z (confounding/mediation/moderation made visible); extend two-variable logic "and beyond".

### 3. Core Concepts

- Two-way = I rows × J columns (I×J matrix).
- Three-way = I×J×K; two general types of marginal counts, three specific marginals per type (PDF statement preserved).
- **Partial tables:** display a three-way table as a set of two-way tables — three ways: (i) I tables of Y×Z per X level; (ii) J tables of X×Z per Y level; (iii) K tables of X×Y per Z level.
- PDF's canonical example: two 2×2 tables — X×Y within Z1 and X×Y within Z2.

### 4. Step-by-Step Procedure

```mermaid
flowchart TD
    A[Collect triplet X,Y,Z per case] --> B[Choose layering: K X-Y tables per Z]
    B --> C[Build each partial 2-way table + marginals]
    C --> D[Compute row-column-total percentages within each partial]
    D --> E[Compare X-Y association across Z1 vs Z2]
    E --> F[Conclude: persistent, explained-away spurious, or moderated]
```

### 5. Example

Two 2×2 partials (X×Y | Z1; X×Y | Z2) — draw both with marginals in the exam; link to ice-cream–shark–temperature (spurious) and depression–health–poverty (moderation) narratives from §6.

### 6. Important Points

- Dimensions I, J, K; partial-table trio (I / J / K slicings); 2×2×2 canonical case.
- Always interpret with the five-relationship lens (covariate / confounder / mediator / moderator).

### 7. 15-Mark Exam Question 📝

> "Define three-way contingency tables. Explain partial tables with the 2×2×2 example and show how they distinguish spurious, mediated and moderated X–Y relationships."

### 8. 15-Mark Answer Framework

Definition + notation → Partial-table trio → Worked 2×2×2 sketch → Percentage reading per partial → Link to spurious/mediation/moderation → Conclusion.

---

## 9. Causal Explanations (Context: Current chat — supporting topic for MVA)

### 1. Definition (Source: Provided PDF, §5.2)

Science seeks causal relationships (does X cause Y / does the independent change the dependent?). Explanations are usually probabilistic ("influence", "may cause"); historians assert "probably", not "always". Demonstrating that A caused B is logically hazardous — temporal precedence (A before B) alone never proves causation.

### 2. Establishing causality — 3 musts

1. **Correlation** between events (degree of co-occurrence/interactivity).
2. **Proper temporal order** — cause before effect (even a tiny interval; never simultaneous).
3. **Theoretical generalisation** linking them (usually implicit but essential).

### 3. Seven logical pitfalls (fallacies)

1. **Correlation ⇒ cause** (*cum hoc, propter hoc*): correlation necessary, never sufficient; can disestablish but never establish cause.
2. **Effect before cause** (*post hoc, propter hoc*): effect must follow cause with an interval.
3. **Reductionism:** confusing a probable/possible cause with the prime cause; flattening complexity.
4. **Indiscriminate pluralism:** throwing unweighted, undefined causes at the reader ⇒ confusion.
5. **Identity:** assuming cause must resemble effect.
6. **Responsibility-as-cause:** merging "why did it happen?" with "who is to blame?".
7. **Mechanistic cause:** dissecting interacting causes independently — alone unimportant, jointly decisive.

### 4. Examples of social causal claims (PDF list)

Population increase ⇒ innovation; free press ⇒ low famine; transport systems ⇒ commerce/habitation patterns; new markets ⇒ norm-system changes.

### 5. 15-Mark Exam Question 📝

> "State the three requirements for a causal explanation and explain the seven logical pitfalls with illustrations."

---

## 10. Longitudinal Data + Data Cleaning (Source: Provided PDF, §§5.4, 5.6 — supporting topics)

### A. Longitudinal data

> **Definition:** Dataset tracking the same information on the same subjects at multiple time points; outcomes (and possibly treatments/exposures) collected at multiple follow-ups.

**Illustrative table (PDF):** Ravi 339,350,362,366,381,390 (2001–06); Rani 332,343,350,351,351,355; Logu 360,380,400,420,430,438 — steady rise; Logu highest growth.

**Primary advantage:** measure change — teacher effectiveness across successive classes / with experience; policy effects before vs after introduction; precise impact estimation.

**Benefits:** (1) incident events recorded prospectively; onset timing correlated with factor changes; (2) prospective exposure ascertainment reduces recall bias (diseased subjects over-recalling exposure = measurement error); (3) individual-level change in outcomes/exposure; individual change patterns. (PDF numbering jumps 3→5; 4 is missing — preserved as-is.)

### B. Data cleaning — concept and methods

> **Definition:** "Process of identifying and correcting inaccurate records from [the] dataset along with recognizing unreliable or irrelevant parts." First steps of EDA: understand → cleanse → generate dataset. Margin for non-design error always remains; cleaning corrects/minimises impact; elimination of every error is impossible.

**Quality criteria (11, PDF §5.6.1):** Validity (correct-but-invalid, e.g. 1900-01-01 receipt date) | Accuracy (needs external source, e.g. postcode DB) | Completeness (missing values — retrieve, leave, or statistically replace) | Consistency (same data, different systems — e.g. age at bank vs pension) | Uniformity (units/formats/calendars → common unit) | Irrelevant data (drop non-contributing fields/rows, e.g. boys' records when studying girls' winter-wear colours) | Duplicates (combine-source/human repeats; fuzzy-match key fields) | Type conversion (text→numeric for analysis) | Syntax errors (manual-entry variants; UI validation) | Standardise (consistent units; metric/imperial) | Missing values (NaN/NA/None/? — ignore, drop, or replace via mean/median/mode/ML prediction; understand *why* missing first — optional vs mutually-exclusive fields).

**Outliers:** univariate extreme on one variable; multivariate extreme on combination. Sources: entry errors, invalid missing-codes, incomplete tasks, wrong population, genuine extremes. **Multivariate outliers:** larger values more outlying; use formal tests over graphs; **Mahalanobis distance** = distance from centroid (variable-means intersection); tested by **chi-squared (χ²), conservative α, usually p < .001**.

**Three phases:**

```mermaid
flowchart TD
    S[Screening: detect 5 anomaly types - lacking, excessive, outliers-inconsistencies, strange patterns-distributions, unexpected results] --> D[Diagnostic: erroneous vs normal vs true-extreme vs undecided; impossible cases flagged; expectations QC reviewed]
    D --> T[Treatment: correct, delete, or keep unchanged - true extremes kept; impossible values never kept; re-screen for extraneous influences]
```

Screening tools: double-entry checks, frequency distributions, histograms/diagrams/scatter plots, cross-tabulations, statistical outlier methods. Remeasurement for erroneous inliers if feasible; otherwise estimate error counts from inlier multitude.

**Time-based cleaning (§5.6.2):** time-indexing slices/ranges to classify and catch bad data; grouping for similarity/dissimilarity; resampling ("resembling" in PDF) when multiply erroneous; visualise mean/SD/range/quantiles (e.g. average income across countries — rich-country outliers investigated, not auto-deleted; visualisations reveal skewing outliers).

---

# Cross-Topic Comparisons 📝

## C1. Bivariate vs Multivariate Analysis

| Aspect | Bivariate | Multivariate |
|---|---|---|
| Variables | Exactly 2 (X, Y) | 3+; multiple dependents at once |
| Question | Empirical X–Y relation? | Unique vs joint effects; pathways; structure? |
| Tools | Scatter, correlation, simple regression; crosstabs | Multiple regression, MANOVA, CCA, SEM; factor/cluster/MDS/correspondence |
| Third variable | Absent | Covariate / confounder / mediator / moderator |
| Example | Calories vs weight | Weather from season + pollution + humidity + precipitation |

## C2. Crosstab vs Pivot Table

| Aspect | Crosstab | Pivot table |
|---|---|---|
| Variables | 2 categoricals | 2+ categoricals in hierarchy |
| Output | Counts / summaries (+ heat map) | Excel-like aggregates of a metric (revenue, cost) |
| Library | Pandas | Pandas DataFrames |

## C3. Row vs Column vs Total Percentage

| Type | Denominator | Sums to 100 | Answers |
|---|---|---|---|
| Row % | Row total | Each row | Within-group profile? |
| Column % | Column total | Each column | Composition of outcome? |
| Total % | Grand total (6161) | Whole table | Share of entire sample? |

## C4. Two-Way vs Three-Way Contingency Table

| Aspect | Two-way | Three-way |
|---|---|---|
| Dimensions | I×J | I×J×K |
| Display | Single matrix | Set of partial (two-way) tables |
| Slicings | — | I (Y×Z per X), J (X×Z per Y), K (X×Y per Z) |
| Canonical example | NS-SEC × activity | Two 2×2 X×Y tables within Z1, Z2 |

## C5. Dependence vs Interdependence Techniques

| Aspect | Dependence (7) | Interdependence (4) |
|---|---|---|
| Dependent declared? | Yes — predict it | No — find structure |
| Members | Multiple regression, conjoint, discriminant, LPM, MANOVA, CCA, SEM | Factor/PCA, cluster, MDS, correspondence |
| ML analogue | Supervised prediction | Unsupervised structure |

## C6. Time-Series Components

| Component | Nature | Example |
|---|---|---|
| Trend | Long-term direction | Upward sales slope |
| Seasonal | Fixed-frequency calendar | December retail; summer water; Easter shift |
| Irregular/residual | Remainder after trend + seasonal removed | Summer snow; one-off shocks |
| Cycle | Non-fixed, >1 year, external | Business cycles |

## C7. Parametric vs Non-parametric Tests (Source: Provided PDF)

See [§6 §5](#6-multivariate-analysis--all-sections) table: interval/ratio, no outliers, uniform, equal variance, large N vs nominal/ordinal, outliers present, non-uniform, unequal variance, small N.

---

# Important Formula Sheet 🧮

| # | Formula | Symbols | Used in | Interpretation |
|---|---|---|---|---|
| 1 | $y = mx + b$ | m = slope, b = intercept | Regression line (Unit IV, Source: Provided PDF) | General trend; predict Y from X |
| 2 | Row % = (cell / row total)×100 | cell = count, row total = row marginal | Percentage tables (Source: Provided PDF structure) | Within-group profile |
| 3 | Column % = (cell / column total)×100 | column total = column marginal | Percentage tables | Outcome composition |
| 4 | Total % = (cell / 6161)×100 | 6161 = grand total | Percentage tables | Whole-sample share |
| 5 | $F = B_0 + B_1X_1 + \\dots + B_pX_p + \\varepsilon$ | F = latent combo, B = coefficients, ε = error | Discriminant analysis (Source: Provided PDF) | Max-separation linear combo |
| 6 | $Died_i = B_0 + B_1 age_i + \\varepsilon_i$; E[Y\|X] = P(Y\|X) | β₁ = probability change per year of age | LPM (Source: Provided PDF) | Binary-outcome probability model |
| 7 | ARIMA(p,d,q) | p = AR lags, d = differencing order, q = MA lags | TSA (Source: Provided PDF) | Fundamental univariate TSA model |
| 8 | $\\chi^2 = \\sum (O-E)^2/E$; E = (row×col)/N; df = (r−1)(c−1) | O = observed, E = expected | Chi-square independence (External Academic Expansion — NPTEL) | Large χ² ⇒ reject independence |
| 9 | DW = Σ(eₜ−eₜ₋₁)² / Σeₜ² | eₜ = OLS residual at t | Durbin–Watson (Source: Provided PDF procedure) | ≈2 ⇒ no first-order autocorrelation |
| 10 | Mahalanobis distance → χ² test, α p<.001 | distance from centroid | Multivariate outliers (Source: Provided PDF) | Flag multivariate extremes |

> External rows (8) are labelled; all others are Source: Provided PDF.

---

# Important Definitions (Master List) 📌

1. **Bivariate analysis:** analysis of two variables to determine their empirical relationship / concurrent relations (Source: Provided PDF).
2. **Percentage table:** frequency distribution of two categoricals in percentages for cross-group comparison (Source: Provided PDF).
3. **Contingency table:** row × column tally showing each variable's distribution conditional on the other's categories ("pigeonhole"; Source: Provided PDF).
4. **Crosstab:** count/summary between two categories (Pandas; Source: Provided PDF).
5. **Pivot table:** Excel-like DataFrame summary for 2+ categoricals in hierarchy (Source: Provided PDF).
6. **Scatter plot / regression line / outlier:** graphical X–Y relation; line of best fit ($y=mx+b$); point deviating significantly from pattern (Source: Provided PDF).
7. **Multivariate analysis:** analysis with multiple measurements / multiple dependents simultaneously (Source: Provided PDF).
8. **Covariate / confounder / mediator / moderator:** correlated control; spurious-link creator; causal pathway (X→Z→Y); interaction shaping X→Y per Z (Source: Provided PDF).
9. **Three-way table / partial tables:** I×J×K cross-classification displayed as sets of two-way tables (Source: Provided PDF).
10. **Time series / forecasting:** repeated measurements over time (order matters); statistical prediction of future behaviour from history (Source: Provided PDF).
11. **Weak stationarity:** constant finite mean + variance; time-free autocovariances (Source: Provided PDF; confirmed MIT OCW).
12. **Autocorrelation:** correlation of observations with own past; invalidates OLS SE/tests (Source: Provided PDF).
13. **ARIMA(p,d,q):** AR + differencing + MA univariate model (Source: Provided PDF).
14. **Longitudinal data:** same info, same subjects, multiple time points (Source: Provided PDF).
15. **Data cleaning:** identify + correct inaccurate records and unreliable/irrelevant parts (Source: Provided PDF).

---

# Workflow Diagrams (Master) 📝

**Bivariate → percentage → contingency → crosstab/pivot chain:**

```mermaid
flowchart TD
    A[Two variables X Y] --> B{Categorical x Categorical?}
    B -->|Yes| C[Contingency table: tally + marginals + N]
    C --> D[Percentage views: row, column, total]
    D --> E[Crosstab heat map / Pivot hierarchy + metric]
    E --> F[Test: Chi-square, else Fisher exact]
    B -->|No| G[Scatter + correlation + regression; PairGrid if many features]
    F --> H[Interpret conditionally and conclude]
    G --> H
```

**MVA + TSA + three-way chain:**

```mermaid
flowchart TD
    A[Question with 3+ variables or time] --> B{Time-ordered?}
    B -->|No| C[Map X-Y-Z roles; choose Dependence 7 or Interdependence 4; partial tables if categorical trio]
    B -->|Yes| D[Plot y vs time; check components; clean by time-indexing-grouping-resampling]
    D --> E[Stationarise; identify p,d,q; estimate; DW-diagnose; forecast]
    C --> F[Report statistic, df, p; reliability-validity]
    E --> F
```

---

# 15-Mark Examination Preparation 📝

## Q1. Multivariate Analysis 🔥🔥🔥🔥🔥

**Possible question:** As in [§6 §11](#6-multivariate-analysis--all-sections).
**Structure:** Introduction (triple definition) → 5 objectives → 5-relationship table (diagram + example + test each) → 7+4 technique tree → interpretation + parametric table → applications → conclusion.
**Diagram/table:** MVA tree; X–Y–Z role diagrams; parametric table.
**Formulae:** Discriminant + LPM.
**Keywords:** *unique vs joint effects, multicollinearity, hierarchical regression, indirect effect, interaction term, reliability and validity.*

## Q2. Time Series Analysis 🔥🔥🔥🔥🔥

**Possible question:** As in [§7 §9](#7-time-series-analysis-tsa--all-sections).
**Structure:** Introduction → graph + checks → components (trend/seasonal/cycle/irregular + examples) → simple methods → stationarity/autocorrelation/DW → ARIMA 5 steps + ACF/PACF/AIC/BIC + estimation → multivariate note → conclusion.
**Diagram/table:** TSA pipeline; univariate vs multivariate table.
**Formulae:** ARIMA(p,d,q); DW ratio.
**Keywords:** *mean reversion, structural breaks, weak stationarity, GLS/WLS, Box–Jenkins, Holt–Winters.*

## Q3. Three-Variable Contingency Tables 🔥🔥🔥🔥

**Possible question:** As in [§8 §7](#8-three-variable-contingency-tables--all-sections).
**Structure:** Intro + notation → partial-trio → 2×2×2 sketch → % reading → spurious/mediated/moderated link → conclusion.
**Keywords:** *I×J×K, partial tables, conditional association.*

## Q4. Bivariate Analysis 🔥🔥🔥

**Possible question:** As in [§1 §14](#1-bivariate-analysis--).
**Keywords:** *empirical relationship, X–Y, scatter/correlation/regression, PairGrid.*

## Q5. Contingency + Percentage Tables 🔥🔥🔥

**Possible questions:** As in [§2 §14](#2-percentage-tables-) and [§3 §14](#3-contingency-tables--plan).
**Must-include:** Fig. 4.4 anatomy; N=6161; 64% vs 23% row-% contrast; 9 design principles; chi-square vs Fisher rule (label external).
**Keywords:** *conditional upon, pigeonhole, marginals, reconstructability, base Ns.*

## Q6. Crosstab and Pivot Tables 🔥🔥🔥

**Possible question:** As in [§4 §14](#4-crosstab-and-pivot-tables--plan).
**Keywords:** *counts between categories, Excel-like hierarchy, heat map, third-variable aggregation.*

## Q7. Causality + Scatter/Outliers (likely short-essay or sub-part)

Causality: 3 musts + 7 fallacies + 4 social claims. Scatter: $y=mx+b$, four bullets per block, outlier handling step.

---

# Final Rapid Revision 🔥

## Must-Know Definitions

- Bivariate = 2 variables, empirical/concurrent relations. Percentage = 2 categoricals in %. Contingency = conditional pigeonhole tally. Crosstab = counts between categories; Pivot = Excel-like 2+ hierarchy. Scatter/regression/outlier trio. MVA = multiple measures/dependents at once. X–Y–Z five roles. I×J×K + partials. Time series = ordered repeated measurements; forecasting = history-based prediction. Weak stationarity (mean/variance/autocov time-free). ARIMA(p,d,q). Longitudinal = same subjects, multiple times. Cleaning = fix inaccurate + unreliable parts.

## Must-Know Classifications

- Bivariate combos: Num-Num, Cat-Cat, Num-Cat. % tables: row/column/total. Methods: scatter/correlation/regression. MVA: Dependence 7 (regression, conjoint, discriminant, LPM, MANOVA, CCA, SEM) vs Interdependence 4 (factor/PCA, cluster, MDS, correspondence). Five X–Y–Z relations + tests. TSA: trend/seasonal/irregular/cycle; simple methods 3; catalogue 8; ARIMA steps 5; estimation 3 (LS/ML/GMM); order tools (ACF/PACF, Box–Pierce/Ljung, AIC/BIC). Cleaning phases 3; quality criteria 11.

## Must-Know Formulas

$y=mx+b$; three % rules (÷ row / column / 6161); discriminant $F=B_0+\\Sigma B_iX_i+\\varepsilon$; LPM $Died_i=B_0+B_1age_i+\\varepsilon_i$; ARIMA(p,d,q); chi-square $(O-E)^2/E$ + df (external); DW ratio; Mahalanobis → χ² p<.001.

## Must-Know Processes

Bivariate 7-step; % construction + 9 craft rules; contingency 6-step; crosstab/pivot 6-step; scatter 6-step; MVA 7-step; TSA 10-node pipeline; partial-table 6-step; screening→diagnostic→treatment; DW 6 steps; Box–Jenkins 5 + stationarising 3.

## Must-Know Diagrams

Fig. 4.4 anatomy; MVA tree; TSA pipeline; partial-table slicings; all Mermaid flows above (redraw neatly in exam).

## Most Important Comparisons

Bivariate vs multivariate; crosstab vs pivot; row vs column vs total %; two-way vs three-way; dependence vs interdependence; TSA components; parametric vs non-parametric.

## Most Important 15-Mark Questions

1. MVA objectives + five relations + technique classification. 2. TSA components + stationarity/autocorrelation/ARIMA. 3. Three-way + partials + spurious/mediated/moderated. 4. Bivariate combos + three methods. 5. NS-SEC contingency + three % views + table craft. 6. Crosstab vs pivot. 7. Causality 3 + 7 fallacies.

## Last-Minute Revision Checklist

- [ ] Can I write all 15 master definitions from memory?
- [ ] Can I draw Fig. 4.4, MVA tree, TSA pipeline, partial-table sketch?
- [ ] Do I remember N=6161, 40.8% education, 64% Higher-professional row-%?
- [ ] Five X–Y–Z relations with one example + test each?
- [ ] Dependence 7 + interdependence 4 names?
- [ ] ARIMA(p,d,q) + 5 steps + ACF/PACF/AIC/BIC?
- [ ] DW steps + stationarity conditions + GLS/WLS fix?
- [ ] Nine table-craft rules + 3 cleaning phases + Mahalanobis χ²?
- [ ] Chi-square vs Fisher rule + t-test/ANOVA one-liners (label external if cited)?
- [ ] Seven fallacies + three causal musts?

> **External sources consulted (only for labelled gaps):**
> - NPTEL Business Statistics — https://onlinecourses.nptel.ac.in/noc20_mg23/preview
> - NPTEL Applied Statistics and Econometrics — https://onlinecourses.nptel.ac.in/noc24_ec03/preview
> - MIT OpenCourseWare 14.384 Time Series Analysis — https://ocw.mit.edu/courses/14-384-time-series-analysis-fall-2013/
> - MIT OCW Lecture Notes 1 (Stationarity/ARMA) — https://ocw.mit.edu/courses/14-384-time-series-analysis-fall-2013/4f2256b0a9c3157a2676806ed261eb8f_MIT14_384F13_lec1.pdf

*End of single study-material document. Everything — chat context, full PDF content, labelled academic expansions, diagrams, formulas, examples, exam frameworks, rapid revision — is contained in this ONE file.*
  █▀▀█ █▀▀█ █▀▀█ █▀▀▄ █▀▀▀ █▀▀█ █▀▀█ █▀▀█
  █  █ █  █ █▀▀▀ █  █ █    █  █ █  █ █▀▀▀
  ▀▀▀▀ █▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀

  Session   Statistical Analysis Units IV-V Study Material
  Continue  opencode -s ses_f7985184dffehIvp7ZhtKZxo93

