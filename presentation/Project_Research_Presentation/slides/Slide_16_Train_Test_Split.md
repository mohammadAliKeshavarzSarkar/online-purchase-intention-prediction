# Slide 16 — Training and Testing Split

**Phase:** 04 — Critical Research Investigation  
**Status:** Scientific and editorial review completed; ready for rehearsal

## Full preparation notes (not displayed or read aloud)

Lesson 11 reports an executed stratified split using test_size=0.20, random_state=42 and stratify=y. X contains 17 features; y is Revenue. Training shape (9864, 17), test shape (2466, 17).

| Partition | No purchase | Purchase | Total | Purchase proportion |
|---|---:|---:|---:|---:|
| Training | 8,338 | 1,526 | 9,864 | 15.47% |
| Testing | 2,084 | 382 | 2,466 | 15.49% |

Stratification approximately preserves target proportions; it does not balance classes or guarantee independence across time or customers. Seed 42 aids reproducibility with the same data and library behavior. Fit learned transformations and select models within training data, fitting within each cross-validation fold where applicable. Reserve test evaluation for the final selected procedure. Earlier full-dataset exploration included eventual test rows, so the test partition is not completely untouched by exploratory decisions. No classifier trained; numerical scaling and unified preprocessing pending. PageValues leakage remains unproven.

## Visible slide content

### Preparing for Reliable Evaluation

![Observed stratified partition and class proportions](../figures/slide_16_train_test_split.svg)

**Preserve class proportions; fit on training data.**

*Earlier exploration included the eventual test rows.*

## Speaker notes — delivery script

I divided the dataset into eighty percent for training and twenty percent for testing. As the figure shows, that gives us 9,864 training sessions and 2,466 test sessions.

I used stratification because purchases represent only about 15.5 percent of the observations. Notice that this proportion is almost identical in both sets. Stratification preserves the class distribution; it does not balance the classes.

During model development, I will fit preprocessing and validate models using the training data, with learned transformations fitted separately inside each training fold. The test set is reserved for final evaluation.

However, I had already explored the full dataset, including these test observations. This limits the independence of that evaluation.

**Transition to Slide 17:** A split alone is not enough. We must also ask whether each feature would be available when making a prediction.

### Delivery cues

- Point to the 80/20 partition first, then the nearly identical purchase proportions.
- Distinguish stratification from balancing and acknowledge earlier exploration.
- Estimated delivery: 60–80 seconds including pauses and transition; confirm in personal rehearsal.

### Possible professor questions

| Question | Answer |
|---|---|
| Why stratify? | To approximately preserve the imbalanced target proportions. |
| Does this balance classes? | No, both partitions remain imbalanced. |
| Why seed 42? | Reproducibility, not a scientifically optimal seed. |
| Is the test set untouched? | No, earlier descriptive exploration included its rows; avoid further test-driven decisions. |
| Does the split prevent leakage? | No; feature construction and training-only fitting must also be checked. |
| Have you trained a classifier? | No, the split and categorical encoding are preparation steps. |

## Review record

- Reconciled partition counts with the full dataset and independently recomputed percentages and proportional SVG widths. Checked split arguments against the implementation and observed output against Lesson 11.
- Editorial read-through refined the distinction between stratification and balancing, and clarified training-only preprocessing and validation. The earlier full-dataset exploration caveat remains visible.
- Original SVG geometry and labels checked from source; projected display and personal rehearsal remain pending. No new experiment was run.
- Slide 01 has an older status label, but is treated as reviewed per the supplied baseline; reconcile its status at final cross-slide review.

### Phase 04 final speech continuity review

- Refined the spoken script against the documented experiments and neighboring slides to remove repeated introductions and make the methodological argument easier to deliver. Preserved the distinction between observed findings, unresolved feature construction and planned modeling. No new experiments or changes to the original visual assets. Personal rehearsal and projection remain pending.

### Final deep speech review (Slides 13–17)

- Connected stratification to observed imbalance, clarified fold-specific preprocessing and the intended final test use, and placed prior test exposure at the point of discussing evaluation. No classifier training or unseen-test claim is implied.
- Reviewed the script against the documented lesson, implementation and neighboring slides. No research data, Python code or figure assets changed; personal rehearsal and projection remain pending.

## Source references

- [Lesson 11](../../../docs/02_dataset_exploration/09_train_test_split.md)
- [Implementation](../../../src/02_prepare_data.py)
- [Lesson 12](../../../docs/02_dataset_exploration/10_pagevalues_and_leakage.md)
- [Slide 15](Slide_15_Normalized_Histogram.md)
- [Phase 04 narrative](../Phase_04_Critical_Research_Investigation_Narrative.md)
