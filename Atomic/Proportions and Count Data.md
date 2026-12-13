This note covers inference for data that consist of counts: the number of successes in a fixed number of trials, and the number of events in an interval. It collects the methods for one proportion, two proportions and Poisson counts.

## Overview

| Data | Model | Parameter | Estimate |
|---|---|---|---|
| Successes in `n` trials | Binomial | Proportion `p` | $\hat{p}=x/n$ |
| Successes in two groups | Two binomials | Difference $p_1-p_2$ | $\hat{p}_1-\hat{p}_2$ |
| Events per interval | Poisson | Rate $\lambda$ | $\hat{\lambda}=\bar{x}$ |
| Counts in several categories | Multinomial | Proportions $p_1,\ldots,p_k$ | Chi-square tests |

## Single Population Proportions

### Model

The number of successes `X` in `n` independent trials with success probability `p` is binomially distributed:

$$
X\sim B(n,p), \qquad E(X)=np, \qquad Var(X)=np(1-p)
$$

### Estimate and Standard Error

$$
\hat{p}=\frac{x}{n}, \qquad E(\hat{p})=p, \qquad Var(\hat{p})=\frac{p(1-p)}{n}
$$

$$
SE(\hat{p})=\sqrt{\frac{\hat{p}(1-\hat{p})}{n}}
$$

### Confidence Interval

$$
\hat{p}\pm z_{1-\alpha/2}\sqrt{\frac{\hat{p}(1-\hat{p})}{n}}
$$

Requirement: $n\hat{p}>15$ and $n(1-\hat{p})>15$.

### Hypothesis Test

$$
H_0:p=p_0, \qquad z_{obs}=\frac{\hat{p}-p_0}{\sqrt{p_0(1-p_0)/n}}=\frac{x-np_0}{\sqrt{np_0(1-p_0)}}
$$

Requirement: $np_0>15$ and $n(1-p_0)>15$.

| | Confidence interval | Hypothesis test |
|---|---|---|
| Proportion in the standard error | $\hat{p}$ | $p_0$ |

### Sample Size

$$
n=p(1-p)\left(\frac{z_{1-\alpha/2}}{ME}\right)^2
$$

With no prior knowledge of `p`, use $p=0.5$. The product $p(1-p)$ is largest at $p=0.5$, which gives a conservative sample size.

## Comparing Two Proportions

### Confidence Interval

$$
(\hat{p}_1-\hat{p}_2)\pm z_{1-\alpha/2}\sqrt{\frac{\hat{p}_1(1-\hat{p}_1)}{n_1}+\frac{\hat{p}_2(1-\hat{p}_2)}{n_2}}
$$

### Hypothesis Test

$$
H_0:p_1=p_2, \qquad \hat{p}=\frac{x_1+x_2}{n_1+n_2}
$$

$$
z_{obs}=\frac{\hat{p}_1-\hat{p}_2}{\sqrt{\hat{p}(1-\hat{p})\left(\dfrac{1}{n_1}+\dfrac{1}{n_2}\right)}}
$$

| | Confidence interval | Hypothesis test |
|---|---|---|
| Standard error | Unpooled, using $\hat{p}_1$ and $\hat{p}_2$ | Pooled, using $\hat{p}$ |

The two-sided test is equivalent to the chi-square test of the $2\times 2$ table, with $\chi^2=z^2$.

### Several Proportions

To compare proportions in more than two groups, use the chi-square test on the $2\times c$ table of successes and failures:

$$
H_0:p_1=p_2=\cdots=p_c, \qquad \nu=c-1
$$

## Binomial Tests

The **exact binomial test** calculates the p-value directly from the binomial distribution, without a normal approximation. It is used when the sample is too small for the z-test.

Under $H_0:p=p_0$, the number of successes follows $B(n,p_0)$.

| Alternative | P-value |
|---|---|
| $H_1:p>p_0$ | $P(X\geq x)$ |
| $H_1:p<p_0$ | $P(X\leq x)$ |
| $H_1:p\neq p_0$ | Sum of the probabilities of all outcomes that are at most as likely as the observed outcome |

