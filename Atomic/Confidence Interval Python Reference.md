This note collects the Python functions used to calculate confidence intervals. Digital aids are not permitted in the exam, so the purpose is to recognise the code and to interpret which interval a given call produces.

## Imports

```python
import numpy as np
import scipy.stats as stats
from statsmodels.stats.proportion import proportion_confint
```

## Critical Values

### `stats.norm.ppf()`

Returns a quantile of the standard normal distribution.

```python
# 95% confidence: 0.975 quantile
stats.norm.ppf(0.975)   # 1.960

# 90% confidence
stats.norm.ppf(0.95)    # 1.645

# 99% confidence
stats.norm.ppf(0.995)   # 2.576
```

### `stats.t.ppf()`

Returns a quantile of the t-distribution with `df` degrees of freedom.

```python
# 95% confidence with n = 25
stats.t.ppf(0.975, df=24)   # 2.064

# 99% confidence with n = 25
stats.t.ppf(0.995, df=24)   # 2.797
```

### `stats.chi2.ppf()`

Returns a quantile of the chi-square distribution. Two quantiles are required because the distribution is not symmetric.

```python
stats.chi2.ppf(0.025, df=24)   # 12.40
stats.chi2.ppf(0.975, df=24)   # 39.36
```

### General Rule

For a confidence level of $1-\alpha$, the argument to `ppf()` is $1-\alpha/2$.

```python
confidence = 0.95
alpha = 1 - confidence

stats.t.ppf(1 - alpha / 2, df=n - 1)
```

| Confidence level | Argument to `ppf()` |
|---:|---:|
| 90% | 0.95 |
| 95% | 0.975 |
| 99% | 0.995 |

## Interval Functions

### `stats.norm.interval()`

Returns the interval containing the central proportion of a normal distribution.

```python
stats.norm.interval(confidence, loc=mean, scale=se)
```

Z-interval for a mean with known $\sigma$:

```python
n, mean, sigma = 25, 50, 8

stats.norm.interval(0.95, loc=mean, scale=sigma / np.sqrt(n))
```

### `stats.t.interval()`

Returns the interval containing the central proportion of a t-distribution.

```python
stats.t.interval(confidence, df=n - 1, loc=mean, scale=se)
```

t-interval for a mean from data:

```python
data = np.array([48, 52, 55, 47, 51, 49, 53, 50])

stats.t.interval(
    0.95,
    df=len(data) - 1,
    loc=np.mean(data),
    scale=stats.sem(data)
)
```

**Important:** The first argument is the confidence level, such as `0.95`, not the quantile `0.975`.

**Important:** `scale` must be the **standard error**, not the standard deviation. Using `scale=np.std(data, ddof=1)` gives an interval for individual observations rather than for the mean.

### `statsmodels.stats.proportion.proportion_confint()`

Returns a confidence interval for a proportion.

```python
proportion_confint(count=120, nobs=400, alpha=0.05, method="normal")
# (0.2551, 0.3449)
```

Arguments:
- `count`: Number of successes.
- `nobs`: Number of observations.
- `alpha`: Significance level, so `alpha=0.05` gives a 95% interval.
- `method`: `"normal"` gives the standard formula used in the course.

**Important:** This function takes `alpha`, not the confidence level.

### Confidence Intervals from Test Results

SciPy's t-test results provide a `confidence_interval()` method.

```python
# One sample: interval for the mean
stats.ttest_1samp(data, popmean=0).confidence_interval(0.95)

# Two independent samples: interval for the difference (Welch)
stats.ttest_ind(x1, x2, equal_var=False).confidence_interval(0.95)

# Paired samples: interval for the mean difference
stats.ttest_rel(before, after).confidence_interval(0.95)
```

The result has the attributes `low` and `high`.

### Regression Coefficients

```python
import statsmodels.formula.api as smf

model = smf.ols("y ~ x", data=df).fit()

# 95% confidence intervals for the coefficients
model.conf_int()

# 99% confidence intervals
model.conf_int(alpha=0.01)
```

## Manual Confidence Interval Calculations

### Mean, Unknown Standard Deviation

```python
n, mean, s = 25, 50, 8

se = s / np.sqrt(n)
t_crit = stats.t.ppf(0.975, df=n - 1)

lower = mean - t_crit * se
upper = mean + t_crit * se
# (46.70, 53.30)
```

### Mean, Known Standard Deviation

```python
n, mean, sigma = 25, 50, 8

se = sigma / np.sqrt(n)
z_crit = stats.norm.ppf(0.975)

lower = mean - z_crit * se
upper = mean + z_crit * se
# (46.86, 53.14)
```

### Proportion

