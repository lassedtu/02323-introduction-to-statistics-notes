## Definition

The exponential distribution models the **waiting time until the next event** when events occur independently at a constant average rate.

It is the continuous counterpart of the geometric distribution, and it describes the time between events in a Poisson process.

Examples:
- Time between customer arrivals at a store.
- Time until the next phone call.
- Lifetime of a component with a constant failure rate.
- Distance between defects along a cable.

The random variable `X` represents the waiting time until the next event.

$$
X \sim Exp(\lambda)
$$

Parameters:
- $\lambda$: Rate parameter, the expected number of events per unit of time.
- $1/\lambda$: Mean waiting time between events.

The possible values are:

$$
X \in [0, \infty)
$$

## Rate Parameter

The rate $\lambda$ is the average number of events per unit, while the mean waiting time is its reciprocal.

$$
\lambda=\frac{1}{\text{mean waiting time}}
$$

For example:
- 3 calls per hour gives $\lambda=3$ per hour and a mean waiting time of $1/3$ hour (20 minutes).
- A mean lifetime of 500 hours gives $\lambda=1/500$ per hour.

**Important:** The rate and the waiting time must use the same unit. If $\lambda$ is per hour, then `x` must be measured in hours.

## Probability Density Function (PDF)

The density of the waiting time is:

$$
f(x)=\lambda e^{-\lambda x}, \qquad x \geq 0
$$

and $f(x)=0$ for $x<0$.

The density is highest at $x=0$ and decreases exponentially. Short waiting times are more likely than long waiting times.

### Cumulative Distribution Function (CDF)

The probability that the next event occurs within time `x` is:

$$
F(x)=P(X \leq x)=1-e^{-\lambda x}
$$

### Survival Function

The probability that the waiting time exceeds `x` is:

$$
P(X>x)=e^{-\lambda x}
$$

### Interval Probability

The probability that the waiting time is between `a` and `b` is:

$$
P(a \leq X \leq b)=F(b)-F(a)=e^{-\lambda a}-e^{-\lambda b}
$$

### Quantiles

The value below which a proportion `p` of the waiting times fall is:

$$
x_p=-\frac{\ln(1-p)}{\lambda}
$$

The median is:

$$
x_{0.5}=\frac{\ln 2}{\lambda}
$$

The median is smaller than the mean because the distribution is right-skewed.

## Expected Value and Variance

The expected waiting time is:

$$
E(X)=\frac{1}{\lambda}
$$

The variance is:

$$
Var(X)=\frac{1}{\lambda^2}
$$

The standard deviation equals the mean:

$$
\sigma=\frac{1}{\lambda}
$$

## Using SciPy

Use `stats.expon(scale=1/lambda)` to create an exponential distribution.

**Important:** SciPy does not use the rate $\lambda$ directly. It uses `scale`, which is the mean waiting time:

$$
\text{scale}=\frac{1}{\lambda}
$$

```python
import scipy.stats as stats

# Rate: 3 events per hour
lam = 3

# Create the distribution
dist = stats.expon(scale=1/lam)
```

Writing `stats.expon(3)` is wrong. The first positional argument is `loc`, which shifts the distribution instead of setting the rate.

### Probability Calculations

```python
# Density at x = 0.5
dist.pdf(0.5)

# Probability that the waiting time is at most 0.5 hours
dist.cdf(0.5)

# Probability that the waiting time is more than 1 hour
dist.sf(1)

# Probability that the waiting time is between 0.25 and 0.5 hours
dist.cdf(0.5) - dist.cdf(0.25)

# Median waiting time
dist.ppf(0.5)

# Waiting time exceeded only 10% of the time
dist.ppf(0.9)
```

### Random Sampling

```python
# Generate 10 random waiting times
samples = dist.rvs(size=10)

# Generate 1000 random waiting times
samples = dist.rvs(size=1000)
```

### Expected Value and Variance

```python
# Expected waiting time
dist.mean()

# Variance
dist.var()

# Standard deviation
dist.std()
```

## Practical Example

