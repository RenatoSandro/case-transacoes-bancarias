# Customer Transaction Analytics
### Data Engineering & Analytics Project | PySpark + Spark SQL

## 1. Project Overview

This project focuses on building a data processing pipeline using **Apache Spark (PySpark)** and **Spark SQL**, following the Medallion Architecture (Bronze, Silver, and Gold layers).

The main objective is to ingest customer and transaction data, perform data transformations, consolidate information, and generate business insights through SQL-based analytical queries.

The project also explores the use of Common Table Expressions (CTEs) to organize SQL queries and solve business-related questions.

## 2. Technologies Used

- **Python** – Programming language.
- **Apache PySpark** – Distributed data processing and transformation.
- **Spark SQL** – Data querying and analytical operations.
- **Parquet** – Data storage format.
- **Google Colab** – Development environment.
- **JSON / CSV** – Source data formats.

## 3. Data Architecture

The pipeline follows the Medallion Architecture, divided into three layers:

### Bronze Layer – Raw Data Ingestion

The Bronze layer is responsible for ingesting the original datasets without applying business transformations.

Source datasets:
- `customers_expanded.csv`
- `transactions_expanded.json`

Operations:
- Data ingestion using PySpark.
- Initial schema inspection.
- Storage in the Bronze catalog.
- Data persistence in Parquet format.

### Silver Layer – Data Cleaning and Transformation

The Silver layer focuses on improving data quality and preparing datasets for analytical consumption.

Customer transformations:
- Column renaming and standardization.
- Data type conversion.
- Null value handling for customer identifiers and names.
- Duplicate removal based on customer ID.
- Customer name cleaning.

Transaction transformations:
- Column renaming.
- Data type conversion.
- Safe casting using `try_cast`.
- Standardization of transaction amounts and dates.

Processed datasets are stored in Parquet format.

### Gold Layer – Data Integration

The Gold layer combines customer and transaction information into a consolidated analytical dataset.

Main operations:
- Joining customer and transaction datasets.
- Using `LEFT JOIN` based on `ID_Customer`.
- Creating a temporary SQL view for analytical queries.
- Persisting the consolidated dataset in Parquet format.

## 4. Business Questions and SQL Analytics

Four business questions were developed using Spark SQL and Common Table Expressions (CTEs).

### Analysis 1 – Financial Performance by State

**Business Question:**

What is the total financial transaction volume by state?

Metrics:
- Total approved transaction amount.
- Number of approved transactions.
- Average transaction amount.
- Financial performance by state.

SQL concepts:
`WITH`, `SUM()`, `COUNT()`, `AVG()`, `GROUP BY`, `WHERE` and `ORDER BY`.

### Analysis 2 – Monthly Financial Performance

**Business Question:**

What is the monthly financial performance of each state?

Metrics:
- State.
- Transaction year and month.
- Number of approved transactions.
- Total monthly transaction amount.

SQL concepts:
`WITH`, `DATE_FORMAT()`, `SUM()`, `COUNT()` and `GROUP BY`.

### Analysis 3 – Top 5 Customers

**Business Question:**

Who are the five customers with the highest approved transaction volume?

Metrics:
- Customer ID.
- Customer name.
- State.
- Number of transactions.
- Total transaction amount.
- Customer ranking.

SQL concepts:
`WITH`, `SUM()`, `COUNT()`, `RANK()` and `GROUP BY`.

### Analysis 4 – Last Transaction by Customer

**Business Question:**

What was the last transaction performed by each customer?

Metrics:
- Customer ID.
- Customer name.
- State.
- Last transaction date.
- Transaction amount.
- Transaction ID.

SQL concepts:
`WITH`, `MAX()` and `GROUP BY`.

**Technical improvement identified:** The current implementation uses independent aggregation functions. A subsequent improvement is to use `ROW_NUMBER()` with `PARTITION BY` to retrieve all attributes from the same latest transaction.

## 5. Project Structure

```text
Customer-Transaction-Analytics/
│
├── Solution.ipynb
│
├── 0 Bronze/
│   ├── customers_expanded.csv
│   └── transactions_expanded.json
│
├── 0.1 Silver/
│   ├── customer/
│   └── transaction/
│
└── 0.2 Gold/
    └── customer/
```

The source datasets and generated Parquet folders are expected to be available in the configured Google Colab environment.

## 6. How to Run the Project

1. Open the notebook using Google Colab.
2. Upload the source CSV and JSON datasets.
3. Install PySpark:

```python
%pip install pyspark
```

4. Execute the notebook cells sequentially.
5. Review the Bronze, Silver, and Gold datasets.
6. Execute the four SQL analytical queries.

## 7. Skills Developed

This project demonstrates practical experience with:

- Data Engineering fundamentals.
- Medallion Architecture.
- ETL data processing.
- Data cleaning and standardization.
- Data integration using JOIN operations.
- SQL aggregations and CTEs.
- Analytical ranking functions.
- Business-oriented data analysis.
- Distributed data processing with PySpark.

## 8. Future Improvements

Potential improvements for future versions:

- Implement advanced data quality validation.
- Improve duplicate detection and handling.
- Preserve transaction timestamps.
- Implement window functions such as `ROW_NUMBER()` and `LAG()`.
- Add monthly financial growth calculations.
- Improve pipeline scalability and performance.
- Develop visual dashboards for business stakeholders.

## 9. Conclusion

This project represents a practical application of PySpark and Spark SQL in a structured data processing environment.

By combining data engineering techniques with business-oriented SQL analysis, the project aims to transform raw customer and transaction data into structured information that supports analytical decision-making.

---

**Project:** Customer Transaction Analytics  
**Main Technologies:** Python | PySpark | Spark SQL  
**Environment:** Google Colab
