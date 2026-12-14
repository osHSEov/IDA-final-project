# Presentation script: Detecting fraudulent card transactions under a fixed review budget

**Slot:** 15 minutes of talk, then 5 minutes of questions. The script is about 1,800 spoken words: roughly **14 minutes** at a calm 130 words per minute. That leaves a short buffer.
**Deck:** `fraud_presentation_course.pdf`. Slide numbers below are the ones in the slide footer.
**Notation:** *[italic brackets]* are stage directions, not things to say.

| # | Slide | Time | Cumulative |
|---|---|---|---|
| — | Title | 0:20 | 0:20 |
| 1 | The question | 1:00 | 1:20 |
| 2 | Data | 0:45 | 2:05 |
| 3 | Study design | 0:55 | 3:00 |
| 4 | EDA: rates | 0:55 | 3:55 |
| 5 | EDA: merchants and authentication | 0:40 | 4:35 |
| 6 | Preparing the data | 0:45 | 5:20 |
| 7 | Linear dimension (PCA) | 1:05 | 6:25 |
| 8 | One-attribute classifiers | 0:45 | 7:10 |
| 9 | Feature selection | 1:10 | 8:20 |
| 10 | Tuning | 0:35 | 8:55 |
| 11 | Eight classifiers | 1:05 | 10:00 |
| 12 | Holdout test | 0:55 | 10:55 |
| 13 | What 1% buys | 0:55 | 11:50 |
| 14 | What the model relies on | 0:35 | 12:25 |
| 15 | How the signals act | 0:30 | 12:55 |
| 16 | Recommendation | 0:55 | 13:50 |
| — | Thank you | 0:05 | 13:55 |

**If several people present**, natural hand-over points are after slide 3 (setup → data), after slide 8 (data → selection and models) and after slide 13 (results → interpretation and recommendation). Each hand-over costs about 5 seconds.

---

### Title slide (0:20)

Good morning. Our project is about detecting card fraud, framed as a question a bank actually faces.

---

### Slide 1 — The question: who should the fraud team look at first? (1:00)

A bank processes huge numbers of card payments, and it cannot check every one by hand. A fraud team has a **fixed review capacity**: only so many payments a day.

So the useful question is not just "is this payment fraud?". It is **"which payments should a person look at first?"** A model that ranks payments by risk helps in two ways. It **cuts cost**, because analysts spend their time where fraud is likely. And it **raises quality**, because more fraud is caught with the same staff.

Formally this is binary classification, fraud versus legitimate. Our project question was: *if analysts can review only one percent of transactions, what share of the fraud can a model bring to them?*

*[Point to the numbers on the right.]* Here is the answer up front, measured on data the model never saw: **38.5 percent of all fraud** sits in the top one percent. That is **39 times better than random review**, and almost two out of three reviews hit real fraud. 

---

### Slide 2 — Data: 700k transactions, 24 attributes, 1.7% fraud (0:45)

The data come from Kaggle's *Predicting Credit Card Fraud* competition: almost **700,000 labelled transactions**, synthetic but realistic. There are 24 attributes of five types: continuous ones like the amount, counts like CVV retries, two cyclic ones (hour and weekday), five nominal ones like merchant category, and six binary warning flags.

The data are clean: **no missing values, no duplicates**. The real difficulty is **imbalance**: only **1.67 percent** of transactions are fraud. A model that calls everything legitimate is 98.3 percent accurate and catches nothing. So, following Lecture 5, we **do not use accuracy**. We report recall and precision at the one-percent budget, balanced accuracy, F1, and ROC AUC for overall ranking quality.

---

### Slide 3 — Study design (0:55)

Before looking at the data, we set up the testing protocol from Lecture 6.

We put **20 percent aside as a holdout**, about 140,000 transactions, stratified by the label. We used it **once**, at the very end. Everything else (exploration, feature selection, tuning, model comparison) happens on the other 80 percent, with **five-fold stratified cross-validation**. Every model uses **the same five folds**, so the scores are *paired*, and we can compare models with a paired t-test, as in Lecture 3.

