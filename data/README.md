# Data access

Raw and derived datasets are not stored in this repository. `data/` is gitignored except for this file. Download materials into `data/` on a local machine when the protocol in `docs/research-design.md` is implemented. Do not commit the files, and do not commit API keys used to read them.

This note records where the files come from. It does not ship the files.

## Upworthy Research Archive

Headline and image package tests run on Upworthy.com from 24 January 2013 through 30 April 2015.

- Project site: <https://upworthy.natematias.com/>
- Column dictionary, exploratory/confirmatory split, and the randomization warning: <https://upworthy.natematias.com/about-the-archive.html>
- June 2024 reliability update: <https://upworthy.natematias.com/2024-06-upworthy-archive-update.html>
- Open Science Framework archive: <https://osf.io/jd64p/>
- Data descriptor: Matias, Munger, Aubin Le Quere, and Ebersole (2021), *Scientific Data*, <https://doi.org/10.1038/s41597-021-00934-7>
- Author correction (11 July 2024): <https://doi.org/10.1038/s41597-024-03600-w>

The project site states that the archive is released under Creative Commons Attribution 4.0 International. Cite the data descriptor when the archive is used.

The OSF wiki lists the package files that the design expects to find, including:

- `upworthy-archive-exploratory-packages-03.12.2020.csv`
- `upworthy-archive-confirmatory-packages-03.12.2020.csv`
- `upworthy-archive-holdout-packages-03.12.2020.csv`

Confirm the filenames against the OSF project at download time. The about-page still describes confirmatory access through a registered-report process, while the project homepage and the OSF overview say the full archive, including confirmatory and holdout files, is on OSF. Trust the files that are actually present.

Before any causal comparison or policy replay, drop tests flagged for the randomization problem dated 25 June 2013 through 10 January 2014. The about-page dictionary documents a `problem` indicator. The same page also names `randomization_imbalace_risk`, with that spelling. The Scientific Data correction describes a dummy called `problem`. Use the column that the downloaded dictionary defines.

The archive stores aggregate impressions and clicks for each package. It does not include person-level records, and it does not include image files. Packages are headline–image bundles identified in part by `eyecatcher_id`.

## Banerjee and Urminsky (2025)

- Article: <https://doi.org/10.1287/mksc.2021.0018>
- The article says the online appendix and data files are available at that DOI.
- The author research page links public materials at <https://osf.io/826jq/>: <https://akshinabanerjee.com/research>

The OSF project includes dictionary materials (`word lists.xlsx`), a scoring script (`python_dictionary_detection_osf.py`), a note titled `Read before further analyses.docx`, folders for the authors’ completed judgment studies, and cleaned analysis files. Read the note before using the script. The judgment-study folders document validation the authors already completed. They are not a plan to recruit new raters.

One cleaned confirmatory file on that project is on the order of 90 MB. Keep it under `data/` and out of git.

## LOLA replication materials

Ye, Yoganarasimhan, and Zheng’s code repository is <https://github.com/DDDOH/LLM_News>. Their README points back to <https://osf.io/jd64p/> as the original data and also links a Kaggle copy of preprocessed files: <https://www.kaggle.com/datasets/shuffleofficial/lola-llm-assisted-online-learning-algorithm>.

Use the OSF archive as the source of record. The Kaggle files are a derived convenience copy and can embed the authors’ processing choices. Do not treat those derived files as a substitute for the sample rules in `docs/research-design.md`.

## What not to put in git

- Archive CSVs, Banerjee and Urminsky supplements, embeddings, model weights, and simulated click logs
- `.env` files, tokens, and Kaggle or OpenAI credentials
- Contents of `logs/`
