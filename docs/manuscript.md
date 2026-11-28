# Average Effects Are Not Enough: Evaluating LLM Digital Twins for Heterogeneity-Dependent Marketing Decisions

Evidence from Twin-2K-500.

**Working title.** The wording above is the title used in this draft; it remains a working title.

Working draft for a *Marketing Science* manuscript. No new estimator is proposed. The empirical work uses only the public Twin-2K-500 release; no new human subjects were recruited, and no new large-language-model calls were made. The data paper's headline official twin is a text persona with GPT-4.1-mini, at temperature 0. All twin results below are for that specification, hereafter *headline twins*.

## Abstract

Toubia, Gui, Peng, Merlau, Li, and Chen (2025) introduce Twin-2K-500 and evaluate digital twins on item-level accuracy and on whether they “replicate” average treatment effects. For redwood-tree anchoring, Table 3 records a success when the average prediction is higher with a large anchor than with a small one. Headline twins satisfy that rule by 0.59 feet, against a human gap of 593 feet; the check mark is not a mapping error. Decisions that depend on who is treated require moderators and individual effects, which are estimator-dependent. On complete cases, a default causal forest matches average effects but has individual-effect standard deviations that are 22–37% of the joint-OLS \(\tau(x)\) standard deviations on experiments with stable magnitude moderation. A linear double-machine-learning projection matches the scale of that linear projection. Headline twins do not reproduce the human locked-interaction pattern: the correlation is 0.11 on 140 tests and remains 0.12 on the 22 Benjamini–Hochberg hits, against a human retest reliability of 0.81 on that slice. The contribution is an evaluation standard and a use boundary, not a new method. Headline twins in this release should not be used off the shelf to simulate who to treat, or how strongly, in these experiments.

## 1. Introduction

Marketing decisions that assign an action to a person — a message, a price, a product recommendation — depend on more than an average treatment effect. They depend on whether treatment effects vary in a stable way, and on whether a model of that variation is faithful enough to use. Large language models are increasingly used to simulate respondents. Toubia, Gui, Peng, Merlau, Li, and Chen (2025) introduce Twin-2K-500, a public panel of 2,058 people who answered more than 500 questions, together with official digital-twin simulations of those people. Their initial evaluation has two layers that are easy to report and easy to remember: item-level accuracy (71.72% for the specification they focus on, about 88% of the human test–retest benchmark) and a table of check marks for whether twins “replicate” known average treatment effects (their Table 3).

Those checks answer a limited question. For the anchoring experiments, Table 3 records a success when the average prediction is higher with a large anchor than with a small anchor (Toubia et al. 2025, Section 5.2 and Table 3). Headline twins satisfy that rule for the redwood-tree item by a gap of 0.59 feet, against a human gap of 592.91 feet. The twins' answers take only three values — 350, 379, or 380 feet — near the factual height of Hyperion (Figure 1). The check mark is consistent with the printed rule and is not a mapping error. A sign-and-significance rule can record “replication” when the magnitudes are not comparable. The African-countries item in the same pair shows no anchoring among twins, as the original paper already reports.

For targeting and other uses of digital twins as simulated people, the more relevant objects are moderators and individual treatment effects. Toubia et al. (2025) present Twin-2K-500 as a data set for later work, and they explicitly encourage research on heterogeneous treatment effects. This paper takes that invitation on the public release, without recruiting new subjects and without new model calls. The official files already contain twin predictions. We ask two questions. First, how should human-side heterogeneity be described in this design, given that no estimated surface is the true conditional average treatment effect? Second, do headline twins recover that human-side pattern well enough to use for decisions that depend on it?

A linear interaction surface is a useful reference, not the true conditional average treatment effect. With 2,058 people and 140 tests, ordinary least squares will produce false positives. Wave 4 in this panel repeats the same experimental condition for the same people; it can show whether a pattern is stable under a retest outcome, not whether the interaction is correct, and not whether the scores that enter it are pre-treatment causes. Cognitive measures in Wave 1 are concurrent with some of the experiments. We therefore compare methods with one another rather than treating any one surface as truth. Study 1, in Section 3, is a human-side reference for that comparison, not a standalone methods paper and not a ground truth.

