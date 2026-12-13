This note collects the `statsmodels` functions used for regression analysis and explains how to read a regression summary. Digital aids are not permitted in the exam, so the emphasis is on recognising code and interpreting output.

## Imports

```python
import numpy as np
import pandas as pd
import statsmodels.api as sm
import statsmodels.formula.api as smf
```

## Fitting a Model

### `statsmodels.formula.api.ols()`

`smf.ols()` defines an ordinary least squares regression model from a formula and a DataFrame.

```python
model_spec = smf.ols("y ~ x", data=df)
```

The formula has the form `dependent ~ independent`. The variable names must match the column names in the DataFrame. An intercept is included automatically.

| Formula | Model |
|---|---|
| `"y ~ x"` | Simple linear regression |
| `"y ~ x1 + x2"` | Multiple linear regression |
| `"y ~ x + C(group)"` | With a categorical predictor |
| `"y ~ x1 * x2"` | With main effects and interaction |
| `"y ~ x1:x2"` | Interaction term only |
| `"y ~ x + I(x**2)"` | With a quadratic term |
| `"np.log(y) ~ x"` | Log-transformed dependent variable |
| `"y ~ x - 1"` | Without an intercept |
| `"y ~ C(group)"` | One-way ANOVA |

### `smf.ols().fit()`

`fit()` estimates the coefficients and returns a results object.

```python
model = smf.ols("y ~ x", data=df).fit()
```

Defining the model does not estimate anything. All results are obtained from the object returned by `fit()`.

## Results

### `model.summary()`

Prints the complete regression table.

```python
print(model.summary())
```

### `model.params`

The estimated coefficients as a Pandas Series.

```python
model.params
# Intercept    0.05
# x            1.99

model.params["x"]           # Slope
model.params["Intercept"]   # Intercept
```

### `model.pvalues`

The two-sided p-values for the tests of $H_0:\beta_j=0$.

```python
model.pvalues
model.pvalues["x"]
```

### `model.conf_int()`

Confidence intervals for the coefficients. The default is 95%.

```python
model.conf_int()
#                   0         1
# Intercept -0.580360  0.680360
# x          1.799939  2.180061

# 99% confidence intervals
model.conf_int(alpha=0.01)
```

Column `0` is the lower limit and column `1` is the upper limit. The argument is `alpha`, not the confidence level.

### `model.predict()`

Calculates predicted values. New data must be supplied as a DataFrame with the same column names as the predictors.

```python
new_data = pd.DataFrame({"x": [4, 6]})

model.predict(new_data)
```

Without arguments, `model.predict()` returns the fitted values for the original data.

For confidence and prediction intervals:

```python
model.get_prediction(new_data).summary_frame(alpha=0.05)
```

| Column | Meaning |
|---|---|
| `mean` | Predicted value |
| `mean_se` | Standard error of the predicted mean |
| `mean_ci_lower`, `mean_ci_upper` | Confidence interval for the mean response |
| `obs_ci_lower`, `obs_ci_upper` | Prediction interval for a new observation |

### `model.resid`

The residuals, observed minus fitted values.

```python
model.resid
model.fittedvalues
```

### Other Attributes

| Attribute | Meaning |
|---|---|
| `model.bse` | Standard errors of the coefficients |
| `model.tvalues` | t-statistics |
| `model.rsquared` | $R^2$ |
| `model.rsquared_adj` | Adjusted $R^2$ |
| `model.fvalue` | F-statistic |
| `model.f_pvalue` | P-value of the F-test |
| `model.nobs` | Number of observations |
| `model.df_resid` | Residual degrees of freedom |
| `model.df_model` | Number of predictors |
| `model.ssr` | Residual sum of squares (RSS) |
| `model.ess` | Explained sum of squares |
| `model.centered_tss` | Total sum of squares (TSS) |
| `model.mse_resid` | Estimated error variance, $\hat{\sigma}^2$ |
| `model.scale` | Same as `mse_resid` |

The residual standard error is `np.sqrt(model.mse_resid)`.

## Interpreting Regression Summaries

### Example Output

