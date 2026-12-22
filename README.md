# Credit Card Fraud Detection using Machine Learning

A beginner-friendly Python project that identifies whether a credit-card transaction is **genuine** or **fraudulent** using Machine Learning.

This project explores the transaction dataset, prepares the data, trains two classification models, and compares their results.

## 1. Project objective

The aim is to build a model that can classify a transaction as:

- `0` — Genuine transaction
- `1` — Fraudulent transaction

Fraud transactions are much fewer than genuine transactions. This makes the dataset **imbalanced**, so we evaluate the models using precision, recall and F1-score as well as accuracy.

## 2. Dataset used

The notebook reads a CSV file named **`creditcard.csv`**.

The commonly used Credit Card Fraud Detection dataset contains these columns:

| Column | Meaning |
|---|---|
| `Time` | Seconds elapsed between this transaction and the first transaction in the dataset |
| `V1` to `V28` | Anonymised numerical features |
| `Amount` | Transaction amount |
| `Class` | Target column: `0` = genuine, `1` = fraud |

The `V1` to `V28` features are anonymised, so their original meaning is not provided in the dataset.

**Get the dataset:** [Credit Card Fraud Detection dataset on Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

Download `creditcard.csv` and put it in the same folder as the notebook. The dataset itself is not included in this repository.

## 3. Tools and libraries

- **Python** — programming language.
- **Pandas** — loading and working with the dataset.
- **NumPy** — numerical operations.
- **Matplotlib** — plotting graphs.
- **Seaborn** — creating EDA visualisations.
- **Scikit-learn** — splitting data, scaling features, training models and evaluation.

## 4. Project steps

### Step 1 — Import libraries

Import the Python libraries needed for data handling, graphs, model training and evaluation.

### Step 2 — Load and inspect the data

- Read `creditcard.csv` using Pandas.
- Check the dataset size.
- Check missing values.
- Count duplicate rows.
- Display the first five rows.

### Step 3 — Remove duplicate rows

Remove repeated rows using `drop_duplicates()`. Then check basic statistics for `Time`, `Amount` and `Class`.

### Step 4 — Exploratory Data Analysis (EDA)

The notebook creates these graphs:

1. **Genuine vs Fraud Count Plot** — compares the number of transactions in each class.
2. **Transaction Amount Box Plot** — compares transaction amounts for genuine and fraudulent transactions. Outlier points are hidden in this graph only; they are not removed by this graph setting.
3. **Transactions by Hour** — creates an approximate hour value from `Time` and compares transaction counts by class.
4. **Top 10 Feature Correlation Graph** — displays the ten features with the strongest positive or negative correlation with `Class`.

EDA helps us understand the data before training the models.

### Step 5 — Select features and target

- `X` contains the input features.
- `y` contains the target column, `Class`.
- The notebook removes `Class`, `Time` and the created `Hour` column from `X`.
- Therefore, the model uses the remaining feature columns, including `V1` to `V28` and `Amount` when present.

### Step 6 — Split the data (80:20)

The dataset is split into only two parts:

- **80% training data** — used to train the models.
- **20% testing data** — used to evaluate the models on unseen data.

The code uses `test_size=0.2`, `random_state=42` and `stratify=y`.

**There is no validation set in this project.**

### Step 7 — Feature scaling

`StandardScaler` is used for Logistic Regression:

- `fit_transform()` learns the scaling values from the training data and scales it.
- `transform()` applies the same scaling values to the test data.

The test data is not used to fit the scaler. Random Forest is trained on the original, unscaled feature data.

### Step 8 — Train the Machine Learning models

This project trains two models:

#### Logistic Regression

- A classification algorithm used to predict genuine or fraudulent transactions.
- Uses the scaled training data.
- `class_weight="balanced"` helps account for the unequal number of genuine and fraud examples.
- `max_iter=1000` allows more iterations for model training.

#### Random Forest Classifier

- Uses multiple decision trees to make a prediction.
- Trained on the original, unscaled training data.
- Uses `n_estimators=100`, meaning 100 trees.
- Uses `class_weight="balanced"` to account for class imbalance.

**No Pipeline method is used.** Data preparation, scaling, training and prediction are written as separate steps.

### Step 9 — Make predictions

Both trained models predict the class of transactions in the 20% test set.

### Step 10 — Evaluate the models

The notebook compares both models using:

| Metric | Simple meaning |
|---|---|
| Accuracy | How many total predictions are correct |
| Precision | Of the transactions predicted as fraud, how many are actually fraud |
| Recall | Of all actual fraud transactions, how many the model catches |
| F1-score | A combined measure of precision and recall |
| Confusion Matrix | Shows correct and incorrect predictions for both classes |

For fraud detection, precision and recall are especially useful because the dataset is imbalanced.

### Step 11 — Random Forest feature importance

The notebook displays the top 10 features according to the Random Forest model's feature-importance scores. This shows which input features the model relied on most; it does not show that a feature causes fraud.

## 5. Project workflow

![Credit Card Fraud Detection workflow](images/project_workflow.png)

## 6. Project folder structure

```text
credit-card-fraud-detection/
│
├── Credit_Card_Fraud_Detection.ipynb
├── creditcard.csv              # Download separately; do not upload
├── README.md
├── requirements.txt
├── .gitignore
└── images/
    └── project_workflow.png
```

## 7. How to run the project

1. Download or clone this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Download `creditcard.csv` from the Kaggle link above.
4. Place `creditcard.csv` in the same folder as the notebook.
5. Open `Credit_Card_Fraud_Detection.ipynb` in Jupyter Notebook, JupyterLab or Google Colab.
6. Run the notebook cells from top to bottom.

## 8. Important notes

- The dataset is imbalanced: genuine transactions are much more common than fraud transactions.
- The `V1` to `V28` columns are anonymised.
- The notebook uses an 80% training and 20% testing split only. It does not create a validation set.
- The project does not use a Pipeline.
- No model scores are written here because the actual results depend on running the notebook with the dataset.

## 9. Learning outcomes

By completing this project, you can learn how to:

- Load and inspect a CSV dataset.
- Check missing values and remove duplicate rows.
- Perform EDA using graphs.
- Separate input features and target values.
- Split data into training and testing sets.
- Apply feature scaling without Pipeline.
- Train Logistic Regression and Random Forest models.
- Evaluate classification models using common metrics.
- Understand Random Forest feature importance.

## 10. Disclaimer

This is an educational Machine Learning project. It is not a production-ready banking system and should not be used to make real financial decisions.

## Author

**Your Name**

Replace this with your name and add your GitHub profile link if you want.
