# 📂 Document Library — Awesome Auto Research

> In-depth technical analysis reports for key projects in the autonomous research ecosystem.

---

## Purpose

This document library provides standardized, comprehensive technical analyses of autonomous research systems. Each report goes beyond surface-level descriptions to cover system architecture, core algorithms, technical implementation details, performance benchmarks, and critical evaluation.

These reports are intended for:
- Researchers evaluating which systems to adopt or build upon
- Engineers seeking to understand architectural patterns in research automation
- Lab groups comparing tools before committing to a workflow

---

## Report Template

Each report covers:

1. 📌 **Project Overview** — type, institution, release date, GitHub/paper links
2. 🎯 **Project Positioning** — goals, target audience, use cases
3. 🏗️ **System Architecture** — overall structure, subsystems, data flow
4. ⚙️ **Core Components & Workflow** — step-by-step operation
5. 🔧 **Technical Details** — LLM backends, frameworks, key algorithms
6. 📊 **Performance & Benchmarks** — results, comparisons with baselines
7. ✅ **Strengths** — what the system does well
8. ⚠️ **Limitations** — known weaknesses, failure modes
9. 🔗 **Related Work** — connections to other systems in this list
10. 📎 **References** — papers, blog posts, documentation

---

## Report Index

### 🔬 End-to-End Autonomous Research Systems

| Report | Project | Description |
|--------|---------|-------------|
| [autoresearchclaw.md](autoresearchclaw.md) | AutoResearchClaw (aiming-lab) | 23-stage idea-to-paper pipeline with OpenClaw/ACP integration, ARC-Bench, and MetaClaw |
| [autoresearch.md](autoresearch.md) | autoresearch (Andrej Karpathy) | Minimal 630-line self-referential experiment loop for overnight ML research |
| [ai-scientist.md](ai-scientist.md) | AI-Scientist (SakanaAI) | First comprehensive end-to-end autonomous scientific discovery system |
| [ai-scientist-v2.md](ai-scientist-v2.md) | AI-Scientist-v2 (SakanaAI) | Upgraded version with BFTS tree search; first AI paper accepted at peer review |
| [ai-researcher.md](ai-researcher.md) | AI-Researcher (HKUDS) | NeurIPS 2025 Spotlight; full lifecycle from survey to manuscript |
| [agent-laboratory.md](agent-laboratory.md) | Agent Laboratory | End-to-end research with specialized multi-agent architecture |
| [internagent.md](internagent.md) | InternAgent (InternScience) | Long-horizon discovery, scientific paper reproduction, memory, and deep research QA |
| [rd-agent.md](rd-agent.md) | RD-Agent (Microsoft Research) | Dual-agent R&D automation for research ideation and implementation |
| [datagen.md](datagen.md) | DATAGEN | Multi-agent hypothesis generation, data analysis, visualization, and report generation |
| [evoscientist.md](evoscientist.md) | EvoScientist | Six-agent team with RL self-improvement and human-on-the-loop paradigm |
| [biomni.md](biomni.md) | Biomni (Stanford SNAP) | General-purpose biomedical AI agent with datalake retrieval |
| [medresearcher-r1.md](medresearcher-r1.md) | MedResearcher-R1 (AQ-MedAI) | Medical KG-grounded trajectory synthesis; SOTA on MedBrowseComp; open 32B model |
| [bioagents.md](bioagents.md) | BioAgents (bio-xyz) | Biology-focused deep research agents with BixBench SOTA results |
| [aris.md](aris.md) | ARIS | Claude Code + MCP overnight research automation with cross-model review |
| [idea2paper.md](idea2paper.md) | Idea2Paper | Knowledge-graph grounded idea-to-paper pipeline |

### 📚 Deep Research & Literature Synthesis

| Report | Project | Description |
|--------|---------|-------------|
| [openresearcher.md](openresearcher.md) | OpenResearcher (TIGER-AI-Lab) | Open 30B-A3B deep-research model, data, training recipe, and evaluation framework |
| [surveyx.md](surveyx.md) | SurveyX (IAAR-Shanghai) | Academic survey automation with offline OSS pipeline and hosted retrieval product |
| [deep-research.md](deep-research.md) | deep-research (dzhng / Aomni) | TypeScript reference scaffold for recursive depth/breadth deep research |
| [storm.md](storm.md) | STORM (Stanford OVAL) | Wikipedia-like article generation with multi-perspective question asking |
| [gpt-researcher.md](gpt-researcher.md) | GPT Researcher | Autonomous deep web and local file research agent |
| [deerflow.md](deerflow.md) | DeerFlow (ByteDance) | LangGraph-based deep research framework with InfoQuest web module |
| [paperqa2.md](paperqa2.md) | PaperQA2 (Future House) | High-accuracy iterative RAG for scientific literature |
| [openscholar.md](openscholar.md) | OpenScholar | 45M paper retrieval-augmented LM; published in Nature |
| [open-deep-research.md](open-deep-research.md) | Open Deep Research (LangChain) | Official LangChain deep research reference implementation |
| [cognitivekernel-pro.md](cognitivekernel-pro.md) | CognitiveKernel-Pro (Tencent AI Lab) | SFT-trained Qwen3-8B deep research agent; outperforms RL-trained models on GAIA |
| [mirothinker.md](mirothinker.md) | MiroThinker (MiroMind AI) | RL-trained open-source research agents (30B/235B); SOTA BrowseComp 88.2 |
| [deeper-seeker.md](deeper-seeker.md) | Deeper-Seeker | Iterative research with follow-up questions and multi-step synthesis |
| [tongyi-deepresearch.md](tongyi-deepresearch.md) | Tongyi DeepResearch (Alibaba NLP) | RL-trained 30.5B long-horizon information-seeking model |
| [deep-research-agent.md](deep-research-agent.md) | DeepResearchAgent (Skywork AI) | Hierarchical multi-agent deep research with Autogenesis self-evolution |
| [ii-researcher.md](ii-researcher.md) | II-Researcher (Intelligent Internet) | BAML-powered deep search agent; 84.12% on Frames; MCP support |
| [tooluniverse.md](tooluniverse.md) | ToolUniverse (Harvard) | AI-Tool Interaction Protocol with 1,000+ scientific tools and MCP support |

### ⚙️ Automated Experiment & Code Agents

| Report | Project | Description |
|--------|---------|-------------|
| [openhands.md](openhands.md) | OpenHands (All-Hands AI) | AI software dev platform; 72% on SWE-Bench Verified |
| [swe-agent.md](swe-agent.md) | SWE-agent (Princeton NLP) | Agent-Computer Interface for structured software engineering |
| [aider.md](aider.md) | Aider | Git-native terminal pair-programming agent |
| [aide.md](aide.md) | AIDE (WecoAI) | Tree search over ML solution space; used by AI-Scientist-v2 |
| [autogpt.md](autogpt.md) | AutoGPT | Pioneering autonomous agent framework that launched the agent movement |
| [autodidact.md](autodidact.md) | AutoDidact (dCaples) | GRPO RL self-bootstrapping to train research LLMs on custom corpora; single GPU |

### ✍️ Idea Generation & Early-Stage Systems

| Report | Project | Description |
|--------|---------|-------------|
| [sciagents.md](sciagents.md) | SciAgents (MIT) | Ontology graph + multi-agent reasoning for scientific idea generation |
| [quit.md](quit.md) | QUIT | Early-stage HITL Query/Understand/Implement/Tell pipeline with artifact-driven state |

---

*To contribute a report, see the [Contributing Guide](../CONTRIBUTING.md).*
