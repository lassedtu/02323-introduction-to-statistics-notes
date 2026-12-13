A hypothesis test evaluates whether sample data provide sufficient evidence against a claim about a population parameter. It is the standard framework for drawing conclusions from data in the presence of random variation.

## Main Concepts

### Null Hypothesis (H0)

The **null hypothesis** $H_0$ is the claim that is assumed to be true until the data provide evidence against it. It usually represents no effect, no difference or a specific reference value.

$$
H_0:\mu=\mu_0
$$

The null hypothesis always contains an equality.

### Alternative Hypothesis (H1)

The **alternative hypothesis** $H_1$ is the claim that is accepted if the null hypothesis is rejected. It usually represents the effect or difference that the study aims to demonstrate.

$$
H_1:\mu\neq\mu_0
$$

Hypotheses are always statements about **population parameters** such as $\mu$, $p$ or $\sigma^2$. They are never statements about sample statistics such as $\bar{x}$.

### One-Sided vs Two-Sided Tests

| Test | Alternative hypothesis | Evidence against $H_0$ |
|---|---|---|
| Two-sided | $H_1:\mu\neq\mu_0$ | Values far from $\mu_0$ in either direction |
| One-sided, upper | $H_1:\mu>\mu_0$ | Values far above $\mu_0$ |
| One-sided, lower | $H_1:\mu<\mu_0$ | Values far below $\mu_0$ |

The two-sided test is the standard choice. A one-sided test should only be used when the direction is specified before the data are examined.

### Test Statistics

A **test statistic** measures how far the observed data are from what is expected under $H_0$, expressed in standard errors.

$$
\text{test statistic}=\frac{\text{estimate}-\text{hypothesised value}}{\text{standard error}}
$$

For a mean:

$$
t_{obs}=\frac{\bar{x}-\mu_0}{s/\sqrt{n}}
$$

If $H_0$ is true, the test statistic follows a known distribution, in this case $t(n-1)$. A test statistic far from zero is unlikely under $H_0$.

### Significance Level (alpha)

The **significance level** $\alpha$ is the threshold for rejecting $H_0$. It is chosen before the test is carried out, and is usually $0.05$.

$\alpha$ is the probability of rejecting $H_0$ when $H_0$ is actually true, which is the probability of a Type I error.

### P-Values

The **p-value** is the probability of obtaining a test statistic at least as extreme as the one observed, assuming that $H_0$ is true.

| Test | P-value |
|---|---|
| Two-sided | $2\cdot P(T>\lvert t_{obs}\rvert)$ |
| One-sided, upper | $P(T>t_{obs})$ |
| One-sided, lower | $P(T<t_{obs})$ |

A small p-value means that the observed data would be unusual if $H_0$ were true, which is evidence against $H_0$.

| P-value | Evidence against $H_0$ |
|---|---|
| $p<0.001$ | Very strong evidence |
| $0.001\leq p<0.01$ | Strong evidence |
| $0.01\leq p<0.05$ | Some evidence |
| $0.05\leq p<0.1$ | Weak evidence |
| $p\geq 0.1$ | Little or no evidence |

### Critical Regions

The **critical region** consists of the values of the test statistic for which $H_0$ is rejected. Its boundary is the **critical value**.

| Test | Reject $H_0$ when |
|---|---|
| Two-sided | $\lvert t_{obs}\rvert>t_{1-\alpha/2}$ |
| One-sided, upper | $t_{obs}>t_{1-\alpha}$ |
| One-sided, lower | $t_{obs}<-t_{1-\alpha}$ |

The p-value approach and the critical value approach always give the same conclusion.

## Decision Rule

$$
p\text{-value}<\alpha \quad\Longrightarrow\quad \text{reject } H_0
$$

$$
p\text{-value}\geq\alpha \quad\Longrightarrow\quad \text{do not reject } H_0
$$

Three equivalent ways to carry out a two-sided test at level $\alpha$:

| Method | Reject $H_0$ when |
|---|---|
| P-value | $p<\alpha$ |
| Critical value | $\lvert t_{obs}\rvert>t_{1-\alpha/2}$ |
| Confidence interval | $\mu_0$ is outside the $100(1-\alpha)\%$ confidence interval |

## Procedure

