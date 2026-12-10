# Search Strategy

**Status:** Planned search strategy (formal database queries **not yet executed**).  
**Coverage Period:** 2018–2026 (plus justified pre-2018 foundational works such as Guo et al., 2017).

---

## 1. Planned Databases & Digital Libraries

| Source | Role | Access / Notes |
|---|---|---|
| **ACL Anthology** | Primary peer-reviewed NLP/CL venues (ACL, EMNLP, NAACL, Findings, INLG, TACL) | Open access |
| **ACM Digital Library** | Computing surveys, IR/data conferences (e.g., CIKM, ACM Computing Surveys) | Institutional / metadata check |
| **IEEE Xplore** | Journal & conference fact-checking / NLP engineering papers | Institutional / metadata check |
| **Scopus / Web of Science** | Cross-publisher citation indexing (if accessible) | Subject to institutional access |
| **Semantic Scholar** | Broad citation-graph & snowballing discovery | API / web search |
| **Google Scholar** | Broad recall & forward/backward snowballing | Manual export / deduplication |
| **arXiv** | Recent preprints (2023–2026) pending peer review | Open access (tag preprint status strictly) |

## 2. Core Query Families

The following five standardized Boolean query families will be adapted to each database's syntax and logged verbatim upon execution:

1. **Claim Extraction & Decomposition (RQ1):**
   ```text
   "claim extraction" AND ("large language models" OR LLM)
   ```
   *(Optional expansion: `"atomic claim"` OR `"claim decomposition"`)*

2. **Evidence Retrieval & Verification (RQ2, RQ3):**
   ```text
   ("evidence retrieval" OR "passage retrieval") AND ("claim verification" OR fact-checking)
   ```

3. **LLM Factuality & Claim Verification (RQ3, RQ5):**
   ```text
   ("factuality verification" OR "fact verification" OR "claim verification") AND ("large language models" OR LLM)
   ```

4. **Evidence-Grounded Factuality (RQ2, RQ3, RQ5):**
   ```text
   ("evidence-based verification" OR "evidence-grounded factuality") AND (LLM OR "language model")
   ```

5. **Benchmarks, Datasets & Evaluation (RQ4):**
   ```text
   ("fact verification" OR hallucination) AND (benchmark OR dataset OR evaluation)
   ```

## 3. Snowballing Strategy

- **Backward snowballing:** Inspect references of included surveys (Ji et al., 2023; Rahman et al., 2025/2026; Geng et al., 2024) and foundational papers (FEVER, FActScore, RAGTruth, HoH, SourceCheckup).
- **Forward snowballing:** Track citations to FActScore, SAFE/LongFact, RAGTruth, HoH, and SourceCheckup via Semantic Scholar / Google Scholar.

## 4. Logging Requirements

Every executed search must record in [screening_log.xlsx](./screening_log.xlsx):
- Search ID
- Database
- Search date (ISO `YYYY-MM-DD`)
- Exact search query executed
- Number of results retrieved
- Duplicates removed
- Title/abstract screened count
- Full-text screened count
- Included / excluded counts and explicit exclusion reasons
