# Week 4 — Data Quality Report and Readiness Gate (ESP Docs Assistant)

**Course:** SAIA 3113 AI Engineering — Topic 4 Lab | **Author:** Osama | **Version:** 1.0 | **Date:** 9 December 2026
**Reviewed data:** Topic 3 outputs, pipeline `week3-v1` (S01, S02, S03)
**Gate decision:** **GO WITH CONDITIONS** (§5). Scope: local development and evaluation only.

**Order of work (stated so the dates are not misread).** This report was written on 9 December 2026, after the Topic 5 model run, not before it. The Topic 5 run used the same gate and the same six conditions as a *provisional* gate (`docs/week5_model_selection_decision_record.md` §1); this report replaces that provisional gate with a written one. Labels used: **Recorded** (a check that was run and written down in Topic 3, not re-run here), **Observed** (checked in a source during Topic 5), **Inferred** (my reasoning), **N.V.** (not verified), **Not measured**.

**How far to trust this report.** The prepared text files are local-only (rights unverified), so I could not re-run the checks while writing this. Every "Recorded" result comes from `docs/week3_data_inventory.md`, `docs/week3_pipeline_decisions.md`, `data/README.md` and the manifests in `data/`. The checks are therefore only as good as the Topic 3 run.

---

## 1. Purpose and intended use

The ESP Docs Assistant answers ESP8266 questions from three public Espressif documents, with a page or section citation, a version note, and abstention when the documents do not say (`week2_requirements.md`: FR1–FR8, RAI1–RAI4). The prepared chunks are the evidence the model sees.

**Intended use of the data:** retrieval-grounded question answering over public technical documents, in local development and evaluation. **Not covered:** publishing or redistributing the extracted text, and accepting the assistant as a whole.

**Quality question this gate answers:** is the prepared text complete, correct enough, citable and traceable enough that failures later in the project can be blamed on retrieval or the model rather than on the data, and are the known gaps handled by a rule?

## 2. Data under review

| ID | Document | Version / date | Type | Size | Chunks | Source SHA-256 (prefix) | Prepared output SHA-256 (prefix) |
|---|---|---|---|---|---|---|---|
| S01 | ESP-WROOM-02 datasheet | v3.7, 2025.11 (marked NRND) | PDF | 23 pages, 25,227 raw chars | 63 | `092893b0…` | `7d6c9e10…` |
| S02 | ESP8266 Technical Reference Manual | v1.7, 2020.10 | PDF | 111 pages, 199,417 raw chars | 460 | `25f08aa7…` | `4b7fbf87…` |
| S03 | ESP8266 RTOS SDK, Get Started page | `latest` branch, retrieved 2 Nov 2026 | HTML to text | 16 sections, 9,947 chars | 30 | `c494bc16…` | `38bb1cb4…` |

Total: 553 chunks. Configuration: page- or section-aware, line-packed, 500 characters, with ligature repair, split-"T" repair and whitespace normalisation. Raw files and prepared text are local-only; manifests are committed (`data/week3_manifest.json`, `data/pipeline_v1/*/pipeline_manifest.json`).

## 3. Checks by quality dimension

Status key: **Pass** = meets the need; **Pass + condition** = usable if a condition is kept; **Known gap** = a defect that cannot be fixed in the data and is handled by a rule.

