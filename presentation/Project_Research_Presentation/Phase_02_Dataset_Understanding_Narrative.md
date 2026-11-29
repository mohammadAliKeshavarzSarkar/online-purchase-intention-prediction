# Phase 02 — Understanding the Dataset: Preparation Narrative

**Status:** Narrative prepared; individual slides will be reviewed and consolidated into the phase master speech.
**Scope:** Slides 06–09.

Following the research roadmap, introduce the UCI Online Shoppers Purchasing Intention Dataset (ID 468). Our documented loading experiment reported 12,330 sessions, 17 inputs and one Boolean target, Revenue, with zero missing values. Explain the distinction between a row, an input feature and the target; validation of structure is not proof of data quality or absence of leakage.

Next, explain the semantic feature groups: numerical quantities, nominal categories (including integer-coded categories) and the Boolean Weekend input. Distinguish Revenue from the input matrix. Feature meaning determines preprocessing; no claim that the complete model-ready pipeline has been implemented.

Then present the observed class distribution: 10,422 non-purchase and 1,908 purchase sessions. The approximately 84.5% majority-class accuracy is a calculated full-dataset reference, not an evaluated classifier. Explain why predicting no purchase for every session fails to detect purchases.

Finally, establish precision, recall and F1 for purchase as the positive class, using clearly labeled hypothetical examples if needed. These are evaluation concepts, not project model results. Introduce the next phase by explaining that exploratory analysis investigates observed behavior before predictive experiments.

## Slide allocation

| Slide | Topic |
|---|---|
| 06 | Dataset overview |
| 07 | Understanding features |
| 08 | Class imbalance |
| 09 | Evaluation metrics |

## Guardrails

- No new experiments are executed for presentation preparation.
- Earlier descriptive analysis used all observations, including the later test partition. Feature availability at prediction time is unresolved, particularly PageValues; do not claim proven leakage.
- The project has not trained a classifier as documented at the end of Phase 01. Keep actual observed data separate from illustrations and future experiments.
- Condense the four reviewed delivery scripts into Phase_02_Dataset_Understanding_Speech.md after Slide 09.

Sources: [Lesson 3](../../docs/02_dataset_exploration/01_loading_and_validation.md), [Lesson 4](../../docs/02_dataset_exploration/02_understanding_features.md), [Lesson 1](../../docs/01_foundations/01_classification_and_imbalance.md), [Lesson 2](../../docs/01_foundations/02_precision_recall_f1.md), [exploration implementation](../../src/01_explore_dataset.py).
