# AutoResearchClaw

## Overview
- **Project:** AutoResearchClaw.
- **Repository:** https://github.com/aiming-lab/AutoResearchClaw.
- **Paper:** https://arxiv.org/abs/2605.20025.
- **Full paper title:** AutoResearchClaw: Self-Reinforcing Autonomous Research with Human-AI Collaboration.
- **Type:** fully autonomous and collaborative research pipeline from idea to paper.
- **Maintainer:** aiming-lab.
- **Verified GitHub snapshot:** 12,717 stars, 1,489 forks, last pushed 2026-05-22.
- **License:** MIT.
- **Primary language:** Python.
- **Release history:** v0.1.0 released 2026-03-15.
- **Major update:** v0.5.0 introduced domain-specialist experiment agents and ARC-Bench.
- **Slogan:** "Chat an Idea. Get a Paper."
- **Category:** End-to-End Research Systems.
- **Best fit:** users evaluating ambitious topic-to-paper autonomous research pipelines.
- **Key distinction:** 23-stage pipeline with self-reinforcing MetaClaw learning and OpenClaw integration.

## Architecture
- AutoResearchClaw is a 23-stage autonomous research pipeline.
- It can run as a standalone CLI.
- It can integrate with OpenClaw.
- It can be driven through ACP-compatible agents.
- Supported agent backends listed in README include Claude Code, Codex CLI, Copilot CLI, Gemini CLI, and Kimi CLI.
- The pipeline uses multi-agent debate in hypothesis generation.
- It uses multi-agent debate in result analysis.
- It uses multi-agent debate in peer review.
- It contains CodeAgent, BenchmarkAgent, and FigureAgent subsystems.
- The BenchmarkAgent uses a surveyor-selector-acquirer-validator style pipeline.
- A Sentinel Watchdog monitors quality.
- A VerifiedRegistry enforces ground-truth experiment data.
- MetaClaw optionally captures failures and converts them into reusable skills.
- OpenClaw can clone, install, configure, run, and return results.
- The architecture is explicitly designed around autonomous execution plus human co-pilot options.

## Core Workflow
- The user drops a research topic or idea.
- The pipeline searches literature through OpenAlex, Semantic Scholar, and arXiv.
- It screens papers by relevance.
- It extracts knowledge cards.
- It clusters findings.
- It identifies research gaps.
- It generates testable hypotheses.
- It selects or designs datasets and baselines.
- It runs hardware-aware sandbox experiments.
- It performs statistical analysis.
- It generates figures.
- It writes a paper draft.
- It verifies citations.
- It runs multi-agent peer review.
- It revises the paper toward conference templates.

## Key Features
- Fully autonomous topic-to-paper execution.
- Co-Pilot mode with six intervention modes.
- SmartPause for human input when useful.
- Multi-source literature search.
- Real BibTeX references from OpenAlex, Semantic Scholar, and arXiv.
- Four-layer citation verification.
- Conference-ready LaTeX for NeurIPS, ICLR, and ICML templates.
- Hardware-aware sandbox experiments.
- GPU, MPS, and CPU auto-detection.
- Docker sandbox support.
- Anti-fabrication guard through VerifiedRegistry.
- Experiment diagnosis and repair loop.
- Domain-specialist execution agents.
- OpenClaw messaging integration.
- ARC-Bench benchmark release.

## Technical Implementation
- The README describes a modular executor refactor.
- v0.2.0 introduced hardened Docker sandboxing.
- v0.2.0 added CodeAgent.
- v0.2.0 added BenchmarkAgent.
- v0.2.0 added FigureAgent.
- v0.3.0 added MetaClaw integration.
- v0.3.2 added ACP-compatible backend support.
- v0.3.2 added CLI-agent code generation backends.
- v0.3.2 added budget control and timeout management.
- v0.3.2 added `--resume` auto-detection.
- v0.5.0 added domain-specialist experiment agents.
- ColliderAgent supports high-energy physics workflows through Magnus cloud.
- Biology support includes COBRApy genome-scale metabolic modeling.
- Statistics support includes simulation-study agents.
- Generic Docker executor covers chemistry and materials.

