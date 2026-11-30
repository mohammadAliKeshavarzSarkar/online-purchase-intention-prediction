# Phase 05 — Data Preparation: Master Speech

**Status:** Reviewed and synchronized; ready for personal rehearsal. Projection pending.

**Spoken words:** 222. Estimated delivery: 2–3 minutes including pauses.

## Slide 19 — Categorical Encoding

Not every number in the dataset represents a quantity. For example, browser code four is not twice browser code two. Treating these codes as measurements could introduce an artificial ordering.

I used one-hot encoding to represent six categorical features.

Look at the VisitorType example. A new visitor has a one in the New column and zeros in the Other and Returning columns. A returning visitor activates the Returning column instead. These indicators describe category membership, not purchase outcome.

I fitted the encoder on the training data and applied the same mapping to the test data. An unseen category would produce zeros in its own block, rather than changing the learned columns.

The resulting dimensions are shown on the next slide.

## Slide 20 — Transformation Results

Here are the actual results of the transformation.

The six categorical features expanded into sixty-three indicator columns, exactly as expected from the categories observed in the training set. Both partitions kept the same number of sessions, and both now have the same sixty-three encoded columns.

The lower part of the figure shows the planned combined representation. By adding ten numerical features and one binary Weekend indicator, I expect seventy-four columns if all original features are retained.

That complete matrix has not yet been assembled. Numerical scaling and integration remain to be done.

This brings us to the current stage of the research.

## Review notes

- Final five-slide speech review synchronized the revised script(s) and clarified the distinct role of each slide. No experimental results or visuals changed.

Both scripts distinguish illustrative mapping from observed output and planned integration. Training-only fitting does not reverse earlier full-dataset exploration; PageValues leakage remains unresolved. No classifier trained. Future preprocessing must be fitted within each training fold.

## Slide references

- [Slide 19](slides/Slide_19_Categorical_Encoding.md)
- [Slide 20](slides/Slide_20_Transformation_Results.md)
