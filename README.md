# Bank_Loan_Applications_Analysis# Loan Application Data Analysis

This project performs data cleaning and exploratory data analysis (EDA) on a loan application dataset (`Nandini_Dhar_Roy.xlsx`) using Python in Google Colab.

## Dataset Overview
- **Original Shape:** 2,000 rows × 9 columns
- **Cleaned Shape:** 1,119 rows × 9 columns (after removing 100 duplicate rows and dropping rows with missing values)
- **Columns:** `Application_ID`, `Application_Month`, `Employment_Type`, `Branch_Zone`, `Loan_Type`, `Loan_Status`, `Loan_Amount`, `Applicant_Age`, `Credit_Score`

## Key Steps
1. **Data Inspection:** Loaded the Excel dataset using Pandas and inspected data types, summary info, missing values, and duplicate entries.
2. **Data Cleaning:** Removed duplicate records and dropped null values to prepare a clean dataset for visualisation.
3. **Data Visualisation:** Generated plots using Matplotlib and Seaborn to explore relationships across features:
   - **Strip Plot:** Applicant Age by Loan Status
   - **Scatter Plot:** Credit Score vs. Applicant Age
   - **Box Plot:** Loan Amount by Loan Type

## Technologies Used
- Python 3
- Pandas
- Matplotlib
- Seaborn
- Google Colab

## How to Run
1. Upload the Excel file (`Nandini_Dhar_Roy.xlsx`) to your Google Colab environment or update the file path in the first cell.
2. Run the notebook cells sequentially to reproduce the cleaning steps and visualisations.
```[cite: 1]
