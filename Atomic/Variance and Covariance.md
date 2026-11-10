## Variance

Variance measures how spread out a set of values is around its mean. It is calculated as the average squared deviation from the mean.

A small variance means that values are close to the mean. A large variance means that values are more spread out.

### Population Variance

Population variance is used when the data contains the entire population.

$$
\sigma^2 = \frac{1}{N}\sum_{i=1}^{N}(x_i-\mu)^2
$$

Where:

- $\sigma^2$ = population variance
- $N$ = population size
- $x_i$ = individual observation
- $\mu$ = population mean

### Sample Variance

Sample variance is used when the data is a sample taken from a larger population.

$$
s^2 = \frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})^2
$$

Where:

- $s^2$ = sample variance
- $n$ = sample size
- $x_i$ = individual observation
- $\bar{x}$ = sample mean

The denominator is $n-1$ rather than $n$. This is called **Bessel's correction**.

Dividing by $n-1$ corrects the tendency of sample variance to underestimate the true population variance when estimating it from a sample.

### Example

Given the observations:

$$
X = \{2,4,6\}
$$

The mean is:

$$
\bar{x} = \frac{2+4+6}{3}=4
$$

The squared deviations are:

$$
(2-4)^2+(4-4)^2+(6-4)^2
$$

$$
=4+0+4=8
$$

Population variance:

$$
\sigma^2 = \frac{8}{3} \approx 2.67
$$

Sample variance:

$$
s^2 = \frac{8}{3-1}=4
$$

The two formulas differ because population variance divides by $N$, while sample variance divides by $n-1$.

## Properties of Variance

- Variance is always non-negative.
- Variance is zero when all observations are identical.
- Variance is measured in squared units.
- Variance is unaffected by adding a constant to every observation.
- Multiplying every observation by a constant $a$ multiplies the variance by $a^2$.

For a random variable $X$:

$$
Var(X+a)=Var(X)
$$

$$
Var(aX)=a^2Var(X)
$$

A useful alternative formula is:

$$
Var(X)=E(X^2)-[E(X)]^2
$$

This is the expected value of the squared variable minus the square of its expected value.

## Covariance

Covariance measures how two variables change together.

It indicates whether larger values of one variable tend to occur alongside larger or smaller values of another variable.

### Population Covariance

$$
Cov(X,Y)=\frac{1}{N}\sum_{i=1}^{N}(x_i-\mu_X)(y_i-\mu_Y)
$$

### Sample Covariance

$$
s_{XY}=\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})
$$

Where:

- $X$ and $Y$ = two variables
- $x_i$ and $y_i$ = paired observations
- $\mu_X$ and $\mu_Y$ = population means
- $\bar{x}$ and $\bar{y}$ = sample means

Each observation in $X$ must be paired with the corresponding observation in $Y$.

### Interpretation of Covariance

The sign of covariance indicates the direction in which two variables tend to vary.

| Covariance | Interpretation |
|---|---|
| Positive | Both variables tend to increase or decrease together. |
| Negative | When one variable increases, the other tends to decrease. |
| Near zero | No strong linear relationship is indicated. |

**Positive covariance:**

If study time and exam scores have positive covariance, students who study more tend to achieve higher scores.

**Negative covariance:**

If product price and quantity sold have negative covariance, higher prices tend to be associated with fewer sales.

**Zero covariance:**

A covariance of zero means there is no linear relationship between the variables. It does not necessarily mean that the variables are independent. They may still have a nonlinear relationship.

### Important Properties

- Covariance can be positive, negative, or zero.
- Covariance is not restricted to a fixed range.
- Its magnitude depends on the units and scales of the variables.
- The covariance of a variable with itself is its variance.

$$
Cov(X,X)=Var(X)
$$

Changing the scale of either variable changes the covariance:

$$
Cov(aX,bY)=abCov(X,Y)
$$

## Variance and Standard Deviation

Variance and standard deviation both measure the spread of observations around the mean.

Standard deviation is simply the square root of variance.

### Population

$$
\sigma = \sqrt{\sigma^2}
$$

### Sample

$$
s = \sqrt{s^2}
$$

| Measure | Formula | Units |
|---|---|---|
| Population variance | $\sigma^2$ | Squared units |
| Sample variance | $s^2$ | Squared units |
| Population standard deviation | $\sigma$ | Original units |
| Sample standard deviation | $s$ | Original units |

**Example:**

If the sample variance is:

$$
s^2=25
$$

Then the sample standard deviation is:

$$
s=\sqrt{25}=5
$$

Standard deviation is generally easier to interpret because it uses the same units as the original data.

## Relationship Between Variance, Covariance and Correlation

Variance is a special case of covariance where both variables are the same.

$$
Var(X)=Cov(X,X)
$$

Correlation is a standardised form of covariance. It measures the strength and direction of a linear relationship.

$$
r=\frac{Cov(X,Y)}{\sigma_X\sigma_Y}
$$

For a sample, use sample covariance and sample standard deviations:

$$
r=\frac{s_{XY}}{s_Xs_Y}
$$

Correlation is always between -1 and 1.

| Correlation | Interpretation |
|---|---|
| $r=1$ | Perfect positive linear relationship |
| $r>0$ | Positive linear relationship |
| $r=0$ | No linear relationship |
| $r<0$ | Negative linear relationship |
| $r=-1$ | Perfect negative linear relationship |

Unlike covariance, correlation is unitless and can be compared across datasets with different scales.

## Python Reference

### Variance

```python
import numpy as np
import scipy.stats as stats

data = np.array([2, 4, 6, 8, 10])

# Population variance
np.var(data)

# Sample variance
np.var(data, ddof=1)

# Sample variance using SciPy
stats.tvar(data)

# Population variance using SciPy
stats.tvar(data, ddof=0)
```

`ddof` changes the divisor:

- `ddof=0`: divide by $n$ (population variance).
- `ddof=1`: divide by $n-1$ (sample variance).

NumPy defaults to `ddof=0`, while `stats.tvar()` defaults to `ddof=1`.

### Standard Deviation

```python
# Population standard deviation
np.std(data)

# Sample standard deviation
np.std(data, ddof=1)
```

### Covariance

```python
x = np.array([1, 2, 3, 4, 5])
y = np.array([2, 4, 5, 4, 6])

# Sample covariance matrix
np.cov(x, y)

# Extract covariance between x and y
np.cov(x, y)[0, 1]
```

`np.cov()` returns a covariance matrix. The diagonal contains the variances, while the off-diagonal elements contain the covariances.

By default, NumPy calculates sample covariance using $n-1$.

### Correlation

```python
# Correlation matrix
np.corrcoef(x, y)

# Extract correlation between x and y
np.corrcoef(x, y)[0, 1]
```

### Pandas

```python
import pandas as pd

df = pd.DataFrame({
    "x": x,
    "y": y
})

# Sample variance
df["x"].var()

# Sample covariance
df["x"].cov(df["y"])

# Correlation
df["x"].corr(df["y"])
```

Pandas uses sample variance and sample covariance by default.

## Exam Notes

- Population variance divides by $N$.
- Sample variance divides by $n-1$.
- Bessel's correction is used to reduce bias when estimating population variance from a sample.
- Standard deviation is the square root of variance.
- Variance uses squared units, while standard deviation uses the original units.
- Positive covariance means variables tend to move in the same direction.
- Negative covariance means variables tend to move in opposite directions.
- Zero covariance does not necessarily imply independence.
- Variance is covariance of a variable with itself.
- Correlation is standardised covariance and is always between -1 and 1.
- Remember that `np.var()` defaults to population variance, while `np.cov()` defaults to sample covariance.