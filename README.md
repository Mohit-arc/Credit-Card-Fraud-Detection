# Credit Card Fraud Detection

A beginner-friendly Machine Learning project that predicts whether a credit-card transaction is **genuine (0)** or **fraudulent (1)**.

This project uses **Python**, **Pandas**, **Seaborn**, **Matplotlib**, and **Scikit-learn**. It includes simple Exploratory Data Analysis (EDA), two Machine Learning models, and model evaluation.

> **Note:** This project is for learning and demonstration. It is not a real banking fraud-detection system.

## Project overview

Credit-card fraud is difficult to identify because fraudulent transactions are much fewer than genuine transactions. In this project, we explore transaction data and train models to identify possible fraud.

### Project workflow

![Project workflow](images/project_workflow.png)

1. Load the transaction dataset.
2. Check and clean the data.
3. Explore the data using graphs.
4. Separate input features (`X`) and target (`y`).
5. Split the data into training and testing sets.
6. Scale the features for Logistic Regression.
7. Train two Machine Learning models.
8. Evaluate and compare their predictions.

## Machine Learning models

- **Logistic Regression** – a classification algorithm used to predict genuine or fraud transactions.
- **Random Forest** – combines multiple decision trees to make a prediction.

The notebook does **not** use the Pipeline method. Each preparation and training step is written separately to make it easier to understand.

## Exploratory Data Analysis (EDA)

The notebook includes graphs to help understand:

- Number of genuine and fraudulent transactions.
- Transaction amount comparison.
- Transactions by hour.
- Features that have the strongest correlation with the fraud label.

## Evaluation

The models are evaluated using:

- **Accuracy:** how many total predictions are correct.
- **Precision:** how many transactions predicted as fraud are actually fraud.
- **Recall:** how many actual fraud transactions the model catches.
- **F1-score:** a combined measure of precision and recall.
- **Confusion matrix:** shows correct and incorrect predictions.

For an imbalanced dataset, accuracy alone may not give a complete picture. Precision and recall are also important.

## Dataset

The notebook expects a file named **`creditcard.csv`** in the same folder as the notebook.

The dataset is commonly available as the Kaggle Credit Card Fraud Detection dataset:

[Open the dataset on Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

After downloading it, place `creditcard.csv` beside `Credit_Card_Fraud_Detection.ipynb`.

**The dataset is not included in this repository** because it is large. Download it from the source above.

## How to run the project

### 1. Download or clone this repository

```bash
git clone https://github.com/YOUR-USERNAME/credit-card-fraud-detection.git
cd credit-card-fraud-detection
```

Or download the repository as a ZIP file from GitHub.

### 2. Install Python libraries

```bash
pip install -r requirements.txt
```

### 3. Add the dataset

Download `creditcard.csv` from Kaggle and place it in this project folder.

Your folder should look like this:

```text
credit-card-fraud-detection/
│
├── Credit_Card_Fraud_Detection.ipynb
├── creditcard.csv
├── README.md
├── requirements.txt
├── .gitignore
└── images/
    └── project_workflow.png
```

### 4. Open the notebook

Open `Credit_Card_Fraud_Detection.ipynb` using Jupyter Notebook, JupyterLab, or Google Colab.

Run the notebook cells from top to bottom.

## Project files

| File | Purpose |
|---|---|
| `Credit_Card_Fraud_Detection.ipynb` | Main project notebook with code and explanations |
| `requirements.txt` | Python libraries needed to run the project |
| `images/project_workflow.png` | Simple project workflow diagram |
| `.gitignore` | Prevents unnecessary files and the dataset from being uploaded |

## Learning outcomes

After completing this project, you can understand:

- How to load and inspect a dataset using Pandas.
- How to perform basic data cleaning.
- How to create EDA graphs.
- How to split data into training and testing sets.
- How to scale data without using a Pipeline.
- How to train Logistic Regression and Random Forest.
- How to evaluate a classification model.

## Limitations

- The dataset contains anonymised features, so most feature names do not describe the original transaction information.
- Fraud cases are much fewer than genuine cases.
- Results on this dataset do not guarantee the same performance on new real-world transactions.
- This project is for education and should not be used to make real financial decisions.

## Author

**Your Name**

Add your name and GitHub profile link here before publishing.

---

If you find this project useful for learning, you can give the repository a ⭐.
