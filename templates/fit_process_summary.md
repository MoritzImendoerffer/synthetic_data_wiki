# Template fit: process_summary v1.0

Measured against `/home/moritz/Nextcloud/Datasets/nlp_reports/run_full_corpus/exports/wiki/wiki.json`.
175 page(s), 20 document(s), 1559 visible fact(s).

**478 of 1559 facts (30.7%) reached no section.** The template has nothing that asks for them.

**This number is not a target.** A section whose `must_cover` names the commonest words in the corpus drives it to zero and helps no reader. Read the distribution below. A section holding more than 33% of all facts is marked as a catch-all, and that is a finding rather than a success.

## Where the facts went

| Section | Facts | Share | Note |
|---|---:|---:|---|
| Scope and documents | 216 | 13.9% | **148 of its facts came in on `source`** |
| The process and its parameters | 421 | 27.0% |  |
| Quality attributes and how they are controlled | 245 | 15.7% | **187 of its facts came in on `quality`** |
| What the studies show | 156 | 10.0% | **86 of its facts came in on `design`** |
| Where the documents disagree | 0 | 0.0% | captured nothing |
| What these documents do not establish | 43 | 2.8% | **40 of its facts came in on `set`** |
| `_Unplaced` | 478 | 30.7% | no section asked for these |

## What carried each section

Which of a section's own terms brought facts into it, commonest first. A fact matching several terms is counted under each, so these do not sum to the section's total.

**A section routes on its heading and its purpose, not only on `must_cover`.** `report._section_terms` reads all three, so a sentence written for a human reader becomes routing vocabulary. A section added on 2026-07-31 took 35 of its 87 facts on the word `characterization`, which appeared only in the purpose its reviewer wrote.

- **Scope and documents** (216) — `source` 148, `scale` 63, `site` 11, `manufacturing` 8, `scope` 8, `covers` 3  ← one term carries most of it
- **The process and its parameters** (421) — `unit` 163, `operating` 137, `range` 133, `operation` 128, `normal` 49, `acceptable` 38
- **Quality attributes and how they are controlled** (245) — `quality` 187, `analytical` 32, `acceptance` 18, `criterion` 17, `controlled` 11, `cqa` 10  ← one term carries most of it
- **What the studies show** (156) — `design` 86, `yield` 68, `clearance` 9, `capability` 3  ← one term carries most of it
- **What these documents do not establish** (43) — `set` 40, `claim` 1, `single` 1, `without` 1  ← one term carries most of it

## Sections that captured nothing

A section with no facts is either a gap in the corpus or a section whose vocabulary the routing cannot use. The routing terms say which.

- **Where the documents disagree** — routes on: citations, different, disagree, dispute, every, list, place, says, state, subject, things, what

## What the template has no section for

Grouped by the kind of page the fact sits on and the relation it states.

