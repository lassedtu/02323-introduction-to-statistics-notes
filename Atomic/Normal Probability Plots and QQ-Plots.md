## Purpose of a QQ-Plot

A quantile-quantile plot (QQ-plot) is a graphical method for comparing the quantiles of two distributions.

It is commonly used to determine whether a dataset follows a particular theoretical distribution, especially the normal distribution.

A **normal probability plot** is a QQ-plot that compares the observed data against the quantiles of a theoretical normal distribution.

If the data follows a normal distribution, the points should approximately form a straight line.

QQ-plots are useful for:

- Checking whether data is approximately normally distributed.
- Identifying skewness.
- Detecting heavy or light tails.
- Identifying potential outliers.
- Comparing two distributions.

## How a Normal QQ-Plot Works

A normal QQ-plot compares:

- Theoretical quantiles from a normal distribution on the x-axis.
- Observed sample quantiles on the y-axis.

The observed data is sorted and compared with the expected quantiles of a normal distribution.

If the sample follows a normal distribution, the observed quantiles should approximately match the theoretical quantiles.

This produces points close to a straight line.

The line does not necessarily have to pass through the origin or have a slope of 1. Its position and slope depend on the mean and standard deviation of the observed data.

## Identifying Normality

A dataset is approximately normally distributed when the points in its normal QQ-plot follow a straight line.

| QQ-plot pattern | Interpretation |
|---|---|
| Points approximately follow a straight line | Data is approximately normal. |
| Points show systematic curvature | Data is likely not normally distributed. |
| Points deviate strongly at the ends | Possible tail differences or outliers. |
| Individual points are far from the line | Possible outliers. |

Small deviations from a straight line are normal, especially for small samples.

A QQ-plot should be interpreted as a diagnostic tool rather than an exact test of normality.

## Interpreting Deviations from a Straight Line

The shape of the deviations can reveal how the observed distribution differs from a normal distribution.

### Right-Skewed Distribution

A right-skewed distribution has a longer tail towards larger values.

In a normal QQ-plot, the points typically bend upwards relative to the reference line in the upper tail.

This indicates that the largest observations are greater than expected under normality.

### Left-Skewed Distribution

A left-skewed distribution has a longer tail towards smaller values.

In a normal QQ-plot, the points typically bend downwards relative to the reference line in the lower tail.

This indicates that the smallest observations are lower than expected under normality.

### Heavy Tails

A distribution has heavy tails when it produces more extreme observations than a normal distribution.

In a normal QQ-plot, heavy tails typically produce:

- Lower-tail points below the reference line.
- Upper-tail points above the reference line.

The points bend away from the line at both ends.

This indicates that extreme observations occur more frequently than expected under normality.

### Light Tails

A distribution has light tails when it produces fewer extreme observations than a normal distribution.

In a normal QQ-plot, light tails typically produce:

- Lower-tail points above the reference line.
- Upper-tail points below the reference line.

The points bend towards the centre of the line at both ends.

## Summary of QQ-Plot Patterns

| Pattern | Interpretation |
|---|---|
| Straight line | Approximately normal distribution. |
| Upper tail bends upwards | Possible right-skewness. |
| Lower tail bends downwards | Possible left-skewness. |
| Both tails bend away from line | Heavy tails. |
| Both tails bend towards line | Light tails. |
| Isolated points far from line | Possible outliers. |

The exact appearance depends on the plotting convention and which distribution is used as the reference. Always interpret the overall pattern rather than relying on a single point.

## Python Reference

### Normal QQ-Plot Using SciPy

```python
import numpy as np
import scipy.stats as stats
import matplotlib.pyplot as plt

data = np.array([12, 15, 14, 16, 18, 17, 19, 20, 15, 16])

# Create normal QQ-plot
stats.probplot(data, dist="norm", plot=plt)

plt.title("Normal QQ-Plot")
plt.show()
```

`stats.probplot()` compares the sample quantiles with theoretical quantiles from the specified distribution.

- `dist="norm"` selects the normal distribution.
- `plot=plt` draws the QQ-plot.
- The reference line indicates the expected linear relationship.

### Using Statsmodels

```python
import statsmodels.api as sm
import matplotlib.pyplot as plt

sm.qqplot(data, line="45")

plt.title("Normal QQ-Plot")
plt.show()
```

`line="45"` adds a reference line with a slope of 1 and intercept of 0.

For data with a different mean and standard deviation, this line may not be the best fitted reference line. Another option is:

```python
sm.qqplot(data, line="s")
```

`line="s"` adjusts the reference line using the sample mean and standard deviation.

## Exam Notes

- A QQ-plot compares quantiles from two distributions.
- A normal QQ-plot compares observed sample quantiles against theoretical normal quantiles.
- Approximately straight points indicate approximate normality.
- Curvature indicates that the distribution differs from normality.
- Right-skewness typically produces an upward deviation in the upper tail.
- Left-skewness typically produces a downward deviation in the lower tail.
- Heavy tails bend away from the reference line at both ends.
- Light tails bend towards the reference line at both ends.
- Isolated points far from the line may indicate outliers.
- Small deviations do not necessarily mean the data is non-normal.
- `stats.probplot(data, dist="norm", plot=plt)` creates a normal QQ-plot.
- `sm.qqplot(data, line="s")` creates a normal QQ-plot with a fitted reference line.