*[Point to the right column.]* We also checked that the parts are homogeneous: Kolmogorov–Smirnov tests for continuous attributes and chi-square tests for the others, with Holm correction for 24 tests. No attribute differs significantly, either between development and holdout or between the labelled file and the competition file.

---

### Slide 4 — EDA: risk rises steeply (0:55)

Now the exploration. Each bar is the fraud rate for one value, with 95 percent confidence intervals. The dashed line is the overall rate.

*[Top left.]* **CVV retries** is the sharpest signal: under one percent fraud with no retry, about nine percent with one, over forty percent with two.
*[Top middle, top right, bottom left.]* Transactions in the last 24 hours, prior disputes and customer age all raise risk **steadily and monotonically**. That already hints that simple additive models could work well.
*[Bottom middle.]* Hour of day shows nothing: every hour sits on the overall rate.
*[Bottom right.]* The last panel is a feature **we created**: the **number of red flags** raised at once. Risk climbs from under one percent with no flags to over fifty percent with three. This is how fraud analysts reason: one anomaly is common, several together are suspicious.

---

### Slide 5 — EDA: merchants and authentication (0:40)

For the nominal attributes: **merchant category** matters a lot. Gift cards, crypto exchanges and gaming have four to seven times the base rate. **Authentication** matters too: payments with no authentication have about four times the rate, and biometric authentication is the safest.

In contrast, **card type, channel and device type are flat**: every level sits at the overall rate.

We also checked correlations. The attributes are **nearly uncorrelated**, the largest being 0.61, between velocity and recent transaction count. So each attribute carries mostly its own information. This matters on the next slides.

---

### Slide 6 — Preparing the data (0:45)

Every transformation here has a reason from the exploration. **Amounts, balances and time gaps** are heavily skewed (skewness up to 14), so we take a log. Numeric attributes are standardised for kNN, SVM and regularisation. **Hour and weekday** are put on a circle with sine and cosine, as in Practical 7, so that 11 p.m. and 1 a.m. are neighbours. Nominal attributes are one-hot encoded. And we add the **red-flag count**.

All of this sits **inside the cross-validation pipeline**, so nothing leaks from validation data. **Imbalance** is handled at the decision rule, through the review budget, not by resampling. We checked: class weights do not change ranking quality.

---

### Slide 7 — Linear dimension: the three PCA rules disagree (1:05)

The course asks for the linear dimension by three rules. We computed the eigenvalues of the correlation matrix of 51 encoded columns, dropping one level per nominal attribute to avoid exact duplicates.

*[Point to the table.]* The rules disagree strongly. **Kaiser keeps 31** components. **Broken stick keeps zero**. **Condition number keeps 47**.

This is not a bug. The attributes are nearly uncorrelated, so the spectrum is **almost flat** *[point to the scree plot]*. No direction explains more than a randomly broken stick would, which is why broken stick keeps nothing. And no direction is nearly degenerate, which is why the condition-number rule keeps almost everything.

*[Right panel.]* The projection on the first two components shows fraud spread through the whole cloud: **directions of high variance are not directions of fraud**. When we trained logistic regression on the Kaiser components, it lost accuracy significantly. So PCA gives no useful compression here, and **we reduce dimension by selecting attributes** instead.

---

### Slide 8 — One-attribute classifiers (0:45)

How much can each attribute do alone? For each one we built the simplest classifier: a smoothed fraud rate per value, with a threshold chosen on the training folds.

The best original attribute is **merchant risk score**, with an AUC of 0.749. Our **red-flag count ties with it**, and it gives the best single decision rule. But even the best balanced accuracy is only **0.73**, so **no single attribute is enough**. They have to be combined. And **nine attributes are at chance level**: hour, weekday, device, channel, card type and a few more.

---

### Slide 9 — Robust feature selection (1:10)

Every selection method has blind spots, so we used **four methods from different families** and let them vote.

