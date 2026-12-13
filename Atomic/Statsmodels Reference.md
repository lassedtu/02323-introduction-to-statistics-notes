`statsmodels` provides statistical models and tests with detailed output tables. In this course it is used for linear regression, ANOVA, proportion tests and QQ-plots.

## Imports

```python
import statsmodels.api as sm
import statsmodels.formula.api as smf
from statsmodels.stats.proportion import proportion_confint, proportions_ztest
```

| Module | Alias | Contents |
|---|---|---|
| `statsmodels.formula.api` | `smf` | Models specified with formulas, such as `smf.ols()` |
| `statsmodels.api` | `sm` | ANOVA tables, QQ-plots, array-based models |
| `statsmodels.stats.proportion` | | Tests and confidence intervals for proportions |
| `statsmodels.stats.power` | | Power and sample size calculations |
| `statsmodels.stats.multicomp` | | Multiple comparisons |

## Linear Regression

### Fitting a Model

```python
model = smf.ols("y ~ x", data=df).fit()
```

The data must be a DataFrame, and the formula refers to its column names.

### Formulas

| Formula | Model |
|---|---|
| `"y ~ x"` | Simple linear regression |
| `"y ~ x1 + x2"` | Multiple linear regression |
| `"y ~ C(group)"` | One-way ANOVA |
| `"y ~ x + C(group)"` | Numerical and categorical predictors |
| `"y ~ x1 * x2"` | Main effects and interaction |
| `"y ~ x1:x2"` | Interaction only |
| `"y ~ x + I(x**2)"` | Quadratic term |
| `"np.log(y) ~ x"` | Transformed response |
| `"y ~ x - 1"` | No intercept |

- `~` separates the dependent variable from the predictors.
- `+` adds a predictor.
- `C()` treats a variable as categorical.
- `I()` protects arithmetic, so that `**` and `+` are interpreted mathematically.

### Results Attributes

| Attribute or method | Returns |
|---|---|
| `model.summary()` | Complete regression table |
| `model.params` | Coefficients |
| `model.bse` | Standard errors |
| `model.tvalues` | t-statistics |
| `model.pvalues` | P-values |
| `model.conf_int(alpha=0.05)` | Confidence intervals |
| `model.fittedvalues` | Fitted values |
| `model.resid` | Residuals |
| `model.predict(new_data)` | Predictions |
| `model.get_prediction(new_data).summary_frame()` | Predictions with intervals |
| `model.rsquared`, `model.rsquared_adj` | $R^2$ and adjusted $R^2$ |
| `model.fvalue`, `model.f_pvalue` | F-statistic and its p-value |
| `model.nobs` | Number of observations |
| `model.df_resid`, `model.df_model` | Degrees of freedom |
| `model.ssr` | Residual sum of squares |
| `model.mse_resid` | Estimated error variance |

## Regression Summaries

```python
print(model.summary())
```

```
==============================================================================
Dep. Variable:                      y   R-squared:                       0.997
Model:                            OLS   Adj. R-squared:                  0.996
Method:                 Least Squares   F-statistic:                     1110.
No. Observations:                   5   Prob (F-statistic):           5.94e-05
Df Residuals:                       3
Df Model:                           1
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      0.0500      0.198      0.252      0.817      -0.580       0.680
x              1.9900      0.060     33.321      0.000       1.800       2.180
==============================================================================
```

| Field | Meaning |
|---|---|
| `No. Observations` | `n` |
| `Df Residuals` | $n-(p+1)$ |
| `Df Model` | Number of predictors, `p` |
| `R-squared` | Proportion of variation explained |
| `Adj. R-squared` | $R^2$ penalised for the number of predictors |
| `F-statistic`, `Prob (F-statistic)` | Overall test that all slopes are zero |
| `coef` | Estimated coefficient |
| `std err` | Standard error |
| `t` | `coef / std err` |
| `P>\|t\|` | Two-sided p-value for $H_0:\beta_j=0$ |
| `[0.025  0.975]` | 95% confidence interval |

See [[Regression Python Reference]] for a detailed description.

## Confidence Intervals

### Regression Coefficients

```python
model.conf_int()            # 95%
model.conf_int(alpha=0.10)  # 90%
model.conf_int(alpha=0.01)  # 99%
```

