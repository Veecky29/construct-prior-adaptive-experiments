# Evaluating Official Digital Twins Beyond Average Treatment Effects

**Working title, provisional.** It will be revised if the exposition or the contribution needs a tighter label. The title is not a claim that the result is already known.

Working draft for a *Marketing Science* manuscript. No new estimator is proposed. The empirical work uses only the public Twin-2K-500 release; no new human subjects were recruited, and no new large-language-model calls were made.

## Abstract

Toubia, Gui, Peng, Merlau, Li, and Chen (2025) introduce Twin-2K-500 and evaluate official digital twins on item-level accuracy and on whether they “replicate” average treatment effects. For anchoring, their Table 3 records a success when the average prediction is higher with a large anchor than with a small one. Under the paper’s focused specification — a text persona with GPT-4.1-mini, at temperature 0 — that rule is satisfied for the redwood-tree item by a gap of 0.59 feet, against a human gap of about 593 feet. The check mark is consistent with the printed rule and is not a mapping error. It shows that a sign-and-significance standard can record replication when the magnitudes are not comparable.

We extend the official evaluation from average effects to moderators and individual treatment effects, and we provide a human-side methods comparison on the same public panel. On a locked set of 14 theory-motivated moderators, ordinary-least-squares interactions, a lasso of interactions, double machine learning, and a default causal forest are compared, with Wave 4 used as a same-condition retest rather than as a new randomization. The default forest recovers average effects but over-smooths relative to the ordinary-least-squares interaction surface. Official headline twins do not reliably recover human moderation or individual-treatment-effect surfaces: the correlation of 140 locked interaction coefficients is 0.11. A supporting analysis of the 40-product random-price task compares a mixed logit with gradient boosting on a predictive criterion and an inverse-probability-weighted profit criterion. Gradient boosting predicts better in both waves; the policy ranking flips between waves. We report both criteria and do not crown a single winner. The Wave-4 heterogeneity cut follows a data-dependent shrink of the moderator set and is not a blank-slate pre-registration.

## 1. Introduction

Marketing decisions that assign an action to a person — a message, a price, a product recommendation — depend on more than an average treatment effect. They depend on whether treatment effects vary in a stable way, and on whether a model of that variation is faithful enough to use. At the same time, large language models are increasingly used to simulate respondents. Toubia, Gui, Peng, Merlau, Li, and Chen (2025) introduce Twin-2K-500, a public panel of 2,058 people who answered more than 500 questions, together with official digital-twin simulations of those people. Their initial evaluation has two layers that are easy to report and easy to remember: item-level accuracy (71.72% for the specification they focus on, about 88% of the human test–retest benchmark) and a table of check marks for whether twins “replicate” known average treatment effects (their Table 3).

Those checks answer a limited question. For the anchoring experiments, Table 3 records a success when the average prediction is higher with a large anchor than with a small anchor (Toubia et al. 2025, Section 5.2 and Table 3). Under the official headline specification — a text persona with GPT-4.1-mini, at temperature 0 — that rule is satisfied for the redwood-tree item by a gap of 0.59 feet (379.13 versus 378.54, Welch *t* = 2.71, *p* = 0.0069). The same contrast among humans is on the order of 593 feet in the first administration (805.10 versus 212.18). The twins’ answers concentrate on 350, 379, or 380 feet, near the factual height of Hyperion. The check mark is therefore consistent with the rule printed in Table 3, and it is not a mapping error or a misidentified specification. It is a reminder that a sign-and-significance rule can record “replication” when the magnitudes are not comparable. The African-countries item in the same pair, by contrast, shows no anchoring among twins, as the original paper already reports.

For targeting and other uses of digital twins as simulated people, the more relevant objects are moderators and individual treatment effects. Toubia et al. (2025) present Twin-2K-500 as a data set for later work, and they encourage research on heterogeneous treatment effects. This paper takes that invitation on the public release, without recruiting new subjects and without new model calls. The official files already contain twin predictions. We ask two questions.

First, on the human data alone, when do standard causal-machine-learning tools recover heterogeneity, and when do they over-smooth it? The marketing literature already contains carefully identified applications of double machine learning and causal forests, and it also contains results in which personalization is weak or an observational estimator is misleading relative to experiments (Ellickson, Kar, and Reeder 2023; Gordon, Moakler, and Zettelmeyer 2023; Yoganarasimhan, Barzegary, and Pani 2023; von Zahn et al. 2025). Those papers do not settle the method question for a medium-*N*, high-*X* survey-experiment panel with a same-condition retest. We compare ordinary-least-squares (OLS) interactions, a lasso of interactions, double machine learning (Chernozhukov et al. 2018), and a default causal forest (Wager and Athey 2018; Athey, Tibshirani, and Wager 2019) on a locked set of 14 theory-motivated moderators, and we use Wave 4 as a stability check. Wave 4 repeats the same experimental condition; it is not a new randomization. A default forest recovers average effects but shrinks individual treatment effects sharply relative to the OLS interaction surface. For the framing experiment, an average effect of about 0.99 Likert points arrives with an individual-effect standard deviation of 0.051, and every person in the complete-case sample is assigned the same sign. Changing the leaf size or expanding the covariate set changes the degree of shrinkage, not the qualitative conclusion. We do not introduce a new estimator to make the forest look more heterogeneous.

