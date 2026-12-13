This note compares the probability distributions used in the course. It summarises their parameters, assumptions, formulas, appropriate use cases and SciPy functions.

## Discrete vs Continuous Distributions

| Property | Discrete | Continuous |
|---|---|---|
| Values | Countable, usually integers | Any value in an interval |
| Function | PMF, $P(X=x)$ | PDF, $f(x)$ |
| SciPy method | `pmf()` | `pdf()` |
| $P(X=x)$ | Can be positive | Always `0` |
| $P(X\leq x)$ vs $P(X<x)$ | Different | Identical |
| "At least `k`" | `sf(k-1)` | `sf(k)` |
| "Between `a` and `b` inclusive" | `cdf(b) - cdf(a-1)` | `cdf(b) - cdf(a)` |

## Discrete Distributions

### Parameters and Assumptions

| Distribution | Notation | Describes | Assumptions |
|---|---|---|---|
| Bernoulli | $Bernoulli(p)$ | One trial with success or failure | Two outcomes, success probability `p` |
| Binomial | $B(n,p)$ | Number of successes in `n` trials | Fixed `n`, independent trials, constant `p` |
| Poisson | $Poisson(\lambda)$ | Number of events in an interval | Independent events, constant rate |
| Geometric | $Geometric(p)$ | Number of trials until the first success | Independent trials, constant `p` |
| Hypergeometric | $Hypergeometric(M,K,n)$ | Number of successes in `n` draws without replacement | Finite population of `M` with `K` successes |

### PMFs, Expected Values and Variances

| Distribution | PMF | Expected value | Variance |
|---|---|---|---|
| Bernoulli | $$p^x(1-p)^{1-x}$$ | $$p$$ | $$p(1-p)$$ |
| Binomial | $$\binom{n}{x}p^x(1-p)^{n-x}$$ | $$np$$ | $$np(1-p)$$ |
| Poisson | $$\frac{\lambda^x e^{-\lambda}}{x!}$$ | $$\lambda$$ | $$\lambda$$ |
| Geometric | $$(1-p)^{x-1}p$$ | $$\frac{1}{p}$$ | $$\frac{1-p}{p^2}$$ |
| Hypergeometric | $$\frac{\binom{K}{x}\binom{M-K}{n-x}}{\binom{M}{n}}$$ | $$n\frac{K}{M}$$ | $$n\frac{K}{M}\left(1-\frac{K}{M}\right)\frac{M-n}{M-1}$$ |

### SciPy Functions

| Distribution | SciPy | Notes |
|---|---|---|
| Bernoulli | `stats.bernoulli(p)` | |
| Binomial | `stats.binom(n, p)` | |
| Poisson | `stats.poisson(mu)` | `mu` is $\lambda$ for the interval considered |
| Geometric | `stats.geom(p)` | Counts the successful trial, starts at `1` |
| Hypergeometric | `stats.hypergeom(M, n, N)` | `M` population, `n` successes in population, `N` draws |

## Continuous Distributions

### Parameters and Assumptions

| Distribution | Notation | Describes | Assumptions |
|---|---|---|---|
| Uniform | $U(a,b)$ | Value equally likely anywhere in an interval | Constant density on $[a,b]$ |
| Normal | $N(\mu,\sigma^2)$ | Symmetric measurements, sample means | Symmetric, bell-shaped |
| Exponential | $Exp(\lambda)$ | Waiting time between events | Constant rate, memoryless |
| Log-normal | $LN(\alpha,\beta^2)$ | Positive right-skewed values | $\ln(X)$ is normal |

### PDFs, Expected Values and Variances

| Distribution | PDF | Expected value | Variance |
|---|---|---|---|
| Uniform | $$\frac{1}{b-a}$$ | $$\frac{a+b}{2}$$ | $$\frac{(b-a)^2}{12}$$ |
| Normal | $$\frac{1}{\sigma\sqrt{2\pi}}e^{-\frac{(x-\mu)^2}{2\sigma^2}}$$ | $$\mu$$ | $$\sigma^2$$ |
| Exponential | $$\lambda e^{-\lambda x}$$ | $$\frac{1}{\lambda}$$ | $$\frac{1}{\lambda^2}$$ |
| Log-normal | $$\frac{1}{x\beta\sqrt{2\pi}}e^{-\frac{(\ln x-\alpha)^2}{2\beta^2}}$$ | $$e^{\alpha+\beta^2/2}$$ | $$e^{2\alpha+\beta^2}(e^{\beta^2}-1)$$ |

### CDFs

| Distribution | CDF |
|---|---|
| Uniform | $$\frac{x-a}{b-a}$$ |
| Normal | $$\Phi\left(\frac{x-\mu}{\sigma}\right)$$ |
| Exponential | $$1-e^{-\lambda x}$$ |
| Log-normal | $$\Phi\left(\frac{\ln x-\alpha}{\beta}\right)$$ |

### SciPy Functions

| Distribution | SciPy | Notes |
|---|---|---|
| Uniform | `stats.uniform(loc=a, scale=b-a)` | `scale` is the width, not the upper limit |
| Normal | `stats.norm(loc=mu, scale=sigma)` | `scale` is the standard deviation, not the variance |
| Exponential | `stats.expon(scale=1/lam)` | `scale` is the mean, not the rate |
| Log-normal | `stats.lognorm(s=beta, scale=np.exp(alpha))` | `scale` is $e^{\alpha}$ |