### Predictions

```python
import pandas as pd

new_data = pd.DataFrame({"x": [4]})

model.get_prediction(new_data).summary_frame(alpha=0.05)
```

```
   mean   mean_se  mean_ci_lower  mean_ci_upper  obs_ci_lower  obs_ci_upper
0  8.01  0.103441       7.680805       8.339195      7.324726      8.695274
```

| Columns | Interval |
|---|---|
| `mean_ci_lower`, `mean_ci_upper` | Confidence interval for the mean response |
| `obs_ci_lower`, `obs_ci_upper` | Prediction interval for a new observation |

### Proportions

```python
proportion_confint(count=120, nobs=400, alpha=0.05, method="normal")
# (0.2551, 0.3449)
```

| `method` | Interval |
|---|---|
| `"normal"` | Standard formula, $\hat{p}\pm z\sqrt{\hat{p}(1-\hat{p})/n}$ |
| `"wilson"` | Wilson score interval, better for small samples |
| `"beta"` | Exact (Clopper-Pearson) interval |

### Difference Between Two Proportions

```python
from statsmodels.stats.proportion import confint_proportions_2indep

confint_proportions_2indep(45, 150, 30, 150, method="wald")
# (0.0027, 0.1973)
```

## Proportion Tests

### One Proportion

```python
z_obs, p_value = proportions_ztest(
    count=120,
    nobs=400,
    value=0.25,
    prop_var=0.25
)
# (2.309, 0.0209)
```

### Two Proportions

```python
z_obs, p_value = proportions_ztest(
    count=[45, 30],
    nobs=[150, 150]
)
# (2.0, 0.0455)
```

### Arguments

| Argument | Meaning |
|---|---|
| `count` | Number of successes; a list for two samples |
| `nobs` | Number of observations; a list for two samples |
| `value` | Hypothesised proportion, or hypothesised difference |
| `alternative` | `"two-sided"` (default), `"larger"` or `"smaller"` |
| `prop_var` | Proportion used in the standard error for one sample |

The function returns a tuple with the z-statistic first and the p-value second.

**Important:** For one sample, the default standard error uses $\hat{p}$. Set `prop_var` to the hypothesised value to use $p_0$, as in the standard formula.

## ANOVA

### One-Way ANOVA Table

```python
model = smf.ols("value ~ C(group)", data=df).fit()

sm.stats.anova_lm(model)
```

```
            df     sum_sq   mean_sq          F    PR(>F)
C(group)   2.0  13.333333  6.666667  13.333333  0.000893
Residual  12.0   6.000000  0.500000        NaN       NaN
```

| Column | Meaning |
|---|---|
| `df` | Degrees of freedom |
| `sum_sq` | Sum of squares |
| `mean_sq` | Mean square, `sum_sq / df` |
| `F` | F-statistic, the ratio of the two mean squares |
| `PR(>F)` | P-value |

The data must be in long format: one column with the values and one column identifying the group.

### Comparing Nested Models

```python
small = smf.ols("y ~ x1", data=df).fit()
large = smf.ols("y ~ x1 + x2 + C(group)", data=df).fit()

sm.stats.anova_lm(small, large)
```

```
   df_resid           ssr  df_diff       ss_diff          F        Pr(>F)
0      27.0  25602.426123      0.0           NaN        NaN           NaN
1      25.0   6751.539311      2.0  18850.886812  34.901091  5.807925e-08
```

| Column | Meaning |
|---|---|
| `df_resid` | Residual degrees of freedom of each model |
| `ssr` | Residual sum of squares of each model |
| `df_diff` | Number of additional parameters |
| `ss_diff` | Reduction in the residual sum of squares |
| `F`, `Pr(>F)` | Test of whether the additional parameters are all zero |

A small p-value means that the larger model fits significantly better.

### Post-Hoc Comparisons

```python
# Pairwise t-tests with Bonferroni correction
model.t_test_pairwise("C(group)", method="bonferroni").result_frame

# Tukey's method
from statsmodels.stats.multicomp import pairwise_tukeyhsd

print(pairwise_tukeyhsd(df["value"], df["group"], alpha=0.05))
```

