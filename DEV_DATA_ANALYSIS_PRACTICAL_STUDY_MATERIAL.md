# Data Analysis & Visualization — Practical Exam Study Material

> Source: Laboratory Record (Experiments 1–9). Terminology preserved from the lab record.
> Labels used: **From Lab Record** | **Additional Concept** | **Exam Tip**.
> Anything marked **Additional Concept** was NOT in the lab record — standard supporting knowledge.

---

## Course Overview

Practical course on **Data Analysis & Visualization in Python**: load data with Pandas/NumPy, clean it, analyze it (EDA, grouping, time series), visualize it (Matplotlib, Folium/Plotly maps), and present results.

## Practical Syllabus Overview

| # | Experiment | Core Skills |
|---|---|---|
| 1 | Install Data Analysis / Visualization tool | Pandas, Series, DataFrame, CSV, iloc/loc, Matplotlib |
| 2 | EDA on Email dataset | MBOX, DataFrame, datetime, sent/inbox, frequency plots |
| 3 | NumPy arrays, Pandas DataFrames, basic plots | arange, y=2x+5, bar, scatter |
| 4 | Data cleaning and filtering | NaN, isnull, fillna, dropna, replace, plots |
| 5 | Time series analysis | DateTime index, trend/seasonal/residual, decomposition plot |
| 6 | Data analysis on Maps | Folium, lat/lon, markers, popups, LayerControl |
| 7 | Cartographic visualization | Shapefiles/GeoJSON, choropleth, styling, export |
| 8 | EDA on Wine Quality dataset | describe, hist, scatter matrix |
| 9 | EDA case study (date–price) | Synthetic data, groupby mean, line plot, report |

## Important Libraries (all experiments)

| Library | Import | Purpose |
|---|---|---|
| Pandas | `import pandas as pd` | DataFrame, CSV, cleaning, groupby |
| NumPy | `import numpy as np` | Arrays, arange, random, math |
| Matplotlib | `import matplotlib.pyplot as plt` | hist, boxplot, scatter, line, bar |
| Seaborn | `import seaborn as sns` | Plot styling (Ex 5) |
| Folium | `import folium` | Interactive maps, markers, choropleth |
| Plotly | `import plotly.express as px` | Interactive maps/charts (Ex 7) |
| mailbox | `import mailbox` | Read gmail.mbox (Ex 2) |
| pytz | `import pytz` | Timezone conversion (Ex 2) |
| Faker | `from faker import Faker` | Synthetic data support (Ex 9) |
| radar | `import radar` | Random datetime generation (Ex 9) |

## Practical Exam Strategy

1. Read the question → map it to one of the 9 experiments.
2. Write **Aim → Algorithm → Program → Output → Result** (see Exam Answer Format at the end).
3. Always: import → load → inspect (`head/shape/info`) → clean → analyze → visualize → `plt.show()` → interpret.
4. Use exact column names (`df.columns` check first).
5. Keep `print()` Python-3 style (lab record Ex 4 uses `print df` — fix it).
6. Revise viva using 30-second explanations + Last-Minute Revision bullets.

## Quick Revision Checklist

- [ ] `read_csv / head / shape / info / describe` — Ex 1, 5, 8
- [ ] `iloc` (position, end-exclusive) vs `loc` (label, end-inclusive) — Ex 1
- [ ] `hist / boxplot / scatter / plot / bar` + `show` — Ex 1, 3, 4
- [ ] `mailbox.mbox / to_datetime / value_counts / groupby` — Ex 2
- [ ] `arange`, `y = 2*x + 5` line meaning — Ex 3
- [ ] `reindex / isnull / fillna / dropna / replace` — Ex 4
- [ ] `parse_dates / index_col / trend / seasonal / residual` — Ex 5
- [ ] `folium.Map / Marker / Popup / LayerControl` — Ex 6
- [ ] `folium.Choropleth` + GeoJSON/shapefile — Ex 7
- [ ] `data.hist() / scatter_matrix()` — Ex 8
- [ ] `to_datetime / groupby.mean / plt.plot` date–price — Ex 9

# Experiment 1 — Install Data Analysis / Visualization Tool in Python

## 1. Aim

Install data analysis/visualization tool in Python, create DataFrames via `pd.Series`, CSV, `iloc`/`loc` indexing, and plot DataFrame with matplotlib.

## 2. What You Must Know Before This Experiment

- Python installed (**Additional Concept**)
- `pip` package installer
- `IND_data.csv` with columns `Time period`, `Observation Value`
- Basic Python lists/dicts (**Additional Concept**)

## 3. Core Concepts

### Pandas Series

**Definition:** 1-D labeled array.

**Purpose:** Building block for DataFrame.

**Syntax:**

```python
pd.Series([1, 2])
```

**Example:**

```python
s1 = pd.Series([1, 2])
s2 = pd.Series(["Ashish", "Sid"])
```

**Exam Point:** Series + Series list → DataFrame rows.

### Pandas DataFrame

**Definition:** 2-D table with index and columns.

**Purpose:** Store/manipulate tabular data.

**Syntax:**

```python
pd.DataFrame(data, index=[...], columns=[...])
```

**Example:**

```python
pd.DataFrame({"c1": [1, "Ashish"], "c2": [2, "Sid"]})
```

**Exam Point:** Can be built from Series list, list-of-lists, dict, CSV.

### read_csv

**Definition:** Loads a CSV file into a DataFrame.

**Purpose:** Load external dataset.

**Syntax:**

```python
pd.read_csv("IND_data.csv")
```

**Example:**

```python
df = pd.read_csv("IND_data.csv")
```

**Exam Point:** Returns DataFrame; check with `head()`, `shape`.

### iloc indexing

**Definition:** Integer-position based indexing.

**Purpose:** Select by row/column number.

**Syntax:**

```python
df.iloc[rows, cols]
```

**Example:**

```python
df.iloc[0:5, :]
```

**Exam Point:** End-exclusive: `0:5` gives rows 0–4.

### loc indexing

**Definition:** Label-based indexing.

**Purpose:** Select by index label / column name.

**Syntax:**

```python
df.loc[rows, cols]
```

**Example:**

```python
df.loc[:5, "Time period"]
```

**Exam Point:** End-inclusive for labels.

### Matplotlib plotting

**Definition:** Plotting library used via `pyplot`.

**Purpose:** Histogram, boxplot, scatter.

**Syntax:**

```python
import matplotlib.pyplot as plt
```

**Example:**

```python
df['Observation Value'].hist(bins=10)
```

**Exam Point:** Always call `plt.show()` to display.

### iloc vs loc — Comparison

| Feature | `iloc` | `loc` |
|---|---|---|
| Based on | Integer position | Label / column name |
| Example | `df.iloc[0:5, :]` | `df.loc[0:5, :]` |
| Slicing | End-exclusive | End-inclusive |
| Column select | `df.iloc[:, :]` / `df.iloc[5:, :5]` | `df.loc[5:, :]` / `df.loc[:5, "Time period"]` |
| Use when | You know row numbers | You know labels/names |

> [!tip]
> `iloc` = **i**nteger, `loc` = **l**abel.

## 4. Important Definitions

| Term | Definition | Why Important |
|---|---|---|
| Pandas | Data analysis library | Provides Series/DataFrame |
| Series | 1-D labeled array | Builds DataFrame |
| DataFrame | 2-D table with index + columns | Main data structure |
| index | Row labels (`r1`, `r2`) | Row identification |
| columns | Column labels (`c1`, `c2`) | Column access |
| `head()` | First 5 rows | Quick data check |
| `shape` | (rows, columns) tuple | Dataset size |
| Histogram | Frequency distribution plot | Shows outliers/spread |
| Boxplot | Quartile + outlier plot | Compare groups by `Time period` |
| Scatter | x–y point plot | Shows relationship |

## 5. Complete Workflow

```mermaid
flowchart TD
    A[Install Pandas] --> B[Create DataFrame via Series/dict/list]
    B --> C[Load CSV via read_csv]
    C --> D[Inspect head/shape]
    D --> E[iloc indexing]
    E --> F[loc indexing]
    F --> G[Install matplotlib]
    G --> H[Plot hist/boxplot/scatter]
    H --> I[Show result]
```

## 6. Algorithm

1. Install Pandas in Python.
2. Create a dataframe in pandas using `pd.Series` method.
3. Convert the data in CSV file into pandas dataframe.
4. Index dataframes using `pandas.DataFrame.iloc` method.
5. Index using labels using `pandas.DataFrame.loc` method.
6. Install matplotlib in python.
7. Plot the dataframe using pandas.

## 7. Detailed Procedure

| Step | What to do | Why required | Function | Expected effect |
|---|---|---|---|---|
| 1 | `pip install pandas` | Get Pandas | `pip` | Pandas available |
| 2 | Create `s1`, `s2`, `df` | Learn constructors | `pd.Series`, `pd.DataFrame` | 3 forms of DataFrame |
| 3 | `read_csv("IND_data.csv")` | Load real data | `pd.read_csv` | `df` loaded |
| 4 | `head()`, `shape` | Verify load | `df.head()`, `df.shape` | See rows/size |
| 5 | `iloc` slices | Position select | `df.iloc` | Subsets by number |
| 6 | `loc` slices | Label select | `df.loc` | Subsets by label |
| 7 | `pip install matplotlib` | Get plotting | `pip` | matplotlib available |
| 8 | hist/boxplot/scatter | Visualize | `hist`, `boxplot`, `scatter`, `show` | 3 plots displayed |

## 8. Important Python Libraries

| Library | Import | Purpose |
|---|---|---|
| Pandas | `import pandas as pd` | Series, DataFrame, read_csv, iloc/loc |
| Matplotlib | `import matplotlib.pyplot as plt` | hist, boxplot, scatter, labels, show |

## 9. Important Functions

| Function | Syntax | Purpose | Example |
|---|---|---|---|
| `pd.Series` | `pd.Series([1, 2])` | 1-D array | `s1 = pd.Series([1, 2])` |
| `pd.DataFrame` | `pd.DataFrame(data, index=, columns=)` | 2-D table | `pd.DataFrame([s1, s2])` |
| `pd.read_csv` | `pd.read_csv("f.csv")` | CSV → DataFrame | `pd.read_csv("IND_data.csv")` |
| `df.head` | `df.head()` | First rows | `df.head()` |
| `df.shape` | `df.shape` | Size tuple | `df.shape` |
| `df.iloc` | `df.iloc[r, c]` | Position index | `df.iloc[0:5, :]` |
| `df.loc` | `df.loc[r, c]` | Label index | `df.loc[:5, "Time period"]` |
| `Series.hist` | `df[col].hist(bins=10)` | Histogram | `df['Observation Value'].hist(bins=10)` |
| `df.boxplot` | `df.boxplot(column=, by=)` | Boxplot by group | `df.boxplot(column='Observation Value', by='Time period')` |
| `plt.scatter` | `plt.scatter(x, y, ...)` | Scatter points | `plt.scatter(x, y, color="m", marker="*", s=30)` |
| `plt.xlabel/ylabel` | `plt.xlabel('...')` | Axis labels | `plt.xlabel('Observation Value')` |
| `plt.show` | `plt.show()` | Display plot | `plt.show()` |

## 10. Program

```python
# pip install pandas
import pandas as pd

# Creating a DataFrame in Pandas
s1 = pd.Series([1, 2])
s2 = pd.Series(["Ashish", "Sid"])
df = pd.DataFrame([s1, s2])

# Taking index and column values
dframe = pd.DataFrame([[1, 2], ["Ashish", "Sid"]],
                      index=["r1", "r2"],
                      columns=["c1", "c2"])

# Dict-like container
df_dict = pd.DataFrame({"c1": [1, "Ashish"], "c2": [2, "Sid"]})

# Importing data with Pandas
df = pd.read_csv("IND_data.csv")
print(df.head())
print(df.shape)

# Indexing DataFrames with Pandas
print(df.iloc[0:5, :])
print(df.iloc[:, :])
print(df.iloc[5:, :5])

# Indexing using labels
print(df.loc[0:5, :])
print(df.loc[5:, :])
print(df.loc[:5, "Time period"])
```

```python
# pip install matplotlib
import matplotlib.pyplot as plt

# Plot a histogram
df['Observation Value'].hist(bins=10)
plt.show()

# Box plot grouped by Time period
df.boxplot(column='Observation Value', by='Time period')
plt.show()

# Scatter plot
x = df["Observation Value"]
y = df["Time period"]
plt.scatter(x, y, label="stars", color="m", marker="*", s=30)
plt.xlabel('Observation Value')
plt.ylabel('Time period')
plt.legend()
plt.show()
```

## 11. Code Explanation — Line by Line

- `pd.Series([1, 2])` — creates numeric Series.
- `pd.Series(["Ashish", "Sid"])` — creates string Series.
- `pd.DataFrame([s1, s2])` — stacks Series as rows.
- `pd.DataFrame(..., index, columns)` — list form with custom labels.
- `pd.DataFrame({...})` — dict form, keys become columns.
- `pd.read_csv(...)` — loads `IND_data.csv`.
- `df.head()` — shows first 5 rows.
- `df.shape` — shows (rows, cols).
- `df.iloc[0:5, :]` — first 5 rows, all columns by position.
- `df.iloc[:, :]` — full frame.
- `df.iloc[5:, :5]` — from row 5 onward, first 5 columns.
- `df.loc[0:5, :]` — label slice rows 0–5 inclusive.
- `df.loc[5:, :]` — label slice from 5 onward.
- `df.loc[:5, "Time period"]` — one column by name.
- `hist(bins=10)` — 10-bin frequency of Observation Value.
- `boxplot(column, by)` — distribution grouped by Time period.
- `plt.scatter(x, y, ...)` — magenta `*` stars of size 30.
- `xlabel / ylabel / show` — label axes, render plot.

## 12. Expected Output

- Console: `head()` table of `IND_data.csv`, `shape` tuple, iloc/loc subsets.
- Histogram of Observation Value showing presence of outliers/extreme values.
- Boxplot of Observation Value grouped by Time period (median/quartiles per period).
- Star-marker scatter: x = Observation Value, y = Time period, magenta stars.

## 13. Result

Thus the program to install the data analysis and visualization tool using Python has been executed successfully.

## 14. Viva Questions

**Basic Viva Questions**

Q1. What is Pandas?
Answer: Python data analysis library providing Series and DataFrame.

Q2. What is a Series?
Answer: 1-D labeled array created by `pd.Series`.

Q3. What is a DataFrame?
Answer: 2-D table with index and columns.

Q4. How do you install Pandas?
Answer: `pip install pandas`.

Q5. How do you read a CSV file?
Answer: `pd.read_csv("file.csv")`.

Q6. What does `head()` do?
Answer: Shows the first 5 rows by default.

Q7. What does `shape` return?
Answer: A (rows, columns) tuple.

Q8. What is Matplotlib?
Answer: Python plotting library; `pyplot` is its interface.

Q9. What does `plt.show()` do?
Answer: Renders/displays the figure.

Q10. What is a histogram?
Answer: A frequency distribution plot of a numeric column.

**Intermediate Viva Questions**

Q1. Name 3 ways to create a DataFrame used here.
Answer: Series list, list-of-lists with index/columns, dict.

Q2. What is `index`?
Answer: Row labels, e.g. `r1`, `r2`.

Q3. What is `columns`?
Answer: Column labels, e.g. `c1`, `c2`.

Q4. `iloc` vs `loc`?
Answer: Position-based vs label-based indexing.

Q5. What does `df.iloc[0:5, :]` mean?
Answer: Rows 0–4, all columns.

Q6. What does `df.loc[:5, "Time period"]` mean?
Answer: Rows up to label 5, the `Time period` column.

Q7. What does `hist(bins=10)` mean?
Answer: Divides data into 10 intervals.

Q8. What does `boxplot(column, by)` mean?
Answer: Box of column grouped by the second variable.

Q9. What do scatter parameters `label, color, marker, s` do?
Answer: Legend label, colour, symbol, size.

Q10. Why use `xlabel/ylabel`?
Answer: Axis readability for the examiner.

**Advanced Viva Questions**

Q1. Why is iloc end-exclusive but loc end-inclusive?
Answer: Positional Python slicing vs label-inclusive semantics.

Q2. How do you detect outliers here?
Answer: Histogram tails plus boxplot points beyond whiskers.

Q3. Dict vs list DataFrame construction?
Answer: Dict keys become columns; list rows need explicit index/columns.

Q4. What if the CSV is missing?
Answer: `FileNotFoundError`; check path/working directory.

Q5. How to scale to a large CSV? (**Additional Concept**)
Answer: Use `chunksize`, `usecols`, explicit dtypes.

**Code-Based Viva Questions**

Q1. Write Series → DataFrame code.
Answer: `pd.DataFrame([pd.Series([1, 2]), pd.Series(["a", "b"])])`.

Q2. Read CSV and show size.
Answer: `df = pd.read_csv("IND_data.csv"); df.shape`.

Q3. Write the grouped boxplot code.
Answer: `df.boxplot(column='Observation Value', by='Time period')`.

Q4. Write the star scatter code.
Answer: `plt.scatter(x, y, color="m", marker="*", s=30)`.

**Output-Based Viva Questions**

Q1. What does the histogram show?
Answer: Spread and outliers of Observation Value.

Q2. What does the boxplot show?
Answer: Per-Time-period median, IQR and outliers.

Q3. What does the scatter show?
Answer: Observation Value vs Time period as magenta stars.

## 15. Most Important Viva Questions

- Must Know: Pandas/Series/DataFrame, read_csv, iloc vs loc, hist/boxplot/scatter code.
- Important: head/shape, bins, xlabel/ylabel/show, index/columns.
- Extra: Reading outliers from plots, FileNotFound handling (**Additional Concept**).

## 16. Common Errors and Troubleshooting

| Error/Problem | Possible Cause | Solution |
|---|---|---|
| `ModuleNotFoundError: pandas` | Not installed | `pip install pandas` |
| `FileNotFoundError` | Wrong CSV path/name | Keep `IND_data.csv` in working dir |
| `KeyError: 'Observation Value'` | Column name mismatch | Check `df.columns`, exact case/spaces |
| `TypeError` in plot | Non-numeric column | Ensure numeric dtype |
| Blank plot | Forgot `plt.show()` | Add `plt.show()` |

## 17. Common Mistakes in Practical Exam

- Forgetting `import pandas as pd` / `import matplotlib.pyplot as plt`.
- Confusing `iloc` and `loc`.
- Wrong column string case (`observation value`).
- Missing `plt.show()`.
- CSV not in same folder.
- Using `shape()` as a function instead of property `shape`.

## 18. Practical Exam Questions

1. Write the algorithm for installing the analysis tool and plotting a DataFrame.
Answer: Install Pandas → Series DataFrame → CSV load → iloc → loc → matplotlib → plot.
2. Write a program to create a DataFrame from two Series.
Answer: `pd.DataFrame([s1, s2])`.
3. Explain the workflow of CSV → plot.
Answer: `read_csv` → `head/shape` → index → `hist/boxplot/scatter` → `show`.
4. What is the purpose of `bins=10`?
Answer: Splits the histogram into 10 intervals.
5. Differentiate between `iloc` and `loc`.
Answer: Integer-position (exclusive) vs label-based (inclusive).
6. Explain the output of the boxplot.
Answer: Median/IQR/outliers of Observation Value per Time period.
7. How would you handle a missing CSV file?
Answer: Verify path, filename, working directory.
8. What happens if `plt.show()` is omitted?
Answer: Plot may not display in some environments.

## 19. 30-Second Explanation

This experiment installs Pandas, builds DataFrames from Series, lists and dicts, loads CSV, inspects with head and shape, slices with iloc and loc, installs matplotlib, and plots a histogram, grouped boxplot and star scatter.

## 20. One-Minute Explanation

I installed Pandas and created DataFrames three ways: Series list, list with index and columns, and dict. I loaded `IND_data.csv` with `read_csv`, checked `head` and `shape`, practiced integer slicing with `iloc` and label slicing with `loc`. Then I installed matplotlib and visualized `Observation Value`: histogram for distribution and outliers, boxplot grouped by `Time period`, and magenta-star scatter of value vs period with labels.

## 21. Last-Minute Revision

- `pd.Series`, `pd.DataFrame`, `read_csv`, `head`, `shape`.
- `iloc` = position exclusive, `loc` = label inclusive.
- `hist(bins=10)`, `boxplot(column, by)`, `scatter(marker="*", color="m", s=30)`.
- Always `plt.show()`; use exact column names.

