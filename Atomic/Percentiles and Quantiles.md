## Quantiles

Quantiles divide an ordered dataset into groups containing approximately equal proportions of observations.

A quantile is a value below which a specified proportion of the observations falls.

For example, the 0.25 quantile is the value below which approximately 25% of the observations lie.

To calculate quantiles manually:

1. Sort the observations in ascending order.
2. Determine the desired proportion.
3. Find the corresponding position in the ordered dataset.
4. If the position falls between observations, use the appropriate interpolation method.

Different statistical software and textbooks may use slightly different interpolation methods, so manually calculated quantiles can sometimes differ slightly from Python results.

## Quartiles

Quartiles divide an ordered dataset into four approximately equal parts.

| Quartile | Quantile | Meaning |
|---|---|---|
| Q1 | 0.25 | 25% of observations are at or below this value. |
| Q2 | 0.50 | 50% of observations are at or below this value. |
| Q3 | 0.75 | 75% of observations are at or below this value. |

- **Q1:** First quartile, also called the lower quartile.
- **Q2:** Second quartile, also called the median.
- **Q3:** Third quartile, also called the upper quartile.

The median divides the dataset into two halves.

## Percentiles

Percentiles divide a dataset into 100 parts.

The $p$th percentile is the value below which approximately $p\%$ of the observations fall.

Examples:

| Percentile | Meaning |
|---|---|
| 10th percentile | 10% of observations are at or below this value. |
| 25th percentile | Same as Q1. |
| 50th percentile | Same as the median (Q2). |
| 75th percentile | Same as Q3. |
| 90th percentile | 90% of observations are at or below this value. |

**Example:**

If a student's exam score is at the 90th percentile, approximately 90% of the students scored at or below that score.

Percentiles are useful for comparing individual observations with the distribution of an entire dataset.

## Interquartile Range (IQR)

The interquartile range measures the spread of the middle 50% of observations.

It is calculated as the difference between the third and first quartiles.

$$
IQR=Q_3-Q_1
$$

A small IQR indicates that the middle 50% of observations are relatively close together.

A large IQR indicates that the middle 50% are more spread out.

**Example:**

Given:

$$
Q_1=20,\qquad Q_3=50
$$

The interquartile range is:

$$
IQR=50-20=30
$$

The middle 50% of observations lie between 20 and 50.

The IQR is resistant to extreme values because it only considers the middle half of the dataset.

## Five-Number Summary

The five-number summary describes a dataset using five important values.

| Value | Description |
|---|---|
| Minimum | Smallest observation. |
| Q1 | First quartile (25th percentile). |
| Median | Second quartile (50th percentile). |
| Q3 | Third quartile (75th percentile). |
| Maximum | Largest observation. |

The five-number summary gives a quick overview of the distribution's location, spread and range.

It is commonly used to construct a box plot.

### Example

Given the sorted dataset:

$$
X=\{2,4,5,7,8,10,12,15,18\}
$$

The five-number summary is:

- Minimum = 2
- Q1 = 4.5
- Median = 8
- Q3 = 13.5
- Maximum = 18

The quartiles here are calculated using the median-of-halves method. Other quartile conventions may produce slightly different values.

## Outlier Detection Using the IQR Rule

The IQR rule identifies potential outliers using the spread of the middle 50% of observations.

First, calculate the interquartile range:

$$
IQR=Q_3-Q_1
$$

Then calculate the lower and upper fences:

**Lower fence:**

$$
Q_1-1.5(IQR)
$$

**Upper fence:**

$$
Q_3+1.5(IQR)
$$

An observation is classified as a potential outlier if:

$$
x<Q_1-1.5(IQR)
$$

or

$$
x>Q_3+1.5(IQR)
$$

Values exactly equal to either fence are not classified as outliers by this rule.

### Example

Given:

$$
Q_1=20,\qquad Q_3=50
$$

First calculate the IQR:

$$
IQR=50-20=30
$$

Calculate the lower fence:

$$
20-1.5(30)=-25
$$

Calculate the upper fence:

$$
50+1.5(30)=95
$$

Therefore:

- Values below -25 are potential outliers.
- Values above 95 are potential outliers.
- Values between -25 and 95 are not outliers according to this rule.

If the dataset contains the value 110, it is classified as a potential outlier.

An outlier is not automatically an error. It may be a valid observation that is unusually far from the rest of the data.

## Box Plots

A box plot visually represents the five-number summary.

- The left or lower edge of the box represents Q1.
- The line inside the box represents the median.
- The right or upper edge represents Q3.
- The box represents the middle 50% of observations.
- Whiskers extend to the most extreme observations that are not classified as outliers under the IQR rule.
- Potential outliers are displayed as individual points outside the whiskers.

A box plot is useful for comparing the centre, spread and potential outliers of multiple datasets.

## Python Reference

### NumPy

```python
import numpy as np

data = np.array([2, 4, 5, 7, 8, 10, 12, 15, 18])

# Calculate quartiles
q1 = np.percentile(data, 25)
median = np.percentile(data, 50)
q3 = np.percentile(data, 75)

# Calculate IQR
iqr = q3 - q1

# Calculate percentiles
p90 = np.percentile(data, 90)

# Five-number summary
five_number = np.percentile(data, [0, 25, 50, 75, 100])
```

`np.percentile()` takes percentile values between 0 and 100.

Alternatively, `np.quantile()` takes quantile values between 0 and 1.

```python
# Equivalent to the quartiles above
np.quantile(data, [0.25, 0.50, 0.75])
```

### Outlier Detection

```python
q1 = np.percentile(data, 25)
q3 = np.percentile(data, 75)

iqr = q3 - q1

lower_fence = q1 - 1.5 * iqr
upper_fence = q3 + 1.5 * iqr

# Find potential outliers
outliers = data[
    (data < lower_fence) |
    (data > upper_fence)
]
```

### Pandas

```python
import pandas as pd

df = pd.DataFrame({
    "score": data
})

# Quartiles and percentiles
df["score"].quantile([0.25, 0.50, 0.75, 0.90])

# Five-number summary and additional statistics
df["score"].describe()

# Interquartile range
iqr = (
    df["score"].quantile(0.75) -
    df["score"].quantile(0.25)
)
```

### Box Plot

```python
import matplotlib.pyplot as plt

plt.boxplot(data)
plt.ylabel("Value")
plt.show()
```

## Exam Notes

- Quantiles divide a dataset into proportions.
- Quartiles divide a dataset into four parts.
- Percentiles divide a dataset into 100 parts.
- Q1 = 25th percentile.
- Q2 = 50th percentile = median.
- Q3 = 75th percentile.
- IQR measures the spread of the middle 50% of observations.
- The five-number summary consists of minimum, Q1, median, Q3 and maximum.
- Potential outliers lie below $Q_1-1.5(IQR)$ or above $Q_3+1.5(IQR)$.
- The IQR is resistant to extreme observations.
- Outliers are not necessarily errors.
- `np.percentile()` uses values from 0 to 100, while `np.quantile()` uses values from 0 to 1.
- Python's quartile interpolation method may differ from a manually calculated method.