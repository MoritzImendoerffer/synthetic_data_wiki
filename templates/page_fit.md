# Page fit: section coverage and page depth

Measured against `/home/moritz/Nextcloud/Datasets/nlp_reports/run_full_corpus/exports/wiki/wiki.json`.
175 page(s) of 20 kind(s), 20 document(s), 1559 visible fact(s), 78,302 character(s) of claim text.

**Section coverage: 218 of 593 sections hold a cited element.** This is the primary figure, because its denominator is one the documents chose. Nothing this pipeline does can raise a document's section count, so padding a page moves this number by nothing.

**Nothing here is a target and this report computes no score.** A page can be padded to any depth, and a counting metric moves on its own: two builds of this corpus from byte-identical prompts gave 254 facts and then 353, with the same content. A per-kind change of a few facts is noise. Read the spread, then read the pages named below.

**If page depth rises and section coverage does not, the pages were padded.**

## How much of each document the wiki cites

A section counts as covered when one of its elements is named by one fact's citation. One element covers the whole section, so this is generous: it asks whether the wiki reached a section at all. Worst-covered first.

A document with no parse reports `n/a`. Coverage needs the document's own section count as its denominator, and printing 0 instead would claim the wiki covers nothing there.

| Document | Title | Sections covered | Share | Facts | No element cited | Unresolved |
|---|---|---|---:|---:|---:|---:|
| doc_pcr_003_bioreactor_abb91265 | Process Characterization Report | 9 of 43 | 21% | 103 | 0 | 0 |
| doc_pcmr_001_master_report_ee280d03 | Process Characterization Master Report | 4 of 15 | 27% | 40 | 0 | 0 |
| doc_pcp_003_bioreactor_78f59cca | Process Characterization Plan | 10 of 37 | 27% | 116 | 0 | 0 |
| doc_pcmp_001_master_plan_b21f7b88 | Process Characterization Master Plan | 5 of 18 | 28% | 73 | 0 | 0 |
| doc_pcp_010_ufdf_a1d7c8cd | Process Characterization Plan | 7 of 25 | 28% | 34 | 0 | 0 |
| doc_pcp_005_protein_a_526421aa | Process Characterization Plan | 8 of 28 | 29% | 64 | 0 | 0 |
| doc_pcp_006_viral_inactivation_d4455ccf | Process Characterization Plan | 8 of 28 | 29% | 45 | 0 | 0 |
| doc_pcp_007_cex_92ce8a39 | Process Characterization Plan | 8 of 28 | 29% | 50 | 0 | 0 |
| doc_pcp_009_virus_filtration_10c80e5c | Process Characterization Plan | 9 of 28 | 32% | 32 | 0 | 0 |
| doc_pcr_008_aex_9fbdd08e | Process Characterization Report | 14 of 43 | 33% | 145 | 0 | 0 |
| doc_pcr_009_virus_filtration_ca3b5d67 | Process Characterization Report | 13 of 37 | 35% | 73 | 0 | 0 |
| doc_pcp_004_harvest_35fd0c1e | Process Characterization Plan | 9 of 25 | 36% | 42 | 0 | 0 |
| doc_pcr_010_ufdf_9c6cbf71 | Process Characterization Report | 11 of 30 | 37% | 39 | 0 | 0 |
| doc_ra_001_risk_assessment_a063b6e7 | Pre-Characterization Process Risk Asses… | 6 of 16 | 38% | 168 | 0 | 0 |
| doc_ptp_001_transfer_b7874de5 | Process Transfer Plan | 8 of 21 | 38% | 47 | 0 | 0 |
| doc_pcr_007_cex_79aefda9 | Process Characterization Report | 17 of 37 | 46% | 99 | 0 | 0 |
| doc_pcr_006_viral_inactivation_57b04fdc | Process Characterization Report | 18 of 37 | 49% | 85 | 0 | 0 |
| doc_pcp_008_aex_25ebdb86 | Process Characterization Plan | 15 of 30 | 50% | 103 | 0 | 0 |
| doc_pcr_004_harvest_4059a33a | Process Characterization Report | 17 of 30 | 57% | 67 | 0 | 0 |
| doc_pcr_005_protein_a_506797e8 | Process Characterization Report | 22 of 37 | 59% | 134 | 0 | 0 |