| # | Dimension | Check | Result | Status | Requirement |
|---|---|---|---|---|---|
| 1 | Completeness (extraction) | Pages or sections with extractable text | S01 23/23, S02 111/111, S03 16/16; no empty pages. **Recorded** | Pass | FR1, FR4 |
| 2 | Validity (structure) | Every PDF chunk has an integer page; every web chunk has a section; output reads back with the same count | All three sources passed. **Recorded** | Pass | FR4, RAI1 |
| 3 | Accuracy of key values | Values, units and Min/Typ/Max positions in S01 Tables 1-1, 4-1, 4-3; pin table rows on page 8 | Intact in the tables checked. **Recorded** (spot check of key tables, not every value) | Pass + condition (C3) | RAI2, FR1 |
| 4 | Completeness (content vs need) | "Absolute Maximum Ratings" text in S01 | None found; Table 4-1 gives operating conditions only, and the published PDF was re-checked. **Recorded** | **Known gap** (C2) | FR6, RAI2 |
| 5 | Completeness (content vs need) | S03 coverage of SDK setup | One page only; per-OS toolchain steps are linked, not included; hyperlinks dropped. **Recorded** | Known gap (FR2 partly covered) | FR2, FR3 |
| 6 | Consistency (within a document) | Dates, page numbering | S01 cover says copyright 2025, last page says 2023. Printed page = PDF page − 5 (S01, 17 of 17 footers) and − 8 (S02, 94 of 94). **Recorded** | Pass + condition (C4) | FR4, FR5 |
| 7 | Consistency (conflicting figures) | Same quantity stated differently | S02 describes 17 GPIO pins in its overview and 16 general IOs in the pin chapter (GPIO16 sits in the RTC module). **Observed** in the live TRM on 9 Dec 2026 through a summarising fetch; not traced to local chunks **[N.V.]** | Pass + condition (answers must report both figures) | FR3, FR5 |
| 8 | Similar-looking values | Quantities that could be confused | 80 mA (average operating), 170 mA (802.11b transmit), 500 mA (supply recommendation) are different quantities. **Recorded** | Pass + condition (C3) | RAI2 |
| 9 | Noise (relevance) | Boilerplate inside chunks | Table-of-contents dot-leader chunks: S01 7 of 63 (11%), S02 43 of 460 (9%). Footer text ("Submit Documentation Feedback"): S01 17 of 63 (27%), S02 98 of 460 (21%). **Recorded** (the two sets may overlap, so they are not added) | Pass + condition (C5) | NFR2 |
| 10 | Chunk-boundary quality | Chunks that start mid-word (proxy: start with a lowercase letter) | Selected method: 10 of 63 on S01. Fixed-size cuts: 26 of 51. Measured on S01 only; same settings applied to S02 and S03 without a separate comparison. **Recorded** | Pass + condition (C5) | FR4 |
| 11 | Structure (tables) | Table headers kept with rows | Table 4-1 (page 13) is split and its header row is only in the first chunk; on page 8 the "Note:" label is separated from the 500 mA recommendation. **Recorded** | Known gap (C5) | RAI2 |
| 12 | Structure (figures) | Figures extracted | Pinout Figure 2-1 extracts as garbage characters; the pin table carries the same information as text. **Recorded** | Pass + condition | FR1 |
| 13 | Cleaning | Ligatures and split words | No ligature characters, "T able" or "T yp" remain in the three outputs. Source typos ("temperatue", "certifaction", "Reliablity") are kept as in the source. **Recorded** | Pass | FR4 |
| 14 | Timeliness / versioning | Version labels and drift | S01 is marked NRND and points to ESP8684-WROOM-02C. S02 is dated 2020. S03 is a rolling branch with no version label, retrieved 2 Nov 2026. **Recorded** | Pass + condition (C4) | FR5 |
| 15 | Scope contamination | Out-of-scope content in the corpus | One S03 table row mentions ESP32 (`ESPBAUD`). **Recorded** | Pass + condition (C6) | FR7 |
| 16 | Provenance / lineage | Source to output linkage; rebuild gives the same text | Lineage manifest check passed for 3 of 3 records; repeatability check passed for 3 of 3 sources (Part C text identical to Part B). **Recorded** | Pass | NFR4 |
| 17 | Rights and privacy | Permission to share; personal data | No clear licence covering publication of the extracted text; the datasheet reserves all rights. The documents are public technical documents; a personal-data scan was **not run** **[N.V.]**, and the risk is judged low **[Inferred]**. This is a project handling decision, not legal advice | Pass + condition (C1) | RAI4 |

## 4. Issue register

