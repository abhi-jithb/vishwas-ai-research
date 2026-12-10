# Bibliography Reconciliation

**Status:** Unresolved historical discrepancies documented (do NOT silently merge lists).  
**Last updated:** 2026-12-10

## 1. Purpose

Multiple overlapping and partially divergent paper lists exist across the Vishwas AI project's history. This document preserves every source list separately, documents exact overlap and duplicates, tracks publication-status uncertainties, and records unresolved items so nothing is silently overwritten or lost.

---

## 2. Summary of Source Lists

| Source List | Raw Count | Duplicates Within List | Overlap with Earlier Lists | Net New to Working Collection | Source Artifact in Repo? |
|---|---:|---:|---:|---:|---|
| **List A:** Original Vishwas AI presentation | 16 | 0 | — | 16 (P01–P16) | Not in repo (reconstructed from project notes) |
| **List B:** Four uploaded batches | 16 | 2 (FRANQ, FAE + REAL uploaded twice) | 1 (RAGTruth in List A) | 13 (P17–P29) | Not in repo (batch summaries from ChatGPT sessions) |
| **List C:** Two full-text papers reviewed in ChatGPT | 2 | 0 | 0 | 2 (P30–P31) | PDFs not yet in repo |
| **Provisional Working Collection (A ∪ B ∪ C)** | **31** | **2 removed** | **1 deduplicated** | **31 total** | Master matrix: [comparison_matrix.xlsx](../04_literature_analysis/comparison_matrix.xlsx) |
| **List D:** `Vishwas_AI_Literature_Review_15_Papers.pdf` | 15 | 0 | 9 (8 in List A, 1 in List B) | 6 candidate additions (not yet merged) | PDF not in repo |
| **List E:** Recalled original 18-work collection | ~18 (recalled) | Unknown | Unknown | Unknown | Source list not yet located |

> [!WARNING]
> **31** is the current provisional working collection count (List A + net-new List B + List C). It is **not** a final PRISMA-screened eligible study count, and it excludes the 6 unique entries from List D and any unrecovered entries from List E until formal screening and reconciliation occur.

---

## 3. List A — Original Vishwas AI Presentation (16 Entries)

