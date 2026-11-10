# Basic Probability Theory

Probability measures how likely an event is to occur. It provides the foundation for statistical models, probability distributions and statistical inference.

## Main Concepts

### Sample Spaces and Outcomes

A **random experiment** is a process with an uncertain result.

The **sample space**, denoted by $\Omega$, is the set of all possible outcomes of a random experiment. An individual possible result is called an **outcome**.

Examples:

- Tossing a coin: $\Omega = \{H,T\}$.
- Rolling a die: $\Omega = \{1,2,3,4,5,6\}$.
- Measuring a person's height: $\Omega$ is an interval of possible real values.

An **event** is a subset of the sample space. An event can contain one outcome, several outcomes or all possible outcomes.

For a die roll, the event of obtaining an even number is:

$$
A = \{2,4,6\}
$$

The event $A$ occurs when the observed outcome belongs to $A$.

### Probability

A probability is a number between $0$ and $1$ assigned to an event. It can also be expressed as a percentage.

- $P(A)=0$ means that $A$ cannot occur.
- $P(A)=1$ means that $A$ must occur.
- Larger probabilities indicate more likely events.

The probability of the entire sample space is $1$:

$$
P(\Omega)=1
$$

The probability of the empty event is $0$:

$$
P(\varnothing)=0
$$

### Event Operations

Let $A$ and $B$ be events in the same sample space.

#### Union

The union $A \cup B$ is the event that $A$ or $B$ occurs, including the possibility that both occur.

$$
A \cup B = \{x : x \in A \text{ or } x \in B\}
$$

#### Intersection

The intersection $A \cap B$ is the event that both $A$ and $B$ occur.

$$
A \cap B = \{x : x \in A \text{ and } x \in B\}
$$

#### Complement

The complement $A^c$ is the event that $A$ does not occur.

$$
A^c = \{x \in \Omega : x \notin A\}
$$

Since exactly one of $A$ and $A^c$ occurs:

$$
P(A^c)=1-P(A)
$$

This is often useful when the probability of an event is easier to calculate through its complement.

#### Mutually Exclusive Events

Events are **mutually exclusive** or **disjoint** if they cannot occur at the same time:

$$
A \cap B = \varnothing
$$

For example, obtaining a 2 and a 5 in one die roll are mutually exclusive events.

Mutually exclusive events are not independent unless at least one of them has probability zero. If two events cannot occur together, knowing that one occurred gives information about the other.

## Mathematical Formulas

### Addition Rule

For any two events $A$ and $B$:

$$
P(A \cup B) = P(A) + P(B) - P(A \cap B)
$$

The intersection is subtracted because it is counted once in $P(A)$ and once in $P(B)$.

If $A$ and $B$ are mutually exclusive, then $P(A \cap B)=0$, so:

$$
P(A \cup B)=P(A)+P(B)
$$

Use the general addition rule for an "or" probability when the events may overlap. Use the simplified rule only when the events are mutually exclusive.

### Multiplication Rule

For any two events $A$ and $B$:

$$
P(A \cap B)=P(A)P(B\mid A)
$$

Equivalently:

$$
P(A \cap B)=P(B)P(A\mid B)
$$

Here, $P(B\mid A)$ is the probability that $B$ occurs given that $A$ has occurred.

If $A$ and $B$ are independent, then:

$$
P(B\mid A)=P(B)
$$

and therefore:

$$
P(A \cap B)=P(A)P(B)
$$

### Probability of Several Disjoint Events

If $A_1,A_2,\ldots,A_k$ are pairwise mutually exclusive, then:

$$
P\left(\bigcup_{i=1}^{k} A_i\right)=\sum_{i=1}^{k}P(A_i)
$$

If these events also cover the entire sample space, they form a partition and their probabilities sum to $1$.

### Probability Rules Summary

| Situation | Formula | Condition |
|---|---|---|
| Complement | $P(A^c)=1-P(A)$ | Always |
| Union of two events | $P(A\cup B)=P(A)+P(B)-P(A\cap B)$ | Always |
| Union of disjoint events | $P(A\cup B)=P(A)+P(B)$ | $A\cap B=\varnothing$ |
| Intersection | $P(A\cap B)=P(A)P(B\mid A)$ | Always |
| Intersection of independent events | $P(A\cap B)=P(A)P(B)$ | $A$ and $B$ independent |

## Independence

Events $A$ and $B$ are **independent** if the occurrence of one event does not change the probability of the other:

$$
P(B\mid A)=P(B)
$$

