# Complete Research Presentation — Master Speech

**Status:** Deep scientific and editorial speech review completed for all 22 slides. Ready for personal rehearsal.

Consolidated from the six reviewed phase speeches. Slide headings are cues, not spoken text. Personal rehearsal and projection checks remain pending. Required presentation duration is unspecified.

Estimated word count: 2743 (whitespace-delimited text; spoken numbers and abbreviations may take longer). At 120–140 words/minute, approximately 20–23 minutes before extended pauses and questions. Allow additional time for figures.

## Slide 01 — Research Title

Hello, everyone.

Today, I will present the progress of my Data Mining research project, titled *Predicting Online Shopping Purchase Intention Using Machine Learning and Feature Selection*.

The central question is whether the information recorded during an online shopping session can help us predict its purchase outcome.

At this stage, my work focuses on understanding the data and establishing a reliable approach to modeling.

Let me begin by defining exactly what we want to predict.

## Slide 02 — Problem Definition

In this study, each observation represents one online shopping session, rather than necessarily a unique customer.

As the diagram shows, the proposed classifier receives session features such as product-page visits, browsing duration and visitor type. It predicts one of two outcomes: purchase or no purchase.

The recorded outcome is called Revenue. Despite its name, this variable indicates whether a purchase occurred, not how much money was spent. It is our target, not an input feature.

The known outcomes provide the labels for supervised learning. With two possible classes, this is a binary classification problem.

The term purchase intention in the title refers to this recorded outcome. Predicting a purchase before it occurs would require checking which features are available at that time.

This distinction helps define the objectives of my research.

## Slide 03 — Research Motivation and Objectives

My research is organized around three objectives.

First, I want to understand the data. I have examined how visitor characteristics and browsing behavior differ between purchasing and non-purchasing sessions.

Second, I want to investigate the features themselves. Feature selection means retaining a subset of the available inputs. I want to test whether fewer features can preserve or improve predictive performance. I also need to check whether those features would genuinely be available when a prediction is made.

Third, I want to evaluate the classifiers under consistent conditions. A useful model must generalize beyond its training data and identify purchasing sessions, not simply achieve high overall accuracy.

These objectives are informed by the machine learning literature.

## Slide 04 — Scientific Literature

I have selected three publications, each serving a different purpose in this research.

The first is Pedro Domingos's 2012 article, which I have already studied. One of its central lessons is that learning a model is not enough: we must evaluate whether it generalizes to new data. That principle also guides my approach to features and overfitting.

The second is a 2026 study by Zhen and colleagues. They examine feature selection and classifier performance, and propose an ensemble combining TabNet with K-nearest neighbors. I selected it because of its relevance to my planned model comparisons.

The third, by Wang and colleagues, studies learned feature representations for imbalanced purchase prediction. It provides a different perspective on representation and evaluation.

Both recent studies use the same UCI dataset as my project. Their detailed methods still need to be reviewed before I can make meaningful comparisons with my own future results.

With this foundation, let me show how I have organized the research.

## Slide 05 — Research Methodology

This roadmap separates the work I have completed from the experiments that are still planned.

I started by validating the dataset and understanding its features. I then explored shopping behavior, looking for patterns and questioning the limitations of my initial findings.

Next, I created a stratified training and testing split, investigated PageValues as a possible source of leakage, and completed one-hot encoding of six categorical features.

That is my current position. The categorical transformation is complete, but the full preprocessing pipeline and classifier training are not.

The planned stages are numerical scaling where appropriate, baseline model development, feature selection and comparative evaluation.

Earlier exploration involved the full dataset, so the later evaluation has a limitation that I will explain in more detail.

To understand these decisions, we need to start with the dataset itself.

## Slide 06 — Dataset Overview

For this research, I used the Online Shoppers Purchasing Intention Dataset from the UCI Machine Learning Repository.

I retrieved it programmatically in Python and inspected its dimensions, column names, target distribution and missing values.

The dataset contains 12,330 shopping sessions. As this diagram shows, I separate the seventeen input features, represented by X, from the target, represented by y. The target is Revenue, which indicates whether the session resulted in a purchase.

Together, these form a table with eighteen columns.

My initial checks found no missing values. That is a useful starting point, but it does not establish that all values are valid or that every feature is suitable for prediction.

I therefore examined what the input features actually represent.

## Slide 07 — Understanding Features

I organized the seventeen original inputs into three groups according to their meaning.

The first group contains ten numerical features, such as page counts, browsing durations and web analytics measures.

The second contains six categorical features, including visitor type, month and browser. Although some category labels are stored as integers, their numerical distances do not necessarily represent meaningful differences.

The final input is Weekend, which is already a binary indicator.

This distinction guides my preprocessing approach. Categorical features need an appropriate numerical representation, while the need for scaling numerical features depends on the classifier.

Revenue remains separate because it is the outcome we want to predict.

After understanding the inputs, I examined how frequently each target class occurs.

## Slide 08 — Class Imbalance

One of the first challenges I identified was the imbalance in the target variable.

As the chart shows, about 84.5 percent of sessions ended without a purchase, while only 15.5 percent ended with one.

Imagine predicting no purchase for every session. We would be correct in 10,422 out of 12,330 cases, giving us 84.5 percent accuracy. Yet we would miss all 1,908 purchasing sessions, so recall for the purchase class would be zero.

