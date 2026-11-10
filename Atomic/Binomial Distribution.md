## Definition

The Binomial Distribution describes the number of successes in a fixed number of independent trials, where each trial has exactly two possible outcomes: success or failure.

The following conditions must hold:

- A fixed number of trials, $n$.
- Each trial has two possible outcomes.
- The probability of success, $p$, remains constant.
- All trials are independent.

Notation:

$$
X \sim B(n,p)
$$

## Probability Mass Function (PMF)

The probability of obtaining exactly $k$ successes:

$$
P(X=k)=\binom{n}{k}p^k(1-p)^{n-k}
$$

Where:

- $n$ = number of trials
- $p$ = probability of success
- $k$ = number of successes
- $\binom{n}{k}$ = number of ways to select $k$ successes from $n$ trials

## Expected Value and Variance

Expected value:

$$
E(X)=np
$$

Variance:

$$
Var(X)=np(1-p)
$$

Standard deviation:

$$
\sigma=\sqrt{np(1-p)}
$$

## Using SciPy

Import SciPy:

```python
import scipy.stats as stats
````

Create a binomial distribution with 10 trials and a 30% probability of success:

```
dist = stats.binom(n=10, p=0.3)
```

### Probability Calculations

Exactly 3 successes:

```
prob = dist.pmf(3)
```

At most 3 successes:

$$  
P(X \leq 3)  
$$

```
prob = dist.cdf(3)
```

More than 3 successes:

$$  
P(X > 3)  
$$

```
prob = dist.sf(3)
```

At least 3 successes:

$$  
P(X \geq 3)  
$$

```
prob = dist.sf(2)
```

Between 2 and 5 successes (inclusive):

$$  
P(2 \leq X \leq 5)  
$$

```
prob = dist.cdf(5) - dist.cdf(1)
```

### Expected Value and Variance

```
mean = dist.mean()
variance = dist.var()
std = dist.std()
```

### Generate Random Observations

Generate 1000 observations:

```
samples = dist.rvs(size=1000)
```

## Example

A factory produces components, where each component has a 5% probability of being defective. A batch contains 20 components.

Find the probability that exactly 2 components are defective:

```
n = 20
p = 0.05

prob = stats.binom.pmf(2, n, p)
```

Find the probability that at least 2 components are defective:

```
prob = stats.binom.sf(1, n, p)
```

Calculate the expected number of defective components:

```
expected = stats.binom.mean(n, p)
```

## Quick Reference

|Calculation|SciPy|
|---|---|
|Exactly $k$|`stats.binom.pmf(k, n, p)`|
|At most $k$|`stats.binom.cdf(k, n, p)`|
|More than $k$|`stats.binom.sf(k, n, p)`|
|At least $k$|`stats.binom.sf(k-1, n, p)`|
|Expected value|`stats.binom.mean(n, p)`|
|Variance|`stats.binom.var(n, p)`|
|Standard deviation|`stats.binom.std(n, p)`|
|Generate samples|`stats.binom.rvs(n, p, size=100)`|

## Important Notes

- Use `pmf()` for the probability of exactly $k$ successes.
- Use `cdf()` for probabilities up to and including $k$.
- Use `sf()` for probabilities strictly greater than $k$.
- For at least $k$ successes, use `sf(k-1)`.
- The Binomial Distribution assumes independent trials with a constant probability of success.