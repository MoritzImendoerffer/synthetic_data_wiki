---
type: wiki-entity
name: "Pool HCP (Anion Exchange Chromatography)"
entity_type: "in-process attribute"
page_class: concept
class_source: declared
tags: [wiki/concept, kind/in-process-attribute]
entity_id: in-process-attribute:pool-hcp-anion-exchange-chromatography
aliases: []
summary: "The host-cell protein the anion-exchange step delivers at its own outlet."
documents:
  - "doc_pcp_008_aex_25ebdb86"
  - "doc_pcr_008_aex_9fbdd08e"
fact_count: 27
---

# Pool HCP (Anion Exchange Chromatography)

The host-cell protein the anion-exchange step delivers at its own outlet.

## Facts

| Predicate | Value | Source |
|---|---|---|
| does not constrain | the region anywhere inside the characterized ranges | doc_pcr_008_aex_9fbdd08e · 6. Design space · el0202:222-305 |
| has acceptance basis | Drug-substance specification | doc_pcp_008_aex_25ebdb86 · 7. Acceptance and decision criteria · el0105:226-338 |
| has acceptance criterion | ≤ 100 | doc_pcp_008_aex_25ebdb86 · 7. Acceptance and decision criteria · el0105:226-338 |
| has assay share of pool-result variance | about 40% | doc_pcr_008_aex_9fbdd08e · 5.1 Centre-point performance and reproducibility · el0128:170-448 |
| has centre-point %CV | 18.2 | doc_pcr_008_aex_9fbdd08e · 5.1 Centre-point performance and reproducibility · el0126:108-161 |
| has centre-point mean | 13.7 | doc_pcr_008_aex_9fbdd08e · 5.1 Centre-point performance and reproducibility · el0126:108-161 |
| has centre-point standard deviation | 2.48 | doc_pcr_008_aex_9fbdd08e · 5.1 Centre-point performance and reproducibility · el0126:108-161 |
| has highest point of the 95% predictive interval | 29.0 ng/mg | doc_pcr_008_aex_9fbdd08e · 7. Proven acceptable ranges · el0225:0-152 |
| has lack-of-fit F statistic | 1.19 | doc_pcr_008_aex_9fbdd08e · 5.3 Response-surface models · el0165:280-349 |
| has lack-of-fit p-value | 0.499 | doc_pcr_008_aex_9fbdd08e · 5.3 Response-surface models · el0165:280-349 |
| has no later clearance credit because | no later step in the train is credited with host cell protein clearance | doc_pcp_008_aex_25ebdb86 · 7. Acceptance and decision criteria · el0103:152-281 |
| has response-surface coefficient | -1.45 | doc_pcr_008_aex_9fbdd08e · 5.3 Response-surface models · el0174:483-551 |
| has response-surface coefficient | -5.34 | doc_pcr_008_aex_9fbdd08e · 5.3 Response-surface models · el0174:207-275 |
| has response-surface coefficient | 6.19 | doc_pcr_008_aex_9fbdd08e · 5.3 Response-surface models · el0174:276-344 |
| has response-surface model adjusted coefficient of determination | 0.864 | doc_pcr_008_aex_9fbdd08e · 5.3 Response-surface models · el0156:182-272 |
| has response-surface model coefficient of determination | 0.934 | doc_pcr_008_aex_9fbdd08e · 5.3 Response-surface models · el0156:182-272 |
| has response-surface model predicted coefficient of determination | 0.66 | doc_pcr_008_aex_9fbdd08e · 5.3 Response-surface models · el0156:182-272 |
| has screening effect | -11.9 | doc_pcr_008_aex_9fbdd08e · 5.2 Screening: factor effects · el0138:228-303 |
| has screening effect | -6.63 | doc_pcr_008_aex_9fbdd08e · 5.2 Screening: factor effects · el0138:304-379 |
| has screening effect | 12.1 | doc_pcr_008_aex_9fbdd08e · 5.2 Screening: factor effects · el0138:152-227 |
| has screening model adjusted coefficient of determination | 0.923 | doc_pcr_008_aex_9fbdd08e · 5.2 Screening: factor effects · el0133:182-272 |
| has screening model coefficient of determination | 0.966 | doc_pcr_008_aex_9fbdd08e · 5.2 Screening: factor effects · el0133:182-272 |
| has screening model predicted coefficient of determination | 0.841 | doc_pcr_008_aex_9fbdd08e · 5.2 Screening: factor effects · el0133:182-272 |
| has value at the worst case corner of the normal operating ranges | 22.0 ng/mg | doc_pcr_008_aex_9fbdd08e · 6. Design space · el0203:155-467 |
| has value at the worst case corner of the region | 31.9 ng/mg | doc_pcr_008_aex_9fbdd08e · 6. Design space · el0202:0-221 |
| is governed by | the conductivity of the equilibration and wash-1 buffer | doc_pcr_008_aex_9fbdd08e · 5.4 Mechanistic interpretation · el0194:89-209 |
| must meet its limit at | its own outlet | doc_pcp_008_aex_25ebdb86 · 7. Acceptance and decision criteria · el0103:152-281 |