## Evaluation & Benchmarks
- The README reports eight generated papers across eight domains.
- The domains include math.
- The domains include statistics.
- The domains include biology.
- The domains include computing.
- The domains include NLP.
- The domains include reinforcement learning.
- The domains include vision.
- The domains include robustness.
- v0.5.0 introduced ARC-Bench.
- ARC-Bench contains 55 open-ended autonomous research topics.
- ARC-Bench spans ML, HEP, quantum, biology, and statistics.
- Each ARC-Bench topic includes a manifest.
- Each manifest includes research question, conditions, metrics, and datasets.
- ARC-Bench includes graded scoring rubrics.
- The README also reports a MetaClaw robustness improvement of 18.3% in controlled experiments.

## Strengths
- AutoResearchClaw is one of the most complete end-to-end systems in the current ecosystem.
- It has strong GitHub traction for a 2026 research automation project.
- It directly addresses hallucinated references through citation verification.
- It directly addresses fabricated numbers through VerifiedRegistry.
- The OpenClaw interface makes it easy to launch from messaging platforms.
- The ACP-compatible backend design avoids single-agent lock-in.
- Co-Pilot mode acknowledges that full autonomy is not always desirable.
- Domain-specialist experiment agents broaden the scope beyond generic ML.
- ARC-Bench creates an evaluation target for open-ended autonomous research.
- MetaClaw introduces cross-run learning.
- The release history shows rapid iteration.
- The combination of paper writing, experiments, review, and verification is unusually broad.
- The system is valuable even if users only adopt its pipeline decomposition.
- It is a clear landmark candidate.
- It should be prominently listed in the end-to-end section.

## Limitations
- The system is very broad and therefore complex.
- Full runs may be expensive.
- Full runs may be slow.
- Domain-specialist executors add setup burden.
- Some claimed improvements require reading the paper for protocol details.
- Autonomous paper generation remains high-risk without human review.
- OpenClaw integration is useful but adds ecosystem dependency.
- ACP backend compatibility can make behavior vary by agent.
- Benchmark quality depends on ARC-Bench grading robustness.
- Generated papers still need human scientific validation.
- Multi-agent debate can increase cost.
- Citation verification reduces but does not eliminate source misuse.
- VerifiedRegistry depends on correct experiment logging.
- Fast release cadence can make documentation stale.
- It should be used as a research system, not as a guarantee of publishable science.

## Related Work
- AI-Scientist pioneered the modern idea-to-paper loop.
- AI-Scientist-v2 adds best-first tree search.
- RD-Agent automates research and development loops.
- Agent Laboratory uses role-specialized agents for research assistance.
- InternAgent provides a unified long-horizon discovery framework.
- AutoR emphasizes human direction and artifact-backed execution.
- QUIT emphasizes a state-machine human-in-the-loop pipeline.
- PaperForge emphasizes LaTeX writing and template migration.
- AIDE contributes tree-search style ML solution refinement.
- OpenHands and SWE-agent provide lower-level code execution agent baselines.
- PaperBench evaluates paper replication.
- ResearchClawBench evaluates re-discovery and new-discovery.
- ARC-Bench is AutoResearchClaw's own benchmark contribution.
- MetaClaw is related as a cross-run skill-learning layer.
- AutoResearchClaw is currently one of the strongest end-to-end additions.

## References
- GitHub repository: https://github.com/aiming-lab/AutoResearchClaw.
- Paper: https://arxiv.org/abs/2605.20025.
- Hugging Face ARC-Bench dataset: https://huggingface.co/datasets/AIMING-Lab-UNC/ARC-Bench.
- OpenClaw integration docs: repository README, OpenClaw Integration section.
- Domain integration guide: `docs/DOMAIN_INTEGRATION_GUIDE.md`.
- Showcase: `docs/showcase/SHOWCASE.md`.
- Release v0.1.0: 2026-03-15.
- Release v0.2.0: multi-agent subsystems and Docker sandbox.
- Release v0.3.0: MetaClaw integration.
- Release v0.3.2: ACP backend and anti-fabrication improvements.
- Release v0.5.0: domain agents and ARC-Bench.
- Related project: https://github.com/aiming-lab/MetaClaw.
- Related project: https://github.com/openclaw/openclaw.
- Related benchmark family: PaperBench.
- Related benchmark family: ResearchClawBench.

