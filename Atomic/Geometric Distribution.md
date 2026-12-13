## Definition

The geometric distribution models the number of independent trials needed to get the first success.

Each trial has:
- Two possible outcomes: success or failure.
- A constant probability of success, `p`.
- An independent outcome from every other trial.

The random variable `X` represents the **total number of trials until the first success**, including the successful trial.

$$
X \sim Geometric(p)
$$

Parameters:
- `p`: Probability of success.
- `1 - p`: Probability of failure.

The possible values are:

$$
X \in \{1, 2, 3, \ldots\}
$$

## Probability Mass Function (PMF)

The probability of the first success occurring on trial `k` is:

$$
P(X=k)=(1-p)^{k-1}p
$$

There must be `k-1` failures followed by one success.

### Cumulative Distribution Function (CDF)

The probability of getting the first success within the first `k` trials is:

$$
P(X \leq k)=1-(1-p)^k
$$

### Survival Function

The probability that the first success takes more than `k` trials is:

$$
P(X>k)=(1-p)^k
$$

## Expected Value and Variance

The expected number of trials until the first success is:

$$
E(X)=\frac{1}{p}
$$

The variance is:

$$
Var(X)=\frac{1-p}{p^2}
$$

## Using SciPy

Use `stats.geom(p)` to create a geometric distribution.

```python
import scipy.stats as stats

# Probability of success on each trial
p = 0.2

# Create the distribution
dist = stats.geom(p=p)
```

**Important:** SciPy counts the successful trial itself. Therefore, its support starts at `1`, not `0`.

### Probability Calculations

```python
# Probability that the first success occurs on trial 5
dist.pmf(5)

# Probability that the first success occurs within 5 trials
dist.cdf(5)

# Probability that the first success takes more than 5 trials
dist.sf(5)

# Probability that the first success occurs on or after trial 5
dist.sf(4)
```

### Random Sampling

```python
# Generate 10 random observations
samples = dist.rvs(size=10)

# Generate 1000 observations
samples = dist.rvs(size=1000)
```

### Expected Value and Variance

```python
# Expected number of trials
dist.mean()

# Variance
dist.var()

# Standard deviation
dist.std()
```

## Practical Example

A website has a 10% probability of receiving a successful payment on each transaction attempt.

Let `X` represent the number of attempts until the first successful payment.

$$
X \sim Geometric(0.1)
$$

**Probability of success on exactly the fifth attempt:**

$$
P(X=5)=(1-0.1)^4(0.1)
$$

```python
stats.geom.pmf(5, p=0.1)
```

**Probability of success within the first five attempts:**

$$
P(X \leq 5)=1-(1-0.1)^5
$$

```python
stats.geom.cdf(5, p=0.1)
```

**Expected number of attempts:**

$$
E(X)=\frac{1}{0.1}=10
$$

## Memoryless Property

The geometric distribution has the memoryless property.

The probability of waiting another `t` trials does not depend on how many trials have already passed without success.

$$
P(X>s+t \mid X>s)=P(X>t)
$$

For example, if the first 10 attempts fail, the probability of needing more than 5 additional attempts is still:

$$
P(X>5)=(1-p)^5
$$

## Quick Reference

| Concept | Formula |
|---|---|
| PMF | $$P(X=k)=(1-p)^{k-1}p$$ |
| CDF | $$P(X\leq k)=1-(1-p)^k$$ |
| Survival function | $$P(X>k)=(1-p)^k$$ |
| Expected value | $$E(X)=1/p$$ |
| Variance | $$Var(X)=(1-p)/p^2$$ |
| SciPy | `stats.geom(p)` |
| PMF in SciPy | `stats.geom.pmf(k, p)` |
| CDF in SciPy | `stats.geom.cdf(k, p)` |
| Survival function | `stats.geom.sf(k, p)` |

## Important Notes

- Models the number of trials until the first success.
- Every trial must be independent.
- The probability of success must remain constant.
- SciPy counts the successful trial, so the first possible value is `1`.
- Use `sf(k)` for the probability that more than `k` trials are needed.
- Unlike the binomial distribution, the number of trials is not fixed.