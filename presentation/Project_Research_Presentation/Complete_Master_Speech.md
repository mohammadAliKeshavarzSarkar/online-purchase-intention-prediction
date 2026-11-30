# Complete Research Presentation — Master Speech

Consolidated from the six reviewed phase speeches. Slide headings are cues, not spoken text. Personal rehearsal and projection checks remain pending. Full presentation duration is unspecified.

Estimated spoken words: 2602. At 120–140 words/minute, approximately 19–22 minutes before extended pauses and questions. Allow additional time for figures.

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

A high accuracy score does not necessarily mean that a model is useful. That is why I organized my research around three objectives.

First, I want to understand the data by examining how browsing behavior and visitor characteristics are associated with purchase outcomes.

Second, I want to investigate feature relevance. My goal is to determine whether a smaller feature set can maintain or improve predictive performance, while checking whether any features contain information that would not be available at prediction time.

Third, I want to evaluate the models reliably. Because purchases are the minority class, I plan to compare classifiers using consistent validation conditions and metrics such as precision, recall and F1-score, alongside accuracy.

These objectives guide both the analysis I have completed and the experiments I plan to conduct.

To establish a scientific foundation for these decisions, I selected three academic articles.

## Slide 04 — Scientific Literature

I selected three publications to guide different aspects of my research.

The first is Pedro Domingos's 2012 article, which I have already studied. Its discussion of generalization, feature engineering and overfitting helps me understand why a reliable methodology matters more than simply choosing a powerful algorithm.

The second is a 2026 study by Zhen and colleagues. They investigate feature selection and compare several classifiers, proposing an ensemble that combines TabNet with K-nearest neighbors. This is particularly relevant to my planned feature-selection experiments.

The third, by Wang and colleagues, explores how advanced feature representations can improve classification on imbalanced data. Its evaluation provides useful reference points for assessing minority-class prediction.

Both recent studies use the same UCI Online Shoppers dataset and appear in journals ranked Q1 by SCImago for 2025. I have selected them for detailed review, not yet reproduced their results.

These publications help guide my experimental design. Let me now explain how I have structured the research.

## Slide 05 — Research Methodology

I began by validating the dataset and examining its features and class distribution. I then used exploratory analysis to investigate differences between purchasing and non-purchasing sessions.

Next, I created a stratified training and testing split and investigated PageValues as a potential source of data leakage. I also completed one-hot encoding of six categorical features, fitting the encoder on the training data and applying it to the test data.

This marks my current research position. No classifier has been trained yet.

My next steps are numerical scaling and a unified preprocessing pipeline, followed by baseline models, feature selection and comparative evaluation.

One methodological limitation is that my earlier exploratory analysis included the full dataset. To avoid further test-driven decisions, I will perform model selection and preprocessing within the training-validation process.

Let me now introduce the dataset and its characteristics.

## Slide 06 — Dataset Overview

For this project, I selected the Online Shoppers Purchasing Intention Dataset from the UCI Machine Learning Repository.

I loaded the dataset in Python and checked its structure and missing values.

As the figure shows, the dataset contains 12,330 shopping sessions and 18 columns. Seventeen columns are input features, and the remaining column, Revenue, is the target that records whether a purchase occurred.

My initial validation found no missing values in any column. However, this does not establish that all features are reliable or available at prediction time.

The next step was to understand what these features represent and how they should be prepared for machine learning.

## Slide 07 — Understanding Features

The seventeen input features fall into three groups in my preprocessing approach.

Ten are numerical, including page counts, browsing durations and web analytics measures. Six are categorical, describing characteristics such as visitor type, browser and traffic source. Weekend is a binary indicator.

The important distinction is between a feature's meaning and its storage type. For example, browser code four does not represent twice the quantity of browser code two.

These differences guide preprocessing: categorical labels need an appropriate representation, while numerical scaling depends on the model. Revenue remains separate as the purchase outcome.

Now that we understand the inputs, let us examine the distribution of the target.

## Slide 08 — Class Imbalance

The target distribution reveals an important challenge for this research: class imbalance.

Of the 12,330 sessions, 10,422 ended without a purchase, while only 1,908 resulted in a purchase. This corresponds to approximately 84.5 percent and 15.5 percent, respectively.

Consider a rule that always predicts no purchase. On the complete dataset, its calculated accuracy would be 84.5 percent, while missing every purchasing session. Its purchase recall would be zero.

These figures are calculated from the observed class counts, not from a trained model. It demonstrates why accuracy alone cannot establish effective purchase detection.

To evaluate that ability, we need metrics that explicitly account for the positive class.

## Slide 09 — Evaluation Metrics

To assess purchase detection, I will use precision, recall and F1 alongside accuracy.

Precision asks: among sessions predicted to result in a purchase, what proportion actually purchased? Recall asks: among all actual purchasing sessions, what proportion did we identify?

