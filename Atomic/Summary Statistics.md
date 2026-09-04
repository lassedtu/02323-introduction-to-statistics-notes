The initial part (explorative analysis) of the data uses a number of summary statistics to summarize and describe a sample consisting of one or two variables.

```table-of-contents
```
---
## Measures of Centrality

Measures of centrality (or central tendency) are summary statistics that describe the typical, central, or representative value of a dataset. They provide a single point around which the data values cluster.

### Mean

The sample mean is a number which indicates the centre of gravity or centring of the [[Sample and Population|sample]]. Given a sample of $n$ observations $x_1, \ldots, x_n$, it is defined as follows:

$$\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i$$

Sometimes this is referred to as the average. Because every value in the dataset affects the mean, it is sensitive to extreme values (outliers).

### Median

The sample median indicates the center of the sample, the point which divides the observations into two halves such that $50\%$ of the observations fall below it and $50\%$ fall above it. In some examples of extreme values or skewed distributions, the median can be preferable to the mean because it is resistant to outliers.

The median is the observation in the middle of the sample (in sorted order), it is defined as follows:

Order the $n$ observations $x_1,\ldots,x_n$ from the smallest to the largest $x_{(1)},\ldots,x_{(n)}$. The median $Q_2$ is defined as:

- If $n$ is odd, the median is the observation in position $\frac{n+1}{2}$:
$$Q_2 = x_{\left(\frac{n+1}{2}\right)}$$
- If $n$ is even, the median is the average of the two observations in positions $\frac{n}{2}$ and $\frac{n}{2}+1$:
$$Q_2 = \frac{x_{\left(\frac{n}{2}\right)} + x_{\left(\frac{n}{2}+1\right)}}{2}$$
> The reason for denoting the median as $Q_2$ is described at the end of the next section: [[Summary Statistics#Quantiles and Percentiles|Quantiles and Percentiles]]
### Quantiles and Percentiles

Quantiles are cut points that divide a sorted dataset into equal-sized parts. A $p$-quantile splits the data so that a proportion $p$ of the data lies below it and a proportion $1-p$ lies above it.

The $p$-quantile, also called the $100p\%$ quantile or $100p$-th percentile (where $0 < p < 1$), can be defined by the following procedure:

1. Order the $n$ observations from smallest to largest: $x_{(1)},\ldots,x_{(n)}$
2. Compute $np$
3. Evaluate the index:

If $np$ is an integer: average the $np$-th and $(np + 1)$-th ordered observations. The $p$-quantile is:
$$q_p = \frac{x_{(np)} + x_{(np+1)}}{2}$$
If $np$ is a non-integer: round up to the next integer. The $p$-quantile is:
$$q_p = x_{(\lceil np \rceil)}$$
where $\lceil np \rceil$ is the ceiling of $np$, which is the smallest integer larger than $np$.


Often calculated percentiles are called quartiles (splitting the sample in quarters like $0\%$, $25\%$, $50\%$, $75\%$ and $100\%$):

$$
q_0, q_{0.25},q_{0.5}, q_{0.75}\text{ and }q_{1}
$$
Note that the $0$'th percentile is the minimum (smallest) observations and that the $100$'th percentile is the maximum (largest) observation. The specific names for the three other quartiles are as follows:

| Quartiles |                |                 |                    |
| --------- | -------------- | --------------- | ------------------ |
| $Q_1$     | Lower Quartile | $0.25$ Quantile | $25$'th Percentile |
| $Q_2$     | Median         | $0.5$ Quantile  | $50$'th Percentile |
| $Q_3$     | Upper Quartile | $0.75$ Quantile | $75$'th Percentile |


---
## Measures of Variability (Spread)

![[money-spread.jpeg | 150]]

Measures of variability describe the spread or dispersion of the observations in a dataset, indicating how much the values differ from the center and from each other.
### Variance
The most commonly used measure of sample variability is the sample variance or its square root called the [[Summary Statistics#Standard Deviation|sample standard deviation]].

The sample variance of a sample $x_1,\ldots,x_n$ is the sum of squared differences from the sample mean divided by $n-1$

$$
s^2 = \frac{1}{n-1} \sum_{i=1}^n (x_i-\bar{x})^2
$$
### Standard Deviation
The sample standard deviation is the square root of the [[Summary Statistics#Variance|sample variance]]
$$
s = \sqrt{s^2} = \sqrt{\frac{1}{n-1} \sum_{i=1}^n (x_i-\bar{x})^2}
$$

### Coefficient of Variation
The coefficient of variation is the sample standard deviation seen relative to the sample mean:
$$
CV=\frac{s}{\bar{x}}
$$
### Range and Inter Quartile Range (IQR)
The range of the sample is
$$
\text{Range} = \text{Maximum }-\text{ Minimum} = Q_4-Q_0=x_{(n)}-x_{(1)}
$$
The Inter Quartile Range (IQR) is the middle $50\%$ range of data defined as
$$
IQR=q_{0.75}-q_{0.25}=Q_3-Q_1
$$

---

## Measures of Relation (Between two Variables)

When two observational variables are available for each observational unit, it may be interesting to quantify the relation between the two, to quantify how the two variables co-vary with each other (their sample covariance and sample correlation)

### Covariance

The sample covariance is calculated as follows:
$$
s_{xy}=\frac{1}{n-1}\sum_{i=1}^n(x_i-\bar{x})(y_i-\bar{y})
$$
Covariance measures the direction of the linear relationship between two quantitative variables.

- A **positive covariance** ($s_{xy} > 0$) means that above-average values of $x$ tend to associate with above-average values of $y$ (as $x$ increases, $y$ increases).
- A **negative covariance** ($s_{xy} < 0$) means that above-average values of $x$ tend to associate with below-average values of $y$ (as $x$ increases, $y$ decreases).
- A **covariance near zero** ($s_{xy} \approx 0$) indicates no linear relationship.

Because covariance depends on the units of measurement of both $x$ and $y$ (e.g., kilograms times meters), its numerical value reflects scale rather than strength, making it hard to compare across different datasets.

### Correlation

The sample correlation is calculated as follows:
$$
r=\frac{1}{n-1}\sum_{i=1}^n \left(\frac{x_i-\bar{x}}{s_x} \right)\left(\frac{y_i-\bar{y}}{s_y} \right) = \frac{s_{xy}}{s_x \cdot s_y}
$$

Sample correlation (Pearson's $r$) standardizes covariance by dividing it by the product of the standard deviations ($s_x$ and $s_y$). This removes the measurement units entirely, yielding a unitless measure that quantifies both the direction and the strength of the linear relationship.

- **Bounded range:** The value of $r$ always falls between $-1$ and $+1$ ($-1 \le r \le 1$).
- **$r = +1$:** Perfect positive linear relationship.
- **$r = -1$:** Perfect negative linear relationship.
- **$r = 0$:** No linear relationship between the two variables.

Because it is unitless, correlation allows you to directly compare the strength of linear relationships across completely different pairs of variables regardless of their scales.