Graphical representations help summarise datasets and identify patterns that may not be obvious from numerical statistics.

Different plots are useful for different types of data and different statistical questions.

## Histograms

A histogram displays the distribution of a numerical variable by dividing its values into intervals called **bins**.

The x-axis represents the intervals, while the y-axis represents the frequency or relative frequency of observations in each interval.

Histograms are useful for identifying:

- The shape of a distribution.
- The centre and spread of the data.
- Skewness.
- Multiple peaks.
- Potential outliers.
- Gaps in the data.

### Frequency and Relative Frequency

A frequency histogram displays the number of observations in each bin.

A relative frequency histogram displays the proportion of observations in each bin.

$$
\text{Relative frequency} =
\frac{\text{Frequency in bin}}{\text{Total observations}}
$$

The relative frequencies across all bins sum to 1.

### Bin Width

The bin width determines how observations are grouped.

- Too few bins can hide important details.
- Too many bins can make the distribution appear noisy.
- A suitable bin width makes the overall distribution easier to interpret.

For unequal bin widths, the height of a histogram bar represents frequency density rather than frequency.

$$
\text{Frequency density} =
\frac{\text{Frequency}}{\text{Bin width}}
$$

The area of each bar then represents its frequency.

### Python

```python
import matplotlib.pyplot as plt

plt.hist(data, bins=10)
plt.xlabel("Value")
plt.ylabel("Frequency")
plt.title("Histogram")
plt.show()
```

Relative frequency histogram:

```python
plt.hist(data, bins=10, density=True)
plt.show()
```

## Box Plots

A box plot summarises a numerical distribution using the five-number summary.

The five-number summary consists of:

- Minimum.
- First quartile (Q1).
- Median (Q2).
- Third quartile (Q3).
- Maximum.

The box extends from Q1 to Q3, representing the middle 50% of observations.

The line inside the box represents the median.

The interquartile range is:

$$
IQR=Q_3-Q_1
$$

### Whiskers and Outliers

In a modified box plot, the whiskers extend to the most extreme observations that are not potential outliers according to the IQR rule.

The fences are:

$$
\text{Lower fence}=Q_1-1.5(IQR)
$$

$$
\text{Upper fence}=Q_3+1.5(IQR)
$$

Observations outside these fences are displayed as individual points.

### Interpreting Box Plots

- A box with a large IQR indicates a wide spread in the middle 50%.
- A box with a small IQR indicates that the middle 50% is concentrated.
- A median near one edge of the box may indicate skewness.
- Whiskers of different lengths may indicate asymmetry.
- Individual points beyond the whiskers are potential outliers.

Box plots are especially useful for comparing distributions across multiple groups.

### Python

```python
plt.boxplot(data)
plt.ylabel("Value")
plt.title("Box Plot")
plt.show()
```

For multiple datasets:

```python
plt.boxplot([group_a, group_b, group_c],
            labels=["A", "B", "C"])
plt.show()
```

## Scatter Plots

A scatter plot displays the relationship between two numerical variables.

Each point represents one observation with coordinates $(x_i,y_i)$.

The x-axis represents one variable, and the y-axis represents the other.

Scatter plots are useful for identifying:

- Positive relationships.
- Negative relationships.
- Linear relationships.
- Nonlinear relationships.
- Clusters.
- Potential outliers.
- Changes in variability.

### Interpreting Scatter Plots

| Pattern | Interpretation |
|---|---|
| Positive trend | As X increases, Y tends to increase. |
| Negative trend | As X increases, Y tends to decrease. |
| No clear trend | No obvious relationship. |
| Strong linear pattern | Points lie close to a straight line. |
| Weak linear pattern | Points are widely scattered around a trend. |
| Curved pattern | The relationship may be nonlinear. |

A scatter plot can reveal relationships that a correlation coefficient alone might not describe well.

**Important:** Correlation does not imply causation. A relationship between two variables does not prove that one causes the other.

### Python

```python
plt.scatter(x, y)
plt.xlabel("X")
plt.ylabel("Y")
plt.title("Scatter Plot")
plt.show()
```

## Bar Charts

A bar chart displays categorical data using rectangular bars.

The height or length of each bar represents the frequency, count or proportion of a category.

Bar charts are suitable for categorical variables such as:

- Product categories.
- Gender categories.
- Survey responses.
- Types of errors.

### Interpreting Bar Charts

- Taller bars represent categories with higher frequencies.
- Shorter bars represent categories with lower frequencies.
- Bars are separated because categories are distinct.
- Categories can be ordered by frequency or another meaningful order.

### Bar Charts vs Histograms

| Bar Chart | Histogram |
|---|---|
| Used for categorical data. | Used for numerical data. |
| Bars are separated. | Bars normally touch. |
| Categories can be arranged in different orders. | Bins follow numerical order. |
| Bar height represents frequency or proportion. | Bar area represents frequency when bin widths differ. |

### Python

```python
categories = ["A", "B", "C"]
frequencies = [15, 25, 10]

plt.bar(categories, frequencies)
plt.xlabel("Category")
plt.ylabel("Frequency")
plt.title("Bar Chart")
plt.show()
```

## Empirical Distribution Function (EDF)

The empirical distribution function describes the proportion of observations that are less than or equal to a given value.

It is an estimate of the population cumulative distribution function (CDF).

$$
F_n(x)=\frac{1}{n}\sum_{i=1}^{n}I(X_i\leq x)
$$

Where:

- $F_n(x)$ = empirical distribution function.
- $n$ = number of observations.
- $I(X_i\leq x)$ = indicator function.

The indicator function equals:

$$
I(X_i\leq x)=
\begin{cases}
1 & \text{if } X_i\leq x\\
0 & \text{otherwise}
\end{cases}
$$

