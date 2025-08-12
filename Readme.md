# Car Sales Performance Dashboard

This project presents a dynamic and interactive Car Sales Dashboard built with Power BI. The goal is to provide a comprehensive tool for a car dealership to effectively track, analyze, and understand its sales performance, enabling data-driven decision-making to foster growth.

## Project Context & Objective

In a competitive automotive market, having a clear and immediate understanding of sales data is crucial. This dashboard was developed to address the need for a centralized, real-time view of key performance indicators (KPIs). It transforms raw sales data into actionable insights, helping the business monitor progress, identify trends, and uncover opportunities.

---

## Dashboard Structure

The report is organized into two main pages, each serving a distinct analytical purpose:

### 1. Overview Page
This is the strategic, high-level summary of the business. It's designed for quick consumption by management to get an instant pulse on performance. It answers the "what" and "where" of the business by visualizing:
* **Top-Line KPIs:** The most critical metrics for sales, average price, and volume.
* **Sales Trends:** How sales behave over time (weekly).
* **Performance by Category:** Sales distribution by car attributes (body style, color).
* **Geographical Performance:** A map showing sales distribution by dealer region.
* **Brand Performance:** A summary table ranking sales by car company.

![Dashboard Overview](assets/Car_Sales_Overview.png)

### 2. Details Page
This page is designed for deep-dive analysis. It allows users to drill down into the granular details of each individual transaction. It answers the "who" and "why" by providing:
* **A Comprehensive Data Grid:** A detailed table showing all relevant information for each car sale.
* **Advanced Filtering:** Users can slice and dice the data by multiple dimensions (Body Style, Dealer Name, Transmission, etc.) to investigate specific scenarios.

![Dashboard Details](assets/Car_Sales_Overview.png)

---

## Data Model & DAX Logic

The accuracy and flexibility of this dashboard are built upon a solid data model and robust DAX calculations.

### Foundation: The Calendar Table
All time-based analysis relies on a dedicated **Calendar Table**. This is a best practice in Power BI that ensures time intelligence functions work correctly. It was created to provide a continuous and complete range of dates, which is essential for comparing periods.

**Core Logic:**
```dax
Calendar Table = CALENDAR(MIN(car_data[Date]), MAX(car_data[Date]))
```

# Key Performance Indicators (KPIs)

The KPIs are the heart of the dashboard. They are calculated using DAX measures to be fully dynamic and responsive to user selections.

## 1. Sales Overview

### YTD Total Sales
Calculates the cumulative sales revenue from the beginning of the year to the current date.

```dax
YTD Total Sales = TOTALYTD(SUM(car_data[Price ($)]), 'Calendar Table'[Date])
```

### YoY Growth (Sales)
Compares the YTD sales of the current year against the same period in the previous year to measure the percentage growth. This is achieved by first calculating the previous year's sales (PYTD Total Sales) and then finding the percentage difference.


```dax
PYTD Total Sales = CALCULATE(SUM(car_data[Price ($)]), SAMEPERIODLASTYEAR('Calendar Table'[Date]))

YoY Sales Growth = DIVIDE([YTD Total Sales] - [PYTD Total Sales], [PYTD Total Sales])
```

### MTD Total Sales
Calculates the cumulative sales revenue from the beginning of the current month to date.

````dax
MTD Total Sales = TOTALMTD(SUM(car_data[Price ($)]), 'Calendar Table'[Date])
````
# 2. Average Price Analysis
### YTD Average Price
Calculates the average selling price of vehicles sold year-to-date.

````dax
Avg Price = AVERAGE(car_data[Price ($)])
YTD Avg Price = TOTALYTD([Avg Price], 'Calendar Table'[Date])
YoY Growth (Avg Price)
````
Compares the YTD average price with the same period last year to understand pricing trends and product mix changes. The logic mirrors the sales growth calculation.

# 3. Cars Sold Metrics
### YTD Cars Sold
Calculates the total number of vehicles sold year-to-date.

````dax
Total Cars Sold = COUNTROWS(car_data)
YTD Cars Sold = TOTALYTD([Total Cars Sold], 'Calendar Table'[Date])
YoY Growth (Cars Sold)
````
Measures the percentage growth in the volume of units sold compared to the previous year, indicating market penetration and demand.

## Business Impact and Value Generation

This dashboard is more than a reporting tool; it's a strategic asset that generates value by:

### Providing a Single Source of Truth  
Centralizes sales data, ensuring all stakeholders are looking at the same information, leading to more aligned decisions.

### Enabling Proactive Performance Monitoring  
Allows management to move from reactive to proactive decision-making by tracking KPIs in near real-time and quickly identifying deviations from targets.

### Uncovering Growth Opportunities  
By visualizing sales by region, body style, and color, the business can identify popular product combinations and underserved markets.

### Optimizing Strategy  
The ability to analyze trends and compare performance year-over-year helps in evaluating the effectiveness of past strategies and refining future marketing campaigns, inventory management, and pricing policies.