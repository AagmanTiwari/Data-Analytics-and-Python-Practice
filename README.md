# Python Programming and Data Analytics Practice

## Overview

This repository contains hands-on Python assignments and practical exercises focused on data manipulation, data cleaning, ETL operations, probability, statistical analysis, sampling techniques, hypothesis testing, machine learning, and data visualization using Python libraries.

The objective is to strengthen programming fundamentals and develop practical experience in solving data-related problems.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Statsmodels

---

# Day 01 – ETL Operations Using Python

## Overview

This assignment focuses on performing **Extract, Transform, and Load (ETL)** operations using Python. It involves working with CSV datasets, performing data cleaning, handling missing values, filtering records, generating statistical summaries, and performing data aggregation using Pandas and NumPy.

## Files Included

| File | Description |
|---|---|
| `Question_01.ipynb` | Employee dataset creation and data manipulation |
| `Question_02.ipynb` | Employee salary dataset ETL operations |
| `employee_salary.csv` | Original employee salary dataset |
| `cleaned_Employee.csv` | Cleaned and processed employee dataset |

## Tasks Performed

### Question 01 – Employee Dataset Operations

- Create an employee dataset using Python.
- Rename DataFrame columns.
- Handle missing numerical values using mean imputation.
- Handle missing department values using mode.
- Filter employees working in the IT department.
- Filter employees earning more than 60,000.
- Calculate average salary.
- Calculate department-wise average salary.

### Question 02 – Employee Salary ETL Operations

#### 1. Extraction

- Import CSV dataset using Pandas.
- Display the first 10 records.
- Identify the number of rows and columns.
- Examine column data types.

#### 2. Transformation

- Remove duplicate records.
- Handle missing values.
- Generate statistical summaries.
- Identify maximum age.
- Find the lowest salary.
- Identify the department with the maximum number of employees.
- Filter employees based on age.
- Calculate annual salary.
- Create a DataFrame containing female employee details.
- Find unique education levels.
- Calculate city-wise employee counts.
- Filter male employees earning more than 50,000.

#### 3. Aggregation

- Perform employee data aggregation.
- Calculate department-wise employee statistics.
- Analyze salary-related information.

#### 4. Loading

- Export cleaned and processed data into CSV format.

## Key Concepts Covered

- ETL Workflow
- CSV File Handling
- DataFrame Operations
- Data Cleaning and Preprocessing
- Missing Value Handling
- Duplicate Removal
- Data Filtering
- Column Renaming
- Statistical Analysis
- GroupBy and Aggregation
- Data Export

---

# Day 02 – Probability and Conditional Probability

## Overview

This section focuses on understanding and implementing probability and conditional probability concepts using Python and Pandas.

The exercises cover practical scenarios involving customer purchasing behavior, student examination results, Titanic passenger survival analysis, medical testing, and Bayes' Theorem.

## Files Included

| File | Description |
|---|---|
| `Question-01.ipynb` | Customer purchase probability based on gender |
| `Question-02.ipynb` | Student passing probability based on gender |
| `Question-03.ipynb` | Titanic survival probability based on gender |
| `Question-04.ipynb` | Medical test probability and Bayes' Theorem |
| `Question-05.ipynb` | Student performance probability based on gender |

## Questions and Tasks

### Question 01 – Customer Purchase Probability

A company collected purchase information from 100 customers.

| Gender | Purchased | Not Purchased |
|---|---:|---:|
| Male | 30 | 20 |
| Female | 35 | 15 |

**Task:**

- Calculate the probability of purchase given that the customer is female.

**Concept:** Conditional Probability

### Question 02 – Student Passing Probability

Create a student dataset using Pandas containing gender and examination results.

**Tasks:**

- Create a Pandas DataFrame.
- Calculate the probability of passing given that the student is female.

**Concept:** Conditional Probability and DataFrame Filtering

### Question 03 – Titanic Survival Analysis

Using the Titanic dataset, calculate the probability of survival given that the passenger was female.

**Tasks:**

- Load the Titanic dataset using Seaborn.
- Filter female passengers.
- Identify female passengers who survived.
- Calculate the conditional probability of survival given gender.