Second, do official headline twins recover that human heterogeneity, or only a subset of average effects? On the locked moderator set, the correlation between twin and human OLS interaction coefficients is 0.11, and only 58.6% of the 140 interactions have the same sign. Person-level forest effects are weakly related or wrong-signed in several experiments. Headline twins can match or miss average effects in the pattern the data paper already discussed, with the redwood-magnitude caveat above. They do not reliably recover human moderation or individual-treatment-effect surfaces.

A supporting analysis on the 40-product random-price task compares a random-coefficient (mixed) logit with a gradient-boosting classifier, using a person-level holdout within Wave 3 and a same-price confirmation in Wave 4. The mixed logit converges on CPU and implies substantial unobserved price sensitivity. For new people, integrating out the mixing distribution does not improve hold-out prediction relative to a product-fixed-effects logit (area under the curve about 0.803 in both cases). Gradient boosting predicts better in both waves (0.823 in Wave 3, 0.827 in Wave 4). An inverse-probability-weighted profit criterion, under the maintained assumption that marginal cost equals 50% of the regular price, ranks the methods differently in the two waves. We report both criteria and both waves, and we do not crown a single winner after seeing Wave 4.

The empirical work stays inside what the public files will support. Cognitive scores in Wave 1 are measured in the same wave as some of the experiments, so moderator results should not be read as effects of pre-treatment covariates. Seventy-nine price strings have duplicate product keys (72 with conflicting prices); the pricing results use 1,979 complete cases and do not drop the others silently. Official Table 3 lists probability matching as a within-subject experiment, but in the release each person completed only the cards or the dice item. A first-pass screen of 490 OLS interactions was seen before the 14-moderator set was locked; the Wave-4 check is therefore a stability cut after a data-dependent shrink, not a blank-slate pre-registration. Loss aversion is kept out of the locked set and is used only as robustness. We also record, rather than quietly “correct,” two discrepancies with the official web appendix: the printed first-administration redwood means (839.18 and 165.00) equal the standard deviations we compute, while our means are 805.10 and 212.18 and the printed *t* matches; and less-is-more question 3 does not match the printed means or *F* statistic, although questions 1 and 2 do.

Section 2 describes the data, the official twin specification, the locked moderator set, and the pricing design. Section 3 reports the human methods comparison (Study 1). Section 4 extends the official twin evaluation to moderation and individual treatment effects (Study 2). Section 5 reports the pricing comparison. Section 6 discusses implications and limits.

## 2. Research setting

### 2.1. Data

We use the official Twin-2K-500 release (Toubia et al. 2025), hosted on Hugging Face and licensed CC BY 4.0, pinned at revision `f883165a3026fde855dfd448e0cd16443ab257b6`. The estimation sample is the 2,058 respondents who completed all four waves. Demographics match the paper’s Table A1 (for example, 1,044 women, 50.73%). Wave 4 repeats earlier tasks under the same experimental condition, which we use as a retest and, for prices, as a same-price confirmation. We do not treat Wave 4 as a new randomized experiment.

The release contains between-subject heuristics-and-biases experiments, several within-subject tasks, constructed psychological and economic measures, and official digital-twin predictions under multiple specifications. Treatment assignment for the between-subject tasks, recovered from non-missing condition-specific items and cross-checked against Wave-4 condition fields, agrees for all 2,058 people. In the 40-product random-price task, Wave 4 uses the same person-specific prices as Wave 3; the survey slots `QID9_1` through `QID9_40` are display order, not fixed product identifiers.

### 2.2. Official digital twins

Toubia et al. (2025, Section 5) focus, for their initial analyses, on a text-format persona with GPT-4.1-mini. Online Appendix A.2 states that this condition uses temperature 0; a separate “default temperature” row in their Table 2 uses temperature 0.7 and is not the focused specification. Official accuracy summaries in the Text Persona folder give a mean accuracy of 0.717, matching the paper’s 71.72% at three-decimal precision; the default-temperature folder matches 71.24%. In the public release, the dataset-card “default” folder is byte-identical to the Text Persona and GPT-4.1-mini folder. All twin results in this paper use that headline specification. We do not make new model calls.

Other official specifications can produce larger redwood gaps. In exploratory checks of those files we obtained, for example, about +290 feet under Gemini-Flash 2.5, +356 feet under a fine-tuned specification, and +61 feet under a persona-summary specification. Those rows are not the focused initial-analysis specification, and we do not use them to restore Table 3’s check mark.

### 2.3. Experiments and the locked moderator set

Study 1 and Study 2 use the same ten two-arm, between-subject contrasts: base-rate neglect, outcome bias, sunk cost, an Allais-type contrast, framing, the Linda conjunction item, anchoring on the number of African countries in the United Nations, anchoring on the height of the tallest redwood, absolute versus relative savings, and a myside item. Allais is coded as the first listed option and is a design contrast, not a common outcome scale. Anchoring outcomes are heavy-tailed; a winsorized sensitivity at the Wave-3 1st and 99th percentiles is reported separately and is not mixed into the primary 140-test family.

