# Evaluating Official Digital Twins Beyond Average Treatment Effects

**Working title, provisional.** It will be revised if the exposition or the contribution needs a tighter label. The title is not a claim that the result is already known.

Working draft for a *Marketing Science* manuscript. No new estimator is proposed. The empirical work uses only the public Twin-2K-500 release; no new human subjects were recruited, and no new large-language-model calls were made. All twin results below are for the official headline specification: a text persona with GPT-4.1-mini, at temperature 0.

## Abstract

Toubia, Gui, Peng, Merlau, Li, and Chen (2025) introduce Twin-2K-500 and evaluate official digital twins on item-level accuracy and on whether they “replicate” average treatment effects. For anchoring, their Table 3 records a success when the average prediction is higher with a large anchor than with a small one. Under the paper’s focused specification — a text persona with GPT-4.1-mini, at temperature 0 — that rule is satisfied for the redwood-tree item by a gap of 0.59 feet, against a human gap of about 593 feet. The check mark is consistent with the printed rule and is not a mapping error. A sign-and-significance standard can record replication when the magnitudes are not comparable.

If official twins are to be used in decisions that depend on who is treated, the relevant objects are moderators and individual treatment effects, not only average-effect check marks. Describing those human objects is itself estimator-dependent. A linear interaction surface is a reference description, not the true conditional average treatment effect: with 140 tests and a medium sample, ordinary least squares will produce false positives, and a same-condition retest can speak only to stability, not to correctness. On complete cases, a default causal forest recovers the same averages but compresses person-level dispersion to about one-quarter to one-third of the joint-interaction surface on experiments that show stable magnitude moderation. That shrinkage is not an artifact of a single leaf size, and it is not repaired by projecting the forest’s individual effects back onto the moderators. A standard orthogonal linear projection of the conditional average treatment effect (double machine learning) recovers a dispersion close to the interaction surface without a new estimator. Official headline twins do not reliably recover that human moderation surface: the correlation of 140 locked interaction coefficients is 0.11.

The paper’s contribution is therefore an evaluation standard and a use boundary, not a new method. Average effects should be reported in both sign and magnitude; a locked moderator vector should be compared by sign agreement and correlation; and if individual effects are reported, the estimator must be named. For same-sign magnitude moderation in this design, a transparent interaction model or an orthogonal linear projection, with multiple testing and a retest check, is the practical alternative to using default-forest individual effects for targeting. Official headline twins should not be used directly to simulate whom to treat.

## 1. Introduction

Marketing decisions that assign an action to a person — a message, a price, a product recommendation — depend on more than an average treatment effect. They depend on whether treatment effects vary in a stable way, and on whether a model of that variation is faithful enough to use. Large language models are increasingly used to simulate respondents. Toubia, Gui, Peng, Merlau, Li, and Chen (2025) introduce Twin-2K-500, a public panel of 2,058 people who answered more than 500 questions, together with official digital-twin simulations of those people. Their initial evaluation has two layers that are easy to report and easy to remember: item-level accuracy (71.72% for the specification they focus on, about 88% of the human test–retest benchmark) and a table of check marks for whether twins “replicate” known average treatment effects (their Table 3).

Those checks answer a limited question. For the anchoring experiments, Table 3 records a success when the average prediction is higher with a large anchor than with a small anchor (Toubia et al. 2025, Section 5.2 and Table 3). Under the official headline specification — a text persona with GPT-4.1-mini, at temperature 0 — that rule is satisfied for the redwood-tree item by a gap of 0.59 feet (379.13 versus 378.54, Welch *t* = 2.71, *p* = 0.0069). The same contrast among humans is on the order of 593 feet in the first administration (805.10 versus 212.18). The twins’ answers concentrate on 350, 379, or 380 feet, near the factual height of Hyperion. The check mark is consistent with the rule printed in Table 3, and it is not a mapping error or a misidentified specification. It shows that a sign-and-significance rule can record “replication” when the magnitudes are not comparable. The African-countries item in the same pair shows no anchoring among twins, as the original paper already reports. All twin results in this paper are for that official headline specification. Other official files in the same release use different models or temperatures; we do not generalize beyond the focused specification.

