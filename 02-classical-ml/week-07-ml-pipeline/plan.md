# Week 7: The ML Pipeline — Feature Engineering, Cross-Validation, and Experiment Design

> **Phase:** 2 — Classical ML
> **Time budget:** ~7 hours
> **Dates:** May 11 – May 17, 2026

## Why This Matters

This is where your backend engineering instincts become a superpower. ML pipelines have the same concerns as data pipelines — reproducibility, validation, testing, versioning. This week cements the engineering practices that separate ML engineers from ML hobbyists. Think of it as building the CI/CD pipeline for models.

---

## Outcomes

- [ ] Build a reproducible ML pipeline
- [ ] Understand cross-validation as out-of-sample testing
- [ ] Understand feature engineering as domain-driven data transformation
- [ ] Design experiments with proper baselines and controls

---

## Concepts

1. **Train/val/test split** — purpose of each; test set is sacred
2. **K-fold cross-validation** — robust performance estimation
3. **Data leakage** — the silent killer; fitting on future information
4. **Feature engineering** — encoding categoricals, scaling numericals, interaction terms
5. **Pipeline abstraction** (sklearn Pipeline) — preventing leakage by chaining transforms
6. **Hyperparameter tuning** — grid search, random search, Bayesian optimization
7. **Experiment logging** — hypothesis → method → result → conclusion

---

## Hands-on Tasks

### Exercise 1: End-to-End sklearn Pipeline

Build a proper pipeline for a real dataset (e.g., Ames Housing or Adult Income):
```python
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer

pipeline = Pipeline([
    ('preprocessor', ColumnTransformer([
        ('num', StandardScaler(), numerical_cols),
        ('cat', OneHotEncoder(), categorical_cols),
    ])),
    ('model', RandomForestClassifier())
])
```
- Include preprocessing, feature engineering, and model in one object
- Evaluate with cross-validation

### Exercise 2: Cross-Validation from Scratch

1. Implement k-fold CV manually (split data into k folds, train on k-1, test on 1, rotate)
2. Compare your results with `sklearn.model_selection.cross_val_score`
3. Why is stratified k-fold important for imbalanced datasets?

### Exercise 3: Demonstrate Data Leakage

1. Fit a scaler on the entire dataset BEFORE splitting → observe inflated metrics
2. Fit a scaler only on training data → observe honest metrics
3. Document the difference — this is why pipelines matter

### Exercise 4: Hyperparameter Search

- Run `GridSearchCV` or `RandomizedSearchCV` on your pipeline
- Log results: params → score for each configuration
- Identify the best model and explain why

---

## Stretch Goal

Set up experiment tracking with MLflow or Weights & Biases:
- Log parameters, metrics, and artifacts for each run
- Compare runs in the dashboard

---

## Deliverables

- [ ] `ml_pipeline.py` — reproducible end-to-end pipeline
- [ ] `cross_validation.py` — from-scratch CV implementation
- [ ] `experiment_log.md` — structured experiment results
- [ ] `notes.md` — "ML pipelines as CI/CD for models"

## Exit Criteria

- [ ] Pipeline runs end-to-end without data leakage
- [ ] Cross-validation results are stable and documented
- [ ] Can explain three forms of data leakage
- [ ] Experiment log has clear structure: hypothesis → method → result → conclusion
