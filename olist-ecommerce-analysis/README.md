# Olist E-Commerce Performance Analysis
**Tools:** Alteryx · Tableau Public  
**Dataset:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) — 100k+ orders (2016–2018)

---

## Business Questions
1. Which states generate the most revenue and where is demand concentrated?
2. Which product categories drive revenue vs. order volume?
3. Which categories carry the highest average order value (premium pricing)?
4. Which categories have high freight costs relative to revenue (margin risk)?
5. Does payment method affect customer satisfaction?

---

## Project Structure

```
olist-ecommerce-alteryx-tableau-analysis/
├── workflows/
│   └── olist_pipeline.yxmd
├── output/
│   ├── output.xlsx               # 100,649 rows — orders, payments, reviews
│   └── category_analysis.xlsx   # 3,119 rows — category × state × payment type
├── screenshots/
│   ├── workflow.png
│   ├── dashboard1.png
│   └── dashboard2.png
└── README.md
```

---

## Data Pipeline (Alteryx)

A single workflow blending 7 source files across two output branches:

**Inputs:**
- `olist_customers_dataset.csv`
- `olist_orders_dataset.csv` — filtered to **delivered** orders only
- `olist_order_payments_dataset.csv` — summarized to one row per order
- `olist_order_reviews_dataset.csv`
- `olist_order_items_dataset.csv`
- `olist_products_dataset.csv`
- `product_category_name_translation.csv`

**Branch 1 Output:** `output.xlsx` — 100,649 rows, 11 fields

**Branch 2 Output:** `category_analysis.xlsx` — 3,119 rows grouped by category × state × payment type

### Automation
The entire pipeline — joining 7 files, filtering, summarizing, and producing two clean outputs — runs in **under 4 seconds** with a single click. Replacing any source file and re-running the workflow automatically regenerates both outputs with zero manual intervention. This eliminates repetitive Power Query or Excel-based data preparation and ensures both Tableau dashboards stay in sync with the latest data.

---

## Dashboards (Tableau Public)

### Dashboard 1 — Overview
 [View Live Dashboard](https://public.tableau.com/app/profile/ajay.singh7629/viz/OlistSalesDashboard_17759379439950/Dashboard1)

| View | Description |
|---|---|
| Total Revenue by State | Choropleth map of Brazil — SP dominates with 42k orders |
| Top Categories by Revenue | health_beauty leads at R$1.27M total revenue |
| Order Volume by Category | bed_bath_table leads by volume (11,685 orders) |
| Review Score by Payment Type | All payment types score 4.1–4.2 — satisfaction is consistent |

### Dashboard 2 — Category Deep Dive
 [View Live Dashboard](https://public.tableau.com/app/profile/ajay.singh7629/viz/OlistSalesDashboard_17759379439950/Dashboard2)

| View | Description |
|---|---|
| Top Categories by Revenue | Revenue leaders vs volume leaders tell different stories |
| Avg Order Value by Category | Computers lead at R$1,078 AOV — premium niche |
| Freight Cost % of Revenue | home_comfort_2 at 51% freight ratio — margin risk flag |
| Volume vs AOV Scatter | Quadrant view separating premium, mass market, and underperformers |

---

## Key Insights

- **São Paulo dominates** — SP generates the highest revenue by a significant margin, followed by RJ and MG
- **Health & beauty is the top revenue category** (R$1.27M) and second by volume — consistent performer across both dimensions
- **Bed & bath leads by volume** (11,685 orders) but not by revenue — indicating a low AOV, high frequency purchase pattern
- **Computers have the highest AOV** (R$1,078) but low order volume — a premium niche category
- **Watches & gifts generates high revenue from moderate volume** — mid-ticket, reliable category
- **home_comfort_2 and flowers have freight costs exceeding 45% of revenue** — significant margin risk requiring pricing review
- **Payment method has no meaningful impact on satisfaction** — all types score between 4.11 and 4.24, suggesting delivery and product quality drive reviews, not checkout experience

---

## How to Run

1. Download the Olist dataset from [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
2. Open `.yxmd` files in Alteryx Designer
3. Update input file paths to match your local directory
4. Run Workflow 1 first, then Workflow 2
5. Output files will be generated in your specified output directory

---

*Analysis by Ajay Singh Bora | [Portfolio](https://ajayborasingh.github.io)*
