# Ontology (proposal)

Read from 175 page(s) and 1559 fact(s) across 20 document(s), against schema version 1.9.

**Nothing here is adopted.** These are the names the wiki used and how they differ from `nlp_reports/models/`. A person decides what to accept, rename or reject. A loop that proposed a schema and adopted it would repeat the defect that made run 5 withdraw its verdict.

A label counts as recurring when 3 or more documents used it. The count that matters is documents, not mentions: forty mentions in one report is one author's habit, three documents reaching the same name without coordination is a shape in the domain.

## Kinds of thing the wiki used

| Name | Class | Documents | Pages | Already in the contract |
|---|---|---:|---:|---|
| source document | source | 20 | 20 | **no** |
| process parameter | concept | 17 | 37 | yes — `parameters` |
| unit operation | concept | 17 | 8 | yes — `process_steps` |
| designed experiment | record | 10 | 12 | yes — `studies` |
| standard operating procedure | reference | 9 | 20 | **no** |
| analytical method | reference | 9 | 10 | yes — `analytical_methods` |
| quality attribute | concept | 9 | 10 | yes — `quality_attributes` |
| process performance measure | concept | 9 | 8 | yes — `performance_measures` |
| in-process attribute | concept | 7 | 8 | yes — `quality_attributes` |
| scale-down model | record | 7 | 8 | yes — `equipment` |
| design space | record | 6 | 6 | yes — `design_spaces` |
| univariate study | record | 5 | 5 | **no** |
| product | concept | 4 | 1 | **no** |
| deviation | record | 2 | 5 | yes — `deviations` |
| material lot | record | 2 | 4 | **no** |
| planned analysis | record | 2 | 3 | **no** |
| manufacturing site | concept | 2 | 2 | yes — `sites` |
| transfer gap | record | 1 | 6 | **no** |
| company | concept | 1 | 1 | **no** |
| equipment | record | 1 | 1 | yes — `equipment` |

## Relations the wiki used

| Relation | Documents | Facts | Already in the contract |
|---|---:|---:|---|
| has document class | 19 | 19 | **no** |
| has version | 19 | 19 | **no** |
| has effective date | 18 | 18 | **no** |
| rolls up into | 10 | 10 | yes — `document_relationships` |
| has final classification | 8 | 37 | **no** |
| has normal operating range | 8 | 37 | **no** |
| has range studied | 8 | 37 | **no** |
| has set-point | 8 | 37 | **no** |
| has study type | 8 | 37 | **no** |
| has unit | 8 | 37 | **no** |
| is classified because | 8 | 37 | **no** |
| has type | 8 | 28 | **no** |
| is | 8 | 11 | **no** |
| is characterized as | 8 | 9 | **no** |
| has paired plan | 8 | 8 | **no** |
| has paired report | 8 | 8 | **no** |
| records deviations | 8 | 8 | **no** |
| reports the characterization of | 8 | 8 | **no** |
| has proven acceptable range | 7 | 28 | **no** |
| has title | 7 | 27 | **no** |
| governs | 7 | 12 | **no** |
| is qualified against | 7 | 7 | **no** |
| is qualified under | 7 | 7 | **no** |
| has screening effect | 6 | 40 | **no** |
| has coded factor letter | 6 | 22 | **no** |
| _... 345 more_ | | | |

## What the contract cannot hold

Induced from 20 document(s), holding out **nothing — a coverage number measured on these documents would be circular**.

**71 schema gap(s)** — no model in `nlp_reports/models/` holds this. Each needs a new field or a new object.

- `source document` (entity_type) — 20 document(s), 20 occurrence(s)
  - [doc_pcmp_001_master_plan_b21f7b88] PCMP-001 — | Document class  | Process Characterization Master Plan                                                      
  - [doc_pcmr_001_master_report_ee280d03] PCMR-001 — | Document class  | Process Characterization Master Report                                                    
- `has document class` (predicate) — 19 document(s), 19 occurrence(s)
  - [doc_pcmp_001_master_plan_b21f7b88] PCMP-001 → Process Characterization Master Plan — | Document class  | Process Characterization Master Plan                                                      
  - [doc_pcmr_001_master_report_ee280d03] PCMR-001 → Process Characterization Master Report — | Document class  | Process Characterization Master Report                                                    
- `has version` (predicate) — 19 document(s), 19 occurrence(s)
  - [doc_pcmp_001_master_plan_b21f7b88] PCMP-001 → 1.0 — | Version         | 1.0                                                                                       
  - [doc_pcmr_001_master_report_ee280d03] PCMR-001 → 1.0 — | Version         | 1.0                                                                                       
