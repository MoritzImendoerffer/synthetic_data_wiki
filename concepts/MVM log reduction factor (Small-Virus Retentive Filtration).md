---
type: wiki-entity
name: "MVM log reduction factor (Small-Virus Retentive Filtration)"
entity_type: "in-process attribute"
page_class: concept
class_source: declared
tags: [wiki/concept, kind/in-process-attribute]
entity_id: in-process-attribute:mvm-log-reduction-factor-small-virus-retentive-filtration
aliases: []
summary: "The parvovirus clearance the filtration step delivers, and the response that sets its load limit."
documents:
  - "doc_pcp_009_virus_filtration_10c80e5c"
  - "doc_pcr_009_virus_filtration_ca3b5d67"
fact_count: 19
---

# MVM log reduction factor (Small-Virus Retentive Filtration)

The parvovirus clearance the filtration step delivers, and the response that sets its load limit.

## Facts

| Predicate | Value | Source |
|---|---|---|
| declines with | increasing volumetric load | doc_pcr_009_virus_filtration_ca3b5d67 · Executive summary · el0031:5876-6023@document |
| has centre-point %CV | 2.1 | doc_pcr_009_virus_filtration_ca3b5d67 · 5.1 Centre-point performance and reproducibility · el0134:110-164 |
| has centre-point mean | 5.54 | doc_pcr_009_virus_filtration_ca3b5d67 · 5.1 Centre-point performance and reproducibility · el0134:110-164 |
| has centre-point standard deviation | 0.116 | doc_pcr_009_virus_filtration_ca3b5d67 · 5.1 Centre-point performance and reproducibility · el0134:110-164 |
| has credited clearance substantiated at | the worst-case load | doc_pcr_009_virus_filtration_ca3b5d67 · 5.3 Response-surface model · el0147:244-603 |
| has lack-of-fit F statistic | 5.55 | doc_pcr_009_virus_filtration_ca3b5d67 · 5.3 Response-surface model · el0157:280-349 |
| has lack-of-fit p-value | 0.0965 | doc_pcr_009_virus_filtration_ca3b5d67 · 5.3 Response-surface model · el0157:280-349 |
| has response-surface coefficient | -0.866 | doc_pcr_009_virus_filtration_ca3b5d67 · 5.3 Response-surface model · el0153:207-275 |
| has response-surface model adjusted coefficient of determination | 0.903 | doc_pcr_009_virus_filtration_ca3b5d67 · 5.3 Response-surface model · el0149:184-275 |
| has response-surface model coefficient of determination | 0.947 | doc_pcr_009_virus_filtration_ca3b5d67 · 5.3 Response-surface model · el0149:184-275 |
| has response-surface model predicted coefficient of determination | 0.527 | doc_pcr_009_virus_filtration_ca3b5d67 · 5.3 Response-surface model · el0149:184-275 |
| has screening effect | -1.61 | doc_pcr_009_virus_filtration_ca3b5d67 · 5.2 Screening: factor effects · el0143:156-233 |
| has screening model adjusted coefficient of determination | 0.695 | doc_pcr_009_virus_filtration_ca3b5d67 · 5.2 Screening: factor effects · el0139:178-266 |
| has screening model coefficient of determination | 0.848 | doc_pcr_009_virus_filtration_ca3b5d67 · 5.2 Screening: factor effects · el0139:178-266 |
| has screening model predicted coefficient of determination | 0.769 | doc_pcr_009_virus_filtration_ca3b5d67 · 5.2 Screening: factor effects · el0139:178-266 |
| has value at nominal condition | approximately 5.54 log₁₀ | doc_pcr_009_virus_filtration_ca3b5d67 · 5.1 Centre-point performance and reproducibility · el0132:0-203 |
| is characterized as | the primary response of the study | doc_pcp_009_virus_filtration_10c80e5c · 4.2 Quality attributes in scope · el0062:282-522 |
| is governed by | the volumetric load | doc_pcr_009_virus_filtration_ca3b5d67 · 5.2 Screening: factor effects · el0137:77-240 |
| is not | released specifications | doc_pcp_009_virus_filtration_10c80e5c · 4.2 Quality attributes in scope · el0062:0-281 |

## Evidence

- **declines with** — doc_pcr_009_virus_filtration_ca3b5d67 · Executive summary · el0031:5876-6023@document
  > declines with increasing volumetric load
  > and is insensitive to filtration pressure over the range studied; the load is therefore capped at
  > 105 L/m²
- **has centre-point %CV** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.1 Centre-point performance and reproducibility · el0134:110-164
  > | MVM LRF (log₁₀)   |   4 |  5.54  | 0.116   | 2.1   |
