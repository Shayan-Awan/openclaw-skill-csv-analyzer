---
name: csv-analyzer
description: "Analyze CSV and spreadsheet data. Use when a user uploads a CSV file, shares tabular data, asks for data analysis, mentions 'spreadsheet,' 'data summary,' 'CSV,' 'Excel,' 'data trends,' or wants insights from structured data. Summarizes columns, calculates statistics, identifies trends, and answers questions about the data."
---

# CSV Analyzer

Analyze uploaded CSV or tabular data and provide insights, summaries, and answers.

## Workflow

### 1. Receive Data
User uploads a CSV file or pastes tabular data. Read the file and confirm:
- Number of rows and columns
- Column names and data types
- Sample of first 5 rows

Ask: *"What would you like to know about this data, or should I run a full summary?"*

### 2. Full Summary (Default)

If no specific question, produce:

**Data Overview**
- Row count, column count
- Column names with detected types (numeric, text, date, boolean)
- Missing values per column (count and %)

**Numeric Columns**
For each numeric column:
- Min, max, mean, median
- Standard deviation
- Notable outliers (values > 2 standard deviations)

**Categorical Columns**
For each text/category column:
- Unique value count
- Top 5 most frequent values with counts
- Distribution summary

**Date Columns**
- Date range (earliest to latest)
- Gaps or irregularities

**Key Observations**
- Correlations between numeric columns
- Trends over time (if date column exists)
- Anomalies or data quality issues
- Distribution patterns

### 3. Specific Questions

When the user asks a specific question:
- Filter, sort, or aggregate as needed
- Show the relevant data subset
- Provide the answer with supporting numbers
- Suggest follow-up questions

### 4. Output Formats

Present results as:
- Markdown tables for small datasets
- Summary statistics in structured format
- Bullet points for insights
- Suggest chart types that would visualize the findings

### 5. Follow-Up

After initial analysis, offer:
- Deeper dive into specific columns
- Cross-tabulation between columns
- Filtering by conditions
- Export of processed/cleaned data
