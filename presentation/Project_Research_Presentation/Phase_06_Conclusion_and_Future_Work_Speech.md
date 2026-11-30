# Phase 06 — Conclusion and Future Work: Master Speech

Editorial consolidation of reviewed scripts; personal rehearsal and projection inspection pending.

## [Slide 21 — Current Progress](slides/Slide_21_Current_Progress.md)

At this stage, my research has established the data foundation for purchase prediction and identified several important methodological challenges.

The exploratory analysis revealed class imbalance and differences in visitor behavior. I also investigated PageValues, whose suitability for prediction still requires further examination.

On the implementation side, I created a stratified training and testing split and successfully transformed six categorical features into sixty-three indicator columns.

However, the complete preprocessing pipeline and classifier training remain unfinished. Therefore, these achievements demonstrate research progress rather than predictive performance.

**Transition to Slide 22:** These findings and limitations define the next stage of my research.

Estimated delivery: 50–65 seconds.

## [Slide 22 — Conclusion and Future Work](slides/Slide_22_Conclusion_and_Future_Work.md)

The next stage of my research is to move from understanding the dataset to developing and evaluating predictive models.

First, I will establish which features are available at the intended prediction time, especially PageValues. Then I will complete preprocessing and compare classifiers against a simple baseline using training-only validation.

Because the dataset is imbalanced, I will report precision, recall and F1 alongside accuracy. Comparing models with and without PageValues will help assess its predictive contribution, but cannot by itself establish leakage.

I will reserve the test partition for final evaluation, while acknowledging that earlier exploration included those observations.

In conclusion, this research has established a foundation for purchase prediction, not yet a validated predictor.

Thank you for your attention. I welcome your questions.

Estimated delivery: 75–95 seconds.

**Combined estimate:** 125–160 seconds (2:05–2:40), excluding questions. No fixed overall presentation duration assumed.

## Review

The transition connects documented progress to proposed experiments. The closing acknowledges prior full-dataset exploration and distinguishes PageValues sensitivity from proof of leakage. The inspected implementation ends at categorical encoding; no predictive performance is claimed. Scripts preserved verbatim.
