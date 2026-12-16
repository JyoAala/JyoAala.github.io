---
layout: default
title: Transportation Cost Estimation and Forecasting
---

# Transportation Cost Estimation and Forecasting

## Executive summary

This project brings together my three OM 621 assignments. Assignment 1 defined the audience, business problem, data needs, 3-minute story, and storyboard. Assignment 2 used a Python notebook to examine 208,799 transportation records, calculate invoice delay, refine visualizations, and identify patterns by site, region, mode, and time. Assignment 3 extended the work into Microsoft Power BI with an interactive dashboard for transportation costs, invoice delays, and a 12-month forecast.

Together, the assignments show the progression from a storytelling narrative to Python analysis and then to Power BI dashboard demonstrations.

[View the OM 621 repository](https://github.com/JyoAala/OM-621)

## Business problem

Transportation activity and financial processing do not always occur at the same time. A shipment may be completed before the carrier invoice reaches accounting. During that delay, supply chain can see that the transportation activity occurred, while finance may not yet see its complete cost.

This timing gap reduces visibility into monthly transportation expenses, complicates accruals and cost allocation, and makes planning more difficult. The project explores how estimation, trend analysis, and forecasting can provide earlier visibility.

## Assignment 1 — Storytelling and project definition

Assignment 1 used Jayone Foods as the business case and applied the course's **Who, What, and How** framework.

- **Who:** The supply chain director is the primary audience. Finance management and the managers of the company's three business lines are secondary audiences.
- **What:** Estimate transportation costs before invoices are received and allocate expenses to the appropriate business lines.
- **How:** Interview the intended users, observe the shipment-to-payment process, request and clean the necessary data, connect shipment and invoice records, and communicate cost, delay, trends, and variance through visualizations.

### 3-minute story

Jayone imports and distributes Korean foods, manufactures tofu in Paramount, and develops private-label products. These activities require different transportation modes and routes. Imports move through the Port of Long Beach, while imported and locally manufactured products move from Jayone's facilities to customers.

The shipment and financial processes do not occur at the same time. A shipment may reach a warehouse or customer before the carrier invoice reaches accounting. Supply chain can see that the shipment has been completed, but finance may not yet see the full expense. This creates a visibility gap between two departments working with the same business activity.

The delay affects monthly reporting and planning. Invoice-based reports can omit transportation expenses that have already occurred. When an invoice eventually arrives, employees may need to retrieve earlier shipment records, determine the responsible business line, and reconcile the charge.

A shipment-level estimation and forecasting system would provide earlier visibility. An estimated transportation cost could be recorded when a shipment is dispatched and replaced with the actual amount when the invoice arrives. Monthly time-series views would show invoiced and estimated costs, trends, and variances. The purpose is to give supply chain and finance clearer planning information.

### Storyboard

The storyboard organizes the background, audience, current process, required data, analysis, and proposed recommendation.

![Assignment 1 storyboard](om621_assignment1_storyboard.png)

## Assignment 2 — Python exploratory and explanatory analysis

Assignment 2 moved from the business story to analysis of 208,799 transportation records. The Jupyter notebook used pandas and plotnine to review the data, calculate invoice delay, compare sites and modes, and examine transportation costs over time.

The main steps were:

1. Review the dataset structure and missing values.
2. Convert shipping and invoice dates from text to datetime values.
3. Calculate invoice delay as invoice date minus shipping date.
4. Compare transportation-task frequency by site, region, and mode.
5. Examine delay distributions with histograms and density plots.
6. Evaluate the relationship between delay and invoice amount.
7. Aggregate invoice amounts by month to reveal trends and seasonality.

### Selected findings

- `US77` placed the most transportation tasks overall and within AMER, APAC, and EMEA.
- Less Than Truck Load was the most frequently used transportation mode.
- Invoice-delay distributions were generally right-skewed. Most invoices arrived within the earlier part of the delay range, while fewer invoices had much longer delays.
- Less Than Container Load had the longest and widest delay distribution; parcel modes had shorter and more concentrated delays.
- Invoice delay and invoice amount showed a positive overall relationship, but delay alone did not explain transportation cost.
- Monthly invoice totals showed repeating within-year patterns from 2022 through 2024, supporting the use of shipment month and transportation mode in estimation or forecasting.

### Monthly transportation costs by mode

![Monthly transportation costs by mode](monthly_invoice_amount_by_mode.png)

[View the complete Assignment 2 notebook](https://github.com/JyoAala/OM-621/blob/main/notebook/assignment_2.ipynb)

## Assignment 3 — Interactive Power BI dashboard

Assignment 3 developed the Transportation Cost Estimation and Forecasting dashboard in Microsoft Power BI. The work used transportation invoice data together with manufacturing-site and division data.

The dashboard includes four pages:

1. **Transportation Cost Overview:** Costs by mode and region, site-level costs and delays, and a year slicer.
2. **Transportation Delay Analysis:** Average delay with standard-deviation error bars, delay-distribution small multiples, and site, division, and year slicers.
3. **Transportation Cost Forecasting by Mode:** Historical monthly costs and a 12-month forecast with a 95% confidence interval and interactive slicers.
4. **Data, Terms, and Definitions:** Project purpose, data preparation, glossary, references, and contact information.

### Transportation cost overview

![Power BI transportation cost overview](om621_dashboard_overview.png)

### Transportation delay analysis

![Power BI transportation delay analysis](om621_dashboard_delay_analysis.png)

### Transportation cost forecasting by mode

![Power BI transportation cost forecasting](om621_dashboard_forecasting.png)

## What I learned

This project helped me connect business storytelling, exploratory analysis, explanatory visualization, data modeling, and forecasting. I practiced translating a business timing problem into data requirements, calculating and interpreting invoice delay, refining visuals to reduce clutter, aggregating transportation costs into monthly time series, and creating an interactive Power BI report.

The work also showed me that an estimation or forecasting result depends on the available data. Transportation mode, site, region, shipment month, and invoice delay provide useful context, but additional information such as shipment weight, distance, carrier, and quoted rate could improve future cost estimates.

## Explore the project

- [View the OM 621 repository](https://github.com/JyoAala/OM-621)
- [View the complete Assignment 2 notebook](https://github.com/JyoAala/OM-621/blob/main/notebook/assignment_2.ipynb)
- [View the course data files](https://github.com/JyoAala/OM-621/tree/main/data)
- [View the exported Power BI dashboard](https://github.com/JyoAala/OM-621/blob/main/pbi/Transportation_Cost_Estimation_and_Forecasting_Dashboard.pdf)
- [Return to my main portfolio](../)

## AI assistance disclosure

I used ChatGPT to help review and organize the Markdown for this portfolio presentation. The business case, code, analysis, visualizations, and findings are from my OM 621 assignments. 
