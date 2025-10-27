# 🧩 Task 5: Exploratory Data Analysis (EDA)

## 📊 Objective
Perform **Exploratory Data Analysis (EDA)** on the **Titanic dataset** to identify patterns, trends, and relationships between variables using Python libraries — Pandas, Matplotlib, and Seaborn.

---

## 🧰 Tools & Libraries Used
- **Python**
- **Jupyter Notebook**
- **Libraries:**
  - pandas
  - numpy
  - matplotlib
  - seaborn

---

## 📂 Dataset
Dataset used: [Titanic - Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data)  
File: `train.csv`  
The dataset contains information about passengers on the Titanic, including demographic and ticket details, and whether they survived or not.

---

## ⚙️ Steps Performed
1. **Data Loading**
   - Imported dataset using `pandas.read_csv()`
2. **Data Understanding**
   - Checked dataset shape, data types, and missing values using `.info()`, `.describe()`, `.isnull().sum()`
3. **Data Cleaning**
   - Handled missing values in `Age` and `Embarked` columns  
   - Converted categorical variables (`Sex`, `Embarked`) into numeric form
4. **Univariate Analysis**
   - Visualized single variables using `histplot`, `countplot`, and `boxplot`
5. **Bivariate Analysis**
   - Explored relationships between features (e.g., Survival vs Gender, Survival vs Class)
6. **Multivariate Analysis**
   - Used `pairplot` and `heatmap` to find correlations among numerical features
7. **Insights & Summary**
   - Documented key findings and visual observations

---

## 📈 Key Insights
- Most passengers were in **3rd class**, and survival rates were lowest there.
- **Females** had a significantly higher chance of survival compared to males.
- **Younger passengers (20–40 years)** had better survival rates.
- Higher **fare** values were associated with higher chances of survival.
- Missing values in `Age` and `Embarked` were filled with median and mode respectively.


## 📤 Deliverables
- `EDA_Titanic.ipynb` → Jupyter Notebook containing full analysis  
- `EDA_Titanic.pdf` → PDF export of notebook with visuals & insights  
- `README.md` → Project summary and documentation  



