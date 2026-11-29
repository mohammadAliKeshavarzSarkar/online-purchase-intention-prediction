# Slide 07 — Understanding Features

**Phase:** 02 — Understanding the Dataset  
**Status:** Draft for scientific and editorial review  
**Presentation type:** Research progress report

## Full preparation notes (not displayed or read aloud)

The 17 original inputs are grouped by semantic meaning, consistent with the documented encoding configuration. These counts are derived from the original schema and are not transformed feature counts.

| Group | Count | Original feature names |
|---|---:|---|
| Numerical | 10 | Administrative, Administrative_Duration, Informational, Informational_Duration, ProductRelated, ProductRelated_Duration, BounceRates, ExitRates, PageValues, SpecialDay |
| Categorical | 6 | Month, VisitorType, Browser, OperatingSystems, Region, TrafficType |
| Boolean | 1 | Weekend |
| Separate target | 1 | Revenue |

The numerical group includes counts, durations, rates and other analytics measures. SpecialDay is a numerical proximity measure; it is not a Boolean holiday flag. Month is a calendar category, treated as nominal in the current encoding experiment, not a claim that calendar order or cyclic representations are irrelevant. Integer-coded browser, operating-system, region and traffic categories do not establish a meaningful numerical distance or identify the original category names. Weekend is a binary input; Revenue is the observed purchase label, not monetary revenue or an input.

Feature semantics guide preprocessing. The six nominal inputs have been one-hot encoded in the documented experiment; numerical scaling and combining the numerical, categorical and Boolean blocks remain planned. Scaling requirements depend on the estimator. PageValues is a numerical analytics measure, but its prediction-time availability is unresolved; potential leakage has not been established. Earlier descriptive exploration included the eventual test partition. No new experiment or classifier training was performed for this slide.

## Visible slide content

### Understanding the Input Features

Semantic types and preprocessing implications

![Ten numerical, six categorical and one Boolean input; separate Revenue target](../figures/slide_07_understanding_features.svg)

*Counts refer to original input columns, before encoding.*

## Speaker notes — delivery script

The seventeen input features can be divided into three groups according to their meaning.

Ten are numerical, including page counts, browsing durations and web analytics measures. Six are categorical, describing characteristics such as the visitor type, browser and traffic source. The remaining feature, Weekend, is a Boolean indicator.

This distinction matters because an integer can represent a category rather than a quantity. For example, browser code four does not mean twice browser code two.

The feature type therefore guides the choice of preprocessing. The purchase outcome, Revenue, remains separate from the inputs.

**Transition to Slide 08:** Having established the input structure, I then examined how frequently each purchase outcome occurs.

### Delivery cues (not spoken)

- Point to each of the three input groups in order.
- Emphasize that the browser codes are illustrative labels, not measured quantities.
- Point to the separate target band when mentioning Revenue.
- Avoid reading all 17 feature names aloud; retain them for questions.
- Estimated speaking time: 50–65 seconds, including pauses. Confirm through personal rehearsal.

### Possible professor questions (preparation only)

| Question | Answer |
|---|---|
| Why is Browser categorical despite integer storage? | The codes identify categories; their numerical distances and ratios have no established meaning. |
| Why is Month grouped as categorical? | The current experiment treats months as nominal labels; cyclic encoding could be a future alternative, not an evaluated result. |
| Why separate Weekend? | It is already binary and the planned representation uses one indicator rather than two one-hot columns. |
| Do all numerical features require scaling? | No. The need depends on the estimator and feature representation; scaling is planned, not yet executed. |
| Is PageValues safe to use? | Its prediction-time availability requires investigation; an observed association does not prove leakage. |
| Are there 17 features after encoding? | No. Seventeen is the original input count. The six nominal inputs produced 63 columns in the documented encoding experiment; the full combined representation remains pending. |

## Visual instructions

- Use the original SVG, matching the navy/slate/green palette of Slides 05–06.
- The three cards are semantic groups, not proportional areas; the numbers convey column counts.
- Keep the target separate and do not add performance claims or encoded dimensions to the visible slide.

## Source references

- [Lesson 3 — Loading and validation](../../../docs/02_dataset_exploration/01_loading_and_validation.md)
- [Lesson 4 — Understanding features](../../../docs/02_dataset_exploration/02_understanding_features.md)
- [Lesson 13 — Categorical encoding](../../../docs/02_dataset_exploration/11_categorical_encoding.md)
- [Data preparation implementation](../../../src/02_prepare_data.py)
- [Phase 02 narrative](../Phase_02_Dataset_Understanding_Narrative.md)