```
Multiple Comparison of Means - Tukey HSD, FWER=0.05
===================================================
group1 group2 meandiff p-adj  lower   upper  reject
---------------------------------------------------
     A      B      2.0 0.002  0.8069  3.1931   True
     A      C      0.0   1.0 -1.1931  1.1931  False
     B      C     -2.0 0.002 -3.1931 -0.8069   True
---------------------------------------------------
```

| Column | Meaning |
|---|---|
| `meandiff` | Mean of `group2` minus mean of `group1` |
| `p-adj` | P-value adjusted for multiple comparisons |
| `lower`, `upper` | Simultaneous confidence interval for the difference |
| `reject` | `True` if the two groups differ significantly |

## Statistical Model Output

### QQ-Plots

```python
import matplotlib.pyplot as plt

# QQ-plot of data
sm.qqplot(data, line="q")
plt.show()

# QQ-plot of regression residuals
sm.qqplot(model.resid, line="q")
plt.show()
```

| `line` | Reference line |
|---|---|
| `"q"` | Through the first and third quartiles |
| `"s"` | Standardised line based on the mean and standard deviation |
| `"45"` | 45-degree line, for standardised data |

### Residual Plot

```python
plt.scatter(model.fittedvalues, model.resid)
plt.axhline(0, linestyle="--")
plt.xlabel("Fitted values")
plt.ylabel("Residuals")
plt.show()
```

### Power and Sample Size

```python
from statsmodels.stats.power import TTestPower, TTestIndPower

# One-sample t-test: required sample size
TTestPower().solve_power(effect_size=0.5, alpha=0.05, power=0.80)

# Two-sample t-test: required sample size per group
TTestIndPower().solve_power(effect_size=0.5, alpha=0.05, power=0.80, ratio=1)

# Power for a given sample size
TTestPower().solve_power(effect_size=0.5, nobs=25, alpha=0.05)
```

`effect_size` is the standardised difference $\delta/\sigma$. The argument left out, or set to `None`, is the one that is calculated.

### Array Interface

```python
X = sm.add_constant(df[["x1", "x2"]])
model = sm.OLS(df["y"], X).fit()
```

`sm.OLS()` takes the response first and the predictors second, and does not add an intercept automatically. In the output, the intercept is named `const`.

## Differences from SciPy

| | SciPy | `statsmodels` |
|---|---|---|
| One-sided alternatives | `"greater"`, `"less"` | `"larger"`, `"smaller"` |
| Confidence level argument | `confidence_level=0.95` | `alpha=0.05` |
| Result | Object with `statistic` and `pvalue` | Tuple or results object |
| Regression | `stats.linregress()`, simple only | `smf.ols()`, general |
| ANOVA | `stats.f_oneway()`, F and p only | `sm.stats.anova_lm()`, full table |

## Quick Reference

| Task | Code |
|---|---|
| Fit a regression | `smf.ols("y ~ x", data=df).fit()` |
| Regression table | `model.summary()` |
| Coefficient intervals | `model.conf_int()` |
| Prediction with intervals | `model.get_prediction(new).summary_frame()` |
| ANOVA table | `sm.stats.anova_lm(model)` |
| Compare nested models | `sm.stats.anova_lm(small, large)` |
| Proportion interval | `proportion_confint(x, n, alpha=0.05, method="normal")` |
| Proportion test | `proportions_ztest(x, n, value=p0, prop_var=p0)` |
| Two-proportion test | `proportions_ztest([x1, x2], [n1, n2])` |
| QQ-plot | `sm.qqplot(data, line="q")` |
| Sample size | `TTestPower().solve_power(effect_size, alpha, power)` |

## Important Notes

- A model must be fitted with `.fit()` before results are available.
- Formulas include an intercept automatically; `sm.OLS()` does not.
- `statsmodels` functions use `alpha`, not the confidence level.
- `proportions_ztest()` returns the z-statistic and the p-value as a tuple.
- Use `prop_var=p0` in a one-sample proportion test to match the standard formula.
- One-sided alternatives are named `"larger"` and `"smaller"`.
- `sm.stats.anova_lm()` requires a fitted `ols` model with the factor wrapped in `C()`.
- The ANOVA table has no total row; add the sums of squares to obtain the total.
- `model.ssr` is the residual sum of squares.
- `model.predict()` requires a DataFrame with the same column names as the predictors.
