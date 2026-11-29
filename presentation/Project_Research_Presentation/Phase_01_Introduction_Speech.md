# Phase 01 — Research Introduction: Master Speech

**Status:** Consolidated rehearsal draft from Slides 01–05.  
**Scope:** Introduction only; the remaining project presentation will follow in subsequent phases.  
**Estimated length:** 664 spoken words, approximately 5–6 minutes at 120–140 words per minute, before extended pauses or questions. Confirm by rehearsal; the final presentation duration has not been specified.

This document consolidates the individual slide scripts in delivery order. Headings are slide cues, not spoken text. The preceding master narrative remains available in Git history.

## Slide 01 — Research Title

Good morning, everyone.

Today, I would like to present the progress of my Data Mining research project, titled *Predicting Online Shopping Purchase Intention Using Machine Learning and Feature Selection*.

My research focuses on understanding online shopping behavior and investigating which features may help us predict whether a shopping session will result in a purchase.

I will walk you through my dataset exploration, the patterns I discovered, and the decisions I made while preparing the data for machine learning.

First, let me explain the problem behind this research.

## Slide 02 — Problem Definition

Each row in our dataset represents an online shopping session. It records information such as product-page visits, browsing duration and visitor type.

My research question is whether these features can help distinguish sessions that end in a purchase from those that do not.

As the diagram shows, the planned classifier takes session features as input and predicts one of two classes: purchase or no purchase.

The actual outcome is stored separately in the target variable, Revenue. It records whether a purchase occurred, not how much money was spent or the visitor's psychological intention.

Because the training examples have known labels and there are two possible classes, this is supervised binary classification.

Beyond prediction, I want to investigate which features are useful and how reliably we can evaluate the model.

## Slide 03 — Research Motivation and Objectives

A high accuracy score does not necessarily mean that a model is useful. That is why I organized my research around three objectives.

First, I want to understand the data by examining how browsing behavior and visitor characteristics are associated with purchase outcomes.

Second, I want to investigate feature relevance. My goal is to determine whether a smaller feature set can maintain or improve predictive performance, while checking whether any features contain information that would not be available at prediction time.

Third, I want to evaluate the models reliably. Because purchases are the minority class, I plan to compare classifiers using consistent validation conditions and metrics such as precision, recall and F1-score, alongside accuracy.

These objectives guide both the analysis I have completed and the experiments I plan to conduct.

To establish a scientific foundation for these decisions, I selected three academic articles.

## Slide 04 — Scientific Literature

I selected three publications to guide different aspects of my research.

The first is Pedro Domingos's 2012 article, which I have already studied. Its discussion of generalization, feature engineering and overfitting helps me understand why a reliable methodology matters more than simply choosing a powerful algorithm.

The second is a 2026 study by Zhen and colleagues. They investigate feature selection and compare several classifiers, proposing an ensemble that combines TabNet with K-nearest neighbors. This is particularly relevant to my planned feature-selection experiments.

The third, by Wang and colleagues, explores how advanced feature representations can improve classification on imbalanced data. Its evaluation provides useful reference points for assessing minority-class prediction.

Both recent studies use the same UCI Online Shoppers dataset and appear in journals ranked Q1 by SCImago for 2025. I have selected them for detailed review, not yet reproduced their results.

These publications help guide my experimental design. Let me now explain how I have structured the research.

## Slide 05 — Research Methodology

My methodology begins with understanding the data rather than immediately training a model.

I first validated the dataset, examined its features and investigated the distribution of the purchase outcome. I then conducted exploratory analysis to identify behavioral patterns and understand how purchasing and non-purchasing sessions differ.

After that, I created a stratified training and testing split, investigated the potential leakage risk associated with PageValues, and completed one-hot encoding of the categorical features.

This is where the project currently stands.

The next steps are numerical feature scaling and a unified preprocessing pipeline, followed by baseline classification, feature-selection experiments and comparative evaluation.

Throughout these stages, the goal is to make the experimental decisions reproducible and avoid using test data to tune the models. Earlier exploration included the full dataset, which I will acknowledge as a limitation.

Let me now introduce the dataset and explain what the initial investigations revealed.

## Preparation notes

- Purchase intention is operationalized as the recorded purchase outcome, not psychological intent or a monetary amount.
- The literature claims in Slide 04 are carried over from its existing reviewed script; this consolidation does not constitute an additional external source review. Detailed methodological review and reproduction of the two recent papers remain pending. Q1 refers to the documented SCImago 2025 journal ranking, not JCR.
- The project has completed the categorical encoding experiment; numerical scaling and the unified pipeline are next. No classifier has been trained.
- The initial exploration used all rows, including the eventual test partition. Further selection and tuning should remain within the training data.
- If a shorter total presentation is required, condense this phase after all phases have been drafted.

## Individual slide files

- [Slide 01 — Research Title](slides/Slide_01_Title.md)
- [Slide 02 — Problem Definition](slides/Slide_02_Problem_Definition.md)
- [Slide 03 — Research Motivation and Objectives](slides/Slide_03_Research_Motivation_and_Objectives.md)
- [Slide 04 — Scientific Literature](slides/Slide_04_Scientific_Literature.md)
- [Slide 05 — Research Methodology](slides/Slide_05_Research_Methodology.md)

Sources: [Project study guide](../../docs/README.md) · [Research documentation](../../research/README.md).
