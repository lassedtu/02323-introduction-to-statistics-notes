Conditional probability describes the probability of an event when it is known that another event has occurred. It is the basis for the multiplication rule, independence, tree diagrams and Bayes' theorem.

## Main Concepts

### Definition of Conditional Probability

The conditional probability of $A$ given $B$ is the probability that $A$ occurs when $B$ is known to have occurred.

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)}, \qquad P(B)>0
$$

Conditioning on $B$ restricts the sample space to the outcomes in $B$. The probability of $A$ is then measured as a proportion of $B$ rather than of the entire sample space $\Omega$.

In general:

$$
P(A\mid B)\neq P(B\mid A)
$$

For example, the probability that a person with a disease tests positive is not the same as the probability that a person with a positive test has the disease.

### Properties

Conditional probabilities follow the same rules as ordinary probabilities:

- $0\leq P(A\mid B)\leq 1$.
- $P(B\mid B)=1$.
- $P(A^c\mid B)=1-P(A\mid B)$.
- $P(A\cup C\mid B)=P(A\mid B)+P(C\mid B)-P(A\cap C\mid B)$.

The complement rule applies to the event before the bar, not to the condition. In general, $P(A\mid B^c)\neq 1-P(A\mid B)$.

## Mathematical Formulas

### Multiplication Rule

Rearranging the definition gives the probability that both events occur:

$$
P(A\cap B)=P(B)P(A\mid B)=P(A)P(B\mid A)
$$

For three events:

$$
P(A\cap B\cap C)=P(A)P(B\mid A)P(C\mid A\cap B)
$$

Use the multiplication rule for "and" probabilities, particularly for sequential experiments such as drawing without replacement.

### Independence

Events $A$ and $B$ are **independent** if knowing that one has occurred does not change the probability of the other:

$$
P(A\mid B)=P(A)
$$

Equivalently:

$$
P(A\cap B)=P(A)P(B)
$$

To check independence from given probabilities, compare $P(A\cap B)$ with $P(A)P(B)$, or compare $P(A\mid B)$ with $P(A)$.

| Situation | Formula for $P(A\cap B)$ |
|---|---|
| General case | $P(A)P(B\mid A)$ |
| Independent events | $P(A)P(B)$ |
| Mutually exclusive events | $0$ |

### Law of Total Probability

If $B$ and $B^c$ divide the sample space, then:

$$
P(A)=P(A\mid B)P(B)+P(A\mid B^c)P(B^c)
$$

This gives the overall probability of $A$ as a weighted average of the conditional probabilities. The general form is described in [[Bayes' Theorem]].

## Tree Diagrams

A tree diagram represents a sequential experiment. Each branch represents an outcome at one stage.

Rules:

- The first set of branches shows unconditional probabilities.
- Later branches show conditional probabilities given the previous branches.
- The probabilities on the branches leaving one node sum to $1$.
- Multiply along a path to obtain the probability of that path.
- Add the probabilities of different paths that lead to the same event.

### Example

A box contains 3 red and 2 blue balls. Two balls are drawn without replacement.

```
                   ┌─ Red  (2/4) ── P(RR) = 3/5 · 2/4 = 6/20
      ┌─ Red (3/5) ┤
      │            └─ Blue (2/4) ── P(RB) = 3/5 · 2/4 = 6/20
Start ┤
      │            ┌─ Red  (3/4) ── P(BR) = 2/5 · 3/4 = 6/20
      └─ Blue (2/5)┤
                   └─ Blue (1/4) ── P(BB) = 2/5 · 1/4 = 2/20
```

The four path probabilities sum to $1$.

The probability that the second ball is red is found by adding the two paths that end in red:

$$
P(R_2)=\frac{6}{20}+\frac{6}{20}=\frac{3}{5}
$$

The probability that the first ball was red given that the second ball is red is:

$$
P(R_1\mid R_2)=\frac{P(R_1\cap R_2)}{P(R_2)}=\frac{6/20}{12/20}=\frac{1}{2}
$$

## Contingency Tables

A contingency table shows the counts for two categorical variables. Conditional probabilities are found by restricting attention to one row or one column.

### Example

A sample of 200 students is classified by study programme and whether they passed an exam.

| | Passed | Failed | Total |
|---|---:|---:|---:|
| Programme A | 70 | 30 | 100 |
| Programme B | 50 | 50 | 100 |
| Total | 120 | 80 | 200 |

**Marginal probability** uses a row or column total divided by the grand total:

$$
P(\text{Passed})=\frac{120}{200}=0.60
$$

**Joint probability** uses a cell divided by the grand total:

$$
P(A\cap\text{Passed})=\frac{70}{200}=0.35
$$

**Conditional probability** uses a cell divided by the row or column total of the condition:

$$
P(\text{Passed}\mid A)=\frac{70}{100}=0.70
$$

$$
P(A\mid\text{Passed})=\frac{70}{120}=0.583
$$

The two conditional probabilities are different because they are divided by different totals.

### Checking Independence in a Table

The variables are independent if the conditional probability equals the marginal probability:

$$
P(\text{Passed}\mid A)=0.70\neq 0.60=P(\text{Passed})
$$

Therefore, passing the exam and study programme are not independent in this table.

Under independence, the expected count in a cell is:

$$
E=\frac{\text{row total}\cdot\text{column total}}{\text{grand total}}
$$

This is the basis of the chi-square test of independence described in [[Chi-Square Tests]].

## Interpretation

The condition is the information that is known. The phrase following "given that", "among", "of those who" or "if" identifies the condition and therefore the denominator.

| Wording | Probability |
|---|---|
| "The probability that a student passed and is from programme A" | $P(A\cap\text{Passed})$ |
| "The probability that a student from programme A passed" | $P(\text{Passed}\mid A)$ |
| "Among those who passed, the proportion from programme A" | $P(A\mid\text{Passed})$ |

## Python Reference

Conditional probabilities can be calculated directly from the definition.

```python
p_a_and_b = 0.35
p_b = 0.60

# P(A | B)
p_a_given_b = p_a_and_b / p_b
```

For a contingency table, use NumPy to divide cells by row or column totals.

```python
import numpy as np

table = np.array([
    [70, 30],
    [50, 50]
])

total = table.sum()
row_totals = table.sum(axis=1)
column_totals = table.sum(axis=0)

# Joint probabilities
joint = table / total

# P(column | row): divide each row by its row total
conditional_on_row = table / row_totals[:, None]

# P(row | column): divide each column by its column total
conditional_on_column = table / column_totals
```

With Pandas, `pd.crosstab()` can calculate conditional distributions directly.

```python
import pandas as pd

# Conditional distribution within each row
pd.crosstab(df["programme"], df["result"], normalize="index")

# Conditional distribution within each column
pd.crosstab(df["programme"], df["result"], normalize="columns")

# Joint distribution
pd.crosstab(df["programme"], df["result"], normalize="all")
```

## Exam Notes

- $P(A\mid B)=P(A\cap B)/P(B)$.
- The condition determines the denominator.
- $P(A\mid B)$ and $P(B\mid A)$ are generally different.
- Multiplication rule: $P(A\cap B)=P(A)P(B\mid A)$.
- Independence: $P(A\mid B)=P(A)$, or equivalently $P(A\cap B)=P(A)P(B)$.
- $P(A^c\mid B)=1-P(A\mid B)$, but $P(A\mid B^c)$ must be calculated separately.
- In a tree diagram, multiply along branches and add across paths.
- In a contingency table, conditional probabilities use a row or column total as the denominator.
- Sampling without replacement produces conditional probabilities that change between draws.
- To reverse a conditional probability, use Bayes' theorem.
