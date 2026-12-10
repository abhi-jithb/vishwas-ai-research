# Literature Taxonomy (Initial Mapping)

**Last updated:** 2026-12-10  
**Scope:** Provisional 31-work collection (`P01`–`P31`). Papers may belong to multiple categories; works that do not fit a category are not forced into it.

---

## Taxonomy Categories (A–J)

| Code | Category | Provisional Works Mapped (Multi-Label Allowed) | Notes |
|---|---|---|---|
| **A** | **Claim extraction and decomposition** | P03 (FActScore), P05 (FacTool), P07 (SAFE/LongFact), P08 (VeriScore), P21 (FaStFact), P25 (EAEV), P27 (FreeGuard), P28 (HallDetect), P31 (SourceCheckup) | Ranges from atomic facts & checkability filtering (VeriScore) to chunk-level extraction (FaStFact), typed triplets with modifiers (FreeGuard), entity alignment (EAEV), and statement parsing (SourceCheckup). |
| **B** | **Evidence retrieval and ranking** | P02 (FEVER), P05 (FacTool), P06 (CRITIC), P07 (SAFE), P09 (RAG — foundational), P18 (PCC), P21 (FaStFact), P24 (Cross-Benchmark AFC Robustness), P29 (CoBiT), P30 (HoH) | Covers dense/sparse retrieval, search APIs vs. full-page crawling (FaStFact), confidence-gated routing (PCC, FaStFact), ranking bias (CoBiT), retrieval bottlenecks (Cross-Benchmark AFC), and stale-corpus interference (HoH). |
| **C** | **Evidence-based claim verification** | P02 (FEVER), P03 (FActScore), P04 (SelfCheckGPT — contrast/no external evidence), P05 (FacTool), P06 (CRITIC), P07 (SAFE), P08 (VeriScore), P12 (RAGTruth), P13 (ChainPoll), P17 (AlignScore), P18 (PCC), P21 (FaStFact), P23 (FAE+REAL), P24 (Cross-Benchmark AFC Robustness), P27 (FreeGuard), P28 (HallDetect) | Spans NLI encoders (AlignScore, HallDetect), LLM-as-judge / multi-step agents (SAFE, ChainPoll, FaStFact), graph reasoning (FreeGuard), and counterfactual evidence-dependence training (FAE+REAL). |
| **D** | **Evidence alignment and citation faithfulness** | P12 (RAGTruth), P13 (ChainPoll), P17 (AlignScore), P20 (SIRG), P22 (FRANQ), P23 (FAE+REAL), P25 (EAEV), P28 (HallDetect), P31 (SourceCheckup) | Distinguishes context faithfulness/attribution from objective factual truth; includes internal semantic reasoning graphs (SIRG), entity alignment (EAEV), span audit trails (HallDetect), and medical citation auditing (SourceCheckup). |
| **E** | **Evidence credibility and source quality** | P30 (HoH — partial: outdated/distracting vs. relevant), P31 (SourceCheckup — partial: source-claim support audit) | **Sparse coverage in provisional pool:** Few works explicitly model publisher authority or source credibility scoring beyond corpus curation (Wikipedia/scientific) or temporal/support quality. Candidate for targeted PRISMA database search. |
| **F** | **Conflicting evidence and confirmation bias** | P26 (Judgment Flip Risk), P27 (FreeGuard), P29 (CoBiT), P30 (HoH) | Covers verdict flip vulnerability under mixed supporting/refuting passages (Judgment Flip Risk), bidirectional/counterfactual verification (FreeGuard), query/reranking confirmation bias (CoBiT), and current-vs.-outdated conflict (HoH). |
| **G** | **Temporal validity and outdated information** | P30 (HoH), P27 (FreeGuard — partial: preserves temporal modifiers in triplets) | **Severe coverage gap:** Only HoH directly benchmarks dynamic monthly updates and outdated-evidence interference in RAG. |
| **H** | **Uncertainty, calibration and abstention** | P04 (SelfCheckGPT), P13 (ChainPoll), P14 (Mostly Know — Kadavath et al.), P15 (Guo et al. — foundational calibration), P18 (PCC), P22 (FRANQ), P27 (FreeGuard) | Covers ECE/temperature scaling (Guo et al.), P(True)/P(IK) (Kadavath et al.), probabilistic certainty + consistency routing (PCC), faithfulness-conditioned UQ (FRANQ), and semantic-verbal mismatch (FreeGuard). |
| **I** | **Benchmarks and evaluation methodology** | P01 (Ji et al. — survey), P02 (FEVER), P03 (FActScore), P04 (SelfCheckGPT), P07 (SAFE/LongFact), P08 (VeriScore), P10 (TruthfulQA), P11 (HaluEval), P12 (RAGTruth), P13 (ChainPoll/RealHall), P17 (AlignScore), P19 (Hallucination to Truth — survey), P21 (FaStFact-Bench), P22 (FRANQ dataset), P24 (FCBench), P29 (CoBiT), P30 (HoH), P31 (SourceCheckup) | Encompasses static, long-form, RAG-span, bias, temporal, cross-domain, and citation-faithfulness benchmarks. |
| **J** | **End-to-end pipeline reliability and error propagation** | P01 (Ji et al. — background), P06 (CRITIC), P18 (PCC), P19 (Hallucination to Truth), P20 (SIRG), P21 (FaStFact), P23 (FAE+REAL), P24 (Cross-Benchmark AFC Robustness), P26 (Judgment Flip Risk), P27 (FreeGuard), P28 (HallDetect), P29 (CoBiT), P31 (SourceCheckup) | Studies pipeline bottlenecks (retrieval vs. verification in P24), confirmation bias amplification across stages (P29), evidence-dependence failure (P23), and efficiency/local-hardware feasibility (P28). |

## Entries Requiring Scope Decision (Not Forced into A–J)

- **P16 (`J-Space`, Anthropic, July 2026):** Mechanistic interpretability study (*Verbalizable Representations Form a Global Workspace in Language Models*) published on Transformer Circuits Thread. Does not perform external evidence retrieval or claim verification; requires explicit inclusion/exclusion decision during formal screening.

## Candidate Additions from `Vishwas_AI_Literature_Review_15_Papers.pdf` (Not Yet Merged)

If included after formal screening:
- **RARR (D1):** Categories B, C, D (post-hoc research & revision).
- **Self-RAG (D2):** Categories B, C, D (on-demand retrieval + support/relevance reflection).
- **GopherCite (D3):** Categories D, H (verified quote support + abstention).
- **TRUE (D4):** Category I (factual consistency meta-evaluation).
- **G-Eval (D5):** Category I (general LLM-as-a-judge NLG evaluation; check relevance scope).
- **Geng et al. (2024) (D6):** Category H (survey of confidence estimation & calibration).
