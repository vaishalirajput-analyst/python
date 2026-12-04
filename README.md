# Marketing Campaign Analysis | Python

## 1. Project Overview

This project focuses on analyzing customer data to understand purchasing behavior, customer demographics, spending patterns, and marketing campaign acceptance.

Using Python and statistical analysis techniques, the project explores customer characteristics and identifies patterns that can support data-driven marketing decisions.

## 2. Project Objectives

- Analyze customer demographics and purchasing behavior.
- Clean and preprocess raw customer data.
- Handle missing values and outliers.
- Identify relationships between customer income, age, and spending.
- Analyze marketing campaign acceptance patterns.
- Perform statistical hypothesis testing.
- Create visualizations to communicate analytical findings.

## 3. Technologies & Libraries Used

- **Python** – Programming and data analysis
- **Pandas** – Data manipulation and cleaning
- **NumPy** – Numerical operations and outlier treatment
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **SciPy** – Statistical hypothesis testing
- **Jupyter Notebook** – Interactive development environment

## 4. Project Workflow

### Step 1: Data Loading & Exploration
- Imported customer marketing dataset.
- Examined dataset structure and data types.
- Identified missing values.

### Step 2: Data Cleaning & Preprocessing
- Cleaned income values by removing currency symbols and commas.
- Converted income into numerical format.
- Converted customer registration dates into datetime format.
- Standardized categorical variables.
- Imputed missing income values using group-wise mean.

### Step 3: Feature Engineering
Created additional variables:
- Age
- Total Spending
- Children Count
- Has Children
- Total Purchases

### Step 4: Outlier Treatment
- Used histograms and boxplots to investigate distributions.
- Applied 1st and 99th percentile capping to selected numerical variables.

### Step 5: Categorical Encoding
- Encoded education categories.
- Applied one-hot encoding to marital status and country.

### Step 6: Exploratory Data Analysis
- Correlation analysis.
- Customer spending analysis.
- Product category performance.
- Customer age and campaign acceptance.
- Income versus spending patterns.

### Step 7: Hypothesis Testing

Performed independent t-tests to investigate:

- **Hypothesis 1:** Income differences between customers with children and customers without children.
- **Hypothesis 2:** Age differences between customers who accepted Campaign 5 and those who did not.

### Step 8: Data Visualization
Created visualizations using Matplotlib and Seaborn to explore:
- Product-wise spending.
- Campaign acceptance by age group.
- Campaign acceptance by country.
- Children count versus spending.
- Customer complaints by education.
- Income versus spending.

## 5. Key Analytical Areas

- Customer Segmentation
- Customer Purchasing Behaviour
- Marketing Campaign Performance
- Spending Pattern Analysis
- Statistical Analysis
- Exploratory Data Analysis (EDA)

## 6. How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

   `pip install pandas numpy matplotlib seaborn scipy`

3. Place the marketing dataset in your project folder.
4. Update the dataset file path in the notebook.
5. Open `Marketing_Campaign_Analysis.ipynb` using Jupyter Notebook.
6. Execute the notebook cells sequentially.

## 7. Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Missing Value Imputation
- Outlier Detection and Treatment
- Categorical Encoding
- Correlation Analysis
- Hypothesis Testing
- Data Visualization
- Python Programming

## 8. Project Deliverable

An end-to-end Python-based customer marketing analysis notebook demonstrating data preparation, statistical investigation, and visualization techniques.

## 9. Author

**Vaishali Rajput**

Aspiring Data Analyst | Python | SQL | Excel | Tableau | Power BI

[GitHub Profile](https://github.com/vaishalirajput-analyst)
