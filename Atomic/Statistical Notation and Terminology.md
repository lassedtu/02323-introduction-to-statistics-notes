This note explains the mathematical notation, Greek letters, abbreviations and terminology used in the course, and how common exam wording translates into statistical statements.

## Population vs Sample Notation

Greek letters usually denote unknown population parameters. Latin letters denote statistics calculated from a sample.

| Quantity | Population parameter | Sample statistic |
|---|---|---|
| Size | $N$ | $n$ |
| Mean | $\mu$ | $\bar{x}$ |
| Variance | $\sigma^2$ | $s^2$ |
| Standard deviation | $\sigma$ | $s$ |
| Proportion | $p$ | $\hat{p}$ |
| Covariance | $\sigma_{xy}$ | $s_{xy}$ |
| Correlation | $\rho$ | $r$ |
| Regression intercept | $\beta_0$ | $\hat{\beta}_0$ |
| Regression slope | $\beta_1$ | $\hat{\beta}_1$ |
| Error standard deviation | $\sigma$ | $\hat{\sigma}$ |
| Poisson rate | $\lambda$ | $\hat{\lambda}$ |

### Symbols Above Letters

| Notation | Name | Meaning |
|---|---|---|
| $\bar{x}$ | Bar | Sample mean |
| $\hat{\theta}$ | Hat | Estimate or estimator of $\theta$ |
| $\hat{y}$ | Hat | Fitted or predicted value |
| $\hat{\theta}^*$ | Star | Bootstrap or simulated value |
| $\tilde{x}$ | Tilde | Sometimes used for the median |

### Capital and Lowercase Letters

| Notation | Meaning |
|---|---|
| $X$ | Random variable, before it is observed |
| $x$ | Observed value of the random variable |
| $\bar{X}$ | Sample mean as a random variable (estimator) |
| $\bar{x}$ | Observed sample mean (estimate) |
| $S^2$ | Sample variance as a random variable |
| $s^2$ | Observed sample variance |

## Greek Letters

| Letter | Name | Typical meaning |
|---|---|---|
| $\alpha$ | Alpha | Significance level; ANOVA group effect; log-normal parameter |
| $\beta$ | Beta | Type II error probability; regression coefficient; log-normal parameter |
| $\delta$ | Delta | Difference or effect size |
| $\varepsilon$ | Epsilon | Random error in a model |
| $\theta$ | Theta | A general parameter |
| $\lambda$ | Lambda | Rate in the Poisson and exponential distributions |
| $\mu$ | Mu | Population mean |
| $\nu$ | Nu | Degrees of freedom |
| $\pi$ | Pi | The constant 3.14159 |
| $\rho$ | Rho | Population correlation |
| $\sigma$ | Sigma | Population standard deviation |
| $\Sigma$ | Capital sigma | Summation |
| $\tau$ | Tau | Sometimes used for treatment effects |
| $\Phi$ | Capital phi | CDF of the standard normal distribution |
| $\chi^2$ | Chi-square | Chi-square distribution or test statistic |
| $\Omega$ | Capital omega | Sample space |

Several letters have more than one meaning. The context determines which is intended: $\beta$ is a regression coefficient in a regression question and the Type II error probability in a question about power.

## Mathematical Notation

### Sums and Products

| Notation | Meaning |
|---|---|
| $\sum_{i=1}^{n}x_i$ | $x_1+x_2+\cdots+x_n$ |
| $\prod_{i=1}^{n}x_i$ | $x_1\cdot x_2\cdots x_n$ |
| $n!$ | Factorial, $n\cdot(n-1)\cdots 2\cdot 1$ |
| $\binom{n}{k}$ | Binomial coefficient, "`n` choose `k`" |
| $\lvert x\rvert$ | Absolute value |
| $x_{(i)}$ | The `i`-th smallest observation (order statistic) |

### Sets and Events

| Notation | Meaning |
|---|---|
| $\Omega$ | Sample space |
| $\varnothing$ | Empty set, impossible event |
| $A\cup B$ | Union: $A$ or $B$ |
| $A\cap B$ | Intersection: $A$ and $B$ |
| $A^c$ | Complement: not $A$ |
| $x\in A$ | $x$ belongs to $A$ |

