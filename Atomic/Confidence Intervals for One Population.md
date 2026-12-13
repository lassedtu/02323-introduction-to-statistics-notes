This note covers confidence intervals for the parameters of a single population: the mean, the proportion, and the variance or standard deviation.

## Overview

| Parameter | Estimate | Distribution | Confidence interval |
|---|---|---|---|
| Mean, $\sigma$ known | $\bar{x}$ | Normal | $$\bar{x}\pm z_{1-\alpha/2}\frac{\sigma}{\sqrt{n}}$$ |
| Mean, $\sigma$ unknown | $\bar{x}$ | $t(n-1)$ | $$\bar{x}\pm t_{1-\alpha/2}\frac{s}{\sqrt{n}}$$ |
| Proportion | $\hat{p}$ | Normal | $$\hat{p}\pm z_{1-\alpha/2}\sqrt{\frac{\hat{p}(1-\hat{p})}{n}}$$ |
| Variance | $s^2$ | $\chi^2(n-1)$ | $$\left[\frac{(n-1)s^2}{\chi^2_{1-\alpha/2}},\frac{(n-1)s^2}{\chi^2_{\alpha/2}}\right]$$ |

## Confidence Interval for a Population Mean

### Known vs Unknown Population Standard Deviation

| Situation | Standard error | Critical value | Interval |
|---|---|---|---|
| $\sigma$ known | $\sigma/\sqrt{n}$ | $z_{1-\alpha/2}$ | Z-interval |
| $\sigma$ unknown | $s/\sqrt{n}$ | $t_{1-\alpha/2}(n-1)$ | t-interval |

The population standard deviation is almost never known in practice. When the standard deviation is calculated from the sample, use the t-interval.

### Z-Interval

When $\sigma$ is known:

$$
\bar{x}\pm z_{1-\alpha/2}\cdot\frac{\sigma}{\sqrt{n}}
$$

### t-Interval

When $\sigma$ is unknown and estimated by `s`:

$$
\bar{x}\pm t_{1-\alpha/2}(n-1)\cdot\frac{s}{\sqrt{n}}
$$

Where:
- $\bar{x}$: Sample mean.
- `s`: Sample standard deviation.
- `n`: Sample size.
- $t_{1-\alpha/2}(n-1)$: Quantile of the t-distribution with $n-1$ degrees of freedom.

The t-interval is wider than the z-interval because the t-quantile accounts for the uncertainty in estimating $\sigma$.

### Assumptions

- The observations are a random sample: independent and identically distributed.
- The population is normally distributed, **or** the sample size is large enough for the Central Limit Theorem to apply (rule of thumb: $n\geq 30$).

For small samples, check normality with a QQ-plot. For skewed data, consider a log transformation or a bootstrap confidence interval.

### Example

A sample of 25 components has mean weight 50 g and standard deviation 8 g.

$$
SE=\frac{8}{\sqrt{25}}=1.6, \qquad t_{0.975}(24)=2.064
$$

$$
50\pm 2.064\cdot 1.6=50\pm 3.30=[46.70,\ 53.30]
$$

We are 95% confident that the mean weight of all components is between 46.70 g and 53.30 g.

If $\sigma=8$ had been known, the z-interval would be:

$$
50\pm 1.960\cdot 1.6=50\pm 3.14=[46.86,\ 53.14]
$$

## Confidence Interval for a Population Proportion

### Formula

For `x` successes in `n` trials, the estimated proportion is:

$$
\hat{p}=\frac{x}{n}
$$

The confidence interval is:

$$
\hat{p}\pm z_{1-\alpha/2}\cdot\sqrt{\frac{\hat{p}(1-\hat{p})}{n}}
$$

The normal distribution is used, not the t-distribution, because the standard error depends only on $\hat{p}$ and no separate standard deviation is estimated.

### Assumptions

- The observations are independent, each with the same probability of success.
- The sample is large enough for the normal approximation. Rule of thumb used in the course:

$$
n\hat{p}>15 \qquad \text{and} \qquad n(1-\hat{p})>15
$$

In words, there should be more than 15 successes and more than 15 failures.

### Example

In a survey of 400 customers, 120 are satisfied.

$$
\hat{p}=\frac{120}{400}=0.30
$$

**Check the assumption:** 120 successes and 280 failures are both greater than 15.

$$
SE=\sqrt{\frac{0.30\cdot 0.70}{400}}=0.0229
$$

$$
0.30\pm 1.960\cdot 0.0229=0.30\pm 0.045=[0.255,\ 0.345]
$$

We are 95% confident that between 25.5% and 34.5% of all customers are satisfied.

### Sample Size

To obtain a margin of error `ME`:

$$
n=p(1-p)\left(\frac{z_{1-\alpha/2}}{ME}\right)^2
$$

