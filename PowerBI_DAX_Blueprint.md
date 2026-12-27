# Vietnam Banking CAMELS Dashboard — Power BI Desktop Blueprint & DAX Measures

Use this guide with **`Vietnam_Banking_Clean_BI.xlsx`** and **`Banking_Blue_Theme.json`** in Power BI Desktop to build a clean, error-free, executive-grade 5-page Banking Portfolio Dashboard.

---

## 1. Setup Steps (5 Minutes)
1. **Load Data:** `Home -> Get Data -> Excel workbook` -> select `Vietnam_Banking_Clean_BI.xlsx` -> load all 5 sheets:
   - `Dim_Bank`, `Dim_Period`, `Dim_Indicator`, `Fact_Financials`, `Fact_Bank_Wide`.
2. **Relationships (Model View):**
   - `Dim_Bank[Bank_Code]` (1) -> (*) `Fact_Financials[Bank_Code]`
   - `Dim_Bank[Bank_Code]` (1) -> (*) `Fact_Bank_Wide[Bank_Code]`
   - `Dim_Period[Period]` (1) -> (*) `Fact_Financials[Period]`
   - `Dim_Period[Period]` (1) -> (*) `Fact_Bank_Wide[Period]`
   - `Dim_Indicator[Indicator_Key]` (1) -> (*) `Fact_Financials[Indicator_Key]`
3. **Sort Columns Properly:**
   - Select `Dim_Period[Period]` -> **Sort by column** -> `Period_Sort`
   - Select `Dim_Bank[Bank_Group_VN]` (and `Bank_Group_EN`) -> **Sort by column** -> `Group_Sort`
4. **Apply Banking Royal Blue Theme:**
   - `View -> Themes -> Browse for themes` -> select `Banking_Blue_Theme.json`.

---

## 2. Copy-Paste DAX Measures (Create a `_Measures` table)

### A. Core KPIs (from `Fact_Bank_Wide` — zero unit bugs!)
```dax
Total Assets (Tril VND) = DIVIDE(SUM(Fact_Bank_Wide[Total_Assets]), 1000000)

Customer Loans (Tril VND) = DIVIDE(SUM(Fact_Bank_Wide[Customer_Loans]), 1000000)

Customer Deposits (Tril VND) = DIVIDE(SUM(Fact_Bank_Wide[Customer_Deposits]), 1000000)

Total NPAT (Tril VND) = DIVIDE(SUM(Fact_Bank_Wide[NPAT]), 1000000)

Avg ROE = AVERAGE(Fact_Bank_Wide[ROE])

Avg ROA = AVERAGE(Fact_Bank_Wide[ROA])

Avg NIM = AVERAGE(Fact_Bank_Wide[NIM])

Avg YOEA = AVERAGE(Fact_Bank_Wide[YOEA])

Avg COF = AVERAGE(Fact_Bank_Wide[COF])

Avg CIR = AVERAGE(Fact_Bank_Wide[CIR])

Avg NPL = AVERAGE(Fact_Bank_Wide[NPL])

Avg LLR = AVERAGE(Fact_Bank_Wide[LLR])

Avg Credit Cost = AVERAGE(Fact_Bank_Wide[Credit_Cost])

Avg LDR = AVERAGE(Fact_Bank_Wide[LDR])
```

### B. Peer Group Benchmark & Ranking (for Page 5 Scorecard)
```dax
Selected Bank Label = SELECTEDVALUE(Dim_Bank[Bank_Code], "All Banks")

Peer Group Avg ROE =
CALCULATE(
    [Avg ROE],
    ALLEXCEPT(Dim_Bank, Dim_Bank[Bank_Group_EN])
)

ROE vs Peer (%p) = [Avg ROE] - [Peer Group Avg ROE]

Sector Avg NPL =
CALCULATE(
    [Avg NPL],
    ALL(Dim_Bank)
)

Asset Rank =
RANKX(
    ALL(Dim_Bank[Bank_Code]),
    [Total Assets (Tril VND)],
    ,
    DESC,
    DENSE
)
```

### C. Dynamic Title & Unit Formatting (for `Fact_Financials` — eliminates hardcoded "Triệu đồng" & "0M%" bugs!)
```dax
Dynamic Metric Value =
VAR _fmt = SELECTEDVALUE(Dim_Indicator[Format_Type], "Number")
VAR _val = AVERAGE(Fact_Financials[Value])
RETURN
IF(
    _fmt = "Percent",
    FORMAT(_val, "0.00%"),
    FORMAT(_val / 1000000, "#,##0.0") & "T VND"
)

Dynamic Chart Title =
VAR _ind = SELECTEDVALUE(Dim_Indicator[Indicator_EN], "Selected Indicator")
VAR _unit = SELECTEDVALUE(Dim_Indicator[Unit], "")
RETURN
_ind & " (" & _unit & ")"
```

---

## 3. Recommended 5-Page Layout (Navy Sidebar + White Cards)
1. **Page 1 — Executive Overview:** 6 KPI cards on top -> Bubble Scatter Plot (`Avg NPL` on X, `Avg ROE` on Y, `Total Assets` as Size, `Bank_Group_EN` as Legend) + Top 10 Horizontal Bar Chart.
2. **Page 2 — Profitability & Efficiency:** Line Chart (`Avg YOEA`, `Avg COF`, `Avg NIM` across `Period`) + Horizontal Bar Charts for Top `Avg ROE` & Lowest `Avg CIR`.
3. **Page 3 — Asset Quality & Risk:** Dual-axis Line Chart (`Avg NPL` vs `Avg LLR`) + Horizontal Bar Chart for Top `Avg LLR` + Clustered Column (`Avg NPL` vs `Avg Credit Cost`).
4. **Page 4 — Balance Sheet & Liquidity:** Horizontal Bar Chart for `Avg LDR` with a Constant Reference Line at `85%` + Clustered Column (`Loan_Growth` vs `Deposit_Growth`).
5. **Page 5 — Bank CAMELS Scorecard:** Single-bank slicer + Benchmark Matrix comparing `[Selected Bank]` vs `[Peer Group Avg]` vs `[Sector Avg]` + 2020–2024 trajectory line chart.