Before a new Wave-4 heterogeneity cut, we lock 14 theory-motivated moderators (Table 1): numeracy, a cognitive-reflection test, syllogistic reasoning, financial literacy, crystallized and fluid cognitive scores, need for cognition, discounting, present bias, risk aversion, political ideology, GREEN values, age, and an indicator for female. The set is theory-motivated in the Stanovich–West tradition for heuristic-and-bias tasks, in economic preference for time and risk, and in ideology and values for myside judgment, with age and sex as basic demographics. Female is coded 1 if the Qualtrics `sex` field equals 2 (1,044 of 2,058) and 0 if it equals 1 (1,014).

This lock is not a pre-registration from a blank slate. A first-pass screen of 490 OLS interactions (27 Benjamini–Hochberg hits, 6 Bonferroni hits, with Wave-4 stability already inspected for those 27) had already been seen. The lock file was written before the new Wave-4 cut on the shrunk set. Surprise first-pass moderators that were not in the theory core — including mental accounting, agency, RFS, VI, communion, overplacement, agreeableness, and BES — were not added. Loss aversion was excluded: the official score is numeric for only 664 people and is recorded as `"no switch"` for 67.7% of the sample, and that label mixes opposite tails of the identifying multiple-price list. A recode of the identifying list is used only as robustness and is not added to the locked 14. Wave-1 cognitive scores are concurrent with some Wave-1 experiments; locking the set does not turn them into pre-treatment covariates.

The locked family has 140 OLS tests (10 experiments × 14 moderators) on Waves 1–3. We report raw *p* < 0.05 counts, Benjamini–Hochberg (1995) false-discovery-rate *q* < 0.05, and Bonferroni (*p* × 140) < 0.05. We do not present the earlier 490-test screen as confirmatory.

**Table 1.** Locked moderators (*k* = 14).

| Moderator | Role in the locked set |
| --- | --- |
| Numeracy | Cognitive sophistication / statistical literacy |
| Cognitive reflection (CRT-2) | Same cognitive tradition |
| Syllogistic reasoning | Deductive / belief-bias related reasoning |
| Financial literacy | Quantitative / financial literacy |
| Crystallized cognitive ability | Cognitive ability |
| Fluid cognitive ability | Cognitive ability |
| Need for cognition | Motivation to engage in effortful processing |
| Discounting | Time preference |
| Present bias | Time preference |
| Risk aversion | Risk preference |
| Political ideology | Myside / politically valenced judgment |
| GREEN values | Identity-relevant attitudes |
| Age | Demographic control / possible experience moderator |
| Female | Sex |

### 2.4. Pricing task

Prices in the 40-product task are randomized over an 11-point grid from 0% to 200% of the regular price. The primary pricing sample drops the 79 people with duplicate keys in the price string and uses 1,979 people. All 79 still have 40 unique product indices; 72 have conflicting prices for a repeated key. A first-price-wins parse can include them and is used only as a Wave-3 descriptive note (purchase rate 0.463 versus 0.429 on the clean file). They are not added to the locked hold-out split.

A person-level 80/20 hold-out within Wave 3 (seed 20261128; 1,583 training people and 396 hold-out people) is used to compare a product-fixed-effects logit, mixed logits with a random price coefficient and, in one specification, a random intercept, and a histogram gradient-boosting classifier. Hold-out person identifiers were saved, and Wave-4 purchase outcomes were opened only after the Wave-3 hold-out comparison had been written down. Wave 4 is a same-price confirmation: models are not refit. The profit criterion is illustrative. Marginal cost is set to 50% of the regular price, profit is (price − cost) × purchase, and policy value is an inverse-probability-weighted mean of realized profit among hold-out rows whose randomized price equals the model’s recommended grid point. It is seller profit under that assumption, not a consumer-surplus integral.

### 2.5. What this setting will not support

Several limits are features of the public design rather than problems we can remove. Wave-1 cognitive measures are concurrent with some Wave-1 experiments. Probability matching is between-subject in the files (1,032 cards, 1,026 dice) despite the within-subject label in official Table 3. Less-is-more question 3 does not match the printed appendix, and we do not recode the item to force a match. Printed first-administration redwood means in the web appendix (p. 45) are treated as a typo, as described below; we quote computed means. These points belong in the paper as limits and documentation, not as the contribution.

## 3. Study 1: Human heterogeneity and a methods comparison

### 3.1. Design

On the locked 14 moderators we compare four ways of talking about heterogeneity: OLS interactions with HC1 standard errors, a lasso of interactions, linear double machine learning for average effects, and a default causal forest. Forest hyperparameters are those of an earlier first pass and are not retuned to find heterogeneity: 200 trees, a minimum leaf size of 40, and seed 20261128, with gradient-boosting nuisance models of depth 2 and 80 trees. A pre-stated leaf-size grid of 20, 40, and 80, and a broader covariate set (the first-pass feature list, minus loss aversion, on four experiments), are reported in full. No run is kept or dropped because it did or did not “find” heterogeneity. Complete-case forests and double machine learning use 1,821 people.

