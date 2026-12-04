# PhonePe Pulse: Digital Payments & User Analytics Dashboard

An interactive **Power BI** geo-visualization and business intelligence dashboard analyzing India's digital payment ecosystem using the **PhonePe Pulse** dataset (2018–2022).

![PhonePe Pulse Dashboard Overview](Screenshot%202026-12-04%20180805.png)

## Project Objectives
- Transform and model 6 preprocessed PhonePe Pulse datasets (`aggregated`, `map`, and `top` transaction & user tables) into a unified **Star Schema**.
- Build an interactive **India Filled Geo-Map** with state-level and district-level drill-down exploration.
- Implement **10 dynamic dropdown filters** and custom **DAX measures** for executive KPIs, Year-over-Year (YoY) growth, and Compound Annual Growth Rate (CAGR).

## Key Business Insights
- **Massive Scale & Growth:** Processed **₹121.41 Trillion** across **72 Billion** transactions (Average Transaction Value: **₹1,690**), achieving a **150.85% CAGR** from 2018 to 2022.
- **Peer-to-Peer Dominance:** P2P transfers account for **80.11% (₹97.26T)** of total transaction value, followed by Merchant Payments (**15.84% / ₹19.23T**) and Recharge & Bill Payments (**3.91% / ₹4.75T**).
- **Regional Concentration:** Southern and western states (**Karnataka, Maharashtra, Telangana, Andhra Pradesh**) lead national digital adoption, anchored by urban hubs like **Bengaluru Urban, Hyderabad, and Pune**.
- **Device Demographics:** Budget and mid-range Android brands (**Xiaomi, Samsung, Vivo, Oppo**) account for the largest share of PhonePe's **5 Billion** cumulative registered users.

## Tools & Architecture
- **BI & Visualization:** Microsoft Power BI Desktop, Power Query, DAX
- **Data Modeling:** Star Schema (`Dim_State`, `Dim_Year`, `Dim_Quarter` connected to 6 fact tables)
- **Interactive Controls:** 10 Dropdown Slicers + Dynamic Field Parameters (`Select Metric` & `Time Granularity`)

## Repository Files
- `Labmentix Phonepe.pbix` — Complete interactive Power BI dashboard report
- `Screenshot 2026-12-04 180805.png` — Main dashboard overview
- `Screenshot 2026-12-04 180923.png` — Executive summary & key insights view

![Executive Summary](Screenshot%202026-12-04%20180923.png)
