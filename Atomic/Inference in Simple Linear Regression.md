The estimated regression coefficients are calculated from a sample and are therefore uncertain. Inference in regression uses standard errors, hypothesis tests and confidence intervals to draw conclusions about the true relationship in the population.

## Main Concepts

### Sampling Distribution of the Coefficients

Under the model assumptions, the estimators are unbiased and normally distributed:

$$
\hat{\beta}_1\sim N\left(\beta_1,\frac{\sigma^2}{S_{xx}}\right)
$$

$$
\hat{\beta}_0\sim N\left(\beta_0,\ \sigma^2\left(\frac{1}{n}+\frac{\bar{x}^2}{S_{xx}}\right)\right)
$$

Where:

$$
S_{xx}=\sum_{i=1}^{n}(x_i-\bar{x})^2=(n-1)s_x^2
$$

### Standard Errors

Since $\sigma$ is unknown, it is replaced by the residual standard error:

$$
\hat{\sigma}=\sqrt{\frac{RSS}{n-2}}
$$

The standard errors are:

$$
SE(\hat{\beta}_1)=\frac{\hat{\sigma}}{\sqrt{S_{xx}}}
$$

$$
SE(\hat{\beta}_0)=\hat{\sigma}\sqrt{\frac{1}{n}+\frac{\bar{x}^2}{S_{xx}}}
$$

The slope is estimated more precisely when:
- The residual standard error $\hat{\sigma}$ is small.
- The sample size `n` is large.
- The $x$ values are widely spread, giving a large $S_{xx}$.

### Degrees of Freedom

All inference in simple linear regression uses the t-distribution with:

$$
\nu=n-2
$$

Two degrees of freedom are lost because two parameters are estimated.

## Testing the Regression Slope

### Hypotheses

The most important test is whether there is a linear relationship between $x$ and $Y$:

$$
H_0:\beta_1=0, \qquad H_1:\beta_1\neq 0
$$

If $\beta_1=0$, the mean of $Y$ does not depend on $x$.

### Test Statistic

$$
t_{obs}=\frac{\hat{\beta}_1}{SE(\hat{\beta}_1)}
$$

Under $H_0$, the test statistic follows a t-distribution with $n-2$ degrees of freedom.

To test a general value $H_0:\beta_1=\beta_{0,1}$:

$$
t_{obs}=\frac{\hat{\beta}_1-\beta_{0,1}}{SE(\hat{\beta}_1)}
$$

The regression output only reports the test of zero. Any other hypothesised value must be tested manually or with the confidence interval.

### P-Values

$$
p=2\cdot P(T>\lvert t_{obs}\rvert)
$$

| Result | Conclusion |
|---|---|
| $p<\alpha$ | Reject $H_0$: there is a significant linear relationship between $x$ and $Y$ |
| $p\geq\alpha$ | Do not reject $H_0$: a linear relationship cannot be demonstrated |

### Testing the Intercept

$$
H_0:\beta_0=0, \qquad t_{obs}=\frac{\hat{\beta}_0}{SE(\hat{\beta}_0)}
$$

This tests whether the line passes through the origin. It is rarely of interest, and a non-significant intercept is not a reason to remove it from the model.

## Confidence Intervals for Coefficients

$$
\hat{\beta}_1\pm t_{1-\alpha/2}(n-2)\cdot SE(\hat{\beta}_1)
$$

$$
\hat{\beta}_0\pm t_{1-\alpha/2}(n-2)\cdot SE(\hat{\beta}_0)
$$

If the confidence interval for the slope does not contain `0`, the slope is significantly different from zero at the corresponding level.

The confidence interval can be used to test any hypothesised value: values outside the interval are rejected.

## F-Tests

The F-test examines whether the model as a whole explains a significant part of the variation in $Y$.

$$
F_{obs}=\frac{ESS/1}{RSS/(n-2)}=\frac{(TSS-RSS)/1}{RSS/(n-2)}
$$

Under $H_0:\beta_1=0$:

$$
F\sim F(1,\ n-2)
$$

In **simple** linear regression, the F-test is equivalent to the two-sided t-test of the slope:

$$
F_{obs}=t_{obs}^2
$$

The two tests give exactly the same p-value. The F-test can also be expressed using $R^2$:

$$
F_{obs}=\frac{R^2}{1-R^2}\cdot(n-2)
$$

## Confidence and Prediction Intervals

For a new value $x_{new}$, the fitted value is $\hat{y}_{new}=\hat{\beta}_0+\hat{\beta}_1x_{new}$. Two different intervals can be calculated.

### Confidence Interval for the Mean Response

Describes the uncertainty of the **regression line**, the mean of $Y$ at $x_{new}$:

$$
\hat{y}_{new}\pm t_{1-\alpha/2}(n-2)\cdot\hat{\sigma}\sqrt{\frac{1}{n}+\frac{(x_{new}-\bar{x})^2}{S_{xx}}}
$$

### Prediction Interval for a New Observation

Describes the uncertainty of a **single new observation** at $x_{new}$:

$$
\hat{y}_{new}\pm t_{1-\alpha/2}(n-2)\cdot\hat{\sigma}\sqrt{1+\frac{1}{n}+\frac{(x_{new}-\bar{x})^2}{S_{xx}}}
$$

### Comparison

| | Confidence interval | Prediction interval |
|---|---|---|
| Concerns | The mean of $Y$ at $x_{new}$ | One new observation at $x_{new}$ |
| Sources of uncertainty | Estimation of the line | Estimation of the line and the random error |
| Width | Narrower | Always wider |
| As $n\rightarrow\infty$ | Width approaches `0` | Width approaches $\pm z\cdot\sigma$ |

Both intervals are narrowest at $x_{new}=\bar{x}$ and become wider further away from $\bar{x}$.

