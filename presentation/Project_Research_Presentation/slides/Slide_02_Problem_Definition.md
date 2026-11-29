# Slide 02 — Problem Definition

**Phase:** 01 — Research Introduction  
**Status:** Reviewed and ready for rehearsal  
**Presentation type:** Research progress report

## Full preparation notes (not displayed or read aloud)

**Research problem:** Can behavioral and session-level features distinguish online shopping sessions that result in a purchase from those that do not?

Each observation represents one shopping session, not necessarily a unique customer. The dataset provides 17 input features and one observed Boolean target, `Revenue`. True indicates a purchase; False indicates no purchase. The title uses the dataset's purchase-intention terminology, but the measured outcome is whether a purchase occurred, not a direct measure of psychological intent or a monetary revenue amount.

This is supervised binary classification: labeled examples provide the training signal, and the prediction belongs to one of two classes. In the proposed formulation, X denotes the input feature vector for a session, y denotes its observed label (encoded as 0 or 1), and ŷ = f(X) denotes its predicted label. The classifier f is to be learned from training examples. Revenue is not an input feature. Its observed values supply training labels and the reference outcomes used to evaluate predictions on held-out examples.

The proposed model is not yet implemented. The dataset contains session aggregates, so availability at an early prediction time cannot be assumed. The potential leakage and timing questions will be discussed in the later PageValues investigation.

## Visible slide content

# Can shopping behavior predict a purchase?

**Supervised binary classification**

![Session features enter a proposed classifier, which predicts one class. The observed Revenue target is shown separately as the training and evaluation reference.](../figures/slide_02_binary_classification.svg)

*Conceptual prediction task; no trained model results.*

## Speaker notes — delivery script

An online shopping session generates information about a visitor's behavior, such as the number of product pages visited and the time spent browsing.

The question is whether these features can help predict whether the session will result in a purchase.

In this diagram, the session features are the inputs to a proposed classification model, and the output is one of two possible classes: purchase or no purchase.

The actual outcome is recorded separately in a variable called Revenue. True means a purchase occurred, and False means it did not. Although the project uses the term purchase intention, what the dataset actually records is the purchase outcome.

Since the examples have known labels and there are two possible classes, this is a supervised binary classification problem.

**Transition to Slide 03:** Predicting the outcome is the starting point. My broader objective is to investigate which features are useful and how reliably we can evaluate the predictions.

### Delivery cues (not spoken)

- Start by referring to the examples in the left-hand input panel.
- Follow the diagram from input to classifier to the two alternative output classes.
- Point to the separate Revenue strip when discussing actual labels. Make clear that Revenue is not supplied to the model as an input feature.
- Pause briefly after "purchase outcome" and emphasize "supervised binary classification."
- Keep the explanation focused on the task definition; leave the data distribution, evaluation metrics and feature-leakage experiments for their dedicated slides.
- Estimated delivery time: 60–75 seconds including the transition; verify through rehearsal.

### Possible professor questions (preparation only)

| Question | Answer |
|---|---|
| Why supervised learning? | The training examples have known purchase labels. |
| Why classification rather than regression? | The target is Boolean and represents two discrete classes, not a monetary amount or continuous quantity. |
| What is the difference between y and ŷ? | y is the observed outcome, while ŷ is the class predicted by the proposed model. |
| Is Revenue an input feature? | No. It is the target used for training supervision and evaluation. |
| Does this predict a customer's psychological intention? | Not directly. Purchase outcome is the operational definition in this dataset. |
| Can the system predict purchases early in a visit? | Not established. Feature availability at prediction time must be investigated before making that claim. |

## Visual instructions

- Use the research question as the main heading and the technical term as a short subtitle.
- Use the [widescreen SVG diagram](../figures/slide_02_binary_classification.svg) as the dominant visual. The left-to-right flow suits a 16:9 slide.
- Keep the actual Revenue target visually separate from the model's input and predicted classes. Do not add another arrow suggesting that Revenue is an input.
- Use consistent navy, slate-blue and muted green colors, matching Slide 01. Use readable labels and a single conceptual diagram rather than additional charts.
- No separate duplicate target caption is necessary: the diagram already contains the label and its meaning.
- This is a project-authored conceptual diagram, not an implemented classifier or an experimental result.

## Source references

- [Lesson 1 — Classification, imbalance and baselines](../../../docs/01_foundations/01_classification_and_imbalance.md)
- [Lesson 4 — Understanding features and data types](../../../docs/02_dataset_exploration/02_understanding_features.md)
- [Lesson 12 — PageValues and potential data leakage](../../../docs/02_dataset_exploration/10_pagevalues_and_leakage.md)
- [Phase 01 master speech](../Phase_01_Introduction_Speech.md)

The formal notation and diagram are presentation-level teaching syntheses of the documented classification task.
