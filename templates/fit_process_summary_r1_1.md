# Template fit: process_summary_r1_1 v1.1

Measured against `/home/moritz/Nextcloud/Datasets/nlp_reports/run_full_corpus/exports/wiki/wiki.json`.
175 page(s), 20 document(s), 1559 visible fact(s).

**256 of 1559 facts (16.4%) reached no section.** The template has nothing that asks for them.

**This number is not a target.** A section whose `must_cover` names the commonest words in the corpus drives it to zero and helps no reader. Read the distribution below. A section holding more than 33% of all facts is marked as a catch-all, and that is a finding rather than a success.

## Where the facts went

| Section | Facts | Share | Note |
|---|---:|---:|---|
| Scope and documents | 211 | 13.5% | **144 of its facts came in on `source`** |
| The process and its parameters | 410 | 26.3% |  |
| Quality attributes and how they are controlled | 244 | 15.7% | **187 of its facts came in on `quality`** |
| What the studies show | 154 | 9.9% | **84 of its facts came in on `design`** |
| Where the documents disagree | 0 | 0.0% | captured nothing |
| What these documents do not establish | 40 | 2.6% | **37 of its facts came in on `set`** |
| Risk assessment and study assignment | 197 | 12.6% |  |
| Deviations and their disposition | 47 | 3.0% | **45 of its facts came in on `deviation`** |
| `_Unplaced` | 256 | 16.4% | no section asked for these |

## What carried each section

Which of a section's own terms brought facts into it, commonest first. A fact matching several terms is counted under each, so these do not sum to the section's total.

**A section routes on its heading and its purpose, not only on `must_cover`.** `report._section_terms` reads all three, so a sentence written for a human reader becomes routing vocabulary. A section added on 2026-07-31 took 35 of its 87 facts on the word `characterization`, which appeared only in the purpose its reviewer wrote.

- **Scope and documents** (211) — `source` 144, `scale` 62, `site` 11, `manufacturing` 8, `scope` 8, `covers` 3  ← one term carries most of it
- **The process and its parameters** (410) — `unit` 163, `operating` 130, `range` 129, `operation` 128, `normal` 49, `acceptable` 38
- **Quality attributes and how they are controlled** (244) — `quality` 187, `analytical` 32, `acceptance` 17, `criterion` 17, `controlled` 11, `cqa` 10  ← one term carries most of it
- **What the studies show** (154) — `design` 84, `yield` 68, `clearance` 9, `capability` 3  ← one term carries most of it
- **What these documents do not establish** (40) — `set` 37, `claim` 1, `single` 1, `without` 1  ← one term carries most of it
- **Risk assessment and study assignment** (197) — `priority` 75, `type` 73, `multivariate` 50, `initial` 45, `number` 45, `characterization` 40
- **Deviations and their disposition** (47) — `deviation` 45, `dev` 36, `008` 25, `003` 14, `verification` 6, `disposition` 5  ← one term carries most of it

## Sections that captured nothing

A section with no facts is either a gap in the corpus or a section whose vocabulary the routing cannot use. The routing terms say which.

- **Where the documents disagree** — routes on: citations, different, disagree, dispute, every, list, place, says, state, subject, things, what

## What the template has no section for

Grouped by the kind of page the fact sits on and the relation it states.

