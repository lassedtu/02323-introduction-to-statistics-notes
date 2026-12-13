One-way analysis of variance (ANOVA) tests whether the means of three or more independent groups are equal. It extends the two-sample t-test to several groups.

## Main Concepts

### Comparing Multiple Population Means

The data consist of a numerical dependent variable and one categorical variable, the **factor**, which divides the observations into `k` groups. The groups are also called treatments or levels.

Carrying out a t-test for every pair of groups increases the risk of a Type I error. With `k` groups there are $k(k-1)/2$ pairs, and with 5 groups and 10 tests at the 5% level, the probability of at least one false rejection is about 40%. ANOVA tests all means with a single test at the chosen significance level.

### Model

$$
Y_{ij}=\mu+\alpha_i+\varepsilon_{ij}, \qquad \varepsilon_{ij}\sim N(0,\sigma^2)
$$

Where:
- $Y_{ij}$: Observation `j` in group `i`.
- $\mu$: Overall mean.
- $\alpha_i$: Effect of group `i`, the deviation of the group mean from the overall mean.
- $\mu_i=\mu+\alpha_i$: Mean of group `i`.
- $\varepsilon_{ij}$: Independent, normally distributed errors with the same variance in all groups.

Notation:
- `k`: Number of groups.
- $n_i$: Number of observations in group `i`.
- $n=n_1+\cdots+n_k$: Total number of observations.
- $\bar{y}_i$: Mean of group `i`.
- $\bar{y}$: Overall mean of all observations.

### Null and Alternative Hypotheses

$$
H_0:\mu_1=\mu_2=\cdots=\mu_k
$$

$$
H_1:\text{at least one mean differs from the others}
$$

Equivalently, $H_0:\alpha_1=\alpha_2=\cdots=\alpha_k=0$.

The alternative hypothesis is **not** that all means are different. It only states that they are not all equal.

### Between-Group and Within-Group Variation

ANOVA compares two sources of variation:

| Source | Describes | Sum of squares |
|---|---|---|
| Between groups | Differences between the group means | $SS(Tr)$ |
| Within groups | Variation of observations around their own group mean | $SSE$ |

- If $H_0$ is true, the group means differ only because of random variation, and the between-group variation is comparable to the within-group variation.
- If $H_0$ is false, the between-group variation is larger than can be explained by the within-group variation.

Although the hypotheses concern means, the test works by comparing variances, hence the name analysis of variance.

## Mathematical Formulas

### Decomposition of the Total Variation

$$
SST=SS(Tr)+SSE
$$

**Total sum of squares:**

$$
SST=\sum_{i=1}^{k}\sum_{j=1}^{n_i}(y_{ij}-\bar{y})^2
$$

**Treatment (between-group) sum of squares:**

$$
SS(Tr)=\sum_{i=1}^{k}n_i(\bar{y}_i-\bar{y})^2
$$

**Error (within-group) sum of squares:**

$$
SSE=\sum_{i=1}^{k}\sum_{j=1}^{n_i}(y_{ij}-\bar{y}_i)^2=\sum_{i=1}^{k}(n_i-1)s_i^2
$$

### Degrees of Freedom

| Source | Degrees of freedom |
|---|---|
| Treatment | $k-1$ |
| Error | $n-k$ |
| Total | $n-1$ |

The degrees of freedom add up: $(k-1)+(n-k)=n-1$.

### Mean Squares

$$
MS(Tr)=\frac{SS(Tr)}{k-1}, \qquad MSE=\frac{SSE}{n-k}
$$

$MSE$ is the pooled estimate of the common variance $\sigma^2$:

$$
\hat{\sigma}^2=MSE
$$

### F-Statistic

$$
F_{obs}=\frac{MS(Tr)}{MSE}
$$

Under $H_0$:

$$
F\sim F(k-1,\ n-k)
$$

### P-Values

The test is always upper-tailed:

$$
p=P(F>F_{obs})
$$

Reject $H_0$ when $p<\alpha$, or equivalently when $F_{obs}>F_{1-\alpha}(k-1,n-k)$.

### ANOVA Table

| Source | DF | Sum of squares | Mean square | F | P-value |
|---|---|---|---|---|---|
| Treatment | $k-1$ | $SS(Tr)$ | $MS(Tr)=\dfrac{SS(Tr)}{k-1}$ | $\dfrac{MS(Tr)}{MSE}$ | $P(F>F_{obs})$ |
| Error | $n-k$ | $SSE$ | $MSE=\dfrac{SSE}{n-k}$ | | |
| Total | $n-1$ | $SST$ | | | |

## ANOVA Assumptions

1. **Independence:** The observations are independent, both within and between groups.
2. **Normality:** The observations in each group are normally distributed. Equivalently, the residuals are normal.
3. **Equal variances:** All groups have the same variance (homogeneity of variance).

### Checking the Assumptions

| Assumption | Check |
|---|---|
| Normality | QQ-plot of the residuals $y_{ij}-\bar{y}_i$ |
| Equal variances | Box plots by group; compare the group standard deviations |
| Independence | Study design |

- ANOVA is fairly robust to moderate departures from normality, particularly with large and equal group sizes.
- A rule of thumb for equal variances is that the largest group standard deviation should be less than twice the smallest.
- A logarithmic transformation can help when the spread increases with the mean.

## Relationship to Other Methods