- `has effective date` (predicate) — 18 document(s), 18 occurrence(s)
  - [doc_pcmp_001_master_plan_b21f7b88] PCMP-001 → 2026-07-24 — | Effective date  | 2026-07-24                                                                                
  - [doc_pcp_003_bioreactor_78f59cca] PCP-003 → 2026-07-24 — | Effective date  | 2026-07-24                                                                                
- `standard operating procedure` (entity_type) — 9 document(s), 20 occurrence(s)
  - [doc_pcp_003_bioreactor_78f59cca] SOP-1001 — | SOP-1001    | Qualification of Scale-Down Models                               | SOP               |
  - [doc_pcp_004_harvest_35fd0c1e] SOP-2005 — | SOP-2005    | Harvest by Continuous Disk-Stack Centrifugation                  | SOP               |
- `has final classification` (predicate) — 8 document(s), 37 occurrence(s)
  - [doc_pcr_003_bioreactor_abb91265] Basal medium concentration → GPP — Basal medium concentration is a GPP, because platform multivariate work found no link to a quality attribute o
  - [doc_pcr_004_harvest_4059a33a] Centrifugation (rcf) → KPP — | Centrifugation (rcf)         | g      |        9000 | 8000–10000 | 6000–12000 | KPP     | univariate |
- `has normal operating range` (predicate) — 8 document(s), 37 occurrence(s)
  - [doc_pcp_003_bioreactor_78f59cca] Basal medium concentration → 1–1.4 — | Basal medium concentration | X           |        1.2  | 0.8–1.6         | 1–1.4     | multivariate |
  - [doc_pcp_004_harvest_35fd0c1e] Centrifugation (rcf) → 8000–10000 — | Centrifugation (rcf)         | g      |        9000 | 6000–12000      | 8000–10000 | univariate   |
- `has range studied` (predicate) — 8 document(s), 37 occurrence(s)
  - [doc_pcp_003_bioreactor_78f59cca] Basal medium concentration → 0.8–1.6 — | Basal medium concentration | X           |        1.2  | 0.8–1.6         | 1–1.4     | multivariate |
  - [doc_pcp_004_harvest_35fd0c1e] Centrifugation (rcf) → 6000–12000 — | Centrifugation (rcf)         | g      |        9000 | 6000–12000      | 8000–10000 | univariate   |
- `has set-point` (predicate) — 8 document(s), 37 occurrence(s)
  - [doc_pcp_003_bioreactor_78f59cca] Basal medium concentration → 1.2 — | Basal medium concentration | X           |        1.2  | 0.8–1.6         | 1–1.4     | multivariate |
  - [doc_pcp_004_harvest_35fd0c1e] Centrifugation (rcf) → 9000 — | Centrifugation (rcf)         | g      |        9000 | 6000–12000      | 8000–10000 | univariate   |
- `has study type` (predicate) — 8 document(s), 37 occurrence(s)
  - [doc_pcp_003_bioreactor_78f59cca] Basal medium concentration → multivariate — | Basal medium concentration | X           |        1.2  | 0.8–1.6         | 1–1.4     | multivariate |
  - [doc_pcp_004_harvest_35fd0c1e] Centrifugation (rcf) → univariate — | Centrifugation (rcf)         | g      |        9000 | 6000–12000      | 8000–10000 | univariate   |
- `has unit` (predicate) — 8 document(s), 37 occurrence(s)
  - [doc_pcp_003_bioreactor_78f59cca] Basal medium concentration → X — | Basal medium concentration | X           |        1.2  | 0.8–1.6         | 1–1.4     | multivariate |
  - [doc_pcp_004_harvest_35fd0c1e] Centrifugation (rcf) → g — | Centrifugation (rcf)         | g      |        9000 | 6000–12000      | 8000–10000 | univariate   |