# Experiment 2 — Exploratory Data Analysis (EDA) on Email Dataset

## 1. Aim

To perform exploratory data analysis (EDA) on datasets like email dataset: export all emails as a dataset, import them inside a pandas DataFrame, visualize them and get different insights from the data.

## 2. What You Must Know Before This Experiment

- Python, Google Colab + Drive (**Additional Concept**)
- `gmail.mbox` at `gdrive/My Drive/Colab Notebooks/gmail.mbox`
- Libraries: numpy, pandas, matplotlib, mailbox, pytz
- Regex basics (**Additional Concept**)

## 3. Core Concepts

### mailbox.mbox()

**Definition:** Reads an mbox mailbox file into message objects.

**Purpose:** Export all emails with headers.

**Syntax:**

```python
mailbox.mbox("path/gmail.mbox")
```

**Example:**

```python
mbox = mailbox.mbox("gdrive/My Drive/Colab Notebooks/gmail.mbox")
```

**Exam Point:** Loop `for key in mbox.keys(): message = mbox[key]`.

### Email → CSV export

**Definition:** Write `subject, from, date, to, label, thread` per message.

**Purpose:** Convert mbox to tabular form.

**Syntax:**

```python
writer.writerow([message['subject'], message['from'], message['date'],
                 message['to'], message['X-Gmail-Labels'], message['X-GM-THRID']])
```

**Example:** Headers `message['X-Gmail-Labels']`, `message['X-GM-THRID']`.

**Exam Point:** mbox headers are accessed like a dict.

### pd.to_datetime()

**Definition:** Parses strings to datetime; `errors='coerce'` → NaT on failure, `utc=True` → UTC.

**Purpose:** Standardize the `date` column.

**Syntax:**

```python
pd.to_datetime(col, errors='coerce', utc=True)
```

**Example:**

```python
dfs['date'] = dfs['date'].apply(lambda x: pd.to_datetime(x, errors='coerce', utc=True))
```

**Exam Point:** Drop NaT rows after parsing; then save `gmail.csv`.

### value_counts()

**Definition:** Counts occurrences of unique values.

**Purpose:** Sent vs inbox frequency analysis.

**Syntax:**

```python
df['label'].value_counts()
```

**Example:**

```python
print(dfs['label'].value_counts())
```

**Exam Point:** Quick insight into class balance.

### groupby()

**Definition:** Split-apply-combine by a key.

**Purpose:** Per-dayofweek / per-year aggregates for bar and hourly curves.

**Syntax:**

```python
df.groupby("dayofweek").size()
```

**Example:**

```python
sent.groupby('dayofweek').size() / len(sent)
```

**Exam Point:** Used with aggregation + plot.

### Time features (dayofweek, hour, timeofday, year)

**Definition:** Derived columns: `timeofday = hour + minute/60 + second/3600`, `year = year + dayofyear/365.25`.

**Purpose:** Enable temporal EDA (scatter year vs time, weekday bars).

**Syntax:**

```python
dfs['timeofday'] = dfs['date'].apply(lambda x: x.hour + x.minute/60 + x.second/3600)
```

**Example:** `refactor_timezone` converts to US/Eastern via pytz; `dayofweek` categorical Mon–Sun.

**Exam Point:** Set `index = date`, `del date`; print index min/max.

### TriplePlot (source-specific class)

**Definition:** GridSpec-based joint scatter plus marginal histograms.

**Purpose:** Year-vs-timeofday scatter with per-day and per-hour marginals.

**Syntax:** `TriplePlot(...)` (custom class in source).

**Example:** `plot_todo_vs_year`, `plot_number_perday_per_year`, `plot_number_perdhour_per_year` (with gaussian smoothing option).

**Exam Point:** Shows email volume over day and year.

> [!warning]
> `weekday_name` is old Pandas API; modern equivalent is `day_name()` (**Additional Concept**).

## 4. Important Definitions

| Term | Definition | Why Important |
|---|---|---|
| EDA | Exploratory Data Analysis | Find patterns/insights |
| mbox | Mailbox file format | Stores all emails |
| X-Gmail-Labels | Gmail label header | inbox/sent source |
| X-GM-THRID | Gmail thread ID | Groups a conversation |
| NaT | Not-a-Time | Marks bad dates to drop |
| UTC / Eastern | Timezones | Normalize times via pytz |
| dayofweek | Mon–Sun categorical | Weekly pattern |
| timeofday | hour + min/60 + sec/3600 | Scatter y-axis |
| value_counts | Frequency table | Sent vs inbox |
| groupby | Group + aggregate | Daywise plots |

## 5. Complete Workflow

```mermaid
flowchart TD
    A[Import libs + mount Drive] --> B[Open gmail.mbox]
    B --> C[Export subject/from/date/to/label/thread to mailbox.csv]
    C --> D[read_csv + to_datetime + drop NaT + save gmail.csv]
    D --> E[info/head/columns + extract email ID + sent/inbox label]
    E --> F[Timezone to Eastern + time features + set index]
    F --> G[Visualize: scatter, hists, TriplePlot, dayofweek bars]
    G --> H[Insights]
```

## 6. Algorithm

1. Import the required libraries.
2. Create email dataset in python.
3. Export all your email datasets.
4. Visualize the email dataset.

## 7. Detailed Procedure

| Step | What to do | Why required | Function | Expected effect |
|---|---|---|---|---|
| 1 | Import numpy/pandas/matplotlib, `!pip install mailbox`, mount drive | Setup | `mailbox`, `drive.mount` | Access mbox |
| 2 | `mbox = mailbox.mbox(...)`, loop keys, csv writer | Export | `mbox[key]`, headers | `mailbox.csv` |
| 3 | `read_csv`, `to_datetime`, drop NaT, `to_csv gmail.csv` | Clean | `pd.read_csv/to_datetime/to_csv` | Clean dated DataFrame |
| 4 | `info/head/columns`, regex `<(.+?)>`, label sent/inbox, drop `to` | Enrich | `extract_email_ID`, compare `from == myemail` | Labeled DataFrame |
| 5 | pytz to US/Eastern, dayofweek/hour/timeofday/year, index = date | Features | timezone convert, `weekday_name` | Temporal index |
| 6 | scatter/hist/TriplePlot/groupby bar | Visualize | `value_counts`, `groupby`, plots | Insights |

## 8. Important Python Libraries

| Library | Import | Purpose |
|---|---|---|
| NumPy | `import numpy as np` | Arrays, histogram weights, smoothing support |
| Pandas | `import pandas as pd` | read_csv, to_datetime, groupby, value_counts |
| Matplotlib | `import matplotlib.pyplot as plt` | Scatter, hist, bar, TriplePlot |
| mailbox | `import mailbox` | `mbox()` opens Gmail export |
| pytz | `import pytz` | US/Eastern timezone conversion |
| re / csv | `import re, csv` | Regex email ID, CSV write (**Additional Concept**) |

## 9. Important Functions

| Function | Syntax | Purpose | Example |
|---|---|---|---|
| `mailbox.mbox` | `mailbox.mbox(path)` | Open mbox | `mbox = mailbox.mbox(".../gmail.mbox")` |
| `mbox.keys` | `mbox.keys()` | Message keys | `for key in mbox.keys():` |
| `pd.read_csv` | `pd.read_csv('mailbox.csv', names=[...])` | Load export | `dfs = pd.read_csv(...)` |
| `pd.to_datetime` | `pd.to_datetime(x, errors='coerce', utc=True)` | Parse dates | `dfs['date'].apply(...)` |
| drop NaT | `dfs = dfs[dfs['date'].notna()]` | Remove bad dates | Keeps valid dates |
| `to_csv` | `df.to_csv('gmail.csv')` | Save clean file | `dfs.to_csv('gmail.csv')` |
| `df.info/head/columns` | `dfs.info()` | Inspect | `dfs.info()` |
| regex extract | `re.findall(r'<(.+?)>', s)` | Email ID | `extract_email_ID('A <a@x>')` → `a@x` |
| `value_counts` | `df['label'].value_counts()` | Frequencies | sent vs inbox counts |
| `groupby` | `df.groupby('dayofweek')` | Aggregate | Daywise bar chart |

## 10. Program

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
# !pip install mailbox
from google.colab import drive
drive.mount('/content/gdrive')

import mailbox
mboxfile = "gdrive/My Drive/Colab Notebooks/gmail.mbox"
mbox = mailbox.mbox(mboxfile)
for key in mbox[0].keys():
    print(key)

import csv
with open('mailbox.csv', 'w') as outputfile:
    writer = csv.writer(outputfile)
    writer.writerow(['subject', 'from', 'date', 'to', 'label', 'thread'])
    for message in mbox:
        writer.writerow([message['subject'], message['from'], message['date'],
                         message['to'], message['X-Gmail-Labels'],
                         message['X-GM-THRID']])

dfs = pd.read_csv('mailbox.csv',
                  names=['subject', 'from', 'date', 'to', 'label', 'thread'])
dfs['date'] = dfs['date'].apply(lambda x: pd.to_datetime(x, errors='coerce', utc=True))
dfs = dfs[dfs['date'].notna()]
dfs.to_csv('gmail.csv')
dfs.info()
dfs.head(10)
```

```python
import re

def extract_email_ID(string):
    email = re.findall(r'<(.+?)>', string)
    if not email:
        email = list(filter(lambda y: '@' in y, string.split()))
    return email[0] if email else np.nan

dfs['from'] = dfs['from'].apply(lambda x: extract_email_ID(x))
myemail = 'itsmeskm99@gmail.com'
dfs['label'] = dfs['from'].apply(lambda x: 'sent' if x == myemail else 'inbox')
dfs.drop(columns='to', inplace=True)

import datetime
import pytz

def refactor_timezone(x):
    est = pytz.timezone('US/Eastern')
    return x.astimezone(est)

dfs['date'] = dfs['date'].apply(lambda x: refactor_timezone(x))
dfs['dayofweek'] = dfs['date'].apply(lambda x: x.weekday_name)
dfs['dayofweek'] = pd.Categorical(dfs['dayofweek'],
    categories=['Monday', 'Tuesday', 'Wednesday', 'Thursday',
                'Friday', 'Saturday', 'Sunday'], ordered=True)
dfs['timeofday'] = dfs['date'].apply(lambda x: x.hour + x.minute/60 + x.second/3600)
dfs['hour'] = dfs['date'].apply(lambda x: x.hour)
dfs['year_int'] = dfs['date'].apply(lambda x: x.year)
dfs['year'] = dfs['date'].apply(lambda x: x.year + x.dayofyear/365.25)
dfs.index = dfs['date']
del dfs['date']
print(dfs['label'].value_counts())
```

```python
# Visualization (source function names)
sent = dfs[dfs['label'] == 'sent']
received = dfs[dfs['label'] == 'inbox']
fig, ax = plt.subplots(nrows=1, ncols=2, figsize=(15, 4))
plot_todo_vs_year(sent, ax[0], title='Sent')        # scatter year vs timeofday
plot_todo_vs_year(received, ax[1], title='Received')

sdw = sent.groupby('dayofweek').size() / len(sent)
rdw = received.groupby('dayofweek').size() / len(received)
df_tmp = pd.DataFrame(data={'Outgoing Email': sdw, 'Incoming Email': rdw})
df_tmp.plot(kind='bar', rot=45, figsize=(8, 5), alpha=0.5)
plt.xlabel('')
plt.ylabel('Fraction of weekly emails')
plt.grid(ls=':', color='k', alpha=0.5)
```

## 11. Code Explanation — Line by Line

- Mount Drive: access `gmail.mbox`.
- `mailbox.mbox()`: loads mailbox; `keys()` iterates messages.
- `message['subject'/'from'/'date'/'to'/'X-Gmail-Labels'/'X-GM-THRID']`: header fields written to CSV.
- `read_csv(names=[...])`: reloads export with headers.
- `to_datetime(errors='coerce', utc=True)`: parses dates, bad → NaT, UTC normalized.
- Drop NaT: keeps only valid dates; saves `gmail.csv`.
- `info/head/columns`: structure check.
- Regex `r'<(.+?)>'`: extracts `a@b` from `Name <a@b>`.
- `myemail` compare: `sent` if from equals own address else `inbox`; drop `to`.
- `tz_convert(US/Eastern)`: normalizes timezone; derives dayofweek/hour/timeofday/year.
- `index = date; del date`: time index; min/max gives range.
- `value_counts()`: sent/inbox counts.
- Plots: year-vs-time scatter, per-day/hour histograms, TriplePlot marginals, groupby weekday bars.

## 12. Expected Output

- `mailbox.csv` → `gmail.csv` table: subject/from/date/label/thread rows (lab record shows inbox sample rows).
- `info`: non-null counts; `value_counts`: inbox vs sent split.
- Scatter of year vs timeofday; Sent vs Received subplots.
- Histograms per-day-per-year and per-hour-per-year (optional gaussian smoothing).
- Dayofweek bar chart: Outgoing vs Incoming fraction per weekday + hourly curves.

## 13. Result

Thus the program to perform exploratory data analysis (EDA) on datasets like email dataset, exporting all emails as a dataset, importing them inside a pandas DataFrame, visualizing them and getting different insights from the data was executed and implemented successfully.

## 14. Viva Questions

**Basic Viva Questions**

Q1. What is EDA?
Answer: Explore, clean and visualize data to get insights.

Q2. What is mbox?
Answer: A file format storing multiple emails.

Q3. What is `mailbox.mbox()`?
Answer: Opens an mbox file for iteration.

Q4. Which fields are exported?
Answer: subject, from, date, to, label, thread.

Q5. What is `X-Gmail-Labels`?
Answer: Gmail label header (inbox/sent).

Q6. What is `X-GM-THRID`?
Answer: Gmail thread ID grouping a conversation.

Q7. Why convert to CSV?
Answer: Tabular form usable by Pandas.

Q8. What is `gmail.csv`?
Answer: The cleaned dated DataFrame saved to disk.

Q9. What is NaT?
Answer: Missing datetime marker.

Q10. What is `value_counts()`?
Answer: Counts occurrences of unique values.

**Intermediate Viva Questions**

Q1. Why `to_datetime(errors='coerce', utc=True)`?
Answer: Forces bad dates to NaT and unifies timezone to UTC.

Q2. Why drop NaT rows?
Answer: Avoids plot and group errors.

Q3. How is the email ID extracted?
Answer: Regex `r'<(.+?)>'` on the From field.

Q4. How are sent vs inbox labeled?
Answer: `from == myemail` → sent, else inbox.

Q5. Why drop the `to` column?
Answer: Redundant after labeling (source step).

Q6. Why convert to US/Eastern?
Answer: Normalize to local timezone via pytz.

Q7. What is `timeofday`?
Answer: `hour + minute/60 + second/3600`.

Q8. What is fractional `year`?
Answer: `year + dayofyear/365.25` for scatter positioning.

Q9. Why set `index = date`?
Answer: Enables time-series indexing and plotting.

Q10. What is `groupby`?
Answer: Groups rows by key, then aggregates or plots.

**Advanced Viva Questions**

Q1. What is the purpose of TriplePlot?
Answer: Joint scatter plus marginal distributions via GridSpec.

Q2. What is gaussian smoothing in the hourly histogram?
Answer: Smooths noisy hourly counts (**Additional Concept**: KDE/smoothing).

Q3. Why categorical Mon–Sun ordering?
Answer: Preserves weekday order in bar plots.

Q4. What is thread analysis used for?
Answer: Conversation volume and frequency.

Q5. How to scale to a large mbox? (**Additional Concept**)
Answer: Parse incrementally in chunks.

**Code-Based Viva Questions**

Q1. How do you open an mbox file?
Answer: `mailbox.mbox(".../gmail.mbox")`.

Q2. How do you parse dates safely?
Answer: `dfs['date'].apply(pd.to_datetime, errors='coerce', utc=True)` — equivalently via lambda.

Q3. How do you label mail?
Answer: `lambda x: 'sent' if x == myemail else 'inbox'`.

Q4. How do you get daywise counts?
Answer: `df.groupby('dayofweek')['label'].value_counts()`.

**Output-Based Viva Questions**

Q1. What does the output table show?
Answer: subject/from/date/label/thread inbox rows.

Q2. What does the scatter show?
Answer: Year vs timeofday email activity cloud.

Q3. What does the dayofweek bar show?
Answer: Outgoing vs Incoming fraction per weekday.

## 15. Most Important Viva Questions

- Must Know: mbox → CSV fields, to_datetime + drop NaT, sent/inbox logic, value_counts, groupby.
- Important: Time features (hour/timeofday/year), timezone, TriplePlot idea, histograms.
- Extra: Gaussian smoothing, thread ID use.

## 16. Common Errors and Troubleshooting

| Error/Problem | Possible Cause | Solution |
|---|---|---|
| `FileNotFoundError: gmail.mbox` | Wrong Drive path / not mounted | Mount drive, verify path |
| `ParserError` in read_csv | Commas inside subject | Use proper quoting, encoding `utf-8` |
| `TypeError: tz-naive` | Mixing naive/aware datetimes | Use `utc=True` then `tz_convert` |
| `KeyError: X-Gmail-Labels` | Header missing | Handle None / use `.get()` (**Additional Concept**) |
| Empty plots | All NaT dropped / wrong column | Check `info()`, date parsing |

## 17. Common Mistakes in Practical Exam

- Forgetting Drive mount.
- Wrong mbox path case/spaces.
- Skipping `errors='coerce'` → crash on bad dates.
- Forgetting to drop NaT.
- Regex without `str()` conversion on NaN.
- Confusing label header with derived sent/inbox.

## 18. Practical Exam Questions

1. How do you export mbox to CSV?
Answer: Loop `mbox.keys()`, writerow the 6 headers.
2. How do you load and parse dates?
Answer: `read_csv` then `to_datetime(coerce, utc)`.
3. How do you extract sender ID?
Answer: Regex `<(.+?)>`.
4. How do you mark sent vs inbox?
Answer: Compare with `itsmeskm99@gmail.com`.
5. How do you build timeofday?
Answer: `hour + minute/60 + second/3600`.
6. How do you get sent/received counts?
Answer: `label.value_counts()`.
7. How do you compare daywise?
Answer: `groupby` dayofweek bar chart.
8. How do you save the clean file?
Answer: `to_csv('gmail.csv')`.

## 19. 30-Second Explanation

This experiment opens gmail.mbox, exports six headers to CSV, parses dates with to_datetime, drops NaT, labels sent versus inbox by my email, adds Eastern timezone and time features, then scatters, histograms and groups by weekday for insights.

## 20. One-Minute Explanation

I mounted Drive and used `mailbox.mbox()` to loop all emails, writing subject, from, date, to, label and thread to CSV. I loaded it with Pandas, coerced dates to UTC, dropped NaT, saved `gmail.csv`, extracted sender IDs via regex, labeled sent if from equals my address, converted to US/Eastern, built dayofweek, hour, timeofday and year, set date as index, then visualized year-versus-time scatter, per-day and per-hour histograms with optional smoothing, TriplePlot marginals and weekday groupby bars to compare outgoing versus incoming mail.

## 21. Last-Minute Revision

- `mailbox.mbox()`, 6 headers, `read_csv(names=[...])`.
- `to_datetime(errors='coerce', utc=True)` + drop NaT → `gmail.csv`.
- Regex `<(.+?)>`; sent if from == myemail.
- Eastern timezone, timeofday, fractional year, `value_counts`, `groupby`.

# Experiment 3 — NumPy Arrays, Pandas DataFrames, Basic Plots with Matplotlib

## 1. Aim

To work with NumPy arrays, Pandas DataFrames and basic plots using Matplotlib (line `y = 2x + 5`, bar chart, two-group scatter).

## 2. What You Must Know Before This Experiment

- Python with numpy, pandas, matplotlib
- `ndarray` and DataFrame basics (**Additional Concept**)

## 3. Core Concepts

### np.arange()

**Definition:** Creates evenly spaced values in a range.

**Purpose:** x values 1–10.

**Syntax:**

```python
np.arange(1, 11)
```

**Example:** `x = np.arange(1, 11)` → 1..10.

**Exam Point:** Stop value is exclusive.

### ndarray operation

**Definition:** Vectorized array math without loops.

**Purpose:** Compute `y = 2*x + 5` at once.

**Syntax:**

```python
y = 2 * x + 5
```

**Example:** `x = [1, 2]` → `y = [7, 9]`.

**Exam Point:** No loop needed.

### Line plot

**Definition:** `plt.plot(x, y)` joins points with a line.

**Purpose:** Show the linear trend.

**Syntax:**

```python
plt.plot(x, y)
plt.title("Matplotlib demo")
```

**Example:** Title "Matplotlib demo", axis captions.

**Exam Point:** Straight line proves a linear relation.

### DataFrame bar plot

**Definition:** `df.plot(x, y, kind="bar")`.

**Purpose:** Compare Age by Name.

**Syntax:**

```python
df.plot(x="Name", y="Age", kind="bar")
```

**Example:** John 45, Sammy 38, Joe 90.

**Exam Point:** `x` = categories, `y` = values.

### Scatter groups

**Definition:** Unconnected points with label and colour.

**Purpose:** Compare high-income-low-saving vs low-income-high-saving.

**Syntax:**

```python
plt.scatter(x, y, label=..., color=...)
```

**Example:** Red vs blue groups plus `legend()`.

**Exam Point:** Needs `legend()`, `xlabel`, `ylabel`, `title`.

### The example y = 2*x + 5

Slope 2 means y rises 2 per 1 x; intercept 5 means y = 5 when x = 0. With `x = 1..10`, y = 7..25: a straight rising line showing a constant rate — a linear model demo proving vectorized computation plus line plot.

> [!tip]
> `arange(1, 11)` stops at 10; `y` is an ndarray, not a list.

## 4. Important Definitions

| Term | Definition | Why Important |
|---|---|---|
| NumPy | Numeric array library | Arrays/vector math |
| `arange` | Range array generator | Generates x |
| ndarray | N-dimensional array | Holds x, y |
| pyplot | Matplotlib interface | plot/scatter/show |
| Line plot | Connected points | Shows `y = 2x + 5` |
| Bar chart | Rectangular bars | Name vs Age |
| Scatter | Unconnected dots | Two-group comparison |
| Legend | Label key | Distinguishes groups |
| xlabel/ylabel/title | Annotations | Readability |

## 5. Complete Workflow

```mermaid
flowchart TD
    A[Import numpy/matplotlib/pandas] --> B[arange x + compute y=2x+5]
    B --> C[Line plot + title/labels + show]
    C --> D[DataFrame Name/Age + bar plot]
    D --> E[Two-group scatter + legend + show]
