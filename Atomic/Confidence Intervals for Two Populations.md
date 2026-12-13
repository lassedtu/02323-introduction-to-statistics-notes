This note covers confidence intervals for comparing two populations: the difference between two means for independent and paired samples, and the difference between two proportions.

## Overview

| Situation | Estimate | Distribution | Degrees of freedom |
|---|---|---|---|
| Two independent means (Welch) | $\bar{x}_1-\bar{x}_2$ | t | Welch-Satterthwaite |
| Two independent means (pooled) | $\bar{x}_1-\bar{x}_2$ | t | $n_1+n_2-2$ |
| Paired samples | $\bar{d}$ | t | $n-1$ |
| Two proportions | $\hat{p}_1-\hat{p}_2$ | Normal | Not applicable |

All intervals have the form:

$$
\text{difference}\pm\text{critical value}\cdot\text{standard error of the difference}
$$

## Independent Samples vs Paired Samples

The first step is to determine the study design.

| | Independent samples | Paired samples |
|---|---|---|
| Structure | Two separate groups | Two measurements on the same unit |
| Sample sizes | Can be different | Always equal |
| Examples | Treatment vs control group, two machines | Before and after, left and right, twins |
| Analysis | Two-sample method | One-sample method on the differences |

Observations are paired when each observation in one sample has a natural partner in the other sample. Treating paired data as independent ignores the pairing and usually gives an interval that is too wide.

## Difference Between Two Population Means

### Independent Samples: Welch Interval

The Welch interval does not assume equal variances. It is the standard method in the course.

$$
(\bar{x}_1-\bar{x}_2)\pm t_{1-\alpha/2}(\nu)\cdot\sqrt{\frac{s_1^2}{n_1}+\frac{s_2^2}{n_2}}
$$

### Standard Errors and Degrees of Freedom

The standard error of the difference is:

$$
SE=\sqrt{\frac{s_1^2}{n_1}+\frac{s_2^2}{n_2}}
$$

The variances are added because the samples are independent.

The degrees of freedom are calculated with the Welch-Satterthwaite formula:

$$
\nu=\frac{\left(\dfrac{s_1^2}{n_1}+\dfrac{s_2^2}{n_2}\right)^2}
{\dfrac{(s_1^2/n_1)^2}{n_1-1}+\dfrac{(s_2^2/n_2)^2}{n_2-1}}
$$

The result is usually not an integer. It lies between $\min(n_1-1,n_2-1)$ and $n_1+n_2-2$.

### Independent Samples: Pooled Interval

If the two populations can be assumed to have equal variances, the variances are combined into a pooled estimate:

$$
s_p^2=\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}
$$

$$
(\bar{x}_1-\bar{x}_2)\pm t_{1-\alpha/2}(n_1+n_2-2)\cdot s_p\sqrt{\frac{1}{n_1}+\frac{1}{n_2}}
$$

Use the Welch interval unless equal variances are explicitly assumed.

### Assumptions

- Each sample is a random sample from its population.
- The two samples are independent of each other.
- Both populations are normally distributed, or both samples are large.
- For the pooled interval only: equal population variances.

### Example

Two production lines are compared.

| | Line 1 | Line 2 |
|---|---:|---:|
| Sample size | 25 | 30 |
| Mean | 52 | 47 |
| Standard deviation | 8 | 10 |

**Difference:**

$$
\bar{x}_1-\bar{x}_2=52-47=5
$$

**Standard error:**

$$
SE=\sqrt{\frac{8^2}{25}+\frac{10^2}{30}}=\sqrt{2.56+3.333}=2.428
$$

**Degrees of freedom:**

$$
\nu=\frac{(2.56+3.333)^2}{\dfrac{2.56^2}{24}+\dfrac{3.333^2}{29}}=52.93
$$

**Critical value:**

$$
t_{0.975}(52.93)=2.006
$$

**95% confidence interval:**

$$
5\pm 2.006\cdot 2.428=5\pm 4.87=[0.13,\ 9.87]
$$

We are 95% confident that the mean of line 1 is between 0.13 and 9.87 higher than the mean of line 2. Since the interval does not contain `0`, the difference is statistically significant at the 5% level.

## Paired Samples

### Formula

Calculate the difference for each pair:

$$
d_i=x_{1i}-x_{2i}
$$

Then calculate a one-sample t-interval for the mean difference:

$$
\bar{d}\pm t_{1-\alpha/2}(n-1)\cdot\frac{s_d}{\sqrt{n}}
$$

Where:
- $\bar{d}$: Mean of the differences.
- $s_d$: Standard deviation of the differences.
- `n`: Number of pairs.

**Important:** $s_d$ is the standard deviation of the differences. It cannot be calculated from $s_1$ and $s_2$ alone.

### Assumptions

- The pairs are a random sample and independent of each other.
- The differences are normally distributed, or the number of pairs is large.

Only the differences need to be normal, not the two original variables.

### Example

The reaction time of 16 people is measured before and after a training programme. The differences (before minus after) have mean 2.5 and standard deviation 4.

$$
SE=\frac{4}{\sqrt{16}}=1, \qquad t_{0.975}(15)=2.131
$$

