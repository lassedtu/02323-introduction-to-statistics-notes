A statistic calculated from a random sample is itself a random variable. Its distribution is called a sampling distribution, and the Central Limit Theorem explains why the sampling distribution of a mean is approximately normal.

## Main Concepts

### Sampling Distributions

The **sampling distribution** of a statistic is the distribution of its values across all possible random samples of the same size from the same population.

Three different distributions must be distinguished:

| Distribution | Describes | Standard deviation |
|---|---|---|
| Population distribution | Individual values in the population | $\sigma$ |
| Sample distribution | Observed values in one sample | $s$ |
| Sampling distribution of $\bar{X}$ | Sample means across repeated samples | $\sigma/\sqrt{n}$ |

The sampling distribution is not observed directly, because usually only one sample is available. It is derived from theory or approximated by simulation.

### Distribution of the Sample Mean

Let $X_1,\ldots,X_n$ be independent observations from a population with mean $\mu$ and variance $\sigma^2$. The sample mean is:

$$
\bar{X}=\frac{1}{n}\sum_{i=1}^{n}X_i
$$

For **any** population distribution:

$$
E(\bar{X})=\mu
$$

$$
Var(\bar{X})=\frac{\sigma^2}{n}
$$

The sample mean is centred on the population mean, and its variability decreases as the sample size increases.

If the population is **normal**, the sample mean is exactly normal for every sample size:

$$
\bar{X}\sim N\left(\mu,\frac{\sigma^2}{n}\right)
$$

### Standard Error of the Mean

The standard deviation of the sample mean is called the standard error of the mean:

$$
\sigma_{\bar{X}}=\frac{\sigma}{\sqrt{n}}
$$

When $\sigma$ is unknown, it is estimated by:

$$
SE(\bar{x})=\frac{s}{\sqrt{n}}
$$

## Central Limit Theorem

Let $X_1,\ldots,X_n$ be independent and identically distributed random variables with mean $\mu$ and finite variance $\sigma^2$. Then, as `n` increases, the distribution of the standardised sample mean approaches the standard normal distribution:

$$
Z=\frac{\bar{X}-\mu}{\sigma/\sqrt{n}}\rightarrow N(0,1^2) \qquad \text{as } n\rightarrow\infty
$$

For a sufficiently large sample size:

$$
\bar{X}\approx N\left(\mu,\frac{\sigma^2}{n}\right)
$$

This holds **regardless of the shape of the population distribution**. The population can be skewed, discrete or bimodal.

### Sums

The theorem applies equally to sums:

$$
\sum_{i=1}^{n}X_i\approx N(n\mu,\ n\sigma^2)
$$

The standard deviation of a sum is $\sigma\sqrt{n}$, while the standard deviation of a mean is $\sigma/\sqrt{n}$.

### What the Theorem Does Not Say

- It does not say that the data become normal when the sample is large. Only the distribution of the **mean** becomes normal.
- It does not apply to statistics such as the variance, the median or the maximum.
- It requires independent observations with finite variance.

## Effect of Sample Size

| Sample size | Standard error | Sampling distribution |
|---|---|---|
| Small | Large | Wide; resembles the population if it is not normal |
| Large | Small | Narrow and approximately normal |

Increasing the sample size has two effects:

1. The sampling distribution becomes narrower, because the standard error is $\sigma/\sqrt{n}$.
2. The sampling distribution becomes more normal.

The standard error decreases with the square root of `n`:

| Sample size | Standard error |
|---:|---|
| $n$ | $\sigma/\sqrt{n}$ |
| $4n$ | Half as large |
| $100n$ | One tenth as large |

## When Normal Approximations Are Appropriate

| Population | Required sample size |
|---|---|
| Normal | Any `n`; the result is exact |
| Symmetric, without heavy tails | Small samples are sufficient |
| Moderately skewed | $n\geq 30$ as a rule of thumb |
| Strongly skewed or with extreme outliers | Considerably more than 30 |

### Proportions

A sample proportion is a mean of 0/1 observations, so the Central Limit Theorem applies:

$$
\hat{p}\approx N\left(p,\frac{p(1-p)}{n}\right)
$$

Rule of thumb used in the course:

$$
np>15 \qquad \text{and} \qquad n(1-p)>15
$$

### Normal Approximation to the Binomial Distribution

A binomial variable is a sum of `n` independent Bernoulli variables:

$$
X\sim B(n,p) \quad\Longrightarrow\quad X\approx N\left(np,\ np(1-p)\right)
$$

A **continuity correction** improves the approximation, because a discrete distribution is approximated by a continuous one:

$$
P(X\leq k)\approx\Phi\left(\frac{k+0.5-np}{\sqrt{np(1-p)}}\right)
$$

### Normal Approximation to the Poisson Distribution

For large $\lambda$:

$$
X\sim Poisson(\lambda) \quad\Longrightarrow\quad X\approx N(\lambda,\ \lambda)
$$

### When the Approximation Is Not Appropriate

For small samples from non-normal populations, use:

- A transformation, such as the logarithm for right-skewed data.
- Bootstrap methods.
- Exact methods, such as the binomial test.

## Consequences for Statistical Inference

The Central Limit Theorem justifies the use of normal-based and t-based methods for means even when the data are not normal:

- Confidence intervals for means.
- One-sample and two-sample t-tests.
- Confidence intervals and tests for proportions.

Since $\sigma$ is usually unknown, it is replaced by `s`, and the t-distribution is used:

$$
T=\frac{\bar{X}-\mu}{S/\sqrt{n}}\sim t(n-1)
$$

This is exact for normal populations and approximately valid for large samples from other populations.

## Worked Examples

### Probability for a Sample Mean

The weights of components have mean 50 g and standard deviation 8 g. A random sample of 64 components is selected.

**Sampling distribution:**

$$
\bar{X}\approx N\left(50,\frac{8^2}{64}\right), \qquad \sigma_{\bar{X}}=\frac{8}{\sqrt{64}}=1
$$

**Probability that the sample mean exceeds 52:**

$$
P(\bar{X}>52)=P\left(Z>\frac{52-50}{1}\right)=P(Z>2)=0.0228
$$

**Probability that the sample mean is within 1.5 g of the population mean:**

$$
P(48.5<\bar{X}<51.5)=P(-1.5<Z<1.5)=0.866
$$

For comparison, the probability that a **single** component weighs more than 52 g, assuming a normal population, is:

$$
P(X>52)=P\left(Z>\frac{52-50}{8}\right)=P(Z>0.25)=0.401
$$

A sample mean varies much less than an individual observation.

### Normal Approximation to the Binomial Distribution

Let $X\sim B(100,0.4)$. Then $np=40$ and $np(1-p)=24$.

$$
P(X\leq 45)\approx\Phi\left(\frac{45.5-40}{\sqrt{24}}\right)=\Phi(1.123)=0.869
$$

The exact binomial probability is also 0.869. Without the continuity correction, the approximation gives 0.846.

## Python Reference

Probability for a sample mean:

```python
import numpy as np
import scipy.stats as stats

mu, sigma, n = 50, 8, 64
se = sigma / np.sqrt(n)

# P(sample mean > 52)
stats.norm.sf(52, loc=mu, scale=se)

# P(48.5 < sample mean < 51.5)
stats.norm.cdf(51.5, loc=mu, scale=se) - stats.norm.cdf(48.5, loc=mu, scale=se)
```

Simulating the Central Limit Theorem with a skewed population:

```python
import matplotlib.pyplot as plt

rng = np.random.default_rng(42)
k = 10_000

for n in [1, 5, 30]:
    # k samples of size n from an exponential distribution
    samples = rng.exponential(scale=2, size=(k, n))
    sample_means = samples.mean(axis=1)

    plt.hist(sample_means, bins=50, density=True, alpha=0.5, label=f"n = {n}")

plt.legend()
plt.xlabel("Sample mean")
plt.show()
```

The histogram is strongly skewed for `n = 1` and approximately normal for `n = 30`.

Checking the theoretical standard error:

```python
samples = rng.exponential(scale=2, size=(k, 30))
sample_means = samples.mean(axis=1)

np.mean(sample_means)          # Close to 2
np.std(sample_means, ddof=1)   # Close to 2 / sqrt(30) = 0.365
```

Normal approximation to the binomial distribution:

```python
n, p = 100, 0.4

# Exact
stats.binom.cdf(45, n, p)

# Normal approximation with continuity correction
stats.norm.cdf(45.5, loc=n * p, scale=np.sqrt(n * p * (1 - p)))
```

## Exam Notes

- A sampling distribution describes how a statistic varies between samples.
- $E(\bar{X})=\mu$ and $Var(\bar{X})=\sigma^2/n$ for any population.
- The standard error of the mean is $\sigma/\sqrt{n}$.
- If the population is normal, $\bar{X}$ is exactly normal for any `n`.
- Central Limit Theorem: for large `n`, $\bar{X}$ is approximately normal regardless of the population distribution.
- The theorem concerns the mean, not the individual observations.
- A larger sample makes the sampling distribution narrower and more normal.
- Rule of thumb: $n\geq 30$ for moderately skewed populations.
- For a sum: mean $n\mu$ and standard deviation $\sigma\sqrt{n}$.
- For a probability about a sample mean, standardise with $\sigma/\sqrt{n}$, not with $\sigma$.
- Proportions: normal approximation when $np>15$ and $n(1-p)>15$.
- Binomial approximation: $N(np,\ np(1-p))$.