```

## 6. Algorithm

1. Import the packages.
2. Import numpy and matplotlib libraries in python.
3. `np.arange()` function as the values on the x axis; corresponding y values stored in another ndarray.
4. `pyplot()` plots 2D data; plot the equation `y = 2x + 5`.
5. Show the plot.

## 7. Detailed Procedure

| Step | What to do | Why required | Function | Expected effect |
|---|---|---|---|---|
| 1 | Import numpy, matplotlib, pandas | Setup | `import` | Libraries ready |
| 2 | `x = np.arange(1, 11); y = 2*x + 5` | Data | `arange` | Linear data |
| 3 | title/xlabel/ylabel/plot/show | Line chart | `plt.plot/show` | Straight line |
| 4 | Name/Age DataFrame; bar plot | Bar demo | `pd.DataFrame`, `df.plot` | 3 bars |
| 5 | Two `scatter` + labels/colours + legend | Compare groups | `plt.scatter/legend` | Two clusters |

## 8. Important Python Libraries

| Library | Import | Purpose |
|---|---|---|
| NumPy | `import numpy as np` | `arange`, `y = 2*x + 5` |
| Pandas | `import pandas as pd` | Name/Age DataFrame, `df.plot` |
| Matplotlib | `from matplotlib import pyplot as plt` | Line, bar (via pandas), scatter |

## 9. Important Functions

| Function | Syntax | Purpose | Example |
|---|---|---|---|
| `np.arange` | `np.arange(1, 11)` | 1..10 array | `x = np.arange(1, 11)` |
| `plt.title` | `plt.title("...")` | Title | `plt.title("Matplotlib demo")` |
| `plt.xlabel/ylabel` | `plt.xlabel("...")` | Axis captions | `plt.xlabel("x axis caption")` |
| `plt.plot` | `plt.plot(x, y)` | Line plot | `plt.plot(x, y)` |
| `plt.show` | `plt.show()` | Display | `plt.show()` |
| `pd.DataFrame` | `pd.DataFrame({...})` | Table | `pd.DataFrame({'Name': [...], 'Age': [...]})` |
| `df.plot` | `df.plot(x=, y=, kind="bar")` | Bar chart | `df.plot(x="Name", y="Age", kind="bar")` |
| `plt.scatter` | `plt.scatter(x, y, label=, color=)` | Dots | `plt.scatter(x, y, label='high income low saving', color='r')` |
| `plt.legend` | `plt.legend()` | Show labels | `plt.legend()` |

## 10. Program

```python
import numpy as np
from matplotlib import pyplot as plt
x = np.arange(1, 11)
y = 2 * x + 5
plt.title("Matplotlib demo")
plt.xlabel("x axis caption")
plt.ylabel("y axis caption")
plt.plot(x, y)
plt.show()
```

```python
# 3(b) Pandas dataframe using matplotlib
import pandas as pd
import matplotlib.pyplot as plt
df = pd.DataFrame({'Name': ['John', 'Sammy', 'Joe'], 'Age': [45, 38, 90]})
df.plot(x="Name", y="Age", kind="bar")
plt.show()
```

```python
# Basic plots
import matplotlib.pyplot as plt
x = [1, 1.5, 2, 2.5, 3, 3.5, 3.6]
y = [7.5, 8, 8.5, 9, 9.5, 10, 10.5]
x1 = [8, 8.5, 9, 9.5, 10, 10.5, 11]
y1 = [3, 3.5, 3.7, 4, 4.5, 5, 5.2]
plt.scatter(x, y, label='high income low saving', color='r')
plt.scatter(x1, y1, label='low income high savings', color='b')
plt.xlabel('saving*100')
plt.ylabel('income*1000')
plt.title('Scatter Plot')
plt.legend()
plt.show()
```

## 11. Code Explanation — Line by Line

- `np.arange(1, 11)` — x = 1..10 ndarray.
- `y = 2*x + 5` — vectorized → 7, 9, …, 25.
- `title/xlabel/ylabel` — annotate the demo.
- `plot(x, y)` — straight line; `show()` displays it.
- Name/Age DataFrame — 3-row table; `df.plot(kind="bar")` draws bars.
- First scatter (red): low x, high y — high income, low saving.
- Second scatter (blue): high x, low y — low income, high savings.
- `xlabel saving*100`, `ylabel income*1000`, `title`, `legend`, `show` — annotate and display.

## 12. Expected Output

- Straight line `y = 2x + 5` rising from (1, 7) to (10, 25), titled "Matplotlib demo".
- Bar chart with 3 bars — John 45, Sammy 38, Joe 90.
- Two-group scatter: red cluster top-left, blue cluster bottom-right, with legend, title and labels.

## 13. Result

Thus the given program to work with NumPy arrays, Pandas DataFrames and basic plots using Matplotlib has been executed successfully.

## 14. Viva Questions

**Basic Viva Questions**

Q1. What is NumPy?
Answer: Numeric array library.

Q2. What does `arange(1, 11)` return?
Answer: Array 1 to 10.

Q3. What is an ndarray?
Answer: N-dimensional array holding x/y.

Q4. What is Matplotlib?
Answer: Python plotting library.

Q5. What is `plot()`?
Answer: Draws a line plot.

Q6. What is `scatter()`?
Answer: Draws a point plot.

Q7. What is `legend()`?
Answer: Shows the label key.

Q8. How do you draw a bar chart from a DataFrame?
Answer: `df.plot(x=..., y=..., kind="bar")`.

Q9. What are xlabel/ylabel?
Answer: Axis captions.

Q10. What is `show()`?
Answer: Displays the figure.

**Intermediate Viva Questions**

Q1. How is `y = 2*x + 5` computed without a loop?
Answer: NumPy vectorization.

Q2. What are the slope and intercept?
Answer: 2 and 5.

Q3. What is y for x = 1 and x = 10?
Answer: 7 and 25.

Q4. What does `df.plot(x="Name", y="Age")` do?
Answer: Name categories with Age bar heights.

Q5. What do the red vs blue groups mean?
Answer: High-income-low-saving vs the inverse.

Q6. Why is a legend needed?
Answer: To distinguish the two scatters.

Q7. What does `saving*100` mean?
Answer: X-axis units scaled (source label).

Q8. Line vs scatter?
Answer: Joined points vs unjoined points.

Q9. Why import pandas here?
Answer: For the Name/Age bar DataFrame.

Q10. What if `show()` is missing?
Answer: No display in some environments.

**Advanced Viva Questions**

Q1. How does the plot prove linearity?
Answer: Constant slope gives a straight line.

Q2. What happens if the slope changes?
Answer: Steeper or flatter line.

Q3. Bar vs scatter use?
Answer: Categorical comparison vs relationship.

Q4. What is the benefit of vectorization? (**Additional Concept**)
Answer: Faster and more concise than loops.

Q5. How to extend to 100 points?
Answer: `arange(1, 101)` with the same formula.

**Code-Based Viva Questions**

Q1. Write the line-plot code.
Answer: `x = np.arange(1, 11); y = 2*x + 5; plt.plot(x, y); plt.show()`.

Q2. Write the bar-chart code.
Answer: `pd.DataFrame({'Name': [...], 'Age': [...]}).plot(x="Name", y="Age", kind="bar")`.

Q3. Write the red scatter code.
Answer: `plt.scatter(x, y, label='high income low saving', color='r')`.

Q4. How do you fully annotate the scatter?
Answer: Add `xlabel`, `ylabel`, `title`, `legend`, `show`.

**Output-Based Viva Questions**

Q1. What does the line look like?
Answer: Straight rising line from 7 to 25.

Q2. What does the bar chart show?
Answer: Joe tallest (90), Sammy shortest (38).

Q3. What does the scatter show?
Answer: Two separated clusters, red and blue.

## 15. Most Important Viva Questions

- Must Know: arange, y = 2x + 5 meaning and values, plot vs scatter, bar code.
- Important: Legend, labels/title, red/blue group interpretation.
- Extra: Vectorization, slope-change effect.

## 16. Common Errors and Troubleshooting

| Error/Problem | Possible Cause | Solution |
|---|---|---|
| `NameError: np not defined` | Missing import | `import numpy as np` |
| `ModuleNotFoundError` | Library not installed | `pip install numpy pandas matplotlib` |
| `ValueError: x and y must be same size` | Mismatched lists | Make lengths equal |
| No legend | Forgot `label`/`legend()` | Add both |
| Empty bar chart | Wrong `x`/`y` names | Match DataFrame columns exactly |

## 17. Common Mistakes in Practical Exam

- `arange(1, 10)` missing 10 (needs 11).
- `y = 2x + 5` invalid syntax (needs `2*x + 5`).
- Forgetting `legend()` so groups are unclear.
- Swapping xlabel/ylabel.
- `kind="bar"` typo.
- Reusing `x, y` names without redefining for scatter.

## 18. Practical Exam Questions

1. Generate 1–10 and plot y = 2x + 5.
Answer: `arange` + `plot` + `show`.
2. How do you add title and labels?
Answer: `title`, `xlabel`, `ylabel`.
3. How do you draw the Name vs Age bar chart?
Answer: DataFrame + `plot(kind="bar")`.
4. How do you draw the red group scatter?
Answer: First x/y with `color='r'`.
5. How do you draw the blue group scatter?
Answer: x1/y1 with `color='b'`.
6. How do you show both groups with a key?
Answer: Two `scatter` calls + `legend()`.
7. What is the meaning of the line?
Answer: Slope 2, intercept 5, linear rise.
8. How do you fix a size mismatch?
Answer: Make x and y equal length.

## 19. 30-Second Explanation

This experiment makes x 1–10 with arange, computes y = 2x + 5 vectorized, draws the straight line, bars Name versus Age, then red-blue scatters two income-saving groups with a legend.

## 20. One-Minute Explanation

I used `np.arange(1, 11)` for x and `y = 2*x + 5` for y, plotting a straight line from 7 to 25 with title and axis captions. I built a Name/Age DataFrame and drew a bar chart. Then I scattered two groups — red high-income-low-saving and blue low-income-high-saving — labeling axes saving versus income, adding title and legend to compare the clusters.

## 21. Last-Minute Revision

- `arange(1, 11)` → 1..10; `y = 2*x + 5` → 7..25 straight line.
- `plot` = line, `scatter` = points, `kind="bar"` = bars.
- Red: high income low saving; Blue: opposite.
- Always `legend`, `xlabel/ylabel/title`, `show`.

# Experiment 4 — Data Cleaning and Filtering (HIGH PRIORITY)

## 1. Aim

To explore various variable and row filters in python for cleaning data, and apply various plot features in python on sample datasets and visualize.

## 2. What You Must Know Before This Experiment

- Python 3 with pandas, numpy, matplotlib
- DataFrame (rows + columns)
- NaN as missing-value marker

## 3. Core Concepts

### Reindex (row filter)

**Definition:** Conforms a DataFrame to a new index, inserting NaN where labels are missing.

**Purpose:** Subset/align rows; creates NaN rows `b, d, g`.

**Syntax:**

```python
df.reindex(['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'])
```

**Example:**

```python
df = pd.DataFrame(np.random.randn(5, 3), index=['a', 'c', 'e', 'f', 'h'],
                  columns=['one', 'two', 'three'])
df = df.reindex(['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'])
```

**Exam Point:** Reindex does not delete; it inserts NaN.

### isnull

**Definition:** Returns a boolean mask, True where the value is NaN.

**Purpose:** Filter rows/columns on condition; locate missing rows.

**Syntax:**

```python
df['one'].isnull()
```

**Example:** `print(df['one'].isnull())` → b True, d True, g True.

**Exam Point:** Returns a Series of bool; does not modify data.

### fillna

**Definition:** Fills NaN with a given value.

**Purpose:** Cleaning without removing data.

**Syntax:**

```python
df.fillna(0)
```

**Example:** 3×3 frame reindexed to `['a', 'b', 'c']`; `df.fillna(0)` replaces NaN with 0.

**Exam Point:** Keeps shape; replaces data.

### dropna

**Definition:** Drops rows/columns containing NaN.

**Purpose:** Removes incomplete rows.

**Syntax:**

```python
df.dropna()
```

**Example:** `print(df.dropna())` keeps rows `a, c, e, f`.

**Exam Point:** Reduces rows; removes data.

### replace

**Definition:** Replaces specified values with new values.

**Purpose:** Corrects outliers/codes (e.g. 1000 → 10, 2000 → 60).

**Syntax:**

```python
df.replace({1000: 10, 2000: 60})
```

**Example:**

```python
df = pd.DataFrame({'one': [10, 20, 30, 40, 50, 2000],
                   'two': [1000, 0, 30, 40, 50, 60]})
```

**Exam Point:** Works on exact value match, not NaN by default.

### Plot features

**Definition:** Scatter plus line of best fit; bar/histogram/box plot (algorithm steps 5–6).

**Purpose:** Visualize cleaned data distribution and relationships.

**Syntax:**

```python
df.plot.scatter(x='one', y='two')  # Additional Concept
```

**Exam Point:** Plot after cleaning, not before.

> [!warning]
> [SOURCE USES Python 2 print SYNTAX — use print(df) in Python 3]. The source writes `print df`; in the exam write `print(df)`.

### Cleaning methods — Comparison

| Method | Purpose | Removes Data? | Replaces Data? |
|---|---|---|---|
| `isnull()` | Detect missing values | No | No |
| `fillna()` | Fill missing values | No | Yes |
| `dropna()` | Remove missing values | Yes | No |
| `replace()` | Replace values | No | Yes |

Use `isnull` to find; `fillna` when rows must be kept; `dropna` when incomplete rows are discarded; `replace` for codes/outliers.

## 4. Important Definitions

| Term | Definition | Why Important |
|---|---|---|
| Variable filter | Select/filter columns on condition | Cleans columns |
| Row filter | Select/filter rows on condition or subset | Cleans rows |
| NaN | Missing marker inserted after reindex | Basis of all filters |
| Reindex | Align to new labels | Creates test NaNs |
| isnull | True if missing | Detection step |
| fillna | Fill missing with value | Retains rows |
| dropna | Drop missing rows | Quick clean |
| replace | Swap old value → new value | Fix codes/outliers |
| Subset | View first rows / slice rows-columns | Verify load |

## 5. Complete Workflow

```mermaid
flowchart LR
    A[Load data] --> B[View first rows]
    B --> C[Subset rows/columns]
    C --> D[Filter on condition]
    D --> E[Clean: isnull/fillna/dropna/replace]
    E --> F[Scatter + best fit / bar-hist-box]
```

## 6. Algorithm

1. Load the data.
2. View the first few rows.
3. Use the subset function on rows and columns.
4. Filter the rows and columns based on condition.
5. Create a scatter plot and add a line of best fit.
6. Similarly create bar plot, histogram and box plot.

## 7. Detailed Procedure

| Step | What to do | Why required | Function | Expected effect |
|---|---|---|---|---|
| 1 | Load 5×3 DataFrame of random values | Create test data | `pd.DataFrame`, `np.random.randn` | 5 rows a, c, e, f, h |
| 2 | View first rows | Verify structure | `print(df)` | Table displayed |
| 3 | Reindex to a–h | Subset/expand rows | `reindex` | NaN rows b, d, g |
| 4 | Check nulls | Filter on condition | `isnull()` | Boolean mask |
| 5 | Fill NaN | Retain shape | `fillna(0)` | 0-filled table |
| 6 | Drop NaN | Remove incomplete rows | `dropna()` | Only a, c, e, f remain |
| 7 | Replace codes | Fix values | `replace()` | 1000 → 10, 2000 → 60 |
| 8 | Visualize | Confirm pattern | scatter/bar/hist/box | Plots shown |

## 8. Important Python Libraries

| Library | Import | Purpose |
|---|---|---|
| Pandas | `import pandas as pd` | DataFrame, reindex, cleaning |
| NumPy | `import numpy as np` | `randn` random data |
| Matplotlib | `import matplotlib.pyplot as plt` | Scatter, bar/hist/box, best fit (**Additional Concept**) |

## 9. Important Functions

| Function | Syntax | Purpose | Example |
|---|---|---|---|
| `pd.DataFrame` | `pd.DataFrame(data, index=, columns=)` | Create table | 5×3 with index a, c, e, f, h |
| `np.random.randn` | `np.random.randn(r, c)` | Random normal values | `np.random.randn(5, 3)` |
| `reindex` | `df.reindex(new_labels)` | Align/subset, insert NaN | `df.reindex(['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'])` |
| `print()` | `print(df)` | Display | `print(df)` |
| `isnull` | `df['col'].isnull()` | Boolean missing mask | `df['one'].isnull()` |
| `fillna` | `df.fillna(value)` | Fill NaN | `df.fillna(0)` |
| `dropna` | `df.dropna()` | Drop NaN rows | `df.dropna()` |
| `replace` | `df.replace({old: new})` | Replace values | `df.replace({1000: 10, 2000: 60})` |

## 10. Program

```python
import pandas as pd
import numpy as np

# (a) Reindex -> NaN rows b, d, g
df = pd.DataFrame(np.random.randn(5, 3),
                  index=['a', 'c', 'e', 'f', 'h'],
                  columns=['one', 'two', 'three'])
df = df.reindex(['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'])
print(df)  # [SOURCE uses Python 2 print syntax — corrected to print()]

# (b) Checking nulls
print(df['one'].isnull())

# (c) Filling missing data (3x3 demo)
df2 = pd.DataFrame(np.random.randn(3, 3),
                   index=['a', 'c', 'e'],
                   columns=['one', 'two', 'three'])
df2 = df2.reindex(['a', 'b', 'c'])
print(df2)
print("NaN replaced with '0':")
print(df2.fillna(0))

# (d) Drop missing values
print(df.dropna())  # keeps a, c, e, f

# (e) Replace missing or generic values
df3 = pd.DataFrame({'one': [10, 20, 30, 40, 50, 2000],
                    'two': [1000, 0, 30, 40, 50, 60]})
