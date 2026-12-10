# Research Proposal

**Project:** Vishwas AI  
**Research Direction:** Evidence-Grounded Claim-Level Factuality Verification in Large Language Models  
**Working Survey Paper Title:** *"Evidence-Grounded Claim-Level Factuality Verification in Large Language Models: A Comprehensive Literature Survey"*  
*(Provisional title — do not modify without documenting the rationale in [RESEARCH_LOG.md](../RESEARCH_LOG.md).)*

---

## 1. Research Motivation

Large Language Models (LLMs) frequently produce fluent, authoritative responses that contain critical reliability failures:

- Incorrect factual claims.
- Unsupported statements.
- Internal or evidence-level contradictions.
- Outdated information presented as current fact.
- Incorrect, fabricated, or irrelevant citations.
- Claims that are not substantiated by the retrieved evidence they purport to cite.
- Verification errors induced by incomplete, noisy, or misleading retrieval.

While numerous methods address isolated pieces of this problem—such as atomic decomposition, passage retrieval, NLI-based entailment checking, uncertainty estimation, or citation auditing—the field lacks a unified synthesis focused on the **end-to-end claim-level evidence-verification pipeline** and its failure modes.

## 2. Core Pipeline Scope

The survey focuses on the seven-stage evidence-grounded claim-level verification pipeline:

1. Extract atomic, independently checkable claims from LLM-generated answers.
2. Retrieve relevant external evidence for each claim.
3. Evaluate whether the evidence supports, contradicts, or fails to establish the claim.
4. Assess the quality, relevance, and reliability of the evidence.
5. Handle conflicting evidence and outdated information.
6. Estimate uncertainty and determine when a verifier should abstain.
7. Evaluate the reliability of the complete verification pipeline.

## 3. Conceptual Distinctions Enforced Throughout the Survey

This survey strictly distinguishes among concepts that prior literature sometimes conflates:

| Concept | Definition in This Survey |
|---|---|
| **Factual correctness** | Whether a claim corresponds to objective reality in the world. |
| **Faithfulness to retrieved context** | Whether a generated claim is entailed/supported by the provided context passages (regardless of whether those passages are objectively true or current). |
| **Citation correctness** | Whether an attributed reference actually exists, is accessible, and substantiates the attached statement (e.g., SourceCheckup). |
| **Evidence relevance** | Whether retrieved passages are topically on-subject for the claim. |
| **Evidence sufficiency** | Whether retrieved passages contain enough complete information to decide a verdict rather than leaving ambiguity. |
| **Source credibility** | Trustworthiness, authority, and reliability of the evidence publisher/origin. |
| **Temporal validity** | Whether evidence remains valid at the time of evaluation vs. superseded by newer events or facts (e.g., HoH). |

## 4. Separation Between Survey Literature and Vishwas AI Prototype

- **Academic Survey:** Synthesizes peer-reviewed and clearly marked preprint literature following a transparent review protocol ([review_protocol.md](./review_protocol.md)).
- **Vishwas AI Project Context:** The prototype implementation (Ollama `Qwen 2.5 7B`, FastAPI, SQLite cache, Tavily/DuckDuckGo/Wikipedia fallback, 30-case / 96-claim benchmark) serves strictly as **motivation and practical context** documented separately in [vishwas_ai_project_context.md](./vishwas_ai_project_context.md). Internal prototype metrics must **not** be reported as literature-review findings or used for unverified superiority claims.

## 5. Current Status

- **Working collection:** 31 provisional works cataloged in [comparison_matrix.xlsx](../04_literature_analysis/comparison_matrix.xlsx), with historical list discrepancies documented in [bibliography_reconciliation.md](../02_paper_collection/bibliography_reconciliation.md).
- **Pending:** Formal database searches, PRISMA 2020 screening, full-text PDF acquisition, and verification of full-text claims before drafting the manuscript.
