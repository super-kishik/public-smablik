# Applied AI Engineering — Course Curriculum

A 12-module program built from the best freely-available (and a few paid-but-canonical) resources online. Each module lists **learning objectives**, a **primary resource** (the single best place to start), **supplementary material**, and a **hands-on lab**. Resources are chosen for reputation, reach, and currency rather than literal star ratings; where something is the de-facto standard reference, it's marked as such.

---

## Suggested learning path

The topics build on each other. A logical sequence:

**Track 1 — Foundations:** Prompt/Context Engineering → Reasoning → Evaluation
**Track 2 — Knowledge & adaptation:** RAG → Fine-tuning
**Track 3 — Systems & agents:** Workflows & Systems → Building Agents with LangGraph → Agentic Frameworks
**Track 4 — Productization:** Technical Discovery → Building AI Products → Advanced Design → Security

Discovery (Module 9) can also run *first* as a kick-off if the goal is to scope real internal use cases before learning the mechanics. Total guided time is roughly 60–90 hours depending on how deep the labs go.

Legend: 🆓 free · 💲 paid · 📄 reading · 🎥 video · 🧪 hands-on · ⭐ canonical reference

---

## Module 1 — Prompt / Context Engineering

**Objectives:** Structure prompts reliably (roles, XML tags, examples, step-by-step), understand the shift from prompt engineering to *context* engineering, and manage the finite context window as a resource.

- ⭐🆓🧪 **Primary — Anthropic Prompt Engineering Interactive Tutorial.** Nine chapters with hands-on Jupyter exercises, from basics to advanced techniques. The de-facto starting point. → https://github.com/anthropics/prompt-eng-interactive-tutorial
- 📄 **Anthropic — "Effective context engineering for AI agents"** (Sep 2025). The reference essay on curating/managing context for agents. → https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- 📄 **Anthropic prompt engineering docs** (Prompt Generator, Prompt Improver, chain-of-thought). → https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview
- 🆓🎥 **DeepLearning.AI — ChatGPT Prompt Engineering for Developers** (Andrew Ng + OpenAI), a quick, widely-used primer.

**Lab:** Take one real internal task and iterate a prompt through 5 versions, documenting what each change (role, XML structure, few-shot examples, CoT request) does to output quality.

---

## Module 2 — Reasoning

**Objectives:** Understand chain-of-thought, why "intermediate tokens" help, the difference between CoT *prompting* and trained reasoning models (o1, DeepSeek-R1), test-time compute, and the known limits of LLM reasoning.

- ⭐🆓🎥📄 **Primary — Denny Zhou (Google DeepMind), "LLM Reasoning," Stanford CS25.** Slides + lecture from the person who co-authored the foundational CoT work. → https://dennyzhou.github.io/LLM-Reasoning-Stanford-CS-25.pdf
- 📄 **Wei et al. (2022), "Chain-of-Thought Prompting Elicits Reasoning in LLMs"** — the original paper. → https://arxiv.org/abs/2201.11903
- 📄 **"Chain-of-Thought Reasoning Without Prompting"** (Wang & Zhou, NeurIPS 2024) for the trained-reasoning angle.
- 📄 Balance read: **"Don't Overthink it: Preferring Shorter Thinking Chains"** (2025) on when longer reasoning *hurts*. → https://arxiv.org/abs/2505.17813

**Lab:** Compare zero-shot, few-shot, and CoT prompting on a multi-step math/logic set; then compare a standard model vs a reasoning model on the same set and measure accuracy + cost + latency.

---

## Module 3 — Evaluation

**Objectives:** Build evals as part of development (not an afterthought): error analysis, binary failure modes, code-based vs LLM-as-judge evaluators, per-example ground truth, golden datasets, and production monitoring.

