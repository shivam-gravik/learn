# Week 6: Decision Trees, Ensembles, and the Bias-Variance Tradeoff

> **Phase:** 2 — Classical ML
> **Time budget:** ~7 hours
> **Dates:** May 4 – May 10, 2026

## Why This Matters

In production, tree-based ensembles (Random Forest, XGBoost) still dominate tabular/structured data. Understanding them builds intuition for model complexity, overfitting, and the bias-variance tradeoff — which applies equally to neural networks. Think of ensembles as redundant replicas for fault tolerance in distributed systems.

---

## Outcomes

- [ ] Understand decision trees as recursive partitioning
- [ ] Understand why single trees overfit and ensembles don't
- [ ] Implement a decision tree from scratch
- [ ] Use Random Forest and XGBoost via sklearn/xgboost

---

## Concepts

1. **Information gain / Gini impurity** — how to choose the best split
2. **Tree depth as model complexity** — deeper = more memorization
3. **Overfitting** — memorization vs generalization
4. **Bias-variance decomposition** — the fundamental tradeoff
5. **Bagging** (Random Forest) — variance reduction via averaging
6. **Boosting** (XGBoost/LightGBM) — bias reduction via sequential correction
7. **Feature importance** — which features matter most?

---

## Hands-on Tasks

### Exercise 1: Decision Tree from Scratch
- Implement a decision tree classifier with binary splits
- Use information gain as splitting criterion
- Support max_depth parameter to control overfitting

### Exercise 2: Ensemble Comparison
- Pick a Kaggle dataset (Titanic or Housing Prices)
- Train and compare: single tree vs Random Forest vs XGBoost
- Compare: accuracy, overfitting, training time, feature importance
- Document results in a comparison table

### Exercise 3: Bias-Variance Visualization
- Generate data from a known function with noise
- Fit models of increasing complexity (tree depth 1, 3, 5, 10, unlimited)
- Plot train vs test error — show the U-curve

---

## Stretch Goal

Implement a minimal gradient boosting algorithm from scratch:
- Train a weak tree
- Compute residuals
- Train next tree on residuals
- Repeat for N rounds

---

## Deliverables

- [ ] `decision_tree.py` — from-scratch tree
- [ ] `ensemble_comparison.py` — benchmark comparison
- [ ] `notes.md` — "bias-variance as the fundamental ML tradeoff"

## Exit Criteria

- [ ] Decision tree implementation correctly splits on information gain
- [ ] Can explain bias-variance tradeoff with a diagram
- [ ] Benchmark comparison is documented with clear conclusions
- [ ] Can explain when to use trees vs linear models vs neural nets
