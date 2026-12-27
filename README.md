# CDC-Diabetes-Health-Indicator: Exploratory Data Analysis

## Project Objective
To explore a dataset for identifying which health and demographic factors are associated with diabetes or prediabetes.

## Dataset
Diabetes-Health-Indicator (Kaggle) taken from BRFSS 2015 Health Indicators survey. The dataset has: -
*	70692 rows and 22 columns
*	No missing values
*	1635 duplicate values
*	Duplicate records removed 
*	69057 rows left after duplicates removal
*	Age is coded in 13 groups: 1=18-24, then five-year bands from 2=25-29 up to 12=75-79 and 13=80 or older

## Analysis
1.	Loaded and uploaded the data
2.	Checked for the missing values
3.	Selected 16 columns for further analysis
4.	Visualised BMI, Age, Smoking
5.	Studied correlations with diabetes

## Key Findings
*	BMI is right skewed 
*	Age groups 9 to 11 (60 to 74 years) contain the most respondents with diabetes
*	Among the variables compared, high BP has the strongest correlation with diabetes followed by high cholesterol, age and poor physical health
*	Smokers report more days of poor physical health than non-smokers
*	Average BMI for men and women is similar, with many outliers.

## Tools used
Python, Pandas, Seaborn, Matplotlib, Jupyter Notebook

## Limitations
*	The data is balanced so the share of diabetes cases here do not reflect how common it is in the population
*	Correlation does not causation

•	The data is balanced so the share of diabetes cases here do not reflect how common it is in the population
•	Correlation does not causation
