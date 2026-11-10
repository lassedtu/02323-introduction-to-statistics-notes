
A complete checklist of lecture notes and reference material to prepare for the 02323 Introduction to Statistics exam.

The goal is to have a printed reference collection covering every examinable topic, including formulas, statistical interpretation, Python syntax, assumptions, and examples.

## Descriptive Statistics and Data Analysis

- [x] **Introduction to Statistics**
  - Statistical populations and samples
  - Observations, variables and data types
  - Categorical vs numerical variables
  - Discrete vs continuous variables
  - Parameters vs statistics
  - Descriptive vs inferential statistics

- [x] **Measures of Central Tendency**
  - Arithmetic mean
  - Weighted mean
  - Median
  - Mode
  - When to use each measure
  - Sensitivity to outliers

- [x] **Standard Deviation**
  - Population and sample standard deviation
  - Variance
  - Z-scores
  - Empirical rule
  - Python calculations

- [x] **Variance and Covariance**
  - Population and sample variance
  - Covariance
  - Interpretation of positive and negative covariance
  - Relationship between variance and standard deviation

- [x] **Percentiles and Quantiles**
  - Quartiles
  - Percentiles
  - Interquartile range (IQR)
  - Five-number summary
  - Outlier detection using the IQR rule

- [x] **Graphical Representations of Data**
  - Histograms
  - Box plots
  - Scatter plots
  - Bar charts
  - Empirical distribution functions
  - Interpreting distributions and identifying outliers

- [x] **Correlation**
  - Pearson correlation coefficient
  - Interpretation of correlation strength and direction
  - Correlation vs causation
  - Correlation matrix
  - Python calculations

- [x] **Normal Probability Plots and QQ-Plots**
  - Purpose of a QQ-plot
  - Identifying normality
  - Interpreting deviations from a straight line
  - Skewness and heavy tails

## Probability Theory

- [ ] **Basic Probability Theory**
  - Sample spaces and events
  - Event operations: union, intersection and complement
  - Probability rules
  - Mutually exclusive events
  - Independent events
  - Addition and multiplication rules

- [ ] **Conditional Probability**
  - Definition of conditional probability
  - Multiplication rule
  - Independence
  - Tree diagrams
  - Contingency tables

- [ ] **Bayes' Theorem**
  - Bayes' theorem formula
  - Prior and posterior probabilities
  - Total probability theorem
  - Applications and examples

- [ ] **Random Variables**
  - Discrete and continuous random variables
  - Probability mass functions (PMF)
  - Probability density functions (PDF)
  - Cumulative distribution functions (CDF)
  - Expected value
  - Variance and standard deviation

- [ ] **CDFs and PDFs**
  - [x] Definition of CDF
  - [x] Definition of PDF
  - [ ] Relationship between PDF and CDF
  - [ ] Calculating probabilities using CDFs
  - [ ] Discrete vs continuous distributions
  - [ ] Interpreting distribution functions

## Probability Distributions

### Discrete Distributions

- [x] **Bernoulli Distribution**
  - One trial with two possible outcomes
  - PMF, expected value and variance
  - `stats.bernoulli()`

- [x] **Binomial Distribution**
  - Fixed number of independent trials
  - PMF, expected value and variance
  - Probability calculations
  - `stats.binom()`

- [x] **Poisson Distribution**
  - Number of events within a fixed interval
  - Rate parameter and expected value
  - PMF and variance
  - `stats.poisson()`
  - Relationship to the binomial distribution

- [x] **Geometric Distribution**
  - Number of trials until first success
  - PMF, expected value and variance
  - Memoryless property
  - `stats.geom()`

- [x] **Hypergeometric Distribution**
  - Sampling without replacement
  - PMF, expected value and variance
  - Difference between binomial and hypergeometric
  - `stats.hypergeom()`

### Continuous Distributions

- [ ] **Uniform Distribution**
  - Continuous uniform distribution
  - PDF, CDF, expected value and variance
  - `stats.uniform()`

- [ ] **Normal Distribution**
  - Normal distribution and its parameters
  - PDF and CDF
  - Standard normal distribution
  - Standardisation and z-scores
  - Empirical rule
  - `stats.norm()`

- [ ] **Exponential Distribution**
  - Waiting times between events
  - Rate parameter
  - PDF, CDF, expected value and variance
  - Memoryless property
  - `stats.expon()`

- [ ] **Log-Normal Distribution**
  - Relationship to the normal distribution
  - Logarithmic transformation
  - PDF, expected value and variance
  - `stats.lognorm()`

### Distributions Used in Statistical Inference

- [ ] **Student's t-Distribution**
  - Degrees of freedom
  - Relationship to the normal distribution
  - When to use the t-distribution
  - `stats.t()`

- [ ] **Chi-Square Distribution**
  - Degrees of freedom
  - Shape and properties
  - Applications in variance estimation and hypothesis testing
  - `stats.chi2()`