Wave 4 is a same-condition stability check of the Waves 1–3 estimates, not a confirmation of a pre-registered discovery set.

### 3.2. Locked OLS interactions and Wave-4 stability

Of the 140 locked tests on Waves 1–3, 44 have raw *p* < 0.05, 22 survive Benjamini–Hochberg, and 9 survive Bonferroni. Among the 22 Benjamini–Hochberg hits, 21 keep their sign in Wave 4, 18 remain *p* < 0.05, and the correlation of interaction coefficients is 0.81.

Two exceptions belong in the same paragraph. Redwood × female does not hold in Wave 4: the Waves 1–3 coefficient is +86.7 (*p* = 0.001), and the Wave-4 contrast is near zero and opposite in sign (*p* = 0.78). We do not treat sex as a confirmed redwood moderator. Absolute-versus-relative savings × discounting, one of the nine Bonferroni hits, keeps its sign but has Wave-4 *p* = 0.19, so it is not a re-significant confirmation on the retest.

The eight Bonferroni hits that remain Wave-4 *p* < 0.05 are base rate × numeracy, cognitive reflection, syllogism, financial literacy, and fluid ability; outcome bias × fluid ability; sunk cost × fluid ability; and redwood × numeracy. Other Benjamini–Hochberg hits that keep their sign and remain Wave-4 *p* < 0.05 include crystallized ability on the base-rate and absolute-versus-relative-savings contrasts, ideology and GREEN values on the myside item, and age on outcome bias. These are stability results after a lock that already knew the first-pass screen, not a fresh discovery from a blank-slate pre-registration.

A separate 28-test family winsorizes the two anchoring outcomes at the Wave-3 1st and 99th percentiles (redwood 50–3,000 feet; African countries 0–100). It yields 10 raw hits, 7 Benjamini–Hochberg hits, and 5 Bonferroni hits; all 7 Benjamini–Hochberg hits keep their sign in Wave 4, and 5 remain *p* < 0.05. This family is not pooled into the primary 140 tests.

### 3.3. Lasso, double machine learning, and default causal forests

A cross-validated lasso on standardized moderators and treatment-by-moderator interactions usually includes the ordinary-least-squares Benjamini–Hochberg hits, with some exceptions (for example, it misses syllogism on the base-rate item). It also selects many additional coefficients that were not Benjamini–Hochberg significant, including five framing interactions, ten Linda interactions, and twelve outcome-bias interactions. Sign stability on Wave 4 among the Wave-3 nonzero interactions is only moderate (4 of 9 for base rate, 1 of 5 for framing, 3 of 6 for myside, 10 of 11 for sunk cost). The lasso is more liberal than Benjamini–Hochberg OLS and is less stable on the retest.

Linear double machine learning and the causal forest recover average treatment effects that are close to the OLS averages on the same complete cases. The useful contrast is not the average, but the dispersion of individual treatment effects. Table 2 reports forest averages, the standard deviation of individual effects, the 10th–90th percentile range, and the share of people with a positive individual effect, all at the pre-stated leaf size of 40.

**Table 2.** Default causal forests on the locked 14 moderators (minimum leaf size 40, complete cases *n* = 1,821).

| Experiment | OLS ATE | Forest ATE | ITE SD | ITE 10th–90th pct. | Share ITE > 0 | ITE SD / \|ATE\| |
| --- | ---: | ---: | ---: | --- | ---: | ---: |
| Framing | 0.98 | 0.99 | 0.051 | 0.92 to 1.05 | 1.00 | 0.05 |
| Allais | −0.27 | −0.26 | 0.018 | −0.28 to −0.24 | 0.00 | 0.07 |
| Absolute vs. relative savings | 0.40 | 0.39 | 0.037 | 0.34 to 0.44 | 1.00 | 0.09 |
| Outcome bias | 0.76 | 0.72 | 0.088 | 0.59 to 0.83 | 1.00 | 0.12 |
| Linda | 0.94 | 0.92 | 0.079 | 0.81 to 1.02 | 1.00 | 0.09 |
| Myside | 0.37 | 0.36 | 0.068 | 0.27 to 0.45 | 1.00 | 0.19 |
| Sunk cost | −4.19 | −4.31 | 0.49 | −4.91 to −3.60 | 0.00 | 0.12 |
| Base rate | 16.29 | 15.84 | 2.85 | 12.1 to 19.8 | 1.00 | 0.18 |
| Anchor, African countries | 22.63 | 32.69 | 12.21 | 20.1 to 50.6 | 1.00 | 0.37 |
| Anchor, redwood | 568.1 | 558.0 | 38.1 | 509 to 610 | 1.00 | 0.07 |

For most bounded or Likert outcomes, individual-effect dispersion is small relative to the average, and almost every person is assigned the same sign. The framing case is the cleanest illustration: an average of 0.99 arrives with a standard deviation of 0.051, and the entire 10th–90th percentile range lies well above zero. This is the same pattern obtained in the earlier, larger feature set; it is not an artifact of using 47 covariates.

