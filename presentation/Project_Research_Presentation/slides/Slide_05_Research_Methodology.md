# Slide 05 — Research Methodology

**Phase:** 01 — Research Introduction  
**Status:** Reviewed against current project documentation; ready for rehearsal  
**Presentation type:** Research progress report

## Full preparation notes (not displayed or read aloud)

The project follows a progressive research approach informed by machine learning foundations and selected literature. The roadmap summarizes the order of documented activities and proposed experiments; it is not a fully implemented or fitted machine learning pipeline. Research decisions are iterative.

| Stage | Activity | Evidence / status |
|---|---|---|
| Foundation | Classification, imbalance, evaluation metrics and literature | Lessons 1–2 studied; foundational ML-001 reading completed; two recent articles selected, detailed review pending |
| 01 | Dataset validation and feature understanding | Lessons 3–4; loading, structure, feature types, target distribution and missing-value checks |
| 02 | Exploratory analysis | Lessons 5–10; visitor-type and monthly purchase rates, descriptive statistics, percentiles and histograms |
| 03 | Stratified train/test split | Lesson 11; 80/20, random_state=42, stratify=y |
| 04 | Preliminary leakage-risk investigation | Lesson 12; PageValues association investigated on all rows; availability and actual leakage remain unresolved |
| 05 | Categorical encoding | Lesson 13; six nominal inputs transformed into 63 columns; fit on training data and transform the test data |
| 06 | Numerical scaling and unified preprocessing | Planned; Lesson 14 is next; complete 74-column representation remains an expectation for the current full-feature configuration |
| 07 | Baseline model development | Planned; compare against a majority-class baseline and establish initial classifiers |
| 08 | Feature-selection experiments | Planned; evaluate subsets and compare configurations with and without PageValues |
| 09 | Comparative evaluation and research discussion | Planned; consistent training-fold validation, final held-out evaluation and qualified literature comparison |

### Methodological guardrails

- Distinguish observed associations from causal or predictive conclusions.
- The stratified split and categorical transformation have been executed, but the unified preprocessing pipeline has not been assembled.
- PageValues was investigated after the split using the complete dataset. Earlier descriptive exploration also used all rows, including the eventual test partition. Do not claim a pristine independent holdout or that leakage has been proven.
- Fit encoders, scalers, feature selectors and any resampling steps within training folds where applicable. Use training-only validation for model selection and tuning; do not choose configurations based on final test performance.
- Compare full and reduced feature configurations under consistent protocols. The exact models, feature-selection methods and evaluation settings remain to be finalized.
- No predictive performance or real-time capability has yet been demonstrated.

## Visible slide content

### From Data to Reliable Predictions

Research methodology and current progress

![Progress roadmap showing completed dataset validation, exploratory analysis, stratified split, preliminary leakage-risk investigation and categorical encoding, followed by planned scaling, baseline models, feature selection and comparative evaluation](../figures/slide_05_research_methodology.svg)

*Current project position: Lesson 13 completed; numerical scaling is next.*

## Speaker notes — delivery script

My methodology begins with understanding the data rather than immediately training a model.

I first validated the dataset, examined its features and investigated the distribution of the purchase outcome. I then conducted exploratory analysis to identify behavioral patterns and understand how purchasing and non-purchasing sessions differ.

After that, I created a stratified training and testing split, investigated the potential leakage risk associated with PageValues, and completed one-hot encoding of the categorical features.

This is where the project currently stands.

The next steps are numerical feature scaling and a unified preprocessing pipeline, followed by baseline classification, feature-selection experiments and comparative evaluation.

Throughout these stages, the goal is to make the experimental decisions reproducible and avoid using test data to tune the models. Earlier exploration included the full dataset, which I will acknowledge as a limitation.

**Transition to Phase 02:** Let me now introduce the dataset and explain what the initial investigations revealed.

### Delivery cues (not spoken)

- Follow the completed stages from left to right, then pause at the current-position divider.
- Emphasize that the leakage investigation is preliminary and does not prove leakage.
- Use future tense for numerical scaling, model development, formal feature selection and evaluation.
- Point to the lower row only when explaining planned experiments.
- Acknowledge the full-dataset exploration limitation without suggesting that the train-only encoder itself used test data.
- Estimated delivery: 65–85 seconds, including transition and pauses. Confirm by rehearsal.

### Possible professor questions (preparation only)

| Question | Answer |
|---|---|
| Why explore the dataset before training? | To understand feature meanings, data quality, imbalance and observed patterns; these insights inform methodological decisions. |
| Where exactly did you stop? | Six nominal features have been one-hot encoded into 63 columns. Numerical scaling and the unified preprocessing pipeline are next. |
| Is data preparation complete? | No. The numerical and Boolean feature blocks have not yet been combined with the categorical block. |
| Did you prove PageValues is leakage? | No. The analysis established an association and raised an availability question; a controlled comparison is planned. |
| Why use a baseline before feature selection? | It provides a reference for evaluating whether a reduced feature set maintains or improves performance. |
| How will you avoid test-driven model selection? | Fit preprocessing and selection inside training folds and use training-only validation for tuning. Acknowledge earlier full-dataset exploration as a limitation. |
| Have you measured classification performance? | No. No classifier has been trained. |

## Visual instructions

- Use the [original SVG roadmap](../figures/slide_05_research_methodology.svg) as the primary visual.
- Use two clearly labeled bands: completed experiments and planned experiments. The dividing line identifies the current position, not a numerical completion percentage.
- Completed steps are muted green; planned steps are slate with dashed outlines. Text labels communicate status independently of color.
- The scientific foundations band is cross-cutting, not a claim that the entire literature review is finished.
- Preserve the documented chronology: stratified split, preliminary PageValues investigation, then categorical encoding.
- Do not add a model-performance chart or suggest that this roadmap is a trained pipeline.

## Source references

- [Living study guide](../../../docs/README.md)
- [Exploratory analysis implementation](../../../src/01_explore_dataset.py)
- [Data preparation implementation](../../../src/02_prepare_data.py)
- [Lesson 11 — Train/test split](../../../docs/02_dataset_exploration/09_train_test_split.md)
- [Lesson 12 — PageValues and potential leakage](../../../docs/02_dataset_exploration/10_pagevalues_and_leakage.md)
- [Lesson 13 — Categorical encoding](../../../docs/02_dataset_exploration/11_categorical_encoding.md)
- [Research literature](../../../research/README.md)
- [Phase 01 master speech](../Phase_01_Introduction_Speech.md)
