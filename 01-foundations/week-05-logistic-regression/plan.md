# Week 5: Logistic Regression & Binary Classification

> **Phase:** 1 — Mathematical Foundations
> **Time budget:** ~7 hours
> **Dates:** April 27 – May 3, 2026

## Why This Matters

Classification is the most common ML task. Logistic regression introduces the sigmoid (which reappears everywhere in neural nets), cross-entropy loss, and the evaluation metrics you'll use for every model. This is where you first confront the precision-recall tradeoff — the ML equivalent of the latency-throughput tradeoff.

---

## Outcomes

- [ ] Implement logistic regression from scratch
- [ ] Understand sigmoid as a probability squashing function
- [ ] Understand cross-entropy loss — why not MSE for classification
- [ ] Implement precision, recall, F1, ROC/AUC from scratch

---

## Concepts

1. **Sigmoid function** — maps any real number to (0, 1): `σ(z) = 1 / (1 + e⁻ᶻ)`
2. **Cross-entropy loss** — penalizes confident wrong predictions: `-[y log(ŷ) + (1-y) log(1-ŷ)]`
3. **Decision boundary** — the hyperplane where `P(y=1) = 0.5`
4. **Precision** — of all predicted positives, how many are correct?
5. **Recall** — of all actual positives, how many did we catch?
6. **F1 score** — harmonic mean of precision and recall
7. **ROC/AUC** — evaluating across all thresholds

---

## Hands-on Tasks

### Exercise 1: Logistic Regression from Scratch
- Use a binary classification dataset (sklearn `make_classification` or breast cancer dataset)
- Implement sigmoid, cross-entropy loss, gradient computation, training loop
- Plot loss curve and decision boundary

### Exercise 2: Evaluation Metrics from Scratch
- Implement: confusion matrix, precision, recall, F1, ROC curve, AUC
- Compare your implementations with sklearn metrics
- Experiment: tune threshold from 0.1 to 0.9, plot precision vs recall

### Exercise 3: Why Not MSE for Classification?
- Train logistic regression with MSE loss instead of cross-entropy
- Compare convergence — observe how MSE creates vanishing gradients for sigmoid

---

## Stretch Goal

Implement multi-class logistic regression (softmax):
- Extend to 3+ classes
- Implement softmax function and categorical cross-entropy
- Test on Iris dataset

---

## Deliverables

- [ ] `logistic_regression.py` — full implementation
- [ ] `evaluation_metrics.py` — precision, recall, F1, ROC/AUC
- [ ] `notes.md` — "evaluation metrics as SLOs for models"

## Exit Criteria

- [ ] Logistic regression converges and achieves reasonable accuracy
- [ ] Can explain why cross-entropy, not MSE, for classification
- [ ] Metrics implementation matches sklearn
- [ ] Can explain precision-recall tradeoff using a real example
