# 🫀 Heart Stroke Predictive Modeling

> Stroke is one of the leading causes of death and disability worldwide. The earlier the risk is identified, the better the chances of prevention. This project builds a machine learning classification model that predicts whether a person is at risk of a stroke based on their health and lifestyle data.

---

## 🧭 What Is This Project?

Every year, millions of people suffer from strokes that could have been caught earlier with the right screening tools. This project approaches that problem through **machine learning and statistical modeling**, using real patient data to train a binary classifier that flags high-risk individuals before a stroke occurs.

The pipeline covers everything from raw data cleaning and handling class imbalance, to training and evaluating multiple classification models, to interpreting which health factors matter most. The goal is not just accuracy but **clinical usefulness** — a model that minimises false negatives because missing a stroke risk is far more costly than a false alarm.

---

## 📁 Project Structure

```
Heart-Stroke-Predictive-Modeling/
│
└── Heart Stroke Predictive Modeling.ipynb   # Full pipeline: EDA, preprocessing, modeling, evaluation
```

---

## 🛠️ Models, Concepts and Tools

**Models and Concepts:**
- 🌲 **Random Forest** - Ensemble classifier for robust predictions with feature importance insights
- 📈 **Logistic Regression** - Statistical baseline model with interpretable coefficients for clinical understanding
- 🚀 **Gradient Boosting / XGBoost** - High-performance boosting models for improved precision on imbalanced data
- ⚖️ **Class Imbalance Handling** - Techniques like SMOTE or class weighting to address the heavily skewed stroke vs. no-stroke distribution in the dataset
- 📊 **Statistical Modeling** - Correlation analysis, hypothesis testing and feature selection grounded in statistical significance
- 🎯 **Binary Classification** - Predicts one of two outcomes: stroke risk (1) or no stroke risk (0)
- 📉 **ROC-AUC Evaluation** - Area under the curve used as the primary metric since recall on the positive class matters most in a medical context

**Tools and Libraries:**
- 🐍 **Python** - Core language
- 📓 **Jupyter Notebook** - Interactive development and analysis
- 🐼 **Pandas** - Data loading, cleaning and feature engineering
- 🔢 **NumPy** - Numerical operations
- 📊 **Matplotlib / Seaborn** - EDA visualizations, correlation heatmaps and result plots
- 🧪 **Scikit-learn** - Model training, cross-validation, metrics and preprocessing
- ⚖️ **imbalanced-learn (SMOTE)** - Oversampling minority class to handle dataset imbalance

---

## 🎯 How Would a User Actually Use This?

A clinician or health screening system provides a patient's basic health profile as input. The model processes those features and returns a stroke risk prediction.

**Example:**

```
Input (patient profile):
  Age:                  67
  Gender:               Male
  Hypertension:         Yes
  Heart Disease:        No
  Ever Married:         Yes
  Work Type:            Private
  Avg Glucose Level:    228.7
  BMI:                  36.6
  Smoking Status:       Formerly smoked

Model Output:
  Stroke Risk:          HIGH
  Probability:          81.4%
  Recommendation:       Flag for immediate clinical review
```

The model picks up on the combination of older age, hypertension, elevated glucose and high BMI — all well-established stroke risk factors — and surfaces a high-risk flag. A low-risk patient with normal vitals and no comorbidities would return a low probability score and be cleared for routine follow-up.

---

## 🌍 Real-World Applications

- 🏥 **Hospital Pre-screening** - Automatically flagging high-risk patients during routine check-ins for faster triage and specialist referral
- 🩺 **Primary Care Decision Support** - Helping general practitioners identify patients who need further neurological or cardiovascular investigation
- 📱 **Health and Wellness Apps** - Embedding a risk score into personal health apps where users log vitals and lifestyle habits
- 🏛️ **Public Health Surveillance** - Identifying high-risk demographic clusters in population health datasets for targeted interventions
- 🧾 **Insurance Risk Assessment** - Supporting underwriters in evaluating health risk profiles with data-backed predictions
- 🔬 **Clinical Research** - Using feature importance outputs to study which risk factors are most predictive across different population groups

---

## 💡 Key Highlights

- **Medically grounded feature set** — the input variables like glucose levels, BMI, hypertension and smoking status are clinically validated stroke risk factors
- **Imbalance-aware training** — stroke events are rare in real datasets, so the model is built to handle that skew rather than ignore it
- **Recall-focused evaluation** — in medical classification, missing a true positive is worse than a false alarm, so the model is optimised accordingly
- **End-to-end notebook** — EDA, preprocessing, modeling and evaluation all live in one clean, reproducible notebook

---

## 🙋‍♀️ About the Author

Built with 💙 by **[Pranitee Majukar](https://github.com/pranitee23)**

*If this project was useful or interesting, a ⭐ would be greatly appreciated!*
