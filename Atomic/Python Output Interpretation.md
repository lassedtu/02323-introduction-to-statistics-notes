The exam is taken without a computer, but many questions show Python code or output and ask for an interpretation or a missing value. This note explains how to read the most common outputs.

## General Approach

1. Identify the function, which determines the test or model.
2. Identify the arguments, which determine the hypotheses and the variant of the method.
3. Read the test statistic, the degrees of freedom and the p-value.
4. Compare the p-value with the significance level.
5. State the conclusion in terms of the problem.

### Scientific Notation

| Output | Value |
|---|---|
| `1.5e+03` | 1500 |
| `2.3e-01` | 0.23 |
| `4.5e-02` | 0.045 |
| `8.9e-04` | 0.00089 |
| `5.94e-05` | 0.0000594 |
| `1.37e-18` | Practically zero |

`e-05` means that the decimal point is moved five places to the left. A p-value with a negative exponent of 3 or more is far below 0.05.

### Other Notation

| Output | Meaning |
|---|---|
| `np.float64(2.06)` | The number 2.06 |
| `nan` | Not a number; missing or not applicable |
| `0.000` | Smaller than 0.0005, not exactly zero |
| `array([...])` | A NumPy array of values |

## Reading SciPy Test Results

### One-Sample T-Test

```python
stats.ttest_1samp(data, popmean=47)
```

```
TtestResult(statistic=1.875, pvalue=0.0730, df=24)
```

| Field | Interpretation |
|---|---|
| Function and `popmean` | $H_0:\mu=47$ against $H_1:\mu\neq 47$ |
| `statistic` | $t_{obs}=(\bar{x}-47)/(s/\sqrt{n})=1.875$ |
| `df` | $n-1=24$, so $n=25$ |
| `pvalue` | $2\cdot P(T>1.875)=0.073$ |

Conclusion: $p>0.05$, so $H_0$ is not rejected at the 5% level. The positive statistic shows that the sample mean is above 47.

### Two-Sample T-Test

```python
stats.ttest_ind(x1, x2, equal_var=False)
```

```
TtestResult(statistic=2.0596, pvalue=0.0444, df=52.93)
```

| Field | Interpretation |
|---|---|
| `equal_var=False` | Welch's t-test |
| `statistic` | $t_{obs}=(\bar{x}_1-\bar{x}_2)/\sqrt{s_1^2/n_1+s_2^2/n_2}$ |
| `df` | Welch-Satterthwaite degrees of freedom; not an integer |
| `pvalue` | Two-sided p-value for $H_0:\mu_1=\mu_2$ |

Conclusion: $p<0.05$, so $H_0$ is rejected. The positive statistic shows that the first sample has the larger mean.

| Call | Test | `df` |
|---|---|---|
| `ttest_ind(x1, x2)` | Pooled | $n_1+n_2-2$ |
| `ttest_ind(x1, x2, equal_var=False)` | Welch | Not an integer |
| `ttest_rel(x1, x2)` | Paired | Number of pairs $-1$ |

### Chi-Square Test

```python
stats.chi2_contingency(table)
```

```
Chi2ContingencyResult(statistic=28.0, pvalue=8.32e-07, dof=2,
    expected_freq=array([[45., 30., 25.],
                         [45., 30., 25.]]))
```

| Field | Interpretation |
|---|---|
| `statistic` | $\chi^2_{obs}=\sum(o-e)^2/e=28.0$ |
| `dof` | $(r-1)(c-1)=2$ |
| `pvalue` | $P(\chi^2>28.0)=0.0000008$ |
| `expected_freq` | Expected counts under independence |

Conclusion: the p-value is far below 0.05, so independence is rejected. The dimensions of `expected_freq` show a $2\times 3$ table, and all expected counts are at least 5.

### One-Way ANOVA

```python
stats.f_oneway(a, b, c)
```

```
F_onewayResult(statistic=13.333, pvalue=0.00089)
```

The number of arguments is the number of groups. Conclusion: at least one group mean differs from the others.

### Correlation

```python
stats.pearsonr(x, y)
```

```
PearsonRResult(statistic=0.9987, pvalue=5.94e-05)
```

`statistic` is the correlation coefficient `r`, not a t-statistic. The p-value tests $H_0:\rho=0$.

### Linear Regression with SciPy

```python
stats.linregress(x, y)
```

```
LinregressResult(slope=1.99, intercept=0.05, rvalue=0.9987,
                 pvalue=5.94e-05, stderr=0.0597, intercept_stderr=0.198)
```

| Field | Meaning |
|---|---|
| `slope`, `intercept` | $\hat{\beta}_1$ and $\hat{\beta}_0$ |
| `rvalue` | Correlation `r`; $R^2$ is `rvalue**2` |
| `pvalue` | P-value for $H_0:\beta_1=0$ |
| `stderr` | Standard error of the slope |

## Reading P-Values

### Decision

| Output | Decision at $\alpha=0.05$ | Decision at $\alpha=0.01$ |
|---|---|---|
| `pvalue=0.0730` | Do not reject | Do not reject |
| `pvalue=0.0444` | Reject | Do not reject |
| `pvalue=0.00089` | Reject | Reject |
| `pvalue=8.32e-07` | Reject | Reject |

