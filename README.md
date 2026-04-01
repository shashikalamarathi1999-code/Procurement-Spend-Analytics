# Procurement-Spend-Analytics
End-to-end procurement spend analytics using Excel, SQL Server and Power BI

## Project Overview
An end-to-end procurement spend analytics project analyzing 112,000+ 
purchase orders across 3,090 vendors to identify cost reduction 
opportunities and supply chain risks.

**Dataset:** Olist Brazilian E-Commerce Dataset (Kaggle)  
**Domain:** Supply Chain + Finance  
**Tools:** Microsoft Excel · SQL Server (SSMS) · Power BI  


## Business Problem
Companies lose millions through fragmented vendor bases, unmanaged 
tail spend, and lack of visibility into procurement patterns. 
This project answers 5 critical procurement questions:

1. Which categories drive the most spend?
2. How fragmented is our vendor base?
3. How much tail spend exists?
4. When does spend peak and dip?
5. Which cities concentrate our supplier risk?

## Key Findings
 # | Insight | Finding |
|---|---|---|
| 1 | Category concentration | Top 14 categories = 74% of total spend |
| 2 | Vendor fragmentation | 3,090 vendors · Top 10 = only 13% of spend |
| 3 | Tail spend problem | Avg order value ranges R$3.50 to R$6,729 |
| 4 | Seasonality + growth | Q4 peak · Clear year-on-year upward trend |
| 5 | Geographic concentration | São Paulo = 19.89% across 613 cities |

## Savings Opportunity Identified
**R$ 1.67M** consolidation saving identified by eliminating 
and consolidating tail spend vendors below R$500 total spend.



## Project Structure
```
Procurement-Spend-Analytics/
│
├── data/
│   └── Procurement_Spend_Analysis.csv                  # Cleaned master dataset
│
├── excel/
│   └── Procurement_Spend_Analysis.xlsx  # Pivot tables + analysis
│
├── sql/
│   ├── Query1_Category_Spend.sql
│   ├── Query2_Vendor_Concentration.sql
│   ├── Query3_Tail_Spend.sql
│   ├── Query4_Monthly_Trend.sql
│   └── Query5_City_Concentration.sql
│
├── powerbi/
│   └── Procurement_Dashboard.pbix  # 3 page Power BI dashboard
│
└── README.md

## Dashboard Preview
<img width="1149" height="640" alt="image" src="https://github.com/user-attachments/assets/63f913f1-0069-47b5-9541-06608c97edbb" />
<img width="1105" height="665" alt="image" src="https://github.com/user-attachments/assets/19130a2f-8165-463b-a6df-8c14c1de0ea9" />
<img width="1055" height="648" alt="image" src="https://github.com/user-attachments/assets/6b1ed9c0-d7dd-4401-95fb-3c6db57c8832" />


## SQL Queries
5 analytical queries written in SQL Server covering:
- Spend by category with % of total
- Vendor concentration with RANK()
- Tail spend identification using HAVING clause
- Monthly trend using FORMAT() and GROUP BY
- City concentration with OVER() window function

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning · VLOOKUP · Pivot tables · Pareto analysis |
| SQL Server (SSMS) | 5 analytical queries · Window functions · Aggregations |
| Power BI | 3 page executive dashboard · DAX measures · Slicers |

## Key Skills Demonstrated
- Data cleaning and transformation (IFERROR, VLOOKUP)
- Pivot table analysis and Pareto (80/20) rule application
- SQL aggregations, window functions, CASE statements
- Power BI dashboard design and DAX formula writing
- Business insight generation from raw transactional data
- Supply chain and finance domain knowledge

## How to Run
1. Download the dataset from Kaggle — Olist Brazilian E-Commerce
2. Open `Procurement_Spend_Analysis.xlsx` in Excel
3. Connect `Procurement_Spend_Analysis..csv` to SQL Server and run queries in `/sql` folder
4. Open `Procurement_Dashboard.pbix` in Power BI Desktop

## Contact
Built by : Shashikala Neelakantha Marathi
LinkedIn: www.linkedin.com/in/shashikala-marathi-9a2793204 
Email: shashikalamarathi1999@gmail.com





