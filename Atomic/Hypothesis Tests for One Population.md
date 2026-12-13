This note covers hypothesis tests for the parameters of a single population: the mean, the proportion and the variance.

## Overview

| Parameter | Null hypothesis | Test statistic | Distribution under $H_0$ |
|---|---|---|---|
| Mean, $\sigma$ known | $\mu=\mu_0$ | $$z=\frac{\bar{x}-\mu_0}{\sigma/\sqrt{n}}$$ | $N(0,1^2)$ |
| Mean, $\sigma$ unknown | $\mu=\mu_0$ | $$t=\frac{\bar{x}-\mu_0}{s/\sqrt{n}}$$ | $t(n-1)$ |
| Proportion | $p=p_0$ | $$z=\frac{\hat{p}-p_0}{\sqrt{p_0(1-p_0)/n}}$$ | $N(0,1^2)$ |
| Variance | $\sigma^2=\sigma_0^2$ | $$\chi^2=\frac{(n-1)s^2}{\sigma_0^2}$$ | $\chi^2(n-1)$ |

## One-Sample Z-Test

Use the z-test for a mean when the population standard deviation $\sigma$ is **known**.

### Hypotheses

$$
H_0:\mu=\mu_0, \qquad H_1:\mu\neq\mu_0
$$

### Test Statistic

$$
z_{obs}=\frac{\bar{x}-\mu_0}{\sigma/\sqrt{n}}
$$

### P-Value

$$
p=2\cdot P(Z>\lvert z_{obs}\rvert)
$$

Reject $H_0$ at the 5% level when $\lvert z_{obs}\rvert>1.96$.

### Assumptions

- Random sample.
- $\sigma$ is known.
- Normal population, or a large sample.

## One-Sample T-Test

Use the t-test for a mean when the population standard deviation is **unknown** and estimated by `s`. This is the usual situation.

### Hypotheses

$$
H_0:\mu=\mu_0, \qquad H_1:\mu\neq\mu_0
$$

### Test Statistic

$$
t_{obs}=\frac{\bar{x}-\mu_0}{s/\sqrt{n}}
$$

Under $H_0$, the test statistic follows a t-distribution with $n-1$ degrees of freedom.

### P-Value

| Alternative | P-value |
|---|---|
| $H_1:\mu\neq\mu_0$ | $2\cdot P(T>\lvert t_{obs}\rvert)$ |
| $H_1:\mu>\mu_0$ | $P(T>t_{obs})$ |
| $H_1:\mu<\mu_0$ | $P(T<t_{obs})$ |

### Assumptions

- The observations are a random sample.
- The population is normally distributed, or the sample is large ($n\geq 30$ as a rule of thumb).

Check normality with a QQ-plot for small samples.

### Example

A sample of 25 components has mean 50 g and standard deviation 8 g. Test whether the population mean differs from 47 g.

$$
H_0:\mu=47, \qquad H_1:\mu\neq 47
$$

$$
t_{obs}=\frac{50-47}{8/\sqrt{25}}=1.875
$$

$$
p=2\cdot P(T>1.875)=0.073 \qquad (24\text{ degrees of freedom})
$$

Since $p>0.05$, $H_0$ is not rejected. There is not sufficient evidence that the mean differs from 47 g.

## Tests for Population Proportions

### Hypotheses

$$
H_0:p=p_0, \qquad H_1:p\neq p_0
$$

### Test Statistic

$$
z_{obs}=\frac{\hat{p}-p_0}{\sqrt{\dfrac{p_0(1-p_0)}{n}}}
$$

Equivalently, using the number of successes `x`:

$$
z_{obs}=\frac{x-np_0}{\sqrt{np_0(1-p_0)}}
$$

**Important:** The standard error in the test uses the **hypothesised** proportion $p_0$, because the test is calculated under the assumption that $H_0$ is true. The confidence interval uses $\hat{p}$ instead.

### P-Value

$$
p=2\cdot P(Z>\lvert z_{obs}\rvert)
$$

### Assumptions

- Independent trials with a constant probability of success.
- The sample is large enough for the normal approximation:

$$
np_0>15 \qquad \text{and} \qquad n(1-p_0)>15
$$

For small samples, use the exact binomial test.

### Example

In a survey of 400 customers, 120 are satisfied. Test whether the proportion of satisfied customers differs from 25%.

$$
H_0:p=0.25, \qquad H_1:p\neq 0.25
$$

**Check the assumption:** $np_0=100$ and $n(1-p_0)=300$ are both greater than 15.

$$
\hat{p}=\frac{120}{400}=0.30
$$

$$
z_{obs}=\frac{0.30-0.25}{\sqrt{\dfrac{0.25\cdot 0.75}{400}}}=\frac{0.05}{0.02165}=2.309
$$

$$
p=2\cdot P(Z>2.309)=0.021
$$

Since $p<0.05$, $H_0$ is rejected. There is significant evidence that the proportion of satisfied customers differs from 25%.

## Tests for Population Variance

### Hypotheses