- ⭐🆓📄 **Primary — Hamel Husain, "LLM Evals: Everything You Need to Know" + Evals FAQ.** The most-cited practitioner guide; start with error analysis, not infrastructure. → https://hamel.dev/blog/posts/evals-faq/
- 🆓🧪🎥 **DeepLearning.AI — Evaluating AI Agents.** Tracing, choosing evaluators, building test sets from traces. → https://www.deeplearning.ai/courses/evaluating-ai-agents
- 🆓🎥 **Evidently AI — LLM Evaluations Course** (fundamentals → applied code tutorials). → https://www.evidentlyai.com/llm-evaluations-course
- 🆓🧪 **W&B — LLM Apps Evaluation course** (eval loops + dashboards). → https://wandb.ai/site/courses/evals/
- 🧪 **DeepEval** open-source framework (Pytest-style LLM unit tests). → https://github.com/confident-ai/deepeval

**Lab:** Manually review 30–50 outputs of an existing app, define 3 binary failure modes, write code-based + LLM-judge evaluators for them, and validate the judge against your own labels.

---

## Module 4 — RAG (Retrieval-Augmented Generation)

**Objectives:** Build a RAG pipeline end-to-end (chunking, embeddings, vector store, retrieval, generation), then layer advanced techniques (reranking, query rewriting, reliable/validated RAG) and evaluate retrieval quality.

- ⭐🆓🧪 **Primary — NirDiamant, "RAG Techniques."** A large, well-organized catalog of RAG techniques, each with a runnable LangChain/LlamaIndex notebook — from simple RAG to reliable RAG, chunk sizing, and beyond. → https://github.com/NirDiamant/RAG_Techniques
- 🆓📄🧪 **LangChain official RAG tutorial** (indexing + retrieval from scratch). → https://python.langchain.com/docs/tutorials/rag/
- 🆓🎥 **DeepLearning.AI — Building and Evaluating Advanced RAG** (with LlamaIndex / Jerry Liu).
- 📄 **LangChain vs LlamaIndex framework comparison** to choose tooling. (LlamaIndex = retrieval-first; LangChain/LangGraph = orchestration-first.)

**Lab:** Build a RAG bot over a real internal doc set; add a reranking step and query rewriting; measure faithfulness + retrieval hit-rate before/after.

---

## Module 5 — Fine-tuning

**Objectives:** Know when to fine-tune vs prompt vs RAG; understand SFT, PEFT/LoRA/QLoRA, data prep, and evaluation of a tuned model.

- ⭐🆓🧪 **Primary — Hugging Face LLM Course, Chapter 11 (Fine-tuning / LoRA / PEFT).** Free, hands-on, current. → https://huggingface.co/learn/llm-course/chapter11/4
- 🆓📄🧪 **Philipp Schmid — "How to fine-tune open LLMs in 2025 with Hugging Face"** (SFTTrainer, QLoRA, FSDP/DeepSpeed). → https://www.philschmid.de/fine-tune-llms-in-2025
- 🧪 **Hugging Face PEFT library** docs + examples. → https://github.com/huggingface/peft
- 🆓🎥 **DeepLearning.AI — Finetuning Large Language Models** (Sharon Zhou) and **Improving Accuracy of LLM Applications** (instruction tuning, memory tuning, PEFT myths).

**Lab:** QLoRA-fine-tune a small open model (e.g., a 1.5–8B model) on a domain task on a single GPU, merge adapters, and evaluate against the base model on a held-out set.

---

## Module 6 — Workflows & Systems

**Objectives:** Distinguish *workflows* (predefined paths) from *agents* (dynamic control); master the composable patterns and know when to add complexity.

- ⭐🆓📄 **Primary — Anthropic, "Building Effective Agents."** The best primer on agent architecture: the augmented LLM, then prompt chaining, routing, parallelization, orchestrator-workers, and evaluator-optimizer. → https://www.anthropic.com/research/building-effective-agents
- 🧪 **Anthropic cookbook** — sample implementations of each pattern. → https://github.com/anthropics/anthropic-cookbook
- 📄 **OpenAI — "A Practical Guide to Building Agents"** (PDF) for a second perspective on components and guardrails.

