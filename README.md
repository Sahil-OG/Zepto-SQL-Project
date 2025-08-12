# 🛒 Zepto SQL Data Analysis Project

## 📌 Project Overview

This project simulates how data analysts in the **e-commerce/retail** industries work behind the scenes using SQL for:

* ✅ Setting up a **real-world messy inventory database**
* ✅ Performing **Exploratory Data Analysis (EDA)** on product categories, stock, and pricing issues
* ✅ Implementing **Data Cleaning** (handling nulls, invalid prices, unit conversions)
* ✅ Writing **business-driven SQL queries** to extract actionable insights like top deals, revenue potential, stock analysis, and more

---

## 📁 Dataset Overview

This dataset was originally sourced from **Kaggle** and scraped from **Zepto’s** product listings. It represents a realistic e-commerce inventory system.

Each row corresponds to a unique **SKU (Stock Keeping Unit)**. Multiple entries for the same product name exist due to variations in weight, size, discounts, and packaging — as seen in real catalogs.

### 🧾 Columns

| Column Name              | Description                                                |
| ------------------------ | ---------------------------------------------------------- |
| `sku_id`                 | Unique identifier (synthetic primary key)                  |
| `name`                   | Product name                                               |
| `category`               | Category like Fruits, Snacks, Beverages, etc.              |
| `mrp`                    | Maximum Retail Price (originally in paise, converted to ₹) |
| `discountPercent`        | Discount applied on MRP (%)                                |
| `discountedSellingPrice` | Final price after discount (also in ₹)                     |
| `availableQuantity`      | Inventory stock                                            |
| `weightInGms`            | Weight of product in grams                                 |
| `outOfStock`             | Boolean flag for stock availability                        |
| `quantity`               | Number of units per package (mixed types for loose goods)  |

---

## 🧰 Project Workflow

### 1. 📦 Database & Table Creation

```sql
CREATE TABLE zepto (
  sku_id SERIAL PRIMARY KEY,
  category VARCHAR(120),
  name VARCHAR(150) NOT NULL,
  mrp NUMERIC(8,2),
  discountPercent NUMERIC(5,2),
  availableQuantity INTEGER,
  discountedSellingPrice NUMERIC(8,2),
  weightInGms INTEGER,
  outOfStock BOOLEAN,
  quantity INTEGER
);
```

---

### 2. 📥 Data Import

Imported CSV using **pgAdmin** or the `\copy` method:

```bash
\copy zepto(category, name, mrp, discountPercent, availableQuantity,
            discountedSellingPrice, weightInGms, outOfStock, quantity)
FROM 'data/zepto_v2.csv'
WITH (FORMAT csv, HEADER true, DELIMITER ',', QUOTE '"', ENCODING 'UTF8');
```

✅ **Note**: UTF-8 encoding errors were fixed by saving the CSV file using "CSV UTF-8" format.

---

### 3. 🔍 Data Exploration

* Counted total records
* Sampled data to understand structure
* Checked for **null values**
* Listed **distinct categories**
* Compared **in-stock vs out-of-stock** product counts
* Identified **duplicate product names** (same product, different packaging/SKUs)

---

### 4. 🧹 Data Cleaning

* Removed rows where `mrp = 0` or `discountedSellingPrice = 0`
* Converted `mrp` and `discountedSellingPrice` from **paise to ₹**

---

### 5. 📊 Business Insights via SQL

* 🔟 Top **best-value products** by discount %
* 📉 High-MRP products that are **out of stock**
* 💰 Estimated **potential revenue** by category
* 🧾 Expensive products (MRP > ₹500) with **minimal discount**
* 🏆 Top 5 **categories with highest average discounts**
* ⚖️ Calculated **price per gram** to identify best deals
* 🏷️ Categorized products by weight:

  * Low (0–250g)
  * Medium (251–750g)
  * Bulk (750g+)
* ⚖️ Total **inventory weight per category**

---

## 📌 Tools Used

* PostgreSQL / pgAdmin
* SQL (for analysis)
* Excel / Text editor (for encoding cleanup)
* Kaggle (for dataset)

---

## 🙌 Acknowledgements

Dataset originally scraped from **Zepto**
Hosted on **Kaggle**
Project inspired by real-world e-commerce analytics scenarios

---
