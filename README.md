# 🛒 Zepto Data Analysis using PostgreSQL

## 📌 Project Overview
This project is a real-world data analysis case study based on an e-commerce inventory dataset inspired by Zepto. The objective of this project is to simulate how data analysts work with raw data to extract meaningful business insights using SQL.

## 🎯 Objectives
- Perform data exploration on e-commerce inventory data
- Clean and preprocess raw dataset
- Analyze pricing, discounts, and stock availability
- Generate business insights using SQL queries

## 🛠️ Tools Used
- PostgreSQL
- SQL

## 📁 Dataset Description
The dataset represents an e-commerce inventory system where each row corresponds to a unique product SKU.

### 🧾 Columns:
- sku_id – Unique product identifier
- name – Product name
- category – Product category (Fruits, Snacks, Beverages, etc.)
- mrp – Maximum Retail Price (₹)
- discountPercent – Discount percentage
- discountedSellingPrice – Final selling price (₹)
- availableQuantity – Stock available
- weightInGms – Product weight
- outOfStock – Stock availability (True/False)
- quantity – Units per package

## 🔧 Project Workflow

### 1. Database Creation
- Created structured table in PostgreSQL

### 2. Data Import
- Imported CSV dataset using pgAdmin
- Handled encoding issues (UTF-8 format)

### 3. Data Exploration
- Checked total records and sample data
- Identified null values
- Analyzed product categories
- Compared in-stock vs out-of-stock items
- Detected duplicate product entries (multiple SKUs)

### 4. Data Cleaning
- Removed invalid rows (zero pricing)
- Converted price from paise to rupees

### 5. 📊 Business Insights
- Top 10 products with highest discounts
- High-value products currently out of stock
- Revenue estimation by category
- Expensive products with low discounts
- Categories with highest average discounts
- Price per gram analysis for value products
- Product segmentation based on weight
- Total inventory weight by category

## 📷 Sample Output
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/14fffc55-b981-4cf4-a6c7-e5bd3d385f00" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/43e3b031-d4e4-4b16-b6e6-5135ebc58eb9" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f0ef6ca8-0b78-4510-8d0f-1ae8b03657a0" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8e38c5b5-12ca-4dc7-b925-506f108a4b4a" />

## 💡 Key Learnings
- Writing complex SQL queries using joins and aggregations
- Performing real-world data cleaning
- Extracting business insights from raw datasets
- Understanding e-commerce data structure

## 🚀 How to Use
1. Clone this repository
2. Open SQL file in PostgreSQL
3. Create database and run queries
4. Import dataset
5. Execute queries to reproduce analysis

## 👩‍💻 Author
**Tuba Mariyam Khateeb**

---

⭐ If you found this project useful, feel free to star the repository!