print(df3.replace({1000: 10, 2000: 60}))
```

## 11. Code Explanation — Line by Line

- `pd.DataFrame(...)` — builds 5×3 table with given index/columns.
- `np.random.randn(5, 3)` — fills with random normal numbers.
- `df.reindex([...])` — adds b, d, g as all-NaN rows; enforces order.
- `print(df)` — shows the NaN table.
- `df['one'].isnull()` — Series mask; False = present, True = missing.
- Second `reindex(['a', 'b', 'c'])` — small demo with NaN row b.
- `fillna(0)` — returns copy with NaN → 0, shape unchanged.
- `dropna()` — returns only rows with no NaN.
- `DataFrame({'one': ..., 'two': ...})` — builds the replace demo.
- `replace({1000: 10, 2000: 60})` — scans all columns, swaps matches.

## 12. Expected Output

- NaN table: 8 rows a–h; b, d, g all NaN; others random floats (lab record shows values like 0.077988, −0.390208, −2.000303).
- Boolean mask: a False, b True, c False, d True, e False, f False, g True, h False.
- Filled table: same shape, NaN → 0.
- Dropped table: only a, c, e, f rows.
- Replaced table: `one` 2000 → 60, `two` 1000 → 10; rest unchanged.

## 13. Result

Thus the given program to explore various variable and row filters in python for cleaning data and applying various plot features in python has been executed successfully.

## 14. Viva Questions

**Basic Viva Questions**

Q1. What is NaN?
Answer: Missing-value marker inserted by reindex.

Q2. What does reindex do?
Answer: Aligns to new labels, inserting NaN.

Q3. What is a subset?
Answer: A selected portion of rows/columns.

Q4. What is `isnull()`?
Answer: Returns True where NaN.

Q5. What is `fillna(0)`?
Answer: Replaces NaN with 0.

Q6. What is `dropna()`?
Answer: Drops rows containing NaN.

Q7. What is `replace()`?
Answer: Swaps old values for new values.

Q8. Why view the first rows?
Answer: To verify load and shape.

Q9. Python 2 vs 3 print?
Answer: `print df` vs `print(df)`.

Q10. Which rows remain after dropna?
Answer: a, c, e, f.

**Intermediate Viva Questions**

Q1. reindex vs subset?
Answer: reindex can add labels plus NaN; subset only selects existing data.

Q2. Does fillna remove data?
Answer: No — it replaces; shape stays the same.

Q3. Does dropna replace data?
Answer: No — it removes rows.

Q4. `isnull` vs `notnull`? (**Additional Concept** for notnull)
Answer: Opposite boolean masks.

Q5. Fill vs replace?
Answer: Fill targets NaN; replace targets exact values.

Q6. Why are b, d, g NaN?
Answer: They were not in the original index.

Q7. Is fillna inplace?
Answer: Returns a copy unless `inplace=True`.

Q8. What is dropna's default axis?
Answer: axis = 0 (rows).

Q9. What does the replace dict mean?
Answer: `{old: new}` mapping.

Q10. When do you filter on condition?
Answer: After subsetting, before plotting.

**Advanced Viva Questions**

Q1. Why use random data for the cleaning demo?
Answer: Demonstrates missing-value logic without an external file.

Q2. Does filling with 0 bias results? (**Additional Concept**)
Answer: Yes — distorts the mean; use mean/median if needed.

Q3. Drop vs fill tradeoff?
Answer: Drop loses rows; fill may invent values.

Q4. Can replace handle multiple values at once?
Answer: Yes, via a dict.

Q5. Why clean before plotting?
Answer: Plots propagate NaN and hide patterns.

**Code-Based Viva Questions**

Q1. What does `df.reindex(['a', 'b', 'c'])` do if df has a, c?
Answer: Adds b as a NaN row.

Q2. What is the output type of `df['one'].isnull()`?
Answer: Boolean Series.

Q3. `df.fillna(0)` vs `df.replace(...)`?
Answer: First fills NaN; second swaps values.

Q4. How do you fix `print df` in Python 3?
Answer: `print(df)`.

**Output-Based Viva Questions**

Q1. Predict `isnull()` for a–h.
Answer: False, True, False, True, False, False, True, False.

Q2. How many rows remain after dropna?
Answer: 4 (a, c, e, f).

Q3. What changes after `replace({1000: 10, 2000: 60})`?
Answer: 1000 → 10 in `two`, 2000 → 60 in `one`.

## 15. Most Important Viva Questions

- Must Know: reindex → NaN; isnull mask; fillna vs dropna vs replace; `print(df)` correction.
- Important: Which rows b, d, g and why; dropped rows a, c, e, f; replace mapping.
- Extra: Plot choice (scatter/best-fit, hist/box).

## 16. Common Errors and Troubleshooting

| Error/Problem | Possible Cause | Solution |
|---|---|---|
| `SyntaxError: Missing parentheses` | `print df` in Python 3 | Use `print(df)` |
| `NameError: pd not defined` | Missing import | `import pandas as pd` |
| No NaN appears | Reindex labels all exist | Include new labels b, d, g |
| Nothing changed after fillna | Result not printed/assigned | `print(df.fillna(0))` or assign back |
| replace has no effect | Value not present / wrong dtype | Check exact value and column |

## 17. Common Mistakes in Practical Exam

- Writing `print df` in Python 3.
- Confusing fillna (keep rows) with dropna (remove rows).
- Saying isnull modifies data — it only returns a mask.
- Forgetting b, d, g are the NaN rows.
- Not assigning/printing the fillna/dropna result.

## 18. Practical Exam Questions

1. Reindex a 5-row DataFrame to 8 rows and show NaNs.
Answer: Use `reindex` with 3 new labels; print.
2. List missing rows in column `one`.
Answer: `df['one'].isnull()`.
3. Fill all NaN with 0 without changing shape.
Answer: `df.fillna(0)`.
4. Keep only complete rows.
Answer: `df.dropna()`.
5. Change 2000 → 60 and 1000 → 10.
Answer: `df.replace({1000: 10, 2000: 60})`.
6. Which method removes data?
Answer: `dropna`.
7. Which methods replace data?
Answer: `fillna` (NaN) and `replace` (values).
8. How do you fix Python-2 print?
Answer: Change to `print(df)`.

## 19. 30-Second Explanation

This experiment loads a DataFrame, reindexes to create NaN rows b, d and g, detects them with isnull, cleans with fillna or dropna, fixes codes with replace, then draws scatter with best-fit line and bar, histogram and box plots.

## 20. One-Minute Explanation

I create a 5×3 random DataFrame and reindex to a–h so b, d and g become NaN. I use the isnull mask to find them. fillna keeps shape by inserting 0; dropna keeps only a, c, e and f; replace swaps 1000 → 10 and 2000 → 60. Then I visualize with a scatter plus best-fit line and bar, histogram and box plots. I remember the source `print df` must be `print(df)` in Python 3.

## 21. Last-Minute Revision

- reindex a–h → NaN rows = b, d, g.
- isnull → F, T, F, T, F, F, T, F.
- fillna(0): same shape, 0-filled.
- dropna: keeps a, c, e, f.
- replace {1000: 10, 2000: 60}.
- `print df` → `print(df)`.

# Experiment 5 — Time Series Analysis with Visualization

## 1. Aim

To perform time series analysis and apply the various visualization techniques.

## 2. What You Must Know Before This Experiment

- pandas, numpy, matplotlib, seaborn
- CSV with a `date` column (a10.csv: monthly anti-diabetic drug sales, Australia 1992–2008)
- Datetime and index concepts, `plt.show()` workflow

## 3. Core Concepts

### Datetime conversion

**Definition:** Parses a string column into datetime type.

**Purpose:** Enables time ordering and plotting.

**Syntax:**

```python
pd.read_csv(url, parse_dates=['date'])
```

**Example:** `df = pd.read_csv('.../a10.csv', parse_dates=['date'])`.

**Exam Point:** Must parse before setting the index.

### Date as index

**Definition:** Makes the datetime column the row index.

**Purpose:** Time-series plotting and decomposition need a DatetimeIndex.

**Syntax:**

```python
pd.read_csv(url, parse_dates=['date'], index_col='date')
```

**Example:** Same call with `index_col='date'`.

**Exam Point:** The index becomes the x-axis.

### Seasonal decomposition

**Definition:** Splits a series into trend + seasonal + residual (`seasonal_decompose()` is **Additional Concept**, statsmodels).

**Purpose:** Separates long-term rise, repeating monthly pattern and noise.

**Syntax:**

```python
seasonal_decompose(df['value'], model='additive', period=12)  # Additional Concept
```

**Example:** Four panels: observed, trend, seasonal, residual (**Additional Concept**).

**Exam Point:** Monthly data → period 12.

### Time-series line plot

**Definition:** Line of value vs date.

**Purpose:** Shows rising seasonal sales 1992–2008.

**Syntax:**

```python
plot_df(df, x=df.index, y=df.value)  # custom helper in source
```

**Example:** `tab:red` line titled 'Monthly anti-diabetic drug sales in Australia from 1992 to 2008.'.

**Exam Point:** Title and labels are required.

### Figure settings

**Definition:** Size and DPI control.

**Purpose:** Readable exam plot.

**Syntax:**

```python
plt.rcParams.update({'figure.figsize': (10, 7), 'figure.dpi': 120})
```

**Exam Point:** Set before plotting.

### Trend / Seasonal / Residual

- Trend: long-term upward movement.
- Seasonal: fixed yearly wave (high/low months repeat).
- Residual: what remains; random noise around zero.

```text
Raw CSV → DateTime(parse_dates) → Index(index_col) → Decompose
→ Trend / Seasonal / Residual → Visualize (4 panels + main line)
```

## 4. Important Definitions

| Term | Definition | Why Important |
|---|---|---|
| Time series | Values ordered by time | Analysis basis |
| Datetime | Date type, not string | Allows plotting/sorting |
| Index | Date as row label | X-axis |
| Trend | Long-term direction | Shows growth |
| Seasonal | Repeating yearly cycle | Shows periodicity |
| Residual | Remainder after trend + seasonal | Shows noise |
| a10.csv | Monthly drug sales 1992–2008 | Dataset in source |

## 5. Complete Workflow

```mermaid
flowchart LR
    A[Install packages] --> B[Load CSV]
    B --> C[Convert to datetime]
    C --> D[Set date as index]
    D --> E[Seasonal decomposition]
    E --> F[Plot original-trend-seasonal-residual]
    F --> G[Show]
```

## 6. Algorithm

1. Install the necessary packages.
2. Load the data.
3. Convert the column to datetime.
4. Set date column as index.
5. Perform seasonal decomposition.
6. Plot the original data, trend, seasonal and residuals.
7. Show the plot.

## 7. Detailed Procedure

| Step | What to do | Why required | Function | Expected effect |
|---|---|---|---|---|
| 1 | Import matplotlib/seaborn/numpy/pandas; set figsize/DPI | Ready plot | `plt.rcParams.update` | Large clear figure |
| 2 | Read a10.csv with parse_dates | Load + parse | `pd.read_csv(..., parse_dates=['date'])` | Date + Value table |
| 3 | `head()` | Verify | `df.head()` | 1991-07-01 3.52… rows |
| 4 | Re-read with index_col | Time index | `pd.read_csv(..., index_col='date')` | DatetimeIndex |
| 5 | Decompose | Split components | seasonal logic | Trend/seasonal/residual |
| 6 | Plot line tab:red + title | Visualize | custom `plot_df` / `plt.plot` | Rising seasonal line |
| 7 | Show | Display | `plt.show()` | Plot output |

## 8. Important Python Libraries

| Library | Import | Purpose |
|---|---|---|
| Matplotlib | `import matplotlib.pyplot as plt` | Line plot, title, show |
| Seaborn | `import seaborn as sns` | Plot styling |
| NumPy | `import numpy as np` | Numeric support |
| Pandas | `import pandas as pd` | read_csv, datetime, index, head |

## 9. Important Functions

| Function | Syntax | Purpose | Example |
|---|---|---|---|
| `plt.rcParams.update` | `plt.rcParams.update({...})` | Set size/DPI | `{'figure.figsize': (10, 7), 'figure.dpi': 120}` |
| `pd.read_csv` | `pd.read_csv(url, parse_dates=['date'], index_col='date')` | Load + parse + index | a10.csv URL from source |
| `df.head()` | `df.head()` | View first rows | Shows Date/Value |
| `plot_df` (custom helper in source) | `plot_df(df, x=df.index, y=df.value)` | Line-plot wrapper | With title, xlabel, ylabel |
| `plt.plot/title` | `plt.plot(x, y, color='tab:red')` | Draw line/title | Title as in source |
| `plt.show()` | `plt.show()` | Render plot | `plt.show()` |

## 10. Program

```python
import matplotlib as mpl
import matplotlib.pyplot as plt
import seaborn as sns
import numpy as np
import pandas as pd
plt.rcParams.update({'figure.figsize': (10, 7), 'figure.dpi': 120})

# Import as Dataframe
df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/a10.csv',
                 parse_dates=['date'])
df.head()
```

```python
import matplotlib.pyplot as plt
df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/a10.csv',
                 parse_dates=['date'], index_col='date')

# Draw Plot
def plot_df(df, x, y, title="", xlabel='Date', ylabel='Value', dpi=100):
    plt.figure(figsize=(16, 5), dpi=dpi)
    plt.plot(x, y, color='tab:red')
    plt.gca().set(title=title, xlabel=xlabel, ylabel=ylabel)
    plt.show()

plot_df(df, x=df.index, y=df.value,
        title='Monthly anti-diabetic drug sales in Australia from 1992 to 2008.')
```

> [!tip]
> Decomposition (algorithm step 5) uses `statsmodels.tsa.seasonal.seasonal_decompose` (**Additional Concept**):
> `result = seasonal_decompose(df['value'], model='additive', period=12); result.plot(); plt.show()`.

## 11. Code Explanation — Line by Line

- Imports: plotting plus data libraries.
- `rcParams.update`: 10×7 inch figure, 120 DPI.
- First `read_csv(parse_dates=['date'])`: `date` becomes datetime, kept as column.
- `head()`: confirms rows like `1991-07-01 3.526591` (Time series source: fpp package in R).
- Second `read_csv(..., index_col='date')`: date becomes index for time plot.
- `plot_df(... tab:red ...)`: draws value vs date in red with the full title.
- `plt.show()`: displays the rising seasonal trend.

## 12. Expected Output

- `df.head()` table: Date/Value rows, e.g. 1991-07-01 3.526591, 1991-08-01 3.180891, monthly.
- Line plot: x = 1992–2008, y = sales; steadily rising with yearly seasonal waves; red line with the full title.
- Decomposition panels (**Additional Concept**): observed rising; trend smooth upward; seasonal repeating; residual noisy around zero.

## 13. Result

Thus the program to perform time series analysis and apply the various visualization techniques is executed successfully.

## 14. Viva Questions

**Basic Viva Questions**

Q1. Which dataset is used?
Answer: a10.csv — monthly anti-diabetic drug sales, Australia 1992–2008.

Q2. Why use parse_dates?
Answer: Converts the string column to datetime.

Q3. Why use index_col='date'?
Answer: Makes date the index and x-axis.

Q4. What is head()?
Answer: Shows the first 5 rows.

Q5. What are figsize and DPI?
Answer: Figure size and resolution.

Q6. What is plt.show()?
Answer: Displays the plot.

Q7. What colour does the source use?
Answer: tab:red.

Q8. What is the full plot title?
Answer: 'Monthly anti-diabetic drug sales in Australia from 1992 to 2008.'.

Q9. Which column is plotted?
Answer: value.

Q10. Which libraries are used?
Answer: matplotlib, seaborn, numpy, pandas.

**Intermediate Viva Questions**

Q1. String date vs datetime?
Answer: Only datetime sorts and plots correctly.

Q2. What if parse_dates is omitted?
Answer: Dates stay strings with wrong ordering.

Q3. Why two read_csv calls?
Answer: First verifies; second sets the index.

Q4. What is trend?
Answer: Long-term rise.

Q5. What is seasonal?
Answer: Yearly repeating pattern.

Q6. What is residual?
Answer: Leftover noise.

Q7. What period for monthly data? (**Additional Concept**)
Answer: 12.

Q8. Why a red line?
Answer: Visibility, as specified in source.

Q9. What are X and Y in the plot?
Answer: X = date index, Y = value.

Q10. What is the source of a10?
Answer: fpp package in R.

**Advanced Viva Questions**

Q1. Additive vs multiplicative decomposition? (**Additional Concept**)
Answer: Additive for stable seasonality; multiplicative if amplitude grows.

Q2. Effect of missing months? (**Additional Concept**)
Answer: Breaks decomposition; need resample/fill.

Q3. Why DPI 120?
Answer: Sharper output without a huge file.

Q4. Is stationarity needed for the plot? (**Additional Concept**)
Answer: For modelling, not for plotting.

Q5. How do you confirm seasonality?
Answer: The seasonal panel repeats yearly.

**Code-Based Viva Questions**

Q1. What does `parse_dates=['date']` do?
Answer: Parses the date column on load.

Q2. What does `index_col='date'` do?
Answer: Sets date as the index.

Q3. What does `plt.rcParams.update(...)` do?
Answer: Sets default figure size/DPI.

Q4. `df['value']` vs `df.value`?
Answer: Same if no clash; brackets are safer.

**Output-Based Viva Questions**

Q1. What does head() show?
Answer: Date + Value starting 1991-07-01 3.52….

Q2. What shape does the plot have?
Answer: Rising line with seasonal oscillation.

Q3. What if the title is missing?
Answer: Plot still correct but loses exam marks.

## 15. Most Important Viva Questions

- Must Know: parse_dates → index_col; dataset meaning; trend/seasonal/residual; title.
- Important: Two read_csv steps; tab:red; head output.
- Extra: period = 12; additive model.

## 16. Common Errors and Troubleshooting

| Error/Problem | Possible Cause | Solution |
|---|---|---|
| ParserError / dates as object | parse_dates omitted | Add `parse_dates=['date']` |
| Wrong x-axis | Date not index | Add `index_col='date'` |
| URLError | No internet / URL typo | Check URL or download CSV locally |
| Blank plot | `plt.show()` missing | Add `plt.show()` |
| `KeyError: 'value'` | Wrong case (`Value`) | Use exact `df['value']` |

## 17. Common Mistakes in Practical Exam

- Forgetting parse_dates or index_col.
- Plotting string dates.
- Omitting title/labels.
- Confusing trend with seasonal.
- Not calling show.

## 18. Practical Exam Questions

1. Load a10.csv with dates parsed.
Answer: `pd.read_csv(url, parse_dates=['date'])`.
2. Set date as index.
Answer: Add `index_col='date'`.
3. Show the first rows.
Answer: `df.head()`.
4. Plot value vs date in red with title.
Answer: `plt.plot(df.index, df['value'], color='tab:red')` + title + show.
5. Name the three decomposition parts.
Answer: Trend, seasonal, residual.
6. What period for monthly data?
Answer: 12.
7. How do you improve figure clarity?
Answer: figsize (10, 7), DPI 120.
8. What period does the dataset cover?
Answer: 1992–2008 monthly.

## 19. 30-Second Explanation

This experiment loads a10.csv, parses dates, sets date as index, decomposes into trend, seasonal and residual, and plots the red rising seasonal line of monthly Australian drug sales 1992–2008.

## 20. One-Minute Explanation

I read a10.csv with parse_dates, verify with head showing 1991-07-01 values, re-read with date as index, decompose the monthly series into upward trend, yearly seasonal cycle and residual noise, then plot value versus date in tab:red with the full title and show.

## 21. Last-Minute Revision

- parse_dates → index_col → decompose → plot → show.
- a10 = monthly drug sales 1992–2008.
- head: Date/Value starting 3.52….
- tab:red + full title.
- Trend = rise, Seasonal = yearly, Residual = noise.

# Experiment 6 — Data Analysis and Representation on a Map

## 1. Aim

To perform data analysis and representation on a map using various map datasets with mouse rollover effect and user interaction.

## 2. What You Must Know Before This Experiment

- `folium`, `pandas`
- CSV with `lat`, `lon` columns (`your_data.csv`)
- groupby-count concept; a browser for the interactive map

## 3. Core Concepts

### Map centered on location

**Definition:** Base map fixed at coordinates with a zoom level.

**Purpose:** Focus the view (source: [45.523, −122.675], zoom 13).

**Syntax:**

```python
folium.Map(location=[45.523, -122.675], zoom_start=13)
```

**Example:** `m = folium.Map(location=[45.523, -122.675], zoom_start=13)`.

**Exam Point:** location = [lat, lon]; zoom_start controls detail.

### Groupby + count per location

**Definition:** Aggregates rows by lat/lon, counting occurrences.

**Purpose:** One marker per unique location with its count.

**Syntax:**

```python
data.groupby(['lat', 'lon']).count()
```

**Example:** `location_data = data.groupby(['lat', 'lon']).count()`.

**Exam Point:** Reduces many rows to unique points.

### Markers per location

**Definition:** Red pin at each lat/lon.

**Purpose:** Visualizes density/points.

**Syntax:**

```python
folium.Marker(location=[lat, lon], popup=..., icon=folium.Icon(color='red')).add_to(m)
```

**Example:** Loop `range(0, len(location_data))` with `iloc[i].name[0/1]`.

**Exam Point:** Must call `add_to(m)`.

### Mouse rollover popup

**Definition:** Hover/click box showing info.

**Purpose:** User interaction: `Count: X` plus Additional Info.

**Syntax:**

```python
popup=f'Count: {iloc[i][0]}'
folium.Popup("Additional Info")
```

**Example:** Marker with count popup; second loop adds `.add_child(folium.Popup("Additional Info"))`.

**Exam Point:** One popup string per marker.

### LayerControl toggle

**Definition:** Button to toggle layer visibility.

**Purpose:** User interaction / layer switching.

**Syntax:**

```python
folium.LayerControl().add_to(m)
```

**Exam Point:** Add last, before display.

### Folium components summary

- `folium.Map` — base canvas; needs location + zoom.
- `folium.Marker` — pin; needs location, popup, icon; needs `add_to(m)`.
- `folium.Popup` — rollover box; attach via `popup=` or `add_child`.
- `folium.LayerControl` — toggle UI; add last.

## 4. Important Definitions

| Term | Definition | Why Important |
|---|---|---|
| Folium | Leaflet-based interactive maps | Base library |
| Marker | Pin at lat/lon | Shows location |
| Popup | Rollover/click info box | Interaction |
| Icon colour | Marker style (red) | Visibility |
| groupby-count | Aggregate per lat/lon | Count per point |
| LayerControl | Toggle button | Switch layers |
| add_to / add_child | Attach to map/marker | Nothing shows without them |

## 5. Complete Workflow

```mermaid
flowchart LR
    A[Import folium+pandas] --> B[Load CSV]
    B --> C[Center Map]
    C --> D[groupby+count]
    D --> E[Add markers]
    E --> F[Add popups rollover]
    F --> G[Add LayerControl]
    G --> H[Display map]
