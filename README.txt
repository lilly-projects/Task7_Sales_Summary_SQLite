# 🧮 TASK 7 - Basic Sales Summary using SQLite & Python

##  Objective
The goal of this task is to use **SQL inside Python to extract simple sales information — such as total quantity sold and total revenue — from a small SQLite database, and visualize the results using a bar chart.

---

##  Tools & Libraries
- Python 3
- SQLite3 (built-in with Python)
- Pandas – for data handling
- Matplotlib – for visualization
- Google Colab – for running the notebook

---

##  Dataset
A small SQLite table named `sales` is created in memory with the following columns:
- `product` — name of the product  
- `quantity` — number of units sold  
- `price` — price per unit  

(e.g., Apple, Banana, Orange).

---

##  Steps Performed
1. Database Creation:  
   Created an in-memory SQLite database and a `sales` table with sample sales data.

2. SQL Query Execution: 
   Ran a SQL query to calculate:
   - Total quantity sold per product  
   - Total revenue per product (`SUM(quantity * price)`)

3. Data Visualization: 
   Displayed the summarized data using a simple **bar chart** (Revenue by Product).

4. Result Display:
   Printed the aggregated table and showed a clean bar chart.

---

##  Example Output
| Product | Total Quantity | Total Revenue |
|----------|----------------|---------------|
| Apple    | 15             | 18.0          |
| Banana   | 30             | 24.0          |
| Orange   | 23             | 23.0          |

A bar chart titled **“Revenue by Product”** is also displayed below the output.

---

##  Files Included
- `Task7_Sales_Summary.ipynb` → Colab notebook containing the full code  
- `README.md` → This documentation file

---

##  Learning Outcome
- Learned how to integrate **SQLite with Python**  
- Practiced using **SQL queries inside Pandas**  
- Gained experience in **data aggregation** and **visualization with Matplotlib**

---

##
Name: Lilly Pushpam A
Role: Data Analyst Intern  
Project: Internship Task 7 - Basic Sales Summary  
Date: October 2025  