### Probability

| Notation | Meaning |
|---|---|
| $P(A)$ | Probability of event $A$ |
| $P(A\mid B)$ | Probability of $A$ given $B$ |
| $P(X=x)$ | Probability that $X$ equals $x$ |
| $P(X\leq x)$ | Probability that $X$ is at most $x$ |
| $f(x)$ | PMF or PDF |
| $F(x)$ | CDF, $P(X\leq x)$ |
| $E(X)$ | Expected value |
| $Var(X)$ | Variance |
| $Cov(X,Y)$ | Covariance |

### Distributions

| Notation | Meaning |
|---|---|
| $X\sim N(\mu,\sigma^2)$ | $X$ follows a normal distribution |
| $\sim$ | "Is distributed as" |
| $\approx$ | "Is approximately" |
| i.i.d. | Independent and identically distributed |
| $Z$ | Standard normal variable |
| $T$ | t-distributed variable |

**Important:** In $N(\mu,\sigma^2)$ the second parameter is the variance. $N(10,4)$ has standard deviation 2. Writing the parameter as a square, such as $N(10,2^2)$, makes this explicit.

### Quantiles

| Notation | Meaning |
|---|---|
| $z_p$ | The `p` quantile of the standard normal distribution: $P(Z\leq z_p)=p$ |
| $z_{1-\alpha/2}$ | Quantile for a two-sided interval; 1.96 for $\alpha=0.05$ |
| $t_{1-\alpha/2}(\nu)$ | Quantile of the t-distribution with $\nu$ degrees of freedom |
| $\chi^2_{1-\alpha}(\nu)$ | Quantile of the chi-square distribution |
| $F_{1-\alpha}(\nu_1,\nu_2)$ | Quantile of the F-distribution |
| $q_p$ or $x_p$ | The `p` quantile of data or of a distribution |
| $Q_1,Q_2,Q_3$ | Quartiles: the 0.25, 0.50 and 0.75 quantiles |

The subscript is the probability to the **left** of the quantile. $t_{0.975}$ has 97.5% of the distribution below it and 2.5% above it.

### Hypothesis Testing

| Notation | Meaning |
|---|---|
| $H_0$ | Null hypothesis |
| $H_1$ or $H_a$ | Alternative hypothesis |
| $\mu_0$, $p_0$, $\sigma_0^2$ | Hypothesised values under $H_0$ |
| $t_{obs}$, $z_{obs}$ | Observed value of the test statistic |
| $\alpha$ | Significance level |
| $1-\alpha$ | Confidence level |
| $\beta$ | Probability of a Type II error |
| $1-\beta$ | Power |
| $\delta$ | Effect size |

### Regression and ANOVA

| Notation | Meaning |
|---|---|
| $Y_i$ | Response for observation `i` |
| $x_{i,j}$ | Value of predictor `j` for observation `i` |
| $\varepsilon_i$ | Error term |
| $e_i$ | Residual, $y_i-\hat{y}_i$ |
| $S_{xx}$ | $\sum(x_i-\bar{x})^2$ |
| $S_{xy}$ | $\sum(x_i-\bar{x})(y_i-\bar{y})$ |
| $R^2$ | Coefficient of determination |
| `p` | Number of predictors (also used for a proportion or probability) |
| `k` | Number of groups |
| $y_{ij}$ | Observation `j` in group `i` |
| $\bar{y}_i$ | Mean of group `i` |
| $\bar{y}$ | Overall mean |
| $o_{ij}$, $e_{ij}$ | Observed and expected counts |

## Common Abbreviations

