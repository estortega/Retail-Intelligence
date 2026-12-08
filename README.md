# Retail Intelligence: From Transactions to Business Decisions

An end-to-end retail analytics project using PostgreSQL, Python, Excel, and Tableau to evaluate sales performance, profitability, product performance, and regional trends.

## Executive Dashboard

Explore the interactive Tableau dashboard:

**[View the Retail Intelligence Dashboard on Tableau Public](https://public.tableau.com/app/profile/esteban.ortega7288/viz/Book1_17956611552530/RetailIntelligenceDashboard)**

![Retail Intelligence Executive Dashboard](images/retail_dashboard.png)

## Project Overview

The goal of this project is to turn transactional retail data into practical business insights. The analysis focuses on overall performance, category and subcategory profitability, product-level losses, regional differences, and the relationship between discounts and profit.

### Business Questions

- How are sales and profit performing overall?
- Which product categories and subcategories contribute most to profit?
- Which products and subcategories are generating losses?
- How does profitability vary across regions?
- How are discounts associated with sales and profit?
- What areas should the business investigate to improve profitability?

## Tools & Technologies

- **PostgreSQL:** SQL queries, aggregations, and profitability analysis.
- **Python (pandas):** Data inspection, cleaning, validation, and exploratory analysis.
- **Microsoft Excel:** KPI reporting and executive dashboard.
- **Tableau Public:** Interactive data visualization and dashboard publishing.
- **GitHub:** Version control and project documentation.

## Dataset

The analysis uses the Sample Superstore dataset, containing **9,994 records and 21 columns**, with transaction data from **2014–2017**.

The dataset includes order and shipping dates, customer and geographic information, product categories, sales, quantity, discounts, and profit.

The raw dataset is not stored in this repository. To reproduce the analysis, obtain the same Sample Superstore dataset used for this project and update the input file path in the Python notebook to match its location. The SQL analysis should be run against the corresponding data loaded into PostgreSQL.

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Records | 9,994 |
| Orders | 5,009 |
| Sales | $2,297,201.07 |
| Profit | $286,397.79 |
| Overall Profit Margin | 12.47% |

## Key Business Findings

### 1. Category Performance

| Category | Sales | Profit | Profit Margin |
|---|---:|---:|---:|
| Technology | $836,154.10 | $145,455.66 | 17.40% |
| Office Supplies | $719,046.99 | $122,490.88 | 17.04% |
| Furniture | $741,999.98 | $18,451.25 | 2.49% |

**Finding:** Furniture generated substantial sales but had a much lower profit margin than Technology and Office Supplies.

### 2. Subcategory Profitability

The three lowest-profit subcategories were:

| Subcategory | Profit |
|---|---:|
| Tables | -$17,725.59 |
| Bookcases | -$3,472.56 |
| Supplies | -$1,188.99 |

**Finding:** Tables had the largest total loss among the subcategories analyzed, making it an important area for further investigation.

### 3. Regional Performance

For Tables, Bookcases, and Supplies combined:

| Region | Profit | Profit Margin |
|---|---:|---:|
| West | $462.15 | 0.33% |
| South | -$3,281.66 | -5.20% |
| Central | -$6,219.48 | -8.55% |
| East | -$13,348.15 | -14.24% |

**Finding:** The West was slightly profitable across these three subcategories, while the East had the largest combined loss.

### 4. Product-Level Performance

The Lexmark MX611dhe Monochrome Laser Printer had the largest dollar loss among the products highlighted in this analysis:

- Sales: $16,829.90
- Profit: -$4,589.97
- Average discount: 40%

The Eureka Disposable Bags for Sanitaire Vibra Groomer I Upright Vac had a very low profit margin:

- Sales: $1.62
- Profit: -$4.47
- Profit margin: -275.93%

**Finding:** Looking at both total dollar profit and profit margin helps distinguish high-impact losses from products with very small sales.

## Business Recommendations

1. **Review Furniture profitability.** Investigate pricing, costs, and discount practices, especially within the Tables subcategory.
2. **Prioritize high-impact loss-making products.** Review products with substantial dollar losses to determine whether pricing, costs, or assortment decisions should be revisited.
3. **Investigate regional differences.** Examine the factors contributing to the East's losses across Tables, Bookcases, and Supplies.
4. **Evaluate discount performance.** Analyze discount levels alongside profit before making changes to promotional strategies.
5. **Monitor profitable categories.** Continue tracking Technology and Office Supplies as major contributors to overall profit.

These findings highlight relationships and areas for investigation; they do not, by themselves, prove that discounts or regional practices caused the observed losses.

## Repository Structure

| Path | Description |
|---|---|
| `python/superstore.ipynb` | Python notebook for data inspection and analysis |
| `sql/retail_analysis.sql.txt` | SQL queries for retail performance analysis |
| `excel/Retail_Intelligence_Dashboard.xlsx` | Excel dashboard and KPI reporting |
| `images/retail_dashboard.png` | Executive dashboard preview |
| `.gitignore` | Files and directories excluded from version control |

## Reproducing the Analysis

1. Obtain the Sample Superstore dataset used for this analysis. The raw data file is not included in this repository.
2. Open `python/superstore.ipynb` and update the dataset path in the notebook to the location of your downloaded file.
3. Run the notebook cells to inspect, prepare, and analyze the data.
4. Load the dataset into PostgreSQL and run the queries in `sql/retail_analysis.sql.txt`.
5. Open the Excel workbook in `excel/Retail_Intelligence_Dashboard.xlsx` to review the KPI reporting and dashboard.
6. Explore the published [Tableau dashboard](https://public.tableau.com/app/profile/esteban.ortega7288/viz/Book1_17956611552530/RetailIntelligenceDashboard).

## Conclusion

This project demonstrates an end-to-end analytics workflow, from working with transactional data and validating it to querying business performance, building dashboards, and communicating findings.

By combining SQL, Python, Excel, and Tableau, the analysis highlights where sales are strong, where profitability is under pressure, and which areas deserve further business investigation.
