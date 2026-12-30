# Supply Chain Dataset Analysis (Exploratory Data Analysis)

## Problem Statement

Supply chain data links products, suppliers, manufacturing and logistics. This project analyses 100 SKUs (24 columns) to find what affects revenue, cost, quality and delivery speed, and to recommend actions. Such analysis is relevant to logistics companies like Delhivery, Mahindra Logistics, Blue Dart and LogiNext Solutions.

## Approach

1. Data quality checks and feature engineering (profit margin, inventory burden, total lead time, cost efficiency ratio)
2. Univariate, bivariate and multivariate analysis
3. Lifecycle analysis using lead times and manufacturing durations
4. Hypothesis testing (Kruskal-Wallis and chi-square, α = 0.05)
5. Business recommendations

## Summary of Findings

- **Revenue:** the median is about 6,006 per SKU. The top 20% of SKUs bring in only about 32% of revenue.
- **Quality:** 36% of SKUs failed inspection, 41% are pending and only 23% passed. 32% have a defect rate above 3%.
- **Suppliers:** Supplier 4 has the highest failure rate (67%). Supplier 1 has the lowest average defect rate (1.80%).
- **Transport:** Road is the fastest (4.7 days on average). Sea is the cheapest to ship but the slowest (7.1 days).
- **Pricing:** price does not rise with manufacturing cost, and costlier items have somewhat lower margins.
- **Production:** larger batches show no economies of scale in unit cost or defect rate.
- **Inventory:** 17 SKUs have 10 units or fewer in stock, including 4 top-selling ones.

## Recommendations

- Audit Supplier 4 and agree on a quality improvement plan.
- Clear the pending inspection backlog.
- Restock high-selling, low-stock SKUs and set reorder points.
- Use Road for urgent orders and Sea for non-urgent ones.
- Review the pricing of high-cost products.

## Repository Contents

| File | Description |
|---|---|
| `Supply_Chain_EDA.ipynb` | Analysis notebook |
| `supply_chain_data.csv` | Original dataset |
| `README.md` | Project guide |
| Presentation (`.pptx` or `.pdf`) | Summary of findings |

## How to Run

```bash
pip install numpy pandas matplotlib seaborn scipy jupyter
jupyter notebook Supply_Chain_EDA.ipynb
```

Keep the CSV file in the same folder as the notebook.

## Assumptions and Limitations

- A defect rate above 3% is treated as critical, and stock of 10 units or fewer as low.
- `Lead times` is used as the main lead time; the dataset also has a separate `Lead time` column.
- The profit margin follows the formula in the problem statement and may overstate margins if costs are per unit.
- The dataset is small and has no dates, so findings are indicative.