## Distributions Used in Statistical Inference

| Distribution | Notation | Arises from | Used for |
|---|---|---|---|
| Standard normal | $N(0,1^2)$ | Standardised mean with known $\sigma$ | Proportions, known variance |
| t | $t(\nu)$ | Standardised mean with estimated $\sigma$ | Means, regression coefficients |
| Chi-square | $\chi^2(\nu)$ | Sum of squared standard normal variables | Variances, categorical data |
| F | $F(\nu_1,\nu_2)$ | Ratio of two variance estimates | ANOVA, regression, comparing variances |

| Distribution | Shape | Expected value | Variance | SciPy |
|---|---|---|---|---|
| Standard normal | Symmetric | $$0$$ | $$1$$ | `stats.norm()` |
| t | Symmetric, heavy tails | $$0$$ | $$\frac{\nu}{\nu-2}$$ | `stats.t(df)` |
| Chi-square | Right-skewed | $$\nu$$ | $$2\nu$$ | `stats.chi2(df)` |
| F | Right-skewed | $$\frac{\nu_2}{\nu_2-2}$$ | | `stats.f(dfn, dfd)` |

### Sampling Distribution Results

For independent observations from a normal distribution:

| Statistic | Distribution |
|---|---|
| $$\frac{\bar{X}-\mu}{\sigma/\sqrt{n}}$$ | $$N(0,1^2)$$ |
| $$\frac{\bar{X}-\mu}{S/\sqrt{n}}$$ | $$t(n-1)$$ |
| $$\frac{(n-1)S^2}{\sigma^2}$$ | $$\chi^2(n-1)$$ |
| $$\frac{S_1^2/\sigma_1^2}{S_2^2/\sigma_2^2}$$ | $$F(n_1-1,n_2-1)$$ |

## Appropriate Use Cases

| Question | Distribution |
|---|---|
| Does one trial succeed? | Bernoulli |
| How many successes in `n` independent trials? | Binomial |
| How many successes when sampling without replacement? | Hypergeometric |
| How many events in a time period or area? | Poisson |
| How many trials until the first success? | Geometric |
| How long until the next event? | Exponential |
| A value equally likely anywhere in a range? | Uniform |
| A symmetric measurement or an average? | Normal |
| A positive, right-skewed measurement? | Log-normal |

### Key Phrases

| Wording | Distribution |
|---|---|
| "With replacement", "independent trials", "probability `p` each time" | Binomial |
| "Without replacement", "from a batch of `M`" | Hypergeometric |
| "On average ... per hour / per metre / per page" | Poisson |
| "Until the first", "number of attempts needed" | Geometric |
| "Time between", "waiting time", "lifetime with constant rate" | Exponential |
| "Equally likely between `a` and `b`" | Uniform |
| "Normally distributed with mean and standard deviation" | Normal |
| "The logarithm is normally distributed" | Log-normal |

## Relationships Between Distributions

| Relationship | Condition |
|---|---|
| Binomial with $n=1$ is Bernoulli | Always |
| Hypergeometric $\approx$ Binomial with $p=K/M$ | Population much larger than sample |
| Binomial $\approx$ Poisson with $\lambda=np$ | `n` large and `p` small |
| Binomial $\approx$ Normal with $\mu=np$, $\sigma^2=np(1-p)$ | $np$ and $n(1-p)$ both large (above 15) |
| Poisson $\approx$ Normal with $\mu=\sigma^2=\lambda$ | $\lambda$ large |
| Poisson counts $\leftrightarrow$ Exponential waiting times | Same process with rate $\lambda$ |
| Geometric $\leftrightarrow$ Exponential | Discrete and continuous memoryless distributions |
| $\ln(\text{Log-normal})$ is Normal | Always |
| $t(\nu)\rightarrow N(0,1^2)$ | $\nu\rightarrow\infty$ |
| $t(\nu)^2=F(1,\nu)$ | Always |
| $Z^2\sim\chi^2(1)$ | $Z$ standard normal |

## SciPy Methods

All distributions share the same methods.

| Method | Meaning | Discrete | Continuous |
|---|---|:---:|:---:|
| `pmf(k)` | $P(X=k)$ | Yes | No |
| `pdf(x)` | Density at `x` | No | Yes |
| `cdf(x)` | $P(X\leq x)$ | Yes | Yes |
| `sf(x)` | $P(X>x)$ | Yes | Yes |
| `ppf(p)` | Quantile: value with $P(X\leq x)=p$ | Yes | Yes |
| `isf(p)` | Value with $P(X>x)=p$ | Yes | Yes |
| `rvs(size)` | Random observations | Yes | Yes |
| `mean()`, `var()`, `std()` | Theoretical moments | Yes | Yes |

## Important Notes

- First decide whether the variable is a count (discrete) or a measurement (continuous).
- Binomial requires independence; without replacement from a small population requires the hypergeometric distribution.
- The Poisson parameter must match the interval: scale $\lambda$ when the interval changes.
- The mathematical notation and SciPy's parameter names often differ.
- For the normal distribution, the notation uses $\sigma^2$ while SciPy uses $\sigma$.
- For the exponential distribution, the notation uses the rate $\lambda$ while SciPy uses the mean $1/\lambda$.
- For discrete distributions, pay attention to whether the endpoints are included.
- The t, chi-square and F distributions describe test statistics, not raw data.
