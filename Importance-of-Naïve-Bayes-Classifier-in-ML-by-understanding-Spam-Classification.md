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

### Problem

The discussion till now focused on just one word in isolation, or in general, one artifact amongst a given noise. A real email has dozens of words, say, $`w_{1}, w_{2}, w_{3},...,w_{n}`$. What we really intend to achieve with our classifier is:

$$
P(spam \mid w_1, w_2, w_3,...,w_n)
$$

Mathematically, Bayes still applies here:

$$
P(spam \mid w_1,...,w_n) = \frac{P(spam | w_1,...,w_n \mid spam) \times P(spam)}{P(spam \mid w_1,...,w_n)}
$$

But reality has something else to say about likelihood - $`P(w_1,...w_n \mid spam)`$ and that is the problem. The thing being pointed out is the probability of seeing this exact combination of words in a spam email. To estimate it from data, one would need many spam emails containing that exact combination. Most combinations of $`x`$ words have never appeared together even once. With a vocabulary of more than 10,000 words, the number of possible combinations is astronomically large and there is no way to count them.

Bayes works fine for one word but for a whole email, one would need to have seen the exact word combination before.

### Naive assumptions

Continuing from the problem before, this situation provides a window for one to make certain assumption. In this case of spam classification, the assumption is to assume that each word appears independently of the others, once you know the class.

In probability, if A and B are independent, $`P(A \text{ and } B) = P(A) \times P(B)`$. So the impossible condensed likelihood breaks into individual parts:

$$
P(w_1,...,w_n \mid spam) \approx P(w_1 \mid spam) \times P(w_2 \mid spam) \times ... \times P(w_n \mid spam)
$$

Now each part is just "how often does this one word show up in spam?", which is relatively easy to count. Again, the assumption is obviously false. In real spam, "click", and "here" tend to appear together, and "Nigerian" makes "prince" more likely (see [Advanced-fee scam](http://en.wikipedia.org/wiki/Advance-fee_scam)). Achieving accurate probabilities from an always expanding and complex set is difficult to achieve. One only needs the ranking to come out right, i.e., spam scoring higher than ham. The errors from the bad assumption hit both classes similarly, so the comparison usually survives even when the numbers themselves are off. In practice, Naive Bayes is surprisingly strong spam filter.

### Dropping the denominator

To classify, we compute the posterior for spam and for ham and pick the bigger one,. Both have the same denominator, $`P(w_1, ..., w_n)`$, since it is the same email. So we can skip it, and compare just the tops:

$$
\begin{aligned}
score(spam) &= P(spam) &\times P(w_1 \mid spam) &\times P(w_2 \mid spam) &\times ... \\
score(ham) &= P(ham) &\times P(w_2 \mid ham) &\times P(w_3 \mid ham) &\times ...
\end{aligned}
$$

Whichever score is bigger wins. Formally, this is written as **argmax**, "the class that maximizes this":

$$
\text{predicted class}=\text{argmax over } c\text{ of } P(c) \times \prod P(w_i \mid c)
$$

($`\prod`$ means multiplying all together)

An example: adding a second word, "meeting". Let's say, it appears in 3 of 30 spam emails (0.1) and 28 of 70 ham emails (0.4). Now, email says, "free meeting".

$$
\begin{aligned}
score(spam) &= 0.3 &\times 0.5 &\times 0.1 &= 0.015 \\
score(ham) &= 0.7 &\times 0.1 &\times 0.4 &= 0.028
\end{aligned}
$$

Ham wins. "free" pushed towards spam, but "meeting" pushed harder towards ham, and the prior already favored ham. Now to turn the scores back into real probabilities, divide each by their total: $P(spam)=\frac{0.015}{0.043} \approx 35%$. 

Each word casts a weighed vote for spam or ham, the prior is a head start, and the bigger total wins.

### Scikit-learn's `MultinonialNB`

Scikit-learn is a widely used python library for classic ML (models, splitting, metrics, and grid search). It has a function called `CountVectorize`. For intuition, we used "fraction of emails containing the word". The function instead counts how many times each word appears:

$$
P(word \mid spam)=\frac{\text{(times word appears in all spam emails)}}{\text{(total words in all spam emails)}}
$$

This turns each email into a row of word counts, and the model adds those counts up per class. 

### Zero Probabilities (Laplace smoothing)

Suppose "lottery" appears in spam but never in your ham training emails. Then:

$$
P(lottery \mid ham)=0 / (anything) = 0
$$

A single zero wipes out the whole ham score. Any email containing "lottery" can never be ham, however, legitimate the rest of it is. One unseen word is treated as absolute proof, which is far too fragile. This can be fixed, by adding a small fake count to every word. This is Laplace (additive) smooting:

$$
P(word \mid spam) = \frac{count(\text{word in spam} + \alpha)}{\text{total spam words} + \alpha \times V}
$$

where,
* $`\alpha`$ is the fake count, typically 1
* $`V`$ is the vocabulary size. 

Now nothing is ever exactly zero because unseen words just get a small probability.

### Tiny numbers (logarithms)

Word probabilities are small, like 0.001. Multiple 500 of them, and we get roughly $`10^{-1500}`$, which is smaller than a computer can store, so it rounds to 0. This is called underflow. In such cases, logarithms come in handy. Two properties make this work:

1. $`log(a \times b) = log(a) + log(b)`$, so the product becomes a sum, and sums of moderate negative numbers are no problem.
2. log is always increasing. If $`x \gt y`$, then $`log(x) \gt log(y)`$, so whichever class had the bigger product also has the bigger log sum. The winner does not change.

So what the code really computes it:

$$
\text{log score(c) = log P(c) + }\sum \text{log P}(w_i \mid c)
$$

---

### Summary

Naive Bayes classifies an email by asking whether spam or ham better explains the words in it. Bayes' theorem turns "how often does spam contain these words?" into "how likely is spam, given these words?", and the prior keeps the answer grounded in how common each class is. Measuring whole word combinations is impossible, so the model naively treats words as independent and multiplies their individual probabilities. That's wrong (as "Nigerian" and "prince" show), but it rarely changes which class wins. Smoothing stops an unseen word from zeroing out a class. Logs stop the numbers from becoming too small for the computer, without changing the winner.