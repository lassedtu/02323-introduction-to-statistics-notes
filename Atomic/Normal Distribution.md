## Definition

The normal distribution is a continuous, symmetric, bell-shaped distribution. It is the most important distribution in statistics.

It is used to model measurements that vary symmetrically around a typical value, and it describes the distribution of sample means for large samples through the Central Limit Theorem.

Examples:
- Heights and weights in a population.
- Measurement errors.
- Residuals in a regression model.
- Averages of many independent observations.

$$
X \sim N(\mu, \sigma^2)
$$

Parameters:
- $\mu$: Mean, which determines the location of the centre.
- $\sigma^2$: Variance.
- $\sigma$: Standard deviation, which determines the width.

The possible values are:

$$
X \in (-\infty, \infty)
$$

**Important:** The notation $N(\mu,\sigma^2)$ uses the variance as its second parameter. If $X \sim N(100, 15^2)$, the standard deviation is 15 and the variance is 225.

## Probability Density Function (PDF)

$$
f(x)=\frac{1}{\sigma\sqrt{2\pi}}e^{-\frac{(x-\mu)^2}{2\sigma^2}}
$$

Properties:
- Symmetric around $\mu$.
- The mean, median and mode are all equal to $\mu$.
- A larger $\sigma$ gives a wider and flatter curve.
- The curve never reaches zero, but almost all probability lies within $\mu \pm 3\sigma$.

### Cumulative Distribution Function (CDF)

$$
F(x)=P(X \leq x)=\int_{-\infty}^{x}f(t)\,dt
$$

The CDF has no closed-form expression. It is calculated with software or from a table of the standard normal distribution.

### Symmetry

Because the distribution is symmetric around $\mu$:

$$
P(X \leq \mu - c)=P(X \geq \mu + c)
$$

For the standard normal distribution:

$$
\Phi(-z)=1-\Phi(z)
$$

## Expected Value and Variance

$$
E(X)=\mu
$$

$$
Var(X)=\sigma^2
$$

## Standard Normal Distribution

The standard normal distribution has mean 0 and standard deviation 1.

$$
Z \sim N(0, 1^2)
$$

Its CDF is denoted by $\Phi(z)$ and its quantiles by $z_p$:

$$
\Phi(z)=P(Z \leq z), \qquad P(Z \leq z_p)=p
$$

### Standardisation and Z-Scores

Any normal random variable can be transformed into a standard normal variable:

$$
Z=\frac{X-\mu}{\sigma}
$$

The z-score describes how many standard deviations a value is from the mean.

Probabilities are calculated as:

$$
P(X \leq x)=\Phi\left(\frac{x-\mu}{\sigma}\right)
$$

$$
P(a \leq X \leq b)=\Phi\left(\frac{b-\mu}{\sigma}\right)-\Phi\left(\frac{a-\mu}{\sigma}\right)
$$

A quantile is transformed back to the original scale with:

$$
x_p=\mu+z_p\sigma
$$

### Common Quantiles

| Probability `p` | Quantile $z_p$ | Typical use |
|---:|---:|---|
| 0.90 | 1.282 | 80% two-sided interval |
| 0.95 | 1.645 | 90% two-sided interval, 5% one-sided test |
| 0.975 | 1.960 | 95% two-sided interval |
| 0.995 | 2.576 | 99% two-sided interval |

By symmetry, $z_{0.025}=-1.960$ and $z_{0.05}=-1.645$.

## Empirical Rule

| Interval | Probability |
|---|---:|
| $$\mu \pm 1\sigma$$ | 68.3% |
| $$\mu \pm 2\sigma$$ | 95.4% |
| $$\mu \pm 3\sigma$$ | 99.7% |

Exactly 95% of the distribution lies within $\mu \pm 1.96\sigma$.

## Linear Combinations of Normal Variables

A linear transformation of a normal variable is also normal:

$$
aX+b \sim N(a\mu+b,\ a^2\sigma^2)
$$

The sum or difference of **independent** normal variables is normal:

$$
X_1+X_2 \sim N(\mu_1+\mu_2,\ \sigma_1^2+\sigma_2^2)
$$

$$
X_1-X_2 \sim N(\mu_1-\mu_2,\ \sigma_1^2+\sigma_2^2)
$$

The variances are added in both cases.

For a sample of `n` independent observations from $N(\mu,\sigma^2)$, the sample mean is normally distributed:

$$
\bar{X} \sim N\left(\mu,\ \frac{\sigma^2}{n}\right)
$$

The sum is distributed as:

$$
\sum_{i=1}^{n}X_i \sim N(n\mu,\ n\sigma^2)
$$

## Using SciPy

Use `stats.norm(loc, scale)` to create a normal distribution.

