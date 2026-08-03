# Wiki corrections sitting — what to do

**Batch:** `wiki_corrections_s1_n100.html`, drawn 2026-08-01, stratified, seed 1, 100 claims.
**Wiki:** `run_full_corpus`, 175 pages, 1,559 facts, 20 documents, digest `c358df02b6ac9fd5`.
**Time:** about three to four hours. The first judged sitting was 56 items in roughly two.

**The 56-claim batch is a subset of this one**, so anything already marked in
`wiki_corrections_s1_n56.html` still applies — export that file first, then work through this
one. The draw is nested by construction: a larger sample from one seed always contains the
smaller.

**A caution about the size, since you chose it knowing this.** Only ten of your judgements
reach the next build: `few_shot_block` sends five confirmations and five rejections. The extra
44 claims buy a wider pool to pick those ten from, and a better chance of spotting a defect
*class* — which is worth more than any ten examples, and which one sitting has already
produced once.

---

## 1. What this sitting is for, and what it is not for

**It is for corrections.** Your verdicts are written into `processed/review_decisions.json`.
The next build reads that file and puts up to five confirmations and five rejections into the
extraction prompt, so the model sees what you accepted and what you rejected last time. That is
the only channel in this project through which a person's judgement improves a later build.

**It is not for a rate.** The draw gave every kind of page a share, with a floor of one, so the
thin kinds are over-represented on purpose: `company` and `equipment` hold one claim each and a
proportional sample of 56 would have drawn **zero** from six of the twenty kinds. The
consequence is that **the fraction you accept here is not the fraction of the wiki that is
right**, and no number from this sitting may be quoted as one. The tool prints that warning
itself.

**One thing to know before you spend the time.** The correction loop has never been measured. No
entry in `docs/results/` tests whether those few-shot examples improve a build. This is a
well-motivated bet, not a proven return, and its size is capped at ten examples.

## 2. Open the batch

```bash
xdg-open ~/Nextcloud/Datasets/nlp_reports/run_full_corpus/exports/review/wiki_corrections_s1_n100.html
```

One file. No server, no network, nothing to install. Claims on the left, the source document on
the right with the cited sentence highlighted.

## 3. What to do with each claim

For each of the 100, read the claim on the left and the highlighted sentence on the right, then
ask **one** question:

> Does the sentence on the right actually support the claim on the left?

Then mark it. The viewer gives you two buttons per claim:

| Mark | Meaning |
|---|---|
| **confirm** | the sentence supports the claim as written |
| **reject** | it does not |

**And type in the box under the claim to say what is wrong and what it should say.** That box
was added on 2026-08-01 after you hit its absence: a verdict alone cannot record that
`DEV-008-003 has released pH 7.32` has the right number and the wrong subject, or that it
should read `LOT-BUF-8815 was released with a pH of 7.32`.

**The comment is the part the next build learns from.** A rejection reaches the prompt as the
quote alone; a rejection with a comment reaches it as the quote *and* your correction.

**A comment is exported whether or not you gave a verdict.** If you can say what is wrong but
not which of two words fits, write the comment and leave the verdict alone. It is recorded as
`corrected`, and the note says plainly that no verdict was given rather than inferring one.

**Both are useful and rejections are worth more.** "This looked right and was not" is the harder
lesson and the prompt carries it forward explicitly. If you can only get through half the batch,
a spread of confirmations and rejections beats a complete pass of confirmations.

### What counts as a rejection

- The quote does not say what the claim says.
- The claim is right but the quote is the wrong evidence for it.
- The number, range or unit differs from the quote, in any digit.
- The claim reads as general when the quote is about one step, one scale or one study.
- The quote is a table separator, a heading or a fragment carrying no content.

### What does not count as a rejection

- The wording is clumsy but the meaning matches.
- The quote proves the claim and also says other things.
- You would have put the fact on a different page.

**If you are unsure, leave it unmarked.** An unmarked claim is recorded as "not judged", which is
different from "acceptable" and is treated differently. Do not guess to clear the list.

## 4. Export when you are done, or when you stop

Click **export corrections** at the top of the page. Your browser downloads
`review_decisions.json`.

Put it here, exactly:

```bash
mv ~/Downloads/review_decisions.json \
   ~/Nextcloud/Datasets/nlp_reports/run_full_corpus/processed/review_decisions.json
```

That is the path the next build reads by default. **Stopping early is fine** — export what you
have. A partial file is used exactly the same way.

## 5. Tell me when it is there

I will check it loaded, report how many decisions it holds and how many reach the prompt, and
say what the rebuild will carry.

**One thing I must do at that point and would otherwise get wrong:** the rebuild writes into a
*fresh* `DATA_DIR` so the current wiki survives as the before-figure, and `review_decisions.json`
resolves under that new folder, where it is empty. The rebuild has to be pointed at this file
explicitly with `--review-decisions`, or your two hours contribute nothing.

## 6. What is in the batch

100 claims, every one of the 20 kinds represented, all located in their source document.

| Claims | Kind | Of a population of |
|---:|---|---:|
| 6 | designed experiment | 73 |
| 6 | in-process attribute | 162 |
| 6 | process parameter | 516 |
| 6 | process performance measure | 71 |
| 6 | quality attribute | 195 |
| 6 | scale-down model | 39 |
| 6 | source document | 151 |
| 6 | unit operation | 121 |
| 5 | analytical method | 35 |
| 5 | design space | 38 |
| 5 | deviation | 36 |
| 5 | manufacturing site | 6 |
| 5 | material lot | 8 |
| 5 | planned analysis | 12 |
| 5 | product | 18 |
| 5 | standard operating procedure | 39 |
| 5 | transfer gap | 24 |
| 5 | univariate study | 13 |
| 1 | company | 1 |
| 1 | equipment | 1 |

To redraw the identical batch: `--sample 100 --seed 1 --stratify`.

## 7. One thing already found, worth watching for

`DEV-008-03 has released pH 7.32` reads as though a deviation has a pH. Checked: the claim is
**also** on `LOT-BUF-8815`, correctly, from the same quote, so nothing is lost. What the
deviation page's copy lacks is a subject — the same shape as the step-scoping defect one level
over, where a fact's scope lived only in its quote.

Measured across the wiki: **60 of 760 quotes back facts on more than one page.** Some are
legitimate, such as one sponsor sentence naming three sites.

If several claims show that shape, stop and say so. A repeated shape is a prompt fix, and a
prompt fix is worth more than the whole sitting.