**Concept:** Conditional Probability and Real-World Dataset Analysis

### Question 04 – Medical Test and Bayes' Theorem

A hospital conducted a health screening of 1,000 people.

| Category | Number of People |
|---|---:|
| People with disease | 200 |
| People without disease | 800 |
| Tested positive among diseased | 180 |
| Tested positive among healthy | 80 |

**Tasks:**

- Calculate the probability that a person has the disease given a positive test result.
- Calculate the probability that a person does not have the disease given a negative test result.
- Calculate the probability of testing positive.
- Explain why a positive test result does not necessarily mean that the person has the disease.

**Concepts:** Conditional Probability and Bayes' Theorem

### Question 05 – Student Performance Probability

Create the following dataset using Pandas.

| Student | Gender | Passed |
|---|---|---|
| A | Male | Yes |
| B | Female | Yes |
| C | Male | No |
| D | Female | Yes |
| E | Male | Yes |
| F | Female | No |
| G | Male | Yes |
| H | Female | No |
| I | Male | No |
| J | Female | Yes |

**Tasks:**

1. Create a Pandas DataFrame.
2. Calculate the probability of passing.
3. Calculate the probability of passing given that the student is female.
4. Calculate the probability of passing given that the student is male.

**Concepts:** Basic Probability, Conditional Probability, and Pandas DataFrame Operations

## Key Concepts Covered

- Basic Probability
- Conditional Probability
- Bayes' Theorem
- Probability Calculations
- DataFrame Creation
- Data Filtering
- Boolean Indexing
- Statistical Analysis
- Real-World Data Analysis

---

# Day 03 – Covariance, Correlation and Outlier Detection

## Overview

This section focuses on statistical analysis using Python. The exercises explore covariance and correlation between numerical variables, data visualization, and outlier detection and handling using the Interquartile Range (IQR) method.

Two different datasets are used to practice these statistical concepts: employee-related data and the Iris dataset.

## Files Included

| File | Description |
|---|---|
| `Question-01.ipynb` | Covariance, correlation, and outlier analysis using years of experience and salary |
| `Question-02.ipynb` | Covariance, correlation, and outlier analysis using the Iris dataset |

## Questions and Tasks

### Question 01 – Employee Data Analysis

- Analyze the relationship between years of experience and salary.
- Calculate covariance between numerical variables.
- Calculate correlation to understand the strength and direction of the relationship.
- Visualize relationships using scatter plots.
- Identify outliers using the IQR method.
- Visualize outliers using box plots.
- Perform outlier handling.

**Concepts:** Covariance, Correlation, Scatter Plot, IQR, and Outlier Detection.

### Question 02 – Iris Dataset Analysis

Using the Iris dataset available through Seaborn, analyze the relationship between `sepal_length` and `petal_length`.

**Tasks:**

- Import Pandas, NumPy, Seaborn, and Matplotlib.
- Load the Iris dataset using Seaborn.
- Select `sepal_length` and `petal_length` variables.
- Calculate covariance using NumPy.
- Calculate correlation using Pandas.
- Visualize the relationship using a scatter plot.
- Calculate quartiles and IQR for outlier detection.
- Filter the dataset to handle outliers.
- Compare the original and filtered dataset shapes.
- Recalculate correlation after outlier filtering.
- Visualize distributions using box plots.

**Concepts:** Covariance, Pearson Correlation, IQR, Outlier Handling, Scatter Plot, and Box Plot.

## Key Concepts Covered

- Covariance
- Pearson Correlation
- Positive and Negative Correlation
- Scatter Plot Visualization
- Iris Dataset
- Outlier Detection
- Interquartile Range (IQR)
- Box Plot
- Data Filtering
- Statistical Analysis
- Data Preprocessing

---

# Day 04 – Normal Distribution and Normality Testing

## Overview

This section focuses on generating random numbers from a normal distribution and analyzing their statistical properties using Python. It also explores visualizing distributions, performing normality tests, and comparing normally distributed data with skewed data.

## Files Included

| File | Description |
|---|---|
| `Normal_Distribution.ipynb` | Random data generation, normal distribution analysis, and normality testing |

