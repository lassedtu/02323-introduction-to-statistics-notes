`scipy.stats` provides probability distributions, descriptive statistics and statistical tests. All distributions share the same set of methods, so the same syntax applies to every distribution.

## Imports

```python
import scipy.stats as stats
```

## Creating Distributions

### Distribution Objects

| Distribution | SciPy | Parameters |
|---|---|---|
| Bernoulli | `stats.bernoulli(p)` | Success probability |
| Binomial | `stats.binom(n, p)` | Trials, success probability |
| Poisson | `stats.poisson(mu)` | Expected count $\lambda$ |
| Geometric | `stats.geom(p)` | Success probability; support starts at `1` |
| Hypergeometric | `stats.hypergeom(M, n, N)` | Population, successes in population, draws |
| Uniform | `stats.uniform(loc, scale)` | Lower limit `a`, width $b-a$ |
| Normal | `stats.norm(loc, scale)` | Mean $\mu$, standard deviation $\sigma$ |
| Exponential | `stats.expon(scale)` | Mean $1/\lambda$ |
| Log-normal | `stats.lognorm(s, scale)` | $s=\beta$, $\text{scale}=e^{\alpha}$ |
| t | `stats.t(df)` | Degrees of freedom |
| Chi-square | `stats.chi2(df)` | Degrees of freedom |
| F | `stats.f(dfn, dfd)` | Numerator and denominator degrees of freedom |

### Two Equivalent Syntaxes

**Frozen distribution:** create the distribution once and call its methods.

```python
dist = stats.norm(loc=100, scale=15)

dist.cdf(120)
dist.ppf(0.95)
```

**Direct call:** pass the parameters to each method.

```python
stats.norm.cdf(120, loc=100, scale=15)
stats.norm.ppf(0.95, loc=100, scale=15)
```

Both give the same result. In a direct call, the first argument is always the value or the probability, followed by the distribution parameters.

### `loc` and `scale`

Continuous distributions are positioned and stretched using `loc` and `scale`.

| Distribution | `loc` | `scale` |
|---|---|---|
| Normal | Mean $\mu$ | Standard deviation $\sigma$ |
| Uniform | Lower limit `a` | Width $b-a$ |
| Exponential | `0` (default) | Mean $1/\lambda$ |
| Log-normal | `0` (default) | $e^{\alpha}$ |

The defaults are `loc=0` and `scale=1`, so `stats.norm()` is the standard normal distribution.

## Distribution Methods

### `pmf()` and `pdf()`

| Method | Applies to | Returns |
|---|---|---|
| `pmf(k)` | Discrete distributions | Probability $P(X=k)$ |
| `pdf(x)` | Continuous distributions | Density $f(x)$ |

```python
stats.binom.pmf(3, n=10, p=0.3)        # P(X = 3)
stats.poisson.pmf(2, mu=4)             # P(X = 2)
stats.norm.pdf(110, loc=100, scale=15) # Density at 110
```

A PMF value is a probability. A PDF value is a density, not a probability, and can exceed `1`.

### `cdf()` and `sf()`

| Method | Name | Returns |
|---|---|---|
| `cdf(x)` | Cumulative distribution function | $P(X\leq x)$ |
| `sf(x)` | Survival function | $P(X>x)=1-\text{cdf}(x)$ |

```python
stats.norm.cdf(120, loc=100, scale=15)   # P(X <= 120)
stats.norm.sf(120, loc=100, scale=15)    # P(X > 120)

stats.binom.cdf(3, n=10, p=0.3)          # P(X <= 3)
stats.binom.sf(3, n=10, p=0.3)           # P(X > 3) = P(X >= 4)
```

### Probability Calculations

| Probability | Continuous | Discrete (integers) |
|---|---|---|
| $P(X\leq x)$ | `cdf(x)` | `cdf(x)` |
| $P(X<x)$ | `cdf(x)` | `cdf(x - 1)` |
| $P(X>x)$ | `sf(x)` | `sf(x)` |
| $P(X\geq x)$ | `sf(x)` | `sf(x - 1)` |
| $P(X=x)$ | `0` | `pmf(x)` |
| $P(a\leq X\leq b)$ | `cdf(b) - cdf(a)` | `cdf(b) - cdf(a - 1)` |
| $P(a<X\leq b)$ | `cdf(b) - cdf(a)` | `cdf(b) - cdf(a)` |
| $P(a<X<b)$ | `cdf(b) - cdf(a)` | `cdf(b - 1) - cdf(a)` |