**Lab:** Take one repetitive internal process and implement it twice — once as a prompt-chaining workflow, once as an orchestrator-workers setup — and compare reliability, latency, and cost.

---

## Module 7 — Building Agents with LangGraph

**Objectives:** Build stateful, multi-actor agents using LangGraph primitives — state, nodes, edges, memory, human-in-the-loop, persistence/checkpointing — and deploy/observe them.

- ⭐🆓🧪 **Primary — LangChain Academy: Introduction to LangGraph.** Free, 6 modules of notebooks (setup → state/memory → human-in-the-loop → deployment) with LangGraph Studio. → https://academy.langchain.com/courses/intro-to-langgraph (repo: https://github.com/langchain-ai/langchain-academy)
- 🆓📄 **LangGraph documentation & concepts.** → https://langchain-ai.github.io/langgraph/
- 🆓🧪 **LangChain Academy projects** — *Deep Research with LangGraph* and *Ambient Agents (email assistant)* for end-to-end builds with LangSmith evaluation.
- 🆓🎥 **DeepLearning.AI — AI Agents in LangGraph** (with Harrison Chase / Tavily).

**Lab:** Build a multi-step agent (e.g., a research or triage agent) with persistent memory and a human-approval checkpoint; trace and evaluate it in LangSmith.

---

## Module 8 — Agentic Frameworks

**Objectives:** Compare the major frameworks on orchestration model, state persistence, model-agnosticism, and learning curve; pick the right tool per use case; understand MCP and Agent-to-Agent (A2A) as the emerging interop layer.

- 🆓🧪 **Primary — Hugging Face AI Agents Course.** Free, hands-on, framework-agnostic (covers smolagents, LlamaIndex, LangGraph). → https://huggingface.co/learn/agents-course
- 📄 **Framework landscape comparisons (2026):** LangGraph (graph/state machine), CrewAI (role-based crews), Microsoft Agent Framework (merged AutoGen + Semantic Kernel), OpenAI Agents SDK (handoffs), Google ADK (hierarchical), Anthropic Claude Agent SDK (tool-use + MCP). See e.g. → https://www.firecrawl.dev/blog/best-open-source-agent-frameworks
- 📄 **MCP & A2A** — now under Linux Foundation stewardship; every major framework supports MCP natively or via adapters. (Directly relevant to your MCP gateway work.)

**Lab:** Implement the *same* simple agent in two frameworks (e.g., LangGraph vs OpenAI Agents SDK or CrewAI) and write a one-page decision memo on which fits your team and why.

---

## Module 9 — Technical Discovery Workshop

**Objectives:** Run a structured session that surfaces business pain points, generates candidate AI use cases, and scores them on impact + feasibility + data readiness — ending with 1–3 prioritized POC candidates and a scope.

- ⭐🆓🧪 **Primary — SAP AppHaus, "Business AI Explore Workshop."** A fully-templated, facilitator-ready method (opportunity cards, Mural boards, pre-work) to identify use cases with business impact. → https://apphaus.sap.com/resource/generative-ai-explore-workshop
- 📄 **AI use case identification & prioritization frameworks** (canvas + impact/feasibility scoring; quantity-first then filter). → https://www.clearwork.io/blog-posts/ai-use-case-identification-frameworks-from-canvas-to-impact-scoring
- 📄 **GSA guidance** — select on mission impact, data availability, and executive champions.

**Lab:** Facilitate a 2-hour discovery session with real stakeholders, produce a scored shortlist of use cases, and draft a one-page POC scope (problem, data, success metric, technique) for the top candidate.

---

## Module 10 — Building AI Products

**Objectives:** Take an app from demo to production: model selection, the AI stack, evaluation discipline, prompt vs RAG vs fine-tune decisions, latency/cost optimization, and reliability.

