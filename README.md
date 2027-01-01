# Phishing URL detection with URL-Phish v2 (CMP6202)

Individual coursework for CMP6202 *AI and Machine Learning Project*. The notebook trains and evaluates classifiers that predict whether a URL is phishing (`label` = 1) or benign (`label` = 0) from 22 numeric features computed from the URL string.

The notebook reproduces every number, table and figure of the report, in the same order as the report.

## Dataset

**URL-Phish v2**, Dam Minh, L. and Tran Cong, H. (2026), Mendeley Data, DOI [10.17632/65z9twcx3r.2](https://doi.org/10.17632/65z9twcx3r.2), licence CC BY 4.0.

1. Open https://data.mendeley.com/datasets/65z9twcx3r/2 and download the dataset.
2. Keep the file `Dataset.csv` unchanged. The notebook only reads it and never writes to it. It has 116,600 rows and 26 columns.

## How to run
1. Upload `Dataset.csv` to your Google Drive.
2. Open the notebook in Colab (*File > Upload notebook*, or *Open notebook > GitHub*).
3. In section 1, edit the path in the second code cell so that it points to your copy of the file:

   ```python
   drive.mount('/content/drive')
   df_raw = pd.read_csv("/content/drive/MyDrive/<your folder>/Dataset.csv")
   ```

4. Run all cells from top to bottom (*Runtime > Run all*). Do not run cells out of order: later sections reuse variables created earlier (`df_raw`, `df`, `X_train`, `y_train`, `groups_train`, `models`, `tuned`, `final_models`, `cv`).

No other setup is needed: all libraries used are preinstalled in Colab.

## What the notebook does

| Notebook section | Content |
|---|---|
| 1. Setup and data loading | Imports, random seeds, reading the raw file |
| 2. Exploratory analysis of the raw dataset and cleaning | Shape, data types, missing values, duplicates, class balance, domain structure, redundant features, feature distributions, differences between classes, correlation. Then removal of exact duplicate rows (116,600 to 115,231 rows) |
| 3. Train/test split by domain | 80/20 split with `StratifiedGroupKFold` grouped by domain, so that no domain appears in both sets |
| 4. EDA on the training set | Summary statistics and correlated feature pairs in the training data only |
| 5. Model comparison | Seven models (baseline, logistic regression, decision tree, random forest, Gaussian Naive Bayes, k-NN, HistGradientBoosting) compared with 5-fold domain-grouped cross-validation |
| 6. Hyperparameter tuning | Random search (10 configurations) for HistGB and random forest, selected by cross-validated PR-AUC |
| 7. Final evaluation on the test set | The nine final models (seven defaults and two tuned) scored once on the test set at threshold 0.5, with precision-recall and ROC curves and confusion matrices |
| 8. Feature importance and ablation | Permutation importance for six models, and cross-validated PR-AUC with feature groups removed |
| 9. Train vs test scores | F1 and PR-AUC on seen and unseen data to check over-fitting |

## Reproducibility

- `SEED = 42` fixes the train/test split and the `random_state` of all models and of the random search.
- `CV_SEED = 4` fixes the cross-validation folds.
- The test set is used only in sections 7 to 9, after the main model (default HistGB) has been chosen from cross-validation.
- The slowest cells are section 6 (random search) and section 8 (the ablation runs cross-validation 30 times).

## Main results (test set, 22,841 URLs, 3,150 phishing)

| Model | Precision | Recall | F1 | PR-AUC |
|---|---|---|---|---|
| HistGB, default (main model) | 0.835 | 0.940 | 0.885 | 0.965 |
| HistGB, tuned | 0.854 | 0.940 | 0.895 | 0.968 |
| Random forest, default | 0.932 | 0.879 | 0.905 | 0.955 |

Your numbers should match these if you run the notebook unchanged with the same library versions.
## Generative AI use

See section 1.3 of the report for the declaration of generative AI use.

## Licence and citation

The code is submitted as university coursework. The dataset is licensed CC BY 4.0: cite it as Dam Minh and Tran Cong (2026), DOI 10.17632/65z9twcx3r.2.
