# 🚀 UPI Payment Failure Intelligence System

## 📌 Project Overview

This project analyzes real UPI transaction data to identify payment system instability, revenue leakage, and bank-level failure patterns using SQL Server and Power BI.

The objective was to design an operational monitoring system similar to what a fintech company would use to detect high-risk payment service providers (PSPs), time-based failure spikes, and revenue impact in real time.

This project simulates a production-grade payment intelligence dashboard.

---

## 🎯 Business Problem

Even a small percentage of payment failures can cause:

- Revenue leakage  
- Customer dissatisfaction  
- Loss of trust  
- Increased operational cost  

The goal was to:

- Quantify failure rate  
- Identify high-risk banks (PSPs)  
- Detect hourly instability  
- Measure financial impact  
- Build an executive monitoring dashboard  

---

## 📊 Dataset Description

The dataset contains 1,000 UPI transactions with the following fields:

- Transaction_ID  
- transaction_time  
- Sender_Name  
- Sender_UPI_ID  
- Receiver_Name  
- Receiver_UPI_ID  
- Amount_INR  
- status (SUCCESS / FAILED)

### 🔄 Derived Columns

- sender_bank (extracted from UPI ID)
- receiver_bank
- txn_hour
- txn_day
- failure_flag
- Amount Bucket (Low / Medium / High)

---

## 📈 Key KPIs Identified

| Metric | Value |
|--------|--------|
| Total Transactions | 1,000 |
| Failure Rate | 49.8% |
| Total Revenue Processed | ₹4,999,022 |
| Revenue Lost Due to Failures | ₹2,459,465 |

---

## 🔥 Key Insights

- Overall system failure rate observed at **49.8%**
- Low-value transactions (<₹1000) showed highest failure rate (53.5%)
- okaxis PSP experienced critical midnight instability (83.3% failure)
- oksbi and okicici showed high business-hour degradation
- Failure patterns indicate infrastructure-driven issues rather than amount-driven rejection

---

## 📊 Dashboard Features

### 🟢 Executive Command Center
- Total Transactions
- Failure Rate %
- Revenue Lost
- Dynamic Risk Alert System

### 🔵 Bank Intelligence
- Failure Rate by Bank
- Revenue Impact by Bank
- Bank-Hour Risk Heatmap

### 🟡 Time Intelligence
- Hourly Failure Trend
- Day-wise Instability Pattern
- Volume vs Failure Comparison

### 🔴 Risk Segmentation
- Amount Bucket Analysis
- Bank + Amount Risk Matrix

### 🔍 Drill-Through Investigation
- Bank-specific transaction deep dive
- Hour-level performance breakdown

---

## 🖥 Dashboard Screenshots

<img width="1223" height="689" alt="image" src="https://github.com/user-attachments/assets/47ca1265-2a84-4f5c-946d-dd89bed715ce" />
<img width="1218" height="685" alt="image" src="https://github.com/user-attachments/assets/a517f552-95d1-4d99-85cf-3b519b267686" />
<img width="1218" height="686" alt="image" src="https://github.com/user-attachments/assets/eb654643-68e1-4ae0-aeab-1e1b9ac169a5" />
<img width="1221" height="689" alt="image" src="https://github.com/user-attachments/assets/9e345b3b-954f-4407-8d8d-3f6298d08ed7" />
<img width="1221" height="684" alt="image" src="https://github.com/user-attachments/assets/53b5e788-20da-41ff-a769-654d16163341" />






## 🔗 Power BI Interactive Report

👉 **Live Dashboard Link:**  
https://app.powerbi.com/groups/me/reports/665d8cb9-b48b-4e82-9e5a-4e7adbe070bf/5ac2ab0749db7388154b?experience=power-bi

---

## 🛠 Tools & Technologies Used

- SQL Server  
- Power BI  
- DAX  
- Data Modeling  
- Business KPI Design  

---
## 💡 Business Recommendations

- Implement intelligent transaction routing during high-risk hours  
- Introduce automated alert trigger when failure rate exceeds 60%  
- Conduct SLA review with high-risk PSPs  
- Deploy real-time operational monitoring dashboard  

---

## 🚀 Impact Statement

Designed and deployed a SQL Server–Power BI payment monitoring system analyzing real UPI transactions; identified 49.8% failure rate causing ₹2.45M revenue impact and detected critical PSP-hour instability (83% midnight spike), enabling data-driven routing and escalation strategies.

---
