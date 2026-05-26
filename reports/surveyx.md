# SurveyX

## Overview
- **Project:** SurveyX.
- **Repository:** https://github.com/IAAR-Shanghai/SurveyX.
- **Paper:** https://arxiv.org/abs/2502.14776.
- **Website:** https://surveyx.cn.
- **Type:** academic survey automation system.
- **Maintainer:** IAAR-Shanghai.
- **Verified GitHub snapshot:** 974 stars, 97 forks, last pushed 2026-01-12.
- **Primary role:** generate high-quality academic surveys from titles, keywords, and reference collections.
- **Open-source scope:** offline processing over user-provided Markdown references.
- **Full product scope:** hosted version with online search, crawling, semantic filtering, and multimodal parsing.
- **Best fit:** researchers drafting survey papers or structured literature reviews.
- **Output:** LaTeX sources and compiled survey PDF.
- **Important caveat:** the public repository is a simplified offline edition.
- **Research relevance:** bridges literature retrieval, outline generation, synthesis, and paper formatting.
- **Category:** Literature Review & Deep Research.

## Architecture
- SurveyX separates retrieval, outline generation, content generation, refinement, and LaTeX export.
- The open-source version starts from local Markdown references.
- The full hosted version includes paper database access.
- The full hosted version includes crawler infrastructure.
- The full hosted version includes keyword expansion.
- The full hosted version includes dual-layer semantic filtering.
- The full hosted version includes multimodal document parsing.
- The offline version expects references to be converted to `.md`.
- Results are saved under `outputs/<task_id>/`.
- Intermediate outlines are stored as JSON.
- LaTeX sources are stored under an output `latex/` directory.
- Temporary files are stored under `tmp/`.
- LLM configuration is centralized in `src/configs/config.py`.
- Embedding configuration is also part of the local config.
- The architecture is paper-generation oriented rather than experiment oriented.

## Core Workflow
- The user provides a survey title.
- The user provides keywords.
- The user prepares reference documents in Markdown format.
- The user runs `tasks/offline_run.py`.
- SurveyX creates a unique output folder.
- The pipeline generates an outline.
- The pipeline generates section content.
- The pipeline refines generated content.
- The pipeline generates LaTeX.
- The pipeline compiles a final survey PDF.
- The step-by-step workflow can be run manually.
- `03_gen_outlines.py` generates outlines.
- `04_gen_content.py` writes content.
- `05_post_refine.py` refines text.
- `06_gen_latex.py` emits LaTeX.
- The hosted service adds automated source acquisition before local synthesis.

## Key Features
- Survey-style paper generation.
- Title and keyword driven task creation.
- Offline mode for local reference folders.
- Web product for full retrieval-assisted generation.
- LaTeX output.
- PDF output.
- Example generated surveys across databases, NLP, complexity, networking, and energy.
- Support for custom LLM API endpoints.
- Support for separate embedding endpoints.
- Structured outline generation.
- Post-generation refinement.
- Academic citation with arXiv paper.
- Website-backed full version.
- Open-source simplified edition for reproducibility experiments.
- Clear disclaimer that generated content must be verified by users.

## Technical Implementation
- The repository is largely TeX and Python oriented.
- Requirements are installed with `pip install -r requirements.txt`.
- A LaTeX environment is required for PDF compilation.
- The README recommends `texlive-full`.
- The local workflow expects a single reference directory.
- The local workflow writes `survey.pdf`.
- The local workflow writes `outlines.json`.
- The local workflow writes a `latex/` folder.
- The main LLM URL, token, and model are configured in Python.
- The embedding model can be configured separately.
- The workflow scripts are under `tasks/workflow/`.
- The open-source version intentionally omits hosted retrieval components.
- That split is important for reproducibility claims.
- Users evaluating the repo should distinguish the offline code from the hosted service.
- The implementation is most useful as a survey-writing pipeline skeleton.

