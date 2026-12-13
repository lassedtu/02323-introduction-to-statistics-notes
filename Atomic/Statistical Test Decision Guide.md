This note is a guide for choosing the correct statistical method. It organises the tests by the type of data, the number of samples and the study design, and lists the assumptions of each test.

## Which Test Should I Use?

Answer the following questions in order.

1. **What type of data is the response?** Numerical or categorical.
2. **What parameter is of interest?** Mean, proportion, variance, or a relationship.
3. **How many groups or samples are there?** One, two, or more than two.
4. **Are the samples paired or independent?**
5. **Are the assumptions satisfied?**

### Main Decision Table

| Response | Groups | Design | Test |
|---|---|---|---|
| Numerical, mean | 1 | | One-sample t-test |
| Numerical, mean | 2 | Paired | Paired t-test |
| Numerical, mean | 2 | Independent | Welch's two-sample t-test |
| Numerical, mean | 3 or more | Independent | One-way ANOVA |
| Numerical, variance | 1 | | Chi-square test for a variance |
| Numerical, variance | 2 | Independent | F-test for two variances |
| Categorical, proportion | 1 | | One-proportion z-test |
| Categorical, proportion | 2 | Independent | Two-proportion z-test |
| Categorical, proportions | 3 or more | Independent | Chi-square test |
| Categorical, several categories | 1 | | Chi-square goodness-of-fit test |
| Two categorical variables | | | Chi-square test of independence |
| Two numerical variables | | | Correlation or simple linear regression |
| Numerical response, several predictors | | | Multiple linear regression |

### Decision Tree

```
What type of response variable?
│
├── Numerical
│   │
│   ├── Comparing means
│   │   ├── One sample ....................... One-sample t-test
│   │   ├── Two samples
│   │   │   ├── Paired ....................... Paired t-test
│   │   │   └── Independent .................. Welch's t-test
│   │   └── Three or more samples ............ One-way ANOVA
│   │
│   ├── Variances
│   │   ├── One sample ....................... Chi-square test for a variance
│   │   └── Two samples ...................... F-test
│   │
│   └── Relationship with other variables
│       ├── One numerical predictor .......... Simple linear regression
│       └── Several predictors ............... Multiple linear regression
│
└── Categorical
    │
    ├── One variable
    │   ├── Two categories ................... One-proportion z-test
    │   └── Several categories ............... Chi-square goodness-of-fit
    │
    └── Two variables or several groups
        ├── 2 x 2 table ...................... Two-proportion z-test
        └── Larger table ..................... Chi-square test of independence
```

## One Sample vs Two Samples

| Situation | Samples | Example |
|---|---|---|
| One group compared with a fixed reference value | One | "Is the mean weight different from 500 g?" |
| Two groups compared with each other | Two | "Do the two machines produce different mean weights?" |
| Several groups compared with each other | Three or more | "Do the four suppliers differ?" |

A one-sample test compares a parameter with a **known number**. A two-sample test compares two **estimated** parameters, both of which are uncertain.

If a question gives a reference value without a sample size or standard deviation, the reference is a fixed number and the test is a one-sample test.

## Paired vs Independent Samples

| | Paired | Independent |
|---|---|---|
| Structure | Each observation has a partner in the other sample | No connection between the observations in the two samples |
| Sample sizes | Always equal | Can differ |
| Typical wording | "Before and after", "the same persons", "each item measured with both methods" | "Two groups", "randomly assigned to", "men and women" |
| Analysis | One-sample t-test on the differences | Two-sample t-test |
| Degrees of freedom | Number of pairs $-1$ | Welch formula or $n_1+n_2-2$ |

Checklist for paired data:
- Are the same units measured twice?
- Can each value in one sample be matched with exactly one value in the other?
- Would reordering one sample destroy information?

If the answer is yes, the data are paired. Equal sample sizes alone do not imply pairing.

## Means vs Proportions

| | Means | Proportions |
|---|---|---|
| Data for each unit | A measured number | Yes or no |
| Summary | $\bar{x}$ and `s` | `x` successes out of `n`, $\hat{p}=x/n$ |
| Distribution | t | Normal |
| Standard error | $s/\sqrt{n}$ | $\sqrt{p(1-p)/n}$ |
| Typical wording | "Average", "mean", measured in units | "Percentage", "proportion", "share", "how many out of" |

