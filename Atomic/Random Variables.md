A **random variable** assigns a numerical value to each outcome of a random experiment. Random variables make it possible to describe uncertainty with probability distributions and to calculate expected values, variances and probabilities.

## Main Concepts

### Definition

A random variable is a function from the sample space to the real numbers. It is usually denoted by a capital letter such as $X$, while an observed value is denoted by a lowercase letter such as $x$.

- $X$: The random variable, before the experiment is carried out.
- $x$: A specific value that $X$ can take.
- $P(X=x)$: The probability that $X$ takes the value $x$.

For example, when two dice are rolled, $X$ can represent the sum of the dice. The outcome $(2,5)$ gives $x=7$.

### Discrete and Continuous Random Variables

A **discrete random variable** takes values in a countable set, typically integers. It usually arises from counting.

A **continuous random variable** takes values in an interval of real numbers. It usually arises from measuring.

| Property | Discrete | Continuous |
|---|---|---|
| Possible values | Countable, such as $0,1,2,\ldots$ | Any value in an interval |
| Typical origin | Counting | Measuring |
| Distribution function | PMF, $f(x)=P(X=x)$ | PDF, $f(x)$ |
| Probability of one value | Can be positive | Always $0$ |
| Probabilities found by | Summation | Integration |
| Examples | Number of defects, number of customers | Height, waiting time, weight |

## Mathematical Formulas

### Probability Mass Function (PMF)

The PMF of a discrete random variable gives the probability of each possible value:

$$
f(x)=P(X=x)
$$

A valid PMF satisfies:

$$
f(x)\geq 0, \qquad \sum_x f(x)=1
$$

### Probability Density Function (PDF)

The PDF of a continuous random variable describes probability density. Probabilities correspond to areas under the PDF:

$$
P(a\leq X\leq b)=\int_a^b f(x)\,dx
$$

A valid PDF satisfies:

$$
f(x)\geq 0, \qquad \int_{-\infty}^{\infty}f(x)\,dx=1
$$

The value $f(x)$ is not a probability and can be greater than $1$. For a continuous variable, $P(X=x)=0$, so:

$$
P(X\leq x)=P(X<x)
$$

### Cumulative Distribution Function (CDF)

The CDF gives the probability that the random variable is at most $x$. It is defined for both discrete and continuous variables.

$$
F(x)=P(X\leq x)
$$

For a discrete variable:

$$
F(x)=\sum_{t\leq x}f(t)
$$

For a continuous variable:

$$
F(x)=\int_{-\infty}^{x}f(t)\,dt, \qquad f(x)=F'(x)
$$

Interval probabilities are calculated as:

$$
P(a<X\leq b)=F(b)-F(a)
$$

For a discrete variable, the endpoints matter:

| Probability | Discrete integer-valued $X$ |
|---|---|
| $P(X\leq b)$ | $F(b)$ |
| $P(X<b)$ | $F(b-1)$ |
| $P(X>a)$ | $1-F(a)$ |
| $P(X\geq a)$ | $1-F(a-1)$ |
| $P(a\leq X\leq b)$ | $F(b)-F(a-1)$ |

See [[CDFs and PDFs]] for more detail.

### Expected Value

The expected value, or mean, is the long-run average value of the random variable. It is a probability-weighted average of the possible values.

For a discrete variable:

$$
\mu=E(X)=\sum_x xf(x)
$$

For a continuous variable:

$$
\mu=E(X)=\int_{-\infty}^{\infty}xf(x)\,dx
$$

The expected value of a function $g(X)$ is:

$$
E[g(X)]=\sum_x g(x)f(x) \qquad \text{or} \qquad E[g(X)]=\int_{-\infty}^{\infty}g(x)f(x)\,dx
$$

The expected value does not have to be a value that $X$ can actually take. The expected value of a fair die roll is $3.5$.

### Variance and Standard Deviation

The variance measures the expected squared distance from the mean:

$$
\sigma^2=Var(X)=E\left[(X-\mu)^2\right]
$$

For a discrete variable:

$$
Var(X)=\sum_x (x-\mu)^2f(x)
$$

For a continuous variable:

$$
Var(X)=\int_{-\infty}^{\infty}(x-\mu)^2f(x)\,dx
$$

The computational formula is usually easier to use:

$$
Var(X)=E(X^2)-[E(X)]^2
$$

The standard deviation is the square root of the variance and has the same unit as $X$:

$$
\sigma=\sqrt{Var(X)}
$$

See [[General Variance Formula]] for the derivation.

### Rules for Expected Value and Variance

For constants $a$ and $b$:

$$
E(aX+b)=aE(X)+b
$$

$$
Var(aX+b)=a^2Var(X)
$$

For any random variables $X$ and $Y$:

$$
E(X+Y)=E(X)+E(Y), \qquad E(X-Y)=E(X)-E(Y)
$$

For **independent** random variables:

$$
Var(X+Y)=Var(X)+Var(Y), \qquad Var(X-Y)=Var(X)+Var(Y)
$$

For a linear combination of independent variables:

