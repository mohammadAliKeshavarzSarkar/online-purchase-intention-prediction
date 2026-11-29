# Slide 10 — Visitor Behavior

**Phase:** 03 — Exploratory Data Analysis
**Status:** Scientific and editorial review completed; ready for rehearsal

## Full preparation notes

Research question: do returning-visitor sessions have a higher purchase rate than new-visitor sessions? The executed code groups by VisitorType and aggregates Boolean Revenue using count, sum and mean. Mean times 100 gives the within-group purchase percentage.

| Visitor type | Sessions | Purchasing sessions | Rate |
|---|---:|---:|---:|
| New | 1694 | 422 | 24.91% |
| Returning | 10551 | 1470 | 13.93% |
| Other | 85 | 16 | 18.82% |

Source: researcher-reported Codespaces output in Lesson 5. Counts reconcile to 12,330 sessions and 1,908 purchases. The new-minus-returning rate difference is 10.98 percentage points (calculated from unrounded counts). Returning sessions account for more purchases in absolute terms. These are session counts, not counts of unique customers.

Other has only 85 sessions; avoid overinterpreting its rate. Month, traffic source and other factors may differ between groups. No causal or general population claim is warranted. Full-dataset exploration included the eventual test partition; no predictive performance is established. PageValues availability remains unresolved.

## Visible slide content

### Purchase Rates by Visitor Type

![Observed within-group rates with purchase and session denominators](../figures/slide_10_visitor_behavior.svg)

*Source: documented Lesson 5 experiment.*

## Speaker notes — delivery script

I started with a question: are returning-visitor sessions more likely to end in a purchase?

To compare the groups fairly, I calculated the percentage of sessions that resulted in a purchase.

The new-visitor group had a purchase rate of 24.9 percent, compared with 13.9 percent for returning visitors. Yet returning visitors accounted for more purchases in total because their group was much larger.

The Other category contains only 85 sessions, so its rate needs particular caution.

**Transition to Slide 11:** Would this difference remain if I compared the groups within the same month?

### Delivery cues

- Point to the percentage bars, then the denominators.
- Emphasize rate versus count; do not call the groups unique customers.
- Estimated delivery: 45–60 seconds including pauses and transition; confirm in personal rehearsal.

### Possible professor questions

| Question | Answer |
|---|---|
| Why compare rates? | Group sizes differ; counts answer a different question. |
| Why do returning sessions contribute more purchases? | Their much larger denominator outweighs their lower observed rate. |
| Is visitor type causal? | No; this is descriptive and other variables may differ. |
| Why caution about Other? | Its denominator is only 85 sessions. |
| How investigate the pattern further? | Compare rates within represented months, while checking sample sizes. |

## Visual instructions

Use zero-based bars on a common percentage scale, with exact denominators. Colors distinguish categories, not statistical significance.

## Review record

- Recomputed all rates from documented counts and reconciled totals to the dataset validation. The difference is 10.98 percentage points, not a relative percentage increase.
- Checked common zero-based SVG scale, bar lengths and labels against source counts; visual source checked, projection not tested.
- Refined spoken wording to distinguish sessions from unique customers and rates from absolute counts.
- Editorial read-through checked continuity from Slide 09 and into Slide 11. Personal rehearsal remains pending.

### Phase 03 speech continuity review

- Revised the spoken script as part of the complete phase read-through: removed repeated opening/transition explanations, retained documented findings, and used shorter, natural spoken sentences. Detailed preparation notes and original visuals remain intact. Timing is estimated; personal rehearsal and projection checks remain pending.

## Source references

- [Lesson 5 — Purchase rates](../../../docs/02_dataset_exploration/03_purchase_rates_and_analytical_thinking.md)
- [Lesson 6 — Monthly rates](../../../docs/02_dataset_exploration/04_monthly_purchase_rates.md)
- [Exploration implementation](../../../src/01_explore_dataset.py)
- [Phase 03 narrative](../Phase_03_Exploratory_Data_Analysis_Narrative.md)
