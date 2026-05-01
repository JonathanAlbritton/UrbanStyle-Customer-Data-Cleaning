# UrbanStyle Customer Data Cleaning

This project focuses on cleaning and preparing customer data for a fictional retail company called **UrbanStyle** using Python and pandas. It demonstrates how to handle messy data and transform it into a clean, analysis-ready dataset.

---

## Project Overview

The program simulates a messy CSV dataset with common real-world data issues such as:
- Missing values
- Duplicate records
- Inconsistent formatting
- Incorrect data types

It then walks through a full data cleaning process, including:
- Fixing missing values
- Standardizing formats
- Converting data types
- Removing duplicates
- Creating new useful features
- Generating business insights

---

## Key Features

### Data Issues Handled
- Missing values in multiple columns (age, satisfaction, last purchase, etc.)
- Duplicate customer records
- Inconsistent date formats
- Currency symbols and commas in numeric fields
- Inconsistent text formatting (e.g., uppercase/lowercase names and categories)
- Unformatted phone numbers

---

### Data Cleaning Steps

#### 1. Data Exploration
- Loaded dataset using pandas
- Checked missing values and duplicates

#### 2. Handling Missing Values
- Filled missing satisfaction ratings using median
- Forward-filled missing purchase dates
- Replaced missing names, phone numbers, and loyalty status with defaults
- Filled missing age values with median

#### 3. Data Type Fixes
- Converted date columns to datetime format
- Cleaned and converted total_spent to numeric
- Ensured numeric columns are correctly formatted

#### 4. Text Standardization
- Converted names to proper case
- Standardized category names
- Set a consistent phone number format

#### 5. Duplicate Removal
- Identified and removed duplicate customer records

#### 6. Feature Engineering
- Days since last purchase
- Average purchase value
- Purchase frequency category (High, Medium, Low)

#### 7. Final Cleanup
- Renamed columns for readability
- Removed unnecessary columns
- Sorted data by total spending

---

## Technologies Used

- **Python**
- **pandas** – data cleaning and manipulation
- **numpy** – numerical support
- **datetime** – handling date values

---

## How to Run

### 1. Install Required Libraries
```bash
pip install pandas numpy
