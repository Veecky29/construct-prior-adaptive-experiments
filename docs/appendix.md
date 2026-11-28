# Online appendix

Working draft, accompanying “Average Effects Are Not Enough: Evaluating LLM Digital Twins for Heterogeneity-Dependent Marketing Decisions.” These materials are not a third main study. Appendix A exists because, in the same pricing task, a predictive criterion and a policy criterion can select different models. Appendix B is a pre-stated local-linear forest sensitivity, reported with the computational adaptation it required and with weaker retest stability than the default forest.

## A. Mixed logit and machine learning on randomized prices

The 40-product random-price task compares a structural random-coefficient logit with a machine-learning classifier on an 11-point randomized price grid, using both a predictive criterion and a policy criterion, and a same-price confirmation in Wave 4. We do not crown a winner after seeing Wave 4, and we do not treat this comparison as part of the headline-twin evaluation in the main text. Its job is to show that what one evaluates can change which method wins.

Prices are randomized from 0% to 200% of the regular price. The primary sample drops the 79 people with duplicate keys in the price string and uses 1,979 people. All 79 still have 40 unique product indices; 72 have conflicting prices for a repeated key. A first-price-wins parse can include them and is used only as a Wave-3 descriptive note (purchase rate 0.463 versus 0.429 on the clean file). They are not added to the locked hold-out split.

A person-level 80/20 hold-out within Wave 3 (seed 20261128; 1,583 training people and 396 hold-out people) is used to compare a product-fixed-effects logit, mixed logits with a random price coefficient and, in one specification, a random intercept, and a histogram gradient-boosting classifier. Hold-out person identifiers were saved, and Wave-4 purchase outcomes were opened only after the Wave-3 hold-out comparison had been written down. Wave 4 is a same-price confirmation: models are not refit. Marginal cost is set to 50% of the regular price, profit is (price − cost) × purchase, and policy value is an inverse-probability-weighted mean of realized profit among hold-out rows whose randomized price equals the model's recommended grid point. It is seller profit under that assumption, not a consumer-surplus integral.

Both mixed logits converge on CPU. A random price coefficient yields \(\mu_\beta = -2.03\) and \(\sigma_\beta = 0.93\). Adding a random intercept yields \(\mu_\beta = -2.11\), \(\sigma_\beta = 0.86\), and \(\sigma_u = 1.01\). The mixing standard deviations are large relative to the mean price coefficient: there is substantial unobserved heterogeneity in price sensitivity. For new people, however, integrating out that mixing distribution does not improve hold-out prediction relative to a product-fixed-effects logit. Wave-3 hold-out areas under the curve are 0.803 for the fixed-effects logit and about 0.803 for both mixed logits. That is the expected estimand: the hold-out probability uses the mixing distribution, not a person-specific posterior. The fixed-effects logit is \(\ell_2\)-penalized; the mixed logits are unpenalized maximum likelihood, so slope magnitudes are not digit-for-digit comparable.

Table A1 reports Wave-3 hold-out prediction and inverse-probability-weighted profit, and the Wave-4 confirmation of the same models and the same recommended prices. Histogram gradient boosting has the best predictive metrics in Wave 3 (area under the curve 0.823, log-loss 0.509, Brier score 0.169; training area under the curve 0.883) and the best product-level policy value in Wave 3 (1.675, versus 1.588 for the mixed logit with a random intercept, 1.423 for the fixed-effects logit, and 1.377 for always charging the regular price). A personalized boosting policy is worse than the product-level boosting policy (1.547). Predicted profit at the observed random prices is better calibrated for boosting (0.430 versus realized 0.367) than for the logits (0.54–0.58).