- ⭐💲📄 **Primary — Chip Huyen, "AI Engineering: Building Applications with Foundation Models"** (O'Reilly, 2025). Widely regarded as the definitive practitioner guide. Free companion resources: → https://github.com/chiphuyen/aie-book
- 🆓🎥 **Chip Huyen — "Building LLM Applications for Production"** talk (free, ~35 min). → https://www.youtube.com/results?search_query=chip+huyen+building+llm+applications+for+production
- 🆓🎥 **DeepLearning.AI short-course catalog** for targeted production topics. → https://www.deeplearning.ai/courses/

**Lab:** Write a product spec for one AI feature: chosen model + rationale, the build-vs-buy/RAG-vs-fine-tune decision, eval plan, cost/latency budget, and rollout + monitoring plan.

---

## Module 11 — Advanced Design Workshop

**Objectives:** Apply proven design patterns to ship reliable GenAI systems — handling hallucinations, nondeterminism, knowledge cutoffs — and design AI-first UX (trust, citations, confidence indicators).

- ⭐💲📄🧪 **Primary — Lakshmanan & Hapke, "Generative AI Design Patterns" (O'Reilly, 2025).** A library of 32 patterns (problem → solution → coded example → trade-offs). Free pattern catalog on GitHub: → https://github.com/lakshmanok/generative-ai-design-patterns
- 🆓📄 **"Generative AI Design Patterns: A Comprehensive Guide"** (Towards Data Science) for a free overview of cost/latency/hallucination patterns. → https://towardsdatascience.com/generative-ai-design-patterns-a-comprehensive-guide-41425a40d7d0/
- 📄 **Designing for LLMs — UI/UX frameworks** (visible citations, confidence cues, guided interactions over blank-canvas chat).

**Lab:** Redesign a weak part of an existing AI feature using 2–3 named patterns (e.g., trustworthy generation + LLM-as-judge guardrail + confidence-aware UI) and document the trade-offs.

---

## Module 12 — Security Workshop

**Objectives:** Identify and mitigate the top LLM/agentic risks — prompt injection (direct/indirect/multimodal/agentic), sensitive-data disclosure, supply chain, excessive agency, system-prompt leakage, vector/embedding weaknesses — and run threat modeling + red teaming.

> Especially relevant given your work on MCP gateways, OAuth proxies, and agent infrastructure — the agentic and tool-integration risks map directly onto that stack.

- ⭐🆓📄 **Primary — OWASP Top 10 for LLM Applications, 2025 (GenAI Security Project).** The industry standard. Free PDF, cheat sheets, learning videos, plus dedicated tracks on Agentic App Security and AI Red Teaming. → https://genai.owasp.org/llm-top-10/  (PDF: https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- 🆓🧪 **RansomLeak — 10 free interactive OWASP-LLM exercises** (one per risk category, ~10 min each, no account). → https://ransomleak.com/blog/owasp-llm-top-10-training-course/
- 🧪 **DeepTeam — open-source LLM red-teaming framework** (run OWASP Top 10 assessments in code). → https://www.trydeepteam.com/docs/frameworks-owasp-top-10-for-llms
- 📄 Threat-model with **STRIDE + MITRE ATLAS** across chatbot, RAG, and agentic architectures.

**Lab:** Threat-model one of your own agentic systems against the OWASP LLM Top 10; run a red-team pass on prompt injection (direct + indirect via a poisoned document/tool result) and write up mitigations.

---

## Notes on cost

Most modules can be run **entirely free**: Modules 1, 2, 3, 4, 5, 6, 7, 8, 9, and 12 have free primary resources. Only **Module 10** (Chip Huyen's book) and **Module 11** (the O'Reilly patterns book) have paid primary resources, and both have free companion GitHub catalogs / free overviews if you want to keep the whole program zero-cost.

## How to use this

- For a **cohort/bootcamp**: run one module per week, with the lab as the weekly deliverable reviewed in a group session.
- For **self-paced**: follow the four tracks in order; budget ~6–8 hours per module.
- For **a specific team** (e.g., DevIS): you could compress to Modules 6, 7, 8, 9, and 12, since those map most directly to building and securing internal agent/MCP infrastructure.