If the data are counts of units in categories, the method concerns proportions, not means.

## Categorical vs Numerical Data

| Response | Explanatory variable | Method |
|---|---|---|
| Numerical | None | One-sample t-test, confidence interval |
| Numerical | Categorical with 2 groups | Two-sample t-test |
| Numerical | Categorical with 3 or more groups | One-way ANOVA |
| Numerical | Numerical | Simple linear regression, correlation |
| Numerical | Several, numerical or categorical | Multiple linear regression |
| Categorical | None | Proportion test, goodness-of-fit test |
| Categorical | Categorical | Chi-square test of independence |

## Z or T?

| Situation | Distribution |
|---|---|
| Mean, standard deviation calculated from the sample | t |
| Mean, population standard deviation $\sigma$ given as known | Normal |
| Proportion | Normal |
| Regression coefficient | t |
| Post-hoc comparison after ANOVA | t with $n-k$ degrees of freedom |

When the question provides `s` or raw data, use the t-distribution.

## Welch or Pooled?

| Situation | Test |
|---|---|
| Nothing is stated about the variances | Welch |
| The variances are clearly different | Welch |
| Equal variances are explicitly assumed | Pooled |
| The question refers to $n_1+n_2-2$ degrees of freedom | Pooled |
| `equal_var=False` in the code | Welch |
| `ttest_ind` without `equal_var` | Pooled |

## One-Sided or Two-Sided?

| Wording | Alternative |
|---|---|
| "Differs from", "is different", "has changed" | Two-sided, $\neq$ |
| "Is greater than", "has increased", "exceeds" | One-sided, $>$ |
| "Is less than", "has decreased", "is below" | One-sided, $<$ |

Use a two-sided test unless a direction is explicitly stated.

## Assumptions for Each Test

| Test | Assumptions | How to check |
|---|---|---|
| One-sample t-test | Random sample; normal population or large `n` | QQ-plot, sample size |
| Paired t-test | Independent pairs; normal differences or many pairs | QQ-plot of the differences |
| Welch's t-test | Independent random samples; normal populations or large samples | QQ-plot for each group |
| Pooled t-test | As Welch, and equal variances | Compare standard deviations, box plots |
| One-way ANOVA | Independent observations; normal residuals; equal variances | QQ-plot of residuals, box plots |
| Variance test | Normal population | QQ-plot |
| F-test for two variances | Normal populations; independent samples | QQ-plot for each group |
| One-proportion z-test | Independent trials; $np_0>15$ and $n(1-p_0)>15$ | Count expected successes and failures |
| Two-proportion z-test | Independent samples; at least 10 successes and failures in each | Count successes and failures |
| Chi-square tests | Independent observations; all expected counts at least 5 | Inspect the expected counts |
| Linear regression | Linearity; independent, normal errors with constant variance | Residual plot, QQ-plot of residuals |

### Robustness

| Method | Sensitivity to non-normality |
|---|---|
| t-tests and confidence intervals for means | Robust for moderate and large samples |
| ANOVA | Fairly robust, particularly with equal group sizes |
| Regression inference | Robust for large samples |
| Variance tests and F-test for two variances | Sensitive, even for large samples |

## Parametric vs Non-Parametric Considerations

**Parametric methods** assume a specific distribution, usually the normal distribution, and make inference about its parameters. The t-tests, ANOVA and regression are parametric.

**Non-parametric methods** do not assume a specific distribution.

| | Parametric | Non-parametric |
|---|---|---|
| Assumptions | Specific distribution | Few |
| Power when assumptions hold | Higher | Somewhat lower |
| Validity when assumptions fail | Questionable for small samples | Still valid |
| Parameters | Means, variances | Medians, ranks, any statistic |

### When to Consider Alternatives

- The sample is small and the data are clearly non-normal.
- The data contain extreme outliers.
- The statistic of interest is a median, a quantile or another quantity without a simple formula.

### Options When Assumptions Fail

| Problem | Option |
|---|---|
| Right-skewed positive data | Log transformation, then a t-test on the transformed data |
| Small non-normal sample | Non-parametric bootstrap |
| Inference for a median or quantile | Non-parametric bootstrap |
| Small counts for a proportion | Exact binomial test |
| Small expected counts in a table | Combine categories |
| Unequal variances | Welch's t-test |
| Non-constant variance in regression | Transform the response |

