## Probability Density Function (PDF)

A Probability Density Function (PDF) describes the probability density of a continuous random variable.

For a continuous random variable (X), the probability of an interval is calculated as the area under the PDF:

$$  
P(a \leq X \leq b) = \int_a^b f(x),dx  
$$

The probability of a single exact value is always zero:

$$  
P(X = a) = 0  
$$

### Using SciPy

SciPy provides probability distribution objects through `scipy.stats`.

Most continuous distributions provide the following methods:

|Method|Description|
|---|---|
|`pdf(x)`|Probability density at x|
|`cdf(x)`|Cumulative probability up to x|
|`ppf(p)`|Inverse CDF, finds x for a given probability|
|`sf(x)`|Survival function, calculates P(X > x)|
|`rvs(size=n)`|Generates random samples|

### Example: Normal distribution

Suppose:

$$  
X \sim N(\mu=100, \sigma=15)  
$$

```
import scipy.stats as stats

# Define the normal distribution
dist = stats.norm(loc=100, scale=15)

# PDF at x = 110
density = dist.pdf(110)

# Probability that X is between 90 and 110
probability = dist.cdf(110) - dist.cdf(90)

# Probability that X is greater than 120
probability_greater = dist.sf(120)
```

**Important:** `pdf(110)` is not the probability that X equals 110. It is the density at that point.

### General syntax

```
stats.norm.pdf(x, loc=mean, scale=std)
stats.norm.cdf(x, loc=mean, scale=std)
```

Other common distributions:

```
stats.binom.pmf(k, n, p)       # Binomial PMF
stats.binom.cdf(k, n, p)       # Binomial CDF

stats.poisson.pmf(k, mu)       # Poisson PMF
stats.poisson.cdf(k, mu)       # Poisson CDF

stats.expon.pdf(x, scale=1/lambda_)
stats.expon.cdf(x, scale=1/lambda_)
```

Note that discrete distributions use PMF (Probability Mass Function) rather than PDF.

---

## Cumulative Distribution Function (CDF)

A Cumulative Distribution Function (CDF) describes the probability that a random variable is less than or equal to a given value.

$$  
F(x) = P(X \leq x)  
$$

For continuous distributions:

$$  
F(x) = \int_{-\infty}^{x} f(t),dt  
$$

The probability of an interval can be calculated using the difference between two CDF values:

$$  
P(a < X \leq b) = F(b) - F(a)  
$$

### Example: Normal distribution

Suppose:

$$  
X \sim N(100, 15)  
$$

Calculate the probability that X is below 120:

```
import scipy.stats as stats

probability = stats.norm.cdf(
    120,
    loc=100,
    scale=15
)
```

Calculate the probability that X is between 90 and 110:

```
probability = (
    stats.norm.cdf(110, loc=100, scale=15)
    - stats.norm.cdf(90, loc=100, scale=15)
)
```

Calculate the probability that X is greater than 120:

```
probability = stats.norm.sf(
    120,
    loc=100,
    scale=15
)
```

`sf(x)` is equivalent to `1 - cdf(x)`, but is often more numerically accurate for small tail probabilities.

---

## Inverse CDF (Quantile Function)

The inverse CDF, also called the quantile function, finds the value x corresponding to a given cumulative probability.

$$  
x = F^{-1}(p)  
$$

In SciPy, this is calculated using `ppf()` (Percent Point Function).

### Example

Find the value corresponding to the 95th percentile of:

$$  
X \sim N(100, 15)  
$$

```
x = stats.norm.ppf(
    0.95,
    loc=100,
    scale=15
)
```

This gives the value below which 95% of observations are expected to fall.

---

## Plotting PDFs and CDFs

Use NumPy to generate x-values and Matplotlib to plot the distributions.

### Plot PDF

```
import numpy as np
import matplotlib.pyplot as plt
import scipy.stats as stats

dist = stats.norm(loc=100, scale=15)

x = np.linspace(40, 160, 500)
y = dist.pdf(x)

plt.plot(x, y)
plt.xlabel("x")
plt.ylabel("Density")
plt.title("Normal Distribution PDF")
plt.grid()
plt.show()
```

### Plot CDF

```
x = np.linspace(40, 160, 500)
y = dist.cdf(x)

plt.plot(x, y)
plt.xlabel("x")
plt.ylabel("Cumulative probability")
plt.title("Normal Distribution CDF")
plt.grid()
plt.show()
```

---

## Quick Reference

|What you want to calculate|Function|
|---|---|
|Density at x|`stats.norm.pdf(x, mu, sigma)`|
|Probability X ≤ x|`stats.norm.cdf(x, mu, sigma)`|
|Probability X > x|`stats.norm.sf(x, mu, sigma)`|
|Probability a ≤ X ≤ b|`cdf(b) - cdf(a)`|
|Value at percentile p|`stats.norm.ppf(p, mu, sigma)`|
|Generate random observations|`stats.norm.rvs(mu, sigma, size=n)`|

For other distributions, replace `norm` with the relevant distribution, such as `binom`, `poisson` or `expon`.