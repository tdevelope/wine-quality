# 🍷 Wine Quality Analysis (Red Wine)

[![Python](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 🔍 Project Overview
This project explores the **chemical properties of red wines** and their impact on wine quality. Using **machine learning models**, we aim to predict wine quality based on chemical features, understand feature importance, and evaluate model performance.

---

## 📊 Dataset
- **Source:** Wine Quality Dataset (Red Wine)  
- **Samples:** 1599  
- **Features:** 11 chemical properties + target `quality`  
- **Goal:** Predict the wine quality (score 0–10)  
- **Notes:** All features are numeric, no missing values. Some features are skewed and require preprocessing.

---

## 🧪 Data Exploration & Preprocessing
- **Histograms & Boxplots:** Check distributions and detect outliers.  
- **Log Transformation:** Applied to `residual sugar`, `free sulfur dioxide`, `total sulfur dioxide`.  
- **Feature Engineering:**  
  - `sulfur_ratio = free sulfur dioxide / total sulfur dioxide`  
  - `alcohol_acidity = alcohol / fixed acidity`  
- **Scaling:** RobustScaler applied to handle outliers.

---

## 🤖 Model Training & Evaluation
### Models Used:
| Model                 | Description |
|----------------------|-------------|
| Linear Regression    | Baseline regression model |
| Random Forest Regressor | Ensemble model, handles non-linear relationships |

### Metrics:
| Metric | Ideal |
|--------|-------|
| RMSE   | Lower is better |
| R²     | Higher is better |
| MAE    | Lower is better |

**Highlights:**
- Random Forest slightly outperformed Linear Regression.  
- Cross-validation confirmed stable generalization.  
- Most important features: `alcohol` and `sulphates`.

---

## 📈 Visualizations
- **Actual vs Predicted:** Scatter plots  
- **Residuals:** Residual plots & histograms  
- **Decision Trees:** Visualize shallow trees from Random Forest  
- **Prediction Variance:** Histogram across ensemble  
- **Feature Importance:** Horizontal bar chart  

> These visualizations help interpret model behavior and assess performance.

---

## 🔑 Key Insights
- `alcohol` positively correlates with wine quality.  
- `volatile acidity` negatively correlates with quality.  
- Engineered features (`sulfur_ratio`) improve predictive power.  
- Some features show weak correlation, contributing less predictive value.

---

## 🚀 Future Work
- Test **advanced models**: Gradient Boosting, XGBoost  
- Further **hyperparameter tuning**  
- Integrate additional datasets for more robust predictions  
- Deploy as **interactive web app** for wine quality estimation  

---

## ⚡ How to Run
1. Clone the repository:  
```bash
git clone https://github.com/USERNAME/REPO_NAME.git
```

2.Install dependencies:
```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook and run all cells.

## 📝 License
This project is licensed under the MIT License – free to use and modify.
