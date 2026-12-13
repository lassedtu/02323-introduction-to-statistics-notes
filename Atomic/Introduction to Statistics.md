
Statistics is the field of mathematics concerned with collecting, organising, analysing, interpreting and presenting data.

The purpose of statistics is to use data to understand patterns, describe populations and make conclusions about uncertain situations.

Statistics is generally divided into two main branches:

### Descriptive Statistics

Descriptive statistics summarises and describes the characteristics of a dataset.

Examples:
- Calculating the mean, median and mode.
- Measuring variance and standard deviation.
- Creating histograms and box plots.
- Identifying outliers.
- Measuring correlations.

Descriptive statistics only describes the data that has been observed.

### Inferential Statistics

Inferential statistics uses information from a sample to draw conclusions about a larger population.

Examples:
- Estimating a population mean.
- Constructing confidence intervals.
- Performing hypothesis tests.
- Predicting relationships between variables.
- Estimating population proportions.

Inferential statistics involves uncertainty because conclusions are based on a sample rather than the entire population.

## Populations and Samples

### Population

A population is the complete set of individuals, objects or observations that a statistical study is interested in.

Examples:
- All students enrolled at DTU.
- All products manufactured by a company.
- All transactions made by a website.

The population size is usually represented by `N`.

### Sample

A sample is a subset of a population selected for analysis.

Instead of measuring every member of a population, researchers collect data from a smaller group.

The sample size is usually represented by `n`.

A good sample should represent the population as accurately as possible.

### Population vs Sample

| Concept | Population | Sample |
|---|---|---|
| Meaning | Entire group | Subset of the group |
| Size | `N` | `n` |
| Mean | $$\mu$$ | $$\bar{x}$$ |
| Variance | $$\sigma^2$$ | $$s^2$$ |
| Standard deviation | $$\sigma$$ | `s` |
| Proportion | $$p$$ | $$\hat{p}$$ |

Population values are called **parameters**.

Sample values are called **statistics**.

Statistics are used to estimate unknown population parameters.

## Parameters and Statistics

A parameter describes a characteristic of an entire population.

A statistic describes a characteristic calculated from a sample.

For example, if we want to know the average height of all DTU students:

- The true average height of all students is a population parameter.
- The average height of 100 randomly selected students is a sample statistic.

Common parameters and statistics:

| Property | Population parameter | Sample statistic |
|---|---|---|
| Mean | $$\mu$$ | $$\bar{x}$$ |
| Variance | $$\sigma^2$$ | $$s^2$$ |
| Standard deviation | $$\sigma$$ | `s` |
| Proportion | $$p$$ | $$\hat{p}$$ |

## Types of Data

Data can be classified into two main categories: categorical and numerical.

### Categorical Data

Categorical data represents groups, labels or categories.

Examples:
- Eye colour.
- Country of residence.
- Product category.
- Operating system.

Categorical data is divided into two types.

**Nominal data**

Categories without a natural order.

Examples:
- Blood type.
- Country.
- Browser type.

**Ordinal data**

Categories with a meaningful order, but where the differences between categories are not necessarily measurable.

Examples:
- Satisfaction ratings: poor, average, good, excellent.
- Education levels.
- Small, medium and large.

### Numerical Data

Numerical data represents quantities that can be measured or counted.

Examples:
- Age.
- Height.
- Number of website visitors.
- Temperature.
- Income.

Numerical data is divided into two types.

**Discrete data**

Values that can be counted and typically take distinct, separate values.

Examples:
- Number of students in a classroom.
- Number of defective products.
- Number of website requests.

**Continuous data**

Values that can take any value within a range.

Examples:
- Height.
- Weight.
- Time.
- Temperature.

### Data Type Comparison

| Type | Description | Example |
|---|---|---|
| Nominal | Categories without order | Eye colour |
| Ordinal | Ordered categories | Satisfaction rating |
| Discrete | Countable numerical values | Number of students |
| Continuous | Measurable numerical values | Height |

## Variables and Observations

A **variable** is a characteristic that can take different values between observations.

Examples:
- Age.
- Height.
- Gender.
- Number of purchases.

An **observation** is one recorded instance of data.

For example, a dataset containing information about 100 students has:
- 100 observations.
- Potentially several variables for each observation.

A dataset can be represented as a table where rows represent observations and columns represent variables.

| Student | Age | Height | Study programme |
|---|---:|---:|---|
| A | 21 | 182 | Software |
| B | 23 | 175 | Physics |
| C | 20 | 168 | Mathematics |

## Sampling Methods

Sampling methods describe how observations are selected from a population.

### Simple Random Sampling

Every member of the population has an equal probability of being selected.

This helps reduce selection bias.

### Systematic Sampling

Select observations at regular intervals from an ordered population.

For example, selecting every 10th customer.

### Stratified Sampling

Divide the population into subgroups called strata, then randomly sample from each subgroup.

For example, dividing students by study programme and sampling from each programme.

This ensures that important subgroups are represented.

### Cluster Sampling

Divide the population into clusters, randomly select some clusters and collect observations from those clusters.

For example, randomly selecting several university classes and surveying every student in those classes.

### Convenience Sampling

Select observations based on availability or ease of access.

For example, surveying people who happen to be nearby.

This method can introduce substantial sampling bias.

### Sampling Method Comparison

| Method | Description |
|---|---|
| Simple random | Randomly select individuals |
| Systematic | Select every kth individual |
| Stratified | Sample from every subgroup |
| Cluster | Randomly select entire groups |
| Convenience | Select easily accessible individuals |

