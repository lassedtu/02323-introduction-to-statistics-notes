Pandas provides data structures for working with tabular data. In this course it is used to load datasets, select and filter observations, and calculate descriptive statistics by group.

## Imports

```python
import pandas as pd
```

## DataFrames and Series

A **DataFrame** is a table with rows and named columns. Each row is an observation and each column is a variable.

A **Series** is a single column of a DataFrame: a one-dimensional array with an index.

```python
df = pd.DataFrame({
    "name": ["Anna", "Bo", "Carl", "Dina", "Erik"],
    "group": ["A", "A", "B", "B", "B"],
    "height": [168, 181, 175, 162, 190],
    "weight": [62, 80, 74, None, 95]
})
```

| | name | group | height | weight |
|---|---|---|---:|---:|
| 0 | Anna | A | 168 | 62.0 |
| 1 | Bo | A | 181 | 80.0 |
| 2 | Carl | B | 175 | 74.0 |
| 3 | Dina | B | 162 | NaN |
| 4 | Erik | B | 190 | 95.0 |

The leftmost column is the **index**, which labels the rows. It starts at `0` by default.

## Loading CSV Files

```python
df = pd.read_csv("data.csv")
```

Common arguments:

```python
pd.read_csv("data.csv", sep=";")           # Semicolon-separated file
pd.read_csv("data.csv", decimal=",")       # Comma as decimal separator
pd.read_csv("data.csv", index_col=0)       # Use the first column as index
pd.read_csv("data.csv", na_values=["?"])   # Additional missing-value markers
```

Danish CSV files often use a semicolon as separator and a comma as decimal separator.

Saving a DataFrame:

```python
df.to_csv("output.csv", index=False)
```

## Inspecting Data

```python
df.head()       # First 5 rows
df.head(10)     # First 10 rows
df.tail()       # Last 5 rows
df.shape        # (number of rows, number of columns)
len(df)         # Number of rows
df.columns      # Column names
df.dtypes       # Data type of each column
df.info()       # Columns, types and non-missing counts
```

| Data type | Meaning | Variable type |
|---|---|---|
| `int64` | Integer | Numerical |
| `float64` | Decimal number | Numerical |
| `object` | Text | Categorical |
| `bool` | True or false | Binary |
| `category` | Categorical | Categorical |

## Selecting Columns and Rows

### Columns

```python
df["height"]                 # One column, returned as a Series
df[["height", "weight"]]     # Several columns, returned as a DataFrame
```

Double brackets are required for several columns, because the selection is a list of names.

### Rows by Position: `iloc`

```python
df.iloc[0]         # First row
df.iloc[0:3]       # Rows 0, 1 and 2 (end excluded)
df.iloc[0, 2]      # Row 0, column 2
df.iloc[:, 0:2]    # All rows, first two columns
```

### Rows by Label: `loc`

```python
df.loc[0]                         # Row with index label 0
df.loc[0:3]                       # Rows 0 to 3 (end included)
df.loc[0, "height"]               # Row 0, column "height"
df.loc[:, ["height", "weight"]]   # All rows, selected columns
```

| | `iloc` | `loc` |
|---|---|---|
| Selects by | Integer position | Label |
| End of slice | Excluded | Included |

### Creating and Removing Columns

```python
# New column calculated from existing columns
df["bmi"] = df["weight"] / (df["height"] / 100) ** 2

# Remove a column
df = df.drop(columns="bmi")

# Rename a column
df = df.rename(columns={"height": "height_cm"})

# Sort rows
df.sort_values("height", ascending=False)
```

## Filtering Observations

A condition produces a Boolean Series, which is used to select rows.

```python
df[df["height"] > 170]
df[df["group"] == "B"]
df[df["group"] != "B"]
```

### Combining Conditions

```python
df[(df["height"] > 170) & (df["group"] == "B")]    # And
df[(df["height"] < 165) | (df["height"] > 185)]    # Or
df[~(df["group"] == "A")]                          # Not
```

Each condition must be in parentheses. Use `&`, `|` and `~`.

### Other Filters

```python
df[df["group"].isin(["A", "B"])]       # Value in a list
df[df["height"].between(165, 180)]     # Within a range (inclusive)
df.query("height > 170 and group == 'B'")
```

### Filtering and Selecting a Column

```python
# Heights of group B
df.loc[df["group"] == "B", "height"]

# Equivalent
df[df["group"] == "B"]["height"]
```

This is the usual way to extract the data for one group before a test:

```python
a = df.loc[df["group"] == "A", "height"]
b = df.loc[df["group"] == "B", "height"]

stats.ttest_ind(a, b, equal_var=False)
```

### Counting

```python
(df["height"] > 170).sum()     # Number of rows satisfying the condition
(df["height"] > 170).mean()    # Proportion of rows satisfying the condition
```

## Handling Missing Values

Missing values are shown as `NaN`.

```python
df.isna()                    # True where values are missing
df.isna().sum()              # Number of missing values per column
df["weight"].notna().sum()   # Number of non-missing values
```

### Removing Missing Values

```python
df.dropna()                      # Remove rows with any missing value
df.dropna(subset=["weight"])     # Remove rows where weight is missing
```

### Replacing Missing Values

```python
df["weight"].fillna(df["weight"].mean())
```

