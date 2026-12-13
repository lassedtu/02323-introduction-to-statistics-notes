This note collects all formulas from the course in one place. Each section refers to the detailed note in which the formulas are explained.

## Descriptive Statistics

| Quantity | Formula |
|---|---|
| Sample mean | $$\bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i$$ |
| Weighted mean | $$\bar{x}_w=\frac{\sum w_ix_i}{\sum w_i}$$ |
| Sample variance | $$s^2=\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})^2$$ |
| Sample standard deviation | $$s=\sqrt{s^2}$$ |
| Population variance | $$\sigma^2=\frac{1}{N}\sum_{i=1}^{N}(x_i-\mu)^2$$ |
| Coefficient of variation | $$CV=\frac{s}{\bar{x}}$$ |
| Sample covariance | $$s_{xy}=\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})$$ |
| Sample correlation | $$r=\frac{s_{xy}}{s_xs_y}$$ |
| Z-score | $$z=\frac{x-\mu}{\sigma}$$ |
| Interquartile range | $$IQR=Q_3-Q_1$$ |
| Outlier limits | $$Q_1-1.5\cdot IQR, \qquad Q_3+1.5\cdot IQR$$ |

## Probability

| Rule | Formula |
|---|---|
| Complement | $$P(A^c)=1-P(A)$$ |
| Addition rule | $$P(A\cup B)=P(A)+P(B)-P(A\cap B)$$ |
| Addition, mutually exclusive | $$P(A\cup B)=P(A)+P(B)$$ |
| Conditional probability | $$P(A\mid B)=\frac{P(A\cap B)}{P(B)}$$ |
| Multiplication rule | $$P(A\cap B)=P(A)P(B\mid A)$$ |
| Independence | $$P(A\cap B)=P(A)P(B)$$ |
| Total probability | $$P(B)=\sum_{i}P(B\mid A_i)P(A_i)$$ |
| Bayes' theorem | $$P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}$$ |
| Binomial coefficient | $$\binom{n}{k}=\frac{n!}{k!(n-k)!}$$ |

## Random Variables

| Quantity | Discrete | Continuous |
|---|---|---|
| Total probability | $$\sum_x f(x)=1$$ | $$\int_{-\infty}^{\infty}f(x)\,dx=1$$ |
| CDF | $$F(x)=\sum_{t\leq x}f(t)$$ | $$F(x)=\int_{-\infty}^{x}f(t)\,dt$$ |
| Expected value | $$E(X)=\sum_x xf(x)$$ | $$E(X)=\int_{-\infty}^{\infty}xf(x)\,dx$$ |
| Variance | $$\sum_x(x-\mu)^2f(x)$$ | $$\int_{-\infty}^{\infty}(x-\mu)^2f(x)\,dx$$ |

| Rule | Formula |
|---|---|
| Variance identity | $$Var(X)=E(X^2)-[E(X)]^2$$ |
| Interval probability | $$P(a<X\leq b)=F(b)-F(a)$$ |
| Linear transformation, mean | $$E(aX+b)=aE(X)+b$$ |
| Linear transformation, variance | $$Var(aX+b)=a^2Var(X)$$ |
| Sum, mean | $$E(X+Y)=E(X)+E(Y)$$ |
| Sum, variance | $$Var(X+Y)=Var(X)+Var(Y)+2Cov(X,Y)$$ |
| Independent sum or difference | $$Var(X\pm Y)=Var(X)+Var(Y)$$ |
| Linear combination, independent | $$Var\left(\sum a_iX_i\right)=\sum a_i^2Var(X_i)$$ |
| Covariance | $$Cov(X,Y)=E[(X-\mu_X)(Y-\mu_Y)]$$ |
| Correlation | $$\rho=\frac{Cov(X,Y)}{\sigma_X\sigma_Y}$$ |

## Distribution PMFs and PDFs

### Discrete Distributions

