# Slide 20 — Transformation Results

**Phase:** 05 — Data Preparation  
**Status:** Draft for scientific and editorial review

## Full preparation notes (not displayed or read aloud)

Lesson 13 records executed output on 2026-11-28. The six nominal inputs expand to 63 indicators: Month 10, VisitorType 3, Browser 13, OperatingSystems 8, Region 9, TrafficType 20. Training shape changes from (9864, 6) for the selected block to (9864, 63); testing from (2466, 6) to (2466, 63). Original full input shapes were (9864, 17) and (2466, 17). The row counts remain unchanged. The source code uses training-only fit_transform and test transform, get_feature_names_out, and preserves training indices for the displayed comparison. Actual row 4263 is Returning_Visitor with indicators (0,0,1); row 9335 is New_Visitor with (1,0,0), in New/Other/Returning order. These examples are not a dataset-wide validation.

The proposed combined width is 63 + 10 numerical + 1 Weekend = 74, assuming all original features including PageValues are retained and no additional transformations change width. It is not an observed matrix. Scaling, binary integration, unified preprocessing and classifier training remain pending. Fold-specific category counts may differ. Encoding adds columns, not new raw information, and does not establish predictive performance. Earlier full-dataset exploration included eventual test rows; PageValues leakage remains unproven. Future validation must fit preprocessing inside each training fold.

## Visible slide content

### From Categories to Model Inputs

![Observed encoded block dimensions and planned combined width](../figures/slide_20_transformation_results.svg)

## Speaker notes — delivery script

The six categorical features produced sixty-three indicator columns. The training and test blocks have 9,864 and 2,466 rows respectively, with the same sixty-three columns.

The next step is to combine these indicators with ten numerical features and one Weekend indicator, giving an expected total of seventy-four columns. This has not been implemented yet.

**Transition to Phase 06:** Let me summarize the progress and remaining work.

### Delivery cues

- Point to the observed blocks before the planned width.
- Estimated delivery: 45–60 seconds; personal rehearsal pending.

### Possible professor questions

| Question | Answer |
|---|---|
| Why 63? | Sum of the six training category counts. |
| Why 74? | Expected 63 + 10 + 1 with all original inputs retained. |
| Does encoding add information? | No new raw information; it changes representation. |
| Is 74 guaranteed in every fold? | No, training categories can differ. |
| Has the model been trained? | No; scaling and integration are pending. |
| Does this resolve leakage? | No; feature provenance and prior full-data exploration remain concerns. |

## Visual instructions

Use the original SVG; observed blocks in green, planned arithmetic in outlined neutral boxes. Shapes are labels, not proportional areas.

## Source references

- [Lesson 13](../../../docs/02_dataset_exploration/11_categorical_encoding.md)
- [Implementation](../../../src/02_prepare_data.py)
- [Slide 19](Slide_19_Categorical_Encoding.md)
- [Phase 05 narrative](../Phase_05_Data_Preparation_Narrative.md)