- [ ] **F-Distribution**
  - Numerator and denominator degrees of freedom
  - Relationship to ratios of variances
  - Applications in ANOVA and regression
  - `stats.f()`

### Distribution Comparison

- [ ] **Probability Distribution Comparison Table**
  - Discrete vs continuous distributions
  - Parameters and assumptions
  - PMFs and PDFs
  - Expected values and variances
  - Appropriate use cases
  - Corresponding SciPy functions

## Estimation and Confidence Intervals

- [ ] **Estimation Theory**
  - Population parameters and sample statistics
  - Point estimates
  - Estimators and estimates
  - Bias and unbiased estimators
  - Consistency
  - Standard error
  - Sampling distributions

- [ ] **Confidence Intervals - Fundamentals**
  - Meaning of a confidence interval
  - Confidence level
  - Margin of error
  - Critical values
  - Standard error
  - Interpretation of confidence intervals

- [ ] **Confidence Intervals for One Population**
  - Confidence interval for a population mean
  - Known vs unknown population standard deviation
  - Z-intervals and t-intervals
  - Confidence interval for a population proportion
  - Confidence interval for population variance
  - Assumptions and conditions

- [ ] **Confidence Intervals for Two Populations**
  - Difference between two population means
  - Independent samples
  - Paired samples
  - Difference between two proportions
  - Standard errors and degrees of freedom
  - Interpretation of results

- [ ] **Confidence Interval Python Reference**
  - `stats.norm.ppf()`
  - `stats.t.ppf()`
  - `stats.norm.interval()`
  - `stats.t.interval()`
  - `statsmodels.stats.proportion.proportion_confint()`
  - Manual confidence interval calculations

## Hypothesis Testing

- [ ] **Hypothesis Testing Fundamentals**
  - Null hypothesis (H0)
  - Alternative hypothesis (H1)
  - Test statistics
  - Significance level (alpha)
  - P-values
  - Critical regions
  - One-sided vs two-sided tests
  - Statistical conclusions and interpretation

- [ ] **Errors and Statistical Significance**
  - Type I errors
  - Type II errors
  - Statistical power
  - Significance vs practical importance
  - Relationship between sample size, power and effect size

- [ ] **Hypothesis Tests for One Population**
  - One-sample z-test
  - One-sample t-test
  - Tests for population proportions
  - Tests for population variance
  - Assumptions and interpretation

- [ ] **Hypothesis Tests for Two Populations**
  - Independent two-sample t-test
  - Paired t-test
  - Welch's t-test
  - Tests for differences between proportions
  - Choosing the appropriate test
  - Assumptions and interpretation

- [ ] **Hypothesis Testing Python Reference**
  - `stats.ttest_1samp()`
  - `stats.ttest_ind()`
  - `stats.ttest_rel()`
  - `stats.chi2_contingency()`
  - `statsmodels.stats.proportion.proportions_ztest()`
  - Interpreting p-values and test outputs

## Simulation and Sampling Methods

- [ ] **Simulation Methods**
  - Random number generation
  - Sampling from probability distributions
  - Monte Carlo simulation
  - Simulating experiments
  - Estimating probabilities through simulation
  - Reproducibility with random seeds

- [ ] **Sampling Distributions and the Central Limit Theorem**
  - Sampling distributions
  - Distribution of the sample mean
  - Central Limit Theorem
  - Standard error of the mean
  - Effect of sample size
  - When normal approximations are appropriate

- [ ] **Bootstrap Methods**
  - Sampling with replacement
  - Bootstrap samples
  - Bootstrap estimates
  - Bootstrap confidence intervals
  - Applications and limitations

## Regression Analysis

- [ ] **Simple Linear Regression**
  - Independent and dependent variables
  - Linear regression model
  - Regression equation
  - Intercept and slope
  - Least squares estimation
  - Residuals
  - Predictions
  - Interpretation of regression coefficients

- [ ] **Regression Model Evaluation**
  - Residual sum of squares (RSS)
  - Total sum of squares (TSS)
  - R-squared
  - Adjusted R-squared
  - Residual standard error
  - Regression assumptions
  - Residual plots
  - Normality and homoscedasticity

- [ ] **Inference in Simple Linear Regression**
  - Testing the regression slope
  - Confidence intervals for coefficients
  - P-values
  - F-tests
  - Interpreting regression output

- [ ] **Multiple Linear Regression**
  - Multiple independent variables
  - Regression model formulation
  - Interpreting coefficients
  - Dummy variables
  - Categorical predictors
  - Interaction terms
  - Adjusted R-squared
  - Multicollinearity
  - Model comparison

- [ ] **Regression Python Reference**
  - `statsmodels.formula.api.ols()`
  - `smf.ols().fit()`
  - `model.summary()`
  - `model.predict()`
  - `model.resid`
  - `model.params`
  - `model.pvalues`
  - `model.conf_int()`
  - Interpreting regression summaries

## Categorical and Count Data

