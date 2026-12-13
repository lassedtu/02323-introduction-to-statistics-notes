Simple linear regression describes the relationship between two numerical variables with a straight line. It is used to quantify how one variable changes with another and to make predictions.

## Main Concepts

### Independent and Dependent Variables

| Variable | Symbol | Other names | Role |
|---|---|---|---|
| Dependent variable | $Y$ | Response, outcome | The variable to be explained or predicted |
| Independent variable | $x$ | Explanatory variable, predictor, regressor | The variable used to explain or predict |

The choice matters. Regressing $Y$ on $x$ gives a different line from regressing $x$ on $Y$. This is unlike correlation, which is symmetric.

### Linear Regression Model

The model assumes that each observation is the sum of a linear function of $x$ and a random error:

$$
Y_i=\beta_0+\beta_1x_i+\varepsilon_i, \qquad \varepsilon_i\sim N(0,\sigma^2)
$$

Where:
- $\beta_0$: Intercept, the expected value of $Y$ when $x=0$.
- $\beta_1$: Slope, the expected change in $Y$ when $x$ increases by one unit.
- $\varepsilon_i$: Random error, independent and normally distributed with mean `0` and constant variance $\sigma^2$.

The model has three unknown parameters: $\beta_0$, $\beta_1$ and $\sigma^2$.

The model states that the **mean** of $Y$ lies on a straight line:

$$
E(Y\mid x)=\beta_0+\beta_1x
$$

Individual observations vary around the line with standard deviation $\sigma$.

### Regression Equation

The estimated regression line is:

$$
\hat{y}=\hat{\beta}_0+\hat{\beta}_1x
$$

$\hat{y}$ is called the fitted or predicted value.

## Mathematical Formulas

### Least Squares Estimation

The estimates are chosen to minimise the **residual sum of squares**, the sum of the squared vertical distances from the observations to the line:

$$
RSS=\sum_{i=1}^{n}(y_i-\hat{y}_i)^2=\sum_{i=1}^{n}\left(y_i-(\hat{\beta}_0+\hat{\beta}_1x_i)\right)^2
$$

Define the sums:

$$
S_{xx}=\sum_{i=1}^{n}(x_i-\bar{x})^2, \qquad S_{xy}=\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})
$$

### Intercept and Slope

The least squares estimate of the slope is:

$$
\hat{\beta}_1=\frac{S_{xy}}{S_{xx}}=\frac{\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})}{\sum_{i=1}^{n}(x_i-\bar{x})^2}
$$

The least squares estimate of the intercept is:

$$
\hat{\beta}_0=\bar{y}-\hat{\beta}_1\bar{x}
$$

The regression line always passes through the point $(\bar{x},\bar{y})$.

### Relationship to Correlation

The slope can be expressed using the correlation coefficient and the standard deviations:

$$
\hat{\beta}_1=r\cdot\frac{s_y}{s_x}
$$

The slope and the correlation always have the same sign. A slope of zero corresponds to a correlation of zero.

### Residuals

A **residual** is the difference between an observed value and its fitted value:

$$
e_i=y_i-\hat{y}_i
$$

- A positive residual means the observation lies above the line.
- A negative residual means the observation lies below the line.
- The residuals from a least squares fit with an intercept always sum to zero.

The residuals are estimates of the unobserved errors $\varepsilon_i$, and are used to check the model assumptions.

### Estimate of the Error Variance

$$
\hat{\sigma}^2=\frac{RSS}{n-2}
$$

The divisor is $n-2$ because two parameters, $\beta_0$ and $\beta_1$, are estimated. $\hat{\sigma}$ is called the residual standard error.

### Predictions

The predicted value for a new value $x_{new}$ is found by inserting it into the regression equation:

$$
\hat{y}_{new}=\hat{\beta}_0+\hat{\beta}_1x_{new}
$$

This value is both the estimated mean of $Y$ at $x_{new}$ and the best prediction of a single new observation.

**Interpolation** is prediction within the range of the observed $x$ values. **Extrapolation** is prediction outside this range and is unreliable, because the linear relationship may not hold there.

## Interpretation of Regression Coefficients

### Slope

"When $x$ increases by one unit, $Y$ is expected to change by $\hat{\beta}_1$ units."

- The slope has the unit of $Y$ divided by the unit of $x$.
- A positive slope indicates an increasing relationship; a negative slope a decreasing relationship.
- A change of $\Delta x$ in $x$ corresponds to an expected change of $\hat{\beta}_1\cdot\Delta x$ in $Y$.
- The size of the slope depends on the measurement units and does not measure the strength of the relationship.

### Intercept

"When $x=0$, the expected value of $Y$ is $\hat{\beta}_0$."

- The intercept has the same unit as $Y$.
- It is only meaningful if $x=0$ is within, or close to, the range of the data.
- Otherwise it is only a mathematical constant that positions the line.

