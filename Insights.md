# TITANIC EDA - QUICK REFERENCE CHEAT SHEET

## 🚀 QUICK START

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run analysis
python titanic_eda_project.py

# 3. View outputs
- Console: Detailed statistics and analysis
- titanic_eda_visualizations.png: 9-panel visualization grid
- titanic_correlation_heatmap.png: Correlation matrix
```

---

## 📊 KEY STATISTICS AT A GLANCE

```
OVERALL DATASET
├─ Total Passengers: 891
├─ Survived: 342 (38.4%)
├─ Deaths: 549 (61.6%)
└─ Average Age: 29.7 years

BY GENDER
├─ Female Survival: 74.2% ⭐ (233/314)
└─ Male Survival: 19.1% (109/577)

BY CLASS
├─ 1st Class: 63.0% (136/216) 💎
├─ 2nd Class: 47.3% (87/184)
└─ 3rd Class: 24.2% (119/491)

BY AGE GROUP
├─ Child (0-12): Highest rates
├─ Teen (13-18): ~47% survival
├─ Adult (19-35): ~37% survival
├─ Middle-aged (36-50): ~41% survival
└─ Senior (51+): ~36% survival

TICKET PRICES
├─ 1st Class: £0-512 (median £51)
├─ 2nd Class: £0-65 (median £15)
└─ 3rd Class: £0-69 (median £8)
```

---

## 🎯 5 KEY INSIGHTS

### **1️⃣ GENDER EFFECT** 🚺
- **Women 3.9x more likely to survive than men**
- Women: 74% | Men: 19%
- "Women and children first" protocol followed
- Strongest individual predictor

### **2️⃣ CLASS EFFECT** 💰
- **1st class 2.6x more likely than 3rd class**
- 1st: 63% | 2nd: 47% | 3rd: 24%
- Economic privilege = evacuation priority
- Upper decks = easier lifeboat access

### **3️⃣ AGE PROTECTION** 👶
- **Children prioritized in all classes**
- Ages 0-12: Highest survival rates
- Youth advantage > adult/senior
- Social norm of protecting children

### **4️⃣ EXTREME INTERSECTIONS** 🔗
- **Best**: 1st Class Female = ~97% survival ✅
- **Worst**: 3rd Class Male = ~16% survival ❌
- **Ratio**: 6:1 difference
- Multiple disadvantages compound

### **5️⃣ ECONOMIC PRIVILEGE** 💵
- **Higher fare = higher survival probability**
- Correlation: Class ↔ Survival (strong negative)
- Wealth determines proximity to lifeboats
- Privilege transcended class in some cases

---

## 📈 VISUALIZATION GUIDE

| Chart Type | Purpose | Example |
|-----------|---------|---------|
| **Bar** | Compare categories | Survival by Sex |
| **Histogram** | Distribution of continuous | Age distribution |
| **Violin** | Distribution comparison | Age by Survival |
| **Box Plot** | Quartiles & outliers | Fare by Class |
| **Heatmap** | Correlations | All numeric variables |
| **Stacked Bar** | Composition + comparison | Survival within Class |

---

## 🧹 DATA CLEANING DECISIONS

| Issue | Solution | Reason |
|-------|----------|--------|
| **Age (19.9% missing)** | Fill with median (29.7) | Robust to outliers |
| **Embarked (0.2% missing)** | Fill with mode (S) | Categorical, 2 values |
| **Cabin (77.1% missing)** | Drop column | Too much missing |
| **Fare (0.1% missing)** | Already complete | Minimal impact |

---

## 💻 PYTHON CODE SNIPPETS

### **Load & Inspect**
```python
df = pd.read_csv('titanic.csv')
print(df.shape)      # (891, 12)
print(df.info())     # Data types
print(df.describe()) # Statistics
```

### **Missing Values**
```python
df.isnull().sum()              # Count missing
df.isnull().sum() / len(df)*100 # Percentage

# Impute age
df['Age'].fillna(df['Age'].median(), inplace=True)

# Impute embarked
df['Embarked'].fillna(df['Embarked'].mode()[0], inplace=True)
```

### **Feature Engineering**
```python
# Age bins
df['AgeGroup'] = pd.cut(df['Age'], 
                        bins=[0, 12, 18, 35, 50, 100],
                        labels=['Child', 'Teen', 'Adult', 'Middle', 'Senior'])

# Encode categorical
df['Sex_Encoded'] = df['Sex'].map({'male': 0, 'female': 1})
```

### **Exploratory Analysis**
```python
# Survival overview
df['Survived'].value_counts(normalize=True) * 100

# By group
df.groupby('Sex')['Survived'].agg(['sum', 'count', 'mean'])

# Cross-tabulation
pd.crosstab(df['Pclass'], df['Sex'], 
            values=df['Survived'], aggfunc='mean') * 100