```

```text
Import → Load CSV → Center Map → groupby+count → Markers → Popups → LayerControl → Display
```

## 6. Algorithm

1. Import the necessary libraries (folium, pandas).
2. Load the dataset from a CSV file using pandas.
3. Create a map centered on a specific location using folium.
4. Perform data analysis (group by and count data points in each location).
5. Iterate through location data and add markers for each location.
6. Add a mouse rollover effect with additional information on hover.
7. Add a button to toggle marker visibility.
8. Display the map using folium.

## 7. Detailed Procedure

| Step | What to do | Why required | Function | Expected effect |
|---|---|---|---|---|
| 1 | Import libraries | Load libs | `import folium`, `import pandas as pd` | Ready |
| 2 | Load dataset | Get lat/lon | `pd.read_csv("your_data.csv")` | DataFrame |
| 3 | Center map | Focus | `folium.Map(location=[45.523, -122.675], zoom_start=13)` | Base map |
| 4 | Aggregate | Count per point | `groupby(['lat', 'lon']).count()` | Unique locations + counts |
| 5 | Loop markers | Plot points | `Marker(... Icon(color='red')).add_to(m)` | Red pins |
| 6 | Popups | Rollover | `popup=f'Count: ...'` + `Popup("Additional Info")` | Hover info |
| 7 | Control | Toggle | `LayerControl().add_to(m)` | Toggle button |
| 8 | Display | Show | `m` | Interactive map |

## 8. Important Python Libraries

| Library | Import | Purpose |
|---|---|---|
| Folium | `import folium` | Map, Marker, Popup, Icon, LayerControl |
| Pandas | `import pandas as pd` | read_csv, groupby, count |

## 9. Important Functions

| Function | Syntax | Purpose | Example |
|---|---|---|---|
| `pd.read_csv` | `pd.read_csv("your_data.csv")` | Load CSV | `data = pd.read_csv("your_data.csv")` |
| `folium.Map` | `folium.Map(location=[lat, lon], zoom_start=13)` | Base map | `m = folium.Map(location=[45.523, -122.675], zoom_start=13)` |
| `groupby` | `data.groupby(['lat', 'lon'])` | Group by coords | `data.groupby(['lat', 'lon']).count()` |
| `range/len` | `range(0, len(location_data))` | Loop index | `for i in range(0, len(location_data)):` |
| `iloc` | `location_data.iloc[i]` | Row by position; `.name` = (lat, lon) | `iloc[i].name[0]`, `iloc[i][0]` |
| `folium.Marker` | `folium.Marker(location=[lat, lon], popup=, icon=)` | Pin | With `Icon(color='red')`, `.add_to(m)` |
| `folium.Icon` | `folium.Icon(color='red')` | Style marker | Red pin |
| `folium.Popup` | `folium.Popup("Additional Info")` | Rollover box | `.add_child(...)` |
| `folium.LayerControl` | `folium.LayerControl().add_to(m)` | Toggle control | Added last |

## 10. Program

```python
import folium
import pandas as pd

# Load your dataset
data = pd.read_csv("your_data.csv")

# Create a map centered on a specific location
m = folium.Map(location=[45.523, -122.675], zoom_start=13)

# Perform analysis: group by and count data points in each location
location_data = data.groupby(['lat', 'lon']).count()

# Add markers to the map for each location
for i in range(0, len(location_data)):
    folium.Marker(
        location=[location_data.iloc[i].name[0],
                  location_data.iloc[i].name[1]],
        popup=f'Count: {location_data.iloc[i][0]}',
        icon=folium.Icon(color='red')
    ).add_to(m)

# Add a mouse rollover effect with additional information
for i in range(0, len(location_data)):
    folium.Marker(
        location=[location_data.iloc[i].name[0],
                  location_data.iloc[i].name[1]],
        popup=f'Count: {location_data.iloc[i][0]}',
        icon=folium.Icon(color='red')
    ).add_child(folium.Popup("Additional Info")).add_to(m)

# Add a button to toggle marker visibility
folium.LayerControl().add_to(m)

# Display the map
m
```

> [!tip]
> In the exam you may merge the two loops into one marker with a combined popup to avoid duplicate pins.

## 11. Code Explanation — Line by Line

- Imports: folium for map, pandas for CSV.
- `read_csv`: loads lat/lon data.
- `Map(...)`: centers at [45.523, −122.675], zoom 13.
- `groupby(['lat', 'lon']).count()`: index becomes (lat, lon); values are counts.
- `range/len`: iterates each unique location.
- `iloc[i].name[0/1]`: lat/lon from MultiIndex; `iloc[i][0]`: first count column.
- First Marker: red icon + `Count:` popup, added to map.
- Second loop: attaches the `Additional Info` popup (source pattern).
- `LayerControl`: toggle UI.
- `m`: displays the interactive map (Jupyter); `m.save('map.html')` saves it (**Additional Concept**).

## 12. Expected Output

- Interactive map centered on the given coordinates.
- Red markers at each grouped lat/lon.
- Mouse rollover/click → popup `Count: N` and `Additional Info`.
- LayerControl toggle button; zoom/pan user interaction.

## 13. Result

Thus, the program to perform data analysis and representation on a map using various map datasets with mouse rollover effect, user interaction, etc. is written and executed successfully.

## 14. Viva Questions

**Basic Viva Questions**

Q1. What is Folium?
Answer: Python library for interactive Leaflet maps.

Q2. How do you create a map?
Answer: `folium.Map(location=[lat, lon], zoom_start=13)`.

Q3. How do you load the data?
Answer: `pd.read_csv("your_data.csv")`.

Q4. Which columns are needed?
Answer: lat, lon.

Q5. What is a Marker?
Answer: A pin at a location.

Q6. What is a Popup?
Answer: A rollover info box.

Q7. What marker colour is used?
Answer: Red via `folium.Icon(color='red')`.

Q8. What is LayerControl?
Answer: A toggle button for layers.

Q9. How do you display the map?
Answer: Show `m` (or save to HTML).

Q10. What is groupby-count?
Answer: Counts rows per lat/lon.

**Intermediate Viva Questions**

Q1. Why group by lat/lon?
Answer: Collapses duplicates to one marker with a count.

Q2. What is `iloc[i].name`?
Answer: MultiIndex tuple (lat, lon).

Q3. What is `iloc[i][0]`?
Answer: Count value in the first column.

Q4. add_to vs add_child?
Answer: add_to attaches to the map; add_child attaches a popup to a marker.

Q5. Why loop with range(len)?
Answer: To index each unique location.

Q6. What is the location order?
Answer: [lat, lon].

Q7. What does zoom_start do?
Answer: Higher value = closer view.

Q8. What is the popup content?
Answer: `Count: X` plus Additional Info.

Q9. What if the CSV lacks lat?
Answer: KeyError.

Q10. Why center [45.523, −122.675]?
Answer: Source default center.

**Advanced Viva Questions**

Q1. Do the two loops create duplicate markers?
Answer: Yes; in practice merge into one loop.

Q2. How to handle large data? (**Additional Concept**)
Answer: Use MarkerCluster / FastMarkerCluster.

Q3. Can you use custom tiles? (**Additional Concept**)
Answer: Yes, e.g. `tiles='Stamen Terrain'`.

Q4. How do you save the map? (**Additional Concept**)
Answer: `m.save('map.html')`.

Q5. Does LayerControl need named layers? (**Additional Concept**)
Answer: Needs TileLayers/FeatureGroups to be fully useful.

**Code-Based Viva Questions**

Q1. What does `folium.Map(location=[45.523, -122.675], zoom_start=13)` do?
Answer: Creates a base map centered there.

Q2. What does `data.groupby(['lat', 'lon']).count()` return?
Answer: DataFrame indexed by (lat, lon) with counts.

Q3. What does `folium.Icon(color='red')` do?
Answer: Styles the marker red.

Q4. What does `folium.LayerControl().add_to(m)` do?
Answer: Adds the toggle control.

**Output-Based Viva Questions**

Q1. What appears on marker hover?
Answer: Count popup plus Additional Info.

Q2. Why would no markers be visible?
Answer: Forgot add_to or wrong lat/lon.

Q3. Where does LayerControl appear?
Answer: As a layer toggle button on the map.

## 15. Most Important Viva Questions

- Must Know: Map syntax; groupby-count; Marker + popup; LayerControl; display `m`.
- Important: iloc name/count access; red icon; lat/lon order.
- Extra: Merging loops; saving to HTML; clustering.

## 16. Common Errors and Troubleshooting

| Error/Problem | Possible Cause | Solution |
|---|---|---|
| `ModuleNotFoundError: folium` | Not installed | `pip install folium` |
| `FileNotFoundError` | Wrong CSV path | Fix `"your_data.csv"` path |
| `KeyError: 'lat'` | Column name mismatch | Check header; rename to lat/lon |
| Blank map / no markers | Missing `add_to(m)` | Add `.add_to(m)` |
| Popup not showing | Missing popup/add_child | Add `popup=` or `Popup` child |

## 17. Common Mistakes in Practical Exam

- Swapping lat/lon order.
- Forgetting `add_to(m)`.
- Using wrong column names.
- Forgetting the LayerControl line.
- Writing two markers per point without explanation.

## 18. Practical Exam Questions

1. Create a map centered at [45.523, −122.675], zoom 13.
Answer: `folium.Map(...)`.
2. Load CSV and count per location.
Answer: `groupby(['lat', 'lon']).count()`.
3. Add a red marker with count popup.
Answer: `Marker(..., Icon(color='red')).add_to(m)`.
4. Add rollover Additional Info.
Answer: `add_child(folium.Popup(...))`.
5. Add a toggle button.
Answer: `LayerControl().add_to(m)`.
6. Display the map.
Answer: `m`.
7. How do you get lat from grouped data?
Answer: `iloc[i].name[0]`.
8. How do you get the count?
Answer: `iloc[i][0]`.

## 19. 30-Second Explanation

This experiment loads a CSV, centers a folium map, groups by lat and lon with counts, adds red markers with Count popups plus Additional Info, adds LayerControl, and displays the interactive map.

## 20. One-Minute Explanation

I import folium and pandas, read your_data.csv, create a map at [45.523, −122.675] zoom 13, group by lat and lon to get per-location counts, loop markers using iloc name for coordinates and the first column for the count with a red icon and Count popup plus Additional Info popup, add the LayerControl toggle, then show m for pan, zoom and rollover interaction.

## 21. Last-Minute Revision

- Map([45.523, −122.675], 13).
- groupby lat/lon → count.
- iloc name[0/1] = coords, [0] = count.
- Red Marker + Count popup + Additional Info.
- LayerControl + display m.

# Experiment 7 — Cartographic Visualization for Multiple Datasets

## 1. Aim

To build cartographic visualization for multiple datasets involving various countries of the world, states and districts in India, etc.

## 2. What You Must Know Before This Experiment

- Python with Pandas for collecting/cleaning data
- Folium or Plotly for mapping
- Shapefiles/GeoJSON for country/state/district boundaries
- Matplotlib/Seaborn for image export, Plotly for interactive embed

## 3. Core Concepts

### Cartographic Visualization

**Definition:** Map-based representation of data using geographic boundaries.

**Purpose:** Show spatial patterns across countries/states/districts.

**Example:** Country-wise values coloured on a world map.

**Exam Point:** Cartographic = data + geography + boundaries.

### Geographic Datasets

**Definition:** Data linked to locations (country/state/district names or codes).

**Purpose:** Input for overlay on the map.

**Example:** Countries of the world; states/districts of India.

**Exam Point:** Keys must match boundary keys for the join.

### Boundaries / Shapefiles / GeoJSON

**Definition:** Files defining polygon borders for mapping.

**Purpose:** Draw countries/states/districts.

**Syntax:**

```python
geo_data = "india_states.geojson"  # Additional Concept
```

**Example:** World countries GeoJSON, India states shapefile.

**Exam Point:** Without GeoJSON/shapefile only points can be plotted, not choropleths.

### Choropleth Maps

**Definition:** Areas coloured by data value.

**Purpose:** Compare regions visually.

**Syntax:**

```python
folium.Choropleth(geo_data, data, columns=[key, val], key_on=..., fill_color=..., legend_name=...)
```

**Example:** Darker colour = higher value.

**Exam Point:** Core output of Experiment 7.

### Styling (colours, labels, hover-over text)

**Definition:** Visual encoding plus interactivity.

**Purpose:** Readability and inspection.

**Example:** Hover shows state name + value.

**Exam Point:** Mention all three: colours, labels, hover-over text.

### Interactive Maps vs Static Export

**Definition:** Interactive = zoom/hover/embed; Static = Matplotlib/Seaborn image.

**Purpose:** Exploration vs report inclusion.

**Example:** Plotly interactive embed; Matplotlib PNG (**Additional Concept** for exact calls).

**Exam Point:** Source specifies both export modes.

## 4. Important Definitions

| Term | Definition | Why Important |
|---|---|---|
| Cartographic visualization | Visualizing data on maps | Shows spatial distribution |
| Geographic dataset | Location-linked data | Basis for mapping |
| Boundary | Border polygon of a region | Defines where to colour |
| Shapefile / GeoJSON | Standard boundary file formats | Required for choropleth |
| Choropleth map | Colour-shaded regions by value | Main output |
| Styling | Colours, labels, hover-over text | Interpretation + viva |
| Interactive map | Zoomable, hoverable map (Folium/Plotly) | Exploration |
| Export | Save as image or interactive embed | Submission/report |

## 5. Complete Workflow

```mermaid
flowchart TD
    A[Collect/Clean Data with Pandas] --> B[Map Data with Folium or Plotly + GeoJSON/Shapefile]
    B --> C[Style Map: Colors, Labels, Hover Text]
    C --> D[Export: Image or Interactive Embed]
```

## 6. Algorithm

1. Collecting and cleaning the data: use Pandas to import/manipulate data; remove missing values; ensure correct format.
2. Mapping the data: use Folium or Plotly to create the map and overlay data; use shapefiles for country/state/district boundaries.
3. Styling the map: change colours, add labels, create interactive elements such as hover-over text.
4. Exporting the map: save as image (Matplotlib/Seaborn) or interactive map for embedding (Plotly).

## 7. Detailed Procedure

| Step | What to do | Why required | Function | Expected effect |
|---|---|---|---|---|
| 1 | Collect/clean with Pandas, remove missing values, correct format | Choropleth fails on NaN/mismatched keys | `dropna()` | Clean frame matched to GeoJSON keys |
| 2 | Load boundaries (GeoJSON/shapefile) + overlay with Folium/Plotly | Draw regions | `folium.Choropleth()` | Base map with data join |
| 3 | Style: colours, labels, hover-over text | Interpret values | `fill_color, legend, tooltip` | Readable interactive map |
| 4 | Export: image or interactive embed | Report/submit | savefig / write_html (**Additional Concept**) | PNG image or HTML embed |

> [!tip]
> Exam line: Clean → Join to GeoJSON → Choropleth → Style → Export.

## 8. Important Python Libraries

| Library | Import | Purpose |
|---|---|---|
| Pandas | `import pandas as pd` | Collect/clean, remove missing values, correct format |
| Folium | `import folium` | Interactive map + `folium.Choropleth()` |
| Plotly | `import plotly.express as px` | Interactive map + embed |
| Matplotlib / Seaborn | `import matplotlib.pyplot as plt` | Export static image |

## 9. Important Functions

| Function | Syntax | Purpose | Example |
|---|---|---|---|
| `DataFrame.dropna` | `df.dropna()` | Remove missing values | `df = df.dropna()` |
| `folium.Map` | `folium.Map(location=[lat, lon], zoom_start=4)` | Base map (**Additional Concept**) | `m = folium.Map(location=[22, 78], zoom_start=4)` |
| `folium.Choropleth()` | `folium.Choropleth(geo_data, data, columns=[key, val], key_on, fill_color, legend_name)` | Colour regions by value | See Program |
| `plotly.express.choropleth` | `px.choropleth(df, locations, color)` | Alternative interactive map (**Additional Concept**) | `px.choropleth(df, locations="state", color="value")` |

## 10. Program

> [!warning]
> [SOURCE CODE INCOMPLETE — VERIFY AGAINST LAB RECORD] No program code in the source for Experiment 7. Below is a minimal illustrative pattern only.

```python
# Additional Concept — typical pattern, NOT from lab record
import pandas as pd
import folium

df = pd.read_csv("data.csv").dropna()  # collect/clean

