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
