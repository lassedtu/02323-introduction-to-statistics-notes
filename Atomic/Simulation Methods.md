Simulation uses computer-generated random numbers to imitate a random experiment many times. It is used to estimate probabilities, distributions and uncertainties that are difficult or impossible to calculate analytically.

## Main Concepts

### Random Number Generation

A computer generates **pseudo-random numbers**: a deterministic sequence that behaves like independent random numbers. The sequence is determined by a starting value called the **seed**.

The basic building block is the standard uniform distribution:

$$
U\sim U(0,1)
$$

Random numbers from any other distribution can be produced by transforming uniform random numbers.

### Reproducibility with Random Seeds

Setting a seed makes a simulation reproducible. The same seed always produces the same sequence of random numbers.

- With a seed: identical results every time the code is run.
- Without a seed: different results every time.

The seed value itself has no meaning. Different seeds give slightly different results, and the difference reflects the simulation uncertainty.

### Sampling from Probability Distributions

Random observations from a distribution with CDF $F$ can be generated with the **inverse transform method**:

1. Generate $U\sim U(0,1)$.
2. Calculate $X=F^{-1}(U)$.

The resulting $X$ has the CDF $F$. In SciPy, $F^{-1}$ is the `ppf()` method. In practice, `rvs()` or a NumPy generator is used directly.

### Monte Carlo Simulation

**Monte Carlo simulation** estimates a quantity by repeating a random experiment `k` times and summarising the results.

Procedure:

1. Define a model for the random inputs.
2. Simulate the inputs `k` times.
3. Calculate the quantity of interest for each repetition.
4. Summarise the `k` results with a mean, standard deviation, proportion or quantiles.

The method relies on the law of large numbers: the average of many independent repetitions converges to the expected value.

## Mathematical Formulas

### Estimating Probabilities Through Simulation

The probability of an event is estimated by the proportion of repetitions in which the event occurs:

$$
\hat{p}=\frac{\text{number of repetitions where the event occurs}}{k}
$$

### Estimating Expected Values

The expected value of a function of random variables is estimated by the average of the simulated values:

$$
\widehat{E[g(X)]}=\frac{1}{k}\sum_{j=1}^{k}g(x_j)
$$

The standard deviation and quantiles are estimated in the same way, using the sample standard deviation and sample quantiles of the simulated values.

### Simulation Uncertainty

A simulated result is an estimate with its own standard error.

For a simulated probability:

$$
SE(\hat{p})=\sqrt{\frac{\hat{p}(1-\hat{p})}{k}}
$$

For a simulated mean:

$$
SE=\frac{s}{\sqrt{k}}
$$

The uncertainty decreases with $\sqrt{k}$. To obtain one additional correct decimal, about 100 times as many repetitions are required.

## Simulating Experiments

### Error Propagation

When a quantity is calculated from several uncertain measurements, the uncertainty of the result can be found by simulation or by an approximation formula.

For a function $Y=f(X_1,\ldots,X_n)$ of **independent** variables, the linear approximation is:

$$
\sigma_Y^2\approx\sum_{i=1}^{n}\left(\frac{\partial f}{\partial x_i}\right)^2\sigma_i^2
$$

The partial derivatives are evaluated at the mean values.

Simulation procedure:

1. Simulate `k` values of each input $X_i$ from its distribution.
2. Calculate $Y_j=f(X_{1j},\ldots,X_{nj})$ for each repetition.
3. Calculate the sample standard deviation of $Y_1,\ldots,Y_k$.

The simulation does not rely on the linear approximation and also provides the whole distribution of $Y$.

### Linear Functions

For a linear function of independent variables, the error propagation formula is exact:

$$
Y=a_1X_1+\cdots+a_nX_n \quad\Longrightarrow\quad \sigma_Y^2=a_1^2\sigma_1^2+\cdots+a_n^2\sigma_n^2
$$

## Worked Examples

### Estimating a Probability

Estimate the probability that the sum of two dice is at least 10.

The exact probability is $6/36=0.1667$. A simulation with 100 000 repetitions gives an estimate close to this value, with a standard error of:

$$
SE=\sqrt{\frac{0.1667\cdot 0.8333}{100\,000}}=0.0012
$$

```python
import numpy as np

rng = np.random.default_rng(42)
k = 100_000

dice = rng.integers(1, 7, size=(k, 2))
total = dice.sum(axis=1)

np.mean(total >= 10)
```

### Error Propagation

The area of a rectangle is $A=L\cdot W$. The length is measured as $L=10$ with standard deviation $0.1$, and the width as $W=5$ with standard deviation $0.2$. The measurements are independent.

**Approximation formula:**

