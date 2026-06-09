# 🚢 Titanic Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on the Titanic dataset to identify factors that influenced passenger survival during the Titanic disaster.

The analysis includes data cleaning, handling missing values, feature engineering, statistical analysis, and data visualization using Python. The goal is to uncover meaningful patterns and gain insights into the factors affecting passenger survival.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

---

## 📂 Dataset

The Titanic dataset contains information about passengers aboard the Titanic, including:

- Passenger ID
- Passenger Class (Pclass)
- Name
- Gender (Sex)
- Age
- Fare
- Ticket Information
- Embarkation Port
- Family Information (SibSp, Parch)
- Survival Status

---

## 🧹 Data Cleaning

The following preprocessing steps were performed:

- Identified missing values in the dataset.
- Replaced missing values in the **Age** column using the mean age.
- Filled missing values in the **Embarked** column using the most frequent embarkation port.
- Verified data quality before performing analysis.

---

## 🔍 Analysis Performed

### 1. Survival Rate by Age Group
- Categorized passengers into different age groups.
- Calculated survival rates for each age category.
- Visualized the results using bar charts.

### 2. Survival Rate by Embarkation Port
- Analyzed survival rates across different embarkation ports.
- Compared survival probabilities among passenger groups.

### 3. Family Size Analysis
- Created a new feature called **FamilySize** using:
  
  ```
  FamilySize = SibSp + Parch
  ```

- Studied the relationship between family size and survival rate.

### 4. Data Visualization
- Age Distribution Histogram
- Survival Rate by Age Group
- Survival Rate by Embarkation Port
- Survival Rate by Family Size
- Correlation Heatmap

---

## 📈 Visualizations Included

- 📊 Survival Rate by Age Group
- 📊 Survival Rate by Embarkation Port
- 📊 Survival Rate by Family Size
- 📊 Age Distribution Histogram
- 📊 Correlation Heatmap

---

## 📊 Key Findings

- Children had the highest survival rate among all age groups.
- Passengers embarking from **Cherbourg (C)** showed the highest survival probability.
- Passengers traveling with a **family size of 3** demonstrated the highest survival rate.
- The majority of passengers belonged to the young adult and adult age groups.
- Family structure and age played an important role in passenger survival.

---

## 🎯 Conclusion

This project demonstrates the importance of Exploratory Data Analysis (EDA) in understanding real-world datasets.

By performing data cleaning, feature engineering, statistical analysis, and visualization, meaningful insights were extracted from the Titanic dataset. The analysis highlighted how factors such as age, embarkation port, and family size influenced survival outcomes.

This project strengthened practical skills in data preprocessing, data visualization, and insight generation using Python.

---

## 🚀 Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Visualization
- Statistical Analysis
- Python Programming
- Pandas & NumPy
- Matplotlib & Seaborn

---

## 👨‍💻 Author

**G Jeswanth**

Data Science Enthusiast | Python | Data Analytics | Machine Learning

---

⭐ If you found this project interesting, feel free to explore the notebook and visualizations.