m = folium.Map(location=[22, 78], zoom_start=4)
folium.Choropleth(
    geo_data="india_states.geojson",
    data=df,
    columns=["State", "Value"],
    key_on="feature.properties.NAME",
    fill_color="YlOrRd",
    legend_name="Value by State"
).add_to(m)
m.save("map.html")  # export interactive
```

## 11. Code Explanation — Line by Line

- `read_csv + dropna()` — Algorithm Step 1: collect/clean, remove missing values.
- `folium.Map(...)` — creates the base map (**Additional Concept**).
- `folium.Choropleth(...)` — Step 2: joins data to GeoJSON boundaries and colours regions; `geo_data` = boundaries, `data + columns` = overlay, `key_on` = join key, `fill_color/legend_name` = styling.
- `m.save("map.html")` — Step 4: export interactive embed.

## 12. Expected Output

Choropleth/interactive map: world countries or India states/districts shaded by value with a legend; hover-over text shows region name + value; zoom/pan enabled. Static variant: Matplotlib/Seaborn image of the same map.

## 13. Result

Thus the given program to build cartographic visualization for multiple datasets involving various countries of the world, states and districts in India has been executed successfully.

## 14. Viva Questions

**Basic Viva Questions**

Q1. What is cartographic visualization?
Answer: Map-based display of data using geographic boundaries.

Q2. Which datasets are used in Experiment 7?
Answer: Countries of the world, states/districts of India.

Q3. Why clean the data?
Answer: Missing/wrong format breaks the map join.

Q4. What does Pandas do here?
Answer: Collects/cleans data, removes missing values, corrects format.

Q5. What is a GeoJSON/shapefile?
Answer: A boundary file with region polygons.

Q6. What is a choropleth map?
Answer: Regions coloured by data value.

Q7. What is the role of Folium or Plotly?
Answer: Creates the overlay plus interactive map.

Q8. What styling is used?
Answer: Colours, labels, hover-over text.

Q9. What are the export options?
Answer: Matplotlib/Seaborn image or Plotly interactive embed.

Q10. What is the result of Experiment 7?
Answer: Executed successfully.

**Intermediate Viva Questions**

Q1. Why must data keys match GeoJSON keys?
Answer: Otherwise regions do not join or colour.

Q2. What is the role of `folium.Choropleth()`?
Answer: Joins data to `geo_data` and colours polygons.

Q3. What is `geo_data`?
Answer: The shapefile/GeoJSON boundaries.

Q4. What is `key_on`? (**Additional Concept**)
Answer: Path to the GeoJSON property used for the join.

Q5. What is an overlay?
Answer: Plotting data on top of base map/boundaries.

Q6. Choropleth vs marker map? (**Additional Concept**)
Answer: Choropleth shades areas; markers show points.

Q7. Why hover-over text?
Answer: Inspects exact region values without a table.

Q8. What is the effect of missing values?
Answer: Blank/wrong colours; hence `dropna()`.

Q9. Static vs interactive export?
Answer: Image for reports; embed for interaction.

Q10. Which boundaries apply to India?
Answer: States/districts polygons.

**Advanced Viva Questions**

Q1. What if GeoJSON projection mismatches? (**Additional Concept**)
Answer: Reproject or use the correct GeoJSON; check CRS.

Q2. How do you handle large GeoJSON? (**Additional Concept**)
Answer: Simplify polygons for speed.

Q3. How do you choose a colour scale? (**Additional Concept**)
Answer: Sequential for magnitude; diverging for deviation.

Q4. How do you validate a choropleth?
Answer: Spot-check hover values against the DataFrame.

Q5. Folium vs Plotly choice?
Answer: Folium for Leaflet maps; Plotly for embed/figures; both allowed by the algorithm.

**Code-Based Viva Questions**

Q1. What does `df.dropna()` do?
Answer: Removes missing values.

Q2. What does `folium.Choropleth(geo_data=..., data=..., columns=...)` do?
Answer: Binds data columns to boundaries for colouring.

Q3. What is `key_on`?
Answer: The GeoJSON feature key for matching the data key.

Q4. What does `m.save("map.html")` do? (**Additional Concept**)
Answer: Exports the interactive map.

**Output-Based Viva Questions**

Q1. What do darker colours mean?
Answer: Higher values (per legend/scale).

Q2. What does hover show?
Answer: Region label plus data value.

Q3. What proves success?
Answer: All boundaries rendered, legend present, no blank regions from key mismatch.

## 15. Most Important Viva Questions

- Must Know: Define choropleth; role of shapefiles/GeoJSON; `folium.Choropleth()` role; 4 algorithm steps; styling elements.
- Important: Why remove missing values; static vs interactive export; key matching.
- Extra: Colour-scale choice; GeoJSON simplification (**Additional Concept**).

## 16. Common Errors and Troubleshooting

| Error/Problem | Possible Cause | Solution |
|---|---|---|
| Blank/grey regions | Data keys ≠ GeoJSON `key_on` | Correct format, match case/spelling |
| `ValueError` / `KeyError` on columns | Wrong `columns=[key, val]` | Pass existing key + value columns |
| Map not displaying | Wrong GeoJSON path | Fix path; save/open HTML |
| NaN colours | Missing values not removed | `df.dropna()` before mapping |
| Heavy/slow map (**Additional Concept**) | Large GeoJSON | Simplify geometry |

## 17. Common Mistakes in Practical Exam

- Skipping `dropna()`/format correction.
- Mismatched join keys between data and GeoJSON.
- Explaining only Folium and forgetting Plotly/export alternative.
- Omitting styling (colours, labels, hover-over text) in the answer.
- Describing GeoJSON output without mentioning boundaries.

## 18. Practical Exam Questions

1. List the Experiment 7 algorithm steps.
Answer: Clean with Pandas → Map with Folium/Plotly + GeoJSON → Style → Export.
2. What boundaries are needed?
Answer: Countries/states/districts shapefiles or GeoJSON.
3. What is the role of `folium.Choropleth()`?
Answer: Colours boundary polygons by data value.
4. What styling do you apply?
Answer: Colours, labels, hover-over text.
5. How do you export?
Answer: Matplotlib/Seaborn image or Plotly interactive embed.
6. Why remove missing values?
Answer: Prevents blank join/colour errors.
7. Describe the expected map.
Answer: Shaded regions + legend + hover values.

## 19. 30-Second Explanation

This experiment cleans geographic data with Pandas, joins it to country and state GeoJSON boundaries using Folium or Plotly Choropleth, styles colours, labels and hover text, and exports an image or interactive map.

## 20. One-Minute Explanation

Experiment 7 is cartographic visualization for world countries and India states and districts. First Pandas collects and cleans data by removing missing values and correcting format. Then Folium or Plotly overlays data on shapefile or GeoJSON boundaries using `folium.Choropleth()` to colour regions. Styling adds colours, labels and hover-over text for reading. Finally the map is exported as a Matplotlib or Seaborn image or a Plotly interactive embed — an interactive choropleth with legend and hover values.

## 21. Last-Minute Revision

- Steps: Clean → Choropleth + GeoJSON → Style → Export.
- `folium.Choropleth()` = data + boundaries join.
- Styling = colours, labels, hover-over text.
- Export = image OR interactive embed.
- Key failure = key mismatch + missing values.

# Experiment 8 — EDA on Wine Quality Dataset

## 1. Aim

To perform EDA on Wine Quality dataset.

## 2. What You Must Know Before This Experiment

- Python, Pandas, Matplotlib (**Additional Concept**)
- Wine Quality dataset (CSV)
- `head()`, `describe()`, `hist()`, scatter matrix

## 3. Core Concepts

### Dataset / Features

**Definition:** Wine Quality rows are wine samples; columns are features (e.g. acidity, sugar, pH, alcohol, quality — names **Additional Concept**).

**Purpose:** Input for EDA.

**Syntax:**

```python
pd.read_csv("winequality.csv")  # Additional Concept
```

**Example:** First 5 rows via `head()`.

**Exam Point:** Features = columns; EDA finds distributions and relationships.

### Descriptive Statistics / describe()

**Definition:** Summary: count, mean, std, min, quartiles, max.

**Purpose:** Spots scale, spread, outliers, missing counts.

**Syntax:**

```python
data.describe()
```

**Example:** Mean alcohol, max pH.

**Exam Point:** Always run before plots.

### head()

**Definition:** Shows the first 5 rows.

**Purpose:** Verifies load, columns, formats.

**Syntax:**

```python
data.head()
```

**Exam Point:** Algorithm Step 3.

### Histogram / hist() / Distribution

**Definition:** Frequency of values per feature.

**Purpose:** Shape, skew and outliers per feature.

**Syntax:**

```python
data.hist()
```

**Exam Point:** One histogram per feature distribution.

### Scatter Matrix / Feature Relationships

**Definition:** Grid of pairwise scatter plots.

**Purpose:** Reveals correlation, clusters, redundancy.

**Syntax:**

```python
pd.plotting.scatter_matrix(data)
```

**Example:** Alcohol vs quality trend.

**Exam Point:** Core tool for feature relationships.

How the histogram and scatter matrix help EDA: the histogram shows each feature's distribution shape, skew and outliers; the scatter matrix shows how features vary together (correlation/clusters).

## 4. Important Definitions

| Term | Definition | Why Important |
|---|---|---|
| EDA | Explore data via stats + visuals before modelling | Finds patterns/issues |
| Feature | Dataset column/variable | Unit of histogram/scatter |
| Descriptive statistics | `describe()` summary | Scale/spread/outliers |
| Distribution | Spread/shape of a feature | Histogram shows it |
| Histogram (`hist()`) | Binned frequency plot | Per-feature distribution |
| Scatter matrix | All pairwise scatter plots | Feature relationships |
| `head()` | First 5 rows | Load check |

## 5. Complete Workflow

```mermaid
flowchart TD
    A[Install Packages] --> B[Load Wine Quality Dataset]
    B --> C[Print First 5 Rows: head]
    C --> D[Histogram per Feature: hist]
    D --> E[Scatter Matrix for Relationships]
```

## 6. Algorithm

1. Install the necessary packages.
2. Load the wine quality dataset.
3. Print the first 5 rows of the data.
4. Create histogram to visualize the distribution of each feature.
5. Create a scatter matrix to visualize the relationship between the features.

## 7. Detailed Procedure

| Step | What to do | Why required | Function | Expected effect |
|---|---|---|---|---|
| 1 | Install packages (pandas, matplotlib) | Enable load/plot | `pip install` | Imports succeed |
| 2 | Load wine quality dataset | Get data | `pd.read_csv()` (**Additional Concept**) | DataFrame ready |
| 3 | Print first 5 rows | Verify columns/format | `data.head()` | 5-row preview |
| 4 | Histogram per feature | See distribution/skew/outliers | `data.hist()` | Grid of histograms |
| 5 | Scatter matrix | See feature relationships | `pd.plotting.scatter_matrix(data)` | Pairwise scatter grid |

> [!tip]
> Exam line: Load → `head()` → `describe()` → `hist()` → `scatter_matrix()`.

## 8. Important Python Libraries

| Library | Import | Purpose |
|---|---|---|
| Pandas | `import pandas as pd` | Load dataset, `head()`, `describe()`, `hist()`, scatter matrix |
| Matplotlib | `import matplotlib.pyplot as plt` | Renders histograms + scatter matrix (**Additional Concept**) |
| NumPy | `import numpy as np` | Underlying stats support (**Additional Concept**) |

## 9. Important Functions

| Function | Syntax | Purpose | Example |
|---|---|---|---|
| `data.head()` | `data.head()` | Print first 5 rows | `data.head()` |
| `data.describe()` | `data.describe()` | Descriptive statistics | `data.describe()` |
| `data.hist()` | `data.hist()` | Histogram per feature | `data.hist()` |
| `pd.plotting.scatter_matrix()` | `pd.plotting.scatter_matrix(data)` | Scatter matrix | `pd.plotting.scatter_matrix(data)` |

## 10. Program

> [!warning]
> [SOURCE CODE INCOMPLETE — VERIFY AGAINST LAB RECORD] No program in the source for Experiment 8. Below is a minimal illustrative pattern only.

```python
# Additional Concept — typical pattern, NOT from lab record
import pandas as pd

data = pd.read_csv("winequality.csv")
print(data.head())      # first 5 rows (Step 3)
print(data.describe())  # descriptive statistics
data.hist()             # histogram per feature (Step 4)
pd.plotting.scatter_matrix(data)  # feature relationships (Step 5)
```

## 11. Code Explanation — Line by Line

- `pd.read_csv(...)` — loads the wine quality dataset (Step 2; **Additional Concept**).
- `data.head()` — prints first 5 rows (Step 3); checks columns/format.
- `data.describe()` — count/mean/std/min/max; finds scale and outliers.
- `data.hist()` — histogram per feature (Step 4); shows distribution shape.
- `pd.plotting.scatter_matrix(data)` — scatter matrix (Step 5); shows pairwise relationships.

## 12. Expected Output

- `head()` table: first 5 wine rows with feature columns.
- `describe()` table: count, mean, std, min, 25/50/75%, max per feature (**Additional Concept**: include as descriptive statistics output).
- Histograms: one per feature showing distribution and skew.
- Scatter matrix: grid of scatter plots showing correlations/clusters; diagonal often histograms (**Additional Concept**).

## 13. Result

Thus the given program to perform EDA on Wine Quality dataset is executed successfully.

## 14. Viva Questions

**Basic Viva Questions**

Q1. Which dataset is used?
Answer: Wine Quality dataset.

Q2. What is a feature?
Answer: A dataset column/variable.

Q3. What does `head()` do?
Answer: Prints the first 5 rows.

Q4. What does `describe()` do?
Answer: Gives a descriptive statistics summary.

Q5. What does `hist()` do?
Answer: Draws a histogram per feature distribution.

Q6. What is a distribution?
Answer: The spread/shape of feature values.

Q7. What is a scatter matrix?
Answer: A grid of pairwise scatter plots.

Q8. Which function draws the scatter matrix?
Answer: `pd.plotting.scatter_matrix()`.

Q9. How does a histogram help EDA?
Answer: Shows shape, skew and outliers.

Q10. How does a scatter matrix help?
Answer: Shows feature relationships and correlations.

**Intermediate Viva Questions**

Q1. Why run `describe()` before plots?
Answer: To know scale, spread and outliers for interpretation.

Q2. What stats are in `describe()`?
Answer: Count, mean, std, min, quartiles, max.

Q3. How do you spot an outlier via histogram?
Answer: Isolated bars far from the bulk.

Q4. How do you spot correlation in a scatter matrix?
Answer: Linear/diagonal cloud means relation.

Q5. Why a per-feature histogram?
Answer: Each feature has a different scale and shape.

Q6. `data.hist()` vs a single histogram?
Answer: `data.hist()` covers all features at once.

Q7. What is a feature relationship?
Answer: How two features vary together.

Q8. Which function loads the data? (**Additional Concept**)
Answer: `pd.read_csv()`.

Q9. What if the dataset has missing values? (**Additional Concept**)
Answer: Clean with `dropna()` first.

Q10. What is the result statement?
Answer: Executed successfully.

**Advanced Viva Questions**

Q1. When is a scatter matrix costly? (**Additional Concept**)
Answer: With many features → large grid; select a subset.

Q2. Histogram vs KDE? (**Additional Concept**)
Answer: Histogram shows binned counts; KDE a smooth curve.

Q3. How does EDA guide modelling? (**Additional Concept**)
Answer: Selects correlated features; handles skew/outliers.

Q4. How do you handle categorical quality? (**Additional Concept**)
Answer: Group or colour by quality.

Q5. What are the limitations of `describe()`?
Answer: No shape or multimodality info; needs plots.

**Code-Based Viva Questions**

Q1. `data.head()` vs `data.head(10)`?
Answer: First 5 vs first 10 rows.

Q2. What is the output of `data.describe()`?
Answer: A stats table per column.

Q3. What is the output of `data.hist()`?
Answer: Histograms per feature.

Q4. What is the output of `pd.plotting.scatter_matrix(data)`?
Answer: A pairwise scatter grid.

**Output-Based Viva Questions**

Q1. What does the `head()` table prove?
Answer: Correct load with visible columns.

Q2. What do the histograms reveal?
Answer: Distribution, skew and outliers per feature.

Q3. What does the scatter matrix reveal?
Answer: Which features correlate or cluster.

## 15. Most Important Viva Questions

- Must Know: `head()`/`describe()`/`hist()`/`scatter_matrix()` purpose + syntax; histogram vs scatter matrix help.
- Important: Descriptive statistics contents; distribution meaning; feature relationships.
- Extra: Cost with many features; EDA-to-model link (**Additional Concept**).

## 16. Common Errors and Troubleshooting

| Error/Problem | Possible Cause | Solution |
|---|---|---|
| `FileNotFoundError` | Wrong CSV path | Fix path/name |
| `ImportError: matplotlib` | Packages not installed | Install packages (Step 1) |
| Blank/overlapping plots | Too many features, small figure | Set `figsize`, select subset (**Additional Concept**) |
| `AttributeError` on hist/scatter_matrix | Not a DataFrame / wrong import | Check `type(data)`, `import pandas as pd` |

## 17. Common Mistakes in Practical Exam

- Confusing `head()` (rows preview) with `describe()` (stats).
- Writing `data.hist` without `()` — no plot.
- Forgetting the full path `pd.plotting.scatter_matrix`.
- Describing only one plot and omitting the other.
- Not linking plots to EDA purpose (distribution vs relationships).

## 18. Practical Exam Questions

1. Print the first 5 rows.
Answer: `data.head()`.
2. Get descriptive statistics.
Answer: `data.describe()`.
3. Plot per-feature distribution.
Answer: `data.hist()`.
4. Show feature relationships.
Answer: `pd.plotting.scatter_matrix(data)`.
5. How does a histogram help EDA?
Answer: Reveals shape, skew and outliers per feature.
6. How does a scatter matrix help?
Answer: Reveals pairwise correlation and clusters.
7. List the algorithm steps.
Answer: Install → Load → head → hist → scatter matrix.

## 19. 30-Second Explanation

This experiment loads Wine Quality data, checks the first 5 rows with head and stats with describe, plots per-feature histograms with hist for distributions, and a scatter matrix for feature relationships.

## 20. One-Minute Explanation

Experiment 8 is EDA on Wine Quality. After installing packages and loading the dataset, `head()` prints the first 5 rows to verify features. `describe()` gives descriptive statistics for scale and spread. `data.hist()` draws a histogram per feature to see distribution, skew and outliers. `pd.plotting.scatter_matrix()` draws pairwise scatters to see feature relationships and correlations.

## 21. Last-Minute Revision

- `head()` = first 5 rows; `describe()` = stats.
- `hist()` = distribution per feature.
- `scatter_matrix()` = relationships.
- Histogram → shape/outliers; Matrix → correlation.
- Steps: Install → Load → head → hist → scatter matrix.

# Experiment 9 — EDA and Visualization Case Study (Date–Price)

## 1. Aim

To use a case study on a dataset and apply the various EDA and visualization techniques and present an analysis report.

## 2. What You Must Know Before This Experiment

- Python: datetime, math, pandas, random, radar, Faker, matplotlib
- Concepts: DataFrame, `to_datetime`, `groupby`, `mean`, `plot`

## 3. Core Concepts

### Synthetic Date–Price Dataset

**Definition:** Generated `Date` + `Price` columns for August 2019.

**Purpose:** Case-study input for EDA.

**Syntax:**

```python
pd.DataFrame(listdata, columns=['Date', 'Price'])
```

**Example:** `2019-08-01, 999.5989`.

**Exam Point:** `generateData(n)` builds it with `radar.random_datetime` + `random.uniform(900, 1000)`.

### pd.to_datetime()

**Definition:** Converts string dates to datetime type.

**Purpose:** Enables sorting, grouping and plotting by time.

**Syntax:**

```python
pd.to_datetime(df['Date'], format='%Y-%m-%d')
```

**Example:** `"2019-08-01"` → `2019-08-01 00:00:00`.

**Exam Point:** Must convert before `groupby(by='Date')`.

### groupby() + mean()

**Definition:** Groups rows by date and averages price.

**Purpose:** One daily mean price despite duplicate random dates.

**Syntax:**

```python
df.groupby(by='Date').mean()
```

**Example:** Multiple 2019-08-05 prices → single mean.

**Exam Point:** Handles repeated dates from random generation.

### plt.plot() / Line Plot

**Definition:** Plots daily mean price vs date.

**Purpose:** Shows trend/volatility over August 2019.

**Syntax:**

```python
plt.plot(df)
plt.rcParams['figure.figsize'] = (14, 10)
```

**Example:** X = Date, Y = Price ~900–1000.

**Exam Point:** Final graph for the analysis report.

### Analysis Report

**Definition:** Written inference from table + plot.

**Purpose:** Presents findings (range, trend, highs/lows).

**Example:** Price stayed 900–1000; peak ~999 in early August.

**Exam Point:** Viva asks what information is extractable.

## 4. Important Definitions

| Term | Definition | Why Important |
|---|---|---|
| `pd.to_datetime()` | Parse strings to datetime | Time grouping/plotting |
| `groupby(by='Date')` | Group rows by date | Collapse duplicates |
| `mean()` | Average price per date | Daily representative price |
| `plt.plot()` | Line plot of DataFrame | Trend visualization |
| `radar.random_datetime()` | Random datetime in range | Generate Date column |
| `random.uniform(900, 1000)` | Random price 900–1000 | Generate Price column |
| Analysis report | Inference from table + graph | Case-study deliverable |

## 5. Complete Workflow

```mermaid
flowchart TD
    A[Fix Start/End Date: 2019-08-01 to 2019-08-30] --> B[Generate Price per Date: radar + uniform]
    B --> C[List Data by Columns: DataFrame Date,Price]
    C --> D[Convert Date + Group by Date + Mean]
    D --> E[Display Data + Show Plot + Report]
