# ESG-and-Financial Performance: Insights for Investors

## 📑TABLE OF CONTENT
*   ![ESG-and-financial-performance OVERVIEW](https://github.com/Oyeniji/esg-and-financial-performance/edit/main/README.md#esg-and-financial-performance-overview)
*   ![DATA SOURCE](https://github.com/Oyeniji/esg-and-financial-performance/edit/main/README.md#datasource)
*   ![TOOLS](https://github.com/Oyeniji/esg-and-financial-performance/edit/main/README.md#%EF%B8%8Ftools)
*   ![OBJECTIVES & KEY PERFORMANCE INDICATORS](https://github.com/Oyeniji/esg-and-financial-performance/edit/main/README.md#objectives--key-performance-indicators)
*   ![DATA CLEANING](https://github.com/Oyeniji/esg-and-financial-performance/edit/main/README.md#data-cleaning)
*   ![DATA PREPROCESSING](https://github.com/Oyeniji/esg-and-financial-performance/edit/main/README.md#%EF%B8%8Fdata-preprocessing)
*   ![DATA ClEANING LOG](https://github.com/Oyeniji/esg-and-financial-performance/edit/main/README.md#data-cleaning-log)
*   ![KEY QUESTIONS](https://github.com/Oyeniji/esg-and-financial-performance/edit/main/README.md#key-questions_)
*   ![DATA ANALYSIS](https://github.com/Oyeniji/esg-and-financial-performance/edit/main/README.md#data-analysis)
*   ![DASHBOARD](https://github.com/Oyeniji/esg-and-financial-performance/edit/main/README.md#dashboard)
*   ![KEY FINDINGS](https://github.com/Oyeniji/esg-and-financial-performance/edit/main/README.md#-key-findings)
*   ![RECOMMENDATIONS](https://github.com/Oyeniji/esg-and-financial-performance/edit/main/README.md#recommendations)
*   ![ASSUMPTIONS](https://github.com/Oyeniji/esg-and-financial-performance/edit/main/README.md#assumptions)
*   ![LIMITATIONS](https://github.com/Oyeniji/esg-and-financial-performance/edit/main/README.md#limitations)
  
##  ESG-and-financial-performance OVERVIEW
An Excel capstone project analysing 1,000 anonymised companies over 11 years (2015–2025) to test whether ESG performance predicts financial performance, and what a sustainability-focused investment firm should tell its clients.
##  📂DATASOURCE
The dataset was gotten from anonymised teaching dataset, not a licensed commercial feed.
##  🛠️TOOLS
*   Microsoft Excel (Data cleaning, Excel Tables, PivotTables, `CORREL()`, conditional formatting, slicers, dashboard.
## 🎯OBJECTIVES & KEY PERFORMANCE INDICATORS
OBJECTIVES
* **Familiarise** with the dataset — describe its structure, columns, time span, and what each column can and cannot tell us.
* **Clean and prepare** the data — handle missing/inconsistent values, duplicates, extreme scores and out-of-range years; format as an Excel Table; log every change and reason.
* **Develop key questions** — turn the firm's vague request into at least five specific, answerable questions on trends, comparisons and relationships.
* **Analyse in Excel** — use PivotTables, `CORREL()` and conditional logic to answer each question.
* **Build an interactive dashboard** — KPI cards, at least five charts, and slicers/timeline that support one coherent narrative.
* **Report insights and recommendations** — state findings, confidence, and what the firm should do or tell clients.

KEY PERFORMANCE INDICATORS
* Total Profit - $33.37M
* Total Revenue - $209.99M
* Average ESG Score - 55.30
* Average Profit Margin - 11.90%
* Total Carbon Emissions - 13.94B
* Average Growth Rate - 4.38%

##  🧹DATA CLEANING
![ESG and Financial performance Raw dataset](https://github.com/Oyeniji/esg-and-financial-performance/blob/main/ESG%20and%20Financial%20Performance-raw%20dataset.png)

> Click the image above to see a preview of the raw dataset.

##  ⚙️DATA PREPROCESSING
![ESG and Financial performance Clean dataset](https://github.com/Oyeniji/esg-and-financial-performance/blob/main/ESG%20and%20Financial%20Performance-%20clean%20dataset.png)

> Click the image above to see a preview of the cleaned dataset.

## DATA CLEANING LOG
![ESG and Financial performance Cleaning log](https://github.com/Oyeniji/esg-and-financial-performance/blob/main/ESG%20and%20Financial%20Performance-cleaning%20log.png)

##  DATA ANALYSIS
![ESG and Financial performance Pivot table](https://github.com/Oyeniji/esg-and-financial-performance/blob/main/ESG%20%20and%20Financial%20Performance%20pivot%20table.png)

> Click the image above to see a preview of the pivot table.

##  📊DASHBOARD
![ESG and Financial performance Dashboard](https://github.com/Oyeniji/esg-and-financial-performance/blob/main/ESG%20and%20Financial%20performance%20Dashboard.png)

> Click the image above to see a preview of the final dashboard. preview of the final dashboard.

## KEY QUESTIONS
* Which industry has the highest total profit?
* Which region generates the highest total revenue?
* Which industry contributes most to carbon emissions?
* How does profit change over the years?
* Which companies show the highest ESG performance?
* What is the relationship between ESG dimensions and profit?

## 🔍 KEY FINDINGS
* **Technology dominates profit:** $26,182.18M — far ahead of Energy ($1,855.97M), Finance ($1,806.22M) and Healthcare ($1,379.79M). The lowest: Transportation ($167.55K), Retail ($210.26K), Utilities ($434.22K).
* **Revenue is geographically concentrated:** Latin America = $130.82M of $209.99M, vs Africa at $8.60M.
* **ESG ≠ profit:** correlations of **0.018** (Social), **0.015** (Environment) and **−0.006** (Governance) — effectively zero.
* **Profit is volatile, not trending:** a 2021 spike to $22.5M followed by a crash to $788.34K in 2022; 2025 forecast $870.76K.
* **Energy is the worst polluter by far:** 9.52B tonnes — 6× Utilities (1.52B) — while ranking only second in profit. Energy carries a disproportionate environmental cost for its financial return compared with Technology.
* **Top ESG performers** (Company_709 at 1483.3, Company_813 at 1451.5, Company_211 at 1360.7) sit far above the dataset average of 55.30

## Recommendations

* **Prioritise Technology** — best financial return with far lower pollution than Energy.
* **Interrogate Energy's environmental cost** — demand emissions reduction plans before further investment.
* **Reduce geographic concentration risk** — grow Oceania, North America and Africa.
* **Investigate the 2021 profit anomaly** — don't budget on a repeat of it.
* **Benchmark top ESG performers internally** — study Company_709, Company_813, Company_211.
* **Fix margin efficiency in weak sectors** — Manufacturing, Utilities, Retail, Transportation.

## Assumptions

* No units or currency stated in the source. Assumed: Revenue and MarketCap in **millions USD**; Carbon in **tCO₂e**; Water in **m³**; Energy in **MWh**.
* Company names are anonymised placeholders — findings are practice insights, not claims about real companies.
* Blanks were set to 0 and flagged; averages including filled zeros are biased downward.
* The first-year (2015) `GrowthRate` is structurally blank — not real 0% growth.

## Limitations
* No units/currency stated — all money and environmental comparisons rest on the assumptions above.
* Anonymised names — nothing here describes a real firm.
* 0-fill understates averages (Zero_Flag`).
* 2015 `GrowthRate` structurally blank.
* ESG scores cluster at the ceiling (many at exactly 100) — may hide real differences.
* **Correlation is not causation** — even a strong correlation would not prove ESG causes profit.

### 📫 Connect with me:
*   **Email:** barakatooyeniji@gmail.com

