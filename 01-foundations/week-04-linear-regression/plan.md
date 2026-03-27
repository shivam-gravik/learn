# Week 4: Linear Regression — Your First Model from Scratch

> **Phase:** 1 — Mathematical Foundations
> **Time budget:** ~7 hours
> **Dates:** April 20 – April 26, 2026

## Why This Matters

Linear regression is the "Hello World" of ML. It touches every concept: data → model → loss → gradient → update → evaluate. If you can implement this loop cleanly, every future model is a variation on this theme.

---

## Outcomes

- [ ] Implement linear regression with gradient descent (NumPy only)
- [ ] Understand the training loop as a feedback system
- [ ] Understand loss landscape and convergence
- [ ] Connect to sklearn's implementation

---

## Concepts

1. **Hypothesis function:** `y = Wx + b`
2. **Mean Squared Error loss** — averaging squared prediction errors
3. **Gradient computation for MSE** — analytical gradient derivation
4. **The training loop:** forward → loss → backward → update
5. **Feature normalization** — why and how (z-score, min-max)
6. **Analytical solution** (normal equation) vs iterative (gradient descent)
7. **Analogy:** the training loop as a PID control loop

---

## Hands-on Tasks

### Exercise 1: Linear Regression from Scratch
- Generate synthetic data: `y = 3x₁ + 7x₂ + 5 + noise`
- Implement forward pass, MSE loss, gradient computation, weight update
- Train for 1000 epochs, plot loss curve

### Exercise 2: Mini-batch Gradient Descent
- Implement mini-batch GD (batch sizes: 1, 16, 64, full)
- Compare convergence speed and loss trajectory
- Document: which batch size converges fastest? Most stably?

### Exercise 3: Regularization
- Add L2 regularization (Ridge): `loss = MSE + λ‖w‖²`
- Observe the effect on weight magnitudes
- Compare with `sklearn.linear_model.Ridge`

### Exercise 4: Compare with sklearn
- Train `sklearn.linear_model.LinearRegression` on same data
- Verify your weights match (approximately)

---

## Stretch Goal

Implement polynomial regression by feature engineering:
- Add x², x³, x₁x₂ terms to feature matrix
- Train on non-linear data
- Visualize underfitting (degree 1) vs just right (degree 3) vs overfitting (degree 10)

---

## Deliverables

- [ ] `linear_regression.py` — full from-scratch implementation
- [ ] `minibatch_comparison.py` — batch size experiment
- [ ] `notes.md` — "the training loop as a universal pattern"

## Exit Criteria

- [ ] Training loop runs and loss decreases monotonically
- [ ] Can explain the effect of learning rate on convergence
- [ ] Mini-batch vs full-batch comparison is documented
- [ ] Can whiteboard the training loop from memory