## Evidence

- **does not constrain** — doc_pcr_008_aex_9fbdd08e · 6. Design space · el0202:222-305
  > Pool purity does not constrain the region anywhere inside the characterized ranges.
- **has acceptance basis** — doc_pcp_008_aex_25ebdb86 · 7. Acceptance and decision criteria · el0105:226-338
  > | Pool HCP (ng/mg)  | ng/mg            | Drug-substance specification      | ≤ 100                             |
- **has acceptance criterion** — doc_pcp_008_aex_25ebdb86 · 7. Acceptance and decision criteria · el0105:226-338
  > | Pool HCP (ng/mg)  | ng/mg            | Drug-substance specification      | ≤ 100                             |
- **has assay share of pool-result variance** — doc_pcr_008_aex_9fbdd08e · 5.1 Centre-point performance and reproducibility · el0128:170-448
  > The intermediate precision of the HCP assay alone is 9.5% relative standard deviation, and about 40% of the variance of a pool result is attributed to the assay (AMV-3012), so most of the observed centre-point scatter in this response is analytical and not processing variation.
- **has centre-point %CV** — doc_pcr_008_aex_9fbdd08e · 5.1 Centre-point performance and reproducibility · el0126:108-161
  > | Pool HCP (ng/mg)  |   4 | 13.7   | 2.48   | 18.2  |
- **has centre-point mean** — doc_pcr_008_aex_9fbdd08e · 5.1 Centre-point performance and reproducibility · el0126:108-161
  > | Pool HCP (ng/mg)  |   4 | 13.7   | 2.48   | 18.2  |
- **has centre-point standard deviation** — doc_pcr_008_aex_9fbdd08e · 5.1 Centre-point performance and reproducibility · el0126:108-161
  > | Pool HCP (ng/mg)  |   4 | 13.7   | 2.48   | 18.2  |
- **has highest point of the 95% predictive interval** — doc_pcr_008_aex_9fbdd08e · 7. Proven acceptable ranges · el0225:0-152
  > The highest point reached by the upper predictive bound anywhere in that range is 29.0 ng/mg, which is well below the acceptance criterion of 100 ng/mg.
- **has lack-of-fit F statistic** — doc_pcr_008_aex_9fbdd08e · 5.3 Response-surface models · el0165:280-349
  > | Lack of fit |      73   |   10 |       7.3  |   1.19 |   0.499    |
- **has lack-of-fit p-value** — doc_pcr_008_aex_9fbdd08e · 5.3 Response-surface models · el0165:280-349
  > | Lack of fit |      73   |   10 |       7.3  |   1.19 |   0.499    |
- **has no later clearance credit because** — doc_pcp_008_aex_25ebdb86 · 7. Acceptance and decision criteria · el0103:152-281
  > The step must meet that limit at its own outlet, because no later step in the train is credited with host cell protein clearance.
- **has response-surface coefficient** — doc_pcr_008_aex_9fbdd08e · 5.3 Response-surface models · el0174:483-551
  > | AB        | -1.45   |       0.663 | -2.19   |  0.0475   | *      |
- **has response-surface coefficient** — doc_pcr_008_aex_9fbdd08e · 5.3 Response-surface models · el0174:207-275
  > | A         | -5.34   |       0.625 | -8.54   |  1.09e-06 | ***    |
