# Language Constructs as Transferable Priors for Adaptive Experiments

**Working title, provisional.** It will be revised or dropped if the diagnostic in the protocol fails. The title is not a claim that the result is already known.

This repository asks whether language constructs that Banerjee and Urminsky validated on Upworthy headlines can serve as a transferable prior for allocating scarce impressions across headline packages. The intended contribution is a traffic-allocation policy for content experiments, written for *Marketing Science*. It is not a new language model, and it is not a re-estimate of the average click effect of those constructs. The comparison set is a fixed A/B rule, a standard bandit, and LOLA (Ye, Yoganarasimhan, and Zheng), evaluated by offline replay of existing public tests. No new human subjects and no new live experiment are part of the design.

## How to navigate

| Path | What it is |
| --- | --- |
| [docs/research-design.md](docs/research-design.md) | The research-design protocol, in Chinese. Read this before writing code. |
| [data/README.md](data/README.md) | Where to obtain the Upworthy archive and the Banerjee and Urminsky materials. |
| `src/` | Empty. Scoring and replay code are not written yet. |
| `logs/` | Empty. Reserved for local run logs. |
| `requirements.txt` | A placeholder. No analysis stack is pinned. |

## Data access

The data are not in this repository. Start at [data/README.md](data/README.md).

- Upworthy Research Archive (2013–2015 headline package tests), including the June 2024 reliability update: <https://osf.io/jd64p/>
- Banerjee and Urminsky, *Marketing Science* (2025; online 4 November 2024): <https://doi.org/10.1287/mksc.2021.0018>
- Ye, Yoganarasimhan, and Zheng, LOLA, *Marketing Science* (2025; online 24 March 2025): <https://doi.org/10.1287/mksc.2024.0990>, code at <https://github.com/DDDOH/LLM_News>

Raw files belong on disk under `data/`, which git ignores. Do not commit them.
