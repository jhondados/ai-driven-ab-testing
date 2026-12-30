# Bayesian A/B Testing

A Bayesian comparison of two conversion rates. It estimates the probability that the variant beats the control and the expected loss of each choice.

> **Status:** study project. It does not come from client work, and it has no production results.

**[Bayesian A/B test](https://jhondados.github.io/portfolio/demos/ab-test-bayesiano/)**

The demo runs in the browser. It is a separate implementation in the portfolio repository, with its own method and limits.

## What is in the repository

- `testing/bayesian_engine.py`: a Beta-Binomial model with random sampling and a decision threshold of 95%.

## Known limits

- It does not generate hypotheses, calculate sample size or write reports.
- It has no stopping rule. Checking the result many times during a test can lead to wrong decisions.
- No random seed is set, so results vary slightly between runs.
- There are no automated tests.

## License

[MIT](LICENSE)

---

Jhon Martinez · [LinkedIn](https://www.linkedin.com/in/jhon-e-martinez/) · [Portfolio](https://jhondados.github.io/portfolio/)
