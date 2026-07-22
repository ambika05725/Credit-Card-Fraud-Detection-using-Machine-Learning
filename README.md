# 💳 Credit Card Fraud Detection using Machine Learning

## 📖 Overview

This project aims to detect fraudulent credit card transactions using Machine Learning. Since fraudulent transactions represent only a very small percentage of all transactions, the dataset is highly imbalanced. Different techniques such as **SMOTE**, **class weighting**, and **threshold tuning** were used to improve fraud detection performance.

---

# 🎯 Objectives

* Detect fraudulent credit card transactions.
* Handle class imbalance effectively.
* Compare different machine learning approaches.
* Evaluate models using metrics suitable for imbalanced datasets.
* Select the best model based on PR-AUC.

---

# 📂 Dataset

**Dataset:** Credit Card Fraud Detection Dataset

The dataset is not included in this repository because of GitHub file size limitations.

Download it from:

**https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud**

After downloading, place **creditcard.csv** inside the **data/** folder.

---

# 🛠️ Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Imbalanced-learn (SMOTE)

---

# 📊 Data Preprocessing

The following preprocessing steps were performed:

* Feature and target separation
* Train-Test Split with Stratification
* Standard Scaling
* Handling imbalanced data using SMOTE

---

# 🤖 Machine Learning Models

The following models were implemented and compared:

* Logistic Regression (Baseline)
* Logistic Regression with SMOTE
* Logistic Regression with Class Weights
* Random Forest Classifier

---

# 📈 Model Evaluation

The models were evaluated using:

* Classification Report
* Precision
* Recall
* F1-Score
* ROC-AUC Score
* Precision-Recall Curve
* PR-AUC (Average Precision)

Since fraud detection is an imbalanced classification problem, **PR-AUC** was used as the primary evaluation metric.

---

# 📌 Threshold Optimization

Instead of using the default prediction threshold (0.50), threshold tuning was performed to improve fraud detection performance by increasing recall while maintaining reasonable precision.

---

# 🌟 Feature Importance

Feature importance was extracted from the Random Forest model to identify the variables contributing most to fraud detection.

---

# 📁 Project Structure

```text
credit-card-fraud-detection/
│
├── data/
│   └── creditcard.csv
│
├── notebooks/
│   ├── data_cleaning_EDA.ipynb
│   └── model_training_and_evalution.ipynb
│
├── README.md
│


---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/your-username/credit-card-fraud-detection.git
```

Move into the project directory

```bash
cd credit-card-fraud-detection
```

Install dependencies

```bash
pip install -r requirements.txt
```

Download the dataset from Kaggle and place it inside the **data/** folder.

Run the notebooks in order.

---

# 📊 Results

Among all implemented models, **Random Forest Classifier** achieved the best performance.

The comparison showed:

* Better Precision-Recall AUC than Logistic Regression models.
* Improved fraud detection capability.
* Threshold tuning further improved the balance between Precision and Recall.

---


# 👩‍💻 Author

**Ambika Kale**



---

## ⭐ If you found this project useful, consider starring this repository.
