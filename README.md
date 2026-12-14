# Predicting Boston Marathon Slowdowns

We compared regression models that use only first-half information to predict how much each Boston Marathon runner slows down in the second half, to give runners, coaches and race organizers a fade warning at halfway.

[![Slides](https://img.shields.io/badge/Slides-PDF-red?logo=adobeacrobatreader)](slides/boston-marathon-slides.pdf) [![Notebook](https://img.shields.io/badge/Notebook-PDF-blue?logo=jupyter)](docs/boston-marathon-notebook.pdf)

---

## Executive Summary

**A gradient boosting model can predict a Boston Marathon runner's second-half slowdown from first-half information alone, but only partly: it beats the typical-slowdown guess, and it is least accurate for the slowest runners.**

| **6.55 min** | **26%** | **1.11** |
|:---|:---|:---|
| Average finish-time error on the test set, against 8.89 min for guessing the typical slowdown | More accurate than that guess | Median slowdown ratio: the second half usually takes about 11% longer |

- **Pacing:** Runners who are already slower at the half than at the start (`pace_trend_half`) slow down the most later. Both feature selection and the random forest rank it first.
- **Simple is enough:** 8 of 16 features predict as well as all 16, and combining models (voting, stacking) did not beat gradient boosting alone.

---

## Data Structure Overview

Using [Kaggle](https://www.kaggle.com/datasets/rojour/boston-results) finisher results from the 2015 to 2017 Boston Marathons, we built first-half race features to predict how much each runner slows down in the second half.

![Machine learning process: EDA, feature engineering, building pipelines, feature selection, model selection, tuning](docs/images/data-pipeline.png)

*Figure 1. Our machine learning process, from EDA to tuning.*

---

## Key Insights

### 1. Gradient boosting has the lowest error

Gradient boosting predicts finish time to within 6.55 minutes on the test set, close to its 6.49 minutes in cross-validation, so it is not overfitting. Tuned KNN is next at 6.82 minutes.

![Finish-time error by model, cross-validation and test set](docs/images/model-comparison.png)

*Figure 2. Average finish-time error by model, in cross-validation and on the test set.*

### 2. Slowing down before the half is the strongest signal

The random forest ranks `pace_trend_half` first by a wide margin, ahead of uneven pacing (`pace_std_half`) and starting too fast (`out_too_fast`). Where the runner lives (`local`, `international`) matters least.

![Random forest feature importances](docs/images/nb-rf-feature-importance.png)

*Figure 3. Random forest feature importances.*

### 3. Casual runners are the hardest to predict

Faster runners slow down less, so their second half is easier to predict. Casual runners slow down the most (1.21) and miss by 11.5 minutes on average, against 2.5 minutes for elite runners.

![Mean slowdown ratio and finish-time error by runner group](docs/images/error-by-runner-group.png)

*Figure 4. Mean slowdown ratio and gradient boosting's test error by runner group.*

---

## Caveats

- **Only the first half is visible.** Heat, cramps and the Newton hills come later, so the model pulls everyone toward the typical slowdown.
- **Repeat runners.** About 12.6% of runners ran more than one year, so the same person can appear in both training and test data, which may make the test score slightly better.
- **One race.** All runners ran Boston from 2015 to 2017, so we don't know how the model does on other courses.
- **The test set was used twice.** We tested tuned KNN first, then chose gradient boosting from cross-validation alone. The test scores match cross-validation closely.

---

## Team

Team 1: Sree Dandu, Tobey Fung, Alicia Mora, and Weiran Wang
