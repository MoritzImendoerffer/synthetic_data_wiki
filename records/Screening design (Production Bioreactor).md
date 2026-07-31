---
type: wiki-entity
name: "Screening design (Production Bioreactor)"
entity_type: "designed experiment"
page_class: record
class_source: declared
tags: [wiki/record, kind/designed-experiment]
entity_id: designed-experiment:screening-design-production-bioreactor
aliases: []
summary: "The two-level fractional factorial that identifies which bioreactor factors and interactions matter."
documents:
  - "doc_pcp_003_bioreactor_78f59cca"
  - "doc_pcr_003_bioreactor_abb91265"
fact_count: 9
---

# Screening design (Production Bioreactor)

The two-level fractional factorial that identifies which bioreactor factors and interactions matter.

## Facts

| Predicate | Value | Source |
|---|---|---|
| claims no operating region | No operating region and no proven acceptable range will be claimed from the screening design | doc_pcp_003_bioreactor_78f59cca · 6.2 Screening design · el0102:231-324 |
| has centre-point runs | 3 | doc_pcp_003_bioreactor_78f59cca · 6.2 Screening design · el0101:0-175 |
| has design type | a two-level fractional factorial in the 5 screening factors | doc_pcp_003_bioreactor_78f59cca · 6.2 Screening design · el0101:0-175 |
| has factorial runs | 16 | doc_pcp_003_bioreactor_78f59cca · 6.2 Screening design · el0101:0-175 |
| has residual degrees of freedom | 3 | doc_pcr_003_bioreactor_abb91265 · 5.2 Screening: factor effects · el0132:254-455 |
| has resolution | a half fraction of resolution V | doc_pcp_003_bioreactor_78f59cca · 6.2 Screening design · el0101:176-453 |
| has total runs | 19 runs | doc_pcp_003_bioreactor_78f59cca · 6.2 Screening design · el0101:0-175 |
| has worst predicted coefficient of determination | -47.4 | doc_pcr_003_bioreactor_abb91265 · 5.2 Screening: factor effects · el0130:180-269 |
| identifies but does not predict | the predicted coefficient of determination is negative for every response | doc_pcr_003_bioreactor_abb91265 · 5.2 Screening: factor effects · el0132:73-253 |

## Evidence

- **claims no operating region** — doc_pcp_003_bioreactor_78f59cca · 6.2 Screening design · el0102:231-324
  > No operating region and no proven acceptable range will be claimed from the screening design.
- **has centre-point runs** — doc_pcp_003_bioreactor_78f59cca · 6.2 Screening design · el0101:0-175
  > A two-level fractional factorial in the 5 screening factors will be executed and augmented with centre points, giving 19 runs in total (16 factorial runs and 3 centre points).
- **has design type** — doc_pcp_003_bioreactor_78f59cca · 6.2 Screening design · el0101:0-175
  > A two-level fractional factorial in the 5 screening factors will be executed and augmented with centre points, giving 19 runs in total (16 factorial runs and 3 centre points).
- **has factorial runs** — doc_pcp_003_bioreactor_78f59cca · 6.2 Screening design · el0101:0-175
  > A two-level fractional factorial in the 5 screening factors will be executed and augmented with centre points, giving 19 runs in total (16 factorial runs and 3 centre points).
- **has residual degrees of freedom** — doc_pcr_003_bioreactor_abb91265 · 5.2 Screening: factor effects · el0132:254-455
  > A model with 16 terms fitted to 19 runs has only 3 residual degrees of freedom, so it absorbs almost all of the variation in the data and then predicts a held-out run worse than the response mean does.
- **has resolution** — doc_pcp_003_bioreactor_78f59cca · 6.2 Screening design · el0101:176-453
  > The fraction is a half fraction of resolution V, so every main effect and every two-factor interaction is estimable and each is aliased only with interactions of three factors or more, while the centre points give an independent estimate of pure error and a test for curvature.
- **has total runs** — doc_pcp_003_bioreactor_78f59cca · 6.2 Screening design · el0101:0-175
  > A two-level fractional factorial in the 5 screening factors will be executed and augmented with centre points, giving 19 runs in total (16 factorial runs and 3 centre points).
- **has worst predicted coefficient of determination** — doc_pcr_003_bioreactor_abb91265 · 5.2 Screening: factor effects · el0130:180-269
  > | Afucosylation    |  19 | 0.965 |     0.79  |    -47.4   |   5.51 |   0.0926  | 1.06   |
- **identifies but does not predict** — doc_pcr_003_bioreactor_abb91265 · 5.2 Screening: factor effects · el0132:73-253
  > Coefficients of determination run from 0.942 to 0.998, which looks excellent, but the predicted coefficient of determination is negative for every response and falls as low as -47.

## Related

- [[PCP-003]]
- [[Production Bioreactor]]

---
*Built by the fast lane from 2 document(s). Every fact above resolved to a quote in a source document.*