## Bias and Sampling Errors

### Sampling Bias

Sampling bias occurs when the method of selecting observations systematically favours certain members of the population.

This can make the sample unrepresentative.

Examples:
- Surveying only university students when studying the entire population.
- Using an online survey that excludes people without internet access.
- Only surveying customers who recently made a purchase.

### Nonresponse Bias

Nonresponse bias occurs when individuals selected for a study do not respond, and those who respond differ systematically from those who do not.

### Selection Bias

Selection bias occurs when the selection process makes some members of the population more likely to be included than others.

### Sampling Error

Sampling error is the natural difference between a sample statistic and the true population parameter.

It occurs because a sample only represents part of the population.

Sampling error generally decreases as sample size increases, assuming the sampling method is appropriate.

**Important:** Increasing sample size does not automatically eliminate sampling bias.

## Observational Studies and Experiments

### Observational Study

An observational study collects data without deliberately changing or controlling the conditions experienced by participants.

Researchers observe existing behaviour or characteristics.

Example:

Studying whether students who sleep longer tend to achieve higher exam grades.

Observational studies can identify associations but generally cannot establish causation on their own.

### Controlled Experiment

A controlled experiment deliberately assigns treatments or conditions to participants to investigate their effects.

Example:

Randomly assigning students to two study methods and comparing their exam results.

Random assignment helps reduce confounding and supports conclusions about causation.

### Key Differences

| Observational Study | Controlled Experiment |
|---|---|
| Researchers observe | Researchers assign treatments |
| No deliberate intervention | Deliberate intervention |
| Can identify associations | Can provide evidence of causation |
| More vulnerable to confounding | Randomisation helps control confounding |

## Confounding Variables

A confounding variable is a variable that is related to both the explanatory variable and the response variable, potentially distorting the observed relationship.

Example:

An observational study finds that people who drink more coffee have higher stress levels.

Workload could be a confounding variable because:
- People with heavier workloads may drink more coffee.
- People with heavier workloads may also experience more stress.

The observed association between coffee consumption and stress may therefore be influenced by workload.

## Correlation vs Causation

Correlation describes the relationship between two variables.

Causation means that changes in one variable directly produce changes in another.

A correlation does not necessarily imply causation.

Possible explanations for a correlation:
- One variable causes the other.
- The second variable causes the first.
- A confounding variable affects both.
- The relationship is coincidental.

## Statistical Notation

| Symbol | Meaning |
|---|---|
| $$N$$ | Population size |
| $$n$$ | Sample size |
| $$\mu$$ | Population mean |
| $$\bar{x}$$ | Sample mean |
| $$\sigma^2$$ | Population variance |
| $$s^2$$ | Sample variance |
| $$\sigma$$ | Population standard deviation |
| `s` | Sample standard deviation |
| $$p$$ | Population proportion or probability |
| $$\hat{p}$$ | Sample proportion |
| $$X$$ | Random variable |
| $$x$$ | Observed value |
| $$E(X)$$ | Expected value of a random variable |
| $$Var(X)$$ | Variance of a random variable |

## Using Python

The following libraries are useful for introductory statistical analysis.

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import scipy.stats as stats
import statsmodels.api as sm
import statsmodels.formula.api as smf
import statsmodels.stats.power as smp
import statsmodels.stats.proportion as smprop
```

### Loading and Inspecting Data

```python
# Load a CSV dataset
df = pd.read_csv("data.csv")

# Display the first 5 observations
df.head()

# Number of rows and columns
df.shape

# Column names and data types
df.info()

# Summary statistics
df.describe()

# Check for missing values
df.isnull().sum()
```

### Identifying Data Types

```python
# Data types of all columns
df.dtypes

# Select numerical columns
df.select_dtypes(include="number")

# Select categorical columns
df.select_dtypes(include="object")
```

### Basic Descriptive Statistics

```python
# Mean
df["age"].mean()

# Median
df["age"].median()

# Mode
df["age"].mode()

# Variance
df["age"].var()

# Standard deviation
df["age"].std()

# Minimum and maximum
df["age"].min()
df["age"].max()

# Quartiles
df["age"].quantile([0.25, 0.5, 0.75])
```

## Quick Reference

| Concept | Definition |
|---|---|
| Population | Entire group being studied |
| Sample | Subset of a population |
| Parameter | Numerical property of a population |
| Statistic | Numerical property of a sample |
| Observation | One recorded instance |
| Variable | Characteristic being measured |
| Descriptive statistics | Summarises observed data |
| Inferential statistics | Draws conclusions about populations |
| Nominal data | Categories without order |
| Ordinal data | Ordered categories |
| Discrete data | Countable numerical values |
| Continuous data | Measurable numerical values |
| Sampling bias | Systematic error in sample selection |
| Sampling error | Natural difference between sample and population |
| Confounding variable | Variable that distorts an observed relationship |
| Correlation | Statistical association |
| Causation | One variable produces a change in another |

## Important Exam Notes

- A population contains every member of the group being studied.
- A sample is a subset of the population.
- Parameters describe populations; statistics describe samples.
- Descriptive statistics summarises data, while inferential statistics draws conclusions about populations.
- Numerical data can be discrete or continuous.
- Categorical data can be nominal or ordinal.
- Random sampling helps produce representative samples.
- A larger sample reduces sampling variability but does not necessarily eliminate bias.
- Observational studies can identify associations but cannot generally establish causation.
- Randomised controlled experiments provide stronger evidence for causal relationships.
- Correlation does not imply causation.
- Confounding variables can create misleading associations.