$$
\sigma_A^2\approx W^2\sigma_L^2+L^2\sigma_W^2=5^2\cdot 0.1^2+10^2\cdot 0.2^2=0.25+4=4.25
$$

$$
\sigma_A\approx\sqrt{4.25}=2.06
$$

**Simulation:**

```python
rng = np.random.default_rng(42)
k = 100_000

length = rng.normal(loc=10, scale=0.1, size=k)
width = rng.normal(loc=5, scale=0.2, size=k)

area = length * width

np.mean(area)
np.std(area, ddof=1)
```

The simulated standard deviation is close to 2.06.

### Distribution of a Statistic

Simulation can describe the sampling distribution of any statistic. The following estimates the standard deviation of the median of 10 exponential observations.

```python
rng = np.random.default_rng(42)
k = 10_000

samples = rng.exponential(scale=2, size=(k, 10))
medians = np.median(samples, axis=1)

np.mean(medians)
np.std(medians, ddof=1)
np.quantile(medians, [0.025, 0.975])
```

## Python Reference

### Creating a Random Number Generator

```python
import numpy as np

# Generator with a seed for reproducibility
rng = np.random.default_rng(42)
```

The older interface sets a global seed:

```python
np.random.seed(42)
np.random.normal(loc=0, scale=1, size=10)
```

### Sampling with NumPy

```python
rng.uniform(low=0, high=1, size=10)       # Uniform
rng.normal(loc=100, scale=15, size=10)    # Normal (scale = standard deviation)
rng.exponential(scale=2, size=10)         # Exponential (scale = mean = 1/lambda)
rng.lognormal(mean=1, sigma=0.5, size=10) # Log-normal
rng.binomial(n=10, p=0.3, size=10)        # Binomial
rng.poisson(lam=4, size=10)               # Poisson
rng.integers(1, 7, size=10)               # Integers 1 to 6 (upper limit excluded)
```

### Sampling with SciPy

```python
import scipy.stats as stats

stats.norm.rvs(loc=100, scale=15, size=10)
stats.expon.rvs(scale=2, size=10)
stats.binom.rvs(n=10, p=0.3, size=10)

# Reproducible sampling
stats.norm.rvs(loc=100, scale=15, size=10, random_state=42)
```

### Sampling from Data

```python
data = np.array([4, 8, 15, 16, 23, 42])

# With replacement
rng.choice(data, size=6, replace=True)

# Without replacement
rng.choice(data, size=3, replace=False)

# Random permutation
rng.permutation(data)
```

### Many Samples at Once

A two-dimensional array stores one simulated sample per row.

```python
# 10 000 samples, each with 25 observations
samples = rng.normal(loc=50, scale=8, size=(10_000, 25))

# One statistic per sample
sample_means = samples.mean(axis=1)
sample_sds = samples.std(axis=1, ddof=1)
```

`axis=1` calculates across the columns, which gives one value for each row.

### Summarising Simulated Values

```python
np.mean(values)                        # Estimated expected value
np.std(values, ddof=1)                 # Estimated standard deviation
np.mean(values > 10)                   # Estimated probability
np.quantile(values, [0.025, 0.975])    # Estimated quantiles
```

### Inverse Transform Method

```python
u = rng.uniform(size=1000)

# Exponential observations with rate 0.5
x = stats.expon.ppf(u, scale=1 / 0.5)

# Equivalent closed-form expression
x = -np.log(1 - u) / 0.5
```

## Interpretation

- A simulation result is an estimate, not an exact value. It varies from run to run unless a seed is set.
- More repetitions give a more precise result, but they do not correct a wrong model.
- The result is only as valid as the assumptions about the input distributions and their independence.
- Simulation is particularly useful for non-linear functions, statistics without known distributions, and small samples where normal approximations are unreliable.

## Exam Notes

- A seed makes the random numbers reproducible; it does not change the statistical properties.
- A probability is estimated by the mean of a Boolean array: `np.mean(condition)`.
- An expected value is estimated by the mean of the simulated values.
- Simulation uncertainty decreases with $\sqrt{k}$.
- Error propagation: $\sigma_Y^2\approx\sum(\partial f/\partial x_i)^2\sigma_i^2$ for independent inputs.
- For a linear function, the error propagation formula is exact.
- In NumPy, `scale` for the normal distribution is the standard deviation, and for the exponential distribution it is the mean.
- `rng.integers(1, 7)` generates values from 1 to 6; the upper limit is excluded.
- `size=(k, n)` produces `k` samples of `n` observations; use `axis=1` to summarise each sample.
- `replace=True` samples with replacement, as required for the bootstrap.
- Use `ddof=1` when estimating a standard deviation from simulated values.
