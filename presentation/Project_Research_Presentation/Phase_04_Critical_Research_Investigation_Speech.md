# Phase 04 — Critical Research Investigation: Master Speech

**Status:** Final phase-level scientific and editorial review completed; ready for personal rehearsal. SVG projection checks remain pending.

**Spoken word count:** 358. Estimated delivery: approximately 3–4 minutes including pauses and figure-pointing; actual timing depends on rehearsal. Total presentation duration is unspecified. Headings are delivery cues, not spoken words.

## Slide 16 — Training and Testing Split

I reserved eighty percent of the sessions for training and twenty percent for testing. That gives us 9,864 training sessions and 2,466 test sessions.

Notice that the purchase proportion is about 15.5 percent in both sets. This is the purpose of stratification: it preserves the class proportions rather than balancing the classes.

I will use the training set to fit preprocessing and validate models, reserving the test set for final evaluation. As mentioned earlier, the full dataset has already been explored, which limits the independence of that evaluation.

A split alone cannot prevent leakage. I also needed to investigate what individual features represent, especially PageValues.

## Slide 17 — Understanding PageValues

Page Value is a web analytics metric that assigns monetary value to pages associated with conversions. It is not the amount spent by an individual visitor.

Consider this hypothetical example. Three sessions view the same product page. Two end in purchases of one hundred dollars each after viewing the page, and the third ends without a purchase. With two hundred dollars in attributed revenue, three eligible unique pageviews and no additional goal value, the Page Value is about sixty-seven dollars.

This illustrates the concept, but we do not know the dataset's exact calculation.

Could the recorded feature contain information from the purchase we want to predict?

## Slide 18 — Potential Data Leakage

To investigate this possibility, I first examined how PageValues differs between purchasing and non-purchasing sessions.

As the bars show, about eleven percent of non-purchasing sessions had a value above zero, compared with eighty-one percent of purchasing sessions. The Pearson correlation with Revenue was about zero point four nine.

The association is substantial, but it does not establish leakage. If PageValues includes information unavailable when a prediction is made, it could give the model an unfair advantage. We do not yet know exactly how the feature was constructed.

This analysis also included the test observations.

I plan to compare two configurations: all seventeen original features and sixteen without PageValues, using the same training cross-validation folds and metrics. A performance difference would show how sensitive the results are to this feature, not prove leakage.

Before making that comparison, I need to complete the preprocessing. I began with categorical encoding.

## Review and rehearsal notes

- Final five-slide speech review synchronized the revised script(s) and clarified the distinct role of each slide. No experimental results or visuals changed.

- All three scripts were reviewed together with the preceding Phase 03 transition and synchronized directly from the individual slide files. The revised narrative distinguishes preserving the class distribution from balancing classes, connects the split to the feature-availability question, and distinguishes the observed PageValues association from the planned sensitivity analysis.
- The observed purchase-group proportions, correlation and hypothetical example agree with the documented Lessons 11–12. The proposed comparison uses 17 versus 16 raw input features before encoding, with matched training cross-validation folds, metrics and comparable model/tuning protocols.
- A performance change cannot by itself establish leakage. Historical availability and the exact feature construction still require investigation. No classifier has yet been trained.
- Full-dataset exploration included eventual test rows, and the PageValues analysis specifically used full X and y after creating the split. This limitation is acknowledged aloud. Avoid additional test-driven modeling decisions; a later split cannot reverse prior exposure.
- The original SVGs, research data and Python implementation were preserved. Source-level figure checks and editorial read-through are complete; fresh rendered display, classroom projection and personal rehearsal remain pending.

## Slide references

- [Slide 16 — Training and Testing Split](slides/Slide_16_Train_Test_Split.md)
- [Slide 17 — Understanding PageValues](slides/Slide_17_Understanding_PageValues.md)
- [Slide 18 — Potential Data Leakage](slides/Slide_18_Potential_Data_Leakage.md)
