---
type: wiki-entity
name: "Harvest and Clarification"
entity_type: "unit operation"
page_class: concept
class_source: declared
tags: [wiki/concept, kind/unit-operation]
entity_id: unit-operation:harvest-and-clarification
aliases: []
summary: "Step 4 of the eight-step A-Mab drug-substance process train."
documents:
  - "doc_pcmp_001_master_plan_b21f7b88"
  - "doc_pcp_004_harvest_35fd0c1e"
  - "doc_pcr_004_harvest_4059a33a"
fact_count: 18
---

# Harvest and Clarification

Step 4 of the eight-step A-Mab drug-substance process train.

## Facts

| Predicate | Value | Source |
|---|---|---|
| clarifies | the 15,000-L production-bioreactor harvest → [[Production Bioreactor]] | doc_pcp_004_harvest_35fd0c1e · 1. Purpose and scope · el0024:0-247 |
| comprises | continuous disk-stack centrifugation followed by depth-filter and sterile-filter clarification | doc_pcp_004_harvest_35fd0c1e · 4.1 Unit-operation description and prior knowledge · el0050:134-404 |
| contributes to the control strategy by | protecting process performance and feed consistency | doc_pcr_004_harvest_4059a33a · 8. Contribution to the control strategy · el0137:0-182 |
| delivers a clarified feed to | the Protein A capture step → [[Protein A Chromatography]] | doc_pcp_004_harvest_35fd0c1e · 4.1 Unit-operation description and prior knowledge · el0050:0-133 |
| expects no critical process parameter | none | doc_pcp_004_harvest_35fd0c1e · 7. Acceptance and decision criteria · el0119:2-82 |
| expresses robustness as | the consistency of its process-performance measures | doc_pcr_004_harvest_4059a33a · 6. Process performance and consistency · el0121:0-204 |
| has critical process parameters | none | doc_pcr_004_harvest_4059a33a · 7. Parameter classification · el0132:0-88 |
| has cumulative process yield | 97.7% | doc_pcr_004_harvest_4059a33a · 5.1 Clarification performance and reproducibility · el0106:0-217 |
| has no critical process parameter because | the operation forms no product-quality attribute | doc_pcr_004_harvest_4059a33a · 7. Parameter classification · el0132:0-88 |
| has no multivariate design because | no credible risk of impact to a product-quality CQA | doc_pcp_004_harvest_35fd0c1e · 4.3 Risk-based prioritization of parameters · el0061:3-200 |
| has planned characterization approach | Univariate ranging (no DoE) | doc_pcmp_001_master_plan_b21f7b88 · 8. Per-unit-operation plans · el0104:282-375 |
| has principal role | Primary recovery and clarification; forms no product-quality CQA | doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:375-499 |
| has step number | 4 | doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:375-499 |
| is demonstrated to be | well understood and robust | doc_pcr_004_harvest_4059a33a · 10. Conclusions · el0143:0-76 |
| is not a control point for | any product-quality CQA | doc_pcr_004_harvest_4059a33a · 8. Contribution to the control strategy · el0137:0-182 |
| monitors | the harvest HCP and residual DNA formed upstream → [[Host Cell Protein (HCP)]], [[Residual DNA]] | doc_pcr_004_harvest_4059a33a · 2.2 Quality attributes and process-performance measures · el0060:303-482 |
| separates | the antibody-containing supernatant from cells and cell debris | doc_pcp_004_harvest_35fd0c1e · 4.1 Unit-operation description and prior knowledge · el0050:0-133 |
| sets or modifies | no product-quality CQA | doc_pcr_004_harvest_4059a33a · 2.2 Quality attributes and process-performance measures · el0059:8652-8780@document |

## Evidence

- **clarifies** — doc_pcp_004_harvest_35fd0c1e · 1. Purpose and scope · el0024:0-247
  > The primary recovery train — continuous disk-stack centrifugation followed by depth and sterile (bioburden-reduction) filtration — that clarifies the 15,000-L production-bioreactor harvest, evaluated on a qualified bench-scale clarification model.
- **comprises** — doc_pcp_004_harvest_35fd0c1e · 4.1 Unit-operation description and prior knowledge · el0050:134-404
  > In the A-Mab platform the operation is a continuous disk-stack centrifugation followed by depth-filter and sterile-filter clarification; it removes cells and particulates but does not form, remove or modify any product-quality attribute (CMC Biotech Working Group 2009).
