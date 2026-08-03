# Qualifier provenance: where every fact's context can be traced to

Measured against `/home/moritz/Nextcloud/Datasets/nlp_reports/run_full_corpus/exports/wiki/wiki.json`.
**825 value(s) over 1,559 visible fact(s).** 402 fact(s) carry at least one qualifier.

**This count is a symptom a person reads and never a score.** It is gameable in one line: a prompt that asks for fewer qualifiers drives every group to zero, including the groups that were right. So every figure below is given per group and per key, and this report computes no single number for the wiki.

**A wiki with no qualifier value reports `n/a`, never 0%.** There is no denominator, and 0% would read as a measurement rather than as its absence.

## Where the values trace to

| Group | What it means | Values | Share |
|---|---|---:|---:|
| `own_quote` | verbatim in the fact's own quote | 50 | 6.1% |
| `page_name` | the name of a page in this wiki | 245 | 29.7% |
| `page_name_suffix` | a page name plus a bracketed suffix, so nothing can join on it | 161 | 19.5% |
| `symbol_resolved` | a symbol and an expansion, and the expansion names a page | 28 | 3.4% |
| `symbol_unresolved` | a symbol and an expansion, and the expansion names nothing | 10 | 1.2% |
| `free` | a classification with no target vocabulary | 331 | 40.1% |

**199 value(s) name a page nothing can join on, or a symbol.** Those are the three middle groups. `free` is not counted with them: those values are not wrong, they have no target vocabulary, and supplying one is a different piece of work.

## The same split, per qualifier key

The total hides the shape of the problem. A group concentrated in one key is one defect; the same count spread over ten keys is ten.

| Key | Values | `own_quote` | `page_name` | `page_name_suffix` | `symbol_resolved` | `symbol_unresolved` | `free` |
|---|---:|---:|---:|---:|---:|---:|---:|
| step | 357 |  | 196 | 161 |  |  |  |
| design | 217 |  |  |  |  |  | 217 |
| basis | 101 | 4 | 27 |  |  |  | 70 |
| term | 51 | 13 |  |  | 28 | 10 |  |
| factor | 32 |  | 22 |  |  |  | 10 |
| n | 24 | 24 |  |  |  |  |  |
| scale | 21 | 1 |  |  |  |  | 20 |
| study | 9 |  |  |  |  |  | 9 |
| limit | 3 | 3 |  |  |  |  |  |
| comparator | 2 |  |  |  |  |  | 2 |
| response | 2 | 2 |  |  |  |  |  |
| attribute | 1 |  |  |  |  |  | 1 |
| concentration | 1 | 1 |  |  |  |  |  |
| condition | 1 |  |  |  |  |  | 1 |
| corner | 1 |  |  |  |  |  | 1 |
| set-point | 1 | 1 |  |  |  |  |  |
| through | 1 | 1 |  |  |  |  |  |

## Symbols, and what each document says they mean

One row per symbol and expansion pair, **not per symbol**. The same letter reading differently in two documents is two rows and not a conflict: a coded letter is a convention one document adopts for one study, so no corpus-wide vocabulary can hold it and none should try.

| Symbol | Expansion | Names a page | Facts | Documents |
|---|---|---|---:|---|
| `A` | inactivation pH | yes | 2 | doc_pcr_006_viral_inactivation_57b04fdc |
| `A` | load pH | yes | 5 | doc_pcr_008_aex_9fbdd08e |
| `A` | protein load | yes | 5 | doc_pcr_007_cex_79aefda9 |
| `A` | volumetric load | no | 2 | doc_pcr_009_virus_filtration_ca3b5d67 |
| `AB` | load x conductivity | no | 2 | doc_pcr_007_cex_79aefda9 |
| `AB` | pH x wash conductivity | no | 2 | doc_pcr_008_aex_9fbdd08e |
| `B` | equil/wash-1 conductivity | yes | 2 | doc_pcr_008_aex_9fbdd08e |
| `B` | hold time | yes | 5 | doc_pcr_006_viral_inactivation_57b04fdc |
| `B` | load/wash conductivity | yes | 2 | doc_pcr_007_cex_79aefda9 |
| `C` | elution pH | no | 2 | doc_pcr_007_cex_79aefda9 |
| `C` | load conductivity | yes | 3 | doc_pcr_008_aex_9fbdd08e |
| `C` | temperature | yes | 4 | doc_pcr_006_viral_inactivation_57b04fdc |
| `D` | stop-collect | no | 2 | doc_pcr_007_cex_79aefda9 |

