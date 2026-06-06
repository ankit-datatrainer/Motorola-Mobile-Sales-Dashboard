# Motorola Mobile Sales Dashboard

A Power BI project built to analyze Motorola mobile sales data from an Excel file, clean and transform the dataset in Power Query, and present business insights through an interactive dashboard.

![Dashboard Preview](dashboard.jpg)

## Project Overview

This project focuses on turning raw mobile sales data into a clean, structured dataset and then visualizing key performance indicators in Power BI. The final dashboard helps track sales, quantity, transactions, ratings, product performance, payment behavior, and city-level trends.

## Dataset

The source data is an Excel file containing Motorola mobile sales records with fields such as:

- Transaction ID
- Date components like day, month, year, and day name
- Brand
- Units sold
- Price per unit
- Customer name
- Customer age
- City
- Payment method
- Customer ratings
- Mobile model

## Data Cleaning and Transformation

The dataset was cleaned and prepared in Power Query before building the dashboard. The applied steps included:

- Source
- Navigation
- Promoted Headers
- Changed Type
- Added Custom
- Changed Type1
- Reordered Columns
- Removed Columns
- Inserted Day Name
- Reordered Columns1
- Removed Columns1
- Renamed Columns

These steps were used to standardize column formats, create useful date-based fields, remove unnecessary columns, and make the dataset ready for visualization.

## Dashboard Highlights

The Power BI report includes the following visuals and insights:

- KPI cards for Total Sales, Total Quantity, Transactions, and Average.
- A city-wise sales map to understand regional performance.
- A monthly quantity trend line chart.
- A customer rating distribution visual.
- A payment method breakdown using a pie chart.
- Brand performance summary in a table.
- Sales by mobile model.
- Day-wise transaction trend.
- Month slicers for filtering the dashboard interactively.

## Key Insights

The dashboard was designed to answer practical business questions such as:

- Which cities contribute most to sales?
- How do sales and quantity change across months?
- Which payment method is used most often?
- Which brands and mobile models generate the highest sales?
- How are customer ratings distributed?

## Tools Used

- Power BI
- Power Query
- Microsoft Excel

## Project Structure

```text
.
├── dashboard.png
├── Motorola Mobile Sales.xlsx
└── README.md
```

## How to Use

1. Download or clone the repository.
2. Open the Power BI file in Power BI Desktop.
3. Review the cleaned data model and transformations in Power Query.
4. Interact with slicers and visuals on the dashboard.
5. Use the dashboard to explore sales trends and customer behavior.

## Preview

The dashboard screenshot is included above as `dashboard.png` for a quick visual preview of the final report.

## Author

Best Regards,<br>
Ankit Kumar