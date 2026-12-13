Multiple linear regression extends simple linear regression to several independent variables. It describes how a dependent variable is related to each predictor while the other predictors are held constant.

## Main Concepts

### Multiple Independent Variables

A dependent variable is usually influenced by more than one factor. Including several predictors in the same model makes it possible to:

- Explain more of the variation in the dependent variable.
- Estimate the effect of one predictor while adjusting for the others.
- Reduce bias from confounding variables.
- Make more accurate predictions.

### Regression Model Formulation

$$
Y_i=\beta_0+\beta_1x_{i,1}+\beta_2x_{i,2}+\cdots+\beta_px_{i,p}+\varepsilon_i, \qquad \varepsilon_i\sim N(0,\sigma^2)
$$

Where:
- $Y_i$: Dependent variable for observation `i`.
- $x_{i,j}$: Value of predictor `j` for observation `i`.
- $\beta_0$: Intercept.
- $\beta_j$: Coefficient of predictor `j`.
- $\varepsilon_i$: Independent, normally distributed errors with constant variance.
- `p`: Number of predictors.

The model has $p+1$ regression coefficients and one variance parameter.

The fitted model is:

$$
\hat{y}=\hat{\beta}_0+\hat{\beta}_1x_1+\cdots+\hat{\beta}_px_p
$$

The coefficients are estimated by least squares, which minimises:

$$
RSS=\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
$$

### Degrees of Freedom

$$
\nu=n-(p+1)
$$

The residual standard error is:

$$
\hat{\sigma}=\sqrt{\frac{RSS}{n-(p+1)}}
$$

## Interpreting Coefficients

A coefficient $\hat{\beta}_j$ is the expected change in $Y$ when $x_j$ increases by one unit, **while all other predictors are held constant**.

- The interpretation is conditional on the other predictors in the model.
- The coefficient of a predictor can change, and even change sign, when other predictors are added or removed.
- The intercept is the expected value of $Y$ when all predictors are zero.

A coefficient in a multiple regression is generally different from the slope in a simple regression with the same predictor, because the simple regression does not adjust for the other variables.

## Categorical Predictors

### Dummy Variables

A categorical variable cannot be entered directly into the regression equation. It is represented by **dummy variables**, which take the values `0` and `1`.

For a variable with two categories:

$$
x=\begin{cases}1 & \text{if the observation belongs to the category}\\0 & \text{otherwise}\end{cases}
$$

The coefficient of the dummy variable is the expected difference in $Y$ between the two categories, with the other predictors held constant.

### Several Categories

A categorical variable with `k` categories requires $k-1$ dummy variables. The category without a dummy variable is the **reference category**.

For locations A, B and C, with A as the reference:

| Location | $x_B$ | $x_C$ |
|---|:---:|:---:|
| A | 0 | 0 |
| B | 1 | 0 |
| C | 0 | 1 |

$$
Y=\beta_0+\beta_Bx_B+\beta_Cx_C+\cdots+\varepsilon
$$

Interpretation:
- $\beta_0$ belongs to the reference category A.
- $\beta_B$ is the expected difference between B and A.
- $\beta_C$ is the expected difference between C and A.
- The difference between B and C is $\beta_B-\beta_C$.

Each coefficient compares a category with the reference category, not with the overall mean. Using `k` dummy variables together with an intercept is not possible, because the dummies would sum to one for every observation.

In `statsmodels`, the reference category is the first in alphabetical order, and the remaining categories are shown as `C(location)[T.B]`.

A model with one numerical and one categorical predictor describes parallel lines: one line per category with the same slope and different intercepts.

### Interaction Terms

An **interaction** means that the effect of one predictor depends on the value of another predictor.

$$
Y=\beta_0+\beta_1x_1+\beta_2x_2+\beta_3x_1x_2+\varepsilon
$$

The effect of a one-unit increase in $x_1$ is then:

$$
\beta_1+\beta_3x_2
$$

With a numerical predictor $x_1$ and a dummy variable $x_2$:

| Group | Intercept | Slope |
|---|---|---|
| $x_2=0$ | $\beta_0$ | $\beta_1$ |
| $x_2=1$ | $\beta_0+\beta_2$ | $\beta_1+\beta_3$ |

The interaction coefficient $\beta_3$ is the difference in slopes between the two groups. Without the interaction term, the lines are parallel.

