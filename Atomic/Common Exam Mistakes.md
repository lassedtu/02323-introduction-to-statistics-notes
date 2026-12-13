This note lists the mistakes that most often cost points in the exam. Since an incorrect answer gives -1 point, recognising these traps is as important as knowing the formulas.

## Confusing Variance and Standard Deviation

| Quantity | Symbol | Unit |
|---|---|---|
| Variance | $\sigma^2$, $s^2$ | Squared unit |
| Standard deviation | $\sigma$, `s` | Same unit as the data |

### Typical Mistakes

- Reading $N(\mu,\sigma^2)$ as if the second parameter were the standard deviation. $N(100,225)$ has standard deviation 15.
- Entering the variance as `scale` in `stats.norm()`. SciPy requires the standard deviation.
- Adding standard deviations for a sum of independent variables. The **variances** are added.
- Using `s` where $s^2$ is required, as in the confidence interval for a variance.
- Forgetting to take the square root when a question asks for the standard deviation.
- Forgetting to square the constant: $Var(aX)=a^2Var(X)$.

### Correct Approach

$$
Var(X\pm Y)=Var(X)+Var(Y), \qquad \sigma_{X\pm Y}=\sqrt{\sigma_X^2+\sigma_Y^2}
$$

```python
# Variance 225: take the square root
stats.norm(loc=100, scale=np.sqrt(225))
```

## Confusing PMF and PDF

| | PMF | PDF |
|---|---|---|
| Distribution type | Discrete | Continuous |
| Value | A probability | A density |
| $P(X=x)$ | `pmf(x)` | Always `0` |
| Can exceed `1` | No | Yes |

### Typical Mistakes

- Interpreting `pdf(x)` as the probability of observing `x`.
- Calling `pmf()` on a continuous distribution or `pdf()` on a discrete distribution.
- Calculating a probability for a continuous variable with `pdf()` instead of `cdf()`.

### Correct Approach

For a continuous variable, probabilities are always areas:

$$
P(a\leq X\leq b)=F(b)-F(a)
$$

## Using `cdf()` Instead of `sf()`

| Method | Probability |
|---|---|
| `cdf(x)` | $P(X\leq x)$, lower tail |
| `sf(x)` | $P(X>x)$, upper tail |

### Typical Mistakes

- Using `cdf()` for "more than" or "at least".
- Calculating a p-value with `cdf()` when the test statistic is positive, which gives a value close to `1`.
- Forgetting to double the tail probability in a two-sided test.
- Doubling the p-value of a chi-square or F-test, which are already upper-tailed.

### Correct Approach

```python
# Two-sided p-value for a t-test
2 * stats.t.sf(abs(t_obs), df)

# P-value for chi-square and F-tests: upper tail only
stats.chi2.sf(chi2_obs, df)
stats.f.sf(f_obs, dfn, dfd)
```

A p-value above 0.5 from a two-sided calculation indicates that the wrong tail was used.

## Incorrect Inclusive Probability Intervals

For discrete distributions, it matters whether the endpoints are included.

| Wording | Probability | Code |
|---|---|---|
| "At most `k`" | $P(X\leq k)$ | `cdf(k)` |
| "Fewer than `k`" | $P(X<k)$ | `cdf(k - 1)` |
| "More than `k`" | $P(X>k)$ | `sf(k)` |
| "At least `k`" | $P(X\geq k)$ | `sf(k - 1)` |
| "Between `a` and `b` inclusive" | $P(a\leq X\leq b)$ | `cdf(b) - cdf(a - 1)` |

### Typical Mistakes

- Using `sf(k)` for "at least `k`". This excludes `k`.
- Using `cdf(b) - cdf(a)` for an inclusive interval. This excludes `a`.
- Using `1 - cdf(k)` for $P(X\geq k)$ instead of `1 - cdf(k - 1)`.
- Applying the $k-1$ adjustment to a continuous distribution, where it is wrong.

### Correct Approach

Write the probability with $\leq$ or $>$ before choosing the function:

$$
P(X\geq 3)=1-P(X\leq 2), \qquad P(2\leq X\leq 5)=P(X\leq 5)-P(X\leq 1)
$$

## Confusing Population and Sample Standard Deviation

| | Population | Sample |
|---|---|---|
| Divisor | $N$ | $n-1$ |
| Symbol | $\sigma$ | `s` |
| NumPy | `np.std(x)` | `np.std(x, ddof=1)` |
| Pandas | `x.std(ddof=0)` | `x.std()` |

### Typical Mistakes

- Using `np.std(x)` without `ddof=1` for sample data.
- Assuming NumPy and Pandas give the same result. Their defaults differ.
- Dividing by `n` when calculating a sample variance by hand.

### Correct Approach

Data in the exam are almost always a sample. Use the divisor $n-1$ and `ddof=1`.

## Confusing Standard Deviation and Standard Error

| | Standard deviation | Standard error |
|---|---|---|
| Describes | Spread of individual observations | Uncertainty of an estimate |
| Formula | `s` | $s/\sqrt{n}$ |
| As `n` increases | Roughly unchanged | Decreases |

### Typical Mistakes