Wave-4 prices match Wave 3 on 100% of the 15,840 hold-out person–product rows. Purchase outcomes agree on 84.2% of those rows (hold-out purchase rates 0.419 then 0.433). The predictive ranking is unchanged: boosting 0.827, the fixed-effects logit 0.805, and the mixed logits about 0.804. The policy ranking flips. With the same recommended prices and the same cost assumption, the mixed logit with a random intercept has inverse-probability-weighted profit of 1.671, the price-only mixed logit 1.636, boosting 1.629, and the fixed-effects logit 1.537. Gradient boosting leads on prediction in both waves; the policy ranking is split across waves. We report both criteria and both waves, under the stated cost assumption, and we do not pick a single winner after seeing Wave 4.

**Table A1.** Pricing comparison on the Wave-3 person-level hold-out (*n* = 396 people, 15,840 rows) and Wave-4 same-price confirmation. Profit is inverse-probability-weighted seller profit per row under the assumption that marginal cost equals 50% of the regular price. Policies are product-level unless noted.

| Model | Wave-3 AUC | Wave-3 IPW profit | Wave-4 AUC | Wave-4 IPW profit |
| --- | ---: | ---: | ---: | ---: |
| Logit with product fixed effects | 0.803 | 1.423 | 0.805 | 1.537 |
| Mixed logit, random price | 0.802 | 1.389 | 0.804 | 1.636 |
| Mixed logit, random price and intercept | 0.803 | 1.588 | 0.804 | 1.671 |
| Histogram gradient boosting, product-level policy | 0.823 | 1.675 | 0.827 | 1.629 |
| Histogram gradient boosting, personalized policy | 0.823 | 1.547 | — | — |
| Always regular price (*r* = 1) | — | 1.377 | — | — |

## B. Local linear forests

The main text reports a default causal forest and a linear double-machine-learning projection. A pre-stated alternative, tried only if it installed and ran on CPU without a long hunt, was a local-linear forest. Bayesian causal forests were not run: R was not available, and installing it plus `bcf` or `bartCause` is not a short install.

An off-the-shelf orthogonal random forest with package-default local residualization did not finish the first experiment in more than 12 minutes; the treatment model repeatedly hit its iteration limit, and that run was stopped. The reported run uses the same pre-stated tree count (200) and seed 20261128, with two computational adaptations that were not chosen to enlarge individual-effect dispersion: global residualization, and the same gradient-boosting nuisances used in the main text (a classifier for the treatment). The method was not retuned to beat the default forest or the linear index.

**Table B1.** Local-linear forest individual effects on the same complete cases (*n* = 1,821), with the feasibility adaptation disclosed.

| Experiment | LLF mean | LLF SD | share>0 | corr. with \(\tau_{\mathrm{OLS}}\) | Wave-13 to Wave-4 ITE corr. | Default-forest Wave-13 to Wave-4 corr. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Base rate | 16.17 | 8.98 | 0.96 | 0.82 | 0.53 | 0.86 |
| Outcome bias | 0.79 | 0.49 | 0.96 | 0.82 | 0.69 | 0.75 |
| Sunk cost | −4.21 | 2.30 | 0.04 | 0.82 | 0.70 | 0.78 |
| Anchor, redwood | 554.2 | 205.3 | 1.00 | 0.75 | 0.49 | 0.82 |
| Absolute vs. relative savings | 0.40 | 0.16 | 0.98 | 0.76 | 0.65 | 0.88 |
| Myside | 0.35 | 0.39 | 0.82 | 0.74 | 0.63 | 0.78 |
| Framing (contrast) | 1.03 | 0.38 | 0.99 | 0.64 | 0.21 | 0.02 |

Local-linear individual-effect standard deviations are at or above the joint-OLS \(\tau(x)\) standard deviations (base rate 8.98 versus 7.67; redwood 205.3 versus 151.1; myside 0.39 versus 0.31), and the share of positive effects is closer to OLS than the default forest is. Correlation with \(\tau_{\mathrm{OLS}}\) is 0.59–0.82 across the ten experiments. That is not a reason to replace the default forest or the linear projection in the main text. Local-linear second stages can inflate dispersion, and person-level Wave-4 correlations are weaker than those of the default forest on the stable-moderation experiments (base rate 0.53 versus 0.86; redwood 0.49 versus 0.82; absolute-versus-relative savings 0.65 versus 0.88). We report the check, disclose the adaptation, and do not promote a local-linear forest as the heterogeneity method for this design.

