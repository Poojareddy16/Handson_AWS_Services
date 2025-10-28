
# 🧾 ITCS 6190/8190 – AWS Core Services Hands-On (L11)



## 🪣 Overview

This hands-on exercise demonstrates the use of **AWS Core Services** — **S3**, **Glue**, **Athena**, and **CloudWatch** — to query and analyze a dataset stored in Amazon S3.  
The dataset used (`Amazon Sale Report.csv`) contains information such as order IDs, categories, fulfillment channels, states, and sales amounts.

---

## ⚙️ Workflow Steps

1. Created an **S3 bucket** to upload the dataset (`Amazon Sale Report.csv`).  
2. Configured an **IAM Role** with access to **S3**, **Glue**, and **Athena**.  
3. Created a **Glue Crawler** to detect schema and store metadata in the **AWS Data Catalog**.  
4. Verified crawler output in the **output_db** database (table: `raw`).  
5. Used **Athena** to query the dataset and perform analysis.  
6. Monitored progress using **CloudWatch Logs**.

---

## 🧩 Database and Table

- **Database:** `output_db`  
- **Table:** `raw`  
- **Source:** Crawled from `Amazon Sale Report.csv` in S3  

---
## 📸 AWS Service Screenshots

### 🪣 **AWS S3 Bucket**
<img width="959" height="479" alt="AWS_S3" src="https://github.com/user-attachments/assets/8c2c5898-2507-4c04-b93d-460ea923e10f" />

---

### 🧠 **AWS Glue Crawler**
<img width="947" height="463" alt="AWSglue_crawlers" src="https://github.com/user-attachments/assets/c7b26750-49a1-4df2-a9d8-7c2be7898124" />

---

### 🔐 **AWS IAM Role**
<img width="955" height="503" alt="AWS_IAM" src="https://github.com/user-attachments/assets/d4cac832-b890-4961-9e28-09990b7f085c" />

---

### 📊 **Amazon CloudWatch**
<img width="959" height="502" alt="cloudwatch" src="https://github.com/user-attachments/assets/75f361b9-e76b-43f4-994e-530ee72bfe14" />

---

## 🧠 Queries Executed in Athena (LIMIT 10 applied to all)


### 1️⃣ Cumulative Sales Over Time for 2022
```sql
SELECT 
    date,
    SUM(CAST(amount AS double)) OVER (ORDER BY date_parse(date, '%m-%d-%y') ROWS UNBOUNDED PRECEDING) AS cumulative_sales
FROM "output_db"."raw"
WHERE year(date_parse(date, '%m-%d-%y')) = 2022
ORDER BY date_parse(date, '%m-%d-%y')
LIMIT 10;
```

**Output**

<img width="796" height="406" alt="Q1" src="https://github.com/user-attachments/assets/775f253a-0956-4cd5-b7f0-1fd9e62c0891" />

---
### 2️⃣ Geographic “Hotspot” Analysis for Unprofitable Products
```sql
SELECT 
    "ship-state" AS state,
    SUM(CAST(amount AS double)) AS total_negative_sales
FROM "output_db"."raw"
WHERE CAST(amount AS double) < 0
GROUP BY "ship-state"
ORDER BY total_negative_sales ASC
LIMIT 10;

```

**Output**

<img width="671" height="346" alt="Q2_out" src="https://github.com/user-attachments/assets/d27652cd-e3ff-40d8-aa4b-d51bcb55fff4" />

---

### 3️⃣ Impact of Discounts on Profitability by Sub-Category

```bash
SELECT 
    category,
    ROUND(AVG(CAST(amount AS double)), 2) AS avg_sales_amount,
    COUNT(*) AS total_orders
FROM "output_db"."raw"
GROUP BY category
ORDER BY avg_sales_amount DESC
LIMIT 10;

```

**Output**

<img width="689" height="365" alt="Q3_output" src="https://github.com/user-attachments/assets/15d59e26-2f55-4e93-ac77-b6a0df649dda" />

---

### 4️⃣ Top 3 Most Profitable (Best-Selling) Products Within Each Category

```bash
WITH ranked_products AS (
    SELECT 
        category,
        style AS product_name,
        SUM(CAST(amount AS double)) AS total_sales,
        RANK() OVER (PARTITION BY category ORDER BY SUM(CAST(amount AS double)) DESC) AS rank_within_category
    FROM "output_db"."raw"
    GROUP BY category, style
)
SELECT 
    category,
    product_name,
    total_sales,
    rank_within_category
FROM ranked_products
WHERE rank_within_category <= 3
ORDER BY category, rank_within_category
LIMIT 10;
```
**Output**

<img width="663" height="323" alt="Q4_out" src="https://github.com/user-attachments/assets/a65261cd-d32e-4957-a56f-77ef4aa3af34" />

---

### 5️⃣ Monthly Sales Growth Analysis

```bash
WITH monthly_stats AS (
    SELECT 
        date_format(date_parse(date, '%m-%d-%y'), '%Y-%m') AS month,
        SUM(CAST(amount AS double)) AS total_sales
    FROM "output_db"."raw"
    GROUP BY date_format(date_parse(date, '%m-%d-%y'), '%Y-%m')
)
SELECT 
    month,
    total_sales,
    ROUND(
        (total_sales - LAG(total_sales) OVER (ORDER BY month)) 
        / NULLIF(LAG(total_sales) OVER (ORDER BY month), 0) * 100, 2
    ) AS sales_growth_percent
FROM monthly_stats
LIMIT 10;

```
**Output**
<img width="676" height="258" alt="Q5_output" src="https://github.com/user-attachments/assets/5d0db960-a55f-4cd5-92a2-bc2a45bb111d" />

---