- Using `s` instead of $s/\sqrt{n}$ in a confidence interval or test statistic.
- Using $\sigma$ instead of $\sigma/\sqrt{n}$ for a probability about a **sample mean**.
- Passing the standard deviation as `scale` in `stats.t.interval()`.
- Dividing by `n` instead of $\sqrt{n}$.
- Interpreting a confidence interval for the mean as the range containing 95% of the observations.

### Correct Approach

$$
t_{obs}=\frac{\bar{x}-\mu_0}{s/\sqrt{n}}, \qquad P(\bar{X}>c)=P\left(Z>\frac{c-\mu}{\sigma/\sqrt{n}}\right)
$$

Ask whether the question concerns one observation (standard deviation) or a mean (standard error).

## Misinterpreting P-Values

The p-value is the probability of data at least as extreme as the observed data, **assuming that $H_0$ is true**.

| Incorrect | Correct |
|---|---|
| "The p-value is the probability that $H_0$ is true." | It is a probability of the data given $H_0$. |
| "A p-value of 0.03 means a 3% chance that the result is random." | It is calculated assuming $H_0$ holds. |
| "$p>0.05$ proves that $H_0$ is true." | $H_0$ is not rejected; it is not proven. |
| "A smaller p-value means a larger effect." | It also depends on the sample size. |
| "$p<0.05$ means the result is important." | Significance is not practical importance. |

### Typical Mistakes

- Rejecting $H_0$ when the p-value is **large**. Reject when $p<\alpha$.
- Reading `5.94e-05` as 5.94 instead of 0.0000594.
- Reading `0.000` in a regression table as exactly zero.
- Concluding "we accept $H_0$" or "the means are equal".
- Using a one-sided p-value where a two-sided test was asked for.

## Misinterpreting Confidence Intervals

| Incorrect | Correct |
|---|---|
| "95% of the observations lie in the interval." | The interval concerns the parameter, not the data. |
| "There is a 95% probability that $\mu$ lies in this interval." | The method captures $\mu$ in 95% of repeated samples. |
| "95% of sample means lie in this interval." | The interval is centred on one sample mean. |
| "A wider interval is more precise." | A narrower interval is more precise. |

### Typical Mistakes

- Using the 0.95 quantile for a 95% two-sided interval. The correct quantile is 0.975.
- Using the normal quantile 1.96 when the standard deviation is estimated from a small sample. Use the t-quantile.
- Using `n` instead of $n-1$ degrees of freedom.
- Reversing the limits in the variance interval. The larger chi-square quantile gives the lower limit.
- Assuming the variance interval is symmetric around $s^2$.
- Believing that a higher confidence level gives a narrower interval. It gives a wider interval.
- Confusing a confidence interval for the mean response with a prediction interval.
- Comparing two separate confidence intervals instead of calculating the interval for the difference.

## Choosing the Wrong Statistical Test

| Mistake | Correct choice |
|---|---|
| Independent two-sample t-test on before-and-after data | Paired t-test |
| Paired t-test on two unrelated groups | Two-sample t-test |
| z-test for a mean with estimated standard deviation | t-test |
| t-test for a proportion | z-test |
| Several t-tests for three or more groups | One-way ANOVA |
| t-test for counts in categories | Chi-square test |
| Pooled t-test without an equal-variance assumption | Welch's t-test |
| One-sided test without a stated direction | Two-sided test |
| Binomial distribution for sampling without replacement from a small population | Hypergeometric distribution |
| Poisson parameter not scaled to the interval | Use $\lambda t$ |

### Wrong Degrees of Freedom

| Method | Correct degrees of freedom | Common mistake |
|---|---|---|
| One-sample t-test | $n-1$ | $n$ |
| Paired t-test | Pairs $-1$ | $2n-2$ |
| Pooled t-test | $n_1+n_2-2$ | $n_1+n_2-1$ |
| Simple linear regression | $n-2$ | $n-1$ |
| Multiple linear regression | $n-(p+1)$ | $n-p$ |
| Chi-square independence | $(r-1)(c-1)$ | $rc-1$ |
| Chi-square goodness-of-fit | $k-1$ | $k$ |
| ANOVA | $k-1$ and $n-k$ | Reversed order |

### Wrong Standard Error for Proportions

| Purpose | Proportion in the standard error |
|---|---|
| Confidence interval for one proportion | $\hat{p}$ |
| Test of one proportion | $p_0$ |
| Confidence interval for two proportions | $\hat{p}_1$ and $\hat{p}_2$ separately |
| Test of two proportions | Pooled $\hat{p}$ |

## Forgetting Test Assumptions

| Method | Assumption that is often forgotten |
|---|---|
| t-tests with small samples | Normally distributed data |
| Paired t-test | Normality of the **differences** |
| Two-sample t-test | Independence between the samples |
| Pooled t-test and ANOVA | Equal variances |
| Variance tests | Normality, even for large samples |
| Proportion z-test | Sufficiently many successes and failures |
| Chi-square tests | All expected counts at least 5 |
| Regression | Linearity, constant variance, normal residuals |
| Binomial distribution | Independent trials with constant `p` |
| Poisson distribution | Constant rate and independent events |
| Bootstrap | A representative sample |

