A confidence interval is a range of plausible values for an unknown population parameter. It combines a point estimate with a measure of its uncertainty.

## Main Concepts

### Meaning of a Confidence Interval

A point estimate such as $\bar{x}$ is almost never exactly equal to the true parameter. A confidence interval gives a range that is likely to contain the parameter:

$$
\text{estimate} \pm \text{margin of error}
$$

A $100(1-\alpha)\%$ confidence interval is calculated by a method that captures the true parameter in $100(1-\alpha)\%$ of repeated samples.

### Confidence Level

The **confidence level** is $1-\alpha$, where $\alpha$ is the significance level.

| Confidence level | $\alpha$ | $\alpha/2$ | Quantile used |
|---:|---:|---:|---:|
| 90% | 0.10 | 0.05 | 0.95 |
| 95% | 0.05 | 0.025 | 0.975 |
| 99% | 0.01 | 0.005 | 0.995 |

A two-sided interval places $\alpha/2$ in each tail. Therefore, a 95% interval uses the 0.975 quantile, not the 0.95 quantile.

### Standard Error

The **standard error** is the estimated standard deviation of the estimator. It measures how much the estimate varies between samples.

$$
SE(\bar{x})=\frac{s}{\sqrt{n}}, \qquad SE(\hat{p})=\sqrt{\frac{\hat{p}(1-\hat{p})}{n}}
$$

### Critical Values

The **critical value** is a quantile of the relevant distribution. It determines how many standard errors the interval extends on each side of the estimate.

| Distribution | Critical value | Used when |
|---|---|---|
| Standard normal | $z_{1-\alpha/2}$ | $\sigma$ known, or proportions |
| t | $t_{1-\alpha/2}(\nu)$ | $\sigma$ estimated by `s` |
| Chi-square | $\chi^2_{\alpha/2}$ and $\chi^2_{1-\alpha/2}$ | Variances |

| Confidence level | $z_{1-\alpha/2}$ | $t_{1-\alpha/2}(10)$ | $t_{1-\alpha/2}(30)$ |
|---:|---:|---:|---:|
| 90% | 1.645 | 1.812 | 1.697 |
| 95% | 1.960 | 2.228 | 2.042 |
| 99% | 2.576 | 3.169 | 2.750 |

### Margin of Error

The **margin of error** is half the width of a symmetric confidence interval:

$$
ME=\text{critical value}\cdot\text{standard error}
$$

For a mean:

$$
ME=t_{1-\alpha/2}\cdot\frac{s}{\sqrt{n}}
$$

The width of the interval is $2\cdot ME$.

## Mathematical Formulas

### General Form

$$
\hat{\theta} \pm \text{critical value}\cdot SE(\hat{\theta})
$$

### Confidence Interval for a Mean

$$
\bar{x} \pm t_{1-\alpha/2}(n-1)\cdot\frac{s}{\sqrt{n}}
$$

### Derivation

The standardised sample mean follows a t-distribution:

$$
T=\frac{\bar{X}-\mu}{S/\sqrt{n}}\sim t(n-1)
$$

Therefore:

$$
P\left(-t_{1-\alpha/2}\leq\frac{\bar{X}-\mu}{S/\sqrt{n}}\leq t_{1-\alpha/2}\right)=1-\alpha
$$

Isolating $\mu$ gives:

$$
P\left(\bar{X}-t_{1-\alpha/2}\frac{S}{\sqrt{n}}\leq\mu\leq\bar{X}+t_{1-\alpha/2}\frac{S}{\sqrt{n}}\right)=1-\alpha
$$

The limits are random, while $\mu$ is fixed.

## What Affects the Width

| Change | Effect on the interval |
|---|---|
| Larger sample size `n` | Narrower |
| Larger standard deviation `s` | Wider |
| Higher confidence level | Wider |
| Lower confidence level | Narrower |

Since the standard error depends on $\sqrt{n}$, the sample size must be four times larger to halve the width.

There is a trade-off between confidence and precision. A 99% interval is more likely to contain the parameter, but it is wider and therefore less informative.

### Sample Size for a Desired Margin of Error

For a mean, with an assumed standard deviation $\sigma$:

$$
n=\left(\frac{z_{1-\alpha/2}\cdot\sigma}{ME}\right)^2
$$

For a proportion, with an assumed proportion `p`:

$$
n=p(1-p)\left(\frac{z_{1-\alpha/2}}{ME}\right)^2
$$

If no guess of `p` is available, use $p=0.5$, which gives the largest required sample size:

$$
n=\frac{1}{4}\left(\frac{z_{1-\alpha/2}}{ME}\right)^2
$$

Always round the result **up** to the next integer.

## Interpretation of Confidence Intervals

### Correct Interpretation

"We are 95% confident that the true population mean lies between 46.7 and 53.3."

This means that the method produces intervals that contain the true parameter in 95% of repeated samples.

### Incorrect Interpretations

| Statement | Why it is wrong |
|---|---|
| "There is a 95% probability that $\mu$ lies in this specific interval." | $\mu$ is fixed, not random. The calculated interval either contains it or does not. |
| "95% of the observations lie in the interval." | The interval concerns the mean, not individual observations. |
| "95% of sample means lie in the interval." | The interval is centred on one sample mean, not on $\mu$. |
| "The interval contains the sample mean with 95% probability." | The sample mean is always in the centre of the interval. |

A confidence interval describes uncertainty about a parameter. It does not describe the spread of the data.

### One-Sided Intervals

A one-sided interval places all of $\alpha$ in one tail and uses the quantile $1-\alpha$:

$$
\mu\geq\bar{x}-t_{1-\alpha}\frac{s}{\sqrt{n}} \qquad \text{or} \qquad \mu\leq\bar{x}+t_{1-\alpha}\frac{s}{\sqrt{n}}
$$

## Relationship to Hypothesis Tests

A two-sided $100(1-\alpha)\%$ confidence interval corresponds to a two-sided hypothesis test at significance level $\alpha$.

| Hypothesised value $\mu_0$ | Test at level $\alpha$ | P-value |
|---|---|---|
| Inside the confidence interval | $H_0$ is not rejected | $p>\alpha$ |
| Outside the confidence interval | $H_0$ is rejected | $p<\alpha$ |

A confidence interval for a difference that does not contain `0` indicates a statistically significant difference.

## Worked Example

A sample of 25 observations has mean 50 and standard deviation 8.

**Standard error:**

$$
SE=\frac{8}{\sqrt{25}}=1.6
$$

**Critical value:**

$$
t_{0.975}(24)=2.064
$$

**Margin of error:**

$$
ME=2.064\cdot 1.6=3.30
$$

**95% confidence interval:**

$$
50 \pm 3.30=[46.70,\ 53.30]
$$

We are 95% confident that the population mean lies between 46.70 and 53.30. A hypothesised mean of 47 lies inside the interval and cannot be rejected at the 5% level, while a hypothesised mean of 55 can be rejected.

**Sample size for a margin of error of 2**, assuming $\sigma=8$:

$$
n=\left(\frac{1.96\cdot 8}{2}\right)^2=61.5 \quad\Longrightarrow\quad n=62
$$

**Sample size for a proportion with a margin of error of 0.03:**

$$
n=\frac{1}{4}\left(\frac{1.96}{0.03}\right)^2=1067.1 \quad\Longrightarrow\quad n=1068
$$

## Python Reference

```python
import numpy as np
import scipy.stats as stats

n = 25
mean = 50
s = 8
confidence = 0.95
alpha = 1 - confidence

# Standard error
se = s / np.sqrt(n)

# Critical value
t_crit = stats.t.ppf(1 - alpha / 2, df=n - 1)

# Margin of error
me = t_crit * se

# Confidence interval
lower = mean - me
upper = mean + me
```

The same interval using `stats.t.interval()`:

```python
stats.t.interval(0.95, df=n - 1, loc=mean, scale=se)
```

Sample size calculation:

```python
z = stats.norm.ppf(0.975)

# Mean
n_required = np.ceil((z * 8 / 2) ** 2)

# Proportion with unknown p
n_required = np.ceil(0.25 * (z / 0.03) ** 2)
```

See [[Confidence Interval Python Reference]] for all functions.

## Exam Notes

- A confidence interval has the form estimate $\pm$ critical value $\cdot$ standard error.
- The confidence level is $1-\alpha$.
- A 95% two-sided interval uses the 0.975 quantile.
- The margin of error is half the width of the interval.
- A larger sample gives a narrower interval; a higher confidence level gives a wider interval.
- Quadrupling the sample size halves the width.
- The parameter is fixed; the interval is random.
- The 95% refers to the method across repeated samples, not to a probability for one calculated interval.
- A confidence interval describes a parameter, not individual observations.
- A value outside the $100(1-\alpha)\%$ interval is rejected by a two-sided test at level $\alpha$.
- Always round a required sample size up.