$$
E\left(\sum_{i=1}^{n}a_iX_i\right)=\sum_{i=1}^{n}a_iE(X_i), \qquad
Var\left(\sum_{i=1}^{n}a_iX_i\right)=\sum_{i=1}^{n}a_i^2Var(X_i)
$$

Variances are added even when the variables are subtracted. Standard deviations are never added directly.

## Worked Examples

### Discrete Random Variable

A random variable has the following PMF:

| $x$ | 0 | 1 | 2 | 3 |
|---|---:|---:|---:|---:|
| $f(x)$ | 0.1 | 0.3 | 0.4 | 0.2 |

**Expected value:**

$$
E(X)=0(0.1)+1(0.3)+2(0.4)+3(0.2)=1.7
$$

**Second moment:**

$$
E(X^2)=0^2(0.1)+1^2(0.3)+2^2(0.4)+3^2(0.2)=3.7
$$

**Variance and standard deviation:**

$$
Var(X)=3.7-1.7^2=0.81, \qquad \sigma=\sqrt{0.81}=0.9
$$

**Probabilities:**

$$
P(X\leq 1)=0.1+0.3=0.4, \qquad P(X\geq 2)=1-P(X\leq 1)=0.6
$$

### Continuous Random Variable

A random variable has the PDF $f(x)=2x$ for $0\leq x\leq 1$.

**Check that the PDF is valid:**

$$
\int_0^1 2x\,dx=\left[x^2\right]_0^1=1
$$

**CDF:**

$$
F(x)=\int_0^x 2t\,dt=x^2, \qquad 0\leq x\leq 1
$$

**Probability:**

$$
P(0.5\leq X\leq 0.8)=F(0.8)-F(0.5)=0.64-0.25=0.39
$$

**Expected value and variance:**

$$
E(X)=\int_0^1 x\cdot 2x\,dx=\frac{2}{3}, \qquad E(X^2)=\int_0^1 x^2\cdot 2x\,dx=\frac{1}{2}
$$

$$
Var(X)=\frac{1}{2}-\left(\frac{2}{3}\right)^2=\frac{1}{18}
$$

### Linear Combination

Let $X$ and $Y$ be independent with $E(X)=10$, $Var(X)=4$, $E(Y)=6$ and $Var(Y)=9$.

For $Z=2X-3Y+5$:

$$
E(Z)=2(10)-3(6)+5=7
$$

$$
Var(Z)=2^2(4)+(-3)^2(9)=16+81=97, \qquad \sigma_Z=\sqrt{97}=9.85
$$

## Interpretation

The distribution of a random variable describes the population or the data-generating process, while a sample consists of observed values of the random variable.

| Population (random variable) | Sample (data) |
|---|---|
| Expected value $\mu=E(X)$ | Sample mean $\bar{x}$ |
| Variance $\sigma^2=Var(X)$ | Sample variance $s^2$ |
| Standard deviation $\sigma$ | Sample standard deviation $s$ |
| PDF or PMF | Histogram |
| CDF | Empirical distribution function |
| Quantile | Sample quantile |

## Python Reference

A discrete random variable defined by a table can be handled with NumPy.

```python
import numpy as np

x = np.array([0, 1, 2, 3])
f = np.array([0.1, 0.3, 0.4, 0.2])

# Expected value
mean = np.sum(x * f)

# Variance and standard deviation
variance = np.sum(x**2 * f) - mean**2
std = np.sqrt(variance)

# CDF
cdf = np.cumsum(f)
```

SciPy distribution objects provide the same quantities for standard distributions.

```python
import scipy.stats as stats

dist = stats.binom(n=10, p=0.3)

dist.pmf(3)     # P(X = 3)
dist.cdf(3)     # P(X <= 3)
dist.sf(3)      # P(X > 3)
dist.ppf(0.5)   # Median
dist.mean()     # Expected value
dist.var()      # Variance
dist.std()      # Standard deviation
dist.rvs(size=10)  # Random observations
```

An integral for a continuous variable can be evaluated numerically.

```python
from scipy.integrate import quad

f = lambda x: 2 * x

# P(0.5 <= X <= 0.8)
probability, _ = quad(f, 0.5, 0.8)

# Expected value
mean, _ = quad(lambda x: x * f(x), 0, 1)
```

## Exam Notes

- A random variable assigns a number to each outcome of an experiment.
- Discrete variables use a PMF and sums; continuous variables use a PDF and integrals.
- A PMF gives probabilities. A PDF gives densities, and probabilities are areas.
- For continuous variables, $P(X=x)=0$ and $\leq$ and $<$ give the same probability.
- For discrete variables, $P(X<k)=P(X\leq k-1)$ and $P(X\geq k)=1-P(X\leq k-1)$.
- $F(x)=P(X\leq x)$ is non-decreasing and takes values between $0$ and $1$.
- $E(aX+b)=aE(X)+b$ and $Var(aX+b)=a^2Var(X)$.
- $E(X\pm Y)=E(X)\pm E(Y)$ always holds.
- $Var(X\pm Y)=Var(X)+Var(Y)$ requires independence, and the variances are added in both cases.
- $Var(X)=E(X^2)-[E(X)]^2$.
- Add variances, not standard deviations.