For events with positive probabilities, equivalent definitions are:

$$
P(A\mid B)=P(A)
$$

and

$$
P(A\cap B)=P(A)P(B)
$$

Independence is a modelling assumption or a property of the probability model. It is different from mutually exclusive events.

| Property | Meaning | Mathematical condition |
|---|---|---|
| Mutually exclusive | Events cannot occur together | $P(A\cap B)=0$ |
| Independent | One event does not change the probability of the other | $P(A\cap B)=P(A)P(B)$ |

For example, two separate fair coin tosses can be modelled as independent. The events of obtaining heads and tails on the same single toss are mutually exclusive, not independent.

## Worked Examples

### Addition Rule

For a fair die, let $A$ be the event of rolling an even number and $B$ the event of rolling a number greater than 4.

$$
A=\{2,4,6\}, \qquad B=\{5,6\}
$$

The events overlap at outcome 6, so:

$$
P(A)=\frac{3}{6}, \qquad P(B)=\frac{2}{6}, \qquad P(A\cap B)=\frac{1}{6}
$$

Therefore:

$$
P(A\cup B)=\frac{3}{6}+\frac{2}{6}-\frac{1}{6}=\frac{4}{6}=\frac{2}{3}
$$

### Complement Rule

The probability that a fair die roll is not a 6 is:

$$
P(\text{not 6})=1-P(6)=1-\frac{1}{6}=\frac{5}{6}
$$

### Multiplication Rule

Suppose a box contains 3 red and 2 blue balls. Two balls are drawn without replacement. The probability of drawing two red balls is:

$$
P(\text{red}_1\cap\text{red}_2)
= P(\text{red}_1)P(\text{red}_2\mid\text{red}_1)
= \frac{3}{5}\cdot\frac{2}{4}
= \frac{3}{10}
$$

The draws are not independent because the first draw changes the composition of the box.

## Interpretation

A probability statement should identify the event and the relevant sample space. For example, $P(X\geq 3)=0.2$ means that, under the assumed probability model, the event $X\geq 3$ occurs in 20% of repetitions in the long run.

Probability describes uncertainty before observing an outcome. After observing data, a probability may be updated using conditional probability or Bayes' theorem.

When calculating an "or" probability, check whether events overlap. When calculating an "and" probability, determine whether the events are independent or whether a conditional probability is required.

## Python Reference

For finite equally likely outcomes, probabilities can be calculated by counting outcomes. The following example computes the probability that a die roll is even or greater than 4.

```python
import numpy as np

outcomes = np.arange(1, 7)
even = outcomes % 2 == 0
greater_than_four = outcomes > 4

prob_even = even.mean()
prob_greater_than_four = greater_than_four.mean()
prob_both = (even & greater_than_four).mean()
prob_union = (even | greater_than_four).mean()
prob_complement_even = (~even).mean()

print(prob_union)
print(prob_even + prob_greater_than_four - prob_both)
print(prob_complement_even)
```

Boolean values are treated as $1$ for `True` and $0$ for `False`, so their mean is the proportion of outcomes satisfying the condition. The union is represented by `|`, the intersection by `&`, and the complement by `~`.

A simulation can estimate a probability by repeating a random experiment many times.

```python
import numpy as np

rng = np.random.default_rng(42)
rolls = rng.integers(1, 7, size=100_000)

estimated_probability = np.mean((rolls % 2 == 0) | (rolls > 4))
print(estimated_probability)
```

The estimate should be close to the exact value $2/3$. Increasing the number of repetitions generally reduces simulation variability, but a simulation result is an estimate rather than an exact probability.

## Exam Notes

- $\Omega$ is the sample space and an event is a subset of $\Omega$.
- Probabilities lie between $0$ and $1$, with $P(\Omega)=1$ and $P(\varnothing)=0$.
- Use $P(A^c)=1-P(A)$ for complements.
- For an "or" probability, use $P(A\cup B)=P(A)+P(B)-P(A\cap B)$.
- The simplified addition rule applies only to mutually exclusive events.
- For an "and" probability, use $P(A\cap B)=P(A)P(B\mid A)$.
- For independent events, use $P(A\cap B)=P(A)P(B)$.
- Mutually exclusive events cannot occur together; independent events do not affect each other's probabilities.
- Sampling without replacement usually creates dependence between draws.
- In Python, `|` represents a union, `&` an intersection, and `~` a complement for Boolean arrays.
- A simulation estimates a probability and is subject to random sampling variation.