## Tasks Performed

### 1. Generating Normally Distributed Data

- Generate 1,000 random numbers using NumPy.
- Set the mean to 50 and standard deviation to 10.
- Display the first 10 generated values.

### 2. Descriptive Statistical Analysis

- Calculate mean, median, and mode.
- Analyze the statistical properties of generated data.

### 3. Data Visualization

- Create histograms to visualize the distribution.
- Use Seaborn to visualize data with a Kernel Density Estimate (KDE).
- Experiment with different histogram bins and density settings.

### 4. Normality Testing

- Perform the Shapiro–Wilk normality test.
- Examine the test statistic and p-value.
- Interpret the p-value using a significance level of 0.05.

### 5. Normal and Skewed Distribution Comparison

- Generate normally distributed data.
- Create skewed data by transforming generated values.
- Compare mean, median, and mode.
- Visualize both distributions using histograms.
- Perform the Shapiro–Wilk test on the skewed data.

## Key Concepts Covered

- Normal Distribution
- Random Number Generation
- Mean, Median, and Mode
- Histogram
- Kernel Density Estimate (KDE)
- Shapiro–Wilk Test
- P-value Interpretation
- Significance Level
- Skewed Distribution
- Normality Testing
- Statistical Data Visualization

---

# Day 05 – Descriptive Statistics and Sales Data Analysis

## Overview

This section focuses on descriptive statistical analysis using Python and Pandas. The exercise uses a sales dataset to understand data structure, perform data exploration, calculate measures of central tendency and dispersion, analyze skewness and kurtosis, and visualize frequency distributions.

## Files Included

| File | Description |
|---|---|
| `descriptive_statistics.ipynb` | Jupyter Notebook covering descriptive statistics and sales data analysis |
| `k_circle_sales.csv` | Sales dataset used for statistical analysis |

## Tasks and Questions

### Part A – Loading and Understanding Data

1. Load the `k_circle_sales.csv` dataset using Pandas.
2. Display the first 5 rows of the dataset.
3. Display the last 5 rows of the dataset.
4. Find the total number of rows and columns.
5. Display the data types of all columns.
6. Display all column names.
7. Generate the statistical description of the dataset using `describe()`.

### Part B – Data Analysis

8. Count the values in the `Item_Fat_Content` column.
9. Find all unique values in the `Item_Type` column.
10. Replace `LF` with `Low Fat` and `reg` with `Regular` in the `Item_Fat_Content` column.
11. Find the mean weight of all Soft Drinks.
12. Find the mean weight of items whose profit is greater than 10.5.

### Part C – Measures of Dispersion

13. Calculate the Interquartile Range (IQR) of `Item_MRP`.
14. Find the 30th percentile of `Item_MRP`.
15. Calculate the variance of `Item_MRP`.
16. Calculate the standard deviation of `Item_MRP`.
17. Calculate the coefficient of variation (CV) of `Item_MRP`.

### Part D – Skewness and Kurtosis

18. Calculate the skewness of `Item_Weight`.
19. Calculate the kurtosis of `Item_Weight`.
20. Calculate the skewness of `Profit`.
21. Calculate the kurtosis of `Profit`.

### Part E – Data Visualization

22. Prepare a histogram to visualize the frequency distribution of `Item_Type`.

## Key Concepts Covered

- Data Loading and Exploration
- Pandas DataFrame Operations
- Descriptive Statistics
- Statistical Summary
- Percentiles and Quartiles
- Interquartile Range (IQR)
- Variance
- Standard Deviation
- Coefficient of Variation
- Skewness
- Kurtosis
- Histogram
- Data Visualization
- Sales Data Analysis

---

# Day 06 – Sampling Techniques Using Python

## Overview

This section focuses on understanding and implementing different sampling techniques using Python and Pandas. The exercise uses a student dataset to explore population data, select representative samples, and compare sampling techniques based on sample size and average examination scores.

## Files Included

| File | Description |
|---|---|
| `Sampling.ipynb` | Jupyter Notebook covering different sampling techniques and their comparison |
| `students.csv` | Student dataset used for sampling analysis |