### Behaviour in Calculations

Pandas ignores missing values in summary statistics by default:

```python
df["weight"].mean()     # Mean of the 4 non-missing values
df["weight"].count()    # 4
```

NumPy does not: `np.mean()` of an array containing `NaN` returns `NaN`. The sample size used in a calculation is the number of non-missing values, not the number of rows.

## Descriptive Statistics

### Individual Statistics

```python
df["height"].mean()
df["height"].median()
df["height"].std()            # Sample standard deviation
df["height"].var()            # Sample variance
df["height"].min()
df["height"].max()
df["height"].sum()
df["height"].count()          # Number of non-missing values
df["height"].quantile(0.25)
df["height"].quantile([0.25, 0.5, 0.75])
```

**Important:** Pandas uses `ddof=1` by default, so `std()` and `var()` give the **sample** standard deviation and variance. NumPy uses `ddof=0` by default.

| Library | `std()` default | Divisor |
|---|---|---|
| Pandas | `ddof=1` | $n-1$ |
| NumPy | `ddof=0` | $n$ |

### `describe()`

```python
df["height"].describe()
```

Output:

```
count      5.000000
mean     175.200000
std       10.940750
min      162.000000
25%      168.000000
50%      175.000000
75%      181.000000
max      190.000000
```

| Row | Meaning |
|---|---|
| `count` | Number of non-missing observations |
| `mean` | Sample mean |
| `std` | Sample standard deviation ($n-1$) |
| `min`, `max` | Smallest and largest values |
| `25%`, `50%`, `75%` | First quartile, median and third quartile |

The interquartile range is `75% - 25%`, and the standard error of the mean is `std / sqrt(count)`.

`df.describe()` summarises all numerical columns at once.

### Categorical Variables

```python
df["group"].value_counts()                  # Frequencies
df["group"].value_counts(normalize=True)    # Relative frequencies
df["group"].unique()                        # Distinct values
df["group"].nunique()                       # Number of distinct values
```

### Correlation and Covariance

```python
df["height"].corr(df["weight"])     # Correlation between two columns
df[["height", "weight"]].corr()     # Correlation matrix
df[["height", "weight"]].cov()      # Covariance matrix
```

## Grouping and Aggregation

`groupby()` divides the data into groups and calculates a statistic for each group.

```python
# Mean height in each group
df.groupby("group")["height"].mean()

# Several statistics
df.groupby("group")["height"].agg(["count", "mean", "std"])

# Full summary for each group
df.groupby("group")["height"].describe()

# Group sizes
df.groupby("group").size()
```

Example output of `agg(["count", "mean", "std"])`:

```
       count        mean        std
group
A          2  174.500000   9.192388
B          3  175.666667  14.011900
```

These group summaries are the inputs for two-sample t-tests and one-way ANOVA.

### Contingency Tables

```python
pd.crosstab(df["group"], df["category"])                       # Counts
pd.crosstab(df["group"], df["category"], margins=True)         # With totals
pd.crosstab(df["group"], df["category"], normalize="index")    # Row proportions
pd.crosstab(df["group"], df["category"], normalize="columns")  # Column proportions
```

### Reshaping

```python
# Wide format: one column per group
wide = df.pivot(columns="group", values="height")

# Long format: one column with values and one with group labels
long = wide.melt(var_name="group", value_name="height").dropna()
```

`statsmodels` formulas require long format: one row per observation with a column identifying the group.

## Plotting

```python
import matplotlib.pyplot as plt

df["height"].hist(bins=10)                       # Histogram
df.boxplot(column="height", by="group")          # Box plots by group
df.plot.scatter(x="height", y="weight")          # Scatter plot
df["group"].value_counts().plot(kind="bar")      # Bar chart
plt.show()
```

## Converting to NumPy

```python
df["height"].to_numpy()
df["height"].values
```

## Quick Reference

| Task | Code |
|---|---|
| Load data | `pd.read_csv("file.csv")` |
| First rows | `df.head()` |
| Dimensions | `df.shape` |
| Select a column | `df["x"]` |
| Select several columns | `df[["x", "y"]]` |
| Filter rows | `df[df["x"] > 10]` |
| Filter and select | `df.loc[df["g"] == "A", "x"]` |
| Summary | `df["x"].describe()` |
| Mean by group | `df.groupby("g")["x"].mean()` |
| Frequencies | `df["g"].value_counts()` |
| Contingency table | `pd.crosstab(df["a"], df["b"])` |
| Missing values | `df.isna().sum()` |
| Remove missing values | `df.dropna()` |
| Correlation matrix | `df.corr(numeric_only=True)` |

## Important Notes

- Pandas `std()` and `var()` use the divisor $n-1$ by default; NumPy uses `n`.
- Use double brackets to select several columns.
- `iloc` selects by position and excludes the end of a slice; `loc` selects by label and includes it.
- Combine conditions with `&` and `|`, with each condition in parentheses.
- Summary statistics ignore missing values, so `count` can be smaller than the number of rows.
- `describe()` reports the sample standard deviation and the quartiles.
- `groupby()` followed by a column and a statistic gives one value per group.
- `value_counts(normalize=True)` gives proportions.
- Use `==` for comparison and `=` for assignment.
