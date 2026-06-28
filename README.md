# 🏢 Employee Attrition Prediction

A machine learning project to predict employee attrition using HR analytics data. This project identifies at-risk employees and provides actionable insights for HR teams to improve retention.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-green.svg)

## 📊 Project Overview

This project analyzes **1,470 employee records** with 35 features to predict attrition patterns. The analysis reveals that:
- **16% attrition rate** (imbalanced dataset)
- **Overtime workers leave at 2.5x the rate**
- **First 2 years are the most critical period**
- **Potential savings: $900K-$1.8M annually**

## 🎯 Key Features

- ✅ Comprehensive data cleaning and preprocessing
- ✅ Exploratory Data Analysis (EDA) with visualizations
- ✅ 3 ML models with class imbalance handling
- ✅ Feature importance analysis
- ✅ Business-focused HR recommendations
- ✅ Professional visualizations

## 🚀 Quick Start

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Running the Analysis

```bash
# Clone the repository
git clone https://github.com/markensomya/Employee-Attrition-Prediction.git
cd Employee-Attrition-Prediction

# Launch Jupyter Notebook
jupyter notebook analysis.ipynb

# Run all cells (Cell → Run All)
```

## 📂 Project Structure

```
Employee-Attrition-Prediction/
├── analysis.ipynb          # Complete analysis with all 7 tasks
├── HR_Attrition.csv        # Dataset (IBM HR Analytics)
├── summary.docx            # Executive summary for HR
├── charts/                 # Generated visualizations
│   ├── attrition_by_department.png
│   ├── confusion_matrix.png
│   ├── feature_importance.png
│   ├── income_vs_attrition.png
│   └── roc_curve_comparison.png
└── README.md               # This file
```

## 📈 Results

### Model Performance

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|-------|----------|-----------|--------|----------|---------|
| Logistic Regression | 74.8% | 34.1% | 61.7% | 43.9% | 79.9% |
| Random Forest | 83.0% | 36.4% | 8.5% | 13.8% | 73.8% |
| Gradient Boosting | 83.7% | 47.4% | 19.1% | 27.3% | 80.5% |

**Best Model:** Logistic Regression (best F1-Score for imbalanced data)

### Top 3 Attrition Predictors

1. **Overtime** - 2.5x higher attrition rate
2. **Monthly Income** - $1,800 average difference
3. **Years at Company** - 60%+ leave in first 2 years

## 💡 Key Insights

### For HR Teams:

- **Sales Department** shows highest attrition
- **Entry-level roles** (Sales Reps, Lab Technicians) are most vulnerable
- **Overtime is the #1 predictor** of employee departure
- **Early tenure (0-2 years)** is the critical retention window

### Business Recommendations:

1. **"First 1,000 Days" Program** - Structured touchpoints for new hires
2. **Overtime Audit** - Reduce chronic overtime by 20%
3. **Sales Focus** - Priority retention efforts in Sales department

## 🛠️ Technologies Used

- **Python 3.8+**
- **Pandas & NumPy** - Data manipulation
- **Matplotlib & Seaborn** - Visualization
- **scikit-learn** - Machine learning
- **Jupyter Notebook** - Interactive analysis

## 📊 Visualizations

<details>
<summary>Click to view sample visualizations</summary>

### Attrition by Department
![Attrition by Department](charts/attrition_by_department.png)

### Confusion Matrix
![Confusion Matrix](charts/confusion_matrix.png)

### Feature Importance
![Feature Importance](charts/feature_importance.png)

</details>

## 📝 Tasks Completed

- ✅ **Task 1:** Data Loading & Exploration
- ✅ **Task 2:** Data Cleaning & Preprocessing
- ✅ **Task 3:** Exploratory Data Analysis (EDA)
- ✅ **Task 4:** Model Building (3 models with class_weight='balanced')
- ✅ **Task 5:** Model Evaluation (comprehensive metrics)
- ✅ **Task 6:** Visualizations (5+ professional charts)
- ✅ **Task 7:** HR Insights & Business Recommendations

## 🎓 Learning Outcomes

### Technical Skills:
- Handling imbalanced datasets with `class_weight='balanced'`
- Multiple evaluation metrics (Precision, Recall, F1-Score, ROC-AUC)
- Feature importance analysis
- Professional data visualization

### Business Skills:
- Translating technical findings to business language
- Making data-driven recommendations
- Understanding HR metrics and challenges
- Communicating with non-technical stakeholders

## 📄 Dataset

**Source:** IBM HR Analytics Employee Attrition Dataset  
**Size:** 1,470 employees × 35 features  
**Target:** Attrition (Yes/No)  
**Class Distribution:** 84% stayed, 16% left (imbalanced)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📜 License

This project is open source and available under the MIT License.

## 👤 Author

**Somya Marken**
- GitHub: [@markensomya](https://github.com/markensomya)
- Project: Week 2 - XYlofy AI Internship

## 🙏 Acknowledgments

- IBM HR Analytics for the dataset
- XYlofy AI Internship Program
- scikit-learn documentation and community

---

⭐ **If you find this project helpful, please give it a star!** ⭐

---

*Last Updated: June 2026*