1. State the null and alternative hypotheses in terms of population parameters.
2. Choose the significance level $\alpha$.
3. Check the assumptions of the test.
4. Calculate the test statistic.
5. Calculate the p-value, or find the critical value.
6. Compare the p-value with $\alpha$ and make a decision.
7. State the conclusion in the context of the problem.

## Statistical Conclusions and Interpretation

### Wording of Conclusions

| Result | Correct conclusion |
|---|---|
| $p<\alpha$ | "$H_0$ is rejected. There is significant evidence that ..." |
| $p\geq\alpha$ | "$H_0$ is not rejected. There is not sufficient evidence that ..." |

**Important:** A null hypothesis is never accepted or proven. Failing to reject $H_0$ means that the data are compatible with $H_0$, not that $H_0$ is true. The sample may simply be too small to detect a difference.

### What the P-Value Is Not

| Incorrect interpretation | Why it is wrong |
|---|---|
| "The p-value is the probability that $H_0$ is true." | The p-value is calculated assuming $H_0$ is true. |
| "$1-p$ is the probability that $H_1$ is true." | The p-value does not give probabilities of hypotheses. |
| "A small p-value means a large effect." | With a large sample, very small effects become significant. |
| "A large p-value proves there is no effect." | The test may lack power. |

The correct interpretation is: the p-value is the probability of observing data at least as extreme as the actual data, **if the null hypothesis is true**.

## Worked Example

A machine is designed to produce components with a mean weight of 47 g. A sample of 25 components has mean 50 g and standard deviation 8 g. Test whether the mean differs from 47 g at the 5% significance level.

**Hypotheses:**

$$
H_0:\mu=47, \qquad H_1:\mu\neq 47
$$

**Test statistic:**

$$
t_{obs}=\frac{50-47}{8/\sqrt{25}}=\frac{3}{1.6}=1.875
$$

**P-value** with 24 degrees of freedom:

$$
p=2\cdot P(T>1.875)=0.073
$$

**Critical value:**

$$
t_{0.975}(24)=2.064
$$

**Decision:** Since $p=0.073>0.05$, and equivalently $1.875<2.064$, the null hypothesis is not rejected.

**Conclusion:** There is not sufficient evidence at the 5% level that the mean weight differs from 47 g. There is only weak evidence against the null hypothesis.

**Confidence interval:** The 95% interval is $[46.70,\ 53.30]$, which contains 47. This agrees with the test.

**One-sided alternative:** If the alternative had been $H_1:\mu>47$, the p-value would be:

$$
p=P(T>1.875)=0.037
$$

This is below 0.05. The choice between a one-sided and a two-sided test can change the conclusion, which is why it must be made in advance.

## Python Reference

```python
import numpy as np
import scipy.stats as stats

n, mean, s = 25, 50, 8
mu_0 = 47

# Test statistic
t_obs = (mean - mu_0) / (s / np.sqrt(n))

# Two-sided p-value
p_two_sided = 2 * stats.t.sf(abs(t_obs), df=n - 1)

# One-sided p-values
p_greater = stats.t.sf(t_obs, df=n - 1)
p_less = stats.t.cdf(t_obs, df=n - 1)

# Critical value for a two-sided test at the 5% level
t_crit = stats.t.ppf(0.975, df=n - 1)
```

With raw data:

```python
data = np.array([48, 52, 55, 47, 51, 49, 53, 50])

# Two-sided test
result = stats.ttest_1samp(data, popmean=47)

result.statistic
result.pvalue

# One-sided tests
stats.ttest_1samp(data, popmean=47, alternative="greater")
stats.ttest_1samp(data, popmean=47, alternative="less")
```

## Exam Notes

- $H_0$ contains the equality and represents no effect or no difference.
- $H_1$ is what the test tries to find evidence for.
- Hypotheses concern population parameters, not sample statistics.
- The test statistic is (estimate $-$ hypothesised value) divided by the standard error.
- The p-value is calculated under the assumption that $H_0$ is true.
- Reject $H_0$ when $p<\alpha$.
- A two-sided p-value is twice the one-sided tail probability.
- Use the quantile $1-\alpha/2$ for a two-sided critical value and $1-\alpha$ for a one-sided critical value.
- Never conclude that $H_0$ is true; conclude that it cannot be rejected.
- The p-value is not the probability that $H_0$ is true.
- A two-sided test at level $\alpha$ rejects exactly the values outside the $100(1-\alpha)\%$ confidence interval.
- Statistical significance does not imply practical importance.