### Typical Mistakes

- Checking normality of $x$ or $y$ in a regression instead of the residuals.
- Checking the **observed** counts instead of the **expected** counts in a chi-square test.
- Believing that a large sample makes the data normal. It only makes the sample mean approximately normal.
- Concluding that a model is valid because $R^2$ is high.
- Reading a QQ-plot with systematic curvature as acceptable.

## Confusing Correlation with Causation

A correlation or a significant regression coefficient shows an association. It does not show that one variable causes the other.

### Possible Explanations for an Association

1. $x$ causes $y$.
2. $y$ causes $x$.
3. A third variable, a confounder, influences both.
4. Coincidence.

### Typical Mistakes

- Concluding causation from an observational study.
- Interpreting a regression slope as the effect of changing $x$ when the data are observational.
- Concluding that there is no relationship because $r\approx 0$. A strong non-linear relationship can have zero correlation.
- Confusing the correlation with the slope. A steep slope does not imply a strong correlation.
- Believing that $R^2$ measures causal strength.
- Squaring `r` incorrectly or forgetting that `r` takes the sign of the slope.

Causal conclusions require a randomised experiment.

## Other Frequent Mistakes

### Probability

- Confusing $P(A\mid B)$ with $P(B\mid A)$.
- Confusing mutually exclusive events with independent events.
- Adding probabilities of events that are not mutually exclusive without subtracting the intersection.
- Multiplying probabilities of events that are not independent.
- Forgetting the complement rule for "at least one": $1-P(\text{none})$.

### Distributions

- Using the rate $\lambda$ as `scale` in `stats.expon()`. The scale is $1/\lambda$.
- Using `stats.uniform(a, b)` instead of `stats.uniform(a, b - a)`.
- Using `stats.lognorm(alpha, beta)` instead of `s=beta, scale=np.exp(alpha)`.
- Mixing units, such as a rate per hour with a time in minutes.
- Giving $e^{\alpha}$ as the mean of a log-normal distribution. It is the median.
- Confusing the geometric distribution's "number of trials" with "number of failures".
- Entering the hypergeometric parameters in the wrong order in SciPy.

### Regression

- Calculating a residual as fitted minus observed. It is observed minus fitted.
- Interpreting the intercept when $x=0$ is far outside the data.
- Extrapolating beyond the range of the data.
- Interpreting a coefficient in multiple regression without "holding the other variables constant".
- Interpreting a dummy coefficient as a comparison with the overall mean instead of the reference category.
- Using $R^2$ instead of adjusted $R^2$ to compare models of different sizes.
- Removing several non-significant predictors at once in backward selection.
- Reading `model.ssr` as the regression sum of squares.

### ANOVA and Chi-Square

- Concluding that all group means differ after a significant F-test.
- Forgetting the Bonferroni correction for post-hoc comparisons.
- Using `n` as the number of observations per group instead of the total number.
- Dividing by the observed count instead of the expected count in the chi-square statistic.
- Using proportions instead of counts in a chi-square test.
- Including the totals when counting rows and columns for the degrees of freedom.

### Simulation and Bootstrap

- Resampling without replacement.
- Drawing bootstrap samples of a different size from the original sample.
- Resampling two groups together instead of separately.
- Using the quantiles 0.05 and 0.95 for a 95% interval.
- Confusing the parametric bootstrap, which simulates from a fitted distribution, with the non-parametric bootstrap, which resamples the data.

### Calculation

- Rounding intermediate results too early.
- Rounding a required sample size down instead of up.
- Forgetting the square root in a standard error.
- Subtracting variances for a difference of independent variables.
- Sign errors in a test statistic, particularly for one-sided tests.

## Exam Strategy

The exam has 30 multiple-choice questions, with +5 points for a correct answer, -1 for an incorrect answer and 0 for an unanswered question.

- A random guess among `k` options has an expected value of $\frac{1}{k}\cdot 5+\frac{k-1}{k}\cdot(-1)=\frac{6-k}{k}$ points. With five options this is $+0.2$ points, so guessing is not penalised on average, and it becomes clearly worthwhile when one or more options can be eliminated.
- Eliminate options that are impossible: probabilities outside $[0,1]$, negative variances, intervals that do not contain the estimate.
- Check the order of magnitude. A confidence interval for a mean must be centred on $\bar{x}$.
- Read whether the question asks for the correct or the incorrect statement.
- Identify the distribution, the tail and the degrees of freedom before comparing code options.
- When options differ only in `ddof`, `equal_var`, a quantile or $k$ versus $k-1$, the question is testing one of the mistakes in this note.

## Final Checklist

- Variance or standard deviation?
- Standard deviation or standard error?
- Sample divisor $n-1$ and `ddof=1`?
- Discrete or continuous, and are the endpoints included?
- Lower tail `cdf()` or upper tail `sf()`?
- One-sided or two-sided?
- Quantile $1-\alpha/2$ for a two-sided interval?
- z or t?
- Paired or independent?
- Correct degrees of freedom?
- Assumptions checked?
- Conclusion stated without claiming that $H_0$ is true?
- Association or causation?