In other words, the EDF counts how many observations are less than or equal to $x$, then divides by the total number of observations.

### Example

Given the sorted dataset:

$$
X=\{2,4,4,6,8\}
$$

The empirical distribution function is:

| x | Number of observations ≤ x | $F_n(x)$ |
|---|---:|---:|
| 1 | 0 | 0 |
| 2 | 1 | 0.2 |
| 3 | 1 | 0.2 |
| 4 | 3 | 0.6 |
| 5 | 3 | 0.6 |
| 6 | 4 | 0.8 |
| 8 | 5 | 1.0 |

The EDF is a step function that increases at each observed value.

Its value is always between 0 and 1 and never decreases.

### Important Properties

- $F_n(x)$ is non-decreasing.
- Its values are between 0 and 1.
- It approaches 0 below the smallest observation.
- It equals 1 at and above the largest observation.
- Each observation contributes a step of size $1/n$ when all observations are distinct.
- Repeated observations produce a larger jump at that value.

The EDF can be used to estimate probabilities:

$$
P(X\leq x)\approx F_n(x)
$$

### Python

```python
import numpy as np
import matplotlib.pyplot as plt

data = np.sort(data)

n = len(data)
y = np.arange(1, n + 1) / n

plt.step(data, y, where="post")
plt.xlabel("Value")
plt.ylabel("Empirical CDF")
plt.title("Empirical Distribution Function")
plt.show()
```

SciPy also provides an empirical distribution function:

```python
import scipy.stats as stats

ecdf = stats.ecdf(data)

# Evaluate the empirical CDF
ecdf.cdf.evaluate([2, 4, 6, 8])
```

## Interpreting Distributions

When examining a histogram, box plot or empirical distribution function, several characteristics are important.

### Symmetry

A symmetric distribution has approximately the same shape on both sides of its centre.

For a perfectly symmetric distribution, the mean and median are equal.

### Right-Skewed Distribution

A right-skewed distribution has a longer tail towards larger values.

Typically:

$$
\text{Mean}>\text{Median}
$$

A few unusually large observations can pull the mean to the right.

Example: income distributions, where a small number of people earn significantly more than most others.

### Left-Skewed Distribution

A left-skewed distribution has a longer tail towards smaller values.

Typically:

$$
\text{Mean}<\text{Median}
$$

A few unusually small observations can pull the mean to the left.

### Modality

Modality describes the number of peaks in a distribution.

| Type | Description |
|---|---|
| Unimodal | One peak. |
| Bimodal | Two peaks. |
| Multimodal | More than two peaks. |

Multiple peaks may indicate that the data contains several different groups or populations.

### Spread

Spread describes how widely observations are distributed.

Common measures include:

- Range: maximum minus minimum.
- Variance: average squared deviation from the mean.
- Standard deviation: square root of variance.
- IQR: difference between Q3 and Q1.

## Identifying Outliers

An outlier is an observation that is unusually far from the rest of the data.

Outliers can be identified visually or through statistical rules.

### IQR Rule

The IQR rule identifies potential outliers using:

$$
IQR=Q_3-Q_1
$$

$$
\text{Lower fence}=Q_1-1.5(IQR)
$$

$$
\text{Upper fence}=Q_3+1.5(IQR)
$$

Any observation outside these fences is considered a potential outlier.

### Z-Score Method

A z-score measures how many standard deviations an observation is from the mean.

$$
z=\frac{x-\mu}{\sigma}
$$

For sample data, the sample mean and standard deviation are used:

$$
z=\frac{x-\bar{x}}{s}
$$

A common rule of thumb is:

$$
|z|>3
$$

Observations more than three standard deviations from the mean may be considered potential outliers.

This method is most appropriate when the distribution is approximately normal. It can be misleading for strongly skewed distributions.

### Important Considerations

- An outlier may be a measurement error or a valid observation.
- Outliers can strongly affect the mean and standard deviation.
- The median and IQR are more resistant to extreme observations.
- Always investigate potential outliers before removing them.
- A box plot can identify potential outliers but does not explain why they occurred.

## Choosing the Right Plot

| Plot | Data type | Main purpose |
|---|---|---|
| Histogram | Numerical | Examine distribution shape and spread. |
| Box plot | Numerical | Summarise distribution and identify potential outliers. |
| Scatter plot | Two numerical variables | Examine relationships between variables. |
| Bar chart | Categorical | Compare category frequencies or proportions. |
| Empirical distribution function | Numerical | Examine cumulative proportions and estimate probabilities. |

## Python Quick Reference

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import scipy.stats as stats

# Histogram
plt.hist(data, bins=10)

# Box plot
plt.boxplot(data)

# Scatter plot
plt.scatter(x, y)

# Bar chart
plt.bar(categories, frequencies)

# Empirical distribution function
ecdf = stats.ecdf(data)
ecdf.cdf.plot()

plt.show()

# Descriptive statistics
df = pd.DataFrame({"value": data})
df["value"].describe()

# Quartiles
df["value"].quantile([0.25, 0.50, 0.75])
```

## Exam Notes

- Histograms show the distribution of numerical data.
- Bar charts show frequencies or proportions of categorical data.
- Histogram bars normally touch, while bar chart bars are separated.
- Box plots display the five-number summary and potential outliers.
- Scatter plots show relationships between two numerical variables.
- A positive scatter plot trend means both variables tend to increase together.
- A negative trend means one tends to decrease as the other increases.
- The EDF estimates the cumulative distribution function using observed data.
- The EDF is non-decreasing and ranges from 0 to 1.
- Right-skewed distributions typically have mean greater than median.
- Left-skewed distributions typically have mean less than median.
- Outliers can be detected using the IQR rule or z-scores.
- The IQR rule is generally more resistant to extreme values than the z-score method.
- Correlation does not imply causation.