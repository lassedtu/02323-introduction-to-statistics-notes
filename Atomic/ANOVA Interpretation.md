This note explains how to read and interpret an ANOVA table, what a significant result means, and how to identify which groups differ using post-hoc comparisons.

## Main Concepts

### Sum of Squares

A **sum of squares** measures variation as a sum of squared deviations.

| Sum of squares | Formula | Measures |
|---|---|---|
| $SST$ | $$\sum_i\sum_j(y_{ij}-\bar{y})^2$$ | Total variation in the data |
| $SS(Tr)$ | $$\sum_i n_i(\bar{y}_i-\bar{y})^2$$ | Variation between the group means |
| $SSE$ | $$\sum_i\sum_j(y_{ij}-\bar{y}_i)^2$$ | Variation within the groups |

$$
SST=SS(Tr)+SSE
$$

- A large $SS(Tr)$ relative to $SSE$ means that the groups explain much of the variation.
- $SSE$ can be calculated from the group standard deviations: $SSE=\sum(n_i-1)s_i^2$.
- $SST$ can be calculated from the overall standard deviation: $SST=(n-1)s_y^2$.

Sums of squares increase with the number of observations, so they cannot be compared directly.

### Mean Squares

A **mean square** is a sum of squares divided by its degrees of freedom. It is a variance estimate.

$$
MS(Tr)=\frac{SS(Tr)}{k-1}, \qquad MSE=\frac{SSE}{n-k}
$$

| Mean square | Estimates |
|---|---|
| $MSE$ | The common variance $\sigma^2$, whether or not $H_0$ is true |
| $MS(Tr)$ | $\sigma^2$ if $H_0$ is true; more than $\sigma^2$ if $H_0$ is false |

$MSE$ is a weighted average of the group variances:

$$
MSE=\frac{(n_1-1)s_1^2+\cdots+(n_k-1)s_k^2}{n-k}
$$

### F-Ratio

$$
F_{obs}=\frac{MS(Tr)}{MSE}=\frac{\text{variation between groups}}{\text{variation within groups}}
$$

| F-ratio | Interpretation |
|---|---|
| Close to `1` | The group means differ no more than expected from random variation |
| Much larger than `1` | The group means differ more than random variation can explain |

The F-ratio becomes larger when:
- The group means are further apart.
- The variation within the groups is smaller.
- The sample sizes are larger.

## Interpreting ANOVA Tables

### Structure

| Source | DF | SS | MS | F | P-value |
|---|---|---|---|---|---|
| Treatment | $k-1$ | $SS(Tr)$ | $MS(Tr)$ | $F_{obs}$ | $p$ |
| Error | $n-k$ | $SSE$ | $MSE$ | | |
| Total | $n-1$ | $SST$ | | | |

Other names for the rows:

| Row | Alternative names |
|---|---|
| Treatment | Between groups, factor, model, `C(group)` |
| Error | Within groups, residual |

### Relationships in the Table

These relationships are used to fill in missing values.

| Quantity | Calculation |
|---|---|
| Number of groups | $k=DF_{Tr}+1$ |
| Number of observations | $n=DF_{Total}+1=DF_{Tr}+DF_{Error}+1$ |
| Total sum of squares | $SST=SS(Tr)+SSE$ |
| Mean square | $MS=SS/DF$ |
| Sum of squares | $SS=MS\cdot DF$ |
| F-statistic | $F=MS(Tr)/MSE$ |
| Estimated standard deviation | $\hat{\sigma}=\sqrt{MSE}$ |
| Proportion of variation explained | $R^2=SS(Tr)/SST$ |
| P-value | $P(F>F_{obs})$ with $(k-1,\ n-k)$ degrees of freedom |

### Example

```
            df     sum_sq   mean_sq          F    PR(>F)
C(group)   2.0  13.333333  6.666667  13.333333  0.000893
Residual  12.0   6.000000  0.500000        NaN       NaN
```

Reading the table:

- **Groups:** $k=2+1=3$.
- **Observations:** $n=2+12+1=15$.
- **Mean squares:** $13.33/2=6.667$ and $6/12=0.5$.
- **F-statistic:** $6.667/0.5=13.33$.
- **P-value:** $0.0009<0.05$, so the null hypothesis of equal means is rejected.
- **Common standard deviation:** $\hat{\sigma}=\sqrt{0.5}=0.707$.
- **Total sum of squares:** $13.33+6=19.33$.
- **Variation explained:** $R^2=13.33/19.33=0.69$, so 69% of the variation is explained by the groups.

## What a Significant ANOVA Result Means

A significant F-test means that there is evidence that **at least one** group mean differs from the others.

It does **not** mean that:
- All group means are different from each other.
- A specific group is different.
- The differences are large or practically important.
- The factor causes the differences, unless the groups were assigned by randomisation.

A non-significant F-test means that there is not sufficient evidence of differences between the means. It does not prove that the means are equal.

## Post-Hoc Comparisons

After a significant ANOVA, **post-hoc comparisons** examine which groups differ. Each pair of groups is compared using the pooled variance estimate $MSE$ from the ANOVA.

### Pairwise Confidence Interval

$$
(\bar{y}_i-\bar{y}_j)\pm t_{1-\alpha/2}(n-k)\cdot\sqrt{MSE\left(\frac{1}{n_i}+\frac{1}{n_j}\right)}
$$

### Pairwise Test

$$
H_0:\mu_i=\mu_j, \qquad t_{obs}=\frac{\bar{y}_i-\bar{y}_j}{\sqrt{MSE\left(\dfrac{1}{n_i}+\dfrac{1}{n_j}\right)}}\sim t(n-k)
$$

The comparison differs from an ordinary two-sample t-test in two ways:
- The variance estimate is $MSE$, which uses the data from **all** groups.
- The degrees of freedom are $n-k$, not based on the two groups alone.

### Least Significant Difference

With equal group sizes `m`, two means are significantly different when their difference exceeds the least significant difference:

$$
LSD_{\alpha}=t_{1-\alpha/2}(n-k)\cdot\sqrt{\frac{2\cdot MSE}{m}}
$$

### Bonferroni Correction

With `k` groups there are:

$$
M=\frac{k(k-1)}{2}
$$

pairwise comparisons. To keep the overall probability of a Type I error at most $\alpha$, each comparison is carried out at the level:

$$
\alpha_{Bonferroni}=\frac{\alpha}{M}
$$

The quantile then becomes $t_{1-\alpha_{Bonferroni}/2}(n-k)$. Equivalently, each pairwise p-value is multiplied by `M` and compared with $\alpha$.

| Groups `k` | Comparisons `M` | Level for each at $\alpha=0.05$ |
|---:|---:|---:|
| 3 | 3 | 0.0167 |
| 4 | 6 | 0.0083 |
| 5 | 10 | 0.0050 |

The correction is not needed when only a few comparisons were planned before the data were examined.

### Example

For the three methods with means 6, 8 and 6, five observations per group, $MSE=0.5$ and 12 error degrees of freedom:

**Standard error of a difference:**

$$
\sqrt{0.5\left(\frac{1}{5}+\frac{1}{5}\right)}=0.447
$$

**Without correction**, with $t_{0.975}(12)=2.179$:

$$
LSD_{0.05}=2.179\cdot 0.447=0.97
$$

**With Bonferroni correction** for 3 comparisons, $\alpha_{Bonferroni}=0.05/3=0.0167$ and $t_{0.9917}(12)=2.779$:

$$
LSD=2.779\cdot 0.447=1.24
$$

| Comparison | Difference | Exceeds 1.24 | Conclusion |
|---|---:|:---:|---|
| B $-$ A | 2 | Yes | Significantly different |
| B $-$ C | 2 | Yes | Significantly different |
| A $-$ C | 0 | No | Not significantly different |

Method B has a significantly higher mean than methods A and C, while A and C cannot be distinguished.

**Confidence interval for B $-$ A** with Bonferroni correction:

