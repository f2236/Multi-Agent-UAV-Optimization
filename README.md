# Multi-Agent UAV Optimization

![Python](https://img.shields.io/badge/Python-Optimization-3776AB) ![Ollama](https://img.shields.io/badge/Ollama-LLM-111111)

Research prototype for collaborative UAV trajectory optimization in simulation.

## Architecture
```mermaid
flowchart LR
 P[Planner] --> O[Optimizer] --> S[Simulator] --> E[Evaluator] --> P
 E --> D[Dashboard]
```

Includes agent orchestration, objective functions, simulation, reporting and automated test modules. See the [framework guide](uav_framework/README.md) for setup and usage. Install dependencies in a Python virtual environment using `requirements.txt`. This is not a validated flight-control system.
