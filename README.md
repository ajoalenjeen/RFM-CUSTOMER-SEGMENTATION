# RFM-Customer-Segmentation

## Project Overview
This project analyzes a real-world UK-based e-commerce dataset of 541,909 transactions using SQL to uncover revenue trends, customer retention patterns, and purchasing behavior. Data was imported into PostgreSQL, cleaned through a multi-step pipeline, and segmented using RFM (Recency, Frequency, Monetary) analysis across four business scenarios plus RFM segmentation. Results are visualized through an interactive Tableau Public dashboard.

## 📊 Business Objective
* How did revenue perform across 2011, and which products drive it?
* Why did revenue drop from June to July 2011, and was it broad or product-specific?
* Which products drive returns, and how big is the refund problem?
* How much of the business depends on returning customers vs first-time buyers?
* What share of customers come back to buy again?
* Which customer segments drive revenue, and who should retention efforts target?

## 🧱 Dataset Summary
**Source**: UCI Machine Learning Repository E-Commerce UK Dataset

**Link** : https://archive.ics.uci.edu/dataset/352/online+retail

**Records** : 500K+ transactions

**Fields** : InvoiceNo, Product Description, Quantity, UnitPrice, CustomerID, Country, InvoiceDate

## 🔧 Process Summary
### 1. Data Cleaning
* Filtered to Jan–Nov 2011 (removed Dec 2010 and the incomplete Dec 2011)
* Removed duplicate records using ROW_NUMBER() with composite key 
  (InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country)
* Removed rows with null or blank Description and CustomerID
* Standardized InvoiceDate to DATE format
* Removed non-product records (postage, bank charges, discounts, Amazon fees, 
  donations, manual adjustments, gift codes, etc.)

### 2. Exploratory Data Analysis (EDA)

#### Dataset Overview
* Checked total orders, unique customers, unique products, and transaction date range
* Dataset spans from 01/12/2010 to 09/12/2011

#### Data Quality Checks
* Identified null/blank values in Description and CustomerID columns
* Detected duplicate records using InvoiceNo + StockCode grouping
* Found rows with zero or negative quantities (returns/errors)
* Identified cancellation transactions (InvoiceNo starting with 'C')

#### Key Insights Explored
* Top 10 best-selling products by quantity sold
* Top countries by order count
* Cancellation volume and patterns

### 3. RFM Segmentation

#### RFM Base Metrics
* **Recency** — Days since last purchase (from max date in dataset)
* **Frequency** — Count of distinct invoices per customer
* **Monetary** — Total spend (quantity × unit price)

#### RFM Scoring (1–5 scale)
| Score | Recency (days) | Frequency (orders) | Monetary (£) |
|-------|----------------|-------------------|--------------|
| 5     | ≤ 20           | ≥ 12              | ≥ 2,500      |
| 4     | ≤ 40           | ≥ 7               | ≥ 1,500      |
| 3     | ≤ 80           | ≥ 4               | ≥ 1,000      |
| 2     | ≤ 150          | ≥ 2               | ≥ 500        |
| 1     | > 150          | 1                 | < 500        |

#### Customer Segments
| Segment              | Criteria                          |
|----------------------|-----------------------------------|
| Champions            | R ≥ 4, F ≥ 4, M ≥ 4              |
| Loyal Customers      | R ≥ 3, F ≥ 3, M ≥ 3              |
| New Customers        | R ≥ 4, F ≤ 2                      |
| Potential Loyalists  | R ≥ 3, F ≥ 3, M ≤ 2              |
| About to Sleep       | R = 3, F ≤ 1                      |
| Promising            | R = 3, F = 2, M ≥ 3              |
| Cooling Down         | R = 3, F = 2, M ≤ 2              |
| At Risk              | R = 2, F ≥ 3, M ≥ 3              |
| Need Attention       | R ≤ 2, F ≥ 2, M ≤ 2              |
| Hibernating          | R = 2, F ≤ 1                      |
| Big Spenders at Risk | R ≤ 2, F ≤ 2, M ≥ 3              |
| Cannot Lose Them     | R = 1, F ≥ 3, M ≥ 3              |
| Lost                 | R = 1, F ≤ 2, M ≤ 2              |
| Others               | Everything else                   |


## Key Findings
### 1. June → July revenue dip
* Net revenue fell 9.4% (£641.1K → £580.7K)
* Orders fell 7.8% (1,686 → 1,555) and customers 6.4% (1,049 → 982)
* Revenue is concentrated: the top 50 products (2% of the range) made 29% of July revenue
* August recovered to £613.0K, which points to a one-month dip rather than a sustained decline

### 2. Returns
* 2,950 cancelled invoices (7,495 lines) totalling £280K in refunds, a 3.7% return rate on gross sales
* One order dominates: a single customer bought and cancelled 74,215 Medium Ceramic Top Storage Jars on the same day (£77K). Excluding it, the return rate is 2.7%
* Other high-return products: Regency Cakestand 3 Tier, Fairy Cake Flannel, White Hanging Heart T-Light Holder

### 3. New vs returning customers
* Returning customers generate 76.1% of net revenue (£5.62M of £7.39M)
* Returning customers place ~5.4 orders each vs ~1.1 for first visits
* AOV is similar across both groups (£396 first visit vs £381 returning), so growth comes from repeat frequency, not bigger baskets

### 4. Repeat purchase rate
* 65.35% of customers (2,735 of 4,185) bought on 2+ separate days
* 1,450 customers (34.65%) bought only once: the largest retention opportunity

### 5. RFM segmentation

| Segment | Customers | % Customers | % Revenue |
|---|---:|---:|---:|
| Champions | 474 | 11.4% | 55.7% |
| Loyal Customers | 557 | 13.4% | 16.6% |
| New Customers | 933 | 22.4% | 8.0% |
| Big Spenders at Risk | 89 | 2.1% | 2.9% |
| Lost | 618 | 14.8% | 2.1% |

* **25% of customers (Champions + Loyal) drive 72% of revenue**
* Lost and About to Sleep make up 22.7% of customers but only 4.1% of revenue
* 17 "Cannot Lose Them" customers are high-frequency, high-spend buyers who have gone quiet: the priority win-back target
  
## Dashboard Overview [link](https://public.tableau.com/app/profile/ajo.jeen5964/viz/RetailAnalysisRFM/Overview?publish=yes)
<img src="https://github.com/ajoalenjeen/RFM-CUSTOMER-SEGMENTATION/blob/36c3c0ef3d1cfaa57b55908ce5445c2c5a8dcab1/Dashboard/Screenshot%202026-03-24%20034235.png?raw=true" width="800">


## Recommendations
* Protect the top 25%: loyalty perks and priority service for Champions and Loyal customers
* Convert first-time buyers: post-purchase follow-ups and second-order incentives for the 1,450 one-time buyers
* Win back high-value lapsed customers: targeted campaigns for Big Spenders at Risk and At Risk segments
* Track return rate per product, not raw return counts, and flag products above a set threshold
* Add bulk-order controls: a single 74K-unit order and cancellation shows the need for large-order validation


## 📈 Tools Used
 * PostgreSQL (pgAdmin 4)
 * CSV Import & Table Creation
 * SQL Views & Case Logic
 * Exported final table for Tableau dashboard

## 🧠 SQL - Key Skills Demonstrated
 * Data Cleaning (NULLs, Duplicates, Returns)
 * Exploratory Data Anlysis
 * Customer Segmentation via RFM
 * Business Logic Implementation
 * Preparation for Tableau Visualization