## C. Documentation notes

These notes are not identification claims and were moved out of the introduction so that the paper does not lead with typo-hunting. We do not silently “correct” official appendix figures, and we do not recode items to force a match.

Probability matching is between-subject in the files (1,032 cards, 1,026 dice) despite the within-subject label in official Table 3.

On web-appendix p. 45, the printed first-administration redwood “means” are 839.18 and 165.00, with *t* = 22.03. Those printed means are exactly the standard deviations we compute; our means are 805.10 and 212.18, and the printed *t* matches. The second administration, printed as 824.01 versus 213.17 with *t* = 20.80, matches our Wave-4 means and *t* exactly. We quote the computed first-administration means and treat the printed first-administration “means” as a typo.

Less-is-more question 3 does not match the printed appendix. Waves 1–3 means we compute are 4.314, 4.668, and 4.671, with *F* = 15.33, against printed 4.44, 4.75, and 4.74, with *F* = 11.19. We do not recode `QID177`, `QID178`, or `QID179` to force a match.

## D. Locked Benjamini–Hochberg hits and projection sign checks

Table D1 lists the 22 locked Benjamini–Hochberg hits from the 140 one-at-a-time tests, with Wave-4 stability and the corresponding headline-twin interaction. Several base-rate \(\times\) cognition signs flip on twins. Absolute-versus-relative savings \(\times\) discounting keeps its human sign in Wave 4 but has Wave-4 *p* = 0.19. Redwood \(\times\) female flips in Wave 4 (*p* = 0.78). The Allais \(\times\) age twin coefficient is zero at reported precision, so it is not counted as same-signed.

**Table D1.** The 22 locked Benjamini–Hochberg hits, Wave-4 human stability, and headline-twin interactions.

| Experiment | Moderator | Human W13 | *p* | *q* | Human W4 | W4 *p* | Same sign W4 | Twin | Twin same sign |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Base rate | Numeracy | 6.128 | 1.01e-09 | 1.41e-07 | 5.282 | 1.80e-08 | 1 | −0.473 | 0 |
| Base rate | Syllogism | 4.417 | 3.17e-06 | 2.22e-04 | 4.655 | 2.28e-07 | 1 | −0.433 | 0 |
| Abs. vs rel. savings | Discounting | −0.102 | 5.78e-06 | 2.70e-04 | −0.030 | 0.192 | 1 | −0.006 | 1 |
| Base rate | Financial literacy | 4.243 | 2.55e-05 | 8.93e-04 | 3.354 | 2.80e-04 | 1 | −0.075 | 0 |
| Anchor, redwood | Numeracy | −128.894 | 7.81e-05 | 0.00219 | −159.846 | 4.00e-07 | 1 | −0.316 | 1 |
| Base rate | Cognitive reflection | 3.786 | 9.89e-05 | 0.00231 | 1.846 | 0.0441 | 1 | −0.784 | 0 |
| Outcome bias | Fluid ability | −0.211 | 2.57e-04 | 0.00514 | −0.148 | 0.00366 | 1 | −0.007 | 1 |
| Base rate | Fluid ability | 3.479 | 3.46e-04 | 0.00548 | 4.598 | 3.98e-07 | 1 | −0.238 | 0 |
| Sunk cost | Fluid ability | −0.929 | 3.53e-04 | 0.00548 | −0.883 | 3.11e-04 | 1 | −0.042 | 1 |
| Outcome bias | Age | 0.209 | 3.92e-04 | 0.00549 | 0.117 | 0.0314 | 1 | 0.001 | 1 |
| Myside | Political ideology | −0.206 | 5.51e-04 | 0.00701 | −0.160 | 0.00544 | 1 | −0.057 | 1 |
| Anchor, redwood | Female | 86.719 | 0.00113 | 0.0125 | −8.146 | 0.783 | 0 | −0.045 | 0 |
| Myside | GREEN values | −0.207 | 0.00116 | 0.0125 | −0.194 | 0.00113 | 1 | −0.005 | 1 |
| Abs. vs rel. savings | Crystallized ability | 0.066 | 0.00141 | 0.0141 | 0.078 | 1.16e-04 | 1 | −0.014 | 0 |
| Sunk cost | Political ideology | −0.805 | 0.00152 | 0.0141 | −0.828 | 7.43e-04 | 1 | −1.058 | 1 |
| Base rate | Discounting | −3.119 | 0.00161 | 0.0141 | −0.743 | 0.445 | 1 | −0.044 | 1 |
| Sunk cost | Discounting | 0.793 | 0.00224 | 0.0172 | 0.480 | 0.0397 | 1 | −0.054 | 0 |
| Sunk cost | Crystallized ability | −0.783 | 0.00224 | 0.0172 | −0.798 | 0.00127 | 1 | −0.228 | 1 |
| Base rate | Crystallized ability | 3.067 | 0.00234 | 0.0172 | 3.476 | 1.57e-04 | 1 | −0.377 | 0 |
| Outcome bias | Discounting | 0.203 | 0.00431 | 0.0302 | 0.169 | 0.00554 | 1 | 0.007 | 1 |
| Abs. vs rel. savings | Need for cognition | 0.057 | 0.00551 | 0.0367 | 0.038 | 0.0597 | 1 | −0.026 | 0 |
| Allais | Age | −0.056 | 0.00753 | 0.0479 | −0.042 | 0.0438 | 1 | 0.000 | 0 |