A help desk receives an average of 3 calls per hour.

Let `X` represent the waiting time in hours until the next call.

$$
X \sim Exp(3)
$$

**Probability that the next call arrives within 30 minutes:**

$$
P(X \leq 0.5)=1-e^{-3 \cdot 0.5}=1-e^{-1.5}=0.777
$$

```python
stats.expon.cdf(0.5, scale=1/3)
```

**Probability of waiting more than one hour:**

$$
P(X>1)=e^{-3 \cdot 1}=0.0498
$$

```python
stats.expon.sf(1, scale=1/3)
```

**Probability of waiting between 15 and 30 minutes:**

$$
P(0.25 \leq X \leq 0.5)=e^{-0.75}-e^{-1.5}=0.249
$$

```python
stats.expon.cdf(0.5, scale=1/3) - stats.expon.cdf(0.25, scale=1/3)
```

**Expected waiting time:**

$$
E(X)=\frac{1}{3}\text{ hour}=20\text{ minutes}
$$

**Median waiting time:**

$$
x_{0.5}=\frac{\ln 2}{3}=0.231\text{ hours}\approx 13.9\text{ minutes}
$$

## Memoryless Property

The exponential distribution has the memoryless property. It is the only continuous distribution with this property.

The probability of waiting an additional time `t` does not depend on how long one has already waited.

$$
P(X>s+t \mid X>s)=P(X>t)
$$

This follows directly from the survival function:

$$
P(X>s+t \mid X>s)=\frac{e^{-\lambda(s+t)}}{e^{-\lambda s}}=e^{-\lambda t}
$$

For example, if no call has arrived during the first 40 minutes, the probability of waiting more than one additional hour is still:

$$
P(X>1)=e^{-3}=0.0498
$$

The memoryless property means the distribution is only appropriate when the event rate is constant. It is not suitable for components that wear out over time.

## Relationship to the Poisson Distribution

The exponential and Poisson distributions describe the same process from two perspectives.

| Concept | Poisson | Exponential |
|---|---|---|
| Describes | Number of events in an interval | Waiting time between events |
| Type | Discrete | Continuous |
| Parameter | $\lambda t$ events in an interval of length `t` | Rate $\lambda$ |
| Expected value | $$\lambda t$$ | $$1/\lambda$$ |
| SciPy | `stats.poisson(mu=lam*t)` | `stats.expon(scale=1/lam)` |

Waiting more than `t` for the next event is the same as observing zero events in an interval of length `t`:

$$
P(X>t)=P(N_t=0)=e^{-\lambda t}
$$

## Quick Reference

| Concept | Formula |
|---|---|
| PDF | $$f(x)=\lambda e^{-\lambda x}$$ |
| CDF | $$P(X\leq x)=1-e^{-\lambda x}$$ |
| Survival function | $$P(X>x)=e^{-\lambda x}$$ |
| Expected value | $$E(X)=1/\lambda$$ |
| Variance | $$Var(X)=1/\lambda^2$$ |
| Median | $$\ln(2)/\lambda$$ |
| SciPy | `stats.expon(scale=1/lam)` |
| PDF in SciPy | `stats.expon.pdf(x, scale=1/lam)` |
| CDF in SciPy | `stats.expon.cdf(x, scale=1/lam)` |
| Survival function | `stats.expon.sf(x, scale=1/lam)` |
| Quantile | `stats.expon.ppf(p, scale=1/lam)` |

## Important Notes

- Models the waiting time until the next event in a process with a constant rate.
- Events must occur independently.
- $\lambda$ is a rate; the mean waiting time is $1/\lambda$.
- SciPy uses `scale=1/lambda`, not the rate itself.
- The rate and the waiting time must be expressed in the same unit.
- The mean and the standard deviation are equal.
- `pdf(x)` is a density, not a probability. Use `cdf()` and `sf()` for probabilities.
- Since the distribution is continuous, $P(X \leq x)=P(X<x)$.
- The exponential distribution is the continuous equivalent of the geometric distribution.
