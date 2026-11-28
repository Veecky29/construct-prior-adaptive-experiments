# Online appendix

Working draft, accompanying “Evaluating Official Digital Twins Beyond Average Treatment Effects.” These materials are not a third main study. Pricing is a separate comparison of a mixed logit and a machine-learning classifier. The local-linear forest is a pre-stated sensitivity, reported with the computational adaptation it required and with weaker retest stability than the default forest.

## A. Mixed logit and machine learning on randomized prices

The 40-product random-price task compares a structural random-coefficient logit with a machine-learning classifier on an 11-point randomized price grid, using both a predictive criterion and a policy criterion, and a same-price confirmation in Wave 4. We do not crown a winner after seeing Wave 4, and we do not treat this comparison as part of the official-twin evaluation in the main text.

Prices are randomized from 0% to 200% of the regular price. The primary sample drops the 79 people with duplicate keys in the price string and uses 1,979 people. All 79 still have 40 unique product indices; 72 have conflicting prices for a repeated key. A first-price-wins parse can include them and is used only as a Wave-3 descriptive note (purchase rate 0.463 versus 0.429 on the clean file). They are not added to the locked hold-out split.

A person-level 80/20 hold-out within Wave 3 (seed 20261128; 1,583 training people and 396 hold-out people) is used to compare a product-fixed-effects logit, mixed logits with a random price coefficient and, in one specification, a random intercept, and a histogram gradient-boosting classifier. Hold-out person identifiers were saved, and Wave-4 purchase outcomes were opened only after the Wave-3 hold-out comparison had been written down. Wave 4 is a same-price confirmation: models are not refit. Marginal cost is set to 50% of the regular price, profit is (price − cost) × purchase, and policy value is an inverse-probability-weighted mean of realized profit among hold-out rows whose randomized price equals the model’s recommended grid point. It is seller profit under that assumption, not a consumer-surplus integral.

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

## C. Additional documentation

### C.1. Winsorized anchoring

A separate 28-test family winsorizes the two anchoring outcomes at the Wave-3 1st and 99th percentiles (redwood 50–3,000 feet; African countries 0–100). It yields 10 raw hits, 7 Benjamini–Hochberg hits, and 5 Bonferroni hits; all 7 Benjamini–Hochberg hits keep their sign in Wave 4, and 5 remain *p* < 0.05. This family is not pooled into the primary 140 tests.

### C.2. Loss aversion, kept outside the lock

Official loss aversion is numeric for 664 people and matches Table A2 of the Twin-2K-500 web appendix (mean 0.97, standard deviation 0.66, median 0.89, minimum 0.06, maximum 6.35). The remaining 1,394 people (67.7%) are coded `"no switch"`. That string is not one behavior: 742 people always take the identifying 50/50 lottery, 263 always take $0, and others have a switch on that list but no official coefficient. A single “no switch” dummy would mix opposite tails with pipeline missingness. We do not reconstruct official \(\lambda\) with a new structural estimator.

The robustness measure is a censored switch point on the identifying list only (a 50/50 of +\(x\) and −$8 versus $0, with \(x\) from 7 to 20). Always taking the lottery is coded 6.5, a unique expected switch is the midpoint of the last sure amount and the first lottery, always taking $0 is coded 20.5, and inconsistent patterns (*n* = 164) are missing. The measure is observed for 1,894 people (mean 10.88, median 8.50). Among the 607 people who have both this measure and official \(\lambda\), the correlation is −0.10. The recoding rule was written before new interactions were computed. The measure is not added to the locked 14, and the 140-test family is not reopened.

In a 10-test family, there is one raw *p* < 0.05 (base rate, interaction +2.67, *p* = 0.010) and zero Benjamini–Hochberg or Bonferroni hits. That raw contrast keeps its sign in Wave 4 but has *p* = 0.46. Official \(\lambda\) on the 664 complete cases yields zero raw *p* < 0.05. Adding the recoded measure as a covariate does not overturn the 22 locked Benjamini–Hochberg hits: all 22 keep their sign and remain *p* < 0.05, with a median relative change in the treatment-by-moderator coefficient of about 10%. Adding it to the locked forest does not remove the compression of individual effects (framing individual-effect standard deviation 0.039 versus 0.051; still no sign heterogeneity). Excluding official loss aversion did not hide a major moderator of these ten experiments under the pre-stated recode and corrections. We do not promote the recode to a confirmatory finding.
