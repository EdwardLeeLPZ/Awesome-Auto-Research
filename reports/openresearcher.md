# OpenResearcher

## Overview
- **Project:** OpenResearcher.
- **Repository:** https://github.com/TIGER-AI-Lab/OpenResearcher.
- **Paper:** https://arxiv.org/abs/2603.20278.
- **Type:** open long-horizon deep-research agent and training recipe.
- **Maintainer:** TIGER-AI-Lab.
- **Verified GitHub snapshot:** 758 stars, 74 forks, last updated 2026-05-24.
- **Model:** OpenResearcher-30B-A3B.
- **Dataset:** OpenResearcher trajectory dataset.
- **Claimed dataset scale:** 96K high-quality DeepResearch trajectories.
- **Claimed corpus scale:** about 11B tokens for local retrieval.
- **Primary benchmark claim:** 54.8% on BrowseComp-Plus.
- **Important ecosystem note:** README says the recipe was adopted by NVIDIA's Nemotron family of models.
- **Category:** Literature Review & Deep Research.
- **Best fit:** teams studying open deep-research training, trajectory synthesis, and reproducible evaluation.
- **Key distinction:** it releases model, data, training, and evaluation recipe rather than only a runnable agent wrapper.

## Architecture
- OpenResearcher is built around a trained agentic language model.
- The model is a 30B-A3B mixture architecture according to the README.
- The agent can use browser/search tools.
- The project includes a deployment path via vLLM.
- It includes a browser pool abstraction.
- It includes an OpenAI-compatible async generator wrapper.
- It includes local and API-backed search configurations.
- It supports BrowseComp-Plus with a local dense retrieval backend.
- It supports BrowseComp, GAIA, and xbench with Serper.
- Training uses a Megatron-LM branch.
- Evaluation logs are released on Hugging Face.
- The dataset, model, corpus, demo, and eval logs are linked from the README.
- The architecture separates model serving, search backend, task running, and evaluation.
- That separation makes the benchmark setup reproducible.
- It is closer to a research recipe than a turnkey productivity app.

## Core Workflow
- Users install dependencies with `uv`.
- Users install Java for the Tevatron search stack.
- Users run `setup.sh` to prepare benchmarks.
- Users deploy the OpenResearcher model with vLLM.
- Users create a browser/search backend.
- Users run a question through `deploy_agent.run_one`.
- The agent searches, browses, extracts evidence, and synthesizes an answer.
- For BrowseComp-Plus, a local dense search service is started.
- For GAIA or BrowseComp, Serper can provide web search.
- Runs are saved under result directories.
- Evaluation uses `eval.py`.
- Training a new OpenResearcher model uses the referenced Megatron-LM branch.
- The README gives quick commands for several benchmarks.
- The repo includes parameter documentation for script settings.
- The workflow is designed for controlled benchmark runs as much as for ad-hoc use.

## Key Features
- Fully open deep-research recipe.
- Open trajectory dataset.
- Open model weights on Hugging Face.
- Open evaluation framework.
- Local search option for BrowseComp-Plus.
- API search option for other benchmarks.
- vLLM deployment support.
- Benchmark support for BrowseComp-Plus.
- Benchmark support for BrowseComp.
- Benchmark support for GAIA text subset.
- Benchmark support for xbench-DeepResearch.
- Training recipe access through a Megatron-LM branch.
- Released evaluation logs.
- Hugging Face demo.
- Clear quick-start commands for evaluation scenarios.

## Technical Implementation
- The environment targets Python 3.12.
- The README uses `uv` for environment creation.
- Tevatron is installed for BrowseComp-Plus retrieval.
- `scripts/start_search_service.sh` starts local BM25 or dense search.
- `scripts/start_nemotron_servers.sh` starts vLLM servers.
- `run_agent.sh` runs benchmark tasks.
- `eval.py` evaluates result directories.
- The `BrowserPool` abstraction selects search backend.
- `OpenAIAsyncGenerator` wraps a local or OpenAI-compatible model server.
- The model serving path assumes multiple GPUs for default commands.
- BrowseComp-Plus dense search uses Qwen3 embedding indexes.
- The corpus and index are hosted on Hugging Face.
- The model is hosted under the OpenResearcher collection.
- The code can run with Serper when local search is not required.
- The implementation is benchmark-heavy and infrastructure-heavy.

