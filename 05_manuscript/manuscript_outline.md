# Manuscript Outline (Provisional Working Draft)

**Working Title:** *"Evidence-Grounded Claim-Level Factuality Verification in Large Language Models: A Comprehensive Literature Survey"*  
*(Provisional title; do not change without documenting rationale in [RESEARCH_LOG.md](../RESEARCH_LOG.md).)*

> [!IMPORTANT]
> **Drafting Guardrail:** This outline organizes the planned survey based on our verified bibliography, research questions, and initial taxonomy. **Do not** draft final empirical claims, PRISMA numbers, or novelty conclusions until formal database searches, PRISMA screening, and full-text PDF verification are complete.  
> Existing template file [manuscript_v1.docx](./manuscript_v1.docx) is deliberately preserved untouched.

---

## Front Matter

- **Title:** Evidence-Grounded Claim-Level Factuality Verification in Large Language Models: A Comprehensive Literature Survey
- **Abstract (Planned):** Scope (2018–2026), PRISMA-guided review methodology *(counts TBD after screening)*, 7-stage pipeline synthesis, key taxonomic findings, comparative analysis, and open research gaps.
- **Keywords:** Large Language Models; Claim-Level Factuality Verification; Retrieval-Augmented Generation; Evidence Grounding; Citation Faithfulness; Uncertainty Quantification; Survey

---

## I. Introduction
- **1.1 Motivation & Failure Modes of LLM Outputs:** Incorrect claims, unsupported statements, contradictions, outdated facts, and fabricated/irrelevant citations (e.g., SourceCheckup medical citation findings).
- **1.2 Practical Case Motivation:** Brief motivating context from the Vishwas AI prototype failure modes (retrieval bottlenecks, temporal staleness, pipeline error compounding) — strictly framed as motivation, NOT literature comparison ([vishwas_ai_project_context.md](../01_research_planning/vishwas_ai_project_context.md)).
- **1.3 Positioning Against Existing Surveys:** Contrast scope with broad hallucination/factuality surveys—Ji et al. (2023) and Rahman et al. (2025/2026, *Hallucination to Truth*)—highlighting this survey's dedicated focus on the **claim-level evidence-verification pipeline**, retrieval/evidence quality, temporal validity, conflict handling, and abstention.
- **1.4 Research Questions & Contributions:** Present RQ1–RQ5 ([research_questions.md](../01_research_planning/research_questions.md)) and survey contributions.

## II. Background and Concepts
- **2.1 The Seven-Stage Evidence-Grounded Claim Verification Pipeline:** Claim extraction -> external retrieval -> evidence-claim verification -> evidence quality/credibility -> conflict & temporal handling -> uncertainty & abstention -> end-to-end reliability.
- **2.2 Core Conceptual Distinctions:** Formal definitions separating factual correctness, faithfulness to retrieved context (FRANQ, RAGTruth), citation correctness (SourceCheckup), evidence relevance vs. sufficiency (FaStFact, Cross-Benchmark AFC Robustness), source credibility, and temporal validity (HoH).
- **2.3 Evolution of Fact Verification Paradigms:** From closed-world Wikipedia benchmarks (FEVER, Lewis et al. RAG) and zero-resource consistency checks (SelfCheckGPT) to tool-augmented long-form claim evaluators (FActScore, FacTool, CRITIC, SAFE, VeriScore) and reliability/bias diagnostics (2025–2026).

## III. Review Methodology
- **3.1 Protocol & PRISMA 2020 Compliance:** Reference [review_protocol.md](../01_research_planning/review_protocol.md) and [search_strategy.md](../03_screening/search_strategy.md).
- **3.2 Search Sources, Query Families & Coverage Window (2018–2026):** Document exact queries and justified foundational pre-2018 exceptions (e.g., Guo et al., 2017).
- **3.3 Inclusion/Exclusion Criteria & Screening Flow:** Report PRISMA 2020 flow diagram and counts *(TBD once formal screening completes; see [prisma_flow.md](../03_screening/prisma_flow.md))*.
- **3.4 Data Extraction & Quality Appraisal:** 33-field comparison schema and verification status governance.

