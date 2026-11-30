### Probability

Probability is how often something *x* occurs, out of all given cases. Let's take example of spam classification, where we are given a set of emails and out of them, we need to classify and count emails as spam or legitimate (also called ham).

Let's consider that out of those 100 emails, 30 are spam, and 70 are ham. The count of an observed output is represented by $`N(A)`$, where A is the output. For emails, the two possible outputs can be spam or ham. Hence, we can say that $`N(Spam)`$ or $`N(S)=30`$ and $`N(Ham)`$ or $`N(H)=70`$. The total number of events, can be represented by the letter $`n`$. In the case of emails, $`n=100`$.

**Relative frequency of an event A**

$$p=\frac{N(A)}{n}$$

The resulting answer to this fraction is the probability of event A. It can be represented by $`p`$.

Given the email case:

$$
\begin{array}{l}
P(S)=\frac{30}{100}=0.3 \\
P(H)=\frac{70}{100}=0.7
\end{array}
$$

### Conditional Probability

Conditional probability is defined as the probability of an event $`A`$ given that event $`B`$ has occurred. It is indicated with:

$$
P(A \mid B)
$$

This can be thought of as "how often, out of only the cases where something else is true". The above equation is read as "probability of A given B". 

In the email case, assume that the word "free" appears in 15 of the 30 spam emails and 7 of the 70 ham emails. Here, the given part ($`B`$) becomes either 30 or 70 depending on what context one is referring to, i.e., whether spam or ham case. The variable $`A`$ measured against the given part is the number of emails containing the word "free", and this too, depends on the context, it is 15 for spam, and 7 for ham.

$$
\begin{array}{l}
P(\frac{free}{spam})=\frac{15}{30}=0.5 \\
P(\frac{free}{ham})=\frac{7}{70}=0.1
\end{array}
$$

The results are read as "half of the spam emails contain 'free' and a tenth of ham emails contain 'free'". However, note that $`P(A \mid B)`$ is not equals to $`P(B \mid A)`$. "Most spam contains 'free'" is a different claim from "most emails containing 'free' are spam". The later depends on the size of the set as a whole, and the size of the subsets itself.

### Deriving Bayes' Theorem

Given two events $`A`$ and $`B`$, the conditional probability $`P(A \mid B)`$ can be written as:

$$
P(A \mid B) = \frac{P(B \mid A) \cdot P(A)}{P(B)}
$$

Intuitively, start with the probability that two things are both true, e.g., an email is spam and contains "free". It can be computed in two ways:

1. Spam emails first, then the ones with free:

$$
P(spam) \times P(free \mid spam)
$$

2. Emails with "free" first, then spam ones:

$$
P(free) \times P(spam \mid free)
$$

The resulting subsets in each case represents the same group of emails, so they are equal.

$$
P(free) \times P(spam \mid free) = P(spam) \times P(free \mid spam)
$$

Diving both sides by $`P(free)`$ yields the following expression:

$$
P(spam \mid free) = \frac{P(free \mid spam) \times P(spam)}{P(free)}
$$

This is Bayes' Theorem. It lets us flip a conditional probability around, from "how often a particular subset contains a given artifact" to "how likely a given artifact belongs to that particular subset".

There are names of each part in the above expression. Generally:

$$
\text{posterior}=\frac{(\text{likelihood} \times \text{prior})}{\text{evidence}}
$$

Term | In our example | Meaning
-- | -- | --
Prior, $`P(spam)`$ | 0.3 | What you believe before looking at the email
Likelihood, $`P(free \mid spam)`$ | 0.5 | How well "spam" explains seeing this word
Evidence, $`P(free)`$ | ? | How common the word is overall
Posterior, $`P(spam \mid free)`$ | ? | What you believe after seeing the word

Getting the evidence: An email containing "free" is either spam or ham, so add up both routes:

$$
\begin{aligned}
P(free) &= P(free \mid spam) \cdot P(spam) + P (free \mid ham) \cdot P(ham) \\
&= 0.5 \times 0.3 + 0.1 \times 0.7 \\
&= 0.15 + 0.07 \\
&= 0.22
\end{aligned}
$$

Here, cross check the fact, that "free" occurs in 15 spam and 7 ham. Hence, 22 out of 100 contain "free"/

The posterior:

$$
P(spam \mid free) = 0.15 / 0.22 \approx 0.68
$$

Before the reading the email, one could say, that there is 30% chance of spam. After seeing "free" one would say about 68%. That is Bayesian updating, i.e., evidence moves ones belief.