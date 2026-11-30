# Phase 04 — Critical Research Investigation: Master Speech

**Status:** Final phase-level scientific and editorial review completed; ready for personal rehearsal. SVG projection checks remain pending.

**Spoken word count:** 404. Estimated delivery: approximately 3–5 minutes including pauses and figure-pointing; actual timing depends on rehearsal. Total presentation duration is unspecified. Headings are delivery cues, not spoken words.

## Slide 16 — Training and Testing Split

I divided the dataset into eighty percent for training and twenty percent for testing. As the figure shows, that gives us 9,864 training sessions and 2,466 test sessions.

I used stratification because purchases represent only about 15.5 percent of the observations. Notice that this proportion is almost identical in both sets. Stratification preserves the class distribution; it does not balance the classes.

During model development, I will fit preprocessing and validate models using the training data, with learned transformations fitted separately inside each training fold. The test set is reserved for final evaluation.

However, I had already explored the full dataset, including these test observations. This limits the independence of that evaluation.

A split alone is not enough. We must also ask whether each feature would be available when making a prediction.

## Slide 17 — Understanding PageValues

One feature that deserves particular attention is PageValues.

In legacy web analytics, Page Value describes the monetary value attributed to a page based on conversions associated with it. It is not the amount an individual visitor spends.

Consider this hypothetical example. Three sessions view the same product page. Two lead to purchases of one hundred dollars each after viewing the page, and one ends without a purchase.

Assuming those three eligible unique pageviews and no additional goal value, we divide the two hundred dollars of attributed revenue by three. The Page Value is approximately sixty-seven dollars per unique pageview.

This explains the concept, not the exact calculation used in our dataset.

Could the recorded PageValues feature contain information from the purchase we want to predict?

## Slide 18 — Potential Data Leakage

To investigate this possibility, I first examined how PageValues differs between purchasing and non-purchasing sessions.

As the bars show, about eleven percent of non-purchasing sessions had a value above zero, compared with eighty-one percent of purchasing sessions. The Pearson correlation with Revenue was about zero point four nine.

The association is substantial, but it does not establish leakage. If PageValues includes information unavailable when a prediction is made, it could give the model an unfair advantage. We do not yet know exactly how the feature was constructed.

This analysis also included the test observations.

I plan to compare two configurations: all seventeen original features and sixteen without PageValues, using the same training cross-validation folds and metrics. A performance difference would show how sensitive the results are to this feature, not prove leakage.

Before making that comparison, I need to complete the preprocessing. I began with categorical encoding.

## Review and rehearsal notes

- Deep speech review of Slides 13–17 synchronized the revised sections; preserved all other slide scripts. Original PNG visual display checks and personal rehearsal remain pending.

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