| Abbreviation | Meaning |
|---|---|
| PMF | Probability mass function |
| PDF | Probability density function |
| CDF | Cumulative distribution function |
| ECDF | Empirical cumulative distribution function |
| SF | Survival function, $1-F(x)$ |
| PPF | Percent point function, the inverse CDF |
| i.i.d. | Independent and identically distributed |
| CLT | Central Limit Theorem |
| SD | Standard deviation |
| SE, SEM | Standard error, standard error of the mean |
| CV | Coefficient of variation |
| IQR | Interquartile range |
| CI | Confidence interval |
| PI | Prediction interval |
| ME | Margin of error |
| DF, df | Degrees of freedom |
| ANOVA | Analysis of variance |
| SS | Sum of squares |
| SST, TSS | Total sum of squares |
| SSE, RSS | Error or residual sum of squares |
| SS(Tr) | Treatment sum of squares |
| MS, MSE | Mean square, mean squared error |
| LSD | Least significant difference |
| OLS | Ordinary least squares |
| SLR, MLR | Simple and multiple linear regression |
| QQ-plot | Quantile-quantile plot |

## English Statistical Terminology

### Equivalent Terms

| Term | Also called |
|---|---|
| Dependent variable | Response, outcome, $y$ |
| Independent variable | Explanatory variable, predictor, regressor, covariate, $x$ |
| Mean | Average, expected value (for a distribution) |
| Significance level | $\alpha$, level of the test |
| Standard deviation of an estimate | Standard error |
| Residual sum of squares | Sum of squared errors |
| Error | Residual (when estimated), noise |
| Factor | Categorical explanatory variable, treatment |
| Level | Category or group of a factor |
| Categorical variable | Qualitative variable |
| Numerical variable | Quantitative variable |
| Dummy variable | Indicator variable |
| Contingency table | Cross-tabulation, two-way table |
| Mutually exclusive | Disjoint |
| Homoscedasticity | Constant variance, homogeneity of variance |
| Quantile | Percentile (as a percentage), fractile |
| Sampling distribution | Distribution of an estimator |
| Welch's t-test | Two-sample t-test with unequal variances |

### Terms That Are Often Confused

| Term | Meaning | Not to be confused with |
|---|---|---|
| Parameter | Fixed population quantity | Statistic, calculated from a sample |
| Estimator | A formula; a random variable | Estimate, an observed number |
| Standard deviation | Spread of observations | Standard error, spread of an estimate |
| Variance | $\sigma^2$, squared units | Standard deviation, $\sigma$ |
| Independent events | $P(A\cap B)=P(A)P(B)$ | Mutually exclusive events, $P(A\cap B)=0$ |
| Independent samples | Unrelated groups | Paired samples |
| Confidence interval | Range for a parameter | Prediction interval, range for a new observation |
| Significance level | $\alpha$, chosen in advance | P-value, calculated from data |
| Correlation | Strength of linear association | Slope, change in $y$ per unit of $x$ |
| Residual | $y_i-\hat{y}_i$, observed | Error $\varepsilon_i$, unobserved |
| Skewed to the right | Long tail towards large values | Skewed to the left |

### Danish and English Terms

| English | Danish |
|---|---|
| Mean | Middelværdi, gennemsnit |
| Median | Median |
| Variance | Varians |
| Standard deviation | Standardafvigelse, spredning |
| Standard error | Standardfejl |
| Sample | Stikprøve |
| Population | Population |
| Random variable | Stokastisk variabel |
| Expected value | Forventningsværdi, middelværdi |
| Probability | Sandsynlighed |
| Density function | Tæthedsfunktion |
| Distribution function | Fordelingsfunktion |
| Quantile | Fraktil |
| Confidence interval | Konfidensinterval |
| Hypothesis test | Hypotesetest |
| Null hypothesis | Nulhypotese |
| Significance level | Signifikansniveau |
| Degrees of freedom | Frihedsgrader |
| Test statistic | Teststørrelse |
| Critical value | Kritisk værdi |
| Independent | Uafhængig |
| Paired | Parret |
| Regression | Regression |
| Slope | Hældning |
| Intercept | Skæring |
| Residual | Residual |
| Analysis of variance | Variansanalyse |
| Contingency table | Antalstabel, krydstabel |
| Proportion | Andel |
| Outlier | Ekstrem observation |
| Skewed | Skæv |

## Interpretation of Common Exam Wording

### Probability Statements