When an interaction is included, the coefficients $\beta_1$ and $\beta_2$ can no longer be interpreted as general effects. $\beta_1$ is the effect of $x_1$ only when $x_2=0$.

## Inference

### Tests of Individual Coefficients

$$
H_0:\beta_j=0, \qquad t_{obs}=\frac{\hat{\beta}_j}{SE(\hat{\beta}_j)}\sim t(n-(p+1))
$$

This tests whether predictor `j` contributes to the model **given that the other predictors are included**.

### Confidence Intervals

$$
\hat{\beta}_j\pm t_{1-\alpha/2}(n-(p+1))\cdot SE(\hat{\beta}_j)
$$

### Overall F-Test

$$
H_0:\beta_1=\beta_2=\cdots=\beta_p=0, \qquad H_1:\text{at least one } \beta_j\neq 0
$$

$$
F_{obs}=\frac{(TSS-RSS)/p}{RSS/(n-(p+1))}\sim F(p,\ n-(p+1))
$$

A significant F-test means that at least one predictor is useful. Unlike in simple regression, the F-test is not equivalent to any single t-test.

## Adjusted R-Squared

$R^2$ never decreases when a predictor is added, so it cannot be used to choose between models of different sizes.

$$
R^2_{adj}=1-(1-R^2)\frac{n-1}{n-p-1}
$$

The adjusted $R^2$ increases only if the new predictor reduces the residual variance $\hat{\sigma}^2$. It is used to compare models with different numbers of predictors.

## Multicollinearity

**Multicollinearity** occurs when predictors are strongly correlated with each other. The model then has difficulty separating their individual effects.

Symptoms:
- Large standard errors and wide confidence intervals for the affected coefficients.
- Coefficients with unexpected signs or magnitudes.
- Coefficients that change substantially when a predictor is added or removed.
- A significant overall F-test although no individual t-test is significant.

Consequences:
- Individual coefficients are unreliable and difficult to interpret.
- Predictions and $R^2$ are generally not harmed.

Detection and remedies:
- Inspect the correlation matrix of the predictors.
- Remove one of the strongly correlated predictors, or combine them.

## Model Comparison

### Backward Selection

A common procedure for simplifying a model:

1. Fit the model with all candidate predictors.
2. Identify the predictor with the largest p-value.
3. If this p-value is above the significance level, remove the predictor and refit the model.
4. Repeat until all remaining predictors are significant.

Only **one** predictor is removed at a time, because the p-values of the remaining predictors change when the model is refitted.

### Comparing Nested Models

Two models are nested when the smaller model is a special case of the larger model. They are compared with an F-test:

$$
F_{obs}=\frac{(RSS_{small}-RSS_{large})/(p_{large}-p_{small})}{RSS_{large}/(n-p_{large}-1)}
$$

A small p-value means that the additional predictors improve the model significantly. This test is required for a categorical predictor with more than two categories, since it tests all of its dummy variables together.

### Criteria

| Criterion | Preferred model |
|---|---|
| Adjusted $R^2$ | Highest value |
| Residual standard error | Lowest value |
| AIC, BIC | Lowest value |
| Individual p-values | All predictors significant |
| Residual plots | No violation of assumptions |

A simpler model is preferred when it performs almost as well as a more complex model.

## Assumptions

The assumptions are the same as in simple linear regression:

1. Linearity in each predictor.
2. Independent errors.
3. Constant variance.
4. Normally distributed errors.

They are checked with a plot of residuals against fitted values, residuals against each predictor, and a QQ-plot of the residuals.

## Worked Example

The price of 30 houses (in 1000 DKK) is modelled as a function of size in m², age in years and location (A, B or C).

```
==============================================================================
Dep. Variable:                  price   R-squared:                       0.970
Model:                            OLS   Adj. R-squared:                  0.965
No. Observations:                  30   F-statistic:                     200.0
Df Residuals:                      25   Prob (F-statistic):           1.37e-18
Df Model:                           4
====================================================================================
                       coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------------
Intercept           41.4104     14.578      2.841      0.009      11.387      71.434
C(location)[T.B]    44.8811      7.514      5.973      0.000      29.406      60.356
C(location)[T.C]   -16.8891      7.586     -2.226      0.035     -32.513      -1.265
size                 2.9707      0.113     26.232      0.000       2.737       3.204
age                 -1.2020      0.281     -4.280      0.000      -1.780      -0.624
====================================================================================
```

