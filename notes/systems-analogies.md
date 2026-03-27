# ML ↔ Backend Systems Analogies

> A running collection of analogies connecting ML concepts to distributed systems, databases, and backend engineering patterns. Add to this as you progress through the learning path.

---

## Foundations

| ML Concept | Backend Analogy | Why It Works |
|------------|----------------|-------------|
| Gradient descent | Convergence protocol (like Raft/Paxos) | Iteratively approaches optimal state through discrete steps |
| Mini-batch SGD | Batch processing with window sliding | Process data in chunks rather than all at once |
| Learning rate | Step size in exponential backoff | Too aggressive → oscillation; too conservative → slow convergence |
| Training loop | PID control loop | Constant feedback: measure error → compute correction → apply update |
| Loss function | SLO/SLI metric | Quantifies "how wrong" the system is; different metrics for different goals |

## Data & Evaluation

| ML Concept | Backend Analogy | Why It Works |
|------------|----------------|-------------|
| Train/val/test split | Dev/staging/prod environments | Each serves testing at a different fidelity level |
| Cross-validation | Chaos engineering | Test under multiple conditions to build confidence |
| Data leakage | Cache poisoning | Future data contaminates training → falsely good metrics |
| Feature store | Application cache (Redis) | Pre-computed, versioned values served at low latency |
| Precision/recall tradeoff | Latency/throughput tradeoff | Optimizing one often comes at the cost of the other |

## Models & Architecture

| ML Concept | Backend Analogy | Why It Works |
|------------|----------------|-------------|
| Ensemble models | Redundant replicas | Multiple models voting → more robust than any single one |
| Dropout | Random failure injection | Randomly disabling nodes forces the network to be resilient |
| `nn.Module` | Composable microservice | Self-contained units that can be composed into larger systems |
| `DataLoader` | Kafka consumer | Batched, parallel data delivery with configurable throughput |
| Model checkpoint | Database snapshot/WAL | Save state so you can resume or rollback |
| Bayesian updating | Eventual consistency | Beliefs converge to truth as more evidence arrives |

## Production (fill in during later phases)

| ML Concept | Backend Analogy | Why It Works |
|------------|----------------|-------------|
| Model versioning | API versioning | <!-- fill in --> |
| A/B testing models | Canary deployments | <!-- fill in --> |
| Model drift | Schema evolution / data migration | <!-- fill in --> |
| Quantization | Compression / lossy encoding | <!-- fill in --> |
