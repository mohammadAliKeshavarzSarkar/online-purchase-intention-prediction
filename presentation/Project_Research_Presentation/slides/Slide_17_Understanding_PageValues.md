# Slide 17 — Understanding PageValues

**Phase:** 04 — Critical Research Investigation  
**Status:** Scientific and editorial review completed; ready for rehearsal  
**Presentation type:** Research progress report

## Full preparation notes (not displayed or read aloud)

Research question: What does PageValues represent, and why does its construction matter before training a classifier?

Lesson 12 describes Page Value as a web analytics metric that attributes monetary value to pages associated with conversions. It is neither a page count nor a visitor's individual spending or session duration. The lesson describes a general legacy Google Analytics formula:

`Page Value = (transaction revenue + total goal value) / unique pageviews`

The legacy formula is independently supported by Google's July 24, 2012 Analytics article; eligible conversions occur after the page view. A unique pageview counts a visit containing the page, not every repeated view. This source verifies the illustrative metric definition, not the construction of the recorded UCI feature. The UCI dataset describes PageValues as an average page-value measure for pages visited before a transaction. The exact aggregation, attribution window, and contribution of the current transaction have not been established in the project. Do not assume that the example below reconstructs the dataset's feature.

### Hypothetical illustration (not measured data)

Assume three sessions each have one eligible unique pageview of the same product page, with two purchases of $100 each occurring after the page was viewed, attributed to that page, and no additional goal value. The illustrative calculation is (100 + 100 + 0)/3 = $66.67 per unique pageview, rounded to cents. This is an attributed average, not the amount each visitor paid. A non-purchasing session could have nonzero PageValues if it visits pages whose values were assigned using previously available historical information. This possibility does not establish how UCI PageValues was produced.

A historical value available at prediction time could be a legitimate feature. A value derived using the current transaction or other information unavailable at the intended prediction time could introduce leakage. The feature's association with Revenue alone cannot establish which case applies. Slide 18 will present the observed association and planned with/without-PageValues comparison. No classifier has been trained; earlier full-dataset exploration included the eventual test rows. No new experiment was run here.

## Visible slide content

### What Does PageValues Actually Measure?

**Monetary value attributed to pages associated with conversions**

![Hypothetical Page Value attribution example: two $100 purchases and three eligible unique pageviews](../figures/slide_17_pagevalues_meaning.svg)

## Speaker notes — delivery script

One feature that deserves particular attention is PageValues.

In legacy web analytics, Page Value describes the monetary value attributed to a page based on conversions associated with it. It is not the amount an individual visitor spends.

Consider this hypothetical example. Three sessions view the same product page. Two lead to purchases of one hundred dollars each after viewing the page, and one ends without a purchase.

Assuming those three eligible unique pageviews and no additional goal value, we divide the two hundred dollars of attributed revenue by three. The Page Value is approximately sixty-seven dollars per unique pageview.

This explains the concept, not the exact calculation used in our dataset.

**Transition to Slide 18:** Could the recorded PageValues feature contain information from the purchase we want to predict?

### Delivery cues

- Introduce the feature's meaning, then point to each session in the illustration.
- Say the example is hypothetical before presenting the calculation.
- Emphasize that the illustration is not the UCI calculation.
- Estimated delivery: 55–75 seconds including pauses and transition; confirm in personal rehearsal.
- Reserve measured PageValues statistics and the proposed ablation for Slide 18.

### Possible professor questions

| Question | Answer |
|---|---|
| Does PageValues represent individual spending? | No. It is a page-value metric associated with conversions; individual spending is different. |
| Why use three unique pageviews in the example? | Under the stated hypothetical assumptions, each session contributes one eligible unique pageview. |
| Why is there a non-purchasing session in the example? | The attributed page value is calculated across eligible pageviews, not a separate transaction amount for each viewer. |
| Could PageValues be positive without a purchase? | Yes, if a recorded value is derived from previously assigned historical page values. The actual UCI construction is unresolved. |
| Is this the actual UCI formula? | No. It is a simplified teaching example based on Lesson 12's description of legacy analytics; the dataset's exact computation is not established here. |
| Is PageValues definitely leakage? | No. Its availability at prediction time and construction need investigation; correlation alone does not prove leakage. |