```python
x, n = 120, 400

p_hat = x / n
se = np.sqrt(p_hat * (1 - p_hat) / n)
z_crit = stats.norm.ppf(0.975)

lower = p_hat - z_crit * se
upper = p_hat + z_crit * se
# (0.255, 0.345)
```

### Variance and Standard Deviation

```python
n, s = 25, 8

lower = (n - 1) * s**2 / stats.chi2.ppf(0.975, df=n - 1)
upper = (n - 1) * s**2 / stats.chi2.ppf(0.025, df=n - 1)
# Variance: (39.0, 123.9)

np.sqrt(lower), np.sqrt(upper)
# Standard deviation: (6.25, 11.13)
```

### Difference Between Two Means (Welch)

```python
n1, mean1, s1 = 25, 52, 8
n2, mean2, s2 = 30, 47, 10

v1 = s1**2 / n1
v2 = s2**2 / n2

se = np.sqrt(v1 + v2)
df = (v1 + v2) ** 2 / (v1**2 / (n1 - 1) + v2**2 / (n2 - 1))
t_crit = stats.t.ppf(0.975, df=df)

diff = mean1 - mean2
lower = diff - t_crit * se
upper = diff + t_crit * se
# (0.13, 9.87)
```

### Paired Samples

```python
d = before - after
n = len(d)

se = np.std(d, ddof=1) / np.sqrt(n)
t_crit = stats.t.ppf(0.975, df=n - 1)

lower = np.mean(d) - t_crit * se
upper = np.mean(d) + t_crit * se
```

### Difference Between Two Proportions

```python
x1, n1 = 45, 150
x2, n2 = 30, 150

p1, p2 = x1 / n1, x2 / n2

se = np.sqrt(p1 * (1 - p1) / n1 + p2 * (1 - p2) / n2)
z_crit = stats.norm.ppf(0.975)

lower = (p1 - p2) - z_crit * se
upper = (p1 - p2) + z_crit * se
# (0.003, 0.197)
```

### Bootstrap Percentile Interval

```python
rng = np.random.default_rng(42)

k = 10_000
bootstrap_means = np.array([
    np.mean(rng.choice(data, size=len(data), replace=True))
    for _ in range(k)
])

# 95% confidence interval
np.quantile(bootstrap_means, [0.025, 0.975])
```

## Quick Reference

| Interval | Code |
|---|---|
| Mean, $\sigma$ unknown | `stats.t.interval(0.95, df=n-1, loc=mean, scale=s/np.sqrt(n))` |
| Mean, $\sigma$ known | `stats.norm.interval(0.95, loc=mean, scale=sigma/np.sqrt(n))` |
| Proportion | `proportion_confint(x, n, alpha=0.05, method="normal")` |
| Variance | `(n-1)*s**2 / stats.chi2.ppf([0.975, 0.025], df=n-1)` |
| Two means (Welch) | `stats.ttest_ind(x1, x2, equal_var=False).confidence_interval(0.95)` |
| Paired | `stats.ttest_rel(x1, x2).confidence_interval(0.95)` |
| Regression coefficients | `model.conf_int()` |
| Bootstrap | `np.quantile(bootstrap_estimates, [0.025, 0.975])` |

## Recognising the Interval from Code

| Code contains | Interval type |
|---|---|
| `stats.t.ppf(0.975, df=n-1)` and `s/np.sqrt(n)` | 95% t-interval for a mean |
| `stats.t.ppf(0.995, ...)` | 99% interval |
| `stats.t.ppf(0.95, ...)` | 90% two-sided interval or 95% one-sided limit |
| `stats.norm.ppf(0.975)` and `np.sqrt(p*(1-p)/n)` | 95% interval for a proportion |
| `stats.chi2.ppf(0.975, ...)` and `stats.chi2.ppf(0.025, ...)` | 95% interval for a variance |
| `np.sqrt(s1**2/n1 + s2**2/n2)` | Difference between two independent means |
| `np.quantile(..., [0.025, 0.975])` on simulated values | Bootstrap percentile interval |

## Important Notes

- `ppf()` takes a cumulative probability: use `0.975` for a 95% two-sided interval.
- `interval()` takes the confidence level: use `0.95`.
- `proportion_confint()` takes `alpha`: use `0.05`.
- `scale` in `interval()` must be the standard error, not the standard deviation.
- `np.std()` requires `ddof=1` for the sample standard deviation; `stats.sem()` uses it by default.
- The degrees of freedom are `n - 1` for one sample and for paired samples.
- For the variance interval, the 0.975 quantile gives the lower limit.
- `stats.ttest_ind()` assumes equal variances by default; use `equal_var=False` for Welch.
- `model.conf_int()` returns one row per coefficient with the lower and upper limits.
