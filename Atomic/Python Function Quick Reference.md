This note is a compact overview of all Python functions used in the course, organised by library. Detailed explanations are given in the individual reference notes.

## All Relevant Imports

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import scipy.stats as stats
import statsmodels.api as sm
import statsmodels.formula.api as smf
from statsmodels.stats.proportion import proportion_confint, proportions_ztest
```

| Alias | Library | Used for |
|---|---|---|
| `np` | NumPy | Arrays, descriptive statistics, random numbers |
| `pd` | Pandas | DataFrames, loading and summarising data |
| `plt` | Matplotlib | Plots |
| `stats` | SciPy | Distributions and statistical tests |
| `sm` | `statsmodels` | ANOVA tables, QQ-plots |
| `smf` | `statsmodels` formulas | Regression models |

## SciPy Distribution Functions

### Distributions

| Distribution | Notation | SciPy |
|---|---|---|
| Bernoulli | $Bernoulli(p)$ | `stats.bernoulli(p)` |
| Binomial | $B(n,p)$ | `stats.binom(n, p)` |
| Poisson | $Poisson(\lambda)$ | `stats.poisson(mu=lam)` |
| Geometric | $Geometric(p)$ | `stats.geom(p)` |
| Hypergeometric | $Hypergeometric(M,K,n)$ | `stats.hypergeom(M=M, n=K, N=n)` |
| Uniform | $U(a,b)$ | `stats.uniform(loc=a, scale=b-a)` |
| Normal | $N(\mu,\sigma^2)$ | `stats.norm(loc=mu, scale=sigma)` |
| Exponential | $Exp(\lambda)$ | `stats.expon(scale=1/lam)` |
| Log-normal | $LN(\alpha,\beta^2)$ | `stats.lognorm(s=beta, scale=np.exp(alpha))` |
| t | $t(\nu)$ | `stats.t(df)` |
| Chi-square | $\chi^2(\nu)$ | `stats.chi2(df)` |
| F | $F(\nu_1,\nu_2)$ | `stats.f(dfn, dfd)` |

### Methods

| Method | Returns | Example |
|---|---|---|
| `pmf(k)` | $P(X=k)$, discrete | `stats.binom.pmf(3, 10, 0.3)` |
| `pdf(x)` | Density, continuous | `stats.norm.pdf(1.0)` |
| `cdf(x)` | $P(X\leq x)$ | `stats.norm.cdf(1.96)` |
| `sf(x)` | $P(X>x)$ | `stats.norm.sf(1.96)` |
| `ppf(p)` | Quantile | `stats.norm.ppf(0.975)` |
| `isf(p)` | Upper quantile | `stats.norm.isf(0.025)` |
| `rvs(size)` | Random observations | `stats.norm.rvs(size=100)` |
| `mean()`, `var()`, `std()` | Theoretical moments | `stats.binom(10, 0.3).mean()` |
| `interval(c)` | Central interval | `stats.norm.interval(0.95)` |

### Probabilities

| Probability | Continuous | Discrete |
|---|---|---|
| $P(X\leq x)$ | `cdf(x)` | `cdf(x)` |
| $P(X<x)$ | `cdf(x)` | `cdf(x - 1)` |
| $P(X>x)$ | `sf(x)` | `sf(x)` |
| $P(X\geq x)$ | `sf(x)` | `sf(x - 1)` |
| $P(X=x)$ | `0` | `pmf(x)` |
| $P(a\leq X\leq b)$ | `cdf(b) - cdf(a)` | `cdf(b) - cdf(a - 1)` |

### Critical Values

| Purpose | Code |
|---|---|
| 95% interval, normal | `stats.norm.ppf(0.975)` |
| 95% interval, t | `stats.t.ppf(0.975, df=n-1)` |
| 99% interval, t | `stats.t.ppf(0.995, df=n-1)` |
| 95% interval, variance | `stats.chi2.ppf([0.025, 0.975], df=n-1)` |
| Chi-square test, 5% | `stats.chi2.ppf(0.95, df)` |
| F-test, 5% | `stats.f.ppf(0.95, dfn, dfd)` |

### P-Values

| Test statistic | Code |
|---|---|
| z, two-sided | `2 * stats.norm.sf(abs(z_obs))` |
| t, two-sided | `2 * stats.t.sf(abs(t_obs), df)` |
| t, upper one-sided | `stats.t.sf(t_obs, df)` |
| t, lower one-sided | `stats.t.cdf(t_obs, df)` |
| Chi-square | `stats.chi2.sf(chi2_obs, df)` |
| F | `stats.f.sf(f_obs, dfn, dfd)` |

## Statistical Test Functions

| Test | Code |
|---|---|
| One-sample t-test | `stats.ttest_1samp(x, popmean=mu0)` |
| Welch's two-sample t-test | `stats.ttest_ind(x1, x2, equal_var=False)` |
| Pooled two-sample t-test | `stats.ttest_ind(x1, x2, equal_var=True)` |
| Two-sample t-test from summaries | `stats.ttest_ind_from_stats(m1, s1, n1, m2, s2, n2, equal_var=False)` |
| Paired t-test | `stats.ttest_rel(x1, x2)` |
| Exact binomial test | `stats.binomtest(k, n, p=p0)` |
| One-proportion z-test | `proportions_ztest(x, n, value=p0, prop_var=p0)` |
| Two-proportion z-test | `proportions_ztest([x1, x2], [n1, n2])` |
| Chi-square goodness-of-fit | `stats.chisquare(f_obs, f_exp=expected)` |
| Chi-square independence | `stats.chi2_contingency(table)` |
| One-way ANOVA | `stats.f_oneway(g1, g2, g3)` |
| Correlation test | `stats.pearsonr(x, y)` |
| Simple linear regression | `stats.linregress(x, y)` |
| Normality test | `stats.shapiro(x)` |

### Confidence Intervals

| Interval | Code |
|---|---|
| Mean | `stats.t.interval(0.95, df=n-1, loc=mean, scale=se)` |
| Mean, from data | `stats.ttest_1samp(x, 0).confidence_interval(0.95)` |
| Difference of means | `stats.ttest_ind(x1, x2, equal_var=False).confidence_interval(0.95)` |
| Paired difference | `stats.ttest_rel(x1, x2).confidence_interval(0.95)` |
| Proportion | `proportion_confint(x, n, alpha=0.05, method="normal")` |
| Regression coefficients | `model.conf_int(alpha=0.05)` |
| Bootstrap | `np.quantile(estimates, [0.025, 0.975])` |

### Descriptive Functions in SciPy

| Function | Returns |
|---|---|
| `stats.describe(x)` | Count, min, max, mean, variance, skewness, kurtosis |
| `stats.sem(x)` | Standard error of the mean |
| `stats.zscore(x)` | Z-scores |
| `stats.iqr(x)` | Interquartile range |
| `stats.probplot(x, dist="norm", plot=plt)` | QQ-plot |

## NumPy Calculations

### Descriptive Statistics

| Quantity | Code |
|---|---|
| Mean | `np.mean(x)` |
| Median | `np.median(x)` |
| Sample variance | `np.var(x, ddof=1)` |
| Sample standard deviation | `np.std(x, ddof=1)` |
| Quantiles | `np.quantile(x, [0.25, 0.5, 0.75])` |
| Percentile | `np.percentile(x, 90)` |
| Minimum and maximum | `np.min(x)`, `np.max(x)` |
| Sum | `np.sum(x)` |
| Cumulative sum | `np.cumsum(x)` |
| Covariance | `np.cov(x, y)[0, 1]` |
| Correlation | `np.corrcoef(x, y)[0, 1]` |
| Weighted mean | `np.average(x, weights=w)` |

### Mathematical Functions

| Function | Code |
|---|---|
| Square root | `np.sqrt(x)` |
| Exponential | `np.exp(x)` |
| Natural logarithm | `np.log(x)` |
| Absolute value | `np.abs(x)` |
| Round up | `np.ceil(x)` |

### Arrays and Filtering

| Task | Code |
|---|---|
| Create an array | `np.array([1, 2, 3])` |
| Integer sequence | `np.arange(1, 7)` |
| Evenly spaced values | `np.linspace(0, 1, 101)` |
| Filter | `x[x > 10]` |
| Count satisfying a condition | `np.sum(x > 10)` |
| Proportion satisfying a condition | `np.mean(x > 10)` |
| Row totals | `table.sum(axis=1)` |
| Column totals | `table.sum(axis=0)` |
| Expected counts | `np.outer(row_totals, column_totals) / n` |

### Random Numbers

| Task | Code |
|---|---|
| Generator with seed | `rng = np.random.default_rng(42)` |
| Normal | `rng.normal(loc=mu, scale=sigma, size=n)` |
| Uniform | `rng.uniform(low=a, high=b, size=n)` |
| Exponential | `rng.exponential(scale=1/lam, size=n)` |
| Binomial | `rng.binomial(n=n, p=p, size=k)` |
| Poisson | `rng.poisson(lam=lam, size=k)` |
| Integers | `rng.integers(1, 7, size=k)` |
| Bootstrap sample | `rng.choice(x, size=len(x), replace=True)` |
| Many samples | `rng.normal(mu, sigma, size=(k, n))` |

## Pandas Operations

| Task | Code |
|---|---|
| Load a CSV file | `pd.read_csv("file.csv")` |
| Create a DataFrame | `pd.DataFrame({"x": x, "y": y})` |
| First rows | `df.head()` |
| Dimensions | `df.shape` |
| Column types | `df.dtypes` |
| Select a column | `df["x"]` |
| Select several columns | `df[["x", "y"]]` |
| Select by position | `df.iloc[0:5]` |
| Select by label | `df.loc[rows, "x"]` |
| Filter rows | `df[df["x"] > 10]` |
| Filter with two conditions | `df[(df["x"] > 10) & (df["g"] == "A")]` |
| Values for one group | `df.loc[df["g"] == "A", "x"]` |
| New column | `df["z"] = df["x"] / df["y"]` |
| Missing values per column | `df.isna().sum()` |
| Remove missing values | `df.dropna()` |
| Summary | `df.describe()` |
| Mean, standard deviation | `df["x"].mean()`, `df["x"].std()` |
| Quantile | `df["x"].quantile(0.25)` |
| Frequencies | `df["g"].value_counts()` |
| Proportions | `df["g"].value_counts(normalize=True)` |
| Statistics by group | `df.groupby("g")["x"].agg(["count", "mean", "std"])` |
| Contingency table | `pd.crosstab(df["a"], df["b"])` |
| Row proportions | `pd.crosstab(df["a"], df["b"], normalize="index")` |
| Correlation matrix | `df.corr(numeric_only=True)` |

## Statsmodels Functions

### Regression

| Task | Code |
|---|---|
| Simple regression | `model = smf.ols("y ~ x", data=df).fit()` |
| Multiple regression | `smf.ols("y ~ x1 + x2", data=df).fit()` |
| Categorical predictor | `smf.ols("y ~ x + C(g)", data=df).fit()` |
| Interaction | `smf.ols("y ~ x1 * x2", data=df).fit()` |
| Summary | `print(model.summary())` |
| Coefficients | `model.params` |
| Standard errors | `model.bse` |
| t-statistics | `model.tvalues` |
| P-values | `model.pvalues` |
| Confidence intervals | `model.conf_int()` |
| Fitted values | `model.fittedvalues` |
| Residuals | `model.resid` |
| Predictions | `model.predict(new_data)` |
| Prediction intervals | `model.get_prediction(new_data).summary_frame(alpha=0.05)` |
| $R^2$, adjusted $R^2$ | `model.rsquared`, `model.rsquared_adj` |
| Residual standard error | `np.sqrt(model.mse_resid)` |

### ANOVA

| Task | Code |
|---|---|
| Fit the model | `model = smf.ols("y ~ C(group)", data=df).fit()` |
| ANOVA table | `sm.stats.anova_lm(model)` |
| Compare nested models | `sm.stats.anova_lm(small, large)` |
| Pairwise comparisons | `model.t_test_pairwise("C(group)", method="bonferroni")` |

### Proportions

| Task | Code |
|---|---|
| Confidence interval | `proportion_confint(x, n, alpha=0.05, method="normal")` |
| One-proportion test | `proportions_ztest(x, n, value=p0, prop_var=p0)` |
| Two-proportion test | `proportions_ztest([x1, x2], [n1, n2])` |

### Diagnostics

| Task | Code |
|---|---|
| QQ-plot | `sm.qqplot(x, line="q")` |
| QQ-plot of residuals | `sm.qqplot(model.resid, line="q")` |
| Residual plot | `plt.scatter(model.fittedvalues, model.resid)` |

## Plots

| Plot | Code |
|---|---|
| Histogram | `plt.hist(x, bins=20)` |
| Density histogram | `plt.hist(x, bins=20, density=True)` |
| Box plot | `plt.boxplot(x)` |
| Box plots by group | `df.boxplot(column="x", by="g")` |
| Scatter plot | `plt.scatter(x, y)` |
| Line plot | `plt.plot(x, y)` |
| Bar chart | `plt.bar(categories, counts)` |
| Empirical CDF | `plt.ecdf(x)` |
| Horizontal line | `plt.axhline(0)` |
| Labels and title | `plt.xlabel("x")`, `plt.ylabel("y")`, `plt.title("Title")` |
| Show the plot | `plt.show()` |

## Common Argument Conventions

### Divisors: `ddof`

| Function | Default | For sample statistics |
|---|---|---|
| `np.var()`, `np.std()` | `ddof=0` | Add `ddof=1` |
| `np.cov()` | `ddof=1` | Default is correct |
| `stats.zscore()` | `ddof=0` | Add `ddof=1` |
| `stats.sem()`, `stats.tstd()` | `ddof=1` | Default is correct |
| Pandas `var()`, `std()` | `ddof=1` | Default is correct |

### Distribution Parameters

| Distribution | Course notation | SciPy argument |
|---|---|---|
| Normal | Variance $\sigma^2$ | `scale=sigma` (standard deviation) |
| Exponential | Rate $\lambda$ | `scale=1/lam` (mean) |
| Uniform | Limits `a` and `b` | `loc=a`, `scale=b-a` |
| Log-normal | $\alpha$ and $\beta$ | `s=beta`, `scale=np.exp(alpha)` |
| Poisson | $\lambda$ | `mu` |
| Hypergeometric | $M$, $K$, $n$ | `M`, `n`, `N` |
| F | $\nu_1$, $\nu_2$ | `dfn`, `dfd` |

### Confidence Level and Alpha

| Function | Argument | For 95% |
|---|---|---|
| `stats.t.ppf()`, `stats.norm.ppf()` | Cumulative probability | `0.975` |
| `stats.t.interval()`, `stats.norm.interval()` | Confidence level | `0.95` |
| `.confidence_interval()` | Confidence level | `0.95` |
| `proportion_confint()` | `alpha` | `0.05` |
| `model.conf_int()` | `alpha` | `0.05` |
| `np.quantile()` on bootstrap estimates | Quantiles | `[0.025, 0.975]` |

### Alternatives

| Library | Two-sided | Upper | Lower |
|---|---|---|---|
| SciPy | `"two-sided"` | `"greater"` | `"less"` |
| `statsmodels` | `"two-sided"` | `"larger"` | `"smaller"` |

### Other Conventions

| Convention | Meaning |
|---|---|
| `equal_var=False` | Welch's t-test; the default `True` is the pooled test |
| `correction=False` | No continuity correction in `chi2_contingency()` for $2\times 2$ tables |
| `replace=True` | Sampling with replacement |
| `axis=0` | One result per column |
| `axis=1` | One result per row |
| `size=(k, n)` | `k` samples of `n` observations |
| `normalize="index"` | Row proportions in `pd.crosstab()` |
| `C(variable)` | Treat as categorical in a formula |
| `x[0]` | First element; indexing starts at `0` |
| `x[1:4]` | Elements 1, 2 and 3; the end is excluded |
| `np.log()` | Natural logarithm |
| `**` | Power, such as `x**2` |

## Important Notes

- Use `ddof=1` with `np.std()` and `np.var()` for sample statistics.
- `stats.norm()` takes the standard deviation, not the variance.
- `stats.expon()` takes `scale=1/lambda`.
- For discrete distributions, "at least `k`" is `sf(k - 1)`.
- `ppf()` takes `0.975` for a 95% interval; `interval()` takes `0.95`; `statsmodels` functions take `alpha=0.05`.
- `stats.ttest_ind()` is the pooled test unless `equal_var=False` is specified.
- Test functions return two-sided p-values by default.
- A regression model must be fitted with `.fit()` before results can be read.
