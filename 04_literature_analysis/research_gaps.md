# Initial Research Gaps (Working Hypotheses)

> [!WARNING]
> **Epistemic Status:** The 14 themes below are **working research gap hypotheses**, **not** established survey conclusions. Confirming or refuting each gap requires full-text inspection of included studies and completion of systematic database searches ([search_strategy.md](../03_screening/search_strategy.md)) to avoid falsely claiming "no prior work exists."

**Last updated:** 2026-12-10

---

## Hypothesis 1: Claim Extraction Completeness and Loss of Context
- **Hypothesis:** Decomposing complex LLM responses into standalone atomic claims risks dropping qualifiers, negation, coreference, temporal/numerical modifiers, or grouping subjective statements with checkable facts.
- **Supporting literature:** VeriScore (P08) shows prior decomposers mix non-verifiable claims; FaStFact (P21) argues sentence-level extraction introduces redundancy and inaccurate claim sets; FreeGuard (P27) explicitly retains contextual, temporal, and numerical modifiers in typed triplets.
- **Partially addressing literature:** FActScore (P03), SAFE (P07), VeriScore (P08), HallDetect (P28).
- **Challenging / contrasting literature:** Chunk-level extraction (FaStFact, P21) and entity-level alignment (EAEV, P25) mitigate decomposition brittleness in specific settings, though neither proves full semantic fidelity across arbitrary domains.
- **Unresolved:** Standardized evaluation of *decomposition fidelity* itself (missing vs. distorted vs. decontextualized claims) across heterogeneous open-ended tasks; requires full-text comparison of extraction error rates.

## Hypothesis 2: Retrieval Relevance vs. Evidence Sufficiency
- **Hypothesis:** Passing top-$k$ search snippets that are topically relevant does not ensure evidence *sufficiency* to establish or refute a claim, and noisy snippets can actively degrade verification.
- **Supporting literature:** Cross-Benchmark AFC Robustness (P24) shows gold evidence boosts accuracy by 14–22 points over retrieved evidence and noisy evidence hurts specialized domains; FaStFact (P21) explicitly targets short SERP snippet insufficiency.
- **Partially addressing literature:** FaStFact (P21, full-page crawling + selective passage retrieval), PCC (P18, tiered search escalation).
- **Challenging / contrasting literature:** On controlled datasets (e.g., FEVER P02), dense/sparse retrieval over clean Wikipedia indices performs strongly, masking open-web sufficiency failures.
- **Unresolved:** Quantitative separation between retrieval relevance metrics and verification-ready evidence sufficiency in open-web pipelines.

## Hypothesis 3: Whether Verifiers Genuinely Depend on Retrieved Evidence
- **Hypothesis:** LLM-based verifiers may achieve strong benchmark accuracy by relying on parametric memory rather than faithfully conditioning verdicts on retrieved evidence.
- **Supporting literature:** FAE + REAL (P23) directly demonstrates that strong accuracy coexists with weak evidence dependency in off-the-shelf LLMs when cited evidence is ablated.
- **Partially addressing literature:** FAE + REAL (P23, counterfactual supervision), SIRG (P20, internal context-to-output attribution graphs), FRANQ (P22, conditioning UQ on faithfulness).
- **Challenging / contrasting literature:** Compact NLI encoders trained strictly on premise-hypothesis pairs (AlignScore P17, HallDetect P28) cannot easily leak parametric world knowledge, though they face domain-shift limits.
- **Unresolved:** How to enforce strict evidence dependence in black-box API or quantized local LLMs without fine-tuning (REAL requires training).

## Hypothesis 4: Citation Existence vs. Actual Claim Support
- **Hypothesis:** Retrieving or attaching a real, topically related URL/citation does not guarantee that the cited document actually supports the generated statement.
- **Supporting literature:** SourceCheckup (P31) reports 50%–90% of medical LLM responses were not fully supported by their cited sources, and even GPT-4o with web search/RAG left ~30% of statements unsupported; GopherCite (candidate D3) also noted cited quotes can support misleading claims on TruthfulQA.
- **Partially addressing literature:** SourceCheckup / SourceCleanup (P31), RARR (candidate D1), GopherCite (candidate D3).
- **Challenging / contrasting literature:** RAGTruth (P12) and HallDetect (P28) achieve reasonable span-level detection in fixed-context settings, which may understate open-web citation failure rates.
- **Unresolved:** Generalization of automated citation auditing beyond medical QA (P31) to multi-hop, paywalled, or dynamic web sources.