## Counts the corpus states about itself

**9 of 10 agree.** These are the only figures here with a denominator the corpus wrote down rather than one this project invented. They are strong evidence and there are few of them, so they check the wiki and never score it.

A corpus that declares no count reports `n/a`, never 0. Nothing was checked, which is not the same as nothing agreeing.

A claim is checked at two scopes, because the sentence does not say which it means. A master plan counting parameters counts the corpus; a report counting parameters counts itself. Both numbers are shown and `Agrees at` names the reading that held.

| Page | Claim | Says | Kind | In the wiki | Citing that document | Agrees at |
|---|---|---:|---|---:|---:|---|
| A-Mab | has characterized process parameters | 37 | process parameter | 37 | 0 | corpus |
| A-Mab | has process train of | 8 | unit operation | 8 | 0 | corpus |
| PCMP-001 | governs the characterization of | 37 | process parameter | 37 | 0 | corpus |
| PCR-003 | records deviations | 2 | deviation | 5 | 2 | document |
| PCR-003 | reports the characterization of | 9 | process parameter | 37 | 9 | document |
| PCR-004 | reports the characterization of | 3 | process parameter | 37 | 3 | document |
| PCR-008 | reports the characterization of | 5 | process parameter | 37 | 5 | document |
| PCR-010 | reports the characterization of | 3 | process parameter | 37 | 3 | document |
| Production Bioreactor | has parameters in scope | 9 | process parameter | 37 | 9 | document |
| Production Bioreactor | has quality attributes assigned | 7 | quality attribute | 10 | 0 | neither |

### Numbers this check refused to read

52 number(s) are followed by a noun that matches no entity kind. They are listed rather than dropped, because a candidate dropped in silence is indistinguishable from one that was never there.

**Nothing here is interpreted.** `value.parse` once read `DEV-008-03` as the range 3 to 8 and `SOP-2008` as the year 2008, because it took the first number it saw. Most rows below are units. Some are real counts this rule cannot reach, such as `drug-substance CQAs`, which no `entity_type` spells that way. Deciding which is which is a reader's judgement.

