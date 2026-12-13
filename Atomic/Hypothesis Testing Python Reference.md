This note collects the Python functions used for hypothesis testing. Digital aids are not permitted in the exam, so the purpose is to recognise which test a given call performs and to interpret its output.

## Imports

```python
import numpy as np
import scipy.stats as stats
from statsmodels.stats.proportion import proportions_ztest
```

## Overview

| Function | Test | Null hypothesis |
|---|---|---|
| `stats.ttest_1samp(x, popmean)` | One-sample t-test | $\mu=\mu_0$ |
| `stats.ttest_ind(x1, x2, equal_var=False)` | Welch's two-sample t-test | $\mu_1=\mu_2$ |
| `stats.ttest_ind(x1, x2)` | Pooled two-sample t-test | $\mu_1=\mu_2$ |
| `stats.ttest_rel(x1, x2)` | Paired t-test | $\mu_d=0$ |
| `proportions_ztest(count, nobs, value)` | Proportion z-test | $p=p_0$ or $p_1=p_2$ |
| `stats.binomtest(k, n, p)` | Exact binomial test | $p=p_0$ |
| `stats.chi2_contingency(table)` | Chi-square test of independence | Variables are independent |
| `stats.chisquare(f_obs, f_exp)` | Chi-square goodness-of-fit test | Data follow the expected distribution |
| `stats.f_oneway(g1, g2, g3)` | One-way ANOVA | $\mu_1=\mu_2=\cdots=\mu_k$ |
| `stats.pearsonr(x, y)` | Test of correlation | $\rho=0$ |

## `stats.ttest_1samp()`

Tests whether the mean of one population equals a hypothesised value.

```python
data = np.array([48, 52, 55, 47, 51, 49, 53, 50])

result = stats.ttest_1samp(data, popmean=47)
```

Output:

```
TtestResult(statistic=3.8411, pvalue=0.0064, df=7)
```

| Field | Meaning |
|---|---|
| `statistic` | $t_{obs}=(\bar{x}-\mu_0)/(s/\sqrt{n})$ |
| `pvalue` | Two-sided p-value |
| `df` | Degrees of freedom, $n-1$ |

The sample size can be read from the output: $n=df+1$.

### One-Sided Tests

```python
# H1: mu > 47
stats.ttest_1samp(data, popmean=47, alternative="greater")

# H1: mu < 47
stats.ttest_1samp(data, popmean=47, alternative="less")
```

The default is `alternative="two-sided"`.

## `stats.ttest_ind()`

Tests whether the means of two **independent** populations are equal.

```python
x1 = np.array([52, 48, 55, 60, 47, 51, 58, 49])
x2 = np.array([45, 50, 42, 48, 44, 47, 43, 46])

# Welch's t-test (no assumption of equal variances)
result = stats.ttest_ind(x1, x2, equal_var=False)

# Pooled t-test (assumes equal variances)
result = stats.ttest_ind(x1, x2, equal_var=True)
```

**Important:** The default is `equal_var=True`, the pooled test. Welch's t-test requires `equal_var=False`.

| Output | Welch | Pooled |
|---|---|---|
| `df` | Not an integer | $n_1+n_2-2$ |

A non-integer `df` in the output identifies a Welch test.

The sign of `statistic` follows the order of the arguments. It is positive when the first sample has the larger mean.

### From Summary Statistics

```python
stats.ttest_ind_from_stats(
    mean1=52, std1=8, nobs1=25,
    mean2=47, std2=10, nobs2=30,
    equal_var=False
)
# statistic=2.0596, pvalue=0.0444
```

## `stats.ttest_rel()`

Tests whether the mean difference between **paired** observations is zero.

```python
before = np.array([12.1, 11.4, 13.2, 12.8, 11.9, 12.5])
after = np.array([11.5, 11.0, 12.1, 12.9, 11.2, 11.8])

result = stats.ttest_rel(before, after)
```

The two arrays must have the same length, and observation `i` in the first array must belong with observation `i` in the second.

Equivalent to:

```python
stats.ttest_1samp(before - after, popmean=0)
```

The degrees of freedom are the number of pairs minus one.

## `statsmodels.stats.proportion.proportions_ztest()`

Tests a hypothesis about one proportion or the difference between two proportions. Returns the z-statistic and the p-value.

### One Proportion

```python
z_obs, p_value = proportions_ztest(
    count=120,
    nobs=400,
    value=0.25,
    prop_var=0.25
)
# z_obs = 2.309, p_value = 0.021
```

Arguments:
- `count`: Number of successes.
- `nobs`: Number of observations.
- `value`: Hypothesised proportion $p_0$.
- `prop_var`: Proportion used in the standard error. Set it to $p_0$ to match the standard formula.

### Two Proportions

```python
z_obs, p_value = proportions_ztest(
    count=[45, 30],
    nobs=[150, 150]
)
# z_obs = 2.0, p_value = 0.046
```

For two samples, the pooled proportion is used in the standard error by default.

### One-Sided Tests

```python
proportions_ztest(count=120, nobs=400, value=0.25, alternative="larger")
proportions_ztest(count=120, nobs=400, value=0.25, alternative="smaller")
```

`statsmodels` uses `"larger"` and `"smaller"`, while SciPy uses `"greater"` and `"less"`.

## `stats.chi2_contingency()`

Tests whether two categorical variables are independent, using a contingency table of observed counts.

