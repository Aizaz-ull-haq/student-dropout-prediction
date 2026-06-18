# 🎓 Student Dropout and Academic Success Prediction

![Python](https://img.shields.io/badge/Python-3.9-blue?logo=python)
![XGBoost](https://img.shields.io/badge/XGBoost-1.7-orange)
![Sklearn](https://img.shields.io/badge/Scikit--learn-1.1-green)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

A complete end-to-end machine learning project that **trains models and predicts**
whether a university student will **Drop Out**, remain **Enrolled**, or **Graduate**
— using real data from a Portuguese higher education institution.

> Given a student's academic, demographic and socioeconomic information,
> the system predicts their outcome with **76.16% accuracy**.

---

##  Table of Contents
- [Problem Statement](#-problem-statement)
- [Dataset](#-dataset)
- [Methodology](#-methodology)
- [Results](#-results)
- [Prediction System](#-prediction-system)
- [Visualizations](#-visualizations)
- [How to Run](#-how-to-run)
- [Project Structure](#-project-structure)
- [Author](#-author)

---

## Problem Statement
Student dropout is a major challenge in higher education worldwide.
Traditional methods of identifying at-risk students are too slow and manual.
This project builds an **automated ML prediction system** that:
- Trains on 4,424 real student records
- Identifies the most important dropout risk factors
- **Predicts outcome for any new student instantly**

---

##  Dataset
| Attribute | Details |
|---|---|
| Source | UCI Machine Learning Repository |
| Records | 4,424 students |
| Features | 37 (demographic, academic, socioeconomic) |
| Target | Dropout / Enrolled / Graduate |
| Missing Values | None |

🔗 [Dataset Link](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success)

---

##  Methodology                                                                 Raw Data → Label Encoding → StandardScaler → Train/Test Split (80/20)

→ SMOTE (balance classes) → Model Training → Evaluation → Prediction
 **Class Imbalance handled with SMOTE:**
| Class | Before SMOTE | After SMOTE |
|---|---|---|
| Dropout | 1,137 | 1,767 |
| Enrolled | 635 | 1,767 |
| Graduate | 1,767 | 1,767 |

---

##  Results

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| Logistic Regression | 73.45% | 77.33% | 73.45% | 74.72% |
| Random Forest | 75.48% | 77.43% | 75.48% | 75.99% |
| **XGBoost**  | **76.16%** | **75.95%** | **76.16%** | **75.97%** |

>  **XGBoost** achieved the best overall accuracy of **76.16%**

**ROC AUC Scores (XGBoost):**
| Class | AUC Score |
|---|---|
| Graduate | 0.93 |
| Dropout | 0.91 |
| Enrolled | 0.82 |

---

##  Prediction System

The notebook includes a **live prediction system** — given any student's
information, it instantly predicts their outcome:                                =============================================

STUDENT OUTCOME PREDICTION
Predicted Outcome :  DROPOUT RISK

Dropout Risk      : 87.5%

Stays Enrolled    : 4.0%

Will Graduate     : 8.6%                                                          **Key features used for prediction:**
- Curricular units approved (1st & 2nd semester)
- Semester grades
- Tuition fees payment status
- Scholarship status
- Age at enrollment

---

##  Visualizations

### Model Accuracy Comparison
![Model Comparison](images/model_comparison.png)

### Confusion Matrices — All Three Models
![Confusion Matrices](images/confusion_matrices.png)

### Feature Importance — XGBoost
![XGBoost Features](images/xgb_feature_importance.png)

### ROC Curve — XGBoost
![ROC Curve](images/roc_curve.png)

---

##  How to Run

### 1. Clone the repository
```bash
git clone https://github.com/Aizaz-ull-haq/student-dropout-prediction.git
cd student-dropout-prediction
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook
```bash
jupyter notebook Student_Dropout_Prediction.ipynb
```

### 4. Run all cells top to bottom
- Training and evaluation runs automatically
- Scroll to the last cells to use the **prediction system**
- Edit the custom student values and re-run to test different scenarios

---

## 📁 Project Structure                                                         student-dropout-prediction/

├── Student_Dropout_Prediction.ipynb  ← Main notebook (train + predict)

├── requirements.txt                  ← All dependencies

├── .gitignore                        ← Git ignore rules

├── README.md                         ← Project documentation

├── data/

│   └── data.csv                      ← UCI dataset (4,424 records)

├── images/                           ← All plots and charts

│   ├── model_comparison.png

│   ├── confusion_matrices.png

│   ├── feature_importance.png

│   ├── xgb_feature_importance.png

│   ├── roc_curve.png

│   └── ...

└── report/

└── Student_Dropout_Report.docx   ← Full academic report                         ---

## 🛠️ Tech Stack
- **Python 3.9** — Core language
- **Pandas & NumPy** — Data manipulation
- **Scikit-learn** — ML algorithms & preprocessing
- **XGBoost** — Best performing model
- **Imbalanced-learn** — SMOTE for class balancing
- **Matplotlib & Seaborn** — Visualizations
- **Jupyter Notebook** — Development environment

---

## Author
**Aizaz-ul-haq**
Department of Software Engineering
Institute of Management Sciences, Peshawar, Pakistan

[![GitHub](https://img.shields.io/badge/GitHub-Aizaz--ull--haq-black?logo=github)](https://github.com/Aizaz-ull-haq)
