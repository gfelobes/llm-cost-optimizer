# LLM Cost Optimizer

A framework for routing LLM requests based on cost, latency, and confidence, with full cost attribution.

## Features

- Model registry with cost and latency profiles
- Confidence-based routing to cheap or expensive models
- Semantic caching to avoid duplicate calls
- Per-tenant and per-workflow cost tracking
- Simple cost forecasting and optimization recommendations

## Tech Stack

- Python, FastAPI
- Vector DB (e.g., Chroma, Weaviate, or Qdrant)
- Any LLM API

## Getting Started
```bash
pip install -r requirements.txt
uvicorn src.services.api:app --reload
```

## Demo Scenario
- Call the routing API with different inputs.
- Show cheap model only for high-confidence cases.
- Show escalation to expensive model when needed.
- Display cost breakdown per tenant and workflow.

## Optimization Notes
See docs/optimization-strategies.md for ideas like batching and quantization.


### 📁 Structure
llm-cost-optimizer/
├─ src/
│  ├─ routing/
│  │  ├─ registry.py
│  │  └─ router.py
│  ├─ cost/
│  │  ├─ tracker.py
│  │  └─ predictor.py
│  ├─ cache/
│  │  └─ semantic_cache.py
│  ├─ services/
│  │  └─ api.py
│  └─ config/
│     └─ settings.py
├─ tests/
│  ├─ test_routing.py
│  └─ test_cost_tracker.py
├─ docs/
│  ├─ architecture.md
│  └─ optimization-strategies.md
├─ README.md
└─ requirements.txt
