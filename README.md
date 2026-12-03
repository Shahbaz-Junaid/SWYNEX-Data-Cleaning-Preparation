# SWYNEX - Data Cleaning & Preparation

## Project Overview
This project focuses on inspecting, validating, and preparing the **Adidas US Sales Dataset** for data analysis using Python and Pandas.

The supplied Excel workbook contains sales information for Adidas products across US retailers, regions, states, and cities.

## Dataset Information
- **Source file:** `Adidas US Sales Datasets.xlsx`
- **Worksheet:** `Data Sales Adidas`
- **Rows:** 9,648
- **Columns:** 13

### Columns
- `Retailer`
- `Retailer ID`
- `Invoice Date`
- `Region`
- `State`
- `City`
- `Product`
- `Price per Unit`
- `Units Sold`
- `Total Sales`
- `Operating Profit`
- `Operating Margin`
- `Sales Method`

## Data Quality Checks

The original dataset was inspected for the following issues:

| Check | Result |
|---|---|
| Missing values | No missing values found in the 13 columns |
| Duplicate records | No exact duplicate rows found |
| Data types | Data types were appropriate for the fields |
| Inconsistent categorical values | No obvious capitalization or spelling inconsistencies found in the checked category fields |

### Data Types Found
- `Retailer`, `Region`, `State`, `City`, `Product`, `Sales Method`: text
- `Retailer ID`, `Units Sold`: integer
- `Invoice Date`: date/datetime
- `Price per Unit`, `Total Sales`, `Operating Profit`, `Operating Margin`: decimal/numeric

## Cleaning and Preparation Summary
The checks above did not identify missing values, exact duplicate rows, or obvious category-format inconsistencies. Therefore, no records were removed and no values were changed during this initial cleaning review.

The dataset should be saved as a separate cleaned file (for example, `cleaned_dataset.csv`) so the original workbook remains unchanged.

**Additional validation recommended:** review business rules for values such as `Units Sold = 0`, and verify sales/profit calculations against the dataset's business definitions before using the data for final reporting. A value should not be changed or removed without confirming that it is invalid.

## Tools Used
- Python
- Pandas
- Jupyter Notebook

## How to Reproduce the Checks
```python
import pandas as pd

# Load the Excel dataset
df = pd.read_excel("Adidas US Sales Datasets.xlsx",
                   sheet_name="Data Sales Adidas")

# Check dataset size
print(df.shape)

# Check missing values
print(df.isnull().sum())

# Check exact duplicate rows
print(df.duplicated().sum())

# Check data types
print(df.dtypes)

# Check unique category values
for column in ["Retailer", "Region", "State", "City", "Product", "Sales Method"]:
    print(column, sorted(df[column].dropna().unique()))
```

## Project Files
Suggested Google Drive folder structure:

```text
SWYNEX-Data-Cleaning-Preparation/
├── Adidas US Sales Datasets.xlsx
├── cleaned_dataset.csv
├── data_cleaning.ipynb
├── README.md
└── results_screenshot.png
```

Only include files that you have actually created. The cleaned CSV and notebook should be added after exporting the reviewed dataset and saving your analysis.

## Conclusion
The Adidas US Sales Dataset contains 9,648 rows and 13 columns. The initial quality checks found no missing values, no exact duplicate rows, and no obvious data-type or category-format problems. The dataset is ready for further exploratory data analysis, subject to the additional business-rule checks described above.

---
**Project:** SWYNEX Internship - Task 1  
**Task:** Data Cleaning & Preparation
