# Complete Research Presentation — Master Speech

Consolidated from the six reviewed phase speeches. Slide headings are cues, not spoken text. Personal rehearsal and projection checks remain pending. Full presentation duration is unspecified.

Estimated spoken words: 2454. At 120–140 words/minute, approximately 18–21 minutes before extended pauses and questions. Allow additional time for figures.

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

This figure summarizes four percentiles for each group. The shaded box runs from the twenty-fifth to the seventy-fifth percentile. The line inside marks the median, and the separate dot marks the ninety-fifth percentile.

Notice that purchasing sessions have higher values at all four reported percentiles. For example, roughly three quarters of purchasing sessions recorded 57 visits or fewer, compared with 35 for non-purchasing sessions. The box is also wider: the interquartile range, or IQR, is 42 visits for purchasing sessions and 29 for non-purchasing sessions.

This tells us that the central part of the purchase distribution is more spread out in page-count units.

To examine the overall shape, I created histograms for both groups.

## Slide 14 — Product-Page Visits: Original Histogram

The left histogram shows non-purchasing sessions, and the right shows purchasing sessions. Both have a concentration of observations at lower page counts and long right tails. This is consistent with the differences between the means and medians.

But I noticed a problem with comparing the two panels. There are 10,422 non-purchasing sessions and only 1,908 purchasing sessions. Also, the two histograms use different bin widths, even though each contains forty bins.

I therefore needed a common set of intervals and a comparable frequency scale.

## Slide 15 — Product-Page Visits: Normalized Histogram

In this revised histogram, both groups use the same ten-visit intervals. Each bar shows the percentage of its own outcome group that falls within that interval.

Low page counts are more common among non-purchasing sessions, while purchasing sessions have higher percentages in several moderate and higher intervals. But there is substantial overlap, so this feature alone does not perfectly separate the outcomes.

Notice that the displayed range ends at 210 visits. Higher counts are not shown, but they remain in the dataset and in the percentage denominators.

These exploratory findings help identify features worth investigating, but they do not establish predictive performance. I then created a stratified train-test split to structure the subsequent evaluation. However, I had already explored the full dataset, and that remains a limitation.

## Slide 16 — Training and Testing Split

I reserved eighty percent of the sessions for training and twenty percent for testing. That gives us 9,864 training sessions and 2,466 test sessions.

Notice that the purchase proportion is about 15.5 percent in both sets. This is the purpose of stratification: it preserves the class proportions rather than balancing the classes.

I will use the training set to fit preprocessing and validate models, reserving the test set for final evaluation. As mentioned earlier, the full dataset has already been explored, which limits the independence of that evaluation.

A split alone cannot prevent leakage. I also needed to investigate what individual features represent, especially PageValues.

## Slide 17 — Understanding PageValues

Page Value is a web analytics metric that assigns monetary value to pages associated with conversions. It is not the amount spent by an individual visitor.

Consider this hypothetical example. Three sessions view the same product page. Two end in purchases of one hundred dollars each after viewing the page, and the third ends without a purchase. With two hundred dollars in attributed revenue, three eligible unique pageviews and no additional goal value, the Page Value is about sixty-seven dollars.

This illustrates the concept, but we do not know the dataset's exact calculation.

Could the recorded feature contain information from the purchase we want to predict?

## Slide 18 — Potential Data Leakage

I examined that question by comparing PageValues across the two outcome groups. A nonzero value appeared in about eleven percent of non-purchasing sessions, compared with eighty-one percent of purchasing sessions. The correlation with Revenue was about zero point four nine.

These results show an association, not proof of leakage. The feature may reflect valid historical information, or it may include information from the current transaction. This analysis also used the full dataset after the split.

I therefore plan to compare models with all seventeen raw features and with sixteen, excluding PageValues. Both configurations will use the same training cross-validation folds and evaluation metrics. This will measure its influence on performance, but cannot by itself establish leakage.

That comparison is still pending. Meanwhile, I began preparing the features through categorical encoding.

## Slide 19 — Categorical Encoding

Some of our inputs, such as browser identifiers, are stored as numbers but represent categories rather than quantities. To represent these categories without introducing an artificial ranking, I used one-hot encoding.

Consider this illustrative example. A new visitor is represented by one in the New column and zero in the other two. A returning visitor activates a different column. Each indicator describes category membership, not whether a purchase occurred.

I learned the category mapping from the training set and applied it unchanged to the test set. If an unseen category appears, its corresponding block contains only zeros.

I applied this method to six categorical features. Let us look at the actual transformation results.

## Slide 20 — Transformation Results

The transformation matched our expected dimensions. Six categorical inputs became sixty-three indicator columns, while the number of sessions stayed unchanged: 9,864 for training and 2,466 for testing.

These are the actual encoded blocks, not the complete model inputs. The next step is to combine them with ten numerical features and one Weekend indicator. If we retain all original inputs, we expect seventy-four columns in total.

That combined representation is still planned. Numerical scaling and classifier training also remain pending, so these results demonstrate successful encoding, not predictive performance.

With that distinction in mind, let me summarize what we have achieved and what remains.

## Slide 21 — Current Progress

At this stage, my research has established the data foundation for purchase prediction and identified several important methodological challenges.

The exploratory analysis revealed class imbalance and differences in visitor behavior. I also investigated PageValues, whose suitability for prediction still requires further examination.

On the implementation side, I created a stratified training and testing split and successfully transformed six categorical features into sixty-three indicator columns.

However, the complete preprocessing pipeline and classifier training remain unfinished. Therefore, these achievements demonstrate research progress rather than predictive performance.

These findings and limitations define the next stage of my research.

## Slide 22 — Conclusion and Future Work

The next stage of my research is to move from understanding the dataset to developing and evaluating predictive models.

First, I will establish which features are available at the intended prediction time, especially PageValues. Then I will complete preprocessing and compare classifiers against a simple baseline using training-only validation.

Because the dataset is imbalanced, I will report precision, recall and F1 alongside accuracy. Comparing models with and without PageValues will help assess its predictive contribution, but cannot by itself establish leakage.

I will reserve the test partition for final evaluation, while acknowledging that earlier exploration included those observations.

In conclusion, this research has established a foundation for purchase prediction, not yet a validated predictor.

Thank you for your attention. I welcome your questions.

## Source phase speeches

- [Phase_01_Introduction_Speech.md](Phase_01_Introduction_Speech.md)
- [Phase_02_Dataset_Understanding_Speech.md](Phase_02_Dataset_Understanding_Speech.md)
- [Phase_03_Exploratory_Data_Analysis_Speech.md](Phase_03_Exploratory_Data_Analysis_Speech.md)
- [Phase_04_Critical_Research_Investigation_Speech.md](Phase_04_Critical_Research_Investigation_Speech.md)
- [Phase_05_Data_Preparation_Speech.md](Phase_05_Data_Preparation_Speech.md)
- [Phase_06_Conclusion_and_Future_Work_Speech.md](Phase_06_Conclusion_and_Future_Work_Speech.md)

## Review boundaries

No new experiments or performance claims. Prior full-dataset exploration limits test independence; PageValues leakage remains unproven. Numerical scaling, unified preprocessing and classifier training remain pending in the reviewed scripts. Full slide-level source and visual audit remains outstanding.