For targeting and other uses of digital twins as simulated people, the more relevant objects are moderators and individual treatment effects. Toubia et al. (2025) present Twin-2K-500 as a data set for later work, and they encourage research on heterogeneous treatment effects. This paper takes that invitation on the public release, without recruiting new subjects and without new model calls. The official files already contain twin predictions. The main question is whether official headline twins recover human heterogeneity, or only a subset of average effects. Answering it requires a human-side description of that heterogeneity, and that description is not unique.

A linear interaction surface is a useful reference, not the true conditional average treatment effect. With 2,058 people and 140 tests, ordinary least squares will produce false positives. Wave 4 in this panel repeats the same experimental condition for the same people; it can show whether a pattern is stable under a retest outcome, not whether the interaction is correct, and not whether the scores that enter it are pre-treatment causes. Cognitive measures in Wave 1 are concurrent with some of the experiments. We therefore compare methods with one another rather than treating any one surface as truth.

The marketing literature already contains carefully identified applications of double machine learning and causal forests, and it also contains results in which personalization is weak or an observational estimator is misleading relative to experiments (Ellickson, Kar, and Reeder 2023; Gordon, Moakler, and Zettelmeyer 2023; Yoganarasimhan, Barzegary, and Pani 2023; von Zahn et al. 2025). Those papers do not settle the method question for a medium-*N*, high-*X* survey-experiment panel with a same-condition retest. On a locked set of 14 theory-motivated moderators, we compare ordinary-least-squares (OLS) interactions, a default causal forest (Wager and Athey 2018; Athey, Tibshirani, and Wager 2019), and a standard orthogonal linear projection of the conditional average treatment effect (Chernozhukov et al. 2018). On the experiments that show stable magnitude moderation, the default forest recovers the same averages but compresses person-level dispersion to about 22–37% of the joint-interaction surface. Even a much smaller leaf does not restore that dispersion. Projecting the forest’s individual effects back onto the moderators stays on the shrunken scale. A linear double-machine-learning projection recovers a dispersion close to the interaction surface, without a new estimator. This is the practical alternative we recommend for same-sign magnitude moderation in this design: a transparent interaction model or an orthogonal linear projection, with multiple testing and a retest check, rather than default-forest individual effects used alone for targeting.

Against that human-side reference — and with its limits stated in the same breath — official headline twins do not reliably recover human moderation or individual-treatment-effect surfaces. On the locked moderator set, the correlation between twin and human OLS interaction coefficients is 0.11, and only 58.6% of the 140 interactions have the same sign. Person-level forest effects are weakly related or wrong-signed in several experiments. Headline twins can match or miss average effects in the pattern the data paper already discussed, with the redwood-magnitude caveat above.

A first-pass screen of 490 OLS interactions was seen before the 14-moderator set was locked; the Wave-4 check is a stability cut after a data-dependent shrink, not a blank-slate pre-registration. Loss aversion is kept out of the locked set and is used only as robustness. Seventy-nine price strings have duplicate product keys; they are documented in the appendix rather than silently dropped. Official Table 3 lists probability matching as a within-subject experiment, but in the release each person completed only the cards or the dice item. We also record, rather than quietly “correct,” two discrepancies with the official web appendix: the printed first-administration redwood means (839.18 and 165.00) equal the standard deviations we compute, while our means are 805.10 and 212.18 and the printed *t* matches; and less-is-more question 3 does not match the printed means or *F* statistic, although questions 1 and 2 do.

The contribution is an evaluation standard and a use boundary for official headline twins, not a new estimator and not a claim about every later model or temperature. Section 2 describes the data and the locked moderator set. Section 3 develops the human-side reference and the methods comparison that it requires. Section 4, the main study, extends the official twin evaluation from average-effect check marks to moderation and individual effects. Section 5 states the evaluation protocol, the practical alternative, and the use boundary. A comparison of mixed logit and gradient boosting on the 40-product random-price task, and a local-linear-forest sensitivity, are reported in the online appendix; they are not a third main study.

## 2. Research setting

### 2.1. Data

