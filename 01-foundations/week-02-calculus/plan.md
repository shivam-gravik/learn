# Week 2: Calculus for Machines — Derivatives, Gradients, and the Chain Rule

> **Phase:** 1 — Mathematical Foundations
> **Time budget:** ~7 hours
> **Dates:** April 6 – April 12, 2026

## Why This Matters

Gradient descent is THE optimization algorithm of ML. Without understanding gradients, backpropagation is a black box. Think of this as understanding consensus algorithms before using Raft — you need the "why" before the "how."

---

## Outcomes

- [ ] Understand derivatives as rates of change
- [ ] Understand gradients as multi-dimensional derivatives
- [ ] Grok the chain rule as "composing derivative pipes"
- [ ] Implement gradient descent from scratch

---

## Day 1–2 (Mon–Tue): Concept Foundation — 2 hrs

### Topics in Order

1. **Derivative of common functions** (30 min) — polynomial, exponential, sigmoid
2. **Partial derivatives** (30 min) — gradient as a vector of partials
3. **Chain rule** (30 min) — derivative of composed functions; core of backprop
4. **Gradient descent** (30 min) — update rule: `w = w - lr * dL/dw`

### Exercise 1: Numerical vs Analytical Gradients

Implement numerical differentiation (finite differences) and compare with hand-derived analytical gradients for:
- `f(x) = x²`
- `f(x) = sigmoid(x)`
- `f(x, y) = x² + 3xy + y²`

---

## Day 3–4 (Wed–Thu): Build — 3 hrs

### Exercise 2: Mini Autograd Engine

Build a tiny autograd engine (inspired by Karpathy's micrograd):

```python
class Value:
    def __init__(self, data, _children=(), _op=''):
        self.data = data
        self.grad = 0.0
        self._backward = lambda: None
        self._prev = set(_children)

    def __add__(self, other): ...
    def __mul__(self, other): ...
    def backward(self): ...
```

Requirements:
- Track computation graph (forward pass)
- Implement `backward()` using topological sort + chain rule
- Support: add, multiply, power, relu

### Exercise 3: Optimize with Your Autograd

Use your autograd to find the minimum of `f(x, y) = (x - 3)² + (y + 2)²`
- Start from random point
- Run gradient descent for 100 steps
- Verify convergence to (3, -2)

---

## Day 5–6 (Fri–Sat): Deepen — 1.5 hrs

### Exercise 4 (Stretch): Extend Autograd

Add support for:
- `sigmoid(x) = 1 / (1 + exp(-x))`
- `tanh(x)`
- Build a simple 2-layer neural network using only your `Value` class
- Train it on XOR problem

---

## Day 7 (Sun): Reflect & Ship — 0.5 hrs

### Write `notes.md` covering:
1. How does backpropagation relate to the chain rule?
2. "Gradient descent as a convergence protocol" — what's the analogy?
3. Why does learning rate matter? What happens if it's too big/small?
4. How does your autograd compare to what PyTorch does?

---

## Deliverables

- [ ] `numerical_gradients.py` — numerical vs analytical comparison
- [ ] `autograd.py` — mini autograd engine
- [ ] `optimize.py` — gradient descent optimization demo
- [ ] `notes.md` — engineering notes

## Exit Criteria

- [ ] Can compute derivatives of composed functions by hand
- [ ] Can explain backpropagation without referencing "magic"
- [ ] Autograd engine correctly computes gradients for basic expressions
- [ ] Can explain why learning rate matters using a concrete example
