## Definition

The hypergeometric distribution models the probability of obtaining a certain number of successes when randomly selecting items from a finite population **without replacement**.

For example, selecting 10 components from a box containing 50 components, of which 8 are defective.

The random variable `X` represents the number of successes in the sample.

$$
X \sim Hypergeometric(M, K, n)
$$

Parameters:
- `M`: Total population size.
- `K`: Number of successes in the population.
- `n`: Number of items drawn.
- `X`: Number of successes in the sample.

The possible values are:

$$
\max(0,n-(M-K)) \leq X \leq \min(n,K)
$$

## Probability Mass Function (PMF)

The probability of obtaining exactly `k` successes is:

$$
P(X=k)=
\frac{\binom{K}{k}\binom{M-K}{n-k}}
{\binom{M}{n}}
$$

Where:
- \(\binom{K}{k}\): Ways to select `k` successes.
- \(\binom{M-K}{n-k}\): Ways to select the remaining failures.
- \(\binom{M}{n}\): Total possible samples.

### Cumulative Distribution Function (CDF)

The probability of obtaining at most `k` successes is:

$$
P(X\leq k)=\sum_{i=0}^{k}P(X=i)
$$

### Survival Function

The probability of obtaining more than `k` successes is:

$$
P(X>k)=1-P(X\leq k)
$$

## Expected Value and Variance

The expected number of successes is:

$$
E(X)=n\frac{K}{M}
$$

The variance is:

$$
Var(X)=n\frac{K}{M}
\left(1-\frac{K}{M}\right)
\frac{M-n}{M-1}
$$

The final factor is called the finite population correction. It accounts for sampling without replacement.

## Using SciPy

Use `stats.hypergeom(M, K, n)` to create a hypergeometric distribution.

**Important:** SciPy uses the parameter names `M`, `n`, and `N`:
- `M`: Total population size.
- `n`: Number of successes in the population.
- `N`: Number of draws.

```python
import scipy.stats as stats

# 50 components, 8 defective, selecting 10
dist = stats.hypergeom(M=50, n=8, N=10)
```

### Probability Calculations

```python
# Probability of exactly 2 defective components
dist.pmf(2)

# Probability of at most 2 defective components
dist.cdf(2)

# Probability of more than 2 defective components
dist.sf(2)

# Probability of at least 2 defective components
dist.sf(1)

# Probability of between 2 and 4 inclusive
dist.cdf(4) - dist.cdf(1)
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
# Expected number of successes
dist.mean()

# Variance
dist.var()

# Standard deviation
dist.std()
```

## Practical Example

A warehouse contains 100 products, of which 15 are defective. A random sample of 10 products is selected without replacement.

Let `X` represent the number of defective products in the sample.

$$
X \sim Hypergeometric(100,15,10)
$$

**Probability of exactly 2 defective products:**

$$
P(X=2)=
\frac{\binom{15}{2}\binom{85}{8}}
{\binom{100}{10}}
$$

```python
stats.hypergeom.pmf(2, M=100, n=15, N=10)
```

**Probability of at most 2 defective products:**

```python
stats.hypergeom.cdf(2, M=100, n=15, N=10)
```

**Expected number of defective products:**

$$
E(X)=10\frac{15}{100}=1.5
$$

## Difference Between Binomial and Hypergeometric

| Concept | Binomial | Hypergeometric |
|---|---|---|
| Selection | Independent trials | Without replacement |
| Population | Fixed number of trials | Finite population |
| Probability of success | Constant | Changes after each draw |
| Expected value | \(np\) | \(nK/M\) |
| SciPy | `stats.binom(n, p)` | `stats.hypergeom(M, K, n)` |

The hypergeometric distribution can be approximated by a binomial distribution when the population is large compared to the sample size.

## Quick Reference

| Concept | Formula |
|---|---|
| PMF | \(\frac{\binom{K}{k}\binom{M-K}{n-k}}{\binom{M}{n}}\) |
| Expected value | \(nK/M\) |
| Variance | \(n(K/M)(1-K/M)((M-n)/(M-1))\) |
| SciPy | `stats.hypergeom(M, n, N)` |
| PMF in SciPy | `stats.hypergeom.pmf(k, M, n, N)` |
| CDF in SciPy | `stats.hypergeom.cdf(k, M, n, N)` |
| Survival function | `stats.hypergeom.sf(k, M, n, N)` |

## Important Notes

- Used when selecting items from a finite population without replacement.
- The probability of success changes after each draw.
- `pmf(k)` calculates the probability of exactly `k` successes.
- `cdf(k)` calculates the probability of at most `k` successes.
- `sf(k-1)` calculates the probability of at least `k` successes.
- Do not confuse the mathematical parameter `K` with SciPy's parameter name `n`.