## Questions and Tasks

### Question 01 – Load and Explore Dataset

1. Import Pandas and NumPy.
2. Load the `students.csv` dataset.
3. Display the first 5 records.
4. Find the number of rows and columns.
5. Display all column names.
6. Check for missing values.
7. Display the statistical summary.

### Question 02 – Simple Random Sampling

1. Select 100 random students from the dataset.
2. Display the selected records.
3. Calculate the average exam score of the sample.
4. Compare the sample average with the population average.

### Question 03 – Systematic Sampling

1. Select every 5th student from the dataset.
2. Display the selected records.
3. Find the total number of selected students.
4. Calculate the average exam score.
5. Compare it with the original dataset's average exam score.

### Question 04 – Stratified Sampling

Use the `gender` column.

1. Group students based on gender.
2. Perform stratified sampling by selecting 20% of students from each gender group.
3. Display the selected records.
4. Count the number of students selected from each gender.
5. Calculate the average exam score of the stratified sample.

### Question 05 – Cluster Sampling

Use the `academic_level` column.

1. Divide students into clusters based on academic level.
2. Display all available clusters.
3. Randomly select one academic-level cluster.
4. Display all students belonging to the selected cluster.
5. Calculate the average exam score of the selected cluster.

### Question 06 – Compare Sampling Techniques

1. Compare all four sampling techniques.
2. Calculate the sample size for each technique.
3. Compare the average exam scores.
4. Identify which sampling technique gives the closest average exam score to the population.

## Key Concepts Covered

- Population and Sample
- Dataset Exploration
- Simple Random Sampling
- Systematic Sampling
- Stratified Sampling
- Cluster Sampling
- GroupBy Operations
- Random Sampling
- Sample Size Calculation
- Population Mean
- Sample Mean
- Sampling Comparison
- Pandas DataFrame Operations
- Statistical Analysis

---

# Day 07 – Hypothesis Testing Using Python

## Overview

This section focuses on performing statistical hypothesis tests using Python. The exercises use the Iris dataset to understand correlation-based hypothesis testing and one-sample Z-testing.

## Files Included

| File | Description |
|---|---|
| `HypothesisTesting.ipynb` | Pearson correlation hypothesis testing using the Iris dataset |
| `HypothesisTesting1.ipynb` | One-sample Z-test using Iris petal length |
| `iris.csv` | Iris dataset used for correlation analysis |

## Questions and Tasks

### Question 01 – Pearson Correlation Hypothesis Test

Using the Iris dataset, analyze the relationship between `petal_length` and `petal_width`.

**Hypotheses:**

- **Null Hypothesis (H₀):** There is no significant correlation between petal length and petal width (ρ = 0).
- **Alternative Hypothesis (H₁):** There is a significant correlation between petal length and petal width (ρ ≠ 0).

**Tasks:**

- Load the Iris dataset from `iris.csv`.
- Analyze `petal_length` and `petal_width`.
- Visualize the relationship using a scatter plot.
- Calculate the Pearson correlation coefficient.
- Perform the Pearson correlation hypothesis test using `scipy.stats.pearsonr`.
- Display the correlation coefficient and p-value.
- Interpret the test result using a significance level of 0.05.

**Concepts:** Pearson Correlation, Hypothesis Testing, Null Hypothesis, Alternative Hypothesis, P-value, and Significance Level.

### Question 02 – One-Sample Z-Test

Perform a one-sample two-tailed Z-test to determine whether the mean petal length of the Iris dataset is equal to 3.5 cm.

**Hypotheses:**

- **Null Hypothesis (H₀):** The population mean petal length is equal to 3.5 cm (μ = 3.5).
- **Alternative Hypothesis (H₁):** The population mean petal length is not equal to 3.5 cm (μ ≠ 3.5).

**Tasks:**

- Load the Iris dataset using `sklearn.datasets.load_iris()`.
- Create a Pandas DataFrame using the dataset features.
- Select the `petal length (cm)` column.
- Perform a one-sample Z-test using `statsmodels.stats.weightstats.ztest`.
- Set the hypothesized population mean to 3.5.
- Display the Z-statistic and p-value.
- Apply the decision rule using a significance level of 0.05.

