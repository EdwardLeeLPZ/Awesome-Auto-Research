# QUIT

## Overview
- **Project:** QUIT.
- **Full name:** Query · Understand · Implement · Tell.
- **Repository:** https://github.com/Mr-XcHan/QUIT.
- **Type:** human-in-the-loop autonomous research automation platform.
- **Primary language:** Python.
- **License:** Apache 2.0.
- **Created:** 2026.
- **Verified GitHub snapshot:** 72 stars, 8 forks, last pushed 2026-05-23.
- **Positioning:** transparent research assistant rather than a black-box autonomous scientist.
- **Scope:** paper search, evidence extraction, idea synthesis, experiment code, paper drafting, review.
- **Distinctive claim:** artifact-driven orchestration reduces long-context dependency.
- **Cost claim:** README reports roughly 10 RMB / 1.5 USD per manuscript with DeepSeek-V4-Pro.
- **Inclusion status:** early-stage but tracked because it has a complete state-machine design and was explicitly requested for review.
- **Best fit:** researchers who want a controllable pipeline with inspection and resume points.
- **Caution:** below the usual 100-star threshold, so it should be treated as early-stage.

## Architecture
- QUIT is organized around four named stages.
- The stages are Query, Understand, Implement, and Tell.
- A central orchestrator coordinates state transitions.
- The README describes the orchestrator as a state machine.
- The state machine coordinates specialized agents rather than one monolithic agent.
- `PlannerAgent` turns a topic into a validated `ResearchBrief`.
- `ResearchAgent` retrieves papers and synthesizes ideas.
- `BuilderAgent` turns selected ideas into code, runs experiments, and writes the paper.
- `ReviewerAgent` audits ideas, code quality, and paper drafts.
- Coordination happens through named files on disk.
- Agents do not rely on shared conversational memory across invocations.
- That choice makes runs traceable and resumable.
- The web UI exposes pipeline controls and artifacts.
- Past runs are saved under `Quit_v0_3/runs/<run_id>/`.
- Prompts and raw LLM responses are saved under `llm/` for reproducibility.

## Core Workflow
- The user starts with a research topic.
- Query searches papers, repositories, and local literature.
- Understand extracts evidence cards from retrieved materials.
- Understand clusters insights and proposes research ideas.
- Implement converts a selected idea into an experiment and paper contract.
- Implement generates runnable code and evaluates results.
- Tell drafts a paper from actual outputs.
- Tell runs paper review and revision.
- The system can run fully end-to-end.
- The system can also stop after any state.
- Users can inspect evidence cards before idea selection.
- Users can edit intermediate files before resuming.
- Users can rerun a state after changing artifacts.
- The artifact trail is the main control interface.
- The workflow is designed to avoid rerunning earlier states unnecessarily.

## Key Features
- Human-in-the-loop checkpoints at state boundaries.
- End-to-end mode for unattended runs.
- Artifact-driven state passing.
- Web UI for starting, stopping, browsing, editing, and resuming runs.
- Support for OpenAI-compatible endpoints.
- README lists supported providers including Anthropic, OpenAI, DeepSeek, local vLLM, and compatible APIs.
- Built-in `stop_after` runtime control.
- Experiment timeout configuration.
- Paper length configuration.
- Retrieval source configuration.
- Run browser for past sessions.
- Artifact panel for intermediate outputs.
- Generated LaTeX paper artifacts.
- Demo papers across offline RL, robotics, and 3D generation.
- Setup script reports missing LaTeX tools with install hints.

## Technical Implementation
- QUIT targets Python 3.11+.
- Installation uses `setup.sh`.
- The primary config is `Quit_v0_3/config.json`.
- The web UI server lives under `Quit_v0_3_web`.
- Runs produce structured JSON, JSONL, CSV, code, LaTeX, PDF, and trace files.
- `ResearchBrief.json` stores the validated research plan.
- `EvidenceCards.jsonl` stores structured paper evidence.
- `IdeaLibrary.jsonl` stores candidate ideas and evidence links.
- `BuildSpec.json` stores the experiment and paper contract.
- `code/src/*.py` stores generated code.
- `results/metrics.json` stores experiment metrics.
- `results/results_table.csv` stores method comparisons.
- `CodePerformanceEval.json` stores LLM assessment of method versus baselines.
- `paper_gene/main.tex` and `main.pdf` store manuscript output.
- `run_trace.json` records state transitions.
- The file-first design is the key technical abstraction.

