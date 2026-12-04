# Australian Apparel Sales Analysis (Q4 2020)

## Project Overview

This project analyses the sales performance of Australian Apparel (AAL), an Australian clothing brand, during the fourth quarter of 2020. The analysis examines sales across seven Australian states, four customer demographic groups and three daily time slots to identify performance patterns, seasonal trends and opportunities for business improvement.

The project is based on the business scenario provided in the Simplilearn Applied Data Science with Python course-end project.

## Business Objective

The primary objective is to help AAL's Sales and Marketing team understand regional sales performance, identify areas of improvement and develop data-driven strategies to support business growth.

The analysis focuses on:
- Evaluating state-wise sales performance.
- Understanding customer demographic purchasing patterns.
- Identifying monthly and weekly sales trends.
- Examining variations in sales across daily time slots.
- Developing recommendations for improving sales in lower-performing markets.

## Dataset Information

- **Dataset:** `AusApparalSales4thQrt2020.csv`
- **Period:** October 1 – December 30, 2020
- **Geography:** Australia (7 states)
- **Customer Groups:** Men, Women, Kids and Seniors
- **Time Slots:** Morning, Afternoon and Evening
- **Records:** 7,560

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn

## Project Workflow

1. Data Loading and Inspection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Descriptive Statistical Analysis
5. Sales Performance and Trend Analysis
6. Statistical Testing and Hypothesis Evaluation
7. Data Visualisation
8. Business Insights and Recommendations

## Key Findings

### 1. Geographic Sales Performance
- Victoria (VIC) was the highest-performing state, contributing approximately **31% ($105.6M)** of total revenue.
- The top three states — VIC, NSW and SA — collectively generated **70.3% ($239.4M)** of total sales.
- State-wise differences in average sales were statistically significant (ANOVA, p < 0.001).

### 2. Seasonal Sales Trends
- October generated approximately **$114.3M**, followed by a **20.7% decline** in November.
- December recorded a **49.2% increase** over November, reaching approximately **$135.3M** and becoming the strongest sales month.
- This highlights a pronounced seasonal sales pattern during the quarter.

### 3. Customer Demographics and Time Slots
- Sales were distributed almost equally across Men, Women, Kids and Seniors.
- No statistically significant differences were found in average sales across demographic groups (ANOVA, p ≈ 0.84) or daily time slots (ANOVA, p ≈ 0.59).

### 4. High-Value Sales Observations
- The analysis identified 123 high-value outlier observations, all occurring in Victoria.
- These observations were retained because they represented valid high-performing sales activity rather than data errors.

## Business Recommendations

Based on the findings, the following strategies could support AAL's sales planning:

- **Regional Focus:** Prioritise state-level performance when planning marketing initiatives and resource allocation.
- **November Promotions:** Introduce early holiday campaigns, promotional offers and product bundles to address the seasonal decline in November.
- **Targeted Local Campaigns:** Investigate lower-performing segments, particularly women's apparel in Western Australia, to identify opportunities for improvement.
- **Evening Sales Opportunities:** Evaluate evening-specific promotions in Queensland to address its comparatively lower evening sales share.
- **Expansion Planning:** Assess population, store presence and sales per capita before making expansion decisions in lower-revenue states.

## Project Structure

```text
australian-apparel-sales-analysis/
│
├── README.md
├── AAL_Sales_Analysis_Q4_2020.ipynb
└── data/
    └── AusApparalSales4thQrt2020.csv
```

## Project Status

Completed

## Project Source

**Simplilearn – Applied Data Science with Python**

Course-End Project: Australian Apparel Sales Analysis
