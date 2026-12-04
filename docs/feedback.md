---
hide:
  - navigation
---

<div class="usm-hero" markdown>
<div>
<h1>Grades and Feedback</h1>
<p>Your score on each project delivery, criterion by criterion, with what to improve for the next
one. Find your name and press <strong>Reveal</strong>.</p>
</div>
</div>

## Final grades

Your course grade is **0.40 × Checkpoint 1 + 0.60 × final delivery**. The final delivery is graded with the [final delivery rubric](projects.md#final-delivery-compare-decide-defend): four criteria on your notebook and the presentation (see *Final presentation* below). Press **Reveal** to see each criterion with its comments.

<details class="fb-card" markdown>
<summary><span class="fb-name">Pamina</span><span class="fb-btn">Reveal</span></summary>

<div class="fb-score"><span class="fb-score-num">85.8</span><span class="fb-score-den">/ 100 · course grade</span></div>

| Criterion | Weight | Score | In one line |
|---|---:|---:|---|
| Response to feedback and quality of the final pipeline | 15% | **85** | The big items from both rounds of feedback are done and logged. Four "if time allows" items and two small fixes were skipped. |
| Breadth and correctness of the methods applied | 25% | **78** | Five models on one `cv` object, all correct. The forest is untuned and LASSO is shown only at a weak C = 1, so the "fewer variables?" question stays open. |
| Honest comparison and model choice | 20% | **88** | Bootstrap intervals, paired differences and a switch from KNN to the logit for the right reasons. The test result is reported honestly but read as a generalisation failure rather than as noise. |
| Recommendation, quantified and with limitations | 20% | **82** | A clean break-even framework with sourced costs and effectiveness, and the value of extra data in euros. Nothing on *who* gets flagged, and avoided cost Y is never anchored. |
| Presentation and defence of your own code | 20% | **90** | Graded separately (oral presentation, see below). |

**Final delivery: 84,3** · **Course grade = 0.40 × CP1 (88) + 0.60 × 84,3 = 85,8**

*Cell numbers count from the top of your notebook, starting at 1.*

#### What already works

- **You acted on the main point of the draft review.** You bootstrapped the out-of-fold
  precision@100 with 1,000 resamples (cell 49), drew the intervals in the comparison plot (cell 50),
  and then tested every model's *difference* from the logit (cell 52). Every interval includes zero,
  so you dropped KNN and chose the logistic regression for interpretability and ease of use
  (cell 53). That is exactly the reasoning the rubric asks for.
- **You reported the bad news.** On the test set the logit finds 10 drinkers in 33 contacts, the
  same as random targeting (9.9; cell 55). You did not go back to KNN, which had scored 13/33 in your
  draft. You kept the model chosen on cross-validation and said so in the change log (cell 70).
  That is the professional habit we want.
- **The budget extrapolation is fixed.** Cell 61 now states that 1,000 contacts means the top 5.5%
  of about 18,000 screened adults. Cells 58–60 show precision at 5%, 10% and 20%. The finding that
  the demographic model beats the full model at 10% (42.2% vs 38.9%) is honest, and it matters
  for policy.
- **The recommendation has euros in it.** Cells 61–67 use sourced parameters (€22 per brief
  intervention and 7% effectiveness, from Tariq et al., 2009) and derive the break-even avoided cost
  per success, Y\* = X / (p·e): €1,051 at random, €806 demographic, €748 full logit, and €1,037 with
  the logit's test precision. Then you price the six extra variables: 30 more drinkers per 1,000
  contacts is about 2.1 extra successes, so collecting the variables pays off only if it costs under
  about €0.23 per screened person, even when each success avoids €2,000. That is the clearest answer
  in the group to "is more data worth it?".
- **The Checkpoint 1 items are closed.** The fixed-budget rule uses precision@100 / recall@100
  (cell 1), the weighted prevalence of 27.1% is next to the unweighted 29.9% (cell 12), the WHO
  justification and its 30-day vs 12-month caveat are in cell 8, `sclmeet` is excluded with a reason
  (cell 13), there is one shared `StratifiedKFold` (cell 2), and the test set is touched once
  (cell 55).
- **The assistant log is good.** It has real rejections, for example dropping an unjustified
  €1,000 avoided-cost assumption (cell 69).

#### Criterion by criterion

##### Response to feedback and quality of the final pipeline · 85

The change log (cell 70) maps each change to the feedback that triggered it, and the pipeline is
clean: preprocessing sits inside a `Pipeline`, all comparisons use out-of-fold predictions on the
same splits, and there is one test evaluation. What is missing:

- **Draft items 4–7 were not done:** the forest tuning, the LASSO path, the shape of age and the
  interpretation of the coefficients. They are discussed under the next two criteria.
- **Small fixes were skipped.** Cells 22 and 29 still contain the leftover notes ("Because of the
  pre in the cell above…"). Cell 22 promises to "reevaluate after the first model fit", which is now
  meaningless. Random recall@100 is still computed with two different formulas (cell 24:
  `random_hits / y_train.sum()`; cell 49: `100 / len(y_train)`).
- **One hard-coded number.** Cell 62 types `10 / 33` instead of reusing `hits / k_test` from
  cell 55.
- **The run is not fully clean.** The execution counts jump from 32 to 34 (cell 66). The numbers
  match, but run Restart and run all before any resubmission.

##### Breadth and correctness of the methods applied · 78

You go well beyond the three required families: the logit from Checkpoint 1, KNN (k = 200 chosen by
CV AUC), a demographic-only logit, a random forest and an L1 logistic regression. The code is
correct and every model sees the same `cv`. The deductions are about whether each method was given a
fair chance and answers the question you asked of it:

- **Random forest (cell 42): fixed settings, still.** `min_samples_leaf=5` on 1,800 noisy survey
  rows is a very flexible forest. Without a small grid (leaf size 5/20/50, depth None/5/10), the
  statement "flexibility does not improve targeting" (cell 43) is about *this* forest, not about
  forests in general.
- **LASSO (cells 45–47): only the CV optimum.** At C = 1.0 the penalty is weak, so it is no surprise
  that all 8 original variables survive. Your stated goal was to "reduce the number of variables…
  to simplify data collection" (cell 44). That needs the path: for smaller C, how many original
  variables keep a non-zero coefficient, and how much precision@100 do you lose? Without it, the
  LASSO cannot tell you whether 4 variables would be enough, which is the step between your
  demographic model and the full model.
- **Age enters linearly in the demographic model (cell 39).** Binge drinking peaks among young
  adults, so a straight line in the log-odds is a poor fit. Age bands or age² might have closed
  part of the 39-vs-42 gap and strengthened your own conclusion.
- **Minor: tuned on the same folds it is evaluated on.** k (cell 34) and C (cell 45) are chosen by
  CV AUC on the same splits that later produce the out-of-fold predictions, so their OOF scores are
  slightly optimistic. One sentence would cover it. You also chose k by AUC but judged KNN by
  precision@100. That mismatch was flagged in the draft and is not mentioned.

##### Honest comparison and model choice · 88

This is the clearest improvement since the draft. The paired bootstrap (cell 52) is the right test:
it shows that the LASSO–logit gap is tightly zero ([−0.03, 0.03]) and that the demographic gap is
wide ([−0.17, 0.08]). You state that the bootstrap holds the out-of-fold predictions fixed and does
not capture refitting uncertainty (cell 68). The choice (logit as the full model, demographic-only
as the cheaper alternative to examine, a pilot before scaling) is defensible and is written for a
ministry. Two things would make it complete:

- **Read the test result as noise.** With 33 contacts, the 95% interval on a precision of about
  42% is roughly ±17 percentage points, so 10/33 (30%) is consistent with the CV estimate *and* with
  random targeting. The test cannot separate them. Cell 56 and the conclusion lean towards
  "concerns regarding generalisability". The more precise statement is "the test set is too small
  to confirm or reject the gain". A bootstrap of the 601 test rows, using code you already have,
  would show this.
- **Apply the same caution to the budget table (cell 58).** "The demographic model wins at 10%" is
  a 6-hit difference out of 180 contacts and is probably also within noise. You say "does not
  *consistently* outperform", which is fair. An interval would settle it.

##### Recommendation, quantified and with limitations · 82

The break-even framework (cells 61–67) is clear, derived step by step, and honest about what is
unknown. Keeping Y as a free parameter instead of inventing it is a defensible choice, and the
lower-bound caveat (no screening, follow-up or administrative costs) is the right one. The
recommendation follows from the numbers: do not scale up yet, run a pilot, and weigh demographic
targeting seriously. Limitations cover self-report, behaviour change since fieldwork, the
conditional bootstrap, illustrative parameters and the test-set history (cell 68). What keeps it
from the top:

- **No interpretation of who is flagged.** The brief says "interpret and recommend", and the draft
  review (item 7) asked for it. The coefficients are printed in cell 46 (farm or countryside +0.85,
  female −0.51, widowed −0.48, age negative) but are never discussed in the text. That paragraph is
  also what makes the ethics argument concrete. It is the same question you could not answer in the
  presentation.
- **Y is never anchored, even as a range.** The reader gets Y\* ≈ €750–1,050 but no sense of
  whether a successful intervention plausibly avoids €500 or €5,000. One sourced order of magnitude
  (for example, per-person costs of excessive drinking from Sacks et al., which you cited in
  Checkpoint 1) would turn "under these conditions" into "probably yes" or "probably no".
- **Transferring 7% effectiveness.** Tariq et al. report reductions among excessive drinkers
  screened in Dutch primary care. Applying it to survey-identified binge drinkers reached by outreach
  is a strong assumption. You flag the setting difference in cell 61; the outreach-vs-primary-care
  gap (people who did not seek care) deserves its own sentence.
- **Production gaps are partly covered.** Cell 68 notes that age and gender may be in
  administrative records while income and employment may not, but it does not say which registers
  would supply them. "What data would you need next" stops at "more variables" and "an independent
  dataset". The design rule that people "should not be informed" they were classified also sits
  uneasily with transparency obligations and deserves a line of justification.

#### Closing

This is a careful, honest final delivery. You took the hardest piece of the draft feedback (your
own model choice contradicted your own reading of the noise), fixed it with a proper bootstrap, and
then kept the CV-chosen model even when the test set disappointed. The economic section turns a
small precision gain into a concrete statement about what extra data is worth. The remaining points
are about depth: tune the forest, show the LASSO path, give age a curve, and say in plain words who
the model flags and why that is an association and not a cause.

</details>

<details class="fb-card" markdown>
<summary><span class="fb-name">Sofía</span><span class="fb-btn">Reveal</span></summary>

<div class="fb-score"><span class="fb-score-num">85.9</span><span class="fb-score-den">/ 100 · course grade</span></div>

| Criterion | Weight | Score | In one line |
|---|---:|---:|---|
| Response to feedback and quality of the final pipeline | 15% | **92** | Almost every point from Checkpoint 1 and the draft review is fixed, and the notebook runs cleanly from 1 to 30. A few leftovers remain: a placeholder in cell 41, and a log that was never updated. |
| Breadth and correctness of the methods applied | 25% | **90** | Logistic regression, KNN, tuned gradient boosting, a LASSO path with a refitted short form, and a location-only model, all in one Pipeline. LASSO selects the questions outside the CV loop. |
| Honest comparison and model choice | 20% | **90** | Every model uses the same `cv`, the table compares profit out of fold, and gradient boosting is read as a tie. The tie is shown fold by fold only for ROC AUC, and the choice is then justified by "highest profit". |
| Recommendation, quantified and with limitations | 20% | **88** | Clear and checkable: p ≥ 0.164, CLP 2.97M per 1,000 calls, a sensitivity analysis on conversion, and a pilot as the next step. One sentence mixes test-set totals with per-1,000 figures, and the profit is never weighted to the population. |
| Presentation and defence of your own code | 20% | **80** | Already graded (see the presentation feedback). |

**Final delivery: 87,9** · **Course grade = 0.40 × CP1 (83) + 0.60 × 87,9 = 85,9**

*(0.15 × 92 + 0.25 × 90 + 0.20 × 90 + 0.20 × 88 + 0.20 × 80 = 13,8 + 22,5 + 18,0 + 17,6 + 16,0 = 87,9.)*

*Cell numbers count from the top of your notebook, starting at 1.*

#### What already works

- **The decision finally makes sense.** You took option (a), poaching clients from competing ISAPREs (cell 1). The value of a call is built from sourced figures: CLP 240,103 per contributor and an 11% margin, both from the Superintendencia de Salud for Q1 2026, a 23% leader share, and a call cost estimated from job ads. Together they give V = 0.77 × 0.05 × 317,000 ≈ CLP 12,200, and cell 5 prints V = 12,204.50 and a threshold of 0.1639. You also wrote the sentence on the one-year horizon ("if anything, too strict"). This was the most important fix from Checkpoint 1, and it is done well.
- **The test set is frozen.** One `cv = StratifiedKFold(5, shuffle=True, random_state=42)` is defined in cell 3 and passed to every `GridSearchCV`, `cross_val_score` and `cross_val_predict`. Thresholds, models and conversion scenarios are all compared on out-of-fold predictions. The test set is touched once (cell 59), and the caveat about Checkpoint 1 appears in cells 60, 61 and 62.
- **The threshold is checked, not just computed.** The calibration table in cell 53 shows 57.4% predicted vs. 57.6% actual in the top decile. The profit curves in cell 56 show the formula threshold close to the empirical optimum for each conversion rate: 0.41 vs. 0.43, 0.16 vs. 0.16, and 0.08 vs. 0.10. The plot makes visible that the 5% curve is flat near its peak.
- **The short-form refit is exactly what was asked.** LASSO only selects the 13 questions (cell 40, C = 0.03). A plain logistic regression is then refitted on them with the same folds (cell 39: ROC AUC 0.8926 vs. 0.8927). In profit, the short form loses only 0.6% (CLP 6.736M vs. 6.777M, cell 46), against the 7% you reported in the draft. This makes your "shorter form" option much stronger.
- **The location-only model turns a leakage assumption into a number.** With location and dwelling alone, profit falls by 63% (CLP 2.52M vs. 6.78M, cell 46; ROC AUC 0.727 vs. 0.892). This is a business-relevant result in its own right.
- **The interpretation is careful.** Before reading the odds ratios in cell 50, you checked in cell 49 that the three extreme coefficients come from groups with no ISAPRE household at all (28, 197 and 45 households), and you explained them as quasi-separation with C = 100. You also explained why schooling years and education levels carry opposite signs, and you said "associations, not causes". The notebook reads the odds ratios correctly (schooling 5.5 per SD, house 0.57, Metropolitan 0.71 against Antofagasta).
- **Data preparation is the best in the group.** It covers missing values read as "not applicable", including the 80 truly unknown hours (cell 16), the dropped insurance groups and how a real call list would treat them (cell 10), survey weights explained with a regional table (cells 11–12), and the overlapping variables flagged *before* LASSO (cell 18).

#### Criterion by criterion

##### Response to feedback and quality of the final pipeline · 92

Checkpoint 1 feedback, point by point: framing (a) ✔; costs argued with sources ✔; dropped groups ✔ (cell 10); survey weights ✔ (cells 11–12); overlapping variables ✔ (cell 18); test set frozen, with the "used once" sentence corrected ✔; CV check of the threshold ✔ (cells 53, 56); sensitivity analysis as code ✔ (cell 56); precision translated into calls ✔ (2.43 calls per ISAPRE household found vs. 9.3 at random, cell 55); framing first ✔; clean execution order ✔.

Draft review: odds ratios ✔; sources and time horizon ✔; model choice moved after the comparison ✔ (cell 33 now only says "beats KNN"); short form refitted ✔; per-1,000 scale ✔ (out of fold CLP 592,700 vs. test CLP 606,740 per 1,000 households); heading levels and the "Comparison" typo ✔; cost parameters defined once in cell 5 ✔.

What is left:

- **A placeholder in the text.** Cell 41 still reads "a ROC AUC of **[0.8926]** (C = **[10]**)". Those are template brackets that were filled in but never removed.
- **Weighted evaluation (draft item 6) was not done.** Cell 12 says that, "following the course guidelines", every figure is unweighted. That is a defensible choice, but then the CLP 1.09M per 1,000 households (weighted) on your slides needs a cell behind it.
- **The assistant log was not touched since the draft** (cell 64). The LASSO and Recommendation rows still have an empty last column, "sugested" is still there, and no row covers the two new pieces: the odds-ratio table (cell 47) and the short-form refit (cell 39). One row still says the cost parameters live in the comparison cell, which is no longer true.
- **Small hygiene points:** cells 38, 39, 43, 46 and 47 re-import `numpy`, `pandas` and sklearn modules that cell 3 already loads. Cell 33 quotes KNN at 0.8762 while cell 32 prints 0.8763.

##### Breadth and correctness of the methods applied · 90

- **All three families are present and correctly built.**
  - Checkpoint 1 models: logistic regression with C chosen by CV (cell 28), and KNN with its grid extended past the edge (cells 31–32).
  - A tuned tree ensemble: `HistGradientBoostingClassifier` over 12 combinations, with the optimum inside the grid (lr = 0.1, 7 leaves, cell 34). The bias–variance pattern is read correctly in cell 36.
  - Shrinkage: the LASSO path over seven values of C, counting *original questions* rather than encoded columns (cells 38 and 40), then a refit.
  - Extra: the location-only model (cell 43).

  Every model has its preprocessing inside a `Pipeline`.
- **The question selection happens outside cross-validation.** In cells 38–40 the 13 questions are chosen by fitting LASSO on all of `X_train`. The refitted short form is then cross-validated on the same rows (cell 39). Each validation fold has therefore already "voted" on which questions to keep, which makes the short form's 0.8926 slightly optimistic. With 18 candidate questions and a gap this small, the effect is minor. The clean version selects inside each fold, for example `SelectFromModel(LogisticRegression(penalty="l1", C=0.03))` as a pipeline step. Alternatively, say in one sentence that the short-form result is slightly optimistic for this reason.
- **The choice of C = 0.03 for the form is made by eye.** It is a reasonable "knee" in the LASSO plot (cell 38), but say why 13 questions rather than 16 (C = 0.1, ROC AUC 0.887). A cost per extra question, or an "acceptable loss" rule, would make the choice explicit.
- **KNN drops out of the profit comparison.** It appears only in ROC AUC terms (cell 33) and is missing from the table in cell 46. That is acceptable since it clearly loses (0.876 vs. 0.893), but one row would have closed the loop on the Checkpoint 1 model.

##### Honest comparison and model choice · 90

- **What is done right:** every model is compared on the same splits. Gradient boosting gets a fold-by-fold comparison (cell 35: it wins 3 of 5 folds, mean +0.0009 against a fold SD of ≈ 0.01) and is called a tie (cell 36). Everything is then also compared in the decision metric, out-of-fold profit at the formula threshold (cell 46). This is exactly the "not only which scored highest" that the brief asks for.
- **The tie is shown in ROC AUC, but the choice is made in profit.** Cell 48 says logistic regression "has the highest profit" (CLP 6.78M vs. 6.71M, a 1% gap). That gap comes from one pooled out-of-fold run, with no fold-by-fold spread. By your own logic in cell 36 it is also a tie. The honest wording is: "the two are tied in profit as well; we choose logistic regression because it is calibrated (cell 53), interpretable (cell 50) and allows a short form". You already give the second half of that argument ("simpler and easier to interpret"). Drop "highest profit" as a reason, or show the profit per fold.
- **What would be deployed is clear,** and the 13-question alternative is offered as a real option with its cost (−0.6% profit).

##### Recommendation, quantified and with limitations · 88

- **Quantified and reproducible:**
  - Call when p ≥ 0.164.
  - On the test set: recall 77%, precision 41%, and 407 ISAPRE households per 1,000 calls vs. 108 at random (cell 59).
  - Per 1,000 calls: ≈ 15.7 new clients and CLP 2.97M expected net profit, vs. 4.1 clients and a CLP 0.69M loss at random.

  Every one of these numbers is printed in cell 59 and follows from the assumptions written in cell 1.
- **The weakest assumption is handled properly:** the conversion rate is varied (2% / 5% / 10%, thresholds 0.41 / 0.16 / 0.08, cell 56). The recommendation says to update the threshold after a pilot.
- **The limitations are concrete** (cell 61): unverifiable money assumptions; the base-rate shift from 10.8% to 17.5% weighted, so the probabilities need recalibration on the real list; groups the model has never seen; and an optimistic test result.
- **What is missing:**
  - **One sentence mixes scales.** "Calling every household in the test set would lose CLP 1.96 million, while the model earns CLP 1.73 million" uses totals for 2,859 households, next to per-1,000 figures. Use CLP 606,740 per 1,000 households screened, which you already print.
  - **No population-weighted profit in the notebook,** even though you argue yourself that the real list has more ISAPRE households. You quote this figure in the talk, so the code should be there.
  - **"What would break in production" and "what data next" are thin.** The pilot to measure conversion is the right first step. Also name which ISAPRE each household uses, since the 77% competitor share is an assumption that a call would reveal. Name the standard fix for the base-rate shift (prior-shift correction of the odds), and mention that self-reported form answers may differ from CASEN's.
  - **No separate report.** The recommendation and limitations in cells 57–62 do the job of the memo and read well without the code, so this costs little here.

##### Presentation and defence · 80

Already graded; see the presentation feedback.

#### Closing

This is one of the most complete projects in the course. Every point of both rounds of feedback has a visible answer in the notebook, the test set is used once, and the recommendation follows step by step from numbers you can check. What separates it from the top mark is small and easy to see: a leftover placeholder (cell 41), an assistant log that was never updated after the draft, question selection done outside the CV, and a "highest profit" claim that your own tie logic does not support. The lesson for next time is the same one the defence showed: your strongest work is the profit-based decision, so lead with it and defend it, not ROC AUC.

</details>

<details class="fb-card" markdown>
<summary><span class="fb-name">Vakarė</span><span class="fb-btn">Reveal</span></summary>

<div class="fb-score"><span class="fb-score-num">90.4</span><span class="fb-score-den">/ 100 · course grade</span></div>

| Criterion | Weight | Score | In one line |
|---|---:|---:|---|
| Response to feedback and quality of the final pipeline | 15% | **96** | Every Checkpoint 1 point is answered and listed in a table (cell 26); clean, reproducible pipeline. Eligibility is scoped out rather than solved. |
| Breadth and correctness of the methods applied | 25% | **96** | Five candidates (logistic, KNN, random forest, LASSO, register-type logistic), all tuned with interior optima, plus permutation importance and a LASSO stability check. |
| Honest comparison and model choice | 20% | **96** | Nested CV on the same outer folds, a choice rule declared in advance, and 768 vs 770 called a tie. Per-fold paired differences would have made the tie visible. |
| Recommendation, quantified and with limitations | 20% | **92** | Clear, checkable numbers (649 letters, 337 reached, 519 per 1,000 letters vs 174) and a very complete limitations list. No money figure, no fixed-budget scenario, no action for Estonia. |
| Presentation and defence of your own code | 20% | **100** | (Already graded: recorded talk, code on the slides, every figure consistent.) |

**Final delivery: 96,0** · **Course grade = 0.40 × CP1 (82) + 0.60 × 96,0 = 90,4**

*Cell numbers count from the top of your notebook, starting at 1.*

#### What already works

- **The test set is finally frozen.** One `cv = StratifiedKFold(5, shuffle=True, random_state=42)` is defined in cell 6, the outer splits are fixed before anything is fitted (cell 8), and the test set is touched once, in cell 24, after the model (random forest) and the cutoff (0.26) were chosen. You also say clearly that the test set was already seen in Checkpoint 1 (cells 23 and 25). This is exactly what `_common.md` asked for.
- **The comparison is properly nested.** In cell 11 each outer training portion gets its own `GridSearchCV`, its own inner out-of-fold scores and its own cutoff, and only then predicts the outer validation fold. Tuning and the cutoff never see the respondents they are scored on. This is above what the course required.
- **The choice rule is declared before the result.** Cell 10 fixes the criterion (lowest 3:1 cost on outer validation) and the tie-break order in advance. That protects the choice from being tailored to the numbers.
- **Every number in the text is generated from the code.** The recommendation (cell 22) and the final check (cell 24) are printed with f-strings, so text and tables cannot disagree. I checked them: 3 × 152 + 312 = 768; 337 / 649 = 51.9%; 649 / 2,811 = 23.1%; test 121 / 163 = 74.2% recall, 121 / 239 = 50.6% precision, 3 × 42 + 118 = 244.
- **Honest reading throughout.** Standard deviations are described as fold variation, not confidence intervals (cells 12 and 17). Permutation importance is described as reliance, not cause (cell 17). The in-sample optimism of the sensitivity table is stated (cell 18).

#### Criterion by criterion

##### Response to feedback and final pipeline · 96

- **Every priority is answered, and you say where (cell 26).** The 3:1 cost is now in the framing with a reason, and 1:1, 5:1 and 10:1 are tested (cells 2 and 19). Country results are reported (cell 19). The target cut-off is argued ("a reminder stays online for several weeks", cell 2). Imputation is justified (cell 3), education code 55 is shown (1 respondent, cell 4), the path is relative, versions are printed (cell 6), and the assistant log has real rejections (the short KNN grid, the forest leaf-size boundary, the Windows path).
- **The theory check and both trivial policies are in.** 1/(1+3) = 0.25 sits next to every empirical cutoff (cell 19). "No letters" costs 1,467 and "everyone" costs 2,322 on training (cell 6), and 489 and 774 on test (cell 24).
- **The pipeline is clean.** Imputation, scaling and one-hot encoding sit inside a `ColumnTransformer` for every candidate, the simpler model uses its own preprocessor, and an `assert` checks that the largest k (1,501) fits in the smallest inner training fold (cell 8). Nice touch.
- **What is still open.** Eligibility is handled as a scope statement (cell 2) rather than with a restriction or a proxy (for example, pensioners or the lowest income deciles). That is acceptable for this sample, but it is the main gap between this model and the decision you framed.

##### Breadth and correctness of the methods · 96

- **Well above the three required families.** Logistic regression (C = 1), KNN (k = 101), random forest (depth 8, leaf 5), LASSO logistic regression (C = 1) and a simpler register-type logistic model (C = 0.1), all inside the same nested CV (cells 8 and 11).
- **The grids are wide enough this time.** KNN peaks at k = 101 (AP 0.605) and falls on both sides, down to 0.542 at 1,501. The forest's choice (depth 8, leaf 5) is interior. Every C is interior. The full CV tables, with standard deviations, are printed (cell 8).
- **LASSO is read correctly.** It keeps 19 of 27 encoded columns and some information from all six predictors, household size in only 4 of 5 outer fits (cell 14), and you conclude that this does not justify dropping a whole predictor. The table also tells you that at C = 1 shrinkage barely bites: LASSO's AP (0.640) is the same as plain logistic regression (0.638). One sentence saying so would close the point.
- **The register-only model turns the leakage assumption into a result.** Without education and activity the cost rises from 795 to 908 and AP drops from 0.638 to 0.580 (cell 14). That is a measured price for easier data.
- **Small point.** Permutation importance shuffles each original column, so a categorical variable is permuted as a whole, which is the right unit. Age (0.204 AP drop) dominates, then main activity (0.093) and education (0.081) (cell 16).

##### Honest comparison and model choice · 96

- **Ranking and decision are separated correctly.** AP picks the settings within a family. The 3:1 cost picks between families (cell 10). You explain why the two rankings can disagree, and they do: LASSO has the best AP (0.640) but a cost of 795.
- **768 vs 770 is called a tie, and the real difference is stated in decision terms.** The forest sends 34 fewer letters (649 vs 683) and reaches 8 fewer infrequent users (337 vs 345) than KNN, and KNN stays an option if the office values those people more (cell 21).
- **What would make it stronger.** You print the fold costs (cell 11), so compute the **paired** difference fold by fold. Forest minus KNN per 1,000 is +3.6, −10.7, −10.7, +19.6 and −5.3 across the five folds: the sign flips, which shows the tie much better than two totals. Also note that the sensitivity table (cell 19) chooses its cutoff on the same pooled predictions it scores. You say it is optimistic, which is right, so do not use it to rank models.
- **One subtle point for the defence.** The deployed cutoff (0.26) is chosen on the pooled scores of the five *fold* forests, but it is applied to the forest refitted on all 2,811 respondents (cell 24). That is a standard choice, but forest scores are not calibrated, and a forest trained on more data can shift its scores slightly. Be ready to explain it.

##### Recommendation, quantified and with limitations · 92

- **The recommendation is concrete and checkable.** A small pilot. On outer validation the forest sends 649 letters, reaches 337 infrequent users and misses 152 (cost 768 vs 1,467 and 2,322). About 519 infrequent users per 1,000 letters vs 174 at random, contacting 23.1% of adults, with the conditions for that scaling stated (cells 21–22). The per-1,000-residents table (231 letters, 120 reached, 54 missed) is also helpful.
- **The limitations list is very complete (cell 25).** It covers the proxy outcome, eligibility and household deduplication, data availability, country differences, unweighted shares, the illustrative costs, uncertainty in small differences, test-set exposure, and what a pilot should measure.
- **What is missing (−8).**
  - **No money figure.** A letter's cost in euros (printing, postage, staff) times 649 letters, set against the value of reaching 337 people before a heating-assistance deadline, would turn "cost points" into something an office can budget.
  - **No fixed-budget scenario.** You explain in cell 2 that an office with a letter limit would rank and contact the top scorers, but you never compute it. One row, for example "with 500 letters the forest reaches N infrequent users", would make the recommendation usable by a real office.
  - **Estonia needs an action, not just a warning.** Recall there is 49.4% (41 of 83) vs 77.6% in Latvia and 68.6% in Lithuania (cell 19). Say what you would do: a lower cutoff for Estonian offices chosen on training predictions, a separate model, or accepting the gap. Then say what you would need to do it honestly.

#### To close

This is a very rigorous final notebook. You took every point of the Checkpoint 1 feedback, fixed it, and said where you fixed it. The nested validation is correct, the choice rule was declared before the result, and every figure in the text comes straight from a printed output. What separates it from a perfect score is the last step from "cost points" to a decision an office can act on: a euro figure, a fixed-budget row and a concrete plan for Estonia. Well done.

</details>

## Students and projects

The project is individual. If your name or project is missing or wrong, tell us in the form below.

| Student | Project |
|---|---|
| Pamina Liess | Targeting alcohol-prevention outreach in Germany (ESS Round 11) |
| Sofía Arteaga | Which households an Isapre should call to attract clients (Chile) |
| Vakarė Raskinytė | Who might miss an online announcement: mail reminders for infrequent internet users in the Baltic countries |

## Final presentation

Your presentation is graded as the criterion **Presentation and defence of your own code**, which is
20% of the [final delivery grade](projects.md#final-delivery-compare-decide-defend). Below is your
score on that criterion, why, and what the talk showed about the other criteria (these comments are
not a grade: those criteria are scored on your notebook and report). Your course grade, with the full final delivery, is in *Final grades* above.

<details class="fb-card" markdown>
<summary><span class="fb-name">Pamina</span><span class="fb-btn">Reveal</span></summary>

<div class="fb-score"><span class="fb-score-num">90</span><span class="fb-score-den">/ 100</span></div>

| Criterion | Weight | Score | In one line |
|---|---:|---:|---|
| Presentation and defence of your own code | 20% | **90** | The talk is at the top level; the defence is not, because of two concrete errors when explaining your own results. |

#### Why 90

This criterion has two parts: presenting your work and **defending your own code and results**. The
first part is at the top level. The 10 points come from the second part, and only from two errors,
each one about something your own notebook already answers.

- **The talk: top level.** A clear line from the policy question to the ESS data, the target, the
    pipeline (split, stratified 5-fold CV, imputation, one-hot), the fixed-budget rule (top 100,
    precision@100, about 30 at random), the models and the recommendation. Your spoken figures match
    the notebook: 42 hits for the logit, 39 for age + gender, 33 test contacts because the test set
    is a third of the training set (601 / 1,802). When the professor said an AUC of 0.6 is "not that
    good", you agreed and brought it back to hits: 42 vs 30. You also dedicated a slide to the
    definition of the target.
- **Error 1: the one question about your model went unanswered.** Asked "do you have any feature
    that is a good predictor?", you answered "yeah" without naming one. Defending your model means
    being able to say what drives it, and your LASSO had the answer ready: living on a farm or in the
    countryside raises the risk (+0.85), being female (−0.51) and being widowed (−0.48) lower it, and
    age matters. One sentence with those three variables, read as associations and not causes, was
    the full answer.
- **Error 2: the test result was explained with the wrong logic.** You said the weaker test result
    came from having "touched the test set before it was supposed to". Looking at the test set too
    early makes a model look *better* on it, never worse, because you end up choosing what happens to
    work there. The right explanation is sampling noise: with only 33 contacts, a precision of about
    42% has a 95% interval of roughly ±17 percentage points, so the drop is within what chance alone
    produces. That explanation is both correct and more reassuring for your recommendation.

#### What the talk showed about the other criteria (not graded here)

- **Methods applied.** Logistic regression, a demographic-only logit (age + gender), KNN, random
    forest and LASSO, plus the random-targeting baseline: well above the three families required.
    LASSO kept every original variable represented. The talk did not make clear whether you tuned
    the random forest, ran a LASSO path or gave age a non-linear shape.
- **Comparison with CV.** The main improvement over the draft: you bootstrapped the out-of-fold
    performance, showed that the intervals overlap and that every difference with the logit includes
    zero, and so chose the **logistic regression** for interpretability instead of KNN on a 2-hit
    gap. You were also honest that on the test set (33 contacts) the model no longer differs
    clearly from random targeting.
- **Quantified recommendation.** Explicit assumptions (€22 per contact, 7% effectiveness), the
    minimum savings needed to justify outreach, and the key policy result in ministry units: the
    full model finds about 30 more binge drinkers per 1,000 contacts than age + gender, which is only
    about 2 extra successes (30 × 0.07 = 2.1). So the extra data pay off only if they are very cheap.
    The curve by budget size answers the "per 1,000 contacts" point from the draft feedback. Say
    where €22 and 7% come from.
- **Limitations.** Predictive, not causal; high risk does not mean a response to the intervention;
    self-report bias; strong cost assumptions; privacy and stigma safeguards; a small pilot first.
    Still missing: which administrative sources would supply these variables, and that the ESS
    fieldwork is from 2023–24.

#### How to improve

- **Fix the logic of the test-set explanation.** With only 33 contacts, a drop from about 42%
    precision is well within sampling noise (a 95% interval of roughly ±17 percentage points). Say
    that: it is both correct and more reassuring.
- **Have your predictors ready.** Your LASSO coefficients answer the question you were asked: living
    on a farm or in the countryside raises the risk (+0.85), being female (−0.51) and being widowed
    (−0.48) lower it, and age matters. Present them as associations, not causes.

</details>

<details class="fb-card" markdown>
<summary><span class="fb-name">Sofía</span><span class="fb-btn">Reveal</span></summary>

<div class="fb-score"><span class="fb-score-num">80</span><span class="fb-score-den">/ 100</span></div>

| Criterion | Weight | Score | In one line |
|---|---:|---:|---|
| Presentation and defence of your own code | 20% | **80** | A top-level talk; a weak defence and a misread chart. |

#### Why 80

- **The talk was at the top level.** A clear structure (question → value of a call → data →
    validation → comparison → interpretation → threshold → test → recommendation), titles with a
    message, and numbers that follow from each other: V = 0.77 × 0.05 × 317,000 ≈ CLP 12,200, so the
    threshold is 2,000 / 12,200 = 0.164; logistic regression 592,700 vs gradient boosting 586,600
    CLP per 1,000 households, correctly called a tie; calibration 57.4% vs 57.6%; on the test set,
    recall 77% vs 75% and precision 41%. You also said that the test set had already been seen in
    Checkpoint 1.
- **The defence was weak.** Asked which model is best, you first said you did not understand and
    then answered "logistic regression". Asked about the error metric, you said you "just kept"
    ROC AUC, when your comparison and your threshold rest on profit per 1,000 households, recall and
    precision: you did not defend the best part of your work.
- **The odds-ratio chart was misread.** You said owning the dwelling multiplies the odds by 5.5 (the
    bar says 2.29), recommended calling households "in Santiago" while the Metropolitan Region bar is
    0.71 (below 1), and said living in a house "almost helps" while its odds ratio is 0.57.
- **Time.** About 13.7 minutes against 12.

#### What the talk showed about the other criteria (not graded here)

- **Methods applied.** Logistic regression, gradient boosting, a 13-question short form and a
    location-and-dwelling-only model, plus the "call no one" baseline. The short form comes from
    LASSO, but LASSO is never named or explained in the talk, and the KNN from Checkpoint 1 does not
    appear.
- **Comparison with CV.** The same five folds for every model, out-of-fold profit per 1,000
    households, and gradient boosting correctly read as a tie because the gap is smaller than the
    fold-to-fold variation. "Location alone loses 63% of the profit" (ROC AUC 0.725 vs 0.892) is a
    strong, business-relevant finding.
- **Quantified recommendation.** Clear and checkable: call households with p ≥ 0.164; per 1,000
    calls about CLP 2.97M expected profit and 15.7 new clients, against a CLP 0.69M loss and 4.1
    clients at random; weighted to the population, about CLP 1.09M per 1,000 households. The
    sensitivity curve for 2 / 5 / 10% conversion (thresholds 0.41 / 0.16 / 0.08) is the right way to
    handle the weakest assumption.
- **Limitations.** Key assumptions (5% conversion, 23% share, call cost, one-year margin),
    households with no insurance or "other" coverage never seen by the model, associations not
    causes, and a pilot campaign as the next step. One mixed scale remains on the test slide: "calling
    everyone would lose CLP 1.96M; the model earns CLP 1.73M" are totals for the 2,859 test
    households, next to per-1,000 figures.

#### How to improve

- **Defend what you actually did.** You tuned with ROC AUC, but you **chose the model and the
    threshold by profit per 1,000 households**, and you reported recall and precision on the test
    set. That was the answer to the metric question.
- **Read your own chart before presenting it.** If the Metropolitan Region coefficient is below 1
    *after* controlling for schooling and housing, say so and explain it: it is an interesting
    result, not an error to hide.
- **Name the method behind the 13-question form** (LASSO to select the questions and, if that is
    what you did, a refitted logistic regression on them) and say in one sentence why it keeps more
    than 99% of the profit. In a defence of your own code, questions go to the parts you did not
    explain.
- **Keep to the time limit.** Cutting about two minutes would leave room for questions.

</details>

<details class="fb-card" markdown>
<summary><span class="fb-name">Vakarė</span><span class="fb-btn">Reveal</span></summary>

<div class="fb-score"><span class="fb-score-num">100</span><span class="fb-score-den">/ 100</span></div>

| Criterion | Weight | Score | In one line |
|---|---:|---:|---|
| Presentation and defence of your own code | 20% | **100** | A clear, well-timed recorded talk with your own code on the slides and numbers that all check. |

#### Why 100

- **Your code was on the slides, and you explained the procedure.** You explained out loud the
    pipeline (`SimpleImputer`, `StandardScaler`, `OneHotEncoder`, `Pipeline`) and why it prevents
    leakage, `GridSearchCV` with average precision because only 17% are positive, the nested CV with
    `StratifiedKFold(5, shuffle=True, random_state=42)` narrated in plain words, and the
    cost-minimising cutoff with `np.argmin(costs)`. The slides also show `fold_search.fit`,
    `predict_proba(...)[:, 1]` and the final cutoff, 0.26 against the theoretical 1 / (1 + 3) = 0.25.
- **Every number checks.** 337 + 152 = 489 positives in 2,811 training rows (17.4%); cost
    3 × 152 + 312 = 768, against 1,467 for no letters and 2,322 for mailing everyone;
    337 / 649 ≈ 519 per 1,000 letters; 649 / 2,811 ≈ 23.1% of adults contacted; on the test set,
    121 / 163 = 74% recall and 121 / 239 = 51% precision.
- **The reading is honest.** 768 vs 770 is called a practical tie, error bars are not presented as
    confidence intervals, permutation importance is not read as causal, and the test set is called
    "not a fully independent final evaluation".
- **Within time:** about 9.6 minutes against 12.
- **The defence part was not assessed.** A recorded video has no question round, so the score
    reflects what the recorded talk shows.

#### What the talk showed about the other criteria (not graded here)

- **Response to feedback and final pipeline.** Every Checkpoint 1 priority is addressed and listed
    on a dedicated slide: the KNN grid extended to 1,501 (best k = 101), comparisons moved to nested
    training folds, the 3:1 assumption stated and tested, results by country, a relative data path,
    and an assistant log with real rejections. The theory check (0.25) and both trivial policies are
    on the slides. Eligibility is acknowledged as out of scope rather than solved.
- **Methods applied.** Logistic regression, KNN, random forest, LASSO logistic regression and a
    simpler logistic model with register-type inputs (country, age, household size, area): well
    above the three required families. Permutation importance (age 0.204, main activity 0.093,
    education 0.081 drop in AP) is read correctly as predictive reliance.
- **Comparison with CV.** The strongest part: the same outer folds for every model, tuning and
    cutoff inside the inner folds, and ranking (AP) separated from the decision (cost). The forest
    vs KNN tie is explained in decision terms (34 fewer letters, 8 fewer infrequent users reached),
    and the simpler model's trade-off is measured (cost 908 vs 795, AP 0.580 vs 0.638).
- **Quantified recommendation.** A small pilot: on training validation the forest sends 649
    letters, reaches 337 infrequent users and misses 152, about 519 per 1,000 letters vs about 174 at
    random, with the conditions for that scaling stated. There is no money figure, and you say so
    yourself.
- **Limitations.** Internet use as a proxy, eligibility and one letter per household, access to
    education and activity data, Estonia's recall of 49% vs 78% in Latvia and 69% in Lithuania,
    sample weights, the earlier exposure of the test set, and what a pilot should measure. Very
    complete.

#### How to improve

- **Be ready for the defence part.** A recorded video cannot be questioned. Be ready to explain,
    without slides, how your nested CV picks the cutoff, why the forest's cutoff is 0.26 when the
    theory gives 0.25 (forest scores are not calibrated probabilities), and why KNN works best with
    as many as 101 neighbours.
- **Say *infrequent* clearly.** In two places ("about 17% are … internet users" and "reach 337 …
    users") it can be heard as *frequent*. The slides are right, but in a talk about who gets
    missed, that one word carries the meaning.
- **Add one money figure.** For example, a letter's cost in euros times 649 letters, compared with
    the value of reaching 337 people before the heating-assistance deadline, and the pilot result
    that would justify scaling up.

</details>

!!! question "Is something missing?"
    If a grade or a submission is missing, or you think something is wrong, tell us in the **[“¿Te falta algo?” form](https://script.google.com/macros/s/AKfycby3AdVFXsXJICNyJQotjrw8HXkDZ0YUYaY3GnEVEJyBOXpTJ3wBlaH56JVeW3hJa1_I/exec){ target="_blank" }** before **Thursday, December 10, 23:59**. You can answer in English; as group name, write your own name.

## Final delivery · pre-feedback

Feedback on the drafts sent before the final deadline (**Thursday 26 November, 23:59**). It is not
a grade. Each review is ordered by impact: start with **Fix before you submit**, then **Improve if
time allows**. It maps to the [final delivery
rubric](projects.md#final-delivery-compare-decide-defend).

<details class="fb-card" markdown>
<summary><span class="fb-name">Pamina</span><span class="fb-btn">Reveal</span></summary>

**Project:** Targeting alcohol-prevention outreach in Germany (ESS Round 11) under a fixed budget of
100 contacts.

This is feedback on your draft, not a grade. It is ordered by what moves your final grade most, and
it is sized for the time left before the deadline (Thu 26 Nov, 23:59). *Cell numbers count from the
top of your notebook, starting at 1.*

#### Big picture

You responded to the Checkpoint 1 feedback thoroughly, and the change log (cell 56) shows it.

- The decision rule is now coherent: a fixed budget, ranking, then precision@100 and recall@100.
- Random targeting is the honest baseline.
- The demographic-only model directly tests whether more data is worth collecting.
- Every comparison now runs on out-of-fold predictions with one shared `cv` object.
- The test set is used once, and you state the Checkpoint 1 caveat.

That is the right skeleton. What is left is mostly about **how much your differences can be
trusted** and **turning the result into a recommendation with numbers**.

| Final rubric criterion | Where you stand | Main gap |
|---|---|---|
| Response to feedback and final pipeline (15) | Strong | — |
| Breadth and correctness of methods (25) | Good | Random forest not tuned; LASSO only at one C |
| Honest comparison and model choice (20) | Needs work | KNN chosen on a 2-hit difference you yourself call noise |
| Recommendation, quantified, limitations (20) | Needs work | "440 per 1,000" extrapolation is not valid as stated; no cost or benefit figure |
| Presentation and defence (20) | — | See the last section |

#### Fix before you submit

##### 1. Your model choice contradicts your own reading of the results

Cell 51 says the differences between models are "almost negligible and may reflect sampling
variation", and then picks KNN because it found 44 hits against LASSO's 43 and the logit's 42.
Both statements cannot be true at once. A quick sense of the noise: with 100 contacts and a hit
rate around 42%, the standard error is √(0.42 × 0.58 / 100) ≈ 0.05. That is **about ±10 hits** for
a 95% interval. A 2-hit gap is well inside it.

**What to do:**

- **Show the noise.** Compute precision@k inside each fold (the top 20 of each of the 5 folds)
    and report the mean and standard deviation per model. Alternatively, bootstrap the
    out-of-fold predictions about 1,000 times. Either way, put an interval next to each number in
    the comparison table (cell 49).
- **Then choose on the tie-breakers that matter to a ministry:** interpretability, the data it
    needs and stability. That points to the **logistic regression**, or even the
    **demographic-only model**, not KNN. KNN also has the *lowest* AUC of the full models (0.598)
    and cannot explain why someone was selected. That is awkward for a programme that must avoid
    stigma, a point you raise yourself in cell 54.
- **Check KNN for ties.** With k = 200, KNN probabilities can only take values in steps of
    1/200 = 0.005, so many people near the top-100 cut-off share the same score, and `argsort`
    breaks those ties arbitrarily. Run `np.sort(p_knn)[-110:]` to see how many tied values sit
    around position 100. If many are tied, the "44" partly depends on row order.
- **Note the metric mismatch.** k was chosen by AUC (cell 33) but the model is judged by
    precision@100. One sentence is enough; optionally, choose k by precision@100.

##### 2. The "per 1,000 contacts" extrapolation (cell 54) needs its condition

"KNN would identify approximately 440 frequent binge drinkers per 1,000 contacts" holds only if
those 1,000 contacts are still the **top 5.5%** of the population, the same share as 100 out of
1,802 in your training set. That would mean screening about 18,000 people. If the ministry
contacts more people from the same population, precision falls, because you go further down the
ranking. Your test evaluation already gets this right: 33 contacts out of 601 keeps the same 5.5%
share (cell 53).

**What to do:** state the budget as a share ("we contact the top 5.5% of screened adults"), and
show precision at a few shares (5%, 10%, 20%) on the out-of-fold predictions. A small table or a
curve of precision vs. share contacted is enough. That tells the ministry what happens if the
budget grows.

##### 3. Quantify the recommendation

The final rubric asks for the *expected effect with explicit assumptions*. Right now the
recommendation stops at "hits per 100 contacts". Add one back-of-the-envelope paragraph:

> Per 1,000 contacts at the top 5.5%: N_model frequent binge drinkers reached vs. about 300 at
> random → (N_model − 300) extra people reached. If outreach costs €X per person and prevention
> avoids €Y of later costs per frequent drinker reached, with effectiveness e, the net gain is
> (N_model − 300) × e × Y − 1,000 × X.

Use explicit placeholders with a source for each one, even rough ones (your Sacks et al. reference
can anchor Y). Then compare the full model with the demographic-only model in the same units.
"Collecting six more variables buys about 50 extra people per 1,000" (cell 54) is the right
question; give it a euro value, or the break-even cost of collecting those variables.

#### Improve if time allows

##### 4. Tune the random forest (cell 42)

The forest uses fixed settings (`min_samples_leaf=5`, `n_estimators=300`). Session 6 tunes the
tree-size parameters with cross-validation. A small `GridSearchCV` over
`min_samples_leaf ∈ {5, 20, 50}` and `max_depth ∈ {None, 5, 10}` with your `cv` takes minutes and
closes the "was the forest given a fair chance?" question. A forest with leaves of 5 on 1,800
noisy survey rows is likely to overfit. Larger leaves will probably help.

##### 5. Show the LASSO path, not only the CV optimum (cells 45–47)

At the CV-best C = 1.0 the penalty is weak, so it is not surprising that every original variable
survives. Your question was *can the ministry collect fewer variables?* To answer it, run the path
as in Session 7: for C in `np.logspace(-3, 0, 8)`, record the CV precision@100 (or AUC) **and how
many of the 8 original variables keep at least one non-zero coefficient**. Then you can say "with
4 variables we keep X% of the performance", which links directly to your demographic-only
comparison.

##### 6. Give age a fair shape in the demographic-only model (cell 39)

Age enters the logit as a straight line, but binge drinking is typically highest among young
adults and falls with age. That pattern is not linear in the log-odds. Use age bands (for example
18–29, 30–44, 45–64, 65+) or add age². If the demographic-only model improves, your conclusion
"age and gender get you most of the way" gets stronger.

##### 7. Interpret what drives the risk

Use the LASSO or logistic coefficients (cell 46) for a short paragraph on who is flagged. For
example: living on a farm or in the countryside raises the risk, being female lowers it, and so
does being widowed. Say that these are associations, not causes. This answers the "interpret"
part of the brief and helps you defend the targeting rule ethically.

##### 8. Limitations: what would break in production

Your limitations paragraph (cell 54) covers self-reporting and generalisation. Add:

- the ministry does not hold survey answers, so which **administrative sources** would supply age,
    gender, income and marital status;
- the ESS fieldwork is from 2023–24 and behaviour shifts;
- the **ethical constraint**: a model flagging people by gender, marital status or income for
    "alcohol risk" needs a careful outreach design. You mention it; make it a concrete design rule.

#### Small fixes

- Remove the leftover notes in cells 22 and 29 ("Because of the pre in the cell above…"). They
    refer to an earlier version of the notebook.
- Cell 54: the sentence with parentheses "(precision@33) … (test set) … 44 (13)" is hard to read.
    Split it into one sentence for the CV result and one for the test result.
- "may be a reasonable alternatives" → "alternative".
- Report the random baseline's recall@100 the same way in cell 24 and cell 49 (the two cells
    compute it with different formulas, even though the values agree).

#### Before you submit and present

- **Deliverables:** the brief asks for the notebook **plus a report (max. 8 pages)**, the
    assistant log and slides for the presentation on Friday. Your notebook already reads like a
    report. Make sure the PDF report exists and tells the story without the code.
- **Run Restart and run all** and check that every number quoted in the text matches a printed
    output.
- **Defence (20%):** be ready to explain without notes why precision@100 rather than AUC, why the
    random baseline is about 30, what `cross_val_predict` returns, and why you did not choose the
    model on the test set.

</details>

<details class="fb-card" markdown>
<summary><span class="fb-name">Sofía</span><span class="fb-btn">Reveal</span></summary>

**Project:** Which households should an ISAPRE call? Predicting ISAPRE vs. FONASA coverage with
CASEN to attract clients of competing ISAPREs.

This is feedback on your draft, not a grade. It is ordered by what moves your final grade most, and
it is sized for the time left before the deadline (Thu 26 Nov, 23:59). *Cell numbers count from the
top of your notebook, starting at 1.*

#### Big picture

This is a very strong draft, and it responds to every point of the Checkpoint 1 feedback.

- The decision is now coherent (option a: poaching from competitors), with the value of a call
    built from explicit figures.
- The threshold comes from the costs and is checked against calibration and out-of-fold profit.
- The sensitivity to the conversion rate is the right way to handle your weakest assumption.
- Gradient boosting is compared fold by fold and correctly read as a tie.
- LASSO answers a real business question (how short the form can be), and the location-only model
    turns a leakage assumption into a measured result.
- The test set is used once, with the caveat stated.

What is left is mostly **interpretation, a few unsupported numbers, and polish**.

| Final rubric criterion | Where you stand | Main gap |
|---|---|---|
| Response to feedback and final pipeline (15) | Strong | — |
| Breadth and correctness of methods (25) | Strong | The short-form result is measured with the shrunk model, not refitted |
| Honest comparison and model choice (20) | Strong | Model chosen in cell 31, before the comparison |
| Recommendation, quantified, limitations (20) | Good | No interpretation of *who* gets called; sources for the money figures |
| Presentation and defence (20) | — | See the last section |

#### Fix before you submit

##### 1. Interpret the final model: who gets called?

The brief asks you to **interpret and recommend**. The notebook never shows what drives the
prediction. Add a short table of the 10 largest logistic regression coefficients as **odds ratios**
(`np.exp(coef_)`), with feature names from `get_feature_names_out()`, and one paragraph in plain
words. Your LASSO path already hints at the answer:

- years of schooling of the head;
- living in an apartment rather than a house;
- the Metropolitan Region;
- weekly hours worked.

Say that these are associations, not causes, and that because C = 100 the model is almost
unregularised. If two encoded columns of the same variable carry opposite signs, explain why. This
also prepares you for the "why did the model call this household?" question in the defence.

##### 2. Every money figure needs a source (cell 1)

Your profit chain multiplies four numbers, and each one changes the threshold:

- **CLP 240,103 per month:** per household, or per contributor (cotizante)? Name the source, for
    example the Superintendencia de Salud statistical bulletin, and its year.
- **"About 11% remains after health care and sick-leave costs":** source, or call it an
    assumption.
- **23% market share "similar to the market leader":** source.
- **CLP 2,000 per call:** you already flag it as your estimate. Good.

Then add one sentence on the time horizon. You value a new client at **one year** of margin, which
is conservative if clients stay several years. Say so, because it means your threshold is, if
anything, too strict.

##### 3. Move the model choice to after the comparison

Cell 31 ends with "Logistic regression performs better … so we select it as our final model". That
is *before* gradient boosting, LASSO and the comparison in cell 43, where the real choice is made.
Delete that sentence, or turn it into "logistic regression beats KNN". A reader should see the
decision once, after all the evidence.

#### Improve if time allows

##### 4. Refit the short form instead of reading the shrunk model (cells 36–38)

The ROC AUC values in the LASSO path (0.83 for 2 variables, 0.881 for 13) are those of the
**penalised** model. With a strong penalty the remaining coefficients are also shrunk toward zero,
which understates what a short form can do. For the form-length question, use LASSO only to
**select** the questions, then refit a plain logistic regression on the selected original
variables, cross-validated on the same `cv`. The 13-question form will probably lose less than
the 7% of profit you report (cell 44), which makes your "shorter form" option more attractive. The
comparison table already has a row for it, so just replace it.

##### 5. Express the profit on a scale a manager can use

"CLP 6.78 million" on the out-of-fold training set and "CLP 1.73 million" on the test set describe
lists of 11,433 and 2,859 households. That reads as if the model earned less on the test set. Put
everything **per 1,000 households screened** (and per 1,000 calls, as you already do in cell 53).
Then the out-of-fold and test numbers can be compared directly, and they are close, which
supports your generalisation claim.

##### 6. Survey weights in the evaluation

You explain well why the real call list has more ISAPRE households (17.5% weighted vs. 10.8%).
Two cheap upgrades:

- Report the test profit **weighted** by `survey_weight`. Most metrics accept `sample_weight`, and
    the profit can be computed as a weighted sum. This estimates profit on a population-like list.
- In the limitations, name the standard fix for a different base rate: adjust the predicted odds
    by the ratio of the prior odds (prior-shift correction), or recalibrate on a pilot.

##### 7. Notebook structure

- Use one heading level for sections. "LASSO" (cell 35) and "Model Comparisson" (cell 42) are `#`
    while the others are `##`. Also fix the typo: *Comparison*.
- Cell 43 redefines the cost parameters that cell 49 defines again. Define them once, near the
    top, next to the introduction that explains them.
- Two rows of the assistant log have an empty last column (LASSO and Recommendation). Fill them.
    What did you check or change in the draft recommendation? Also fix "sugested".

#### Before you submit and present

- **Deliverables:** the brief asks for the notebook **plus a report (max. 8 pages)**, the
    assistant log and slides for the presentation on Friday. Your recommendation section is
    almost the report already. Make sure the PDF exists and reads without the code.
- **Run Restart and run all** once more and check every quoted number against its output.
- **Defence (20%):** your log is honest that an assistant reorganised the notebook and wrote parts
    of the code (for example the `feature_mapping` loop in cell 36). Expect questions on exactly
    those parts. Be ready to explain, without notes:
    - why the threshold is call cost / V;
    - what the calibration table shows;
    - why gradient boosting is a tie and not a win;
    - why LASSO drops `head_activity` but keeps `head_job_type`;
    - why the test result is "slightly optimistic".

</details>

## Checkpoint 1

Scores follow the [Checkpoint 1 rubric](projects.md#checkpoint-1-an-honest-first-model)
(framing 20 · data 20 · pipeline 30 · metric 20 · clarity 10). The **Priorities for the final
delivery** list is the part to act on: your final report must say how you responded to it.
Questions? Bring them to the project clinic on Friday 20 November.


<details class="fb-card" markdown>
<summary><span class="fb-name">Pamina</span><span class="fb-btn">Reveal</span></summary>

**Project:** Can machine learning improve the targeting of alcohol-prevention programmes in Germany?
(ESS Round 11, 2,403 respondents, target = frequent binge drinking.)

<div class="fb-score"><span class="fb-score-num">88</span><span class="fb-score-den">/ 100</span></div>

| Criterion | Weight | Points | In one line |
|---|---:|---:|---|
| Framing: question, target, decision, cost of each mistake | 20 | **17** | Clear decision and cost ratio. The "fixed budget of 100" plan and the threshold rule are two different decisions. |
| Data preparation, documented (incl. missing values) | 20 | **18** | A codebook-based missing-value table, the best in the group. Survey weights and the "frequent" cut-off need one line each. |
| Pipeline and validation: split, baseline, CV, no leakage | 30 | **26** | Threshold chosen on out-of-fold predictions, exactly right. The test set was used more than once (−3). |
| Metric and threshold, read honestly | 20 | **18** | The most honest reading in the group. Make "target everyone" the baseline your model has to beat. |
| Clarity of the memo and the assistant log | 10 | **9** | Clear prose and a log with real rejections. |

*Cell numbers count from the top of your notebook, starting at 1.*

#### What already works

- **The decision is real and the costs are explicit.** A government chooses whom to contact, you
    name both errors (wasted outreach and stigma vs. missed prevention), and you fix FN = 3 × FP before
    modelling. You also say clearly that the model is not causal (cell 1).
- **The target is built with care.** Abstainers are coded 0 from `alcfreq`, not dropped, and only
    the 17 true non-responses are removed, with the reason given (cells 9–10, 16).
- **Missing values are explained from the codebook.** Refusals, "don't know" and not-applicable are
    told apart. A separate *missing* category for income (246 rows, 10%) is the right call, because
    refusing to report income is itself informative (cell 16).
- **The threshold is chosen correctly.** You chose it from `cross_val_predict` on the training data
    (cells 32–33), which is the method the course asks for.
- **You admitted the test-set slip and limited what you claim because of it** (cells 34 and 45). That is exactly the
    professional habit we want.

#### Criterion by criterion

##### Framing · 17/20

- **Pick one decision rule.** Cell 1 promises a *fixed budget of 100 people* judged by recall. With
    a fixed budget the threshold no longer matters: you rank everyone by predicted risk and contact
    the top 100. The right metrics are then **precision@100 and recall@100**, and the threshold
    analysis answers a different question ("whom would we contact if the budget were free?"). Both
    are legitimate. Say which one the ministry faces, or show both and explain when each applies.
- **Back the 3:1 ratio with numbers.** Sacks et al. (2015) estimate the total cost of excessive
    drinking. That is not the cost of *missing one person* relative to *contacting one person*. A
    back-of-the-envelope version is enough: outreach per person ≈ €X; a missed case costs
    (treatment cost avoided) × (probability that prevention works) ≈ €Y; ratio ≈ Y/X. Then the 3 is
    an assumption a reader can disagree with, instead of a number that comes from nowhere.

##### Data preparation · 18/20

- **Justify "monthly or more" as *frequent*.** It is a defensible choice, close to the WHO
    definition of heavy episodic drinking (at least monthly). Say so in one line with the source,
    because the target definition drives everything else.
- **Survey weights.** The 29.9% prevalence is unweighted. That is fine for training a classifier,
    but say it explicitly, and use the ESS weights (`anweight`) whenever you state a share of
    *German adults*.
- **`sclmeet` is in your extract but never discussed.** Social-meeting frequency could well
    predict binge drinking. Would a ministry have it at prediction time? Probably not, and that is
    the reason to exclude it. Write that reason down, as you did for the alcohol variables.

##### Pipeline and validation · 26/30

- **Test set used more than once (−3).** Cell 30 scores the model on the test set at 0.5 before
    the threshold is chosen, and the extra tuning you describe in cell 34 also touched it. See
    *One rule for everyone* below.
- **The threshold grid is coarse.** You tried six values. Use something like
    `np.linspace(0.05, 0.6, 56)`. Also add a sanity check: with FN = 3 and FP = 1 the cost-minimising
    threshold for calibrated probabilities is 1 / (1 + 3) = **0.25**. Your cross-validation found
    exactly 0.25. Say that, because it shows theory and data agree.
- **The KNN search is well done.** The grid goes wide enough (1 to 500) to show the curve flatten,
    and you read k = 200 correctly as a sign that the features carry little local structure.

##### Metric and threshold · 18/20

- **Make your best finding the headline.** Cell 45 notes that targeting *everyone* costs 421
    against your model's 403. That is the key result. When the prevalence (30%) is above the cost
    threshold (25%), the cheapest trivial policy is not "contact nobody", it is **"contact
    everyone"**. That is the baseline your model has to beat. On your own training out-of-fold
    numbers, "everyone" costs 1,263 (all 1,263 non-drinkers contacted) and your best rule costs
    1,158, about **8% cheaper**. On the test set the saving is about 4%. Report it that way.
- **Call the model comparison a tie.** The AUCs are 0.605 vs. 0.598 (cell 42), and the KNN AUC
    varies by about ±0.02 across folds (cell 36). That difference is within noise. "Logistic
    regression is preferred because it is simpler and equally good" is the honest version.
- **Narrow the conclusion.** "Socioeconomic and demographic characteristics cannot reliably
    predict binge drinking" (cell 43) should say *these eight variables*. Other observable variables
    might do better.

##### Clarity and assistant log · 9/10

- The log has real rejections and corrections, including the test-set slip. Keep that standard.
- Fix one unclear row: "I initially kept preprocessing inside the pipeline". Did you keep it there,
    or move it later?

#### Priorities for the final delivery (due Thu 26 Nov)

1. **Freeze the test set** and redo every comparison on out-of-fold predictions (see below). This
     feeds the final criterion *Response to feedback and quality of the final pipeline*.
2. **Settle the decision rule.** Your three strategies are an excellent design: random,
     demographic-only (age + gender) and full model, with 100 contacts each. Evaluate them with
     **precision@100 / recall@100** on out-of-fold predictions. Random gives about 30 hits per 100;
     how many does each model give?
3. **Three families of methods:**
     - your logistic regression;
     - a **random forest or gradient boosting** (Session 6), which can pick up interactions such as
         age × gender × activity that a logit misses;
     - **LASSO** (Session 7), which answers "do we need all eight variables, or are age and gender
         enough?". That is exactly your strategy 2 vs. strategy 3 question.
4. **Quantify the recommendation.** For example: "per 1,000 contacts the model reaches N frequent
     binge drinkers vs. 300 at random, saving €Z under assumptions A, B, C".
5. **Limitations.** Drinking is self-reported, there is a gap between survey and register data,
     and income and employment may not be available to the ministry.

</details>


<details class="fb-card" markdown>
<summary><span class="fb-name">Sofía</span><span class="fb-btn">Reveal</span></summary>

**Project:** Which households should an ISAPRE call? Predicting private health insurance (ISAPRE
vs. FONASA) with CASEN (14,292 households).

<div class="fb-score"><span class="fb-score-num">83</span><span class="fb-score-den">/ 100</span></div>

| Criterion | Weight | Points | In one line |
|---|---:|---:|---|
| Framing: question, target, decision, cost of each mistake | 20 | **16** | Clear decision-maker and costs. But under your own story the *false positives* are the households worth calling. |
| Data preparation, documented (incl. missing values) | 20 | **18** | Excellent "not applicable vs. unknown" reasoning. Weights and the dropped insurance groups need a line. |
| Pipeline and validation: split, baseline, CV, no leakage | 30 | **26** | Clean pipeline and a grid extended past its edge. The test set was used more than once (−3), and cells ran out of order. |
| Metric and threshold, read honestly | 20 | **15** | Good cost reasoning, but the reported cost (762) does not match the printed threshold (0.143 → 783), and the sensitivity analysis has no code. |
| Clarity of the memo and the assistant log | 10 | **8** | The best assistant log in the group. The notebook has leftovers. |

*Cell numbers count from the top of your notebook, starting at 1.*

#### What already works

- **The target is one the brief explicitly allows** (public vs. private health insurance), and the
    decision-maker is concrete: an ISAPRE deciding whom to call (cell 5).
- **Missing values are reasoned, not just filled.** You saw that `head_job_type` and
    `head_weekly_hours` are missing *because the head does not work*. That is "not applicable", not
    "unknown". You also explained why a row-level rule can go before the split while a median must
    go inside the pipeline (cells 11–12). This is exactly the distinction Session 4 is about.
- **The leakage paragraph is the strongest in the group** (cell 29). Income and `poor` are dropped
    because an ISAPRE would not know them before calling, every kept variable is justified by how it
    could be obtained, and you say what would change if only location data were available.
- **Good validation reflexes.** The best k = 101 sat at the edge of the grid, so you extended the
    grid (cell 22). And you did not oversell C = 10 against C = 1 (a 0.0001 difference).
- **The threshold comes from the costs,** with the formula 1/(1 + 6) written out (cell 25).

#### Criterion by criterion

##### Framing · 16/20

- **Who exactly is worth a call?** Target = 1 means the household *already has* ISAPRE. In your
    confusion matrix at 0.143 (cell 26):
    - The **244 true positives** are households that are already privately insured, possibly by
        this ISAPRE.
    - The **399 false positives** are FONASA households that *look like* ISAPRE clients. Under the
        story in cell 5 ("call those whose profile looks like that of its current clients"), they are
        the leads.

    So in your decision, the "mistake" is the product. Choose one of two stories and rewrite the
    costs to match:

    - **(a) Poaching from competing ISAPREs:** true positives are the prospects. Then you need to
        know which ISAPRE they use, or assume a share.
    - **(b) A look-alike model to convert FONASA households:** predicted positives among FONASA
        households are the leads. The value of a call is then
        (conversion rate) × (margin of a client), and "false positive" no longer means "wasted call".

    This is the single most important fix for the final delivery.

- **Argue the 6:1 ratio.** "Losing a client costs six calls" needs a reason. A rough figure is
    enough: the cost of a call in CLP and the expected margin of a new client over a year.

##### Data preparation · 18/20

- **The groups you dropped will still be on the call list.** You removed 708 households (armed
    forces, none, other, missing) (cell 9). That is fine for defining the target, but a real call
    list will include them. Say how the model would treat them, or why they can be excluded before
    calling.
- **Survey weights.** The 10.8% ISAPRE share is unweighted. CASEN's `survey_weight` turns it into
    a population share. Mention it whenever you talk about "households in Chile".
- **Overlapping variables.** `head_activity` and the new `head_job_type = not_working` carry
    overlapping information. That is harmless for the logit, but worth a line, and it matters for
    LASSO in Session 7.

##### Pipeline and validation · 26/30

- **Test set used more than once (−3).**
    - Cell 26 evaluates two thresholds on the test set.
    - The cost of 762 in cell 27 is the cost at threshold **0.15**, which is not in any printed
        output, so it came from another run.
    - The sensitivity analysis in cell 28 compares thresholds *on the test set*.

    Cell 29 then says "the test set was used only once". Fix the procedure and the sentence (see
    below).

- **Check the theoretical threshold with cross-validation.** 1/(1 + c) is the optimal threshold
    only if the predicted probabilities are calibrated. Check it on out-of-fold predictions:
    `cross_val_predict(final_model, X_train, y_train, cv=cv, method="predict_proba")`, then the
    cost for each threshold on a fine grid. A quick reproduction of your pipeline gives a
    CV-optimal threshold of about **0.14**, which agrees with the formula. Put that confirmation in
    the notebook.
- **Notebook hygiene.**
    - The execution counts skip 12, 15, 17 and 21, so cells were re-run out of order.
    - Cell 15 repeats the whole preparation from scratch.
    - Cell 24 is empty.

    Run **Restart and run all**, and keep one clean path from loading the data to the result.

##### Metric and threshold · 15/20

- **Every number in the text must come from a printed cell.** The printed matrix at 0.143 (cell
    26) has FP = 399 and FN = 64, so the cost is 399 + 6 × 64 = **783**, not 762. Cell 27 says the
    threshold was "rounded to 0.15", while the code uses 0.143 and the log says you changed it to
    0.14. Pick one threshold, print its matrix, and quote that.
- **Show the sensitivity analysis as code and output.** The idea in cell 28 is excellent (ratios
    2 / 6 / 10 → thresholds 0.33 / 0.14 / 0.09), but there is no code, so a reader cannot check it.
    Do it on out-of-fold predictions and show it as a small table, or as one cost-vs-threshold curve
    per ratio.
- **Translate precision into calls.** 38% precision means about 2.6 calls per ISAPRE-type
    household found, against about 9.3 calls at random (10.8%). Managers think in calls, not in
    precision.

##### Clarity and assistant log · 8/10

- **The log is the best in the group** (cell 30). It names concrete errors you caught: the
    duplicated target, the wrong denominator in the missing-value table, k at the edge of the grid,
    and the assistant ignoring your instructions.
- **Clean up the notebook:**
    - "texto en negrita" is left over at the end of cell 5.
    - Cell 25 mixes Spanish into the English text ("Entonces el umbral se calcula así", "umbral").
    - Typos: *woth*, *loosing*, *costumer*.
    - The introduction appears after four code cells. Put the framing first.

#### Priorities for the final delivery (due Thu 26 Nov)

1. **Rewrite the decision** following option (a) or (b) above, and redo the cost table so that
     "mistake" means what it should.
2. **Freeze the test set.** Move the threshold choice and the sensitivity analysis to out-of-fold
     predictions, with code, and correct the "used only once" sentence.
3. **Three families of methods:**
     - your logistic regression;
     - a **random forest or gradient boosting** (Session 6), which may capture interactions such as
         region × education × tenure;
     - **LASSO** (Session 7), framed as "how short can the contact form be?". Compare the full model
         with a location-and-dwelling-only model, the scenario you raised yourself in cell 29.
4. **Quantify the recommendation.** For example: "per 1,000 calls, the model reaches N leads vs.
     108 at random; at conversion rate r and margin m, that is CLP Z", with the assumptions
     stated.
5. **A clean, re-runnable notebook,** with the framing first and every quoted number printed.

</details>


<details class="fb-card" markdown>
<summary><span class="fb-name">Vakarė</span><span class="fb-btn">Reveal</span></summary>

**Project:** Who should get a mailed reminder for heating assistance? Predicting infrequent internet
use in Estonia, Latvia and Lithuania (ESS Round 11, 3,748 adults).

<div class="fb-score"><span class="fb-score-num">82</span><span class="fb-score-den">/ 100</span></div>

| Criterion | Weight | Points | In one line |
|---|---:|---:|---|
| Framing: question, target, decision, cost of each mistake | 20 | **16** | An original, concrete decision. The 3:1 cost ratio appears late and unargued, and `country` does not fit a single municipality. |
| Data preparation, documented (incl. missing values) | 20 | **18** | The best sample-flow and missing-code tables in the group. The imputation choice is not justified. |
| Pipeline and validation: split, baseline, CV, no leakage | 30 | **24** | Correct pipeline and cutoffs from out-of-fold predictions. k = 31 sits at the edge of the grid, the test set was used more than once (−3), and the data path is hard-coded. |
| Metric and threshold, read honestly | 20 | **17** | Excellent decision language (letters sent, users reached). A 2-point cost gap is a tie. |
| Clarity of the memo and the assistant log | 10 | **7** | Very clear prose. The assistant log has no rejections. |

*Cell numbers count from the top of your notebook, starting at 1.*

#### What already works

- **The decision is original and concrete.** A municipality with a limited budget for letters
    needs to reach people who will miss an online announcement. Both errors are described in human
    terms, and recall is chosen for a reason (cell 1).
- **The sample flow is documented to the row.** Every filter (country, age, valid answer) has its
    rows removed, and every missing predictor value is counted by its original ESS code (refusal,
    don't know, no answer) (cell 2). You also say explicitly that the shares are unweighted.
- **The cutoffs are chosen on the training data with out-of-fold predictions.** The comment
    "score each training respondent using a fold that did not train on them" (cell 8) shows you
    understand why.
- **The metric fits the imbalance.** You use average precision for model selection with a 17%
    positive class, and you explain it in plain words (cell 7).
- **The results are in decision language.** "KNN would reach 14 more infrequent users if the
    municipality can send 58 additional letters" (cell 11) is exactly how a decision-maker wants to
    read a model.

#### Criterion by criterion

##### Framing · 16/20

- **Put the cost ratio in the framing and argue it.** FN = 3 × FP first appears in the evaluation
    code (cell 8). Move it to section 1 and give a reason: the cost of a letter (printing and postage)
    vs. the harm of a missed deadline (a winter without assistance). An explicit range is fine
    ("between 3 and 10").
- **A municipality lives in one country.** `country` is a predictor, but a Latvian municipality
    gains nothing from knowing that its residents live in Latvia. Either the decision-maker is
    national or regional and the pooled model makes sense, or you should model within a country, or
    at least show results by country. Your own table shows very different base rates (8% in Estonia
    vs. 23% in Latvia).
- **Eligibility.** Heating assistance usually targets low-income households, so a letter to an
    infrequent user who is not eligible is also wasted. Say whether the model is meant for the
    eligible population, and if possible restrict to it (for example, lower income deciles or
    pensioners).

##### Data preparation · 18/20

- **Justify the imputation.** You recoded refusals and "don't know" as missing (good), then filled
    categories with the most frequent value. With 3 to 13 missing values per column this barely
    matters, but say why you chose it over a separate *missing* category.
- **The target cut-off.** One line on why "a few times a week" counts as *frequent*: is someone who
    goes online twice a week likely to see a deadline announcement in time?
- **Education categories.** Does `eisced` contain code 55 ("other")? If it does, say how it is
    treated. Right now it would silently become its own category.

##### Pipeline and validation · 24/30

- **k is at the edge of the grid.** The KNN grid was [5, 15, 31] and the best was 31, the largest
    value tried (cell 6). When the best value sits at the edge, extend the grid (51, 101, 201…) until
    the score turns down. Otherwise you have not shown that KNN is worse, only that it is worse at
    k ≤ 31. Also print the **full CV table** (mean and standard deviation for every value), not just
    the best score, so the reader can see the bias–variance curve.
- **Test set used more than once (−3).** Both models are scored on the test set (cell 8), the
    precision–recall curves are drawn on it (cell 10), and the logistic-vs-KNN preference is argued
    from test costs (cell 11). Compare models on out-of-fold predictions, then test the chosen one
    once (see below).
- **Make the notebook reproducible (−1).** `csv_path = "C:/Users/vakar/..."` only works on your
    computer. Use a relative path, and either include the extract or write the exact ESS download
    steps (round, edition, variables) at the top.

##### Metric and threshold · 17/20

- **Call 247 vs. 249 a tie.** A 2-point difference on a single test set of 937 people is noise. Say
    so, and let the decision rest on what the municipality values: fewer letters or more people
    reached. You already write it that way, so just drop the hint that one model "scores better".
- **Add the theory check.** With FN = 3 and FP = 1, the optimal cutoff for calibrated probabilities
    is 1 / (1 + 3) = 0.25. Your CV cutoffs (0.30 and 0.20) are on either side of it. That is worth
    one sentence.
- **Report both trivial policies.** "Send no letters" costs 489. "Send everyone a letter" costs
    774 on the test set (all 774 frequent users). Showing that the model beats both makes the result
    much stronger.

##### Clarity and assistant log · 7/10

- **The prose is the clearest in the group.** A reader with no ML background could follow it.
- **The assistant log needs rejections.** Every row says "kept" or "checked" (cell 13). The course
    guide is explicit: a log with no rejections is a weak log. What did the assistant get wrong? Which
    suggestion did you not take? Did you question the KNN grid it proposed? Even small corrections
    count.

#### Priorities for the final delivery (due Thu 26 Nov)

1. **Freeze the test set** and move every comparison to out-of-fold predictions (see below).
2. **Fix the KNN grid** and print the full CV tables for both models.
3. **Three families of methods:**
     - your logistic regression;
     - a **random forest or gradient boosting** (Session 6), since age × country and age ×
         activity interactions are likely here;
     - **LASSO** (Session 7), or a **register-only model** (age, area, household size: what a
         municipality really holds) compared with the full one. That turns your leakage assumption in
         cell 12 into a result.
4. **Quantify the recommendation.** For example: "per 1,000 letters the model reaches N infrequent
     users vs. 174 at random", with the cost assumptions stated and, ideally, results by country.
5. **A reproducible data path and a real assistant log.**

</details>


### One rule for everyone: the test set

All three Checkpoint 1 notebooks used the test set more than once. That happens to almost everyone
the first time, and it is easy to fix. The same deduction (−3 in *Pipeline and validation*) applies
to all three projects, so being honest about it cost you nothing extra.

For the final delivery:

1. **Define one `cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)` near the top** and pass
     that same object to every `GridSearchCV`, `cross_val_score` and `cross_val_predict`. The final
     rubric asks for a comparison "with cross-validation on the same splits", and this is how you get it.
2. **Do every comparison on out-of-fold predictions from the training set.** That covers model vs.
     model, threshold vs. threshold and cost ratio vs. cost ratio. `cross_val_predict(..., method="predict_proba")` gives you
     one honest probability per training row, and you can compute any confusion matrix, cost or
     curve from it.
3. **Touch the test set once,** at the very end, for the model and threshold you have already chosen.
     Print that single result and do not change anything after seeing it.
4. **Say it in the report:** your test set was already seen in Checkpoint 1, so the final test number
     is slightly optimistic. One sentence is enough. It is a strength, not a weakness.

Before you submit, run **Runtime → Restart and run all** and check that every number in your text
matches a printed output.

