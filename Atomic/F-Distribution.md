## Definition

The F-distribution is a continuous, right-skewed distribution for non-negative values.

It describes the distribution of a **ratio of two variance estimates**. It is used to compare variances, in analysis of variance (ANOVA) and to test regression models.

$$
F \sim F(\nu_1, \nu_2)
$$

Parameters:
- $\nu_1$: Numerator degrees of freedom.
- $\nu_2$: Denominator degrees of freedom.

The possible values are:

$$
F \in [0, \infty)
$$

**Important:** The order of the degrees of freedom matters. $F(\nu_1,\nu_2)$ and $F(\nu_2,\nu_1)$ are different distributions.

## Numerator and Denominator Degrees of Freedom

If $U \sim \chi^2(\nu_1)$ and $V \sim \chi^2(\nu_2)$ are independent, then:

$$
F=\frac{U/\nu_1}{V/\nu_2} \sim F(\nu_1,\nu_2)
$$

| Situation | Numerator $\nu_1$ | Denominator $\nu_2$ |
|---|---|---|
| Comparing two variances | $$n_1-1$$ | $$n_2-1$$ |
| One-way ANOVA with `k` groups | $$k-1$$ | $$n-k$$ |
| Simple linear regression | $$1$$ | $$n-2$$ |
| Multiple regression with `p` predictors | $$p$$ | $$n-(p+1)$$ |

## Relationship to Ratios of Variances

For two independent samples from normal distributions:

$$
F=\frac{S_1^2/\sigma_1^2}{S_2^2/\sigma_2^2} \sim F(n_1-1,\ n_2-1)
$$

Under the null hypothesis $H_0:\sigma_1^2=\sigma_2^2$, the test statistic is the ratio of the sample variances:

$$
F_{obs}=\frac{s_1^2}{s_2^2}
$$

A ratio close to `1` supports equal variances. A ratio far from `1` indicates that the variances differ.

## Shape and Properties

- Only defined for non-negative values.
- Right-skewed.
- Concentrated around `1` when both degrees of freedom are large.
- Not symmetric, so lower and upper quantiles must be found separately.

The lower quantile can be found from the upper quantile with the degrees of freedom reversed:

$$
F_{\alpha}(\nu_1,\nu_2)=\frac{1}{F_{1-\alpha}(\nu_2,\nu_1)}
$$

### Relationship to the t-Distribution

The square of a t-distributed variable is F-distributed with one numerator degree of freedom:

$$
T \sim t(\nu) \quad\Longrightarrow\quad T^2 \sim F(1,\nu)
$$

Therefore, in simple linear regression the F-test of the model gives the same p-value as the t-test of the slope, with $F_{obs}=t_{obs}^2$.

## Expected Value

$$
E(F)=\frac{\nu_2}{\nu_2-2}, \qquad \nu_2>2
$$

The expected value is close to `1` for large denominator degrees of freedom.

## Applications

### Analysis of Variance (ANOVA)

One-way ANOVA compares the variation between groups with the variation within groups:

$$
F_{obs}=\frac{MS_{Tr}}{MSE}=\frac{SS_{Tr}/(k-1)}{SSE/(n-k)}
$$

Under the null hypothesis that all group means are equal:

$$
F \sim F(k-1,\ n-k)
$$

A large F-statistic means that the group means differ more than can be explained by the random variation within groups. The test is always upper-tailed.

See [[One-Way ANOVA]].

### Regression

The overall F-test in regression tests whether at least one predictor has a non-zero coefficient:

$$
H_0:\beta_1=\beta_2=\cdots=\beta_p=0
$$

$$
F_{obs}=\frac{(SST-SSE)/p}{SSE/(n-(p+1))} \sim F(p,\ n-(p+1))
$$

In a `statsmodels` summary, this is reported as `F-statistic` and `Prob (F-statistic)`.

## Using SciPy

Use `stats.f(dfn, dfd)` to create an F-distribution.

**Important:** The first argument is the numerator degrees of freedom and the second is the denominator degrees of freedom.

```python
import scipy.stats as stats

# F-distribution with 2 and 12 degrees of freedom
dist = stats.f(dfn=2, dfd=12)
```

### Probability Calculations

```python
# Probability that F is at most 3
dist.cdf(3)

# P-value for an observed F-statistic (upper tail)
dist.sf(13.33)

# Critical value for a test at the 5% level
dist.ppf(0.95)
```

### Without Creating a Distribution Object

```python
# Critical value
stats.f.ppf(0.95, dfn=2, dfd=12)

# P-value
stats.f.sf(13.33, dfn=2, dfd=12)
```

### Expected Value and Variance

```python
# Expected value
dist.mean()

# Variance
dist.var()
```

## Practical Example

### ANOVA

A one-way ANOVA compares 3 groups with 5 observations each. The treatment sum of squares is 13.33 and the error sum of squares is 6.

**Degrees of freedom:**

$$
\nu_1=k-1=2, \qquad \nu_2=n-k=15-3=12
$$

**F-statistic:**

$$
F_{obs}=\frac{13.33/2}{6/12}=\frac{6.667}{0.5}=13.33
$$

**Critical value at the 5% level:**

$$
F_{0.95}(2,12)=3.885
$$

```python
stats.f.ppf(0.95, dfn=2, dfd=12)
```

**P-value:**

```python
stats.f.sf(13.33, dfn=2, dfd=12)
```

The p-value is 0.0009. Since $F_{obs}>3.885$, the null hypothesis of equal group means is rejected.

### Comparing Two Variances

Two independent samples have $s_1^2=100$ with $n_1=10$ and $s_2^2=40$ with $n_2=15$.

$$
F_{obs}=\frac{100}{40}=2.5, \qquad F \sim F(9,14)
$$

```python
f_obs = 100 / 40

# Two-sided p-value
p_value = 2 * min(
    stats.f.cdf(f_obs, dfn=9, dfd=14),
    stats.f.sf(f_obs, dfn=9, dfd=14)
)
```

The upper 2.5% critical value is $F_{0.975}(9,14)=3.21$. Since $2.5<3.21$, equal variances are not rejected at the 5% level.

## Quick Reference

| Concept | Formula / Function |
|---|---|
| Definition | $$F=\frac{U/\nu_1}{V/\nu_2}$$ |
| Variance ratio | $$F=\frac{s_1^2}{s_2^2}\sim F(n_1-1,n_2-1)$$ |
| ANOVA | $$F=\frac{MS_{Tr}}{MSE}\sim F(k-1,n-k)$$ |
| Expected value | $$E(F)=\frac{\nu_2}{\nu_2-2}$$ |
| SciPy | `stats.f(dfn, dfd)` |
| CDF in SciPy | `stats.f.cdf(x, dfn, dfd)` |
| P-value (upper tail) | `stats.f.sf(x, dfn, dfd)` |
| Critical value | `stats.f.ppf(0.95, dfn, dfd)` |

## Important Notes

- The F-distribution describes a ratio of two variance estimates.
- It has two degrees of freedom parameters, and their order matters.
- The numerator degrees of freedom come first in both the notation and SciPy.
- F-statistics are never negative.
- An F-statistic close to `1` is consistent with the null hypothesis.
- ANOVA and regression F-tests are upper-tailed: use `sf()` for the p-value.
- The F-test for comparing two variances is sensitive to departures from normality.
- In simple linear regression, $F=t^2$ and the two tests give the same p-value.