| Distribution | PMF | Mean | Variance |
|---|---|---|---|
| Bernoulli$(p)$ | $$p^x(1-p)^{1-x}$$ | $$p$$ | $$p(1-p)$$ |
| Binomial$(n,p)$ | $$\binom{n}{x}p^x(1-p)^{n-x}$$ | $$np$$ | $$np(1-p)$$ |
| Poisson$(\lambda)$ | $$\frac{\lambda^xe^{-\lambda}}{x!}$$ | $$\lambda$$ | $$\lambda$$ |
| Geometric$(p)$ | $$(1-p)^{x-1}p$$ | $$\frac{1}{p}$$ | $$\frac{1-p}{p^2}$$ |
| Hypergeometric$(M,K,n)$ | $$\frac{\binom{K}{x}\binom{M-K}{n-x}}{\binom{M}{n}}$$ | $$n\frac{K}{M}$$ | $$n\frac{K}{M}\left(1-\frac{K}{M}\right)\frac{M-n}{M-1}$$ |

Geometric CDF: $P(X\leq k)=1-(1-p)^k$.

### Continuous Distributions

| Distribution | PDF | CDF | Mean | Variance |
|---|---|---|---|---|
| Uniform$(a,b)$ | $$\frac{1}{b-a}$$ | $$\frac{x-a}{b-a}$$ | $$\frac{a+b}{2}$$ | $$\frac{(b-a)^2}{12}$$ |
| Normal$(\mu,\sigma^2)$ | $$\frac{1}{\sigma\sqrt{2\pi}}e^{-\frac{(x-\mu)^2}{2\sigma^2}}$$ | $$\Phi\left(\frac{x-\mu}{\sigma}\right)$$ | $$\mu$$ | $$\sigma^2$$ |
| Exponential$(\lambda)$ | $$\lambda e^{-\lambda x}$$ | $$1-e^{-\lambda x}$$ | $$\frac{1}{\lambda}$$ | $$\frac{1}{\lambda^2}$$ |
| Log-normal$(\alpha,\beta^2)$ | $$\frac{1}{x\beta\sqrt{2\pi}}e^{-\frac{(\ln x-\alpha)^2}{2\beta^2}}$$ | $$\Phi\left(\frac{\ln x-\alpha}{\beta}\right)$$ | $$e^{\alpha+\beta^2/2}$$ | $$e^{2\alpha+\beta^2}(e^{\beta^2}-1)$$ |

### Inference Distributions

| Distribution | Mean | Variance |
|---|---|---|
| $t(\nu)$ | $$0$$ | $$\frac{\nu}{\nu-2}$$ |
| $\chi^2(\nu)$ | $$\nu$$ | $$2\nu$$ |
| $F(\nu_1,\nu_2)$ | $$\frac{\nu_2}{\nu_2-2}$$ | |

### Normal Distribution Rules

| Rule | Formula |
|---|---|
| Standardisation | $$Z=\frac{X-\mu}{\sigma}\sim N(0,1^2)$$ |
| Quantile | $$x_p=\mu+z_p\sigma$$ |
| Symmetry | $$\Phi(-z)=1-\Phi(z)$$ |
| Sum of independent normals | $$X_1+X_2\sim N(\mu_1+\mu_2,\ \sigma_1^2+\sigma_2^2)$$ |
| Difference of independent normals | $$X_1-X_2\sim N(\mu_1-\mu_2,\ \sigma_1^2+\sigma_2^2)$$ |

### Memoryless Property

The geometric and exponential distributions are memoryless:

$$
P(X>s+t\mid X>s)=P(X>t)
$$

### Common Quantiles

| `p` | 0.90 | 0.95 | 0.975 | 0.99 | 0.995 |
|---|---:|---:|---:|---:|---:|
| $z_p$ | 1.282 | 1.645 | 1.960 | 2.326 | 2.576 |

### Approximations

