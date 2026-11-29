# Phase 04 — Critical Research Investigation: Master Speech

**Status:** Three reviewed scripts consolidated and synchronized; ready for personal rehearsal. SVG projection checks remain pending.

**Spoken word count:** 329. Estimated delivery: approximately 3–4 minutes including pauses and figure-pointing. Total presentation duration is unspecified. Headings are delivery cues, not spoken words.

## Slide 16 — Training and Testing Split

After exploring the dataset, I divided the observations into training and testing sets using a stratified eighty-twenty split.

The training set contains 9,864 sessions, and the test set contains 2,466. The purchase proportions are approximately 15.47 and 15.49 percent, respectively. Stratification preserves the original class distribution approximately; it does not eliminate the imbalance.

The training partition is for fitting preprocessing and selecting models through validation, while the test partition is reserved for final evaluation. However, earlier exploration included all observations, so I cannot describe this test set as completely untouched.

No classifier has been trained yet.

Before modeling, I investigated the meaning of PageValues and whether it would be available at prediction time.

## Slide 17 — Understanding PageValues

Page Value is a web analytics metric that assigns monetary value to pages associated with conversions, rather than measuring how much each visitor spent.

Imagine three sessions visiting the same product page. Two visitors each spend one hundred dollars after viewing the page, and the third leaves without buying. Dividing the two hundred dollars by three unique pageviews gives a Page Value of about sixty-seven dollars, assuming no additional goal value.

This is a hypothetical example, not the dataset's exact calculation.

Could the recorded PageValues feature contain information from the very purchase we want to predict? That is the risk I investigated next.

## Slide 18 — Potential Data Leakage

I compared PageValues between the two purchase-outcome groups. About eleven percent of non-purchasing sessions had a value above zero, compared with eighty-one percent of purchasing sessions. The correlation with Revenue was approximately zero point four nine.

This is a clear association, but it does not tell us whether the feature contains information from the current transaction.

My next step is to compare models using all seventeen raw features against models using sixteen, excluding PageValues. Both configurations will use the same training cross-validation conditions. This experiment has not yet been performed, and even a performance difference would not prove leakage.

Before training these models, I began preparing the input features, starting with categorical encoding.

## Review and rehearsal notes

- Extracted the current reviewed scripts directly from Slides 16–18; removed transition labels, preserving the spoken wording.
- Narrative: establish a stratified evaluation split, understand the PageValues metric using a hypothetical example, then present measured associations and a proposed sensitivity analysis.
- Distinguish historical data available at prediction time from outcome-derived information. Neither the metric definition nor its association with Revenue establishes leakage.
- The full-dataset EDA included eventual test rows, including the PageValues analysis after splitting. A later split cannot reverse earlier exposure. The proposed comparison is not a completed experiment or a guarantee of feature safety.
- Rehearse with the original editable SVGs; verify rendered display and projection. No new experiments or model results were introduced.

## Slide references

- [Slide 16 — Training and Testing Split](slides/Slide_16_Train_Test_Split.md)
- [Slide 17 — Understanding PageValues](slides/Slide_17_Understanding_PageValues.md)
- [Slide 18 — Potential Data Leakage](slides/Slide_18_Potential_Data_Leakage.md)
