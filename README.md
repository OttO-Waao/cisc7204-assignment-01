# CISC7204 Assignment 01 — Data Analysis with Python

**Ren Xuzhi (MC663557) · University of Macau · Data Science and Data Visualization**

Six modules of hands-on analysis on small tabular datasets, from reading a CSV to fitting and evaluating a regression model. The work ends with two projects: a house-price model for the King County sales data and an insurance cost analysis.

The lab notebooks are the course's IBM Skills Network templates; the answers, the extra cells and the written interpretation are mine.

## Where to look first

| Notebook | What it does |
|---|---|
| [`Module 06/CISC7204 Assgn01 Module 06 - FinalProj MC663557 RENXUZHI.ipynb`](Module%2006/CISC7204%20Assgn01%20Module%2006%20-%20FinalProj%20MC663557%20RENXUZHI.ipynb) | House-price model on the King County sales data (`housing.csv`): EDA, feature selection, Ridge regression, evaluation |
| [`Module 06/CISC7204 Assgn01 Module 06 - PracticeProj - MC663557 RENXUZHI.ipynb`](Module%2006/CISC7204%20Assgn01%20Module%2006%20-%20PracticeProj%20-%20MC663557%20RENXUZHI.ipynb) | Insurance cost analysis: descriptive statistics, correlations, feature engineering |

GitHub renders the notebooks with their stored outputs, so the tables and charts appear without running anything.

## What each module covers

| Module | Labs | Skills exercised |
|---|---|---|
| 01 | Importing data sets — used car pricing, laptop pricing | `read_csv`, dtypes, DataFrame inspection, basic summaries |
| 02 | Data wrangling — used car, laptop | Missing values, binning, normalising, dummy variables, `groupby` |
| 03 | Exploratory data analysis — used car, laptop | Descriptive statistics, correlation, pivot tables, box plots |
| 04 | Model development — used car, laptop | Simple and multiple linear regression, polynomial features, Ridge, pipelines |
| 05 | Model evaluation and refinement — used car, laptop | Train/test split, cross-validation, `GridSearchCV`, R² and MSE |
| 06 | Final project + practice project | End-to-end: question → cleaning → features → model → evaluation → written conclusion |

## Datasets

Bundled in the module folders, all small public teaching datasets: `auto.csv`, `usedcars.csv`, `module_5_auto.csv`, `laptops.csv`, `clean_df.csv`, `housing.csv`.

## Outputs

Each module folder keeps the **PNG screenshots submitted for the Q# and T# questions**, named:

```
CISC7204 Assgn01 Module 0X - Lab0Y MC663557 RENXUZHI Q#n.png
CISC7204 Assgn01 Module 0X - Lab02 MC663557 RENXUZHI T#n.png
```

(`Q#` = question, `T#` = task.) They are the exact evidence that was submitted on Moodle.

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

A few setup cells install packages with `piplite` inside the Skills Network lab environment. Running locally, skip those cells — `requirements.txt` already covers what the analyses need.

## Notes and limits

- The teaching datasets are small and tidy by design, so the models are exercises in method, not competitive predictions. The King County model is a Ridge regression with a modest hyperparameter search; the point was the workflow and the interpretation, not the last decimal of R².
- Notebook templates carry their original Skills Network branding and table-of-contents cells. I left them intact so the submitted files match the Moodle record.
