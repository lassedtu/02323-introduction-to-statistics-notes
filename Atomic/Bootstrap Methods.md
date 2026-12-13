The bootstrap is a simulation method for estimating the uncertainty of a statistic. It replaces theoretical sampling distributions with simulated ones, and is useful when the assumptions of standard methods are doubtful or when no formula exists.

## Main Concepts

### The Idea

The sampling distribution of a statistic describes how the statistic varies between samples from the population. Normally, only one sample is available.

The bootstrap imitates the process of drawing new samples by simulating from an estimate of the population. Each simulated sample gives one value of the statistic, and the collection of these values approximates the sampling distribution.

| Real world | Bootstrap world |
|---|---|
| Population | The observed sample, or a fitted distribution |
| Sample from the population | Bootstrap sample |
| Statistic $\hat{\theta}$ | Bootstrap estimate $\hat{\theta}^*$ |
| Sampling distribution | Distribution of the bootstrap estimates |

### Sampling with Replacement

In the non-parametric bootstrap, new samples are created by drawing `n` observations from the original sample **with replacement**.

- Each draw selects one of the original observations with probability $1/n$.
- The same observation can be selected several times.
- Some observations are not selected at all.

Sampling with replacement is essential. Sampling `n` observations without replacement would reproduce the original sample every time.

### Bootstrap Samples

A **bootstrap sample** is a sample of size `n` drawn with replacement from the original data. It must have the **same size** as the original sample, so that the statistic has the correct variability.

### Bootstrap Estimates

A **bootstrap estimate** $\hat{\theta}^*$ is the statistic calculated from one bootstrap sample. Repeating the procedure `k` times gives:

$$
\hat{\theta}^*_1,\ \hat{\theta}^*_2,\ \ldots,\ \hat{\theta}^*_k
$$

The number of repetitions `k` should be large, typically 10 000 or more.

## Non-Parametric and Parametric Bootstrap

| | Non-parametric bootstrap | Parametric bootstrap |
|---|---|---|
| Assumption | No distribution assumed | A specific distribution is assumed |
| Simulates from | The observed data, with replacement | The assumed distribution with estimated parameters |
| Python | `rng.choice(data, size=n, replace=True)` | `rng.normal(mean, sd, size=n)` or similar |
| Use when | The distribution is unknown | The distribution type is known or reasonable |

### Non-Parametric Bootstrap Procedure

1. Draw a sample of size `n` with replacement from the data.
2. Calculate the statistic for this bootstrap sample.
3. Repeat steps 1 and 2 `k` times.
4. Use the `k` bootstrap estimates to calculate a standard error or a confidence interval.

### Parametric Bootstrap Procedure

1. Assume a distribution and estimate its parameters from the data.
2. Simulate a sample of size `n` from the fitted distribution.
3. Calculate the statistic for this simulated sample.
4. Repeat steps 2 and 3 `k` times.
5. Use the `k` simulated estimates to calculate a standard error or a confidence interval.

## Mathematical Formulas

### Bootstrap Standard Error

The standard error is estimated by the standard deviation of the bootstrap estimates:

$$
SE_{boot}=\sqrt{\frac{1}{k-1}\sum_{j=1}^{k}\left(\hat{\theta}^*_j-\bar{\theta}^*\right)^2}
$$

### Bootstrap Confidence Intervals

The **percentile interval** uses the quantiles of the bootstrap estimates. A $100(1-\alpha)\%$ confidence interval is:

$$
\left[q^*_{\alpha/2},\ q^*_{1-\alpha/2}\right]
$$

For a 95% confidence interval, use the 2.5% and 97.5% quantiles of the bootstrap estimates.

The interval is not necessarily symmetric around the estimate, which is appropriate for skewed sampling distributions.

## One-Sample and Two-Sample Bootstrap

### One Sample

Resample the `n` observations with replacement and calculate the statistic, such as the mean, the median, the standard deviation or a quantile.

### Two Independent Samples

Resample **each sample separately**, with its own sample size, and calculate the difference between the statistics:

$$
\hat{\theta}^*=\hat{\theta}^*_1-\hat{\theta}^*_2
$$

If the confidence interval for the difference does not contain `0`, there is a statistically significant difference.

### Paired Samples

Calculate the differences for each pair first, and then apply the one-sample bootstrap to the differences. The pairs must be kept together.

## Applications and Limitations

### Applications

- Confidence intervals for statistics without simple formulas, such as the median, quantiles, the coefficient of variation or a ratio.
- Confidence intervals for means when the data are skewed and the sample is small.
- Comparing two groups using medians or other statistics.
- Checking results from normal-based methods.

### Limitations

- The original sample must be representative of the population. The bootstrap cannot correct a biased sample.
- It works poorly for very small samples, because the sample then contains too little information about the population.
- It is unreliable for extreme statistics such as the minimum or the maximum.
- The observations must be independent. Dependent data require special methods.
- The result contains simulation variation and changes slightly between runs unless a seed is set.
- The parametric bootstrap depends on the assumed distribution being correct.