| Entity type | Predicate | Facts | Example |
|---|---|---:|---|
| process parameter | has assigned study type | 35 | A-Mab concentration has assigned study type univariate. [doc_ra_001_risk_assessment_a063b… |
| process parameter | has characterization priority | 35 | A-Mab concentration has characterization priority Low. [doc_ra_001_risk_assessment_a063b6… |
| process parameter | has initial risk priority number | 35 | A-Mab concentration has initial risk priority number 96. [doc_ra_001_risk_assessment_a063… |
| process parameter | has prospective severity | 35 | A-Mab concentration has prospective severity 4. [doc_ra_001_risk_assessment_a063b6e7] |
| process parameter | has study type | 35 | A-Mab concentration has study type univariate. [doc_pcp_006_viral_inactivation_d4455ccf] |
| process parameter | has coded factor letter | 22 | Culture duration has coded factor letter E. (study Production Bioreactor designed experim… |
| process parameter | is classified because | 22 | A-Mab concentration is classified because No meaningful impact on the log-reduction or ag… |
| in-process attribute | has response-surface coefficient | 20 | Eluate-pool aggregate (Cation Exchange Chromatography) has response-surface coefficient 0… |
| process parameter | is studied in | 18 | Culture duration is studied in screening + RSM. [doc_pcp_003_bioreactor_78f59cca] |
| in-process attribute | has screening effect | 17 | Eluate-pool aggregate (Cation Exchange Chromatography) has screening effect 0.599. (desig… |
| in-process attribute | has centre-point %CV | 8 | Eluate-pool aggregate (Cation Exchange Chromatography) has centre-point %CV 5.58. (design… |
| in-process attribute | has centre-point mean | 8 | Eluate-pool aggregate (Cation Exchange Chromatography) has centre-point mean 0.771. (desi… |
| in-process attribute | has centre-point standard deviation | 8 | Eluate-pool aggregate (Cation Exchange Chromatography) has centre-point standard deviatio… |
| in-process attribute | has response-surface model coefficient of determination | 8 | Eluate-pool aggregate (Cation Exchange Chromatography) has response-surface model coeffic… |
| in-process attribute | has screening model coefficient of determination | 8 | Eluate-pool aggregate (Cation Exchange Chromatography) has screening model coefficient of… |
| in-process attribute | has response-surface model adjusted coefficient of determination | 7 | Eluate-pool aggregate (Cation Exchange Chromatography) has response-surface model adjuste… |
| in-process attribute | has response-surface model predicted coefficient of determination | 7 | Eluate-pool aggregate (Cation Exchange Chromatography) has response-surface model predict… |
| in-process attribute | has screening model adjusted coefficient of determination | 7 | Eluate-pool aggregate (Cation Exchange Chromatography) has screening model adjusted coeff… |
| in-process attribute | has screening model predicted coefficient of determination | 7 | Eluate-pool aggregate (Cation Exchange Chromatography) has screening model predicted coef… |
| in-process attribute | has value at nominal condition | 7 | Eluate-pool aggregate (Cation Exchange Chromatography) has value at nominal condition 0.7… |
| in-process attribute | has lack-of-fit p-value | 6 | Eluate-pool aggregate (Cation Exchange Chromatography) has lack-of-fit p-value 0.158. (de… |
| transfer gap | has status | 6 | GAP-01 has status Open. [doc_ptp_001_transfer_b7874de5] |
| deviation | has disposition | 5 | DEV-003-01 has disposition The run was retained. [doc_pcr_003_bioreactor_abb91265] |
| in-process attribute | has lack-of-fit F statistic | 5 | Eluate-pool aggregate (Cation Exchange Chromatography) has lack-of-fit F statistic 3.63. … |
| in-process attribute | is characterized as | 4 | Eluate-pool aggregate (Cation Exchange Chromatography) is characterized as the primary re… |
| in-process attribute | is governed by | 4 | Eluate-pool HCP (Cation Exchange Chromatography) is governed by the load/wash conductivit… |
| transfer gap | has area | 4 | GAP-01 has area Equipment. [doc_ptp_001_transfer_b7874de5] |
| deviation | was detected during | 3 | DEV-008-01 was detected during load-material charge-variant verification by icIEF (AMV-30… |
| in-process attribute | has value at the worst case corner of the region | 3 | MVM log reduction factor (Anion Exchange Chromatography) has value at the worst case corn… |
| in-process attribute | is not | 3 | Eluate-pool aggregate (Cation Exchange Chromatography) is not released specifications. [d… |
| process parameter | governs | 3 | Equil/Wash-1 conductivity governs the ionic environment in which weakly bound impurities … |
| deviation | has corrective action | 2 | DEV-008-01 has corrective action a hold time limit on the neutralized cation exchange poo… |
| deviation | has root cause | 2 | DEV-008-01 has root cause an extended neutralized hold of the cation exchange pool. [doc_… |
| in-process attribute | has active factors | 2 | Eluate-pool aggregate (Cation Exchange Chromatography) has active factors Protein load, e… |
| in-process attribute | has worst case at | 2 | Eluate-pool aggregate (Cation Exchange Chromatography) has worst case at a high load comb… |
| in-process attribute | shows no significant dependence on | 2 | Eluate-pool aggregate (Cation Exchange Chromatography) shows no significant dependence on… |
| material lot | has acidic variant content | 2 | LOT-CEX-8842 has acidic variant content 33.5%. [doc_pcr_008_aex_9fbdd08e] |
| material lot | is | 2 | LOT-CEX-8842 is not representative of the commercial feed. [doc_pcr_008_aex_9fbdd08e] |
| process parameter | has cost of increasing | 2 | Centrifugation (rcf) has cost of increasing a higher shear/lysis burden. [doc_pcr_004_har… |
| process parameter | has effect of increasing | 2 | Centrifugation (rcf) has effect of increasing improves centrate clarity and reduces the s… |

62 further row(s) are not shown here. The JSON beside this file holds all 102.


## Terms that would capture the most

Each term is absent from every section's vocabulary. Adding one to a section's `must_cover` moves exactly the stated number of facts out of the unplaced pile and into that section. Which section should ask for it is a judgement, and nothing here makes it.

| Term | Facts it would capture | On pages of kind |
|---|---:|---|
| exchange | 125 | deviation, in-process attribute, process parameter, process performance measure |
| chromatography | 120 | in-process attribute, process parameter |
| pool | 108 | deviation, in-process attribute, process parameter |
| load | 84 | deviation, in-process attribute, material lot, process parameter |
| factor | 82 | in-process attribute, process parameter |
| hcp | 74 | deviation, in-process attribute, process parameter |
| eluate | 73 | in-process attribute |
| priority | 70 | process parameter |
| type | 70 | process parameter |
| anion | 65 | in-process attribute, process parameter |
| coefficient | 64 | in-process attribute |
| log | 62 | in-process attribute, process parameter, univariate study |
| reduction | 62 | in-process attribute, process parameter, univariate study |
| cation | 60 | deviation, in-process attribute, process parameter |
| screening | 59 | in-process attribute, material lot, process parameter |
| multivariate | 48 | process parameter |
| ph | 46 | deviation, in-process attribute, material lot, process parameter |
| response | 45 | in-process attribute |
| determination | 44 | in-process attribute |
| filtration | 44 | in-process attribute, process parameter |
| model | 44 | in-process attribute |
| number | 42 | process parameter |
| surface | 42 | in-process attribute |
| initial | 41 | process parameter, univariate study |
| deviation | 38 | deviation, in-process attribute |
| mvm | 37 | in-process attribute |
| risk | 36 | process parameter |
| assigned | 35 | process parameter |
| characterization | 35 | process parameter |
| prospective | 35 | process parameter |
| severity | 35 | process parameter |
| elution | 32 | in-process attribute, process parameter |
| dev | 30 | deviation |
| point | 28 | deviation, in-process attribute, process parameter |
| protein | 28 | in-process attribute, process parameter |
| virus | 28 | in-process attribute, process parameter |
| conductivity | 27 | in-process attribute, process parameter |
| retentive | 27 | in-process attribute |
| small | 27 | in-process attribute |
| univariate | 27 | process parameter, univariate study |

471 further row(s) are not shown here. The JSON beside this file holds all 511.


## Terms the stop list suppresses

These words are frequent in the unplaced pile and `report._TOO_COMMON` refuses to route by them. Both halves of that list were added after a measured defect. Shortening it would raise the score by reintroducing the defect, so the fix is richer section vocabulary instead.

| Term | Occurrences in the unplaced pile |
|---|---:|
| process | 416 |
| has | 390 |
| parameter | 255 |
| in | 179 |
| attribute | 154 |
| of | 93 |
| study | 76 |
| is | 63 |
| the | 55 |
| and | 18 |
| value | 18 |
| at | 17 |
| on | 13 |
| it | 12 |
| product | 11 |
| by | 10 |
| was | 9 |
| not | 6 |
| as | 5 |
| no | 5 |
| during | 4 |
| for | 4 |
| parameters | 4 |
| to | 4 |
| each | 3 |
| its | 3 |
| or | 3 |
| with | 3 |
| below | 2 |
| into | 2 |
| must | 2 |
| than | 2 |
| under | 2 |
| which | 2 |
| about | 1 |
| above | 1 |
| an | 1 |
| are | 1 |
| be | 1 |
| before | 1 |

13 further row(s) are not shown here. The JSON beside this file holds all 53.

