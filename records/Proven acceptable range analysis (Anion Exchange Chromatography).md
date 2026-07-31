---
type: wiki-entity
name: "Proven acceptable range analysis (Anion Exchange Chromatography)"
entity_type: "planned analysis"
page_class: record
class_source: declared
tags: [wiki/record, kind/planned-analysis]
entity_id: planned-analysis:proven-acceptable-range-analysis-anion-exchange-chromatography
aliases: []
summary: "The two analyses that set a proven acceptable range for every attribute and parameter pair."
documents:
  - "doc_pcp_008_aex_25ebdb86"
fact_count: 6
---

# Proven acceptable range analysis (Anion Exchange Chromatography)

The two analyses that set a proven acceptable range for every attribute and parameter pair.

## Facts

| Predicate | Value | Source |
|---|---|---|
| evaluates at set-point | the fitted response-surface model | doc_pcp_008_aex_25ebdb86 · 8. Proven acceptable ranges (planned analysis) · el0121:47-198 |
| has decision rule | the contiguous interval of the parameter, containing the set-point | doc_pcp_008_aex_25ebdb86 · 8. Proven acceptable ranges (planned analysis) · el0122:0-196 |
| has propagated draws | 2,000 draws at each of 81 grid points | doc_pcp_008_aex_25ebdb86 · 8. Proven acceptable ranges (planned analysis) · el0121:320-467 |
| propagates by | Monte-Carlo simulation of the same model | doc_pcp_008_aex_25ebdb86 · 8. Proven acceptable ranges (planned analysis) · el0121:199-319 |
| requires in the propagated analysis | the 95 per cent predictive interval | doc_pcp_008_aex_25ebdb86 · 8. Proven acceptable ranges (planned analysis) · el0122:197-447 |
| runs | Two analyses | doc_pcp_008_aex_25ebdb86 · 8. Proven acceptable ranges (planned analysis) · el0121:0-46 |

## Evidence

- **evaluates at set-point** — doc_pcp_008_aex_25ebdb86 · 8. Proven acceptable ranges (planned analysis) · el0121:47-198
  > The first holds the other parameters at their set-points and evaluates the fitted response-surface model across the parameter’s characterization range.
- **has decision rule** — doc_pcp_008_aex_25ebdb86 · 8. Proven acceptable ranges (planned analysis) · el0122:0-196
  > The decision rule is the same in both analyses: the proven acceptable range is the contiguous interval of the parameter, containing the set-point, over which the attribute stays within acceptance.
- **has propagated draws** — doc_pcp_008_aex_25ebdb86 · 8. Proven acceptable ranges (planned analysis) · el0121:320-467
  > The propagated analysis uses 2,000 draws at each of 81 grid points across the range, and it adds the residual variation of the model to every draw.
- **propagates by** — doc_pcp_008_aex_25ebdb86 · 8. Proven acceptable ranges (planned analysis) · el0121:199-319
  > The second varies the other parameters within their normal operating ranges by Monte-Carlo simulation of the same model.
- **requires in the propagated analysis** — doc_pcp_008_aex_25ebdb86 · 8. Proven acceptable ranges (planned analysis) · el0122:197-447
  > In the analysis at set-point the predicted mean must stay within acceptance, whereas in the propagated analysis the 95 per cent predictive interval must stay within acceptance, which is a robustness criterion and gives the narrower of the two ranges.
- **runs** — doc_pcp_008_aex_25ebdb86 · 8. Proven acceptable ranges (planned analysis) · el0121:0-46
  > Two analyses will be run for each combination.

## Related

- [[Anion Exchange Chromatography]]

---
*Built by the fast lane from 1 document(s). Every fact above resolved to a quote in a source document.*
