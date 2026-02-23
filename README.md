# 📊 Task 7 – Basic Sales Summary using SQLite in Python

## 🎯 Objective
To use SQL inside Python to extract basic sales information such as:
- Total quantity sold
- Total revenue
And visualize the results using a simple bar chart.

---

## 🛠 Tools Used
- Python
- SQLite (sqlite3)
- Pandas
- Matplotlib

---

## 📂 Database
Created a small SQLite database file:
sales_data.db

Table: sales
Columns:
- product (TEXT)
- quantity (INTEGER)
- price (REAL)

---

## 🧮 SQL Query Used

```sql
SELECT 
    product,
    SUM(quantity) AS total_qty,
    SUM(quantity * price) AS revenue
FROM sales
GROUP BY product;
