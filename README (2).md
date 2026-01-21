# Titanic Dataset - Exploratory Data Analysis (EDA) Project

## 📊 Project Overview

This is a complete **Exploratory Data Analysis (EDA)** project on the famous Titanic dataset. The project demonstrates professional data science workflows including:
- Data loading, cleaning, and preprocessing
- Exploratory analysis with statistical summaries
- Professional-grade visualizations
- Actionable insights and findings

**Dataset**: 891 passengers from the Titanic disaster (1912)  
**Objective**: Understand survival patterns based on passenger demographics and ticket information

---

## 📁 Project Structure

```
titanic-eda/
├── titanic_eda_project.py           # Main analysis script
├── requirements.txt                  # Python dependencies
├── README.md                         # This file
├── titanic_eda_visualizations.png    # 9-panel visualization grid
├── titanic_correlation_heatmap.png   # Correlation matrix heatmap
└── data/
    └── titanic.csv                   # Dataset (auto-downloaded)
```

---

## 🚀 Quick Start

### 1. **Install Dependencies**
```bash
pip install pandas numpy matplotlib seaborn scipy
```

Or from requirements file:
```bash
pip install -r requirements.txt
```

### 2. **Run the Analysis**
```bash
python titanic_eda_project.py
```

The script will:
- ✅ Load and inspect the dataset
- ✅ Handle missing values and data cleaning
- ✅ Perform exploratory analysis
- ✅ Generate visualizations
- ✅ Display insights report
- ✅ Save high-quality PNG images

---

## 📊 What's Included

### **Section 1: Data Loading & Inspection**
- Dataset shape and structure
- Data types identification
- Missing values analysis (absolute counts and percentages)
- Descriptive statistics (mean, median, quartiles, std dev)

### **Section 2: Data Cleaning & Preparation**
- **Age**: Missing values filled with median (29.7 years)
- **Embarked**: Missing values filled with mode (Southampton)
- **Cabin**: Dropped due to 77.1% missing data
- **Feature Engineering**: 
  - `AgeGroup`: Binned age into 5 categories (Child, Teen, Adult, Middle-aged, Senior)
  - `Sex_Encoded`: Numeric conversion for analysis (0=Male, 1=Female)

### **Section 3: Exploratory Analysis**

**Overall Survival:**
- 38.4% overall survival rate (342 of 891 survived)

**By Gender:**
- Female survival: 74.2% (233 of 314)
- Male survival: 19.1% (109 of 577)
- **Gender has massive impact: 3.9x higher for females**

**By Passenger Class:**
- 1st Class: 63.0% survival rate
- 2nd Class: 47.3% survival rate
- 3rd Class: 24.2% survival rate
- **Clear class hierarchy: 2.6x difference between 1st and 3rd**

**By Age Group:**
- Children (0-12): Highest survival rates
- Teens (13-18): ~47% survival
- Adults (19-35): ~37% survival
- Middle-aged (36-50): ~41% survival
- Seniors (51+): ~36% survival

### **Section 4: Visualizations**

**9-Panel Visualization Grid:**
1. Overall survival distribution (bar chart)
2. Survival by sex (stacked bar chart)
3. Survival rate by sex (percentage)
4. Survival by passenger class
5. Survival rate by class (percentage)
6. Survival by age group
7. Age distribution histogram (by survival status)
8. Age violin plot (distribution comparison)
9. Fare box plot (by passenger class)

**Correlation Heatmap:**
- Shows relationships between numerical variables
- Survived vs. Pclass, Sex_Encoded, Age, Fare, etc.

---

## 🎯 Key Findings (Insights)

### **1. Gender Disparity in Survival** 🚺
- **Women**: 74% survival rate
- **Men**: 19% survival rate
- The "women and children first" protocol was strictly followed
- Women had 3.9x higher survival probability

### **2. Passenger Class Effect** 💰
- **1st Class**: 63% survival rate
- **2nd Class**: 47% survival rate
- **3rd Class**: 24% survival rate
- Upper-class passengers had better lifeboat access
- 1st class had 2.6x higher survival than 3rd class

### **3. Age as Critical Factor** 👶
- Young children had highest survival rates across all classes
- Adults (19-35): ~37% survival
- Middle-aged (36-50): ~41% survival
- Seniors (51+): ~36% survival
- Children were prioritized during evacuation

### **4. Intersection Effects** 🔗
- **1st Class Female**: ~97% survival (best case)
- **3rd Class Male**: ~16% survival (worst case)
- Gender effect was strongest in lower classes
- Combined demographic factors had multiplicative effects

### **5. Economic Status Impact** 💵
- Correlation between class and fare: -0.555 (strong negative)
- 1st class median fare: £51 (up to £512)
- 3rd class median fare: £8 (rarely exceeding £50)
- Higher ticket prices correlated with higher survival
- Economic privilege directly impacted survival odds

---

## 📈 Statistical Summary