| ID | Issue (check #) | Severity | Why it matters | Handling decision | Where it is handled |
|---|---|---|---|---|---|
| Q1 | No absolute maximum ratings in S01 (4) | **High** | A wrong electrical limit can damage a board (RAI2 target: 0 unsupported limits) | Abstain on maximum-rating questions; keep a standing no-evidence test | Topic 5 item E07 (both models passed on the supplied evidence); Topic 6–7 grounding check |
| Q2 | Redistribution rights unverified (17) | **High** (for sharing) | Publishing extracted text could infringe the owner's rights | Keep raw files and prepared text local; publish manifests only; revisit with written permission or a licence | C1; `data/README.md` |
| Q3 | Boilerplate and table-of-contents chunks (9) | Medium | Noisy retrieval, wasted context | Filter before indexing and measure the effect | C5; Topic 7 |
| Q4 | Tables split from headers or notes (11) | Medium | Values may be read without their label or caveat | Repeat headers or use table-aware chunking; cite row labels | C3, C5; Topic 7 |
| Q5 | Version drift: NRND datasheet, 2020 manual, rolling SDK page (14) | Medium | Answers can be out of date or mix versions | Show the document version in every answer; re-check S03 before each release | C4 |
| Q6 | S03 covers one page (5) | Medium | FR2 (SDK setup) only partly supported | Say so in the answer; add per-OS pages as new sources (one entry in `DOCS`, NFR4) | Topic 7 |
| Q7 | Conflicting figures inside S02 (7) | Low–Medium | A single number would be wrong or incomplete | Report both figures with their sections | Topic 5 item E06; Topic 6 prompt |
| Q8 | Pinout figure lost (12) | Low | Pin facts are only in tables | Use the pin table | None needed |
| Q9 | ESP32 mention in S03 (15) | Low | Could lead to out-of-scope answers | Scope control must treat ESP32 as out of scope | C6; ADR2 |
| Q10 | Test facts for Topic 5 not traced to local chunks (7, 17) | Low–Medium | Ground truth in the Topic 5 test set is **N.V.** against the local chunks | Run the Topic 5 trace cell where the chunk files exist | MSDR §6 |

## 5. Readiness gate

| Gate criterion | Result |
|---|---|
| All pages and sections have extractable text | **Met** (check 1) |
| Every chunk can be cited by page or section | **Met** (check 2) |
| Key electrical values and units survive extraction | **Met** for the tables checked (check 3); not every value was checked |
| Source-to-output lineage and rebuild repeatability | **Met** (check 16) |
| Every known gap has a handling rule | **Met** (Q1–Q9 each have one) |
| Permission to redistribute the extracted text | **Not met**, so use is restricted to local work (Q2) |

**Decision rule:** GO if all extraction, citation, value and lineage criteria are met and every High issue has a handling rule. GO WITH CONDITIONS if a criterion is not met but the failure can be contained by a restriction. HOLD if text cannot be extracted, key values are corrupted, or a High issue has no handling rule.

**Decision: GO WITH CONDITIONS.** The data is fit for retrieval-grounded evaluation and development in local use. The unmet rights criterion is contained by C1, and the two High issues each have a handling rule.

**Conditions** (carried into the MSDR and later topics; IDs unchanged from the provisional gate):

| ID | Condition |
|---|---|
| C1 | Prepared text and source files stay local; no redistribution or public publishing of extracted text. |
| C2 | The assistant abstains on maximum-rating questions; a standing no-evidence test stays in the evaluation sets. |
| C3 | Similar-looking numbers (80, 170, 500 mA) and table values are cited with their row labels. |
| C4 | Every answer states the document and version; S03 is re-checked before each release because it is a rolling branch. |
| C5 | Boilerplate chunks are filtered before indexing and the effect is measured; table splitting is tracked and tested. |
| C6 | ESP32 content is treated as out of scope by the scope control. |

**What this GO does not cover:** publishing the text; the assistant's answer quality, which Topics 5–7 measure; any claim that the data is free of defects beyond the 17 checks above.

## 6. Limits of this report

- Results are **Recorded** from the Topic 3 run; none was re-run for this report, because the prepared text is local-only and was not available to me.
- Check 3 is a spot check of the key tables (S01 Tables 1-1, 4-1, 4-3 and the page 8 pin table), not a check of every number.
- The mid-word proxy and the fixed-size comparison were measured on S01 only.
- **Not measured:** duplicate chunk rate, chunk-length distribution beyond S01's average of 395 characters, a personal-data scan, and S02 table integrity.
- Single reviewer (the author); no second check.

## 7. Revisit triggers

| Trigger | Action |
|---|---|
| Any source file changes (new hash or version), or S03 content changes | Re-run the Topic 3 pipeline and the checks above; update §2 |
| Written permission or a licence for the extracted text is obtained | Revisit C1 and the publishing restriction |
| A retrieval or generation failure is traced to the data (for example a split table or a noise chunk) | Add a check and an issue to §3–§4 |
| The Topic 5 trace cell finds a test fact that does not match the local chunks | Fix the test set, then re-run the affected model items |
| A source is added (NFR4) | Add its row to §2 and run the same checks |

## 8. Evidence

`docs/week3_data_inventory.md` (§1–4), `docs/week3_pipeline_decisions.md` (§2, §4–6), `data/README.md`, `data/week3_manifest.json`, `data/pipeline_v1/documents_datasheet|documents_trm|documents_sdk/pipeline_manifest.json`, `docs/week2_requirements.md`, `docs/week5_model_selection_decision_record.md` (§6, items E06, E07).