Consider a fictional example with fifteen correctly identified purchases, ten false alarms and five missed purchases. Precision is sixty percent, recall is seventy-five percent, and their harmonic mean, F1, is approximately sixty-seven percent.

These are teaching values, not measured project performance. F1 summarizes the balance between precision and recall, but does not capture every aspect of model quality.

With these evaluation concepts established, let me turn to the observed browsing patterns in the dataset.

## Slide 10 — Visitor Behavior

I started with a question: are returning-visitor sessions more likely to end in a purchase?

To compare the groups fairly, I calculated the percentage of sessions that resulted in a purchase.

The new-visitor group had a purchase rate of 24.9 percent, compared with 13.9 percent for returning visitors. Yet returning visitors accounted for more purchases in total because their group was much larger.

The Other category contains only 85 sessions, so its rate needs particular caution.

Would this difference remain if I compared the groups within the same month?

## Slide 11 — Monthly Purchase Patterns

To explore that question, I calculated the purchase rates separately for each month.

New-visitor sessions had higher rates in nine of the ten months represented in the dataset. Look at May and October: the gap is much wider in May, so the difference is not constant.

February is the exception, but there was only one new-visitor session in that month. Its zero percent rate provides very limited evidence.

The pattern is not confined to one month, but this comparison cannot establish causality.

I then turned to another behavioral feature: the number of product-page visits.

## Slide 12 — Descriptive Statistics: Mean, Median and Outliers

Purchasing sessions averaged about 48 product-page visits, compared with 29 for non-purchasing sessions. The median also differed: 29 versus 16 visits.

What interested me was that the largest observed count, 705, actually belonged to a non-purchasing session.

In both groups, the mean is higher than the median. This suggests possible right skew, because large values can influence the mean. But an unusually high value is not automatically a data error.

To see more than the average, I examined how widely the observations were spread.

## Slide 13 — Percentiles and Interquartile Range (IQR)

To understand the spread of product-page visits, I calculated four percentiles for each outcome group.

The shaded box represents the middle half of the distribution, from the first to the third quartile. The line inside marks the median. The separate dot marks the ninety-fifth percentile, not an individual outlier.

Purchasing sessions have higher values at all four reported percentiles. For example, roughly three quarters of purchasing sessions recorded 57 visits or fewer, compared with 35 for non-purchasing sessions.

The width of each box is the interquartile range, or IQR. It is calculated by subtracting the first quartile from the third. Here, it is 42 visits for purchasing sessions and 29 for non-purchasing sessions. So the middle half of the purchase group spans a wider range of page counts.

These summaries are useful, but they do not show the full distribution.

## Slide 14 — Product-Page Visits: Original Histogram

To see the shape of the distributions, I plotted these two histograms using the original session counts.

The left panel represents non-purchasing sessions, and the right represents purchasing sessions. Both distributions are right-skewed. Most sessions have relatively low page counts, but a smaller number extend far to the right. This helps explain why the means are higher than the medians.

There is a problem, however, if we compare the bar heights directly. The non-purchase group contains many more sessions. Also, although each histogram has forty bins, the bins cover different ranges and therefore have different widths.

To make the comparison more meaningful, I needed to use the same intervals and account for the unequal group sizes.

## Slide 15 — Product-Page Visits: Normalized Histogram

I addressed both problems by using shared ten-visit intervals and expressing the frequencies as percentages within each group.

This means that a bar represents the proportion of sessions in its own outcome group, not the probability of purchasing.

The blue bars are for non-purchasing sessions, and the orange bars are for purchasing sessions. Low page counts are more common in the non-purchase group, while the purchase group has higher percentages in several intervals, including around twenty to forty visits.

There is still substantial overlap between the distributions. These patterns motivate further investigation, but they do not tell us how accurately a model can predict purchases.

The plot ends at 210 visits. Larger counts remain in the dataset and in the percentage denominators.

To evaluate a future model, I then introduced a training and testing split.

## Slide 16 — Training and Testing Split

I divided the dataset into eighty percent for training and twenty percent for testing. As the figure shows, that gives us 9,864 training sessions and 2,466 test sessions.

I used stratification because purchases represent only about 15.5 percent of the observations. Notice that this proportion is almost identical in both sets. Stratification preserves the class distribution; it does not balance the classes.

During model development, I will fit preprocessing and validate models using the training data, with learned transformations fitted separately inside each training fold. The test set is reserved for final evaluation.

However, I had already explored the full dataset, including these test observations. This limits the independence of that evaluation.

A split alone is not enough. We must also ask whether each feature would be available when making a prediction.

## Slide 17 — Understanding PageValues

One feature that deserves particular attention is PageValues.