| Number | Noun | Page | Claim |
|---:|---|---|---|
| 8 | axial runs | Response-surface design (Anion Exchange Chromatography) | 8 axial runs |
| 4 | centre points | Response-surface design (Anion Exchange Chromatography) | 4 centre points |
| 3 | centre points | Screening design (Anion Exchange Chromatography) | 3 centre points |
| 20 | combinations | Production Bioreactor | all 20 combinations |
| 15 | days | Design space (Production Bioreactor) | 15 days |
| 10 | drug-substance CQAs | A-Mab | 10 drug-substance CQAs |
| 10 | drug-substance CQAs | PCMP-001 | 37 process parameters against 10 drug-substance CQAs |
| 16 | factorial runs | Response-surface design (Anion Exchange Chromatography) | 16 factorial runs |
| 75 | g | A-Mab | 75 g/L |
| 75 | g | Ultrafiltration / Diafiltration | 75 g/L |
| 81 | grid points | Proven acceptable range analysis (Anion Exchange Chromatography) | 2,000 draws at each of 81 grid points |
| 36 | hours | DEV-008-01 | 36 hours |
| 3 | in total | DEV-008-02 | 3 in total |
| 105 | L | Filtration volume (load) | 105 L/m² |
| 105 | L | Operating region (Small-Virus Retentive Filtration) | 105 L/m² |
| 0 | log₁₀ | Low-pH Viral Inactivation | 0 log₁₀ |
| 4 | main effects and | Screening design (Anion Exchange Chromatography) | all 4 main effects and all 6 two-factor interactions |
| 120 | mAU | DEV-008-02 | 120 mAU |
| 180 | mAU | DEV-008-02 | 180 mAU |
| 40 | mmHg | Design space (Production Bioreactor) | 40 mmHg |
| 150 | ng | DEV-008-01 | 150 ng/mg |
| 36 | ng | DEV-008-01 | 36 ng/mg |
| 117 | ng | Eluate-pool HCP (Cation Exchange Chromatography) | 117 ng/mg |
| 134 | ng | Eluate-pool HCP (Cation Exchange Chromatography) | approximately 134 ng/mg |
| 100 | ng | Operating region (Protein A Chromatography) | the polishing steps clear the drug-substance HCP to its ≤ 1… |
| 5 | NTU | Post-clarification turbidity | 5 NTU |
| 5 | of the | Production Bioreactor | 5 of the 9 parameters |
| 3 | parameters | PCP-004 | 3 parameters |
| 9 | parameters | Production Bioreactor | 5 of the 9 parameters |
| 3 | parameters | Univariate ranging (Ultrafiltration / Diafiltration) | 3 parameters |
| 95 | per cent predictive | Proven acceptable range analysis (Anion Exchange Chromatography) | the 95 per cent predictive interval |
| 8 | per-unit-operation reports | PCMR-001 | the 8 per-unit-operation reports (PCR-003 … PCR-010) |
| 5 | ppm limit | Leached Protein A | far below its 5 ppm limit |
| 1 | Process Design Report | PCR-004 | the Stage 1 Process Design Report of PDA TR 60 §3.11 |
| 1 | Process Design Report | PCR-005 | the Stage 1 Process Design Report of PDA TR 60 §3.11 |
| 5 | qualification batches | PPQ and batch strategy | 5 qualification batches |
| 3 | replicates under AMV-3010 | DEV-003-02 | 3 replicates under AMV-3010 |
| 28 | runs | Response-surface design (Anion Exchange Chromatography) | 28 runs |
| 28 | runs | Response-surface design (Cation Exchange Chromatography) | 28 runs |
| 18 | runs | Response-surface design (Low-pH Viral Inactivation) | 18 runs |

12 further row(s) are not shown here. The JSON beside this file holds all 52.


## What each kind of page carries

`Facts per page` is the smallest, the median and the largest page of that kind. A wide spread means the kind is not being treated consistently.

| Kind | Pages | Facts | Facts per page | Claim characters | No facts at all |
|---|---:|---:|---|---:|---:|
| process parameter | 37 | 516 | 11 / 14 / 19 | 19,086 |  |
| source document | 20 | 151 | 4 / 7 / 18 | 7,309 |  |
| standard operating procedure | 20 | 39 | 1 / 2 / 2 | 3,371 |  |
| designed experiment | 12 | 73 | 5 / 5 / 10 | 4,482 |  |
| analytical method | 10 | 35 | 2 / 3.5 / 5 | 2,020 |  |
| quality attribute | 10 | 195 | 11 / 17 / 33 | 8,606 |  |
| in-process attribute | 8 | 162 | 9 / 20 / 30 | 8,010 |  |
| process performance measure | 8 | 71 | 3 / 7 / 24 | 3,601 |  |
| scale-down model | 8 | 39 | 4 / 5 / 6 | 3,091 |  |
| unit operation | 8 | 121 | 11 / 14.5 / 21 | 7,169 |  |
| design space | 6 | 38 | 5 / 6 / 9 | 2,633 |  |
| transfer gap | 6 | 24 | 4 / 4 / 4 | 2,285 |  |
| deviation | 5 | 36 | 6 / 7 / 9 | 2,309 |  |
| univariate study | 5 | 13 | 2 / 3 / 3 | 1,369 |  |
| material lot | 4 | 8 | 2 / 2 / 2 | 567 |  |
| planned analysis | 3 | 12 | 3 / 3 / 6 | 1,013 |  |
| manufacturing site | 2 | 6 | 3 / 3 / 3 | 428 |  |
| company | 1 | 1 | 1 / 1 / 1 | 93 |  |
| equipment | 1 | 1 | 1 / 1 / 1 | 117 |  |
| product | 1 | 18 | 18 / 18 / 18 | 743 |  |

## How the facts are spread inside each kind

One entry per fact count, as `facts×pages`. A kind whose pages all move up together has been rewritten. A kind whose median holds while one page grows has been padded.

