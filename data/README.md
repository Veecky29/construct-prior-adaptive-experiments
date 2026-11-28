# Data (not stored in this repository)

This project uses the official Twin-2K-500 release only. Raw files belong on a local disk under `data/`, which git ignores. Do not commit them, and do not commit official publisher PDFs.

## Source

- Hugging Face: https://huggingface.co/datasets/LLM-Digital-Twin/Twin-2K-500
- License: CC BY 4.0
- Citation (required): Toubia, Gui, Peng, Merlau, Li, and Chen (2025), *Marketing Science* 44(6): 1446–1455, https://doi.org/10.1287/mksc.2025.0262
- The analyses in this repository were run on pinned revision `f883165a3026fde855dfd448e0cd16443ab257b6`.

The release includes human responses from 2,058 U.S. Prolific respondents across four survey waves, constructed measures, and official digital-twin simulations under several specifications. The headline specification used in the paper, and in our analyses, is text-persona input with GPT-4.1-mini at temperature 0. Wave 4 is a same-condition retest, not a new randomization. The 40-product random-price task is administered in Wave 3 and repeated in Wave 4 with the same prices.

## Article and online appendix

The journal article and web appendix are obtained from INFORMS PubsOnline (institutional access may be required):

- Article: https://pubsonline.informs.org/doi/10.1287/mksc.2025.0262
- Web appendix: https://pubsonline.informs.org/doi/suppl/10.1287/mksc.2025.0262/suppl_file/mksc.2025.0262.sm1.pdf

Keep local copies outside the repository.
