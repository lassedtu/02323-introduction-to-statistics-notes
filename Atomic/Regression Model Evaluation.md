After a regression model has been fitted, it must be evaluated. This involves measuring how well the model explains the data and checking whether the model assumptions are satisfied.

## Main Concepts

### Decomposition of Variation

The total variation in the dependent variable is divided into a part explained by the model and a part that is unexplained:

$$
TSS=ESS+RSS
$$

| Quantity | Name | Formula | Measures |
|---|---|---|---|
| $TSS$ | Total sum of squares | $$\sum(y_i-\bar{y})^2$$ | Total variation in $y$ |
| $ESS$ | Explained sum of squares | $$\sum(\hat{y}_i-\bar{y})^2$$ | Variation explained by the model |
| $RSS$ | Residual sum of squares | $$\sum(y_i-\hat{y}_i)^2$$ | Variation not explained by the model |

Alternative names are common: $TSS$ is also written $SST$, and $RSS$ is also written $SSE$ (sum of squared errors).

### Total Sum of Squares (TSS)

$$
TSS=\sum_{i=1}^{n}(y_i-\bar{y})^2=(n-1)s_y^2
$$

This is the residual sum of squares of a model that contains only an intercept and predicts $\bar{y}$ for every observation.

### Residual Sum of Squares (RSS)

$$
RSS=\sum_{i=1}^{n}(y_i-\hat{y}_i)^2=\sum_{i=1}^{n}e_i^2
$$

A smaller RSS means that the fitted values are closer to the observations. RSS depends on the unit of $y$ and on the number of observations, so it cannot be compared across datasets.

## Mathematical Formulas

### R-Squared

The **coefficient of determination** is the proportion of the total variation in $y$ that is explained by the model:

$$
R^2=1-\frac{RSS}{TSS}=\frac{ESS}{TSS}
$$

Properties:
- $0\leq R^2\leq 1$.
- $R^2=1$: all observations lie exactly on the fitted line.
- $R^2=0$: the model explains nothing beyond the mean of $y$.
- $R^2$ has no unit.

In **simple** linear regression, $R^2$ is the square of the correlation coefficient:

$$
R^2=r^2
$$

The sign of $r$ is the sign of the slope: $r=\pm\sqrt{R^2}$.

Interpretation: "$R^2=0.85$ means that 85% of the variation in $y$ is explained by the linear relationship with $x$."

### Adjusted R-Squared

$R^2$ never decreases when a predictor is added, even if the predictor is irrelevant. The adjusted $R^2$ penalises the number of parameters:

$$
R^2_{adj}=1-\frac{RSS/(n-p-1)}{TSS/(n-1)}=1-(1-R^2)\frac{n-1}{n-p-1}
$$

Where `p` is the number of predictors, excluding the intercept.

Properties:
- $R^2_{adj}\leq R^2$.
- It can decrease when an unhelpful predictor is added.
- It is used to compare models with different numbers of predictors.
- It does not have the direct "proportion of variation explained" interpretation.

### Residual Standard Error

The residual standard error estimates the standard deviation $\sigma$ of the errors:

$$
\hat{\sigma}=\sqrt{\frac{RSS}{n-p-1}}
$$

For simple linear regression, $p=1$ and the divisor is $n-2$.

Properties:
- It has the same unit as $y$.
- It describes the typical distance between an observation and the fitted line.
- By the empirical rule, roughly 95% of the observations lie within $\pm 2\hat{\sigma}$ of the line.
- $\hat{\sigma}^2$ is also called the mean squared error, $MSE$.

### Summary of Measures

| Measure | Formula | Good value | Unit |
|---|---|---|---|
| $RSS$ | $\sum e_i^2$ | Small | Unit of $y$ squared |
| $R^2$ | $1-RSS/TSS$ | Close to `1` | None |
| $R^2_{adj}$ | $1-(1-R^2)\frac{n-1}{n-p-1}$ | Close to `1` | None |
| $\hat{\sigma}$ | $\sqrt{RSS/(n-p-1)}$ | Small | Unit of $y$ |

A high $R^2$ does not show that the model is correct. A curved relationship can have a high $R^2$ while violating the linearity assumption. Conversely, a low $R^2$ does not make a model useless: the slope can still be clearly significant.

## Regression Assumptions

The model is:

$$
Y_i=\beta_0+\beta_1x_i+\varepsilon_i, \qquad \varepsilon_i\sim N(0,\sigma^2) \text{ and independent}
$$

| Assumption | Meaning | Checked with |
|---|---|---|
| Linearity | The mean of $Y$ is a linear function of $x$ | Residuals vs fitted values |
| Independence | The errors are independent of each other | Study design, residuals vs order |
| Homoscedasticity | The errors have constant variance | Residuals vs fitted values |
| Normality | The errors are normally distributed | QQ-plot of the residuals |

The assumptions concern the **errors**, which are assessed through the residuals. Neither $x$ nor $y$ itself needs to be normally distributed.

## Residual Plots

### Residuals vs Fitted Values

The residuals $e_i$ are plotted against the fitted values $\hat{y}_i$, or against $x$.

