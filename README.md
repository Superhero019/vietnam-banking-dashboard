# Vietnam Banking Sector Performance & CAMELS Dashboard (2020–2024)

An interactive 4-page **Power BI** executive dashboard benchmarking **29 Vietnamese commercial banks** across the 2020–2024 credit cycle using the **CAMELS** financial evaluation framework.

### Live Interactive Links
- **Power BI Live Dashboard (Full Interactive):** [Open Dashboard on Power BI](https://app.powerbi.com/view?r=eyJrIjoiZjViODQzY2MtMTZlMi00OTRhLThiNDItZThmOTlmOTFjODg5IiwidCI6ImRmODY3OWNkLWE4MGUtNDVkOC05OWFjLWM4M2VkN2ZmOTVhMCJ9)
- **GitHub Pages Portfolio Wrapper** *(includes standalone HTML/Chart.js backup)*: [https://superhero019.github.io/vietnam-banking-dashboard/](https://superhero019.github.io/vietnam-banking-dashboard/)

---

## Executive Overview & Key Insights

Analyzing **29 commercial banks** across 4 peer groups — **State-Owned (Big 4)**, **Large Private JSB**, **Mid & Small JSB**, and **Other JSB** — across 5 reporting periods (`Q4.2020` – `Q2.2024`):

- **Sustained Sector Expansion:** Total sector assets grew **51.7%** from **11,507.7T VND** (`Q4.2020`) to **17,454.2T VND** (`Q2.2024`), led by the Big 4 banks (**8,588.4T VND**, ~49% market share).
- **Profitability Divergence:** In `Q2.2024`, **Large Private JSBs** led sector profitability with an average **ROE of 20.21%** and **NIM of 3.94%** (vs. **18.43%** ROE and **2.83%** NIM for **Big 4**). Top ROE leaders: **LPB (26.06%)**, **HDB (25.62%)**, and **MBB (23.17%)**.
- **Rising Credit Stress & Buffer Compression:** Average sector **NPL** climbed from **1.54%** (`Q4.2021`) to **3.52%** (`Q2.2024`), while average **LLR (Bad Debt Coverage)** compressed from **122.5%** to **71.7%**. **Big 4** retained much stronger buffers (**144.4%** avg LLR; **VCB** led the sector at **213.2%**).
- **Tightening Liquidity:** Average **LDR** rose steadily from **81.6%** (`Q4.2020`) to **91.1%** (`Q2.2024`), surpassing the **85% SBV benchmark** reference line as loan growth outpaced customer deposit growth.

> **Data Note:** Income-statement flows (e.g., `NPAT`, `NII`) in `Q2.2024` represent **H1 (6-month)** cumulative figures, whereas `Q4.2020–Q4.2023` represent full-year (12-month) results. Key ratios (`ROE`, `ROA`, `NIM`, `Credit Cost`) are annualized. One bank exited full reporting after `Q4.2021` (`n = 28` from `Q4.2022–Q2.2024`).

---

## Dashboard Structure (4 Pages)

| Page | Focus | Key Visuals |
| :--- | :--- | :--- |
| **1. Overview** | Sector Scale & Mix | 4 KPI Cards (`Assets`, `NPAT`, `ROE`, `NPL`), 5-Period Big 4 vs. Large Private Column Chart, Asset & Deposit Share Donuts, Loans vs. Deposits (Top 6), `YOEA` vs. `COF` by Group |
| **2. Profitability** | Earnings & Efficiency *(E • M)* | `ROE`, `ROA`, `NIM`, `CIR` KPIs, Margin Trend (`YOEA`, `COF`, `NIM`), Top ROE Banks, Lowest `CIR` Efficiency Ranking, `ROE` vs. `NIM` by Group |
| **3. Asset Quality** | Credit Risk *(A)* | `NPL`, `LLR`, `Credit Cost`, Loans KPIs, `NPL` vs. `LLR` Dual-Axis Trend, Top `LLR` Buffers, Risk vs. Return Scatter (`NPL` vs. `ROE`, sized by Assets), `NPL` vs. `Credit Cost` |
| **4. Liquidity & Peer** | Liquidity & Scorecard *(C • L)* | Deposits, Loans, `LDR`, Assets KPIs, `LDR` vs. **85% SBV Cap**, Loan vs. Deposit Growth (Top 8), Interactive **CAMELS Scorecard Table**, 5-Year Trajectory for Selected Bank |

---

## Data Engineering & Model Architecture

The raw multi-sheet workbook contained 11.7 MB of mixed tabs, blank rows, whitespace inconsistencies, and misaligned H1 vs. full-year growth calculations. It was cleaned and transformed via Python into a compact **316 KB Star Schema** (`Vietnam_Banking_Clean_BI.xlsx`):

- **`Dim_Bank`** *(29 rows)* — Bank code, full name, bilingual group classification (`State-Owned (Big 4)`, `Large Private JSB`, `Mid & Small JSB`, `Other JSB`), and sort order.
- **`Dim_Period`** *(5 rows)* — Period key, year, period type (`Full Year` / `Half Year (H1)`), and chronological sort key.
- **`Dim_Indicator`** *(73 rows)* — Bilingual indicator dictionary mapped to CAMELS pillars, unit types, and stock/flow nature.
- **`Fact_Financials`** *(10,341 rows)* — Normalized long-format table with sanitized YoY/period change logic.
- **`Fact_Bank_Wide`** *(142 × 24 columns)* — Wide table pre-pivoted with 22 core CAMELS KPIs, including 4 newly engineered metrics: **Loan Loss Coverage (`LLR`)**, **Annualized `Credit Cost`**, **Interest Rate Spread (`YOEA - COF`)**, and **Non-Interest Income / TOI (%)**.

---

## Core DAX Measures

```dax
Total Assets (T VND)      = DIVIDE(SUM(Fact_Bank_Wide[Total_Assets]), 1000)
Customer Loans (T VND)    = DIVIDE(SUM(Fact_Bank_Wide[Customer_Loans]), 1000)
Customer Deposits (T VND) = DIVIDE(SUM(Fact_Bank_Wide[Customer_Deposits]), 1000)
Total NPAT (T VND)        = DIVIDE(SUM(Fact_Bank_Wide[NPAT]), 1000)

Avg ROE         = AVERAGE(Fact_Bank_Wide[ROE])
Avg ROA         = AVERAGE(Fact_Bank_Wide[ROA])
Avg NIM         = AVERAGE(Fact_Bank_Wide[NIM])
Avg YOEA        = AVERAGE(Fact_Bank_Wide[YOEA])
Avg COF         = AVERAGE(Fact_Bank_Wide[COF])
Avg CIR         = AVERAGE(Fact_Bank_Wide[CIR])
Avg NPL         = AVERAGE(Fact_Bank_Wide[NPL])
Avg LLR         = AVERAGE(Fact_Bank_Wide[LLR])
Avg Credit Cost = AVERAGE(Fact_Bank_Wide[Credit_Cost])
Avg LDR         = AVERAGE(Fact_Bank_Wide[LDR])
```

---

## Repository Files
- `index.html` — Responsive GitHub Pages wrapper embedding the live Power BI report (with a toggle to the standalone HTML backup).
- `Vietnam_Banking_Dashboard.html` — Self-contained backup web dashboard built with Chart.js (independent of Power BI hosting).
- `Vietnam Banking CAMELS Dashboard (2020-2024).pbix` — Native Power BI Desktop report (4 pages).
- `Vietnam Banking CAMELS Dashboard (2020-2024).pdf` — Static PDF export backup of all 4 dashboard pages.
- `Vietnam_Banking_Clean_BI.xlsx` — Cleaned Star Schema workbook ready for Power BI refresh.
- `Aurora_Transparent_Theme.json` — Custom Power BI visual theme (Royal Navy & transparent card styling).
- `PowerBI_DAX_Blueprint.md` — Full documentation of measures, model relationships, and design layout.
- `Backgrounds/` — 2K Retina canvas background PNGs used across the 4 report pages.

---

## Tools & Skills Showcased
**Power BI Desktop** · **DAX** · **Star Schema Data Modeling** · **Financial Statement Analysis (CAMELS)** · **Python (Data Cleaning / ETL)** · **HTML / CSS / Chart.js** · **GitHub Pages**