**Concepts:** One-Sample Z-Test, Two-Tailed Test, Population Mean, Z-Statistic, P-value, and Hypothesis Testing.

## Key Concepts Covered

- Statistical Hypothesis Testing
- Null Hypothesis (H₀)
- Alternative Hypothesis (H₁)
- Pearson Correlation Test
- One-Sample Z-Test
- Two-Tailed Test
- Correlation Coefficient
- Z-Statistic
- P-value
- Significance Level
- Decision Rule
- SciPy
- Statsmodels
- Iris Dataset

---

# Day 08 – Predictive Modelling Using Decision Tree Classifier

## Overview

This section introduces predictive modelling using a Decision Tree Classifier. A small bank customer dataset is used to predict whether a customer will subscribe to a term deposit based on selected customer attributes.

## Files Included

| File | Description |
|---|---|
| `Predictive Modelling.ipynb` | Decision Tree classification and prediction practice |

## Tasks Performed

### 1. Dataset Creation and Exploration

- Create a sample bank customer dataset using Pandas.
- Work with customer attributes such as age, job, balance, previous success, and subscription status.
- Explore the dataset.

### 2. Data Preprocessing

- Convert categorical variables using Pandas `get_dummies()`.
- Use `drop_first=True` during one-hot encoding.
- Generate a correlation matrix.
- Examine correlations with the subscription target.

### 3. Feature Engineering

- Create age groups using `pd.cut()`.
- Categorize customers into Young, Middle, and Senior groups.

### 4. Model Building

- Separate selected input features and the target variable.
- Split data into training and testing sets.
- Use stratified splitting.
- Train a `DecisionTreeClassifier`.
- Configure the model with `max_depth=3`.

### 5. Model Visualization and Interpretation

- Visualize the trained decision tree using `plot_tree()`.
- Extract decision rules using `export_text()`.

### 6. Prediction on New Customer Data

- Prepare a new customer record.
- Encode and align the input features.
- Predict the subscription result.
- Calculate prediction probabilities using `predict_proba()`.

## Key Concepts Covered

- Predictive Modelling
- Classification
- Decision Tree Classifier
- Feature Selection
- One-Hot Encoding
- Feature Engineering
- Training and Testing Data
- Stratified Train-Test Split
- Decision Tree Visualization
- Decision Rules
- Model Prediction
- Prediction Probability

---

# Day 09 – Additional Data Analysis and Lab Practice

**Status: Work in Progress**

## Overview

This section contains additional hands-on practice using the sales dataset and lab-style questions. The objective is to strengthen Python, Pandas, NumPy, statistical analysis, data preprocessing, and data visualization skills.

This section is still being developed. More exercises, questions, datasets, and code improvements will be added as practice continues.

## Files Included

| File | Description |
|---|---|
| `LabSamplePaper.ipynb` | Lab-style practice covering data analysis, statistics, probability, and data visualization |
| `Untitled4.ipynb` | Additional data analysis and statistical practice notebook |
| `k_circle_sales.csv` | Sales dataset used for data analysis and lab practice |

## Practice Covered So Far

### 1. Sales Dataset Exploration

- Load the sales dataset using Pandas.
- Display the first records.
- Explore the number of rows and columns.
- Inspect column names and data types.
- Generate descriptive statistics.
- Count categorical values.
- Find unique values in dataset columns.

### 2. Data Cleaning and Filtering

- Normalize inconsistent category labels.
- Replace inconsistent values in `Item_Fat_Content`.
- Filter Soft Drinks records.
- Calculate mean item weight.
- Filter records based on profit.
- Apply multiple conditions to create filtered DataFrames.

### 3. Measures of Dispersion

- Calculate Interquartile Range (IQR).
- Calculate percentiles.
- Calculate variance.
- Calculate standard deviation.
- Calculate coefficient of variation.

### 4. Skewness and Kurtosis

- Calculate skewness and kurtosis.
- Analyze numerical distributions.
- Examine distribution characteristics using statistical measures.

