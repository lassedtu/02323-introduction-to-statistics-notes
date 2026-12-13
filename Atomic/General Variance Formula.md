**Variance** measures the expected squared distance of a random variable from its mean. The general variance formula is useful when the distribution is known through moments, or when calculating variance algebraically is easier than working directly with deviations.

## Main Concepts

Let $X$ be a random variable with finite second moment and mean:

$$
\mu=E(X)
$$

Variance is defined as:

$$
Var(X)=E\left[(X-\mu)^2\right]
$$

It measures spread around the mean. Variance is always non-negative and is measured in squared units.

## Mathematical Formulas

### General Variance Identity

Expand the squared deviation:

$$
\begin{aligned}
Var(X)
&=E\left[(X-\mu)^2\right]\\
&=E\left[X^2-2\mu X+\mu^2\right]\\
&=E(X^2)-2\mu E(X)+\mu^2\\
&=E(X^2)-\mu^2
\end{aligned}
$$

Since $\mu=E(X)$:

$$
\boxed{Var(X)=E(X^2)-[E(X)]^2}
$$

This is called the computational or shortcut formula. It calculates variance from the second moment $E(X^2)$ and the square of the first moment $E(X)$.

### Discrete Random Variables

For a discrete random variable with possible values $x$ and probability mass function $p(x)$:

$$
E(X)=\sum_x xp(x)
$$

$$
E(X^2)=\sum_x x^2p(x)
$$

Therefore:

$$
Var(X)=\sum_x x^2p(x)-\left(\sum_x xp(x)\right)^2
$$

Use the sums over all possible values of $X$. The probabilities must satisfy $\sum_xp(x)=1$.

### Continuous Random Variables

For a continuous random variable with PDF $f(x)$:

$$
E(X)=\int_{-\infty}^{\infty}xf(x)\,dx
$$

$$
E(X^2)=\int_{-\infty}^{\infty}x^2f(x)\,dx
$$

Thus:

$$
Var(X)=\int_{-\infty}^{\infty}x^2f(x)\,dx-\left(\int_{-\infty}^{\infty}xf(x)\,dx\right)^2
$$

### Standard Deviation

The standard deviation is the square root of variance:

$$
SD(X)=\sqrt{Var(X)}
$$

Variance has squared units, while standard deviation has the same units as $X$.

## Variance Rules

### Constants and Linear Transformations

For constants $a$ and $b$:

$$
Var(aX+b)=a^2Var(X)
$$

Important special cases are:

$$
Var(X+b)=Var(X)
$$

$$
Var(aX)=a^2Var(X)
$$

Adding a constant shifts all values equally and does not change spread. Multiplying by $a$ changes distances from the mean by $a$, so squared distances change by $a^2$.

### Sum and Difference of Random Variables

For random variables $X$ and $Y$:

$$
Var(X+Y)=Var(X)+Var(Y)+2Cov(X,Y)
$$

$$
Var(X-Y)=Var(X)+Var(Y)-2Cov(X,Y)
$$

The general linear-combination formula is:

$$
Var(aX+bY)=a^2Var(X)+b^2Var(Y)+2abCov(X,Y)
$$

where $Cov(X,Y)$ is the covariance between $X$ and $Y$.

If $X$ and $Y$ are independent, then $Cov(X,Y)=0$, so:

$$
Var(aX+bY)=a^2Var(X)+b^2Var(Y)
$$

Independence is sufficient for zero covariance, but zero covariance does not generally imply independence.

### Sum of Several Random Variables

For $X_1,\ldots,X_n$:

$$
Var\left(\sum_{i=1}^{n}X_i\right)
=\sum_{i=1}^{n}Var(X_i)+2\sum_{i<j}Cov(X_i,X_j)
$$

If the variables are pairwise uncorrelated, all covariance terms are zero:

$$
Var\left(\sum_{i=1}^{n}X_i\right)=\sum_{i=1}^{n}Var(X_i)
$$

In particular, if $X_1,\ldots,X_n$ are independent and identically distributed with variance $\sigma^2$:

$$
Var\left(\sum_{i=1}^{n}X_i\right)=n\sigma^2
$$

For the sample mean $\bar{X}=\frac{1}{n}\sum_{i=1}^{n}X_i$:

$$
Var(\bar{X})=\frac{\sigma^2}{n}
$$

