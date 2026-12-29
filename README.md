# Machine Learning Algorithms

A repository for learning and implementing machine learning algorithms through practical datasets and notebooks.

The repository currently explores medical insurance charges to understand how age, BMI, smoking status, sex, region, and number of children relate to insurance costs. It will be expanded to include implementations and comparisons of multiple machine learning algorithms.

Planned topics include regression, decision trees, classification, clustering, model evaluation, feature engineering, and more. The current notebook uses Python, pandas, Matplotlib, Seaborn, and Plotly for exploratory data analysis and correlation analysis.

## Algorithms planned

| Area | Algorithms or techniques |
| --- | --- |
| Regression | Linear regression, polynomial regression, ridge regression, lasso regression |
| Decision trees | Decision tree regressors and classifiers |
| Classification | Logistic regression, k-nearest neighbors, support vector machines, naive Bayes |
| Ensemble learning | Random forest, gradient boosting, XGBoost |
| Clustering | K-means, hierarchical clustering, DBSCAN |
| Model evaluation | Train-test split, cross-validation, metrics, feature importance |

## Repository contents

| File | Description |
| --- | --- |
| `lreg.ipynb` | Current notebook for data loading, exploratory analysis, visualization, correlation analysis, and future regression work |
| `medical-charges.csv` | Dataset containing 1,338 medical insurance records |
| `insurance.csv` | Download artifact currently stored in the repository; it contains a GitHub HTML page rather than CSV data |

## Dataset

`medical-charges.csv` has seven columns:

| Column | Type | Description |
| --- | --- | --- |
| `age` | integer | Age of the primary beneficiary |
| `sex` | categorical | `female` or `male` |
| `bmi` | float | Body mass index |
| `children` | integer | Number of dependent children |
| `smoker` | categorical | Whether the beneficiary smokes (`yes` or `no`) |
| `region` | categorical | US residential region |
| `charges` | float | Individual medical insurance charges |

## Analysis

The notebook covers:

- Dataset shape and summary statistics
- Age and BMI distribution plots
- Medical charge distributions by smoker status, sex, and region
- Demographic comparisons by sex, children, region, and smoking status
- Scatter plots of age versus charges and BMI versus charges
- Violin plots of charges across categories
- Correlations between charges and age, and charges and smoker status

The smoker variable is encoded as `no = 0` and `yes = 1` for its correlation calculation. This makes the smoker status correlation numeric without modifying the source DataFrame.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- pandas
- plotly
- matplotlib
- seaborn

Install the Python packages with:

```bash
pip install jupyter pandas plotly matplotlib seaborn
```

## Getting started

1. Clone the repository and enter it.

```bash
git clone <repository-url>
cd machine-learning
```

2. Install the requirements.

```bash
pip install jupyter pandas plotly matplotlib seaborn
```

3. Start Jupyter and open the notebook.

```bash
jupyter notebook lreg.ipynb
```

Run the cells from top to bottom. The analysis reads `medical-charges.csv`, so no network access is required after cloning the repository.

## Notes

- The notebook name `lreg.ipynb` suggests linear regression, but the current notebook performs exploratory analysis and correlation calculations; it does not train or evaluate a regression model.
- The initial notebook cell constructs a GitHub blob URL and uses `urlretrieve` to download `insurance.csv`. That URL serves the GitHub HTML page in browser-oriented contexts instead of raw CSV data. Use `medical-charges.csv` for the existing local analysis.
