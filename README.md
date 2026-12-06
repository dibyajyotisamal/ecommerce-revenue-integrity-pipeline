# E-Commerce Revenue Integrity Pipeline & Return Risk Analysis

An end-to-end Python data engineering and exploratory analytics pipleline built to audit, remediate, and analyse **10,000 raw e-commerce transaction records** across 2025-2026.

By isolating ingestion corruption, deduplicating primary keys, filtering incomplete records, and neutralizing revenue errors before analysis, this pipeline prevented **₹350M in revenue distortion** and surfaced actionable return-risks and demand-distribution insights for Finance, Operations, and Marketing.

---

## Executive Summary & Business Report

| Metric                       | Raw Ingestion(Unfiltered)          | Pipeline output(cleaned) | Business impact                                                                                                            |
| ---------------------------- | ---------------------------------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| **Total Records**            | 10,000                             | 9,338                    | Removed 45 exact duplicates, 99 duplicate `Order_IDs`, 4 future dates, and 514 rows missing `Order_Amount` or `Order_Date` |
| **Gross Reported Revenue**   | ₹365,960,376.91                    | ₹15,413,410.14           | Removed 35 Placeholder values(9,999,999.99) inflating revenue by ₹350.0M                                                   |
| **Net Retained Revenue**     | -                                  | ₹13,147,343.67           | Quantified ₹2,266,066.47 in returned order amount across validated transactions                                            |
| **Average Order Value(AOV)** | ₹37,411.61                         | ₹1,650.61                | Restored true AOV (`₹1,330.16` median) for accurate financial calculations                                                 |
| **Overall Return Rate**      | Unstandardized (12 distinct value) | 15.06%                   | Consolidated mixed boolean/text values while preserving unknown values as NaN                                              |
| **Customer Email Capture**   | 96.27% raw strings                 | 94.53% valid             | Filtered invalid email strings via regex without dropping valid revenue columns                                            |

![Financial Impact of Data Cleaning](reports/figures/05_data_cleaning_financial_impact.png)

---

## Key Analytical Findings ("The So What?")

1.  **Placeholder Outliers Distorted Top-Line Revenue by >2,270%**
    - 35 records contained a system placeholder default of `9,999,999.99`, inflating raw gross revenue by **₹350.0M** (`₹365.96M` raw vs `₹15.41M` clean) and skewing AOV from `₹1,650.61` clean to `₹37,411.61` raw.
    - Comaring **IQR(`Q3 + 1.5*IQR` = ₹3,919)** against **Log Tranformed z-Score (|Z| > 3)** showed that standard IQR over-flags 469 legitimate right-skewed purchases, whereas lof-z-score isolates only the 28 true statistical extremes. Valid high value orders were retained.
      ![Outlier Detection Methods Comparision](reports/figures/02_outlier_detection_methods_comparison.png)

2.  **Payment Channel Return Friction vs Net Retained Revenue**
    - **Net Banking** leads net retained revenue (**₹2.25M**,`1,528 orders`) with the highest AOV (**₹1,704.89**) and lowest return rate (**13.69%**).
    - **Cash on Delivery** suffers the highest return rate (**16.30%**), losing **₹395,761.48** in returned orders, followed by **Credit Card (15.91%)** and **Wallet (15.43%)**
      ![Payment Channels Performance and Returns](reports/figures/06_payment_channels_performance_and_returns.png)
3.  **Spending based on Demography**
    - Core working-age cohort **Mid-Career (`36-50`, ₹4.3M)** and **Senior (`51-65`, ₹3.87M)** generate **53.2%** of total gross revenue across `4,990` orders.
    - Median age imputation (`46`) retained sample size without distorting cohort financial calculations.
      ![Revenue Distribution based on Age-Group](reports/figures/07_age_group_revenue_distribution.png)
4.  **Weekly Demand Patterns & Data Capture Gap**
    - Order volume peaks early in the workweek (**Tuesday**) and tapers off gradually till **Saturday**.
    - Orders with Payment Method as `Unknown` show the highest missing email rate(**8.80%**), whereas UPI achieves the cleanest customer email capture (**95.57%**).
      ![Email Capture vs Payment Method](reports/figures/09_email_capture_vs_payment_channels.png)

---

# Data Cleaning & Missing Value Handling Techniques Used

![Payment Methods Cleaned](reports/figures/03_payment_methods_cleaning.png)

Every column was processed based on data type, statistical distribution, and financial impact:

| Column                | Anomalies Detected                                                           | CLeaning Strategy                                                                                                                                       | Justification                                                                                               |
| --------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **`Order_ID`**        | 45 exact row duplicates, 99 duplicate key entries                            | Standardized uppercase, dropped exact duplicates & entries with duplicate key                                                                           | Strict primary key uniqueness enforced                                                                      |
| **`Customer Age`**    | Text values (`'thirty'`), `'unknown'`, out-of-bound (`-1`,`150`), 250 nulls  | Converted text values to numeric (`'thirty'` -> `30`), enforced age limit (`18-100`), added `Had_Age` column replaced missing values with median (`46`) | Distribution is uniform. median replacement preserves sample size and `Had_Age` tracks value-replaced rows. |
| **`Order_Amount`**    | Currency symbols(`₹`,`,`), 35 placeholder values (`9_999_999.99`), 218 nulls | Removed symbols using regex, converted placeholder/negetive values to NaN and dropped missing entries                                                   | Financial entries can never be replaced by mean/median, incomplete revenue rows are removed.                |
| **`Order_Date`**      | Mixed String format, invalid dates, 4 future dates                           | Parsed using the `format='mixed'`, removed future/invalid records                                                                                       | Ensures accurate monthly/weekly time-series analysis                                                        |
| **`Payment Methods`** | Variable entries for same category(`'cod','cash on delivery'`), 248 nulls    | Mapped variants to proper labels, filled nulls with `Unknown`, cast to `category`                                                                       | Valid records are preserved. Optimised operations                                                           |
| **`Is_Returned`**     | 12 inconsistent variants (`Yes`,`Y`,`1`,`returned`)                          | Standardized to `boolean` (`True`,`False`,`<NA>`)                                                                                                       | unknown return outcomes preserved                                                                           |
| **`Customer_Email`**  | Invalid Strings (`missing-at-symbol.com`), 366 nulls                         | Validated via regex, `Has_Email` column added                                                                                                           | Retain rows with incorrect/no emails                                                                        |

