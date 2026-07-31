# 💜 PhonePe Transaction Analytics Dashboard

## Overview
An interactive Excel dashboard analyzing UPI/digital payment transaction data, inspired by
PhonePe's transaction ecosystem. Built on a self-generated synthetic dataset (1,000+ records)
to simulate real-world transaction patterns. The project covers end-to-end data cleaning —
handling mixed date formats, inconsistent currency text, missing values, and duplicate records —
followed by dashboard design using PivotTables, PivotCharts, and Slicers.

## Objective
To analyze digital transaction behavior and surface insights such as:
- Revenue and transaction volume trends over time
- Regional distribution of transactions (state and city level)
- Payment mode preferences
- Transaction type volume breakdown
- Transaction success/failure/pending rates

## Tools Used
- **Microsoft Excel** – Data cleaning, PivotTables, PivotCharts, Slicers, dashboard design
- **Power Query** – Standardizing mixed date formats and data type conversions
- **Excel Formulas** – Conditional columns, KPI calculations (Success Rate, Data Quality checks)

## Data Cleaning Process
- Standardized inconsistent date formats (YYYY-MM-DD, DD/MM/YYYY, DD Mon YYYY) using Power Query
- Removed the ₹ currency symbol from Amount and converted values to proper numeric type
- Trimmed whitespace and standardized casing in Sender, Receiver, and City fields
- Identified and handled missing values across key columns
- Removed duplicate transaction records
- Flagged and reviewed negative transaction amounts as data quality issues
- Created conditional/derived columns: Month, Weekday/Weekend, Transaction Size Bucket,
  Success Flag, and Data Issue Flag

## Key Insights
- **Tamil Nadu** leads all states in transaction count, followed by **Maharashtra** and
  **West Bengal**, while **Bihar**, **Delhi**, and **Gujarat** show the lowest activity
- **Villupuram** tops city-wise transaction count, followed by **Patna** and **Lucknow** —
  showing meaningful transaction activity concentrated in tier-2 cities, not just metros
- **UPI is the dominant payment mode**, well ahead of Wallet, Net Banking, and Debit Card
- **UPI Payment** and **P2P Transfer** are the highest-volume transaction types, while
  **Bill Payment** sees the lowest volume
- Monthly revenue is volatile, with a sharp peak around **June** and a dip around **August**,
  suggesting seasonal or event-driven transaction spikes
- The majority of transactions succeed on weekdays, with a visible but small share of
  failed/pending transactions — tracked as a transaction reliability metric

## Dashboard Preview
![Dashboard Screenshot](PhonePe_Dashboard.png)

## Dashboard Features
- KPI cards: Total Transaction Value, Total Transactions, Average Transaction Value
- Total Month Revenue trend (line chart)
- Cities by Transaction Count (bar chart)
- State by Transaction Count (bar chart)
- Payment Mode Distribution (bar chart)
- Volume by Transaction Type (bar chart)
- Status Breakdown — Success/Failed/Pending (pie chart, weekday vs weekend split)
- Transaction Type by Payment Mode (interactive tree map)
- Slicers/filters for City, Month, and Date (monthly, spanning 2023-2024)

## Files in This Repository
- `PhonePe-transaction-dashboard.xlsx` – Excel dashboard file
- `phonepe_transactions_cleaned.csv` – Cleaned dataset used for the dashboard
- `PhonePe_Dashboard.png` – Dashboard preview image

## How to View
Download the `.xlsx` file and open it in **Microsoft Excel** (2016 or later recommended) to
interact with the slicers, filters, and pivot-based visuals directly.

## Note on Data
This project uses a **self-generated synthetic dataset** created for learning and portfolio
purposes. It does not contain any real PhonePe transaction data or actual customer information.

## About Me
I'm currently training in Data Science & Analytics at Login360, building hands-on skills in
Python, SQL, Excel, and Power BI. This project reflects my growing focus on turning raw
transaction data into clear, actionable insights.

📩 Contact: javinashgeorge@gmail.com
🔗 [LinkedIn]: (https://www.linkedin.com/in/georgeavinash/)