- With $k=2$ groups, one-way ANOVA is equivalent to the pooled two-sample t-test, with $F_{obs}=t_{obs}^2$.
- One-way ANOVA is a linear regression model with the factor as a categorical predictor. The F-test of the ANOVA is the overall F-test of the regression.
- $R^2=SS(Tr)/SST$ is the proportion of the variation explained by the groups.

## Worked Example

Three methods are compared, with five observations for each method.

| Method | Observations | Mean $\bar{y}_i$ |
|---|---|---:|
| A | 5, 6, 7, 6, 6 | 6 |
| B | 8, 9, 7, 8, 8 | 8 |
| C | 6, 5, 7, 6, 6 | 6 |

$$
k=3, \qquad n=15, \qquad \bar{y}=\frac{30+40+30}{15}=6.667
$$

**Hypotheses:**

$$
H_0:\mu_A=\mu_B=\mu_C, \qquad H_1:\text{at least one mean differs}
$$

**Treatment sum of squares:**

$$
SS(Tr)=5(6-6.667)^2+5(8-6.667)^2+5(6-6.667)^2=2.222+8.889+2.222=13.33
$$

**Error sum of squares:**

$$
SSE=(1+0+1+0+0)+(0+1+1+0+0)+(0+1+1+0+0)=6
$$

**Total sum of squares:**

$$
SST=13.33+6=19.33
$$

**Mean squares:**

$$
MS(Tr)=\frac{13.33}{2}=6.667, \qquad MSE=\frac{6}{12}=0.5
$$

**F-statistic:**

$$
F_{obs}=\frac{6.667}{0.5}=13.33
$$

**ANOVA table:**

| Source | DF | Sum of squares | Mean square | F | P-value |
|---|---:|---:|---:|---:|---:|
| Treatment | 2 | 13.33 | 6.667 | 13.33 | 0.0009 |
| Error | 12 | 6.00 | 0.500 | | |
| Total | 14 | 19.33 | | | |

**Critical value:** $F_{0.95}(2,12)=3.885$.

**Conclusion:** Since $p=0.0009<0.05$, $H_0$ is rejected. There is strong evidence that at least one method has a different mean. The estimated common standard deviation is $\hat{\sigma}=\sqrt{0.5}=0.707$.

The ANOVA does not show which methods differ. This requires post-hoc comparisons, described in [[ANOVA Interpretation]].

## Python Reference

### `stats.f_oneway()`

```python
import scipy.stats as stats

a = [5, 6, 7, 6, 6]
b = [8, 9, 7, 8, 8]
c = [6, 5, 7, 6, 6]

result = stats.f_oneway(a, b, c)

result.statistic   # 13.33
result.pvalue      # 0.00089
```

Each group is passed as a separate argument. The function returns only the F-statistic and the p-value.

### `statsmodels` ANOVA Tables

```python
import pandas as pd
import statsmodels.api as sm
import statsmodels.formula.api as smf

df = pd.DataFrame({
    "value": a + b + c,
    "group": ["A"] * 5 + ["B"] * 5 + ["C"] * 5
})

model = smf.ols("value ~ C(group)", data=df).fit()

sm.stats.anova_lm(model)
```

Output:

```
            df     sum_sq   mean_sq          F    PR(>F)
C(group)   2.0  13.333333  6.666667  13.333333  0.000893
Residual  12.0   6.000000  0.500000        NaN       NaN
```

| Row or column | Meaning |
|---|---|
| `C(group)` | Treatment (between groups) |
| `Residual` | Error (within groups) |
| `df` | Degrees of freedom |
| `sum_sq` | Sum of squares |
| `mean_sq` | Mean square |
| `F` | F-statistic |
| `PR(>F)` | P-value |

The table does not include a total row. The total sum of squares is the sum of the `sum_sq` column.

### Manual Calculation

```python
import numpy as np

groups = [np.array(a), np.array(b), np.array(c)]

k = len(groups)
n = sum(len(g) for g in groups)
grand_mean = np.mean(np.concatenate(groups))

ss_tr = sum(len(g) * (g.mean() - grand_mean) ** 2 for g in groups)
sse = sum(np.sum((g - g.mean()) ** 2) for g in groups)

ms_tr = ss_tr / (k - 1)
mse = sse / (n - k)

f_obs = ms_tr / mse
p_value = stats.f.sf(f_obs, dfn=k - 1, dfd=n - k)
```

### Group Summaries and Plots

```python
import matplotlib.pyplot as plt

df.groupby("group")["value"].agg(["count", "mean", "std"])

df.boxplot(column="value", by="group")
plt.show()

# QQ-plot of the residuals
sm.qqplot(model.resid, line="q")
plt.show()
```

## Exam Notes

- One-way ANOVA compares the means of `k` groups with one test.
- $H_0$: all means are equal. $H_1$: at least one mean differs.
- $SST=SS(Tr)+SSE$.
- Degrees of freedom: $k-1$ for treatment, $n-k$ for error and $n-1$ in total.
- $MS=SS/DF$ and $F=MS(Tr)/MSE$.
- Under $H_0$, $F\sim F(k-1,n-k)$, and the test is upper-tailed.
- $MSE$ estimates the common variance $\sigma^2$.
- Assumptions: independence, normality and equal variances.
- A significant result does not show which groups differ.
- With two groups, ANOVA equals the pooled t-test: $F=t^2$.
- `n` is the total number of observations, not the number per group.
- `stats.f_oneway()` returns the F-statistic and p-value; `sm.stats.anova_lm()` returns the full table.