### Association, Not Causation

A regression coefficient describes an association. It can only be interpreted causally when the data come from a randomised experiment.

## Assumptions

1. **Linearity:** The mean of $Y$ is a linear function of $x$.
2. **Independence:** The errors are independent.
3. **Constant variance:** The errors have the same variance for all $x$ (homoscedasticity).
4. **Normality:** The errors are normally distributed.

See [[Regression Model Evaluation]] for how to check these assumptions.

## Worked Example

The following data show the relationship between $x$ and $y$.

| $x$ | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| $y$ | 2.1 | 3.9 | 6.2 | 7.8 | 10.1 |

**Means:**

$$
\bar{x}=3, \qquad \bar{y}=6.02
$$

**Sums:**

$$
S_{xx}=(-2)^2+(-1)^2+0^2+1^2+2^2=10
$$

$$
S_{xy}=(-2)(-3.92)+(-1)(-2.12)+0(0.18)+1(1.78)+2(4.08)=19.9
$$

**Slope and intercept:**

$$
\hat{\beta}_1=\frac{19.9}{10}=1.99, \qquad \hat{\beta}_0=6.02-1.99\cdot 3=0.05
$$

**Regression equation:**

$$
\hat{y}=0.05+1.99x
$$

**Fitted values and residuals:**

| $x$ | $y$ | $\hat{y}$ | $e=y-\hat{y}$ |
|---:|---:|---:|---:|
| 1 | 2.1 | 2.04 | 0.06 |
| 2 | 3.9 | 4.03 | -0.13 |
| 3 | 6.2 | 6.02 | 0.18 |
| 4 | 7.8 | 8.01 | -0.21 |
| 5 | 10.1 | 10.00 | 0.10 |

**Residual sum of squares and residual standard error:**

$$
RSS=0.06^2+0.13^2+0.18^2+0.21^2+0.10^2=0.107
$$

$$
\hat{\sigma}=\sqrt{\frac{0.107}{5-2}}=0.189
$$

**Interpretation:** When $x$ increases by one unit, $y$ is expected to increase by 1.99 units.

**Prediction at $x=4.5$:**

$$
\hat{y}=0.05+1.99\cdot 4.5=9.01
$$

## Python Reference

### `statsmodels`

```python
import pandas as pd
import statsmodels.formula.api as smf

df = pd.DataFrame({
    "x": [1, 2, 3, 4, 5],
    "y": [2.1, 3.9, 6.2, 7.8, 10.1]
})

# Fit the model: dependent variable ~ independent variable
model = smf.ols("y ~ x", data=df).fit()

# Estimated intercept and slope
model.params

# Fitted values and residuals
model.fittedvalues
model.resid

# Full summary
print(model.summary())
```

The formula `"y ~ x"` automatically includes an intercept.

### Predictions

```python
new_data = pd.DataFrame({"x": [4.5, 6]})

model.predict(new_data)
```

### SciPy

```python
import scipy.stats as stats

result = stats.linregress(df["x"], df["y"])

result.slope
result.intercept
result.rvalue      # Correlation coefficient
result.pvalue      # P-value for the slope
result.stderr      # Standard error of the slope
```

### Manual Calculation

```python
import numpy as np

x = df["x"].to_numpy()
y = df["y"].to_numpy()

s_xx = np.sum((x - x.mean()) ** 2)
s_xy = np.sum((x - x.mean()) * (y - y.mean()))

slope = s_xy / s_xx
intercept = y.mean() - slope * x.mean()

fitted = intercept + slope * x
residuals = y - fitted

rss = np.sum(residuals**2)
sigma_hat = np.sqrt(rss / (len(x) - 2))
```

### Plotting

```python
import matplotlib.pyplot as plt

plt.scatter(x, y)
plt.plot(x, fitted)
plt.xlabel("x")
plt.ylabel("y")
plt.show()
```

## Exam Notes

- Model: $Y_i=\beta_0+\beta_1x_i+\varepsilon_i$ with $\varepsilon_i\sim N(0,\sigma^2)$.
- Slope: $\hat{\beta}_1=S_{xy}/S_{xx}$.
- Intercept: $\hat{\beta}_0=\bar{y}-\hat{\beta}_1\bar{x}$.
- The line passes through $(\bar{x},\bar{y})$.
- The slope is the expected change in $Y$ for a one-unit increase in $x$.
- The intercept is the expected value of $Y$ at $x=0$.
- Residual: observed minus fitted, $e_i=y_i-\hat{y}_i$.
- Least squares minimises the sum of squared residuals.
- $\hat{\sigma}^2=RSS/(n-2)$, with $n-2$ degrees of freedom.
- $\hat{\beta}_1=r\cdot s_y/s_x$; the slope and the correlation have the same sign.
- Do not extrapolate beyond the range of the observed $x$ values.
- Regression describes association and does not by itself establish causation.