| ID | Short Name | Citation in Presentation | Verified Publication Status / Notes |
|---|---|---|---|
| P01 | Hallucination Survey (Ji et al.) | Ji et al. (2023) — Survey of Hallucination in Natural Language Generation | Peer-reviewed journal survey (*ACM Computing Surveys*, 55(12), Article 248, DOI: `10.1145/3571730`). Also in List D? No. |
| P02 | FEVER | Thorne et al. (2018) — FEVER: a Large-Scale Dataset for Fact Extraction and Verification | Peer-reviewed conference paper (*NAACL-HLT 2018*, DOI: `10.18653/v1/N18-1074`). |
| P03 | FActScore | Min et al. (2023) — FActScore: Fine-Grained Atomic Evaluation of Factual Precision in Long Form Text Generation | Peer-reviewed conference paper (*EMNLP 2023*, DOI: `10.18653/v1/2023.emnlp-main.741`). **Also in List D.** |
| P04 | SelfCheckGPT | Manakul et al. (2023) — SelfCheckGPT: Zero-Resource Black-Box Hallucination Detection for Generative Large Language Models | Peer-reviewed conference paper (*EMNLP 2023*, DOI: `10.18653/v1/2023.emnlp-main.557`). **Also in List D.** |
| P05 | FacTool | Chern et al. (2023) — FacTool: Factuality Detection in Generative AI | Preprint (`arXiv:2307.13528`); verify whether later peer-reviewed. **Also in List D.** |
| P06 | CRITIC | Gou et al. (2024) — CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing | Peer-reviewed conference paper (*ICLR 2024*). |
| P07 | SAFE / LongFact | Wei et al. (2024) — SAFE / LongFact: Long-Form Factuality in Large Language Models | Peer-reviewed conference paper (*NeurIPS 2024*, `arXiv:2403.18802`). **Also in List D.** |
| P08 | VeriScore | Song et al. (2024) — VeriScore: Evaluating the Factuality of Verifiable Claims in Long-Form Text Generation | Peer-reviewed conference findings (*Findings of EMNLP 2024*, DOI: `10.18653/v1/2024.findings-emnlp.552`). |
| P09 | RAG | Lewis et al. (2020) — Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks | Peer-reviewed conference paper (*NeurIPS 2020*, vol. 33, pp. 9459–9474). |
| P10 | TruthfulQA | Lin et al. (2022) — TruthfulQA | Peer-reviewed conference paper (*ACL 2022*, DOI: `10.18653/v1/2022.acl-long.229`). **Also in List D.** |
| P11 | HaluEval | Li et al. (2023) — HaluEval | Peer-reviewed conference paper (*EMNLP 2023*, DOI: `10.18653/v1/2023.emnlp-main.397`). **Also in List D.** |
| P12 | RAGTruth | Niu et al. (2024) — RAGTruth | Peer-reviewed conference paper (*ACL 2024*, DOI: `10.18653/v1/2024.acl-long.585`). **Also in List B (duplicate across A & B) and List D.** |
| P13 | ChainPoll | Friel and Sanyal (2023) — ChainPoll | Preprint (`arXiv:2310.18344`); verify whether later peer-reviewed. **Also in List D.** |
| P14 | Mostly Know | Kadavath et al. (2022) — Language Models (Mostly) Know What They Know | Preprint (`arXiv:2207.05221`); verify peer-review status. |
| P15 | Network Calibration | Guo et al. (2017) — On Calibration of Modern Neural Networks | Peer-reviewed conference paper (*ICML 2017*, PMLR 70:1321–1330). Note: Pre-2018 foundational calibration reference. |
| P16 | J-Space | Anthropic (July 2026) — J-Space | **NON-TRADITIONAL / UNVERIFIED FOR SURVEY INCLUSION:** Published July 6, 2026 as Anthropic's Transformer Circuits Thread article *"Verbalizable Representations Form a Global Workspace in Language Models"*. Not a conventional peer-reviewed paper; mechanistically focused on interpretability rather than external evidence-grounded verification. Requires inclusion/exclusion decision. |

---

## 4. List B — Four Uploaded Batches (16 Uploads -> 14 Unique -> 13 New)

### Accounting of Batch Uploads & Duplicates

- **Total uploaded items across four batches:** 16 items (including duplicate uploads).
- **Within-batch duplicate uploads excluded from count:**
  1. `FRANQ` (uploaded twice) -> kept once as **P22**.
  2. `FAE + REAL` (uploaded twice) -> kept once as **P23**.
- **Cross-list overlap with List A:**
  - `RAGTruth` (Niu et al., 2024) appeared in the uploaded batches and was already **P12** in List A -> counted once (not duplicated).
- **Net-new entries added to working collection (P17–P29):**