**Fitted model:**

$$
\widehat{\text{price}}=41.41+44.88x_B-16.89x_C+2.97\cdot\text{size}-1.20\cdot\text{age}
$$

**Number of parameters:** There are $p=4$ predictors (two dummy variables, size and age), so the degrees of freedom are $30-5=25$.

**Interpretation:**
- **Size:** Each additional m² is associated with an expected price increase of 2.97 thousand DKK, for houses of the same age and location.
- **Age:** Each additional year is associated with an expected price decrease of 1.20 thousand DKK, for houses of the same size and location.
- **Location B:** A house in location B is expected to cost 44.88 thousand DKK more than a house of the same size and age in location A.
- **Location C:** A house in location C is expected to cost 16.89 thousand DKK less than a comparable house in location A.
- **B compared with C:** $44.88-(-16.89)=61.77$ thousand DKK.

**Test of age:**

$$
t_{obs}=\frac{-1.2020}{0.281}=-4.28, \qquad p<0.0005
$$

Age is significant given that size and location are in the model.

**Confidence interval for size**, with $t_{0.975}(25)=2.060$:

$$
2.9707\pm 2.060\cdot 0.113=[2.74,\ 3.20]
$$

**Prediction** for a house of 100 m², 10 years old, in location B:

$$
\widehat{\text{price}}=41.41+44.88+2.9707\cdot 100-1.2020\cdot 10=371.3
$$

**Model comparison:** A model without location has $R^2=0.885$ and $R^2_{adj}=0.877$. The model with location has $R^2_{adj}=0.965$, and the F-test comparing the two models gives $F=34.9$ with $p<0.001$. Location improves the model significantly.

## Python Reference

```python
import pandas as pd
import statsmodels.api as sm
import statsmodels.formula.api as smf

# Several numerical predictors
model = smf.ols("price ~ size + age", data=df).fit()

# Categorical predictor
model = smf.ols("price ~ size + age + C(location)", data=df).fit()

print(model.summary())
```

### Formula Syntax

| Formula | Model |
|---|---|
| `y ~ x1 + x2` | Two predictors |
| `y ~ x1 + C(group)` | Numerical and categorical predictor |
| `y ~ x1 * x2` | Both predictors and their interaction |
| `y ~ x1 + x2 + x1:x2` | Same as `x1 * x2` |
| `y ~ x1:x2` | Interaction term only |
| `y ~ x1 + I(x1**2)` | Quadratic term |
| `y ~ np.log(x1)` | Transformed predictor |
| `y ~ x1 - 1` | No intercept |

`C()` forces a variable to be treated as categorical. It is required when categories are coded as numbers. String columns are treated as categorical automatically.

### Choosing the Reference Category

```python
smf.ols("price ~ size + C(location, Treatment(reference='B'))", data=df).fit()
```

### Predictions

```python
new_data = pd.DataFrame({
    "size": [100],
    "age": [10],
    "location": ["B"]
})

model.predict(new_data)

# With confidence and prediction intervals
model.get_prediction(new_data).summary_frame(alpha=0.05)
```

### Comparing Nested Models

```python
small = smf.ols("price ~ size + age", data=df).fit()
large = smf.ols("price ~ size + age + C(location)", data=df).fit()

sm.stats.anova_lm(small, large)
```

### Checking Multicollinearity

```python
df[["size", "age"]].corr()
```

## Exam Notes

- Model: $Y_i=\beta_0+\beta_1x_{i,1}+\cdots+\beta_px_{i,p}+\varepsilon_i$.
- Each coefficient is the expected change in $Y$ per unit change in that predictor, holding the others constant.
- Degrees of freedom: $n-(p+1)$, where $p+1$ is the number of coefficients including the intercept.
- A categorical variable with `k` categories uses $k-1$ dummy variables.
- A dummy coefficient is the difference from the reference category.
- The reference category is the one that does not appear in the output.
- An interaction term means that the effect of one predictor depends on another.
- Each t-test examines one predictor given all the others in the model.
- The F-test examines whether at least one predictor is useful.
- Use adjusted $R^2$, not $R^2$, to compare models with different numbers of predictors.
- Multicollinearity inflates standard errors and makes coefficients unstable.
- In backward selection, remove one predictor at a time, starting with the largest p-value.
- The number of observations equals `Df Residuals + Df Model + 1`.
