# 🛒 E-commerce Sales & Customer Behaviour Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4c72b0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

An exploratory data analysis (EDA) project built with core Python data libraries to understand **sales trends, product performance, country-wise revenue and customer purchasing behaviour** in an online retail dataset.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Libraries Used](#-libraries-used)
- [Project Workflow](#-project-workflow)
- [Business Questions Answered](#-business-questions-answered)
- [Key Insights](#-key-insights)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [Limitations & Future Work](#-limitations--future-work)
- [Author](#-author)

---

## 📖 Project Overview

Online retailers generate huge amounts of transaction data. This project explores that data to answer practical business questions such as:

- When do sales peak?
- Which countries and products bring in the most revenue?
- Who are the highest-spending and most loyal customers?
- What is the average value of an order?

The analysis is done in a single Jupyter Notebook using **Pandas, NumPy, Matplotlib and Seaborn**.

---

## 📂 Dataset

**File:** `ecommerce_sales_csv.zip` (contains `ecommerce_sales.csv`)

| Property | Value |
|---|---|
| Rows | 541,909 |
| Columns | 8 |
| Date range | 01 Dec 2010 – 09 Dec 2011 |
| Unique invoices | 25,900 |
| Unique products (StockCode) | 4,070 |
| Unique customers | 4,372 |
| Countries | 38 |

**Column description**

| Column | Description |
|---|---|
| `InvoiceNo` | Unique invoice (order) number |
| `StockCode` | Product / item code |
| `Description` | Product name |
| `Quantity` | Number of units purchased per line item |
| `InvoiceDate` | Date and time of the transaction |
| `UnitPrice` | Price per unit |
| `CustomerID` | Unique customer identifier |
| `Country` | Country of the customer |

**Data quality notes**

- `CustomerID` – 135,080 missing values
- `Description` – 1,454 missing values
- 5,268 duplicate rows
- 10,624 rows with negative `Quantity` (returns / cancellations)

---

## 🧰 Libraries Used

| Library | Purpose |
|---|---|
| `pandas` | Data loading, cleaning, grouping and aggregation |
| `numpy` | Numerical operations |
| `matplotlib` | Plotting charts |
| `seaborn` | Statistical visualizations (histogram, heatmap) |

---

## 🔄 Project Workflow

1. **Import libraries and dataset**
2. **Initial exploration** – `head()`, `tail()`, `shape`, `info()`, `describe()`, `nunique()`
3. **Data quality checks** – missing values and duplicate rows
4. **Data type conversion**
   - `InvoiceDate` → `datetime`
   - `CustomerID` → `string`
   - `StockCode` → `string`
5. **Feature engineering** – `Year`, `Month` and `TotalSales = Quantity × UnitPrice`
6. **Analysis & visualization** – 15 business questions + correlation heatmap
7. **Conclusion**

---

## ❓ Business Questions Answered

1. What is the distribution of sales quantity?
2. Which year had the highest sales?
3. Which month had the highest sales?
4. Which country generated the highest revenue?
5. Which products sold the most?
6. Which products generated the highest revenue?
7. Which products sold the least?
8. Which country has the highest number of customers?
9. Which products are the most popular (by number of orders)?
10. What is the total revenue by month?
11. Which customers spent the most money?
12. What is the country-wise percentage of revenue?
13. What is the monthly sales trend?
14. Which customers purchase most frequently?
15. What is the Average Order Value (AOV)?

➕ Correlation analysis between `Quantity`, `UnitPrice` and `TotalSales`.

---

## 💡 Key Insights

- **Seasonality:** Sales rise strongly in the second half of the year, peaking in **November** (highest revenue and units sold), followed by December and October.
- **Country concentration:** The **United Kingdom** generates roughly **84%** of total revenue and has by far the largest customer base (3,950 customers). Netherlands, EIRE, Germany and France follow, each contributing about 2–3%.
- **Top products by units sold:** *World War 2 Gliders Asstd Designs*, *Jumbo Bag Red Retrospot* and *Assorted Colour Bird Ornament*.
- **Top products by revenue:** *Regency Cakestand 3 Tier*, *White Hanging Heart T-Light Holder*, *Party Bunting* and *Jumbo Bag Red Retrospot* (the `DOTCOM POSTAGE` entry also ranks high, as it is a service charge rather than a product).
- **Customer value:** A small group of customers contributes a very large share of revenue – the top customer alone spent about 279K.
- **Average Order Value (AOV):** approximately **376** per invoice.

> Figures above are computed directly from the dataset using the same logic as the notebook (without removing returns or duplicates).

---

## 🗂️ Project Structure

```
.
├── ecommerce_project.ipynb   # Main analysis notebook
├── ecommerce_sales_csv.zip   # Dataset (zipped CSV, ~7 MB)
└── README.md                 # Project documentation
```

---

## ▶️ How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/riteshnile28/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Install the required libraries**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. **Load the dataset** – the dataset is stored as a zip file. Pandas can read it directly, so you do **not** need to extract it. The notebook already loads it like this:
   ```python
   df = pd.read_csv('ecommerce_sales_csv.zip')
   ```

4. **Launch the notebook**
   ```bash
   jupyter notebook ecommerce_project.ipynb
   ```

---

## 🚧 Limitations & Future Work

- Returns/cancellations (negative quantities), duplicate rows and missing `CustomerID` values are **not removed** in the current analysis, so some totals include them.
- 2010 contains only December data, so the year-wise comparison is not like-for-like.
- Possible improvements:
  - Clean returns, duplicates and non-product items (e.g. postage)
  - RFM customer segmentation
  - Time-series forecasting of monthly revenue
  - Interactive dashboard (Power BI / Plotly / Streamlit)

---

## 👤 Author

**Ritesh Nile**

- GitHub: [@riteshnile28](https://github.com/riteshnile28)
- Email: riteshnile28@gmail.com
-  Linkedin: https://www.linkedin.com/in/ritesh-nile28/
- Location: Pune, Maharashtra, India

⭐ If you found this project useful, consider giving it a star!
