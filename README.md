📌 **Amazon Sales Data – Data Cleaning & Preprocessing**

This repository contains the Jupyter Notebook **Amazon Sales Data.ipynb**, where the raw Amazon sales dataset is cleaned and preprocessed according to standard Data Analyst practices.

The goal of this task is to transform messy, inconsistent data into a clean, structured, and analysis-ready dataset.

---

# 📂 **Project Overview**

The dataset contains information about Amazon products, including:

* Product ID
* Product Name
* Category
* Discounted Price
* Actual Price
* Discount Percentage
* Rating & Rating Count
* Product Links
* Image Links

The raw data includes missing values, text inconsistencies, unnecessary symbols (₹, commas, %), and unstructured categories.

---

# 🧹 **1. Data Cleaning Steps Performed**

### **1️⃣ Standardizing Column Names**

* Lowercased all column headers
* Replaced spaces and hyphens with underscores
* Ensured clean, uniform naming
  Example:
  `"Discounted Price"` → `"discounted_price"`

---

### **2️⃣ Missing Value Handling**

* Checked missing values using `.isnull().sum()`
* Forward-fill used where appropriate
* Text columns cleaned and empty values handled
* Missing numeric values handled using safe conversions

---

### **3️⃣ Removing Duplicate Rows**

* Duplicates detected using `.duplicated()`
* Removed using `.drop_duplicates()`

---

### **4️⃣ Cleaning & Converting Numeric Columns**

The dataset contained currency symbols, commas, and percentage signs.
These were converted to proper numeric format:

| Column              | Raw Value | Cleaned |
| ------------------- | --------- | ------- |
| discounted_price    | ₹399      | 399     |
| actual_price        | ₹1,099    | 1099    |
| discount_percentage | 64%       | 64      |
| rating_count        | 24,269    | 24269   |

Used safe numeric conversion via `pd.to_numeric(errors="coerce")`.

---

### **5️⃣ Text Data Standardization**

* Trimmed extra spaces
* Standardized formatting
* Cleaned product names, categories, and brand names
* Ensured all text fields are uniform and usable

---

### **6️⃣ Data Type Corrections**

* Converted numeric-like columns to `int` / `float`
* Attempted safe conversion for date-like columns
* Ensured dataset contains correct data types for analysis

---

### **7️⃣ Feature Refinements**

* Extracted top-level category from category strings
* Added clean derived columns where necessary
* Ensured dataset is structured for further analysis

---

# 📄 **2. Output**

The notebook produces:

### ✔ **Amazon_Sales_Cleaned.csv**

A fully cleaned dataset free of duplicates, missing values (appropriately handled), incorrect symbols, and inconsistent formatting.

---

# 🛠 **3. Technologies Used**

* Python
* Pandas
* NumPy
* Jupyter Notebook

---

# 🚀 **4. How to Use**

1. Install required libraries:

```bash
pip install pandas numpy jupyter
```

2. Open the notebook:

```bash
jupyter notebook
```

3. Run all cells in **Amazon Sales Data.ipynb**.

4. The cleaned dataset will be saved as:

```
Amazon_Sales_Cleaned.csv
```

---

# 🎯 **5. Summary**

This notebook successfully completes:

✔ Data Cleaning
✔ Missing Value Handling
✔ Text Formatting
✔ Numeric Conversion
✔ Duplicate Removal
✔ Dataset Standardization
