**Prior probability** is the probability of an event happening before we have any additional information. **Posterior probability** is the probability of an event happening after we have considered additional information.

Bayes' theorem allows us to calculate the posterior probability of an event given the prior probability and the likelihood of the event happening. Likelihood is the probability of the evidence happening given that the event happened.

Here is a simple example:

Suppose we have a bag of marbles, and we know that 70% of the marbles are red and 30% of the marbles are blue. We randomly draw a marble from the bag.

The prior probability of drawing a red marble is 70%. The prior probability of drawing a blue marble is 30%.

Now, suppose we look at the marble and see that it is red. The likelihood of drawing a red marble is 100%, because we know that the marble is red.

Using Bayes' theorem, we can calculate the posterior probability of drawing a red marble given that the marble is red:


Posterior probability = Prior probability * Likelihood / (Prior probability * Likelihood + (1 - Prior probability) * Likelihood)


```
Posterior probability = 0.7 * 1 / (0.7 * 1 + 0.3 * 0)
```

```
Posterior probability = 1.0
```

This means that the probability of drawing a red marble given that the marble is red is 100%.

Bayes' theorem can be used to update our beliefs about the world as we receive new information. It is a powerful tool for reasoning under uncertainty and is used in a wide variety of fields, including machine learning, statistics, and artificial intelligence.

Here are some additional examples of prior probability and posterior probability:

* **Prior probability:** The probability that a coin toss will land on heads.
* **Posterior probability:** The probability that a coin toss will land on heads given that the previous coin toss landed on heads.
* **Prior probability:** The probability that a patient has a disease.
* **Posterior probability:** The probability that a patient has a disease given that the patient tested positive for the disease.
* **Prior probability:** The probability that a customer will churn.
* **Posterior probability:** The probability that a customer will churn given that the customer has viewed a lot of products and has not made a purchase in a while.

Prior probability and posterior probability are important concepts in machine learning and statistics. They can be used to develop more accurate and reliable models.