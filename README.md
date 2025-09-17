# Customer Data Cleaning and Analysis  

Project focused on **analyzing and cleaning customer data** (`customer_data.csv`) using Python.  
The goal is to prepare a clean and usable dataset by identifying and fixing data quality issues, and then exploring customer characteristics through exploratory analysis.  

---

## 🎯 Project Objectives  

### Data cleaning and preprocessing  
- Detect missing values and apply adapted strategies (median imputation, categorical handling, etc.).  
- Remove duplicates and handle outliers.  
- Standardize date formats and create new time-based features (days since last purchase, day of week, month).  

### Exploratory Data Analysis (EDA)  
- Explore distributions of numerical variables (age, total spent, purchase frequency…).  
- Analyze categorical variables (gender, loyalty status…).  
- Identify relationships between variables and customer behaviors.  

---

## 🛠️ Approach  

### 1. Data exploration  
- Load the dataset with **Pandas**.  
- Inspect columns, data types, and first records.  
- Detect missing values and duplicates.  

### 2. Data cleaning and preparation  
- Fill missing values (median for numerical, specific strategies for categorical).  
- Remove duplicates.  
- Handle extreme values (capping at the 95th percentile).  
- Encode categorical variables using One-Hot Encoding or Label Encoding.  

### 3. Exploratory Data Analysis (EDA)  
- Histograms for numerical variables.  
- Count plots for categorical variables.  
- Boxplots and scatter plots to detect anomalies and patterns.  

---

## 📊 Technologies Used  
- **Python**  
- **Pandas, NumPy** → data cleaning and manipulation  
- **Matplotlib, Seaborn** → visualization and EDA  
- **Jupyter Notebook** → interactive workflow  

---

## 📁 Project Structure  
- `Projet Data Python Riad.ipynb` → main notebook with cleaning, preparation, and EDA steps.  
- `customer_data.csv` → dataset used (if shared).  
- `README.md` → project description.  

---

## 🚀 Next Steps  
- Deepen exploratory analysis (variable correlations, customer profiles).  
- Build an automated cleaning pipeline.  
- Prepare the dataset for future projects such as **customer segmentation** or **behavior prediction** with machine learning.  