$$
2\pm 1.24=[0.76,\ 3.24]
$$

## Limitations of ANOVA

- The F-test does not show which groups differ; post-hoc comparisons are required.
- The F-test does not show the size of the differences; examine the group means and confidence intervals.
- The method assumes normally distributed observations with equal variances in all groups.
- It is sensitive to outliers, because it is based on means and squared deviations.
- It requires independent observations and is not valid for repeated measurements on the same units without a different model.
- Unequal variances combined with unequal group sizes can give misleading p-values.
- Statistical significance does not imply practical importance.
- One-way ANOVA considers only one factor. Other variables that influence the response are not taken into account.

When the assumptions are not satisfied, alternatives include a transformation of the data or a non-parametric test such as the Kruskal-Wallis test.

## Python Reference

### ANOVA Table

```python
import numpy as np
import pandas as pd
import scipy.stats as stats
import statsmodels.api as sm
import statsmodels.formula.api as smf

model = smf.ols("value ~ C(group)", data=df).fit()
table = sm.stats.anova_lm(model)

mse = table.loc["Residual", "mean_sq"]
df_error = table.loc["Residual", "df"]
```

### Manual Post-Hoc Comparison

```python
means = df.groupby("group")["value"].mean()
counts = df.groupby("group")["value"].count()

diff = means["B"] - means["A"]
se = np.sqrt(mse * (1 / counts["B"] + 1 / counts["A"]))

# Test
t_obs = diff / se
p_value = 2 * stats.t.sf(abs(t_obs), df=df_error)

# Bonferroni-corrected confidence interval for 3 comparisons
alpha_bonf = 0.05 / 3
t_crit = stats.t.ppf(1 - alpha_bonf / 2, df=df_error)

(diff - t_crit * se, diff + t_crit * se)
```

### Pairwise Comparisons with `statsmodels`

```python
# All pairwise t-tests with Bonferroni correction
model.t_test_pairwise("C(group)", method="bonferroni").result_frame
```

Tukey's method is a common alternative to Bonferroni:

```python
from statsmodels.stats.multicomp import pairwise_tukeyhsd

print(pairwise_tukeyhsd(df["value"], df["group"], alpha=0.05))
```

In the output, the column `reject` shows whether each pair of groups differs significantly.

### Regression Output for an ANOVA Model

```
                    coef    std err          t      P>|t|      [0.025      0.975]
---------------------------------------------------------------------------------
Intercept         6.0000      0.316     18.974      0.000       5.311       6.689
C(group)[T.B]     2.0000      0.447      4.472      0.001       1.026       2.974
C(group)[T.C]          0      0.447          0      1.000      -0.974       0.974
```

- `Intercept` is the mean of the reference group A.
- `C(group)[T.B]` is the difference between the means of B and A.
- The standard error `0.447` is $\sqrt{MSE(1/5+1/5)}$.
- The p-values are not corrected for multiple comparisons.

## Exam Notes

- $SS$ measures variation, $MS=SS/DF$ is a variance estimate, and $F=MS(Tr)/MSE$.
- $SST=SS(Tr)+SSE$, and the degrees of freedom add in the same way.
- $k=DF_{Tr}+1$ and $n=DF_{Total}+1$.
- $MSE$ estimates $\sigma^2$, and $\hat{\sigma}=\sqrt{MSE}$.
- An F-ratio near `1` supports $H_0$; a large F-ratio is evidence against $H_0$.
- A significant ANOVA means that at least one mean differs, not that all means differ.
- Post-hoc comparisons use $MSE$ and $n-k$ degrees of freedom.
- Number of pairwise comparisons: $k(k-1)/2$.
- Bonferroni: use $\alpha/M$ for each comparison.
- $LSD=t_{1-\alpha/2}(n-k)\sqrt{2MSE/m}$ for equal group sizes `m`.
- A pairwise confidence interval that does not contain `0` indicates a significant difference.
- Check normality with a QQ-plot of the residuals and equal variances with box plots.
