<img width="1407" height="750" alt="page2_silent_drains png" src="https://github.com/user-attachments/assets/4062530e-6275-4150-8cc5-a990fd0231fa" />
<img width="1452" height="745" alt="page1_overview png" src="https://github.com/user-attachments/assets/e9098138-c7ba-4c23-adaa-fa51a79e7b5e" />
# PhonePe UPI Personal Finance & Spending Analytics (Power BI)

An interactive two-page Power BI dashboard analyzing 13 months of personal PhonePe UPI transaction data (**Dec 2025 – Dec 2026**) to uncover spending trends, **Needs vs. Wants** allocation, and **"Silent Drains"** (small, frequent payments that quietly add up over time).

---

## Dashboard Previews

### 1. Executive Overview
![Executive Overview](images/page1_overview.png)
*Tracks headline KPIs, monthly spending trends, Needs vs. Wants split, and top spending categories with interactive slicers for Month and Budget Bucket.*

### 2. Silent Drains & Spending Behaviour
![Silent Drains](images/page2_silent_drains.png)
*Highlights small, frequent "silent drain" transactions, peak spending hours, day-of-week patterns, and weekday vs. weekend behaviour.*

---

## Key Insights (Dec 2025 – Dec 2026)
- **Total Spend:** ₹ 3.74 Lakhs (`₹ 373.74K`) across **412** transactions
- **Average Transaction Value:** ₹ 907.14
- **Needs vs. Wants Split:** **55.22%** Needs (`₹ 206.37K`) vs. **44.78%** Wants (`₹ 167.37K`)
- **Silent Drains:** **₹ 21.33K** leaked across **305** small, frequent transactions (**74.03%** of total transaction count), led by *Personal / Local Merchant*, *Personal Transfer (Frequent)*, and *Fuel*
- **Weekday vs. Weekend:** **68.82%** of spend (`₹ 257.20K`) occurred on weekdays vs. **31.18%** (`₹ 116.54K`) on weekends
- **Peak Activity:** Spending peaked on **Sundays**, **Tuesdays**, and **Mondays**, while transaction volume spiked between **3 PM – 5 PM** and around **8 PM**
- **Monthly Peak:** Highest overall spending occurred in **September 2026** (over `₹ 1L`)

---

## Tools & Skills Used
- **Power BI Desktop:** Data modeling, interactive dashboards, dynamic cross-filtering, and custom JSON theme styling
- **DAX (Data Analysis Expressions):** Dedicated `_Measures` table with 7 custom measures (`Total Spend`, `Total Transactions`, `Avg Transaction Value`, `Silent Drain Spend`, `Silent Drain Count`, `Silent Drain % of Txns`, and `Total Inflow`)
- **Data Cleaning & Feature Engineering:** Categorization (`Category`, `Budget_Bucket`), time-based columns (`Year_Month`, `Day_of_Week`, `Hour`, `Is_Weekend`), and silent drain flagging

---

## Repository Structure
```text
├── PhonePe_UPI_Analytics.pbix          # Power BI Desktop dashboard file
├── Cleaned_PhonePe_PowerBI.csv         # Anonymized transaction dataset
├── PhonePe_Clean_Light_Executive.json  # Custom Power BI theme file
├── images/
│   ├── page1_overview.png
│   └── page2_silent_drains.png
└── README.md