The paper makes three contributions, all on this single spine. The first is an evaluation standard for digital twins when the intended use depends on heterogeneity: report average effects in both sign and magnitude, on the same scale as humans; compare a locked moderator vector by sign agreement and coefficient correlation, with a human retest reliability ceiling on the same slice; and, if individual effects are reported, name the estimator and compare its dispersion with a linear projection. The second is practical use of existing tools rather than a new estimator: locked interactions with multiplicity correction, a joint linear index \(\tau(x)\), a default causal forest, a linear double-machine-learning projection, and a same-condition retest as a stability check. The third is a use boundary for this headline specification. Headline twins in this release should not be used off the shelf to simulate who to treat, or how strongly, in these experiments. That boundary is about how the community should use Table 3, not a grade of the data paper.

Work on synthetic and large-language-model respondents has moved quickly. Argyle et al. (2023) show that a language model conditioned on sociodemographic backstories can approximate response distributions from human subgroups. Horton, Filippas, and Manning (2023) treat large language models as simulated economic agents. In marketing, Brand, Israeli, and Ngwe (2023) find that willingness-to-pay estimates from such models are sometimes comparable to human studies but are often inaccurate, and they argue for using the models as a supplement to human research rather than a substitute. Goli and Singh (2024) reach a similar caution for intertemporal preference elicitation. Gui and Toubia (2023) identify a causal-inference problem in using language models to simulate experiments and study it in a demand-estimation setting. Wang, Zhang, and Zhang (2026) propose an AI-augmented estimator that combines a small human sample with model-generated labels. Toubia et al. (2025) add a public individual-level panel designed for building digital twins, and they invite later work on heterogeneous treatment effects. The present paper is that later evaluation for the release's headline specification, extended from average-effect check marks to moderation and individual effects.

A second literature concerns heterogeneous treatment effects and targeting in marketing. Ellickson, Kar, and Reeder (2023) use double machine learning to estimate marketing-component effects from targeted digital promotions. Yoganarasimhan, Barzegary, and Pani (2023) design and evaluate free-trial targeting. Gordon, Moakler, and Zettelmeyer (2023) examine non-experimental advertising measurement at scale. von Zahn et al. (2025) apply causal machine learning to reduce product returns. The statistical tools we use off the shelf — causal forests and orthogonal linear projections of the conditional average treatment effect — are those of Wager and Athey (2018), Athey, Tibshirani, and Wager (2019), and Chernozhukov et al. (2018). We do not invent a new estimator, and we do not treat this paper as a methods contribution in that literature. The methods comparison is in the paper because an evaluation of twins for heterogeneity-dependent decisions is not interpretable without it.

Section 2 describes the public design, the headline twins, the locked moderator set, and the limits of what this design can identify. Section 3 provides the human-side reference: locked interactions, the joint linear index versus a default forest, and a linear projection of the conditional average treatment effect. Section 4 is the main contribution: it extends the evaluation of headline twins from Table 3's check marks to magnitudes, locked moderation — including a reliability-slice check — and individual effects, and it reports a pre-stated policy-value comparison relative to the human-side linear index. Section 5 states the evaluation standard and the use boundary.

## 2. Research setting

### 2.1. Data

We use the official Twin-2K-500 release (Toubia et al. 2025), hosted on Hugging Face and licensed CC BY 4.0, pinned at revision `f883165a3026fde855dfd448e0cd16443ab257b6`. The estimation sample is the 2,058 respondents who completed all four waves. Demographics match the paper's Table A1 (for example, 1,044 women, 50.73%). Wave 4 repeats earlier tasks under the same experimental condition, which we use as a retest. We do not treat Wave 4 as a new randomized experiment.

The release contains between-subject heuristics-and-biases experiments, several within-subject tasks, constructed psychological and economic measures, and official digital-twin predictions under multiple specifications. Treatment assignment for the between-subject tasks, recovered from non-missing condition-specific items and cross-checked against Wave-4 condition fields, agrees for all 2,058 people.

### 2.2. Headline twins

Toubia et al. (2025, Section 5) focus, for their initial analyses, on a text-format persona with GPT-4.1-mini. Online Appendix A.2 states that this condition uses temperature 0; a separate “default temperature” row in their Table 2 uses temperature 0.7 and is not the focused specification. Official accuracy summaries in the Text Persona folder give a mean accuracy of 0.717, matching the paper's 71.72% at three-decimal precision; the default-temperature folder matches 71.24%. In the public release, the dataset-card “default” folder is byte-identical to the Text Persona and GPT-4.1-mini folder. We do not make new model calls, and we do not compare other official models or temperatures as a main study.