In legacy web analytics, Page Value describes the monetary value attributed to a page based on conversions associated with it. It is not the amount an individual visitor spends.

Consider this hypothetical example. Three sessions view the same product page. Two lead to purchases of one hundred dollars each after viewing the page, and one ends without a purchase.

Assuming those three eligible unique pageviews and no additional goal value, we divide the two hundred dollars of attributed revenue by three. The Page Value is approximately sixty-seven dollars per unique pageview.

This explains the concept, not the exact calculation used in our dataset.

Could the recorded PageValues feature contain information from the purchase we want to predict?

## Slide 18 — Potential Data Leakage

To investigate this possibility, I first examined how PageValues differs between purchasing and non-purchasing sessions.

As the bars show, about eleven percent of non-purchasing sessions had a value above zero, compared with eighty-one percent of purchasing sessions. The Pearson correlation with Revenue was about zero point four nine.

The association is substantial, but it does not establish leakage. If PageValues includes information unavailable when a prediction is made, it could give the model an unfair advantage. We do not yet know exactly how the feature was constructed.

This analysis also included the test observations.

I plan to compare two configurations: all seventeen original features and sixteen without PageValues, using the same training cross-validation folds and metrics. A performance difference would show how sensitive the results are to this feature, not prove leakage.

Before making that comparison, I need to complete the preprocessing. I began with categorical encoding.

## Slide 19 — Categorical Encoding

Not every number in the dataset represents a quantity. For example, browser code four is not twice browser code two. Treating these codes as measurements could introduce an artificial ordering.

I used one-hot encoding to represent six categorical features.

Look at the VisitorType example. A new visitor has a one in the New column and zeros in the Other and Returning columns. A returning visitor activates the Returning column instead. These indicators describe category membership, not purchase outcome.

I fitted the encoder on the training data and applied the same mapping to the test data. An unseen category would produce zeros in its own block, rather than changing the learned columns.

The resulting dimensions are shown on the next slide.

## Slide 20 — Transformation Results

Here are the actual results of the transformation.

The six categorical features expanded into sixty-three indicator columns, exactly as expected from the categories observed in the training set. Both partitions kept the same number of sessions, and both now have the same sixty-three encoded columns.

The lower part of the figure shows the planned combined representation. By adding ten numerical features and one binary Weekend indicator, I expect seventy-four columns if all original features are retained.

That complete matrix has not yet been assembled. Numerical scaling and integration remain to be done.

This brings us to the current stage of the research.

## Slide 21 — Current Progress

Looking back at the research so far, I have made progress in three areas.

First, the exploratory analysis helped me understand the dataset, particularly its class imbalance and the differences in shopping behavior.

Second, I identified a methodological concern: some features may contain information that is not available when a prediction is made.

Third, I established an initial data preparation workflow, including stratified partitioning and categorical encoding.

These are the foundations of the next modeling stage. I have not yet trained a classifier, so I cannot report predictive performance.

The remaining work follows directly from what this investigation has revealed.

## Slide 22 — Conclusion and Future Work

My next steps follow four stages.

First, I will define when the prediction should be made and verify which features are available at that point.

Second, I will complete the preprocessing pipeline, including numerical scaling where appropriate.

Third, I will train and compare classifiers against a majority-class baseline, using cross-validation within the training set.

Finally, I will assess performance using accuracy, precision, recall and F1, including the PageValues comparison during validation. I will reserve the test set for evaluating the selected approach, while acknowledging that those observations were explored earlier.

The main lesson from this research is that reliable prediction requires more than choosing a powerful algorithm. It requires understanding the data, questioning the features, and evaluating the model under appropriate conditions.

Thank you for your attention. I welcome your questions.

## Source phase speeches

- [Phase_01_Introduction_Speech.md](Phase_01_Introduction_Speech.md)
- [Phase_02_Dataset_Understanding_Speech.md](Phase_02_Dataset_Understanding_Speech.md)
- [Phase_03_Exploratory_Data_Analysis_Speech.md](Phase_03_Exploratory_Data_Analysis_Speech.md)
- [Phase_04_Critical_Research_Investigation_Speech.md](Phase_04_Critical_Research_Investigation_Speech.md)
- [Phase_05_Data_Preparation_Speech.md](Phase_05_Data_Preparation_Speech.md)
- [Phase_06_Conclusion_and_Future_Work_Speech.md](Phase_06_Conclusion_and_Future_Work_Speech.md)

## Review boundaries

Deep speech reviews completed for Slides 13–22. Updated individual scripts and Phases 03–06 speeches are synchronized. Slides 01–12 remain preserved for the next deep review batch.

No new experiments or performance claims. Prior full-dataset exploration limits test independence; PageValues leakage remains unproven. Numerical scaling, unified preprocessing and classifier training remain pending in the reviewed scripts. Full slide-level source and visual audit remains outstanding.