The pre-stated leaf-size grid changes the degree of shrinkage but does not create sign heterogeneity. Framing individual-effect standard deviations are 0.038, 0.051, and 0.072 at leaf sizes 80, 40, and 20; the share of positive effects remains 1.00. Allais standard deviations are 0.012, 0.018, and 0.028; every individual effect remains negative. A broader feature set, on four experiments, made individual-effect standard deviations smaller, not larger (framing 0.039 versus 0.051; myside 0.044 versus 0.068; sunk cost 0.29 versus 0.49; outcome bias 0.075 versus 0.088). A larger covariate set made the default forest more over-smooth, which is consistent with heavier regularization in a higher-dimensional feature space, not with hidden sign-crossing heterogeneity that the locked set missed.

Wave-4 correlations of person-level forest effects (same people, same assignment, retest outcome) are high where OLS also found stable magnitude moderation (base rate 0.86, absolute-versus-relative savings 0.88, redwood 0.82, myside 0.78, sunk cost 0.78, outcome bias 0.75), moderate for Linda (0.52) and African anchoring (0.36), weaker for Allais (0.28), and essentially zero for framing (0.018). The framing surface is a tight band around +1 that does not stably rank people on the retest. That is the over-smoothing diagnosis, not a missed large interaction.

### 3.4. How to read the comparison

OLS with a Benjamini–Hochberg correction mostly detects same-sign *magnitude* moderation — for example, a larger base-rate contrast among more numerate respondents — not widespread sign-crossing individual effects. Default causal forests recover the averages but shrink those magnitude patterns toward the average, so individual-effect standard deviations look small even when some OLS interactions are real and retest-stable. This is over-smoothing relative to the OLS interaction surface, not evidence that the average is wrong, and not a reason to invent a new estimator so that the forest looks more heterogeneous. We did not retune the forest until it reproduced the OLS hits.

The comparison sits next to a literature that already disagrees about when causal machine learning helps targeting. Ellickson, Kar, and Reeder (2023) use double machine learning to recover component effects of targeted promotions. von Zahn et al. (2025) use a causal forest to target a green nudge. Yoganarasimhan, Barzegary, and Pani (2023) find that causal forests and related tools can underperform a simple uniform policy in a free-trial experiment because they do not personalize enough without overfitting. Gordon, Moakler, and Zettelmeyer (2023) show that observational double machine learning need not recover experimental advertising effects. Twin-2K-500 does not adjudicate those field settings. It does show, on a public, medium-*N* panel with a same-condition retest, that an off-the-shelf forest can be a poor description of magnitude moderation even when it matches the average treatment effect.

### 3.5. Robustness: a recode of loss aversion, kept outside the lock

Official loss aversion is numeric for 664 people and matches Table A2 of the web appendix (mean 0.97, standard deviation 0.66, median 0.89, minimum 0.06, maximum 6.35). The remaining 1,394 people (67.7%) are coded `"no switch"`. That string is not one behavior: 742 people always take the identifying 50/50 lottery, 263 always take $0, and others have a switch on that list but no official coefficient, often because the gain- and loss-domain lists did not yield the slopes the official formula needs. A single “no switch” dummy would mix opposite tails with pipeline missingness. We do not reconstruct official λ with a new structural estimator.

The robustness measure is a censored switch point on the identifying list only (a 50/50 of +*x* and −$8 versus $0, with *x* from 7 to 20). Always taking the lottery is coded 6.5, a unique expected switch is the midpoint of the last sure amount and the first lottery, always taking $0 is coded 20.5, and inconsistent patterns (*n* = 164) are missing. Higher values mean more loss aversion on this list. The measure is observed for 1,894 people (mean 10.88, median 8.50). Among the 607 people who have both this measure and official λ, the correlation is −0.10. The recoding rule was written before new interactions were computed. The measure is not added to the locked 14, and the 140-test family is not reopened.

In a 10-test family, there is one raw *p* < 0.05 (base rate, interaction +2.67, *p* = 0.010) and zero Benjamini–Hochberg or Bonferroni hits. That raw contrast keeps its sign in Wave 4 but has *p* = 0.46. Official λ on the 664 complete cases yields zero raw *p* < 0.05. Adding the recoded measure as a covariate does not overturn the 22 locked Benjamini–Hochberg hits: all 22 keep their sign and remain *p* < 0.05, with a median relative change in the treatment-by-moderator coefficient of about 10%. Adding it to the locked forest does not remove over-smoothing (framing individual-effect standard deviation 0.039 versus 0.051; still no sign heterogeneity). Excluding official loss aversion did not hide a major moderator of these ten experiments under the pre-stated recode and corrections. We do not promote the recode to a confirmatory finding.

## 4. Study 2: Official twins beyond average-effect check marks

### 4.1. What Table 3 requires, and the redwood magnitude gap

Section 5.2 of Toubia et al. (2025, p. 1452) states that the test is whether simulated twins “replicate the average treatment effects” from the included studies. For anchoring and adjustment, the Prediction column of Table 3 (p. 1453) is only: “Average prediction higher with large vs. small anchor.” The body text then says that the digital twins “replicate the effect when asking participants to estimate the height of the highest redwood tree,” and marks Table 3 as successful for redwood and unsuccessful for the African-countries item.

