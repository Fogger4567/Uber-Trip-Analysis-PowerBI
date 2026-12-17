# 🚗 Uber Trip Analysis | Power BI Dashboard

An interactive Power BI dashboard that analyzes Uber trips for **June 2024 (01/06/2024 – 30/06/2024)**. It covers bookings, revenue, trip distance, payment behavior, vehicle types, pickup and drop-off locations, and time-based demand patterns.

## 📌 Table of Contents
- [Overview](#overview)
- [Dashboard Preview](#dashboard-preview)
- [Key Metrics](#key-metrics)
- [Dashboard Pages](#dashboard-pages)
- [Key Insights](#key-insights)
- [Data Model](#data-model)
- [Tools & Skills](#tools--skills)
- [How to Use](#how-to-use)
- [Repository Structure](#repository-structure)
- [Author](#author)

## Overview
This project turns raw Uber trip data into a three-page dashboard that helps answer questions such as:
- How many trips were booked, and how much revenue did they generate?
- When is demand highest, by hour and by day of the week?
- Which vehicle types, payment methods, and locations dominate?
- Which pickup and drop-off areas are the busiest?

## Dashboard Preview

### Overview Analysis
![Overview Analysis](Overview.png)

### Time Analysis
![Time Analysis](Time-Analysis.png)

### Details
![Details](Details.png)

<details>
<summary>📖 In-dashboard documentation panels</summary>

![Overview Info](Overview-Information.png)
![Time Analysis Info](Time-Analysis-Information.png)
![Details Info](Details-Information.png)

</details>

## Key Metrics

| Metric | Value |
|---|---|
| Total Bookings | 103.7K (103,728) |
| Total Booking Value | $1.6M ($1,553,672.80) |
| Avg Booking Value | $15.00 |
| Total Trip Distance | 349K miles (348,933.81) |
| Avg Trip Distance | 3 miles |
| Avg Trip Time | 16 min |
| Total Passengers | 146,478 |

## Dashboard Pages

### 1. Trip Analysis (Overview)
- KPI cards for bookings, booking value, distance, and trip time
- **Date** and **City** slicers
- Metric toggle (Total Bookings / Booking Value / Trip Distance)
- Donut charts: bookings by **payment type** and by **trip period** (Day / Noon / Evening / Night)
- Area chart: total bookings by day
- **Vehicle Type Analysis** table: bookings, booking value, avg booking value, and distance per vehicle
- **Location Analysis**: most frequent pickup and drop-off points, farthest trip, top locations, and most preferred vehicle per pickup location

### 2. Time Analysis
- Total bookings by pickup time (24-hour area chart)
- Total bookings by day of week
- Hour × Day heatmap matrix with total bookings by hour bars

### 3. Details
- Trip-level table with Trip ID, Pickup Date, Pickup Hour, Vehicle, Payment Type, Passenger Count, Trip Distance, Booking Value, Location, and Total Bookings
- Totals row for reconciling the aggregated figures on the other pages

Navigation buttons, a home/info/refresh/data sidebar, and a back button connect the pages.

## Key Insights
- **Uber Pay** accounts for about 67% of bookings (69.5K) and **Cash** about 32% (33.4K). Other digital wallets are under 1%.
- **UberX** is the most used vehicle: 38,744 trips, about 37% of all bookings and about $584K in booking value.
- The average booking value is about **$15** across every vehicle type.
- **Penn Station/Madison Sq West** is the most frequent pickup point, and **Upper East Side North** is the most frequent drop-off point.
- The farthest trip was **Lower East Side → Crown Heights North (144.1 miles)**.
- Demand is **lowest between about 3–6 AM** and **peaks in the afternoon and early evening (about 3–6 PM)**.
- **Saturday (18.7K)** and **Sunday (19.2K)** have the most bookings, and **Friday (9.3K)** has the fewest. June 2024 contains five Saturdays and five Sundays, so these are totals rather than per-day averages.

## Data Model
Two tables are related through location IDs:

**Uber Trip Details.xlsx**: Trip ID, Pickup Time, Drop Off Time, Passenger Count, Trip Distance, PULocationID, DOLocationID, Payment Type, Fare Amount, Surge Fee, Vehicle

**Location Table.xlsx**: LocationID, Location, City

`PULocationID` and `DOLocationID` map to `LocationID`, which gives pickup and drop-off area names.

## Tools & Skills
- **Power BI Desktop**: data modeling, visuals, bookmarks, and page navigation
- **DAX**: measures for KPIs, averages, and time calculations
- **Power Query**: data cleaning and transformation
- Data visualization and dashboard UX design

## How to Use
1. Clone the repository:
   ```bash
   git clone https://github.com/Fogger4567/Uber-Trip-Analysis-PowerBI.git
   ```
2. Open `Uber Analysis.pbix` in **Power BI Desktop**.
3. If prompted, update the data source path to `Uber Trip Details.xlsx` and `Location Table.xlsx` (**Transform data → Data source settings**).
4. Click **Refresh** and use the Date and City slicers and the page buttons to explore.

## Repository Structure
```
├── Uber Analysis.pbix
├── Uber Trip Details.xlsx
├── Location Table.xlsx
├── Problem Statement.docx
├── Overview.png
├── Overview-Information.png
├── Time-Analysis.png
├── Time-Analysis-Information.png
├── Details.png
├── Details-Information.png
└── README.md
```

## Data Source
*Add the source here, e.g. NYC TLC Trip Record Data, Kaggle dataset link, or the company or course dataset.*

## Author
**Your Name**
[LinkedIn](https://www.linkedin.com/in/satyanarayan-iyengar/) · [GitHub](https://github.com/Fogger4567) · satya007great@gmail.com

⭐ If you found this project useful, consider giving it a star!