The bootstrap does not create new information. Increasing `k` reduces the simulation error, but the uncertainty caused by the limited sample size remains.

## Worked Example

The following 10 observations are waiting times in minutes:

$$
2.1,\ 3.4,\ 1.2,\ 8.9,\ 4.5,\ 2.8,\ 15.3,\ 3.9,\ 5.6,\ 2.2
$$

The data are right-skewed, and the aim is a 95% confidence interval for the **median**.

One bootstrap sample could be:

$$
3.4,\ 2.2,\ 2.2,\ 15.3,\ 4.5,\ 1.2,\ 3.9,\ 3.4,\ 2.8,\ 8.9
$$

Some observations appear twice, and others are missing. The median of this bootstrap sample is one bootstrap estimate.

Repeating this 10 000 times gives 10 000 bootstrap medians. The 2.5% and 97.5% quantiles of these medians form the confidence interval.

```python
import numpy as np

data = np.array([2.1, 3.4, 1.2, 8.9, 4.5, 2.8, 15.3, 3.9, 5.6, 2.2])

rng = np.random.default_rng(42)
k = 10_000
n = len(data)

# k bootstrap samples, one per row
bootstrap_samples = rng.choice(data, size=(k, n), replace=True)

# One bootstrap estimate per sample
bootstrap_medians = np.median(bootstrap_samples, axis=1)

# Bootstrap standard error
np.std(bootstrap_medians, ddof=1)

# 95% percentile confidence interval
np.quantile(bootstrap_medians, [0.025, 0.975])
```

## Python Reference

### Non-Parametric Bootstrap with a Loop

```python
rng = np.random.default_rng(42)
k = 10_000

bootstrap_means = np.empty(k)

for i in range(k):
    sample = rng.choice(data, size=len(data), replace=True)
    bootstrap_means[i] = np.mean(sample)

np.quantile(bootstrap_means, [0.025, 0.975])
```

### Parametric Bootstrap

Assuming an exponential distribution with the mean estimated from the data:

```python
rng = np.random.default_rng(42)
k = 10_000
n = len(data)

# Simulate from the fitted distribution
simulated = rng.exponential(scale=np.mean(data), size=(k, n))

simulated_medians = np.median(simulated, axis=1)

np.quantile(simulated_medians, [0.025, 0.975])
```

Assuming a normal distribution:

```python
simulated = rng.normal(
    loc=np.mean(data),
    scale=np.std(data, ddof=1),
    size=(k, n)
)
```

### Two Independent Samples

```python
x1 = np.array([52, 48, 55, 60, 47, 51, 58, 49])
x2 = np.array([45, 50, 42, 48, 44, 47, 43, 46])

rng = np.random.default_rng(42)
k = 10_000

# Resample each group separately
boot1 = rng.choice(x1, size=(k, len(x1)), replace=True)
boot2 = rng.choice(x2, size=(k, len(x2)), replace=True)

differences = boot1.mean(axis=1) - boot2.mean(axis=1)

np.quantile(differences, [0.025, 0.975])
```

### Paired Samples

```python
d = before - after

boot = rng.choice(d, size=(k, len(d)), replace=True)

np.quantile(boot.mean(axis=1), [0.025, 0.975])
```

### SciPy

```python
import scipy.stats as stats

result = stats.bootstrap(
    (data,),
    np.median,
    n_resamples=10_000,
    confidence_level=0.95,
    method="percentile",
    random_state=42
)

result.confidence_interval
result.standard_error
```

### Recognising the Method from Code

| Code | Method |
|---|---|
| `rng.choice(data, size=n, replace=True)` | Non-parametric bootstrap |
| `rng.normal(np.mean(data), np.std(data, ddof=1), size=n)` | Parametric bootstrap, normal |
| `rng.exponential(np.mean(data), size=n)` | Parametric bootstrap, exponential |
| `np.quantile(estimates, [0.025, 0.975])` | 95% percentile confidence interval |
| `np.quantile(estimates, [0.005, 0.995])` | 99% percentile confidence interval |
| `np.std(estimates, ddof=1)` | Bootstrap standard error |

## Exam Notes

- The bootstrap estimates the sampling distribution of a statistic by simulation.
- Non-parametric bootstrap: resample the data with replacement.
- Parametric bootstrap: simulate from an assumed distribution with estimated parameters.
- A bootstrap sample has the same size as the original sample.
- Sampling must be with replacement: `replace=True`.
- A 95% percentile interval consists of the 2.5% and 97.5% quantiles of the bootstrap estimates.
- The bootstrap standard error is the standard deviation of the bootstrap estimates.
- For two independent samples, resample each group separately and calculate the difference.
- For paired samples, resample the differences.
- The bootstrap requires no normality assumption and works for statistics such as the median.
- More repetitions reduce simulation error but do not compensate for a small or biased sample.
- If the confidence interval for a difference does not contain `0`, the difference is significant.
