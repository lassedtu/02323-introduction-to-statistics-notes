Correlation measures the strength and direction of the relationship between two variables.

It describes whether two variables tend to change together and how closely their relationship follows a straight line.

Correlation does not establish that one variable causes changes in another.

## Pearson Correlation Coefficient

The Pearson correlation coefficient, usually denoted by $r$, measures the strength and direction of a **linear relationship** between two numerical variables.

It is calculated by dividing the covariance by the product of the standard deviations.

$$
r=\frac{s_{XY}}{s_Xs_Y}
$$

Where:

- $r$ = Pearson correlation coefficient.
- $s_{XY}$ = sample covariance between X and Y.
- $s_X$ = sample standard deviation of X.
- $s_Y$ = sample standard deviation of Y.

An equivalent formula using individual observations is:

$$
r=
\frac{
\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})
}{
\sqrt{
\sum_{i=1}^{n}(x_i-\bar{x})^2
\sum_{i=1}^{n}(y_i-\bar{y})^2
}
}
$$

### Properties

- $-1\leq r\leq 1$.
- $r=1$ indicates a perfect positive linear relationship.
- $r=-1$ indicates a perfect negative linear relationship.
- $r=0$ indicates no linear relationship.
- Correlation is unitless.
- Correlation is unaffected by changes in measurement units.
- Correlation is symmetric: $r(X,Y)=r(Y,X)$.

Pearson correlation only measures linear relationships. Two variables can have a strong nonlinear relationship while having a correlation close to zero.

## Interpretation of Correlation Strength and Direction

The sign indicates the direction of the relationship, while the absolute value indicates its strength.

| Correlation | Interpretation |
|---|---|
| $r=1$ | Perfect positive linear correlation. |
| $0.7\leq r<1$ | Strong positive correlation. |
| $0.3\leq r<0.7$ | Moderate positive correlation. |
| $0<r<0.3$ | Weak positive correlation. |
| $r=0$ | No linear correlation. |
| $-0.3<r<0$ | Weak negative correlation. |
| $-0.7<r\leq -0.3$ | Moderate negative correlation. |
| $-1<r\leq -0.7$ | Strong negative correlation. |
| $r=-1$ | Perfect negative linear correlation. |

These strength categories are only general guidelines. The interpretation depends on the subject and context.

### Positive Correlation

A positive correlation means that larger values of X tend to be associated with larger values of Y.

Example:

- More hours studied are associated with higher exam scores.
- Higher temperatures are associated with higher ice cream sales.

### Negative Correlation

A negative correlation means that larger values of X tend to be associated with smaller values of Y.

Example:

- Higher product prices may be associated with fewer sales.
- Higher vehicle speed may be associated with shorter travel time over a fixed distance.

### No Linear Correlation

A correlation close to zero indicates little or no linear relationship.

However, this does not mean that the variables are completely unrelated.

A nonlinear relationship may still exist.

## Correlation vs Causation

**Correlation** means that two variables are statistically associated.

**Causation** means that a change in one variable directly produces a change in another.

Correlation alone cannot establish causation.

### Example

Suppose ice cream sales and the number of drownings both increase during summer.

They have a positive correlation, but buying ice cream does not cause drowning.

A third variable, temperature, influences both:

- Higher temperatures increase ice cream consumption.
- Higher temperatures increase swimming activity, which can increase drowning incidents.

Temperature is a **confounding variable**.

### Possible Explanations for Correlation

When two variables are correlated, several explanations are possible:

1. X causes Y.
2. Y causes X.
3. A third variable causes changes in both X and Y.
4. The relationship is coincidental.

To establish causation, statistical association alone is insufficient. Controlled experiments and appropriate study designs can provide stronger evidence.

## Correlation Matrix

A correlation matrix displays the Pearson correlation coefficients between multiple numerical variables.

For variables X, Y and Z, the matrix has the form:

$$
R=
\begin{bmatrix}
1 & r_{XY} & r_{XZ}\\
r_{YX} & 1 & r_{YZ}\\
r_{ZX} & r_{ZY} & 1
\end{bmatrix}
$$

### Properties

- The diagonal always contains 1 because each variable is perfectly correlated with itself.
- The matrix is symmetric.
- Every value is between -1 and 1.
- Positive values indicate positive linear relationships.
- Negative values indicate negative linear relationships.
- Values close to zero indicate weak linear relationships.

### Example

| | Study hours | Exam score | Sleep hours |
|---|---:|---:|---:|
| Study hours | 1.00 | 0.85 | 0.20 |
| Exam score | 0.85 | 1.00 | 0.15 |
| Sleep hours | 0.20 | 0.15 | 1.00 |

Interpretation:

- Study hours and exam scores have a strong positive correlation (0.85).
- Study hours and sleep hours have a weak positive correlation (0.20).
- Exam scores and sleep hours have a weak positive correlation (0.15).

The matrix makes it easy to identify relationships between many variables at once.

## Python Calculations

### Pearson Correlation

```python
import numpy as np
import scipy.stats as stats

x = np.array([1, 2, 3, 4, 5])
y = np.array([2, 4, 5, 4, 6])

# Pearson correlation coefficient
r = stats.pearsonr(x, y)

# Correlation coefficient
r.statistic

# P-value for testing zero population correlation
r.pvalue
```

`stats.pearsonr()` returns both the correlation coefficient and a p-value.

The p-value tests the null hypothesis that the population Pearson correlation is zero.

A small p-value provides evidence of a non-zero population linear correlation, assuming the test's conditions are satisfied.

### NumPy

```python
# Correlation matrix
np.corrcoef(x, y)

# Extract correlation between x and y
np.corrcoef(x, y)[0, 1]
```

`np.corrcoef()` returns a correlation matrix.

### Pandas

```python
import pandas as pd

df = pd.DataFrame({
    "x": x,
    "y": y
})

# Correlation between two columns
df["x"].corr(df["y"])

# Full correlation matrix
df.corr()
```

Pandas calculates Pearson correlation by default.

### Correlation Heatmap

```python
import seaborn as sns
import matplotlib.pyplot as plt

correlation_matrix = df.corr()

sns.heatmap(
    correlation_matrix,
    annot=True,
    cmap="coolwarm",
    vmin=-1,
    vmax=1
)

plt.show()
```

A heatmap provides a visual representation of the correlation matrix.

## Important Limitations

### Outliers

Pearson correlation is sensitive to outliers.

A single extreme observation can substantially increase or decrease the correlation coefficient.

Always inspect a scatter plot when interpreting correlation.

### Nonlinear Relationships

Pearson correlation measures linear relationships.

A correlation close to zero does not rule out a strong nonlinear relationship.

### Restricted Range

If observations cover only a narrow range of values, the measured correlation may be weaker than the relationship across the full population.

### Spurious Correlation

Two variables may appear correlated without having a meaningful relationship.

This can happen because of coincidence, trends over time or confounding variables.

## Exam Notes

- Pearson's correlation coefficient measures the strength and direction of a linear relationship.
- Its value is always between -1 and 1.
- Positive correlation means variables tend to increase together.
- Negative correlation means one variable tends to decrease as the other increases.
- A correlation of zero does not necessarily mean no relationship.
- Correlation does not imply causation.
- A confounding variable can influence both correlated variables.
- A correlation matrix displays relationships between multiple variables.
- Correlation matrices are symmetric and have 1 on the diagonal.
- Pearson correlation is sensitive to outliers.
- Pearson correlation measures linear relationships, not arbitrary nonlinear relationships.
- `stats.pearsonr(x, y)` returns the coefficient and p-value.
- `np.corrcoef(x, y)` returns a correlation matrix.
- `df.corr()` calculates a correlation matrix for numerical DataFrame columns.