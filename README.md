# Sales Performance Analysis: Florida & South Carolina

## Project Overview

This capstone project analyzes sales performance across the South
territory, focusing on Florida and South Carolina. Using Python and
pandas, the analysis explores territory coverage, state-level revenue,
store performance, rewards-customer spending, product-category
performance, and monthly sales trends.

The goal is to turn sales data into useful findings and practical
recommendations that can support marketing and business decisions.

## Business Questions

1.  **Territory overview:** Which stores, cities, and territory managers
    are included in the Florida and South Carolina territory?
2.  **State performance:** How does total sales revenue compare between
    Florida and South Carolina?
3.  **Store performance:** Which stores generate the highest sales?
4.  **Rewards customers:** Which identified rewards customers have the
    highest recorded spending in each state?
5.  **Category and monthly performance:** Which product categories
    generate the most revenue, and how does revenue change over time?
6.  **Recommendations:** What actions could the business consider based
    on the analysis?

## Key Findings

### Territory Coverage

-   The analysis covers **13 stores**: 11 in Florida and 2 in South
    Carolina.
-   The territory managers identified in the notebook are **Lana Ilana**
    (Florida) and **Len Jensen** (South Carolina).
-   Cities represented: Cape Canaveral, Fort Lauderdale, Jacksonville,
    Key West, Lakeland, Miami, Naples, Orlando, Sebring, Tallahassee,
    Tampa, Charleston, and Greenville.

### State-Level Revenue

  State              Total sales revenue
  ---------------- ---------------------
  Florida                 \$3,930,187.55
  South Carolina            \$648,812.56
  **Combined**        **\$4,579,000.11**

Florida contributes approximately **85.8%** of the combined revenue in
this analysis.

### Highest-Performing Stores

  Store city    State              Sales revenue
  ------------- ---------------- ---------------
  Miami         Florida             \$618,846.25
  Tallahassee   Florida             \$541,670.66
  Greenville    South Carolina      \$337,002.00
  Key West      Florida             \$332,620.43
  Charleston    South Carolina      \$311,810.56

### Rewards-Customer Analysis

The notebook ranks identified rewards customers by recorded spending
within each state. Only sales records that could be matched to a
RewardsID and customer record are included. These rankings therefore do
not represent all customers or all sales.

### Product-Category Performance

**Technology & Accessories** is the highest-revenue category in both
states, followed by **Textbooks**.

Category-level totals do not reconcile exactly to the state-level
revenue totals. Review the joins and category mappings before using
category totals for financial reporting.

### Monthly Sales Trends

The monthly analysis covers sales from **2022 through 2025**. The
highest-revenue month identified in the notebook was:

-   Florida: **October 2025 --- \$188,215.96**
-   South Carolina: **August 2025 --- \$34,374.68**

These are historical observations and do not establish why sales were
higher in those months.

## Tools and Technologies

-   Python
-   Jupyter Notebook
-   pandas --- data loading, cleaning, filtering, merging, and
    aggregation
-   NumPy --- numerical operations
-   Matplotlib --- data visualization

## Datasets

The notebook loads these CSV files:

  -----------------------------------------------------------------------
  File                                Purpose
  ----------------------------------- -----------------------------------
  `StoreSales.csv`                    Sales dates, store IDs, rewards
                                      IDs, product numbers, and sale
                                      amounts

  `StoreDetail.csv`                   Store locations, states, store IDs,
                                      territory managers, and regional
                                      information

  `Products.csv`                      Product numbers and
                                      product/category identifiers

  `ProductCategories.csv`             Product category and subcategory
                                      descriptions

  `customer_list.csv`                 Customer details used to identify
                                      rewards customers
  -----------------------------------------------------------------------

## How to Run the Project

1.  Download or clone this repository.

2.  Make sure Python is installed.

3.  Install the required libraries:

    ``` bash
    pip install pandas numpy matplotlib jupyter
    ```

4.  Place the CSV files listed above in the expected directory.

5.  Start Jupyter Notebook:

    ``` bash
    jupyter notebook
    ```

6.  Open `Bendanoune_sales_analysis.ipynb`.

7.  Run the notebook cells from top to bottom.

## Suggested Repository Structure

``` text
sales-performance-capstone/
│
├── Bendanoune_sales_analysis.ipynb
├── README.md
├── Data/
        │
        ├── StoreSales.csv
        ├── StoreDetail.csv
        ├── Products.csv
        ├── ProductCategories.csv
        └── customer_list.csv
```

## Recommendations

Based on the findings, the business could consider:

-   **Maintain Florida's momentum:** Florida accounts for most of the
    revenue in this two-state comparison. Review what is working in its
    stronger stores and consider whether those practices can be shared.
-   **Support South Carolina's growth:** Review performance at the
    Charleston and Greenville stores and identify opportunities to
    improve sales.
-   **Focus on leading categories:** Consider targeted promotions or
    product bundles for Technology & Accessories and Textbooks.
-   **Use rewards insights carefully:** Explore retention campaigns for
    identified rewards customers while respecting customer communication
    preferences.
-   **Test seasonal campaigns:** Use historical monthly patterns to plan
    campaigns, then measure whether they produce incremental results.
-   **Monitor more than revenue:** Where data is available, track profit
    margin, repeat purchases, and campaign response alongside sales.

## Project Deliverables

The project includes the Jupyter Notebook, a presentation of the main
findings, and a video walkthrough explaining the analysis and results.

### Presentation Slides

[View the capstone presentation](https://yearuptemp-my.sharepoint.com/:p:/g/personal/abendanoune_my_yearupunited_org/IQB9rkS9uHzjTq3P2d8rmYQNAZO_RP5jBk8zUmKGNXk96SY?e=yXmlFx)


### Video Presentation

[Watch the capstone walkthrough](https://yearuptemp-my.sharepoint.com/:v:/g/personal/abendanoune_my_yearupunited_org/IQD1DRuMyvP-QL4OMHN4leoqAUjgCajEIaoCfOzL8Fz7kpc?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=MbLt5G)

------------------------------------------------------------------------

*Created as a Year Up United Data Analyst Training Academy capstone
project.*