There is no magnitude, standardized-effect, or comparability requirement in Table 3. We recompute the official headline-specification predictions after checking the official column map (Q168 to `QID168_TEXT`, Q170 to `QID170_TEXT`). Twins fill exactly one numeric redwood cell per person: 1,049 in the low-anchor arm (85 feet) and 1,009 in the high-anchor arm (1,000 feet), with no dual-arm fills. Assignment agrees with Waves 1–3 and Wave 4 for every person. Twin answers take only three values: 350, 379, or 380 feet. The high-anchor mean is 379.13 (standard deviation 2.96) and the low-anchor mean is 378.54 (standard deviation 6.39). The average treatment effect is 0.59 feet (Welch *t* = 2.71, *p* = 0.0069). The *t* statistic is significant only because the answers are nearly constant. The human first-administration contrast we compute is 805.10 versus 212.18, a gap of about 593 feet (standard deviations 839.18 and 165.00, Welch *t* = 22.04). Official task-level correlation between twins and humans for “anchoring and adjustment” is 0.022, with accuracy 0.630, which is consistent with near-constant, factually informed guesses. On the binary more/less items, every twin in the low arm says “more than 85” and every twin in the high arm says “less than 1,000”: that is factual knowledge, not a several-hundred-foot shift in the numeric estimate.

Under Table 3’s printed rule, 379.13 > 378.54 and a detectable *t* would receive a check mark. The article does not report the twin redwood means. The substantive issue is the coarseness of the rule relative to a several-hundred-foot human contrast, not a misidentified specification and not a column-mapping error.

Two documentation points about the official web appendix belong here so that they are not silently “corrected.” On appendix p. 45, the printed first-administration redwood “means” are 839.18 and 165.00, with *t* = 22.03. Those printed means are exactly the standard deviations we compute; our means are 805.10 and 212.18, and the printed *t* matches. The second administration, printed as 824.01 versus 213.17 with *t* = 20.80, matches our Wave-4 means and *t* exactly. We quote the computed first-administration means and treat 839.18 and 165.00 as a typo. Less-is-more questions 1 and 2 match the appendix in both waves. Question 3 does not: for Waves 1–3 we compute 4.314, 4.668, and 4.671, *F*(2, 2055) = 15.33, against printed 4.44, 4.75, and 4.74, *F* = 11.19. We do not recode the item to force a match, and we do not treat question 3 as verified against the appendix.

### 4.2. Average effects under the headline specification

Table 3 reports human and headline-twin averages for the ten experiments, using human assignment from Waves 1–3. Several patterns already noted by Toubia et al. (2025) reappear. Sunk-cost twins reverse the human effect (14.48 versus 10.56, against human 10.64 versus 14.88), which matches the paper’s statement that the sunk-cost effect “was actually reversed with the digital twins.” African-country twins collapse to about 54, matching the paper’s claim of factually correct answers and no anchoring. Outcome bias and Allais also collapse; Allais twins are constant, so a person-level correlation is undefined. Omission avoidance is 4.03% (83 of 2,058), matching the paper’s 4.0%. Framing is the case in which the average is essentially matched in magnitude (about one Likert point) even though the item-level correlation is only 0.14. Base rate, Linda, and absolute-versus-relative savings show same-sign averages with imperfect person-level correlation. The redwood row is the case in which a check-mark rule and a magnitude comparison come apart.

**Table 3.** Human and official headline-twin average treatment effects (Waves 1–3 human assignment, *N* = 2,058).

| Experiment | Human means (treated / control) | Human ATE | Twin means | Twin ATE | Twin–human Pearson |
| --- | --- | ---: | --- | ---: | ---: |
| Base rate (70 vs. 30) | 68.01 / 52.17 | 15.84 | 64.22 / 30.03 | 34.19 | 0.28 |
| Outcome bias | 1.66 / 0.88 | 0.78 | 1.990 / 1.992 | −0.002 | 0.03 |
| Sunk cost | 10.64 / 14.88 | −4.25 | 14.48 / 10.56 | +3.92 | −0.16 |
| Allais (first option) | 0.43 / 0.69 | −0.26 | 1.00 / 1.00 | 0 | — |
| Framing (loss vs. gain) | 3.84 / 2.85 | 0.99 | 3.00 / 2.01 | 1.00 | 0.14 |
| Linda | 3.38 / 2.43 | 0.95 | 4.15 / 2.68 | 1.47 | 0.27 |
| Anchor, African countries | 48.22 / 26.36 | 21.85 | 53.951 / 53.946 | 0.005 | 0.007 |
| Anchor, redwood | 805.10 / 212.18 | 592.91 | 379.13 / 378.54 | 0.59 | −0.01 |
| Absolute vs. relative savings | 0.74 / 0.34 | 0.39 | 0.95 / 0.22 | 0.73 | 0.29 |
| Myside | 4.46 / 4.11 | 0.34 | 4.96 / 4.82 | 0.14 | 0.17 |