Other official specifications can produce larger redwood gaps. In exploratory checks of those files we obtained, for example, about +290 feet under Gemini-Flash 2.5, +356 feet under a fine-tuned specification, and +61 feet under a persona-summary specification. Those rows are not the focused initial-analysis specification, and we do not use them to restore Table 3's check mark or to generalize the moderation results.

### 2.3. Experiments and the locked moderator set

The analyses use the same ten two-arm, between-subject contrasts: base-rate neglect, outcome bias, sunk cost, an Allais-type contrast, framing, the Linda conjunction item, anchoring on the number of African countries in the United Nations, anchoring on the height of the tallest redwood, absolute versus relative savings, and a myside item. Allais is coded as the first listed option and is a design contrast, not a common outcome scale. Anchoring outcomes are heavy-tailed; a winsorized sensitivity at the Wave-3 1st and 99th percentiles is reported separately and is not mixed into the primary 140-test family.

Before a new Wave-4 heterogeneity cut, we lock 14 theory-motivated moderators (Table 1): numeracy, a cognitive-reflection test, syllogistic reasoning, financial literacy, crystallized and fluid cognitive scores, need for cognition, discounting, present bias, risk aversion, political ideology, GREEN values, age, and an indicator for female. Female is coded 1 if the Qualtrics `sex` field equals 2 (1,044 of 2,058) and 0 if it equals 1 (1,014). Official loss aversion is left out of the lock; a robustness recode is in the appendix and is not added to the 14 or to the 140-test family. The lock is theory-motivated, but it followed a first-pass screen; it is not a blank-slate pre-registration. Wave 4 is used only after that lock, as a stability check.

Complete-case analyses that use all 14 moderators together have *n* = 1,821. One-at-a-time tests in the locked family use pairwise complete cases and can have *n* = 2,058.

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

### 2.4. What this design cannot identify

Several limits are features of the public design rather than problems we can remove. Wave-1 cognitive measures are concurrent with some Wave-1 experiments, so moderator results should not be read as effects of pre-treatment covariates. Wave 4 is a same-condition retest, not a second independent randomization; stability is not correctness. The locked 14 already reflects a data-dependent shrink. Twin conclusions are about the headline specification, not about every later model or temperature. Documentation notes that are not used as identification claims — including a within-subject label for probability matching that is between-subject in the files, a typo in printed first-administration redwood means, and an unmatched less-is-more question 3 — are collected in Appendix C. We do not recode items to force a match with printed appendix figures, and we do not silently “correct” those figures.

## 3. A human-side reference, not a ground truth

This section describes human-side heterogeneity in the locked set. It is a reference for the twin evaluation, not a standalone methods paper, and not a claim that any one surface is the true conditional average treatment effect.

### 3.1. Locked OLS interactions and Wave-4 stability

Of the 140 one-at-a-time locked tests on Waves 1–3, 44 have raw *p* < 0.05, 22 survive Benjamini–Hochberg, and 9 survive Bonferroni (Table 2). Among the 22 Benjamini–Hochberg hits, 21 keep their sign in Wave 4, 18 remain *p* < 0.05, and the correlation of interaction coefficients is 0.81. Two exceptions belong in the same paragraph. Redwood \(\times\) female does not hold in Wave 4: the Waves 1–3 coefficient is +86.7 (*p* = 0.001), and the Wave-4 contrast is near zero and opposite in sign (*p* = 0.78). We do not treat sex as a confirmed redwood moderator. Absolute-versus-relative savings \(\times\) discounting, one of the nine Bonferroni hits, keeps its sign but has Wave-4 *p* = 0.19, so it is not a re-significant confirmation on the retest. The hit list is in Appendix D. These are stability results after a lock that already knew the first-pass screen, not a proof that the interactions are the true conditional effects.

**Table 2.** Locked one-at-a-time OLS family (10 experiments \(\times\) 14 moderators). Primary outcome is the raw Waves 1–3 contrast; Wave 4 is a same-condition retest.

| Family | Tests | Result |
| --- | ---: | --- |
| Raw *p* < 0.05 | 140 | 44 |
| Benjamini–Hochberg *q* < 0.05 | 140 | 22 |
| Bonferroni *p* < 0.05 | 140 | 9 |
| BH hits, same sign in Wave 4 | 22 | 21 |
| BH hits, Wave-4 *p* < 0.05 | 22 | 18 |
| BH-hit coefficient correlation, Waves 1–3 vs. Wave 4 | 22 | 0.81 |