$$
2.5\pm 2.131\cdot 1=[0.37,\ 4.63]
$$

We are 95% confident that the mean reduction in reaction time is between 0.37 and 4.63. The interval does not contain `0`, so the training has a statistically significant effect.

## Difference Between Two Proportions

### Formula

$$
(\hat{p}_1-\hat{p}_2)\pm z_{1-\alpha/2}\cdot\sqrt{\frac{\hat{p}_1(1-\hat{p}_1)}{n_1}+\frac{\hat{p}_2(1-\hat{p}_2)}{n_2}}
$$

Where:

$$
\hat{p}_1=\frac{x_1}{n_1}, \qquad \hat{p}_2=\frac{x_2}{n_2}
$$

The confidence interval uses the **unpooled** standard error. The pooled proportion is only used in the hypothesis test of $H_0:p_1=p_2$.

### Assumptions

- The two samples are independent random samples.
- Both samples are large. Rule of thumb: at least 10 successes and 10 failures in each sample.

### Example

In group 1, 45 of 150 people respond to a treatment. In group 2, 30 of 150 people respond.

$$
\hat{p}_1=\frac{45}{150}=0.30, \qquad \hat{p}_2=\frac{30}{150}=0.20
$$

$$
SE=\sqrt{\frac{0.30\cdot 0.70}{150}+\frac{0.20\cdot 0.80}{150}}=0.0497
$$

$$
0.10\pm 1.960\cdot 0.0497=0.10\pm 0.097=[0.003,\ 0.197]
$$

We are 95% confident that the response proportion in group 1 is between 0.3 and 19.7 percentage points higher than in group 2.

## Interpretation of Results

| Confidence interval for the difference | Conclusion |
|---|---|
| Entirely positive | Population 1 has the larger parameter |
| Entirely negative | Population 2 has the larger parameter |
| Contains `0` | No statistically significant difference |

- The sign depends on the order of subtraction. State clearly which group is subtracted from which.
- A confidence interval containing `0` does not prove that the populations are equal. It only means that a difference cannot be demonstrated.
- The width of the interval shows how precisely the difference is estimated.
- A statistically significant difference is not necessarily of practical importance.

**Important:** Do not compare two separate one-sample confidence intervals to decide whether two means differ. Overlapping intervals do not necessarily imply a non-significant difference. Always calculate the interval for the difference.

## Python Reference

### Independent Samples

```python
import numpy as np
import scipy.stats as stats

x1 = np.array([52, 48, 55, 60, 47, 51, 58, 49])
x2 = np.array([45, 50, 42, 48, 44, 47, 43, 46])

# Welch interval
result = stats.ttest_ind(x1, x2, equal_var=False)
result.confidence_interval(0.95)

# Pooled interval
result = stats.ttest_ind(x1, x2, equal_var=True)
result.confidence_interval(0.95)
```

From summary statistics:

```python
n1, mean1, s1 = 25, 52, 8
n2, mean2, s2 = 30, 47, 10

v1 = s1**2 / n1
v2 = s2**2 / n2

se = np.sqrt(v1 + v2)
df = (v1 + v2) ** 2 / (v1**2 / (n1 - 1) + v2**2 / (n2 - 1))
t_crit = stats.t.ppf(0.975, df=df)

diff = mean1 - mean2
(diff - t_crit * se, diff + t_crit * se)
```

### Paired Samples

```python
before = np.array([12.1, 11.4, 13.2, 12.8, 11.9, 12.5])
after = np.array([11.5, 11.0, 12.1, 12.9, 11.2, 11.8])

# Paired interval
result = stats.ttest_rel(before, after)
result.confidence_interval(0.95)

# Equivalent one-sample interval on the differences
d = before - after
stats.t.interval(0.95, df=len(d) - 1, loc=np.mean(d), scale=stats.sem(d))
```

### Two Proportions

```python
x1, n1 = 45, 150
x2, n2 = 30, 150

p1 = x1 / n1
p2 = x2 / n2

se = np.sqrt(p1 * (1 - p1) / n1 + p2 * (1 - p2) / n2)
z_crit = stats.norm.ppf(0.975)

diff = p1 - p2
(diff - z_crit * se, diff + z_crit * se)
```

With `statsmodels`:

```python
from statsmodels.stats.proportion import confint_proportions_2indep

confint_proportions_2indep(x1, n1, x2, n2, method="wald")
```

## Exam Notes

- First decide whether the samples are independent or paired.
- For paired data, calculate the differences and use a one-sample t-interval with $n-1$ degrees of freedom.
- For independent samples, use the Welch interval unless equal variances are assumed.
- The standard error of a difference is $\sqrt{s_1^2/n_1+s_2^2/n_2}$: variances are added, never subtracted.
- The Welch degrees of freedom are usually not an integer.
- The pooled interval uses $n_1+n_2-2$ degrees of freedom.
- For two proportions, use the normal distribution and the unpooled standard error.
- If the interval for a difference contains `0`, the difference is not statistically significant.
- The sign of the interval depends on the order of subtraction.
- In SciPy, `equal_var=False` gives the Welch method; the default is `equal_var=True`.
