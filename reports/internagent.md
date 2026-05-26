# InternAgent

## Overview
- **Project:** InternAgent.
- **Current release:** InternAgent-1.5.
- **Repository:** https://github.com/InternScience/InternAgent.
- **Website:** https://discovery.intern-ai.org.cn.
- **Papers:** InternAgent 1.0 and InternAgent 1.5.
- **Type:** unified agentic framework for long-horizon autonomous scientific discovery.
- **Maintainer:** InternScience.
- **Verified GitHub snapshot:** 1,307 stars, 116 forks, last pushed 2026-05-07.
- **Original name:** NovelSeek, renamed to InternAgent.
- **Scope:** hypothesis generation, experiments, algorithm discovery, paper reproduction, and deep research QA.
- **Domains:** physical, biology, earth, and life science domains are claimed in the README.
- **Key release:** 2026-05-07 open-sourced InternAgent-1.5.
- **Category:** End-to-End Research Systems.
- **Best fit:** researchers evaluating closed-loop AI scientist frameworks.
- **Distinction:** combines discovery experiments and deep research QA in one framework.

## Architecture
- InternAgent exposes multiple modes.
- Discovery mode runs long-horizon research tasks.
- QA mode answers research questions through a deep-research pipeline.
- The master launcher unifies both modes.
- The framework contains task definitions under `tasks/`.
- Scientific paper reproduction tasks live under `sci_tasks/`.
- Configuration lives under `config/`.
- Results are saved under `results/`.
- Logs are saved under `logs/`.
- A memory module records experiment outcomes across sessions.
- The deep research module decomposes questions into subtasks.
- The deep research module gathers information from academic databases and the web.
- The deep research module synthesizes findings into answers or reports.
- Experiment backends can use Claude Code.
- MLEvolve is described as the solution optimization subsystem.
- ResearchClawBench provides scientific paper reproduction tasks.

## Core Workflow
- Users install the environment with Python 3.11.
- Users configure API keys in `.env`.
- For discovery, users run `launch_discovery.py`.
- The recommended toy task is `AutoDebug`.
- Discovery tasks contain prompts, baseline code, and launchers.
- The agent can generate ideas.
- It can skip idea generation and use existing ideas.
- It can run experiments.
- It can record outcomes.
- It can use memory to avoid repeated failures.
- For QA, users run `launch_qa.py`.
- QA mode accepts a direct research question.
- QA mode returns a synthesized answer.
- `launch.py` provides a unified interface.
- Scripts under `scripts/` provide ready-to-run examples.

## Key Features
- Long-horizon autonomous scientific discovery.
- Algorithm discovery tasks.
- Scientific paper reproduction tasks.
- Deep research question answering.
- Persistent memory module.
- Experiment outcome tracking.
- Ability to skip idea generation.
- Claude Code experiment backend support.
- Configuration-driven task execution.
- Open-source InternAgent-1.5 code.
- Public access to deep research capabilities.
- MLEvolve core implementation.
- ResearchClawBench integration.
- Multi-domain scientific task support.
- Hugging Face collection links.

## Technical Implementation
- Installation uses Conda and `requirements.txt`.
- API keys are stored in `.env`.
- `launch_discovery.py` runs discovery experiments.
- `launch_qa.py` runs deep research QA.
- `launch.py` dispatches mode-specific workflows.
- `config/default_config.yaml` is the main starting point.
- `--task` selects a discovery task.
- `--exp_backend claudecode` selects Claude Code execution.
- `--skip_idea_generation` reuses existing idea files.
- `--idea_path` points to ideas JSON.
- `tasks/` contains algorithm discovery task resources.
- `sci_tasks/tasks/` contains scientific reproduction tasks.
- `docs/sci_tasks.md` documents paper reproduction mode.
- `docs/memory_module.md` documents persistent memory.
- `docs/deep_research.md` documents the deep research module.