**A** is a chi-square filter, repeated on all five folds. **B** is lasso with **stability selection**: L1 logistic regression refitted on 50 random half-samples. **C** is **forward selection** from Lecture 4, with a one-standard-error stopping rule. *[Left plot: the curve flattens after about eight attributes.]* **D** is permutation importance of gradient boosting, which also catches non-linear effects.

*[Right plot.]* The votes rank the attributes. But where should we cut? Here we used **Lecture 4's stopping rule literally**: stop when adding attributes no longer changes accuracy **significantly**. Keeping only attributes with three or four votes, six or nine attributes, loses accuracy significantly. Keeping attributes with **at least two votes, 15 of 25**, is **not** significantly worse, for either a linear or a tree model.

The ten dropped attributes are exactly the ones the exploration called useless.

---

### Slide 10 — Tuning (0:35)

We tuned each model's complexity on a 150,000-row sample with three-fold cross-validation: validation curves for single parameters and a randomised search for boosting, as in Practical 16.

*[Top middle.]* The decision tree shows the **textbook overfitting** picture from Practical 8: training AUC keeps rising with depth, while validation AUC peaks around depth 8 and then falls. kNN needs a very large neighbourhood, about 800, to estimate a 1.7 percent probability at all.

---

### Slide 11 — Eight classifiers on the same paired folds (1:05)

Eight classifiers covering the whole course, all tuned, on the same folds and the 15 selected attributes.

**Gradient boosting ranks best**, with an AUC of 0.946, and its lead is **significant against every other model**. We used the corrected paired t-test, because cross-validation folds share training data and the plain t-test is over-confident.

The interesting finding is the runner-up: **logistic regression and the linear SVM** are just behind, at 0.942. Linear models come this close because the attributes act **largely additively** on the log-odds of fraud, as the monotone patterns in the exploration suggested.

The weaker models each fail for a reason from the course. For example, LDA assumes Gaussian classes, and naive Bayes is last because its independence assumption double-counts correlated evidence.

One more thing: **at the one-percent budget**, boosting's recall lead over logistic regression is **not significant**. Keep that in mind for the next slide.

---

### Slide 12 — One test on the holdout (0:55)

Now the one test on the holdout, for the two finalists, with bootstrap confidence intervals and a **paired** bootstrap for their difference.

The holdout confirms cross-validation almost exactly. **Over the whole ranking, boosting is significantly better**: an AUC of 0.9445 against 0.9404, and the difference interval is well away from zero.

**At the one-percent budget, though, the two are statistically indistinguishable.** The recall difference is a tenth of a percentage point, with an interval that covers zero. McNemar's test on their review decisions gives p = 0.81. The extra quality of boosting lies further down the ranking. That matters if the budget grows, not at exactly one percent.

---

### Slide 13 — What a 1% review budget buys (0:55)

What does this mean in practice? *[Middle panel.]* Of 140,000 holdout payments, the top one percent is **1,399 reviews**. They contain **901 of the 2,338 frauds**. Random review would find about **23**. The price is 498 legitimate payments reviewed: analyst time and some customer friction.

*[Left panel.]* Fraudulent payments are somewhat larger, so these reviews cover **42 percent of all fraud money**, more than the share of cases.

*[Right panel.]* Finally, an illustrative cost model: each caught fraud saves its amount, and each review has a fixed cost. At 10 dollars per review the most profitable budget is about **3 percent** of transactions, and at 5 dollars about **6 percent**. So a one-percent budget is **conservative**.

---

### Slide 14 — What does the model rely on? (0:35)

*[Left.]* Permutation importance on the holdout shows that the model relies on **exactly what the exploration found**: merchant risk, velocity, the red-flag count, CVV retries, authentication and customer age. These carry almost all the accuracy.
*[Right.]* The logistic-regression odds ratios tell the same story in a form an analyst can audit, line by line.

---

### Slide 15 — How do the main signals act? (0:30)

Partial dependence, the orange line, shows that risk rises **monotonically** with every main signal: plausible, nothing surprising.

