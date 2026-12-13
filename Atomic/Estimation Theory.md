Estimation is the process of using sample data to learn about unknown population parameters. An estimate is always subject to sampling variation, and estimation theory describes how accurate and precise an estimate can be expected to be.

## Main Concepts

### Population Parameters and Sample Statistics

A **parameter** is a fixed but unknown number describing a population or a probability distribution.

A **statistic** is a number calculated from sample data. It varies from sample to sample.

| Quantity | Population parameter | Sample statistic |
|---|---|---|
| Mean | $\mu$ | $\bar{x}$ |
| Variance | $\sigma^2$ | $s^2$ |
| Standard deviation | $\sigma$ | $s$ |
| Proportion | $p$ | $\hat{p}$ |
| Correlation | $\rho$ | $r$ |
| Regression coefficient | $\beta_i$ | $\hat{\beta}_i$ |

A hat, as in $\hat{\mu}$ or $\hat{p}$, denotes an estimate of the corresponding parameter.

### Point Estimates

A **point estimate** is a single value used as the best guess of an unknown parameter.

$$
\hat{\mu}=\bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i
$$

$$
\hat{\sigma}^2=s^2=\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})^2
$$

$$
\hat{p}=\frac{x}{n}
$$

A point estimate alone does not describe its uncertainty. It should be accompanied by a standard error or a confidence interval.

### Estimators and Estimates

An **estimator** is a rule or formula for calculating an estimate. It is a random variable, because it depends on the random sample.

An **estimate** is the specific number obtained by applying the estimator to the observed data.

| Concept | Notation | Nature |
|---|---|---|
| Estimator | $\bar{X}=\frac{1}{n}\sum X_i$ | Random variable with a distribution |
| Estimate | $\bar{x}=50.3$ | Fixed observed number |

Capital letters denote random variables, and lowercase letters denote observed values.

### Random Samples

Most estimation methods assume a **random sample**: the observations $X_1,\ldots,X_n$ are independent and identically distributed (i.i.d.), each with the same distribution as the population.

## Properties of Estimators

### Bias and Unbiased Estimators

The **bias** of an estimator is the difference between its expected value and the true parameter:

$$
Bias(\hat{\theta})=E(\hat{\theta})-\theta
$$

An estimator is **unbiased** if its expected value equals the parameter:

$$
E(\hat{\theta})=\theta
$$

An unbiased estimator is correct on average across repeated samples. It can still be far from the true value in a single sample.

| Estimator | Expected value | Unbiased |
|---|---|:---:|
| $\bar{X}$ | $\mu$ | Yes |
| $\hat{p}=X/n$ | $p$ | Yes |
| $S^2$ with divisor $n-1$ | $\sigma^2$ | Yes |
| Variance with divisor $n$ | $\frac{n-1}{n}\sigma^2$ | No |
| $S$ | Slightly below $\sigma$ | No |

Dividing by $n-1$ compensates for using $\bar{x}$ instead of the unknown $\mu$. The deviations from $\bar{x}$ are on average smaller than the deviations from $\mu$.

### Consistency

An estimator is **consistent** if it converges to the true parameter as the sample size increases.

An unbiased estimator is consistent if its variance approaches zero:

$$
Var(\hat{\theta})\rightarrow 0 \qquad \text{as } n\rightarrow\infty
$$

The sample mean is consistent because:

$$
Var(\bar{X})=\frac{\sigma^2}{n}\rightarrow 0
$$

### Efficiency

Among unbiased estimators, the one with the smallest variance is the most **efficient**. For normally distributed data, the sample mean is more efficient than the sample median as an estimator of $\mu$.

### Mean Squared Error

The mean squared error combines bias and variance:

$$
MSE(\hat{\theta})=E\left[(\hat{\theta}-\theta)^2\right]=Var(\hat{\theta})+Bias(\hat{\theta})^2
$$

### Accuracy and Precision

| Property | Meaning | Related concept |
|---|---|---|
| Accuracy | Estimates are centred on the true value | Low bias |
| Precision | Estimates vary little between samples | Low variance |

## Sampling Distributions

The **sampling distribution** of an estimator is its probability distribution across all possible samples of size `n`.

For a random sample from a population with mean $\mu$ and variance $\sigma^2$:

$$
E(\bar{X})=\mu, \qquad Var(\bar{X})=\frac{\sigma^2}{n}
$$

If the population is normal:

$$
\bar{X}\sim N\left(\mu,\frac{\sigma^2}{n}\right)
$$

If the population is not normal, this holds approximately for large `n` by the Central Limit Theorem.

