## Definition

Student's t-distribution is a continuous, symmetric, bell-shaped distribution with heavier tails than the standard normal distribution.

It is used for inference about means when the population standard deviation is unknown and must be estimated from the sample.

$$
T \sim t(\nu)
$$

Parameters:
- $\nu$: Degrees of freedom.

The possible values are:

$$
T \in (-\infty, \infty)
$$

## Degrees of Freedom

The degrees of freedom describe how much information is available for estimating the variance.

A small number of degrees of freedom gives heavy tails, which reflects the additional uncertainty from estimating $\sigma$ with `s`.

| Situation | Degrees of freedom |
|---|---|
| One-sample t-test or confidence interval | $$n-1$$ |
| Paired t-test | $$n-1$$, where `n` is the number of pairs |
| Two-sample t-test with pooled variance | $$n_1+n_2-2$$ |
| Welch two-sample t-test | Welch-Satterthwaite formula |
| Simple linear regression | $$n-2$$ |
| Multiple linear regression with `p` predictors | $$n-(p+1)$$ |
| One-way ANOVA, post-hoc comparisons | $$n-k$$ |

The Welch-Satterthwaite degrees of freedom are:

$$
\nu=\frac{\left(\dfrac{s_1^2}{n_1}+\dfrac{s_2^2}{n_2}\right)^2}
{\dfrac{(s_1^2/n_1)^2}{n_1-1}+\dfrac{(s_2^2/n_2)^2}{n_2-1}}
$$

## Relationship to the Normal Distribution

If $X_1,\ldots,X_n$ are independent observations from $N(\mu,\sigma^2)$, then standardising with the known $\sigma$ gives a standard normal variable:

$$
Z=\frac{\bar{X}-\mu}{\sigma/\sqrt{n}} \sim N(0,1^2)
$$

Replacing $\sigma$ with the sample standard deviation `S` gives a t-distributed variable:

$$
T=\frac{\bar{X}-\mu}{S/\sqrt{n}} \sim t(n-1)
$$

Formally, if $Z \sim N(0,1^2)$ and $Y \sim \chi^2(\nu)$ are independent, then:

$$
T=\frac{Z}{\sqrt{Y/\nu}} \sim t(\nu)
$$

As the degrees of freedom increase, the t-distribution approaches the standard normal distribution:

$$
t(\nu) \rightarrow N(0,1^2) \qquad \text{as } \nu \rightarrow \infty
$$

### Critical Value Comparison

The quantile $t_{0.975}(\nu)$ used for 95% confidence intervals is always larger than $z_{0.975}=1.960$.

| Degrees of freedom | $t_{0.975}$ |
|---:|---:|
| 5 | 2.571 |
| 10 | 2.228 |
| 24 | 2.064 |
| 30 | 2.042 |
| 100 | 1.984 |
| $\infty$ (normal) | 1.960 |

A larger critical value gives wider confidence intervals for small samples.

## Shape and Properties

- Symmetric around `0`.
- Bell-shaped, but with heavier tails than the normal distribution.
- Becomes narrower as the degrees of freedom increase.
- Because of symmetry, $t_{\alpha/2}(\nu)=-t_{1-\alpha/2}(\nu)$.

## Expected Value and Variance

$$
E(T)=0, \qquad \nu>1
$$

$$
Var(T)=\frac{\nu}{\nu-2}, \qquad \nu>2
$$

The variance is greater than `1` and approaches `1` for large $\nu$.

## When to Use the t-Distribution

Use the t-distribution when:
- Making inference about a mean or a difference between means.
- The population standard deviation $\sigma$ is unknown and estimated by `s`.
- The data are approximately normal, or the sample size is large enough for the Central Limit Theorem to apply.
- Testing regression coefficients.

Use the normal distribution instead when:
- The population standard deviation $\sigma$ is known.
- Making inference about proportions with a large sample.

| Situation | Distribution |
|---|---|
| Mean, $\sigma$ known | Normal, `z` |
| Mean, $\sigma$ unknown | t with $n-1$ degrees of freedom |
| Proportion, large sample | Normal, `z` |
| Regression coefficient | t with $n-(p+1)$ degrees of freedom |

In practice $\sigma$ is almost never known, so the t-distribution is the standard choice for means.

## Using SciPy

Use `stats.t(df)` to create a t-distribution.

```python
import scipy.stats as stats

# t-distribution with 10 degrees of freedom
dist = stats.t(df=10)
```

### Probability Calculations

```python
# Probability that T is at most 1.5
dist.cdf(1.5)

# Probability that T is greater than 2.1
dist.sf(2.1)

# Two-sided p-value for an observed t = 2.1
2 * dist.sf(abs(2.1))

# Critical value for a 95% confidence interval
dist.ppf(0.975)

# Critical value for a 99% confidence interval
dist.ppf(0.995)
```

### Without Creating a Distribution Object

```python
# Critical value with 24 degrees of freedom
stats.t.ppf(0.975, df=24)

# One-sided upper-tail p-value
stats.t.sf(1.875, df=24)

# Two-sided p-value
2 * stats.t.sf(abs(1.875), df=24)
```

### Random Sampling

```python
# Generate 1000 random observations
samples = dist.rvs(size=1000)
```

## Practical Example

A sample of 25 observations has mean 50 and sample standard deviation 8. The population standard deviation is unknown.

**Critical value for a 95% confidence interval:**

$$
t_{0.975}(24)=2.064
$$

```python
stats.t.ppf(0.975, df=24)
```

**95% confidence interval for the mean:**

$$
50 \pm 2.064\cdot\frac{8}{\sqrt{25}}=50 \pm 3.30=[46.70,\ 53.30]
$$

**Test of $H_0:\mu=47$:**

$$
t_{obs}=\frac{50-47}{8/\sqrt{25}}=1.875
$$

$$
p\text{-value}=2P(T>1.875)=0.073
$$

```python
2 * stats.t.sf(1.875, df=24)
```

The p-value is greater than 0.05, so the null hypothesis is not rejected at the 5% significance level.

## Quick Reference

| Concept | Formula / Function |
|---|---|
| Test statistic | $$T=\frac{\bar{X}-\mu}{S/\sqrt{n}}\sim t(n-1)$$ |
| Expected value | $$E(T)=0$$ |
| Variance | $$Var(T)=\frac{\nu}{\nu-2}$$ |
| SciPy | `stats.t(df)` |
| CDF in SciPy | `stats.t.cdf(x, df)` |
| Survival function | `stats.t.sf(x, df)` |
| Critical value | `stats.t.ppf(1 - alpha/2, df)` |
| Two-sided p-value | `2 * stats.t.sf(abs(t_obs), df)` |

## Important Notes

- Use the t-distribution when the standard deviation is estimated from the sample.
- The degrees of freedom are $n-1$ for one sample.
- The t-distribution has heavier tails than the normal distribution.
- Critical values from the t-distribution are larger than the corresponding normal critical values.
- For large degrees of freedom, the t-distribution is almost identical to the standard normal distribution.
- A two-sided p-value is twice the tail probability beyond $|t_{obs}|$.
- For a 95% confidence interval, use the 0.975 quantile, not the 0.95 quantile.
- The underlying data should be approximately normal for small samples.
