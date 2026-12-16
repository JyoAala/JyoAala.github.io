---
layout: default
title: Inventory Analysis and Safety Stock Modeling
---

# Inventory Analysis and Safety Stock Modeling

## Project overview

This page summarizes what I learned from OM 620 Assignments 1 and 2. The assignments were completed as a group. I organized the work into one notebook and this project page to explain the steps we followed and the results we found.

We worked with 799,037 inventory transaction records. We cleaned the data, reviewed the main dimensions, filtered for make-to-stock (MTS) items, grouped the transactions by SKU, and calculated safety stock at the 75%, 90%, and 95% service levels.

[View the OM 620 repository](https://github.com/JyoAala/OM-620)

## Business question

MTS items are kept in inventory before the customer places an order. A company needs enough inventory to respond to changes in demand and lead time, but holding too much inventory also adds cost.

The main question was:

> How much safety stock should be held for each MTS SKU based on historical order quantities and average lead time?

## Data and work completed

The course provided a transaction file and a metadata file. The transaction data includes SKU number, inventory type, stocking type, lead time, unit price, manufacturing site, division code, transaction date, and order quantity.

The main steps were:

1. Load and inspect the two files.
2. Rename inconsistent columns.
3. Check unusual numerical values and missing values.
4. Apply the revised cleaning decisions used in Assignment 2.
5. Create a country column from the manufacturing-site prefix.
6. Review the SKUs, sites, divisions, quantities, and sales values.
7. Filter for known MTS SKUs.
8. Group the transactions by SKU.
9. Calculate safety stock at three service levels.
10. Compare the normal method with the optional empirical-quantile method.

## Cleaning decisions

| Data issue | Number found | Decision used in Assignment 2 |
|---|---:|---|
| Lead time greater than 28 days | 10 | Divide values from 2100–2800 by 100 |
| Negative order quantity | 40,853 | Convert to the absolute value |
| Negative unit price | 10 | Convert to the absolute value |
| Missing categorical values | Several columns | Fill with `unknown` |

In Assignment 1, rows with missing values were removed. In Assignment 2, we kept more records by filling missing categorical values with `unknown`. We did not create replacement values for the numerical columns.

## From transactions to one row per SKU

After filtering for known MTS SKUs, we grouped the data by `sku_number`. We calculated minimum, maximum, average, median, variance, and standard deviation of order quantity, along with average lead time.

```python
sku_transformed_dataset = filtered_transaction_data_clean.groupby(
    "sku_number"
).agg(
    min_quantity=("order_quantity", "min"),
    max_quantity=("order_quantity", "max"),
    avg_quantity=("order_quantity", "mean"),
    median_quantity=("order_quantity", "median"),
    var_quantity=("order_quantity", "var"),
    std_quantity=("order_quantity", "std"),
    avg_lead_time=("lead_time", "mean")
).reset_index()
```

This follows the split-apply-combine process discussed in class: split by SKU, apply the summary functions, and combine the results into one row for each SKU.

## Safety-stock calculation

We used the Assignment 2 formula:

> **Safety stock = z-score × standard deviation of order quantity × square root of average lead time**

The z-scores were 0.6745, 1.2816, and 1.6449 for the 75%, 90%, and 95% service levels. The calculation produced safety-stock results for 486 MTS SKUs.

## Results at the 95% service level

### Five largest safety-stock values

| Rank | SKU | Safety stock |
|---:|---|---:|
| 1 | `E46FB532` | 365.25 |
| 2 | `C43531C9` | 361.46 |
| 3 | `59B67B69` | 360.22 |
| 4 | `86BD96E4` | 353.60 |
| 5 | `9DA377F4` | 348.11 |

### Five smallest safety-stock values

| Rank | SKU | Safety stock |
|---:|---|---:|
| 1 | `5971C01E` | 32.10 |
| 2 | `8A1798B9` | 32.39 |
| 3 | `4A6D52B8` | 32.45 |
| 4 | `01061156` | 32.78 |
| 5 | `B3F56820` | 32.91 |

The average 95% safety stock was 119.85 units.

## Optional empirical-quantile comparison

The normal formula assumes demand is normally distributed. For the optional Assignment 2 side quest, we also used the historical 95th percentile of each SKU's order quantities.

| Result | Normal method | Empirical method |
|---|---:|---:|
| Average safety stock | 119.85 | 112.02 |
| Largest safety stock | `E46FB532`: 365.25 | `E46FB532`: 301.54 |
| Smallest safety stock | `5971C01E`: 32.10 | `4A6D52B8`: 30.27 |

The empirical average was 7.82 units, or about 6.5%, lower than the normal-method average. This showed me that the demand assumption can change the recommendation.

### Visual comparison

![Bar chart comparing average safety stock at the 95% service level. The normal formula produced 119.85 units and the empirical quantile produced 112.02 units.](../assets/img/om620-showcase/om620_average_safety_stock_95.png)

*Figure 1. The empirical method produced a lower average safety-stock estimate than the normal formula, showing that the demand assumption can affect the recommendation.*

## What I learned

This project helped me connect the separate data-cleaning and data-transformation steps to a business calculation. I learned that the safety-stock formula is only one part of the analysis. The results also depend on how missing values, negative values, and unusual lead times are handled.

I practiced filtering rows, creating columns, grouping by SKU, applying several summary functions, sorting results, and explaining the assumptions behind the calculation.

## Limitations

- The normal method assumes normally distributed demand.
- The cleaning corrections are based on the decisions used in Assignment 2, not verification from the original data source.
- Historical transactions may not represent future demand or supply problems.
- The calculated values would need business review before being used for inventory decisions.

## Explore the project

- [View the combined Jupyter notebook](https://github.com/JyoAala/OM-620/blob/main/notebooks/om620_assignments.ipynb)
- [View the course data files](https://github.com/JyoAala/OM-620/tree/main/data)
- [View the OM 620 repository](https://github.com/JyoAala/OM-620)
- [Return to my main portfolio](../)

## AI assistance disclosure

I used ChatGPT to review the Markdown for this portfolio. The dataset, cleaning decisions, code, and calculations are from our submitted Assignments 1 and 2. 
