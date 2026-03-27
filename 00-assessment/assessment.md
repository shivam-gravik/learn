# Starting Point Assessment

## Profile

- **Experience:** 12 years in backend engineering
- **Core strengths:** Distributed systems, Java, relational databases, batch processing, production engineering, system design
- **Current exposure:** Application-layer AI engineering, current AI stacks
- **Goal:** Become a technically credible AI-era engineering leader

---

## Strengths That Transfer to ML

| Backend Strength | ML Equivalent |
|---|---|
| Distributed systems | Model parallelism, data parallelism, gradient synchronization, federated learning |
| Java / typed languages | Tensor shape discipline, type-aware debugging, clean abstractions |
| Relational databases | Feature stores, embedding tables, vector databases, indexing |
| Batch processing | Training loops (mini-batch SGD is map-reduce over data) |
| Production engineering | ML serving, model versioning, A/B testing, canary rollouts |
| System design | Throughput/latency/caching reasoning — add statistical uncertainty |

---

## Weak Spots to Address

1. **Linear algebra fluency** — matrix operations, tensor shapes, broadcasting
2. **Calculus / chain rule** — backpropagation depends on this
3. **Probability & statistics** — distributions, Bayes, MLE, information theory
4. **Loss function intuition** — understanding why specific losses work
5. **Experiment design** — ML development is fundamentally stochastic, not deterministic

---

## Blind Spots to Watch For

1. **"It works on my laptop" syndrome** — good metrics ≠ good production model (distribution shift, data leakage)
2. **Overengineering infra before validating the model** — the model IS the product
3. **Treating models as deterministic services** — outputs are probabilistic, latency varies
4. **Undervaluing data work** — data quality > model complexity
5. **Confusing ML research with ML engineering** — papers optimize novelty; production optimizes reliability

---

## Learning Strategy

Given this profile, the roadmap emphasizes:
- **Build-first learning** — implement before theorize
- **Systems analogies** — map ML concepts to distributed systems/backend patterns
- **Production awareness early** — always ask "what breaks in production?"
- **Progressive depth** — math foundations → algorithms → neural nets → transformers → systems
