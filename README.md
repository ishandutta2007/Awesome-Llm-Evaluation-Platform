# Awesome-Llm-Evaluation-Platform

# Top LLM Evaluation Platform Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on LLM/Agent Evaluation, RAG Metrics, Tracing, Observability, Prompt Testing & CI/CD Quality Gates*  
**Last updated: August 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **LLM Evaluation**. These tools help teams measure, test, and improve the quality of large language model applications, RAG pipelines, and AI agents through metrics (faithfulness, hallucination, relevance, toxicity, etc.), tracing, datasets, experiments, and continuous evaluation.

**Examples** include LangSmith, Braintrust, Humanloop, Ragas, DeepEval, Arize Phoenix, TruLens, Patronus AI, Confident AI, Galileo, Promptfoo, and related category leaders.

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting evaluation frameworks, observability platforms, RAG-specific scorers, pytest-style testing, and red-teaming tools — ideal for AI engineers, researchers, and teams building transparent, cost-effective LLM quality systems.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[LangSmith](https://smith.langchain.com/)**  
  LangChain’s platform for tracing, datasets, evaluation, and experiment tracking. Deeply integrated with LangChain/LangGraph for agent and chain evaluation.

- **[Braintrust](https://www.braintrust.dev/)**  
  Developer-centric evaluation and observability platform with strong CI/CD gating, datasets, scorers, experiments, and collaborative workflows.

- **[Humanloop](https://humanloop.com/)**  
  Prompt management and evaluation platform focused on human-in-the-loop annotation, production monitoring, and iterative improvement of LLM applications.

- **[Confident AI](https://www.confident-ai.com/)**  
  Commercial platform built on DeepEval offering collaborative evaluation suites, dataset management, guardrails, production monitoring, and cross-functional workflows.

- **[Arize AX](https://arize.com/)**  
  Enterprise AI observability and evaluation platform with production monitoring, online/offline evals, and strong support for agents and frontier models (complements open-source Phoenix).

- **[Patronus AI](https://www.patronus.ai/)**  
  Evaluation platform specializing in hallucination detection, safety, and domain-specific benchmarks (e.g., FinanceBench) with research-backed scorers.

- **[Galileo](https://www.galileo.ai/)**  
  AI observability and evaluation platform focused on research-backed metrics, real-time guardrails, hallucination indexing, and production insights for GenAI applications.

- **[Promptfoo](https://www.promptfoo.dev/)** (commercial features available)  
  Popular evaluation and red-teaming tool with strong CLI, CI integration, and prompt comparison capabilities (core is open-source).

## Open-Source GitHub Projects

- **[DeepEval](https://github.com/confident-ai/deepeval)**  
  Leading open-source (Apache 2.0) LLM evaluation framework with pytest-style testing, 50+ research-backed metrics for RAG, agents, multi-turn conversations, safety, and hallucination. Powers Confident AI.

- **[Ragas](https://github.com/explodinggradients/ragas)**  
  Open-source (Apache 2.0) evaluation library specialized in RAG pipelines. Provides reference-free metrics such as faithfulness, answer relevancy, context precision, and context recall.

- **[Arize Phoenix](https://github.com/Arize-ai/phoenix)**  
  Open-source (Elastic License 2.0) observability and evaluation toolkit with OpenTelemetry/OpenInference tracing, embedding visualization, datasets, and evaluators for LLMs, RAG, and agents.

- **[TruLens](https://github.com/truera/trulens)**  
  Open-source feedback-function framework for evaluating and tracing LLM apps, chains, and agents. Supports groundedness, relevance, and custom LLM-as-judge feedback.

- **[Promptfoo](https://github.com/promptfoo/promptfoo)**  
  Open-source (MIT) CLI and library for prompt evaluation, regression testing, red-teaming, and model comparison. Excellent CI/CD integration and declarative YAML configs.

- **[Langfuse](https://github.com/langfuse/langfuse)**  
  Open-source (MIT core) LLM engineering platform for tracing, prompt management, datasets, evaluations, and observability. Fully self-hostable with strong community adoption.

- **[Opik (Comet)](https://github.com/comet-ml/opik)**  
  Open-source LLM evaluation and observability platform for tracing, automated evaluations, RAG systems, and agentic workflows with production dashboards.

- **[MLflow](https://github.com/mlflow/mlflow)**  
  Widely adopted open-source MLOps platform with strong LLM and agent evaluation capabilities, including scorers, human feedback, and experiment tracking.

### Additional Strong Open-Source Options

- **OpenAI Evals** and community forks for standardized benchmark-style evaluation.
- **Hugging Face lighteval** and **OpenCompass** for large-scale model benchmarking.
- **Giskard**, **Deepchecks**, and related open-source testing libraries for LLM robustness and bias.
- **LangChain OpenEvals** and other framework-native evaluator collections.
- Custom LLM-as-judge pipelines, synthetic data generators, and red-teaming harnesses built on the above tools.
- Integration of evaluation metrics into OpenTelemetry-based observability stacks.

**Frameworks for building custom systems**: Combine **DeepEval** or **Ragas** for metrics, **Arize Phoenix** / **Langfuse** / **Opik** for tracing and observability, **Promptfoo** for CI regression and security testing, and **TruLens** for feedback functions. Pair with local LLMs (Ollama) for cost-effective LLM-as-judge scoring and self-hosted datasets.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- LLM evaluation tools should be used with appropriate human oversight, especially for high-stakes applications. Metrics are approximate and can themselves contain biases or hallucinations.
- Self-hosted open-source solutions require proper security, data privacy controls, and ongoing maintenance. Validate metrics against domain-specific ground truth before production reliance.

---

**Made for AI engineers, MLOps teams, prompt engineers, researchers, and product teams building reliable LLM applications.**  
Let's make LLM evaluation more open, rigorous, and actionable.
