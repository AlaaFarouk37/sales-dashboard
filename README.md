# Sales Performance & Customer Analytics Dashboard | Power BI

## Dashboard Preview
### 1. Sales & Revenue Analysis

![Sales & Revenue Dashboard](preview%201.png)

### 2. Customer & Shipping Analysis

![Customer & Shipping Dashboard](preview%202.png)

## Project Overview
An interactive Power BI dashboard designed to analyze sales performance, revenue trends, customer behavior, and shipping efficiency using an external OData sales data source.

The project focuses on turning raw transactional data into actionable business insights through carefully selected KPIs, structured data analysis, and a two-page dashboard design that separates sales performance from customer and logistics analytics
The dashboard is organized into two analytical perspectives, each addressing a distinct set of business questions.

### 1. Sales & Revenue Analysis

Dedicated to monitoring overall sales performance and revenue-related metrics.

This page provides an overview of business performance, helping stakeholders explore sales trends, track key performance indicators, and understand revenue patterns.

### 2. Customer & Shipping Analysis

Focused on customer distribution, customer contribution, and shipping company performance.

This page explores questions such as:

- Who are our top customers?
- How are customers geographically distributed?
- Which shipping companies have the highest percentage of late orders?
- How does shipping performance vary across a three-year period?
- Which shipping companies are associated with higher freight costs or longer delivery times?

Users can filter the analysis by shipping company to investigate and compare logistics performance.

## Key Performance Indicators

The dashboard incorporates business-oriented KPIs, including:

| KPI | Business Purpose |
|---|---|
| Average Freight Cost | Monitor average shipping expenses |
| Average Days to Ship | Evaluate delivery efficiency |
| Late Orders % | Measure shipping reliability |
| Top Customers | Identify key customers by contribution |
| Customer Distribution | Understand geographical customer coverage |

## Technical Implementation

- **OData Integration:** Connected Power BI to an external sales data source using the OData Feed connector.
- **Data Transformation:** Prepared and transformed source data using Power Query.
- **Data Modeling:** Structured data for analytical reporting.
- **DAX:** Implemented measures for KPI calculations and business metrics.

## Technology Stack

- Microsoft Power BI
- OData Feed
- Power Query (M)
- DAX
