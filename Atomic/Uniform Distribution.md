## Definition

The continuous uniform distribution models a random variable that is equally likely to take any value within an interval.

Every interval of the same length inside the range has the same probability.

Examples:
- A random number between 0 and 1.
- Arrival time within a fixed time window when no time is more likely than another.
- Rounding error when measurements are rounded to the nearest unit.

The random variable `X` takes values between the lower limit `a` and the upper limit `b`.

$$
X \sim U(a, b)
$$

Parameters:
- `a`: Lower limit.
- `b`: Upper limit.
- `b - a`: Width of the interval.

The possible values are:

$$
X \in [a, b]
$$

## Probability Density Function (PDF)

The density is constant across the interval:

$$
f(x)=\frac{1}{b-a}, \qquad a \leq x \leq b
$$

and $f(x)=0$ outside the interval.

The PDF is a rectangle with width $b-a$ and height $1/(b-a)$, so the total area is $1$.

### Cumulative Distribution Function (CDF)

The probability that `X` is at most `x` is:

$$
F(x)=P(X \leq x)=
\begin{cases}
0 & x<a\\
\dfrac{x-a}{b-a} & a \leq x \leq b\\
1 & x>b
\end{cases}
$$

### Interval Probability

The probability of an interval inside the range is its length divided by the total width:

$$
P(c \leq X \leq d)=\frac{d-c}{b-a}, \qquad a \leq c \leq d \leq b
$$

### Quantiles

The value below which a proportion `p` of the distribution falls is:

$$
x_p=a+p(b-a)
$$

## Expected Value and Variance

The expected value is the midpoint of the interval:

$$
E(X)=\frac{a+b}{2}
$$

The variance is:

$$
Var(X)=\frac{(b-a)^2}{12}
$$

The standard deviation is:

$$
\sigma=\frac{b-a}{\sqrt{12}}
$$

The distribution is symmetric, so the mean and the median are equal.

## Using SciPy

Use `stats.uniform(loc, scale)` to create a uniform distribution.

**Important:** SciPy does not use the upper limit `b` directly. It uses:
- `loc`: Lower limit, `a`.
- `scale`: Width of the interval, `b - a`.

The distribution covers the interval from `loc` to `loc + scale`.

```python
import scipy.stats as stats

# Uniform distribution between 2 and 10
a = 2
b = 10

dist = stats.uniform(loc=a, scale=b - a)
```

Writing `stats.uniform(2, 10)` gives a distribution between 2 and 12, not between 2 and 10.

### Probability Calculations

```python
# Density at x = 5
dist.pdf(5)

# Probability that X is at most 5
dist.cdf(5)

# Probability that X is greater than 5
dist.sf(5)

# Probability that X is between 4 and 8
dist.cdf(8) - dist.cdf(4)

# 90th percentile
dist.ppf(0.9)
```

### Random Sampling

```python
# Generate 10 random observations
samples = dist.rvs(size=10)

# Generate 1000 random observations
samples = dist.rvs(size=1000)
```

With NumPy:

```python
import numpy as np

rng = np.random.default_rng(42)
samples = rng.uniform(low=2, high=10, size=1000)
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

A bus arrives at a random time between 2 and 10 minutes after a passenger reaches the stop.

Let `X` represent the waiting time in minutes.

$$
X \sim U(2, 10)
$$

**Density:**

$$
f(x)=\frac{1}{10-2}=0.125
$$

**Probability of waiting at most 5 minutes:**

$$
P(X \leq 5)=\frac{5-2}{10-2}=0.375
$$

```python
stats.uniform.cdf(5, loc=2, scale=8)
```

**Probability of waiting between 4 and 8 minutes:**

$$
P(4 \leq X \leq 8)=\frac{8-4}{10-2}=0.5
$$

```python
stats.uniform.cdf(8, loc=2, scale=8) - stats.uniform.cdf(4, loc=2, scale=8)
```

**Expected waiting time and variance:**

$$
E(X)=\frac{2+10}{2}=6, \qquad Var(X)=\frac{(10-2)^2}{12}=5.33
$$

**90th percentile:**

$$
x_{0.9}=2+0.9(10-2)=9.2
$$

## Standard Uniform Distribution

The standard uniform distribution is the special case with `a = 0` and `b = 1`.

$$
U \sim U(0, 1)
$$

For this distribution:

$$
F(u)=u, \qquad E(U)=\frac{1}{2}, \qquad Var(U)=\frac{1}{12}
$$

It is the basis of random number generation. Observations from any distribution can be simulated by inserting standard uniform numbers into the inverse CDF:

$$
X=F^{-1}(U)
$$

```python
u = stats.uniform.rvs(size=1000)

# Transform uniform numbers into exponential observations
x = stats.expon.ppf(u, scale=2)
```

## Quick Reference

| Concept | Formula |
|---|---|
| PDF | $$f(x)=\frac{1}{b-a}$$ |
| CDF | $$P(X\leq x)=\frac{x-a}{b-a}$$ |
| Interval probability | $$P(c\leq X\leq d)=\frac{d-c}{b-a}$$ |
| Expected value | $$E(X)=\frac{a+b}{2}$$ |
| Variance | $$Var(X)=\frac{(b-a)^2}{12}$$ |
| Quantile | $$x_p=a+p(b-a)$$ |
| SciPy | `stats.uniform(loc=a, scale=b-a)` |
| PDF in SciPy | `stats.uniform.pdf(x, loc=a, scale=b-a)` |
| CDF in SciPy | `stats.uniform.cdf(x, loc=a, scale=b-a)` |
| Survival function | `stats.uniform.sf(x, loc=a, scale=b-a)` |

## Important Notes

- All values in the interval are equally likely.
- The density is constant and equal to $1/(b-a)$.
- Probabilities are proportional to the length of the interval.
- SciPy uses `loc=a` and `scale=b-a`, not `a` and `b`.
- The density can be greater than `1` when the interval is narrower than `1`.
- The mean and the median are both at the midpoint of the interval.
- Do not confuse the continuous uniform distribution with the discrete uniform distribution, `stats.randint()`.
