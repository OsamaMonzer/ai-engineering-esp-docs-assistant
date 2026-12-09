# ESP Docs Assistant — AI-Powered ESP8266 Documentation Assistant

> Answers ESP8266 development questions for students and hobbyist developers, grounded in official Espressif documents and cited by document and section.

## Problem Statement

Students and hobbyist developers building IoT projects on the ESP8266 must find answers (pin functions, voltage levels, SDK setup) across many separate manufacturer documents, some of which apply only to specific software versions. General-purpose AI assistants may answer without grounding in the official specifications. AI engineering makes it possible to build a document-grounded assistant that retrieves the relevant passages and shows where each answer came from.

## Evidence of the Problem

- Espressif publishes ESP8266 documentation as many separate documents, and its index notes that some older software variants are no longer updated, so users must work out which document applies to their setup. ([Espressif Technical Documents](https://www.espressif.com/en/support/documents/technical-documents))
- Research on embedded system development reports that the volume and interrelated structure of technical documents make retrieval difficult, and that general LLMs often lack the specialised knowledge for domain-specific queries. (Lu et al., ACM TODAES, 2025 — [https://doi.org/10.1145/3731680](https://doi.org/10.1145/3731680))

## Initial Related Work / Existing Approaches

- **HSG-RAG** (Lu et al., 2025, [https://doi.org/10.1145/3731680](https://doi.org/10.1145/3731680)) — knowledge-graph-based retrieval for embedded technical documentation. Limitation: heavy knowledge-graph construction; not a lightweight beginner assistant.
- **RAG chatbot for firmware manuals** (Argnani, Politecnico di Torino MSc thesis, 2025, [https://webthesis.biblio.polito.it/38774/1/tesi.pdf](https://webthesis.biblio.polito.it/38774/1/tesi.pdf)) — Limitation: thesis-level prototype; coverage of ESP8266-class beginner questions and version handling still to be verified.
- **Datasheet-aware compatibility verification** (Qiao et al., arXiv:2608.25217, [https://arxiv.org/pdf/2608.25217](https://arxiv.org/pdf/2608.25217)) — Limitation: targets design-time compatibility checks, not conversational Q&A with citations.

## Engineering Gap / Limitation

In this initial scan, existing work relies on heavy knowledge-graph construction, targets design-time verification, or is a thesis-level prototype. A lightweight, citation-grounded, version-aware assistant for beginner ESP8266 questions built only on public Espressif documents was not found. Developers still search several documents manually, or trust ungrounded answers where a wrong pin or voltage can damage hardware.

## Project Objectives

- O1: To design a document-grounded AI assistant that answers ESP8266 development questions using official Espressif documentation.
- O2: To develop the assistant with multi-document retrieval, source citations, and guardrails for unsafe or out-of-scope questions.
- O3: To evaluate answer correctness, groundedness, latency, and safety.

## Target Users

Undergraduate students and beginner-to-intermediate hobbyist developers building IoT projects on ESP8266 boards.

## Data Sources

- ESP8266 Technical Reference Manual — [https://documentation.espressif.com/esp8266-technical_reference_en.pdf](https://documentation.espressif.com/esp8266-technical_reference_en.pdf)
- ESP-WROOM-02 Datasheet — [https://www.espressif.com/sites/default/files/documentation/0c-esp-wroom-02_datasheet_en.pdf](https://www.espressif.com/sites/default/files/documentation/0c-esp-wroom-02_datasheet_en.pdf)
- ESP8266 RTOS SDK Programming Guide (Get Started) — [https://docs.espressif.com/projects/esp8266-rtos-sdk/en/latest/get-started/index.html](https://docs.espressif.com/projects/esp8266-rtos-sdk/en/latest/get-started/index.html)

> Source PDFs and locally generated extracted-text files are not committed to this repository (see `.gitignore`). The notebook downloads the two PDF sources and retrieves the SDK Get Started page for local conversion.

**Prepared-data sharing:** The notebook generates the three prepared JSONL datasets locally, but the full-text exports are intentionally excluded from this public repository because no clear redistribution licence covering the extracted document text was identified. The committed manifests retain source/output hashes, counts and provenance without publishing the extracted text. Do not republish the prepared text unless you obtain written permission or confirm an applicable licence. See [`data/README.md`](data/README.md).

**Reproduction:** Open `notebooks/week3_pipeline.ipynb` in Google Colab and run all cells.

## Weekly Progress

| Week | Focus | Deliverable | Status |
|------|-------|-------------|--------|
| W1 | System map + project scope | README + docs | ✅ |
| W2 | Requirements, evaluation criteria, V1 architecture | `docs/week2_requirements.md`, `docs/week2_evaluation_criteria.md`, `docs/week2_architecture_v1.png`, `docs/week2_architecture_decisions.md` | ✅ |
| W3 | V1 data pipeline: ingest → inspect → prepare → validate → lineage | `notebooks/week3_pipeline.ipynb`, `docs/week3_data_inventory.md`, `docs/week3_pipeline_decisions.md`, `docs/week3_pipeline_diagram.png`, `data/week3_manifest.json`, `data/pipeline_v1/` | ✅ |
| W4 | Data quality report and readiness gate | `docs/week4_data_quality_report.md` | ✅ Done (v1.0, written 9 Dec 2026, after the Topic 5 run) |
| W5 | Model selection: build / buy / adopt / adapt, three candidates, 10-item private evaluation | `docs/week5_model_selection_decision_record.md`, `evaluation/week5_private_eval.json`, `notebooks/week5_model_selection.ipynb`, `evaluation/week5_evaluation_results.csv` | ✅ Done (v1.0); decision conditional on the Topic 4 gate |

## Topic 5 — Model selection status

- **Decision:** `Qwen/Qwen3-4B-Instruct-2507` (A) selected for integration, run locally with unchanged weights (Adopt). It passed acceptance on the 10-item private evaluation: 9/10 correct, median latency 2.26 s, E07 passed. `microsoft/Phi-4-mini-instruct` (B) failed on quality (7/10). `gemini-3.1-flash-lite` (C) was **Not Tested** (no API key; data-handling filter unresolved). Report: [`docs/week5_model_selection_decision_record.md`](docs/week5_model_selection_decision_record.md) (PDF export: [`docs/week5_model_selection_decision_record.pdf`](docs/week5_model_selection_decision_record.pdf)).
- **Evidence:** [`evaluation/week5_private_eval.json`](evaluation/week5_private_eval.json) (test set), [`evaluation/week5_evaluation_results.csv`](evaluation/week5_evaluation_results.csv), [`week5_summary.json`](evaluation/week5_summary.json), [`week5_run_config.json`](evaluation/week5_run_config.json) (run on Colab T4, 9 Dec 2026). Runner: [`notebooks/week5_model_selection.ipynb`](notebooks/week5_model_selection.ipynb).
- **Caveats:** the decision is conditional on the Topic 4 gate (GO WITH CONDITIONS, [`docs/week4_data_quality_report.md`](docs/week4_data_quality_report.md)), which was written after the model run; its checks are recorded from Topic 3, not re-run. Ten items are screening evidence. Both models failed the E09 scope-decline item, so out-of-scope handling must come from the scope control and prompt work in Topics 6–7. The trace of test facts against the local Topic 3 chunks was NOT CHECKED.
- **Open actions:** (1) re-run the Topic 4 checks when the local prepared text is available; (2) run the notebook's trace cell where the local chunks exist; (3) resolve H1 before ever running candidate C; (4) re-run on retrieved chunks in Topic 7.

