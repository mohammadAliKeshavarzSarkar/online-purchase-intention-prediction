# Slide 04 — Scientific Literature

**Phase:** 01 — Research Introduction  
**Status:** Editorially reviewed and source-checked; ready for rehearsal  
**Presentation type:** Research progress report

## Full preparation notes (not displayed or read aloud)

The literature is divided into one foundational perspective article and two recent dataset-specific studies. The first has been studied for ML-001. The two recent papers have been selected; detailed methodological review and independent reproduction are pending.

| Reference | Contribution | Relevance |
|---|---|---|
| Domingos (2012) | Practical ML principles | Generalization, feature engineering, overfitting and causal caution |
| Zhen et al. (2026) | TabNet–KNN ensemble, feature selection and comparison of classifiers | Feature-selection experiments and tabular classification |
| Wang et al. (2026) | DEMA, adversarial disentanglement and mixture of experts for imbalanced tabular classification | Minority-class evaluation and potential benchmark design |

### Source verification and methodological relevance

- Domingos's article appeared in Communications of the ACM, 55(10), 78–87 (2012); DOI 10.1145/2347736.2347755. It is a methodological perspective, not a study on the UCI Online Shoppers dataset.
- The Springer publisher record confirms Zhen et al.'s publication date (15 April 2026), article number 136 in volume 22, and TabNet–KNN approach. Its data availability statement identifies UCI dataset 468. The publisher abstract describes improved accuracy but does not provide exact numerical results. Do not quote unverified scores.
- The IEEE record and bibliographic record confirm Wang et al.'s title, authors, DOI and venue. The publicly accessible article text confirms F1 = 0.930 and PR-AUC = 0.915 on Online Shoppers. Section IV-B describes mean and standard deviation over five runs with different seeds. The numbers displayed are authors' reported means, not independently reproduced outcomes; uncertainty is not displayed.
- The SCImago 2025 records report Q1 in Computer Science Applications for International Journal of Data Science and Analytics (SJR 0.954), and Computer Science (miscellaneous) for IEEE Access (SJR 0.884). This is a journal-level ranking, not a JCR quartile or proof of article quality.
- A common dataset does not establish comparable experimental protocols. Review feature availability, preprocessing, class handling, splits, tuning, metric definitions and uncertainty before direct comparison. Do not assume the published scores are attainable targets.

## Visible slide content

### Scientific Foundations and Related Work

One foundational article · Two recent dataset-specific studies

![Three selected references, their methodological relevance and review status](../figures/slide_04_scientific_literature.svg)

*Two recent studies use the same UCI dataset. Detailed methodological review remains pending.*

## Speaker notes — delivery script

I selected three publications to guide different aspects of my research.

The first is Pedro Domingos's 2012 article, which I have already studied. Its discussion of generalization, feature engineering and overfitting helps me understand why a reliable methodology matters more than simply choosing a powerful algorithm.

The second is a 2026 study by Zhen and colleagues. They investigate feature selection and compare several classifiers, proposing an ensemble that combines TabNet with K-nearest neighbors. This is particularly relevant to my planned feature-selection experiments.

The third, by Wang and colleagues, explores how advanced feature representations can improve classification on imbalanced data. Its evaluation provides useful reference points for assessing minority-class prediction.

Both recent studies use the same UCI Online Shoppers dataset and appear in journals ranked Q1 by SCImago for 2025. I have selected them for detailed review, not yet reproduced their results.

**Transition to Slide 05:** These publications help guide my experimental design. Let me now explain how I have structured the research.

### Delivery cues (not spoken)

- Move through the three rows from foundational reading to recent related work.
- Pronounce TabNet–KNN as “TabNet, K-nearest neighbors.”
- Emphasize the relevance of each publication to the project, rather than the ranking alone.
- Keep numerical benchmark scores for the optional follow-up below.
- Estimated delivery: 75–95 seconds including transition and pauses; confirm by rehearsal.

### Optional benchmark explanation (only if asked)

