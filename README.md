# Airbnb NYC Analytics – Advanced Power BI Project

<img width="1800" height="379" alt="image" src="https://github.com/user-attachments/assets/7c56cd8d-4859-4585-87f2-78a518419186" />


#### Name: Brad Ochola 
#### Course Code: DSA 3050A 
#### Course Title: Business visualisation

## Project Overview
This project presents a comprehensive Business Intelligence solution developed using Power BI to analyze Airbnb listings in New York City.

The solution transforms raw data into an interactive dashboard that supports data-driven decision-making by uncovering patterns in pricing, demand, and geographic performance.

### Problem Statement

The goal of this project is to:

Analyze Airbnb listing performance to identify pricing strategies, demand drivers, host behavior, and geographic trends in order to maximize revenue and occupancy.

Key questions addressed:

•	Which locations generate the most revenue? 
•	How does pricing affect demand? 
•	Which room types perform best? 
•	Where are growth opportunities?

###  Dataset Description

•	Source: Kaggle – NYC Airbnb Open Data 
•	Size: ~48,000 listings 
•	Format: CSV 

#### Key Features:

•	Listing details (price, room type, availability) 
•	Host information 
•	Location data (neighbourhood, borough, coordinates) 
•	Demand indicators (reviews, review frequency) 
•	Date field (last_review) for time analysis

### Tools Used:

•	Power BI – Data modeling & visualization 
•	Power Query – Data cleaning & transformation 
•	DAX (Data Analysis Expressions) – Calculations & measures 
•	GitHub – Version control & documentation

## Project Workflow

### 1. Data Acquisition

•	Imported dataset from Kaggle into Power BI 

### 2. Data Cleaning & Transformation

#### Performed in Power Query:

•	Removed duplicates (based on listing ID) 

•	Handled missing values (reviews_per_month → 0) 

•	Converted data types: 
  o	Price → numeric 
  o	Date → proper date format 

•	Created surrogate keys: 
  o	neighbourhood_id 
  o	room_type_id
  
•	Extracted date components (Year, Month) 

•	Created calculated categories: 
  o	Price Category (Low, Medium, High) 

## 3. Data Modeling

A star schema was implemented:

Fact Table

•	Fact_Listings 

Dimension Tables

•	Dim_Host
•	Dim_Location
•	Dim_RoomType
•	Dim_Date

### 4. DAX Measures

####	Key measures created:

•	Total Listings
•	Total Revenue Potential
•	Average Price
•	Total Reviews
•	Occupancy Rate Proxy
•	Year-to-Date (YTD) Revenue
•	Revenue Growth %
•	Ranking (Top Neighbourhoods)

#### Calculated Columns:

•	Price Category
•	Demand Level

### Dashboard Features

The Power BI report consists of three interactive pages:

#### Executive Summary

•	KPI cards (Listings, Revenue, Price) 
•	Trend analysis 
•	Revenue by location 
•	Interactive slicers 

#### Detailed Analysis

•	Drill-down (borough → neighbourhood) 
•	Map visualization 
•	Matrix comparisons 
•	Decomposition tree

#### Insights & Performance

•	Top-performing areas 
•	Demand vs pricing analysis 
•	Time-based trends 
•	Comparative performance 

### Key Insights

•	Manhattan has the highest pricing levels but not the highest availability 
•	Entire homes generate more revenue than shared rooms 
•	Listings with frequent reviews indicate higher demand 
•	Some neighbourhoods are underpriced despite strong demand 
•	A small number of hosts dominate the market

### Recommendations

•	Adjust pricing in high-demand areas to increase revenue 
•	Invest in underutilized neighbourhoods 
•	Improve listing quality to increase reviews and occupancy 

### Challenges Encountered

•	Transforming a single-table dataset into a relational model 
•	Handling missing values without biasing analysis 
•	Designing meaningful proxy measures (e.g., occupancy rate) 
•	Ensuring performance with large datasets

## Conclusion

This project demonstrates how raw Airbnb data can be transformed into a powerful analytical solution using Power BI.

The dashboard provides valuable insights into:

•	pricing strategies 
•	demand behavior 
•	geographic performance 

This enables stakeholders to make informed decisions and optimize business outcomes.