- `is classified because` (predicate) — 8 document(s), 37 occurrence(s)
  - [doc_pcr_003_bioreactor_abb91265] Basal medium concentration → because platform multivariate work — Basal medium concentration is a GPP, because platform multivariate work found no link to a quality attribute o
  - [doc_pcr_004_harvest_4059a33a] Centrifugation (rcf) → it governs recovery, centrate/ filtrate clarity and filter capacity — Each governs recovery, centrate/ filtrate clarity and filter capacity (process performance and feed consistenc
- `has type` (predicate) — 8 document(s), 28 occurrence(s)
  - [doc_pcp_003_bioreactor_78f59cca] AMV-3010 → Method validation — | AMV-3010    | N-Glycan Map (2-AB HILIC-UPLC)                                   | Method validation |
  - [doc_pcp_004_harvest_35fd0c1e] AMV-3015 → Method validation — | AMV-3015    | Turbidity by Nephelometry (NTU)                                  | Method validation |
- `is` (predicate) — 8 document(s), 11 occurrence(s)
  - [doc_pcp_008_aex_25ebdb86] Anion Exchange Chromatography → the final chromatographic step of the purification train — AEX is the final chromatographic step of the purification train and is operated in flow-through mode, so that 
  - [doc_pcp_010_ufdf_a1d7c8cd] Ultrafiltration / Diafiltration → a tangential-flow-filtration step — Ultrafiltration / diafiltration is the final drug-substance operation of the A-Mab train: a tangential-flow-fi
- `is characterized as` (predicate) — 8 document(s), 9 occurrence(s)
  - [doc_pcp_007_cex_92ce8a39] Eluate-pool aggregate (Cation Exchange Chromatography) → the primary response of the study — Because aggregate can be elevated in the incoming pool, the study is designed to demonstrate the aggregate-cle
  - [doc_pcp_009_virus_filtration_10c80e5c] MVM log reduction factor (Small-Virus Retentive Filtration) → the primary response of the study — Because virus filtration is the principal MVM-removal mechanism, the study is designed to demonstrate the MVM-
- `has paired plan` (predicate) — 8 document(s), 8 occurrence(s)
  - [doc_pcr_003_bioreactor_abb91265] PCR-003 → PCP-003 — This report presents the executed characterization of the step against its plan (PCP-003), and all studies wer
  - [doc_pcr_004_harvest_4059a33a] PCR-004 → PCP-004 — The study was executed under the Process Characterization Plan
PCP-004
on a qualified bench-scale clarificatio
- `has paired report` (predicate) — 8 document(s), 8 occurrence(s)
  - [doc_pcp_003_bioreactor_78f59cca] PCP-003 → PCR-003 — The executed studies and their analysis will be reported in PCR-003.
  - [doc_pcp_004_harvest_35fd0c1e] PCP-004 → PCR-004 — | PCR-004       | Process Characterization Report (Harvest and Clarification (Step 4)) | Sibling — paired docu
- `records deviations` (predicate) — 8 document(s), 8 occurrence(s)
  - [doc_pcr_003_bioreactor_abb91265] PCR-003 → 2 deviations — 2 deviations were recorded during execution (§13).
  - [doc_pcr_004_harvest_4059a33a] PCR-004 → none — No deviations from
PCP-004
were recorded
- `reports the characterization of` (predicate) — 8 document(s), 8 occurrence(s)
  - [doc_pcr_003_bioreactor_abb91265] PCR-003 → 9 process parameters — 9 process parameters were characterized and classified, of which 5 are well-controlled critical process parame
  - [doc_pcr_004_harvest_4059a33a] PCR-004 → 3 process parameters — 3 process parameters were evaluated one factor at a time.
- `has proven acceptable range` (predicate) — 7 document(s), 28 occurrence(s)
  - [doc_pcr_004_harvest_4059a33a] Centrifugation (rcf) → 6000–12000 — | Centrifugation (rcf)         | g      |        9000 | 8000–10000 | 6000–12000 | KPP     | univariate |
  - [doc_pcr_005_protein_a_506797e8] Bed height → 10–30 — | Bed height            | cm        |       20    | 15–25   | 10–30   | GPP     | univariate   |
- `has title` (predicate) — 7 document(s), 27 occurrence(s)
  - [doc_pcp_003_bioreactor_78f59cca] AMV-3010 → N-Glycan Map (2-AB HILIC-UPLC) — | AMV-3010    | N-Glycan Map (2-AB HILIC-UPLC)                                   | Method validation |
  - [doc_pcp_004_harvest_35fd0c1e] AMV-3015 → Turbidity by Nephelometry (NTU) — | AMV-3015    | Turbidity by Nephelometry (NTU)                                  | Method validation |
- `governs` (predicate) — 7 document(s), 12 occurrence(s)
  - [doc_pcp_004_harvest_35fd0c1e] Post-clarification turbidity → Feed clarity presented to Protein A — | Post-clarification turbidity                | Feed clarity presented to Protein A           | NOR 1–10 NTU (
  - [doc_pcp_006_viral_inactivation_d4455ccf] PCP-006 → execution only — This plan governs execution only — the results are reported in the paired Process Characterization Report (
- `is qualified against` (predicate) — 7 document(s), 7 occurrence(s)
  - [doc_pcp_006_viral_inactivation_d4455ccf] Small-scale inactivation model → at-scale reference data — Prior to characterization the SDM will be qualified against at-scale reference data (
  - [doc_pcp_007_cex_92ce8a39] Scale-down cation-exchange column → at-scale reference data — Prior to characterization the SDM will be qualified against at-scale reference data (
- `is qualified under` (predicate) — 7 document(s), 7 occurrence(s)
  - [doc_pcp_006_viral_inactivation_d4455ccf] Small-scale inactivation model → SOP-1001 — Prior to characterization the SDM will be qualified against at-scale reference data (
SOP-1001
  - [doc_pcp_007_cex_92ce8a39] Scale-down cation-exchange column → SOP-1001 — Prior to characterization the SDM will be qualified against at-scale reference data (
SOP-1001
- `has screening effect` (predicate) — 6 document(s), 40 occurrence(s)
  - [doc_pcr_003_bioreactor_abb91265] Acidic charge variants (deamidation) → -8.15 percentage points — | C      |    -8.15 |  -4.08  |       0.239 | -17    |  0.000441 | ***    |
  - [doc_pcr_005_protein_a_506797e8] Eluate-pool HCP → -8840 — | B      |    -8840 | -4420   |         350 | -12.6   |  1.45e-06 | ***    |

**0 mapper gap(s)** — a model already holds this and the mapper does not reach it. These are cheaper to fix and are not schema changes.


277 label(s) fell below the 3-document threshold and are recorded in `ontology_proposal.json` rather than dropped. A label at two documents today is a candidate after the next document set.

## Names the wiki treated as the same thing

The wiki's own statement that two spellings mean one entity. These are the merges a reviewer should check first, because a wrong merge joins two parameters a reader must keep apart.

- **A-Mab** — also: A-Mab drug substance, A-Mab DS
- **Clarification step yield** — also: Product (step) yield, Clarification yield
- **Eluate-pool HCP** — also: Pool HCP, eluate HCP
- **Operating region (Anion Exchange Chromatography)** — also: Design space (Anion Exchange Chromatography)
- **Operating region (Cation Exchange Chromatography)** — also: Design space (Cation Exchange Chromatography)
- **Operating region (Protein A Chromatography)** — also: Design space (Protein A Chromatography)
- **Operating region (Small-Virus Retentive Filtration)** — also: Design space (Small-Virus Retentive Filtration)
- **PCMP-001** — also: Process Characterization Master Plan
- **PCMR-001** — also: Process Characterization Master Report
- **PCP-003** — also: Process Characterization Plan: Production Bioreactor (Step 3)
- **PCP-004** — also: Process Characterization Plan: Harvest and Clarification (Step 4)
- **PCP-005** — also: Process Characterization Plan: Protein A Chromatography (Step 5)
- **PCP-006** — also: Process Characterization Plan: Low-pH Viral Inactivation (Step 6)
- **PCP-007** — also: Process Characterization Plan: Cation Exchange Chromatography (Step 7)
- **PCP-008** — also: Process Characterization Plan: Anion Exchange Chromatography (Step 8)
- **PCP-009** — also: Process Characterization Plan: Small-Virus Retentive Filtration (Step 9)
- **PCP-010** — also: Process Characterization Plan: Ultrafiltration / Diafiltration (Step 10)
- **PCR-004** — also: Process Characterization Report: Harvest and Clarification (Step 4)
- **PCR-005** — also: Process Characterization Report: Protein A Chromatography (Step 5)
- **PCR-006** — also: Process Characterization Report: Low-pH Viral Inactivation (Step 6)
- **PCR-007** — also: Process Characterization Report: Cation Exchange Chromatography (Step 7)
- **PCR-008** — also: Process Characterization Report: Anion Exchange Chromatography (Step 8)
- **PCR-009** — also: Process Characterization Report: Small-Virus Retentive Filtration (Step 9)
- **PCR-010** — also: Process Characterization Report: Ultrafiltration / Diafiltration (Step 10)
- **PTP-001** — also: Process Transfer Plan (A-Mab Drug Substance)

## Contract names no document used

Not a defect. A name can be right and unused across eight documents. It is here so a reviewer can decide whether a bucket earns its place.

`process capability`, `modular contribution`, `statistical model fit`, `document relationship`, `explicit non-claim`, `control strategy element`, `step_has_quality_attribute`, `attribute_measured_by_method`, `batch_used_in_validation`, `transfer_has_gap`
