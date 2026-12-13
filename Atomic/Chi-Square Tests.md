Chi-square tests are used for categorical data. They compare the observed counts in each category with the counts that would be expected if the null hypothesis were true.

## Overview

| Test | Data | Null hypothesis | Degrees of freedom |
|---|---|---|---|
| Goodness-of-fit | One categorical variable with `k` categories | The data follow a specified distribution | $k-1$ |
| Independence | Two categorical variables in an $r\times c$ table | The variables are independent | $(r-1)(c-1)$ |
| Homogeneity | One categorical variable in several groups | The distribution is the same in all groups | $(r-1)(c-1)$ |

The tests of independence and homogeneity are calculated in exactly the same way.

## Main Concepts

### Observed Frequencies

The **observed frequencies** $o_i$ are the actual counts in the data. They must be counts, not proportions or percentages.

### Expected Frequencies

The **expected frequencies** $e_i$ are the counts that would be expected if the null hypothesis were true. They do not need to be integers.

### Test Statistic

$$
\chi^2_{obs}=\sum\frac{(o_i-e_i)^2}{e_i}
$$

The sum is taken over all categories, or all cells of the table.

- The statistic is always non-negative.
- It is `0` when the observed and expected counts agree exactly.
- A large value indicates that the data deviate from the null hypothesis.

Each term in the sum is the contribution of one cell. Cells with large contributions show where the data deviate most from the null hypothesis.

### P-Value and Interpretation

Under $H_0$, the test statistic approximately follows a chi-square distribution. The test is always **upper-tailed**, because only large values contradict $H_0$:

$$
p=P(\chi^2>\chi^2_{obs})
$$

Reject $H_0$ when $p<\alpha$, or equivalently when $\chi^2_{obs}>\chi^2_{1-\alpha}(\nu)$.

### Assumptions

- The observations are independent, and each observation is counted in exactly one cell.
- The data are counts.
- All **expected** frequencies are at least 5.

If the expected frequencies are too small, categories can be combined.

## Chi-Square Goodness-of-Fit Test

Tests whether one categorical variable follows a specified distribution.

### Hypotheses

$$
H_0:p_1=p_{1,0},\ p_2=p_{2,0},\ \ldots,\ p_k=p_{k,0}
$$

$$
H_1:\text{at least one proportion differs from its specified value}
$$

### Expected Frequencies

$$
e_i=n\cdot p_{i,0}
$$

### Degrees of Freedom

$$
\nu=k-1
$$

If `m` parameters of the hypothesised distribution are estimated from the data, the degrees of freedom are $k-1-m$.

### Example

A die is rolled 120 times to test whether it is fair.

| Outcome | 1 | 2 | 3 | 4 | 5 | 6 | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| Observed | 15 | 22 | 18 | 25 | 17 | 23 | 120 |
| Expected | 20 | 20 | 20 | 20 | 20 | 20 | 120 |

$$
H_0:p_1=p_2=\cdots=p_6=\frac{1}{6}
$$

**Test statistic:**

$$
\chi^2_{obs}=\frac{(-5)^2+2^2+(-2)^2+5^2+(-3)^2+3^2}{20}=\frac{76}{20}=3.8
$$

**Degrees of freedom:** $6-1=5$.

**Critical value:** $\chi^2_{0.95}(5)=11.07$.

**P-value:**

$$
p=P(\chi^2>3.8)=0.579
$$

Since $p>0.05$, $H_0$ is not rejected. There is no evidence that the die is unfair.

## Chi-Square Test of Independence

Tests whether two categorical variables are associated.

### Hypotheses

$$
H_0:\text{the two variables are independent}
$$

$$
H_1:\text{the two variables are not independent}
$$

For a test of homogeneity, the null hypothesis is that the distribution over the columns is the same in every row.

### Expected Frequencies

Under independence, the expected count in row `i` and column `j` is:

$$
e_{ij}=\frac{\text{row total}_i\cdot\text{column total}_j}{\text{grand total}}
$$

### Test Statistic

$$
\chi^2_{obs}=\sum_{i=1}^{r}\sum_{j=1}^{c}\frac{(o_{ij}-e_{ij})^2}{e_{ij}}
$$

### Degrees of Freedom

$$
\nu=(r-1)(c-1)
$$

Where `r` is the number of rows and `c` is the number of columns, **excluding** the totals.

| Table | Degrees of freedom |
|---|---:|
| $2\times 2$ | 1 |
| $2\times 3$ | 2 |
| $3\times 3$ | 4 |
| $3\times 4$ | 6 |

### Example

A sample of 200 people is classified by occupation and mode of transport.

**Observed:**

| | Bicycle | Bus | Car | Total |
|---|---:|---:|---:|---:|
| Student | 60 | 30 | 10 | 100 |
| Employee | 30 | 30 | 40 | 100 |
| Total | 90 | 60 | 50 | 200 |

**Expected:**

$$
e_{11}=\frac{100\cdot 90}{200}=45, \qquad e_{12}=\frac{100\cdot 60}{200}=30, \qquad e_{13}=\frac{100\cdot 50}{200}=25
$$

| | Bicycle | Bus | Car |
|---|---:|---:|---:|
| Student | 45 | 30 | 25 |
| Employee | 45 | 30 | 25 |

