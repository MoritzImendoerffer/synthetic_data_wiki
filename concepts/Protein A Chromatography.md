---
type: wiki-entity
name: "Protein A Chromatography"
entity_type: "unit operation"
page_class: concept
class_source: declared
tags: [wiki/concept, kind/unit-operation]
entity_id: unit-operation:protein-a-chromatography
aliases: []
summary: "Step 5 of the eight-step A-Mab drug-substance process train."
documents:
  - "doc_pcmp_001_master_plan_b21f7b88"
  - "doc_pcp_005_protein_a_526421aa"
  - "doc_pcr_005_protein_a_506797e8"
fact_count: 15
---

# Protein A Chromatography

Step 5 of the eight-step A-Mab drug-substance process train.

## Facts

| Predicate | Value | Source |
|---|---|---|
| binds | the Fc region of the antibody | doc_pcr_005_protein_a_506797e8 · 1.1 Product and unit operation · el0052:209-448 |
| does not form or modify | the product-quality CQAs established in cell culture | doc_pcr_005_protein_a_506797e8 · 1.1 Product and unit operation · el0052:449-826 |
| estimates commercial-scale capability by | a Monte-Carlo simulation of 2,000 commercial-scale batches | doc_pcr_005_protein_a_506797e8 · 7. Process capability and robustness · el0173:126-402 |
| has critical process parameters | none | doc_pcr_005_protein_a_506797e8 · 10. Discussion · el0201:1025-1168 |
| has planned characterization approach | Multivariate DoE (screening + RSM) | doc_pcmp_001_master_plan_b21f7b88 · 8. Per-unit-operation plans · el0104:376-469 |
| has principal role | Capture; sets leached Protein A; principal HCP and DNA clearance | doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:500-624 |
| has step number | 5 | doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:500-624 |
| introduces | leached Protein A → [[Leached Protein A]] | doc_pcr_005_protein_a_506797e8 · 1.1 Product and unit operation · el0052:449-826 |
| is | the capture step | doc_pcr_005_protein_a_506797e8 · 1.1 Product and unit operation · el0052:209-448 |
| is demonstrated to be | well understood and robust | doc_pcr_005_protein_a_506797e8 · 11. Conclusions · el0203:0-63 |
| is fed by | the clarified harvest → [[Harvest and Clarification]] | doc_pcp_005_protein_a_526421aa · 5.2 Operation · el0071:0-361 |
| is the primary control point for | the process-related impurity load | doc_pcr_005_protein_a_506797e8 · 9. Contribution to the control strategy · el0195:0-250 |
| provides | the first and largest reduction of HCP and residual DNA → [[Host Cell Protein (HCP)]], [[Residual DNA]] | doc_pcr_005_protein_a_506797e8 · 1.1 Product and unit operation · el0052:449-826 |
| recovers the product by | a low-pH elution | doc_pcr_005_protein_a_506797e8 · 1.1 Product and unit operation · el0052:209-448 |
| washes the column to remove | weakly bound host-cell protein, DNA and media components | doc_pcp_005_protein_a_526421aa · 5.2 Operation · el0071:0-361 |

## Evidence

- **binds** — doc_pcr_005_protein_a_506797e8 · 1.1 Product and unit operation · el0052:209-448
  > Protein A chromatography is the capture step: the clarified harvest is loaded onto a Protein A affinity resin that binds the Fc region of the antibody, contaminants are removed in the wash, and the product is recovered by a low-pH elution.
- **does not form or modify** — doc_pcr_005_protein_a_506797e8 · 1.1 Product and unit operation · el0052:449-826
  > The step does not form or modify the product-quality CQAs established in cell culture (glycosylation, charge variants, aggregate); its role in the control strategy is to capture and concentrate the product, to provide the first and largest reduction of HCP and residual DNA, and to introduce a single process-related impurity — leached Protein A — that is subsequently cleared.
- **estimates commercial-scale capability by** — doc_pcr_005_protein_a_506797e8 · 7. Process capability and robustness · el0173:126-402
  > A Monte-Carlo simulation of 2,000 commercial-scale batches, with every parameter varied within its NOR, was used to estimate the commercial-scale distributions and process capability of the drug-substance impurity CQAs to which this step is the primary contributor (Table 14).