On the 22 hits, Wave-4 signs of the joint OLS \(d\) vector, of C1, and of C2 agree for 20 of 22 coefficients. The exceptions are redwood \(\times\) female (the known one-at-a-time flip, Wave-4 *p* = 0.78) and, for the joint and C2 vectors, base rate \(\times\) cognitive reflection (the locked one-at-a-time interaction keeps its sign and has Wave-4 *p* = 0.044). These figures are stability checks, not a bake-off after seeing Wave 4.

## E. Full leaf-size grid

Table E1 reports individual-effect standard deviations for the pre-stated leaf grid {5, 10, 20, 40, 80} on the same complete cases (*n* = 1,821), with 200 trees, seed 20261128, and the same nuisance models. Table E2 reports the share of positive individual effects. Every leaf is reported; none was selected after seeing which one produced more heterogeneity.

**Table E1.** Default-forest individual-effect standard deviations by minimum leaf size, and the joint-OLS \(\tau(x)\) standard deviation.

| Experiment | Leaf 5 | Leaf 10 | Leaf 20 | Leaf 40 | Leaf 80 | OLS SD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Base rate | 4.41 | 3.77 | 3.23 | 2.85 | 2.66 | 7.67 |
| Sunk cost | 0.939 | 0.759 | 0.606 | 0.494 | 0.328 | 1.85 |
| Anchor, redwood | 76.16 | 57.27 | 49.71 | 38.13 | 24.40 | 151.11 |
| Myside | 0.168 | 0.127 | 0.097 | 0.068 | 0.055 | 0.311 |
| Outcome bias | 0.187 | 0.151 | 0.117 | 0.088 | 0.066 | 0.404 |
| Abs. vs rel. savings | 0.076 | 0.063 | 0.052 | 0.037 | 0.034 | 0.135 |
| Framing (contrast) | 0.138 | 0.100 | 0.072 | 0.051 | 0.038 | 0.258 |
| Allais | 0.055 | 0.041 | 0.028 | 0.018 | 0.012 | 0.101 |
| Linda | 0.160 | 0.125 | 0.093 | 0.079 | 0.059 | 0.323 |
| Anchor, African countries | 33.42 | 28.04 | 22.39 | 12.21 | 9.86 | 29.46 |

