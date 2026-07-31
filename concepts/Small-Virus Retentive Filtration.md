---
type: wiki-entity
name: "Small-Virus Retentive Filtration"
entity_type: "unit operation"
page_class: concept
class_source: declared
tags: [wiki/concept, kind/unit-operation]
entity_id: unit-operation:small-virus-retentive-filtration
aliases: []
summary: "Step 9 of the eight-step A-Mab drug-substance process train."
documents:
  - "doc_pcmp_001_master_plan_b21f7b88"
  - "doc_pcp_009_virus_filtration_10c80e5c"
  - "doc_pcr_009_virus_filtration_ca3b5d67"
fact_count: 13
---

# Small-Virus Retentive Filtration

Step 9 of the eight-step A-Mab drug-substance process train.

## Facts

| Predicate | Value | Source |
|---|---|---|
| forms | no new product-quality CQA | doc_pcp_009_virus_filtration_10c80e5c · 4.1 Unit-operation description and prior knowledge · el0052:391-505 |
| has MVM clearance contribution | 5.32 | doc_pcr_009_virus_filtration_ca3b5d67 · Executive summary · el0036:6235-6327@document |
| has XMuLV clearance contribution | 5.82 | doc_pcr_009_virus_filtration_ca3b5d67 · Executive summary · el0036:6235-6294@document |
| has feed | the anion-exchange flow-through pool | doc_pcp_009_virus_filtration_10c80e5c · 4.1 Unit-operation description and prior knowledge · el0052:0-390 |
| has orthogonality basis | a size-based mechanism | doc_pcr_009_virus_filtration_ca3b5d67 · 5.4 Mechanistic interpretation · el0167:1202-1443 |
| has planned characterization approach | Multivariate DoE (screening + RSM) | doc_pcmp_001_master_plan_b21f7b88 · 8. Per-unit-operation plans · el0104:752-845 |
| has principal limitation | absolute log-reduction and throughput may shift modestly at scale | doc_pcr_009_virus_filtration_ca3b5d67 · 10. Discussion · el0199:781-1145 |
| has principal role | Dedicated small-virus removal; principal MVM clearance | doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:1000-1124 |
| has release-linked control | a post-use filter-integrity test | doc_pcr_009_virus_filtration_ca3b5d67 · Executive summary · el0052:0-252 |
| has step number | 9 | doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:1000-1124 |
| has step yield at nominal condition | 98.4% | doc_pcr_009_virus_filtration_ca3b5d67 · Executive summary · el0046:6563-6594@document |
| is | principal contributor to the cumulative minute-virus-of-mice | doc_pcr_009_virus_filtration_ca3b5d67 · Executive summary · el0023:0-92 |
| removes virus by | size exclusion | doc_pcp_009_virus_filtration_10c80e5c · 4.1 Unit-operation description and prior knowledge · el0052:0-390 |

## Evidence

- **forms** — doc_pcp_009_virus_filtration_10c80e5c · 4.1 Unit-operation description and prior knowledge · el0052:391-505
  > Unlike the upstream operations it forms no new product-quality CQA; its role in the control strategy is to provide
- **has MVM clearance contribution** — doc_pcr_009_virus_filtration_ca3b5d67 · Executive summary · el0036:6235-6327@document
  > Virus filtration contributes an XMuLV log-reduction of
  > 5.82
  > and an MVM log-reduction of
  > 5.32
- **has XMuLV clearance contribution** — doc_pcr_009_virus_filtration_ca3b5d67 · Executive summary · el0036:6235-6294@document
  > Virus filtration contributes an XMuLV log-reduction of
  > 5.82
- **has feed** — doc_pcp_009_virus_filtration_10c80e5c · 4.1 Unit-operation description and prior knowledge · el0052:0-390
  > Small-virus retentive filtration is the dedicated virus-removal step of the A-Mab purification train: the anion-exchange flow-through pool is passed through a small-virus retentive (nanometre-rated) filter under controlled pressure, so that virus particles larger than the membrane rating are retained by size exclusion while the antibody monomer transmits (CMC Biotech Working Group 2009).
- **has orthogonality basis** — doc_pcr_009_virus_filtration_ca3b5d67 · 5.4 Mechanistic interpretation · el0167:1202-1443
  > Because virus filtration removes virus by a size-based mechanism that is independent of the low-pH (Step 6) and charge-based anion-exchange (Step 8) mechanisms, its contribution is credited as orthogonal, modular clearance under ICH Q5A(R2).
- **has planned characterization approach** — doc_pcmp_001_master_plan_b21f7b88 · 8. Per-unit-operation plans · el0104:752-845
  > | PCP-009 |      9 | Small-Virus Retentive Filtration | Multivariate DoE (screening + RSM)  |
- **has principal limitation** — doc_pcr_009_virus_filtration_ca3b5d67 · 10. Discussion · el0199:781-1145
  > The principal limitation is inherent to scale-down characterization: absolute log-reduction and throughput may shift modestly at scale and across membrane lots, which is why the operating region is defined on the qualified SDM, confirmed at commercial scale during Stage 2, and carried forward with the load limit, pressure control and the post-use integrity test.
- **has principal role** — doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:1000-1124
  > |      9 | Small-Virus Retentive Filtration | Dedicated small-virus removal; principal MVM clearance                       |
- **has release-linked control** — doc_pcr_009_virus_filtration_ca3b5d67 · Executive summary · el0052:0-252
  > : the volumetric load because it governs the credited MVM clearance, and the filtration pressure because it is controlled within a defined range to preserve filter performance and the validated retention (supported by a post-use filter-integrity test).
- **has step number** — doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:1000-1124
  > |      9 | Small-Virus Retentive Filtration | Dedicated small-virus removal; principal MVM clearance                       |
- **has step yield at nominal condition** — doc_pcr_009_virus_filtration_ca3b5d67 · Executive summary · el0046:6563-6594@document
  > The nominal step recovers
  > 98.4%
- **is** — doc_pcr_009_virus_filtration_ca3b5d67 · Executive summary · el0023:0-92
  > principal contributor to the cumulative minute-virus-of-mice (MVM, parvovirus) log-reduction
- **removes virus by** — doc_pcp_009_virus_filtration_10c80e5c · 4.1 Unit-operation description and prior knowledge · el0052:0-390
  > Small-virus retentive filtration is the dedicated virus-removal step of the A-Mab purification train: the anion-exchange flow-through pool is passed through a small-virus retentive (nanometre-rated) filter under controlled pressure, so that virus particles larger than the membrane rating are retained by size exclusion while the antibody monomer transmits (CMC Biotech Working Group 2009).

## Related

- [[A-Mab]]
- [[Anion Exchange Chromatography]]
- [[Low-pH Viral Inactivation]]
- [[Ultrafiltration - Diafiltration]]
- [[Viral clearance — MVM (parvovirus)]]

---
*Built by the fast lane from 3 document(s). Every fact above resolved to a quote in a source document.*
