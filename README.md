# Awesome-LLM-Benchmarking-Agent-Evaluation

# Awesome-LLM-Benchmarking-Agent-Evaluation

Top LLM Benchmarking Agent Evaluation (Opensource) 🌟 Star if you like it! 🌟

A curated list of top LLM benchmarking suites, AI agent evaluation frameworks, RAG scoring engines, LLM observability & tracing platforms, and automated red-teaming tools—featuring commercial SaaS/Hosted platforms alongside their open-source equivalents.

---

## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source Equivalents & Tools](#open-source-equivalents--tools)
  - [AI Agent & Multi-Step Trajectory Evaluation Frameworks](#ai-agent--multi-step-trajectory-evaluation-frameworks)
  - [LLM & RAG Evaluation Metrics Libraries](#llm--rag-evaluation-metrics-libraries)
  - [Foundation Model & Code Benchmarking Harnesses](#foundation-model--code-benchmarking-harnesses)
  - [Self-Hosted LLM Observability, Tracing & Eval Platforms](#self-hosted-llm-observability-tracing--eval-platforms)
  - [LLM Red-Teaming, Safety & Adversarial Testing Suites](#llm-red-teaming-safety--adversarial-testing-suites)
- [Contributing](#contributing)

---

## SaaS/Hosted Platforms

Commercial, cloud-hosted LLM evaluation studios, managed agent observability platforms, and enterprise AI governance/guardrail suites.

* **[LangSmith](https://langchain.com)** - Commercial unified DevOps platform by LangChain for debugging, testing, evaluating, and monitoring LLM and agentic applications.
* **[Braintrust](https://braintrust.dev)** - Enterprise end-to-end AI evaluation, prompt playground, and real-time production logging platform for iterating on LLM apps.
* **[Confident AI (DeepEval Cloud)](https://confident-ai.com)** - Cloud-hosted evaluation and observability platform built around DeepEval for collaborative dataset management and regression testing.
* **[Arize AX (Arize AI)](https://arize.com)** - Enterprise ML and LLM observability platform offering automated evaluations, trace diagnostics, and production drift monitoring.
* **[Galileo](https://galileo.ai)** - Commercial GenAI evaluation and observability suite featuring proprietary Luna evaluation foundation models for hallucination and agent metrics.
* **[Humanloop](https://humanloop.com)** - Enterprise LLM evaluation and prompt management platform combining human-in-the-loop review with automated CI/CD evals.
* **[TruEra (Snowflake)](https://truera.com)** - Commercial AI quality and LLM observability platform powering enterprise model diagnostics and evaluation workflows.
* **[Patronus AI](https://patronus.ai)** - Automated AI evaluation and security platform offering specialized evaluator models, adversarial testing, and benchmark generation.
* **[Fiddler AI](https://fiddler.ai)** - Enterprise AI observability and trust platform providing real-time LLM guardrails, hallucination detection, and safety metrics.
* **[W&B Weave (Weights & Biases)](https://wandb.ai)** - Hosted toolkit for tracking, evaluating, and debugging generative AI applications and multi-step agent trajectories.

---

## Open-Source Equivalents & Tools

Free and open-source software (FOSS) LLM benchmarking harnesses, agent trajectory evaluators, RAG metrics libraries, self-hosted observability servers, and red-teaming frameworks.

### AI Agent & Multi-Step Trajectory Evaluation Frameworks

* **[AAA-Bench (ukanwat)](https://github.com)** - Open-source benchmarking and evaluation framework tailored for assessing autonomous AI agents and agentic capabilities.
* **[Inspect AI (UK AISI)](https://github.com)** - Extensible open-source framework developed by the UK AI Security Institute for evaluating large language models and multi-step tool-using agents.
* **[AgentBench](https://github.com)** - Comprehensive open-source benchmark evaluating LLMs as autonomous agents across 8 distinct interactive environments (OS, DB, Web, Code, Games).
* **[TAU-bench (Sierra)](https://github.com)** - Open-source benchmark emulating dynamic conversations between simulated users and tool-augmented agents in real-world domains.
* **[SWE-bench](https://github.com)** - The industry-standard open-source benchmark evaluating AI coding agents on resolving real-world GitHub software engineering issues.
* **[BrowserGym & WorkArena (ServiceNow)](https://github.com)** - Open-source unified gym environment and benchmark suite for evaluating web navigation and enterprise UI agents.
* **[GAIA Benchmark](https://huggingface.co)** - Open-source benchmark testing real-world AI assistants on multi-step reasoning, web browsing, and tool-use questions.

### LLM & RAG Evaluation Metrics Libraries

* **[DeepEval](https://github.com)** - Open-source LLM evaluation framework ("Pytest for LLMs") providing 14+ research-backed metrics for RAG, agents, chatbots, and fine-tuning.
* **[Ragas](https://github.com)** - Leading open-source evaluation framework for Retrieval-Augmented Generation (RAG) pipelines measuring faithfulness, context recall, and answer relevancy.
* **[TruLens](https://github.com)** - Open-source library for systematically evaluating and tracking LLM and RAG applications using programmatic feedback functions (RAG Triad).
* **[Promptfoo](https://github.com)** - Fast, developer-friendly open-source CLI and library for testing prompts, comparing models side-by-side, and running CI/CD LLM evals.
* **[Giskard](https://github.com)** - Open-source testing framework for AI models automatically detecting hallucinations, bias, robustness issues, and RAG failures.
* **[UpTrain](https://github.com)** - Open-source unified framework to evaluate and improve LLM applications with 20+ pre-configured checks for groundedness and tone.

### Foundation Model & Code Benchmarking Harnesses

* **[lm-evaluation-harness (EleutherAI)](https://github.com)** - The foundational open-source framework for few-shot evaluation of autoregressive language models across 60+ academic benchmarks.
* **[LightEval (Hugging Face)](https://github.com)** - Lightweight, all-in-one open-source evaluation suite from Hugging Face supporting vLLM, Accelerate, and custom benchmark tasks.
* **[EvalScope (ModelScope)](https://github.com)** - Comprehensive open-source model evaluation framework supporting LLM, multimodal, and RAG benchmarks alongside inference stress testing.
* **[OpenCompass](https://github.com)** - Scalable open-source LLM evaluation platform covering 100+ datasets across reasoning, coding, math, and general knowledge.
* **[EvalPlus](https://github.com)** - Rigorous open-source code generation evaluation framework extending HumanEval and MBPP with 80x more edge-case tests.
* **[LiveCodeBench](https://github.com)** - Contamination-free open-source coding benchmark continuously collecting new competitive programming problems.

### Self-Hosted LLM Observability, Tracing & Eval Platforms

* **[Arize Phoenix](https://github.com)** - Open-source, OpenTelemetry-native AI observability and evaluation platform for tracing LLM/agent runs, running evals, and curating datasets.
* **[Langfuse](https://github.com)** - Leading open-source LLM engineering platform providing tracing, prompt management, evaluation scores, and dataset experimentation.
* **[Opik (Comet)](https://github.com)** - Open-source end-to-end LLM evaluation and tracing platform engineered for high-volume trace logging and automated LLM-as-a-Judge tests.
* **[Agenta](https://github.com)** - Open-source LLMOps platform combining prompt playground, human annotation, and automated evaluation workflows.
* **[Lunary](https://github.com)** - Open-source production toolkit for LLM observability, prompt versioning, evaluation datasets, and PII masking.

### LLM Red-Teaming, Safety & Adversarial Testing Suites

* **[Garak (NVIDIA)](https://github.com)** - Comprehensive open-source LLM vulnerability scanner probing models for prompt injection, jailbreaks, data leakage, and hallucinations.
* **[PyRIT (Microsoft)](https://github.com)** - Python Risk Identification Tool for generative AI, Microsoft's open-source automation framework for red-teaming LLMs and multimodal agents.
* **[Promptfoo Red Team](https://github.com)** - Open-source adversarial testing suite generating dynamic jailbreaks, OWASP LLM Top 10 probes, and compliance reports.
* **[DeepTeam](https://github.com)** - Open-source LLM red-teaming framework simulating adversarial attacks across 40+ vulnerabilities including bias, toxicity, and PII leaks.

---

## Contributing

Contributions are welcome! Feel free to open a Pull Request to add more open-source LLM benchmarking suites, agent evaluation harnesses, RAG scoring libraries, or observability tools.

1. Fork the repository.
2. Add your project under the appropriate category with a concise description.
3. Submit a Pull Request.
