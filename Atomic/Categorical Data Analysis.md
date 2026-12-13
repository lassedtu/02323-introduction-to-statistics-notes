Categorical data analysis describes variables whose values are categories rather than numbers. The data are summarised by counting how many observations fall into each category.

## Main Concepts

### Categorical Variables

A **categorical variable** places each observation into one of several groups.

| Type | Description | Examples |
|---|---|---|
| Nominal | Categories without a natural order | Blood type, colour, country |
| Ordinal | Categories with a natural order | Education level, satisfaction rating |
| Binary | Exactly two categories | Yes or no, defective or not defective |

Numerical summaries such as the mean and the standard deviation are not meaningful for categorical variables. They are described by counts and proportions, and visualised with bar charts.

### Frequency Tables

A **frequency table** shows the number of observations in each category of one variable.

| Transport | Frequency | Relative frequency |
|---|---:|---:|
| Bicycle | 90 | 0.45 |
| Bus | 60 | 0.30 |
| Car | 50 | 0.25 |
| Total | 200 | 1.00 |

### Relative Frequencies

The **relative frequency** is the proportion of observations in a category:

$$
\hat{p}_i=\frac{n_i}{n}
$$

Relative frequencies sum to `1`. They make it possible to compare groups of different sizes, and they are estimates of the corresponding population proportions.

### Contingency Tables

A **contingency table**, or cross-tabulation, shows the joint distribution of two categorical variables. Each cell contains the number of observations with a particular combination of categories.

| | Bicycle | Bus | Car | Total |
|---|---:|---:|---:|---:|
| Student | 60 | 30 | 10 | 100 |
| Employee | 30 | 30 | 40 | 100 |
| Total | 90 | 60 | 50 | 200 |

Notation:
- $n_{ij}$: Count in row `i` and column `j`.
- $n_{i\cdot}$: Total of row `i`.
- $n_{\cdot j}$: Total of column `j`.
- $n$: Grand total.

A table with `r` rows and `c` columns is called an $r\times c$ table.

## Distributions in a Contingency Table

### Joint Distribution

The **joint distribution** gives the proportion of all observations in each cell:

$$
\hat{p}_{ij}=\frac{n_{ij}}{n}
$$

| | Bicycle | Bus | Car |
|---|---:|---:|---:|
| Student | 0.30 | 0.15 | 0.05 |
| Employee | 0.15 | 0.15 | 0.20 |

All cells together sum to `1`.

### Marginal Distributions

A **marginal distribution** is the distribution of one variable, ignoring the other. It is calculated from the row totals or the column totals:

$$
\hat{p}_{i\cdot}=\frac{n_{i\cdot}}{n}, \qquad \hat{p}_{\cdot j}=\frac{n_{\cdot j}}{n}
$$

Marginal distribution of transport:

| Bicycle | Bus | Car |
|---:|---:|---:|
| 0.45 | 0.30 | 0.25 |

Marginal distribution of occupation:

| Student | Employee |
|---:|---:|
| 0.50 | 0.50 |

### Conditional Distributions

A **conditional distribution** is the distribution of one variable within a single category of the other variable.

Conditioning on the row variable divides each cell by its **row total**:

$$
\hat{p}_{j\mid i}=\frac{n_{ij}}{n_{i\cdot}}
$$

| | Bicycle | Bus | Car | Total |
|---|---:|---:|---:|---:|
| Student | 0.60 | 0.30 | 0.10 | 1.00 |
| Employee | 0.30 | 0.30 | 0.40 | 1.00 |

Each row sums to `1`.

Conditioning on the column variable divides each cell by its **column total**:

$$
\hat{p}_{i\mid j}=\frac{n_{ij}}{n_{\cdot j}}
$$

| | Bicycle | Bus | Car |
|---|---:|---:|---:|
| Student | 0.667 | 0.50 | 0.20 |
| Employee | 0.333 | 0.50 | 0.80 |
| Total | 1.00 | 1.00 | 1.00 |

Each column sums to `1`.

### Choosing the Denominator