```

## 6. Algorithm

1. Install the necessary packages.
2. Create a dataset of date and price.
3. Fix the start date and end date.
4. Generate a price corresponding to the dates.
5. List the data by columns.
6. Group the columns by date.
7. Display the data.
8. Show the plot.
9. Present an analysis report.

## 7. Detailed Procedure

| Step | What to do | Why required | Function | Expected effect |
|---|---|---|---|---|
| 1 | Install/import datetime, math, pandas, random, radar, Faker, matplotlib | Dependencies | `import ...` | No ImportError |
| 2–3 | Fix start `datetime(2019, 8, 1)` / end `datetime(2019, 8, 30)` | Bound generation window | `datetime(...)` | Defined range |
| 4 | Loop: `radar.random_datetime(...)` + `round(random.uniform(900, 1000), 4)` | Synthetic Date/Price | `radar.random_datetime`, `random.uniform` | Random rows |
| 5 | `pd.DataFrame(listdata, columns=['Date', 'Price'])` | Columnar data | `pd.DataFrame` | Date–Price table |
| 6 | `pd.to_datetime(..., format='%Y-%m-%d')` then `groupby(by='Date').mean()` | Daily mean | `to_datetime`, `groupby`, `mean` | One row per date |
| 7–8 | Display + `plt.plot(df)` with figsize (14, 10) | Visualize trend | `plt.plot` | Line plot Aug 2019 |
| 9 | Present analysis report | Conclude | N/A | Range/trend/peak statements |

> [!tip]
> Key exam sequence: `to_datetime` → `groupby` → `mean` → `plot`.

## 8. Important Python Libraries

| Library | Import | Purpose |
|---|---|---|
| datetime | `import datetime` | Fix start/end dates |
| math | `import math` | Imported per source (supporting) |
| pandas | `import pandas as pd` | DataFrame, `to_datetime`, `groupby`, `mean` |
| random | `import random` | `uniform(900, 1000)` price generation |
| radar | `import radar` | `random_datetime()` date generation |
| faker | `from faker import Faker` | Imported per source (`fake = Faker()`) |
| matplotlib | `import matplotlib.pyplot as plt` | rcParams figsize, `plot` |

## 9. Important Functions

| Function | Syntax | Purpose | Example |
|---|---|---|---|
| `radar.random_datetime()` | `radar.random_datetime(start='2019-08-1', stop='2019-08-30')` | Random date in range | `.strftime("%Y-%m-%d")` to string |
| `random.uniform()` | `random.uniform(900, 1000)` | Random price | `round(..., 4)` |
| `pd.DataFrame()` | `pd.DataFrame(listdata, columns=['Date', 'Price'])` | Build table | Date–Price DataFrame |
| `pd.to_datetime()` | `pd.to_datetime(df['Date'], format='%Y-%m-%d')` | String → datetime | Enables groupby/plot |
| `groupby()` | `df.groupby(by='Date')` | Group by date | Collapses duplicate dates |
| `mean()` | `df.groupby(by='Date').mean()` | Daily mean price | One value per date |
| `plt.plot()` | `plt.plot(df)` | Line plot | Daily mean price vs date |

## 10. Program

```python
import datetime
import math
import pandas as pd
import random
import radar
from faker import Faker
import matplotlib.pyplot as plt

fake = Faker()

def generateData(n):
    listdata = []
    start = datetime.datetime(2019, 8, 1)
    end = datetime.datetime(2019, 8, 30)
    delta = end - start
    for _ in range(n):
        date = radar.random_datetime(start='2019-08-1',
                                     stop='2019-08-30').strftime("%Y-%m-%d")
        price = round(random.uniform(900, 1000), 4)
        listdata.append([date, price])
    df = pd.DataFrame(listdata, columns=['Date', 'Price'])
    df['Date'] = pd.to_datetime(df['Date'], format='%Y-%m-%d')
    df = df.groupby(by='Date').mean()
    return df

df = generateData(30)
print(df.head(10))
plt.rcParams['figure.figsize'] = (14, 10)
plt.plot(df)
plt.show()
```

## 11. Code Explanation — Line by Line

- Imports + `fake = Faker()` — required packages per Algorithm Step 1.
- `start = datetime(2019, 8, 1); end = datetime(2019, 8, 30)` — fixes the date window (Step 3).
- `radar.random_datetime(...).strftime("%Y-%m-%d")` — random Date string (Step 4).
- `round(random.uniform(900, 1000), 4)` — Price in 900–1000, 4 decimals (Step 4).
- `pd.DataFrame(listdata, columns=['Date', 'Price'])` — lists data by columns (Step 5).
- `pd.to_datetime(df['Date'], format='%Y-%m-%d')` — converts to datetime for grouping.
- `df.groupby(by='Date').mean()` — groups by date and averages (Step 6); one daily mean.
- `plt.rcParams['figure.figsize'] = (14, 10)` — large readable figure.
- `plt.plot(df)` — shows the plot (Step 8); X = Date, Y = mean Price.

## 12. Expected Output

- Date–Price table: `Date` index (2019-08-01 … 2019-08-10 shown in the lab record) with `Price` ~952–999.
- Line plot: X = Date (Aug 2019), Y = mean Price (900–1000); fluctuating line showing daily movement, highs/lows and overall range; figure 14×10.
- Extractable info: range, peaks/troughs, trend direction, volatility, highest/lowest date.

## 13. Result

Thus the given program to apply the various EDA and visualization techniques and presenting an analysis report has been executed successfully.

## 14. Viva Questions

**Basic Viva Questions**

Q1. What is the aim of Experiment 9?
Answer: Apply EDA/visualization and present an analysis report.

Q2. What are the dataset columns?
Answer: `Date` and `Price`.

Q3. What is the date range?
Answer: 2019-08-01 to 2019-08-30.

Q4. What is the price range?
Answer: `random.uniform(900, 1000)`, rounded to 4 decimals.

Q5. How is Date generated?
Answer: `radar.random_datetime()`.

Q6. How is the DataFrame built?
Answer: `pd.DataFrame(listdata, columns=['Date', 'Price'])`.

Q7. Why `pd.to_datetime()`?
Answer: Converts strings to datetime for grouping/plotting.

Q8. Why `groupby(by='Date')`?
Answer: Combines duplicate random dates.

Q9. Why `mean()`?
Answer: Gives the daily average price.

Q10. How is the trend shown?
Answer: `plt.plot(df)` line plot.

**Intermediate Viva Questions**

Q1. Why group after random generation?
Answer: The same date can repeat; one daily value is needed.

Q2. What does `format='%Y-%m-%d'` do?
Answer: Tells the parser the string layout.

Q3. What does `plt.rcParams['figure.figsize'] = (14, 10)` do?
Answer: Sets a large figure size.

Q4. What are the table contents?
Answer: Date index plus mean Price rows.

Q5. What do the line-plot X/Y show?
Answer: X = Date Aug 2019, Y = daily mean Price.

Q6. What is the role of `Faker()`?
Answer: Imported/instantiated per source; not used for price logic.

Q7. What is the role of `math`/`datetime`?
Answer: Imported per source; `datetime` fixes start/end.

Q8. What if `to_datetime` is skipped?
Answer: Groupby/plot treats dates as strings with wrong order.

Q9. How many rows result?
Answer: Depends on `n` and grouping; duplicates collapse.

Q10. What is the result statement?
Answer: Executed successfully.

**Advanced Viva Questions**

Q1. Why is random data valid for a case study? (**Additional Concept**)
Answer: Demonstrates the full EDA pipeline; not real inference.

Q2. How would you extend the report? (**Additional Concept**)
Answer: Add min/max, volatility, rolling mean.

Q3. How are dates sorted? (**Additional Concept**)
Answer: Datetime index sorts chronologically; `sort_index()` if needed.

Q4. `mean()` vs median for price? (**Additional Concept**)
Answer: Mean per source; median is robust to spikes.

Q5. How do you make it reproducible? (**Additional Concept**)
Answer: `random.seed()`.

**Code-Based Viva Questions**

Q1. What does `radar.random_datetime(start='2019-08-1', stop='2019-08-30').strftime("%Y-%m-%d")` do?
Answer: Generates a random date string in range.

Q2. What does `round(random.uniform(900, 1000), 4)` do?
Answer: Generates a random price 900–1000 with 4 decimals.

Q3. What does `df.groupby(by='Date').mean()` do?
Answer: Computes daily mean price per date.

Q4. What does `plt.plot(df)` do?
Answer: Draws the line plot of daily mean price vs date.

**Output-Based Viva Questions**

Q1. What does the table show?
Answer: Date-indexed daily mean prices ~952–999.

Q2. What does the graph show?
Answer: Fluctuating line in the 900–1000 band over Aug 2019.

Q3. What info is extractable?
Answer: Range, peaks/troughs, trend, volatility, highest/lowest date.

## 15. Most Important Viva Questions

- Must Know: Columns + date range; `to_datetime/groupby/mean/plot` purpose; why group random dates; extractable info from graph.
- Important: Price generation logic; figsize line; table + plot description.
- Extra: Reproducibility via seed; mean vs median (**Additional Concept**).

## 16. Common Errors and Troubleshooting

| Error/Problem | Possible Cause | Solution |
|---|---|---|
| `ModuleNotFoundError: radar/faker` | Packages not installed | `pip install radar faker` (Step 1) |
| ParserError in `to_datetime` | Wrong `format` vs string | Use `format='%Y-%m-%d'` matching `strftime` |
| String-date sorting wrong | Skipped `to_datetime` | Convert before groupby/plot |
| `KeyError: 'Date'` | Column name mismatch | Use exact `['Date', 'Price']` |
| Tiny/unreadable plot | Missing figsize | `plt.rcParams['figure.figsize'] = (14, 10)` |

## 17. Common Mistakes in Practical Exam

- Forgetting `pd.to_datetime()` before `groupby`.
- Writing `groupby('Date')` without `.mean()` — groups but no value.
- Swapping `uniform(900, 1000)` bounds or omitting `round(..., 4)`.
- Using `plt.plot` without calling `plt.plot(df)`.
- Describing the table without mentioning daily mean after grouping.

## 18. Practical Exam Questions

1. Generate Date–Price data for Aug 2019.
Answer: `radar.random_datetime` + `random.uniform(900, 1000)`.
2. Build a DataFrame with columns?
Answer: `pd.DataFrame(listdata, columns=['Date', 'Price'])`.
3. Convert Date strings?
Answer: `pd.to_datetime(df['Date'], format='%Y-%m-%d')`.
4. Get daily mean price?
Answer: `df.groupby(by='Date').mean()`.
5. Plot daily price?
Answer: `plt.plot(df)` with figsize (14, 10).
6. What does the final graph show?
Answer: Daily mean price fluctuation 900–1000 over Aug 2019.
7. What goes in the analysis report?
Answer: Range, highs/lows, trend, volatility from table + plot.

## 19. 30-Second Explanation

This experiment generates random Date–Price data for Aug 2019, builds a DataFrame, converts dates with to_datetime, collapses duplicates with groupby mean, and plots daily mean price with plt.plot for the analysis report.

## 20. One-Minute Explanation

Experiment 9 is an EDA case study on synthetic date–price data. Start and end are fixed to 2019-08-01 and 2019-08-30. Each row uses `radar.random_datetime` for Date and `random.uniform(900, 1000)` for Price. `pd.DataFrame` lists data by Date and Price columns. `pd.to_datetime` converts strings to datetime, then `groupby(by='Date').mean()` gives one daily mean price. `plt.plot(df)` with figsize 14×10 draws the line plot. The table plus graph support the analysis report: price stays 900–1000 with daily ups and downs, peaks and troughs identifiable.

## 21. Last-Minute Revision

- Range: 2019-08-01 → 2019-08-30; Price 900–1000.
- Chain: `DataFrame` → `to_datetime` → `groupby.mean` → `plt.plot`.
- `groupby` needed: random dates repeat.
- Table = daily mean; Plot = line of mean vs date.
- Report = range + trend + high/low + volatility.

# Master Concepts You Must Know

| Concept | Definition |
|---|---|
| Data | Raw facts/values collected for analysis |
| Dataset | Organized collection of data (CSV, mbox, a10, wine quality, date–price) |
| DataFrame | 2-D labeled table with index + columns (Pandas) |
| Series | 1-D labeled array; building block of DataFrame |
| NumPy array (ndarray) | N-dimensional numeric array; supports vectorized math |
| EDA | Exploratory Data Analysis: inspect, clean, visualize to find insights |
| Data cleaning | Fixing missing/wrong values (reindex, fillna, dropna, replace) |
| Missing value | Absent entry, shown as NaN/NaT |
| NaN | Not-a-Number marker for missing numeric data |
| Data filtering | Selecting rows/columns by condition or subset |
| Indexing | Accessing data by position or label |
| Label-based indexing | `loc`: select by index label/column name (end-inclusive) |
| Integer-based indexing | `iloc`: select by integer position (end-exclusive) |
| Visualization | Graphical representation of data (hist, bar, scatter, box, line, map) |
| Histogram | Binned frequency distribution of one numeric column |
| Bar chart | Rectangular bars comparing categories |
| Scatter plot | Unconnected x–y dots showing relationships |
| Box plot | Quartiles + median + outliers, often grouped |
| Time series | Values ordered by time |
| Trend | Long-term direction of a series |
| Seasonality | Repeating periodic (e.g. yearly) pattern |
| Residual | Remainder after trend + seasonal removed |
| Geographic data | Data with lat/lon or region keys |
| Latitude | North–south coordinate |
| Longitude | East–west coordinate |
| Map visualization | Plotting data on an interactive map (markers, popups) |
| Cartographic visualization | Data joined to boundary polygons (choropleth) |
| Choropleth map | Regions shaded by data value |
| Data aggregation | Combining rows (count, mean) via groupby |
| GroupBy | Split-apply-combine by key |
| Descriptive statistics | count/mean/std/min/quartiles/max via `describe()` |

# Master Function Cheat Sheet

| Function | Library | Purpose | Example |
|---|---|---|---|
| `pd.Series` | Pandas | 1-D array | `pd.Series([1, 2])` |
| `pd.DataFrame` | Pandas | 2-D table | `pd.DataFrame([s1, s2])` |
| `pd.read_csv` | Pandas | CSV → DataFrame | `pd.read_csv("IND_data.csv")` |
| `df.head()` | Pandas | First 5 rows | `df.head()` |
| `df.shape` | Pandas | (rows, cols) | `df.shape` |
| `df.info()` | Pandas | Structure, dtypes, non-nulls | `dfs.info()` |
| `df.columns` | Pandas | Column names | `dfs.columns` |
| `df.describe()` | Pandas | Descriptive stats | `data.describe()` |
| `df.iloc` | Pandas | Position indexing | `df.iloc[0:5, :]` |
| `df.loc` | Pandas | Label indexing | `df.loc[:5, "Time period"]` |
| `df.hist()` | Pandas | Histogram(s) | `df['Observation Value'].hist(bins=10)` / `data.hist()` |
| `df.boxplot` | Pandas | Grouped boxplot | `df.boxplot(column='Observation Value', by='Time period')` |
| `df.plot` | Pandas | Bar/line via matplotlib | `df.plot(x="Name", y="Age", kind="bar")` |
| `pd.to_datetime` | Pandas | String → datetime | `pd.to_datetime(df['Date'], format='%Y-%m-%d')` |
| `value_counts()` | Pandas | Frequency table | `dfs['label'].value_counts()` |
| `groupby()` | Pandas | Group + aggregate | `df.groupby(by='Date').mean()` |
| `mean()` | Pandas | Average | `df.groupby(by='Date').mean()` |
| `reindex()` | Pandas | Align to new labels | `df.reindex(['a', 'b', 'c'])` |
| `isnull()` | Pandas | Missing mask | `df['one'].isnull()` |
| `fillna()` | Pandas | Fill NaN | `df.fillna(0)` |
| `dropna()` | Pandas | Drop NaN rows | `df.dropna()` |
| `replace()` | Pandas | Swap values | `df.replace({1000: 10, 2000: 60})` |
| `pd.Categorical` | Pandas | Ordered categories | Weekday Mon–Sun |
| `pd.plotting.scatter_matrix` | Pandas | Pairwise scatters | `pd.plotting.scatter_matrix(data)` |
| `np.arange` | NumPy | Range array | `np.arange(1, 11)` |
| `np.random.randn` | NumPy | Random normal values | `np.random.randn(5, 3)` |
| `plt.plot` | Matplotlib | Line plot | `plt.plot(x, y)` |
| `plt.scatter` | Matplotlib | Scatter plot | `plt.scatter(x, y, color='r')` |
| `plt.xlabel/ylabel/title` | Matplotlib | Annotations | `plt.title("Scatter Plot")` |
| `plt.legend` | Matplotlib | Label key | `plt.legend()` |
| `plt.show` | Matplotlib | Display figure | `plt.show()` |
| `plt.rcParams.update` | Matplotlib | Figure size/DPI | `{'figure.figsize': (10, 7)}` |
| `mailbox.mbox` | mailbox | Open mbox file | `mailbox.mbox("gmail.mbox")` |
| `pytz.timezone` | pytz | Timezone object | `pytz.timezone('US/Eastern')` |
| `folium.Map` | Folium | Base map | `folium.Map(location=[45.523, -122.675], zoom_start=13)` |
| `folium.Marker` | Folium | Pin | `folium.Marker(location=[lat, lon], ...).add_to(m)` |
| `folium.Popup` | Folium | Rollover box | `folium.Popup("Additional Info")` |
| `folium.Icon` | Folium | Marker style | `folium.Icon(color='red')` |
| `folium.LayerControl` | Folium | Toggle button | `folium.LayerControl().add_to(m)` |
| `folium.Choropleth` | Folium | Choropleth layer | `folium.Choropleth(geo_data, data, columns=[...])` |
| `radar.random_datetime` | radar | Random date | `radar.random_datetime(start='2019-08-1', stop='2019-08-30')` |
| `random.uniform` | random | Random float | `random.uniform(900, 1000)` |

# Visualization Cheat Sheet

| Graph | Used In | Shows | Key Call |
|---|---|---|---|
| Histogram | Ex 1, 4, 8 | Distribution, outliers | `hist(bins=10)` / `data.hist()` |
| Box plot | Ex 1, 4 | Spread by group | `boxplot(column=, by=)` |
| Scatter | Ex 1, 2, 3, 4 | Relationships, activity cloud | `plt.scatter(x, y)` |
| Line plot | Ex 3, 5, 9 | Trend over x/time | `plt.plot(x, y)` |
| Bar chart | Ex 2, 3, 4 | Category comparison | `plot(kind='bar')` |
| Scatter matrix | Ex 8 | All pairwise relationships | `pd.plotting.scatter_matrix(data)` |
| Time-series + decomposition | Ex 5 | Trend/seasonal/residual | `plot_df` + decompose |
| Interactive map | Ex 6 | Markers + popups | `folium.Map/Marker/Popup` |
| Choropleth | Ex 7 | Regions shaded by value | `folium.Choropleth()` |

# Important Comparisons

1. **Series vs DataFrame** — 1-D labeled array vs 2-D table with index + columns; Series builds DataFrame.
2. **loc vs iloc** — label-based end-inclusive vs integer-position end-exclusive.
3. **fillna() vs dropna()** — fills NaN keeping shape vs removes NaN rows reducing data.
4. **Histogram vs Bar Chart** — binned numeric distribution vs categorical comparison.
5. **Scatter Plot vs Line Plot** — unjoined relationship dots vs joined trend line.
6. **Pandas vs NumPy** — labeled tables/analysis vs numeric arrays/vector math.
7. **EDA vs Data Visualization** — full explore-clean-analyze process vs the graphical step inside it.
8. **Trend vs Seasonality** — long-term direction vs repeating periodic cycle.
9. **Popup vs Marker** — info box on hover vs pin at location.
10. **Static map vs Interactive map** — fixed image (Matplotlib/Seaborn) vs zoom/hover/embed (Folium/Plotly).

# Master Workflow — Complete Data Analysis Practical

```mermaid
flowchart TD
    A[Collect Data] --> B[Load Data]
    B --> C[Inspect Data]
    C --> D[Clean Data]
    D --> E[Transform Data]
    E --> F[Analyze Data]
    F --> G[Visualize Data]
    G --> H[Interpret Results]
    H --> I[Prepare Report]
