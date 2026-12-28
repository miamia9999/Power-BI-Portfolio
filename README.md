<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0042fcd8-1014-4942-ab90-63f4a56150b7" /># Finland Tourism Market Overview - Power BI Dashboard

An interactive Business Intelligence report built with **Power BI Desktop** to provide key insights into the Finnish tourism market for tourism entrepreneurs from South America.

**Data Sources:** Statistics Finland (Tilastokeskus) & Finavia Aviation Statistics

---

## Report Cover
![Cover Page](Cover%20page.png)

---

## Data Model (Star Schema)
The report uses a star schema connecting four fact tables ('Accommodation', 'Occupancy', 'Consumption', and 'Passengers') to a shared 'Dim_Year' dimension table for consistent time-based filtering across all pages.

![Data Model](data-model.png)

---

## Dashboard Pages & Key Insights

### 1. Passenger Volumes
Tracks air passenger traffic across Finnish airports and flight types (domestic vs. international).
- **Key Insights:** Total passenger volume reached **79M** (**+4.43% YoY**), with international passengers making up **79.6%** (63M vs. 16M domestic). Helsinki Airport dominates passenger volume nationwide.
  
![Passenger Volumes Dashboard](Passenger_volume_dashboard.png)

### 2. Accommodation Statistics
Analyzes overnight stays by region and visitor type across Finland.
- **Key Insights:** Total overnight stays reached **~108.3M** (108,163,403), driven primarily by domestic visitors (**~75.6%** domestic vs. **24.36%** foreign). **Uusimaa** and **Lapland** lead nationwide.
  
![Accommodation Statistics Dashboard](Accomodation_Statitics_Dashboard.png)

### 3. Tourism Consumption
Breaks down domestic and inbound tourism expenditure by product category and tracks recovery trends (2021–2023).
- **Key Insights:** Total tourism expenditure reached **€37,902M** (**73.9%** domestic at €28,010M, **26.1%** inbound at €9,892M), showing strong recovery across both segments from 2021 to 2023.
  
![Tourism Consumption Dashboard](Tourism_consumption_dashboard.png)

### 4. Accommodation Demand & Pricing
Combines occupancy rates, average room prices, seasonality, and regional distribution on a map of Finland.
- **Key Insights:** Average occupancy rate stood at **44.13%**, peaking in **July at 81.80%**, while the average room rate reached **€108.11**.
  
![Accommodation Demand and Pricing Dashboard](Accomodation_demand_and_Pricing_dashboard.png)

---

## Tools & Skills Used
- **Power BI Desktop** (Data modeling, interactive slicers, filled map visuals)
- **Power Query (ETL)** (Data cleaning and transformation)
- **DAX** (YoY growth %, averages, shares, and KPI cards)

## Author
**Awoniyi Peace**: Business IT Graduate, Haaga-Helia University of Applied Sciences (Helsinki, Finland)
**Mai Huynh**: Business IT Graduate, Haaga-Helia University of Applied Sciences (Helsinki, Finland)
**Kaur yashnoor**: Business IT Graduate, Haaga-Helia University of Applied Sciences (Helsinki, Finland)