| Question | Proportion | Denominator |
|---|---|---|
| "What proportion are students who cycle?" | Joint | Grand total |
| "What proportion cycle?" | Marginal | Grand total |
| "What proportion of students cycle?" | Conditional on row | Row total |
| "What proportion of cyclists are students?" | Conditional on column | Column total |

The group mentioned after "of" or "among" determines the denominator.

## Association Between Categorical Variables

Two categorical variables are **independent** if the conditional distributions are the same in every group and therefore equal to the marginal distribution.

- If 60% of students and 30% of employees cycle, the conditional distributions differ, which suggests an association between occupation and transport.
- If the proportions were the same in both groups, knowing the occupation would give no information about the mode of transport.

### Expected Counts Under Independence

If the variables are independent, the expected count in a cell is:

$$
e_{ij}=\frac{n_{i\cdot}\cdot n_{\cdot j}}{n}=\frac{\text{row total}\cdot\text{column total}}{\text{grand total}}
$$

| Expected | Bicycle | Bus | Car |
|---|---:|---:|---:|
| Student | 45 | 30 | 25 |
| Employee | 45 | 30 | 25 |

Large differences between observed and expected counts indicate an association. Whether the differences are larger than expected from random variation is tested with the chi-square test in [[Chi-Square Tests]].

### Simpson's Paradox

An association between two variables can change direction when the data are divided by a third variable. Conclusions from an aggregated table should therefore be made with care, particularly for observational data.

## Graphical Representations

| Plot | Shows |
|---|---|
| Bar chart | Frequencies of one categorical variable |
| Grouped bar chart | Counts for combinations of two variables |
| Stacked bar chart with proportions | Conditional distributions for comparison between groups |

Pie charts are generally less precise than bar charts, because angles are harder to compare than lengths.

## Python Reference

### Frequency Tables

```python
import pandas as pd

# Frequencies
df["transport"].value_counts()

# Relative frequencies
df["transport"].value_counts(normalize=True)
```

### Contingency Tables

```python
# Table of counts
table = pd.crosstab(df["occupation"], df["transport"])

# With row and column totals
pd.crosstab(df["occupation"], df["transport"], margins=True)
```

### Joint, Marginal and Conditional Distributions

```python
# Joint distribution
pd.crosstab(df["occupation"], df["transport"], normalize="all")

# Conditional distribution within each row
pd.crosstab(df["occupation"], df["transport"], normalize="index")

# Conditional distribution within each column
pd.crosstab(df["occupation"], df["transport"], normalize="columns")
```

| `normalize` | Divides by | Result |
|---|---|---|
| `"all"` | Grand total | Joint distribution |
| `"index"` | Row totals | Conditional on the row variable |
| `"columns"` | Column totals | Conditional on the column variable |

### From a Table of Counts

```python
import numpy as np

table = np.array([
    [60, 30, 10],
    [30, 30, 40]
])

n = table.sum()
row_totals = table.sum(axis=1)
column_totals = table.sum(axis=0)

joint = table / n
row_conditional = table / row_totals[:, None]
column_conditional = table / column_totals

# Expected counts under independence
expected = np.outer(row_totals, column_totals) / n
```

`axis=1` sums across columns to give row totals. `axis=0` sums across rows to give column totals.

### Plots

```python
import matplotlib.pyplot as plt

# Bar chart
df["transport"].value_counts().plot(kind="bar")
plt.show()

# Stacked bar chart of conditional distributions
pd.crosstab(
    df["occupation"], df["transport"], normalize="index"
).plot(kind="bar", stacked=True)
plt.show()
```

## Exam Notes

- Categorical variables are summarised with counts and proportions, not means.
- A frequency table describes one variable; a contingency table describes two.
- Joint proportion: cell divided by the grand total.
- Marginal proportion: row or column total divided by the grand total.
- Conditional proportion: cell divided by the row total or the column total.
- The conditioning group determines the denominator.
- The variables are independent if the conditional distributions are equal across groups.
- Expected count under independence: row total $\cdot$ column total / grand total.
- Expected counts have the same row and column totals as the observed counts.
- `normalize="index"` gives row proportions; `normalize="columns"` gives column proportions.
- An association in a table does not establish causation.