**Table E2.** Share of positive individual effects by leaf size, and the joint-OLS share.

| Experiment | Leaf 5 | 10 | 20 | 40 | 80 | OLS share>0 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Base rate | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.972 |
| Sunk cost | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.020 |
| Anchor, redwood | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| Myside | 0.985 | 0.999 | 1.000 | 1.000 | 1.000 | 0.892 |
| Outcome bias | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.979 |
| Abs. vs rel. savings | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.979 |
| Framing (contrast) | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| Allais | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.007 |
| Linda | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.997 |
| Anchor, African countries | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.797 |

## F. Reliability-slice details

Table 5 in the main text reports twin–human agreement by slice. Disattenuation is always \(r_{\text{twin, human}} / \sqrt{r_{\text{human retest}}}\) within the same slice. The 140-coefficient correlation of 0.11 must not be divided by the square root of the 22-hit retest reliability of 0.81. Twin versus Wave-4 human correlations, not shown in Table 5, are 0.159 (56.4% same sign) on all 140 tests, 0.061 (59.1%) on the 44 raw *p* < 0.05 tests, 0.072 (54.5%) on the 22 hits, and 0.052 (4 of 9) on the Bonferroni hits.

## G. Policy-value table

Table G1 reports Hajek incremental Wave-4 values for the pre-stated policies, relative to the human-side linear index (a reference, not truth). A share is defined only when the denominator is strictly positive and at least as large as its bootstrap standard error. Framing is a contrast and was not used to select a headline number. Threshold-0 often collapses toward treat-all or treat-none; shares near 1 under that rule can be collapse artifacts. Because defined capacity shares are not stable across the six primary experiments, the main text does not quote a single percentage.

**Table G1.** Incremental Hajek values and shares of headline-twin OLS indices relative to the human-side linear index. Wave 4, *n* = 1,821, 1,000 bootstrap replicates, seed 20261129.

| Experiment | Policy | Baseline | Human inc. (SE) | Twin inc. (SE) | Share (SE) |
| --- | --- | --- | ---: | ---: | --- |
| Base rate | Top 20% | vs none | 5.481 (0.578) | 3.178 (0.733) | 0.580 (0.160) |
| Base rate | Top 50% | vs none | 12.082 (0.765) | 9.235 (0.901) | 0.764 (0.082) |
| Base rate | Threshold 0 | vs none | 18.674 (1.052) | 19.014 (1.030) | 1.018 (0.018) |
| Sunk cost | Top 20% | vs all | 3.266 (0.252) | 2.936 (0.251) | 0.899 (0.060) |
| Sunk cost | Top 50% | vs all | 2.367 (0.205) | 1.976 (0.208) | 0.834 (0.089) |
| Sunk cost | Threshold 0 | vs all | 3.400 (0.261) | 0.000 (0.016) | 0.000 (0.005) |
| Sunk cost | Top 20% | vs none | −0.111 (0.154) | −0.441 (0.160) | not defined |
| Anchor, redwood | Top 20% | vs none | 162.107 (23.263) | 122.220 (18.291) | 0.754 (0.132) |
| Anchor, redwood | Top 50% | vs none | 375.208 (31.040) | 319.541 (28.405) | 0.852 (0.073) |
| Anchor, redwood | Threshold 0 | vs none | 614.937 (32.444) | 409.792 (40.528) | 0.666 (0.057) |
| Myside | Top 20% | vs none | 0.150 (0.035) | 0.132 (0.040) | 0.875 (0.255) |
| Myside | Top 50% | vs none | 0.326 (0.048) | 0.271 (0.053) | 0.832 (0.151) |
| Myside | Threshold 0 | vs none | 0.451 (0.060) | 0.380 (0.062) | 0.843 (0.105) |
| Outcome bias | Top 20% | vs none | 0.183 (0.031) | 0.183 (0.034) | 0.999 (0.199) |
| Outcome bias | Top 50% | vs none | 0.401 (0.045) | 0.308 (0.049) | 0.769 (0.115) |
| Outcome bias | Threshold 0 | vs none | 0.565 (0.057) | 0.292 (0.057) | 0.517 (0.088) |
| Abs. vs rel. savings | Top 20% | vs none | 0.112 (0.011) | 0.069 (0.013) | 0.621 (0.138) |
| Abs. vs rel. savings | Top 50% | vs none | 0.254 (0.016) | 0.208 (0.018) | 0.817 (0.072) |
| Abs. vs rel. savings | Threshold 0 | vs none | 0.421 (0.022) | 0.428 (0.022) | 1.017 (0.011) |
| Framing (contrast) | Top 20% | vs none | 0.179 (0.031) | 0.190 (0.026) | 1.066 (0.208) |
| Framing (contrast) | Top 50% | vs none | 0.427 (0.044) | 0.446 (0.040) | 1.045 (0.092) |
| Framing (contrast) | Threshold 0 | vs none | 0.907 (0.056) | 0.703 (0.051) | 0.776 (0.033) |

