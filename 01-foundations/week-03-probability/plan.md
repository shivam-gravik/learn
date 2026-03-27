# Week 3: Probability, Distributions, and Why ML is Fundamentally Bayesian

> **Phase:** 1 — Mathematical Foundations
> **Time budget:** ~7 hours
> **Dates:** April 13 – April 19, 2026

## Why This Matters

ML models don't output "answers" — they output probability distributions. Understanding probability is how you move from "the model says X" to "the model is 73% confident in X, and here's why that matters." This is the difference between a junior ML practitioner and someone who can reason about model behavior in production.

---

## Outcomes

- [ ] Understand probability distributions as tools for modeling uncertainty
- [ ] Grasp Bayes' theorem as an update rule
- [ ] Understand MLE and MAP as optimization targets
- [ ] Connect probability to loss functions

---

## Day 1–2 (Mon–Tue): Concept Foundation — 2 hrs

### Topics in Order

1. **Probability basics** (30 min) — joint, conditional, marginal, independence
2. **Bayes' theorem** (30 min) — prior × likelihood → posterior (belief updating)
3. **Common distributions** (30 min) — Bernoulli, Gaussian, multinomial
4. **MLE** (30 min) — finding parameters that make data most likely

---

## Day 3–4 (Wed–Thu): Build — 3 hrs

### Exercise 1: Naive Bayes Spam Classifier

Build from scratch:
1. Load a spam/ham dataset (e.g., SMS Spam Collection)
2. Compute word frequencies per class
3. Apply Bayes' theorem to classify new messages
4. Evaluate with precision, recall, F1

### Exercise 2: Cross-Entropy Deep Dive

1. Compute cross-entropy loss manually for a binary classification example
2. Show why cross-entropy penalizes confident wrong predictions more
3. Implement and compare with `scipy.stats.entropy`

---

## Day 5–6 (Fri–Sat): Deepen — 1.5 hrs

### Exercise 3 (Stretch): MLE for Gaussians

1. Generate samples from a known Gaussian (μ=5, σ=2)
2. Implement MLE to estimate μ and σ from data
3. Visualize the log-likelihood surface
4. Show convergence as sample size increases

---

## Day 7 (Sun): Reflect & Ship — 0.5 hrs

### Write `notes.md` covering:
1. Bayes' theorem — each component explained
2. Why cross-entropy is used as a loss function
3. MLE in one paragraph
4. "Bayesian updating as eventual consistency for beliefs" analogy

---

## Deliverables

- [ ] `naive_bayes.py` — spam classifier
- [ ] `cross_entropy.py` — manual computation and analysis
- [ ] `mle_gaussian.py` — MLE implementation (stretch)
- [ ] `notes.md` — engineering notes

## Exit Criteria

- [ ] Can state Bayes' theorem and explain each component
- [ ] Naive Bayes classifier achieves reasonable accuracy
- [ ] Can explain why cross-entropy is used as a loss function
- [ ] Can explain MLE in one paragraph