- [ ] **Categorical Data Analysis**
  - Categorical variables
  - Frequency tables
  - Contingency tables
  - Relative frequencies
  - Marginal distributions
  - Conditional distributions

- [ ] **Chi-Square Tests**
  - Chi-square goodness-of-fit test
  - Chi-square test of independence
  - Expected frequencies
  - Observed frequencies
  - Degrees of freedom
  - Test statistic
  - P-value and interpretation
  - `stats.chi2_contingency()`

- [ ] **Proportions and Count Data**
  - Single population proportions
  - Comparing two proportions
  - Binomial tests
  - Normal approximation to binomial
  - Count data and Poisson models
  - `statsmodels.stats.proportion`

## Analysis of Variance (ANOVA)

- [ ] **One-Way ANOVA**
  - Comparing multiple population means
  - Between-group and within-group variation
  - Null and alternative hypotheses
  - F-statistic
  - Degrees of freedom
  - P-values
  - ANOVA assumptions
  - `stats.f_oneway()`
  - `statsmodels` ANOVA tables

- [ ] **ANOVA Interpretation**
  - Sum of squares
  - Mean squares
  - F-ratio
  - Interpreting ANOVA tables
  - What a significant ANOVA result means
  - Post-hoc comparisons
  - Limitations of ANOVA

## Python and Statistical Computing

- [ ] **NumPy Reference**
  - Arrays and array operations
  - Mean, median and standard deviation
  - Variance and covariance
  - Percentiles and quantiles
  - Random number generation
  - Filtering and indexing

- [ ] **Pandas Reference**
  - Loading CSV files
  - DataFrames and Series
  - Selecting columns and rows
  - Filtering observations
  - Handling missing values
  - Grouping and aggregation
  - Descriptive statistics

- [ ] **SciPy Statistics Reference**
  - Creating distributions
  - `pmf()` and `pdf()`
  - `cdf()` and `sf()`
  - `ppf()` and `isf()`
  - `rvs()`
  - `mean()`, `var()` and `std()`
  - `stats.describe()`
  - `stats.zscore()`
  - Common statistical tests

- [ ] **Statsmodels Reference**
  - Linear regression
  - Regression summaries
  - Confidence intervals
  - Proportion tests
  - ANOVA
  - Statistical model output

- [ ] **Python Output Interpretation**
  - Reading SciPy test results
  - Reading p-values
  - Reading confidence intervals
  - Interpreting regression summaries
  - Interpreting ANOVA tables
  - Understanding degrees of freedom
  - Recognising common Python output fields

## Exam Reference Sheets

- [ ] **Complete Formula Sheet**
  - All probability formulas
  - Distribution PMFs and PDFs
  - Expected values and variances
  - Standard errors
  - Confidence interval formulas
  - Hypothesis test statistics
  - Regression formulas
  - ANOVA formulas

- [ ] **Statistical Test Decision Guide**
  - Which test should I use?
  - One sample vs two samples
  - Paired vs independent samples
  - Means vs proportions
  - Categorical vs numerical data
  - Parametric vs non-parametric considerations
  - Assumptions for each test

- [ ] **Python Function Quick Reference**
  - All relevant imports
  - SciPy distribution functions
  - Statistical test functions
  - NumPy calculations
  - Pandas operations
  - Statsmodels functions
  - Common argument conventions

- [ ] **Statistical Notation and Terminology**
  - English statistical terminology
  - Mathematical notation
  - Population vs sample notation
  - Greek letters
  - Common abbreviations
  - Interpretation of common exam wording

- [ ] **Common Exam Mistakes**
  - Confusing variance and standard deviation
  - Confusing PMF and PDF
  - Using `cdf()` instead of `sf()`
  - Incorrect inclusive probability intervals
  - Confusing population and sample standard deviation
  - Confusing standard deviation and standard error
  - Misinterpreting p-values
  - Misinterpreting confidence intervals
  - Choosing the wrong statistical test
  - Forgetting test assumptions
  - Confusing correlation with causation

---

## Important Course Resources

- [Course website](https://02323.compute.dtu.dk/)
- [Course agendas and weekly lecture material](https://02323.compute.dtu.dk/agendas)
- [Previous exams and solutions](https://02323.compute.dtu.dk/PreviousExams)
- [Distribution, notation and Python reference PDF](https://www2.compute.dtu.dk/courses/introstat/slides02323/distributions_notations_python.pdf)
- [DTU course description](https://kurser.dtu.dk/course/02323)

## Exam Information

- **Course:** 02323 Introduction to Statistics
- **Exam date:** 19 December 2026
- **Duration:** 4 hours
- **Format:** 30 multiple-choice questions
- **Scoring:** +5 points for a correct answer, -1 for an incorrect answer, 0 for unanswered questions
- **Allowed aids:** Written reference material and TI-30XS/TI-30XB calculator
- **Digital aids:** Not permitted, apart from the permitted calculator

The goal is not just to recognise formulas. Every note should explain when to use a method, what its assumptions are, how to calculate the result, and how to interpret it.