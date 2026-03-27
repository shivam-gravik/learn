# Phase 6: ML Systems & Production (Weeks 27–31)

> Detailed weekly plans will be created as you approach this phase.

## Overview

Connect model development to production reality. This is where your backend engineering background becomes your biggest advantage.

## Weekly Breakdown

| Week | Theme | Key Deliverable |
|------|-------|-----------------|
| 27 | Model serving — TorchServe, vLLM, Triton | Serving setup + benchmarks |
| 28 | Optimization — quantization, batching, caching | Latency optimization report |
| 29 | Monitoring — drift detection, performance tracking | Monitoring dashboard prototype |
| 30 | ML pipelines & feature stores | Pipeline architecture doc |
| 31 | End-to-end ML system design | Full system architecture design doc |

## Key Concepts to Master

- Model serving frameworks (TorchServe, Triton, vLLM, TGI)
- Request batching and dynamic batching for throughput
- Model quantization (INT8, INT4) and distillation
- KV-cache optimization for LLM serving
- Data drift and concept drift detection
- Feature stores (Feast, Tecton) and feature serving
- ML pipeline orchestration (Airflow, Kubeflow, Dagster)
- A/B testing methodology for model changes
- Cost analysis: GPU selection, spot instances, scaling strategies
- Vector databases and similarity search at scale

## Success Criteria

You can architect a production ML system end-to-end and reason about every component's tradeoffs — just as you would for a distributed backend system.
