# 🚢 Titanic - Kaggle Machine Learning from Disaster

[![Kaggle](https://img.shields.io/badge/Kaggle-Tiago_Bittencourt-20beff?logo=kaggle&logoColor=white)](https://www.kaggle.com/tiagosbittencourt)

This repository contains my work on the **Kaggle Titanic Competition**, one of the most famous beginner challenges in data science.  
The goal is to build a predictive model that determines whether a passenger survived the Titanic shipwreck.

---

## 📂 Project Structure
```
.
├── data/ # Original Kaggle dataset
│ ├── gender_submission.csv
│ ├── test.csv
│ └── train.csv
│
├── data_cleaned/ # Preprocessed datasets (after EDA & feature engineering)
│ ├── test.csv
│ └── train.csv
│
├── submissions/ # Model predictions for Kaggle submission
│ └── submission1.csv
│
├── venv/ # Virtual environment (not versioned in Git)
│
├── .gitignore
├── requirements.txt # Project dependencies
├── EDA_Titanic.ipynb # Exploratory Data Analysis & dataset cleaning
└── ML_Titanic.ipynb # Model training & submission generation
```


---

## 🛠 Workflow

1. **Exploratory Data Analysis (`EDA_Titanic.ipynb`)**  
   - Analyze the Titanic dataset (distribution, missing values, correlations).  
   - Perform feature engineering (handling categorical/numerical variables).  
   - Export cleaned datasets into `data_cleaned/`.  
   - 🔜 *Future improvement: add visualizations for EDA results (heatmaps, survival analysis, etc.)*

2. **Model Training (`ML_Titanic.ipynb`)**  
   - Train different ML models using the cleaned dataset.  
   - Focus on tree-based models (Random Forest, XGBoost, etc.).  
   - Generate submission files for Kaggle.  

---

## 📊 Current Status

✅ First submission created (`submission1.csv`)  
⚡ Still improving feature engineering and model selection to achieve better Kaggle performance.  

This repository is a **work in progress** 🚧.  
Further improvements in preprocessing, feature engineering, visualization, and hyperparameter tuning are planned.

---

## 📦 Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/your-username/titanic-competition.git
cd titanic-competition
pip install -r requirements.txt
