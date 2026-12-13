## Definition

The log-normal distribution describes a positive random variable whose **natural logarithm is normally distributed**.

It is used for positive, right-skewed data where values are the result of many multiplicative effects.

Examples:
- Incomes and house prices.
- Concentrations of a substance.
- Particle sizes.
- Time required to complete a task.

$$
X \sim LN(\alpha, \beta^2)
$$

Parameters:
- $\alpha$: Mean of $\ln(X)$.
- $\beta^2$: Variance of $\ln(X)$.
- $\beta$: Standard deviation of $\ln(X)$.

The possible values are:

$$
X \in (0, \infty)
$$

**Important:** $\alpha$ and $\beta$ are not the mean and standard deviation of `X`. They describe the logarithm of `X`.

## Relationship to the Normal Distribution

If `X` is log-normally distributed, then its logarithm is normally distributed:

$$
X \sim LN(\alpha,\beta^2) \quad\Longleftrightarrow\quad \ln(X) \sim N(\alpha,\beta^2)
$$

Conversely, if `Y` is normally distributed, then $e^Y$ is log-normally distributed:

$$
Y \sim N(\alpha,\beta^2) \quad\Longrightarrow\quad X=e^{Y} \sim LN(\alpha,\beta^2)
$$

### Logarithmic Transformation

Probabilities for a log-normal variable are calculated by taking the logarithm and using the normal distribution:

$$
P(X \leq x)=P(\ln X \leq \ln x)=\Phi\left(\frac{\ln(x)-\alpha}{\beta}\right)
$$

Quantiles are found by calculating the normal quantile and transforming back:

$$
x_p=e^{\alpha+z_p\beta}
$$

In data analysis, right-skewed positive data are often log-transformed. If the transformed data appear normal in a QQ-plot, normal-based methods can be applied to $\ln(x)$.

## Probability Density Function (PDF)

$$
f(x)=\frac{1}{x\beta\sqrt{2\pi}}e^{-\frac{(\ln(x)-\alpha)^2}{2\beta^2}}, \qquad x>0
$$

Properties:
- Only defined for positive values.
- Right-skewed with a long upper tail.
- The skewness increases with $\beta$.

## Expected Value and Variance

The expected value is:

$$
E(X)=e^{\alpha+\beta^2/2}
$$

The variance is:

$$
Var(X)=e^{2\alpha+\beta^2}\left(e^{\beta^2}-1\right)
$$

The median is:

$$
x_{0.5}=e^{\alpha}
$$

Because the distribution is right-skewed, the mean is greater than the median:

$$
e^{\alpha+\beta^2/2}>e^{\alpha}
$$

**Important:** $E(X)\neq e^{\alpha}$. Transforming the mean of $\ln(X)$ back gives the median of `X`, not the mean.

## Using SciPy

Use `stats.lognorm(s, scale)` to create a log-normal distribution.

**Important:** SciPy's parameters are:
- `s`: Standard deviation of $\ln(X)$, which is $\beta$.
- `scale`: $e^{\alpha}$, the median of `X`.

```python
import numpy as np
import scipy.stats as stats

alpha = 1
beta = 0.5

# Create the distribution
dist = stats.lognorm(s=beta, scale=np.exp(alpha))
```

Writing `stats.lognorm(alpha, beta)` is wrong. The parameter $\alpha$ must be entered as `scale=np.exp(alpha)`.

### Probability Calculations

```python
# Density at x = 4
dist.pdf(4)

# Probability that X is at most 4
dist.cdf(4)

# Probability that X is greater than 4
dist.sf(4)

# Probability that X is between 2 and 4
dist.cdf(4) - dist.cdf(2)

# 95th percentile
dist.ppf(0.95)
```

The same probability can be calculated with the normal distribution on the logarithmic scale:

```python
# Equivalent to dist.cdf(4)
stats.norm.cdf(np.log(4), loc=alpha, scale=beta)
```

### Random Sampling

```python
# Generate 1000 random observations
samples = dist.rvs(size=1000)

# Equivalent: exponentiate normal observations
samples = np.exp(stats.norm.rvs(loc=alpha, scale=beta, size=1000))
```

### Expected Value and Variance

```python
# Expected value
dist.mean()

# Variance
dist.var()

# Standard deviation
dist.std()

# Median
dist.median()
```

## Practical Example

The time in hours required to repair a machine follows a log-normal distribution with $\alpha=1$ and $\beta=0.5$.

$$
X \sim LN(1, 0.5^2)
$$

**Probability that a repair takes at most 4 hours:**

$$
P(X \leq 4)=\Phi\left(\frac{\ln(4)-1}{0.5}\right)=\Phi(0.773)=0.780
$$

```python
stats.lognorm.cdf(4, s=0.5, scale=np.exp(1))
```

**Expected repair time:**

$$
E(X)=e^{1+0.5^2/2}=e^{1.125}=3.08
$$

**Variance and standard deviation:**

$$
Var(X)=e^{2+0.25}\left(e^{0.25}-1\right)=2.69, \qquad \sigma=1.64
$$

**Median repair time:**

$$
x_{0.5}=e^{1}=2.72
$$

**95th percentile:**

$$
x_{0.95}=e^{1+1.645\cdot 0.5}=6.19
$$

```python
stats.lognorm.ppf(0.95, s=0.5, scale=np.exp(1))
```

## Difference Between Normal and Log-Normal

| Concept | Normal | Log-normal |
|---|---|---|
| Possible values | All real numbers | Positive values only |
| Shape | Symmetric | Right-skewed |
| Effects combine | Additively | Multiplicatively |
| Mean and median | Equal | Mean greater than median |
| Parameters describe | `X` | $\ln(X)$ |
| SciPy | `stats.norm(loc, scale)` | `stats.lognorm(s, scale=np.exp(alpha))` |

## Quick Reference

| Concept | Formula |
|---|---|
| Relationship | $$\ln(X)\sim N(\alpha,\beta^2)$$ |
| CDF | $$P(X\leq x)=\Phi\left(\frac{\ln(x)-\alpha}{\beta}\right)$$ |
| Expected value | $$E(X)=e^{\alpha+\beta^2/2}$$ |
| Variance | $$Var(X)=e^{2\alpha+\beta^2}(e^{\beta^2}-1)$$ |
| Median | $$e^{\alpha}$$ |
| Quantile | $$x_p=e^{\alpha+z_p\beta}$$ |
| SciPy | `stats.lognorm(s=beta, scale=np.exp(alpha))` |
| CDF in SciPy | `stats.lognorm.cdf(x, s=beta, scale=np.exp(alpha))` |
| Survival function | `stats.lognorm.sf(x, s=beta, scale=np.exp(alpha))` |

## Important Notes

- A variable is log-normal when its natural logarithm is normal.
- The distribution is only defined for positive values and is right-skewed.
- $\alpha$ and $\beta$ are the mean and standard deviation of $\ln(X)$, not of `X`.
- SciPy uses `s=beta` and `scale=np.exp(alpha)`.
- The median is $e^{\alpha}$, while the mean is $e^{\alpha+\beta^2/2}$.
- Always use the natural logarithm, `np.log()`, not `np.log10()`.
- Probabilities can always be calculated by taking $\ln(x)$ and using the normal distribution.
- A log transformation is often used to make right-skewed data approximately normal.
