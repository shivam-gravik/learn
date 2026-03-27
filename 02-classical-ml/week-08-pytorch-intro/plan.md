# Week 8: From NumPy to PyTorch — Your First Neural Network

> **Phase:** 2 — Classical ML → Deep Learning Bridge
> **Time budget:** ~8 hours (deeper week)
> **Dates:** May 18 – May 24, 2026

## Why This Matters

PyTorch is the lingua franca of modern ML research and increasingly of production. This week bridges everything you built by hand (autograd, training loops, gradient descent) into a framework that does the heavy lifting. It's like moving from raw socket programming to using gRPC — same concepts, industrial-strength tool.

---

## Outcomes

- [ ] Understand PyTorch tensors, autograd, and modules
- [ ] Build a simple feedforward network (MLP) in PyTorch
- [ ] Train on MNIST and achieve >95% accuracy
- [ ] Understand the PyTorch training loop pattern

---

## Concepts

1. **`torch.Tensor`** — GPU-accelerated NumPy. Same operations, different backend.
2. **`torch.autograd`** — automatic differentiation. YOUR Week 2 autograd, but industrial-grade.
3. **`nn.Module`** — building blocks of all neural networks. Think of it as a composable service.
4. **`nn.Linear`** — a matrix multiply + bias (your linear regression, as a layer)
5. **Activation functions** — `nn.ReLU`, `nn.Sigmoid`, `nn.Tanh`. Non-linearity between layers.
6. **`torch.optim`** — optimizers (SGD, Adam). Encapsulate the update step.
7. **`DataLoader`** — batching, shuffling, parallel data loading. Like a Kafka consumer for training data.

---

## Hands-on Tasks

### Exercise 1: Port Linear Regression to PyTorch

Take your Week 4 linear regression and rewrite it in PyTorch:
```python
model = nn.Linear(n_features, 1)
criterion = nn.MSELoss()
optimizer = torch.optim.SGD(model.parameters(), lr=0.01)

for epoch in range(epochs):
    pred = model(X)
    loss = criterion(pred, y)
    loss.backward()
    optimizer.step()
    optimizer.zero_grad()
```
- Verify weights match your NumPy implementation

### Exercise 2: MNIST MLP

Build a multi-layer perceptron for MNIST digit classification:
1. Architecture: `784 → 256 → 128 → 10`
2. Use ReLU activations between layers
3. Use `DataLoader` for batching
4. Train for 10 epochs
5. Target: >95% accuracy on test set
6. Plot: loss curve, accuracy curve, confusion matrix

### Exercise 3: Activation Function Comparison

Train the same MLP architecture with different activations:
- ReLU
- Sigmoid
- Tanh
- LeakyReLU

Compare: convergence speed, final accuracy, gradient magnitudes (use `.grad`).

### Exercise 4: Regularization with Dropout

1. Train without dropout — observe test accuracy
2. Add `nn.Dropout(0.5)` between layers — observe effect
3. Document: how does dropout affect training vs test accuracy?

---

## Stretch Goal

1. Implement a custom loss function (e.g., focal loss for imbalanced classification)
2. Implement a custom `Dataset` class for loading your own data
3. Save and load model checkpoints with `torch.save` / `torch.load`

---

## Key PyTorch Patterns to Internalize

```python
# The universal PyTorch training loop
model.train()
for batch_x, batch_y in dataloader:
    optimizer.zero_grad()           # Clear old gradients
    predictions = model(batch_x)    # Forward pass
    loss = criterion(predictions, batch_y)  # Compute loss
    loss.backward()                 # Backward pass (compute gradients)
    optimizer.step()                # Update weights

# Evaluation (no gradients needed)
model.eval()
with torch.no_grad():
    predictions = model(test_x)
```

---

## Deliverables

- [ ] `pytorch_linear_regression.py` — ported from NumPy
- [ ] `mnist_mlp.py` — MNIST classifier
- [ ] `activation_comparison.py` — experiment results
- [ ] `notes.md` — "PyTorch as the operating system for neural networks"

## Exit Criteria

- [ ] Linear regression in PyTorch matches NumPy implementation
- [ ] MNIST MLP achieves >95% accuracy
- [ ] Can explain autograd by comparing to Week 2 micrograd
- [ ] Can write a PyTorch training loop from memory
- [ ] Notes compare PyTorch abstractions to backend engineering patterns