## Visual instructions

- Use the original editable SVG with the established navy, green and blue-gray palette, typography and spacing from Slide 13.
- Show the three equally sized session cards, the explicit assumptions, the calculation and its interpretation.
- Preserve the prominent hypothetical label. Do not include actual PageValues statistics in this figure; they belong to Slide 18.
- The example illustrates a metric definition; it does not establish an attribution window or current-session feature availability.

## Review record

- Checked the metric description and simplified attribution example against Lesson 12. Two attributed $100 purchases and three eligible unique pageviews yield $200/3, rounded to $66.67; the assumptions and hypothetical status are explicit.
- Inspected the SVG source for consistent spacing, aligned session cards, legible hierarchy and matching numeric labels. This is an explanatory diagram, not a measured result or a reconstruction of UCI's feature. Rendering and classroom projection are not independently tested in this review.
- Refined the speaking script to avoid repeating Slide 16 and to frame the leakage question around the intended prediction time rather than merely whether the purchase occurred. The exact dataset attribution window and aggregation remain unresolved.
- Confirmed the transition to Slide 18 and retained the full-dataset exploration limitation. No new experiments were performed. The original review was grounded in Lesson 12; subsequent external verification is documented below. Personal rehearsal remains pending.

### Final scientific and speech refinement

- Reopened Lesson 12, Slide 16 and the SVG. Independently confirmed the general legacy Page Value formula in Google's 2012 article and the dataset feature description in UCI's official metadata. Neither establishes the exact attribution window or whether the current transaction contributes to the recorded feature.
- Clarified that the example's two attributed purchases occur after page viewing. The $66.67 result is an illustrative page-level value, not a measured UCI observation or an amount charged to a visitor.
- Shortened the delivery script, removed the opening that repeated Slide 16's transition, and ended with the specific research question about potential outcome-derived information. Preserved the separation of definition (Slide 17) from measured associations and proposed modeling comparison (Slide 18).
- Rechecked SVG source geometry and text hierarchy; preserved the original editable design. Fresh rendering, projection and personal rehearsal remain pending. No experimental data or code changed.

### Phase 04 final speech continuity review

- Refined the spoken script against the documented experiments and neighboring slides to remove repeated introductions and make the methodological argument easier to deliver. Preserved the distinction between observed findings, unresolved feature construction and planned modeling. No new experiments or changes to the original visual assets. Personal rehearsal and projection remain pending.

### Final deep speech review (Slides 13–17)

- Introduced PageValues directly from the feature-availability question, specified the legacy analytics framing and the per-unique-pageview unit, and separated the assumptions and arithmetic into shorter spoken sentences. Preserved the hypothetical status and the exact UCI construction uncertainty. No new external verification was performed in this speech pass.
- Reviewed the script against the documented lesson, implementation and neighboring slides. No research data, Python code or figure assets changed; personal rehearsal and projection remain pending.

## Source references

- [Google Analytics — Understanding And Using Page Value (July 24, 2012)](https://analytics.googleblog.com/2012/07/understanding-and-using-page-value.html)
- [UCI official dataset description](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset)

- [Lesson 12 — PageValues and potential leakage](../../../docs/02_dataset_exploration/10_pagevalues_and_leakage.md)
- [Lesson 11 — Train-test split](../../../docs/02_dataset_exploration/09_train_test_split.md)
- [Implementation](../../../src/02_prepare_data.py)
- [Slide 16](Slide_16_Train_Test_Split.md)
- [Phase 04 narrative](../Phase_04_Critical_Research_Investigation_Narrative.md)