```
                            OLS Regression Results
==============================================================================
Dep. Variable:                      y   R-squared:                       0.997
Model:                            OLS   Adj. R-squared:                  0.996
Method:                 Least Squares   F-statistic:                     1110.
Date:                Sat, 14 Nov 2026   Prob (F-statistic):           5.94e-05
Time:                        16:03:34   Log-Likelihood:                 2.5162
No. Observations:                   5   AIC:                            -1.032
Df Residuals:                       3   BIC:                            -1.814
Df Model:                           1
Covariance Type:            nonrobust
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      0.0500      0.198      0.252      0.817      -0.580       0.680
x              1.9900      0.060     33.321      0.000       1.800       2.180
==============================================================================
Omnibus:                          nan   Durbin-Watson:                   3.555
Prob(Omnibus):                    nan   Jarque-Bera (JB):                0.546
Skew:                          -0.282   Prob(JB):                        0.761
Kurtosis:                       1.482   Cond. No.                         8.37
==============================================================================
```

### Top Section: Model Information

| Field | Meaning |
|---|---|
| `Dep. Variable` | The dependent variable |
| `No. Observations` | Sample size, `n` |
| `Df Residuals` | $n-(p+1)$, degrees of freedom for the t-tests |
| `Df Model` | Number of predictors, `p` |
| `R-squared` | Proportion of variation explained |
| `Adj. R-squared` | $R^2$ adjusted for the number of predictors |
| `F-statistic` | Test statistic for $H_0$: all slope coefficients are zero |
| `Prob (F-statistic)` | P-value of the F-test |
| `AIC`, `BIC` | Model comparison criteria; lower is better |

### Middle Section: Coefficient Table

| Column | Meaning |
|---|---|
| `coef` | Estimated coefficient |
| `std err` | Standard error of the coefficient |
| `t` | Test statistic, `coef / std err` |
| `P>\|t\|` | Two-sided p-value for $H_0:\beta_j=0$ |
| `[0.025` | Lower limit of the 95% confidence interval |
| `0.975]` | Upper limit of the 95% confidence interval |

Each row is one coefficient. The row `Intercept` is $\hat{\beta}_0$, and the other rows are named after the predictors.

### Bottom Section: Residual Diagnostics

| Field | Meaning |
|---|---|
| `Omnibus`, `Prob(Omnibus)` | Test of normality of the residuals |
| `Jarque-Bera`, `Prob(JB)` | Test of normality of the residuals |
| `Skew` | Skewness of the residuals; `0` for a symmetric distribution |
| `Kurtosis` | Kurtosis of the residuals; `3` for a normal distribution |
| `Durbin-Watson` | Test for autocorrelation; values near `2` indicate independence |
| `Cond. No.` | Condition number; very large values indicate multicollinearity |

A small p-value for the Omnibus or Jarque-Bera test indicates non-normal residuals.

### Relationships in the Output

These relationships are used to calculate values that are missing or hidden in an exam question.

| Quantity | Calculation |
|---|---|
| t-statistic | `coef / std err` |
| Standard error | `coef / t` |
| Confidence interval | `coef ± t_crit · std err`, with `Df Residuals` degrees of freedom |
| Number of observations | `Df Residuals + Df Model + 1` |
| Number of predictors | `Df Model` |
| F-statistic in simple regression | $t_{slope}^2$ |
| Correlation in simple regression | $\pm\sqrt{R^2}$, with the sign of the slope |
| Adjusted $R^2$ | $1-(1-R^2)\frac{n-1}{n-p-1}$ |

### Reading the Example

- **Model:** $\hat{y}=0.05+1.99x$.
- **Sample size:** $3+1+1=5$ observations.
- **Slope:** $y$ increases by 1.99 on average when $x$ increases by one unit.
- **Significance of the slope:** $t=1.99/0.060=33.3$ and `P>|t| = 0.000`, so the slope is significantly different from zero.
- **Confidence interval for the slope:** $[1.80,\ 2.18]$, which does not contain `0`.
- **Intercept:** `P>|t| = 0.817`, so the intercept is not significantly different from zero.
- **Fit:** $R^2=0.997$, so 99.7% of the variation in $y$ is explained.
- **F-test:** `Prob (F-statistic) = 5.94e-05`, which is $0.0000594$. This is the exact p-value for the slope, since $F=t^2$ in simple regression.