### 3.2. Joint-interaction \(\tau(x)\) versus a default causal forest

To compare dispersion, we estimate a joint interaction model on the same locked 14 and the same complete cases as the forests (*n* = 1,821). Moderators are standardized on the Waves 1–3 complete cases; Wave 4 uses that same scale. The model is \(Y = a + bT + c'Z + d'(T\times Z) + e\), and the implied person-level index is \(\tau_{\mathrm{OLS},i} = b + d'Z_i\). This joint index is a linear description of magnitude moderation, not a reopening of the 140-test family.

The default causal forest is an off-the-shelf `CausalForestDML` with 200 trees, minimum leaf size 40, and seed 20261128, using the same gradient-boosting nuisances as later projections. On the six experiments that have locked Benjamini–Hochberg hits remaining Wave-4 *p* < 0.05 — base rate, sunk cost, redwood anchoring, myside, outcome bias, and absolute versus relative savings — the forest matches the average effect but compresses person-level dispersion. Forest individual-effect standard deviations are 22–37% of the corresponding joint-OLS \(\tau(x)\) standard deviations on the same people (Figure 2). Person-level correlations with \(\tau_{\mathrm{OLS}}\) are 0.61–0.87. Average effects agree closely. The forest share of positive effects is 0 or 1 in every case; the OLS index also mostly stays on one side of zero, with myside the clearest partial exception (OLS share 0.89 versus forest 1.00). The compression is therefore mainly a compression of magnitude, not a failure to find mass on both sides of zero.

Framing is not a good main example of that compression. It has no locked Benjamini–Hochberg hit, and the person-level Wave-3 to Wave-4 correlation of \(\tau_{\mathrm{OLS}}\) is 0.015, essentially the same as the forest's 0.018. We report framing as a contrast case in Figure 2, not as the lead exhibit.

![Default-forest versus joint-OLS dispersion of individual effects](figures/fig2_forest_vs_ols_sd.png)

**Figure 2.** Left: ratio of default-forest individual-effect standard deviations to joint-OLS $\tau(x)$ standard deviations, complete cases, *n* = 1,821. The vertical line is 1.0. Framing is a contrast, not a primary illustration. Right: leaf 5 and leaf 40, each divided by the OLS standard deviation, for the base-rate and redwood experiments.

### 3.3. Leaf size is not the whole story

A reviewer can reasonably ask whether the compression is only a large leaf. We report a pre-stated grid of minimum leaf sizes {5, 10, 20, 40, 80}, with 200 trees, the same seed, and the same nuisance models. Every leaf is reported (Appendix E); none was kept because it produced more heterogeneity. Smaller leaves increase dispersion in the expected direction but do not restore the joint-OLS scale on the stable-moderation experiments. At leaf 5, the base-rate individual-effect standard deviation is 4.41, still well below the OLS value of 7.67 (leaf 40 is 2.85). The redwood values are 76.2 at leaf 5, 38.1 at leaf 40, and 151.1 for OLS (Figure 2, right panel). The share of positive effects remains 0 or 1 at every leaf for nine of the ten experiments. Default-forest compression versus the linear index, on the experiments that actually have stable locked moderation, is not an artifact of choosing leaf 40. The claim is about a commonly used default forest, not about every possible forest.

### 3.4. Best linear projection of the conditional average treatment effect

If the object of interest is magnitude moderation along the locked covariates, a standard existing tool is a best linear projection of the conditional average treatment effect onto those covariates (Chernozhukov et al. 2018). We report two pre-stated versions.

The first, C1, is an ordinary projection of the already-fitted default-forest individual effects onto an intercept and the locked 14. It stays on the forest's shrunken scale. For the base-rate experiment the projected standard deviation is 2.72, against 2.85 for the forest and 7.67 for \(\tau_{\mathrm{OLS}}\), with \(R^2 = 0.91\). Projecting a local-constant forest onto a linear index cannot restore the OLS magnitude.

The second, C2, is a linear double-machine-learning projection with the same gradient-boosting nuisances used for the forest, and with an intercept in the linear conditional-average-treatment-effect model. C2 and joint OLS \(\tau(x)\) estimate the same linear projection of the conditional average treatment effect onto the locked 14, so close agreement in dispersion is expected. It is not independent validation that the OLS index is correct. The news is that the default forest's dispersion lies well below that shared linear scale. On the six primary illustrations, the C2 person-level standard deviation is about 0.94–1.07 times the OLS value (Table 3). Coefficient-level sign counts and Wave-4 sign checks for the projection are in Appendix D. We do not crown a method after seeing Wave 4.

**Table 3.** Dispersion of \(\tau(x)\) under joint OLS, the default forest, a linear projection of forest individual effects (C1), and a linear double-machine-learning projection (C2). Complete cases, *n* = 1,821. C2 matches the scale of the linear projection; the forest lies well below it.

| Experiment | OLS SD | Forest SD | C1 SD | C2 SD |
| --- | ---: | ---: | ---: | ---: |
| Base rate | 7.67 | 2.85 | 2.72 | 7.34 |
| Sunk cost | 1.85 | 0.49 | 0.46 | 1.82 |
| Anchor, redwood | 151.1 | 38.1 | 34.7 | 142.5 |
| Myside | 0.31 | 0.068 | 0.059 | 0.30 |
| Outcome bias | 0.40 | 0.088 | 0.081 | 0.39 |
| Absolute vs. relative savings | 0.13 | 0.037 | 0.033 | 0.14 |

### 3.5. What to use, given that no surface is truth

No surface in this section is the true conditional average treatment effect. For a transparent description of same-sign magnitude moderation on the locked set, the practical tools are the locked one-at-a-time interactions with multiplicity correction, the joint linear index, or the linear double-machine-learning projection, with Wave 4 used for stability rather than for correctness. A default forest is a poor standalone description of magnitude in this panel: it can be stable in rank and still shrink dispersion to about one-quarter to one-third of the linear projection. We do not recommend a default forest's individual effects, by themselves, as a targeting score for these experiments.

## 4. Headline twins beyond average-effect check marks

This section is the main contribution: an evaluation of headline twins on magnitudes, locked moderation, and individual effects, and a pre-stated policy-value comparison relative to the human-side linear index.

### 4.1. What Table 3 requires, and the redwood magnitude gap

Section 5.2 of Toubia et al. (2025, p. 1452) states that the test is whether simulated twins “replicate the average treatment effects” from the included studies. For anchoring and adjustment, the Prediction column of Table 3 (p. 1453) is only: “Average prediction higher with large vs. small anchor.” The body text then says that the digital twins “replicate the effect when asking participants to estimate the height of the highest redwood tree,” and marks Table 3 as successful for redwood and unsuccessful for the African-countries item. There is no magnitude requirement in Table 3.

We recompute the headline-twin predictions after checking the official column map (Q168 to `QID168_TEXT`, Q170 to `QID170_TEXT`). Twins fill exactly one numeric redwood cell per person: 1,049 in the low-anchor arm (85 feet) and 1,009 in the high-anchor arm (1,000 feet), with no dual-arm fills. Assignment agrees with Waves 1–3 and Wave 4 for every person. Twin answers take only three values: 350, 379, or 380 feet (60, 614, and 1,384 people). The high-anchor mean is 379.13 (standard deviation 2.96) and the low-anchor mean is 378.54 (standard deviation 6.39). The average treatment effect is 0.59 feet (Welch *t* = 2.71, *p* = 0.0069). The *t* statistic is significant only because the answers are nearly constant. The human first-administration contrast is 805.10 versus 212.18, a gap of 592.91 feet (standard deviations 839.18 and 165.00, Welch *t* = 22.04). Figure 1 shows the two distributions. Under Table 3's printed rule, 379.13 > 378.54 and a detectable *t* would receive a check mark. The substantive issue is the coarseness of the rule relative to a several-hundred-foot human contrast, not a misidentified specification and not a column-mapping error. Printed first-administration redwood “means” in the official web appendix equal the computed standard deviations and are treated as a typo; we quote computed means (Appendix C).

![Human and headline-twin answers to the redwood-height item](figures/fig1_redwood_heights.png)

**Figure 1.** Human and headline-twin answers to the redwood-height item, first administration, by assigned anchor. Humans spread across a wide range (means 805.10 versus 212.18 feet; 15 large-anchor answers exceed 3,000 feet and are shown stacked at the right edge of the left panel). Headline twins collapse onto three spikes at 350, 379, and 380 feet. The average treatment effect is 592.91 feet among humans and 0.59 feet among twins. This is not a mapping error.

### 4.2. Average effects under the headline specification

Table 4 reports human and headline-twin averages for the ten experiments, using human assignment from Waves 1–3. Several patterns already noted by Toubia et al. (2025) reappear, and we do not treat those as new findings. Sunk-cost twins reverse the human effect (14.48 versus 10.56, against human 10.64 versus 14.88), which matches the paper's statement that the sunk-cost effect “was actually reversed with the digital twins.” African-country twins collapse to about 54, matching the paper's claim of factually correct answers and no anchoring. Outcome bias and Allais also collapse; Allais twins are constant, so a person-level correlation is undefined. Omission avoidance is 4.03% (83 of 2,058), matching the paper's 4.0%. Framing is the case in which the average is essentially matched in magnitude (about one Likert point) even though the item-level correlation is only 0.14. Base rate, Linda, and absolute-versus-relative savings show same-sign averages with imperfect person-level correlation. The redwood row is the case in which a check-mark rule and a magnitude comparison come apart.

**Table 4.** Human and headline-twin average treatment effects (Waves 1–3 human assignment, *N* = 2,058). Headline specification only.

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

### 4.3. Moderation, reliability slices, and individual effects

For targeting, the question is whether headline twins recover human *heterogeneity*, not only a subset of averages. We estimate the same locked 14 one-at-a-time interactions on headline-twin outcomes, using human assignment, and we fit the same default forest to twin outcomes. Because Section 3 showed that individual-effect surfaces depend on the estimator, the primary twin–human comparison is the locked interaction vector.

Of the 140 OLS interactions, 82 (58.6%) have the same sign as the human Waves 1–3 estimates, and the correlation of interaction coefficients is 0.11. Those two numbers are no longer enough by themselves. A weak correlation on 140 coefficients could be an artifact of mixing many near-zero interactions with a few large ones, and it cannot be “disattenuated” by dividing 0.11 by the square root of the 22-hit human retest reliability of 0.81. Reliability and twin–human agreement must be computed on the same slice (Table 5; Figure 3). On the 22 Benjamini–Hochberg hits, the human retest correlation is 0.81, but the twin–human correlation is 0.12 and only 11 of 22 signs agree. On the nine Bonferroni hits, the human retest correlation is essentially 1.00, and the twin–human correlation is 0.036 (4 of 9 same sign). Disattenuating within each slice leaves the twin–human association in the same low range (0.12 on the 140, 0.13 on the 22 hits, 0.036 on the nine). The story hardens; it does not change: 0.11 is not an artifact of mixing near-zero coefficients. On the 22 hits, several base-rate \(\times\) cognition signs flip on twins (numeracy, syllogism, financial literacy, cognitive reflection, fluid ability, and crystallized ability). The sign list is in Appendix D.

**Table 5.** Twin–human locked-interaction agreement, by slice. Disattenuation uses the human Waves 1–3 to Wave-4 correlation in the same slice.

| Slice | *n* | Human retest *r* | Twin–human *r* (Waves 1–3) | Same sign | Disattenuated *r* |
| --- | ---: | ---: | ---: | --- | ---: |
| All locked tests | 140 | 0.779 | 0.106 | 82/140 (58.6%) | 0.120 |
| Raw *p* < 0.05 | 44 | 0.828 | 0.091 | 26/44 (59.1%) | 0.100 |
| Benjamini–Hochberg hits | 22 | 0.811 | 0.117 | 11/22 (50%) | 0.130 |
| Bonferroni hits | 9 | 1.000 | 0.036 | 4/9 | 0.036 |

![Human versus headline-twin locked interaction coefficients](figures/fig3_twin_vs_human_interactions.png)

**Figure 3.** Human Waves 1–3 versus headline-twin locked interaction coefficients. Each coefficient is divided by the human Waves 1–3 standard deviation of that experiment's 14 locked interactions, so that redwood does not dominate the display; the annotated correlations and sign rates are the raw-coefficient slice statistics from Table 5. Light points are the 118 tests that are not Benjamini–Hochberg hits; darker points are the 22 hits, with the nine Bonferroni hits outlined. The 45-degree line is a reference, not a fitted model.

Twin forests recover the average-effect pattern already in Table 4, but person-level correlations with the human forest are weak or wrong-signed in several experiments (base rate −0.11, Linda −0.15, absolute-versus-relative savings −0.53; modest positives for sunk cost, 0.38, and framing, 0.31). Those gaps inherit the estimator dependence documented in Section 3, and we do not treat a forest-to-forest comparison as a test of the twins.

### 4.4. Policy value relative to the human-side linear index

A natural managerial translation is a targeting comparison. We fit the joint OLS index \(\tau(x) = b + d'Z\) on Waves 1–3 only, once from human outcomes and once from headline-twin outcomes, and we evaluate Hajek estimates of \(E[Y(\pi(X))]\) on Wave 4, the same 1,821 complete cases, with empirical propensity in the evaluation sample. The pre-stated policies are: treat the top 20%, treat the top 50%, and treat if and only if \(\tau(x) > 0\), plus treat-none and treat-all. Uncertainty is a 1,000-replicate person-level bootstrap. The human-side index is a reference, not the true conditional average treatment effect; shares are relative to that index, not “the true targeting value.”

In this same-sign panel, the threshold-0 rule often collapses to treat-all or treat-none (the human index is positive for 89–100% of people in five of the six primary experiments, and for 2% in sunk cost). Capacity rules speak to intensity ranking. A share is defined only when the human incremental value in the denominator is strictly positive and at least as large as its bootstrap standard error. Under that rule, shares versus treat-none are defined for a top-50% policy in five of the six primary experiments and range from 0.76 to 0.85; top-20% shares in the same five experiments range more widely, from 0.58 to 1.00, and several standard errors are large. The sixth experiment, sunk cost, has a negative human increment versus treat-none, so that share is not defined. Because the defined shares are not stable across the six experiments, we do not quote a single percentage as the targeting value of headline twins. Incremental values and usability flags are in Appendix G.

## 5. An evaluation standard and a use boundary

The public Twin-2K-500 release will support more than a second look at item-level accuracy and average-effect check marks. It will also support a sharper question: if digital twins are to stand in for people in decisions that depend on heterogeneity, is an average-effect check-mark table enough? For the headline specification, the answer is no. The constructive part of the paper is not a new estimator. It is an evaluation standard, practical use of existing tools, and a use boundary. Table 6 is the citable protocol.

**Table 6.** An evaluation protocol for digital twins when the intended use depends on heterogeneity. The right-most column is an implication for use of this headline specification, not a grade of the data paper.

| Requirement | What to report | This headline specification | Implication for use |
| --- | --- | --- | --- |
| Average effects | Sign and magnitude, on the same scale as humans | Redwood: 0.59 ft versus 592.91 ft. Table 3's rule is satisfied; the magnitudes are not comparable. | Average-effect check marks are not enough. |
| Locked moderator vector | Same-sign rate and coefficient correlation, with a human retest reliability ceiling on the same slice | 58.6% / 0.11 on 140 tests; on 22 Benjamini–Hochberg hits, 50% / 0.12 versus human retest 0.81 | This specification does not reproduce the human-side moderation pattern. |
| Individual effects | Name the estimator and compare dispersion with the linear projection | Default-forest standard deviations are 22–37% of joint-OLS \(\tau\) standard deviations; a linear DML projection matches that linear scale by construction | If a twin is used to simulate \(\tau(x)\), say which estimator produced it, and do not treat a default forest as if it preserved magnitude. |
| Use boundary | State what this specification should not be used for | In this panel, sign-based targeting is mostly vacuous; intensity ranking and cost thresholds are the relevant objects. | Headline twins in this release should not be used off the shelf to simulate who to treat, or how strongly, in these experiments. |

The targeting implication needs a direct statement. In this panel, the default forest's share of positive individual effects is 0 or 1, and the OLS index also mostly stays on one side of zero. Sign-based targeting is therefore mostly vacuous: a “treat if \(\tau(x) > 0\)” rule is close to treat-all or treat-none. The relevant objects are intensity ranking, and whether an effect clears a cost threshold. Other marketing problems have sleeper or sign-flip targeting, in which some people should be treated and others should not. This panel largely does not, and we do not invent a flip.

Appendix A compares a mixed logit and a machine-learning classifier on the 40-product random-price task. Its job in this paper is limited but useful: in the same task, a predictive criterion and a policy criterion can select different models, which is further evidence that what one evaluates determines which method wins. We report both criteria and both waves, and we do not pick a single winner after seeing Wave 4. Appendix B reports a local-linear forest as a pre-stated sensitivity. With a disclosed computational adaptation, it does not shrink like the default forest, but person-level Wave-4 correlations are weaker; we do not promote it as a replacement.

The limits of the design should travel with these claims. Wave-1 cognitive scores are concurrent with some of the experiments. The Wave-4 cut follows a data-dependent shrink of the moderator set, not a blank-slate pre-registration. Complete-case analyses that use all 14 moderators have *n* = 1,821. Loss aversion remains outside the locked set. Twin conclusions are about the headline specification, not about every later model. Seventy-nine people have duplicate keys in the price string; the pricing comparison uses 1,979 people and does not silently drop the issue. Documentation notes are in Appendix C.

What we do not do is also part of the contribution. We do not recruit a new sample, we do not call a new model, and we do not invent an estimator to make either the forest or the twins look more heterogeneous. The public release already supports a sharper evaluation than average-effect check marks, and it already shows where a default forest stops being a good description of magnitude moderation — and where headline twins, under that sharper standard, should not be asked to stand in for people.

## References

Argyle, L. P., Busby, E. C., Fulda, N., Gubler, J. R., Rytting, C., and Wingate, D. (2023). Out of one, many: Using language models to simulate human samples. *Political Analysis* 31(3): 337–351. https://doi.org/10.1017/pan.2023.2

Athey, S., Tibshirani, J., and Wager, S. (2019). Generalized random forests. *Annals of Statistics* 47(2): 1148–1178.

Benjamini, Y., and Hochberg, Y. (1995). Controlling the false discovery rate: A practical and powerful approach to multiple testing. *Journal of the Royal Statistical Society, Series B* 57(1): 289–300.

Brand, J., Israeli, A., and Ngwe, D. (2023). Using LLMs for market research. Harvard Business School Working Paper 23-062. https://doi.org/10.2139/ssrn.4395751

Chernozhukov, V., Chetverikov, D., Demirer, M., Duflo, E., Hansen, C., Newey, W., and Robins, J. (2018). Double/debiased machine learning for treatment and structural parameters. *Econometrics Journal* 21(1): C1–C68.

Ellickson, P. B., Kar, W., and Reeder, J. C., III (2023). Estimating marketing component effects: Double machine learning from targeted digital promotions. *Marketing Science* 42(4): 704–728. https://doi.org/10.1287/mksc.2022.1401

Goli, A., and Singh, A. (2024). Frontiers: Can large language models capture human preferences? *Marketing Science* 43(4): 709–722. https://doi.org/10.1287/mksc.2023.0306

Gordon, B. R., Moakler, R., and Zettelmeyer, F. (2023). Close enough? A large-scale exploration of non-experimental approaches to advertising measurement. *Marketing Science* 42(4): 768–793. https://doi.org/10.1287/mksc.2022.1413

Gui, G., and Toubia, O. (2023). The challenge of using LLMs to simulate human behavior: A causal inference perspective. arXiv:2312.15524. https://doi.org/10.2139/ssrn.4650172

Horton, J. J., Filippas, A., and Manning, B. S. (2023). Large language models as simulated economic agents: What can we learn from Homo silicus? NBER Working Paper 31122 (revised February 2026). https://doi.org/10.3386/w31122

Toubia, O., Gui, G. Z., Peng, T., Merlau, D. J., Li, A., and Chen, H. (2025). Database report: Twin-2K-500: A data set for building digital twins of over 2,000 people based on their answers to over 500 questions. *Marketing Science* 44(6): 1446–1455. https://doi.org/10.1287/mksc.2025.0262

von Zahn, M., Bauer, K., Mihale-Wilson, C., Jagow, J., Speicher, M., and Hinz, O. (2025). Smart green nudging: Reducing product returns through digital footprints and causal machine learning. *Marketing Science* 44(4): 954–969. https://doi.org/10.1287/mksc.2022.0393

Wager, S., and Athey, S. (2018). Estimation and inference of heterogeneous treatment effects using random forests. *Journal of the American Statistical Association* 113(523): 1228–1242.

Wang, M., Zhang, D. J., and Zhang, H. (2026). Large language models for market research: A data-augmentation approach. *Marketing Science* 45(4): 728–751. https://doi.org/10.1287/mksc.2025.0009

Yoganarasimhan, H., Barzegary, E., and Pani, A. (2023). Design and evaluation of optimal free trials. *Management Science* 69(6): 3220–3240. https://doi.org/10.1287/mnsc.2022.4507
