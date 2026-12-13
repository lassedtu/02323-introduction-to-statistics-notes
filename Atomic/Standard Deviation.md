## Definition

Standard deviation measures how spread out values are from their mean.

- A **small standard deviation** means values are close to the mean.
- A **large standard deviation** means values are more spread out.
- A standard deviation of `0` means all values are identical.

Standard deviation is the square root of variance.

$$
\sigma = \sqrt{Var(X)}
$$

## Population Standard Deviation

When working with an entire population, standard deviation is calculated as:

$$
\sigma = \sqrt{\frac{\sum_{i=1}^{N}(x_i-\mu)^2}{N}}
$$

Where:
- `N`: Number of observations.
- $x_i$: Individual observation.
- $\mu$: Population mean.
- $\sigma$: Population standard deviation.

## Sample Standard Deviation

When working with a sample, standard deviation is calculated as:

$$
s = \sqrt{\frac{\sum_{i=1}^{n}(x_i-\bar{x})^2}{n-1}}
$$

Where:
- `n`: Number of observations.
- $x_i$: Individual observation.
- $\bar{x}$: Sample mean.
- `s`: Sample standard deviation.

**Important:** The sample formula divides by `n - 1` instead of `n`. This is called Bessel's correction and helps produce an unbiased estimate of the population variance.

## Relationship Between Variance and Standard Deviation

Variance measures the average squared distance from the mean.

$$
Var(X)=\sigma^2
$$

Standard deviation is the square root of variance:

$$
\sigma=\sqrt{Var(X)}
$$

Unlike variance, standard deviation uses the same units as the original data.

For example:
- If measurements are in centimetres, standard deviation is in centimetres.
- Variance is in squared centimetres.

## Using NumPy

NumPy provides `np.std()` to calculate standard deviation.

```python
import numpy as np

data = [4, 6, 8, 10, 12]

# Population standard deviation
np.std(data)

# Sample standard deviation
np.std(data, ddof=1)
```

**Important:** NumPy uses `ddof=0` by default, which calculates population standard deviation.

Use `ddof=1` to calculate sample standard deviation.

## Using SciPy

SciPy provides `stats.tstd()` and `stats.tstd()`-related statistical functions for calculating standard deviation.

```python
import scipy.stats as stats

data = [4, 6, 8, 10, 12]

# Sample standard deviation
stats.tstd(data)

# Population standard deviation
stats.tstd(data, ddof=0)
```

Alternatively, use:

```python
# Sample standard deviation
stats.sem(data)  # Standard error of the mean, not standard deviation
```

**Note:** `stats.tstd()` calculates sample standard deviation by default.

## Standard Deviation in Probability Distributions

For a random variable, standard deviation is calculated from its variance.

$$
\sigma_X = \sqrt{E[(X-\mu)^2]}
$$

Where:

$$
\mu=E(X)
$$

For common distributions:

| Distribution | Standard Deviation |
|---|---|
| Bernoulli | $$\sqrt{p(1-p)}$$ |
| Binomial | $$\sqrt{np(1-p)}$$ |
| Poisson | $$\sqrt{\lambda}$$ |
| Geometric | $$\frac{\sqrt{1-p}}{p}$$ |
| Hypergeometric | $$\sqrt{n\frac{K}{M}(1-\frac{K}{M})\frac{M-n}{M-1}}$$ |
| Normal | $$\sigma$$ |
| Exponential | $$1/\lambda$$ |

## Standard Scores (Z-Scores)

A z-score describes how many standard deviations an observation is from the mean.

$$
z=\frac{x-\mu}{\sigma}
$$

Where:
- `x`: Observation.
- $\mu$: Mean.
- $\sigma$: Standard deviation.

Interpretation:

| Z-score | Meaning |
|---|---|
| `0` | Exactly at the mean |
| `1` | One standard deviation above the mean |
| `-1` | One standard deviation below the mean |
| `2` | Two standard deviations above the mean |
| `-2` | Two standard deviations below the mean |

### Using Python

```python
from scipy.stats import zscore

data = [4, 6, 8, 10, 12]

# Calculate z-scores
zscore(data)
```

## Empirical Rule

For an approximately normal distribution, the empirical rule describes how much data falls within certain standard deviations of the mean.

| Interval | Approximate proportion |
|---|---:|
| $$\mu \pm 1\sigma$$ | 68% |
| $$\mu \pm 2\sigma$$ | 95% |
| $$\mu \pm 3\sigma$$ | 99.7% |

This rule is only applicable to distributions that are approximately normal.

## Quick Reference

| Concept                       | Formula / Function                           |
| ----------------------------- | -------------------------------------------- |
| Population standard deviation | $$\sigma=\sqrt{\frac{\sum(x_i-\mu)^2}{N}}$$  |
| Sample standard deviation     | $$s=\sqrt{\frac{\sum(x_i-\bar{x})^2}{n-1}}$$ |
| Standard deviation            | $$\sigma=\sqrt{Var(X)}$$                     |
| Z-score                       | $$z=\frac{x-\mu}{\sigma}$$                   |
| NumPy population SD           | `np.std(data)`                               |
| NumPy sample SD               | `np.std(data, ddof=1)`                       |
| SciPy sample SD               | `stats.tstd(data)`                           |

## Important Notes

- Standard deviation measures the spread of data around the mean.
- Standard deviation is the square root of variance.
- Population standard deviation divides by `N`.
- Sample standard deviation divides by `n - 1`.
- NumPy uses `ddof=0` by default.
- Use `ddof=1` when calculating sample standard deviation with NumPy.
- Z-scores express observations in terms of standard deviations from the mean.
- The empirical rule applies to approximately normal distributions.