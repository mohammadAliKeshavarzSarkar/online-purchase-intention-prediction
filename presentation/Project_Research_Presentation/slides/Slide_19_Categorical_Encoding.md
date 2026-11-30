# Slide 19 — Categorical Encoding

**Phase:** 05 — Data Preparation  
**Status:** Scientific and editorial review completed; ready for rehearsal

## Full preparation notes (not displayed or read aloud)

Lesson 13 documents inspection of seven categorical/binary features on X_train and an executed one-hot transformation of six nominal inputs: Month, VisitorType, Browser, OperatingSystems, Region and TrafficType. Weekend is binary and remains outside this encoded block. Integer category identifiers do not establish a numerical order or distance. Month is treated as nominal in this experiment; cyclic representations could be considered later.

The illustrative VisitorType mapping uses the actual encoder column order (New_Visitor, Other, Returning_Visitor). Each known single-label category activates exactly one indicator within its own block. Zero denotes nonmembership, not nonpurchase. An unknown category with handle_unknown="ignore" produces an all-zero block. The actual implementation uses OneHotEncoder(handle_unknown="ignore", sparse_output=False), fits and transforms training inputs with fit_transform, and transforms test inputs with transform. It returns dense floating-point values; the diagram uses 0 and 1 for clarity. Revenue is separate.

The training split contains rare categories: Browser 9 and TrafficType 12 and 17 each appear once. Individual training folds may not contain all categories. Future cross-validation must refit the encoder inside each training fold rather than reuse the full-training fitted encoder. The earlier full-dataset exploration included test rows; training-only fitting does not undo that exposure. PageValues leakage remains unresolved. Numerical scaling, Weekend integration and unified preprocessing remain pending. No classifier has been trained. Encoding does not guarantee better predictive performance.

## Visible slide content

### Representing Categories Numerically

![Illustrative VisitorType mapping and training-only fitting](../figures/slide_19_categorical_encoding.svg)

## Speaker notes — delivery script

Not every number in the dataset represents a quantity. For example, browser code four is not twice browser code two. Treating these codes as measurements could introduce an artificial ordering.

I used one-hot encoding to represent six categorical features.

Look at the VisitorType example. A new visitor has a one in the New column and zeros in the Other and Returning columns. A returning visitor activates the Returning column instead. These indicators describe category membership, not purchase outcome.

I fitted the encoder on the training data and applied the same mapping to the test data. An unseen category would produce zeros in its own block, rather than changing the learned columns.

**Transition to Slide 20:** The resulting dimensions are shown on the next slide.

### Delivery cues

- Point to one row, then contrast it with another.
- Emphasize that the table is illustrative and zeros mean nonmembership.
- Point to fit + transform versus transform only.
- Estimated delivery: 55–75 seconds including pauses and transition; confirm in personal rehearsal.

### Possible professor questions

| Question | Answer |
|---|---|
| Why not use browser codes directly? | Their numerical order and distance have no established meaning. |
| Why exclude Weekend? | It is binary; the planned representation uses one indicator, not two. |
| What happens with unseen categories? | The corresponding block is all zero under the chosen setting. |
| Why fit only on training? | To avoid learning category mappings from test data; fit again inside each future training fold. |
| Does encoding solve leakage? | No. Earlier full-dataset exploration and unresolved feature availability remain limitations. |
| Does encoding improve accuracy? | Not established; no classifier has been trained. |

## Visual instructions

Use the original editable SVG, with navy and green membership cells. The three rows are illustrative, not sampled observations. Preserve actual column order and the distinction between fitting and transforming.

## Review record

- Reopened Lesson 13 and implementation. Checked the actual New/Other/Returning column order and documented New and Returning sample rows; the diagram's Other row is illustrative, not a sampled observation. Verified fit_transform on training and transform on test, with unknown-category handling.
- Reviewed SVG source geometry: three aligned category rows, distinct active indicators, separated training and testing steps. Rendering and projection remain pending.
- Refined the speech to connect semantic types to encoding, clarify that indicators do not represent purchase outcomes, and distinguish training-only fitting from test transformation. Preserved the limitations and transition to measured dimensions on Slide 20. Editorial read-through completed; personal rehearsal pending. No new experiments or implementation edits.

### Final five-slide speech review

- Added the concrete browser-code example from Lesson 13 and made the visual explanation follow the actual column order. Distinguished the conditional unknown-category behavior from an observed event and preserved the train-only fit rule.
- Read against the preceding and following slides and original figure source. No empirical results, figure assets or implementation files changed. Personal rehearsal and projection remain pending.

## Source references

- [Lesson 13 — Categorical encoding](../../../docs/02_dataset_exploration/11_categorical_encoding.md)
- [Implementation](../../../src/02_prepare_data.py)
- [Slide 18](Slide_18_Potential_Data_Leakage.md)
- [Phase 05 narrative](../Phase_05_Data_Preparation_Narrative.md)