We use the official Twin-2K-500 release (Toubia et al. 2025), hosted on Hugging Face and licensed CC BY 4.0, pinned at revision `f883165a3026fde855dfd448e0cd16443ab257b6`. The estimation sample is the 2,058 respondents who completed all four waves. Demographics match the paper’s Table A1 (for example, 1,044 women, 50.73%). Wave 4 repeats earlier tasks under the same experimental condition, which we use as a retest. We do not treat Wave 4 as a new randomized experiment.

The release contains between-subject heuristics-and-biases experiments, several within-subject tasks, constructed psychological and economic measures, and official digital-twin predictions under multiple specifications. Treatment assignment for the between-subject tasks, recovered from non-missing condition-specific items and cross-checked against Wave-4 condition fields, agrees for all 2,058 people.

### 2.2. Official digital twins

Toubia et al. (2025, Section 5) focus, for their initial analyses, on a text-format persona with GPT-4.1-mini. Online Appendix A.2 states that this condition uses temperature 0; a separate “default temperature” row in their Table 2 uses temperature 0.7 and is not the focused specification. Official accuracy summaries in the Text Persona folder give a mean accuracy of 0.717, matching the paper’s 71.72% at three-decimal precision; the default-temperature folder matches 71.24%. In the public release, the dataset-card “default” folder is byte-identical to the Text Persona and GPT-4.1-mini folder. All twin results in the main text use that headline specification. We do not make new model calls.

Other official specifications can produce larger redwood gaps. In exploratory checks of those files we obtained, for example, about +290 feet under Gemini-Flash 2.5, +356 feet under a fine-tuned specification, and +61 feet under a persona-summary specification. Those rows are not the focused initial-analysis specification, and we do not use them to restore Table 3’s check mark or to generalize the moderation results.

### 2.3. Experiments and the locked moderator set

The analyses use the same ten two-arm, between-subject contrasts: base-rate neglect, outcome bias, sunk cost, an Allais-type contrast, framing, the Linda conjunction item, anchoring on the number of African countries in the United Nations, anchoring on the height of the tallest redwood, absolute versus relative savings, and a myside item. Allais is coded as the first listed option and is a design contrast, not a common outcome scale. Anchoring outcomes are heavy-tailed; a winsorized sensitivity at the Wave-3 1st and 99th percentiles is reported separately and is not mixed into the primary 140-test family.

Before a new Wave-4 heterogeneity cut, we lock 14 theory-motivated moderators (Table 1): numeracy, a cognitive-reflection test, syllogistic reasoning, financial literacy, crystallized and fluid cognitive scores, need for cognition, discounting, present bias, risk aversion, political ideology, GREEN values, age, and an indicator for female. Female is coded 1 if the Qualtrics `sex` field equals 2 (1,044 of 2,058) and 0 if it equals 1 (1,014).

This lock is not a pre-registration from a blank slate. A first-pass screen of 490 OLS interactions (27 Benjamini–Hochberg hits, 6 Bonferroni hits, with Wave-4 stability already inspected for those 27) had already been seen. The lock file was written before the new Wave-4 cut on the shrunk set. Surprise first-pass moderators that were not in the theory core were not added. Loss aversion was excluded: the official score is numeric for only 664 people and is recorded as `"no switch"` for 67.7% of the sample, and that label mixes opposite tails of the identifying multiple-price list. A recode of the identifying list is used only as robustness and is not added to the locked 14. Wave-1 cognitive scores are concurrent with some Wave-1 experiments; locking the set does not turn them into pre-treatment covariates.

