Flight Booking Analysis – Power BI Project
 Project Overview

This project focuses on analyzing flight booking data using Power BI, covering the complete data analytics lifecycle—from data cleaning and transformation to data modeling and interactive dashboard design.
The goal is to provide meaningful insights into passenger behavior, booking patterns, and revenue distribution to support data-driven decision-making.

 Data Cleaning & Preparation

Removed duplicate and inconsistent records to ensure data accuracy.

Standardized column names and data formats.

Handled missing and invalid values (e.g., age, baggage weight, ticket price).

Separated descriptive attributes into dimension tables to reduce redundancy.

Ensured data quality and integrity before modeling.

 Data Modeling

Designed a Star Schema to optimize performance and analysis.

Created a central Fact_Booking table containing transactional booking data.

Built supporting dimension tables:

Dim_Passenger (Passenger details)

Dim_Seat (Seat class)

Dim_Route (Departure & Arrival cities)

Dim_Season (Seasonality)

Established one-to-many active relationships between the fact and dimension tables.

Applied best practices for Power BI modeling to enable efficient filtering and slicing.

📐 Measures & Calculations

Created DAX measures for:

Total Ticket Revenue

Number of Bookings

Average Ticket Price

Baggage Weight Analysis

Enabled dynamic analysis across multiple dimensions such as season, route, and seat class.

 Dashboard & Visualization

Designed an interactive and user-friendly dashboard.

Visualized key KPIs and trends using:

Bar charts

Line charts

Cards and slicers

Enabled users to drill down and filter data by passenger, route, season, and seat class.

Focused on clarity, consistency, and actionable insights.

🚀 Tools & Technologies

Power BI Desktop

Power Query

DAX

Data Modeling (Star Schema)

* Key Outcomes

Improved data structure and analytical performance.

Clear visibility into booking trends and revenue drivers.

A scalable and reusable data model suitable for future enhancements.
