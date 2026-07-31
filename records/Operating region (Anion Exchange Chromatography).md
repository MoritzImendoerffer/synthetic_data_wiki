---
type: wiki-entity
name: "Operating region (Anion Exchange Chromatography)"
entity_type: "design space"
page_class: record
class_source: declared
tags: [wiki/record, kind/design-space]
entity_id: design-space:operating-region-anion-exchange-chromatography
aliases:
  - "Design space (Anion Exchange Chromatography)"
summary: "The intersection of a viral clearance constraint and a pool purity constraint."
documents:
  - "doc_pcr_008_aex_9fbdd08e"
fact_count: 7
---

# Operating region (Anion Exchange Chromatography)

The intersection of a viral clearance constraint and a pool purity constraint.

## Facts

| Predicate | Value | Source |
|---|---|---|
| has viral clearance constraint set by | load pH and load conductivity | doc_pcr_008_aex_9fbdd08e · 6. Design space · el0200:0-255 |
| has worst case corner | low load pH with high load conductivity | doc_pcr_008_aex_9fbdd08e · 6. Design space · el0201:0-202 |
| is defined over factors | the intersection of two multivariate constraints | doc_pcr_008_aex_9fbdd08e · 6. Design space · el0200:0-255 |
| is set by | Viral clearance | doc_pcr_008_aex_9fbdd08e · 6. Design space · el0202:306-388 |
| rejects as an alternative | a set of independent one-dimensional ranges | doc_pcr_008_aex_9fbdd08e · 6. Design space · el0204:53-202 |
| rejects that alternative because | it discards the information that load pH and load conductivity trade against each other | doc_pcr_008_aex_9fbdd08e · 6. Design space · el0204:203-332 |
| treats movement within itself as | not considered a change | doc_pcr_008_aex_9fbdd08e · 6. Design space · el0206:0-342 |

## Evidence

- **has viral clearance constraint set by** — doc_pcr_008_aex_9fbdd08e · 6. Design space · el0200:0-255
  > The operating region for the anion exchange step is the intersection of two multivariate constraints: a viral clearance constraint set by load pH and load conductivity, and a pool purity constraint set by load pH and equilibration and wash-1 conductivity.
- **has worst case corner** — doc_pcr_008_aex_9fbdd08e · 6. Design space · el0201:0-202
  > Consider first the viral clearance plane, whose worst case corner is low load pH with high load conductivity, since both effects act to reduce clearance and there is no interaction to soften the corner.
- **is defined over factors** — doc_pcr_008_aex_9fbdd08e · 6. Design space · el0200:0-255
  > The operating region for the anion exchange step is the intersection of two multivariate constraints: a viral clearance constraint set by load pH and load conductivity, and a pool purity constraint set by load pH and equilibration and wash-1 conductivity.
- **is set by** — doc_pcr_008_aex_9fbdd08e · 6. Design space · el0202:306-388
  > Viral clearance is the constraint that defines the operating region for this step.
- **rejects as an alternative** — doc_pcr_008_aex_9fbdd08e · 6. Design space · el0204:53-202
  > The region could have been declared as a set of independent one-dimensional ranges, one per parameter, each proven with the others held at set-point.
- **rejects that alternative because** — doc_pcr_008_aex_9fbdd08e · 6. Design space · el0204:203-332
  > While that approach is simpler to state, it discards the information that load pH and load conductivity trade against each other.
- **treats movement within itself as** — doc_pcr_008_aex_9fbdd08e · 6. Design space · el0206:0-342
  > Movement within the design space is not considered a change from a regulatory filing perspective, as stated in ICH Q8 (International Council for Harmonisation 2009), although any planned movement is still assessed prospectively under the pharmaceutical quality system in accordance with ICH Q10 (International Council for Harmonisation 2008).

## Related

- [[Anion Exchange Chromatography]]

---
*Built by the fast lane from 1 document(s). Every fact above resolved to a quote in a source document.*