## Evaluation & Benchmarks
- SurveyX provides an arXiv paper.
- The README provides many example generated papers.
- The examples cover database systems.
- The examples cover NLP topics.
- The examples cover computational complexity.
- The examples cover networking.
- The examples cover energy storage topics.
- The public README does not expose a standard benchmark leaderboard.
- Quality evaluation likely depends on human assessment of survey correctness.
- Citation coverage and source faithfulness are key evaluation dimensions.
- Outline coherence is another important dimension.
- Full-version retrieval quality cannot be inferred from offline code alone.
- The offline version can be evaluated on fixed local reference sets.
- A fair benchmark should compare against STORM, GPT Researcher, PaperQA2, and OpenScholar.
- A fair benchmark should measure hallucinated citations.
- A fair benchmark should measure whether generated surveys preserve source claims.

## Strengths
- SurveyX targets a concrete research writing need.
- It directly supports long-form survey generation.
- The arXiv paper gives it stronger credibility than many prompt-only projects.
- The examples make the output format easy to inspect.
- LaTeX output is useful for academic workflows.
- Offline mode allows controlled local experiments.
- The website can provide richer retrieval than the public repo.
- The system exposes a clear task-stage breakdown.
- Users can run individual stages manually.
- The Markdown-reference requirement simplifies parsing.
- The project is actively visible in the auto-survey niche.
- The star count is comfortably above the 500-star flagship threshold.
- Its scope is narrower than full autonomous discovery, which can be a strength.
- It pairs well with evidence-focused tools like PaperQA2.
- It fills a gap between QA systems and full paper-generation agents.

## Limitations
- The open-source repository is not the full product.
- Offline mode lacks online paper search.
- Offline mode lacks crawler-based source acquisition.
- Offline mode lacks keyword expansion.
- Offline mode lacks dual-layer semantic filtering.
- Offline mode lacks multimodal parsing.
- Users must pre-convert references to Markdown.
- LaTeX setup can be heavy.
- Generated surveys still require human verification.
- The README does not provide a public benchmark table.
- The hosted service may be harder to reproduce independently.
- The system is mainly a writing/synthesis tool, not an experiment agent.
- It may struggle with domains where figures, equations, or tables are central.
- It should not be treated as a fully autonomous scientist.
- It should be categorized as literature automation rather than end-to-end discovery.

## Related Work
- STORM also generates long-form articles from scratch.
- Co-STORM adds collaborative article construction.
- GPT Researcher generates cited reports from web sources.
- OpenScholar focuses on scientific literature retrieval and answer grounding.
- PaperQA2 focuses on high-accuracy QA over scientific documents.
- Open Deep Research provides a configurable LangGraph deep-research reference.
- DeerFlow combines research and code execution.
- OpenResearcher focuses on training open deep-research agents.
- SurveyX is more explicitly survey-paper oriented than most of these.
- It is less experimental than AI-Scientist.
- It is more structured for academic writing than generic deep-research agents.
- It can serve as a front-end synthesis layer over curated paper sets.
- It should be evaluated with citation and source-faithfulness benchmarks.
- It belongs in the literature synthesis section.
- It warrants a report because of its arXiv paper and 900+ stars.

## References
- GitHub repository: https://github.com/IAAR-Shanghai/SurveyX.
- Paper: https://arxiv.org/abs/2502.14776.
- Website: https://surveyx.cn.
- Hugging Face paper page: https://huggingface.co/papers/2502.14776.
- README section: What is SurveyX?
- README section: Full Version vs. Offline Open Source Version.
- README section: How to Use the Offline Open Source Version.
- Offline command: `python tasks/offline_run.py`.
- Workflow script: `tasks/workflow/03_gen_outlines.py`.
- Workflow script: `tasks/workflow/04_gen_content.py`.
- Workflow script: `tasks/workflow/05_post_refine.py`.
- Workflow script: `tasks/workflow/06_gen_latex.py`.
- Output artifact: `survey.pdf`.
- Output artifact: `outlines.json`.
- Citation: Liang et al., SurveyX: Academic Survey Automation via Large Language Models, 2025.