## Hypothesis 5: Conflicting Evidence and Verdict Instability
- **Hypothesis:** When retrieved passages contain mixed supporting and refuting evidence, LLM verifiers exhibit high verdict flip rates, ordering/position bias, and confirmation bias.
- **Supporting literature:** Judgment Flip Risk (P26) reports 3.3%–22.2% flips with 1 refuting vs. 3 supporting passages on FEVER and >60% (FEVER) / >90% (SciFact) flips under full conflict, plus late-position bias; CoBiT (P29) documents confirmation bias amplification across RAG re-ranking and generation.
- **Partially addressing literature:** Judgment Flip Risk (P26, stance-grouped prompting), FreeGuard (P27, bidirectional verification).
- **Challenging / contrasting literature:** Standard CoT prompting reduces flips under full conflict in P26, though it was unreliable under mixed conflict.
- **Unresolved:** Unified handling of genuine real-world source disagreement (producing calibrated uncertainty or abstention rather than forcing binary True/False).

## Hypothesis 6: Source Credibility and Evidence Quality
- **Hypothesis:** Most claim-verification pipelines treat all retrieved web passages or documents equally, lacking principled source credibility, authority, or evidence-quality scoring.
- **Supporting literature:** Provisional matrix (`Comparison_Matrix_31`) shows almost none of P01–P29 explicitly model publisher credibility (relying on Wikipedia or unranked web snippets).
- **Partially addressing literature:** HoH (P30) distinguishes relevant vs. outdated vs. distracting evidence; SourceCheckup (P31) audits medical reference support.
- **Challenging / contrasting literature:** Corpus-restricted benchmarks (FEVER P02, SciFact in P24/P29) sidestep credibility by assuming curated Wikipedia or scientific abstracts; broader IR/credibility literature outside our initial 31-work pool must be searched via PRISMA.
- **Unresolved:** Integration of source-credibility priors with semantic entailment without introducing ideological or domain bias.

## Hypothesis 7: Outdated Evidence and Temporal Validity
- **Hypothesis:** Static benchmarks and web search indices retain stale documents that corrupt verification of time-sensitive claims even when current evidence is also retrieved.
- **Supporting literature:** HoH (P30) demonstrates across 96,124 QA pairs and 219,463 monthly updated documents that outdated evidence substantially reduces RAG accuracy even alongside current evidence; aligns with Vishwas AI's internal failure observation.
- **Partially addressing literature:** HoH (P30) provides dynamic benchmarking; FreeGuard (P27) preserves temporal modifiers in claim triplets.
- **Challenging / contrasting literature:** Confidence-gated methods that skip retrieval (PCC P18, FaStFact pre-verification P21) risk relying on stale parametric weights unless temporal sensitivity is explicitly detected.
- **Unresolved:** Timestamp-aware evidence ranking, temporal contradiction resolution, and expiration-aware caching in claim verifiers.

## Hypothesis 8: Distinguishing Factual Truth from Faithfulness to Retrieved Context
- **Hypothesis:** Conflating objective factual correctness with faithfulness to retrieved passages causes systematic mislabeling when retrieved passages are incomplete, biased, or wrong.
- **Supporting literature:** FRANQ (P22) explicitly demonstrates this conflation and introduces faithfulness-conditioned UQ; ChainPoll (P13) separates Adherence from Correctness; Ji et al. (P01) separates intrinsic vs. extrinsic hallucinations.
- **Partially addressing literature:** FRANQ (P22), ChainPoll (P13), RAGTruth (P12).
- **Challenging / contrasting literature:** Purely closed-corpus faithfulness evaluators (AlignScore P17, HallDetect P28, SIRG P20) intentionally scope to context consistency rather than world truth.
- **Unresolved:** Designing end-to-end 3-way+ verification taxonomies that cleanly separate *"false claim"*, *"true claim unsupported by poor retrieval"*, and *"faithful to flawed source"*.

## Hypothesis 9: Uncertainty Estimation and Appropriate Abstention
- **Hypothesis:** Few end-to-end claim verifiers produce well-calibrated claim-level uncertainty or abstain reliably (`Unsupported` / `NotEnoughInfo`) when evidence is ambiguous, conflicting, or absent.
- **Supporting literature:** Kadavath et al. (P14) and Guo et al. (P15) establish calibration challenges; PCC (P18) notes verbalized confidence is brittle; Judgment Flip Risk (P26) shows models flip under conflict instead of abstaining.
- **Partially addressing literature:** PCC (P18), FRANQ (P22), FEVER's `NotEnoughInfo` (P02), GopherCite's selective abstention (candidate D3).
- **Challenging / contrasting literature:** Binary evaluators (e.g., FActScore P03, SAFE P07) deliberately optimize precision/recall metrics rather than abstention calibration.
- **Unresolved:** Joint calibration of retrieval uncertainty + entailment uncertainty for principled abstention thresholds.