### 5. Normal and Skewed Distribution

- Generate 500 random values from a normal distribution.
- Use a mean of 50 and standard deviation of 5.
- Calculate mean, median, and mode.
- Plot histograms.
- Transform normally distributed data into skewed data.
- Compare normal and skewed distributions.

### 6. Missing Value Handling

- Identify missing values.
- Calculate the median of `Item_Weight`.
- Fill missing numerical values using the median.
- Handle missing categorical values.

### 7. Covariance and Correlation

- Calculate covariance between `Item_MRP` and `Item_Weight`.
- Calculate correlation between `Item_Outlet_Sales` and `Profit`.
- Visualize the relationship using a scatter plot.

### 8. DataFrame Filtering

- Filter records where item weight is greater than 15.
- Select records belonging to `Snack Foods`.
- Filter records based on `Outlet_Location_Type`.
- Combine multiple conditions using Boolean indexing.

### 9. Outlier Detection

- Calculate Q1, Q3, and IQR.
- Determine lower and upper boundaries.
- Identify outliers in `Item_MRP`.
- Visualize distributions using box plots.
- Compare mean values before and after filtering.

### 10. Conditional Probability Practice

- Filter the dataset to select Snack Foods.
- Count records belonging to Tier 3 outlets.
- Count records with Medium outlet size.
- Count records satisfying both conditions.
- Calculate conditional probability using the filtered dataset.

## Key Concepts Being Practiced

- Pandas DataFrame Operations
- NumPy
- Data Exploration
- Data Cleaning
- Missing Value Imputation
- Boolean Indexing
- Data Filtering
- Descriptive Statistics
- Mean, Median, and Mode
- Variance and Standard Deviation
- Percentiles and IQR
- Coefficient of Variation
- Skewness and Kurtosis
- Normal Distribution
- Skewed Distribution
- Covariance and Correlation
- Scatter Plot
- Histogram
- Box Plot
- Outlier Detection
- Conditional Probability

## Ongoing Work

- Complete the unfinished normal-distribution exercise.
- Fix incomplete and incorrect code cells.
- Continue practising questions using the sales dataset.
- Add exercises using other datasets.
- Improve code readability and organization.
- Validate notebook outputs and interpretations.
- Add more practical questions and visualizations.

**Note:** This section is not yet complete. The notebooks and exercises will be updated as additional practice is performed.

---

## How to Run

### 1. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn statsmodels jupyter
```

### 2. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 3. Open the Required Notebook

Navigate to the respective assignment folder and open the required `.ipynb` file.

### 4. Execute the Cells

Run the notebook cells sequentially.

Make sure the required CSV files are available in the correct working directory whenever applicable.

## Learning Outcomes

- Gained practical experience in Python programming.
- Understood ETL operations using Pandas and NumPy.
- Practiced data cleaning and preprocessing techniques.
- Learned to perform filtering, statistical analysis, and aggregation.
- Understood probability and conditional probability.
- Applied Bayes' Theorem to a medical testing scenario.
- Explored covariance and correlation between numerical variables.
- Learned to identify and handle outliers using the IQR method.
- Generated and analyzed normally distributed and skewed data.
- Performed normality testing and interpreted p-values.
- Practiced descriptive statistical analysis using real-world sales data.
- Calculated measures of dispersion, skewness, and kurtosis.
- Implemented simple random, systematic, stratified, and cluster sampling.
- Compared sample sizes and average examination scores.
- Practiced Pearson correlation hypothesis testing.
- Performed a one-sample Z-test using Python.
- Learned to formulate null and alternative hypotheses.
- Practiced predictive modelling using a Decision Tree Classifier.
- Explored feature encoding, feature engineering, and model prediction.
- Continued developing practical skills through lab-style data analysis exercises.

---

**Focus Areas:** Python | Pandas | NumPy | ETL | Data Cleaning | Probability | Conditional Probability | Bayes' Theorem | Covariance | Correlation | Outlier Detection | Normal Distribution | Descriptive Statistics | Skewness | Kurtosis | Sampling Techniques | Hypothesis Testing | Decision Tree | Classification | Data Visualization | Data Analytics