- **process parameter** (37 pages) — 11×4, 12×4, 13×5, 14×10, 15×8, 16×5, 19×1
- **source document** (20 pages) — 4×2, 5×3, 6×2, 7×4, 8×5, 9×2, 12×1, 18×1
- **standard operating procedure** (20 pages) — 1×1, 2×19
- **designed experiment** (12 pages) — 5×8, 6×1, 8×1, 9×1, 10×1
- **analytical method** (10 pages) — 2×4, 3×1, 4×1, 5×4
- **quality attribute** (10 pages) — 11×2, 16×3, 18×1, 20×1, 22×1, 32×1, 33×1
- **in-process attribute** (8 pages) — 9×1, 13×1, 19×2, 21×1, 24×1, 27×1, 30×1
- **process performance measure** (8 pages) — 3×1, 4×2, 6×1, 8×1, 9×1, 13×1, 24×1
- **scale-down model** (8 pages) — 4×3, 5×3, 6×2
- **unit operation** (8 pages) — 11×2, 13×1, 14×1, 15×1, 18×2, 21×1
- **design space** (6 pages) — 5×2, 6×2, 7×1, 9×1
- **transfer gap** (6 pages) — 4×6
- **deviation** (5 pages) — 6×2, 7×1, 8×1, 9×1
- **univariate study** (5 pages) — 2×2, 3×3
- **material lot** (4 pages) — 2×4
- **planned analysis** (3 pages) — 3×2, 6×1
- **manufacturing site** (2 pages) — 3×2
- **company** (1 pages) — 1×1
- **equipment** (1 pages) — 1×1
- **product** (1 pages) — 18×1

## The thinnest pages of each kind

Fewest facts first. A page here is not wrong. It is the page to read when asking whether the corpus says little about this thing or the extractor found little.

- **process parameter** — Basal medium concentration, Dissolved oxygen, Initial viable cell conc., Nutrient feed-1 volume, A-Mab concentration
- **source document** — PCMR-001, PCR-003, PCP-009, PCP-010, PTP-001
- **standard operating procedure** — SOP-2013, SOP-1001, SOP-1002, SOP-2003, SOP-2004
- **designed experiment** — Response-surface design (Cation Exchange Chromatography), Response-surface design (Low-pH Viral Inactivation), Response-surface design (Protein A Chromatography), Response-surface design (Small-Virus Retentive Filtration), Screening design (Cation Exchange Chromatography)
- **analytical method** — AMV-3010, AMV-3013, AMV-3018, AMV-3019, AMV-3011
- **quality attribute** — Host Cell Protein (HCP), Residual DNA, Afucosylation, High Mannose, Viral clearance — MVM (parvovirus)
- **in-process attribute** — XMuLV log reduction factor (Small-Virus Retentive Filtration), XMuLV log reduction factor (Anion Exchange Chromatography), Eluate-pool HCP (Cation Exchange Chromatography), MVM log reduction factor (Small-Virus Retentive Filtration), MVM log reduction factor (Anion Exchange Chromatography)
- **process performance measure** — Buffer-exchange completeness, Depth-filter throughput, Step yield (Ultrafiltration / Diafiltration), Clarification step yield, Step yield (Small-Virus Retentive Filtration)
- **scale-down model** — Bench-scale UF/DF model, Scale-down cation-exchange column, Small-scale spiking model, Scale-down anion-exchange column, Scale-down virus-filtration model
- **unit operation** — Cation Exchange Chromatography, Low-pH Viral Inactivation, Small-Virus Retentive Filtration, Ultrafiltration / Diafiltration, Protein A Chromatography
- **design space** — Design space (Low-pH Viral Inactivation), Operating region (Cation Exchange Chromatography), Operating region (Protein A Chromatography), Operating region (Small-Virus Retentive Filtration), Operating region (Anion Exchange Chromatography)
- **transfer gap** — GAP-01, GAP-02, GAP-03, GAP-04, GAP-05
- **deviation** — DEV-003-01, DEV-003-02, DEV-008-03, DEV-008-01, DEV-008-02
- **univariate study** — Univariate assessment (Elution flow rate), Univariate assessment (Initial viable cell concentration), Univariate assessment (A-Mab concentration), Univariate assessment (Operating flow rate), Univariate ranging (Ultrafiltration / Diafiltration)
- **material lot** — LOT-BUF-8815, LOT-CEX-8842, LOT-CEX-8851, LOT-FED-3120
- **planned analysis** — PPQ and batch strategy, Site-equivalency analysis, Proven acceptable range analysis (Anion Exchange Chromatography)
- **manufacturing site** — Novacyte Biologics — Cambridge, MA (Development), Novacyte Biologics — Grafton, WI (Commercial DS)
- **company** — Novacyte Biologics
- **equipment** — EQ-BRX-205
- **product** — A-Mab