**Important:** SciPy uses the **standard deviation**, not the variance:
- `loc`: Mean, $\mu$.
- `scale`: Standard deviation, $\sigma$.

```python
import scipy.stats as stats

# Normal distribution with mean 100 and standard deviation 15
dist = stats.norm(loc=100, scale=15)
```

If the variance is given, take the square root:

```python
import numpy as np

variance = 225
dist = stats.norm(loc=100, scale=np.sqrt(variance))
```

Without arguments, `stats.norm()` is the standard normal distribution.

### Probability Calculations

```python
# Density at x = 110
dist.pdf(110)

# Probability that X is at most 120
dist.cdf(120)

# Probability that X is greater than 130
dist.sf(130)

# Probability that X is between 90 and 110
dist.cdf(110) - dist.cdf(90)

# 95th percentile
dist.ppf(0.95)

# Value exceeded with probability 0.05
dist.isf(0.05)
```

### Standard Normal Calculations

```python
# P(Z <= 1.96)
stats.norm.cdf(1.96)

# Quantile used for a 95% confidence interval
stats.norm.ppf(0.975)

# Two-sided p-value for an observed z = 2.31
2 * stats.norm.sf(abs(2.31))
```

### Random Sampling

```python
# Generate 10 random observations
samples = dist.rvs(size=10)

# Generate 1000 random observations
samples = dist.rvs(size=1000)
```

### Expected Value and Variance

```python
# Expected value
dist.mean()

# Variance
dist.var()

# Standard deviation
dist.std()
```

## Practical Example

The scores on a test are normally distributed with mean 100 and standard deviation 15.

$$
X \sim N(100, 15^2)
$$

**Probability of a score of at most 120:**

$$
P(X \leq 120)=\Phi\left(\frac{120-100}{15}\right)=\Phi(1.33)=0.909
$$

```python
stats.norm.cdf(120, loc=100, scale=15)
```

**Probability of a score between 90 and 110:**

$$
P(90 \leq X \leq 110)=\Phi(0.667)-\Phi(-0.667)=0.495
$$

```python
stats.norm.cdf(110, loc=100, scale=15) - stats.norm.cdf(90, loc=100, scale=15)
```

**Probability of a score above 130:**

$$
P(X>130)=1-\Phi(2)=0.0228
$$

```python
stats.norm.sf(130, loc=100, scale=15)
```

**Score required to be among the top 5%:**

$$
x_{0.95}=100+1.645\cdot 15=124.7
$$

```python
stats.norm.ppf(0.95, loc=100, scale=15)
```

**Probability that the mean of 25 scores exceeds 106:**

$$
\bar{X} \sim N\left(100,\ \frac{15^2}{25}\right), \qquad \sigma_{\bar{X}}=\frac{15}{\sqrt{25}}=3
$$

$$
P(\bar{X}>106)=1-\Phi\left(\frac{106-100}{3}\right)=1-\Phi(2)=0.0228
$$

```python
stats.norm.sf(106, loc=100, scale=15 / np.sqrt(25))
```

## Quick Reference

| Concept | Formula |
|---|---|
| PDF | $$f(x)=\frac{1}{\sigma\sqrt{2\pi}}e^{-\frac{(x-\mu)^2}{2\sigma^2}}$$ |
| Standardisation | $$Z=\frac{X-\mu}{\sigma}$$ |
| Quantile | $$x_p=\mu+z_p\sigma$$ |
| Expected value | $$E(X)=\mu$$ |
| Variance | $$Var(X)=\sigma^2$$ |
| Sample mean | $$\bar{X}\sim N(\mu,\sigma^2/n)$$ |
| SciPy | `stats.norm(loc=mu, scale=sigma)` |
| PDF in SciPy | `stats.norm.pdf(x, loc, scale)` |
| CDF in SciPy | `stats.norm.cdf(x, loc, scale)` |
| Survival function | `stats.norm.sf(x, loc, scale)` |
| Quantile | `stats.norm.ppf(p, loc, scale)` |

## Important Notes

- The normal distribution is symmetric and fully described by $\mu$ and $\sigma$.
- The notation $N(\mu,\sigma^2)$ contains the variance, while SciPy's `scale` is the standard deviation.
- `pdf(x)` is a density, not a probability. Use `cdf()` and `sf()` for probabilities.
- Since the distribution is continuous, $P(X \leq x)=P(X<x)$.
- Use `ppf()` to find a value from a probability and `cdf()` to find a probability from a value.
- When adding or subtracting independent normal variables, add the variances.
- The standard deviation of a sample mean is $\sigma/\sqrt{n}$, not $\sigma$.
- The empirical rule applies only to distributions that are approximately normal.
- Use a QQ-plot to assess whether data can be assumed to be normally distributed.