| Approximation | Condition |
|---|---|
| $$B(n,p)\approx N(np,\ np(1-p))$$ | $np>15$ and $n(1-p)>15$ |
| $$B(n,p)\approx Poisson(np)$$ | `n` large, `p` small |
| $$Poisson(\lambda)\approx N(\lambda,\lambda)$$ | $\lambda$ large |

## Sampling Distributions

| Result                      | Formula                                                          |
| --------------------------- | ---------------------------------------------------------------- |
| Mean of the sample mean     | $$E(\bar{X})=\mu$$                                               |
| Variance of the sample mean | $$Var(\bar{X})=\frac{\sigma^2}{n}$$                              |
| Central Limit Theorem       | $$\bar{X}\approx N\left(\mu,\frac{\sigma^2}{n}\right)$$          |
| Sum                         | $$\sum X_i\approx N(n\mu,\ n\sigma^2)$$                          |
| Sample proportion           | $$\hat{p}\approx N\left(p,\frac{p(1-p)}{n}\right)$$              |
| t-statistic                 | $$\frac{\bar{X}-\mu}{S/\sqrt{n}}\sim t(n-1)$$                    |
| Variance statistic          | $$\frac{(n-1)S^2}{\sigma^2}\sim\chi^2(n-1)$$                     |
| Variance ratio              | $$\frac{S_1^2/\sigma_1^2}{S_2^2/\sigma_2^2}\sim F(n_1-1,n_2-1)$$ |

## Standard Errors

| Estimate | Standard error |
|---|---|
| Mean | $$\frac{s}{\sqrt{n}}$$ |
| Proportion (interval) | $$\sqrt{\frac{\hat{p}(1-\hat{p})}{n}}$$ |
| Proportion (test) | $$\sqrt{\frac{p_0(1-p_0)}{n}}$$ |
| Difference of means (Welch) | $$\sqrt{\frac{s_1^2}{n_1}+\frac{s_2^2}{n_2}}$$ |
| Difference of means (pooled) | $$s_p\sqrt{\frac{1}{n_1}+\frac{1}{n_2}}$$ |
| Mean of paired differences | $$\frac{s_d}{\sqrt{n}}$$ |
| Difference of proportions (interval) | $$\sqrt{\frac{\hat{p}_1(1-\hat{p}_1)}{n_1}+\frac{\hat{p}_2(1-\hat{p}_2)}{n_2}}$$ |
| Difference of proportions (test) | $$\sqrt{\hat{p}(1-\hat{p})\left(\frac{1}{n_1}+\frac{1}{n_2}\right)}$$ |
| Poisson rate | $$\sqrt{\frac{\hat{\lambda}}{n}}$$ |
| Regression slope | $$\frac{\hat{\sigma}}{\sqrt{S_{xx}}}$$ |
| Regression intercept | $$\hat{\sigma}\sqrt{\frac{1}{n}+\frac{\bar{x}^2}{S_{xx}}}$$ |

| Auxiliary quantity | Formula |
|---|---|
| Pooled variance | $$s_p^2=\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}$$ |
| Pooled proportion | $$\hat{p}=\frac{x_1+x_2}{n_1+n_2}$$ |
| Welch degrees of freedom | $$\nu=\frac{\left(\frac{s_1^2}{n_1}+\frac{s_2^2}{n_2}\right)^2}{\frac{(s_1^2/n_1)^2}{n_1-1}+\frac{(s_2^2/n_2)^2}{n_2-1}}$$ |

## Confidence Interval Formulas

General form: estimate $\pm$ critical value $\cdot$ standard error.

