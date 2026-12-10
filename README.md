# Vishwas AI Research Repository

Permanent, source-traceable workspace for the **Vishwas AI** academic literature survey on **Evidence-Grounded Claim-Level Factuality Verification in Large Language Models**.

- **Working Survey Paper Title:** *"Evidence-Grounded Claim-Level Factuality Verification in Large Language Models: A Comprehensive Literature Survey"* *(provisional — do not rename without documenting rationale in [RESEARCH_LOG.md](./RESEARCH_LOG.md))*
- **Current Research Stage:** Literature organization, bibliography reconciliation, review protocol setup, and master comparison matrix initialization (**pre-PRISMA screening**).
- **Provisional Working Collection:** **31** distinct works (`P01`–`P31`) — *working count only, not final screened study count* (plus 6 candidate entries from `Vishwas_AI_Literature_Review_15_Papers.pdf` awaiting screening and an unresolved recalled 18-work list).

---

## Research Questions (RQ1–RQ5)

1. **RQ1:** How are factual claims extracted and decomposed from LLM-generated responses?
2. **RQ2:** What techniques retrieve relevant external evidence for factual claims?
3. **RQ3:** How do existing systems determine whether claims are supported, contradicted or unsupported?
4. **RQ4:** What datasets, benchmarks and evaluation metrics are used to assess evidence-grounded factuality verification?
5. **RQ5:** What technical limitations and reliability challenges affect the end-to-end verification process?

Full details: [01_research_planning/research_questions.md](./01_research_planning/research_questions.md)

---

## Repository Structure

```text
vishwas-ai-research/
├── README.md                                          # Central repository guide (this file)
├── RESEARCH_LOG.md                                    # Chronological log of decisions, work, and gaps
├── CURRENT_STATE.md                                   # Standalone handover for continuing research
├── 01_research_planning/
│   ├── research_proposal.md                           # Motivation, 7-stage pipeline scope, core conceptual distinctions
│   ├── research_questions.md                          # Working RQ1–RQ5
│   ├── review_protocol.md                             # PRISMA 2020 protocol, IC/EC criteria (pre-execution)
│   └── vishwas_ai_project_context.md                  # Separate prototype implementation & internal metrics
├── 02_paper_collection/
│   ├── COLLECTION_INVENTORY.md                        # PDF availability audit (0 PDFs currently stored)
│   ├── bibliography_reconciliation.md                 # Reconciliation of 16, 14/13+2, 15, and recalled 18 lists
│   ├── original_papers/                               # Target folder for primary paper PDFs
│   ├── existing_surveys/                              # Target folder for survey PDFs
│   └── benchmarks_datasets/                           # Target folder for benchmark/dataset PDFs
├── 03_screening/
│   ├── search_strategy.md                             # Planned databases & 5 query families
│   ├── screening_log.xlsx                             # Search log template & provisional pool status
│   └── prisma_flow.md                                 # PRISMA 2020 flow template (not yet executed)
├── 04_literature_analysis/
│   ├── comparison_matrix.xlsx                         # Master 31-paper × 33-field comparison matrix
│   ├── comparison_matrix.csv                          # Git-friendly CSV mirror of comparison matrix
│   ├── paper_summaries.xlsx                           # Structured summaries synced with comparison matrix
│   ├── literature_taxonomy.md                         # Multi-label taxonomy mapping (Categories A–J)
│   └── research_gaps.md                               # 14 working research gap hypotheses
├── 05_manuscript/
│   ├── manuscript_outline.md                          # Provisional survey outline (guarded against premature claims)
│   ├── manuscript_v1.docx                             # Initial blank template (preserved untouched)
│   ├── references.bib                                 # BibTeX for P01–P31 + 6 candidate entries (D1–D6)
│   ├── figures/
│   └── tables/
├── 06_validation/
│   ├── reference_verification.md                      # Publisher/DOI/preprint/blog audit across all works
│   ├── quality_assessment.xlsx                        # Appraisal template (pending full-text PDFs)
│   └── plagiarism_review.md                           # Pre-submission originality checklist
└── 07_publication/
    ├── target_venues.md                               # Candidate journals and conferences
    ├── submission_checklist.md                        # End-to-end readiness checklist
    └── final_paper/
```

---

## Completed vs. Pending Tasks

### Completed
- Inspected initial repository (`ef72e17`, clean `master` branch, 16 empty skeleton files, 0 PDFs).
- Reconciled historical paper lists (16-entry presentation, 4 upload batches with duplicate removal, 2 ChatGPT full-text reviews, 15-paper PDF, recalled 18-work list).
- Verified official publisher/ACL Anthology/arXiv metadata (without inventing missing DOIs) for the 31 provisional works and 6 candidate additions.
- Built the 31-paper × 33-column master comparison matrix ([comparison_matrix.xlsx](./04_literature_analysis/comparison_matrix.xlsx) and [comparison_matrix.csv](./04_literature_analysis/comparison_matrix.csv)).
- Documented research proposal, RQ1–RQ5, Vishwas AI prototype context (strictly separated), review protocol, search strategy, taxonomy (A–J), 14 gap hypotheses, BibTeX references, and manuscript outline.

### Pending
- Upload missing source PDFs to `02_paper_collection/` (starting with P30 `HoH`, P31 `SourceCheckup`, `Vishwas_AI_Literature_Review_15_Papers.pdf`, and P01–P29).
- Locate and reconcile the user's recalled 18-work original list.
- Execute formal multi-database PRISMA searches and log hits/exclusions in [screening_log.xlsx](./03_screening/screening_log.xlsx).
- Upgrade matrix fields from `Verified from official abstract` / `Requires verification` to `Verified from full text`.
- Draft manuscript sections from verified full-text evidence.

---

## How to Continue

Read [CURRENT_STATE.md](./CURRENT_STATE.md) first for an immediate, self-contained handover.
