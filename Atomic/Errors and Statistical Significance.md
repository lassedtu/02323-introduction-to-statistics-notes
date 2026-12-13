A hypothesis test is based on a random sample and can therefore lead to a wrong conclusion. This note describes the two types of error, statistical power, and the difference between statistical significance and practical importance.

## Main Concepts

### Type I and Type II Errors

| | $H_0$ is true | $H_0$ is false |
|---|---|---|
| **Reject $H_0$** | Type I error (probability $\alpha$) | Correct decision (probability $1-\beta$, power) |
| **Do not reject $H_0$** | Correct decision (probability $1-\alpha$) | Type II error (probability $\beta$) |

### Type I Errors

A **Type I error** is rejecting a null hypothesis that is true. It is a false positive: an effect is claimed that does not exist.

$$
P(\text{Type I error})=P(\text{reject } H_0\mid H_0\text{ true})=\alpha
$$

The probability of a Type I error equals the significance level, which is chosen by the analyst.

### Type II Errors

A **Type II error** is failing to reject a null hypothesis that is false. It is a false negative: a real effect is missed.

$$
P(\text{Type II error})=P(\text{do not reject } H_0\mid H_0\text{ false})=\beta
$$

The value of $\beta$ is not a single number. It depends on the size of the true effect, the sample size, the variability and $\alpha$.

### Statistical Power

The **power** of a test is the probability of correctly rejecting a false null hypothesis:

$$
\text{Power}=1-\beta=P(\text{reject } H_0\mid H_0\text{ false})
$$

Power is the probability of detecting an effect that actually exists. A power of at least 80% is a common requirement when planning a study.

### Examples

| Context | Type I error | Type II error |
|---|---|---|
| Medical test ($H_0$: healthy) | Healthy person diagnosed as ill | Ill person declared healthy |
| Quality control ($H_0$: process is in control) | Stopping a process that works | Missing a faulty process |
| New treatment ($H_0$: no effect) | Approving an ineffective treatment | Rejecting an effective treatment |
| Court ($H_0$: innocent) | Convicting an innocent person | Acquitting a guilty person |

## Relationship Between the Error Types

For a fixed sample size, the two error probabilities move in opposite directions:

- Decreasing $\alpha$ makes it harder to reject $H_0$, so $\beta$ increases and power decreases.
- Increasing $\alpha$ makes it easier to reject $H_0$, so $\beta$ decreases and power increases.

The only way to reduce both error probabilities at the same time is to increase the sample size or to reduce the variability.

$\alpha$ and $\beta$ do not sum to `1`. They are probabilities under different conditions.

## Relationship Between Sample Size, Power and Effect Size

| Change | Effect on power |
|---|---|
| Larger sample size `n` | Increases |
| Larger true effect $\delta$ | Increases |
| Smaller standard deviation $\sigma$ | Increases |
| Larger significance level $\alpha$ | Increases |
| One-sided instead of two-sided test (correct direction) | Increases |

### Effect Size

The **effect size** $\delta$ is the difference between the true parameter and the hypothesised value that the study should be able to detect:

$$
\delta=\mu_1-\mu_0
$$

Four quantities are connected: the sample size `n`, the effect size $\delta$, the significance level $\alpha$ and the power $1-\beta$, together with the standard deviation $\sigma$. When all but one are specified, the remaining quantity can be calculated.

### Sample Size for a One-Sample Test

To detect a difference $\delta$ with power $1-\beta$ in a two-sided test at level $\alpha$:

$$
n=\left(\frac{(z_{1-\beta}+z_{1-\alpha/2})\cdot\sigma}{\delta}\right)^2
$$

For a one-sided test, replace $z_{1-\alpha/2}$ with $z_{1-\alpha}$.

### Sample Size for a Two-Sample Test

With equal group sizes, the required number of observations **in each group** is:

$$
n=2\left(\frac{(z_{1-\beta}+z_{1-\alpha/2})\cdot\sigma}{\delta}\right)^2
$$

### Common Quantiles

| Quantity | Value | Quantile |
|---|---:|---:|
| $\alpha=0.05$, two-sided | $z_{0.975}$ | 1.960 |
| $\alpha=0.05$, one-sided | $z_{0.95}$ | 1.645 |
| Power 80% | $z_{0.80}$ | 0.842 |
| Power 90% | $z_{0.90}$ | 1.282 |
| Power 95% | $z_{0.95}$ | 1.645 |

### Consequences

- Halving the effect size to be detected requires four times as many observations.
- Doubling the standard deviation requires four times as many observations.
- Higher power or a lower $\alpha$ requires more observations.
- Always round the required sample size up.

## Significance vs Practical Importance

**Statistical significance** means that an observed effect is unlikely to be caused by random variation alone.

