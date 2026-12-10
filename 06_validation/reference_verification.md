# Reference Verification Log

**Last updated:** 2026-12-10  
**Corresponding BibTeX:** [references.bib](../05_manuscript/references.bib)

---

## 1. Verification Policy

- No DOIs, page numbers, or author lists are invented.
- Official publisher records (ACL Anthology, ACM Digital Library, Springer/Nature, ETRI Journal, PMLR, NeurIPS, ICLR/OpenReview) are prioritized over arXiv preprints whenever available.
- Preprints and non-peer-reviewed technical articles remain explicitly flagged so they are never misrepresented as peer-reviewed journal/conference publications.

## 2. Verification Audit — Provisional Working Collection (P01–P31)

| ID | Short Name | Publication Status | DOI / Official ID Verified? | Remaining Verification Needed |
|---|---|---|---|---|
| P01 | Hallucination Survey (Ji et al.) | Peer-reviewed journal (*ACM Computing Surveys*, 2023) | Yes (`10.1145/3571730`) | Full-text PDF check for metric tables |
| P02 | FEVER | Peer-reviewed conference (*NAACL-HLT 2018*) | Yes (`10.18653/v1/N18-1074`) | Page range & full-text baseline numbers |
| P03 | FActScore | Peer-reviewed conference (*EMNLP 2023*) | Yes (`10.18653/v1/2023.emnlp-main.741`) | Full-text PDF check for exact percentages |
| P04 | SelfCheckGPT | Peer-reviewed conference (*EMNLP 2023*) | Yes (`10.18653/v1/2023.emnlp-main.557`) | Full-text PDF check for AUC-PR / correlations |
| P05 | FacTool | **Preprint** (`arXiv:2307.13528`) | arXiv ID verified; no DOI | Check whether later published at a peer-reviewed venue |
| P06 | CRITIC | Peer-reviewed conference (*ICLR 2024*) | arXiv verified; official OpenReview URL pending | Confirm official ICLR 2024 proceedings URL |
| P07 | SAFE / LongFact | Peer-reviewed conference (*NeurIPS 2024*) | arXiv verified; NeurIPS URL pending | Cross-check complete author list against NeurIPS 2024 camera-ready |
| P08 | VeriScore | Peer-reviewed conference findings (*Findings of EMNLP 2024*) | Yes (`10.18653/v1/2024.findings-emnlp.552`) | Full-text PDF check for exact F1 scores |
| P09 | RAG (Lewis et al.) | Peer-reviewed conference (*NeurIPS 2020*) | NeurIPS abstract page verified | Verify complete author list & PDF |
| P10 | TruthfulQA | Peer-reviewed conference (*ACL 2022*) | Yes (`10.18653/v1/2022.acl-long.229`) | Full-text PDF check |
| P11 | HaluEval | Peer-reviewed conference (*EMNLP 2023*) | Yes (`10.18653/v1/2023.emnlp-main.397`) | Verify exact page range & dataset counts in PDF |
| P12 | RAGTruth | Peer-reviewed conference (*ACL 2024*) | Yes (`10.18653/v1/2024.acl-long.585`) | Verify complete author list & page range in PDF |
| P13 | ChainPoll | **Preprint / Industry report** (`arXiv:2310.18344`) | arXiv ID verified; no DOI | Confirm peer-review status (currently preprint) |
| P14 | Mostly Know (Kadavath et al.) | **Preprint** (`arXiv:2207.05221`) | arXiv ID verified; no DOI | Confirm peer-review status (currently preprint) |
| P15 | Network Calibration (Guo et al.) | Peer-reviewed conference (*ICML 2017*, pre-2018) | PMLR v70 verified | Confirm explicit foundational exception in protocol |
| P16 | **J-Space (Anthropic)** | **NON-PEER-REVIEWED web technical article** (Transformer Circuits Thread, July 6, 2026) | No DOI; exact article URL pending | Verify individual authors, exact URL, and inclusion/exclusion decision (likely out of core scope) |
| P17 | AlignScore | Peer-reviewed conference (*ACL 2023*) | Yes (`10.18653/v1/2023.acl-long.634`) | Full-text PDF check |
| P18 | PCC | **Preprint** (`arXiv:2601.02574`, Jan 2026) | arXiv ID verified; no DOI | Check whether later accepted at a 2026 conference/journal |
| P19 | Hallucination to Truth | Peer-reviewed journal (*Artificial Intelligence Review* 59:70, 2026; `arXiv:2508.03860`) | Yes (`10.1007/s10462-025-11454-w`) | Verify complete author list from full text |
| P20 | SIRG | Peer-reviewed findings (*Findings of ACL 2026*) | Anthology URL (`2026.findings-acl.1385`) verified | Confirm DOI and pages on ACL Anthology |
| P21 | FaStFact | Peer-reviewed findings (*Findings of EMNLP 2025*) | Anthology URL (`2025.findings-emnlp.1295`) verified | Confirm DOI and pages on ACL Anthology |
| P22 | FRANQ | Peer-reviewed findings (*Findings of ACL 2026*) | Anthology URL (`2026.findings-acl.338`) verified | Verify complete author list, DOI, and pages |
| P23 | FAE + REAL | Peer-reviewed conference (accepted *CIKM 2026*) | University/arXiv metadata verified | Verify official CIKM 2026 DOI/URL and arXiv ID |
| P24 | Cross-Benchmark AFC Robustness | Peer-reviewed conference (*EMNLP 2026*) | Anthology URL (`2026.emnlp-main.1915`) verified | Confirm DOI, pages, and 4th dataset name in PDF |
| P25 | EAEV | Peer-reviewed findings (*Findings of ACL 2026*) | Anthology URL (`2026.findings-acl.1477`) verified | Confirm DOI and pages on ACL Anthology |
| P26 | Judgment Flip Risk | Peer-reviewed journal (*ETRI Journal* 48(5):838–851, Oct 2026) | Yes (`10.4218/etrij.2026-0242`) | Full-text PDF check |
| P27 | FreeGuard | Peer-reviewed journal (*Discover Computing* 29:713, 2026) | Yes (`10.1007/s10791-026-10667-z`) | Verify whether title/subtitle differs between preprint and journal |
| P28 | HallDetect | Peer-reviewed conference (*INLG 2026*; `arXiv:2608.05823`) | arXiv ID verified; INLG acceptance verified | Confirm official ACL Anthology INLG URL and DOI |
| P29 | CoBiT | Peer-reviewed conference (*EMNLP 2026*) | Anthology URL (`2026.emnlp-main.44`) verified | Confirm DOI and pages on ACL Anthology |
| P30 | HoH | Peer-reviewed conference (*ACL 2025*, pp. 6036–6063) | Yes (`10.18653/v1/2025.acl-long.301`) | Upload original PDF to `02_paper_collection/` |
| P31 | SourceCheckup | Peer-reviewed journal (*Nature Communications* 16:3615, 2025) | Yes (`10.1038/s41467-025-58551-6`) | Verify complete author list; upload original PDF to `02_paper_collection/` |

## 3. Candidate Entries from `Vishwas_AI_Literature_Review_15_Papers.pdf`

| ID | Short Name | Publication Status | DOI / Official ID Verified? |
|---|---|---|---|
| D1 | RARR | Peer-reviewed conference (*ACL 2023*) | Yes (`10.18653/v1/2023.acl-long.910`) |
| D2 | Self-RAG | Peer-reviewed conference (*ICLR 2024*) | `arXiv:2310.11511`; verify OpenReview URL |
| D3 | GopherCite | **Preprint** (`arXiv:2203.11147`, 2022) | arXiv ID verified; verify complete author list |
| D4 | TRUE | Peer-reviewed conference (*NAACL 2022*) | Yes (`10.18653/v1/2022.naacl-main.287`) |
| D5 | G-Eval | Peer-reviewed conference (*EMNLP 2023*) | Yes (`10.18653/v1/2023.emnlp-main.153`) |
| D6 | Confidence & Calibration Survey | Peer-reviewed conference (*NAACL 2024*) | Yes (`10.18653/v1/2024.naacl-long.366`) |
