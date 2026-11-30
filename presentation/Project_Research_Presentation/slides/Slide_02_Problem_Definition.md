# Slide 02 — Problem Definition

**Phase:** 01 — Research Introduction  
**Status:** Deep scientific and editorial speech review completed; ready for personal rehearsal
**Presentation type:** Research progress report

## Full preparation notes (not displayed or read aloud)

**Research problem:** Can behavioral and session-level features distinguish online shopping sessions that result in a purchase from those that do not?

Each observation represents one shopping session, not necessarily a unique customer. The dataset provides 17 input features and one observed Boolean target, `Revenue`. True indicates a purchase; False indicates no purchase. The title uses the dataset's purchase-intention terminology, but the measured outcome is whether a purchase occurred, not a direct measure of psychological intent or a monetary revenue amount.

This is supervised binary classification: labeled examples provide the training signal, and the prediction belongs to one of two classes. In the proposed formulation, x denotes the input feature vector for one session (X denotes the full feature matrix), y denotes its observed label (encoded as 0 or 1), and ŷ = f(x) ∈ {0, 1} denotes its predicted label. The classifier f is to be learned from training examples. Revenue is not an input feature. Its observed values supply training labels and the reference outcomes used to evaluate predictions on held-out examples.

The proposed model is not yet implemented. The dataset contains session aggregates, so availability at an early prediction time cannot be assumed. The potential leakage and timing questions will be discussed in the later PageValues investigation.

## Visible slide content

### Can shopping behavior predict a purchase?

**Supervised binary classification**

![Session features enter a proposed classifier, which predicts one class. The observed Revenue target is shown separately as the training and evaluation reference.](../figures/slide_02_binary_classification.svg)

*Project-authored conceptual diagram; not experimental results.*

## Speaker notes — delivery script

In this study, each observation represents one online shopping session, rather than necessarily a unique customer.

As the diagram shows, the proposed classifier receives session features such as product-page visits, browsing duration and visitor type. It predicts one of two outcomes: purchase or no purchase.

The recorded outcome is called Revenue. Despite its name, this variable indicates whether a purchase occurred, not how much money was spent. It is our target, not an input feature.

The known outcomes provide the labels for supervised learning. With two possible classes, this is a binary classification problem.

The term purchase intention in the title refers to this recorded outcome. Predicting a purchase before it occurs would require checking which features are available at that time.

**Transition to Slide 03:** This distinction helps define the objectives of my research.

### Delivery cues (not spoken)

- Start by referring to the examples in the left-hand input panel.
- Follow the diagram from input to classifier to the two alternative output classes.
- Point to the separate Revenue strip when discussing actual labels. Make clear that Revenue is not supplied to the model as an input feature.
- Pause briefly after explaining Revenue and emphasize "supervised binary classification."
- Keep the explanation focused on the task definition; leave the data distribution, evaluation metrics and feature-leakage experiments for their dedicated slides.
- Estimated delivery: 65–85 seconds including the transition and pauses; verify through personal rehearsal.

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
- Use lowercase x for one session and uppercase X for the feature matrix in later slides.
- Keep the actual Revenue target visually separate from the model's input and predicted classes. Do not add another arrow suggesting that Revenue is an input.
- Use consistent navy, slate-blue and muted green colors, matching Slide 01. Use readable labels and a single conceptual diagram rather than additional charts.
- No separate duplicate target caption is necessary: the diagram already contains the label and its meaning.
- This is a project-authored conceptual diagram, not an implemented classifier or an experimental result.

## Final deep speech review

- Aligned the description with the conceptual input/model/output diagram; distinguished the observed target from the predicted class, session from customer, and purchase outcome from direct intent. Explicitly qualified prediction timing without implying a trained model or real-time capability.
- Checked against the project scope and existing conceptual SVG labels; reviewed continuity with the neighboring slide. No data, code or figures changed. Actual delivery and projection remain untested.

## Source references

- [Lesson 1 — Classification, imbalance and baselines](../../../docs/01_foundations/01_classification_and_imbalance.md)
- [Lesson 4 — Understanding features and data types](../../../docs/02_dataset_exploration/02_understanding_features.md)
- [Lesson 12 — PageValues and potential data leakage](../../../docs/02_dataset_exploration/10_pagevalues_and_leakage.md)
- [Phase 01 master speech](../Phase_01_Introduction_Speech.md)

The formal notation and diagram are presentation-level teaching syntheses of the documented classification task.