### Strength of Evidence

| P-value | Evidence against $H_0$ |
|---|---|
| Below 0.001 | Very strong |
| 0.001 to 0.01 | Strong |
| 0.01 to 0.05 | Some |
| 0.05 to 0.1 | Weak |
| Above 0.1 | Little or none |

### One-Sided and Two-Sided

SciPy reports two-sided p-values by default. If the question concerns a one-sided alternative and the estimate is in the direction of the alternative, halve the two-sided p-value.

### What the P-Value Means

The p-value is the probability of observing data at least as extreme as the actual data, assuming that the null hypothesis is true. It is not the probability that the null hypothesis is true.

## Reading Confidence Intervals

### From SciPy

```python
stats.t.interval(0.95, df=24, loc=50, scale=1.6)
```

```
(46.698, 53.302)
```

| Argument | Meaning |
|---|---|
| `0.95` | Confidence level |
| `df=24` | $n-1$, so $n=25$ |
| `loc=50` | Sample mean |
| `scale=1.6` | Standard error, $s/\sqrt{n}$ |

From the interval alone:

$$
\text{estimate}=\frac{46.698+53.302}{2}=50, \qquad ME=\frac{53.302-46.698}{2}=3.302
$$

$$
SE=\frac{ME}{t_{0.975}(24)}=\frac{3.302}{2.064}=1.6, \qquad s=SE\cdot\sqrt{n}=1.6\cdot 5=8
$$

### From a Test Result

```python
stats.ttest_ind(x1, x2, equal_var=False).confidence_interval(0.95)
```

```
ConfidenceInterval(low=0.131, high=9.869)
```

This is the interval for the difference $\mu_1-\mu_2$. Since it does not contain `0`, the difference is significant at the 5% level.

### Using an Interval for a Test

| Interval | Conclusion |
|---|---|
| Contains the hypothesised value | $H_0$ is not rejected |
| Does not contain the hypothesised value | $H_0$ is rejected |
| Interval for a difference contains `0` | No significant difference |
| Interval for a slope contains `0` | No significant linear relationship |

A 95% interval corresponds to a test at the 5% level, and a 99% interval to a test at the 1% level.

## Interpreting Regression Summaries

```
==============================================================================
Dep. Variable:                  price   R-squared:                       0.970
Model:                            OLS   Adj. R-squared:                  0.965
No. Observations:                  30   F-statistic:                     200.0
Df Residuals:                      25   Prob (F-statistic):           1.37e-18
Df Model:                           4
====================================================================================
                       coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------------
Intercept           41.4104     14.578      2.841      0.009      11.387      71.434
C(location)[T.B]    44.8811      7.514      5.973      0.000      29.406      60.356
C(location)[T.C]   -16.8891      7.586     -2.226      0.035     -32.513      -1.265
size                 2.9707      0.113     26.232      0.000       2.737       3.204
age                 -1.2020      0.281     -4.280      0.000      -1.780      -0.624
====================================================================================
```

### Step-by-Step Reading

| Question | Where to look | Answer |
|---|---|---|
| What is modelled? | `Dep. Variable` | `price` |
| How many observations? | `No. Observations` | 30 |
| How many predictors? | `Df Model` | 4 |
| Degrees of freedom for t-tests? | `Df Residuals` | 25 |
| How well does the model fit? | `R-squared` | 97.0% of the variation is explained |
| Is the model useful overall? | `Prob (F-statistic)` | Yes, $p<0.001$ |
| What is the effect of a predictor? | `coef` | Change in `price` per unit |
| How uncertain is the estimate? | `std err`, `[0.025  0.975]` | Standard error and 95% interval |
| Is a predictor significant? | `P>\|t\|` | Significant if below $\alpha$ |

### Interpreting the Rows

- **`Intercept`**: Expected price when all predictors are zero and the location is the reference category.
- **`size`**: Each additional unit of size is associated with a price increase of 2.97, holding age and location constant.
- **`age`**: Each additional year is associated with a price decrease of 1.20, holding size and location constant.
- **`C(location)[T.B]`**: Location B is 44.88 higher than the reference location A, for the same size and age.
- **`C(location)[T.C]`**: Location C is 16.89 lower than location A.

### Calculating Missing Values

| Missing | Calculation | Example |
|---|---|---|
| `t` | `coef / std err` | $2.9707/0.113=26.3$ |
| `std err` | `coef / t` | $-1.2020/(-4.280)=0.281$ |
| Confidence interval | `coef ± t_crit · std err` | $2.9707\pm 2.060\cdot 0.113$ |
| `No. Observations` | `Df Residuals + Df Model + 1` | $25+4+1=30$ |
| Adjusted $R^2$ | $1-(1-R^2)\frac{n-1}{n-p-1}$ | $1-0.030\cdot\frac{29}{25}=0.965$ |
| Prediction | Insert values in the equation | $41.41+44.88+2.9707\cdot 100-1.2020\cdot 10$ |

### Common Questions

