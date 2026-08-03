# Template fit: transfer_briefing v1.0

Measured against `/home/moritz/Nextcloud/Datasets/nlp_reports/run_full_corpus/exports/wiki/wiki.json`.
175 page(s), 20 document(s), 1559 visible fact(s).

**1058 of 1559 facts (67.9%) reached no section.** The template has nothing that asks for them.

**This number is not a target.** A section whose `must_cover` names the commonest words in the corpus drives it to zero and helps no reader. Read the distribution below. A section holding more than 33% of all facts is marked as a catch-all, and that is a finding rather than a success.

## Where the facts went

| Section | Facts | Share | Note |
|---|---:|---:|---|
| What is being transferred | 74 | 4.7% |  |
| What the receiving site must hold | 156 | 10.0% |  |
| Where there is room to move | 179 | 11.5% |  |
| What will cause trouble | 92 | 5.9% |  |
| What has not been decided | 0 | 0.0% | captured nothing |
| `_Unplaced` | 1058 | 67.9% | no section asked for these |

## Sections that captured nothing

A section with no facts is either a gap in the corpus or a section whose vocabulary the routing cannot use. The routing terms say which.

- **What has not been decided** — routes on: anything, decided, disagree, flags, leave, list, open, pending, questions, receiving, resolve, site, what

## What the template has no section for

Grouped by the kind of page the fact sits on and the relation it states.

