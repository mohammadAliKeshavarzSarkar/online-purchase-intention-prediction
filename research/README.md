# Research documentation

Keep the literature review, paper metadata (including DOI and publication year), methodological decisions, and research notes here. Store copyrighted paper PDFs in the private Google Drive workspace rather than this public repository.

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

**Reported finding:** The authors report better predictive accuracy for their proposed ensemble than the compared models. Exact scores and the full experimental protocol remain to be checked against the full text.

**Relevance to this project:** Directly supports our planned feature-selection experiments, baseline comparisons and evaluation of alternative classifiers using the same UCI dataset.

[Publisher record](https://link.springer.com/article/10.1007/s41060-026-01104-x) · [SCImago journal profile](https://www.scimagojr.com/journalsearch.php?q=21101017225&tip=sid)

### 2. Adversarial Disentanglement Enables Robust Purchase Intention Prediction

**Authors:** Wei Wang, Liqing Xu, Min Qu  
**Published:** 2 June 2026 · IEEE Access · Volume 14, pp. 87192–87212  
**DOI:** [10.1109/ACCESS.2026.3699389](https://doi.org/10.1109/ACCESS.2026.3699389)  
**Access:** Open access.

**Research objective:** Improve prediction on imbalanced e-commerce data by separating signals associated with purchasing intent from other browsing behavior.

**Methods:** The proposed DEMA network uses adversarial training with a gradient reversal layer and a mixture-of-experts architecture. The authors evaluate it on Online Shoppers and two additional e-commerce datasets (Olist and YOOCHOOSE).

**Reported findings on Online Shoppers:** F1-score = 0.930; precision–recall AUC = 0.915. These are the authors' results, not results reproduced in this repository.

**Relevance to this project:** Provides an advanced reference for class imbalance, behavioral representation, numerical scaling, categorical encoding and evaluation beyond accuracy.

[IEEE publisher record](https://ieeexplore.ieee.org/document/11544088/) · [SCImago journal profile](https://www.scimagojr.com/journalsearch.php?q=21100374601&tip=sid)

### Review status

These profiles document selected references only. Detailed reading, assessment of feature leakage and validation protocols, and reproduction of results remain pending. Journal quartiles are SCImago/SJR 2025 rankings and should not be interpreted as JCR Q1 or guarantees of individual paper quality.