### Categorical Predictors in the Output

```
                       coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------------
Intercept           41.4104     14.578      2.841      0.009      11.387      71.434
C(location)[T.B]    44.8811      7.514      5.973      0.000      29.406      60.356
C(location)[T.C]   -16.8891      7.586     -2.226      0.035     -32.513      -1.265
size                 2.9707      0.113     26.232      0.000       2.737       3.204
```

- `C(location)[T.B]` is the difference between category B and the reference category.
- The reference category, here A, is the one that is not listed.
- A variable with `k` categories occupies $k-1$ rows.

### Interaction Terms in the Output

A row named `x1:x2` or `C(group)[T.B]:x` is an interaction term. For a categorical and a numerical variable, it is the difference in slope between the category and the reference category.

## Model Diagnostics

```python
import matplotlib.pyplot as plt

# Residuals vs fitted values
plt.scatter(model.fittedvalues, model.resid)
plt.axhline(0, linestyle="--")
plt.xlabel("Fitted values")
plt.ylabel("Residuals")
plt.show()

# QQ-plot of the residuals
sm.qqplot(model.resid, line="q")
plt.show()
```

## ANOVA Tables and Model Comparison

```python
# ANOVA table for one model
sm.stats.anova_lm(model)

# F-test comparing two nested models
small = smf.ols("y ~ x1", data=df).fit()
large = smf.ols("y ~ x1 + x2 + x3", data=df).fit()

sm.stats.anova_lm(small, large)
```

## Alternatives

### SciPy

```python
import scipy.stats as stats

result = stats.linregress(x, y)

result.slope
result.intercept
result.rvalue            # Correlation; square it to obtain R-squared
result.pvalue            # P-value for the slope
result.stderr            # Standard error of the slope
result.intercept_stderr  # Standard error of the intercept
```

`stats.linregress()` only handles simple linear regression.

### NumPy

```python
slope, intercept = np.polyfit(x, y, deg=1)
```

`np.polyfit()` returns the highest-order coefficient first and provides no standard errors or p-values.

### Array Interface

```python
X = sm.add_constant(df[["x1", "x2"]])
model = sm.OLS(df["y"], X).fit()
```

With `sm.OLS()`, the intercept must be added manually using `sm.add_constant()`. The intercept row is then called `const`.

## Quick Reference

| Task | Code |
|---|---|
| Fit a model | `model = smf.ols("y ~ x", data=df).fit()` |
| Summary | `print(model.summary())` |
| Coefficients | `model.params` |
| Standard errors | `model.bse` |
| P-values | `model.pvalues` |
| Confidence intervals | `model.conf_int()` |
| Predictions | `model.predict(new_data)` |
| Prediction intervals | `model.get_prediction(new_data).summary_frame()` |
| Residuals | `model.resid` |
| Fitted values | `model.fittedvalues` |
| $R^2$ | `model.rsquared` |
| Residual standard error | `np.sqrt(model.mse_resid)` |

## Important Notes

- The formula is written as `"dependent ~ independent"`.
- `smf.ols()` includes an intercept automatically; `sm.OLS()` does not.
- `fit()` must be called before results are available.
- `model.conf_int()` takes `alpha`, so `alpha=0.01` gives 99% intervals.
- `model.predict()` requires a DataFrame with the predictor column names.
- `model.ssr` is the residual sum of squares, not the regression sum of squares.
- `P>|t|` is a two-sided p-value for the hypothesis that the coefficient is zero.
- `0.000` in the output means a p-value below 0.0005.
- `e-05` means that the decimal point is moved five places to the left.
- `Df Residuals` gives the degrees of freedom for all t-tests and confidence intervals in the table.
- The residual standard error is not printed in the summary; it is calculated as `np.sqrt(model.mse_resid)`.
