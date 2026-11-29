# Phase 02 — Understanding the Dataset: Master Speech

**Status:** Consolidated reviewed scripts, ready for personal rehearsal.
**Estimated length:** 432 words; approximately 3.5–4.5 minutes including pauses. Total presentation duration remains unspecified.

## Slide 06 — Dataset Overview

For this project, I selected the Online Shoppers Purchasing Intention Dataset from the UCI Machine Learning Repository.

I loaded the dataset in Python and checked its structure and missing values.

As the figure shows, the dataset contains 12,330 shopping sessions and 18 columns. Seventeen columns are input features, and the remaining column, Revenue, is the target that records whether a purchase occurred.

My initial validation found no missing values in any column. However, this does not establish that all features are reliable or available at prediction time.

The next step was to understand what these features represent and how they should be prepared for machine learning.

## Slide 07 — Understanding Features

The seventeen input features fall into three groups in my preprocessing approach.

Ten are numerical, including page counts, browsing durations and web analytics measures. Six are categorical, describing characteristics such as visitor type, browser and traffic source. Weekend is a binary indicator.

The important distinction is between a feature's meaning and its storage type. For example, browser code four does not represent twice the quantity of browser code two.

These differences guide preprocessing: categorical labels need an appropriate representation, while numerical scaling depends on the model. Revenue remains separate as the purchase outcome.

Now that we understand the inputs, let us examine the distribution of the target.

## Slide 08 — Class Imbalance

The target distribution reveals an important challenge for this research: class imbalance.

Of the 12,330 sessions, 10,422 ended without a purchase, while only 1,908 resulted in a purchase. This corresponds to approximately 84.5 percent and 15.5 percent, respectively.

Consider a rule that always predicts no purchase. On the complete dataset, its calculated accuracy would be 84.5 percent, while missing every purchasing session. Its purchase recall would be zero.

These figures are calculated from the observed class counts, not from a trained model. It demonstrates why accuracy alone cannot establish effective purchase detection.

To evaluate that ability, we need metrics that explicitly account for the positive class.

## Slide 09 — Evaluation Metrics

To assess purchase detection, I will use precision, recall and F1 alongside accuracy.

Precision asks: among sessions predicted to result in a purchase, what proportion actually purchased? Recall asks: among all actual purchasing sessions, what proportion did we identify?

Consider a fictional example with fifteen correctly identified purchases, ten false alarms and five missed purchases. Precision is sixty percent, recall is seventy-five percent, and their harmonic mean, F1, is approximately sixty-seven percent.

These are teaching values, not measured project performance. F1 summarizes the balance between precision and recall, but does not capture every aspect of model quality.

With these evaluation concepts established, let me turn to the observed browsing patterns in the dataset.

## Review and preparation notes

The narrative progresses from dataset structure to feature semantics, observed imbalance and planned evaluation. The majority-class reference uses full-dataset counts; Slide 09 is a fictional example, not measured performance. Earlier exploration included the eventual test partition; PageValues leakage remains unproven. No classifier has been trained in the inspected implementation. Personal rehearsal and projected visual checks remain pending.

- [Slide 06 — Dataset Overview](slides/Slide_06_Dataset_Overview.md)
- [Slide 07 — Understanding Features](slides/Slide_07_Understanding_Features.md)
- [Slide 08 — Class Imbalance](slides/Slide_08_Class_Imbalance.md)
- [Slide 09 — Evaluation Metrics](slides/Slide_09_Evaluation_Metrics.md)
