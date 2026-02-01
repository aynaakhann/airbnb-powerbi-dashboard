# Airbnb Data Analysis Dashboard (Power BI)

A Power BI report built to analyze Airbnb performance using three datasets: **Calendar**, **Listings**, and **Reviews**.  
This project focuses on occupancy, pricing, guest satisfaction, and seasonal trends.

## Project Overview
This report was created based on the provided requirements document. 
Main objectives include:
- Analyze listing performance (Occupancy Rate, ADR, RevPAR)
- Identify top-performing properties (by occupancy, reviews, revenue)
- Understand guest behavior using review ratings and text patterns
- Optimize pricing through trend and correlation analysis
- Track seasonal patterns in bookings and revenue

## Repository Contents
- **Power BI File:** `dashboard/Airbnb_Report.pbix`
- **Data (CSV):** `data/calendar.csv`, `data/listings.csv`, `data/reviews.csv`
- **Requirements:** `docs/Requirement Document for Power BI Report.docx`
- **Screenshots:** `docs/screenshots/`

## Data Tables
- **Calendar:** date fields (year, month, day, weekday, holiday indicator)
- **Listings:** listing + host details, property type, location, price, availability, amenities
- **Reviews:** listing reviews, ratings, review text

## Key Metrics (DAX / Measures)
Typical measures implemented in the report:
- **Occupancy Rate** = Booked Nights / Total Available Nights
- **ADR (Average Daily Rate)** = Total Revenue / Booked Nights
- **RevPAR** = Total Revenue / Total Available Room Nights
- **Avg Rating** = average of review ratings

*(Exact measure definitions may vary depending on the dataset fields.)*

## Visuals Included
- Performance trends: line charts / bar charts over time and by location
- Pricing analysis: distribution charts + price vs occupancy scatter
- Guest satisfaction: rating distributions + review keyword view (e.g., word cloud)
- Seasonality: bookings and revenue by month

## How to Open & Refresh
1. Download/clone the repository
2. Open `dashboard/Airbnb_Report.pbix` in **Power BI Desktop**
3. If Power BI asks for file paths:
   - Reconnect each table to the CSVs inside the `data/` folder
4. Click **Refresh** to load data

## Notes
- The dataset used here is **dummy/sample data** (safe for public sharing).
- This repository is intended for academic/portfolio demonstration.