## Inference for the Correlation

Testing $H_0:\rho=0$ is equivalent to testing $H_0:\beta_1=0$:

$$
t_{obs}=\frac{r\sqrt{n-2}}{\sqrt{1-r^2}}\sim t(n-2)
$$

## Interpreting Regression Output

A `statsmodels` summary for the worked example:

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
| `coef` | Estimated coefficient, $\hat{\beta}$ |
| `std err` | Standard error, $SE(\hat{\beta})$ |
| `t` | Test statistic, `coef / std err` |
| `P>\|t\|` | Two-sided p-value for $H_0:\beta=0$ |
| `[0.025  0.975]` | 95% confidence interval for the coefficient |
| `Df Residuals` | $n-2$ |
| `F-statistic` | Overall F-statistic |
| `Prob (F-statistic)` | P-value of the F-test |

Relationships that can be used to reconstruct missing values:

$$
t=\frac{\text{coef}}{\text{std err}}, \qquad \text{CI}=\text{coef}\pm t_{0.975}(\text{Df Residuals})\cdot\text{std err}, \qquad F=t_{slope}^2
$$

A p-value shown as `0.000` means that it is smaller than 0.0005, not that it is exactly zero.

## Worked Example

For the data $x=(1,2,3,4,5)$ and $y=(2.1,3.9,6.2,7.8,10.1)$:

$$
\hat{\beta}_0=0.05, \quad \hat{\beta}_1=1.99, \quad \hat{\sigma}=0.189, \quad S_{xx}=10, \quad \bar{x}=3, \quad n=5
$$

**Standard error of the slope:**

$$
SE(\hat{\beta}_1)=\frac{0.189}{\sqrt{10}}=0.0597
$$

**Test of the slope:**

$$
t_{obs}=\frac{1.99}{0.0597}=33.32, \qquad p=2\cdot P(T>33.32)=0.00006 \quad (3\text{ degrees of freedom})
$$

The slope is significantly different from zero.

**95% confidence interval for the slope**, with $t_{0.975}(3)=3.182$:

$$
1.99\pm 3.182\cdot 0.0597=1.99\pm 0.19=[1.80,\ 2.18]
$$

**Test of $H_0:\beta_1=2$:** The value 2 lies inside the confidence interval, so the hypothesis is not rejected. Directly:

$$
t_{obs}=\frac{1.99-2}{0.0597}=-0.17
$$

**Standard error of the intercept:**

$$
SE(\hat{\beta}_0)=0.189\sqrt{\frac{1}{5}+\frac{3^2}{10}}=0.198
$$

$$
t_{obs}=\frac{0.05}{0.198}=0.25, \qquad p=0.82
$$

The intercept is not significantly different from zero.

**F-test:**

$$
F_{obs}=33.32^2=1110
$$

**Intervals at $x_{new}=4$**, where $\hat{y}_{new}=8.01$:

$$
\text{Confidence interval: } 8.01\pm 3.182\cdot 0.189\sqrt{\frac{1}{5}+\frac{(4-3)^2}{10}}=8.01\pm 0.33=[7.68,\ 8.34]
$$

$$
\text{Prediction interval: } 8.01\pm 3.182\cdot 0.189\sqrt{1+\frac{1}{5}+\frac{(4-3)^2}{10}}=8.01\pm 0.69=[7.32,\ 8.70]
$$

## Python Reference

```python
import pandas as pd
import scipy.stats as stats
import statsmodels.formula.api as smf

df = pd.DataFrame({
    "x": [1, 2, 3, 4, 5],
    "y": [2.1, 3.9, 6.2, 7.8, 10.1]
})

model = smf.ols("y ~ x", data=df).fit()

model.params        # Coefficients
model.bse           # Standard errors
model.tvalues       # t-statistics
model.pvalues       # P-values
model.conf_int()    # 95% confidence intervals
model.conf_int(alpha=0.01)  # 99% confidence intervals
model.fvalue        # F-statistic
model.f_pvalue      # P-value of the F-test
model.df_resid      # Residual degrees of freedom
```

### Confidence and Prediction Intervals

```python
new_data = pd.DataFrame({"x": [4]})

prediction = model.get_prediction(new_data)
prediction.summary_frame(alpha=0.05)
```

| Column | Meaning |
|---|---|
| `mean` | Fitted value |
| `mean_se` | Standard error of the fitted mean |
| `mean_ci_lower`, `mean_ci_upper` | Confidence interval for the mean response |
| `obs_ci_lower`, `obs_ci_upper` | Prediction interval for a new observation |

### Manual Test of a General Hypothesis

```python
beta_1 = model.params["x"]
se = model.bse["x"]

# H0: slope = 2
t_obs = (beta_1 - 2) / se
p_value = 2 * stats.t.sf(abs(t_obs), df=model.df_resid)
```

## Exam Notes

- Inference in simple linear regression uses the t-distribution with $n-2$ degrees of freedom.
- $SE(\hat{\beta}_1)=\hat{\sigma}/\sqrt{S_{xx}}$.
- Test of the slope: $t_{obs}=\hat{\beta}_1/SE(\hat{\beta}_1)$ for $H_0:\beta_1=0$.
- A significant slope means there is evidence of a linear relationship.
- Confidence interval: $\hat{\beta}_1\pm t_{1-\alpha/2}(n-2)\cdot SE(\hat{\beta}_1)$.
- In the output, `t = coef / std err`.
- The reported p-values test whether each coefficient is zero.
- In simple linear regression, $F=t^2$ and the p-values are identical.
- A confidence interval for the mean response is narrower than a prediction interval.
- Both intervals are narrowest at $\bar{x}$.
- `P>|t| = 0.000` means $p<0.0005$.
- The number of observations is `Df Residuals` plus the number of estimated coefficients.