### 4.3. Moderation and individual treatment effects

For targeting, the question is whether official twins recover human *heterogeneity*, not only a subset of averages. We estimate the same locked 14 interactions on official headline-twin outcomes, using human assignment, and we fit the same default forest to twin outcomes. No new model calls are made.

Of the 140 OLS interactions, 82 (58.6%) have the same sign as the human Waves 1–3 estimates, and the correlation of interaction coefficients is 0.11. Of the 44 human interactions with raw *p* < 0.05, 26 have the same sign on twins. This is not a close recovery of the human moderation surface.

Twin forests recover the average-effect pattern already in Table 3: collapsed outcome bias, Allais, African anchoring, and redwood; reversed sunk cost; large base-rate and framing averages. Person-level correlations with the human forest are weak or wrong-signed in several experiments (base rate −0.11, Linda −0.15, absolute-versus-relative savings −0.53), with only modest positives for sunk cost (0.38) and framing (0.31). Dispersion often does not match either. Framing individual-effect standard deviation is 1.02 among twins and 0.05 among humans; African anchoring is 0.03 among twins and 12.2 among humans. Those gaps follow from near-constant twin outcomes on some tasks and different residual variation on others.

Headline twins can match or miss average effects in the pattern the data paper already discussed, with the redwood-magnitude caveat in Section 4.1. They do not reliably recover human moderation or individual-treatment-effect surfaces on the locked set. That is a natural extension of twin evaluation beyond item accuracy and Table 3’s check marks, and it does not require a new estimator. The conclusion is descriptive of the official headline specification. It is not a claim about every possible persona format, temperature, or later model.

## 5. Supporting evidence: mixed logit and machine learning on randomized prices

The 40-product random-price task is a different kind of comparison: a structural random-coefficient logit versus a machine-learning classifier, on an 11-point randomized price grid, with both a predictive criterion and a policy criterion, and with a same-price confirmation in Wave 4. It is supporting evidence, not a third main study, and we do not crown a winner after seeing Wave 4.

Both mixed logits converge on CPU. A random price coefficient yields μ_β = −2.03 and σ_β = 0.93. Adding a random intercept yields μ_β = −2.11, σ_β = 0.86, and σ_u = 1.01. The mixing standard deviations are large relative to the mean price coefficient: there is substantial unobserved heterogeneity in price sensitivity. For new people, however, integrating out that mixing distribution does not improve hold-out prediction relative to a product-fixed-effects logit. Wave-3 hold-out areas under the curve are 0.803 for the fixed-effects logit and about 0.803 for both mixed logits. That is the expected estimand: the hold-out probability uses the mixing distribution, not a person-specific posterior. The fixed-effects logit is ℓ2-penalized; the mixed logits are unpenalized maximum likelihood, so slope magnitudes are not digit-for-digit comparable.

Table 4 reports Wave-3 hold-out prediction and inverse-probability-weighted profit, and the Wave-4 confirmation of the same models and the same recommended prices. Histogram gradient boosting has the best predictive metrics in Wave 3 (area under the curve 0.823, log-loss 0.509, Brier score 0.169; training area under the curve 0.883) and the best product-level policy value in Wave 3 (1.675, versus 1.588 for the mixed logit with a random intercept, 1.423 for the fixed-effects logit, and 1.377 for always charging the regular price). A personalized boosting policy is worse than the product-level boosting policy (1.547), a caution against treating person-specific prices as automatically better. Predicted profit at the observed random prices is better calibrated for boosting (0.430 versus realized 0.367) than for the logits (0.54–0.58).

Wave-4 prices match Wave 3 on 100% of the 15,840 hold-out person–product rows. Purchase outcomes agree on 84.2% of those rows (hold-out purchase rates 0.419 then 0.433). The predictive ranking is unchanged: boosting 0.827, the fixed-effects logit 0.805, and the mixed logits about 0.804. The policy ranking flips. With the same recommended prices and the same cost assumption, the mixed logit with a random intercept has inverse-probability-weighted profit of 1.671, the price-only mixed logit 1.636, boosting 1.629, and the fixed-effects logit 1.537. Gradient boosting leads on prediction in both waves; the policy ranking is split across waves. We report both criteria and both waves, under the stated cost assumption, and we do not pick a single winner after seeing Wave 4.

**Table 4.** Pricing comparison on the Wave-3 person-level hold-out (*n* = 396 people, 15,840 rows) and Wave-4 same-price confirmation. Profit is inverse-probability-weighted seller profit per row under the assumption that marginal cost equals 50% of the regular price. Policies are product-level unless noted.

| Model | Wave-3 AUC | Wave-3 IPW profit | Wave-4 AUC | Wave-4 IPW profit |
| --- | ---: | ---: | ---: | ---: |
| Logit with product fixed effects | 0.803 | 1.423 | 0.805 | 1.537 |
| Mixed logit, random price | 0.802 | 1.389 | 0.804 | 1.636 |
| Mixed logit, random price and intercept | 0.803 | 1.588 | 0.804 | 1.671 |
| Histogram gradient boosting, product-level policy | 0.823 | 1.675 | 0.827 | 1.629 |
| Histogram gradient boosting, personalized policy | 0.823 | 1.547 | — | — |
| Always regular price (*r* = 1) | — | 1.377 | — | — |