| Wording | Notation |
|---|---|
| "At most 3", "no more than 3", "3 or fewer" | $P(X\leq 3)$ |
| "Fewer than 3", "less than 3" | $P(X<3)$ |
| "At least 3", "3 or more", "no fewer than 3" | $P(X\geq 3)$ |
| "More than 3", "exceeds 3" | $P(X>3)$ |
| "Exactly 3" | $P(X=3)$ |
| "Between 2 and 5, both included" | $P(2\leq X\leq 5)$ |
| "None" | $P(X=0)$ |
| "At least one" | $1-P(X=0)$ |
| "Given that", "among those who", "if it is known that" | Conditional probability |
| "Both", "and" | Intersection |
| "Either", "or" | Union |

### Estimation and Testing

| Wording | Meaning |
|---|---|
| "Estimate" | Calculate a point estimate, such as $\bar{x}$ or $\hat{p}$ |
| "95% confidence interval" | Use the 0.975 quantile |
| "At significance level 5%" | $\alpha=0.05$ |
| "Is there a significant difference?" | Two-sided test |
| "Can it be shown that ... is larger than ...?" | One-sided test |
| "The usual test" | The standard test for the situation, two-sided at $\alpha=0.05$ |
| "Under the null hypothesis" | Assuming $H_0$ is true |
| "The test statistic" | $t_{obs}$, $z_{obs}$, $\chi^2_{obs}$ or $F_{obs}$ |
| "The critical value" | The quantile that the test statistic is compared with |
| "The evidence against the null hypothesis" | Interpretation of the p-value |
| "Assuming equal variances" | Pooled t-test |
| "No assumption about the variances" | Welch's t-test |
| "Without assuming a distribution" | Non-parametric bootstrap |
| "Assuming the data follow a ... distribution" in a simulation | Parametric bootstrap |

### Conclusions

| Wording | Meaning |
|---|---|
| "Reject the null hypothesis" | $p<\alpha$; the result is statistically significant |
| "Cannot reject", "fail to reject", "accept" | $p\geq\alpha$; the data are compatible with $H_0$ |
| "Significant at the 5% level" | $p<0.05$ |
| "Significant at the 5% level but not at the 1% level" | $0.01<p<0.05$ |
| "Strong evidence against $H_0$" | Small p-value, below 0.01 |
| "No evidence against $H_0$" | Large p-value, above 0.1 |

### Regression

| Wording | Meaning |
|---|---|
| "The expected change in $y$ when $x$ increases by one unit" | The slope $\hat{\beta}_1$ |
| "The expected value of $y$ when $x$ is zero" | The intercept $\hat{\beta}_0$ |
| "The proportion of variation explained" | $R^2$ |
| "The estimate of the residual standard deviation" | $\hat{\sigma}$ |
| "Is there a significant linear relationship?" | Test of $H_0:\beta_1=0$ |
| "The interval for the mean response" | Confidence interval for the line |
| "The interval for a new observation" | Prediction interval |
| "Holding the other variables constant" | Interpretation in multiple regression |

### Multiple-Choice Wording

| Wording | Approach |
|---|---|
| "Which of the following statements is correct?" | Evaluate each statement; exactly one is true |
| "Which statement is not correct?" | Find the single false statement |
| "Which of the following Python expressions calculates ...?" | Check the function, the arguments and the tail |
| "What is the conclusion at significance level $\alpha$?" | Compare the p-value with $\alpha$ and state the decision |
| "None of the above" | Only choose after calculating the result yourself |

## Exam Notes

- Greek letters denote population parameters; Latin letters and hats denote sample estimates.
- Capital letters are random variables; lowercase letters are observed values.
- $N(\mu,\sigma^2)$ contains the variance.
- The subscript of a quantile is the probability to its left.
- $\alpha$ is the significance level and $1-\alpha$ the confidence level.
- $\beta$ can be a Type II error probability or a regression coefficient.
- `p` can be a proportion, a probability, a p-value or the number of predictors.
- "At least" means $\geq$ and "at most" means $\leq$.
- "Given that" indicates a conditional probability.
- SSE and RSS are the same quantity, as are SST and TSS.
- "Fail to reject" is not the same as proving the null hypothesis.