For large samples, the Central Limit Theorem makes methods for means valid even when the data are not normal.

## Confidence Interval or Hypothesis Test?

| Purpose | Method |
|---|---|
| Estimate the size of a parameter or effect | Confidence interval |
| Decide whether a specific claim is compatible with the data | Hypothesis test |
| Assess practical importance | Confidence interval |

The two approaches agree: a two-sided test at level $\alpha$ rejects $H_0$ exactly when the hypothesised value is outside the $100(1-\alpha)\%$ confidence interval.

## Choosing a Distribution for a Probability Question

| Situation | Distribution |
|---|---|
| Number of successes in `n` independent trials | Binomial |
| Number of successes in draws without replacement | Hypergeometric |
| Number of events in a time interval or area | Poisson |
| Number of trials until the first success | Geometric |
| Waiting time between events | Exponential |
| Equally likely values in an interval | Uniform |
| Symmetric measurement, or a mean of many observations | Normal |
| Positive right-skewed measurement | Log-normal |

## Python Functions

| Test | Function |
|---|---|
| One-sample t-test | `stats.ttest_1samp(x, popmean)` |
| Paired t-test | `stats.ttest_rel(x1, x2)` |
| Welch's t-test | `stats.ttest_ind(x1, x2, equal_var=False)` |
| Pooled t-test | `stats.ttest_ind(x1, x2, equal_var=True)` |
| One-way ANOVA | `stats.f_oneway(g1, g2, g3)` |
| One-proportion test | `proportions_ztest(x, n, value=p0, prop_var=p0)` |
| Two-proportion test | `proportions_ztest([x1, x2], [n1, n2])` |
| Exact binomial test | `stats.binomtest(k, n, p)` |
| Goodness-of-fit | `stats.chisquare(f_obs, f_exp)` |
| Independence | `stats.chi2_contingency(table)` |
| Correlation | `stats.pearsonr(x, y)` |
| Regression | `smf.ols("y ~ x", data=df).fit()` |

## Worked Examples

| Scenario | Reasoning | Test |
|---|---|---|
| The fuel consumption of 12 cars is measured with two types of fuel in each car. | Numerical, two measurements on the same cars | Paired t-test |
| The strength of concrete from two suppliers is compared using 15 samples from each. | Numerical, two separate groups | Welch's t-test |
| A filling machine should deliver 500 ml. A sample of 30 bottles is measured. | Numerical, one sample, fixed reference | One-sample t-test |
| The yield from four fertilisers is compared on separate plots. | Numerical, four independent groups | One-way ANOVA |
| In a sample of 500 voters, 270 support a proposal. Is the support above 50%? | Categorical, one proportion | One-proportion z-test, one-sided |
| The defect rate of two production lines is compared. | Categorical, two proportions | Two-proportion z-test |
| Customers from three regions choose between four products. | Two categorical variables | Chi-square test of independence |
| The number of accidents on each weekday is compared with a uniform distribution. | One categorical variable, specified distribution | Chi-square goodness-of-fit test |
| The relationship between temperature and energy consumption is examined. | Two numerical variables | Simple linear regression |
| House price is explained by size, age and location. | Numerical response, several predictors | Multiple linear regression |
| The variability of a new instrument is compared with a specified standard deviation. | One variance | Chi-square test for a variance |
| The median income is estimated from a small skewed sample. | No simple formula for the median | Non-parametric bootstrap |

## Exam Notes

- Identify the type of response first: numerical data lead to means, categorical data lead to proportions or counts.
- A fixed reference value gives a one-sample test; two estimated groups give a two-sample test.
- The same units measured twice are paired.
- Three or more groups require ANOVA, not several t-tests.
- Use the t-distribution for means and the normal distribution for proportions.
- Use Welch's t-test unless equal variances are assumed.
- Use the two-sided alternative unless a direction is stated.
- Counts in a table of two categorical variables require a chi-square test.
- Check the assumptions: normality for small samples, expected counts for chi-square tests.
- Variance tests are sensitive to non-normality.
- When assumptions fail, consider a transformation or the bootstrap.
