# Review Protocol

**Intended Reporting Framework:** PRISMA 2020 (Preferred Reporting Items for Systematic Reviews and Meta-Analyses), adapted for an NLP/ML structured or systematic literature survey depending on final database search coverage.  
**Current Execution Status:** Protocol defined; formal multi-database searches and PRISMA screening have **NOT** yet been executed.

---

## 1. Review Type & Transparency Principle

- This survey aims to follow a **systematic or structured literature review** protocol grounded in PRISMA 2020 reporting standards.
- We will **not** claim PRISMA completion or fabricate retrieval/screening counts until formal searches, deduplication, title/abstract screening, and full-text eligibility assessment are executed and logged in [screening_log.xlsx](../03_screening/screening_log.xlsx) and [prisma_flow.md](../03_screening/prisma_flow.md).
- The current 31-work collection represents a **provisional working pool** assembled prior to formal systematic screening (plus 6 candidate entries from `Vishwas_AI_Literature_Review_15_Papers.pdf` awaiting screening).

## 2. Coverage Period

- **Primary window:** **2018–2026** (beginning with FEVER, Thorne et al., 2018).
- **Justified foundational exceptions:** Pre-2018 methodological foundations may be included strictly as background/foundational citations when explicitly justified (e.g., Guo et al., 2017 *On Calibration of Modern Neural Networks* for Expected Calibration Error and temperature scaling).

## 3. Target Search Sources

1. ACL Anthology (`aclanthology.org`)
2. ACM Digital Library (`dl.acm.org`)
3. IEEE Xplore (`ieeexplore.ieee.org`)
4. Scopus or Web of Science (subject to institutional access)
5. Google Scholar
6. Semantic Scholar
7. arXiv (`arxiv.org`) — for recent preprints, clearly labeled as non-peer-reviewed unless later published

## 4. Inclusion Criteria (Working Draft)

A study is eligible for full inclusion if it satisfies **all** applicable criteria:
- **IC1 (Topic):** Addresses at least one stage or cross-cutting challenge of claim-level or evidence-grounded factuality verification, RAG hallucination/faithfulness detection, citation verification, evidence conflict/staleness, or verifier uncertainty/abstention in LLMs.
- **IC2 (Publication type):** Peer-reviewed journal article, peer-reviewed conference/workshop/findings paper, or seminal/recent arXiv preprint with clear methodological or benchmark contribution (preprints must remain explicitly labeled as preprints). Non-academic blog posts/technical threads (e.g., P16 J-Space) are excluded from primary synthesis unless explicitly scoped as auxiliary background.
- **IC3 (Language & Accessibility):** Written in English with verifiable full text accessible for extraction.
- **IC4 (Evidence/Evaluation substance):** Presents a formal methodology, diagnostic protocol, benchmark/dataset, or structured survey directly relevant to RQ1–RQ5.

## 5. Exclusion Criteria (Working Draft)

- **EC1 (Out of scope):** Purely intrinsic generation/decoding methods without verification, retrieval evaluation, or hallucination/factuality assessment; or mechanistic interpretability unrelated to verification (flagged for P16 J-Space review).
- **EC2 (Non-archival / unverified):** Blog posts, marketing materials, or unverified summaries lacking primary technical documentation.
- **EC3 (Duplicate / superseded):** Duplicate uploads or arXiv preprints superseded by peer-reviewed conference/journal proceedings (keep canonical peer-reviewed record, retain arXiv ID as cross-reference).
- **EC4 (Inaccessible full text):** Papers whose full text cannot be obtained for verification.

## 6. Screening & Data Extraction Workflow

1. **Search Execution:** Run standardized queries ([search_strategy.md](../03_screening/search_strategy.md)) across selected databases; record date, exact query string, and raw hit counts in [screening_log.xlsx](../03_screening/screening_log.xlsx).
2. **Deduplication:** Remove exact duplicates and link preprints to published proceedings.
3. **Title & Abstract Screening:** Screen records against IC1–IC4 / EC1–EC4; log exclusion reasons.
4. **Full-Text Acquisition & Screening:** Store verified original PDFs in `02_paper_collection/`; record full-text inclusion/exclusion decisions.
5. **Data Extraction:** Populate all 33 fields in [comparison_matrix.xlsx](../04_literature_analysis/comparison_matrix.xlsx) directly from full texts, upgrading verification labels from `Verified from official abstract` / `Requires verification` to `Verified from full text`.
6. **Quality & Reference Verification:** Complete [quality_assessment.xlsx](../06_validation/quality_assessment.xlsx) and [reference_verification.md](../06_validation/reference_verification.md).