and therefore:

$$
SD(\bar{X})=\frac{\sigma}{\sqrt{n}}
$$

The standard deviation of a statistic's sampling distribution is its standard error.

## Population and Sample Formulas

For a population of $N$ values:

$$
\sigma^2=\frac{1}{N}\sum_{i=1}^{N}(x_i-\mu)^2
$$

The equivalent computational form is:

$$
\sigma^2=\frac{1}{N}\sum_{i=1}^{N}x_i^2-\mu^2
$$

For a sample of $n$ observations, the unbiased sample variance estimator is:

$$
S^2=\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})^2
$$

The corresponding computational form is:

$$
S^2=\frac{1}{n-1}\left(\sum_{i=1}^{n}x_i^2-n\bar{x}^2\right)
$$

The sample formula uses $n-1$ because the sample mean is estimated from the same data. The population formula divides by $N$ when the complete population mean is known.

## Worked Example

Suppose a discrete random variable has the following distribution:

| $x$ | 0 | 1 | 2 |
|---|---:|---:|---:|
| $P(X=x)$ | 0.2 | 0.5 | 0.3 |

First calculate the mean:

$$
E(X)=0(0.2)+1(0.5)+2(0.3)=1.1
$$

Then calculate the second moment:

$$
E(X^2)=0^2(0.2)+1^2(0.5)+2^2(0.3)=1.7
$$

Therefore:

$$
Var(X)=E(X^2)-[E(X)]^2
=1.7-(1.1)^2=0.49
$$

The standard deviation is:

$$
SD(X)=\sqrt{0.49}=0.7
$$

The variance is not $E(X^2)$ alone. The squared mean must be subtracted.

## Interpretation

A variance of zero means that $X$ is constant with probability one. A larger variance indicates greater spread, but variance is sensitive to outliers because deviations are squared.

The general formula is especially useful when:

- A PMF or PDF makes $E(X)$ and $E(X^2)$ easy to calculate.
- A distribution's moments are already known.
- Variance of a transformed or summed variable is required.
- The covariance between variables must be included.

Variance alone does not describe the direction of deviations because positive and negative deviations are squared. It also does not establish a particular distributional shape.

## Python Reference

```python
import numpy as np
import scipy.stats as stats

values = np.array([0, 1, 2])
probabilities = np.array([0.2, 0.5, 0.3])

mean = np.sum(values * probabilities)
second_moment = np.sum(values**2 * probabilities)
variance = second_moment - mean**2

print(mean)
print(variance)
```

For an observed dataset, NumPy uses `ddof=0` for the population-style variance and `ddof=1` for the unbiased sample variance:

```python
data = np.array([2, 4, 6, 8, 10])

population_variance = np.var(data, ddof=0)
sample_variance = np.var(data, ddof=1)

# Equivalent sample calculation using the shortcut identity
sample_mean = np.mean(data)
sample_variance_shortcut = (
    np.sum(data**2) - len(data) * sample_mean**2
) / (len(data) - 1)
```

For a SciPy distribution object, `.var()` returns the theoretical variance:

```python
dist = stats.poisson(mu=4)

mean = dist.mean()
second_moment = dist.expect(lambda x: x**2)
variance = dist.var()

print(second_moment - mean**2)
print(variance)
```

For a sample mean of independent observations, the theoretical variance is the population variance divided by the sample size:

```python
sample_size = 25
population_variance = 16
variance_of_mean = population_variance / sample_size
standard_error = np.sqrt(variance_of_mean)
```

## Exam Notes

- Definition: $Var(X)=E[(X-E(X))^2]$.
- General identity: $Var(X)=E(X^2)-[E(X)]^2$.
- For a discrete variable, calculate moments with sums; for a continuous variable, use integrals.
- $Var(aX+b)=a^2Var(X)$.
- $Var(X+Y)=Var(X)+Var(Y)+2Cov(X,Y)$.
- If variables are independent, covariance terms are zero.
- For iid variables, $Var(\bar{X})=\sigma^2/n$.
- Population variance divides by $N$; unbiased sample variance divides by $n-1$.
- Variance has squared units; standard deviation is its square root and has original units.
- In NumPy, `ddof=0` is the default and `ddof=1` gives the usual sample variance.
- Do not confuse $E(X^2)$ with $Var(X)$: subtract $[E(X)]^2$.