## Evaluation & Benchmarks
- QUIT does not yet present a peer-reviewed benchmark paper.
- The README instead provides generated-paper showcases.
- The showcased domains include offline reinforcement learning.
- The showcased domains include robot V2G dispatch.
- The showcased domains include 3D pattern synthesis.
- The strongest empirical claim is cost, not benchmark accuracy.
- The cost claim depends on model choice and API pricing.
- The demo papers are useful qualitative evidence.
- They are not a substitute for external evaluation.
- A future benchmark should measure literature recall.
- A future benchmark should measure citation correctness.
- A future benchmark should measure experiment reproducibility.
- A future benchmark should measure novelty and paper quality.
- Comparison targets should include AI-Scientist, Agent Laboratory, AutoR, and AutoResearchClaw.
- The current maturity level is early but structurally meaningful.

## Strengths
- QUIT has a clear pipeline metaphor.
- The four-stage naming is easy to understand.
- The state-machine design is more auditable than pure chat loops.
- Artifact persistence makes human intervention practical.
- The run directory gives users a concrete debug surface.
- The web UI lowers adoption friction.
- End-to-end mode keeps it comparable with autonomous systems.
- Stop/resume support addresses long-running research workflows.
- Cost awareness is unusually explicit.
- Multiple LLM provider support avoids one-vendor lock-in.
- The system preserves researcher agency.
- It makes paper claims depend on generated outputs.
- It is a useful counterpoint to fully autonomous systems.
- The design aligns with reproducibility-first research assistance.
- It is a promising early-stage system to watch.

## Limitations
- The project is below the usual 100-star inclusion threshold.
- There is no peer-reviewed paper yet.
- There is no public benchmark leaderboard.
- Demo papers are not enough to establish research quality.
- The real quality depends heavily on model backend.
- The real quality depends heavily on retrieval quality.
- Fully automated manuscript generation can still produce weak research.
- Human-in-the-loop control reduces blind automation but also requires user expertise.
- LaTeX and experiment dependencies can be heavy for new users.
- The cost estimate may not generalize across topics or models.
- The artifact trail can become complex for long projects.
- No evidence yet shows robust performance across many scientific domains.
- No independent comparison with AI-Scientist-style systems is provided.
- Early-stage code may change rapidly.
- It should be presented as watchlist-plus rather than established infrastructure.

## Related Work
- AutoResearchClaw shares the end-to-end topic-to-paper ambition.
- AutoR shares the artifact-backed and human-centered framing.
- Agent Laboratory shares staged role-based research automation.
- AI-Scientist shares the idea-to-experiment-to-paper loop.
- PaperForge shares LaTeX-focused manuscript automation.
- SurveyX overlaps on paper/survey generation but is less experiment-oriented.
- InternAgent overlaps on long-horizon discovery and QA.
- OpenResearcher overlaps on deep research trajectories.
- GPT Researcher overlaps on retrieval and report generation.
- PaperQA2 overlaps on evidence-grounded scientific QA.
- AIDE overlaps on experiment/code iteration.
- QUIT is most distinctive where it combines state-machine HITL control with manuscript generation.
- It should be compared against systems that preserve artifacts rather than against chat-only tools.
- It may become more important if it gains benchmark evidence.
- For now it is an early-stage design worth tracking.

## References
- GitHub repository: https://github.com/Mr-XcHan/QUIT.
- README: QUIT: A Human-in-the-Loop Platform for AI Research Automation.
- Architecture figure: `Figure/Agents.png` in the repository.
- Workflow figure: `Figure/workflow.png` in the repository.
- Setup script: `setup.sh`.
- Web UI entry: `Quit_v0_3_web/server.py`.
- Main config: `Quit_v0_3/config.json`.
- Run artifacts: `Quit_v0_3/runs/<run_id>/`.
- Demo paper: `Demos/offline_rl_rectified_flow.pdf`.
- Demo paper: `Demos/robot_v2g_dispatch.pdf`.
- Demo paper: `Demos/3d_pattern_synthesis.pdf`.
- License file: repository Apache 2.0 license.
- Related system: https://github.com/aiming-lab/AutoResearchClaw.
- Related system: https://github.com/AutoX-AI-Labs/AutoR.
- Related system: https://github.com/SamuelSchmidgall/AgentLaboratory.