# Correlation
df[['Age', 'Fare', 'Pclass', 'Survived']].corr()
```

### **Visualization**
```python
# Simple bar
df['Survived'].value_counts().plot(kind='bar', color=['red', 'green'])

# Seaborn bar
sns.barplot(data=df, x='Sex', y='Survived', palette='Set2')

# Heatmap
sns.heatmap(df.corr(), annot=True, cmap='coolwarm', center=0)

# Save
plt.savefig('chart.png', dpi=300, bbox_inches='tight')
```

---

## 📋 MISSING VALUES TABLE

| Column | Missing | % | Strategy |
|--------|---------|---|----------|
| PassengerId | 0 | 0.0% | ✅ Complete |
| Pclass | 0 | 0.0% | ✅ Complete |
| Name | 0 | 0.0% | ✅ Complete |
| Sex | 0 | 0.0% | ✅ Complete |
| **Age** | 177 | 19.9% | ⚠️ Fill median |
| SibSp | 0 | 0.0% | ✅ Complete |
| Parch | 0 | 0.0% | ✅ Complete |
| Ticket | 0 | 0.0% | ✅ Complete |
| Fare | 1 | 0.1% | ✅ Complete* |
| **Cabin** | 687 | 77.1% | ❌ Drop |
| **Embarked** | 2 | 0.2% | ⚠️ Fill mode |
| Survived | 0 | 0.0% | ✅ Complete |

---

## 🎓 LEARNING OUTCOMES

After this project, you can:

✅ Load & inspect datasets with Pandas  
✅ Identify & quantify missing values  
✅ Implement appropriate imputation strategies  
✅ Create derived features  
✅ Perform group-wise statistical analysis  
✅ Create multi-panel professional visualizations  
✅ Generate & communicate insights  
✅ Use Matplotlib & Seaborn effectively  
✅ Understand correlation analysis  
✅ Document analysis professionally  

---

## 🔗 PROJECT FILES

```
titanic-eda/
├── titanic_eda_project.py          ← MAIN SCRIPT
├── requirements.txt                 ← Dependencies
├── README.md                        ← Overview
├── PROJECT_GUIDE.md                ← Detailed guide
├── CHEATSHEET.md                   ← This file
├── titanic_eda_visualizations.png   ← 9-panel chart
└── titanic_correlation_heatmap.png  ← Heatmap
```

---

## 🎯 NEXT STEPS

1. **Run the script**: `python titanic_eda_project.py`
2. **Examine outputs**: Review statistics and visualizations
3. **Modify code**: Change colors, titles, add new analysis
4. **Ask new questions**: "What about family size? Embarkation port?"
5. **Build models**: Use insights for predictive modeling
6. **Deploy**: Create Streamlit app or Jupyter notebook
7. **Portfolio**: Push to GitHub with documentation

---

## 🤔 COMMON QUESTIONS

**Q: Why fill Age with median instead of mean?**
A: Median is robust to outliers. If someone was 200 years old (data error), median wouldn't be affected.

**Q: Why drop Cabin instead of filling?**
A: 77% missing is too much. Imputing would introduce too much uncertainty. Cabin location info lost to history.

**Q: Could gender be correlated with class?**
A: Good question! First-class had more females (women accompanied by husbands), while third-class had more males (workers). Both effects compound.

**Q: Why is Age correlated negatively with Survival?**
A: Younger passengers prioritized. Adults > Seniors in evacuation protocol.

**Q: Is this dataset real?**
A: Yes! From actual Titanic passenger records, digitized by Kaggle.

---

## 📚 RECOMMENDED RESOURCES

**Books**:
- "Python for Data Analysis" by Wes McKinney
- "Storytelling with Data" by Cole Nussbaumer Knaflic

**Courses**:
- DataCamp: Data Analysis with Pandas
- Kaggle: Titanic Competition & Kernels
- YouTube: CampusX, The Data Key

**Practice**:
- Kaggle Datasets (10000+ datasets)
- UCI Machine Learning Repository
- Hugging Face Datasets

---

## ✅ PROJECT CHECKLIST

- [ ] Clone/download project files
- [ ] Install Python dependencies: `pip install -r requirements.txt`
- [ ] Run main script: `python titanic_eda_project.py`
- [ ] Review console output for statistics
- [ ] Examine PNG visualizations
- [ ] Read README.md for overview
- [ ] Study PROJECT_GUIDE.md for deep understanding
- [ ] Modify code to answer custom questions
- [ ] Add new visualizations
- [ ] Create additional analysis
- [ ] Push to GitHub
- [ ] Share with community
- [ ] Build on this foundation (predictive models)

---

## 🎉 YOU'VE GOT THIS!

This project demonstrates core data science skills. By completing it thoroughly, you're building professional competency that employers value.

**Key Takeaway**: Data tells stories. Your job is to listen carefully, ask right questions, and communicate findings clearly.

**Good luck!** 🚢📊🎯
