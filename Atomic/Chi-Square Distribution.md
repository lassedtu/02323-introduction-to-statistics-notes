## Definition

The chi-square distribution is a continuous, right-skewed distribution for non-negative values.

It describes the distribution of a sum of squared independent standard normal variables. It is used for inference about variances and for tests of categorical data.

$$
X \sim \chi^2(\nu)
$$

Parameters:
- $\nu$: Degrees of freedom.

The possible values are:

$$
X \in [0, \infty)
$$

If $Z_1,\ldots,Z_\nu$ are independent standard normal variables, then:

$$
\sum_{i=1}^{\nu}Z_i^2 \sim \chi^2(\nu)
$$

## Degrees of Freedom

| Situation | Degrees of freedom |
|---|---|
| Confidence interval or test for one variance | $$n-1$$ |
| Goodness-of-fit test with `k` categories | $$k-1$$ |
| Test of independence in an $r \times c$ table | $$(r-1)(c-1)$$ |

## Shape and Properties

- Only defined for non-negative values.
- Right-skewed, particularly for few degrees of freedom.
- Becomes more symmetric as the degrees of freedom increase.
- **Not symmetric**, so the lower and upper quantiles must be found separately.
- The sum of independent chi-square variables is chi-square distributed, with the degrees of freedom added.

## Expected Value and Variance

$$
E(X)=\nu
$$

$$
Var(X)=2\nu
$$

A test statistic that is much larger than its degrees of freedom indicates a poor fit to the null hypothesis.

## Applications

### Variance Estimation

For a sample of `n` independent observations from a normal distribution with variance $\sigma^2$:

$$
\frac{(n-1)S^2}{\sigma^2} \sim \chi^2(n-1)
$$

This gives the confidence interval for the variance:

$$
\left[\frac{(n-1)s^2}{\chi^2_{1-\alpha/2}},\ \frac{(n-1)s^2}{\chi^2_{\alpha/2}}\right]
$$

The **upper** quantile gives the **lower** limit, because it is in the denominator.

The confidence interval for the standard deviation is found by taking the square root of both limits.

### Test for One Variance

To test $H_0:\sigma^2=\sigma_0^2$, the test statistic is:

$$
\chi^2_{obs}=\frac{(n-1)s^2}{\sigma_0^2}
$$

It is compared with the $\chi^2(n-1)$ distribution.

### Tests for Categorical Data

The chi-square test statistic compares observed counts with expected counts:

$$
\chi^2_{obs}=\sum\frac{(O-E)^2}{E}
$$

A large value indicates a large difference between the observed data and the null hypothesis. These tests are always upper-tailed.

See [[Chi-Square Tests]] for the complete procedure.

## Using SciPy

Use `stats.chi2(df)` to create a chi-square distribution.

```python
import scipy.stats as stats

# Chi-square distribution with 24 degrees of freedom
dist = stats.chi2(df=24)
```

### Probability Calculations

```python
# Probability that X is at most 30
dist.cdf(30)

# Probability that X is greater than 38.4 (upper-tail p-value)
dist.sf(38.4)

# Lower and upper quantiles for a 95% confidence interval
dist.ppf(0.025)
dist.ppf(0.975)

# Critical value for an upper-tailed test at the 5% level
dist.ppf(0.95)
```

### Without Creating a Distribution Object

```python
# Critical value for a test of independence with 2 degrees of freedom
stats.chi2.ppf(0.95, df=2)

# P-value for an observed test statistic
stats.chi2.sf(9.52, df=2)
```

### Expected Value and Variance

```python
# Expected value
dist.mean()

# Variance
dist.var()
```

## Common Critical Values

Upper 5% critical values, $\chi^2_{0.95}(\nu)$:

| Degrees of freedom | Critical value |
|---:|---:|
| 1 | 3.841 |
| 2 | 5.991 |
| 3 | 7.815 |
| 4 | 9.488 |
| 5 | 11.070 |
| 10 | 18.307 |

Reject the null hypothesis at the 5% level when the test statistic exceeds the critical value.

For one degree of freedom, the critical value is the square of the normal quantile:

$$
\chi^2_{0.95}(1)=1.96^2=3.841
$$

## Practical Example

A sample of 25 observations from a normal distribution has sample variance $s^2=64$.

**Quantiles with 24 degrees of freedom:**

$$
\chi^2_{0.025}(24)=12.40, \qquad \chi^2_{0.975}(24)=39.36
$$

```python
stats.chi2.ppf([0.025, 0.975], df=24)
```

**95% confidence interval for the variance:**

$$
\left[\frac{24\cdot 64}{39.36},\ \frac{24\cdot 64}{12.40}\right]=[39.0,\ 123.9]
$$

**95% confidence interval for the standard deviation:**

$$
\left[\sqrt{39.0},\ \sqrt{123.9}\right]=[6.25,\ 11.13]
$$

The interval is not symmetric around the estimate $s=8$.

**Test of $H_0:\sigma^2=40$:**

$$
\chi^2_{obs}=\frac{24\cdot 64}{40}=38.4
$$

```python
# Upper-tail probability
stats.chi2.sf(38.4, df=24)

# Two-sided p-value
2 * min(stats.chi2.cdf(38.4, df=24), stats.chi2.sf(38.4, df=24))
```

The upper-tail probability is 0.0315, so the two-sided p-value is 0.063. The null hypothesis is not rejected at the 5% level, which agrees with the confidence interval containing 40.

## Quick Reference

| Concept | Formula / Function |
|---|---|
| Variance statistic | $$\frac{(n-1)S^2}{\sigma^2}\sim\chi^2(n-1)$$ |
| Categorical test statistic | $$\chi^2=\sum\frac{(O-E)^2}{E}$$ |
| Expected value | $$E(X)=\nu$$ |
| Variance | $$Var(X)=2\nu$$ |
| SciPy | `stats.chi2(df)` |
| CDF in SciPy | `stats.chi2.cdf(x, df)` |
| P-value (upper tail) | `stats.chi2.sf(x, df)` |
| Quantile | `stats.chi2.ppf(p, df)` |

## Important Notes

- The chi-square distribution is right-skewed and only takes non-negative values.
- It is not symmetric, so $\chi^2_{\alpha/2}\neq-\chi^2_{1-\alpha/2}$.
- The expected value equals the degrees of freedom.
- In the variance confidence interval, the larger quantile gives the lower limit.
- Chi-square tests for categorical data are upper-tailed: use `sf()` for the p-value.
- The variance methods require normally distributed data and are sensitive to this assumption.
- The categorical tests require all expected counts to be at least 5.
- For a test of independence, the degrees of freedom are $(r-1)(c-1)$, not the number of cells.
