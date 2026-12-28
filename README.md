# Andrey Khaykin · AI Research Engineer

I build an automated research platform for **tabular foundation models**. I design workflows where AI agents run experiments on GPU clusters and decide what to try next. I also benchmark agents that automate data preprocessing.

At Intel, I built simulators to study low-precision training. As Head of AI at Edgify, I led a computer vision team working on product recognition in retail. I’ve also trained vision-language models and fine-tuned LLMs with PPO and GRPO.

I work mainly in **Python**, with earlier projects in C++ and TypeScript.

## Research projects

**[Poker AI Lab](https://github.com/Xaik89/poker-ai-showcase)** · I used to play poker professionally. Now I lead UniversalNet, a multi-agent RL project exploring how one policy adapts to different tables. In [one experiment](https://github.com/Xaik89/poker-ai-showcase#selected-results), 20,000 extra training steps improved play at 30 big blinds but hurt it at 10. We kept the earlier checkpoint.

**[Stock Agent](https://github.com/Xaik89/stock-agent-validation)** · I built a backtesting framework to detect data leakage and overfitting. In a [synthetic experiment](https://github.com/Xaik89/stock-agent-validation/blob/main/docs/leakage.md), a late data revision pushed apparent accuracy from 52.9% to 88.2%. The audit flagged the timestamp even though the first value was unchanged.

## Engineering

- [Node9](https://github.com/node9-ai/node9-proxy/pull/92) — I contributed TypeScript code that detects changes to installed Claude skills.
- [ML pipelines on GCP](https://github.com/Xaik89/mlops-gcp) — Training and deployment with Airflow, MLflow and Kubernetes.
- [Triton on Minikube](https://github.com/Xaik89/triton-fullstack-minikube) — Serving and monitoring an object detection model with FastAPI and NVIDIA Triton.