![Outlier Impact Comaprision](reports/figures/01_order_amount_outlier_impact_comparison.png)
![Is_Returned cleaned](reports/figures/04_is_returned_cleaning.png)

---

# Strategic Recommendations

1. **Project Financial Report**

- **Finding:** 35 records with `9,999,999,99` value as `Order_Amount` and 144 duplicate `Order_ID` rows were artificially inflating raw gross revenue by over `₹350M` and skewing AOV by **>2,100%** (`₹36,500+` raw vs `₹1,650.12` after cleaning).
- **Actions:** Enforce schema validation upstream to prevent fallback value(`9,999,999,99`) from getting recorded. And enforcing distinct `Order_ID` as Primary_Key and email format validation in Front-End during entry.

2. **Target High-Friction Payment Channels to minimize revenue loss due to Returns**

- **Finding:** We see an almost equal (+-3%) `Return_Rate` across all Payment Channels, but a Platform wide Return Rate of `13%` is relatively high and will minimize Net_Profit.
- **Action:** Introducing Automated Order Confirmation Prompts via WhatsApp/SMS for high-return channels and high-value orders before dispatching orders from warehouse, can minimize expenses incurring from returned orders.

3. **Optimize Promotion/Marketing around Weekly Demand Curves**

- **Finding:** Order Volume Peaks early in the week (**Tuesday**) and tapers gradually toward **Saturday**.
- **Action:** Schedule major marketing campaigns for **Monday Evening/Tuesday Morning** to capitalize on the high-intent traffic and test weekend-exclusive for **Saturday-Sunday** to improve Order Volume over the weekend.

![Weekly and Monthly Order Comparision](reports/figures/08_weekly_and_monthly_order_comparision.png)

---

# Quickstart & Execution

### Prerequisites

- **Python 3.11+** (pinned via `.python-version`)
- **[`uv`](https://docs.astral.sh/uv/)** (recommended) or standard `pip`

### 1. Clone & Set up Environment

**Option A: Using `uv` (Recommended - uses 'uv.lock' for exact reproducibility)**

```bash
git clone [https://github.com/dibyajyotisamal/ecommerce-revenue-integrity-pipeline.git](https://github.com/dibyajyotisamal/ecommerce-revenue-integrity-pipeline.git)
cd ecommerce-revenue-integrity-pipeline

# Create .venv and install needed dependancies
uv sync --locked
```

**Option B: Using `pip` & `venv`**

```bash
git clone [https://github.com/dibyajyotisamal/ecommerce-revenue-integrity-pipeline.git](https://github.com/dibyajyotisamal/ecommerce-revenue-integrity-pipeline.git)
cd ecommerce-revenue-integrity-pipeline

python -m venv .venv
.venv\Scripts\activate

pip install -e . pytest jupyter
```

### 2. Run the End-to-End Cleaning Pipeline

```bash
# With uv
uv run python run_pipeline.py

#With pip activated .venv
python run_pipeline.py
```

### 3. Run Automated Data Quality Tests

```bash
#With uv
uv run pytest -v

#With pip activated .venv
pytest -v
```

### 4. Explore the Jupyter Notebooks

#### Check the notebooks folder for the Jupyter Notebooks for data quality checks between raw and clean data, as well as a comprehensive analysis of cleaned data.

---

# Folder Structure

```
└── 📁ecommerce-revenue-integrity-pipeline
    └── 📁data
        └── 📁processed
            └── ecommerce_orders_clean.csv
        └── 📁raw
            └── ecommerce_orders_data.csv
    └── 📁notebooks
        ├── 01_data_quality_check.ipynb
        └── 02_revenue_and_returns_eda.ipynb
    └── 📁reports
        └── 📁figures
            ├── 01_order_amount_outlier_impact_comparison.png
            ├── 02_outlier_detection_methods_comparison.png
            ├── 03_payment_methods_cleaning.png
            ├── 04_is_returned_cleaning.png
            ├── 05_data_cleaning_financial_impact.png
            ├── 06_payment_channels_performance_and_returns.png
            ├── 07_age_group_revenue_distribution.png
            ├── 08_weekly_and_monthly_order_comparision.png
            └── 09_email_capture_vs_payment_channels.png
    └── 📁src
        ├── __init__.py
        ├── config.py
        └── pipeline.py
    └── 📁test
        └── test_pipeline.py
    ├── .gitignore
    ├── .python-version
    ├── LICENSE
    ├── pyproject.toml
    ├── README.md
    ├── run_pipeline.py
    └── uv.lock
```
