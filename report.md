# Project 7 report: flagging high-risk loan applications

## 1. The decision, and who acts on it

Lending Club's underwriting team can only manually review a limited number of applications a day. This model scores each new application, before it has been graded, by how likely it is to end up in the high-risk grades D to G. The team reviews applications from the top of that ranked list down, as far as capacity allows; the rest go through the automated fast track. The underwriting manager decides how deep to go each day, and the underwriters act on each flag. A missed high-risk applicant costs about $600 in expected extra losses; a needless review costs about $90 in staff time and lost customers (justified in Project 6). This paragraph was written before any code.

## 2. The data

10,000 funded Lending Club loans (OpenIntro, via Rdatasets), January to March 2018. Label: grade D to G. Grade, sub-grade and the interest rate are excluded, along with the other leaky columns Project 4 identified; the Project 4 pipeline is reused unchanged.

| Item | Finding |
|---|---|
| Base rate | 18.5% high-risk (Jan 18.2%, Feb 18.9%, Mar 18.5%) |
| Missing values | Real, in 10 columns: joint-application fields 85% (individual applications), months since 90-day late 77% and since last delinquency 57% (never happened), last credit inquiry 13%, employment title and length 8%, 120-day past-due count 3%, debt-to-income 0.2% |
| Duplicates | 0 exact duplicate rows |
| Groups | No borrower ID; no two rows share the same applicant profile (job title, state, income, earliest credit line, credit limit), so rows are treated as independent borrowers |
| Time | Yes: issue month. The test set is March (3,617 loans); training is January and February (6,383) |

## 3. The metric

**Primary: average precision (AP).** The team works down a ranked list until capacity runs out, and since a miss costs about 6.7 times a needless review, what matters is how densely high-risk applicants are packed at the top of the list at every possible cut-off, which is what AP averages. A fixed-threshold score like F1 assumes a cut-off the team does not use, and ROC-AUC mostly measures how the 81% low-risk applications are ordered among themselves, which nobody acts on.

**Baseline:** the base rate, 0.185 (what any model with no information scores).

**Secondary metrics:**
- ROC-AUC (baseline 0.5): ranking over the whole list, a check that AP is not driven by a few top cases.
- Log-loss (baseline 0.479 for predicting the base rate; 0.693 for a coin flip): whether the probabilities can be trusted when a cut-off is set from them.
- Expected cost per 1,000 applications at the chosen threshold (baseline: review nobody, about $111,000): the decision in dollars.
- Recall and hit rate at fixed review budgets (the capacity table): the same in the manager's units.

## 4. The search

Two families, each with 25 random candidates and 5-fold stratified cross-validation on January and February only, with the whole pipeline refitted in every fold. Logistic regression: C from a log-uniform range of 1e-4 to 100. Gradient boosting: learning rate (log-uniform, 0.01 to 0.3), L2 penalty (log-uniform, 1e-4 to 10), number of trees, leaf size and leaf count. Preprocessing hyperparameter in both: median or mean imputation for the two numeric blocks with real missing values.

| | Best CV AP | Fold sd | ROC-AUC | Log-loss |
|---|---|---|---|---|
| Logistic regression (C = 0.19) | 0.492 | 0.017 | 0.789 | 0.392 |
| Gradient boosting | 0.515 | 0.020 | 0.818 | 0.374 |

- Six configurations are within one standard error (0.009) of the best, all of them boosting.
- The imputation choice made no difference: the best configuration with each option is within 0.005 AP in both families.
- **Distinguishable? Only just.** The gap (0.023) is 1.05 times the fold standard deviation, so on that measure alone I could not call a winner. Because both searches used the same folds, a paired comparison is possible, and it is sharper: boosting wins in all 5 folds, and the paired difference is 0.023 with a standard error of 0.006. I chose boosting as a small, consistent improvement, not a clear win. If each flag had to be explained, the logistic model would be a defensible choice at little cost.

## 5. The result

