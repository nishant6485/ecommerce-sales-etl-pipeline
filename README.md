# E-Commerce Sales ETL Pipeline with FastAPI

## Overview

This project is built to process and analyze retail sales transaction data using an ETL (Extract, Transform, Load) pipeline. The pipeline extracts raw sales data from a CSV file, cleans and transforms it using Pandas, and stores the processed data into a MySQL database.

A FastAPI backend is also developed to provide REST APIs for retrieving customer summaries and product sales insights. This project demonstrates practical implementation of Python, SQL, ETL concepts, and API development.

---

## Features

- Reads retail transaction data from CSV files
- Cleans missing and duplicate records using Pandas
- Transforms raw sales data into structured format
- Stores processed data into MySQL database
- Generates customer and product summary tables
- Provides REST APIs using FastAPI
- Supports customer and product sales analysis

---

## Technologies Used

- Python
- Pandas
- MySQL
- FastAPI
- Uvicorn
- SQL
- VS Code

---

## Project Structure

```text
ecommerce-sales-etl-pipeline/
│
├── code/
│   ├── api/
│   │   ├── main.py
│   │   └── Fastapi.py
│   │
│   ├── etl/
│   │   ├── etl_pipeline.py
│   │   └── Online Retail 1.csv
│   │
│   └── sql/
│       └── queries.sql
│
├── docs/
├── README.md
└── .gitignore
```

---

## Setup Instructions

### 1. Prerequisites

Make sure the following software is installed on your system:

- Python 3.x
- MySQL Server
- MySQL Workbench
- VS Code (recommended)

---

### 2. Install Required Dependencies

Install the required Python libraries before running the project:

```bash
pip install pandas mysql-connector-python fastapi uvicorn
```

---

## MySQL Database Setup

### Create Database

Open MySQL Workbench and run:

```sql
CREATE DATABASE yourdatabase;
USE yourdatabase;
```

The ETL pipeline automatically creates the required transaction tables if they do not already exist.

---

## Running the ETL Pipeline

Move to the ETL folder:

```bash
cd code/etl
```

Run the ETL script:

```bash
python etl_pipeline.py
```

This will:

- Read the CSV dataset
- Clean and transform the data
- Create database tables
- Load processed records into MySQL

---

## Running the FastAPI Application

Move to the API folder:

```bash
cd code/api
```

Start the FastAPI server:

```bash
python Fastapi.py
```

or

```bash
uvicorn main:app --reload
```

---

## Access the API

After starting the server, open:

- Swagger UI  
  http://127.0.0.1:8000/docs

- ReDoc Documentation  
  http://127.0.0.1:8000/redoc

---

## Database Configuration

Modify the database credentials in the Python script if needed:

```python
DB_HOST = "127.0.0.1"
DB_USER = "your_username"
DB_PASSWORD = "your_password"
DB_NAME = "your_database_name"
```

---

# API Endpoints

## 1. Get Customer Summary

### Endpoint

```http
GET /customer_summary
```

### Query Parameter

| Parameter | Type | Description |
|----------|------|-------------|
| customer_id | int | Optional customer ID |

### Example Request

```http
GET http://127.0.0.1:8000/customer_summary?customer_id=17850
```

### Sample Response

```json
[
  {
    "CustomerID": 17850,
    "FirstPurchaseDate": "2010-12-01 08:26:00",
    "LastPurchaseDate": "2011-02-10 14:38:00",
    "TotalPurchases": 35,
    "TotalAmountSpent": 4996.37,
    "AverageOrderValue": 17.29
  }
]
```

---

## 2. Get Product Sales Overview

### Endpoint

```http
GET /product_sales
```

### Query Parameter

| Parameter | Type | Description |
|----------|------|-------------|
| product_code | string | Optional product stock code |

### Example Request

```http
GET http://127.0.0.1:8000/product_sales?product_code=71053
```

### Sample Response

```json
[
  {
    "StockCode": "71053",
    "TotalUnitsSold": 374,
    "TotalRevenue": 890.50,
    "AveragePrice": 3.25
  }
]
```

---

# Sample API Requests

## Retrieve All Customer Summaries

```http
GET http://127.0.0.1:8000/customer_summary
```

## Retrieve Specific Customer Data

```http
GET http://127.0.0.1:8000/customer_summary?customer_id=17850
```

## Retrieve All Product Sales Data

```http
GET http://127.0.0.1:8000/product_sales
```

## Retrieve Specific Product Sales Data

```http
GET http://127.0.0.1:8000/product_sales?product_code=71053
```

---

## Conclusion

This project demonstrates how ETL pipelines and REST APIs can be used together to process and analyze retail sales data efficiently. It helped in understanding data cleaning, database integration, SQL querying, and backend API development using FastAPI.