For a sample proportion with large `n`:

$$
\hat{p}\approx N\left(p,\frac{p(1-p)}{n}\right)
$$

See [[Sampling Distributions and the Central Limit Theorem]].

## Standard Error

The **standard error** is the standard deviation of the sampling distribution of an estimator. It measures the precision of the estimate.

### Standard Error of the Mean

$$
\sigma_{\bar{X}}=\frac{\sigma}{\sqrt{n}}
$$

Since $\sigma$ is usually unknown, it is estimated by:

$$
SE(\bar{x})=\frac{s}{\sqrt{n}}
$$

### Standard Error of a Proportion

$$
SE(\hat{p})=\sqrt{\frac{\hat{p}(1-\hat{p})}{n}}
$$

### Standard Error of a Difference

For two independent samples:

$$
SE(\bar{x}_1-\bar{x}_2)=\sqrt{\frac{s_1^2}{n_1}+\frac{s_2^2}{n_2}}
$$

$$
SE(\hat{p}_1-\hat{p}_2)=\sqrt{\frac{\hat{p}_1(1-\hat{p}_1)}{n_1}+\frac{\hat{p}_2(1-\hat{p}_2)}{n_2}}
$$

### Standard Deviation vs Standard Error

| | Standard deviation | Standard error |
|---|---|---|
| Describes | Variation between individual observations | Variation of an estimate between samples |
| Symbol | $s$ | $s/\sqrt{n}$ |
| As `n` increases | Stabilises around $\sigma$ | Decreases towards `0` |
| Used for | Describing data | Confidence intervals and tests |

To halve the standard error, the sample size must be four times larger.

## Worked Example

A sample of 25 components has mean weight 50 g and sample standard deviation 8 g.

**Point estimates:**

$$
\hat{\mu}=\bar{x}=50, \qquad \hat{\sigma}=s=8
$$

**Standard error of the mean:**

$$
SE(\bar{x})=\frac{8}{\sqrt{25}}=1.6
$$

The standard deviation of 8 g describes how much individual components vary. The standard error of 1.6 g describes how much the sample mean would vary between samples of 25 components.

**Sample size required to reduce the standard error to 0.8:**

$$
\frac{8}{\sqrt{n}}=0.8 \quad\Longrightarrow\quad n=100
$$

In a sample of 400 customers, 120 are satisfied.

$$
\hat{p}=\frac{120}{400}=0.30, \qquad SE(\hat{p})=\sqrt{\frac{0.30\cdot 0.70}{400}}=0.0229
$$

## Python Reference

```python
import numpy as np
import scipy.stats as stats

data = np.array([48, 52, 55, 47, 51, 49, 53, 50])
n = len(data)

# Point estimates
mean = np.mean(data)
variance = np.var(data, ddof=1)
std = np.std(data, ddof=1)

# Standard error of the mean
se = std / np.sqrt(n)

# Equivalent with SciPy
se = stats.sem(data)
```

`stats.sem()` uses `ddof=1` by default. `np.std()` uses `ddof=0` by default, so `ddof=1` must be specified.

```python
# Standard error of a proportion
x = 120
n = 400

p_hat = x / n
se_p = np.sqrt(p_hat * (1 - p_hat) / n)
```

A simulation illustrates that the divisor `n - 1` gives an unbiased variance estimator.

```python
rng = np.random.default_rng(42)

# 100 000 samples of size 5 from a population with variance 4
samples = rng.normal(loc=10, scale=2, size=(100_000, 5))

np.mean(np.var(samples, axis=1, ddof=1))  # Close to 4
np.mean(np.var(samples, axis=1, ddof=0))  # Close to 3.2
```

## Exam Notes

- A parameter describes the population; a statistic is calculated from a sample.
- An estimator is a random variable; an estimate is an observed number.
- An estimator is unbiased if $E(\hat{\theta})=\theta$.
- $\bar{X}$, $\hat{p}$ and $S^2$ are unbiased estimators of $\mu$, $p$ and $\sigma^2$.
- The sample variance divides by $n-1$ to be unbiased.
- An estimator is consistent if it converges to the parameter as `n` increases.
- The standard error is the standard deviation of an estimator.
- $SE(\bar{x})=s/\sqrt{n}$ and $SE(\hat{p})=\sqrt{\hat{p}(1-\hat{p})/n}$.
- The standard deviation describes observations; the standard error describes an estimate.
- The standard error decreases with $\sqrt{n}$: four times as many observations halve it.
- Use `ddof=1` in NumPy for sample variance and standard deviation.
