This note covers hypothesis tests for comparing two populations: the difference between two means for independent and paired samples, and the difference between two proportions.

## Overview

| Test | Data | Test statistic | Distribution under $H_0$ |
|---|---|---|---|
| Welch's t-test | Two independent samples | $$\frac{\bar{x}_1-\bar{x}_2}{\sqrt{s_1^2/n_1+s_2^2/n_2}}$$ | $t(\nu)$, Welch-Satterthwaite |
| Pooled t-test | Two independent samples, equal variances | $$\frac{\bar{x}_1-\bar{x}_2}{s_p\sqrt{1/n_1+1/n_2}}$$ | $t(n_1+n_2-2)$ |
| Paired t-test | Paired observations | $$\frac{\bar{d}}{s_d/\sqrt{n}}$$ | $t(n-1)$ |
| Two-proportion test | Two independent samples of counts | $$\frac{\hat{p}_1-\hat{p}_2}{\sqrt{\hat{p}(1-\hat{p})(1/n_1+1/n_2)}}$$ | $N(0,1^2)$ |

## Hypotheses

The null hypothesis is usually that there is no difference between the populations:

$$
H_0:\mu_1-\mu_2=\delta_0, \qquad H_1:\mu_1-\mu_2\neq\delta_0
$$

In most cases $\delta_0=0$, which gives:

$$
H_0:\mu_1=\mu_2, \qquad H_1:\mu_1\neq\mu_2
$$

## Independent Two-Sample T-Test

The independent two-sample t-test compares the means of two separate groups. There are two versions, depending on the assumption about the variances.

### Welch's T-Test

Welch's t-test does **not** assume equal variances. It is the standard two-sample test in the course.

**Test statistic:**

$$
t_{obs}=\frac{(\bar{x}_1-\bar{x}_2)-\delta_0}{\sqrt{\dfrac{s_1^2}{n_1}+\dfrac{s_2^2}{n_2}}}
$$

**Degrees of freedom:**

$$
\nu=\frac{\left(\dfrac{s_1^2}{n_1}+\dfrac{s_2^2}{n_2}\right)^2}
{\dfrac{(s_1^2/n_1)^2}{n_1-1}+\dfrac{(s_2^2/n_2)^2}{n_2-1}}
$$

**P-value:**

$$
p=2\cdot P(T>\lvert t_{obs}\rvert)
$$

### Pooled T-Test

The pooled t-test assumes that the two populations have **equal variances**.

**Pooled variance:**

$$
s_p^2=\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}
$$

**Test statistic:**

$$
t_{obs}=\frac{(\bar{x}_1-\bar{x}_2)-\delta_0}{s_p\sqrt{\dfrac{1}{n_1}+\dfrac{1}{n_2}}}
$$

**Degrees of freedom:**

$$
\nu=n_1+n_2-2
$$

### Welch vs Pooled

| | Welch | Pooled |
|---|---|---|
| Variance assumption | None | Equal variances |
| Degrees of freedom | Welch-Satterthwaite, not an integer | $n_1+n_2-2$ |
| SciPy | `equal_var=False` | `equal_var=True` (default) |
| When to use | Standard choice | Only when equal variances are assumed |

When the sample sizes and standard deviations are similar, the two tests give almost identical results. When they differ, the Welch test is more reliable. The pooled t-test is equivalent to a one-way ANOVA with two groups.

### Assumptions

- Each sample is a random sample.
- The two samples are independent.
- Both populations are normally distributed, or both samples are large.
- For the pooled test only: equal population variances.

### Example

| | Line 1 | Line 2 |
|---|---:|---:|
| Sample size | 25 | 30 |
| Mean | 52 | 47 |
| Standard deviation | 8 | 10 |

$$
H_0:\mu_1=\mu_2, \qquad H_1:\mu_1\neq\mu_2
$$

**Welch's t-test:**

$$
t_{obs}=\frac{52-47}{\sqrt{\dfrac{64}{25}+\dfrac{100}{30}}}=\frac{5}{2.428}=2.060
$$