**Practical importance** means that the effect is large enough to matter in the real world.

These are different questions:

| Situation | Explanation |
|---|---|
| Significant but not important | A very large sample detects a tiny, irrelevant difference. |
| Important but not significant | A small sample fails to detect a large difference because of low power. |
| Significant and important | The effect is both real and large enough to matter. |

The p-value depends on both the effect size and the sample size. With a sufficiently large sample, almost any difference becomes statistically significant.

To assess practical importance, examine the **estimate and its confidence interval**, and compare them with what is relevant in the context.

### Example

A new process increases the mean strength of a material from 500.0 to 500.2 units. With 100 000 observations the p-value is below 0.001. The difference is statistically significant, but an increase of 0.04% is unlikely to have any practical value.

## Multiple Testing

When several tests are carried out, the probability of at least one Type I error increases. For `m` independent tests of true null hypotheses, each at level $\alpha$:

$$
P(\text{at least one Type I error})=1-(1-\alpha)^m
$$

With 20 tests at the 5% level, this probability is $1-0.95^{20}=0.64$.

The **Bonferroni correction** controls the overall error rate by testing each hypothesis at the level:

$$
\alpha_{Bonferroni}=\frac{\alpha}{m}
$$

This is used for post-hoc comparisons after ANOVA.

## Worked Example

A test of $H_0:\mu=\mu_0$ should detect a difference of $\delta=4$ with 80% power at the 5% significance level. The standard deviation is assumed to be $\sigma=8$.

$$
n=\left(\frac{(0.842+1.960)\cdot 8}{4}\right)^2=(5.603)^2=31.4
$$

Rounding up, 32 observations are required.

**Detecting a difference of 2 instead of 4:**

$$
n=\left(\frac{(0.842+1.960)\cdot 8}{2}\right)^2=125.6 \quad\Longrightarrow\quad n=126
$$

Halving the effect size increases the required sample size by a factor of four.

**Two-sample comparison** with the same specifications:

$$
n=2\cdot 31.4=62.8 \quad\Longrightarrow\quad 63\text{ in each group}
$$

## Python Reference

Manual sample size calculation:

```python
import numpy as np
import scipy.stats as stats

alpha = 0.05
power = 0.80
sigma = 8
delta = 4

z_alpha = stats.norm.ppf(1 - alpha / 2)
z_beta = stats.norm.ppf(power)

n = ((z_beta + z_alpha) * sigma / delta) ** 2
np.ceil(n)
```

With `statsmodels`, the effect size is standardised as $\delta/\sigma$. Exactly one of the arguments is left as `None` and solved for.

```python
from statsmodels.stats.power import TTestPower, TTestIndPower

# One-sample t-test: required sample size
TTestPower().solve_power(
    effect_size=delta / sigma,
    alpha=0.05,
    power=0.80,
    alternative="two-sided"
)

# One-sample t-test: power for a given sample size
TTestPower().solve_power(
    effect_size=delta / sigma,
    nobs=25,
    alpha=0.05
)

# Two-sample t-test: required sample size in each group
TTestIndPower().solve_power(
    effect_size=delta / sigma,
    alpha=0.05,
    power=0.80,
    ratio=1
)
```

The `statsmodels` results are slightly larger than the manual results because they use the t-distribution instead of the normal approximation.

A simulation can estimate the Type I error rate:

```python
rng = np.random.default_rng(42)

# H0 is true: the population mean is 47
p_values = np.array([
    stats.ttest_1samp(rng.normal(47, 8, size=25), popmean=47).pvalue
    for _ in range(10_000)
])

# Proportion of false rejections, close to 0.05
np.mean(p_values < 0.05)
```

## Exam Notes

- Type I error: rejecting a true $H_0$. Its probability is $\alpha$.
- Type II error: not rejecting a false $H_0$. Its probability is $\beta$.
- Power $=1-\beta$ is the probability of detecting a real effect.
- $\alpha$ is chosen by the analyst; $\beta$ depends on `n`, $\delta$, $\sigma$ and $\alpha$.
- Lowering $\alpha$ increases $\beta$ when the sample size is fixed.
- Power increases with a larger sample, a larger effect, a smaller standard deviation and a larger $\alpha$.
- $\alpha+\beta$ is not equal to `1`.
- Sample size formula: $n=\left((z_{1-\beta}+z_{1-\alpha/2})\sigma/\delta\right)^2$.
- Round a calculated sample size up.
- A non-significant result may be caused by low power and does not prove $H_0$.
- A significant result may be too small to be of practical importance.
- Use the estimate and its confidence interval to judge practical importance.
- Many tests increase the risk of a Type I error; the Bonferroni correction uses $\alpha/m$.
