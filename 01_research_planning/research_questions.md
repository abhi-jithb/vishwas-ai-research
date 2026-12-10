# Research Questions

**Working Survey Title:** *"Evidence-Grounded Claim-Level Factuality Verification in Large Language Models: A Comprehensive Literature Survey"*

> [!NOTE]
> Preserve these five working research questions. Do not alter their wording or scope without documenting the reason in [RESEARCH_LOG.md](../RESEARCH_LOG.md).

---

## Core Research Questions

### RQ1. Claim Extraction & Decomposition
**How are factual claims extracted and decomposed from LLM-generated responses?**

- Focus areas: sentence- vs. chunk- vs. atomic-level extraction; preservation of coreference, temporal, and numerical modifiers; filtering verifiable vs. subjective/non-verifiable claims; extraction completeness vs. hallucinated/distorted decomposition.
- Key taxonomy link: Category A (Claim extraction and decomposition).

### RQ2. External Evidence Retrieval
**What techniques retrieve relevant external evidence for factual claims?**

- Focus areas: dense/sparse retrieval, web search APIs vs. full-page crawling, query generation and reformulation, confirmation bias in query framing, selective/adaptive retrieval routing, evidence ranking, and retrieval sufficiency vs. snippet noise.
- Key taxonomy link: Category B (Evidence retrieval and ranking), Category F, Category G.

### RQ3. Evidence-Based Verdict Determination
**How do existing systems determine whether claims are supported, contradicted or unsupported?**

- Focus areas: NLI/entailment encoders, LLM-as-a-judge prompting, graph reasoning, tool-interactive verification, entity-level alignment, citation verification, 2-way vs. 3-way verdict schemas, and whether verifiers genuinely rely on retrieved evidence rather than parametric memory.
- Key taxonomy link: Category C (Evidence-based claim verification), Category D, Category F.

### RQ4. Benchmarks, Datasets & Evaluation Metrics
**What datasets, benchmarks and evaluation metrics are used to assess evidence-grounded factuality verification?**

- Focus areas: static corpora (FEVER) vs. long-form open-domain benchmarks (LongFact, VeriScore, FaStFact-Bench) vs. RAG faithfulness corpora (RAGTruth) vs. temporal/conflicting/bias diagnostics (HoH, CoBiT, Judgment Flip Risk, SourceCheckup); claim-level vs. response-level F1, calibration (ECE), AUROC, flip rate, and human agreement; cross-benchmark comparability pitfalls.
- Key taxonomy link: Category I (Benchmarks and evaluation methodology).

### RQ5. Technical Limitations & End-to-End Reliability
**What technical limitations and reliability challenges affect the end-to-end verification process?**

- Focus areas: error propagation across extraction -> retrieval -> verification; conflicting evidence and position bias; outdated/stale evidence interference; source credibility gaps; conflation of faithfulness and factual correctness; uncertainty calibration and abstention; domain generalization; computational/latency constraints on consumer/local hardware; auditability.
- Key taxonomy link: Categories E, F, G, H, J.