All expected frequencies are at least 5.

**Contributions** $(o-e)^2/e$:

| | Bicycle | Bus | Car |
|---|---:|---:|---:|
| Student | 5.0 | 0.0 | 9.0 |
| Employee | 5.0 | 0.0 | 9.0 |

**Test statistic:**

$$
\chi^2_{obs}=5+0+9+5+0+9=28
$$

**Degrees of freedom:** $(2-1)(3-1)=2$.

**Critical value:** $\chi^2_{0.95}(2)=5.991$.

**P-value:**

$$
p=P(\chi^2>28)<0.001
$$

Since $p<0.05$, $H_0$ is rejected. There is very strong evidence of an association between occupation and mode of transport. The largest contributions come from the car column: employees drive more often than expected and students less often.

## The 2 x 2 Table

For a $2\times 2$ table, the chi-square test is equivalent to the two-sided z-test for two proportions:

$$
\chi^2_{obs}=z_{obs}^2
$$

The critical values correspond: $\chi^2_{0.95}(1)=3.841=1.96^2$.

### Example

| | Response | No response | Total |
|---|---:|---:|---:|
| Group 1 | 45 | 105 | 150 |
| Group 2 | 30 | 120 | 150 |
| Total | 75 | 225 | 300 |

Expected counts: 37.5 and 112.5 in each row.

$$
\chi^2_{obs}=\frac{7.5^2}{37.5}+\frac{7.5^2}{112.5}+\frac{7.5^2}{37.5}+\frac{7.5^2}{112.5}=1.5+0.5+1.5+0.5=4.0
$$

$$
p=P(\chi^2>4.0)=0.046 \qquad (1\text{ degree of freedom})
$$

This is the same p-value as the two-proportion z-test with $z_{obs}=2.0$.

## Interpretation

- A significant test shows that an association exists. It does not show how strong the association is.
- The test does not indicate which categories differ. Compare the observed and expected counts, or inspect the contributions.
- With a very large sample, small and unimportant associations become significant.
- An association does not imply causation.
- The alternative hypothesis has no direction. The test is upper-tailed in the test statistic but concerns any kind of deviation.

## Python Reference

### `stats.chi2_contingency()`

```python
import numpy as np
import scipy.stats as stats

table = np.array([
    [60, 30, 10],
    [30, 30, 40]
])

result = stats.chi2_contingency(table)

result.statistic       # 28.0
result.pvalue          # 8.3e-07
result.dof             # 2
result.expected_freq   # Expected counts
```

Older syntax:

```python
chi2, p_value, dof, expected = stats.chi2_contingency(table)
```

The table must contain the observed counts **without** the row and column totals.

**Important:** For $2\times 2$ tables, a continuity correction is applied by default. Use `correction=False` to match the standard formula.

```python
table = np.array([
    [45, 105],
    [30, 120]
])

stats.chi2_contingency(table, correction=False)
# statistic = 4.0, pvalue = 0.0455
```

### From a DataFrame

```python
import pandas as pd

table = pd.crosstab(df["occupation"], df["transport"])

stats.chi2_contingency(table)
```

### Goodness-of-Fit

```python
observed = np.array([15, 22, 18, 25, 17, 23])

# Equal expected frequencies
stats.chisquare(observed)

# Specified expected frequencies
expected = 120 * np.array([1/6, 1/6, 1/6, 1/6, 1/6, 1/6])
stats.chisquare(observed, f_exp=expected)
# statistic = 3.8, pvalue = 0.579
```

If parameters have been estimated from the data, use `ddof` to reduce the degrees of freedom:

```python
stats.chisquare(observed, f_exp=expected, ddof=1)
```

### Manual Calculation

```python
table = np.array([
    [60, 30, 10],
    [30, 30, 40]
])

row_totals = table.sum(axis=1)
column_totals = table.sum(axis=0)
n = table.sum()

expected = np.outer(row_totals, column_totals) / n

chi2_obs = np.sum((table - expected) ** 2 / expected)
dof = (table.shape[0] - 1) * (table.shape[1] - 1)

p_value = stats.chi2.sf(chi2_obs, df=dof)
critical_value = stats.chi2.ppf(0.95, df=dof)
```

## Exam Notes

- Test statistic: $\chi^2=\sum(o-e)^2/e$.
- Goodness-of-fit: $e_i=np_{i,0}$ and $\nu=k-1$.
- Independence: $e_{ij}=$ row total $\cdot$ column total / grand total, and $\nu=(r-1)(c-1)$.
- Do not include the totals when counting rows and columns.
- The test is upper-tailed: $p=P(\chi^2>\chi^2_{obs})$, calculated with `sf()`.
- All expected frequencies should be at least 5.
- Divide by the expected count, not by the observed count.
- Use counts, never proportions, in the test statistic.
- For a $2\times 2$ table, $\chi^2=z^2$ and the p-value equals that of the two-proportion test.
- $\chi^2_{0.95}(1)=3.841$ and $\chi^2_{0.95}(2)=5.991$.
- The null hypothesis is independence, or equal distributions.
- `chi2_contingency()` returns the statistic, the p-value, the degrees of freedom and the expected counts.