### Example

In 20 trials, 9 successes are observed. Test $H_0:p=0.25$ against $H_1:p>0.25$.

The normal approximation is not appropriate, because $np_0=5$.

$$
p=P(X\geq 9)=1-P(X\leq 8)=0.041, \qquad X\sim B(20,0.25)
$$

At the 5% level, $H_0$ is rejected in the one-sided test. The two-sided p-value is 0.065.

## Normal Approximation to Binomial

For large `n`, the binomial distribution is approximately normal:

$$
X\sim B(n,p) \quad\Longrightarrow\quad X\approx N\left(np,\ np(1-p)\right)
$$

$$
\hat{p}\approx N\left(p,\ \frac{p(1-p)}{n}\right)
$$

This approximation is the basis for the confidence intervals and z-tests for proportions.

### Conditions

$$
np>15 \qquad \text{and} \qquad n(1-p)>15
$$

The approximation is poor when `p` is close to `0` or `1` unless `n` is very large, because the binomial distribution is then skewed.

### Continuity Correction

When a probability for a discrete count is approximated with the normal distribution, half a unit is added or subtracted:

| Binomial probability | Normal approximation |
|---|---|
| $P(X\leq k)$ | $P(Y\leq k+0.5)$ |
| $P(X\geq k)$ | $P(Y\geq k-0.5)$ |
| $P(X=k)$ | $P(k-0.5\leq Y\leq k+0.5)$ |

### Example

For $X\sim B(100,0.4)$:

$$
P(X\leq 45)\approx\Phi\left(\frac{45.5-40}{\sqrt{24}}\right)=0.869
$$

The exact value is 0.869.

## Count Data and Poisson Models

### Model

The number of events in an interval of fixed length is modelled with the Poisson distribution:

$$
X\sim Poisson(\lambda), \qquad E(X)=\lambda, \qquad Var(X)=\lambda
$$

The mean and the variance are equal. If the sample variance of count data is much larger than the sample mean, the Poisson model is doubtful (overdispersion).

### Scaling the Rate

The parameter is proportional to the length of the interval. If the rate is $\lambda$ per unit, the count in `t` units follows:

$$
X_t\sim Poisson(\lambda t)
$$

The sum of independent Poisson variables is Poisson distributed, with the parameters added.

### Estimating the Rate

For counts $x_1,\ldots,x_n$ from `n` intervals of equal length:

$$
\hat{\lambda}=\bar{x}=\frac{\text{total number of events}}{\text{number of intervals}}
$$

$$
SE(\hat{\lambda})=\sqrt{\frac{\hat{\lambda}}{n}}
$$

### Confidence Interval

For a large total count:

$$
\hat{\lambda}\pm z_{1-\alpha/2}\sqrt{\frac{\hat{\lambda}}{n}}
$$

### Hypothesis Test

For a single observed count `x` and $H_0:\lambda=\lambda_0$, the p-value is calculated directly from the Poisson distribution:

| Alternative | P-value |
|---|---|
| $H_1:\lambda>\lambda_0$ | $P(X\geq x)$ |
| $H_1:\lambda<\lambda_0$ | $P(X\leq x)$ |

For large $\lambda_0$, the normal approximation $X\approx N(\lambda_0,\lambda_0)$ can be used:

$$
z_{obs}=\frac{x-\lambda_0}{\sqrt{\lambda_0}}
$$

### Poisson Approximation to the Binomial

When `n` is large and `p` is small:

$$
B(n,p)\approx Poisson(np)
$$

### Example

A help desk records 36 calls during 12 hours.

$$
\hat{\lambda}=\frac{36}{12}=3\text{ calls per hour}, \qquad SE=\sqrt{\frac{3}{12}}=0.5
$$

**95% confidence interval:**

$$
3\pm 1.96\cdot 0.5=[2.02,\ 3.98]
$$

