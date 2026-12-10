# Current State Handover

**Project:** Vishwas AI Literature Survey  
**Working Title:** *"Evidence-Grounded Claim-Level Factuality Verification in Large Language Models: A Comprehensive Literature Survey"*  
**Last Updated:** 2026-12-10  
**Purpose:** Standalone handover so any researcher or LLM can resume work accurately without prior chat history.

---

## 1. Where the Project Stands Right Now

1. **Repository & Structure:** Organized across `01_research_planning/` through `07_publication/`. All planning, protocol, taxonomy, gap hypothesis, BibTeX, validation, and matrix files are populated. `05_manuscript/manuscript_v1.docx` remains an untouched empty template; the working survey outline is in [05_manuscript/manuscript_outline.md](./05_manuscript/manuscript_outline.md).
2. **Literature Pool Status:**
   - **Provisional working collection:** **31** works (`P01`–`P31`) recorded in [04_literature_analysis/comparison_matrix.xlsx](./04_literature_analysis/comparison_matrix.xlsx) and [04_literature_analysis/comparison_matrix.csv](./04_literature_analysis/comparison_matrix.csv).
   - **NOT final screened count:** Formal PRISMA 2020 database searches and screening have **not** yet been run ([03_screening/prisma_flow.md](./03_screening/prisma_flow.md)).
   - **PDF availability:** **0 PDFs** are currently stored in `02_paper_collection/`. Even `P30` (HoH) and `P31` (SourceCheckup), previously reviewed in ChatGPT sessions, still need their PDFs committed to `02_paper_collection/`.
   - **Verification status:** Bibliographic records and abstracts for `P01`–`P31` were checked against official publisher/ACL Anthology/arXiv/journal records (`Verified from official abstract` or `Secondary-source summary only`), with full-text-only columns explicitly marked `Requires verification from full text`.

## 2. Unresolved Bibliography Discrepancies (Do Not Lose Track)

See [02_paper_collection/bibliography_reconciliation.md](./02_paper_collection/bibliography_reconciliation.md):
- **List A (16):** Original presentation (`P01`–`P16`). Note `P16` (*J-Space*, Anthropic July 2026) is a Transformer Circuits Thread web article on mechanistic interpretability—not peer-reviewed—and needs an inclusion/exclusion decision.
- **List B (13 net-new):** 16 batch uploads minus 2 duplicate uploads (`FRANQ` -> `P22`, `FAE + REAL` -> `P23`) minus 1 overlap with List A (`RAGTruth` -> `P12`).
- **List C (2):** `HoH` (`P30`) and `SourceCheckup` (`P31`).
- **List D (`Vishwas_AI_Literature_Review_15_Papers.pdf`):** 9 overlap `P01`–`P31`; **6 unique works** (`RARR`, `Self-RAG`, `GopherCite`, `TRUE`, `G-Eval`, `Geng et al. 2024`) are documented in `bibliography_reconciliation.md` and Part 2 of `05_manuscript/references.bib` (`D1`–`D6`), awaiting screening before merging.
- **List E (Recalled 18-work list):** Mentioned by user; source file not yet located or reconciled.

## 3. Non-Negotiable Rules for Any Continuing Collaborator / LLM

1. **Do not conflate Vishwas AI prototype results with survey findings:** Prototype architecture & 30-case/96-claim metrics (82.3% extraction recall, 68.4% matched verification accuracy, 56.3% end-to-end accuracy) live solely in [01_research_planning/vishwas_ai_project_context.md](./01_research_planning/vishwas_ai_project_context.md).
2. **Do not invent metadata, DOIs, PRISMA counts, or full-text claims:** Only upgrade `Verification status` to `Verified from full text` after reading the actual PDF in `02_paper_collection/`.
3. **Do not compare percentages across different benchmarks** as if directly comparable (e.g., FEVER vs. SciFact vs. ClimateCheck vs. LongFact).
4. **Preserve existing work:** Never overwrite `manuscript_v1.docx` or delete reconciled lists without recording diffs in [RESEARCH_LOG.md](./RESEARCH_LOG.md).

## 4. Immediate Next Actions (In Order)

1. **Add available source files to `02_paper_collection/`:**
   - Upload `HoH (2025)` PDF, `SourceCheckup (2025)` PDF, `Vishwas_AI_Literature_Review_15_Papers.pdf`, and any file containing the recalled 18-work list.
2. **Resolve historical bibliography & scope decisions:**
   - Reconcile the 18-work list.
   - Decide screening status of `D1`–`D6` (especially `RARR`, `Self-RAG`, `GopherCite`, `TRUE`, `Geng et al. 2024`) and `P16` (`J-Space`).
3. **Execute formal PRISMA searches:**
   - Run queries in [03_screening/search_strategy.md](./03_screening/search_strategy.md) across ACL Anthology, Semantic Scholar, Google Scholar, arXiv, ACM DL, and IEEE Xplore; record exact counts in [03_screening/screening_log.xlsx](./03_screening/screening_log.xlsx) and [03_screening/prisma_flow.md](./03_screening/prisma_flow.md).
4. **Full-text verification & matrix upgrade:**
   - Download/store PDFs for all included studies in `02_paper_collection/`, verify all 33 fields in [04_literature_analysis/comparison_matrix.xlsx](./04_literature_analysis/comparison_matrix.xlsx) from full text, and complete [06_validation/quality_assessment.xlsx](./06_validation/quality_assessment.xlsx) and [06_validation/reference_verification.md](./06_validation/reference_verification.md).
5. **Draft Section IV–VI of the manuscript** from full-text verified tables only.
