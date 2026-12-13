## Definition

Measures of central tendency describe the centre or typical value of a dataset.

They summarise a collection of observations using a single representative value.

The three main measures are:

- **Mean:** The arithmetic average of all observations.
- **Median:** The middle value when observations are sorted.
- **Mode:** The most frequently occurring value.

The choice of measure depends on the type of data and its distribution.

## Arithmetic Mean

The arithmetic mean is calculated by adding all observations and dividing by the number of observations.

$$
\bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i
$$

Where:
- $$x_i$$: Individual observation.
- `n`: Number of observations.
- $$\bar{x}$$: Sample mean.

### Example

Consider the dataset:

$$
X = \{2,4,6,8,10\}
$$

The mean is:

$$
\bar{x}=\frac{2+4+6+8+10}{5}=6
$$

The mean is the balancing point of the dataset.

### Properties

- Uses every observation in the dataset.
- Sensitive to extreme values and outliers.
- Suitable for numerical data.
- Commonly used with approximately symmetric distributions.

## Weighted Mean

A weighted mean is used when observations have different levels of importance or occur with different frequencies.

Each observation is multiplied by its corresponding weight.

$$
\bar{x}_w=\frac{\displaystyle \sum_{i=1}^{n}w_ix_i}{\displaystyle \sum_{i=1}^{n}w_i}
$$

Where:
- $x_i$: Individual value.
- $w_i$: Weight assigned to that value.
- `n`: Number of observations.

### Example

A student receives the following grades:

| Assignment | Grade | Weight |
|---|---:|---:|
| Assignment 1 | 10 | 20% |
| Assignment 2 | 7 | 30% |
| Exam | 12 | 50% |

The weighted mean is:

$$
\bar{x}_w=10(0.2)+7(0.3)+12(0.5)
$$

$$
\bar{x}_w=9.5
$$

The exam contributes more to the final result because it has a larger weight.

**Important:** If weights are percentages, they should sum to 1 (or 100%).

### Using Python

```python
import numpy as np

values = [10, 7, 12]
weights = [0.2, 0.3, 0.5]

weighted_mean = np.average(values, weights=weights)
```

## Median

The median is the middle value of a dataset after sorting the observations in ascending order.

The median divides the dataset into two equally sized groups.

### Odd Number of Observations

When the number of observations is odd, the median is the middle observation.

$$
Median=x_{\left(\frac{n+1}{2}\right)}
$$

Example:

$$
X=\{2,4,6,8,10\}
$$

The median is:

$$
Median=6
$$

### Even Number of Observations

When the number of observations is even, the median is the average of the two middle observations.

$$
Median=\frac{x_{(n/2)}+x_{(n/2+1)}}{2}
$$

Example:

$$
X=\{2,4,6,8,10,12\}
$$

The median is:

$$
Median=\frac{6+8}{2}=7
$$

### Properties

- Requires sorting the observations.
- Resistant to extreme values and outliers.
- Suitable for numerical and ordinal data.
- Particularly useful for skewed distributions.

## Mode

The mode is the value that occurs most frequently in a dataset.

A dataset can have:
- **No mode:** All values occur equally often.
- **One mode:** One value occurs most frequently.
- **Multiple modes:** Several values share the highest frequency.

### Example

$$
X=\{2,3,3,4,5,5,5,6\}
$$

The mode is:

$$
Mode=5
$$

Because 5 occurs three times, more frequently than any other value.

### Properties

- Can be used with numerical and categorical data.
- Not affected by extreme numerical values.
- A dataset can have multiple modes.
- Useful for identifying the most common category or value.

## Comparing the Measures

Consider the following dataset:

$$
X=\{2,3,3,4,5,5,5,6,7\}
$$

| Measure | Result |
|---|---:|
| Mean | 4.44 |
| Median | 5 |
| Mode | 5 |

Each measure describes the centre differently.

- Mean uses every observation.
- Median identifies the middle observation.
- Mode identifies the most frequent observation.

## When to Use Each Measure

| Measure | Best used when |
|---|---|
| Arithmetic mean | Data is numerical and approximately symmetric without influential outliers |
| Weighted mean | Observations have different importance or frequencies |
| Median | Data is skewed or contains outliers |
| Mode | Finding the most frequent value or category |

### Choosing Based on Data Type

| Data type | Suitable measures |
|---|---|
| Nominal | Mode |
| Ordinal | Median, mode |
| Discrete numerical | Mean, median, mode |
| Continuous numerical | Mean, median |

The mean generally requires numerical values where arithmetic operations are meaningful.

The median requires an ordering of the values, while the mode only requires identifying repeated values.

## Sensitivity to Outliers

An outlier is an observation that is unusually far away from the other observations.

Outliers can significantly affect the arithmetic mean.

### Example

Consider the dataset:

$$
X=\{2,3,4,5,6\}
$$

The mean and median are:

$$
Mean=4
$$

$$
Median=4
$$

Now introduce an extreme value:

$$
X=\{2,3,4,5,100\}
$$

The new mean is:

$$
Mean=\frac{2+3+4+5+100}{5}=22.8
$$

The new median is still:

$$
Median=4
$$

The median is much less affected by the outlier.

### Sensitivity Comparison

| Measure | Sensitivity to outliers |
|---|---|
| Mean | High |
| Weighted mean | High, depending on value and weight |
| Median | Low |
| Mode | Generally low |

**Important:** The mean is not necessarily wrong when outliers exist. An outlier may be a valid observation. The choice of measure depends on what you want to describe.

## Using Python

### NumPy

```python
import numpy as np

data = [2, 3, 4, 5, 6]

# Arithmetic mean
np.mean(data)

# Median
np.median(data)

# Weighted mean
np.average(data, weights=[1, 1, 1, 1, 1])
```

### SciPy

```python
import scipy.stats as stats

data = [2, 3, 4, 5, 6]

# Mode
stats.mode(data)
```

SciPy returns a result containing the mode and its count.

```python
result = stats.mode(data)

# Most frequent value
result.mode

# Frequency of the most frequent value
result.count
```

### Pandas

```python
import pandas as pd

data = pd.Series([2, 3, 4, 5, 6])

# Mean
data.mean()

# Median
data.median()

# Mode
data.mode()
```

## Quick Reference

| Measure | Formula / Function |
|---|---|
| Arithmetic mean | $$\bar{x}=\frac{1}{n}\sum x_i$$ |
| Weighted mean | $$\bar{x}_w=\frac{\sum w_ix_i}{\sum w_i}$$ |
| Median (odd n) | $$x_{((n+1)/2)}$$ |
| Median (even n) | $$\frac{x_{(n/2)}+x_{(n/2+1)}}{2}$$ |
| Mode | Most frequent value |
| NumPy mean | `np.mean(data)` |
| NumPy median | `np.median(data)` |
| NumPy weighted mean | `np.average(data, weights=weights)` |
| SciPy mode | `stats.mode(data)` |
| Pandas mean | `data.mean()` |
| Pandas median | `data.median()` |
| Pandas mode | `data.mode()` |

## Important Exam Notes

- The mean is the sum of all observations divided by the number of observations.
- The weighted mean accounts for different weights or frequencies.
- The median is the middle value after sorting the data.
- For an even number of observations, the median is the average of the two middle values.
- The mode is the most frequently occurring value.
- The mean is sensitive to outliers.
- The median is resistant to outliers.
- The mode works with categorical data, including nominal data.
- For strongly skewed distributions, the median is often a better representation of the typical value.
- Always distinguish between a frequency and a weight when calculating a weighted mean.