- **Which predictors are significant at the 5% level?** Those with `P>|t|` below 0.05. Here, all of them.
- **Which predictor should be removed first in backward selection?** The one with the largest p-value, if it exceeds the significance level.
- **Is the slope different from a value other than zero?** Check whether the value lies inside the confidence interval.
- **What is the reference category?** The category that does not appear in the table.

## Interpreting ANOVA Tables

```
            df     sum_sq   mean_sq          F    PR(>F)
C(group)   2.0  13.333333  6.666667  13.333333  0.000893
Residual  12.0   6.000000  0.500000        NaN       NaN
```

| Question | Calculation | Answer |
|---|---|---|
| Number of groups | `df` of the factor $+1$ | 3 |
| Number of observations | Sum of `df` $+1$ | 15 |
| Mean square | `sum_sq / df` | $13.33/2=6.667$ |
| F-statistic | Ratio of the mean squares | $6.667/0.5=13.33$ |
| Estimate of $\sigma^2$ | `mean_sq` of `Residual` | 0.5 |
| Estimate of $\sigma$ | Square root of the residual mean square | 0.707 |
| Total sum of squares | Sum of `sum_sq` | 19.33 |
| Proportion explained | Factor `sum_sq` / total | 0.69 |
| Conclusion | `PR(>F)` below 0.05 | At least one mean differs |

`NaN` appears in the residual row because no F-test is calculated for it.

## Understanding Degrees of Freedom

Degrees of freedom identify the method and reveal the sample size.

| Method | Degrees of freedom | Sample size from output |
|---|---|---|
| One-sample t-test | $n-1$ | $n=df+1$ |
| Paired t-test | $n-1$ (pairs) | Pairs $=df+1$ |
| Pooled two-sample t-test | $n_1+n_2-2$ | $n_1+n_2=df+2$ |
| Welch two-sample t-test | Not an integer | Cannot be determined |
| Variance test or interval | $n-1$ | $n=df+1$ |
| Chi-square goodness-of-fit | $k-1$ | Categories $=df+1$ |
| Chi-square independence | $(r-1)(c-1)$ | Table dimensions |
| Simple linear regression | $n-2$ | $n=df+2$ |
| Multiple linear regression | $n-(p+1)$ | $n=df+p+1$ |
| One-way ANOVA | $k-1$ and $n-k$ | $k=df_1+1$, $n=df_1+df_2+1$ |

## Recognising Common Python Output Fields

| Field | Meaning |
|---|---|
| `statistic` | Test statistic (or correlation for `pearsonr`) |
| `pvalue` | P-value |
| `df`, `dof` | Degrees of freedom |
| `expected_freq` | Expected counts in a chi-square test |
| `low`, `high` | Limits of a confidence interval |
| `slope`, `intercept` | Regression coefficients |
| `rvalue` | Correlation coefficient |
| `stderr` | Standard error |
| `nobs` | Number of observations |
| `coef` | Regression coefficient |
| `std err` | Standard error of a coefficient |
| `P>\|t\|` | Two-sided p-value for a coefficient |
| `[0.025  0.975]` | 95% confidence interval |
| `sum_sq`, `mean_sq` | Sum of squares and mean square |
| `PR(>F)`, `Prob (F-statistic)` | P-value of an F-test |
| `count`, `mean`, `std`, `25%`, `50%`, `75%` | Summary from `describe()` |

## Recognising Methods from Code

| Code | Method |
|---|---|
| `stats.t.ppf(0.975, df=n-1) * s / np.sqrt(n)` | Margin of error, 95% t-interval for a mean |
| `stats.norm.ppf(0.975) * np.sqrt(p*(1-p)/n)` | Margin of error, 95% interval for a proportion |
| `(n-1)*s**2 / stats.chi2.ppf(0.975, df=n-1)` | Lower limit, 95% interval for a variance |
| `2 * stats.t.sf(abs(t_obs), df=n-1)` | Two-sided p-value of a t-test |
| `stats.chi2.sf(chi2_obs, df)` | P-value of a chi-square test |
| `stats.f.sf(f_obs, dfn, dfd)` | P-value of an F-test |
| `rng.choice(x, size=len(x), replace=True)` | Non-parametric bootstrap sample |
| `np.quantile(sims, [0.025, 0.975])` | 95% bootstrap percentile interval |
| `np.mean(sims > c)` | Simulated probability |
| `np.std(sims, ddof=1)` | Simulated standard error |

## Exam Notes

- Start with the function name and its arguments: they define the test and the hypotheses.
- `e-05` denotes a very small number.
- `0.000` in a regression table means $p<0.0005$.
- SciPy p-values are two-sided unless `alternative` is specified.
- A non-integer `df` indicates Welch's t-test.
- In a regression table, `t = coef / std err`.
- `n = Df Residuals + Df Model + 1`.
- A coefficient is significant when its p-value is below $\alpha$, or when its confidence interval excludes `0`.
- The reference category of a categorical predictor does not appear in the table.
- In an ANOVA table, `mean_sq = sum_sq / df` and `F` is the ratio of the mean squares.
- The sign of a t-statistic shows the direction of the difference.
- Not rejecting $H_0$ does not prove that $H_0$ is true.