The locked family has 140 one-at-a-time OLS tests (10 experiments × 14 moderators) on Waves 1–3. We report raw *p* < 0.05 counts, Benjamini–Hochberg (1995) false-discovery-rate *q* < 0.05, and Bonferroni (*p* × 140) < 0.05. We do not present the earlier 490-test screen as confirmatory. A later joint interaction model, used only to form a person-level linear index \(\tau(x) = b + d'Z\), is not a reopening of that 140-test family.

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

### 2.4. What this setting will not support

Several limits are features of the public design rather than problems we can remove. Wave-1 cognitive measures are concurrent with some Wave-1 experiments, so moderator results should not be read as effects of pre-treatment covariates. Wave 4 is a same-condition retest, not a second independent randomization; stability is not correctness. Probability matching is between-subject in the files (1,032 cards, 1,026 dice) despite the within-subject label in official Table 3. Less-is-more question 3 does not match the printed appendix, and we do not recode the item to force a match. Printed first-administration redwood means in the web appendix (p. 45) are treated as a typo, as described below; we quote computed means. Twin conclusions are about the official headline specification, not about every later model or temperature.

## 3. A human-side reference, not a ground truth

This section is not a standalone methods paper. It supplies the human-side reference against which official twins are evaluated in Section 4, and it shows why that reference cannot be treated as the true conditional average treatment effect.

### 3.1. Locked OLS interactions and Wave-4 stability

Of the 140 one-at-a-time locked tests on Waves 1–3, 44 have raw *p* < 0.05, 22 survive Benjamini–Hochberg, and 9 survive Bonferroni. Among the 22 Benjamini–Hochberg hits, 21 keep their sign in Wave 4, 18 remain *p* < 0.05, and the correlation of interaction coefficients is 0.81.

Two exceptions belong in the same paragraph. Redwood × female does not hold in Wave 4: the Waves 1–3 coefficient is +86.7 (*p* = 0.001), and the Wave-4 contrast is near zero and opposite in sign (*p* = 0.78). We do not treat sex as a confirmed redwood moderator. Absolute-versus-relative savings × discounting, one of the nine Bonferroni hits, keeps its sign but has Wave-4 *p* = 0.19, so it is not a re-significant confirmation on the retest.

The eight Bonferroni hits that remain Wave-4 *p* < 0.05 are base rate × numeracy, cognitive reflection, syllogism, financial literacy, and fluid ability; outcome bias × fluid ability; sunk cost × fluid ability; and redwood × numeracy. Other Benjamini–Hochberg hits that keep their sign and remain Wave-4 *p* < 0.05 include crystallized ability on the base-rate and absolute-versus-relative-savings contrasts, ideology and GREEN values on the myside item, and age on outcome bias. These are stability results after a lock that already knew the first-pass screen. They are a more conservative description of recurring magnitude moderation, not a proof that the interactions are the true conditional effects.

A lasso of interactions usually includes the Benjamini–Hochberg hits, with some exceptions, and also selects many additional coefficients that were not Benjamini–Hochberg significant. Sign stability on Wave 4 among the Wave-3 nonzero interactions is only moderate. The lasso is more liberal than Benjamini–Hochberg OLS and is less stable on the retest. We do not use it as a discovery screen.

### 3.2. Joint-interaction \(\tau(x)\) versus a default causal forest

To compare dispersion, we move from one-at-a-time tests to a joint interaction model on the same locked 14, estimated on the same complete cases as the Stage-2 forests (*n* = 1,821). Moderators are standardized on the Waves 1–3 complete cases; Wave 4 uses that same scale. The model is \(Y = a + bT + c'Z + d'(T\times Z) + e\), and the implied person-level index is \(\tau_{\mathrm{OLS},i} = b + d'Z_i\). This joint index is a linear description of magnitude moderation, not a reopening of the 140-test family and not the true conditional average treatment effect.

The default causal forest uses pre-stated hyperparameters that were not retuned to find heterogeneity: 200 trees, a minimum leaf size of 40, and seed 20261128, with gradient-boosting nuisance models of depth 2 and 80 trees. Table 2 compares \(\tau_{\mathrm{OLS}}\) and forest individual treatment effects on the same people. The primary illustrations are experiments with locked Benjamini–Hochberg hits that remain Wave-4 *p* < 0.05: base rate, sunk cost, redwood anchoring, myside, outcome bias, and absolute-versus-relative savings.

**Table 2.** Joint-OLS \(\tau(x)\) versus default causal-forest individual effects on the same complete cases (*n* = 1,821, leaf size 40). Primary illustrations are experiments with locked, retest-stable Benjamini–Hochberg hits. Framing is a contrast case.

| Experiment | \(\tau_{\mathrm{OLS}}\) mean | \(\tau_{\mathrm{OLS}}\) SD | share \(\tau_{\mathrm{OLS}}>0\) | forest mean | forest SD | share ITE>0 | forest SD / OLS SD | corr(\(\tau_{\mathrm{OLS}}\), forest) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Base rate | 16.16 | 7.67 | 0.97 | 15.84 | 2.85 | 1.00 | 0.37 | 0.87 |
| Sunk cost | −4.23 | 1.85 | 0.02 | −4.31 | 0.49 | 0.00 | 0.27 | 0.80 |
| Anchor, redwood | 567.3 | 151.1 | 1.00 | 558.0 | 38.1 | 1.00 | 0.25 | 0.80 |
| Myside | 0.37 | 0.31 | 0.89 | 0.36 | 0.068 | 1.00 | 0.22 | 0.67 |
| Outcome bias | 0.75 | 0.40 | 0.98 | 0.72 | 0.088 | 1.00 | 0.22 | 0.85 |
| Absolute vs. relative savings | 0.40 | 0.13 | 0.98 | 0.39 | 0.037 | 1.00 | 0.27 | 0.61 |
| Framing (contrast) | 0.99 | 0.26 | 1.00 | 0.99 | 0.051 | 1.00 | 0.20 | 0.63 |

On these six experiments, default-forest individual-effect standard deviations are about 22–37% of the joint-OLS \(\tau(x)\) standard deviations. Averages agree closely, and person-level correlations are high where OLS moderation is stable (0.61–0.87). The forest almost never produces sign heterogeneity: the share of positive individual effects is 0 or 1. The OLS index also mostly stays on one side of zero. The clearest partial exception is myside, where the OLS share positive is 0.89 and the 10th percentile is slightly negative (−0.007), while the forest share is 1. The contrast with the default forest is therefore mainly a compression of *magnitude*, not a failure to find mass on both sides of zero.

Framing is not a good main example of that compression. It has no locked Benjamini–Hochberg hit, and the person-level Wave-3 to Wave-4 correlation of \(\tau_{\mathrm{OLS}}\) is 0.015, essentially the same as the forest’s 0.018. A tight forest around +1 is consistent with a nearly constant effect that neither method ranks stably on the retest. We report framing as a contrast case, not as the lead exhibit.

### 3.3. Leaf size is not the whole story

A reviewer can reasonably ask whether the compression is only a large leaf. We therefore report a pre-stated grid of minimum leaf sizes {5, 10, 20, 40, 80}, with 200 trees, the same seed, and the same nuisance models. Every leaf is reported; none was kept because it produced more heterogeneity.

Smaller leaves increase dispersion in the expected direction but do not restore the joint-OLS \(\tau(x)\) scale on the stable-moderation experiments. At leaf 5, the base-rate individual-effect standard deviation is 4.41, still well below the OLS value of 7.67 (leaf 40 is 2.85). The redwood values are 76.2 at leaf 5, 38.1 at leaf 40, and 151.1 for OLS. The share of positive effects remains 0 or 1 at every leaf for nine of the ten experiments. The only departure is myside at the smallest leaves (0.985 at leaf 5, 0.999 at leaf 10), still far from the OLS share of 0.89. Default-forest compression versus the linear index, on the experiments that actually have stable locked moderation, is not an artifact of choosing leaf 40. The claim is about a commonly used default forest, not about every possible forest.

### 3.4. Best linear projection of the conditional average treatment effect

If the object of interest is magnitude moderation along the locked covariates, a standard existing tool is a best linear projection of the conditional average treatment effect onto those covariates (Chernozhukov et al. 2018). We report two pre-stated versions.

The first, C1, is an ordinary projection of the already-fitted default-forest individual effects onto an intercept and the locked 14. It stays on the forest’s shrunken scale. For the base-rate experiment the projected standard deviation is 2.72, against 2.85 for the forest and 7.67 for \(\tau_{\mathrm{OLS}}\), with \(R^2 = 0.91\) and a 0.85 correlation with the joint-OLS interaction vector \(d\). Projecting a local-constant forest onto a linear index cannot recover the OLS magnitude.

The second, C2, is a linear double-machine-learning projection with the same gradient-boosting nuisances used for the forest, and with an intercept in the linear conditional-average-treatment-effect model. On nine of ten experiments it recovers a person-level standard deviation close to \(\tau_{\mathrm{OLS}}\) (about 0.94–1.07 times as large on the six primary illustrations). Coefficient correlations with the OLS \(d\) vector are 0.80–0.99, with sign agreement of 11–14 out of 14. For base rate the C2 standard deviation is 7.34, the correlation with \(d\) is 0.98, and 13 of 14 signs agree. The magnitude outlier is African-country anchoring, where the C2 standard deviation (53.5) exceeds the OLS value (29.5); signs still agree 14 of 14. We do not treat that experiment as a primary illustration.

On the 22 locked Benjamini–Hochberg hits, Wave-4 signs agree for 20 of 22 coefficients in the joint OLS \(d\), in C1, and in C2. The exceptions are already flagged or are a joint-model discrepancy: redwood × female is the known Stage-2 flip (Wave-4 *p* = 0.78), and base rate × cognitive reflection flips in the joint and C2 vectors even though the locked one-at-a-time OLS interaction keeps its sign and has Wave-4 *p* = 0.044. These figures are stability checks, not a bake-off after seeing Wave 4, and they are not a claim that the projection is correct.

**Table 3.** Dispersion of \(\tau(x)\) under joint OLS, the default forest, a linear projection of forest individual effects (C1), and a linear double-machine-learning projection (C2). Complete cases, *n* = 1,821.

| Experiment | OLS SD | Forest SD | C1 SD | C1 corr. with \(d\) | C2 SD | C2 corr. with \(d\) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Base rate | 7.67 | 2.85 | 2.72 | 0.85 | 7.34 | 0.98 |
| Sunk cost | 1.85 | 0.49 | 0.46 | 0.85 | 1.82 | 0.98 |
| Anchor, redwood | 151.1 | 38.1 | 34.7 | 0.88 | 142.5 | 0.80 |
| Myside | 0.31 | 0.068 | 0.059 | 0.78 | 0.30 | 0.98 |
| Outcome bias | 0.40 | 0.088 | 0.081 | 0.91 | 0.39 | 0.97 |
| Absolute vs. relative savings | 0.13 | 0.037 | 0.033 | 0.64 | 0.14 | 0.99 |

A standard orthogonal linear projection therefore agrees with joint OLS on both signs and heterogeneity *magnitude*. The default causal forest, and any linear projection of its individual effects, shrinks that magnitude. This contrast does not require a new estimator. An off-the-shelf local-linear forest can produce dispersion at or above the OLS scale, but its person-level retest correlations are weaker than those of the default forest on the same experiments; we report that sensitivity in the online appendix and do not promote it as a replacement.

### 3.5. What to use, given that no surface is truth

The honest reading is comparative. OLS with a Benjamini–Hochberg correction, and the joint index built from those moderators, mostly detect same-sign magnitude moderation — for example, a larger base-rate contrast among more numerate respondents — not widespread sign-crossing individual effects. A default forest matches the average and can be stable in rank on the retest, but it compresses that magnitude. A linear double-machine-learning projection recovers the linear-scale dispersion without inventing a method. Wave 4 can support the claim that some of these patterns are not pure noise; it cannot certify correctness, and concurrent cognitive scores still are not pre-treatment covariates.

If the managerial or scientific object in this design is same-sign magnitude moderation along interpretable scales, the practical alternative to default-forest individual effects is the interaction model or the orthogonal linear projection, with multiple testing and a retest check. That is the human-side reference we carry into the twin evaluation. We do not retune a forest until it reproduces the linear surface, and we do not treat the linear surface as truth when we say that official twins fail to recover it.

## 4. Official twins beyond average-effect check marks

### 4.1. What Table 3 requires, and the redwood magnitude gap

Section 5.2 of Toubia et al. (2025, p. 1452) states that the test is whether simulated twins “replicate the average treatment effects” from the included studies. For anchoring and adjustment, the Prediction column of Table 3 (p. 1453) is only: “Average prediction higher with large vs. small anchor.” The body text then says that the digital twins “replicate the effect when asking participants to estimate the height of the highest redwood tree,” and marks Table 3 as successful for redwood and unsuccessful for the African-countries item.

There is no magnitude, standardized-effect, or comparability requirement in Table 3. We recompute the official headline-specification predictions after checking the official column map (Q168 to `QID168_TEXT`, Q170 to `QID170_TEXT`). Twins fill exactly one numeric redwood cell per person: 1,049 in the low-anchor arm (85 feet) and 1,009 in the high-anchor arm (1,000 feet), with no dual-arm fills. Assignment agrees with Waves 1–3 and Wave 4 for every person. Twin answers take only three values: 350, 379, or 380 feet. The high-anchor mean is 379.13 (standard deviation 2.96) and the low-anchor mean is 378.54 (standard deviation 6.39). The average treatment effect is 0.59 feet (Welch *t* = 2.71, *p* = 0.0069). The *t* statistic is significant only because the answers are nearly constant. The human first-administration contrast we compute is 805.10 versus 212.18, a gap of about 593 feet (standard deviations 839.18 and 165.00, Welch *t* = 22.04). Official task-level correlation between twins and humans for “anchoring and adjustment” is 0.022, with accuracy 0.630, which is consistent with near-constant, factually informed guesses. On the binary more/less items, every twin in the low arm says “more than 85” and every twin in the high arm says “less than 1,000”: that is factual knowledge, not a several-hundred-foot shift in the numeric estimate.

Under Table 3’s printed rule, 379.13 > 378.54 and a detectable *t* would receive a check mark. The article does not report the twin redwood means. The substantive issue is the coarseness of the rule relative to a several-hundred-foot human contrast, not a misidentified specification and not a column-mapping error.

Two documentation points about the official web appendix belong here so that they are not silently “corrected.” On appendix p. 45, the printed first-administration redwood “means” are 839.18 and 165.00, with *t* = 22.03. Those printed means are exactly the standard deviations we compute; our means are 805.10 and 212.18, and the printed *t* matches. The second administration, printed as 824.01 versus 213.17 with *t* = 20.80, matches our Wave-4 means and *t* exactly. We quote the computed first-administration means and treat 839.18 and 165.00 as a typo. Less-is-more questions 1 and 2 match the appendix in both waves. Question 3 does not: for Waves 1–3 we compute 4.314, 4.668, and 4.671, *F*(2, 2055) = 15.33, against printed 4.44, 4.75, and 4.74, *F* = 11.19. We do not recode the item to force a match, and we do not treat question 3 as verified against the appendix.

### 4.2. Average effects under the headline specification

Table 4 reports human and headline-twin averages for the ten experiments, using human assignment from Waves 1–3. Several patterns already noted by Toubia et al. (2025) reappear. Sunk-cost twins reverse the human effect (14.48 versus 10.56, against human 10.64 versus 14.88), which matches the paper’s statement that the sunk-cost effect “was actually reversed with the digital twins.” African-country twins collapse to about 54, matching the paper’s claim of factually correct answers and no anchoring. Outcome bias and Allais also collapse; Allais twins are constant, so a person-level correlation is undefined. Omission avoidance is 4.03% (83 of 2,058), matching the paper’s 4.0%. Framing is the case in which the average is essentially matched in magnitude (about one Likert point) even though the item-level correlation is only 0.14. Base rate, Linda, and absolute-versus-relative savings show same-sign averages with imperfect person-level correlation. The redwood row is the case in which a check-mark rule and a magnitude comparison come apart.

**Table 4.** Human and official headline-twin average treatment effects (Waves 1–3 human assignment, *N* = 2,058). Headline specification only: text persona, GPT-4.1-mini, temperature 0.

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

For targeting, the question is whether official twins recover human *heterogeneity*, not only a subset of averages. We estimate the same locked 14 one-at-a-time interactions on official headline-twin outcomes, using human assignment, and we fit the same default forest to twin outcomes. No new model calls are made. Because Section 3 showed that individual-effect surfaces depend on the estimator, the primary twin–human comparison is the locked interaction vector; forest individual effects are reported as a secondary, estimator-dependent description.

Of the 140 OLS interactions, 82 (58.6%) have the same sign as the human Waves 1–3 estimates, and the correlation of interaction coefficients is 0.11. Of the 44 human interactions with raw *p* < 0.05, 26 have the same sign on twins. This is not a close recovery of the human moderation surface, whether or not one treats that surface as truth.

Twin forests recover the average-effect pattern already in Table 4: collapsed outcome bias, Allais, African anchoring, and redwood; reversed sunk cost; large base-rate and framing averages. Person-level correlations with the human forest are weak or wrong-signed in several experiments (base rate −0.11, Linda −0.15, absolute-versus-relative savings −0.53), with only modest positives for sunk cost (0.38) and framing (0.31). Dispersion often does not match either. Framing individual-effect standard deviation is 1.02 among twins and 0.05 among humans; African anchoring is 0.03 among twins and 12.2 among humans. Those gaps follow from near-constant twin outcomes on some tasks and different residual variation on others, and they inherit the estimator dependence documented in Section 3.

Headline twins can match or miss average effects in the pattern the data paper already discussed, with the redwood-magnitude caveat in Section 4.1. They do not reliably recover human moderation on the locked set, and they do not reliably recover human individual-effect surfaces under the same default forest. That is a natural extension of twin evaluation beyond item accuracy and Table 3’s check marks. The conclusion is descriptive of the official headline specification. It is not a claim about every possible persona format, temperature, or later model.

## 5. An evaluation standard and a use boundary

The public Twin-2K-500 release will support more than a second look at item-level accuracy and average-effect check marks. It will also support a sharper question: if official digital twins are to stand in for people in decisions that depend on heterogeneity, is the current evaluation enough, and are default causal forests enough to describe the human side? The answer, for the official headline specification, is no. The constructive part of the paper is not a new estimator. It is an evaluation standard, a practical alternative among existing tools, and a use boundary.

First, average-effect check marks should be replaced, or at least supplemented, by a magnitude-aware report. For each experimental contrast, a twin evaluation should state both the sign and the magnitude of the average, on the same scale as the human contrast — as in the redwood case, where a 0.59-foot twin gap and a 593-foot human gap can both be “successes” under a sign rule and still not be comparable. A ratio of averages, or a simple side-by-side report of the two means, is enough; the point is not a new test statistic, but that sign alone is too coarse.

Second, a locked moderator vector should be part of the evaluation when the intended use depends on who is treated. We report sign agreement and the correlation of interaction coefficients on a pre-stated, theory-motivated set, with the data-dependent shrink disclosed. Under that standard, official headline twins do not recover the human locked vector (correlation 0.11, sign agreement 58.6%). If individual treatment effects are reported as well, the estimator must be named, and dispersion should be compared with a linear interaction index or an orthogonal linear projection, not only with another forest.

Third, for describing human magnitude moderation in this design, a default causal forest is a poor standalone tool. It matches averages and can be stable in rank, but it compresses the linear-scale dispersion to about one-quarter to one-third on the experiments that actually show stable moderation, and a smaller leaf does not close the gap. The practical alternative is already available: a transparent interaction model, or a linear double-machine-learning projection of the conditional average treatment effect, with multiple testing and a same-condition retest as a stability check. Neither should be sold as the true conditional effect. Both are better descriptions of same-sign magnitude moderation than default-forest individual effects used alone to decide whom to treat.

The implied use boundary is narrow and, we think, usable. Official headline twins — a text persona with GPT-4.1-mini, at temperature 0 — should not be used directly to simulate who should receive a treatment, a message, or a price. They may still be informative for some questions about average effects, but only if magnitudes are examined alongside signs. The human-side methods comparison is in the paper because that use boundary cannot be stated honestly without it: one cannot say that twins fail to recover human heterogeneity while treating a default forest, or an unadjusted interaction surface, as if it were truth.

The limits of the design should travel with these claims. Wave-1 cognitive scores are concurrent with some of the experiments. The Wave-4 cut follows a data-dependent shrink of the moderator set. Loss aversion remains outside the locked set. Twin conclusions are about the official headline specification, not about every later model. Less-is-more question 3 remains unmatched to the printed appendix. Probability matching is between-subject in the files despite a within-subject label in Table 3.

What we do not do is also part of the contribution. We do not recruit a new sample, we do not call a new model, and we do not invent an estimator to make either the forest or the twins look more heterogeneous. The public release already supports a sharper evaluation than average-effect check marks, and it already shows where a default forest stops being a good description of magnitude moderation — and where official headline twins, under that sharper standard, should not be asked to stand in for people.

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
