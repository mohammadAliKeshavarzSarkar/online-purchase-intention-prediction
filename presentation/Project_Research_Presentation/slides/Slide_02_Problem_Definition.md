# Slide 02 — Problem Definition

**Phase:** 01 — Research Introduction  
**Status:** Prepared for review  
**Presentation type:** Research progress report

## Full preparation notes (not displayed or read aloud)

The project investigates whether behavioral and session-level features can distinguish sessions that result in purchases from those that do not. Each observation represents a shopping session rather than necessarily a unique customer. The observed target is `Revenue`: True means a purchase occurred, False means no purchase occurred. Purchase intention is operationalized as the recorded purchase outcome, not a direct measure of psychological intent.

This is supervised binary classification because the examples have known target labels and there are two possible classes. The proposed classifier maps session features X to a predicted label ŷ = f(X), where ŷ is 1 for purchase and 0 for no purchase. The observed label y and the prediction ŷ are distinct. The target must not be included among input features. The model diagram describes the planned task; no classifier has yet been trained. Session aggregates also do not establish that all inputs are available early in a visit. Feature availability and potential leakage are discussed later.

## Visible slide content

# Can shopping behavior predict a purchase?

Supervised binary classification

![Shopping session features enter a proposed classifier that predicts purchase or no purchase; the observed target is Revenue](../figures/slide_02_binary_classification.svg)

Target variable: **Revenue — True / False**

*Conceptual prediction task; proposed model.*

## Speaker notes — delivery script

When someone visits an online store, their interactions generate information, such as the number of pages they visit, the time they spend browsing, and their visitor characteristics.

However, not every shopping session results in a purchase.

The question is whether we can use these features to predict the outcome of a session.

As the diagram shows, the input is a set of features, and the proposed model predicts one of two classes: purchase or no purchase.

In our dataset, the actual outcome is recorded in a variable called Revenue. True indicates a purchase, and False indicates no purchase.

Because we have labeled examples and two possible outcomes, this is a supervised binary classification problem.

**Transition to Slide 03:** But predicting the correct class is only one part of my research objective.

### Delivery cues (not spoken)

- Point to the shopping-session box when introducing the inputs.
- Follow the arrows toward the two predicted outcomes. Distinguish predictions from the actual Revenue label.
- Emphasize "supervised binary classification"; no algorithm or detailed formula explanation is needed here.
- Estimated speaking time: 55–70 seconds, depending on pace and pauses. Confirm by rehearsal.
- If asked about intention, explain that Revenue records an actual outcome rather than psychological intent. Do not claim early-session prediction.

## Visual instructions

- Use the question as the slide title, with the technical term as a subtitle.
- Place the [original SVG diagram](../figures/slide_02_binary_classification.svg) centrally, with no competing charts.
- Use consistent navy, slate-blue and muted green colors, matching Slide 01.
- The diagram contains the target label; do not repeat it as a separate line if the final layout becomes crowded.
- Preserve the distinction between observed y and predicted ŷ.
- This is a project-authored conceptual diagram, not a trained model or experimental result.

## Source references

- [Lesson 1 — Classification, imbalance and baselines](../../../docs/01_foundations/01_classification_and_imbalance.md)
- [Lesson 4 — Understanding features and data types](../../../docs/02_dataset_exploration/02_understanding_features.md)
- [Lesson 12 — PageValues and potential data leakage](../../../docs/02_dataset_exploration/10_pagevalues_and_leakage.md)
- [Phase 01 master speech](../Phase_01_Introduction_Speech.md)

The formal notation and diagram are presentation-level teaching syntheses of the documented classification task.
