# Kazakhstan Automotive Market & Mercur Auto Analysis (2019)

End-to-end data preprocessing, exploratory data analysis (EDA), and competitive market positioning for **Mercur Auto** based on Kazakhstan new car sales data (January–September 2019).

## Project Goals

- **Engineering goal:** Clean and standardize raw operational dealer records into a BI-ready dataset and encapsulate the pipeline into a reusable Python script.
- **Analytical goal:** Analyze the overall Kazakhstan automotive market, evaluate Mercur Auto's market share and KPIs, identify anomalies, and propose growth strategies.

## Project Structure

```text
kazakhstan-auto-market-analysis/
├── data/
│   └── processed/
│       └── autokz2019_clean.csv       # Final cleaned BI-ready dataset
├── notebooks/
│   └── mercur_auto_eda.ipynb          # Full preprocessing walkthrough, EDA & visualizations
├── reports/
│   └── mercur_auto_market_report.md   # Analytical report for management
├── src/
│   └── clean_data.py                  # Automated data cleaning pipeline
├── pyproject.toml
├── uv.lock
└── README.md

Key Findings
Market overview: 35,166 vehicles sold totaling $815.2M (21,261 cleaned records out of 39,966 raw rows). Weighted average price is $23,182 (median $20,700). Lada leads with 31.5% volume share; Almaty (21.8%) and Nur-Sultan (16.2%) account for 38% of total sales.

Mercur Auto position: 394 vehicles sold — 1.12% volume share and 1.85% revenue share, driven by a high average price of $38,380 (+65.6% above market average).

Strengths: 100% market exclusivity for Porsche (52 units) and Audi (48 units), 28.05% share in Volkswagen (294 units), and a 3.27% share in Almaty.

Risks & anomalies: Sharp 6x drop in monthly sales starting June 2019 (from ~69 units/month in Jan–May down to 8–16 units/month in Jun–Sep), high geographic concentration (63.7% in Almaty, present in only 6 of 26 regions), and minimal presence in commercial vehicles (2.03% vs 9.98% market share).

Quick Start
This project uses uv for dependency management.

# 1. Clone the repository
git clone [https://github.com/ADePopov/kazakhstan-auto-market-analysis.git](https://github.com/ADePopov/kazakhstan-auto-market-analysis.git)
cd kazakhstan-auto-market-analysis

# 2. Install dependencies from uv.lock
uv sync

# 3. Run the automated data cleaning script
uv run python src/clean_data.py

# 4. Launch Jupyter Notebook
uv run jupyter notebook notebooks/mercur_auto_eda.ipynb