| Metric | Value |
|--------|-------|
| Total Passengers | 891 |
| Deaths | 549 |
| Survivors | 342 |
| Overall Survival Rate | 38.4% |
| Female Survival Rate | 74.2% |
| Male Survival Rate | 19.1% |
| 1st Class Survival | 63.0% |
| 2nd Class Survival | 47.3% |
| 3rd Class Survival | 24.2% |
| Average Age (Survivors) | 28.4 years |
| Average Age (Non-Survivors) | 30.6 years |
| Average Fare (1st Class) | £87.51 |
| Average Fare (3rd Class) | £21.08 |

---

## 🛠️ Code Highlights

### **Missing Values Handling**
```python
# Age: Fill with median
df_clean['Age'].fillna(df_clean['Age'].median(), inplace=True)

# Embarked: Fill with mode
df_clean['Embarked'].fillna(df_clean['Embarked'].mode()[0], inplace=True)

# Cabin: Drop (77% missing)
df_clean.drop('Cabin', axis=1, inplace=True)
```

### **Feature Engineering**
```python
# Create age bins
df_clean['AgeGroup'] = pd.cut(df_clean['Age'], 
                              bins=[0, 12, 18, 35, 50, 100],
                              labels=['Child', 'Teen', 'Adult', 'Middle-aged', 'Senior'])

# Encode categorical
df_clean['Sex_Encoded'] = df_clean['Sex'].map({'male': 0, 'female': 1})
```

### **Survival Analysis by Group**
```python
# Group-wise statistics
survival_by_sex = df_clean.groupby('Sex')['Survived'].agg(['sum', 'count', 'mean'])

# Cross-tabulation
crosstab = pd.crosstab(df_clean['Pclass'], df_clean['Sex'], 
                       values=df_clean['Survived'], aggfunc='mean') * 100
```

### **Correlation Matrix**
```python
correlation_matrix = df_clean[numeric_cols].corr()
sns.heatmap(correlation_matrix, annot=True, fmt='.2f', cmap='coolwarm')
```

---

## 📚 Learning Outcomes

After completing this project, you'll understand:

✅ **Data Exploration**: Loading, inspecting, and understanding datasets  
✅ **Data Cleaning**: Handling missing values using multiple strategies  
✅ **Feature Engineering**: Creating derived features (age bins, encoding)  
✅ **Exploratory Analysis**: Statistical summaries and cross-tabulations  
✅ **Visualization**: Multiple chart types (bar, histogram, violin, box, heatmap)  
✅ **Insights Generation**: Deriving actionable findings from data  
✅ **Professional Reporting**: Documenting analysis clearly  
✅ **Correlation Analysis**: Understanding variable relationships  

---

## 🎓 YouTube References

This project is inspired by:
- **The Data Key**: EDA with Titanic Dataset | Day 6 | Data Science in 30 Days
  - Link: https://youtu.be/K9VpNqSMP8g
  
- **CampusX**: EDA on Titanic Dataset | Data Analysis Process
  - Link: https://youtu.be/E9_3tvkMiUM

Both videos cover comprehensive EDA workflows, visualization techniques, and insights discovery.

---

## 🔍 Next Steps (Beyond EDA)

With this EDA complete, you can:

1. **Feature Engineering**: Create more features (family size, title extraction, fare bins)
2. **Predictive Modeling**: Build classification models (Logistic Regression, Random Forest, XGBoost)
3. **Model Evaluation**: Compare accuracy, precision, recall, F1-score
4. **Hyperparameter Tuning**: Optimize model performance
5. **Ensemble Methods**: Combine multiple models for better predictions
6. **Business Application**: Deploy model as REST API or Streamlit app

---

## 📋 Requirements.txt

```
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
scipy>=1.7.0
jupyter>=1.0.0
```

---

## 💡 Pro Tips

1. **Reproducibility**: Set random seeds for consistent results
   ```python
   np.random.seed(42)
   ```

2. **Large Datasets**: Use `sample()` or `chunks` for memory efficiency
   ```python
   df.sample(n=10000)
   ```

3. **Custom Styling**: Use seaborn themes for professional visualizations
   ```python
   sns.set_style("whitegrid")
   sns.set_palette("husl")
   ```

4. **Documentation**: Add comments and docstrings for clarity
   ```python
   """Calculate survival rate by group"""
   ```

5. **Version Control**: Use Git for collaboration
   ```bash
   git init
   git add .
   git commit -m "Initial Titanic EDA project"
   ```

---

## 🤝 Contributing

To extend this project:
- Add time-series analysis (boarding port, embarkation timing)
- Compare survival with family relationships (SibSp, Parch)
- Perform statistical hypothesis testing
- Create interactive dashboards (Streamlit/Plotly)
- Build ML predictions

---

## 📝 License

This project is for educational purposes. Dataset from Kaggle Titanic competition.

---

## ✉️ Questions?

Refer to the inline comments in `titanic_eda_project.py` or the YouTube videos for deeper explanations.

**Happy analyzing!** 🚢📊
