---
type: wiki-entity
name: "Operating region (Protein A Chromatography)"
entity_type: "design space"
page_class: record
class_source: declared
tags: [wiki/record, kind/design-space]
entity_id: design-space:operating-region-protein-a-chromatography
aliases:
  - "Design space (Protein A Chromatography)"
summary: "The multivariate region of protein load and elution pH over which the eluate-pool HCP is controlled."
documents:
  - "doc_pcr_005_protein_a_506797e8"
fact_count: 6
---

# Operating region (Protein A Chromatography)

The multivariate region of protein load and elution pH over which the eluate-pool HCP is controlled.

## Facts

| Predicate | Value | Source |
|---|---|---|
| contains the normal operating range of elution pH | 3.4–3.7 | doc_pcr_005_protein_a_506797e8 · 6. Design space · el0171:313-621 |
| contains the normal operating range of protein load | 20–40 g/L resin | doc_pcr_005_protein_a_506797e8 · 6. Design space · el0171:313-621 |
| holds the eluate-pool HCP low enough that | the polishing steps clear the drug-substance HCP to its ≤ 100 ng/mg limit | doc_pcr_005_protein_a_506797e8 · 6. Design space · el0171:0-312 |
| is defined over factors | protein load and elution pH → [[Protein load]], [[Elution buffer pH]] | doc_pcr_005_protein_a_506797e8 · 6. Design space · el0171:0-312 |
| is set by | the eluate-pool HCP constraint alone | doc_pcr_005_protein_a_506797e8 · 6. Design space · el0171:834-967 |
| treats movement within itself as | not a change | doc_pcr_005_protein_a_506797e8 · 6. Design space · el0171:622-833 |

## Evidence

- **contains the normal operating range of elution pH** — doc_pcr_005_protein_a_506797e8 · 6. Design space · el0171:313-621
  > Figure 1 shows the pool-HCP surface over this plane with the set-point marked; the NOR of each parameter (Table 4) — protein load 20–40 g/L resin and elution pH 3.4–3.7 — lies well inside the characterized region, which in turn lies within the broader knowledge space bounded by the proven acceptable ranges.
- **contains the normal operating range of protein load** — doc_pcr_005_protein_a_506797e8 · 6. Design space · el0171:313-621
  > Figure 1 shows the pool-HCP surface over this plane with the set-point marked; the NOR of each parameter (Table 4) — protein load 20–40 g/L resin and elution pH 3.4–3.7 — lies well inside the characterized region, which in turn lies within the broader knowledge space bounded by the proven acceptable ranges.
- **holds the eluate-pool HCP low enough that** — doc_pcr_005_protein_a_506797e8 · 6. Design space · el0171:0-312
  > The operating region (design space) is the multivariate region of protein load and elution pH over which the eluate-pool HCP is held low enough that the cation- and anion-exchange polishing steps clear the drug-substance HCP to its ≤ 100 ng/mg limit, while the step yield and leached Protein A remain acceptable.
- **is defined over factors** — doc_pcr_005_protein_a_506797e8 · 6. Design space · el0171:0-312
  > The operating region (design space) is the multivariate region of protein load and elution pH over which the eluate-pool HCP is held low enough that the cation- and anion-exchange polishing steps clear the drug-substance HCP to its ≤ 100 ng/mg limit, while the step yield and leached Protein A remain acceptable.
- **is set by** — doc_pcr_005_protein_a_506797e8 · 6. Design space · el0171:834-967
  > Because leached Protein A and the step yield are robust across the region, the region is set by the eluate-pool HCP constraint alone.
- **treats movement within itself as** — doc_pcr_005_protein_a_506797e8 · 6. Design space · el0171:622-833
  > Movement within the operating region is not a change, whereas movement outside it would require assessment under the quality system (CMC Biotech Working Group 2009; International Council for Harmonisation 2009).

## Related

- [[Eluate-pool HCP]]
- [[PCR-005]]
- [[Protein A Chromatography]]

---
*Built by the fast lane from 1 document(s). Every fact above resolved to a quote in a source document.*
