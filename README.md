# 🎯 Awesome-LLM-Benchmarking-Agent-Evaluation

<p align="center">
  <img src="assets/banner.svg" alt="Awesome LLM Benchmarking &amp; Agent Evaluation Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-LLM-Benchmarking-Agent-Evaluation/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-LLM-Benchmarking-Agent-Evaluation?style=social" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-LLM-Benchmarking-Agent-Evaluation/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-LLM-Benchmarking-Agent-Evaluation?style=social" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-LLM-Benchmarking-Agent-Evaluation/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-LLM-Benchmarking-Agent-Evaluation?color=red" alt="GitHub Issues" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-LLM-Benchmarking-Agent-Evaluation/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

> 🌟 **Top LLM Benchmarking, AI Agent Trajectory Evaluation, RAG Metrics &amp; LLMOps Observability Suites** 🌟
>
> A definitive, search-optimized collection indexing commercial SaaS platforms and cutting-edge open-source tools for evaluating autonomous agents, benchmarking foundation models, scoring RAG systems, running LLM guardrails, and automated red-teaming.

---

## 📑 Table of Contents

- [📊 Sector Overview &amp; Market Dynamics](#-sector-overview--market-dynamics)
- [🌐 SaaS / Hosted Platforms](#-saas--hosted-platforms)
- [🛠️ Open-Source Equivalents &amp; Tools](#️-open-source-equivalents--tools)
  - [🤖 AI Agent &amp; Multi-Step Trajectory Evaluation Frameworks](#-ai-agent--multi-step-trajectory-evaluation-frameworks)
  - [📐 LLM &amp; RAG Evaluation Metrics Libraries](#-llm--rag-evaluation-metrics-libraries)
  - [🏎️ Foundation Model &amp; Code Benchmarking Harnesses](#️-foundation-model--code-benchmarking-harnesses)
  - [🔍 Self-Hosted LLM Observability, Tracing &amp; Eval Platforms](#-self-hosted-llm-observability-tracing--eval-platforms)
  - [🛡️ LLM Red-Teaming, Safety &amp; Adversarial Testing Suites](#️-llm-red-teaming-safety--adversarial-testing-suites)
- [📈 Star History](#-star-history)
- [💖 Support &amp; Sponsorship](#-support--sponsorship)
- [🤝 Contributing](#-contributing)

---

## 📊 Sector Overview &amp; Market Dynamics

The LLM evaluation, observability, and AI governance market is estimated at **$1.8B to $2.5B in 2024–2026** and projected to surge past **$8B+ by 2030** (growing at a ~35–42% CAGR) as enterprises transition from experimental generative prototypes to mission-critical autonomous agents in production. The sector is currently **moderately fragmented**: specialized developer-first startups lead rapid niche innovation in prompt scoring and agent trajectory tracing, while established cloud data giants (e.g., Snowflake, Dynatrace, Cisco/Splunk) are actively consolidating the landscape through major acquisitions.

---

## 🌐 SaaS / Hosted Platforms

Commercial, cloud-hosted LLM evaluation studios, managed agent observability platforms, and enterprise AI governance/guardrail suites.

| Product | Description | Valuation / Revenue Scale | Starting Paid Tier Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[TruEra (Snowflake)](https://truera.com)** | Commercial AI quality and LLM observability platform powering enterprise model diagnostics (acquired by Snowflake). | **$90B - $118B** (Parent Snowflake Market Cap; TruEra raised ~$43M pre-acquisition) | $2.00 - $4.00 per Snowflake Credit (Consumption-based) | 30-day trial with $400 in free credits; TruLens open-source library is free |
| **[LangSmith](https://langchain.com)** | Commercial unified DevOps platform by LangChain for debugging, testing, evaluating, and monitoring LLM & agent apps. | **$3B** (Valuation, Series C led by CapitalG) | $39/seat/month (Plus plan, includes 10,000 base traces/month) | 1 seat, 5,000 base traces/month, 14-day retention |
| **[W&B Weave (Weights & Biases)](https://wandb.ai)** | Hosted toolkit for tracking, evaluating, and debugging generative AI applications and multi-step agent trajectories. | **$1.25B - $1.7B** (Valuation, backed by Coatue, Insight, CoreWeave) | $60/month (Pro plan, up to 10 seats, 1.5 GB Weave ingestion/month) | Up to 5 seats, 1 GB Weave data ingestion/month, 5 GB storage |
| **[Arize AX (Arize AI)](https://arize.com)** | Enterprise ML and LLM observability platform offering automated evaluations, trace diagnostics, and drift monitoring. | **$915M** (Acquired by Dynatrace; previously Series C) | $50/month (AX Pro plan, 50,000 spans/month, 10 GB storage) | 25,000 spans/month, 1 GB storage, 15-day retention, 10 issues/month |
| **[Braintrust](https://braintrust.dev)** | Enterprise end-to-end AI evaluation, prompt playground, and real-time production logging platform. | **$800M** (Valuation, Series B led by ICONIQ Capital) | $249/month (Pro plan; overage $2.50/1k scores, $4/GB) | 1 GB data/month, 10,000 scores/month, $10 monthly credits, 14-day retention |
| **[Patronus AI](https://patronus.ai)** | Automated AI evaluation and security platform offering specialized evaluator models and adversarial testing. | **$250M - $500M** (Estimated valuation, Series C funded) | $10 per 1,000 evaluator calls (Small model) / $20 per 1,000 calls (Large model) | 2 projects, 5 experiments/project, 14-day retention, $5-$10 trial credits |
| **[Galileo](https://galileo.ai)** | Commercial GenAI evaluation and observability suite featuring proprietary Luna evaluation foundation models. | **$100M - $250M** (Valuation, Series B led by Battery Ventures) | $100/month (Pro plan billed annually, covers 50,000 traces/month) | 5,000 traces/month, unlimited users & custom evals, community support |
| **[Fiddler AI](https://fiddler.ai)** | Enterprise AI observability and trust platform providing real-time LLM guardrails and safety metrics. | **~$100M - $150M** (Valuation, $30M Series C, raised $72M total) | $0.002 per trace (Developer plan, usage-based) | Free real-time guardrails (Centor Models) for PII, injections & safety |
| **[Humanloop](https://humanloop.com)** | Enterprise LLM evaluation and prompt management platform combining human-in-the-loop review with automated evals. | **Acqui-hired by Anthropic ($61.5B - $965B)** (Raised $7.9M Seed; commercial product sunset post-acquisition) | Acqui-hired by Anthropic (Historic self-serve plan started at $250/month) | Historically 2 team members, 50 evaluation runs, 10,000 logs/month |
| **[Confident AI (DeepEval Cloud)](https://confident-ai.com)** | Cloud-hosted evaluation and observability platform built around DeepEval for collaborative dataset management. | **~$15M - $25M** (Seed stage, Y Combinator backed) | $200/month (Starter plan, unlimited seats, $1/GB-month overage) | 2 user seats, 1 project, 1 GB-month trace spans, 5 test runs/week |

---

## 🛠️ Open-Source Equivalents &amp; Tools

Free and open-source software (FOSS) LLM benchmarking harnesses, agent trajectory evaluators, RAG metrics libraries, self-hosted observability servers, and red-teaming frameworks. Sorted within each category by GitHub_Stars_Count (descending).

### 🤖 AI Agent &amp; Multi-Step Trajectory Evaluation Frameworks

* **[SWE-bench](https://github.com/princeton-nlp/SWE-bench)** [![Stars](https://img.shields.io/github/stars/princeton-nlp/SWE-bench?style=social&color=white)](https://github.com/princeton-nlp/SWE-bench/stargazers) - The industry-standard open-source benchmark evaluating AI coding agents on resolving real-world GitHub software engineering issues.
* **[AgentVerse](https://github.com/OpenBMB/AgentVerse)** [![Stars](https://img.shields.io/github/stars/OpenBMB/AgentVerse?style=social&color=white)](https://github.com/OpenBMB/AgentVerse/stargazers) - Versatile framework for orchestrating and evaluating multi-agent collaborative task solving and dynamic simulations.
* **[AgentBench](https://github.com/THUDM/AgentBench)** [![Stars](https://img.shields.io/github/stars/THUDM/AgentBench?style=social&color=white)](https://github.com/THUDM/AgentBench/stargazers) - Comprehensive open-source benchmark evaluating LLMs as autonomous agents across 8 distinct interactive environments (OS, DB, Web, Code, Games).
* **[Inspect AI (UK AISI)](https://github.com/UKGovernmentBEIS/inspect_ai)** [![Stars](https://img.shields.io/github/stars/UKGovernmentBEIS/inspect_ai?style=social&color=white)](https://github.com/UKGovernmentBEIS/inspect_ai/stargazers) - Extensible open-source framework developed by the UK AI Security Institute for evaluating large language models and multi-step tool-using agents.
* **[MineDojo](https://github.com/MineDojo/MineDojo)** [![Stars](https://img.shields.io/github/stars/MineDojo/MineDojo?style=social&color=white)](https://github.com/MineDojo/MineDojo/stargazers) - Open-source benchmark suite and embodied AI environment for evaluating autonomous multi-modal agents in open-ended worlds.
* **[TAU-bench (Sierra)](https://github.com/sierra-research/tau-bench)** [![Stars](https://img.shields.io/github/stars/sierra-research/tau-bench?style=social&color=white)](https://github.com/sierra-research/tau-bench/stargazers) - Open-source benchmark emulating dynamic conversations between simulated users and tool-augmented agents in real-world domains.
* **[BrowserGym &amp; WorkArena (ServiceNow)](https://github.com/ServiceNow/BrowserGym)** [![Stars](https://img.shields.io/github/stars/ServiceNow/BrowserGym?style=social&color=white)](https://github.com/ServiceNow/BrowserGym/stargazers) - Open-source unified gym environment and benchmark suite for evaluating web navigation and enterprise UI agents.
* **[Natural Instructions](https://github.com/allenai/natural-instructions)** [![Stars](https://img.shields.io/github/stars/allenai/natural-instructions?style=social&color=white)](https://github.com/allenai/natural-instructions/stargazers) - Benchmark of 1,600+ diverse language tasks with human-written instructions for assessing generalization.
* **[WorkArena](https://github.com/ServiceNow/WorkArena)** [![Stars](https://img.shields.io/github/stars/ServiceNow/WorkArena?style=social&color=white)](https://github.com/ServiceNow/WorkArena/stargazers) - Benchmark evaluating web agents in complex ServiceNow enterprise software workflows.
* **[WildBench](https://github.com/allenai/WildBench)** [![Stars](https://img.shields.io/github/stars/allenai/WildBench?style=social&color=white)](https://github.com/allenai/WildBench/stargazers) - In-the-wild benchmark evaluating LLM capabilities on challenging real-world multi-turn conversational tasks.
* **[GAIA Benchmark](https://huggingface.co/gaia-benchmark)** [![Dataset](https://img.shields.io/badge/HuggingFace-Dataset-white?style=social)](https://huggingface.co/gaia-benchmark) - Open-source benchmark testing real-world AI assistants on multi-step reasoning, web browsing, and tool-use questions.
* **[AAA-Bench (ShahriarShakir)](https://github.com/ShahriarShakir/AAA-Bench)** [![Stars](https://img.shields.io/github/stars/ShahriarShakir/AAA-Bench?style=social&color=white)](https://github.com/ShahriarShakir/AAA-Bench/stargazers) - Open-source benchmarking and evaluation framework tailored for assessing autonomous AI agents and agentic capabilities.

### 📐 LLM &amp; RAG Evaluation Metrics Libraries

* **[Promptfoo](https://github.com/promptfoo/promptfoo)** [![Stars](https://img.shields.io/github/stars/promptfoo/promptfoo?style=social&color=white)](https://github.com/promptfoo/promptfoo/stargazers) - Fast, developer-friendly open-source CLI and library for testing prompts, comparing models side-by-side, and running CI/CD LLM evals.
* **[DeepEval](https://github.com/confident-ai/deepeval)** [![Stars](https://img.shields.io/github/stars/confident-ai/deepeval?style=social&color=white)](https://github.com/confident-ai/deepeval/stargazers) - Open-source LLM evaluation framework ("Pytest for LLMs") providing 14+ research-backed metrics for RAG, agents, chatbots, and fine-tuning.
* **[Ragas](https://github.com/explodinggradients/ragas)** [![Stars](https://img.shields.io/github/stars/explodinggradients/ragas?style=social&color=white)](https://github.com/explodinggradients/ragas/stargazers) - Leading open-source evaluation framework for Retrieval-Augmented Generation (RAG) pipelines measuring faithfulness, context recall, and answer relevancy.
* **[Giskard](https://github.com/Giskard-AI/giskard)** [![Stars](https://img.shields.io/github/stars/Giskard-AI/giskard?style=social&color=white)](https://github.com/Giskard-AI/giskard/stargazers) - Open-source testing framework for AI models automatically detecting hallucinations, bias, robustness issues, and RAG failures.
* **[TruLens](https://github.com/truera/trulens)** [![Stars](https://img.shields.io/github/stars/truera/trulens?style=social&color=white)](https://github.com/truera/trulens/stargazers) - Open-source library for systematically evaluating and tracking LLM and RAG applications using programmatic feedback functions (RAG Triad).
* **[UpTrain](https://github.com/uptrain-ai/uptrain)** [![Stars](https://img.shields.io/github/stars/uptrain-ai/uptrain?style=social&color=white)](https://github.com/uptrain-ai/uptrain/stargazers) - Open-source unified framework to evaluate and improve LLM applications with 20+ pre-configured checks for groundedness and tone.
* **[Cleanlab TLM](https://github.com/cleanlab/cleanlab-tlm)** [![Stars](https://img.shields.io/github/stars/cleanlab/cleanlab-tlm?style=social&color=white)](https://github.com/cleanlab/cleanlab-tlm/stargazers) - Trustworthy Language Model library calculating trustworthiness scores and confidence metrics for LLM responses.

### 🏎️ Foundation Model &amp; Code Benchmarking Harnesses

* **[lm-evaluation-harness (EleutherAI)](https://github.com/EleutherAI/lm-evaluation-harness)** [![Stars](https://img.shields.io/github/stars/EleutherAI/lm-evaluation-harness?style=social&color=white)](https://github.com/EleutherAI/lm-evaluation-harness/stargazers) - The foundational open-source framework for few-shot evaluation of autoregressive language models across 60+ academic benchmarks.
* **[OpenCompass](https://github.com/open-compass/opencompass)** [![Stars](https://img.shields.io/github/stars/open-compass/opencompass?style=social&color=white)](https://github.com/open-compass/opencompass/stargazers) - Scalable open-source LLM evaluation platform covering 100+ datasets across reasoning, coding, math, and general knowledge.
* **[EvalScope (ModelScope)](https://github.com/modelscope/evalscope)** [![Stars](https://img.shields.io/github/stars/modelscope/evalscope?style=social&color=white)](https://github.com/modelscope/evalscope/stargazers) - Comprehensive open-source model evaluation framework supporting LLM, multimodal, and RAG benchmarks alongside inference stress testing.
* **[LightEval (Hugging Face)](https://github.com/huggingface/lighteval)** [![Stars](https://img.shields.io/github/stars/huggingface/lighteval?style=social&color=white)](https://github.com/huggingface/lighteval/stargazers) - Lightweight, all-in-one open-source evaluation suite from Hugging Face supporting vLLM, Accelerate, and custom benchmark tasks.
* **[EvalPlus](https://github.com/evalplus/evalplus)** [![Stars](https://img.shields.io/github/stars/evalplus/evalplus?style=social&color=white)](https://github.com/evalplus/evalplus/stargazers) - Rigorous open-source code generation evaluation framework extending HumanEval and MBPP with 80x more edge-case tests.
* **[BigCode Evaluation Harness](https://github.com/bigcode-project/bigcode-evaluation-harness)** [![Stars](https://img.shields.io/github/stars/bigcode-project/bigcode-evaluation-harness?style=social&color=white)](https://github.com/bigcode-project/bigcode-evaluation-harness/stargazers) - Comprehensive benchmarking framework for assessing code-generating LLMs across diverse languages and unit test suites.
* **[LiveCodeBench](https://github.com/LiveCodeBench/LiveCodeBench)** [![Stars](https://img.shields.io/github/stars/LiveCodeBench/LiveCodeBench?style=social&color=white)](https://github.com/LiveCodeBench/LiveCodeBench/stargazers) - Contamination-free open-source coding benchmark continuously collecting new competitive programming problems.

### 🔍 Self-Hosted LLM Observability, Tracing &amp; Eval Platforms

* **[Langfuse](https://github.com/langfuse/langfuse)** [![Stars](https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white)](https://github.com/langfuse/langfuse/stargazers) - Leading open-source LLM engineering platform providing tracing, prompt management, evaluation scores, and dataset experimentation.
* **[Opik (Comet)](https://github.com/comet-ml/opik)** [![Stars](https://img.shields.io/github/stars/comet-ml/opik?style=social&color=white)](https://github.com/comet-ml/opik/stargazers) - Open-source end-to-end LLM evaluation and tracing platform engineered for high-volume trace logging and automated LLM-as-a-Judge tests.
* **[Arize Phoenix](https://github.com/Arize-ai/phoenix)** [![Stars](https://img.shields.io/github/stars/Arize-ai/phoenix?style=social&color=white)](https://github.com/Arize-ai/phoenix/stargazers) - Open-source, OpenTelemetry-native AI observability and evaluation platform for tracing LLM/agent runs, running evals, and curating datasets.
* **[OpenLLMetry (Traceloop)](https://github.com/traceloop/openllmetry)** [![Stars](https://img.shields.io/github/stars/traceloop/openllmetry?style=social&color=white)](https://github.com/traceloop/openllmetry/stargazers) - Open-source OpenTelemetry-based observability SDK for tracing LLM and agentic workflows to Datadog, Honeycomb, and New Relic.
* **[Agenta](https://github.com/Agenta-AI/agenta)** [![Stars](https://img.shields.io/github/stars/Agenta-AI/agenta?style=social&color=white)](https://github.com/Agenta-AI/agenta/stargazers) - Open-source LLMOps platform combining prompt playground, human annotation, and automated evaluation workflows.
* **[Lunary (Client)](https://github.com/lunary-ai/lunary-py)** [![Stars](https://img.shields.io/github/stars/lunary-ai/lunary-py?style=social&color=white)](https://github.com/lunary-ai/lunary-py/stargazers) - Open-source production toolkit for LLM observability, prompt versioning, evaluation datasets, and PII masking.

### 🛡️ LLM Red-Teaming, Safety &amp; Adversarial Testing Suites

* **[Garak (NVIDIA)](https://github.com/leondz/garak)** [![Stars](https://img.shields.io/github/stars/leondz/garak?style=social&color=white)](https://github.com/leondz/garak/stargazers) - Comprehensive open-source LLM vulnerability scanner probing models for prompt injection, jailbreaks, data leakage, and hallucinations.
* **[DeepTeam](https://github.com/confident-ai/deepteam)** [![Stars](https://img.shields.io/github/stars/confident-ai/deepteam?style=social&color=white)](https://github.com/confident-ai/deepteam/stargazers) - Open-source LLM red-teaming framework simulating adversarial attacks across 40+ vulnerabilities including bias, toxicity, and PII leaks.
* **[HarmBench (Center for AI Safety)](https://github.com/centerforaisafety/HarmBench)** [![Stars](https://img.shields.io/github/stars/centerforaisafety/HarmBench?style=social&color=white)](https://github.com/centerforaisafety/HarmBench/stargazers) - Standardized evaluation framework for automated red-teaming and evaluating refusal mechanisms against adversarial attacks.
* **[PyRIT (Microsoft)](https://github.com/Azure/PyRIT)** [![Stars](https://img.shields.io/github/stars/Azure/PyRIT?style=social&color=white)](https://github.com/Azure/PyRIT/stargazers) - Python Risk Identification Tool for generative AI, Microsoft's open-source automation framework for red-teaming LLMs and multimodal agents.
* **[Promptfoo Red Team](https://github.com/promptfoo/promptfoo)** [![Stars](https://img.shields.io/github/stars/promptfoo/promptfoo?style=social&color=white)](https://github.com/promptfoo/promptfoo/stargazers) - Open-source adversarial testing suite generating dynamic jailbreaks, OWASP LLM Top 10 probes, and compliance reports.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-LLM-Benchmarking-Agent-Evaluation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-LLM-Benchmarking-Agent-Evaluation&type=date&legend=top-left)

---

## 💖 Support &amp; Sponsorship

Thank you for visiting and using this resource! If you find this curated collection helpful for your research, team, or production LLM infrastructure, please consider showing your support:

* ⭐ **Star the repository** to help others discover it.
* 🍴 **Fork it** and contribute your favorite benchmarking suites.
* 📢 **Share it** with fellow AI researchers, ML engineers, and colleagues.
* ☕ **Buy me a coffee / Sponsor the project:** Support ongoing maintenance, updates, and open-source curation via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007).

---

## 🤝 Contributing

Contributions are welcome! Feel free to open a Pull Request to add more open-source LLM benchmarking suites, agent evaluation harnesses, RAG scoring libraries, or observability tools.

1. Fork the repository.
2. Add your project under the appropriate category with a concise description, GitHub link, and Stars_Badge.
3. Submit a Pull Request.
