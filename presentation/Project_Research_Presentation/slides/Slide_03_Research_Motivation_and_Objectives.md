# Slide 03 — Research Motivation and Objectives

**Phase:** 01 — Research Introduction  
**Status:** Editorially reviewed; ready for rehearsal  
**Presentation type:** Research progress report

## Full preparation notes (not displayed or read aloud)

**Primary objective:** Develop and evaluate a machine learning methodology for session-level purchase prediction, investigating whether feature selection can maintain or improve predictive performance or reduce input dimensionality.

The motivation extends beyond high accuracy. Three complementary objectives organize the study:

| Objective | Research question | Current status |
|---|---|---|
| Understand | What behavioral differences are observed between purchase and non-purchase sessions? | Descriptive exploratory analysis conducted |
| Investigate features | Which inputs are predictively useful, available at the intended prediction time, and worth retaining? | Preliminary feature and leakage investigation conducted; formal feature-selection experiments pending |
| Evaluate | How do classifiers and feature configurations compare under consistent evaluation conditions? | Planned; no trained classifier results yet |

### Scientific distinctions

- Descriptive associations do not establish causality or out-of-sample predictive utility.
- Feature selection retains a subset of existing features; feature engineering constructs or transforms representations. They are related but distinct.
- A strongly associated feature may still be inappropriate if it relies on information unavailable at prediction time. The PageValues investigation motivates a planned comparison with and without that feature, not a claim of proven leakage.
- Feature selection is an empirical question: fewer features do not guarantee higher accuracy, lower model complexity, or improved generalization.
- The complete dataset has an imbalanced outcome distribution. The calculated majority-class accuracy is approximately 84.5%; this is not a measured trained-model score. The later evaluation-metrics slide will explain why minority-class detection matters.
- Compare candidate models and feature sets with preprocessing and selection fitted inside training folds. Reserve held-out evaluation for the chosen protocol; earlier full-dataset exploration limits claims of a pristine independent test set. Include PR-AUC where appropriate and specify metric definitions.
- Do not claim a real-time prediction capability, achieved performance improvement, completed feature selection, or independent reproduction of published results.

## Visible slide content

### Beyond Predictive Accuracy

Research motivation and objectives

![Three research objectives: Understand behavioral patterns; Investigate features for relevance, availability and leakage; Evaluate classifiers with attention to imbalance and generalization.](../figures/slide_03_research_objectives.svg)

*Conceptual framework of research objectives.*

## Speaker notes — delivery script

My research is organized around three objectives.

First, I want to understand the data. I have examined how visitor characteristics and browsing behavior differ between purchasing and non-purchasing sessions.

Second, I want to investigate the features themselves. Feature selection means retaining a subset of the available inputs. I want to test whether fewer features can preserve or improve predictive performance. I also need to check whether those features would genuinely be available when a prediction is made.

Third, I want to evaluate the classifiers under consistent conditions. A useful model must generalize beyond its training data and identify purchasing sessions, not simply achieve high overall accuracy.

**Transition to Slide 04:** These objectives are informed by the machine learning literature.

### Delivery cues (not spoken)

- Emphasize the three headings in order: Understand, Investigate features, Evaluate.
- Pause briefly after the opening sentence. Explain each objective in your own words while pointing to its corresponding panel.
- Say “plan to compare” rather than implying classifiers have already been trained.
- Estimated delivery: 55–75 seconds including pauses and transition; confirm in personal rehearsal.

### Possible professor questions (preparation only)

| Question | Answer |
|---|---|
| Why is high accuracy insufficient? | The majority class accounts for about 84.5% of the full dataset; a predictor that always predicts no purchase would miss every purchase. |
| Does exploratory correlation prove feature importance? | No. It measures association in the observed sample; predictive contribution must be evaluated under an appropriate validation protocol. |
| Why perform feature selection? | To test whether a subset preserves or improves performance or reduces input dimensionality. Improvements are not guaranteed. |
| Have you identified the best feature subset? | Not yet. Initial investigations are documented, but formal selection and model comparisons remain pending. |
| How will you handle PageValues? | Investigate feature availability and compare configurations with and without PageValues under identical training-fold validation conditions. |
| Is the test set completely independent of prior exploration? | Earlier descriptive analyses included all rows. This limits a claim of pristine holdout independence; further tuning must remain within training data. |
| Why use metrics other than accuracy? | Precision and recall describe purchase detection from complementary perspectives; F1 combines them. PR-AUC summarizes precision-recall performance across thresholds. |

## Visual instructions

- Keep the heading and subtitle above one dominant widescreen SVG.
- Use three equal panels with short labels rather than full research questions or paragraphs.
- The panels represent complementary objectives, not a strict sequence of completed experiments.
- Use the same navy and muted slate palette as Slides 01 and 02.
- The graphic is original, conceptual and contains no numerical research outcomes.
- No additional charts are required here. Dataset imbalance and observed findings have dedicated slides later.

### Final deep speech review (Slides 03–07)

- Separated completed descriptive investigation from planned feature selection and model evaluation; defined selection as retaining inputs rather than transforming them. Avoided promising that a smaller subset improves performance. Left metric details to Slides 08–09.
- Checked the speech against the documented project sources and original SVG labels, and reviewed its transition to adjacent slides. No research data, implementation or figure assets changed. Personal rehearsal and projection remain pending.

## Source references

- [Phase 01 master speech](../Phase_01_Introduction_Speech.md)
- [Lesson 1 — Classification and imbalance](../../../docs/01_foundations/01_classification_and_imbalance.md)
- [Lesson 2 — Precision, recall and F1](../../../docs/01_foundations/02_precision_recall_f1.md)
- [Lesson 5 — Analytical thinking](../../../docs/02_dataset_exploration/03_purchase_rates_and_analytical_thinking.md)
- [Lesson 11 — Train/test split](../../../docs/02_dataset_exploration/09_train_test_split.md)
- [Lesson 12 — PageValues and potential leakage](../../../docs/02_dataset_exploration/10_pagevalues_and_leakage.md)
- [Research and literature review](../../../research/README.md)