Use a prior guess of `p`, or $p=0.5$ if nothing is known.

## Confidence Interval for Population Variance

### Formula

For a sample from a normal distribution:

$$
\frac{(n-1)S^2}{\sigma^2}\sim\chi^2(n-1)
$$

The confidence interval for the variance is:

$$
\left[\frac{(n-1)s^2}{\chi^2_{1-\alpha/2}(n-1)},\ \frac{(n-1)s^2}{\chi^2_{\alpha/2}(n-1)}\right]
$$

The confidence interval for the standard deviation is obtained by taking the square root of both limits:

$$
\left[\sqrt{\frac{(n-1)s^2}{\chi^2_{1-\alpha/2}(n-1)}},\ \sqrt{\frac{(n-1)s^2}{\chi^2_{\alpha/2}(n-1)}}\right]
$$

**Important:**
- The larger quantile, $\chi^2_{1-\alpha/2}$, gives the **lower** limit.
- The interval is **not symmetric** around $s^2$. It is not of the form estimate $\pm$ margin of error.

### Assumptions

- The observations are a random sample.
- The population is normally distributed.

This interval is sensitive to departures from normality, even for large samples. The Central Limit Theorem does not help here.

### Example

A sample of 25 components has standard deviation 8 g, so $s^2=64$.

$$
\chi^2_{0.025}(24)=12.40, \qquad \chi^2_{0.975}(24)=39.36
$$

**95% confidence interval for the variance:**

$$
\left[\frac{24\cdot 64}{39.36},\ \frac{24\cdot 64}{12.40}\right]=[39.0,\ 123.9]
$$

**95% confidence interval for the standard deviation:**

$$
\left[\sqrt{39.0},\ \sqrt{123.9}\right]=[6.25,\ 11.13]
$$

## Assumptions and Conditions Summary

| Interval | Assumptions | How to check |
|---|---|---|
| Mean (t) | Random sample; normal population or large `n` | QQ-plot, histogram, sample size |
| Proportion | Independent trials; $n\hat{p}>15$ and $n(1-\hat{p})>15$ | Count successes and failures |
| Variance | Random sample; normal population | QQ-plot |

## Choosing the Correct Interval

1. Identify the parameter: mean, proportion or variance.
2. For a mean, determine whether the standard deviation is known or estimated from the sample.
3. Identify the confidence level and the quantile: $1-\alpha/2$.
4. Determine the degrees of freedom: $n-1$.
5. Calculate the standard error and the interval.
6. Interpret the interval in the context of the problem.

## Python Reference

### Mean

```python
import numpy as np
import scipy.stats as stats

data = np.array([48, 52, 55, 47, 51, 49, 53, 50])

n = len(data)
mean = np.mean(data)
se = stats.sem(data)

# t-interval
stats.t.interval(0.95, df=n - 1, loc=mean, scale=se)

# Equivalent using the t-test result
stats.ttest_1samp(data, popmean=0).confidence_interval(0.95)
```

From summary statistics:

```python
n, mean, s = 25, 50, 8

se = s / np.sqrt(n)
t_crit = stats.t.ppf(0.975, df=n - 1)

(mean - t_crit * se, mean + t_crit * se)
```

### Proportion

```python
from statsmodels.stats.proportion import proportion_confint

x, n = 120, 400

# Normal approximation interval
proportion_confint(count=x, nobs=n, alpha=0.05, method="normal")
```

Manual calculation:

```python
p_hat = x / n
se = np.sqrt(p_hat * (1 - p_hat) / n)
z_crit = stats.norm.ppf(0.975)

(p_hat - z_crit * se, p_hat + z_crit * se)
```

### Variance and Standard Deviation

```python
n, s = 25, 8

lower_var = (n - 1) * s**2 / stats.chi2.ppf(0.975, df=n - 1)
upper_var = (n - 1) * s**2 / stats.chi2.ppf(0.025, df=n - 1)

# Variance
(lower_var, upper_var)

# Standard deviation
(np.sqrt(lower_var), np.sqrt(upper_var))
```

## Exam Notes

- Use the t-distribution for a mean when the standard deviation is estimated from the sample.
- Use the normal distribution for a mean only when $\sigma$ is known.
- Use the normal distribution for proportions.
- Use the chi-square distribution for variances and standard deviations.
- The degrees of freedom are $n-1$ for both the t and the chi-square intervals.
- A 95% interval uses the quantiles 0.975 and, for variances, also 0.025.
- For the variance interval, divide by the larger quantile to obtain the lower limit.
- The variance interval is not symmetric around the estimate.
- Take square roots of the variance limits to obtain the interval for the standard deviation.
- The proportion interval requires more than 15 successes and more than 15 failures.
- The variance interval requires normally distributed data.
- Use the standard error $s/\sqrt{n}$, not the standard deviation `s`, in the interval for a mean.