For discrete distributions, the inclusion of the endpoints matters.

| Wording | Probability | Discrete code |
|---|---|---|
| "At most 3" | $P(X\leq 3)$ | `cdf(3)` |
| "Fewer than 3" | $P(X<3)$ | `cdf(2)` |
| "More than 3" | $P(X>3)$ | `sf(3)` |
| "At least 3" | $P(X\geq 3)$ | `sf(2)` |
| "Exactly 3" | $P(X=3)$ | `pmf(3)` |
| "Between 2 and 5 inclusive" | $P(2\leq X\leq 5)$ | `cdf(5) - cdf(1)` |

### `ppf()` and `isf()`

| Method | Name | Returns |
|---|---|---|
| `ppf(p)` | Percent point function (inverse CDF) | The value `x` with $P(X\leq x)=p$ |
| `isf(p)` | Inverse survival function | The value `x` with $P(X>x)=p$ |

```python
stats.norm.ppf(0.975)                    # 1.960
stats.norm.isf(0.025)                    # 1.960
stats.norm.ppf(0.95, loc=100, scale=15)  # 95th percentile
stats.t.ppf(0.975, df=24)                # 2.064
stats.chi2.ppf(0.95, df=2)               # 5.991
stats.f.ppf(0.95, dfn=2, dfd=12)         # 3.885
```

`isf(p)` is the same as `ppf(1 - p)`.

`cdf()` and `ppf()` are inverse operations:

| Direction | Method |
|---|---|
| Value $\rightarrow$ probability | `cdf()`, `sf()` |
| Probability $\rightarrow$ value | `ppf()`, `isf()` |

### `rvs()`

Generates random observations.

```python
stats.norm.rvs(loc=100, scale=15, size=10)
stats.binom.rvs(n=10, p=0.3, size=10)
stats.expon.rvs(scale=2, size=10)

# Reproducible
stats.norm.rvs(loc=100, scale=15, size=10, random_state=42)
```

### `mean()`, `var()` and `std()`

Return the theoretical moments of the distribution.

```python
dist = stats.binom(n=10, p=0.3)

dist.mean()      # 3.0
dist.var()       # 2.1
dist.std()       # 1.449
dist.median()
dist.stats(moments="mv")   # Mean and variance together
```

### `interval()`

Returns the limits containing the central proportion of the distribution.

```python
stats.norm.interval(0.95)                           # (-1.960, 1.960)
stats.t.interval(0.95, df=24, loc=50, scale=1.6)    # (46.70, 53.30)
```

## Descriptive Statistics

### `stats.describe()`

```python
import numpy as np

data = np.array([48, 52, 55, 47, 51, 49, 53, 50])

stats.describe(data)
```

Output:

```
DescribeResult(nobs=8, minmax=(47, 55), mean=50.625,
               variance=7.125, skewness=0.237, kurtosis=-0.977)
```

| Field | Meaning |
|---|---|
| `nobs` | Number of observations |
| `minmax` | Smallest and largest values |
| `mean` | Sample mean |
| `variance` | **Sample** variance, with divisor $n-1$ |
| `skewness` | Skewness; `0` for a symmetric distribution |
| `kurtosis` | Excess kurtosis; `0` for a normal distribution |

The output contains the variance, not the standard deviation. Take the square root to obtain the standard deviation.

### `stats.zscore()`

Standardises each observation.

```python
stats.zscore(data)           # Uses the population standard deviation (ddof=0)
stats.zscore(data, ddof=1)   # Uses the sample standard deviation
```

**Important:** `stats.zscore()` uses `ddof=0` by default.

### Other Functions

