Bayes' theorem reverses a conditional probability. It is used to calculate $P(A\mid B)$ when $P(B\mid A)$ is known, and to update a probability when new information is observed.

## Main Concepts

### Prior and Posterior Probabilities

- The **prior probability** $P(A)$ is the probability of $A$ before any new information is observed.
- The **likelihood** $P(B\mid A)$ is the probability of observing the evidence $B$ when $A$ is true.
- The **posterior probability** $P(A\mid B)$ is the updated probability of $A$ after observing $B$.

Bayes' theorem describes how the prior is updated to the posterior using the observed evidence.

### Partition of the Sample Space

Events $A_1,A_2,\ldots,A_k$ form a **partition** if they are mutually exclusive and together cover the entire sample space:

$$
A_i\cap A_j=\varnothing \text{ for } i\neq j, \qquad \sum_{i=1}^{k}P(A_i)=1
$$

The simplest partition is an event and its complement, $A$ and $A^c$.

## Mathematical Formulas

### Total Probability Theorem

If $A_1,\ldots,A_k$ form a partition, the probability of any event $B$ is:

$$
P(B)=\sum_{i=1}^{k}P(B\mid A_i)P(A_i)
$$

For two groups:

$$
P(B)=P(B\mid A)P(A)+P(B\mid A^c)P(A^c)
$$

The overall probability is a weighted average of the conditional probabilities, weighted by the size of each group.

### Bayes' Theorem

$$
\boxed{P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}}
$$

Expanding the denominator with the total probability theorem gives:

$$
P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B\mid A)P(A)+P(B\mid A^c)P(A^c)}
$$

For a general partition:

$$
P(A_j\mid B)=\frac{P(B\mid A_j)P(A_j)}{\sum_{i=1}^{k}P(B\mid A_i)P(A_i)}
$$

The numerator is one path in a tree diagram. The denominator is the sum of all paths that lead to $B$.

### Derivation

The multiplication rule can be written in two ways:

$$
P(A\cap B)=P(A\mid B)P(B)=P(B\mid A)P(A)
$$

Dividing by $P(B)$ gives Bayes' theorem.

## Procedure

1. Define the events and identify which probability is requested.
2. Write down the prior probabilities $P(A_i)$.
3. Write down the conditional probabilities $P(B\mid A_i)$.
4. Calculate $P(B)$ using the total probability theorem.
5. Divide the relevant term by $P(B)$.

## Worked Examples

### Diagnostic Test

A disease affects 1% of a population. A test detects the disease in 95% of people who have it. Among healthy people, 10% receive a false positive result.

Let $D$ be the event that a person has the disease and $+$ the event of a positive test.

$$
P(D)=0.01, \qquad P(+\mid D)=0.95, \qquad P(+\mid D^c)=0.10
$$

**Probability of a positive test:**

$$
P(+)=0.95\cdot 0.01+0.10\cdot 0.99=0.0095+0.0990=0.1085
$$

**Probability of having the disease given a positive test:**

$$
P(D\mid +)=\frac{0.95\cdot 0.01}{0.1085}=\frac{0.0095}{0.1085}=0.0876
$$

Although the test detects 95% of cases, only 8.8% of people with a positive test have the disease. The disease is rare, so most positive results come from the large group of healthy people.

### Table Method

The same calculation can be performed with an imaginary population of 10 000 people.

| | Positive | Negative | Total |
|---|---:|---:|---:|
| Disease | 95 | 5 | 100 |
| No disease | 990 | 8 910 | 9 900 |
| Total | 1 085 | 8 915 | 10 000 |

$$
P(D\mid +)=\frac{95}{1085}=0.0876
$$

### Three Groups

A factory uses three machines. Machine A produces 50% of all items, B produces 30% and C produces 20%. Their defect rates are 2%, 3% and 5%.

**Probability that a random item is defective:**

$$
P(\text{Def})=0.02\cdot 0.50+0.03\cdot 0.30+0.05\cdot 0.20=0.010+0.009+0.010=0.029
$$

**Probability that a defective item came from machine C:**

$$
P(C\mid\text{Def})=\frac{0.05\cdot 0.20}{0.029}=\frac{0.010}{0.029}=0.345
$$

Machine C produces only 20% of all items but 34.5% of the defective items.

## Interpretation

Bayes' theorem shows that a posterior probability depends on both the strength of the evidence and the prior probability.

- A rare event remains fairly unlikely after one piece of imperfect evidence.
- Ignoring the prior probability is called the **base rate fallacy**.
- $P(B\mid A)$ and $P(A\mid B)$ can be very different.

Diagnostic terminology:

| Term | Probability |
|---|---|
| Prevalence | $P(D)$ |
| Sensitivity | $P(+\mid D)$ |
| Specificity | $P(-\mid D^c)$ |
| False positive rate | $P(+\mid D^c)=1-\text{specificity}$ |
| False negative rate | $P(-\mid D)=1-\text{sensitivity}$ |
| Positive predictive value | $P(D\mid +)$ |
| Negative predictive value | $P(D^c\mid -)$ |

## Python Reference

```python
# Prior
p_d = 0.01

# Conditional probabilities
p_pos_given_d = 0.95
p_pos_given_not_d = 0.10

# Total probability
p_pos = p_pos_given_d * p_d + p_pos_given_not_d * (1 - p_d)

# Bayes' theorem
p_d_given_pos = p_pos_given_d * p_d / p_pos

print(p_pos)
print(p_d_given_pos)
```

For several groups, NumPy arrays calculate all posterior probabilities at once.

```python
import numpy as np

prior = np.array([0.50, 0.30, 0.20])
likelihood = np.array([0.02, 0.03, 0.05])

# Total probability
p_defective = np.sum(prior * likelihood)

# Posterior probability for each machine
posterior = prior * likelihood / p_defective

print(p_defective)
print(posterior)
```

The posterior probabilities always sum to $1$.

## Exam Notes

- Bayes' theorem: $P(A\mid B)=P(B\mid A)P(A)/P(B)$.
- Use it when the given conditional probability is in the opposite direction of the requested one.
- The denominator $P(B)$ is usually calculated with the total probability theorem.
- Total probability: $P(B)=\sum_i P(B\mid A_i)P(A_i)$.
- The events $A_i$ must be mutually exclusive and cover the entire sample space.
- The prior is the probability before the evidence; the posterior is the probability after the evidence.
- The posterior probabilities over a partition sum to $1$.
- A tree diagram or a table with an imaginary population is a reliable way to organise the calculation.
- Do not confuse sensitivity $P(+\mid D)$ with the positive predictive value $P(D\mid +)$.
- A low prior probability can give a low posterior probability even for an accurate test.
