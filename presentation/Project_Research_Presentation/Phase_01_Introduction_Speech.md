# Phase 01 — Research Introduction: Master Speech

**Status:** Consolidated rehearsal draft from Slides 01–05.  
**Scope:** Introduction only; the remaining project presentation will follow in subsequent phases.  
**Estimated length:** 625 spoken words, approximately 5–6 minutes at 120–140 words per minute before extended pauses; confirm by rehearsal.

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

My research is organized around three objectives.

First, I want to understand the data. I have examined how visitor characteristics and browsing behavior differ between purchasing and non-purchasing sessions.

Second, I want to investigate the features themselves. Feature selection means retaining a subset of the available inputs. I want to test whether fewer features can preserve or improve predictive performance. I also need to check whether those features would genuinely be available when a prediction is made.

Third, I want to evaluate the classifiers under consistent conditions. A useful model must generalize beyond its training data and identify purchasing sessions, not simply achieve high overall accuracy.

These objectives are informed by the machine learning literature.

## Slide 04 — Scientific Literature

I have selected three publications, each serving a different purpose in this research.

The first is Pedro Domingos's 2012 article, which I have already studied. One of its central lessons is that learning a model is not enough: we must evaluate whether it generalizes to new data. That principle also guides my approach to features and overfitting.

The second is a 2026 study by Zhen and colleagues. They examine feature selection and classifier performance, and propose an ensemble combining TabNet with K-nearest neighbors. I selected it because of its relevance to my planned model comparisons.

The third, by Wang and colleagues, studies learned feature representations for imbalanced purchase prediction. It provides a different perspective on representation and evaluation.

Both recent studies use the same UCI dataset as my project. Their detailed methods still need to be reviewed before I can make meaningful comparisons with my own future results.

With this foundation, let me show how I have organized the research.

## Slide 05 — Research Methodology

This roadmap separates the work I have completed from the experiments that are still planned.

I started by validating the dataset and understanding its features. I then explored shopping behavior, looking for patterns and questioning the limitations of my initial findings.

Next, I created a stratified training and testing split, investigated PageValues as a possible source of leakage, and completed one-hot encoding of six categorical features.

That is my current position. The categorical transformation is complete, but the full preprocessing pipeline and classifier training are not.

The planned stages are numerical scaling where appropriate, baseline model development, feature selection and comparative evaluation.

Earlier exploration involved the full dataset, so the later evaluation has a limitation that I will explain in more detail.

To understand these decisions, we need to start with the dataset itself.

## Preparation notes

- Purchase intention is operationalized as the recorded purchase outcome, not psychological intent or a monetary amount.
- Deep speech review of Slides 03–05 completed. The publication records, Springer abstract and dataset declaration, and Wang accessible article text were checked on 2026-11-30. Detailed methodological review and reproduction of the two recent papers remain pending; ranking and benchmark figures were not newly audited. The spoken script emphasizes methodological relevance rather than journal quartile or scores.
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
