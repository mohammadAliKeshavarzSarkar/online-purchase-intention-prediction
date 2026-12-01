# Research & Literature Review

**Predicting Online Shopping Purchase Intention Using Machine Learning and Feature Selection**

This directory documents the scientific foundations, selected literature and methodological considerations supporting the project. The objective is to connect machine learning theory with reproducible experiments on the [UCI Online Shoppers Purchasing Intention Dataset][dataset].

> **Review status:** Foundational reading completed. Two recent dataset-specific studies have been selected; detailed methodological review and independent reproduction remain pending.

## 1. Literature at a glance

| Reference | Research focus | Year | Journal ranking¹ | Status |
|---|---|---:|---|---|
| [Domingos — ML-001](#ml-001--machine-learning-foundations) | Practical principles of machine learning | 2012 | — | Study completed |
| [Zhen et al.](#zhen-et-al-2026--tabnet-based-ensemble-learning) | Feature selection and ensemble classification | 2026 | [Q1][sjr-zhen] | Selected |
| [Wang et al.](#wang-et-al-2026--adversarial-disentanglement) | Robust classification of purchasing behavior | 2026 | [Q1][sjr-wang] | Selected |

https://link.springer.com/article/10.1007/s41060-026-01104-x
https://ieeexplore.ieee.org/document/11544088
https://homes.cs.washington.edu/~pedrod/papers/cacm12o.pdf

¹ Q1 denotes the documented SCImago/SJR 2025 journal quartile, not Clarivate JCR Q1 or an assessment of individual article quality.

### Selection rationale

The two recent experimental articles were selected because they use the same public dataset as this project, were published in 2026, address relevant classification challenges and provide references for model comparison. The foundational article is retained separately for its methodological value.

![Conceptual research framework connecting the three selected publications to planned feature selection, classifier comparison and independent evaluation](figures/research_framework.svg)

*Figure 1. Literature-informed conceptual framework. Project-authored synthesis of the three selected references; not a completed experimental pipeline.*

## 2. Foundational literature

### ML-001 — Machine learning foundations

**Domingos, P. (2012).** A few useful things to know about machine learning. *Communications of the ACM, 55*(10), 78–87.

| Publication details | |
|---|---|
| Author | Pedro Domingos |
| Article type | Foundational perspective article |
| Study status | Completed; classroom presentation prepared |
| Full text | [Author-hosted PDF][domingos] |

**Contribution.** The article presents twelve practical lessons that explain important design choices and common pitfalls beyond algorithm selection.

**Core concepts studied**

- Representation, evaluation and optimization.
- Generalization, independent testing and cross-validation.
- Feature engineering and feature interactions, including XOR.
- Overfitting, bias–variance tradeoff and model complexity.
- Correlation versus causation.

**Project relevance.** These principles inform feature selection, classifier comparison, independent evaluation, leakage prevention and the critical interpretation of observed purchasing patterns.

**Study materials:** [Seven-slide presentation and visual plans](../presentation/ML-001_Domingos_2012/) · [Class presentation speech](../presentation/ML-001_Domingos_2012/ML-001_Class_Presentation_Speech.md)

The classroom presentation focuses on five of the twelve lessons. This article does not use the Online Shoppers dataset and does not count toward the 2026-or-later dataset-specific literature requirement. No dataset-specific performance metrics apply.

## 3. Dataset-specific research

### Zhen et al. (2026) — TabNet-based ensemble learning

**Zhen, Y., Zhang, L., & Zhu, X. (2026).** Predicting online shopping intentions using TabNet-based ensemble learning approach. *International Journal of Data Science and Analytics, 22*, Article 136. [https://doi.org/10.1007/s41060-026-01104-x][zhen]

| Publication details | |
|---|---|
| Published | 15 April 2026 |
| Publisher | Springer Nature |
| Journal quartile | [Q1 — SCImago 2025][sjr-zhen] |
| Dataset | UCI Online Shoppers Purchasing Intention |
| Access | Subscription; abstract and dataset declaration publicly available |
| Review status | Selected; full-text review pending |

**Research objective.** Improve session-level purchase prediction by combining neural learning for tabular data with conventional classification algorithms.

**Methodological focus**

- Imbalance-aware preprocessing and feature selection.
- Conventional classifiers, including logistic regression, decision trees, random forest, SVM and KNN.
- Comparisons with boosting methods, including XGBoost.
- Proposed TabNet–KNN ensemble.

**Reported performance**

| Model / measure | Authors' reported finding |
|---|---|
| TabNet–KNN | Superior predictive accuracy relative to the compared models |
| Exact accuracy, precision, recall, F1 and PR-AUC values | Not yet verified from the accessible preview |

Source: [Publisher abstract and dataset declaration][zhen-publisher]. Exact scores and the evaluation protocol require examination of the full text.

**Why this paper was selected.** It is closely aligned with the project's feature-selection and classification objectives. Its use of the same dataset and broad range of classifiers makes it a useful reference for designing future model comparisons.

### Wang et al. (2026) — Adversarial disentanglement

**Wang, W., Xu, L., & Qu, M. (2026).** Adversarial disentanglement enables robust purchase intention prediction. *IEEE Access, 14*, 87192–87212. [https://doi.org/10.1109/ACCESS.2026.3699389][wang]

| Publication details | |
|---|---|
| Published | 2 June 2026 |
| Publisher | IEEE |
| Journal quartile | [Q1 — SCImago 2025][sjr-wang] |
| Datasets | Online Shoppers, Olist and YOOCHOOSE |
| Access | Open access |
| Review status | Selected; detailed methodological review pending |

**Research objective.** Improve purchase-intention prediction on imbalanced e-commerce data by distinguishing purchasing-intent signals from other browsing behavior.

**Methodological focus**

- DEMA architecture with adversarial training and a gradient reversal layer.
- Mixture-of-experts architecture.
- Behavioral feature representation and class imbalance.
- Evaluation across three e-commerce datasets.

**Reported performance on the Online Shoppers dataset**

| Metric | DEMA |
|---|---:|
| F1-score | **0.930 (93.0%)** |
| PR-AUC | **0.915 (91.5%)** |

**Reported PR-AUC benchmark comparison**

| Model | PR-AUC | Difference vs. DEMA (percentage points) |
|---|---:|---:|
| **DEMA** | **91.5%** | — |
| FT-Transformer | 88.9% | −2.6 |
| XGBoost | 87.4% | −4.1 |
| Random Forest | 85.1% | −6.4 |
| MLP | 81.2% | −10.3 |

Source: [IEEE article record][wang-publisher] and [full text, Section IV-B, Table 3][wang-full]. Section IV-B reports means and standard deviations across five runs with different random seeds. The table above presents selected PR-AUC means only; percentage-point differences are calculated from those means.

![Horizontal bar chart of five selected PR-AUC means: DEMA 91.5%, FT-Transformer 88.9%, XGBoost 87.4%, Random Forest 85.1%, MLP 81.2%](figures/published_benchmark_comparison.svg)

*Figure 2. Selected published PR-AUC means on the Online Shoppers dataset, redrawn from [Wang et al. (2026), Section IV-B and Table 3][wang-full]. Uncertainty is not plotted; these results have not been independently reproduced.*

**Why this paper was selected.** It supplies recent same-dataset performance references, compares advanced and conventional classifiers, and emphasizes evaluation beyond accuracy. Its reported F1 and PR-AUC results are particularly relevant to our imbalanced classification problem.

## 4. Cross-paper comparison

| Research dimension | Zhen et al. (2026) | Wang et al. (2026) |
|---|---|---|
| Same UCI dataset | Yes | Yes |
| Main approach | TabNet–KNN ensemble | Adversarial disentanglement and mixture of experts |
| Primary relevance | Feature selection and classifier comparisons | Behavioral representation and robust evaluation |
| Reported F1-score | Not verified | 0.930 |
| Reported PR-AUC | Not verified | 0.915 |
| Full-text access | Subscription | Open access |
| Independent reproduction | Pending | Pending |

The numerical results belong to the cited authors, not this repository. They are literature reference points rather than directly comparable project benchmarks until the experimental protocols have been examined.

## 5. Methodological review checklist

Before using reported results as comparison targets, the literature review will examine:

- **Prediction task and data availability:** When the prediction is made, which features are available, and whether PageValues or other inputs could introduce leakage.
- **Experimental design:** Dataset partitioning, cross-validation, random seeds and independence of test data.
- **Preprocessing:** Encoding, scaling, imbalance handling and whether transformations are fitted only on training data.
- **Feature selection:** Selection criteria, training-fold isolation and the effect of removing potentially problematic features.
- **Evaluation:** Metric definitions, positive class, averaging conventions, uncertainty and comparability of reported scores.

These are planned review questions, not conclusions about the selected studies.

## 6. Documentation policy

- Attribute published results to their original sources.
- Distinguish foundational reading, selected literature and independently reproduced findings.
- Record verified experimental outputs separately from hypothetical teaching examples.
- Keep copyrighted article PDFs in the private Google Drive workspace rather than this public repository.

[dataset]: https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset
[domingos]: https://homes.cs.washington.edu/~pedrod/papers/cacm12o.pdf
[zhen]: https://doi.org/10.1007/s41060-026-01104-x
[zhen-publisher]: https://link.springer.com/article/10.1007/s41060-026-01104-x
[sjr-zhen]: https://www.scimagojr.com/journalsearch.php?q=21101017225&tip=sid
[wang]: https://doi.org/10.1109/ACCESS.2026.3699389
[wang-publisher]: https://ieeexplore.ieee.org/document/11544088/
[wang-full]: https://www.researchgate.net/publication/405780401_Adversarial_disentanglement_enables_robust_purchase_intention_prediction
[sjr-wang]: https://www.scimagojr.com/journalsearch.php?q=21100374601&tip=sid