Wang and colleagues report an F1-score of 0.930 and a PR-AUC of 0.915 on the Online Shoppers dataset. Section IV-B identifies the comparison as test-set means over five runs. These are published reference values, not my own results. Before comparing them with my future experiments, I need to examine their preprocessing, feature availability, data split, metric definitions and uncertainty. The selected PR-AUC values in the existing benchmark chart are confirmed by the article's narrative in Section IV-B; the original table image and standard deviations were not independently inspected in this pass.

### Possible professor questions (preparation only)

| Question | Answer |
|---|---|
| Why include a 2012 article? | It provides methodological foundations. It is not counted toward the 2026 dataset-specific literature selection. |
| Why these two recent studies? | Both use the same UCI dataset and address relevant questions in feature selection, classification or imbalanced evaluation. |
| What does Q1 mean? | The journal is in the top quartile of an applicable SCImago subject category in the stated ranking year; it does not guarantee the quality of every article. |
| What is TabNet–KNN? | An ensemble combining a neural model for tabular data with a K-nearest-neighbors approach. Detailed architecture and training review are pending. |
| What is DEMA? | DEMA stands for Disentangled Expert Mixture-of-Experts Adversarial Network. The authors aim to separate routine behavioral patterns from purchase-related signals and use a mixture of experts. Detailed review is pending. |
| What does PR-AUC measure? | The area under the precision-recall curve, summarizing performance across decision thresholds. It is relevant to minority-class detection; confirm the paper's precise calculation before comparison. |
| Are the reported results yours? | No. They are Wang et al.'s published findings. We have not trained our own classifier yet. |
| Can you compare your eventual scores directly? | Only after examining differences in splits, feature sets, leakage controls, metric definitions and validation procedures. |

## Visual instructions

- Use the three-row [original SVG](../figures/slide_04_scientific_literature.svg) as the main visual. The consistent navy and slate palette follows Slides 01–03.
- Keep the studied-versus-selected status visible. Do not imply the two 2026 studies have been fully reviewed.
- Use abbreviated author-year references and journal names on the visible slide; retain full citations below for preparation or a bibliography.
- Keep the main slide focused on contributions and research relevance. Retain reported numerical results in the optional speaker notes and existing benchmark chart instead.
- The existing [published benchmark comparison](../../../research/figures/published_benchmark_comparison.svg) is optional backup material for questions, not a second competing chart on this slide. Its selected PR-AUC means were checked against the article's Section IV-B narrative; the original table image and standard deviations were not inspected.
- The SVG is a project-authored literature synthesis, not a reproduction of publisher artwork.

## References

1. Domingos, P. (2012). A few useful things to know about machine learning. *Communications of the ACM, 55*(10), 78–87. https://doi.org/10.1145/2347736.2347755
2. Zhen, Y., Zhang, L., & Zhu, X. (2026). Predicting online shopping intentions using TabNet-based ensemble learning approach. *International Journal of Data Science and Analytics, 22*, Article 136. https://doi.org/10.1007/s41060-026-01104-x
3. Wang, W., Xu, L., & Qu, M. (2026). Adversarial disentanglement enables robust purchase intention prediction. *IEEE Access, 14*, 87192–87212. https://doi.org/10.1109/ACCESS.2026.3699389

### Verification sources (accessed 2026-11-29)

- [Domingos author-hosted article](https://homes.cs.washington.edu/~pedrod/papers/cacm12o.pdf)
- [Zhen publisher abstract and dataset declaration](https://link.springer.com/article/10.1007/s41060-026-01104-x)
- [Wang IEEE record](https://ieeexplore.ieee.org/document/11544088/)
- [Wang public article text, abstract and Section IV-B](https://www.researchgate.net/publication/405780401_Adversarial_disentanglement_enables_robust_purchase_intention_prediction)
- [Wang DBLP bibliographic record](https://dblp.org/rec/journals/access/WangXQ26)
- [SCImago — International Journal of Data Science and Analytics](https://www.scimagojr.com/journalsearch.php?q=21101017225&tip=sid)
- [SCImago 2025 rankings — IEEE Access](https://www.scimagojr.com/journalsearch.php?q=21100374601&tip=sid)
- [Project literature documentation](../../../research/README.md)
- [Phase 01 master speech](../Phase_01_Introduction_Speech.md)
