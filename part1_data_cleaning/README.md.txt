# Part 1: Business Data Cleaning, Validation & Excel Reporting

## Problem Summary
This project cleans and validates a retail sales dataset to produce an analysis-ready dataset for business reporting.

## Dataset
Retail order dataset provided by the instructor.

## Tools Used
- Microsoft Excel

## Cleaning Steps
- Cleaned text fields
- Filled missing Region and Ship Mode with "Unknown"
- Filled missing Discount with 0
- Standardized dates
- Added calculated columns
- Flagged invalid records

## Business Rules Applied
- Missing Region → Unknown
- Missing Ship Mode → Unknown
- Missing Discount → 0
- Invalid discounts flagged
- Invalid shipping dates flagged
- Cancelled and failed payment orders excluded from completed sales summaries

## Data Quality Summary
- Missing values handled
- Duplicate records identified
- Invalid discounts flagged
- Date issues reviewed

## Pivot Reports
- Sales by Region
- Sales by Category
- Profit by Category
- Monthly Sales Trend
- Orders by Ship Mode
- Profit Margin by Customer Segment

## Business Insights
- Regional sales performance varies significantly.
- Some categories generate higher profit margins.
- Missing data affected a small number of records.

## Assumptions
- Blank discount treated as zero.
- Unknown values used where information was missing.

## Limitations
- Mixed date formats required additional validation.

## Screenshots
- Raw Data Preview
- Cleaned Data Preview
- Pivot Summary 1
- Pivot Summary 2