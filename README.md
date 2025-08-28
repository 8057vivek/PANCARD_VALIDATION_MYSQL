# PAN Number Validation Project (MySQL)

## 📌 Project Overview
This project demonstrates **data cleaning and validation of Permanent Account Numbers (PAN)** using MySQL.  
The objective is to ensure that each PAN number adheres to the official format and is categorised as either **Valid** or **Invalid**.

Dataset: `PAN Number Validation Dataset.xlsx`

---

## 🎯 Objectives
- Clean and preprocess raw PAN numbers
- Validate PAN numbers based on official format
- Categorize PAN numbers as **Valid** or **Invalid**
- Generate a summary report with totals

---

## 🛠 Data Cleaning and Preprocessing
1. **Identify and handle missing data**  
   - Remove or mark records where PAN number is `NULL` or empty  

2. **Check for duplicates**  
   - Ensure no PAN numbers are duplicated  
   - Remove duplicates if found  

3. **Handle leading/trailing spaces**  
   - Use `TRIM()` to clean unnecessary spaces  

4. **Correct letter case**  
   - Convert all PAN numbers to uppercase  

---

## 🛠 PAN Format Validation
A valid PAN number must satisfy these rules:

- Length must be **10 characters**  
- Format: `AAAAA1234A`  
  - First 5 characters → alphabets (A–Z)  
  - Next 4 characters → digits (0–9)  
  - Last character → alphabet (A–Z)  

### Additional Rules
- Adjacent characters (alphabets) **cannot be the same**  
  - Example: `AABCD1234E` ❌ Invalid  
- All 5 alphabets **cannot form a sequence**  
  - Example: `ABCDE1234F` ❌ Invalid  
- Adjacent digits **cannot be the same**  
  - Example: `ABCD11234G` ❌ Invalid  
- All 4 digits **cannot form a sequence**  
  - Example: `ABCD1234E` ❌ Invalid  

✅ Example of a valid PAN: `AHGVE1276F`

---

## 🛠 Categorisation
- **Valid PAN** → Matches all format rules  
- **Invalid PAN** → Does not match format / incomplete / contains invalid characters  

---

## 📊 Summary Report
The final report includes:
- Total records processed  
- Total valid PANs  
- Total invalid PANs  
- Total missing or incomplete PANs  

---

## ⚙️ Implementation
This project is implemented in **MySQL 8.0**, using:
- **Staging table** to load raw dataset  
- **SQL functions**:
  - `fn_check_adjacent_characters()` → checks if adjacent characters are repeated  
  - `fn_check_sequential_characters()` → checks for sequences in characters/digits  
- **Regex validation** for PAN pattern  
- **View (`vw_valid_invalid_pans`)** to categorize PAN numbers  
- **Final report query** to summarize results  

---

## 🚀 How to Run
```
Load dataset into staging table:

LOAD DATA INFILE 'C:/ProgramData/MySQL/MySQL Server 8.0/Uploads/PAN Number Validation Dataset.csv'
INTO TABLE stg_pan_number_dataset
FIELDS TERMINATED BY ','
LINES TERMINATED BY '
'
IGNORE 1 ROWS
(pan_number)
SET pan_number = NULLIF(pan_number, '');


Run validation queries and create functions.

Query the final summary report:

SELECT * FROM vw_valid_invalid_pans;

✅ Outcome

Cleaned dataset of PAN numbers

Automated validation for PAN format

Categorization of valid vs invalid PANs

Clear summary report for analysis

📂 Files in Repository

PAN_Number_Validation_Project_MySQL.sql → MySQL scripts

PAN_Number_Validation_Dataset.xlsx → Raw dataset

README.md → Documentation
```