| Pattern | Interpretation |
|---|---|
| Random scatter around zero in a horizontal band | Assumptions are satisfied |
| Curved pattern, such as a U-shape | Non-linear relationship; linearity is violated |
| Funnel shape, spread increasing or decreasing | Non-constant variance; heteroscedasticity |
| Single point far from the others | Outlier |

A good residual plot shows no structure.

### Normality and Homoscedasticity

**Normality** is assessed with a QQ-plot of the residuals.

| QQ-plot pattern | Interpretation |
|---|---|
| Points close to a straight line | Normality is reasonable |
| Curved, bending upwards at both ends or downwards at both ends | Skewed residuals |
| S-shape | Heavy or light tails |
| Isolated points far from the line | Outliers |

**Homoscedasticity** means that the spread of the residuals is the same for all fitted values. The opposite, **heteroscedasticity**, typically appears as a funnel in the residual plot.

### Consequences of Violations

| Violation | Consequence | Possible remedy |
|---|---|---|
| Non-linearity | Biased estimates and predictions | Transform a variable, add a squared term |
| Non-constant variance | Incorrect standard errors and p-values | Transform $y$, for example with the logarithm |
| Non-normal errors | Inaccurate inference for small samples | Transform $y$, use the bootstrap |
| Dependent errors | Standard errors too small | Use a model that accounts for the dependence |

A logarithmic transformation of $y$ often corrects both right-skewed residuals and increasing variance.

### Outliers and Influential Observations

- An **outlier** has a large residual: an unusual $y$ value for its $x$.
- A **high-leverage point** has an unusual $x$ value, far from $\bar{x}$.
- An **influential observation** changes the fitted line substantially when it is removed. High-leverage points that do not follow the pattern are influential.

## Worked Example

For the data $x=(1,2,3,4,5)$ and $y=(2.1,3.9,6.2,7.8,10.1)$, the fitted line is $\hat{y}=0.05+1.99x$.

**Total sum of squares**, with $\bar{y}=6.02$:

$$
TSS=(-3.92)^2+(-2.12)^2+0.18^2+1.78^2+4.08^2=39.708
$$

**Residual sum of squares:**

$$
RSS=0.107
$$

**Explained sum of squares:**

$$
ESS=39.708-0.107=39.601
$$

**R-squared:**

$$
R^2=1-\frac{0.107}{39.708}=0.9973
$$

99.7% of the variation in $y$ is explained by the linear relationship with $x$.

**Correlation:**

$$
r=+\sqrt{0.9973}=0.9987
$$

The sign is positive because the slope is positive.

**Adjusted R-squared:**

$$
R^2_{adj}=1-(1-0.9973)\cdot\frac{4}{3}=0.9964
$$

**Residual standard error:**

$$
\hat{\sigma}=\sqrt{\frac{0.107}{3}}=0.189
$$

## Python Reference

```python
import numpy as np
import pandas as pd
import statsmodels.formula.api as smf

df = pd.DataFrame({
    "x": [1, 2, 3, 4, 5],
    "y": [2.1, 3.9, 6.2, 7.8, 10.1]
})

model = smf.ols("y ~ x", data=df).fit()

model.rsquared         # R-squared
model.rsquared_adj     # Adjusted R-squared
model.ssr              # Residual sum of squares (RSS)
model.ess              # Explained sum of squares
model.centered_tss     # Total sum of squares (TSS)
model.mse_resid        # Estimated error variance
np.sqrt(model.mse_resid)  # Residual standard error
model.df_resid         # Residual degrees of freedom
```

**Important:** In `statsmodels`, `ssr` means "sum of squared residuals", which is RSS. `ess` is the explained sum of squares.

### Manual Calculation

```python
y = df["y"]
fitted = model.fittedvalues
residuals = model.resid

rss = np.sum(residuals**2)
tss = np.sum((y - y.mean()) ** 2)

r_squared = 1 - rss / tss

n, p = len(y), 1
r_squared_adj = 1 - (1 - r_squared) * (n - 1) / (n - p - 1)
sigma_hat = np.sqrt(rss / (n - p - 1))
```

### Residual Plots

```python
import matplotlib.pyplot as plt
import statsmodels.api as sm

# Residuals vs fitted values
plt.scatter(model.fittedvalues, model.resid)
plt.axhline(0, linestyle="--")
plt.xlabel("Fitted values")
plt.ylabel("Residuals")
plt.show()

# QQ-plot of the residuals
sm.qqplot(model.resid, line="q")
plt.show()
```

## Exam Notes

- $TSS=ESS+RSS$.
- $R^2=1-RSS/TSS$ is the proportion of variation in $y$ explained by the model.
- In simple linear regression, $R^2=r^2$, and $r$ has the same sign as the slope.
- $R^2$ never decreases when predictors are added; adjusted $R^2$ can decrease.
- Use adjusted $R^2$ to compare models with different numbers of predictors.
- Residual standard error: $\hat{\sigma}=\sqrt{RSS/(n-p-1)}$, in the unit of $y$.
- The assumptions are linearity, independence, constant variance and normality of the errors.
- Residuals vs fitted values: check linearity and constant variance.
- QQ-plot of residuals: check normality.
- A curved residual plot indicates non-linearity; a funnel shape indicates non-constant variance.
- A high $R^2$ does not prove that the assumptions hold.
- The normality assumption concerns the residuals, not $x$ or $y$.