$$
\nu=52.93, \qquad p=2\cdot P(T>2.060)=0.044
$$

Since $p<0.05$, $H_0$ is rejected. There is significant evidence that the two lines have different means.

**Pooled t-test** for comparison:

$$
s_p^2=\frac{24\cdot 64+29\cdot 100}{53}=83.70, \qquad s_p=9.149
$$

$$
t_{obs}=\frac{5}{9.149\sqrt{\dfrac{1}{25}+\dfrac{1}{30}}}=\frac{5}{2.477}=2.018
$$

$$
\nu=53, \qquad p=0.049
$$

## Paired T-Test

The paired t-test is used when the observations come in natural pairs, such as two measurements on the same individual.

### Procedure

Calculate the differences:

$$
d_i=x_{1i}-x_{2i}
$$

Then carry out a one-sample t-test on the differences:

$$
H_0:\mu_d=0, \qquad H_1:\mu_d\neq 0
$$

### Test Statistic

$$
t_{obs}=\frac{\bar{d}}{s_d/\sqrt{n}}
$$

Under $H_0$, the test statistic follows a t-distribution with $n-1$ degrees of freedom, where `n` is the number of **pairs**.

### Assumptions

- The pairs are independent of each other.
- The differences are normally distributed, or the number of pairs is large.

### Why Pairing Matters

Pairing removes the variation between individuals, leaving only the variation in the change within individuals. This often gives a much smaller standard error and a more powerful test.

Using an independent two-sample test on paired data is incorrect, because the two samples are not independent.

### Example

The reaction time of 16 people is measured before and after training. The differences have mean 2.5 and standard deviation 4.

$$
t_{obs}=\frac{2.5}{4/\sqrt{16}}=2.5
$$

$$
p=2\cdot P(T>2.5)=0.025 \qquad (15\text{ degrees of freedom})
$$

Since $p<0.05$, $H_0$ is rejected. There is significant evidence that training changes the mean reaction time.

## Tests for Differences Between Proportions

### Hypotheses

$$
H_0:p_1=p_2, \qquad H_1:p_1\neq p_2
$$

### Pooled Proportion

Under $H_0$ the two proportions are equal, so they are estimated by a common pooled proportion:

$$
\hat{p}=\frac{x_1+x_2}{n_1+n_2}
$$

### Test Statistic

$$
z_{obs}=\frac{\hat{p}_1-\hat{p}_2}{\sqrt{\hat{p}(1-\hat{p})\left(\dfrac{1}{n_1}+\dfrac{1}{n_2}\right)}}
$$

Under $H_0$, the test statistic follows a standard normal distribution.

**Important:** The test uses the pooled proportion in the standard error. The confidence interval for $p_1-p_2$ uses the unpooled standard error.

### Assumptions

- Two independent random samples.
- Both samples are large: at least 10 successes and 10 failures in each sample.

### Relationship to the Chi-Square Test

The two-sided two-proportion z-test is equivalent to the chi-square test of independence in a $2\times 2$ table without continuity correction:

$$
z_{obs}^2=\chi^2_{obs}
$$

The p-values are identical.

### Example

In group 1, 45 of 150 people respond to a treatment. In group 2, 30 of 150 respond.

$$
\hat{p}_1=0.30, \qquad \hat{p}_2=0.20, \qquad \hat{p}=\frac{45+30}{150+150}=0.25
$$

$$
z_{obs}=\frac{0.30-0.20}{\sqrt{0.25\cdot 0.75\left(\dfrac{1}{150}+\dfrac{1}{150}\right)}}=\frac{0.10}{0.05}=2.0
$$

$$
p=2\cdot P(Z>2.0)=0.046
$$

Since $p<0.05$, $H_0$ is rejected. There is significant evidence that the response proportions differ. The corresponding chi-square statistic is $2.0^2=4.0$.

## Choosing the Appropriate Test

| Question | Answer | Test |
|---|---|---|
| Are the data numerical or categorical? | Numerical | t-test |
| | Categorical (success or failure) | Two-proportion test |
| Are the observations paired? | Yes | Paired t-test |
| | No | Independent two-sample t-test |
| Can equal variances be assumed? | No, or unknown | Welch's t-test |
| | Yes, explicitly stated | Pooled t-test |
| More than two groups? | Yes | One-way ANOVA |

