## Definition

The Poisson Distribution describes the number of times an event occurs within a fixed interval of time, space or another measurable quantity.

It is commonly used when events occur independently at a constant average rate.

Examples:
- Number of customers arriving at a store per hour.
- Number of errors in a document.
- Number of phone calls received per minute.
- Number of system failures within a given period.

Notation:

$$
X \sim Poisson(\lambda)
$$

## Probability Mass Function (PMF)

The probability of observing exactly $k$ events:

$$
P(X=k)=\frac{\lambda^k e^{-\lambda}}{k!}
$$

Where:
- $\lambda$ = expected number of events in the interval
- $k$ = number of observed events
- $e$ = Euler's number

## Expected Value and Variance

Expected value:

$$
E(X)=\lambda
$$

Variance:

$$
Var(X)=\lambda
$$

Standard deviation:

$$
\sigma=\sqrt{\lambda}
$$

If the event rate is $r$ per unit of time and the observation interval is $t$:

$$
\lambda=rt
$$

## Using SciPy

Import SciPy:

```python
import scipy.stats as stats
```

Create a Poisson distribution with an average of 5 events per hour:

```python
dist = stats.poisson(mu=5)
```

In SciPy, `mu` represents $\lambda$, the expected number of events.

### Probability Calculations

**Exactly 3 events:**

$$
P(X=3)
$$

```python
prob = dist.pmf(3)
```

**At most 3 events:**

$$
P(X \leq 3)
$$

```python
prob = dist.cdf(3)
```

**More than 3 events:**

$$
P(X > 3)
$$

```python
prob = dist.sf(3)
```

**At least 3 events:**

$$
P(X \geq 3)
$$

```python
prob = dist.sf(2)
```

**Between 2 and 5 events (inclusive):**

$$
P(2 \leq X \leq 5)
$$

```python
prob = dist.cdf(5) - dist.cdf(1)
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

## Example

A website receives an average of 12 requests per minute.

Find the probability that it receives exactly 15 requests in one minute:

```python
rate = 12

prob = stats.poisson.pmf(15, mu=rate)
```

Find the probability of receiving at least 20 requests in two minutes:

```python
rate = 12
time = 2

lam = rate * time

prob = stats.poisson.sf(19, mu=lam)
```

Calculate the expected number of requests in 5 minutes:

```python
lam = 12 * 5

expected = stats.poisson.mean(mu=lam)
```

## Quick Reference

| Calculation | SciPy |
|---|---|
| Exactly $k$ | `stats.poisson.pmf(k, mu)` |
| At most $k$ | `stats.poisson.cdf(k, mu)` |
| More than $k$ | `stats.poisson.sf(k, mu)` |
| At least $k$ | `stats.poisson.sf(k-1, mu)` |
| Expected value | `stats.poisson.mean(mu)` |
| Variance | `stats.poisson.var(mu)` |
| Standard deviation | `stats.poisson.std(mu)` |
| Generate samples | `stats.poisson.rvs(mu, size=100)` |

## Important Notes

- Use `pmf()` for the probability of exactly $k$ events.
- Use `cdf()` for probabilities up to and including $k$.
- Use `sf()` for probabilities strictly greater than $k$.
- If the observation interval changes, adjust $\lambda$ accordingly.
- The Poisson Distribution is often used as an approximation to the Binomial Distribution when $n$ is large and $p$ is small, with $\lambda=np$.