| Entity type | Predicate | Facts | Example |
|---|---|---:|---|
| process parameter | has assigned study type | 36 | A-Mab concentration has assigned study type univariate. |
| process parameter | has characterization priority | 36 | A-Mab concentration has characterization priority Low. |
| process parameter | has initial risk priority number | 36 | A-Mab concentration has initial risk priority number 96. |
| process parameter | has prospective severity | 36 | A-Mab concentration has prospective severity 4. |
| process parameter | has set-point | 36 | A-Mab concentration has set-point 20. |
| process parameter | has study type | 36 | A-Mab concentration has study type univariate. |
| process parameter | has unit | 36 | A-Mab concentration has unit g/L. |
| process parameter | is classified because | 30 | A-Mab concentration is classified because No meaningful impact on the log-reduction or ag… |
| process parameter | has coded factor letter | 21 | Culture duration has coded factor letter E. |
| in-process attribute | has response-surface coefficient | 20 | Eluate-pool aggregate (Cation Exchange Chromatography) has response-surface coefficient 0… |
| source document | has version | 19 | PCMP-001 has version 1.0. |
| source document | has document class | 18 | PCMP-001 has document class Process Characterization Master Plan. |
| source document | has effective date | 18 | PCMP-001 has effective date 2026-07-24. |
| in-process attribute | has screening effect | 17 | Eluate-pool aggregate (Cation Exchange Chromatography) has screening effect 0.599. |
| process parameter | is studied in | 17 | Culture duration is studied in screening + RSM. |
| quality attribute | has screening effect | 17 | Acidic charge variants (deamidation) has screening effect -8.15 percentage points. |
| standard operating procedure | has type | 17 | SOP-1001 has type SOP. |
| process parameter | has final classification | 16 | A-Mab concentration has final classification GPP. |
| standard operating procedure | has title | 14 | SOP-2003 has title Operation of the Production Bioreactor (Fed-Batch). |
| analytical method | has title | 10 | AMV-3010 has title N-Glycan Map (2-AB HILIC-UPLC). |
| analytical method | has type | 10 | AMV-3010 has type Method validation. |
| quality attribute | has Tool #1 score | 10 | Acidic charge variants (deamidation) has Tool #1 score 4. |
| quality attribute | has Tool #2 severity | 10 | Acidic charge variants (deamidation) has Tool #2 severity 3. |
| quality attribute | has acceptance criterion | 10 | Acidic charge variants (deamidation) has acceptance criterion 18–40 % (CEX/icIEF). |
| quality attribute | has category | 10 | Acidic charge variants (deamidation) has category charge variant. |
| quality attribute | has criticality | 10 | Acidic charge variants (deamidation) has criticality VL. |
| quality attribute | has process capability index | 10 | Acidic charge variants (deamidation) has process capability index 4.26. |
| source document | rolls up into | 10 | PCP-004 rolls up into PCMR-001. |
| in-process attribute | has centre-point %CV | 8 | Eluate-pool aggregate (Cation Exchange Chromatography) has centre-point %CV 5.58. |
| in-process attribute | has response-surface model coefficient of determination | 8 | Eluate-pool aggregate (Cation Exchange Chromatography) has response-surface model coeffic… |
| in-process attribute | has screening model coefficient of determination | 8 | Eluate-pool aggregate (Cation Exchange Chromatography) has screening model coefficient of… |
| source document | has paired plan | 8 | PCR-003 has paired plan PCP-003. |
| source document | has paired report | 8 | PCP-003 has paired report PCR-003. |
| source document | records deviations | 8 | PCR-003 records deviations 2 deviations. |
| source document | reports the characterization of | 8 | PCR-003 reports the characterization of 9 process parameters. |
| unit operation | has planned characterization approach | 8 | Anion Exchange Chromatography has planned characterization approach Multivariate DoE (scr… |
| unit operation | has step number | 8 | Anion Exchange Chromatography has step number 8. |
| in-process attribute | has response-surface model adjusted coefficient of determination | 7 | Eluate-pool aggregate (Cation Exchange Chromatography) has response-surface model adjuste… |
| in-process attribute | has response-surface model predicted coefficient of determination | 7 | Eluate-pool aggregate (Cation Exchange Chromatography) has response-surface model predict… |
| in-process attribute | has screening model adjusted coefficient of determination | 7 | Eluate-pool aggregate (Cation Exchange Chromatography) has screening model adjusted coeff… |

228 further row(s) are not shown here. The JSON beside this file holds all 268.


## Terms that would capture the most

Each term is absent from every section's vocabulary. Adding one to a section's `must_cover` moves exactly the stated number of facts out of the unplaced pile and into that section. Which section should ask for it is a judgement, and nothing here makes it.

| Term | Facts it would capture | On pages of kind |
|---|---:|---|
| chromatography | 182 | in-process attribute, process parameter, process performance measure, standard operating procedure, and 1 more |
| exchange | 177 | in-process attribute, process parameter, process performance measure, quality attribute, and 2 more |
| quality | 167 | process parameter, quality attribute, unit operation, univariate study |
| unit | 141 | analytical method, process parameter, product, source document, and 1 more |
| source | 135 | source document |
| pool | 118 | in-process attribute, process parameter, process performance measure, unit operation |
| load | 115 | analytical method, in-process attribute, material lot, process parameter, and 2 more |
| coefficient | 112 | in-process attribute, process performance measure, quality attribute, source document |
| operation | 106 | process performance measure, source document, standard operating procedure, unit operation |
| screening | 104 | in-process attribute, material lot, process parameter, process performance measure, and 2 more |
| type | 100 | analytical method, process parameter, standard operating procedure |
| model | 96 | in-process attribute, planned analysis, process performance measure, quality attribute, and 1 more |
| response | 94 | in-process attribute, process performance measure, quality attribute |
| anion | 92 | in-process attribute, process parameter, process performance measure, standard operating procedure, and 1 more |
| surface | 91 | in-process attribute, process performance measure, quality attribute |
| hcp | 88 | analytical method, in-process attribute, process parameter, quality attribute, and 1 more |
| protein | 86 | analytical method, in-process attribute, process parameter, process performance measure, and 4 more |
| cation | 83 | in-process attribute, process parameter, process performance measure, quality attribute, and 2 more |
| determination | 80 | in-process attribute, process performance measure, quality attribute, source document |
| factor | 79 | in-process attribute, process parameter, process performance measure, quality attribute |
| eluate | 73 | in-process attribute, process parameter, unit operation |
| characterization | 72 | process parameter, source document, unit operation |
| priority | 72 | process parameter |
| performance | 71 | process parameter, process performance measure, product, source document, and 1 more |
| ph | 70 | in-process attribute, material lot, process parameter, quality attribute, and 2 more |
| filtration | 69 | in-process attribute, process parameter, process performance measure, quality attribute, and 2 more |
| pcr | 68 | source document |
| log | 67 | analytical method, in-process attribute, process parameter, quality attribute, and 2 more |
| yield | 65 | process parameter, process performance measure, product, unit operation |
| reduction | 64 | analytical method, in-process attribute, process parameter, quality attribute, and 2 more |
| pcp | 63 | source document |
| measure | 62 | process performance measure |
| point | 61 | in-process attribute, process parameter, process performance measure, quality attribute, and 1 more |
| mvm | 58 | analytical method, in-process attribute, process parameter, quality attribute, and 1 more |
| operating | 58 | in-process attribute, process parameter, standard operating procedure, univariate study |
| clearance | 57 | in-process attribute, process parameter, quality attribute, unit operation |
| viral | 57 | quality attribute, standard operating procedure, unit operation |
| number | 55 | process parameter, process performance measure, unit operation |
| multivariate | 54 | process parameter, source document, unit operation |
| xmulv | 53 | analytical method, in-process attribute, quality attribute, unit operation, and 1 more |

818 further row(s) are not shown here. The JSON beside this file holds all 858.


## Terms the stop list suppresses

These words are frequent in the unplaced pile and `report._TOO_COMMON` refuses to route by them. Both halves of that list were added after a measured defect. Shortening it would raise the score by reintroducing the defect, so the fix is richer section vocabulary instead.

| Term | Occurrences in the unplaced pile |
|---|---:|
| has | 834 |
| process | 626 |
| parameter | 367 |
| attribute | 301 |
| of | 172 |
| in | 169 |
| the | 140 |
| document | 135 |
| is | 108 |
| study | 86 |
| step | 85 |
| and | 60 |
| at | 38 |
| method | 35 |
| product | 33 |
| by | 29 |
| no | 29 |
| to | 29 |
| value | 28 |
| parameters | 25 |
| on | 19 |
| not | 16 |
| report | 16 |
| into | 14 |
| it | 13 |
| as | 11 |
| from | 11 |
| for | 10 |
| its | 8 |
| across | 7 |
| each | 7 |
| or | 7 |
| all | 6 |
| does | 6 |
| through | 6 |
| was | 6 |
| only | 5 |
| were | 5 |
| steps | 4 |
| this | 4 |

30 further row(s) are not shown here. The JSON beside this file holds all 70.