| Parameter | Confidence interval | Degrees of freedom |
|---|---|---|
| Mean, $\sigma$ known | $$\bar{x}\pm z_{1-\alpha/2}\frac{\sigma}{\sqrt{n}}$$ | |
| Mean, $\sigma$ unknown | $$\bar{x}\pm t_{1-\alpha/2}\frac{s}{\sqrt{n}}$$ | $n-1$ |
| Proportion | $$\hat{p}\pm z_{1-\alpha/2}\sqrt{\frac{\hat{p}(1-\hat{p})}{n}}$$ | |
| Variance | $$\left[\frac{(n-1)s^2}{\chi^2_{1-\alpha/2}},\ \frac{(n-1)s^2}{\chi^2_{\alpha/2}}\right]$$ | $n-1$ |
| Two means (Welch) | $$(\bar{x}_1-\bar{x}_2)\pm t_{1-\alpha/2}\sqrt{\frac{s_1^2}{n_1}+\frac{s_2^2}{n_2}}$$ | Welch |
| Two means (pooled) | $$(\bar{x}_1-\bar{x}_2)\pm t_{1-\alpha/2}\cdot s_p\sqrt{\frac{1}{n_1}+\frac{1}{n_2}}$$ | $n_1+n_2-2$ |
| Paired means | $$\bar{d}\pm t_{1-\alpha/2}\frac{s_d}{\sqrt{n}}$$ | $n-1$ |
| Two proportions | $$(\hat{p}_1-\hat{p}_2)\pm z_{1-\alpha/2}\sqrt{\frac{\hat{p}_1(1-\hat{p}_1)}{n_1}+\frac{\hat{p}_2(1-\hat{p}_2)}{n_2}}$$ | |
| Regression coefficient | $$\hat{\beta}_j\pm t_{1-\alpha/2}\cdot SE(\hat{\beta}_j)$$ | $n-(p+1)$ |
| Bootstrap percentile | $$\left[q^*_{\alpha/2},\ q^*_{1-\alpha/2}\right]$$ | |

### Sample Size

| Purpose | Formula |
|---|---|
| Margin of error for a mean | $$n=\left(\frac{z_{1-\alpha/2}\cdot\sigma}{ME}\right)^2$$ |
| Margin of error for a proportion | $$n=p(1-p)\left(\frac{z_{1-\alpha/2}}{ME}\right)^2$$ |
| Power, one sample | $$n=\left(\frac{(z_{1-\beta}+z_{1-\alpha/2})\cdot\sigma}{\delta}\right)^2$$ |
| Power, two samples (per group) | $$n=2\left(\frac{(z_{1-\beta}+z_{1-\alpha/2})\cdot\sigma}{\delta}\right)^2$$ |

## Hypothesis Test Statistics

| Test | Test statistic | Distribution under $H_0$ |
|---|---|---|
| One-sample z-test | $$z=\frac{\bar{x}-\mu_0}{\sigma/\sqrt{n}}$$ | $N(0,1^2)$ |
| One-sample t-test | $$t=\frac{\bar{x}-\mu_0}{s/\sqrt{n}}$$ | $t(n-1)$ |
| One proportion | $$z=\frac{\hat{p}-p_0}{\sqrt{p_0(1-p_0)/n}}$$ | $N(0,1^2)$ |
| One variance | $$\chi^2=\frac{(n-1)s^2}{\sigma_0^2}$$ | $\chi^2(n-1)$ |
| Welch two-sample t-test | $$t=\frac{(\bar{x}_1-\bar{x}_2)-\delta_0}{\sqrt{s_1^2/n_1+s_2^2/n_2}}$$ | $t(\nu)$ |
| Pooled two-sample t-test | $$t=\frac{(\bar{x}_1-\bar{x}_2)-\delta_0}{s_p\sqrt{1/n_1+1/n_2}}$$ | $t(n_1+n_2-2)$ |
| Paired t-test | $$t=\frac{\bar{d}}{s_d/\sqrt{n}}$$ | $t(n-1)$ |
| Two proportions | $$z=\frac{\hat{p}_1-\hat{p}_2}{\sqrt{\hat{p}(1-\hat{p})(1/n_1+1/n_2)}}$$ | $N(0,1^2)$ |
| Two variances | $$F=\frac{s_1^2}{s_2^2}$$ | $F(n_1-1,n_2-1)$ |
| Chi-square goodness-of-fit | $$\chi^2=\sum\frac{(o_i-e_i)^2}{e_i}$$ | $\chi^2(k-1)$ |
| Chi-square independence | $$\chi^2=\sum\frac{(o_{ij}-e_{ij})^2}{e_{ij}}$$ | $\chi^2((r-1)(c-1))$ |
| Correlation | $$t=\frac{r\sqrt{n-2}}{\sqrt{1-r^2}}$$ | $t(n-2)$ |
| Regression coefficient | $$t=\frac{\hat{\beta}_j}{SE(\hat{\beta}_j)}$$ | $t(n-(p+1))$ |
| One-way ANOVA | $$F=\frac{MS(Tr)}{MSE}$$ | $F(k-1,n-k)$ |