- **has critical process parameters** — doc_pcr_005_protein_a_506797e8 · 10. Discussion · el0201:1025-1168
  > The characterization did not identify any parameter requiring the most stringent (CPP, as opposed to WC-CPP) control within the studied ranges.
- **has planned characterization approach** — doc_pcmp_001_master_plan_b21f7b88 · 8. Per-unit-operation plans · el0104:376-469
  > | PCP-005 |      5 | Protein A Chromatography         | Multivariate DoE (screening + RSM)  |
- **has principal role** — doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:500-624
  > |      5 | Protein A Chromatography         | Capture; sets leached Protein A; principal HCP and DNA clearance             |
- **has step number** — doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:500-624
  > |      5 | Protein A Chromatography         | Capture; sets leached Protein A; principal HCP and DNA clearance             |
- **introduces** — doc_pcr_005_protein_a_506797e8 · 1.1 Product and unit operation · el0052:449-826
  > The step does not form or modify the product-quality CQAs established in cell culture (glycosylation, charge variants, aggregate); its role in the control strategy is to capture and concentrate the product, to provide the first and largest reduction of HCP and residual DNA, and to introduce a single process-related impurity — leached Protein A — that is subsequently cleared.
- **is** — doc_pcr_005_protein_a_506797e8 · 1.1 Product and unit operation · el0052:209-448
  > Protein A chromatography is the capture step: the clarified harvest is loaded onto a Protein A affinity resin that binds the Fc region of the antibody, contaminants are removed in the wash, and the product is recovered by a low-pH elution.
- **is demonstrated to be** — doc_pcr_005_protein_a_506797e8 · 11. Conclusions · el0203:0-63
  > The A-Mab Protein A capture step is well understood and robust.
- **is fed by** — doc_pcp_005_protein_a_526421aa · 5.2 Operation · el0071:0-361
  > The clarified harvest is loaded onto the equilibrated Protein A column to the target load ratio; the column is washed to remove weakly bound host-cell protein, DNA and media components; and the product is recovered by a low-pH elution, with the eluate pool collected between defined start and end criteria (the end-of-pool-collect, expressed in column volumes).
- **is the primary control point for** — doc_pcr_005_protein_a_506797e8 · 9. Contribution to the control strategy · el0195:0-250
  > The Protein A step is the primary control point for the process-related impurity load: it provides the first and largest reduction of host-cell protein and residual DNA and introduces the leached Protein A that the polishing steps subsequently clear.
- **provides** — doc_pcr_005_protein_a_506797e8 · 1.1 Product and unit operation · el0052:449-826
  > The step does not form or modify the product-quality CQAs established in cell culture (glycosylation, charge variants, aggregate); its role in the control strategy is to capture and concentrate the product, to provide the first and largest reduction of HCP and residual DNA, and to introduce a single process-related impurity — leached Protein A — that is subsequently cleared.
- **recovers the product by** — doc_pcr_005_protein_a_506797e8 · 1.1 Product and unit operation · el0052:209-448
  > Protein A chromatography is the capture step: the clarified harvest is loaded onto a Protein A affinity resin that binds the Fc region of the antibody, contaminants are removed in the wash, and the product is recovered by a low-pH elution.
- **washes the column to remove** — doc_pcp_005_protein_a_526421aa · 5.2 Operation · el0071:0-361
  > The clarified harvest is loaded onto the equilibrated Protein A column to the target load ratio; the column is washed to remove weakly bound host-cell protein, DNA and media components; and the product is recovered by a low-pH elution, with the eluate pool collected between defined start and end criteria (the end-of-pool-collect, expressed in column volumes).

## Related

- [[A-Mab]]
- [[Anion Exchange Chromatography]]
- [[Cation Exchange Chromatography]]
- [[Harvest and Clarification]]
- [[PCP-005]]
- [[PCR-005]]

---
*Built by the fast lane from 3 document(s). Every fact above resolved to a quote in a source document.*