```python
stats.sem(data)               # Standard error of the mean (ddof=1)
stats.tstd(data)              # Sample standard deviation (ddof=1)
stats.tvar(data)              # Sample variance (ddof=1)
stats.iqr(data)               # Interquartile range
stats.skew(data)              # Skewness
stats.mode(data)              # Most frequent value
stats.pearsonr(x, y)          # Correlation and p-value
stats.linregress(x, y)        # Simple linear regression
```

### Default Divisors

| Function | Default divisor |
|---|---|
| `np.std()`, `np.var()` | $n$ |
| `stats.zscore()` | $n$ |
| `stats.sem()`, `stats.tstd()`, `stats.tvar()` | $n-1$ |
| `stats.describe()` variance | $n-1$ |
| Pandas `std()`, `var()` | $n-1$ |

## Common Statistical Tests

| Function | Test |
|---|---|
| `stats.ttest_1samp(x, popmean)` | One-sample t-test |
| `stats.ttest_ind(x1, x2, equal_var=False)` | Welch's two-sample t-test |
| `stats.ttest_ind(x1, x2)` | Pooled two-sample t-test |
| `stats.ttest_rel(x1, x2)` | Paired t-test |
| `stats.ttest_ind_from_stats(...)` | Two-sample t-test from summary statistics |
| `stats.binomtest(k, n, p)` | Exact binomial test |
| `stats.chisquare(f_obs, f_exp)` | Chi-square goodness-of-fit test |
| `stats.chi2_contingency(table)` | Chi-square test of independence |
| `stats.f_oneway(g1, g2, ...)` | One-way ANOVA |
| `stats.pearsonr(x, y)` | Test of zero correlation |
| `stats.shapiro(x)` | Shapiro-Wilk test of normality |

### Result Objects

Most tests return an object with `statistic` and `pvalue`.

```python
result = stats.ttest_1samp(data, popmean=47)

result.statistic               # Test statistic
result.pvalue                  # Two-sided p-value
result.df                      # Degrees of freedom
result.confidence_interval()   # 95% confidence interval
```

The result can also be unpacked:

```python
t_obs, p_value = stats.ttest_1samp(data, popmean=47)
```

### One-Sided Tests

```python
stats.ttest_1samp(data, popmean=47, alternative="greater")
stats.ttest_1samp(data, popmean=47, alternative="less")
```

### QQ-Plots

```python
import matplotlib.pyplot as plt

stats.probplot(data, dist="norm", plot=plt)
plt.show()
```

## P-Values and Critical Values

| Quantity | Code |
|---|---|
| Two-sided p-value, z | `2 * stats.norm.sf(abs(z_obs))` |
| Two-sided p-value, t | `2 * stats.t.sf(abs(t_obs), df)` |
| Upper-tail p-value, t | `stats.t.sf(t_obs, df)` |
| Lower-tail p-value, t | `stats.t.cdf(t_obs, df)` |
| P-value, chi-square | `stats.chi2.sf(chi2_obs, df)` |
| P-value, F | `stats.f.sf(f_obs, dfn, dfd)` |
| Critical value, z, 95% | `stats.norm.ppf(0.975)` |
| Critical value, t, 95% | `stats.t.ppf(0.975, df)` |
| Critical value, chi-square, 5% | `stats.chi2.ppf(0.95, df)` |
| Critical value, F, 5% | `stats.f.ppf(0.95, dfn, dfd)` |

## Important Notes

- `pmf()` is for discrete distributions; `pdf()` is for continuous distributions.
- `cdf(x)` includes `x`; `sf(x)` excludes `x`.
- For a discrete distribution, "at least `k`" is `sf(k - 1)`.
- `ppf()` takes a probability and returns a value; `cdf()` takes a value and returns a probability.
- `stats.norm()` uses the standard deviation, not the variance.
- `stats.expon()` uses `scale=1/lambda`.
- `stats.uniform()` uses `loc=a` and `scale=b-a`.
- `stats.lognorm()` uses `s=beta` and `scale=np.exp(alpha)`.
- `stats.hypergeom(M, n, N)` takes the population size first.
- `stats.f()` takes the numerator degrees of freedom first.
- Tests return two-sided p-values unless `alternative` is specified.
- `stats.ttest_ind()` assumes equal variances unless `equal_var=False`.