The blue ICE curves for individual payments **fan out**. The same increase in, say, red flags matters far more for some payments than for others. These are **interactions**, and they are exactly what boosting can capture and an additive model cannot.

---

### Slide 16 — Recommendation (0:55)

Our recommendation: rank payments with **gradient boosting on the 15 selected attributes**, and use the **review budget as the decision rule**. At one percent it brings **38.5 percent of the fraud and 42 percent of the fraud money** to the analysts, 39 times better than random. It is the best ranker in cross-validation and on the holdout, so it stays the right choice if the budget grows.

At exactly one percent, **logistic regression catches statistically the same fraud**. Where every decision has to be explained to analysts, customers or a regulator, it is an equally valid and fully transparent choice.

*[Right column.]* The limitations: the data are synthetic, with no customer IDs or timestamps, so we could not test new customers or drift over time. Before live use, the model needs validation on later real data and monitoring. And we **deliberately avoided competition tricks** that exploit how the synthetic data were generated. Every step here is a course method that would transfer to real transactions.

---

### Thank you (0:05)

Thank you. We're happy to take questions.

---

## Preparing for questions

Short, honest answers to the questions most likely to come up. Backup slides 17–18 hold the full tables.

**"Broken stick gives zero. Isn't that a mistake?"**
No. Normalised, the largest eigenvalue is below the expected length of the longest piece of a randomly broken stick, so by that rule no component is informative. It reflects nearly uncorrelated attributes and a flat spectrum. The two other encodings in the report give zero as well, while Kaiser and the condition number change, which is the encoding sensitivity the lecture warns about.

**"The lecture says ROC AUC is not a measure of one classifier. Why use it?"**
We agree. That is why the decision is judged by recall and precision at the one-percent budget, and by balanced accuracy and F1 at a fixed threshold. We use AUC only to compare model families on ranking quality, which is also the competition metric.

**"Why not resample, e.g. SMOTE, for the imbalance?"**
Resampling distorts predicted probabilities, and ranking is what we need. We tested class weights for logistic regression: AUC 0.9434 without and 0.9427 with, not a significant difference. The imbalance is handled where it matters, in the decision rule.

**"Why the corrected t-test?"**
Five-fold cross-validation reuses most training data across folds, so fold scores are correlated, and the plain paired t-test understates the variance. The Nadeau–Bengio correction inflates the variance accordingly. We report both in the report.

**"Your engineered feature: does it add anything?"**
For logistic regression, no. It is a sum of the six flags, so a linear model already contains it. Its value is compression: one attribute instead of six, which lets selection drop most individual flags. Its fraud rate is also almost exactly linear in log-odds, which helps explain why additive models do so well.

**"If logistic regression is as good at 1%, why recommend boosting?"**
It ranks significantly better over the whole list (AUC and AP on cross-validation *and* on the holdout), and the cost analysis suggests the best budget is a few percent, where that extra ranking quality starts to matter. If explainability is the priority, logistic regression costs nothing measurable at one percent, and we say so explicitly.

**"Did you tune on the data you then compared on?"**
Tuning used a 150,000-row sample of the development set, so the cross-validation comparison is slightly optimistic for all models equally. The holdout was never touched before the final test, and its results match cross-validation closely.

**"Why is naive Bayes so poor at the top of the ranking?"**
Its independence assumption double-counts correlated evidence, for example velocity and recent transaction count, so its probabilities saturate at 0 or 1. We rank by its log-odds to avoid artificial ties, and it is still clearly last.

**"Why fit kNN on a subsample?"**
Prediction cost grows with the training size. kNN on 50,000 rows per fold is already behind the linear models, and with about 40 dimensions it suffers from distance concentration (Topic 2), so more data would not change the ranking of methods.

**"Would this work on real data?"**
The methods would, which is why we avoided synthetic-data tricks. The numbers would not transfer directly: real data need validation on later periods and new customers, because fraud patterns drift as fraudsters adapt.
