# Detecting fraudulent card transactions under a fixed review budget

Final project for the course **Intelligent Data Analysis** (2026).

**Question.** If a fraud team can manually review only 1% of all card transactions, how much of the fraud can a data-mining model put in front of it?

**Answer.** On an untouched holdout of 140k transactions, the recommended model (gradient boosting on 15 selected attributes) places **38.5% of all fraud** (and 42% of the fraud money) in the top 1% of its ranking. That is **39× better than random review**, with a precision of 64%. At this budget, logistic regression catches statistically the same fraud and is a fully transparent alternative.

## Contents

| File | What it is |
|---|---|
| [`fraud_report_course.pdf`](fraud_report_course.pdf) | Written report (13 pages): problem, data preparation, EDA, PCA dimension, one-attribute classifiers, feature selection, model comparison, holdout evaluation, recommendation |
| [`fraud_presentation_course.pdf`](fraud_presentation_course.pdf) | Slides for the 15-minute presentation (16 slides plus 2 backup) |
| [`speech.md`](speech.md) | Speaker script for the slides, with timings and prepared answers to likely questions |
| [`fraud_detection_course_project.ipynb`](fraud_detection_course_project.ipynb) | The full analysis. Every number, table and figure in the report and slides comes from it. Saved with outputs, so it can be read without running |

## Methods at a glance

- **Study design:** a stratified 20% holdout used once. On the remaining 80%, 5-fold stratified cross-validation with the same folds for every model. KS and χ² homogeneity tests with Holm correction.
- **EDA:** class-conditional distributions, fraud rates with Wilson intervals, Spearman correlations, Mann–Whitney and χ² tests with effect sizes.
- **Preparation:** log transform of skewed attributes, cyclic encoding of hour and weekday, one-hot encoding, and one domain feature (the number of simultaneous red flags). All fitted inside the cross-validation pipeline.
- **Linear dimension:** Kaiser, broken-stick and condition-number (constant 10) rules, plus a test of whether PCA compression costs accuracy.
- **One-attribute classifiers:** ROC AUC, sensitivity, specificity and balanced accuracy for each attribute.
- **Feature selection:** four methods vote (repeated χ² filter, L1 stability selection, sequential forward selection, permutation importance). The cut-off is chosen by a significance-based stopping rule.
- **Models compared:** naive Bayes, LDA, logistic regression, linear SVM, kNN, decision tree, random forest and gradient boosting, each tuned.
- **Significance:** paired and Nadeau–Bengio corrected t-tests on folds; paired bootstrap and McNemar's test on the holdout.
- **Interpretation:** permutation importance, partial dependence and ICE curves, odds ratios, a gains curve and an illustrative cost analysis.

## Reproducing the results

1. **Environment** (Python 3.12+):
   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. **Data.** The data are not included in this repository. Download `train.csv` and `test.csv` from the [Kaggle competition page](https://www.kaggle.com/competitions/playground-series-s6e11/data) (you must accept the competition rules) into this folder:
   ```bash
   kaggle competitions download -c playground-series-s6e11 && unzip playground-series-s6e11.zip
   ```
   On Kaggle itself, attach the competition data to the notebook; it finds the files automatically.
3. **Run.**
   ```bash
   jupyter nbconvert --to notebook --execute --inplace fraud_detection_course_project.ipynb
   ```
   A full run takes about 15–40 minutes on a laptop CPU, depending on the number of cores. For a quick smoke test on a 60k-row sample (about 2 minutes), set `QUICK_RUN=1` in the environment first. Random seeds are fixed, and repeated full runs give identical numbers.

Running the notebook creates `figures/`, `results/` (CSV tables and `metrics.json`) and `submission_course.csv`. These are regenerated outputs and are ignored by git.

## Data source

Kaggle Playground Series S6E11, *Predicting Credit Card Fraud*: 699,960 labelled and 299,984 unlabelled synthetic transactions with 24 attributes, of which 1.67% are fraudulent. The data are subject to the competition's terms and are not redistributed here.

## Authors

- Oleg Evtushenko
- Artem Mitin
- Artem Oskin
- Karim Sadykov