- **has centre-point mean** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.1 Centre-point performance and reproducibility · el0134:110-164
  > | MVM LRF (log₁₀)   |   4 |  5.54  | 0.116   | 2.1   |
- **has centre-point standard deviation** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.1 Centre-point performance and reproducibility · el0134:110-164
  > | MVM LRF (log₁₀)   |   4 |  5.54  | 0.116   | 2.1   |
- **has credited clearance substantiated at** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.3 Response-surface model · el0147:244-603
  > The predicted R² (0.53) is more modest than R², as expected for a compact two-factor design in which leave-one-out prediction is sensitive to individual runs; the surface is used to establish the volumetric-load limit rather than as a high-precision predictor, and the credited clearance is substantiated conservatively at the worst-case load per ICH Q5A(R2).
- **has lack-of-fit F statistic** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.3 Response-surface model · el0157:280-349
  > | Lack of fit |    0.226  |    3 |     0.0752 |   5.55 |   0.0965   |
- **has lack-of-fit p-value** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.3 Response-surface model · el0157:280-349
  > | Lack of fit |    0.226  |    3 |     0.0752 |   5.55 |   0.0965   |
- **has response-surface coefficient** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.3 Response-surface model · el0153:207-275
  > | A         | -0.866  |      0.086  | -10.1   |  5.57e-05 | ***    |
- **has response-surface model adjusted coefficient of determination** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.3 Response-surface model · el0149:184-275
  > | MVM LRF (log₁₀)   |  12 | 0.947 |    0.903  |      0.527 | 21.4   |  0.000921 | 0.211   |
- **has response-surface model coefficient of determination** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.3 Response-surface model · el0149:184-275
  > | MVM LRF (log₁₀)   |  12 | 0.947 |    0.903  |      0.527 | 21.4   |  0.000921 | 0.211   |
- **has response-surface model predicted coefficient of determination** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.3 Response-surface model · el0149:184-275
  > | MVM LRF (log₁₀)   |  12 | 0.947 |    0.903  |      0.527 | 21.4   |  0.000921 | 0.211   |
- **has screening effect** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.2 Screening: factor effects · el0143:156-233
  > | A      |  -1.61   | -0.807   |         0.2 | -4.04   |    0.0273 | *      |
- **has screening model adjusted coefficient of determination** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.2 Screening: factor effects · el0139:178-266
  > | MVM LRF (log₁₀)   |   7 | 0.848 |     0.695 |      0.769 | 5.56 |    0.0962 | 0.4    |
- **has screening model coefficient of determination** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.2 Screening: factor effects · el0139:178-266
  > | MVM LRF (log₁₀)   |   7 | 0.848 |     0.695 |      0.769 | 5.56 |    0.0962 | 0.4    |
- **has screening model predicted coefficient of determination** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.2 Screening: factor effects · el0139:178-266
  > | MVM LRF (log₁₀)   |   7 | 0.848 |     0.695 |      0.769 | 5.56 |    0.0962 | 0.4    |
- **has value at nominal condition** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.1 Centre-point performance and reproducibility · el0132:0-203
  > At the nominal (centre-point) condition the step recovers 98.4% of the loaded product and delivers an MVM log-reduction of approximately 5.54 log₁₀ and an XMuLV log-reduction of approximately 6.13 log₁₀.
- **is characterized as** — doc_pcp_009_virus_filtration_10c80e5c · 4.2 Quality attributes in scope · el0062:282-522
  > Because virus filtration is the principal MVM-removal mechanism, the study is designed to demonstrate the MVM-clearance capacity of the step at and beyond the maximum routine load; the MVM log-reduction is the primary response of the study.
- **is governed by** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.2 Screening: factor effects · el0137:77-240
  > The MVM log-reduction is governed by the volumetric load; the XMuLV log-reduction and the step yield show no significant factor dependence over the ranges studied.
- **is not** — doc_pcp_009_virus_filtration_10c80e5c · 4.2 Quality attributes in scope · el0062:0-281
  > The per-step MVM and XMuLV log-reductions are not themselves released specifications; they are the modular contributions whose sum, across the low-pH inactivation, anion-exchange and virus-filtration steps, must meet the cumulative log-reduction requirements at the drug substance.

## Related

- [[Filtration volume (load)]]
- [[Small-Virus Retentive Filtration]]
- [[Viral clearance — MVM (parvovirus)]]

---
*Built by the fast lane from 2 document(s). Every fact above resolved to a quote in a source document.*