| ID | Short Name | Working Entry | Venue / Status (Checked Against Official Records) |
|---|---|---|---|
| P17 | AlignScore | Zha et al. (2023) — Evaluating Factual Consistency with a Unified Alignment Function | *ACL 2023* (`10.18653/v1/2023.acl-long.634`). **Also in List D.** |
| P18 | PCC | Wang et al. (2026) — Fact-Checking with Large Language Models via Probabilistic Certainty and Consistency | Preprint (`arXiv:2601.02574`, Jan 2026); verify peer-review status. |
| P19 | Hallucination to Truth | Rahman et al. (2025/2026) — Hallucination to Truth: A Review of Fact-Checking and Factuality Evaluation in Large Language Models | Preprint `arXiv:2508.03860` (2025); published in *Artificial Intelligence Review* 59:70 (2026, `10.1007/s10462-025-11454-w`). |
| P20 | SIRG | Hu et al. (2026) — Detecting Hallucinations in Retrieval-Augmented Generation via Semantic-level Internal Reasoning Graph | *Findings of ACL 2026* (`2026.findings-acl.1385`). |
| P21 | FaStFact | Wan et al. (2025) — FaStFact: Faster, Stronger Long-Form Factuality Evaluations in LLMs | *Findings of EMNLP 2025* (`2025.findings-emnlp.1295`). |
| P22 | FRANQ | Fadeeva et al. (2026) — Faithfulness-Aware Uncertainty Quantification for Fact-Checking the Output of Retrieval-Augmented Generation | *Findings of ACL 2026* (`2026.findings-acl.338`). *(Uploaded twice in batches.)* |
| P23 | FAE + REAL | Deng et al. (2026) — Evaluating and Improving Evidence-Grounded Fact-Checking in LLMs via Multi-Round Evidence Ablation | Accepted at *CIKM 2026* / University of Sheffield preprint; exact DOI/arXiv ID requires verification. *(Uploaded twice in batches.)* |
| P24 | Cross-Benchmark AFC Robustness | Usmanova et al. (2026) — How Robust Are Automated Fact-Checking Systems? A Cross-Benchmark Evaluation | *EMNLP 2026* (`2026.emnlp-main.1915`). |
| P25 | EAEV | Jia et al. (2026) — Evidence-Aligned Entity Verification for Hallucination Detection in Retrieval-Augmented Generation | *Findings of ACL 2026* (`2026.findings-acl.1477`). |
| P26 | Judgment Flip Risk | Roh & Bae (2026) — Diagnosing Judgment Flip Risk of Large Language Models in Fact Verification Under Conflicting Evidence | *ETRI Journal*, Vol. 48, No. 5, pp. 838–851 (Oct 2026, `10.4218/etrij.2026-0242`). |
| P27 | FreeGuard | Wang & Zhao (2026) — Claim-Level Graph Reasoning for Training-Free LLM Hallucination Mitigation | *Discover Computing*, Vol. 29, Article 713 (2026, `10.1007/s10791-026-10667-z`). |
| P28 | HallDetect | Oukelmoun et al. (2026) — Decomposed Entailment for Factuality Checking and Hallucination Detection | *INLG 2026* / `arXiv:2608.05823`. |
| P29 | CoBiT | Wan et al. (2026) — Retrieving Facts or Reinforcing Beliefs? Towards Understanding Confirmation Bias in RAG Systems for Scientific Claim Verification | *EMNLP 2026* (`2026.emnlp-main.44`). |

---

## 5. List C — Two Full-Text Papers Reviewed in ChatGPT Sessions

| ID | Short Name | Citation | Verification Status & Notes |
|---|---|---|---|
| P30 | HoH | Ouyang et al. (2025) — HoH: A Dynamic Benchmark for Evaluating the Impact of Outdated Information on Retrieval-Augmented Generation | *ACL 2025*, pp. 6036–6063, DOI: `10.18653/v1/2025.acl-long.301` (`arXiv:2503.04800`). Reviewed as full-text PDF in ChatGPT session; **source PDF not yet committed to repo**. |
| P31 | SourceCheckup | Wu et al. (2025) — An automated framework for assessing how well LLMs cite relevant medical references | *Nature Communications*, 16:3615, DOI: `10.1038/s41467-025-58551-6`. Reviewed as full-text PDF in ChatGPT session; **source PDF not yet committed to repo**. |

---

## 6. List D — `Vishwas_AI_Literature_Review_15_Papers.pdf` (15 Entries)

This historical PDF (not yet uploaded to the repository) contains 15 papers that **do not match** List A (16 entries). Below is the reconciliation against the 31-work provisional collection:

### A. Overlapping Entries (9 of 15)

| # | Entry in 15-Paper PDF | Match in 31-Work Collection |
|---|---|---|
| 1 | SelfCheckGPT (Manakul et al., 2023) | P04 (List A) |
| 2 | FActScore (Min et al., 2023) | P03 (List A) |
| 3 | RAGTruth (Niu et al., 2024) | P12 (List A & List B) |
| 4 | HaluEval (Li et al., 2023) | P11 (List A) |
| 5 | ChainPoll (Friel & Sanyal, 2023) | P13 (List A) |
| 6 | FacTool (Chern et al., 2023) | P05 (List A) |
| 7 | AlignScore (Zha et al., 2023) | P17 (List B) |
| 8 | SAFE / LongFact (Wei et al., 2024) | P07 (List A) |
| 9 | TruthfulQA (Lin et al., 2022) | P10 (List A) |