### Expected Frequencies

| Test | Expected frequency |
|---|---|
| Goodness-of-fit | $$e_i=n\cdot p_{i,0}$$ |
| Independence | $$e_{ij}=\frac{\text{row total}\cdot\text{column total}}{\text{grand total}}$$ |

### P-Values

| Alternative | P-value |
|---|---|
| Two-sided (z or t) | $$2\cdot P(T>\lvert t_{obs}\rvert)$$ |
| Upper one-sided | $$P(T>t_{obs})$$ |
| Lower one-sided | $$P(T<t_{obs})$$ |
| Chi-square (categorical) and F | $$P(\chi^2>\chi^2_{obs}), \qquad P(F>F_{obs})$$ |

### Errors

| Quantity | Formula |
|---|---|
| Type I error probability | $$\alpha=P(\text{reject } H_0\mid H_0\text{ true})$$ |
| Type II error probability | $$\beta=P(\text{do not reject } H_0\mid H_0\text{ false})$$ |
| Power | $$1-\beta$$ |
| Bonferroni correction | $$\alpha_{Bonferroni}=\frac{\alpha}{M}$$ |

## Simulation

| Quantity | Formula |
|---|---|
| Error propagation | $$\sigma_Y^2\approx\sum_{i=1}^{n}\left(\frac{\partial f}{\partial x_i}\right)^2\sigma_i^2$$ |
| Simulated probability | $$\hat{p}=\frac{\text{number of occurrences}}{k}$$ |
| Bootstrap standard error | Standard deviation of the bootstrap estimates |

## Regression Formulas

### Simple Linear Regression

| Quantity | Formula |
|---|---|
| Model | $$Y_i=\beta_0+\beta_1x_i+\varepsilon_i, \qquad \varepsilon_i\sim N(0,\sigma^2)$$ |
| Sum of squares of $x$ | $$S_{xx}=\sum(x_i-\bar{x})^2=(n-1)s_x^2$$ |
| Sum of cross products | $$S_{xy}=\sum(x_i-\bar{x})(y_i-\bar{y})$$ |
| Slope | $$\hat{\beta}_1=\frac{S_{xy}}{S_{xx}}=r\frac{s_y}{s_x}$$ |
| Intercept | $$\hat{\beta}_0=\bar{y}-\hat{\beta}_1\bar{x}$$ |
| Fitted value | $$\hat{y}_i=\hat{\beta}_0+\hat{\beta}_1x_i$$ |
| Residual | $$e_i=y_i-\hat{y}_i$$ |
| Residual sum of squares | $$RSS=\sum(y_i-\hat{y}_i)^2$$ |
| Total sum of squares | $$TSS=\sum(y_i-\bar{y})^2$$ |
| Error variance | $$\hat{\sigma}^2=\frac{RSS}{n-2}$$ |
| R-squared | $$R^2=1-\frac{RSS}{TSS}=r^2$$ |
| F-statistic | $$F=\frac{(TSS-RSS)/1}{RSS/(n-2)}=t^2$$ |

### Intervals at a New Value

