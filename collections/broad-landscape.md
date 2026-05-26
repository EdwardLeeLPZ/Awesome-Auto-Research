# Broad Auto-Research Collection

> Last reviewed: 2026-05-26.
>
> This file is the **coverage layer** for Awesome Auto Research. The main
> README remains the high-signal curated guide; this broad index tracks a wider
> surface of research automation systems, adjacent infrastructure, benchmarks,
> papers, and watchlist projects.

## How to Read This Index

| Status | Meaning |
|--------|---------|
| **Core** | Already represented in the curated README tables or in-depth reports. |
| **Broad** | Verified relevant, but not yet strong enough for a main recommendation slot. |
| **Watch** | Promising, early, narrow, or adjacent; useful to track without endorsing. |
| **Infra** | Building block for research agents, not a research system by itself. |
| **Paper / Bench** | Paper, benchmark, simulator, or dataset rather than a runnable product. |

Inclusion here is not an endorsement. It means the project or paper is relevant
to the broader auto-research ecosystem and had a live source link when checked.

---

## End-to-End / AI Scientist Systems

| Status | Project | Scope | Evidence |
|--------|---------|-------|----------|
| Core | [AutoResearchClaw](https://github.com/aiming-lab/AutoResearchClaw) | 23-stage topic-to-paper pipeline with OpenClaw/ACP, ARC-Bench, MetaClaw | [report](../reports/autoresearchclaw.md) |
| Core | [autoresearch](https://github.com/karpathy/autoresearch) | Minimal overnight ML experiment loop | [report](../reports/autoresearch.md) |
| Core | [AI-Scientist](https://github.com/SakanaAI/AI-Scientist) | Template-driven idea → experiment → paper → review | [report](../reports/ai-scientist.md) |
| Core | [AI-Scientist-v2](https://github.com/SakanaAI/AI-Scientist-v2) | Template-free BFTS research automation | [report](../reports/ai-scientist-v2.md) |
| Core | [AI-Researcher](https://github.com/HKUDS/AI-Researcher) | Survey, hypothesis, experiment, and manuscript pipeline | [report](../reports/ai-researcher.md) |
| Core | [InternAgent](https://github.com/InternScience/InternAgent) | Long-horizon discovery, paper reproduction, memory, QA | [report](../reports/internagent.md) |
| Core | [RD-Agent](https://github.com/microsoft/RD-Agent) | Dual-agent R&D loop for ideas and implementation | [report](../reports/rd-agent.md) |
| Core | [Agent Laboratory](https://github.com/SamuelSchmidgall/AgentLaboratory) | Professor / PhD / Reviewer style research agents | [report](../reports/agent-laboratory.md) |
| Core | [EvoScientist](https://github.com/EvoScientist/EvoScientist) | Evolvable multi-agent scientific discovery | [report](../reports/evoscientist.md) |
| Core | [DATAGEN](https://github.com/starpig1129/DATAGEN) | Hypothesis, data analysis, visualization, reports | [report](../reports/datagen.md) |
| Core | [ARIS](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | Overnight Claude Code + MCP research runs | [report](../reports/aris.md) |
| Core | [Idea2Paper](https://github.com/AgentAlphaAGI/Idea2Paper) | KG-grounded idea-to-paper pipeline | [report](../reports/idea2paper.md) |
| Core | [Biomni](https://github.com/snap-stanford/Biomni) | Biomedical agent with datalake and code execution | [report](../reports/biomni.md) |
| Core | [MedResearcher-R1](https://github.com/AQ-MedAI/MedResearcher-R1) | Medical deep researcher via trajectory synthesis | [report](../reports/medresearcher-r1.md) |
| Core | [BioAgents](https://github.com/bio-xyz/BioAgents) | Biology deep research agents | [report](../reports/bioagents.md) |
| Broad | [CORAL](https://github.com/Human-Agent-Society/CORAL) | Agent-agnostic autonomous research evolution infrastructure | arXiv:2604.01658 |
| Broad | [station](https://github.com/dualverse-ai/station) | Open-world multi-agent scientific ecosystem simulation | arXiv:2511.06309 |
| Broad | [OpenAGS auto-research](https://github.com/openags/auto-research) | TypeScript autonomous generalist scientist framework | repo |
| Broad | [labrat](https://github.com/ProjectDXAI/labrat) | Multi-branch local research lab with population search | repo |
| Broad | [OneResearchClaw](https://github.com/gaotiexinqu/OneResearchClaw) | Materials-to-report autonomous researcher | repo |
| Broad | [AutoResearch-SibylSystem](https://github.com/Sibyl-Research-Team/AutoResearch-SibylSystem) | Claude Code-native autonomous research with self-evolution | repo |
| Watch | [QUIT](https://github.com/Mr-XcHan/QUIT) | HITL Query / Understand / Implement / Tell pipeline | [report](../reports/quit.md) |
| Watch | [AutoR](https://github.com/AutoX-AI-Labs/AutoR) | Human-centered research OS with artifact-backed runs | repo |
| Watch | [NanoResearch](https://github.com/OpenRaiser/NanoResearch) | CLI / Claude Code autonomous research assistant | repo |
| Watch | [PaperForge](https://github.com/QJHWC/PaperForge) | Evidence intake, experiments, LaTeX writeup, template migration | repo |
| Watch | [nano-scientist](https://github.com/AI4Scientist/nano-scientist) | Budget-driven skill-based research agent | repo |
| Watch | [PhD-Zero](https://github.com/TenureAI/PhD-Zero) | Research-oriented skill OS for coding agents | repo |
| Watch | [de-anthropocentric-research-engine](https://github.com/yogsoth-ai/de-anthropocentric-research-engine) | Large markdown skill hierarchy for autonomous research | repo |
| Paper | [Dolphin](https://arxiv.org/abs/2501.03916) | Closed-loop auto-research through thinking, practice, feedback | arXiv:2501.03916 |
| Paper | [Robin](https://github.com/Future-House/robin) | FutureHouse multi-agent therapeutic discovery system | arXiv:2505.13400 |
| Paper | [BioResearcher](https://arxiv.org/abs/2412.09429) | Dry-lab biomedical research automation | arXiv:2412.09429 |

---

## Literature Review, Deep Research, and Scientific QA

| Status | Project | Scope | Evidence |
|--------|---------|-------|----------|
| Core | [deep-research](https://github.com/dzhng/deep-research) | Recursive depth/breadth web research scaffold | [report](../reports/deep-research.md) |
| Core | [STORM](https://github.com/stanford-oval/storm) | Multi-perspective article generation | [report](../reports/storm.md) |
| Core | [GPT Researcher](https://github.com/assafelovic/gpt-researcher) | Parallel web research reports | [report](../reports/gpt-researcher.md) |
| Core | [DeerFlow](https://github.com/bytedance/deer-flow) | LangGraph deep research with memory and code execution | [report](../reports/deerflow.md) |
| Core | [Open Deep Research](https://github.com/langchain-ai/open_deep_research) | LangGraph / MCP configurable deep-research reference | [report](../reports/open-deep-research.md) |
| Core | [MiroThinker](https://github.com/MiroMindAI/MiroThinker) | RL-trained open deep-research agents | [report](../reports/mirothinker.md) |
| Core | [OpenResearcher](https://github.com/TIGER-AI-Lab/OpenResearcher) | Open deep-research model, data, and training recipe | [report](../reports/openresearcher.md) |
| Core | [Tongyi DeepResearch](https://github.com/Alibaba-NLP/DeepResearch) | RL-trained long-horizon information-seeking model | [report](../reports/tongyi-deepresearch.md) |
| Core | [CognitiveKernel-Pro](https://github.com/Tencent/CognitiveKernel-Pro) | SFT-trained deep research agent | [report](../reports/cognitivekernel-pro.md) |
| Core | [DeepResearchAgent](https://github.com/SkyworkAI/DeepResearchAgent) | Hierarchical multi-agent deep research | [report](../reports/deep-research-agent.md) |
| Core | [II-Researcher](https://github.com/Intelligent-Internet/ii-researcher) | BAML-structured deep search with reflection | [report](../reports/ii-researcher.md) |
| Core | [PaperQA2](https://github.com/Future-House/paper-qa) | Scientific-paper QA and iterative RAG | [report](../reports/paperqa2.md) |
| Core | [OpenScholar](https://github.com/AkariAsai/OpenScholar) | 45M-paper retrieval augmented LM | [report](../reports/openscholar.md) |
| Core | [SurveyX](https://github.com/IAAR-Shanghai/SurveyX) | Academic survey generation | [report](../reports/surveyx.md) |
| Broad | [local-deep-research](https://github.com/LearningCircuit/local-deep-research) | Self-hosted local deep research over web and documents | repo |
| Broad | [deep-searcher](https://github.com/zilliztech/deep-searcher) | Deep research over private/internal documents with RAG + Milvus | repo |
| Broad | [Auto-Deep-Research](https://github.com/HKUDS/Auto-Deep-Research) | AutoAgent-based open deep research assistant | repo |
| Broad | [UniversalDeepResearch](https://github.com/NVlabs/UniversalDeepResearch) | User-defined strategies for deep research | arXiv:2509.00244 |
| Broad | [arxiv-mcp-server](https://github.com/blazickjp/arxiv-mcp-server) | MCP server for arXiv search and paper access | repo |
| Broad | [paper-search-mcp](https://github.com/openags/paper-search-mcp) | Multi-source academic search via MCP / CLI | repo |
| Broad | [daily-paper-reader](https://github.com/ziwenhahaha/daily-paper-reader) | Self-hosted daily arXiv paper recommendations and summaries | repo |
| Broad | [ResearcherSkill](https://github.com/krzysztofdudek/ResearcherSkill) | Minimal web-search → read → reason → write research skill | repo |
| Watch | [khoj](https://github.com/khoj-ai/khoj) | Self-hosted AI second brain with deep research features | adjacent |

---

## Idea Generation, Academic Writing, and Paper Production

| Status | Project | Scope | Evidence |
|--------|---------|-------|----------|
| Core | [SciAgents](https://github.com/lamm-mit/SciAgentsDiscovery) | Ontology graph + multi-agent scientific reasoning | [report](../reports/sciagents.md) |
| Core | [HypoGeniC](https://github.com/ChicagoHAI/hypothesis-generation) | Data-driven and literature-grounded hypothesis generation | repo |
| Broad | [PaperRobot](https://github.com/EagleW/PaperRobot) | ACL 2019 KG-based incremental paper draft generation | arXiv:1905.07870 |
| Broad | [academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | Claude Code skill for research, drafting, review, revision, finalization | repo |
| Broad | [academic-research-skills-codex](https://github.com/Imbad0202/academic-research-skills-codex) | Codex-native academic research skills | repo |
| Broad | [paperbanana](https://github.com/llmsresearch/paperbanana) | Academic figure and diagram generation for papers | repo |
| Broad | [scholaraio](https://github.com/ZimoLiao/scholaraio) | Scholar all-in-one search, library, review, and writing workspace | repo |
| Paper | [ResearchAgent](https://arxiv.org/abs/2404.07738) | Iterative research idea generation over scientific literature | arXiv:2404.07738 |
| Paper | [Can LLMs Generate Novel Research Ideas?](https://arxiv.org/abs/2409.04109) | Human study comparing LLM and researcher ideation | arXiv:2409.04109 |
| Paper | [OmniThink](https://arxiv.org/abs/2501.09751) | Expanding knowledge boundaries in machine writing | arXiv:2501.09751 |

---

## Experiment, Code, and ML Research Automation

| Status | Project | Scope | Evidence |
|--------|---------|-------|----------|
| Core | [OpenHands](https://github.com/All-Hands-AI/OpenHands) | General coding agent platform | [report](../reports/openhands.md) |
| Core | [SWE-agent](https://github.com/SWE-agent/SWE-agent) | Agent-computer interface for SWE tasks | [report](../reports/swe-agent.md) |
| Core | [Aider](https://github.com/Aider-AI/aider) | Git-native terminal pair-programming | [report](../reports/aider.md) |
| Core | [AIDE](https://github.com/WecoAI/aideml) | Tree search over ML solution space | [report](../reports/aide.md) |
| Core | [AutoDidact](https://github.com/dCaples/AutoDidact) | RL self-bootstrapping for research-agent LLMs | [report](../reports/autodidact.md) |
| Core | [DeepEvolve](https://github.com/liugangcode/deepevolve) | Deep Research + AlphaEvolve for algorithm discovery | repo |
| Broad | [uditgoenka/autoresearch](https://github.com/uditgoenka/autoresearch) | Claude Autoresearch skill inspired by Karpathy loop | repo |
| Broad | [codex-autoresearch](https://github.com/leo-lilinxiao/codex-autoresearch) | Codex Autoresearch skill for overnight experiment loops | repo |
| Broad | [autokernel](https://github.com/RightNow-AI/autokernel) | Autoresearch for Triton/CUDA kernel optimization | repo |
| Broad | [evo](https://github.com/evo-hq/evo) | Codebase autoresearch loop with MCTS and parallel subagents | repo |
| Paper / Bench | [MLAgentBench](https://github.com/snap-stanford/MLAgentBench) | End-to-end ML experimentation benchmark | arXiv:2310.03302 |
| Paper / Bench | [AutoKaggle](https://arxiv.org/abs/2410.20424) | Multi-agent data-science competition automation | arXiv:2410.20424 |

---

## Domain-Specific Science Automation

| Status | Project | Scope | Evidence |
|--------|---------|-------|----------|
| Core | [ToolUniverse](https://github.com/mims-harvard/ToolUniverse) | 1,000+ scientific tools and skills | [report](../reports/tooluniverse.md) |
| Core | [ChemCrow](https://github.com/ur-whitelab/chemcrow-public) | Chemistry LLM agent with chemistry tools | Nature Chemistry / arXiv:2304.05376 |
| Core | [TxAgent](https://github.com/mims-harvard/TxAgent) | Therapeutic reasoning over biomedical tools | repo |
| Core | [Medea](https://github.com/mims-harvard/Medea) | Omics AI agent for therapeutic discovery | repo |
| Broad | [Coscientist](https://arxiv.org/abs/2304.05332) | Autonomous chemical research with LLMs and lab tools | Nature / arXiv |
| Broad | [scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | Multi-domain scientific skills for biology, chemistry, genomics, drug discovery | repo |
| Broad | [PhysGym](https://github.com/principia-ai/PhysGym) | Interactive physics law discovery benchmark | arXiv:2507.15550 |
| Broad | [DiscoveryWorld](https://github.com/allenai/discoveryworld) | Virtual scientific discovery environment | arXiv:2406.06769 |
| Broad | [LLM-SR](https://github.com/deep-symbolic-mathematics/LLM-SR) | LLM-guided symbolic regression and equation discovery | ICLR 2025 Oral |
| Watch | [DeepAnalyze](https://github.com/ruc-datalab/DeepAnalyze) | Autonomous data science analysis pipeline | adjacent |

---

## Benchmarks, Simulators, and Evaluation Suites

| Status | Benchmark | Scope | Evidence |
|--------|-----------|-------|----------|
| Core | [PaperBench](https://github.com/openai/frontier-evals) | Replicating ICML papers end-to-end | arXiv:2504.01848 |
| Core | [BrowseComp](https://arxiv.org/abs/2504.12516) | Hard web-browsing retrieval | arXiv |
| Core | [GAIA](https://arxiv.org/abs/2311.12983) | General assistant reasoning and tool use | arXiv |
| Core | [FRAMES](https://arxiv.org/abs/2409.12941) | Multi-hop RAG factuality | arXiv |
| Core | [LAB-Bench](https://github.com/Future-House/LAB-Bench) | Biology research capabilities | arXiv:2407.10362 |
| Core | [ResearchBench](https://arxiv.org/abs/2503.21248) | Scientific discovery subtasks | arXiv |
| Core | [AutoResearchBench](https://github.com/CherYou/AutoResearchBench) | Complex scientific literature discovery | arXiv:2604.25256 |
| Core | [SGI-Bench](https://github.com/InternScience/SGI-Bench) | Scientific General Intelligence workflow tasks | repo |
| Core | [ResearchClawBench](https://github.com/InternScience/ResearchClawBench) | Re-discovery to new-discovery evaluation | repo |
| Core | [ResearchTown](https://github.com/ulab-uiuc/research-town) | Research-community lifecycle simulator | repo |
| Broad | [RE-Bench](https://github.com/METR/RE-Bench) | ML R&D agent performance vs human expert baselines | arXiv:2411.15114 |
| Broad | [MLAgentBench](https://github.com/snap-stanford/MLAgentBench) | Autonomous ML experimentation | arXiv:2310.03302 |
| Broad | [DiscoveryWorld](https://github.com/allenai/discoveryworld) | Scientific discovery in virtual environments | arXiv:2406.06769 |
| Broad | [SciCode](https://github.com/scicode-bench/SciCode) | Scientist-curated coding tasks requiring domain knowledge | arXiv:2407.13168 |
| Broad | [ScienceAgentBench](https://github.com/OSU-NLP-Group/ScienceAgentBench) | Data-driven scientific discovery by agents | arXiv:2410.05080 |
| Broad | [SUPER](https://arxiv.org/abs/2409.07440) | Setting up and executing ML/NLP research repositories | arXiv |
| Broad | [MLE-Dojo](https://github.com/MLE-Dojo/MLE-Dojo) | Gym-style RL environment for ML engineering agents | arXiv:2505.07782 |
| Broad | [EXP-Bench](https://github.com/Just-Curieous/Curie/tree/main/benchmark/exp_bench) | Full experiment completion from AI papers | arXiv:2505.24785 |
| Broad | [Aviary](https://github.com/Future-House/aviary) | Language-agent gym with scientific tasks | arXiv:2412.21154 |
| Broad | [HeurekaBench](https://github.com/mlbio-epfl/HeurekaBench) | Open-ended dataset-grounded scientific questions | arXiv:2601.01678 |
| Broad | [HindSight](https://arxiv.org/abs/2603.15164) | Time-split idea evaluation against future impact | arXiv |
| Broad | [MLReplicate](https://arxiv.org/abs/2605.16616) | ML reproducibility and manuscript generation | arXiv |

---

## Research-Adjacent Infrastructure

These are general frameworks or protocols commonly used to build research
automation systems. They are intentionally separated from the main system list.

| Status | Project | Role in Research Automation | Evidence |
|--------|---------|-----------------------------|----------|
| Infra | [LangGraph](https://github.com/langchain-ai/langgraph) | Stateful graph orchestration, durable execution, HITL loops | framework |
| Infra | [LangChain](https://github.com/langchain-ai/langchain) | Tool/retriever/component ecosystem for research pipelines | framework |
| Infra | [AutoGen](https://github.com/microsoft/autogen) | Multi-agent conversation framework | framework |
| Infra | [CrewAI](https://github.com/crewAIInc/crewAI) | Role-based agent crews for research / analyst / writer patterns | framework |
| Infra | [MetaGPT](https://github.com/FoundationAgents/MetaGPT) | Multi-agent organization framework with researcher/data roles | framework |
| Infra | [OpenManus](https://github.com/FoundationAgents/OpenManus) | General agent with web, code, file, and MCP tooling | framework |
| Infra | [CAMEL](https://github.com/camel-ai/camel) | Role-play multi-agent framework and research platform | framework |
| Infra | [OWL](https://github.com/camel-ai/owl) | General multi-agent task automation on CAMEL | framework |
| Infra | [smolagents](https://github.com/huggingface/smolagents) | Minimal code-first agent library with sandbox/tool support | framework |
| Infra | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | Official multi-agent SDK with MCP, handoffs, guardrails, tracing | framework |
| Infra | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | Enterprise multi-agent and tool orchestration | framework |
| Infra | [Haystack](https://github.com/deepset-ai/haystack) | Production RAG/document pipeline framework | framework |
| Infra | [LlamaIndex](https://github.com/run-llama/llama_index) | Document-first data framework and workflow abstraction | framework |
| Infra | [E2B](https://github.com/e2b-dev/E2B) | Secure cloud sandbox for AI-generated code execution | sandbox |
| Infra | [MCP Servers](https://github.com/modelcontextprotocol/servers) | Reference MCP servers and tool protocol ecosystem | protocol |

---

## Exclusions and Non-Tool Lists

The following were reviewed but intentionally not merged into the main curated
tables because they are lists, prompt packs, generic assistants, too narrow, or
not clearly research automation systems.

| Item | Reason |
|------|--------|
| `alvinreal/awesome-autoresearch` | Useful list, not a tool or system. |
| `WecoAI/awesome-autoresearch` | Useful list, not a tool or system. |
| `AI4Scientist/awesome-autoresearch` | Useful list, not a tool or system. |
| `InternScience/Awesome-Scientific-Skills` | Skills list rather than a runnable system. |
| `ahmetbersoz/chatgpt-prompts-for-academic-writing` | Prompt collection, not agentic automation. |
| `AutoLLM/ArxivDigest` | Narrow arXiv newsletter utility. |
| `taesiri/ArXivQA` | PDF QA utility; not broad research automation. |
| `hyperspaceai/agi` | Distributed AGI infrastructure, not research automation. |

## Not Found as Notable Standalone Repositories

These names were searched but no notable public standalone GitHub repository was
found during this pass: `arxie`, `claude-scholar`, `systematic-review-agent`,
`scholar-agent`, `paper-agent`, and `lit-review-agent`.