### B. Entries Unique to the 15-Paper PDF (6 of 15 — Not Yet in P01–P31)

| # | Entry in 15-Paper PDF | Verified Bibliographic Identity | Relevance / Screening Note |
|---|---|---|---|
| D1 | **RARR** | Gao et al. (2023) — *RARR: Researching and Revising What Language Models Say, Using Language Models*. *ACL 2023*, `10.18653/v1/2023.acl-long.910` (`arXiv:2210.08726`). | Highly relevant to post-hoc evidence retrieval & claim revision; strong candidate for inclusion after formal screening. |
| D2 | **Self-RAG** | Asai et al. (2024) — *Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection*. *ICLR 2024* (`arXiv:2310.11511`). | Highly relevant to on-demand retrieval and support/relevance self-critique. |
| D3 | **GopherCite** | Menick et al. (2022) — *Teaching language models to support answers with verified quotes*. Preprint (`arXiv:2203.11147`). | Relevant to quote-backed citation faithfulness and abstention. |
| D4 | **TRUE** | Honovich et al. (2022) — *TRUE: Re-evaluating Factual Consistency Evaluation*. *NAACL 2022*, `10.18653/v1/2022.naacl-main.287`. | Relevant to factual consistency evaluation meta-benchmarks. |
| D5 | **G-Eval** | Liu et al. (2023) — *G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment*. *EMNLP 2023*, `10.18653/v1/2023.emnlp-main.153`. | General NLG LLM-as-a-judge evaluation; assess inclusion scope carefully. |
| D6 | **Confidence Estimation & Calibration Survey (2024)** | Geng et al. (2024) — *A Survey of Confidence Estimation and Calibration in Large Language Models*. *NAACL 2024*, `10.18653/v1/2024.naacl-long.366` (`arXiv:2311.08298`). | Secondary survey relevant to RQ5 / uncertainty & calibration background. |

---

## 7. List E — Recalled 18-Work Original Collection (Unresolved)

- **User recollection:** An original collection of **18 works** was previously compiled.
- **Discrepancy:** Neither List A (16 entries) nor List D (15 entries) equals 18. Possible explanations include:
  1. List A (16) plus 2 early additions (or 2 removed items) constituted an 18-item draft.
  2. List D (15) plus 3 items not printed in the PDF constituted 18.
  3. An earlier presentation/spreadsheet not yet in this repository holds the 18-item list.
- **Action required:** Locate the original 18-work file/slides and `Vishwas_AI_Literature_Review_15_Papers.pdf`, upload them to `02_paper_collection/`, and reconcile every entry before finalizing the screening pool.

---

## 8. Summary of Unresolved Items

1. **Missing source files:** PDFs for P01–P31 (including full-text PDFs for P30 HoH and P31 SourceCheckup) and `Vishwas_AI_Literature_Review_15_Papers.pdf` are absent from the repository.
2. **Unlocated 18-work list:** Needs user confirmation or source artifact upload.
3. **Decision on List D's 6 unique works:** RARR, Self-RAG, GopherCite, TRUE, G-Eval, and Geng et al. (2024) remain documented separately here and in [references.bib](../05_manuscript/references.bib) (clearly tagged) pending formal screening, rather than silently altering the provisional 31-work count.
4. **Eligibility review of P16 (J-Space):** Non-peer-reviewed interpretability article (`transformer-circuits.pub`, July 2026); likely outside core evidence-grounded verification scope unless explicitly justified as background/mechanistic context.
5. **Preprint verification:** Check whether P05 (FacTool), P13 (ChainPoll), P14 (Kadavath et al.), P18 (PCC), and D3 (GopherCite) have subsequent peer-reviewed versions, and confirm exact publication/DOI metadata for P23 (FAE + REAL).
