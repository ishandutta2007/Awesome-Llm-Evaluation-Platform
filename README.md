![Banner](assets/banner.svg)

# Awesome-Llm-Evaluation-Platform

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a> <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

Discover the best LLM evaluation platforms, observability tools, and RAG metrics with this curated awesome list. Find top SaaS and Open-Source solutions for large language models.


# Top LLM Evaluation Platform Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on LLM/Agent Evaluation, RAG Metrics, Tracing, Observability, Prompt Testing & CI/CD Quality Gates*  
**Last updated: August 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **LLM Evaluation**. These tools help teams measure, test, and improve the quality of large language model applications, RAG pipelines, and AI agents through metrics (faithfulness, hallucination, relevance, toxicity, etc.), tracing, datasets, experiments, and continuous evaluation.

**Examples** include LangSmith, Braintrust, Humanloop, Ragas, DeepEval, Arize Phoenix, TruLens, Patronus AI, Confident AI, Galileo, Promptfoo, and related category leaders.

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting evaluation frameworks, observability platforms, RAG-specific scorers, pytest-style testing, and red-teaming tools — ideal for AI engineers, researchers, and teams building transparent, cost-effective LLM quality systems.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing & Free Tier Limits | Company Size |
| :--- | :--- | :--- | :--- |
| **[LangSmith](https://smith.langchain.com/)** | LangChain’s platform for tracing, datasets, evaluation, and experiment tracking. Deeply integrated with LangChain/LangGraph for agent and chain evaluation. | Free tier: 5,000 traces/mo, 1 seat, 14-day retention. | $200M+ Valuation |
| **[Arize AX](https://arize.com/)** | Enterprise AI observability and evaluation platform with production monitoring, online/offline evals, and strong support for agents and frontier models (complements open-source Phoenix). | Free tier: 25,000 traces/mo, 1 GB storage, 15-day retention. Pro plan starts at $50/mo. | $100M+ Valuation |
| **[Galileo](https://www.galileo.ai/)** | AI observability and evaluation platform focused on research-backed metrics, real-time guardrails, hallucination indexing, and production insights for GenAI applications. | Free tier: 5,000 traces/mo. Pro plan starts at $100/mo. | $50M+ Valuation |
| **[Patronus AI](https://www.patronus.ai/)** | Evaluation platform specializing in hallucination detection, safety, and domain-specific benchmarks (e.g., FinanceBench) with research-backed scorers. | Free tier for experimentation (undisclosed limits). Pay-as-you-go or Enterprise plans. | $50M+ Valuation |
| **[Braintrust](https://www.braintrust.dev/)** | Developer-centric evaluation and observability platform with strong CI/CD gating, datasets, scorers, experiments, and collaborative workflows. | Free tier: 1 GB data/mo, 10k scores, 1M spans, 14-day retention. Metered overage applies. | $30M+ Valuation |
| **[Promptfoo](https://www.promptfoo.dev/)** | Popular evaluation and red-teaming tool with strong CLI, CI integration, and prompt comparison capabilities (core is open-source). | Free Open Source (capped at 10,000 red-teaming probes/mo). Cloud Team plan ~$50/mo. | Early Stage (Cloud) |
| **[Confident AI](https://www.confident-ai.com/)** | Commercial platform built on DeepEval offering collaborative evaluation suites, dataset management, guardrails, production monitoring, and cross-functional workflows. | Free tier: 5 test runs/week, 2 seats, 1 GB data. Paid plans start at $200/mo. | Early Stage |
| **[Humanloop](https://humanloop.com/)** | Prompt management and evaluation platform focused on human-in-the-loop annotation, production monitoring, and iterative improvement of LLM applications. | *Acquired/Inactive.* (Historically offered free trial with 50 eval runs, 10k logs/mo, 2 seats). | Acquired |

## 🌐 Open-Source GitHub Projects

- **[MLflow](https://github.com/mlflow/mlflow)** [![Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Widely adopted open-source MLOps platform with strong LLM and agent evaluation capabilities.

- **[Promptfoo](https://github.com/promptfoo/promptfoo)** [![Stars](https://img.shields.io/github/stars/promptfoo/promptfoo?style=social&color=white)](https://github.com/promptfoo/promptfoo/stargazers)  
  Open-source (MIT) CLI and library for prompt evaluation, regression testing, red-teaming, and model comparison.

- **[Langfuse](https://github.com/langfuse/langfuse)** [![Stars](https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white)](https://github.com/langfuse/langfuse/stargazers)  
  Open-source (MIT core) LLM engineering platform for tracing, prompt management, datasets, evaluations, and observability.

- **[Ragas](https://github.com/explodinggradients/ragas)** [![Stars](https://img.shields.io/github/stars/explodinggradients/ragas?style=social&color=white)](https://github.com/explodinggradients/ragas/stargazers)  
  Open-source (Apache 2.0) evaluation library specialized in RAG pipelines.

- **[Arize Phoenix](https://github.com/Arize-ai/phoenix)** [![Stars](https://img.shields.io/github/stars/Arize-ai/phoenix?style=social&color=white)](https://github.com/Arize-ai/phoenix/stargazers)  
  Open-source (Elastic License 2.0) observability and evaluation toolkit with OpenTelemetry/OpenInference tracing.

- **[DeepEval](https://github.com/confident-ai/deepeval)** [![Stars](https://img.shields.io/github/stars/confident-ai/deepeval?style=social&color=white)](https://github.com/confident-ai/deepeval/stargazers)  
  Leading open-source (Apache 2.0) LLM evaluation framework with pytest-style testing, 50+ research-backed metrics.

- **[Deepchecks](https://github.com/deepchecks/deepchecks)** [![Stars](https://img.shields.io/github/stars/deepchecks/deepchecks?style=social&color=white)](https://github.com/deepchecks/deepchecks/stargazers)  
  Comprehensive open-source package for testing and validating machine learning models and data.

- **[Giskard](https://github.com/Giskard-AI/giskard)** [![Stars](https://img.shields.io/github/stars/Giskard-AI/giskard?style=social&color=white)](https://github.com/Giskard-AI/giskard/stargazers)  
  Open-source testing and evaluation platform for LLMs and tabular models, focusing on quality and security vulnerabilities.

- **[TruLens](https://github.com/truera/trulens)** [![Stars](https://img.shields.io/github/stars/truera/trulens?style=social&color=white)](https://github.com/truera/trulens/stargazers)  
  Open-source feedback-function framework for evaluating and tracing LLM apps, chains, and agents.

- **[AgentOps](https://github.com/AgentOps-AI/agentops)** [![Stars](https://img.shields.io/github/stars/AgentOps-AI/agentops?style=social&color=white)](https://github.com/AgentOps-AI/agentops/stargazers)  
  Agent observability and evals. Provides tracing and testing capabilities specifically for LLM agents.

- **[Opik (Comet)](https://github.com/comet-ml/opik)** [![Stars](https://img.shields.io/github/stars/comet-ml/opik?style=social&color=white)](https://github.com/comet-ml/opik/stargazers)  
  Open-source LLM evaluation and observability platform for tracing, automated evaluations, RAG systems.

- **[Agent Eval Harness Lite](https://github.com/jrzh0714/agent-eval-harness-lite)** [![Stars](https://img.shields.io/github/stars/jrzh0714/agent-eval-harness-lite?style=social&color=white)](https://github.com/jrzh0714/agent-eval-harness-lite/stargazers)  
  Free deterministic-first LLM agent evaluation kit (MIT code / CC BY 4.0 dataset) with 10 labelled cases, a Python standard-library-only runner, and a threshold CI gate at $0/run locally; optional buyer-key LLM judging is advisory only.

### Additional Strong Open-Source Options

- **OpenAI Evals** and community forks for standardized benchmark-style evaluation.
- **Hugging Face lighteval** and **OpenCompass** for large-scale model benchmarking.
- **Giskard**, **Deepchecks**, and related open-source testing libraries for LLM robustness and bias.
- **LangChain OpenEvals** and other framework-native evaluator collections.
- Custom LLM-as-judge pipelines, synthetic data generators, and red-teaming harnesses built on the above tools.
- Integration of evaluation metrics into OpenTelemetry-based observability stacks.

**Frameworks for building custom systems**: Combine **DeepEval** or **Ragas** for metrics, **Arize Phoenix** / **Langfuse** / **Opik** for tracing and observability, **Promptfoo** for CI regression and security testing, and **TruLens** for feedback functions. Pair with local LLMs (Ollama) for cost-effective LLM-as-judge scoring and self-hosted datasets.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Star History

<div align="center">
<a href="https://www.star-history.com/?repos=ishandutta2007%2FAwesome-Llm-Evaluation-Platform&type=date&legend=bottom-right">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=ishandutta2007/Awesome-Llm-Evaluation-Platform&type=date&theme=dark&legend=bottom-right" />
<source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=ishandutta2007/Awesome-Llm-Evaluation-Platform&type=date&legend=bottom-right" />
<img alt="Star History Chart" src="https://api.star-history.com/chart?repos=ishandutta2007/Awesome-Llm-Evaluation-Platform&type=date&legend=bottom-right" />
</picture>
</a>
</div>

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- LLM evaluation tools should be used with appropriate human oversight, especially for high-stakes applications. Metrics are approximate and can themselves contain biases or hallucinations.
- Self-hosted open-source solutions require proper security, data privacy controls, and ongoing maintenance. Validate metrics against domain-specific ground truth before production reliance.

---

**Made for AI engineers, MLOps teams, prompt engineers, researchers, and product teams building reliable LLM applications.**  
Let's make LLM evaluation more open, rigorous, and actionable.