This is a calculated reference from the class distribution, not a result from a trained classifier.

High accuracy alone is therefore not enough. We also need to measure how well a model identifies purchasing sessions.

## Slide 09 — Evaluation Metrics

For that purpose, I will evaluate precision, recall and F1 alongside accuracy, treating purchase as the positive class.

Consider the hypothetical example on this slide. A classifier correctly identifies fifteen purchases, predicts ten additional purchases that do not occur, and misses five actual purchases.

Of the twenty-five sessions predicted to end in a purchase, fifteen actually ended in a purchase. That gives us sixty percent precision.

Of the twenty actual purchasing sessions, fifteen were identified. That gives us seventy-five percent recall.

F1 combines these two measures using their harmonic mean, giving approximately sixty-seven percent. It penalizes a low value of either measure.

These numbers are illustrative, not results from my project.

With the evaluation criteria established, I began exploring the actual behavior recorded in the dataset.

## Slide 10 — Visitor Behavior

My first question was whether sessions from returning visitors were more likely to end in a purchase than sessions from new visitors.

To investigate this, I divided the number of purchasing sessions in each visitor group by the total number of sessions in that group.

The result was interesting. New-visitor sessions had a purchase rate of 24.9 percent, compared with 13.9 percent for returning visitors.

Yet returning visitors contributed 1,470 purchasing sessions, compared with 422 for new visitors. Their group was much larger, which explains why the higher count and the lower rate can coexist.

The Other category contains only 85 sessions, so I interpret its rate cautiously.

Would the same pattern remain if I compared new and returning visitors within each month?

## Slide 11 — Monthly Purchase Patterns

I grouped the sessions by both month and visitor type, and calculated a separate purchase rate for each group.

New-visitor sessions had a higher observed purchase rate in nine of the ten months represented in the dataset.

The size of the difference varied. In May, the rates were about 27.6 percent for new visitors and 9.1 percent for returning visitors. In October, they were much closer: 22.6 and 20.5 percent.

February was the exception. However, there was only one new-visitor session that month, and it did not end in a purchase. A zero percent rate based on one session is very limited evidence.

The overall pattern is therefore visible across most represented months, but other factors could still explain the difference.

I then examined another behavioral feature: the number of product-page visits.

## Slide 12 — Descriptive Statistics: Mean, Median and Outliers

I wanted to know whether the number of product-page visits differs between purchasing and non-purchasing sessions.

The mean was about 48 visits for purchasing sessions, compared with 29 for non-purchasing sessions. However, the mean can be influenced by unusually large values.

So I also examined the median, which is less sensitive to extremes. The medians were 29 and 16 visits, respectively. Both measures show higher central values in purchasing sessions.

Interestingly, the largest individual count was 705 visits in a non-purchasing session, despite that group's lower mean.

In both groups, the mean exceeds the median. This is consistent with possible right skew, but it does not prove the shape of the distribution. Nor does an unusually high count automatically indicate an error.

To understand the distribution more fully, I needed to look beyond its central values.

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

Third, I will establish a majority-class baseline and compare classifiers and feature subsets using cross-validation within the training set.

Finally, I will assess performance using accuracy, precision, recall and F1. This includes testing whether feature selection can reduce the number of inputs without sacrificing performance, as well as the planned PageValues comparison. I will reserve the test set for evaluating the selected approach, while acknowledging that those observations were explored earlier.

The main lesson from this research is that reliable prediction requires more than choosing a powerful algorithm. It requires understanding the data, questioning the features, and evaluating the model under appropriate conditions.

Thank you for your attention. I welcome your questions.

## Source phase speeches

- [Phase_01_Introduction_Speech.md](Phase_01_Introduction_Speech.md)
- [Phase_02_Dataset_Understanding_Speech.md](Phase_02_Dataset_Understanding_Speech.md)
- [Phase_03_Exploratory_Data_Analysis_Speech.md](Phase_03_Exploratory_Data_Analysis_Speech.md)
- [Phase_04_Critical_Research_Investigation_Speech.md](Phase_04_Critical_Research_Investigation_Speech.md)
- [Phase_05_Data_Preparation_Speech.md](Phase_05_Data_Preparation_Speech.md)
- [Phase_06_Conclusion_and_Future_Work_Speech.md](Phase_06_Conclusion_and_Future_Work_Speech.md)

## Final whole-presentation speech review

All 22 scripts have received detailed scientific and editorial review in the batches 18–22, 13–17, 08–12, 03–07 and 01–02. The whole-presentation read-through checked progression, terminology, transitions, repeated explanations, research status, and the link between the opening objectives and conclusion. The final refinements clarified the task definition (Slides 01–02), improved the wording of the hypothetical metric examples (Slides 08–09), and explicitly restored formal feature selection in the proposed future work (Slide 22).

## Review boundaries

No new experiments or performance claims. Prior full-dataset exploration limits test independence; PageValues leakage remains unproven. Numerical scaling, unified preprocessing, formal feature-selection experiments and classifier training remain pending in the reviewed implementation. The existing literature review distinguishes studied and selected papers; a full methodology and benchmark audit of the two selected 2026 papers remains pending. Original PNG display checks for Slides 14–15, full rendered visual audit, classroom projection and personal rehearsal remain outstanding. This master is the detailed delivery version, not a time-constrained speech or an assembled PowerPoint. Presentation timing must be verified aloud after the required duration is confirmed.
