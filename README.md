# Early prediction of at-risk students in online learning (OULAD)

CMP6202 Artificial Intelligence and Machine Learning coursework (2026-27).

## Project aim

This project predicts the outcome of each enrolment in the Open University Learning Analytics Dataset at weeks 4, 8 and 12, using only data available by each cutoff.
It has two targets: `final_result` (Pass, Distinction, Fail or Withdrawn) and `at_risk` (True for Fail or Withdrawn).
In OULAD, 52.8% of the 32,593 enrolments ended in Fail or Withdrawn, so earlier warnings could give support staff more time to help.
The accompanying report is written for a data scientist in the Open University's learning analytics team.

Models are trained on the 2013 presentations and tested on the 2014 presentations. The project addresses three research questions:

1. **RQ1:** How do the accuracy, precision, recall and macro F1 of predicting `final_result` and `at_risk`, and the AUC for `at_risk`, change between the week 4, week 8 and week 12 cutoffs, compared with a baseline that always predicts the most frequent class?
2. **RQ2:** By how much does a random 80/20 split overestimate macro F1 compared with a temporal split that trains on 2013 and tests on 2014?
3. **RQ3:** Do the recall and the false alarm rate of the at risk class differ between learner groups defined by IMD band, disability, gender and age band, and do these gaps narrow or widen from week 4 to week 12?

## Dataset

- **Name:** Open University Learning Analytics Dataset (OULAD)
- **Source:** UCI Machine Learning Repository — https://archive.ics.uci.edu/dataset/349/open+university+learning+analytics+dataset
- **Dataset DOI:** https://doi.org/10.24432/C5KK69
- **Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0) — the six smaller CSV tables and `OULAD.names` in `data/raw/` are redistributed unchanged under this licence.
- **Reference:** Kuzilek, J., Hlosta, M. and Zdrahal, Z. (2017) 'Open University Learning Analytics dataset', *Scientific Data*, 4, 170171. https://doi.org/10.1038/sdata.2017.171

`studentVle.csv` (10,655,280 rows, 453.8 MB) is not in this repository because it is above GitHub's 100 MB file limit.
Download the full archive from the UCI link above and extract `studentVle.csv` into `data/raw/`. Only `07_vle_features.ipynb` reads this file.

## Repository structure

```text
data/raw/                  six original OULAD CSV tables and OULAD.names
                           (download studentVle.csv separately)
data/processed/            tables and results for the week 4, 8 and 12 cutoffs
figures/                   charts created by the notebooks
01_data_overview.ipynb     studentInfo: size, types, missing values, target
02_data_dictionary.ipynb   the other tables and their columns, missing values coded as '?'
03_build_dataset.ipynb     join tables, keep only information available by each cutoff
04_split_baseline.ipynb    two targets, train 2013 and test 2014, random split, baseline
05_eda_train.ipynb         exploratory analysis on the training set only
06_models_cv.ipynb         preprocessing, six default classifiers (with XGBoost), cross validation
07_vle_features.ipynb      total_clicks, active_days and n_due features
08_earliness.ipynb         effect of the new features, results at three cutoffs (RQ1)
09_tuning.ipynb            grid search for five models, training set only
10_leakage_fairness.ipynb  random and temporal splits (RQ2), recall and false alarms by group (RQ3)
11_final_evaluation.ipynb  tuned models on the test set, errors, feature importance
12_further_improvements.ipynb  class imbalance methods (SMOTE, TomekLinks, resampling,
                           class weights, threshold moving), other scaling, SVM,
                           regularisation, randomized search; training set CV only
requirements.txt           Python packages and versions
```

## How to run (Windows, local)

The project was developed on Windows with Python 3.13.5. The commands below need Git and Python 3.13.

```powershell
git clone https://github.com/AlexLeUIT/oulad-early-warning.git
cd oulad-early-warning
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Open the project folder in VS Code (with the Python and Jupyter extensions) and select the `.venv` kernel for each notebook.

1. Download `studentVle.csv` as described above before running notebook 07.
2. Run notebooks 01 and 02 once.
3. Run notebooks 03 to 12 in order. Finish each notebook for all three cutoffs before opening the next one:
   - find the cell that sets `cutoff_week` near the top, and set it to `8`;
   - use **Restart** and **Run All**, then repeat with `12`, and finally with `4`.

Always check `cutoff_week` before **Run All**. The report mainly uses the week 4 results, so finish on week 4. Notebook 09 takes about five minutes for each cutoff on the author's computer; notebook 12 takes about one hour for each cutoff.

The last sections of notebooks 08, 10, 11 and 12 combine the saved results for all three cutoffs. With the result files in `data/processed/`, **Run All** can read all three cutoffs.
If these files have been deleted, first run the cells above the combined section for weeks 8, 12 and 4. Then use **Run All** with week 4.

## How to run (Google Colab)

These steps have not yet been tested on Colab. They need Python 3.11 or later (check with `!python --version`). Each notebook opened in Colab normally uses a separate runtime, so repeat these steps for each notebook.

1. In Colab, choose **File > Open notebook > GitHub**, enter the repository URL and open a notebook.
2. Add a cell at the top and run:

```python
!git clone https://github.com/AlexLeUIT/oulad-early-warning.git
%cd /content/oulad-early-warning
%pip install pandas==3.1.0 scikit-learn==1.9.1 seaborn==0.13.2 matplotlib==3.10.9 xgboost==3.4.1 imbalanced-learn==0.14.2
```

3. Choose **Runtime > Restart session**. Run only the line below in a new cell, then run the notebook cells. Do not run the setup cell again in the same runtime.

```python
%cd /content/oulad-early-warning
```

4. For notebook 07, upload `studentVle.csv` to `/content/oulad-early-warning/data/raw/` first.

Do not install the full `requirements.txt` on Colab, because it would replace Colab's own `ipykernel`. Pip may warn about version conflicts with packages that are already installed. Files created in Colab are lost when the runtime is deleted, so download any results you need.

## Use of generative AI

Claude Code (Anthropic) drafted step by step guides containing notebook code, explained the code, checked outputs and edited this README. The author used the guides to build and run the notebooks. Claude Code also worked directly on these parts:

- **Notebook 09:** it reran the author's code outside the notebook to read the parameters selected for weeks 8 and 12. The scores matched the author's saved results. Notebook 11 repeats this check.
- **Notebook 10:** it wrote the last two code cells, removed six duplicate cells and moved six existing cells.
- **Notebook 11:** it drafted the code and the guide.
- **XGBoost:** it added the XGBoost cells to notebooks 06, 08, 09, 10 and 11 and ran them for all three cutoffs.
- **Notebook 12:** it wrote the notebook and its guide and ran it for all three cutoffs.

Claude in Cowork helped draft and edit the report text. Section 1.3 of the report explains why and how AI was used and how its output was checked.