| | Baseline | CV (Jan to Feb) | Test (March, scored once) |
|---|---|---|---|
| AP (primary) | 0.185 | 0.515 ± 0.020 | 0.508 |
| ROC-AUC | 0.5 | 0.818 | 0.808 |
| Log-loss | 0.479 | 0.374 | 0.379 |

**Gap:** test minus CV is -0.007, which is 0.37 fold standard deviations. That is within normal fold-to-fold noise, so the CV estimate was honest and moving forward one month cost nothing measurable.

**Operating point:** threshold 0.12, chosen from out-of-fold cost on the training months (the cost formula gives 0.13; out-of-fold calibration error 0.009). On the March test set:

| | Fast track | Reviewed |
|---|---|---|
| Actually low-risk | 1,729 | 1,220 |
| Actually high-risk | 103 | 565 |

That is about 490 reviews per 1,000 applications, catching 85% of high-risk applicants with one review in three finding one. Expected cost is about $47,400 per 1,000 applications, against about $110,800 if nobody is reviewed.

**Capacity table** (March, per 1,000 applications, 185 of which are high-risk):

| Reviews | High-risk found | Reviews wasted | Share caught | Expected cost |
|---|---|---|---|---|
| 50 | 33 | 17 | 18% | $92,800 |
| 100 | 58 | 42 | 31% | $79,800 |
| 200 | 97 | 103 | 53% | $61,700 |
| 300 | 126 | 174 | 68% | $51,200 |
| 400 | 144 | 256 | 78% | $47,200 |
| 500 | 157 | 343 | 85% | $47,600 |

Beyond about 400 reviews per 1,000, extra capacity buys almost nothing.

## 6. The five checks, and what would change the conclusion

| Check | Result |
|---|---|
| 1. Baselines | Every dummy strategy scores AP 0.185. The model is 2.8 times that, 17 fold standard deviations clear |
| 2. Single feature | Best is loan term, AP 0.260, only 23% of the lift. It is genuine, not a leak: the borrower chooses it before grading, it separates imperfectly (32.5% against 12.5% high-risk), and dropping it leaves 0.443. Income verification, the runner-up, may partly record Lending Club's own risk view, but dropping it costs only 0.023 |
| 3. Split stability | Five 80/20 splits of the training months: 0.502 ± 0.036. CV is 0.37 and test 0.16 standard deviations from that mean: typical, not lucky |
| 4. Shuffled labels | The whole procedure (both searches) on permuted labels reaches 0.210 at best. That is slightly above the random-ranking level of 0.189, but 20 other permutations average 0.192 (max 0.210), so it is chance, not a leak. The real labels give 0.515 |
| 5. Groups and time | Time split (test = March), stratified folds inside. No groups exist. January to February forward scores 0.495, exactly the same as a random split of the same size (0.495 ± 0.022), so there was no drift in this window |

The inconvenient finding was check 4's first reading (0.210, above my expected null). It took a second experiment to show it was one permutation's luck. One more smaller point: income verification may not be a clean pre-decision feature.

**The assumption that would invalidate everything: that the loans the model learned from look like the applications it will score.** Every row here is a loan Lending Club approved and funded. In use, the model would score every incoming application, including the ones Lending Club turns down. Those were filtered out before this data was collected, and they are probably riskier and different in kind. If so, the ranking, the 0.51 AP and the capacity table all describe a cleaner population than the real queue. For example, the team might see far more high-risk flags than the table predicts, and with a lower hit rate.

**How to test it:**
- Score a month of all incoming applications, approved and declined, and compare the score distribution and the share flagged with the training data.
- Have underwriters label a random sample of declined applications to measure the hit rate directly.
- Once live, track each month's actual hit rate of reviews against the capacity table. If, at 200 reviews per 1,000 applications, well under the 49% here turn out to be high-risk (say below 40%, beyond the split-to-split noise seen in check 3), the assumption has failed.

Two smaller assumptions would shift the numbers without overturning them: that income verification happens before grading (worth at most 0.023 AP), and that three months of data say anything about drift over a year.