## Hypothesis 10: Entity, Numerical, and Date Verification
- **Hypothesis:** Coarse sentence/passage verification misses subtle entity swaps, numerical distortions, and date errors.
- **Supporting literature:** EAEV (P25) specifically targets entity-level RAG hallucinations missed by coarse detectors; FreeGuard (P27) explicitly attaches numerical and temporal modifiers to typed claim triplets.
- **Partially addressing literature:** EAEV (P25), FreeGuard (P27), RAGTruth span-level annotations (P12).
- **Challenging / contrasting literature:** Requires full-text error-breakdown comparison across P03, P07, P08, P28 before concluding magnitude.
- **Unresolved:** Standardized fine-grained error benchmarks isolating numerical, entity, and temporal mutations in open-web verification.

## Hypothesis 11: Domain Generalization and Benchmark Limitations
- **Hypothesis:** Verification systems tuned or evaluated on Wikipedia/general QA degrade sharply on specialized domains (e.g., climate, biomedical, scientific) and shift rankings across metrics.
- **Supporting literature:** Cross-Benchmark AFC Robustness (P24) shows top macro-F1 dropping from 0.70 (SciFact) to 0.31 (ClimateCheck) with unstable system rankings; SourceCheckup (P31) shows high failure rates in medical citations.
- **Partially addressing literature:** FCBench (P24), FaStFact-Bench (P21), VeriScore (P08).
- **Challenging / contrasting literature:** AlignScore (P17) reports strong transfer across 19 unseen consistency benchmarks (mostly closed-context rather than open-web retrieval).
- **Unresolved:** Bridging open-web retrieval robustness across specialized scientific, legal, medical, and current-events domains.

## Hypothesis 12: Latency, Computational Cost, and Local-Model Feasibility
- **Hypothesis:** Multi-step LLM decomposition, iterative web search, and LLM-as-a-judge verification incur prohibitive token/latency costs and perform unreliably on compact local models.
- **Supporting literature:** FaStFact (P21) and PCC (P18) explicitly motivate their methods via excessive time/token cost of SAFE-style pipelines; HallDetect (P28) specifically benchmarks under 4-bit quantized consumer-grade hardware; AlignScore (P17) shows 355M-parameter competitiveness.
- **Partially addressing literature:** AlignScore (P17), PCC (P18), SIRG (P20), FaStFact (P21), HallDetect (P28).
- **Challenging / contrasting literature:** Proprietary LLM-judge proponents (e.g., SAFE P07) report automated pipelines remain >20x cheaper than human annotation, even if costly for real-time local deployment.
- **Unresolved:** Direct accuracy-latency-cost Pareto comparisons between local quantized SLMs/NLI encoders and frontier LLM verifiers on identical open-web benchmarks.

## Hypothesis 13: Auditability and Evidence Traceability
- **Hypothesis:** Black-box scalar scores or LLM judge verdicts without claim-to-evidence span traceability impede human verification and clinical/high-stakes adoption.
- **Supporting literature:** HallDetect (P28) highlights lack of interpretable audit trails in embedding/generative baselines and outputs claim-to-span mappings; SourceCheckup (P31) audits statement-to-URL provenance.
- **Partially addressing literature:** HallDetect (P28), SourceCheckup (P31), GopherCite (candidate D3).
- **Challenging / contrasting literature:** Most decompose-then-verify pipelines store retrieved snippets, though they rarely standardize span-level justification or counterfactual sensitivity logs.
- **Unresolved:** Formal evaluation criteria for human-verifiable audit trails in multi-document verification.

## Hypothesis 14: Error Propagation Across Extraction, Retrieval, and Verification
- **Hypothesis:** Errors compound multiplicatively across claim extraction, evidence retrieval, and verdict classification, making end-to-end reliability far lower than isolated component benchmarks suggest.
- **Supporting literature:** Cross-Benchmark AFC Robustness (P24) isolates a 14–22 point retrieval bottleneck in retrieve-then-verify pipelines; CoBiT (P29) shows confirmation bias propagates and amplifies from retrieval through re-ranking to generation; Vishwas AI's internal benchmark (context only: 82.3% extraction -> 68.4% matched verification -> 56.3% end-to-end) motivates this hypothesis.
- **Partially addressing literature:** Cross-Benchmark AFC Robustness (P24), CoBiT (P29), FaStFact (P21), FreeGuard (P27).
- **Challenging / contrasting literature:** End-to-end ablation studies remain scarce because most benchmarks isolate either retrieval (BEIR-style) or verification with gold evidence.
- **Unresolved:** Standardized component-by-component error attribution protocols for full 3-stage open-web claim verification pipelines.