### Signs of Paired Data

- The same individuals are measured twice.
- Before and after measurements.
- Two methods applied to the same items.
- Matched pairs, such as twins or left and right sides.
- The two samples must have the same size and a natural one-to-one correspondence.

Equal sample sizes alone do not make the data paired.

## Assumptions and Interpretation

| Test | Assumptions |
|---|---|
| Welch's t-test | Independent samples; normal populations or large samples |
| Pooled t-test | As Welch, and equal variances |
| Paired t-test | Independent pairs; normal differences or many pairs |
| Two-proportion test | Independent samples; at least 10 successes and failures in each |

Interpretation:

- Rejecting $H_0$ means that there is evidence of a difference between the populations.
- The sign of the test statistic shows the direction: positive when the first sample has the larger estimate.
- Not rejecting $H_0$ does not prove that the populations are equal.
- Report the estimated difference and its confidence interval to show the size of the effect.
- Causal conclusions require a randomised experiment. In an observational study, a difference may be caused by confounding variables.

## Python Reference

### Independent Samples

```python
import numpy as np
import scipy.stats as stats

x1 = np.array([52, 48, 55, 60, 47, 51, 58, 49])
x2 = np.array([45, 50, 42, 48, 44, 47, 43, 46])

# Welch's t-test
result = stats.ttest_ind(x1, x2, equal_var=False)

result.statistic
result.pvalue
result.df

# Pooled t-test
stats.ttest_ind(x1, x2, equal_var=True)
```

From summary statistics:

```python
# Welch's t-test
stats.ttest_ind_from_stats(
    mean1=52, std1=8, nobs1=25,
    mean2=47, std2=10, nobs2=30,
    equal_var=False
)
```

### Paired Samples

```python
before = np.array([12.1, 11.4, 13.2, 12.8, 11.9, 12.5])
after = np.array([11.5, 11.0, 12.1, 12.9, 11.2, 11.8])

# Paired t-test
stats.ttest_rel(before, after)

# Equivalent one-sample t-test on the differences
stats.ttest_1samp(before - after, popmean=0)
```

### Two Proportions

```python
x1, n1 = 45, 150
x2, n2 = 30, 150

p1, p2 = x1 / n1, x2 / n2
p_pooled = (x1 + x2) / (n1 + n2)

se = np.sqrt(p_pooled * (1 - p_pooled) * (1 / n1 + 1 / n2))
z_obs = (p1 - p2) / se
p_value = 2 * stats.norm.sf(abs(z_obs))
```

With `statsmodels`:

```python
from statsmodels.stats.proportion import proportions_ztest

z_obs, p_value = proportions_ztest(count=[45, 30], nobs=[150, 150])
```

Equivalent chi-square test:

```python
table = np.array([
    [45, 105],
    [30, 120]
])

stats.chi2_contingency(table, correction=False)
```

## Exam Notes

- Decide first whether the samples are independent or paired.
- Paired data: test the differences with a one-sample t-test and $n-1$ degrees of freedom, where `n` is the number of pairs.
- Independent samples: use Welch's t-test unless equal variances are assumed.
- Welch degrees of freedom are not an integer and lie between $\min(n_1,n_2)-1$ and $n_1+n_2-2$.
- The pooled t-test has $n_1+n_2-2$ degrees of freedom.
- The standard error of a difference between independent means is $\sqrt{s_1^2/n_1+s_2^2/n_2}$.
- For two proportions, the test uses the pooled proportion $\hat{p}=(x_1+x_2)/(n_1+n_2)$.
- The two-proportion z-test satisfies $z^2=\chi^2$ for the $2\times 2$ table.
- `stats.ttest_ind()` is for independent samples; `stats.ttest_rel()` is for paired samples.
- `stats.ttest_ind()` uses `equal_var=True` by default, which is the pooled test.
- Significance does not show the size of the difference; use a confidence interval.