**Expected number of calls in an 8-hour day:**

$$
\lambda_8=3\cdot 8=24
$$

## Choosing a Method

| Situation | Method |
|---|---|
| One proportion, large sample | z-test or z-interval |
| One proportion, small sample | Exact binomial test |
| Two proportions | Two-proportion z-test or chi-square test |
| More than two proportions | Chi-square test |
| Several categories against a specified distribution | Chi-square goodness-of-fit test |
| Two categorical variables | Chi-square test of independence |
| Number of events per interval | Poisson model |

## Python Reference

### `statsmodels.stats.proportion`

```python
from statsmodels.stats.proportion import (
    proportion_confint,
    proportions_ztest,
    confint_proportions_2indep,
)
```

**Confidence interval for one proportion:**

```python
proportion_confint(count=120, nobs=400, alpha=0.05, method="normal")
# (0.255, 0.345)
```

**Test for one proportion:**

```python
z_obs, p_value = proportions_ztest(count=120, nobs=400, value=0.25, prop_var=0.25)
# z_obs = 2.309, p_value = 0.021
```

**Test for two proportions:**

```python
z_obs, p_value = proportions_ztest(count=[45, 30], nobs=[150, 150])
# z_obs = 2.0, p_value = 0.046
```

**Confidence interval for a difference between two proportions:**

```python
confint_proportions_2indep(45, 150, 30, 150, method="wald")
# (0.003, 0.197)
```

| Function | Purpose | Key arguments |
|---|---|---|
| `proportion_confint()` | Confidence interval, one proportion | `count`, `nobs`, `alpha`, `method` |
| `proportions_ztest()` | z-test, one or two proportions | `count`, `nobs`, `value`, `alternative`, `prop_var` |
| `confint_proportions_2indep()` | Confidence interval, two proportions | `count1`, `nobs1`, `count2`, `nobs2`, `method` |

### Binomial Calculations

```python
import numpy as np
import scipy.stats as stats

# Exact binomial test, two-sided
stats.binomtest(k=9, n=20, p=0.25).pvalue

# One-sided
stats.binomtest(k=9, n=20, p=0.25, alternative="greater").pvalue

# Equivalent manual calculation of P(X >= 9)
stats.binom.sf(8, n=20, p=0.25)
```

### Normal Approximation

```python
n, p = 100, 0.4

# Exact
stats.binom.cdf(45, n, p)

# Approximation with continuity correction
stats.norm.cdf(45.5, loc=n * p, scale=np.sqrt(n * p * (1 - p)))
```

### Poisson Calculations

```python
counts = np.array([2, 4, 3, 1, 5, 3, 2, 4, 3, 3, 2, 4])

lam_hat = np.mean(counts)
se = np.sqrt(lam_hat / len(counts))

z_crit = stats.norm.ppf(0.975)
(lam_hat - z_crit * se, lam_hat + z_crit * se)

# Probability of at least 30 calls in 8 hours with rate 3 per hour
stats.poisson.sf(29, mu=3 * 8)
```

## Exam Notes

- A proportion is estimated by $\hat{p}=x/n$ with $SE=\sqrt{\hat{p}(1-\hat{p})/n}$.
- Proportions use the normal distribution, not the t-distribution.
- The confidence interval uses $\hat{p}$ in the standard error; the test uses $p_0$.
- For two proportions, the interval uses the unpooled standard error and the test uses the pooled proportion.
- Normal approximation: requires $np>15$ and $n(1-p)>15$.
- For small samples, use the exact binomial test.
- $P(X\geq x)$ for a discrete variable is `sf(x - 1)`.
- For a sample size calculation with unknown `p`, use $p=0.5$ and round up.
- Poisson: the mean equals the variance, and $\lambda$ scales with the length of the interval.
- $\hat{\lambda}$ is the total count divided by the number of intervals.
- The two-proportion z-test and the $2\times 2$ chi-square test are equivalent: $\chi^2=z^2$.
