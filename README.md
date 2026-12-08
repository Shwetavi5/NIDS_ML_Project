# Network Intrusion Detection with Machine Learning (UNSW-NB15)

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

A machine learning project that detects malicious network traffic. It cleans and explores the **UNSW-NB15** network-flow dataset (~250K records), selects the most informative features, and compares classifiers for two tasks:

1. **Binary classification** (`label`): is a flow normal or an attack?
2. **Multiclass classification** (`attack_cat`): which of 9 attack categories (plus Normal) does it belong to?

## Dataset

- **Source:** [UNSW-NB15 on Kaggle](https://www.kaggle.com/mrwellsdavid/unsw-nb15), created by the Australian Centre for Cyber Security
- 4 raw CSV files merged into one table; column names taken from `features.csv`
- Mix of categorical, numerical and binary features describing each network flow (bytes, packets, TTL, TCP timing, service, connection counts)

## Workflow

| Step | Notebook | What happens |
|---|---|---|
| 1. Data preparation | `Data_Preparation_and_EDA/Data_prep.ipynb` | Merge files, fix data types, clean `is_ftp_login` to 0/1, remove `-` placeholders in `service`, fill missing `attack_cat` as *Normal*, unify duplicate categories (e.g. *Backdoor* vs *Backdoors*) |
| 2. Exploratory analysis | `Data_Preparation_and_EDA/EDA.ipynb` | Attack-category distributions, correlation analysis to find redundant feature groups (e.g. `sbytes`/`sloss`, `tcprtt`/`synack`/`ackdat`) |
| 3. Feature selection | `Feature_importance_Classifiers/` | Feature importance from **Random Forest** and **Extra Trees** classifiers to build two reduced feature sets |
| 4. Modeling | `Models/models_RTC.ipynb`, `Models/models_ETC.ipynb` | Train and tune models on each feature set with grid search and stratified 5-fold cross-validation |

## Models

Logistic Regression (SGD), Linear SVM, K-Nearest Neighbors, Gaussian Naive Bayes, and a soft-voting ensemble (KNN + Naive Bayes).

Models were scored on **AUC**, **F1-score** and **False Alarm Rate** (the average of the false-positive and false-negative rates), which matters more than raw accuracy for intrusion detection, where missed attacks and false alerts both have a cost.

## Results (binary task, held-out 30% test set, Random Forest feature set)

| Model | Test AUC | Test F1 | False Alarm Rate |
|---|---:|---:|---:|
| KNN (k=11, Manhattan, distance-weighted) | 0.992 | 0.995 | 0.8% |
| Voting ensemble (KNN + NB) | 0.990 | 0.993 | 1.0% |
| Gaussian Naive Bayes | 0.939 | 0.957 | 6.1% |

KNN gave the best balance of detection and low false alarms. The multiclass task is much harder: F1 stays high but per-class accuracy drops, because some attack categories have very few samples.

## Repository structure

```text
NIDS_ML_Project/
├── Data_Preparation_and_EDA/
│   ├── Data_prep.ipynb          # merging, cleaning, preprocessing
│   └── EDA.ipynb                # exploratory analysis
├── Feature_importance_Classifiers/
│   ├── Random_Forest.ipynb      # RF feature importance
│   └── Extra_Tress_Classifier.ipynb
└── Models/
    ├── models_RTC.ipynb         # models on RF-selected features
    └── models_ETC.ipynb         # models on Extra-Trees-selected features
```

## How to run

1. Download UNSW-NB15 from Kaggle.
2. `pip install pandas numpy scikit-learn matplotlib seaborn prettytable`
3. Run the notebooks in the order above.

## Skills demonstrated

Data cleaning of large, messy tabular data · exploratory data analysis · feature selection · classification modeling · hyperparameter tuning · model evaluation with domain-appropriate metrics

## References

- Moustafa, N. and Slay, J. *UNSW-NB15: A Comprehensive Data Set for Network Intrusion Detection Systems.*
- Hamid, Y., Balasaraswathi, V. R., Journaux, L. and Sugumaran, M. *Benchmark Datasets for Network Intrusion Detection: A Review.*
