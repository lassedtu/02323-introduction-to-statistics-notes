NumPy provides arrays and numerical functions. In this course it is used for descriptive statistics, element-wise calculations and random number generation.

## Imports

```python
import numpy as np
```

## Arrays and Array Operations

### Creating Arrays

```python
# From a list
x = np.array([4, 8, 15, 16, 23, 42])

# Two-dimensional array
table = np.array([
    [60, 30, 10],
    [30, 30, 40]
])

# Sequences
np.arange(1, 7)            # 1, 2, 3, 4, 5, 6 (upper limit excluded)
np.arange(0, 1, 0.25)      # 0, 0.25, 0.5, 0.75
np.linspace(0, 1, 5)       # 0, 0.25, 0.5, 0.75, 1 (both limits included)

# Constant arrays
np.zeros(5)
np.ones(5)
np.repeat(3, 5)            # 3, 3, 3, 3, 3
```

### Array Properties

```python
len(x)         # Number of elements
x.size         # Number of elements
x.shape        # Dimensions, such as (6,) or (2, 3)
table.shape    # (2, 3): 2 rows and 3 columns
```

### Element-Wise Operations

Arithmetic operations are applied to every element.

```python
x + 10         # Add 10 to each element
x * 2          # Multiply each element by 2
x ** 2         # Square each element
x - x.mean()   # Deviations from the mean

y = np.array([1, 2, 3, 4, 5, 6])

x + y          # Element-wise sum
x * y          # Element-wise product
```

### Mathematical Functions

```python
np.sqrt(x)     # Square root
np.exp(x)      # Exponential function
np.log(x)      # Natural logarithm
np.log10(x)    # Base-10 logarithm
np.abs(x)      # Absolute value
np.round(x, 2) # Round to 2 decimals
np.ceil(61.4)  # Round up: 62
np.floor(61.4) # Round down: 61
```

**Important:** `np.log()` is the natural logarithm, which is the one used for the log-normal distribution and log transformations.

### Sums and Cumulative Sums

```python
np.sum(x)          # Sum of all elements
np.cumsum(x)       # Cumulative sum
np.prod(x)         # Product
np.diff(x)         # Differences between consecutive elements
np.min(x)
np.max(x)
np.sort(x)         # Sorted copy
np.argmax(x)       # Index of the largest element
np.unique(x, return_counts=True)  # Unique values and their counts
```

### The `axis` Argument

For two-dimensional arrays, `axis` determines the direction of the calculation.

```python
table.sum()         # Grand total
table.sum(axis=0)   # Column totals: one value per column
table.sum(axis=1)   # Row totals: one value per row
```

| Argument | Collapses | Result |
|---|---|---|
| `axis=0` | Rows | One value per column |
| `axis=1` | Columns | One value per row |

## Mean, Median and Standard Deviation

```python
x = np.array([4, 8, 15, 16, 23, 42])

np.mean(x)          # Mean
np.median(x)        # Median
np.std(x, ddof=1)   # Sample standard deviation
np.std(x)           # Population standard deviation (ddof=0)
```

Weighted mean:

```python
values = np.array([7, 10, 12])
weights = np.array([0.2, 0.3, 0.5])

np.average(values, weights=weights)
```

### The `ddof` Argument

`ddof` is the number subtracted from `n` in the divisor.

| Argument | Divisor | Result |
|---|---|---|
| `ddof=0` (default) | $n$ | Population standard deviation or variance |
| `ddof=1` | $n-1$ | Sample standard deviation or variance |

**Important:** NumPy uses `ddof=0` by default. For sample statistics, always write `ddof=1`.

## Variance and Covariance

```python
np.var(x, ddof=1)   # Sample variance
np.var(x)           # Population variance (ddof=0)
```

### Covariance

```python
x = np.array([1, 2, 3, 4, 5])
y = np.array([2.1, 3.9, 6.2, 7.8, 10.1])

# Covariance matrix
np.cov(x, y)

# Covariance between x and y
np.cov(x, y)[0, 1]
```

`np.cov()` returns a matrix:

$$
\begin{bmatrix}
s_x^2 & s_{xy}\\
s_{xy} & s_y^2
\end{bmatrix}
$$

**Important:** `np.cov()` uses `ddof=1` by default, unlike `np.var()` and `np.std()`.

### Correlation

```python
# Correlation matrix
np.corrcoef(x, y)

# Correlation between x and y
np.corrcoef(x, y)[0, 1]
```

### Default Divisors

| Function | Default | Divisor |
|---|---|---|
| `np.var()` | `ddof=0` | $n$ |
| `np.std()` | `ddof=0` | $n$ |
| `np.cov()` | `ddof=1` | $n-1$ |
| `np.corrcoef()` | Not applicable | Divisor cancels |

## Percentiles and Quantiles

```python
x = np.array([4, 8, 15, 16, 23, 42])

# Quantiles take a proportion between 0 and 1
np.quantile(x, 0.25)                 # First quartile
np.quantile(x, [0.25, 0.5, 0.75])    # All quartiles

# Percentiles take a number between 0 and 100
np.percentile(x, 25)
np.percentile(x, [25, 50, 75])
```

`np.quantile(x, 0.25)` and `np.percentile(x, 25)` give the same result.