- **has response-surface coefficient** — doc_pcr_008_aex_9fbdd08e · 5.3 Response-surface models · el0174:276-344
  > | B         |  6.19   |       0.625 |  9.89   |  2.04e-07 | ***    |
- **has response-surface model adjusted coefficient of determination** — doc_pcr_008_aex_9fbdd08e · 5.3 Response-surface models · el0156:182-272
  > | Pool HCP (ng/mg)  |  28 | 0.934 |    0.864  |      0.66  | 13.2   |  1.83e-05 | 2.65   |
- **has response-surface model coefficient of determination** — doc_pcr_008_aex_9fbdd08e · 5.3 Response-surface models · el0156:182-272
  > | Pool HCP (ng/mg)  |  28 | 0.934 |    0.864  |      0.66  | 13.2   |  1.83e-05 | 2.65   |
- **has response-surface model predicted coefficient of determination** — doc_pcr_008_aex_9fbdd08e · 5.3 Response-surface models · el0156:182-272
  > | Pool HCP (ng/mg)  |  28 | 0.934 |    0.864  |      0.66  | 13.2   |  1.83e-05 | 2.65   |
- **has screening effect** — doc_pcr_008_aex_9fbdd08e · 5.2 Screening: factor effects · el0138:228-303
  > | A      |   -11.9  |  -5.96  |       0.613 | -9.72  |  1.05e-05 | ***    |
- **has screening effect** — doc_pcr_008_aex_9fbdd08e · 5.2 Screening: factor effects · el0138:304-379
  > | AB     |    -6.63 |  -3.32  |       0.613 | -5.41  |  0.000642 | ***    |
- **has screening effect** — doc_pcr_008_aex_9fbdd08e · 5.2 Screening: factor effects · el0138:152-227
  > | B      |    12.1  |   6.04  |       0.613 |  9.85  |  9.48e-06 | ***    |
- **has screening model adjusted coefficient of determination** — doc_pcr_008_aex_9fbdd08e · 5.2 Screening: factor effects · el0133:182-272
  > | Pool HCP (ng/mg)  |  19 | 0.966 |     0.923 |      0.841 | 22.6   |  8.55e-05 | 2.45   |
- **has screening model coefficient of determination** — doc_pcr_008_aex_9fbdd08e · 5.2 Screening: factor effects · el0133:182-272
  > | Pool HCP (ng/mg)  |  19 | 0.966 |     0.923 |      0.841 | 22.6   |  8.55e-05 | 2.45   |
- **has screening model predicted coefficient of determination** — doc_pcr_008_aex_9fbdd08e · 5.2 Screening: factor effects · el0133:182-272
  > | Pool HCP (ng/mg)  |  19 | 0.966 |     0.923 |      0.841 | 22.6   |  8.55e-05 | 2.45   |
- **has value at the worst case corner of the normal operating ranges** — doc_pcr_008_aex_9fbdd08e · 6. Design space · el0203:155-467
  > At the worst case corner of the normal operating ranges the model predicts an MVM log reduction factor of 4.20 log₁₀, a margin of 0.92 log₁₀ over the requirement, while pool HCP at the corresponding purity corner is 22.0 ng/mg, and the commercial step will be operated well inside the region on both constraints.
- **has value at the worst case corner of the region** — doc_pcr_008_aex_9fbdd08e · 6. Design space · el0202:0-221
  > The pool purity plane has its worst case corner at low load pH with high equilibration and wash-1 conductivity, where the model predicts a pool HCP concentration of 31.9 ng/mg against an acceptance criterion of 100 ng/mg.
- **is governed by** — doc_pcr_008_aex_9fbdd08e · 5.4 Mechanistic interpretation · el0194:89-209
  > Its governing parameter is the conductivity of the equilibration and wash-1 buffer and not the conductivity of the load.
- **must meet its limit at** — doc_pcp_008_aex_25ebdb86 · 7. Acceptance and decision criteria · el0103:152-281
  > The step must meet that limit at its own outlet, because no later step in the train is credited with host cell protein clearance.

## Related

- [[Anion Exchange Chromatography]]
- [[Equil-Wash-1 conductivity]]
- [[Host Cell Protein (HCP)]]

---
*Built by the fast lane from 2 document(s). Every fact above resolved to a quote in a source document.*
