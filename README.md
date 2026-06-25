# 🛒 E-Commerce Sales Analysis using Python & SQL

A comprehensive Data Analytics project that analyzes an E-Commerce dataset using **Python**, **MySQL**, **Pandas**, and **Data Visualization** libraries to extract valuable business insights and support data-driven decision making.

---

# Table of Contents

* Project Overview
* Problem Statement
* Features
* Dataset
* Technologies Used
* Project Workflow
* SQL Analysis
* Visualizations
* Key Insights
* Project Structure
* Installation
* Usage
* Future Enhancements
* Author

---

# Project Overview

E-commerce businesses generate massive amounts of transactional data every day. Analyzing this data helps organizations understand customer behavior, sales performance, product demand, and regional trends.

This project combines **SQL** for querying data and **Python** for data processing and visualization. Various business questions are solved using SQL queries, and the results are presented through charts and graphs for better understanding.

---

# Problem Statement

Business managers need meaningful insights from raw transactional data to make informed decisions.

The objectives of this project are to:

* Analyze customer purchasing behavior.
* Identify top-performing products and categories.
* Measure monthly sales performance.
* Understand payment methods and customer distribution.
* Generate business insights using SQL and Python.
* Visualize trends using graphs and charts.

---

# Features

* SQL-based Business Analysis
* Python Data Processing
* MySQL Database Integration
* Data Visualization
* Sales Analysis
* Customer Analysis
* Payment Analysis
* Category-wise Revenue Analysis
* Monthly Order Trends
* State-wise Customer Distribution

---

# Dataset

The project uses a real-world E-Commerce dataset containing customer, order, payment, seller, and product information.

### Dataset Files

```text
Dataset/
│
├── customers.csv
├── orders.csv
├── order_items.csv
├── payments.csv
├── products.csv
├── sellers.csv
└── geolocation.csv
```

### Dataset Includes

* Customer Information
* Product Details
* Orders
* Payments
* Sellers
* Geographical Information

---

# Technologies Used

| Technology       | Purpose                   |
| ---------------- | ------------------------- |
| Python           | Programming Language      |
| MySQL            | Database Management       |
| SQL              | Data Analysis Queries     |
| Pandas           | Data Cleaning & Analysis  |
| NumPy            | Numerical Computation     |
| Matplotlib       | Data Visualization        |
| Seaborn          | Statistical Visualization |
| Jupyter Notebook | Development Environment   |

---

# Project Workflow

### Step 1 — Import Dataset

* Load CSV files
* Import data into MySQL database

### Step 2 — Database Connection

* Connect Python with MySQL
* Execute SQL queries

### Step 3 — Data Analysis

Analyze business questions such as:

* Unique customer cities
* Orders placed in different years
* Total sales by category
* Customer distribution by state
* Monthly order trends
* Payment installment analysis
* Revenue generation
* Customer purchasing behavior

### Step 4 — Data Visualization

Generate charts using:

* Bar Charts
* Line Charts
* Count Plots
* Category Comparisons

### Step 5 — Business Insights

Interpret SQL query results to identify trends and support business decisions.

---

# SQL Analysis Performed

Some of the SQL queries included in this project:

* List all unique customer cities.
* Count total orders placed in 2017.
* Calculate total sales for each product category.
* Find the percentage of installment payments.
* Count customers in each state.
* Analyze monthly order trends.
* Identify top-selling product categories.
* Generate revenue-based business insights.

---

# Visualizations

The project includes visualizations such as:

* Customer Distribution by State
* Monthly Order Trends
* Category-wise Sales
* Revenue Analysis
* Order Statistics
* Payment Analysis

---

# Key Insights

* Customer distribution varies significantly across different states.
* Certain product categories generate the highest revenue.
* Monthly sales trends help identify seasonal demand.
* Installment payments are commonly used by customers.
* SQL queries combined with Python provide powerful business intelligence.
* Data visualization makes business trends easier to understand.

---

# Project Structure

```text
Ecommerce-Sales-Analysis/
│
├── Dataset/
│   ├── customers.csv
│   ├── orders.csv
│   ├── products.csv
│   ├── payments.csv
│   ├── sellers.csv
│   ├── order_items.csv
│   └── geolocation.csv
│
├── python+sql.ipynb
├── README.md
└── requirements.txt
```

---

# Installation

### Clone Repository

```bash
git clone https://github.com/your-username/Ecommerce-Sales-Analysis.git
```

### Move to Project Folder

```bash
cd Ecommerce-Sales-Analysis
```

### Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn mysql-connector-python jupyter
```

---

# Usage

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```text
python+sql.ipynb
```

Run all notebook cells sequentially to:

* Import data into MySQL
* Execute SQL queries
* Analyze sales data
* Generate visualizations
* Extract business insights

---

# Future Enhancements

* Interactive Power BI Dashboard
* Tableau Dashboard
* Sales Forecasting using Machine Learning
* Customer Segmentation
* Recommendation System
* Web Dashboard using Streamlit
* Automated Report Generation

---

# Author

**Arif Ansari**

B.Tech – Artificial Intelligence & Machine Learning (AIML)

2026 Passout

Department of Artificial Intelligence and Machine Learning