## Evaluation & Benchmarks
- The README claims leading performance on GAIA.
- It claims performance on HLE.
- It claims performance on GPQA.
- It claims performance on FrontierScience.
- It states MLEvolve is the open-source method to achieve #1 on MLEBench.
- ResearchClawBench is used for scientific paper reproduction tasks.
- InternAgent 1.0 covers 12 scientific research tasks according to README history.
- InternAgent 1.5 adds algorithm discovery tasks.
- InternAgent 1.5 adds autonomous paper reproduction.
- InternAgent 1.5 adds memory.
- InternAgent 1.5 adds deep research.
- The system should be evaluated against AI-Scientist, RD-Agent, Agent Laboratory, and AutoResearchClaw.
- Reproduction tasks are especially important because they test real scientific execution.
- Deep research QA should be compared against OpenResearcher and MiroThinker.
- MLEBench claims should be checked against official leaderboard details when citing exact numbers.

## Strengths
- InternAgent has a broad scientific discovery framing.
- It is backed by a dedicated organization.
- It has multiple papers and technical reports.
- It includes both discovery and QA modes.
- The memory module addresses repeated-failure loops.
- The scientific paper reproduction mode is more concrete than pure ideation.
- The task structure makes experiments inspectable.
- The MLEvolve link gives a specialized optimization subsystem.
- It connects naturally to ResearchClawBench.
- It supports Claude Code as an experiment backend.
- The repo is active and above flagship star threshold.
- It is more comprehensive than a literature-only agent.
- It is more research-specific than general coding agents.
- It belongs in the top-level end-to-end section.
- It deserves close tracking as a major 2026 framework.

## Limitations
- The scope is very broad, which can make reproducibility complex.
- Several claims are in README/news form and need paper-level protocol checks.
- Claude Code backend support introduces external tool dependencies.
- Scientific tasks may require domain-specific datasets and environments.
- Paper reproduction is difficult to evaluate uniformly.
- Deep research QA and discovery experiments have different success criteria.
- Multi-domain claims require strong per-domain evidence.
- The framework may be harder to install than smaller systems.
- API key setup is required for common workflows.
- Memory modules can encode prior mistakes if not curated.
- Long-horizon runs may be expensive.
- Benchmark comparisons may not reflect real scientific novelty.
- The repo's rapid evolution can make reports stale quickly.
- Users should start with the toy task before serious runs.
- Independent third-party replications are still needed.

## Related Work
- AI-Scientist is the canonical end-to-end ML research automation baseline.
- AI-Scientist-v2 adds template-free tree search.
- RD-Agent targets research and development automation across domains.
- Agent Laboratory uses role-specialized agents.
- AutoResearchClaw targets topic-to-paper with OpenClaw integration.
- AutoR emphasizes human-centered artifact-backed runs.
- OpenResearcher focuses on deep research model training.
- MiroThinker focuses on long-horizon web research agents.
- ResearchClawBench evaluates re-discovery and new-discovery tasks.
- MLEBench evaluates ML engineering on Kaggle competitions.
- GAIA evaluates broader tool-use reasoning.
- InternAgent spans several of these categories.
- That breadth is powerful but makes classification tricky.
- In this repository it is best treated as End-to-End.
- Its deep research module can also be cross-referenced from literature systems.

## References
- GitHub repository: https://github.com/InternScience/InternAgent.
- Website: https://discovery.intern-ai.org.cn.
- InternAgent 1.0 paper: https://arxiv.org/abs/2505.16938.
- InternAgent 1.5 technical report: https://huggingface.co/papers/2602.08990.
- Hugging Face collection: https://huggingface.co/collections/InternScience/internagent.
- MLEvolve: https://github.com/InternScience/MLEvolve.
- ResearchClawBench: https://github.com/InternScience/ResearchClawBench.
- Documentation: `docs/sci_tasks.md`.
- Documentation: `docs/memory_module.md`.
- Documentation: `docs/deep_research.md`.
- Launch script: `launch_discovery.py`.
- Launch script: `launch_qa.py`.
- Master launcher: `launch.py`.
- README news: 2026-05-07 InternAgent-1.5 open-source release.
- README news: 2026-02-10 InternAgent-1.5 technical report release.