## Evaluation & Benchmarks
- The README claims 54.8% accuracy on BrowseComp-Plus.
- The README compares against GPT-4.1.
- The README compares against Claude-Opus-4.
- The README compares against Gemini-2.5-Pro.
- The README compares against DeepSeek-R1.
- The README compares against Tongyi-DeepResearch.
- The project benchmarks on BrowseComp-Plus.
- It benchmarks on BrowseComp.
- It benchmarks on GAIA text.
- It benchmarks on xbench-DeepResearch.
- It releases evaluation logs.
- It provides commands for reproducible benchmark runs.
- BrowseComp-Plus is used to isolate retriever and agent effects.
- GAIA evaluates general tool-use reasoning.
- The benchmark emphasis makes OpenResearcher useful for comparing open deep-research agents.

## Strengths
- OpenResearcher releases more than a demo.
- The model, dataset, training recipe, and eval framework are all part of the package.
- This makes it unusually reproducible for a deep-research system.
- The dataset scale is meaningful for trajectory synthesis research.
- The local corpus reduces dependence on external search APIs.
- The benchmark scripts are explicit.
- The Hugging Face assets make reuse easier.
- The system is not locked to closed model APIs.
- It provides a concrete open baseline for deep research.
- It is relevant to training rather than only prompting.
- It gives researchers access to logs.
- It is useful for studying long-horizon agent behavior.
- It supports multiple benchmark families.
- It is more scientifically valuable than a thin web-search wrapper.
- The NVIDIA adoption note increases ecosystem relevance.

## Limitations
- The default serving commands assume substantial GPU resources.
- The model deployment path is heavier than web-only deep-research tools.
- Serper still requires an external API for some benchmarks.
- BrowseComp-Plus local retrieval setup is nontrivial.
- The README's headline results should be checked against the paper for exact protocol.
- The system is optimized for deep research, not experiment execution.
- It does not attempt full idea-to-paper scientific discovery.
- It may be harder for casual users than GPT Researcher or Open Deep Research.
- The model's performance depends on the quality of generated training trajectories.
- The local corpus can introduce coverage limitations.
- The evaluation suite may not capture citation quality in scientific writing.
- Tool-use behavior under non-benchmark settings remains an open question.
- The paper is new and ecosystem validation is still emerging.
- The project should be tracked as a flagship open research model, not a mature product.
- Hardware cost is the main adoption barrier.

## Related Work
- MiroThinker is another open deep-research agent family.
- Tongyi DeepResearch is a strong RL-trained long-horizon information-seeking system.
- CognitiveKernel-Pro explores SFT-trained deep-research agents.
- II-Researcher uses structured BAML functions and multi-provider search.
- Open Deep Research is a configurable LangGraph implementation.
- GPT Researcher is a production-oriented report generator.
- DeerFlow combines deep research with code execution.
- BrowseComp and BrowseComp-Plus are core benchmark references.
- GAIA is a broader tool-use benchmark.
- xbench-DeepResearch evaluates Chinese deep search.
- OpenResearcher is closest to systems focused on training open deep-research models.
- It complements rather than replaces literature RAG systems like PaperQA2.
- It is not a full scientific discovery loop like AI-Scientist.
- It can provide a model backbone for other research automation frameworks.
- It belongs in the Literature Review & Deep Research section.

## References
- GitHub repository: https://github.com/TIGER-AI-Lab/OpenResearcher.
- Paper: https://arxiv.org/abs/2603.20278.
- Hugging Face collection: https://huggingface.co/collections/TIGER-Lab/openresearcher.
- Dataset: https://huggingface.co/datasets/OpenResearcher/OpenResearcher-Dataset.
- Model: https://huggingface.co/OpenResearcher/OpenResearcher-30B-A3B.
- Corpus: https://huggingface.co/datasets/OpenResearcher/OpenResearcher-Corpus.
- Demo: https://huggingface.co/spaces/OpenResearcher/OpenResearcher.
- Evaluation logs: https://huggingface.co/datasets/OpenResearcher/OpenResearcher-Eval-Logs.
- BrowseComp-Plus: https://arxiv.org/abs/2508.06600.
- BrowseComp: https://arxiv.org/abs/2504.12516.
- GAIA: https://arxiv.org/abs/2311.12983.
- xbench: https://github.com/THUDM/xbench.
- Tevatron: https://github.com/texttron/tevatron.
- Megatron-LM training branch: linked from the repository README.
- Citation: Li et al., OpenResearcher: A Fully Open Pipeline for Long-Horizon Deep Research Trajectory Synthesis, 2026.

