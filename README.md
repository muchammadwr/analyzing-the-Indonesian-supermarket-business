# Analyzing the Indonesian Supermarket Business

# Project Background

**Synthetic Store Indonesia** is a supermarket retail business operating across Indonesia, with transaction data spanning **2014 to 2017**. The company sells products across multiple categories (including Technology), ships orders via several methods (Standard Class, Second Class, First Class, Same Day), and serves customers across multiple regions and cities.

As the data analyst supporting this business, the company lacked a clear view of sales performance across periods, regions, cities, product categories, and shipping methods. Data quality issues also limited the reliability of any analysis, and the drivers of profit remained unclear. The business therefore needed a cleaned dataset, an interactive dashboard, and predictive modeling to support accurate, data-driven decisions.

Insights and recommendations are provided on the following key areas:

- **Category 1: Sales Trend & Seasonality** — how sales value evolved from 2014 to 2017 and which month saw the highest sales.
- **Category 2: Regional & City Performance** — the proportion of orders by region and which city generated the highest sales.
- **Category 3: Product Category Performance** — the sales proportion for each product category.
- **Category 4: Shipping & Profit Prediction** — the most frequently used shipping method and the estimated profit from the store's sales.

Data cleaning and analysis were performed in Google Sheets using `QUERY()` syntax. An interactive Looker Studio dashboard used to report and explore sales trends can be found here: **[Synthetic Store Indonesia Dashboard](https://datastudio.google.com/reporting/bd8c4a34-bf0b-47e3-a728-d2ec0e7424bc)**.

A brief write-up of the project can be found here: **[Project Brief](https://docs.google.com/document/d/1ENzdogq8f2CabRVvsLWfrCvI3xdWz33cZfSSKAIrAOU/edit?usp=sharing)**.

Presentation slides summarizing findings and recommendations can be found here: **[Presentation Slides](https://docs.google.com/presentation/d/1ZdFLOXARz3iX8MGLO6Z_EeDkSZvVzQeK-7Gkdu6z7ak/edit?usp=sharing)**.

Tools used throughout this project:

- **Google Sheets:** data cleaning and analysis using `QUERY()`.
- **Looker Studio:** interactive sales dashboard.
- **Orange Data Mining:** profit prediction and model evaluation.
- **Google Slides:** presentation of findings and recommendations.

---

# Data Structure & Initial Checks

The dataset consists of supermarket transaction records (order date, shipping date, shipping method, region, city, postal code, product category, sales value, quantity, and profit) covering 2014–2017. Before analysis, the data was cleaned in Google Sheets by:

- Removing duplicate records (dropped entirely).
- Completing missing shipping dates.
- Completing missing postal codes.
- Standardizing inconsistent and missing city names (handling both formatting inconsistency, e.g. "Jakarta" vs "JAKARTA", and null values in a single formula).

Every cleaned column was stored in a new column using a `clean_` prefix (e.g. `clean_tanggal_pengiriman`, `clean_kode_pos`, `clean_kota`), so the original raw values remain available for traceability while all analysis references the cleaned versions.

The overall project workflow, from raw data to final insights, is shown below:

```mermaid
flowchart TD
    A([Raw Data]) --> B([Data Cleaning])
    B --> C([Data Analysis])
    C --> D([Dashboard])
    C --> E([Predictive Modeling])
    D --> F([Insights and Recommendations])
    E --> F

    classDef process fill:#E8F1FF,stroke:#2563EB,stroke-width:2px,color:#111827
    classDef output fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#111827

    class A,B,C,D,E process
    class F output
```

---

# Executive Summary

### Overview of Findings

Between 2014 and 2017, overall sales grew from approximately **IDR 7.3 billion to IDR 11 billion**, but that growth was concentrated rather than broad-based: the **Central** region alone accounted for **38.8%** of order volume, the **Technology** category generated **36.3%** of total sales (IDR 12.60 billion), and **Balikpapan** stood out as the single highest-selling city (IDR 4.1 billion). For a CEO, the key takeaway is that a small number of drivers — one region, one category, one city, and a predictable year-end sales spike — are responsible for a disproportionate share of performance, which is both an opportunity to double down on and a concentration risk to monitor.

<img src="./images/dashboard.png" width="100%">

---

# Insights Deep Dive

### Category 1: Sales Trend & Seasonality

* **Overall growth with a 2015 dip.** Total sales grew overall from approximately **IDR 7.3 billion in 2014 to IDR 11 billion in 2017**, despite a slight decline in **2015** that temporarily interrupted the upward trend.

* **Strong year-end seasonality.** **November 2017** recorded the highest monthly sales of the entire 2014–2017 period, reaching approximately **IDR 1.8 billion** — indicating a predictable, recurring year-end demand spike.

* **2015 decline still needs root-cause analysis.** The dip in 2015 has been identified but not yet explained; it should be broken down by region, category, city, and customer segment to determine whether it was a one-off event or a recurring risk.

[Visualization: monthly/yearly sales trend line chart, 2014–2017]

### Category 2: Regional & City Performance

* **Central region dominates order volume.** The **Central** region recorded the highest sales quantity at **14.8 thousand units**, representing approximately **38.8%** of total order volume — more than a third of all orders coming from a single region.

* **Balikpapan leads city-level sales.** **Balikpapan** generated the highest sales value of any city, at approximately **IDR 4.1 billion**, making it the strongest single-city performer in the dataset.

* **Concentration creates both opportunity and risk.** Because performance is concentrated in one region and one city, inventory, marketing, and distribution investment can be prioritized there for efficiency, while targeted campaigns are still needed to lift lower-performing regions and reduce overall dependency.

[Visualization: sales/order proportion by region and by city]

### Category 3: Product Category Performance

* **Technology leads category contribution.** The **Technology** category contributed the largest sales proportion at **36.3%**, generating approximately **IDR 12.60 billion** — the single largest revenue driver among all product categories.

* **Other categories represent cross-sell potential.** With Technology capturing over a third of sales, the remaining categories represent an opportunity for growth through bundling and cross-selling rather than direct competition with the leading category.

* **Category leadership should be protected, not just grown elsewhere.** Given how much revenue depends on Technology, maintaining its product availability and marketing support is as important as growing other categories.

[Visualization: sales proportion by product category]

### Category 4: Shipping & Profit Prediction

* **Standard Class is the dominant shipping choice.** **Standard Class** was the most frequently used shipping method, accounting for approximately **6,000 orders** — the clear preference over faster shipping options, making its cost, speed, and service quality a priority to monitor.

* **Gradient Boosting is the most accurate profit model overall.** Among three regression models tested, **Gradient Boosting** achieved the best overall performance, with the lowest RMSE of **1,764,919.626** and the highest R² of **0.764**.

* **Random Forest has the smallest average error.** **Random Forest** recorded the lowest MAE of **331,784.530**, indicating the smallest average absolute prediction error, even though its RMSE and R² were not the best overall.

* **Model tracks actual profit closely but underestimates it.** The current model estimates profit at **IDR 819.20 million**, compared with an actual profit of **IDR 888.81 million** — an underprediction of approximately **7.83%**, which should be factored into forward-looking profit planning.

The modeling process uses `profit` as the target variable and compares three regression algorithms, evaluated using RMSE, MAE, and R² through the **Test & Score** and **Predictions** widgets in Orange:

| Model              |          RMSE |         MAE |    R² |
| ------------------ | ------------: | ----------: | ----: |
| Random Forest       | 2,061,889.618 | 331,784.530 | 0.678 |
| Linear Regression   | 3,029,876.981 | 904,548.643 | 0.304 |
| Gradient Boosting   | 1,764,919.626 | 423,414.405 | 0.764 |

[Visualization: shipping method distribution, and actual vs. predicted profit comparison]

---

# Recommendations

Based on the insights and findings above, we would recommend the leadership team to consider the following:

* Sales consistently peak in November, with an unexplained decline in 2015. **Prepare inventory and marketing campaigns two to three months before November to capture peak demand, while analyzing the causes of the 2015 decline by region, category, city, and customer segment.**

* The Central region and Balikpapan city far outpace all others in order volume and sales value. **Allocate more stock and promotional budget to the Central region and Balikpapan based on their strong performance, while developing targeted campaigns to improve lower-performing regions.**

* Technology is the leading category by a wide margin. **Protect Technology product availability and introduce bundled offers with lower-performing categories to grow overall category mix without cannibalizing the top performer.**

* Standard Class is the overwhelmingly preferred shipping method. **Review Standard Class delivery costs, speed, and service quality regularly to maintain customer satisfaction while controlling expenses, since it affects the majority of order fulfillment.**

* Gradient Boosting outperforms other models for profit prediction but still underpredicts actual profit by ~7.8%. **Deploy Gradient Boosting as the primary profit-prediction model, retrain it regularly with new transaction data, and monitor actual versus predicted profit through a dashboard to track and correct for its underprediction bias.**

---

# Assumptions and Caveats

Throughout the analysis, multiple assumptions were made to manage challenges with the data. These assumptions and caveats are noted below:

* **Duplicate records were dropped entirely** rather than merged or flagged, treating any repeated transaction as a data entry error rather than a legitimate repeat order.

* **Missing shipping dates (`tanggal_pengiriman`) were completed** and stored in `clean_tanggal_pengiriman`; the specific imputation method used should be noted here for full reproducibility.

* **Missing postal codes (`kode_pos`) were completed** and stored in `clean_kode_pos`; the specific imputation method used should be noted here for full reproducibility.

* **City name inconsistencies (formatting and missing values) were standardized in a single formula** (`clean_kota`); any city name variant not anticipated by that formula could still be misclassified.

* **All underlying data is synthetic**, used only for analytical and educational purposes; absolute figures (e.g., IDR values) should be interpreted as illustrative of analytical technique rather than real business performance.

---

## Author

**Muchammad Wildan Alkautsar** — Data Analyst