```

- Collect: CSV, mbox, URL, synthetic generation.
- Load: `read_csv`, `mailbox.mbox`, DataFrame constructors.
- Inspect: `head`, `shape`, `info`, `columns`, `describe`.
- Clean: `to_datetime`, drop NaT, `reindex`, `isnull`, `fillna`, `dropna`, `replace`.
- Transform: timezone, time features, set index, `groupby`, `mean`.
- Analyze: `value_counts`, `groupby`, decomposition, correlations.
- Visualize: hist, boxplot, scatter, line, bar, scatter matrix, maps, choropleth.
- Interpret: outliers, trends, peaks, relationships, insights.
- Report: Aim, Algorithm, Program, Output, Result + analysis report.

# Master Viva Questions

## 30 Basic Questions

Q1. What is Pandas? A: Python library for data manipulation and analysis.
Q2. What is a Series? A: 1-D labeled array.
Q3. What is a DataFrame? A: 2-D labeled table with index and columns.
Q4. What is NumPy? A: Numeric array library for vectorized math.
Q5. What is Matplotlib? A: Python plotting library; pyplot is its interface.
Q6. What is Folium? A: Library for interactive Leaflet maps.
Q7. How do you install a package? A: `pip install <name>`.
Q8. How do you read a CSV? A: `pd.read_csv("file.csv")`.
Q9. What does `head()` do? A: Shows first 5 rows.
Q10. What does `shape` give? A: (rows, columns) tuple.
Q11. What does `info()` give? A: Structure, dtypes, non-null counts.
Q12. What does `describe()` give? A: count/mean/std/min/quartiles/max.
Q13. What is EDA? A: Exploring, cleaning and visualizing data for insights.
Q14. What is NaN? A: Missing-value marker.
Q15. What is `isnull()`? A: Boolean mask, True where missing.
Q16. What is `fillna()`? A: Fills NaN with a value.
Q17. What is `dropna()`? A: Drops rows with NaN.
Q18. What is `replace()`? A: Swaps specified values.
Q19. What is `groupby()`? A: Groups rows by key for aggregation.
Q20. What is `value_counts()`? A: Counts unique values.
Q21. What is a histogram? A: Binned frequency distribution plot.
Q22. What is a bar chart? A: Bars comparing categories.
Q23. What is a scatter plot? A: Unconnected x–y dots.
Q24. What is a box plot? A: Quartiles, median and outliers.
Q25. What is a time series? A: Values ordered by time.
Q26. What are trend, seasonal, residual? A: Long-term direction; repeating cycle; leftover noise.
Q27. What is latitude/longitude? A: North–south / east–west coordinates.
Q28. What is a Marker/Popup? A: Map pin / hover info box.
Q29. What is a choropleth map? A: Regions shaded by data value.
Q30. What does `plt.show()` do? A: Displays the figure.

## 30 Intermediate Questions

Q1. `iloc` vs `loc`? A: Position end-exclusive vs label end-inclusive.
Q2. Series vs DataFrame? A: 1-D array vs 2-D table.
Q3. `df.iloc[0:5, :]` vs `df.loc[0:5, :]`? A: Rows 0–4 vs rows 0–5 inclusive.
Q4. Fill vs drop vs replace? A: Fill keeps shape; drop removes rows; replace swaps values.
Q5. Why drop NaT after `to_datetime(coerce)`? A: Bad dates break plots/groups.
Q6. How are sent vs inbox labeled? A: from == myemail → sent else inbox.
Q7. What is timeofday? A: hour + minute/60 + second/3600.
Q8. `y = 2*x + 5` slope/intercept? A: 2 and 5; y 7→25 for x 1→10.
Q9. Why two `read_csv` calls in Ex 5? A: Verify, then set date index.
Q10. Why `parse_dates` + `index_col`? A: Datetime column then time index for plotting.
Q11. What is `groupby(['lat','lon']).count()`? A: Count of points per location.
Q12. What is `iloc[i].name` in grouped map data? A: (lat, lon) tuple.
Q13. add_to vs add_child? A: Attach to map vs attach popup to marker.
Q14. Role of `folium.Choropleth()`? A: Colours boundary polygons by data value.
Q15. Why match data keys to GeoJSON keys? A: Else regions don't join/colour.
Q16. How does `hist()` help EDA? A: Shape, skew, outliers per feature.
Q17. How does scatter matrix help? A: Pairwise correlations/clusters.
Q18. Why `groupby(by='Date').mean()` in Ex 9? A: Random dates repeat; need daily mean.
Q19. What is an analysis report? A: Inference from table + plot (range, trend, highs/lows).
Q20. Histogram vs bar chart? A: Numeric distribution vs category comparison.
Q21. Scatter vs line plot? A: Relationship dots vs joined trend.
Q22. Pandas vs NumPy? A: Labeled analysis vs numeric arrays.
Q23. What is reindexing effect? A: New labels added as NaN rows.
Q24. What stays after Ex 4 dropna? A: Rows a, c, e, f.
Q25. What is LayerControl? A: Toggle button for map layers.
Q26. What is hover-over text for? A: Inspect exact region values.
Q27. Static vs interactive export? A: Image for reports; embed for interaction.
Q28. What is `plot_todo_vs_year`? A: Scatter of year vs timeofday email activity.
Q29. What is TriplePlot? A: GridSpec scatter plus marginal histograms.
Q30. What is descriptive statistics use? A: Know scale/spread before plotting.

## 20 Advanced Questions

Q1. Why is loc end-inclusive but iloc end-exclusive? A: Label semantics vs Python positional slicing.
Q2. How do you read outliers from hist + boxplot? A: Tails plus points beyond whiskers.
Q3. Fill-with-0 bias? A: Distorts mean; prefer mean/median (**Additional Concept**).
Q4. Additive vs multiplicative decomposition? A: Stable seasonality vs growing amplitude (**Additional Concept**).
Q5. Monthly period for decomposition? A: 12.
Q6. Duplicate markers from Ex 6 two loops? A: Yes; merge into one loop in practice.
Q7. Large-data map strategy? A: MarkerCluster, simplified GeoJSON (**Additional Concept**).
Q8. Scatter matrix cost with many features? A: Grid explodes; select subset (**Additional Concept**).
Q9. How does EDA guide modelling? A: Selects features, handles skew/outliers (**Additional Concept**).
Q10. Reproducible random data? A: `random.seed()` (**Additional Concept**).
Q11. Mean vs median for daily price? A: Mean per source; median robust to spikes (**Additional Concept**).
Q12. Gaussian smoothing purpose? A: Smooths noisy hourly counts (**Additional Concept**).
Q13. Categorical weekday ordering why? A: Preserves Mon–Sun order in bars.
Q14. Missing months effect on decomposition? A: Breaks it; resample/fill (**Additional Concept**).
Q15. Scale CSV loading? A: chunksize/usecols/dtypes (**Additional Concept**).
Q16. Colour-scale choice? A: Sequential for magnitude, diverging for deviation (**Additional Concept**).
Q17. Validate a choropleth? A: Spot-check hover values vs DataFrame.
Q18. Vectorization benefit? A: Faster, concise vs loops (**Additional Concept**).
Q19. Stationarity needed for plot? A: For modelling, not plotting (**Additional Concept**).
Q20. Thread ID use? A: Conversation-level volume analysis.

## 20 Code-Based Questions

Q1. Series → DataFrame? A: `pd.DataFrame([s1, s2])`.
Q2. Custom index/columns frame? A: `pd.DataFrame(data, index=[...], columns=[...])`.
Q3. CSV + size? A: `df = pd.read_csv("f.csv"); df.shape`.
Q4. First 5 rows by position? A: `df.iloc[0:5, :]`.
Q5. Column by label? A: `df.loc[:5, "Time period"]`.
Q6. Histogram 10 bins? A: `df['Observation Value'].hist(bins=10); plt.show()`.
Q7. Grouped boxplot? A: `df.boxplot(column='Observation Value', by='Time period')`.
Q8. Star scatter? A: `plt.scatter(x, y, color="m", marker="*", s=30)`.
Q9. Open mbox? A: `mailbox.mbox("gmail.mbox")`.
Q10. Safe date parse? A: `pd.to_datetime(x, errors='coerce', utc=True)`.
Q11. Line y = 2x + 5? A: `x = np.arange(1, 11); y = 2*x + 5; plt.plot(x, y); plt.show()`.
Q12. Bar Name vs Age? A: `pd.DataFrame({...}).plot(x="Name", y="Age", kind="bar")`.
Q13. Two-group scatter + key? A: Two `scatter` with `label` + `legend()`.
Q14. NaN mask? A: `df['one'].isnull()`.
Q15. Fill/drop/replace? A: `df.fillna(0)` / `df.dropna()` / `df.replace({1000: 10, 2000: 60})`.
Q16. Load + index time CSV? A: `pd.read_csv(url, parse_dates=['date'], index_col='date')`.
Q17. Map + marker + control? A: `folium.Map(...)`, `Marker(...).add_to(m)`, `LayerControl().add_to(m)`.
Q18. Choropleth? A: `folium.Choropleth(geo_data, data, columns=[k, v], key_on=...)`.
Q19. Wine EDA chain? A: `head()`, `describe()`, `hist()`, `scatter_matrix(data)`.
Q20. Daily mean price + plot? A: `df.groupby(by='Date').mean()` then `plt.plot(df)`.

## 20 Output/Graph-Based Questions

Q1. Ex 1 histogram shows? A: Distribution/outliers of Observation Value.
Q2. Ex 1 boxplot shows? A: Median/IQR/outliers per Time period.
Q3. Ex 1 scatter shows? A: Value vs period as magenta stars.
Q4. Ex 2 table shows? A: subject/from/date/label/thread inbox rows.
Q5. Ex 2 scatter shows? A: Year vs timeofday activity cloud.
Q6. Ex 2 weekday bar shows? A: Outgoing vs Incoming fraction per weekday.
Q7. Ex 3 line shows? A: Straight rise 7→25.
Q8. Ex 3 bars show? A: Joe 90 tallest, Sammy 38 shortest.
Q9. Ex 3 scatter shows? A: Red top-left vs blue bottom-right clusters.
Q10. Ex 4 mask output? A: F, T, F, T, F, F, T, F for a–h.
Q11. Ex 4 dropped table? A: Only a, c, e, f rows.
Q12. Ex 4 replaced table? A: 1000 → 10, 2000 → 60.
Q13. Ex 5 head shows? A: Date/Value from 1991-07-01 3.52….
Q14. Ex 5 plot shape? A: Rising line with seasonal waves 1992–2008.
Q15. Ex 6 hover shows? A: `Count: N` + Additional Info.
Q16. Ex 7 map shows? A: Shaded regions + legend + hover values.
Q17. Ex 8 histograms show? A: Per-feature distribution/skew.
Q18. Ex 8 matrix shows? A: Pairwise correlations/clusters.
Q19. Ex 9 table shows? A: Daily mean prices ~952–999.
Q20. Ex 9 graph shows? A: Fluctuating 900–1000 line over Aug 2019.

## 10 Troubleshooting Questions

Q1. `ModuleNotFoundError`? A: Package missing — `pip install` it.
Q2. `FileNotFoundError` on CSV/mbox? A: Wrong path — verify name, folder, mount.
Q3. `KeyError` on column? A: Name mismatch — check `df.columns`.
Q4. `SyntaxError: Missing parentheses`? A: `print df` → `print(df)`.
Q5. Blank plot? A: Forgot `plt.show()`; add it.
Q6. No NaN after reindex? A: All labels existed; include new labels.
Q7. fillna seems unchanged? A: Result not printed/assigned.
Q8. Dates plot in wrong order? A: Skipped `to_datetime`; convert first.
Q9. No markers on map? A: Missing `add_to(m)` or wrong lat/lon.
Q10. Blank choropleth regions? A: Key mismatch with GeoJSON or unremoved NaN.

# Rapid-Fire Viva (50)

Q: What is Pandas? A: Python library for data manipulation and analysis.
Q: What does df.head() do? A: Displays the first five rows by default.
Q: What does df.shape give? A: (rows, columns) tuple.
Q: What is a Series? A: 1-D labeled array.
Q: What is iloc? A: Integer-position indexing, end-exclusive.
Q: What is loc? A: Label-based indexing, end-inclusive.
Q: How do you load CSV? A: `pd.read_csv("file.csv")`.
Q: How do you plot a histogram? A: `df[col].hist(bins=10)` + `plt.show()`.
Q: How do you draw a boxplot by group? A: `df.boxplot(column=, by=)`.
Q: What is EDA? A: Exploring data for patterns and insights.
Q: What is mbox? A: Mailbox file storing emails.
Q: What is `mailbox.mbox()`? A: Opens an mbox file.
Q: What is `pd.to_datetime()`? A: Parses strings to datetime.
Q: What is NaT? A: Missing datetime marker.
Q: What is `value_counts()`? A: Frequency of unique values.
Q: What is `groupby()`? A: Groups rows for aggregation.
Q: How are sent mails identified? A: from == own email.
Q: What is `np.arange(1, 11)`? A: Array 1 to 10.
Q: What is y for x = 1 in y = 2x + 5? A: 7.
Q: How do you draw a bar chart? A: `df.plot(x=, y=, kind="bar")`.
Q: What does `plt.legend()` do? A: Shows the label key.
Q: What is NaN? A: Missing-value marker.
Q: What is `isnull()`? A: True where missing.
Q: What is `fillna(0)`? A: Replaces NaN with 0.
Q: What is `dropna()`? A: Drops rows with NaN.
Q: What is `replace()`? A: Swaps old values for new.
Q: Which rows are NaN after Ex 4 reindex? A: b, d, g.
Q: Which rows survive dropna? A: a, c, e, f.
Q: What is a time series? A: Values ordered by time.
Q: What is trend? A: Long-term direction.
Q: What is seasonality? A: Repeating periodic pattern.
Q: What is residual? A: Leftover noise.
Q: Which file is used in Ex 5? A: a10.csv.
Q: What is the Ex 5 plot title? A: Monthly anti-diabetic drug sales in Australia from 1992 to 2008.
Q: What is Folium? A: Interactive map library.
Q: How do you center a map? A: `folium.Map(location=[lat, lon], zoom_start=13)`.
Q: What is a Marker? A: Pin at lat/lon.
Q: What is a Popup? A: Hover info box.
Q: What is LayerControl? A: Layer toggle button.
Q: What is a choropleth? A: Regions shaded by value.
Q: What is a shapefile/GeoJSON? A: Boundary polygon file.
Q: What does `folium.Choropleth()` do? A: Colours regions by data.
Q: What does `data.describe()` give? A: Summary statistics.
Q: What does `data.hist()` draw? A: Histogram per feature.
Q: What does `scatter_matrix` show? A: Pairwise relationships.
Q: What are Ex 9 columns? A: Date and Price.
Q: What is the Ex 9 date range? A: 2019-08-01 to 2019-08-30.
Q: Why group by Date in Ex 9? A: Random dates repeat; need daily mean.
Q: How do you plot daily price? A: `plt.plot(df)`.
Q: What is an analysis report? A: Findings from table + graph.
Q: Python 2 vs 3 print? A: `print df` vs `print(df)`.
Q: What proves Ex success? A: Program executed + output + graph + result.

# Practical Exam Checklist

## Before Starting the Practical

- Python installed; required packages installed (`pandas numpy matplotlib seaborn folium`)
- Dataset available (`IND_data.csv`, `gmail.mbox`, `a10.csv`, `your_data.csv`, wine quality, GeoJSON)
- Correct file path; Jupyter/VS Code/Colab ready

## During the Practical

- Import libraries → load data → inspect (`head/shape/info/describe`) → clean → analyze → visualize → verify output → save result

## Before Submitting

- Program executed successfully; output generated; graph visible; result written; no syntax errors; viva concepts revised

# How to Write Any Experiment in the Practical Exam (Exam Answer Format)

For every experiment write:

1. **Aim** — one concise exam-ready statement (see each Experiment §1).
2. **Algorithm** — clean numbered steps (see each Experiment §6).
3. **Program** — important code in a Python block with comments (see each Experiment §10).
4. **Output** — what table/graph appears and what it represents (see each Experiment §12).
5. **Result** — exam-ready success statement (see each Experiment §13).

Concise per-experiment versions:

- Ex 1: Aim — install tool, DataFrames, iloc/loc, plots. Program — Series/DataFrame, read_csv, iloc/loc, hist/boxplot/scatter. Output — head table, outlier histogram, grouped boxplot, star scatter. Result — executed successfully.
- Ex 2: Aim — email EDA for insights. Program — mbox → CSV → to_datetime → sent/inbox labels → time features → scatter/hist/groupby bars. Output — gmail table, Sent/Received scatters, weekday bars. Result — executed and implemented successfully.
- Ex 3: Aim — NumPy/Pandas/Matplotlib basics. Program — arange + y = 2x + 5 line, Name/Age bar, two-group scatter. Output — straight line, 3 bars, red/blue clusters. Result — executed successfully.
- Ex 4: Aim — row/column filters + plot features. Program — reindex, isnull, fillna, dropna, replace (Python-3 print). Output — NaN table, mask, filled/dropped/replaced tables. Result — executed successfully.
- Ex 5: Aim — time series + visualization. Program — parse_dates, index_col, decompose, red line + title. Output — head table, rising seasonal plot. Result — executed successfully.
- Ex 6: Aim — map analysis with rollover/interaction. Program — Map, groupby-count, Markers, Popups, LayerControl, display. Output — interactive map with red markers and popups. Result — written and executed successfully.
- Ex 7: Aim — cartographic visualization. Program — [SOURCE CODE INCOMPLETE]; Pandas clean + Choropleth + style + export pattern. Output — choropleth with legend + hover. Result — executed successfully.
- Ex 8: Aim — wine quality EDA. Program — [SOURCE CODE INCOMPLETE]; head/describe/hist/scatter_matrix pattern. Output — stats table, histograms, scatter matrix. Result — executed successfully.
- Ex 9: Aim — case study + analysis report. Program — generateData, to_datetime, groupby.mean, plot. Output — daily-mean table + Aug-2019 line plot. Result — executed successfully.

# What to Memorize

## Must Memorize

- `read_csv / head / shape / info / describe`
- `iloc` exclusive vs `loc` inclusive
- `hist / boxplot / scatter / plot / bar` + `show`
- `to_datetime / value_counts / groupby / mean`
- `reindex / isnull / fillna / dropna / replace` (+ NaN rows b, d, g)
- `parse_dates / index_col`; trend/seasonal/residual
- `folium.Map / Marker / Popup / LayerControl / Choropleth`
- `data.hist() / scatter_matrix()`; Ex 9 chain `to_datetime → groupby.mean → plot`
- Aim → Algorithm → Program → Output → Result format

## Should Understand

- Why each cleaning method is chosen; EDA reasoning; what each graph proves
- Timezone/fractional-year logic; decomposition idea; choropleth join keys
- Sent/inbox labeling; groupby aggregation; analysis-report inference

## Good to Know

- DPI/figsize tuning; Gaussian smoothing; MarkerCluster; colour-scale theory
- `random.seed()` reproducibility; mean vs median; GeoJSON simplification (**Additional Concept**)

# One-Page Practical Revision Sheet

- Libraries: pandas (frames/clean/group), numpy (arrays), matplotlib (all plots), folium (maps), mailbox/pytz (email), radar/faker (synthetic).
- Functions: `read_csv, head, shape, info, describe, iloc, loc, hist, boxplot, scatter, plot, bar, legend, show, to_datetime, value_counts, groupby, mean, reindex, isnull, fillna, dropna, replace, Map, Marker, Popup, LayerControl, Choropleth, scatter_matrix, random_datetime, uniform`.
- Definitions: DataFrame, Series, EDA, NaN, filtering, trend/seasonal/residual, choropleth, aggregation.
- Algorithms: Ex 1 install→frame→iloc/loc→plot; Ex 2 mbox→CSV→label→visualize; Ex 3 arange→line→bar→scatter; Ex 4 load→subset→clean→plot; Ex 5 parse→index→decompose→plot; Ex 6 load→center→groupby→markers→popups→control; Ex 7 clean→choropleth→style→export; Ex 8 load→head→hist→matrix; Ex 9 fix dates→generate→groupby.mean→plot→report.
- Comparisons: iloc/loc, fillna/dropna, hist/bar, scatter/line, Pandas/NumPy, trend/seasonal, static/interactive map.
- Graphs: histogram (outliers), boxplot (groups), scatter (relations), line (trend), bar (categories), matrix (correlations), maps (locations/regions).
- Top viva: iloc vs loc; sent/inbox logic; y = 2x + 5; b, d, g NaN; parse→index; choropleth keys; hist vs matrix; groupby.mean.
- Errors: missing package/path, KeyError column, `print df` → `print(df)`, missing `show`, string dates, key mismatch.
- Workflow: Collect → Load → Inspect → Clean → Transform → Analyze → Visualize → Interpret → Report.











                                   ▄
  █▀▀█ █▀▀█ █▀▀█ █▀▀▄ █▀▀▀ █▀▀█ █▀▀█ █▀▀█
  █  █ █  █ █▀▀▀ █  █ █    █  █ █  █ █▀▀▀
  ▀▀▀▀ █▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀

  Session   Data Analysis Practical Exam Study Guide
  Continue  opencode -s ses_f3af8c489ffeOiHJdQmb75WmaW