## 6. Discussion

The public Twin-2K-500 release will support more than a second look at item-level accuracy and average-effect check marks. It will also support a disciplined comparison of how human treatment effects vary, how off-the-shelf causal forests describe that variation, and how official digital twins recover it.

Three implications follow from the results we are prepared to defend. First, a table of check marks is too coarse a standard if digital twins are to stand in for people in decisions that depend on magnitudes. Under the official headline specification, the redwood item satisfies Table 3’s printed rule with a 0.59-foot gap; the human gap is about 593 feet. Saying so does not require claiming that the original paper miscomputed the check mark. The rule and the magnitude question are simply different.

Second, official headline twins, as released, are not yet a substitute for human heterogeneity. They can match some averages, miss or reverse others, and still fail to recover the locked moderation surface or the person-level forest surface. Anyone who wants to use these twins for targeting, personalization, or simulated A/B tests that depend on who is treated should check those objects, not only accuracy and a sign test for the average.

Third, a default causal forest can be a poor summary of magnitude moderation even when it matches the average treatment effect. In this panel, ordinary-least-squares interactions find retest-stable differences in *how large* a same-sign effect is. The forest shrinks those differences until almost everyone is assigned the same sign. That finding aligns with existing caution about forests as automatic policy learners (Yoganarasimhan, Barzegary, and Pani 2023) without contradicting applications in which a forest is useful for targeting (von Zahn et al. 2025). It is a documented limitation of the default forest on these data, not a brief for a new estimator.

The pricing comparison is consistent with the same caution about single-criterion rankings. A mixed logit can recover substantial unobserved price sensitivity and still not beat a product-fixed-effects logit at predicting purchases by new people. Gradient boosting predicts better in both waves, but an inverse-probability-weighted profit ranking under a transparent cost assumption flips between Wave 3 and Wave 4. Predictive fit and policy value are different objects; a same-price retest can change the latter even when it leaves the former in place.

The limits of the design should travel with these claims. Wave-1 cognitive scores are concurrent with some of the experiments. The Wave-4 heterogeneity cut follows a data-dependent shrink of the moderator set; it is a stability check, not a blank-slate pre-registration. Loss aversion remains outside the locked set. Seventy-nine messy price strings are documented and are not silently dropped. Twin conclusions are about the official headline specification, not about every later model. Less-is-more question 3 remains unmatched to the printed appendix. Probability matching is between-subject in the files despite a within-subject label in Table 3.

What we do not do is also part of the contribution. We do not recruit a new sample, we do not call a new model, and we do not invent an estimator to make either the forest or the twins look more heterogeneous. The public release already supports a sharper evaluation than average-effect check marks, and it already shows where a default forest stops being a good description of people.

## References

Athey, S., Tibshirani, J., and Wager, S. (2019). Generalized random forests. *Annals of Statistics* 47(2): 1148–1178.

Benjamini, Y., and Hochberg, Y. (1995). Controlling the false discovery rate: A practical and powerful approach to multiple testing. *Journal of the Royal Statistical Society, Series B* 57(1): 289–300.

Chernozhukov, V., Chetverikov, D., Demirer, M., Duflo, E., Hansen, C., Newey, W., and Robins, J. (2018). Double/debiased machine learning for treatment and structural parameters. *Econometrics Journal* 21(1): C1–C68.

Ellickson, P. B., Kar, W., and Reeder, J. C., III (2023). Estimating marketing component effects: Double machine learning from targeted digital promotions. *Marketing Science* 42(4): 704–728. https://doi.org/10.1287/mksc.2022.1401

Gordon, B. R., Moakler, R., and Zettelmeyer, F. (2023). Close enough? A large-scale exploration of non-experimental approaches to advertising measurement. *Marketing Science* 42(4): 768–793. https://doi.org/10.1287/mksc.2022.1413

Toubia, O., Gui, G. Z., Peng, T., Merlau, D. J., Li, A., and Chen, H. (2025). Database report: Twin-2K-500: A data set for building digital twins of over 2,000 people based on their answers to over 500 questions. *Marketing Science* 44(6): 1446–1455. https://doi.org/10.1287/mksc.2025.0262

von Zahn, M., Bauer, K., Mihale-Wilson, C., Jagow, J., Speicher, M., and Hinz, O. (2025). Smart green nudging: Reducing product returns through digital footprints and causal machine learning. *Marketing Science* 44(4): 954–969. https://doi.org/10.1287/mksc.2022.0393

Wager, S., and Athey, S. (2018). Estimation and inference of heterogeneous treatment effects using random forests. *Journal of the American Statistical Association* 113(523): 1228–1242.

Yoganarasimhan, H., Barzegary, E., and Pani, A. (2023). Design and evaluation of optimal free trials. *Management Science* 69(6): 3220–3240. https://doi.org/10.1287/mnsc.2022.4507