| Entity type | Predicate | Facts | Example |
|---|---|---:|---|
| process parameter | has coded factor letter | 22 | Culture duration has coded factor letter E. (study Production Bioreactor designed experim… |
| in-process attribute | has response-surface coefficient | 20 | Eluate-pool aggregate (Cation Exchange Chromatography) has response-surface coefficient 0… |
| process parameter | is classified because | 19 | A-Mab concentration is classified because No meaningful impact on the log-reduction or ag… |
| process parameter | is studied in | 18 | Culture duration is studied in screening + RSM. [doc_pcp_003_bioreactor_78f59cca] |
| in-process attribute | has screening effect | 17 | Eluate-pool aggregate (Cation Exchange Chromatography) has screening effect 0.599. (desig… |
| in-process attribute | has centre-point %CV | 8 | Eluate-pool aggregate (Cation Exchange Chromatography) has centre-point %CV 5.58. (design… |
| in-process attribute | has centre-point mean | 8 | Eluate-pool aggregate (Cation Exchange Chromatography) has centre-point mean 0.771. (desi… |
| in-process attribute | has response-surface model coefficient of determination | 8 | Eluate-pool aggregate (Cation Exchange Chromatography) has response-surface model coeffic… |
| in-process attribute | has screening model coefficient of determination | 8 | Eluate-pool aggregate (Cation Exchange Chromatography) has screening model coefficient of… |
| in-process attribute | has response-surface model adjusted coefficient of determination | 7 | Eluate-pool aggregate (Cation Exchange Chromatography) has response-surface model adjuste… |
| in-process attribute | has response-surface model predicted coefficient of determination | 7 | Eluate-pool aggregate (Cation Exchange Chromatography) has response-surface model predict… |
| in-process attribute | has screening model adjusted coefficient of determination | 7 | Eluate-pool aggregate (Cation Exchange Chromatography) has screening model adjusted coeff… |
| in-process attribute | has screening model predicted coefficient of determination | 7 | Eluate-pool aggregate (Cation Exchange Chromatography) has screening model predicted coef… |
| in-process attribute | has value at nominal condition | 7 | Eluate-pool aggregate (Cation Exchange Chromatography) has value at nominal condition 0.7… |
| in-process attribute | has lack-of-fit p-value | 6 | Eluate-pool aggregate (Cation Exchange Chromatography) has lack-of-fit p-value 0.158. (de… |
| transfer gap | has status | 6 | GAP-01 has status Open. [doc_ptp_001_transfer_b7874de5] |
| in-process attribute | has lack-of-fit F statistic | 5 | Eluate-pool aggregate (Cation Exchange Chromatography) has lack-of-fit F statistic 3.63. … |
| in-process attribute | is characterized as | 4 | Eluate-pool aggregate (Cation Exchange Chromatography) is characterized as the primary re… |
| in-process attribute | is governed by | 4 | Eluate-pool HCP (Cation Exchange Chromatography) is governed by the load/wash conductivit… |
| transfer gap | has area | 4 | GAP-01 has area Equipment. [doc_ptp_001_transfer_b7874de5] |
| in-process attribute | has value at the worst case corner of the region | 3 | MVM log reduction factor (Anion Exchange Chromatography) has value at the worst case corn… |
| in-process attribute | is not | 3 | Eluate-pool aggregate (Cation Exchange Chromatography) is not released specifications. [d… |
| process parameter | governs | 3 | Equil/Wash-1 conductivity governs the ionic environment in which weakly bound impurities … |
| in-process attribute | has active factors | 2 | Eluate-pool aggregate (Cation Exchange Chromatography) has active factors Protein load, e… |
| in-process attribute | has worst case at | 2 | Eluate-pool aggregate (Cation Exchange Chromatography) has worst case at a high load comb… |
| in-process attribute | shows no significant dependence on | 2 | Eluate-pool aggregate (Cation Exchange Chromatography) shows no significant dependence on… |
| material lot | has acidic variant content | 2 | LOT-CEX-8842 has acidic variant content 33.5%. [doc_pcr_008_aex_9fbdd08e] |
| material lot | is | 2 | LOT-CEX-8842 is not representative of the commercial feed. [doc_pcr_008_aex_9fbdd08e] |
| process parameter | has effect of increasing | 2 | Centrifugation (rcf) has effect of increasing improves centrate clarity and reduces the s… |
| process performance measure | governs | 2 | Buffer-exchange completeness governs Exchange into the final formulation buffer. [doc_pcp… |
| product | has nominal titre | 2 | A-Mab has nominal titre 4.37 g/L. [doc_pcmr_001_master_report_ee280d03] |
| company | sponsors | 1 | Novacyte Biologics sponsors A-Mab drug substance. [doc_pcmp_001_master_plan_b21f7b88] |
| equipment | has next calibration due | 1 | EQ-BRX-205 has next calibration due 2026-06-14. [doc_pcr_003_bioreactor_abb91265] |
| in-process attribute | declines with | 1 | MVM log reduction factor (Small-Virus Retentive Filtration) declines with increasing volu… |
| in-process attribute | determines | 1 | Eluate-pool HCP determines the impurity load presented to the cation- and anion-exchange … |
| in-process attribute | has assay share of pool-result variance | 1 | Pool HCP (Anion Exchange Chromatography) has assay share of pool-result variance about 40… |
| in-process attribute | has highest point of the 95% predictive interval | 1 | Pool HCP (Anion Exchange Chromatography) has highest point of the 95% predictive interval… |
| in-process attribute | has lowest point of the 95% predictive interval | 1 | MVM log reduction factor (Anion Exchange Chromatography) has lowest point of the 95% pred… |
| in-process attribute | has margin at the worst case corner of the region | 1 | MVM log reduction factor (Anion Exchange Chromatography) has margin at the worst case cor… |
| in-process attribute | is further polished by | 1 | Eluate-pool HCP (Cation Exchange Chromatography) is further polished by the anion-exchang… |

30 further row(s) are not shown here. The JSON beside this file holds all 70.


## Terms that would capture the most

Each term is absent from every section's vocabulary. Adding one to a section's `must_cover` moves exactly the stated number of facts out of the unplaced pile and into that section. Which section should ask for it is a judgement, and nothing here makes it.

| Term | Facts it would capture | On pages of kind |
|---|---:|---|
| exchange | 102 | in-process attribute, process parameter, process performance measure |
| chromatography | 100 | in-process attribute, process parameter |
| pool | 94 | in-process attribute, process parameter |
| factor | 78 | in-process attribute, process parameter |
| eluate | 70 | in-process attribute |
| hcp | 69 | in-process attribute, process parameter |
| coefficient | 64 | in-process attribute |
| screening | 59 | in-process attribute, material lot, process parameter |
| anion | 57 | in-process attribute, process parameter |
| log | 57 | in-process attribute, process parameter |
| reduction | 57 | in-process attribute, process parameter |
| cation | 46 | in-process attribute, process parameter |
| response | 45 | in-process attribute |
| determination | 44 | in-process attribute |
| model | 44 | in-process attribute |
| surface | 42 | in-process attribute |
| load | 36 | in-process attribute, material lot, process parameter |
| mvm | 35 | in-process attribute |
| filtration | 32 | in-process attribute, process parameter |
| virus | 26 | in-process attribute, process parameter |
| retentive | 25 | in-process attribute |
| small | 25 | in-process attribute |
| aggregate | 24 | in-process attribute, process parameter |
| coded | 22 | process parameter |
| effect | 22 | in-process attribute, process parameter |
| letter | 22 | process parameter |
| ph | 20 | in-process attribute, material lot, process parameter |
| xmulv | 20 | in-process attribute |
| because | 19 | process parameter |
| classified | 19 | process parameter |
| point | 19 | in-process attribute, process parameter |
| studied | 18 | process parameter |
| rsm | 17 | process parameter |
| centre | 16 | in-process attribute |
| adjusted | 14 | in-process attribute |
| mab | 14 | company, process parameter, product, transfer gap |
| predicted | 14 | in-process attribute |
| protein | 13 | in-process attribute, process parameter |
| conductivity | 12 | in-process attribute, process parameter |
| elution | 12 | in-process attribute, process parameter |

352 further row(s) are not shown here. The JSON beside this file holds all 392.


## Terms the stop list suppresses

These words are frequent in the unplaced pile and `report._TOO_COMMON` refuses to route by them. Both halves of that list were added after a measured defect. Shortening it would raise the score by reintroducing the defect, so the fix is richer section vocabulary instead.

| Term | Occurrences in the unplaced pile |
|---|---:|
| process | 227 |
| has | 181 |
| in | 167 |
| attribute | 146 |
| parameter | 74 |
| of | 73 |
| is | 58 |
| the | 40 |
| value | 18 |
| at | 16 |
| and | 13 |
| product | 11 |
| it | 10 |
| by | 8 |
| on | 8 |
| as | 5 |
| no | 5 |
| not | 4 |
| parameters | 4 |
| study | 4 |
| to | 4 |
| was | 4 |
| for | 3 |
| its | 3 |
| or | 3 |
| with | 3 |
| each | 2 |
| must | 2 |
| which | 2 |
| about | 1 |
| above | 1 |
| are | 1 |
| be | 1 |
| below | 1 |
| during | 1 |
| into | 1 |
| one | 1 |
| only | 1 |
| result | 1 |
| step | 1 |

3 further row(s) are not shown here. The JSON beside this file holds all 43.