## IV. Literature Review and Taxonomy
Organized along the pipeline and cross-cutting taxonomy ([literature_taxonomy.md](../04_literature_analysis/literature_taxonomy.md)):

- **4.1 Claim Extraction and Decomposition (RQ1; Category A)**
  - Sentence-level vs. atomic-fact decomposition (FActScore, SAFE) vs. verifiable-claim filtering (VeriScore) vs. chunk-level extraction (FaStFact) vs. typed triplet/entity decomposition (FreeGuard, EAEV, HallDetect, SourceCheckup).
- **4.2 Evidence Retrieval and Ranking (RQ2; Category B)**
  - Fixed-corpus retrieval (FEVER, RAG) vs. web search APIs and tool routing (FacTool, CRITIC, SAFE, VeriScore) vs. full-page crawling (FaStFact) vs. confidence-gated adaptive retrieval (PCC); retrieval bottlenecks (Cross-Benchmark AFC Robustness) and ranking bias (CoBiT).
- **4.3 Evidence-Based Verification (RQ3; Category C)**
  - Compact NLI/alignment encoders (AlignScore, HallDetect) vs. LLM-as-judge / multi-agent verification (ChainPoll, SAFE, FaStFact) vs. graph reasoning (FreeGuard); evidence-dependence diagnostics and counterfactual supervision (FAE + REAL).
- **4.4 Evidence Quality, Credibility and Citation Faithfulness (RQ2, RQ3, RQ5; Categories D, E)**
  - Faithfulness vs. factuality decoupling (FRANQ, RAGTruth, SIRG, EAEV); citation existence vs. actual claim support (SourceCheckup / SourceCleanup; candidate D3 GopherCite); sparse explicit treatment of source credibility.
- **4.5 Conflicting Evidence and Temporal Validity (RQ2, RQ3, RQ5; Categories F, G)**
  - Verdict flip instability and position bias under conflicting evidence (Judgment Flip Risk); confirmation bias across RAG stages (CoBiT); outdated-document interference and dynamic benchmarking (HoH).
- **4.6 Uncertainty, Calibration and Abstention (RQ5; Category H)**
  - Calibration foundations (Guo et al., 2017; Kadavath et al., 2022; candidate D6 Geng et al., 2024); uncertainty-driven routing and faithfulness-conditioned UQ (PCC, FRANQ, FreeGuard); abstention support (`NotEnoughInfo` / `Unsupported` gaps).
- **4.7 Benchmarks, Evaluation Methodology and End-to-End Reliability (RQ4, RQ5; Categories I, J)**
  - Benchmark landscape (FEVER, TruthfulQA, HaluEval, RAGTruth, LongFact, FaStFact-Bench, FCBench, CoBiT, HoH, SourceCheckup); metrics (F1@K, AUROC, ECE, flip rate, RBM/CBR); computational cost & local/quantized hardware feasibility (HallDetect, FaStFact, PCC); error propagation.

## V. Critical Comparative Analysis
- Cross-paper synthesis tables generated from [comparison_matrix.xlsx](../04_literature_analysis/comparison_matrix.xlsx) *(only populated from full-text verified data)*:
  - Table 1: Pipeline stage coverage across included studies.
  - Table 2: Granularity, retrieval strategy, verdict schema, and abstention support.
  - Table 3: Handling of conflict, temporal validity, credibility, and uncertainty.
  - Table 4: Benchmark & metric comparison *(strictly separated by benchmark — never compare percentages across incompatible datasets)*.

## VI. Research Gaps and Future Directions
- Structured discussion of verified hypotheses from [research_gaps.md](../04_literature_analysis/research_gaps.md) (claim context preservation, evidence sufficiency, true evidence dependence, citation support, conflict resolution, credibility scoring, temporal currency, faithfulness-vs-truth decoupling, calibrated abstention, local/low-latency verification, auditability, and end-to-end error propagation).

## VII. Conclusion
- Summary of answers to RQ1–RQ5 *(to be written only after full-text synthesis)*.

## References
- Managed in [references.bib](./references.bib) and audited in [reference_verification.md](../06_validation/reference_verification.md).
