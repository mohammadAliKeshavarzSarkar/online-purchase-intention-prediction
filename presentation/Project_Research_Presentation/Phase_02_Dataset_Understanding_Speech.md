# Phase 02 — Understanding the Dataset: Master Speech

**Status:** Consolidated reviewed scripts, ready for personal rehearsal.
**Estimated length:** 445 words; approximately 4–5 minutes including pauses.5–4.5 minutes including pauses. Total presentation duration remains unspecified.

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

One of the first challenges I identified was the imbalance in the target variable.

As the chart shows, about 84.5 percent of sessions ended without a purchase, while only 15.5 percent ended with one.

Imagine predicting no purchase for every session. We would be correct in 10,422 out of 12,330 cases, giving us 84.5 percent accuracy. Yet we would miss all 1,908 purchasing sessions, so recall for the purchase class would be zero.

This is a calculated reference from the class distribution, not a result from a trained classifier.

A high accuracy alone is therefore not enough. We also need to measure how well a model identifies purchasing sessions.

## Slide 09 — Evaluation Metrics

For that purpose, I will evaluate precision, recall and F1 alongside accuracy, treating purchase as the positive class.

Consider the hypothetical example on this slide. A classifier correctly identifies fifteen purchases, predicts ten additional purchases that do not occur, and misses five actual purchases.

Of the twenty-five sessions predicted to end in a purchase, fifteen actually purchased. That gives us sixty percent precision.

Of the twenty actual purchasing sessions, fifteen were identified. That gives us seventy-five percent recall.

F1 combines these two measures using their harmonic mean, giving approximately sixty-seven percent. It penalizes a low value of either measure.

These numbers are illustrative, not results from my project.

With the evaluation criteria established, I began exploring the actual behavior recorded in the dataset.

## Review and preparation notes

Deep speech review of Slides 08–09 completed; clarified the majority-class reference, the hypothetical confusion counts and metric denominators. Scripts synchronized with the individual slides.

The narrative progresses from dataset structure to feature semantics, observed imbalance and planned evaluation. The majority-class reference uses full-dataset counts; Slide 09 is a fictional example, not measured performance. Earlier exploration included the eventual test partition; PageValues leakage remains unproven. No classifier has been trained in the inspected implementation. Personal rehearsal and projected visual checks remain pending.

- [Slide 06 — Dataset Overview](slides/Slide_06_Dataset_Overview.md)
- [Slide 07 — Understanding Features](slides/Slide_07_Understanding_Features.md)
- [Slide 08 — Class Imbalance](slides/Slide_08_Class_Imbalance.md)
- [Slide 09 — Evaluation Metrics](slides/Slide_09_Evaluation_Metrics.md)
