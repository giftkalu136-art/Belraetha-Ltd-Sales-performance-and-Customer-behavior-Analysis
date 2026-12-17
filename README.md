# Belraetha Ltd: Sales Performance & Customer Behavior Analysis

## 📋 Project Overview

This repository contains a SQL Server analysis of historical order data for **Belraetha Ltd**. Management wanted a clearer picture of sales performance, customer behavior, product profitability and regional performance, so that growth opportunities and margin problems could be identified.

* **Objective:** Use SQL to answer key business questions and give data-backed recommendations.
* **Dataset:** `Orders.csv`, a transactional table with orders, customers, products, sales, profit, shipping and geography (order dates 2014-2017).
* **Key Focus Areas:** Overall performance, regional sales, category and sub-category profitability, customer segments and high-value orders.
* **Prepared by:** Oji Gift Kalu Oka, Data Analytics (report dated 4 November 2026).

---

## 🛠️ Tools & Technologies

* **Database Engine:** Microsoft SQL Server
* **SQL Features Used:** `SELECT`, `FROM`, `WHERE`, `GROUP BY`, `ORDER BY`, `HAVING`, `SUM()`, `AVG()`, `TOP`
* **Visualization:** Query output screenshots
* **Version Control:** Git & GitHub

---

## 🧹 Data Preparation

`Orders.csv` was inspected and imported into SQL Server with appropriate data types for each column. Validation found the columns accurate, complete and unique, so no further cleaning was needed.

---

## 🔍 SQL Analysis & Key Findings

### Question 1: Data Overview

Retrieve the first 10 records to understand the structure of the table.

```sql
SELECT TOP 10 *
FROM orders;
```

#### Visualization & Findings:

The table links order logistics, customer profiles, geography and financial metrics, and the query ran with no errors.

![Question 01](images/01_question.png)

---

### Question 2: Overall Business Performance

Calculate total sales and total profit across the whole table.

```sql
SELECT SUM(sales) AS total_sales
FROM orders;

SELECT SUM(profit) AS total_profit
FROM orders;
```

#### Visualization & Findings:

| Metric | Value |
|---|---|
| Total sales | $2,297,201.07 |
| Total profit | $286,397.79 |

That is an overall profit margin of about **12.5%**.

![Question 02](images/02_question.png)

---

### Question 3: Regional Performance

Determine which region generates the highest total sales.

```sql
SELECT TOP 1
    region,
    SUM(sales) AS total_sales
FROM orders
GROUP BY region
ORDER BY total_sales DESC;
```

#### Visualization & Findings:

The screenshot returned **South** with $391,721.90. ⚠️ The query in the screenshot sorts `ORDER BY total_sales` **without `DESC`**, so `TOP 1` returns the *lowest* region, not the highest. The query above adds `DESC`. Re-run it to confirm the top region before using this result.

![Question 03](images/03_question.png)

---

### Question 4: Product Category Performance

Calculate total sales and total profit for each category.

```sql
SELECT
    category,
    SUM(sales)  AS total_sales,
    SUM(profit) AS total_profit
FROM orders
GROUP BY category
ORDER BY total_sales DESC;
```

#### Visualization & Findings:

| Category | Total Sales | Total Profit | Margin |
|---|---|---|---|
| Technology | $836,154.10 | $145,455.66 | 17.4% |
| Furniture | $741,999.98 | $18,451.25 | **2.5%** |
| Office Supplies | $719,046.99 | $122,490.88 | 17.0% |

Furniture is the second-largest category by sales but earns by far the lowest profit.

![Question 04](images/04_question.png)

---

### Question 5: Customer Segment Analysis

Determine the average sales per order for each customer segment.

```sql
SELECT
    segment,
    AVG(sales) AS avg_sales
FROM orders
GROUP BY segment
ORDER BY avg_sales DESC;
```

#### Visualization & Findings:

| Segment | Average Sales |
|---|---|
| Home Office | $240.97 |
| Corporate | $233.82 |
| Consumer | $223.73 |

The query averages `sales` over rows, and the table appears to hold one row per order line. The figures are therefore the average per line item, not per whole order.

![Question 05](images/05_question.png)

---

### Question 6: High-Value Orders

Identify all orders with sales greater than $1,000.

```sql
SELECT *
FROM orders
WHERE sales > 1000
ORDER BY sales DESC;
```

#### Visualization & Findings:

**468 rows** have sales above $1,000.

![Question 06](images/06_question.png)

---

### Question 7: Product Profitability

Identify the top 5 most profitable product sub-categories.

```sql
SELECT TOP 5
    sub_category,
    SUM(profit) AS total_profit
FROM orders
GROUP BY sub_category
ORDER BY total_profit DESC;
```

#### Visualization & Findings:

| Rank | Sub-Category | Total Profit |
|---|---|---|
| 1 | Copiers | $55,617.90 |
| 2 | Phones | $44,516.25 |
| 3 | Accessories | $41,936.78 |
| 4 | Paper | $34,053.34 |
| 5 | Binders | $30,221.64 |

The original screenshot had no `TOP 5`, so it returned all 17 sub-categories. The query above adds it.

![Question 07](images/07_question.png)

---

### Question 8: Profitability Threshold

Determine which categories generated more than $10,000 in total profit.

```sql
SELECT
    category,
    SUM(profit) AS total_profit
FROM orders
GROUP BY category
HAVING SUM(profit) > 10000
ORDER BY total_profit DESC;
```

#### Visualization & Findings:

All three categories pass the threshold: Technology ($145,455.66), Office Supplies ($122,490.88) and Furniture ($18,451.25).

![Question 08](images/08_question.png)

---

## 💡 Recommendations

### Business actions

1. **Target Home Office buyers.** They have the highest average sales per line, so offer bundles, bulk pricing and dedicated account management.
2. **Back Technology.** It is the most profitable category, led by Copiers, Phones and Accessories. Focus marketing there and secure priority supplier inventory.
3. **Fix Furniture margins.** Sales are high but the margin is only about 2.5%. Audit freight and logistics costs, vendor pricing and discount thresholds.

### SQL improvements

1. **Use `TOP 5` (SQL Server) or `LIMIT 5` (PostgreSQL/MySQL)** for top-N queries.
2. **Keep names consistent.** Column capitalization and aliases varied between queries (e.g. `Category` vs `category`).
3. **Check sort direction** on any `TOP 1` query (see Question 3).

---

## 🚀 How to Run the Queries

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```

2. Import `Orders.csv` into SQL Server as a table named `orders`, with the column types set appropriately.

3. Open `analysis.sql` in SQL Server Management Studio and run the queries in order.

---

## 📂 Repository Structure

```text
├── images/
│   ├── 01_question.png
│   ├── 02_question.png
│   ├── 03_question.png
│   ├── 04_question.png
│   ├── 05_question.png
│   ├── 06_question.png
│   ├── 07_question.png
│   └── 08_question.png
├── Orders.csv
├── analysis.sql
└── README.md
```