## Every value, best traceability first

| Group | Key | Value | Page | Claim |
|---|---|---|---|---|
| `own_quote` | basis | integrated process | A-Mab | has overall drug-substance yield |
| `own_quote` | basis | predicted | Design space (Production Bioreactor) | has worst case for high mannose |
| `own_quote` | basis | predicted | Design space (Production Bioreactor) | has worst case for aggregate |
| `own_quote` | basis | predicted | Design space (Production Bioreactor) | has minimum predicted afucosylation |
| `own_quote` | concentration | 75 g/L | A-Mab | delivers drug substance mass |
| `own_quote` | limit | 10 % | Design space (Production Bioreactor) | has worst case for high mannose |
| `own_quote` | limit | 2 % | Design space (Production Bioreactor) | has minimum predicted afucosylation |
| `own_quote` | limit | 5 % | Design space (Production Bioreactor) | has worst case for aggregate |
| `own_quote` | n | 4 | Acidic charge variants (deamidation) | has response-surface centre-point mean |
| `own_quote` | n | 4 | Acidic charge variants (deamidation) | has response-surface centre-point stand… |
| `own_quote` | n | 4 | Acidic charge variants (deamidation) | has response-surface centre-point %CV |
| `own_quote` | n | 4 | Afucosylation | has response-surface centre-point mean |
| `own_quote` | n | 4 | Afucosylation | has response-surface centre-point stand… |
| `own_quote` | n | 4 | Afucosylation | has response-surface centre-point %CV |
| `own_quote` | n | 4 | Aggregates (HMW) | has response-surface centre-point mean |
| `own_quote` | n | 4 | Aggregates (HMW) | has response-surface centre-point stand… |
| `own_quote` | n | 4 | Aggregates (HMW) | has response-surface centre-point %CV |
| `own_quote` | n | 4 | Eluate-pool HCP | has centre-point mean |
| `own_quote` | n | 4 | Eluate-pool HCP | has centre-point standard deviation |
| `own_quote` | n | 4 | Eluate-pool HCP | has centre-point %CV |
| `own_quote` | n | 4 | Galactosylation (total %Gal) | has response-surface centre-point mean |
| `own_quote` | n | 4 | Galactosylation (total %Gal) | has response-surface centre-point stand… |
| `own_quote` | n | 4 | Galactosylation (total %Gal) | has response-surface centre-point %CV |
| `own_quote` | n | 4 | High Mannose | has response-surface centre-point mean |
| `own_quote` | n | 4 | High Mannose | has response-surface centre-point stand… |
| `own_quote` | n | 4 | High Mannose | has response-surface centre-point %CV |
| `own_quote` | n | 4 | Leached Protein A | has centre-point mean |
| `own_quote` | n | 4 | Leached Protein A | has centre-point standard deviation |
| `own_quote` | n | 4 | Leached Protein A | has centre-point %CV |
| `own_quote` | n | 4 | Step yield | has centre-point mean |
| `own_quote` | n | 4 | Step yield | has centre-point standard deviation |
| `own_quote` | n | 4 | Step yield | has centre-point %CV |
| `own_quote` | response | Acidic variants | Response-surface design (Production Bio… | has smallest lack-of-fit p-value |
| `own_quote` | response | Afucosylation | Screening design (Production Bioreactor) | has worst predicted coefficient of dete… |
| `own_quote` | scale | 15,000-L production culture | A-Mab | has overall drug-substance yield |
| `own_quote` | set-point | 12 % | DEV-003-02 | has delivered volume |
| `own_quote` | term | A | Eluate-pool HCP | has response-surface coefficient |
| `own_quote` | term | A | Step yield | has response-surface coefficient |
| `own_quote` | term | AB | Eluate-pool HCP | has response-surface coefficient |
| `own_quote` | term | AC | Step yield | has response-surface coefficient |

785 further row(s) are not shown here. The JSON beside this file holds all 825.