### Interquartile Range

```python
q1, q3 = np.quantile(x, [0.25, 0.75])
iqr = q3 - q1

# Outlier limits
lower_limit = q1 - 1.5 * iqr
upper_limit = q3 + 1.5 * iqr
```

### Quantile Method

Several definitions of sample quantiles exist. NumPy uses linear interpolation by default.

```python
# Method that averages at discontinuities, matching the course definition
np.quantile(x, 0.25, method="averaged_inverted_cdf")
```

Different methods can give slightly different results for small samples.

### Confidence Limits from Simulated Values

```python
np.quantile(bootstrap_estimates, [0.025, 0.975])
```

## Random Number Generation

### Creating a Generator

```python
rng = np.random.default_rng(42)
```

The number is the seed, which makes the results reproducible.

### Sampling from Distributions

```python
rng.uniform(low=0, high=1, size=10)
rng.normal(loc=100, scale=15, size=10)
rng.exponential(scale=2, size=10)
rng.lognormal(mean=1, sigma=0.5, size=10)
rng.binomial(n=10, p=0.3, size=10)
rng.poisson(lam=4, size=10)
rng.integers(1, 7, size=10)
```

| Function | Parameters |
|---|---|
| `rng.normal(loc, scale)` | Mean and **standard deviation** |
| `rng.exponential(scale)` | **Mean**, which is $1/\lambda$ |
| `rng.lognormal(mean, sigma)` | $\alpha$ and $\beta$ of the logarithm |
| `rng.uniform(low, high)` | Lower and upper limits |
| `rng.integers(low, high)` | Upper limit is **excluded** |

### Sampling from Data

```python
# With replacement (bootstrap)
rng.choice(x, size=len(x), replace=True)

# Without replacement
rng.choice(x, size=3, replace=False)

# Random order
rng.permutation(x)
```

### Many Samples

```python
# 10 000 samples of 25 observations, one sample per row
samples = rng.normal(loc=50, scale=8, size=(10_000, 25))

sample_means = samples.mean(axis=1)
```

### Legacy Interface

```python
np.random.seed(42)

np.random.normal(loc=0, scale=1, size=10)
np.random.choice(x, size=6, replace=True)
```

## Filtering and Indexing

### Indexing

Indexing starts at `0`.

```python
x = np.array([4, 8, 15, 16, 23, 42])

x[0]       # First element: 4
x[-1]      # Last element: 42
x[1:4]     # Elements 1, 2 and 3: 8, 15, 16 (end excluded)
x[:3]      # First three elements
x[3:]      # From element 3 to the end
x[[0, 2]]  # Elements 0 and 2
```

Two-dimensional arrays use `[row, column]`:

```python
table[0, 1]   # Row 0, column 1
table[0, :]   # Entire first row
table[:, 1]   # Entire second column
```

### Boolean Filtering

A comparison produces a Boolean array, which can be used to select elements.

```python
x > 10             # array([False, False, True, True, True, True])

x[x > 10]          # Elements greater than 10
x[x != 42]         # All elements except 42
```

Combining conditions:

```python
x[(x > 5) & (x < 20)]    # And
x[(x < 5) | (x > 20)]    # Or
x[~(x > 10)]             # Not
```

Each condition must be enclosed in parentheses. Use `&`, `|` and `~`, not `and`, `or` and `not`.

### Counting and Proportions

`True` is treated as `1` and `False` as `0`.

```python
np.sum(x > 10)     # Number of elements greater than 10
np.mean(x > 10)    # Proportion of elements greater than 10
```

`np.mean()` of a condition is the standard way to estimate a probability from simulated values.

### Conditional Values

```python
np.where(x > 10, "high", "low")
```

## Quick Reference

| Task | Code |
|---|---|
| Mean | `np.mean(x)` |
| Median | `np.median(x)` |
| Sample variance | `np.var(x, ddof=1)` |
| Sample standard deviation | `np.std(x, ddof=1)` |
| Standard error of the mean | `np.std(x, ddof=1) / np.sqrt(len(x))` |
| Quartiles | `np.quantile(x, [0.25, 0.5, 0.75])` |
| Percentile | `np.percentile(x, 90)` |
| Covariance | `np.cov(x, y)[0, 1]` |
| Correlation | `np.corrcoef(x, y)[0, 1]` |
| Sum | `np.sum(x)` |
| Proportion satisfying a condition | `np.mean(x > c)` |
| Bootstrap sample | `rng.choice(x, size=len(x), replace=True)` |
| Random normal values | `rng.normal(mu, sigma, size=n)` |

## Important Notes

- `np.std()` and `np.var()` use `ddof=0` by default; use `ddof=1` for sample statistics.
- `np.cov()` uses the divisor $n-1$ by default.
- `np.cov()` and `np.corrcoef()` return matrices; use `[0, 1]` to extract the value.
- `np.quantile()` takes proportions; `np.percentile()` takes percentages.
- `np.log()` is the natural logarithm.
- `scale` in `rng.normal()` is the standard deviation, not the variance.
- `scale` in `rng.exponential()` is the mean, not the rate.
- Indexing starts at `0`, and the end of a slice is excluded.
- `axis=0` gives one result per column; `axis=1` gives one result per row.
- The mean of a Boolean array is a proportion.
