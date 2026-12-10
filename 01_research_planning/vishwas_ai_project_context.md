# Vishwas AI — Implementation Context (Separate from Survey Literature)

> [!IMPORTANT]
> **Scope Separation Rule:** This file documents the **Vishwas AI engineering prototype and internal benchmark** as project background and practical motivation. Its metrics are **project-specific experimental results** and must **NOT** be cited as literature-review findings or used to claim superiority over surveyed methods without controlled comparative experiments.

## 1. Purpose in the Survey Paper

Vishwas AI provides practical motivation and an illustrative failure-mode case study for the survey *"Evidence-Grounded Claim-Level Factuality Verification in Large Language Models: A Comprehensive Literature Survey."*

## 2. Known System Architecture

From the existing Vishwas AI project presentation:

- **Pipeline design:**
  1. Atomic claim extraction from LLM-generated responses.
  2. External evidence retrieval.
  3. Evidence-only claim verification.
  4. Three-way verdict schema: `Supported`, `Contradicted`, `Unsupported`.
  5. Transparent claim-level scoring.
- **Model & runtime stack:**
  - Local LLM inference via **Ollama** (`Qwen 2.5 7B`).
  - **SQLite** cache for retrieval/verification caching.
  - **FastAPI** backend interface.
  - **Retrieval fallback chain:** Tavily -> DuckDuckGo -> Wikipedia.

## 3. Internal Evaluation Benchmark & Observed Metrics

- **Benchmark:** Hand-labelled benchmark comprising **30 cases** and **96 gold claims**.
- **Reported metrics (from project presentation; internal evaluation only):**
  - Claim extraction recall: **82.3%**
  - Verification accuracy on matched claims: **68.4%**
  - End-to-end accuracy: **56.3%**
- **Failure-mode observations:**
  - **Retrieval failures** constituted the largest identified failure category.
  - **Outdated facts** were particularly difficult for the pipeline to resolve accurately.

## 4. How These Observations Motivate (Without Biasing) the Survey

- The drop from claim extraction recall (82.3%) to matched-claim verification accuracy (68.4%) to end-to-end accuracy (56.3%) illustrates **pipeline error propagation** (Section 1 / RQ5).
- Retrieval bottlenecks and temporal staleness observed in practice motivate systematic investigation of **evidence sufficiency**, **conflicting evidence**, and **temporal validity** across the academic literature (e.g., HoH, Cross-Benchmark AFC Robustness, CoBiT, Judgment Flip Risk).
- All comparative claims in the survey must be grounded strictly in published, verified peer-reviewed/preprint evidence from screened studies, not extrapolated from this 30-case internal benchmark.
