# NEO demo knowledge library

**Purpose:** offline demonstrations of department routing, evidence retrieval, checklist generation and workflow support.

**Important:** every generated record is synthetic. The clinical trial scenarios are not real studies or patient reports. Quality-event cases are not GMP records, FDA Form 483 observations, actual deviations, OOS/OOT results or CAPAs. Do not train or validate a regulated decision system using this demo corpus.

## Included
- 200 synthetic clinical-trial workflow scenarios spanning 50 conditions and four development phases. They contain workflow prompts, expected source documents, data governance checks and explicit prohibited inferences—not efficacy results or patient data.
- 120 synthetic quality-event training cases: 40 deviation, 40 OOS and 40 OOT examples.
- 15 department starter playbooks mapped to the offline core registry. These are not SOPs or exhaustive compliance checklists.
- Official-source register with publisher, jurisdiction, URL, date/status notes and department mapping.
- Three short source-linked summaries of public 2026 FDA warning letters (Curia New York, Reliance Life Sciences and Dabur India), kept separate from synthetic records. These are not Form FDA 483 documents.

## Safe use
1. Keep `SYNTHETIC` labels visible in the UI and exports.
2. Use official source links and controlled current site procedures for any real work.
3. Do not import identifiable patient data, confidential sponsor records, proprietary company reports or real inspection material without authorization and privacy/security review.
4. Drafts and risk flags require qualified human review. NEO must not make final clinical, batch-release, regulatory-submission or product-disposition decisions.
5. Draft consultations must not be represented as effective requirements.

## Loading into the local evidence store
Run the offline-core CLI from the `offline-core` directory and ingest the `demo-library` directory. JSON files are indexed as source text; the structured JSON remains available for direct inspection and future typed loaders.