```python
table = np.array([
    [40, 30, 30],
    [20, 40, 40]
])

result = stats.chi2_contingency(table)

result.statistic       # Chi-square test statistic
result.pvalue          # P-value
result.dof             # Degrees of freedom
result.expected_freq   # Expected counts under independence
```

Output:

```
Chi2ContingencyResult(statistic=9.524, pvalue=0.0085, dof=2,
    expected_freq=array([[30., 35., 35.],
                         [30., 35., 35.]]))
```

| Field | Meaning |
|---|---|
| `statistic` | $\chi^2_{obs}=\sum(O-E)^2/E$ |
| `pvalue` | $P(\chi^2>\chi^2_{obs})$ |
| `dof` | $(r-1)(c-1)$ |
| `expected_freq` | Row total $\cdot$ column total / grand total |

**Important:** For $2\times 2$ tables, SciPy applies Yates' continuity correction by default. Use `correction=False` to obtain the standard formula.

```python
stats.chi2_contingency(table_2x2, correction=False)
```

The older unpacking syntax is also common:

```python
chi2, p_value, dof, expected = stats.chi2_contingency(table)
```

## `stats.chisquare()`

Tests whether observed counts follow a specified distribution.

```python
observed = np.array([15, 22, 18, 25, 17, 23])

# Equal expected counts by default
stats.chisquare(observed)
# statistic=3.8, pvalue=0.579

# Specified expected counts
expected = np.array([20, 20, 20, 20, 20, 20])
stats.chisquare(observed, f_exp=expected)
```

The degrees of freedom are $k-1$. The observed and expected counts must have the same total.

## `stats.f_oneway()`

Tests whether several independent groups have the same mean.

```python
a = [5, 6, 7, 6, 6]
b = [8, 9, 7, 8, 8]
c = [6, 5, 7, 6, 6]

stats.f_oneway(a, b, c)
# F_onewayResult(statistic=13.333, pvalue=0.00089)
```

## Manual P-Value Calculations

| Test statistic | Two-sided p-value |
|---|---|
| `z_obs` | `2 * stats.norm.sf(abs(z_obs))` |
| `t_obs` | `2 * stats.t.sf(abs(t_obs), df)` |
| `chi2_obs` (categorical) | `stats.chi2.sf(chi2_obs, df)` |
| `f_obs` (ANOVA, regression) | `stats.f.sf(f_obs, dfn, dfd)` |

| Alternative | One-sided p-value |
|---|---|
| Greater | `stats.t.sf(t_obs, df)` |
| Less | `stats.t.cdf(t_obs, df)` |

Chi-square and F tests for categorical data, ANOVA and regression are upper-tailed, so the p-value is not doubled.

## Critical Values

| Test | Critical value |
|---|---|
| Two-sided z-test | `stats.norm.ppf(1 - alpha/2)` |
| Two-sided t-test | `stats.t.ppf(1 - alpha/2, df)` |
| One-sided t-test | `stats.t.ppf(1 - alpha, df)` |
| Chi-square test | `stats.chi2.ppf(1 - alpha, df)` |
| F-test | `stats.f.ppf(1 - alpha, dfn, dfd)` |

## Interpreting P-Values and Test Outputs

### Reading the Output

1. Identify the test from the function name and arguments.
2. Identify the null hypothesis that the function tests.
3. Read the test statistic and its sign.
4. Read the p-value and compare it with $\alpha$.
5. State the conclusion in context.

### Scientific Notation

Python often prints small p-values in scientific notation.

| Output | Value |
|---|---|
| `5.94e-05` | 0.0000594 |
| `1.2e-03` | 0.0012 |
| `4.5e-02` | 0.045 |
| `2.3e-01` | 0.23 |

A p-value such as `5.94e-05` is very small, not approximately 5.94.

### Decision

| P-value | Decision at $\alpha=0.05$ |
|---|---|
| `pvalue < 0.05` | Reject $H_0$ |
| `pvalue >= 0.05` | Do not reject $H_0$ |

### Converting Between One-Sided and Two-Sided P-Values

For t-tests and z-tests, when the observed effect is in the direction of the alternative:

$$
p_{one\text{-}sided}=\frac{p_{two\text{-}sided}}{2}
$$

When the observed effect is in the opposite direction:

$$
p_{one\text{-}sided}=1-\frac{p_{two\text{-}sided}}{2}
$$

## Checking Assumptions

```python
import matplotlib.pyplot as plt
import statsmodels.api as sm

# QQ-plot for normality
sm.qqplot(data, line="q")
plt.show()

# Alternative with SciPy
stats.probplot(data, dist="norm", plot=plt)
plt.show()
```

## Important Notes

- `ttest_1samp` is for one sample, `ttest_ind` for independent samples and `ttest_rel` for paired samples.
- `ttest_ind` performs the pooled test by default; Welch requires `equal_var=False`.
- All SciPy tests return two-sided p-values unless `alternative` is specified.
- SciPy uses `"greater"` and `"less"`; `statsmodels` uses `"larger"` and `"smaller"`.
- `chi2_contingency` takes a table of observed **counts**, not proportions.
- `chi2_contingency` applies a continuity correction for $2\times 2$ tables by default.
- `proportions_ztest` requires `prop_var=p_0` to match the one-sample formula.
- The degrees of freedom in the output reveal the sample size or the table dimensions.
- A p-value in scientific notation with a negative exponent is a small number.
- A test function only reports the result; the assumptions must be checked separately.
