# Payroll Cost Modeling & Operational Risk Indicators (Excel)

## Project Overview
This project is a dynamic **Payroll & Operational Expenditure (OpEx) Model** built in Microsoft Excel (Russian-localized Excel 2013 environment). It demonstrates formula-driven financial modeling, data validation, Pivot Table reporting, and scenario sensitivity analysis.

**Scope note:** The workbook models payroll OpEx and selected concentration/sensitivity indicators. It is a functional prototype rather than a full enterprise risk register or a regulatory risk engine.

---

## Data Structure & Architecture
The workbook is separated into linked presentation, calculation, and reference layers:
- **`Directory`**: Reference table of 7 departments and 10 positions with hourly tariff rates (400–3,000 RUB/hour).
- **`Payroll_Model`**: Calculation layer for 35 synthetic employees. Computes Base Pay, Bonus (centralized rate in `$K$3`), Tenure Allowance, Gross Pay, simplified Income Tax, and Net Payout.
- **`Dashboard`**: Reporting layer with a department summary (Pivot Table), concentration metrics, a 3-scenario bonus sensitivity table, and charts.

All employee names and figures are **synthetic** and used for portfolio demonstration purposes only.

---

## Methodology & Functions Used
*(Functions are listed with Russian Excel names as used in the workbook, alongside their English equivalents).*

- **Lookups & Data Integrity:**
  - `ВПР` (`VLOOKUP`, exact match): pulls hourly rates from `Directory` by position.
  - Named ranges and data validation drop-downs for department and position.
- **Conditional Logic:**
  - Nested `ЕСЛИ` (`IF`): tenure allowance tiers (0% / 10% / 20%) and simplified tax rule (13% above 2,000 RUB threshold).
  - Absolute reference `$K$3` for the global bonus rate assumption.
- **Aggregation & Auditing:**
  - `СУММЕСЛИМН` (`SUMIFS`), `СЧЁТЕСЛИМН` (`COUNTIFS`), `СРЗНАЧЕСЛИМН` (`AVERAGEIFS`), `МАКС` (`MAX`), `МИН` (`MIN`), `СРЗНАЧ` (`AVERAGE`).
  - Pivot Table by department for Headcount, Gross Payroll, and Net Payout.
- **Visualization & Sensitivity:**
  - Donut chart of Net Payroll share by department.
  - 3-scenario stress-test (Bonus Rate 0% / 10% / 25%) with clustered bar chart.

---

## Key Findings & Base-Case Figures (35 employees)
- **Total Gross Payroll:** 1,363,180.00 RUB
- **Total Income Tax:** 168,113.40 RUB
- **Total Net Payout:** 1,195,066.60 RUB
- **Executive Pay Share:** 14.22%
- **Key Person / Tenure Concentration (>15 yrs):** 40.00%
- **Effective Tax Rate:** 12.33%
- **Max / Min Payout Ratio:** 38.3x

**Sensitivity (Bonus Rate → Gross OpEx / Net Payout):**
- `0.0%` (Stress): 1,254,080.00 RUB / 1,100,149.60 RUB
- `10.0%` (Base): 1,363,180.00 RUB / 1,195,066.60 RUB
- `25.0%` (Aggressive): 1,526,830.00 RUB / 1,337,442.10 RUB

---

## Assumptions & Limitations
- All data is synthetic.
- Tax logic is simplified (flat 13% above 2,000 RUB) and does not represent actual statutory tax legislation.
- Tenure >15 years is used as an illustrative concentration/succession indicator, not as proof of key-person risk.
- Production use would require statutory tax tables, automated audit checks, and version control.

---

## Model Preview
![Dashboard](images/dashboard.png)
![Payroll Model](images/payroll_model.png)
![Directory](images/directory.png)

---

## How to Use
1. Download `Payroll_Risk_Analysis.xlsx`.
2. Change the global bonus rate in cell **`K3`** on `Payroll_Model`.
3. Refresh the Pivot Table if needed (`Данные → Обновить все` / `Data → Refresh All`).
4. Review updated metrics and charts on `Dashboard`.

---

## License
For educational and portfolio demonstration purposes.

## License
For educational and portfolio demonstration purposes.