$$
H_0:\sigma^2=\sigma_0^2, \qquad H_1:\sigma^2\neq\sigma_0^2
$$

A hypothesis about the standard deviation is tested by squaring the hypothesised value.

### Test Statistic

$$
\chi^2_{obs}=\frac{(n-1)s^2}{\sigma_0^2}
$$

Under $H_0$, the test statistic follows a chi-square distribution with $n-1$ degrees of freedom.

### P-Value

The chi-square distribution is not symmetric, so the two-sided p-value is twice the smaller tail probability:

$$
p=2\cdot\min\left(P(\chi^2<\chi^2_{obs}),\ P(\chi^2>\chi^2_{obs})\right)
$$

| Alternative | P-value |
|---|---|
| $H_1:\sigma^2\neq\sigma_0^2$ | Twice the smaller tail probability |
| $H_1:\sigma^2>\sigma_0^2$ | $P(\chi^2>\chi^2_{obs})$ |
| $H_1:\sigma^2<\sigma_0^2$ | $P(\chi^2<\chi^2_{obs})$ |

### Assumptions

- The observations are a random sample.
- The population is normally distributed.

The test is sensitive to departures from normality, regardless of the sample size.

### Example

A sample of 25 components has standard deviation 8 g. Test whether the variance differs from 40.

$$
H_0:\sigma^2=40, \qquad H_1:\sigma^2\neq 40
$$

$$
\chi^2_{obs}=\frac{24\cdot 8^2}{40}=38.4
$$

$$
P(\chi^2>38.4)=0.0315, \qquad p=2\cdot 0.0315=0.063
$$

Since $p>0.05$, $H_0$ is not rejected. The 95% confidence interval for the variance, $[39.0,\ 123.9]$, contains 40.

## Assumptions and Interpretation

| Test | Assumptions | Robustness |
|---|---|---|
| Z-test for a mean | Known $\sigma$; normal population or large `n` | Rarely applicable in practice |
| T-test for a mean | Normal population or large `n` | Robust for moderate and large samples |
| Proportion test | $np_0>15$ and $n(1-p_0)>15$ | Use an exact test for small samples |
| Variance test | Normal population | Not robust to non-normality |

Interpretation:

- A rejected $H_0$ means that the data provide evidence that the parameter differs from the hypothesised value.
- A non-rejected $H_0$ means that the data are compatible with the hypothesised value, not that it is true.
- Report the estimate and a confidence interval together with the p-value.
- A two-sided test at level $\alpha$ agrees with the $100(1-\alpha)\%$ confidence interval for means and variances. For proportions, the test and the interval use different standard errors and can disagree in borderline cases.

## Python Reference

### Mean

```python
import numpy as np
import scipy.stats as stats

data = np.array([48, 52, 55, 47, 51, 49, 53, 50])

# One-sample t-test
result = stats.ttest_1samp(data, popmean=47)

result.statistic   # t_obs
result.pvalue      # Two-sided p-value
result.df          # Degrees of freedom
```

From summary statistics:

```python
n, mean, s = 25, 50, 8
mu_0 = 47

t_obs = (mean - mu_0) / (s / np.sqrt(n))
p_value = 2 * stats.t.sf(abs(t_obs), df=n - 1)
```

### Proportion

```python
x, n = 120, 400
p_0 = 0.25

p_hat = x / n
z_obs = (p_hat - p_0) / np.sqrt(p_0 * (1 - p_0) / n)
p_value = 2 * stats.norm.sf(abs(z_obs))
```

With `statsmodels`:

```python
from statsmodels.stats.proportion import proportions_ztest

z_obs, p_value = proportions_ztest(count=x, nobs=n, value=p_0, prop_var=p_0)
```

**Important:** Without `prop_var=p_0`, the function uses $\hat{p}$ in the standard error and gives a slightly different result from the formula above.

Exact binomial test for small samples:

```python
stats.binomtest(k=9, n=20, p=0.25).pvalue
```

### Variance

```python
n, s = 25, 8
sigma2_0 = 40

chi2_obs = (n - 1) * s**2 / sigma2_0

p_value = 2 * min(
    stats.chi2.cdf(chi2_obs, df=n - 1),
    stats.chi2.sf(chi2_obs, df=n - 1)
)
```

## Exam Notes

- Use a t-test for a mean when the standard deviation is calculated from the sample.
- Use a z-test for a mean only when $\sigma$ is known.
- Use a z-test for a proportion, with $p_0$ in the standard error.
- Use a chi-square test for a variance.
- The degrees of freedom are $n-1$ for the t-test and the variance test.
- The test statistic for a mean divides by the standard error $s/\sqrt{n}$, not by `s`.
- A two-sided p-value for a t-test or z-test is twice the tail probability beyond $\lvert t_{obs}\rvert$.
- For the variance test, the two-sided p-value is twice the smaller tail probability.
- To test a standard deviation, convert it to a variance first.
- The proportion test requires $np_0>15$ and $n(1-p_0)>15$.
- The variance test requires normally distributed data.
