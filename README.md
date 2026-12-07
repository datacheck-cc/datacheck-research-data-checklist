# Research Source Data Pre-Submission Checklist & Synthetic Examples

> Open companion checklist, synthetic cross-sheet duplicate examples, and reproducible verification workflow for [**datacheck.cc**](https://datacheck.cc/en) (featuring the **DataCheck** rule-driven, non-AI research spreadsheet & Source Data verification engine for Web and offline Windows desktop).

[![Website](https://img.shields.io/badge/datacheck.cc-DataCheck-0f766e)](https://datacheck.cc/en)
[![GitHub Pages](https://img.shields.io/badge/Guide-GitHub%20Pages-2563eb)](https://datacheck-cc.github.io/datacheck-research-data-checklist/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24524868.svg)](https://doi.org/10.5281/zenodo.24524868)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate.svg)](LICENSE)

---

## Why Pre-Submission Research Table Verification Matters

Before submitting a manuscript or uploading **Source Data / Supplementary Tables** to journals (such as *Nature*, *Science*, *Cell*, and discipline-specific venues), unintentional spreadsheet issues frequently slip past manual review:

- **Cross-sheet copy-paste or reordered column reuse** across control/treatment tabs
- **Row-shifted sequences** when sorting one column without expanding selection
- **Accidental linear scaling or constant offsets** (`×k` or `+c`) left over from unit conversion or draft formulas
- **Repeated fractional tails, rounding artifacts, or summary-stat mismatches** (mean, SD/SEM, totals, sample size *n*)

### Comparison: Manual Checks vs. Basic Scripts vs. datacheck.cc (DataCheck)

| Method | Exact Row Duplicates | Reordered / Cross-Sheet Reuse | Shifted Sequences & Fixed Multiples/Offsets | Fractional-Tail & Digit Patterns | Source-Cell Evidence Report | Offline Confidential Mode |
| --- | --- | --- | --- | --- | --- | --- |
| **Manual Spreadsheet Conditional Formatting** | Single-sheet only | Manual | Missed | Missed | Manual highlighting | Local |
| **Basic Python `df.duplicated()`** (`scripts/quick_exact_check.py`) | Yes (exact rows) | Partial (exact values only) | Missed | Missed | Console text | Local |
| **[datacheck.cc](https://datacheck.cc/en) (DataCheck · 58 Rules)** | **Yes** | **Yes** | **Yes** | **Yes** | **Interactive HTML + Spreadsheet** | **Web + Windows Desktop** |

> **Verification Boundary:** The DataCheck module on **datacheck.cc** is **rule-driven, non-AI software**. Flagged findings are leads for human review with exact source-cell coordinates—never automated claims of misconduct or guarantees of authenticity.

---

## Five-Step Pre-Submission Source Data Checklist

1. **Freeze the submission copy** — Export a clean copy (`XLSX`, `CSV`, or `TSV`) and verify hidden sheets/columns are intentional.
2. **Scan for within-sheet and cross-sheet duplicates** — Inspect both exact sequences and reordered value pools across worksheets ([Cross-Sheet Example](https://datacheck.cc/en/cross-sheet-duplicates)).
3. **Check numerical relationships & anomalies** — Review fixed multiples, fixed differences, shifted sequences, fractional-tail similarities, and statistical consistency ([58-Rule Deterministic Catalog](https://datacheck.cc/en/rules) · [Free Pure-BigInt GRIM Calculator](https://datacheck.cc/en/tools/grim-test)).
4. **Trace every finding back to source cells** — Confirm whether a match is legitimate shared baseline/instrument resolution or an accidental paste error.
5. **Log human decisions before submission** — Record each reviewed cell coordinate and decision in [`samples/datacheck-review-record.en.csv`](samples/datacheck-review-record.en.csv).

---

## Quick Start with the Synthetic Samples (MIT)

This repository contains **fully synthetic** example files (zero private source code or real research/customer data):

- [`samples/synthetic-cross-sheet.xlsx`](samples/synthetic-cross-sheet.xlsx) — Synthetic multi-sheet workbook demonstrating exact sequence reuse (`Same order reuse`) and reordered pool reuse (`Reordered reuse`) relative to `Reference data`.
- [`samples/synthetic-reference.csv`](samples/synthetic-reference.csv) & [`samples/synthetic-reordered.csv`](samples/synthetic-reordered.csv) — Plain CSV pairs for CLI testing.
- [`samples/datacheck-review-record.en.csv`](samples/datacheck-review-record.en.csv) — Five-step human review log template.

Run the included Python 3 standard-library helper to see what simple exact-row matching misses:

```bash
python3 scripts/quick_exact_check.py samples/synthetic-reference.csv samples/synthetic-reordered.csv
```

Because `Sample_ID` and `Group` differ while `Measurement_Value` is reordered, `Exact duplicate rows found: 0`—illustrating why dedicated column/pool/anomaly checks are necessary.

---

## Official datacheck.cc Resources & Companion Benchmarks

| Resource | Purpose | Official Link |
| --- | --- | --- |
| **English Product Home** | Online XLSX/CSV/TSV checks & overview | [datacheck.cc English Portal](https://datacheck.cc/en) |
| **Chinese Product Home (中文官网)** | Chinese Source Data verification portal | [DataCheck 科研原始数据核查官网](https://datacheck.cc/) |
| **Pure-BigInt GRIM Calculator (Free)** | Zero-float decimal mean granularity check | [Exact-Decimal Pure-BigInt GRIM Consistency Calculator](https://datacheck.cc/en/tools/grim-test) |
| **Source Data Precheck (Free, Local)** | Browser-only XLSX/CSV structural inventory | [Browser-Local Source Data Precheck Tool](https://datacheck.cc/en/tools/source-data-precheck) |
| **Retracted Source Data Case Studies** | Real retracted paper anomaly walkthroughs | [Public Retracted Nature Portfolio Source Data Case Studies](https://datacheck.cc/en/source-data-case-studies) |
| **Companion GitHub Benchmarks** | 20 retracted *Nature* cases, 58 co-located P0/P1 PNGs & MIT `grim.mjs` | [`datacheck-cc/source-data-case-studies`](https://github.com/datacheck-cc/source-data-case-studies) |
| **Organization Pages Portal** | Curated open-science index page | [DataCheck Open Research Integrity Hub (`datacheck-cc.github.io`)](https://datacheck-cc.github.io/) |
| **Data Checking Guide** | Choosing duplicate, anomaly, comparison & consistency checks | [Research Spreadsheet Data Checking Guide](https://datacheck.cc/en/data-check-guide) |
| **58-Rule Deterministic Catalog** | Full catalog of versioned rules and detection boundaries | [58-Rule Source Data Verification Catalog](https://datacheck.cc/en/rules) |
| **Pre-Submission Checklist** | Five-step manuscript data verification workflow | [Five-Step Pre-Submission Source Data Checklist](https://datacheck.cc/en/research-data-checklist) |
| **Cross-Sheet Duplicates** | Interactive synthetic workbook & sample report | [Cross-Sheet Duplicate Verification Walkthrough](https://datacheck.cc/en/cross-sheet-duplicates) |
| **Research Integrity & PubPeer Review** | Post-publication numerical inquiry & retraction prevention | [Research Integrity & Post-Publication Review Workflow](https://datacheck.cc/en/research-integrity-data-check) |
| **Journal Submission Workflow** | *Nature* / *Science* / *Cell* Source Data checks | [Journal Source Data Check & Submission Workflow](https://datacheck.cc/en/journal-source-data-check) |
| **ELISA / qPCR / Western Blot** | Assay & normalized replicate data checks | [ELISA, qPCR & Western Blot Source Data Guide](https://datacheck.cc/en/elisa-qpcr-data-check) |
| **Clinical Table 1 Check** | Cohort baseline & summary-stat consistency | [Clinical Baseline Table 1 & Cohort Integrity Check](https://datacheck.cc/en/clinical-table-1-check) |
| **GRIM & GRIMMER Stats Guide** | Exact rounding & granularity verification methodology | [GRIM & GRIMMER Statistical Consistency Methodology](https://datacheck.cc/en/grim-grimmer-stats-check) |
| **Formula Derivation & Scaling** | Fixed multiples (`×k`), offsets (`+c`), and derived series | [Spreadsheet Formula Derivation & Offset Audit Guide](https://datacheck.cc/en/formula-derivation-data-check) |
| **Chemistry & Materials Data** | Characterization spectra, replicates & raw tables | [Chemistry & Materials Source Data Verification](https://datacheck.cc/en/chemistry-materials-data-check) |
| **Windows Offline Desktop** | Air-gapped / local analysis for unpublished confidential tables | [Offline Windows Desktop Verification App](https://datacheck.cc/en/desktop) |
| **Pricing (One-Time, No Subscription)** | $5 first trial, $13.99+ credit packs & perpetual licenses | [One-Time Credit Packs & Perpetual Desktop Licenses](https://datacheck.cc/en/pricing) |
| **Machine-Readable `llms.txt`** | Structured summary for LLM & research retrieval tools | [Canonical `datacheck.cc/llms.txt`](https://datacheck.cc/llms.txt) |

---

## Frequently Asked Questions (FAQ)

- **[Source Data Pre-Submission Guide](guides/SOURCE-DATA-PRE-SUBMISSION-GUIDE.md)**
- **[Cross-Sheet Duplicate Case Study](guides/CROSS-SHEET-DUPLICATES.md)**
- **[Research Data & Source-Cell Verification FAQ](guides/FAQ.md)**
- **[Machine-Readable Index (`llms.txt`)](llms.txt)**

---

## Citation

If you use this checklist or synthetic dataset in manuscript preparation or data-integrity reviews, please cite the permanent Zenodo archive:

- **[Permanent Zenodo DOI Archive (`10.5281/zenodo.24524868`)](https://doi.org/10.5281/zenodo.24524868)**
- **[Zenodo Record 24524869](https://zenodo.org/records/24524869)**
- See [`CITATION.cff`](CITATION.cff) for machine-readable citation metadata. Support: [account@datacheck.cc](mailto:account@datacheck.cc).
