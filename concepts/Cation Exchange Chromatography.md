---
type: wiki-entity
name: "Cation Exchange Chromatography"
entity_type: "unit operation"
page_class: concept
class_source: declared
tags: [wiki/concept, kind/unit-operation]
entity_id: unit-operation:cation-exchange-chromatography
aliases: []
summary: "Step 7 of the eight-step A-Mab drug-substance process train."
documents:
  - "doc_pcmp_001_master_plan_b21f7b88"
  - "doc_pcp_007_cex_92ce8a39"
  - "doc_pcr_007_cex_79aefda9"
fact_count: 11
---

# Cation Exchange Chromatography

Step 7 of the eight-step A-Mab drug-substance process train.

## Facts

| Predicate | Value | Source |
|---|---|---|
| forms | no new product-quality CQA | doc_pcp_007_cex_92ce8a39 · 4.1 Unit-operation description and prior knowledge · el0050:437-543 |
| has feed | the neutralized viral-inactivation pool | doc_pcp_007_cex_92ce8a39 · 4.1 Unit-operation description and prior knowledge · el0050:0-436 |
| has no critical process parameter because | every parameter that affects process performance | doc_pcr_007_cex_79aefda9 · 8. Parameter classification · el0200:0-287 |
| has planned characterization approach | Multivariate DoE (screening + RSM) | doc_pcmp_001_master_plan_b21f7b88 · 8. Per-unit-operation plans · el0104:564-657 |
| has primary control role | high-molecular-weight aggregate | doc_pcr_007_cex_79aefda9 · 9. Contribution to the control strategy · el0205:0-154 |
| has principal limitation | the absolute aggregate and HCP clearance may shift modestly at scale | doc_pcr_007_cex_79aefda9 · 10. Discussion · el0211:594-1084 |
| has principal role | Polish; principal aggregate reduction; major HCP/DNA/leached-PA clearance | doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:750-874 |
| has step number | 7 | doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:750-874 |
| is | the only step that actively reduces high-molecular-weight aggregate | doc_pcr_007_cex_79aefda9 · Executive summary · el0021:3843-3973@document |
| reduces the pool HCP by | 78-fold | doc_pcr_007_cex_79aefda9 · Executive summary · el0040:6152-6225@document |
| reduces the pool aggregate by | 2.6-fold | doc_pcr_007_cex_79aefda9 · Executive summary · el0034:5929-6003@document |

## Evidence

- **forms** — doc_pcp_007_cex_92ce8a39 · 4.1 Unit-operation description and prior knowledge · el0050:437-543
  > Unlike the upstream operations it forms no new product-quality CQA; its role in the control strategy is to
- **has feed** — doc_pcp_007_cex_92ce8a39 · 4.1 Unit-operation description and prior knowledge · el0050:0-436
  > Cation-exchange chromatography is the first polishing step of the A-Mab purification train: the neutralized viral-inactivation pool is loaded onto a strong cation-exchange resin at controlled conductivity, weakly bound impurities are removed in the wash, and the product is recovered by an ascending-pH (or ascending-salt) elution, with the eluate pool collected between defined start and stop criteria (CMC Biotech Working Group 2009).
- **has no critical process parameter because** — doc_pcr_007_cex_79aefda9 · 8. Parameter classification · el0200:0-287
  > Because every parameter that affects process performance (the step yield) also significantly affects a product-quality CQA, there are no key process parameters (KPP) at this step: the four multivariate parameters are well-controlled CPPs and the flow rate is a general process parameter.
- **has planned characterization approach** — doc_pcmp_001_master_plan_b21f7b88 · 8. Per-unit-operation plans · el0104:564-657
  > | PCP-007 |      7 | Cation Exchange Chromatography   | Multivariate DoE (screening + RSM)  |
- **has primary control role** — doc_pcr_007_cex_79aefda9 · 9. Contribution to the control strategy · el0205:0-154
  > The cation-exchange step is the primary control point for high-molecular-weight aggregate and a major control point for the process-related impurity load.
- **has principal limitation** — doc_pcr_007_cex_79aefda9 · 10. Discussion · el0211:594-1084
  > The principal limitation is inherent to scale-down characterization: the absolute aggregate and HCP clearance may shift modestly at scale and over the resin life-cycle, and the incoming aggregate load depends on the upstream low-pH hold, which is why the operating region is defined on the qualified SDM, challenged against a representative worst-case aggregate feed, confirmed at commercial scale during Stage 2, and carried forward with in-process monitoring and resin life-cycle control.
- **has principal role** — doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:750-874
  > |      7 | Cation Exchange Chromatography   | Polish; principal aggregate reduction; major HCP/DNA/leached-PA clearance    |
- **has step number** — doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:750-874
  > |      7 | Cation Exchange Chromatography   | Polish; principal aggregate reduction; major HCP/DNA/leached-PA clearance    |
- **is** — doc_pcr_007_cex_79aefda9 · Executive summary · el0021:3843-3973@document
  > principal aggregate-reduction step
  > of the purification train — the only step that actively reduces high-molecular-weight aggregate
- **reduces the pool HCP by** — doc_pcr_007_cex_79aefda9 · Executive summary · el0040:6152-6225@document
  > the step reduces the pool HCP by approximately
  > 78-fold
  > to about
  > 117 ng/mg
- **reduces the pool aggregate by** — doc_pcr_007_cex_79aefda9 · Executive summary · el0034:5929-6003@document
  > the step reduces the pool aggregate by approximately
  > 2.6-fold
  > to
  > 0.73% HMW

## Related

- [[A-Mab]]
- [[Aggregates (HMW)]]
- [[Anion Exchange Chromatography]]
- [[Host Cell Protein (HCP)]]
- [[Low-pH Viral Inactivation]]

---
*Built by the fast lane from 3 document(s). Every fact above resolved to a quote in a source document.*
