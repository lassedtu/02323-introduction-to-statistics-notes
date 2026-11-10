## Definition

The Bernoulli Distribution describes a single random trial with exactly two possible outcomes: success or failure.

It is a special case of the Binomial Distribution with exactly one trial.

Examples:
- Whether a coin toss results in heads.
- Whether a component is defective.
- Whether a student passes an exam.
- Whether a website request succeeds or fails.

Notation:

$$
X \sim Bernoulli(p)
$$

Where:
- $p$ = probability of success.
- $1-p$ = probability of failure.

The random variable can only take two values:

$$
X =
\begin{cases}
1 & \text{success} \\
0 & \text{failure}
\end{cases}
$$

## Probability Mass Function (PMF)

The probability of an outcome $k$:

$$
P(X=k)=p^k(1-p)^{1-k}
$$

More explicitly:

$$
P(X=1)=p
$$

$$
P(X=0)=1-p
$$

## Expected Value and Variance

Expected value:

$$
E(X)=p
$$

Variance:

$$
Var(X)=p(1-p)
$$

Standard deviation:

$$
\sigma=\sqrt{p(1-p)}
$$

## Using SciPy

Import SciPy:

```python
import scipy.stats as stats
```

Create a Bernoulli distribution with a 70% probability of success:

```python
dist = stats.bernoulli(p=0.7)
```

### Probability Calculations

**Probability of success:**

$$
P(X=1)
$$

```python
prob = dist.pmf(1)
```

**Probability of failure:**

$$
P(X=0)
$$

```python
prob = dist.pmf(0)
```

**Probability of success using the CDF:**

$$
P(X \leq 1)
$$

```python
prob = dist.cdf(1)
```

### Expected Value and Variance

```python
mean = dist.mean()
variance = dist.var()
std = dist.std()
```

### Generate Random Observations

Generate 1000 observations:

```python
samples = dist.rvs(size=1000)
```

The generated values will only be 0 or 1.

## Example

A component has a 90% probability of working correctly.

Find the probability that it fails:

```python
p = 0.9

prob = stats.bernoulli.pmf(0, p)
```

Find the expected value and variance:

```python
mean = stats.bernoulli.mean(p)
variance = stats.bernoulli.var(p)
```

## Relationship to Binomial Distribution

The Bernoulli Distribution is equivalent to a Binomial Distribution with one trial:

$$
Bernoulli(p)=Binomial(1,p)
$$

A Binomial Distribution can be understood as the sum of independent Bernoulli random variables:

$$
X=\sum_{i=1}^{n}X_i
$$

Where each $X_i$ follows a Bernoulli Distribution with success probability $p$.

## Quick Reference

| Calculation | SciPy |
|---|---|
| Probability of success | `stats.bernoulli.pmf(1, p)` |
| Probability of failure | `stats.bernoulli.pmf(0, p)` |
| Expected value | `stats.bernoulli.mean(p)` |
| Variance | `stats.bernoulli.var(p)` |
| Standard deviation | `stats.bernoulli.std(p)` |
| Generate samples | `stats.bernoulli.rvs(p, size=100)` |

## Important Notes

- A Bernoulli Distribution describes exactly one trial.
- The outcome is always either 0 or 1.
- Use `pmf()` to calculate the probability of either outcome.
- A Binomial Distribution represents the sum of multiple independent Bernoulli trials.