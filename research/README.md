# Research documentation

Keep the literature review, paper metadata (including DOI and publication year), methodological decisions, and research notes here. Store copyrighted paper PDFs in the private Google Drive workspace rather than this public repository.

## Foundational reading — ML-001 (2012)

### A Few Useful Things to Know about Machine Learning

**Author:** Pedro Domingos  
**Published:** 2012 · Communications of the ACM · Volume 55, Issue 10, pp. 78–87  
**Article type:** Foundational perspective article; not a dataset-specific experimental study.  
**Status:** Study completed; seven-slide class presentation and concise speaking script prepared.

**Objective:** Explain twelve practical lessons about machine learning, including common pitfalls and design decisions beyond algorithm selection.

**Main topics studied:**
- Representation, evaluation and optimization.
- Generalization, independent testing and cross-validation.
- Feature engineering and feature interactions (XOR).
- Overfitting, bias and variance, and model complexity.
- Correlation versus causation.

**Relevance to this project:** Provides the conceptual foundation for feature selection, classifier comparison, reliable evaluation, avoiding data leakage and critically interpreting observed purchasing patterns.

**Resources:** [Original article PDF](https://homes.cs.washington.edu/~pedrod/papers/cacm12o.pdf) · [Seven-slide presentation and visual plans](../presentation/ML-001_Domingos_2012/) · [Class presentation speech](../presentation/ML-001_Domingos_2012/ML-001_Class_Presentation_Speech.md)

**Why selected:** Provides practical principles for designing reliable experiments, including feature engineering, generalization, and critical evaluation. It is not a source of dataset-specific performance metrics.

**Scope:** This foundational article does not use the UCI Online Shoppers Purchasing Intention dataset and is not counted toward the project's 2026-or-later dataset-specific literature requirement. The class presentation focuses on five of its twelve lessons.

## Selected research articles (2026)

Both articles use the [UCI Online Shoppers Purchasing Intention Dataset](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset).

| Article | Journal | Publication year | Journal ranking (SCImago 2025) |
|---|---|---|---|
| [Predicting online shopping intentions using TabNet-based ensemble learning approach](https://doi.org/10.1007/s41060-026-01104-x) — Zhen et al. | International Journal of Data Science and Analytics | 2026 | [Q1](https://www.scimagojr.com/journalsearch.php?clean=0&q=21101017225&tip=sid) |
| [Adversarial Disentanglement Enables Robust Purchase Intention Prediction](https://doi.org/10.1109/ACCESS.2026.3699389) — Wang et al. | IEEE Access | 2026 | [Q1](https://www.scimagojr.com/journalsearch.php?q=21100374601&tip=sid) |

**Status:** Selected references; detailed literature review pending. Q1 refers to SCImago/SJR, not Clarivate JCR.

### 1. Predicting online shopping intentions using TabNet-based ensemble learning approach

**Authors:** Yang Zhen, Lili Zhang, Xiaoyan Zhu  
**Published:** 15 April 2026 · Springer Nature · Volume 22, article 136  
**DOI:** [10.1007/s41060-026-01104-x](https://doi.org/10.1007/s41060-026-01104-x)  
**Access:** Subscription; publisher abstract and dataset declaration are publicly available.

**Research objective:** Improve prediction of whether an e-commerce session leads to a purchase by combining a neural model for tabular data with conventional classifiers.

**Methods:** The study includes imbalance-aware preprocessing, feature selection, comparisons against classical and boosting classifiers (including SVM, KNN, decision trees, random forest, logistic regression and XGBoost), and a proposed TabNet–KNN ensemble.

**Reported results on our dataset (UCI Online Shoppers):**

| Model / metric | Published finding |
|---|---|
| TabNet–KNN ensemble | Authors report superior predictive accuracy relative to the models compared |
| Accuracy, precision, recall, F1-score and PR-AUC | Exact values not verified from the publicly accessible preview |

Source: [Springer abstract and data availability statement](https://link.springer.com/article/10.1007/s41060-026-01104-x). The full results and evaluation protocol require full-text access.

**Why selected:** The study uses our exact dataset, explicitly addresses feature selection and class imbalance, and compares a broad range of conventional and advanced classifiers. It is especially relevant to our planned model and feature-selection comparisons.

**Relevance to this project:** Directly supports our planned feature-selection experiments, baseline comparisons and evaluation of alternative classifiers using the same UCI dataset.

[Publisher record](https://link.springer.com/article/10.1007/s41060-026-01104-x) · [SCImago journal profile](https://www.scimagojr.com/journalsearch.php?q=21101017225&tip=sid)

### 2. Adversarial Disentanglement Enables Robust Purchase Intention Prediction

**Authors:** Wei Wang, Liqing Xu, Min Qu  
**Published:** 2 June 2026 · IEEE Access · Volume 14, pp. 87192–87212  
**DOI:** [10.1109/ACCESS.2026.3699389](https://doi.org/10.1109/ACCESS.2026.3699389)  
**Access:** Open access.

**Research objective:** Improve prediction on imbalanced e-commerce data by separating signals associated with purchasing intent from other browsing behavior.

**Methods:** The proposed DEMA network uses adversarial training with a gradient reversal layer and a mixture-of-experts architecture. The authors evaluate it on Online Shoppers and two additional e-commerce datasets (Olist and YOOCHOOSE).

**Reported results on our dataset (UCI Online Shoppers):**

| Metric | DEMA |
|---|---:|
| F1-score | **93.0% (0.930)** |
| PR-AUC | **91.5% (0.915)** |

**Reported PR-AUC comparison (Table 3):**

| Model | PR-AUC |
|---|---:|
| DEMA | **91.5%** |
| FT-Transformer | 88.9% |
| XGBoost | 87.4% |
| Random Forest | 85.1% |
| MLP | 81.2% |

DEMA achieved a 4.1 percentage-point PR-AUC improvement over XGBoost and a 2.6 percentage-point improvement over FT-Transformer in the authors' experiment. Table 3 reports means and standard deviations across five runs with different seeds. Source: [IEEE abstract](https://ieeexplore.ieee.org/document/11544088/) and [full text, Section IV-B, Table 3](https://www.researchgate.net/publication/405780401_Adversarial_disentanglement_enables_robust_purchase_intention_prediction).

**Why selected:** The study offers a recent same-dataset benchmark, explicitly emphasizes minority-class prediction rather than accuracy alone, and compares advanced models against classifiers relevant to our project. Its reported results motivate further investigation, not an assumption that the same performance will generalize to our protocol.

These are published results, not results reproduced in this repository.

**Relevance to this project:** Provides an advanced reference for class imbalance, behavioral representation, numerical scaling, categorical encoding and evaluation beyond accuracy.

[IEEE publisher record](https://ieeexplore.ieee.org/document/11544088/) · [SCImago journal profile](https://www.scimagojr.com/journalsearch.php?q=21100374601&tip=sid)

### Review status

These profiles document selected references only. Detailed reading, assessment of feature leakage and validation protocols, and reproduction of results remain pending. Journal quartiles are SCImago/SJR 2025 rankings and should not be interpreted as JCR Q1 or guarantees of individual paper quality.
