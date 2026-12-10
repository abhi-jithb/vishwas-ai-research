# Research Log

Chronological record of repository audits, structural decisions, literature reconciliation, and pending actions for the **Vishwas AI** literature survey.

---

## 2026-12-10 — Initial Preservation, Reconciliation, and Matrix Setup

### 1. Initial Repository State (`ef72e17`)
- **Branch / Remote:** `master` tracking `origin` (`git@github.com:abhi-jithb/vishwas-ai-research.git`).
- **Working Tree:** Clean before edits.
- **Pre-existing Files Found:** All 7 folders (`01_research_planning` through `07_publication`) and 16 empty/template files (`*.md`, `*.bib`, 4 empty `.xlsx` workbooks, and `05_manuscript/manuscript_v1.docx` with a single blank `<w:p/>`).
- **PDFs Present:** **None (0 PDFs)** inside `02_paper_collection/` or elsewhere in the workspace.

### 2. Files Created or Updated
- **Preserved untouched:** `05_manuscript/manuscript_v1.docx` (left unmodified to avoid replacing an existing manuscript artifact; outline created separately in `05_manuscript/manuscript_outline.md`).
- **Created:**
  - `README.md`, `RESEARCH_LOG.md`, `CURRENT_STATE.md`
  - `01_research_planning/vishwas_ai_project_context.md`
  - `02_paper_collection/COLLECTION_INVENTORY.md`
  - `02_paper_collection/bibliography_reconciliation.md`
  - `04_literature_analysis/comparison_matrix.csv`
  - `04_literature_analysis/literature_taxonomy.md`
  - `05_manuscript/manuscript_outline.md`
- **Updated (populated previously empty template files):**
  - `01_research_planning/research_proposal.md`, `research_questions.md`, `review_protocol.md`
  - `03_screening/search_strategy.md`, `prisma_flow.md`, `screening_log.xlsx`
  - `04_literature_analysis/comparison_matrix.xlsx`, `paper_summaries.xlsx`, `research_gaps.md`
  - `05_manuscript/references.bib`
  - `06_validation/reference_verification.md`, `quality_assessment.xlsx`, `plagiarism_review.md`
  - `07_publication/target_venues.md`, `submission_checklist.md`

### 3. Key Decisions & Epistemic Safeguards
1. **No silent merging of divergent bibliographies:** Kept the provisional **31-work collection** (`P01`–`P31`: List A's 16 + List B's 13 net-new + List C's 2) distinct from the 6 unique entries in `Vishwas_AI_Literature_Review_15_Papers.pdf` (`D1`–`D6`) and the unlocated recalled 18-work list.
2. **Duplicate upload accounting:** Removed 2 duplicate batch uploads (`FRANQ` -> `P22`, `FAE + REAL` -> `P23`) and 1 cross-list duplicate (`RAGTruth` -> `P12`).
3. **J-Space (`P16`) flagged:** Verified that Anthropic's July 6, 2026 *J-Space* (*Verbalizable Representations Form a Global Workspace in Language Models*) is a Transformer Circuits Thread web article on mechanistic interpretability, **not** a conventional peer-reviewed paper. Marked for explicit IC1/EC1–EC2 inclusion decision.
4. **No fabricated metadata or PRISMA counts:** Marked unconfirmed DOIs/page numbers/full-text details as `Requires verification` and kept [prisma_flow.md](./03_screening/prisma_flow.md) and [screening_log.xlsx](./03_screening/screening_log.xlsx) in `Pending` state.
5. **Vishwas AI prototype separated:** Placed internal system specs and 30-case/96-claim metrics in [01_research_planning/vishwas_ai_project_context.md](./01_research_planning/vishwas_ai_project_context.md) so prototype numbers are never conflated with published literature findings.

### 4. Sources Verified in This Session
- Checked official ACL Anthology / publisher / arXiv / Transformer Circuits records via web search for `P01`–`P31` and `D1`–`D6`.
- Note: Full-text PDFs for `P01`–`P31` (including `P30` HoH and `P31` SourceCheckup, which were reviewed in prior ChatGPT sessions) are **not yet stored in the repository**, so matrix entries carry `Verified from official abstract` or `Secondary-source summary only` rather than `Verified from full text`.

### 5. Unresolved Discrepancies & Incomplete Work
- Missing PDFs in `02_paper_collection/` (`HoH`, `SourceCheckup`, `Vishwas_AI_Literature_Review_15_Papers.pdf`, and `P01`–`P29`).
- Unlocated 18-work original list recalled by user.
- Formal screening decision needed on `P16` (J-Space), `P15` (Guo et al. 2017 pre-2018 calibration exception), and `D1`–`D6` (RARR, Self-RAG, GopherCite, TRUE, G-Eval, Geng et al. 2024).
- Pending DOIs/full author lists/venues flagged in [06_validation/reference_verification.md](./06_validation/reference_verification.md) (notably `P05`, `P06`, `P07`, `P12`, `P13`, `P14`, `P18`, `P19`, `P20`, `P21`, `P22`, `P23`, `P24`, `P25`, `P28`, `P29`, `P31`).

### 6. Next Concrete Research Task
1. Upload the already-reviewed full-text PDFs (`Ouyang et al. 2025 HoH`, `Wu et al. 2025 SourceCheckup`) and `Vishwas_AI_Literature_Review_15_Papers.pdf` (plus any 18-work list artifact) into `02_paper_collection/`.
2. Acquire PDFs for `P01`–`P29` and execute formal multi-database searches (`ACL Anthology`, `Semantic Scholar`, `Google Scholar`, `arXiv`, `ACM DL`, `IEEE Xplore`) per [03_screening/search_strategy.md](./03_screening/search_strategy.md).