| Interval | Formula |
|---|---|
| Confidence interval for the mean | $$\hat{y}_{new}\pm t_{1-\alpha/2}\cdot\hat{\sigma}\sqrt{\frac{1}{n}+\frac{(x_{new}-\bar{x})^2}{S_{xx}}}$$ |
| Prediction interval | $$\hat{y}_{new}\pm t_{1-\alpha/2}\cdot\hat{\sigma}\sqrt{1+\frac{1}{n}+\frac{(x_{new}-\bar{x})^2}{S_{xx}}}$$ |

Both use $n-2$ degrees of freedom.

### Multiple Linear Regression

| Quantity | Formula |
|---|---|
| Model | $$Y_i=\beta_0+\beta_1x_{i,1}+\cdots+\beta_px_{i,p}+\varepsilon_i$$ |
| Degrees of freedom | $$n-(p+1)$$ |
| Error variance | $$\hat{\sigma}^2=\frac{RSS}{n-(p+1)}$$ |
| Adjusted R-squared | $$R^2_{adj}=1-(1-R^2)\frac{n-1}{n-p-1}$$ |
| Overall F-statistic | $$F=\frac{(TSS-RSS)/p}{RSS/(n-(p+1))}$$ |
| Nested model F-statistic | $$F=\frac{(RSS_{small}-RSS_{large})/(p_{large}-p_{small})}{RSS_{large}/(n-p_{large}-1)}$$ |

## ANOVA Formulas

| Quantity | Formula |
|---|---|
| Model | $$Y_{ij}=\mu+\alpha_i+\varepsilon_{ij}, \qquad \varepsilon_{ij}\sim N(0,\sigma^2)$$ |
| Decomposition | $$SST=SS(Tr)+SSE$$ |
| Total sum of squares | $$SST=\sum_i\sum_j(y_{ij}-\bar{y})^2$$ |
| Treatment sum of squares | $$SS(Tr)=\sum_i n_i(\bar{y}_i-\bar{y})^2$$ |
| Error sum of squares | $$SSE=\sum_i\sum_j(y_{ij}-\bar{y}_i)^2=\sum_i(n_i-1)s_i^2$$ |
| Treatment mean square | $$MS(Tr)=\frac{SS(Tr)}{k-1}$$ |
| Error mean square | $$MSE=\frac{SSE}{n-k}$$ |
| F-statistic | $$F=\frac{MS(Tr)}{MSE}\sim F(k-1,n-k)$$ |
| Number of pairwise comparisons | $$M=\frac{k(k-1)}{2}$$ |
| Post-hoc interval | $$(\bar{y}_i-\bar{y}_j)\pm t_{1-\alpha/2}(n-k)\sqrt{MSE\left(\frac{1}{n_i}+\frac{1}{n_j}\right)}$$ |
| Least significant difference | $$LSD=t_{1-\alpha/2}(n-k)\sqrt{\frac{2\cdot MSE}{m}}$$ |

### ANOVA Table

| Source | DF | SS | MS | F |
|---|---|---|---|---|
| Treatment | $k-1$ | $SS(Tr)$ | $SS(Tr)/(k-1)$ | $MS(Tr)/MSE$ |
| Error | $n-k$ | $SSE$ | $SSE/(n-k)$ | |
| Total | $n-1$ | $SST$ | | |

## Degrees of Freedom Summary

| Method | Degrees of freedom |
|---|---|
| One-sample t, paired t, one variance | $n-1$ |
| Pooled two-sample t | $n_1+n_2-2$ |
| Welch two-sample t | Welch-Satterthwaite formula |
| Chi-square goodness-of-fit | $k-1$ |
| Chi-square independence | $(r-1)(c-1)$ |
| Simple linear regression | $n-2$ |
| Multiple linear regression | $n-(p+1)$ |
| One-way ANOVA | $k-1$ and $n-k$ |
| Two variances | $n_1-1$ and $n_2-1$ |