## Every page, thinnest first

| Page | Kind | Facts | Claim characters | Documents cited |
|---|---|---:|---:|---:|
| Novacyte Biologics | company | 1 | 93 | 1 |
| EQ-BRX-205 | equipment | 1 | 117 | 1 |
| SOP-2013 | standard operating procedure | 1 | 149 | 1 |
| AMV-3010 | analytical method | 2 | 165 | 1 |
| AMV-3013 | analytical method | 2 | 151 | 1 |
| AMV-3018 | analytical method | 2 | 175 | 1 |
| AMV-3019 | analytical method | 2 | 168 | 1 |
| LOT-BUF-8815 | material lot | 2 | 107 | 1 |
| LOT-CEX-8842 | material lot | 2 | 162 | 1 |
| LOT-CEX-8851 | material lot | 2 | 142 | 1 |
| LOT-FED-3120 | material lot | 2 | 156 | 1 |
| SOP-1001 | standard operating procedure | 2 | 140 | 1 |
| SOP-1002 | standard operating procedure | 2 | 186 | 1 |
| SOP-2003 | standard operating procedure | 2 | 172 | 1 |
| SOP-2004 | standard operating procedure | 2 | 150 | 1 |
| SOP-2005 | standard operating procedure | 2 | 166 | 1 |
| SOP-2006 | standard operating procedure | 2 | 162 | 1 |
| SOP-2007 | standard operating procedure | 2 | 180 | 1 |
| SOP-2008 | standard operating procedure | 2 | 186 | 1 |
| SOP-2009 | standard operating procedure | 2 | 166 | 1 |
| SOP-2010 | standard operating procedure | 2 | 196 | 1 |
| SOP-2011 | standard operating procedure | 2 | 194 | 1 |
| SOP-2012 | standard operating procedure | 2 | 237 | 1 |
| SOP-2103 | standard operating procedure | 2 | 171 | 1 |
| SOP-3010 | standard operating procedure | 2 | 160 | 1 |
| SOP-3011 | standard operating procedure | 2 | 138 | 1 |
| SOP-3012 | standard operating procedure | 2 | 150 | 1 |
| SOP-3013 | standard operating procedure | 2 | 136 | 1 |
| SOP-3014 | standard operating procedure | 2 | 132 | 1 |
| SOP-4001 | standard operating procedure | 2 | 200 | 1 |
| Univariate assessment (Elution flow rate) | univariate study | 2 | 254 | 1 |
| Univariate assessment (Initial viable cell concentration) | univariate study | 2 | 256 | 1 |
| AMV-3011 | analytical method | 3 | 207 | 2 |
| Novacyte Biologics — Cambridge, MA (Development) | manufacturing site | 3 | 219 | 2 |
| Novacyte Biologics — Grafton, WI (Commercial DS) | manufacturing site | 3 | 209 | 2 |
| PPQ and batch strategy | planned analysis | 3 | 297 | 1 |
| Site-equivalency analysis | planned analysis | 3 | 291 | 1 |
| Buffer-exchange completeness | process performance measure | 3 | 197 | 2 |
| Univariate assessment (A-Mab concentration) | univariate study | 3 | 320 | 1 |
| Univariate assessment (Operating flow rate) | univariate study | 3 | 290 | 1 |

135 further row(s) are not shown here. The JSON beside this file holds all 175.