Rows whose human increment versus the stated baseline is not strictly positive and at least as large as its bootstrap standard error are omitted except for sunk cost versus treat-none, which is shown to document that the share is not defined. Forest-score sensitivities and Horvitz–Thompson estimates are in the Stage 5 output files and are not used as headline results.

## H. Winsorized anchoring and loss aversion

### H.1. Winsorized anchoring

A separate 28-test family winsorizes the two anchoring outcomes at the Wave-3 1st and 99th percentiles (redwood 50–3,000 feet; African countries 0–100). It yields 10 raw hits, 7 Benjamini–Hochberg hits, and 5 Bonferroni hits; all 7 Benjamini–Hochberg hits keep their sign in Wave 4, and 5 remain *p* < 0.05. This family is not pooled into the primary 140 tests.

### H.2. Loss aversion, kept outside the lock

Official loss aversion is numeric for 664 people and matches Table A2 of the Twin-2K-500 web appendix (mean 0.97, standard deviation 0.66, median 0.89, minimum 0.06, maximum 6.35). The remaining 1,394 people (67.7%) are coded `"no switch"`. That string is not one behavior: 742 people always take the identifying 50/50 lottery, 263 always take $0, and others have a switch on that list but no official coefficient. A single “no switch” dummy would mix opposite tails with pipeline missingness. We do not reconstruct official \(\lambda\) with a new structural estimator.

The robustness measure is a censored switch point on the identifying list only (a 50/50 of +\(x\) and −$8 versus $0, with \(x\) from 7 to 20). Always taking the lottery is coded 6.5, a unique expected switch is the midpoint of the last sure amount and the first lottery, always taking $0 is coded 20.5, and inconsistent patterns (*n* = 164) are missing. The measure is observed for 1,894 people (mean 10.88, median 8.50). Among the 607 people who have both this measure and official \(\lambda\), the correlation is −0.10. The recoding rule was written before new interactions were computed. The measure is not added to the locked 14, and the 140-test family is not reopened.

In a 10-test family, there is one raw *p* < 0.05 (base rate, interaction +2.67, *p* = 0.010) and zero Benjamini–Hochberg or Bonferroni hits. That raw contrast keeps its sign in Wave 4 but has *p* = 0.46. Official \(\lambda\) on the 664 complete cases yields zero raw *p* < 0.05. Adding the recoded measure as a covariate does not overturn the 22 locked Benjamini–Hochberg hits: all 22 keep their sign and remain *p* < 0.05, with a median relative change in the treatment-by-moderator coefficient of about 10%. Adding it to the locked forest does not remove the compression of individual effects (framing individual-effect standard deviation 0.039 versus 0.051; still no sign heterogeneity). Excluding official loss aversion did not hide a major moderator of these ten experiments under the pre-stated recode and corrections. We do not promote the recode to a confirmatory finding.