- **contributes to the control strategy by** — doc_pcr_004_harvest_4059a33a · 8. Contribution to the control strategy · el0137:0-182
  > Harvest and clarification is not a control point for any product-quality CQA; its contribution to the overall control strategy is to protect process performance and feed consistency.
- **delivers a clarified feed to** — doc_pcp_004_harvest_35fd0c1e · 4.1 Unit-operation description and prior knowledge · el0050:0-133
  > Harvest and clarification separates the antibody-containing supernatant from cells and cell debris and defines the feed to Protein A.
- **expects no critical process parameter** — doc_pcp_004_harvest_35fd0c1e · 7. Acceptance and decision criteria · el0119:2-82
  > No harvest parameter is expected to be a CPP because the operation forms no CQA.
- **expresses robustness as** — doc_pcr_004_harvest_4059a33a · 6. Process performance and consistency · el0121:0-204
  > Because the operation forms no product-quality CQA, its robustness is expressed as the consistency of its process-performance measures rather than as a multivariate design space or a CQA capability index.
- **has critical process parameters** — doc_pcr_004_harvest_4059a33a · 7. Parameter classification · el0132:0-88
  > No harvest parameter is a CPP, because the operation forms no product-quality attribute.
- **has cumulative process yield** — doc_pcr_004_harvest_4059a33a · 5.1 Clarification performance and reproducibility · el0106:0-217
  > At the nominal (set-point) condition the operation recovered antibody with a clarification step yield of 97.7% (65,596 g product mass in, 64,071 g out), preserving the cumulative process yield at 97.7% through Step 4.
- **has no critical process parameter because** — doc_pcr_004_harvest_4059a33a · 7. Parameter classification · el0132:0-88
  > No harvest parameter is a CPP, because the operation forms no product-quality attribute.
- **has no multivariate design because** — doc_pcp_004_harvest_35fd0c1e · 4.3 Risk-based prioritization of parameters · el0061:3-200
  > Because harvest and clarification carries no credible risk of impact to a product-quality CQA, none of its parameters was assigned to a multivariate design of experiments; each parameter is studied
- **has planned characterization approach** — doc_pcmp_001_master_plan_b21f7b88 · 8. Per-unit-operation plans · el0104:282-375
  > | PCP-004 |      4 | Harvest and Clarification        | Univariate ranging (no DoE)         |
- **has principal role** — doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:375-499
  > |      4 | Harvest and Clarification        | Primary recovery and clarification; forms no product-quality CQA             |
- **has step number** — doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:375-499
  > |      4 | Harvest and Clarification        | Primary recovery and clarification; forms no product-quality CQA             |
- **is demonstrated to be** — doc_pcr_004_harvest_4059a33a · 10. Conclusions · el0143:0-76
  > The A-Mab harvest and clarification operation is well understood and robust.
- **is not a control point for** — doc_pcr_004_harvest_4059a33a · 8. Contribution to the control strategy · el0137:0-182
  > Harvest and clarification is not a control point for any product-quality CQA; its contribution to the overall control strategy is to protect process performance and feed consistency.
- **monitors** — doc_pcr_004_harvest_4059a33a · 2.2 Quality attributes and process-performance measures · el0060:303-482
  > The impurity load presented to Protein A — the harvest HCP and residual DNA formed upstream — was monitored to confirm feed consistency but is not an attribute this step controls.
- **separates** — doc_pcp_004_harvest_35fd0c1e · 4.1 Unit-operation description and prior knowledge · el0050:0-133
  > Harvest and clarification separates the antibody-containing supernatant from cells and cell debris and defines the feed to Protein A.
- **sets or modifies** — doc_pcr_004_harvest_4059a33a · 2.2 Quality attributes and process-performance measures · el0059:8652-8780@document
  > sets or modifies no product-quality CQA
  > ; the CQAs established in the production bioreactor pass through the operation unchanged

## Related

- [[A-Mab]]
- [[PCP-004]]
- [[PCR-004]]
- [[Production Bioreactor]]
- [[Protein A Chromatography]]

---
*Built by the fast lane from 3 document(s). Every fact above resolved to a quote in a source document.*
