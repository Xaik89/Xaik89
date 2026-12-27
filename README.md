# Andrey Khaykin · AI Research Engineer

I work on deep learning and the infrastructure behind it. At Intel, I built simulators to study how reduced precision affects neural network training. Later, as Head of AI at Edgify, I led a team working on computer vision for retail, including product recognition and tracking.

I’ve trained vision-language models and fine-tuned language models with PPO and GRPO. Today I’m building an automated research platform for tabular foundation models. I design workflows where AI agents plan experiments, run them on GPU clusters and use the results to decide what to try next. I also build agent workflows for data preprocessing and evaluate them against fixed benchmarks.

I write most of my code in **Python**. I’ve also worked in C++ and TypeScript.

## Poker AI Lab

I used to play poker professionally. I came back to the game as a hobby, this time to study how agents learn to play. I’m leading a research project and working with co-authors on a paper about training a single agent to play heads-up, six-max cash games and tournaments.

We built a reinforcement learning environment and an evaluation setup that lets two versions of an agent play the same deals. We also change the opponents to see which improvements carry over.

[Run the RL environment](https://github.com/Xaik89/poker-ai-showcase#run-an-episode) · [Evaluation protocol](https://github.com/Xaik89/poker-ai-showcase/blob/main/docs/protocol.md) · [Tests](https://github.com/Xaik89/poker-ai-showcase/tree/main/tests) · [Research results](https://github.com/Xaik89/poker-ai-showcase#selected-results)

## Selected engineering work

**[Stock Agent Validation](https://github.com/Xaik89/stock-agent-validation)** is the backtesting and validation framework I extracted from my stock research platform. It simulates execution costs, reconstructs trades and checks for data leakage and overfitting. [The example run](https://github.com/Xaik89/stock-agent-validation/blob/main/validation_lab/demo.py) compares eight synthetic portfolios across five held-out periods.

**[Node9](https://github.com/node9-ai/node9-proxy)** controls which actions AI coding agents can take. [My TypeScript contribution](https://github.com/node9-ai/node9-proxy/pull/92) checks whether an installed skill has changed since Node9 first recorded it. Teams can choose to warn the user or block the action.

**[ML pipelines on GCP](https://github.com/Xaik89/mlops-gcp)** covers training orchestration with Airflow, experiment tracking with MLflow and deployment on Google Kubernetes Engine.

**[Triton on Minikube](https://github.com/Xaik89/triton-fullstack-minikube)** shows how to serve an object detection model through FastAPI and NVIDIA Triton, then inspect request metrics in Prometheus and Grafana.
