# Early prediction of at-risk students in online learning (OULAD)

> **Draft** — CMP6202 Artificial Intelligence and Machine Learning coursework (2026-27). Work in progress.

## Project aim

[TODO — 2–3 sentences in your own words: what is predicted, for whom, and why it matters.]

## Dataset

- **Name:** Open University Learning Analytics Dataset (OULAD)
- **Source:** UCI Machine Learning Repository — https://archive.ics.uci.edu/dataset/349/open+university+learning+analytics+dataset
- **Dataset DOI:** https://doi.org/10.24432/C5KK69
- **Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0) — the raw files in `data/raw/` are redistributed unchanged under this licence.
- **Reference:** Kuzilek, J., Hlosta, M. and Zdrahal, Z. (2017) 'Open University Learning Analytics dataset', *Scientific Data*, 4, 170171. https://doi.org/10.1038/sdata.2017.171

`studentVle.csv` (10,655,280 rows, 453.8 MB) is not in this repository because it is above GitHub's 100 MB file limit.
Download the full archive from the UCI link above and extract `studentVle.csv` into `data/raw/`.

## Repository structure

```text
data/raw/                  original OULAD tables (unchanged, except studentVle.csv)
data/processed/            tables created by the notebooks (week 4, 8 and 12 cutoffs)
figures/                   charts used in the report
01_data_overview.ipynb     studentInfo: size, types, missing values, target
02_data_dictionary.ipynb   every table and column, missing values coded as '?'
03_build_dataset.ipynb     join tables, keep only information available by week 4 / 8 / 12
04_split_baseline.ipynb    two targets, train 2013 / test 2014, majority-class baseline
05_eda_train.ipynb         exploratory analysis on the training set only
06_models_cv.ipynb         pre-processing, five classifiers, 5-fold cross-validation
requirements.txt           Python packages and versions
```

## How to run (Windows, local)

```powershell
git clone https://github.com/AlexLeUIT/oulad-early-warning.git
cd oulad-early-warning
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Open the notebooks in VS Code (Jupyter extension), select the `.venv` kernel, and run them in order (01 → 06) with **Restart** and **Run All**.
Notebooks 03–06 use `cutoff_week = 4` by default; change it to 8 or 12 to reproduce the other cutoffs.

<!-- [TODO — add Google Colab instructions.] -->

<!-- ## Use of generative AI

Claude Code (Anthropic) was used as a tutor: it drafted step-by-step guides, explained the code and checked outputs. All code was typed, run and verified by the author. Details are in Section 1.3 of the report. [TODO — keep consistent with Section 1.3.] -->
