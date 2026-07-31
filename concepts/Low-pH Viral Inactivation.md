---
type: wiki-entity
name: "Low-pH Viral Inactivation"
entity_type: "unit operation"
page_class: concept
class_source: declared
tags: [wiki/concept, kind/unit-operation]
entity_id: unit-operation:low-ph-viral-inactivation
aliases: []
summary: "Step 6 of the eight-step A-Mab drug-substance process train."
documents:
  - "doc_pcmp_001_master_plan_b21f7b88"
  - "doc_pcp_006_viral_inactivation_d4455ccf"
  - "doc_pcr_006_viral_inactivation_57b04fdc"
fact_count: 11
---

# Low-pH Viral Inactivation

Step 6 of the eight-step A-Mab drug-substance process train.

## Facts

| Predicate | Value | Source |
|---|---|---|
| has MVM clearance contribution | 0 log₁₀ | doc_pcr_006_viral_inactivation_57b04fdc · 7. Process capability and robustness · el0168:0-296 |
| has XMuLV clearance contribution | 7.1 log₁₀ | doc_pcr_006_viral_inactivation_57b04fdc · 7. Process capability and robustness · el0168:0-296 |
| has XMuLV log-reduction at the nominal condition | 6.7 log₁₀ | doc_pcr_006_viral_inactivation_57b04fdc · 5.1 Centre-point performance and reproducibility · el0119:0-123 |
| has feed | the Protein A eluate | doc_pcp_006_viral_inactivation_d4455ccf · 4.1 Unit-operation description and prior knowledge · el0048:0-375 |
| has planned characterization approach | Multivariate DoE (screening + RSM) | doc_pcmp_001_master_plan_b21f7b88 · 8. Per-unit-operation plans · el0104:470-563 |
| has primary control role | enveloped-virus safety | doc_pcr_006_viral_inactivation_57b04fdc · 9. Contribution to the control strategy · el0190:0-293 |
| has principal limitation | absolute log-reduction values are validated in dedicated spiking studies | doc_pcr_006_viral_inactivation_57b04fdc · 10. Discussion · el0194:559-887 |
| has principal role | Low-pH hold; sets the cumulative XMuLV (enveloped) clearance | doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:625-749 |
| has step number | 6 | doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:625-749 |
| is driven primarily by | hydrogen-ion concentration | doc_pcr_006_viral_inactivation_57b04fdc · 5.4 Mechanistic interpretation · el0164:88-358 |
| is ineffective against | the non-enveloped parvovirus model MVM | doc_pcp_006_viral_inactivation_d4455ccf · 4.1 Unit-operation description and prior knowledge · el0048:376-684 |

## Evidence

- **has MVM clearance contribution** — doc_pcr_006_viral_inactivation_57b04fdc · 7. Process capability and robustness · el0168:0-296
  > The low-pH inactivation step is the largest single contributor to the enveloped-virus clearance, providing 7.1 log₁₀ of the cumulative 18.9 log₁₀ XMuLV clearance; it provides 0 log₁₀ of MVM clearance, the non-enveloped parvovirus being cleared orthogonally by anion exchange and virus filtration.
- **has XMuLV clearance contribution** — doc_pcr_006_viral_inactivation_57b04fdc · 7. Process capability and robustness · el0168:0-296
  > The low-pH inactivation step is the largest single contributor to the enveloped-virus clearance, providing 7.1 log₁₀ of the cumulative 18.9 log₁₀ XMuLV clearance; it provides 0 log₁₀ of MVM clearance, the non-enveloped parvovirus being cleared orthogonally by anion exchange and virus filtration.
- **has XMuLV log-reduction at the nominal condition** — doc_pcr_006_viral_inactivation_57b04fdc · 5.1 Centre-point performance and reproducibility · el0119:0-123
  > At the nominal (centre-point) condition the step delivers an XMuLV log-reduction of 6.7 log₁₀ and an aggregate of 2.0% HMW.
- **has feed** — doc_pcp_006_viral_inactivation_d4455ccf · 4.1 Unit-operation description and prior knowledge · el0048:0-375
  > Low-pH viral inactivation is the dedicated inactivation step of the A-Mab purification train: the Protein A eluate, already at low pH from the acidic elution, is titrated to the target inactivation pH, held for a defined time at controlled temperature, and then neutralized before the next step (CMC Biotech Working Group 2009; International Council for Harmonisation 2023a).
- **has planned characterization approach** — doc_pcmp_001_master_plan_b21f7b88 · 8. Per-unit-operation plans · el0104:470-563
  > | PCP-006 |      6 | Low-pH Viral Inactivation        | Multivariate DoE (screening + RSM)  |
- **has primary control role** — doc_pcr_006_viral_inactivation_57b04fdc · 9. Contribution to the control strategy · el0190:0-293
  > The low-pH viral inactivation step is the primary control point for enveloped-virus safety: it provides the dominant, robust XMuLV log-reduction and, with the orthogonal non-enveloped clearance of anion exchange and virus filtration, establishes the total viral-clearance claim consolidated in
- **has principal limitation** — doc_pcr_006_viral_inactivation_57b04fdc · 10. Discussion · el0194:559-887
  > The principal limitation is inherent to scale-down viral-clearance characterization: absolute log-reduction values are validated in dedicated spiking studies on the qualified model and confirmed as part of the viral-clearance validation, and the design space is defined on that model and carried forward with in-process control.
- **has principal role** — doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:625-749
  > |      6 | Low-pH Viral Inactivation        | Low-pH hold; sets the cumulative XMuLV (enveloped) clearance                 |
- **has step number** — doc_pcmp_001_master_plan_b21f7b88 · 3. Overall characterization strategy · el0043:625-749
  > |      6 | Low-pH Viral Inactivation        | Low-pH hold; sets the cumulative XMuLV (enveloped) clearance                 |
- **is driven primarily by** — doc_pcr_006_viral_inactivation_57b04fdc · 5.4 Mechanistic interpretation · el0164:88-358
  > Enveloped-virus inactivation is driven primarily by hydrogen-ion concentration: lowering the inactivation pH accelerates the disruption of the viral lipid envelope and increases the log-reduction, with additional inactivation from a longer hold and a warmer temperature.
- **is ineffective against** — doc_pcp_006_viral_inactivation_d4455ccf · 4.1 Unit-operation description and prior knowledge · el0048:376-684
  > Low pH disrupts the lipid envelope of enveloped viruses and is a robust clearance mechanism for the endogenous retrovirus-like particles modelled by XMuLV; it is ineffective against the non-enveloped parvovirus model MVM, whose clearance is provided orthogonally by anion exchange and small-virus filtration.

## Related

- [[A-Mab]]
- [[Anion Exchange Chromatography]]
- [[Cation Exchange Chromatography]]
- [[Protein A Chromatography]]
- [[Small-Virus Retentive Filtration]]

---
*Built by the fast lane from 3 document(s). Every fact above resolved to a quote in a source document.*
