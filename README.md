# 📊 Adult Income Classification (UCI Census Dataset)

An end-to-end Machine Learning project on the **UCI Adult Income (Census Income)** dataset to predict whether an individual's annual income exceeds **$50K**.

## ✨ Highlights
- **Exploratory Data Analysis (EDA):** Statistical summaries, missing value inspection, and demographic visualizations (education, age, occupation, marital status, race, native country).
- **Leakage-Free Preprocessing:** `scikit-learn` `ColumnTransformer` & `Pipeline` combining median/mode imputation, `StandardScaler`, and `OneHotEncoder`, plus `RandomOverSampler` for class imbalance analysis.
- **Model Benchmarking:** Trains and compares 9 classifiers — **KNN**, **Decision Tree**, **Random Forest**, **XGBoost**, **LightGBM**, **Logistic Regression**, **SVM (Linear & RBF)**, and **MLP Neural Network**.
- **Hyperparameter Tuning & Validation:** Includes `GridSearchCV`, `RandomizedSearchCV`, and 5-Fold Cross-Validation with Accuracy, Precision, Recall, F1-Score, ROC-AUC, and Confusion Matrix evaluations.

## 📂 Project Structure
```text
adult-income-classification/
├── adult_income_classification.ipynb   # Complete EDA, preprocessing, modeling, and evaluation notebook
├── requirements.txt                    # Python dependencies
└── README.md                           # Project documentation
```

## 🛠️ Tech Stack
- **Python**, **Jupyter Notebook**
- **Pandas**, **NumPy**, **Matplotlib**, **Seaborn**
- **Scikit-learn**, **XGBoost**, **LightGBM**, **Imbalanced-learn**

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/NAghahasani/adult-income-classification.git
   cd adult-income-classification
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `adult_income_classification.ipynb` in Jupyter Notebook, VS Code, or Google Colab and run all cells.
