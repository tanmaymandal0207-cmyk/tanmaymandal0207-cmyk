<p align="center">
  <img src="assets/banner.svg" alt="Tanmay Mandal — Business Analyst · Operations, ERP & Manufacturing Data" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/tanmay-mandal-286623247"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white"></a>
  <img alt="Open to" src="https://img.shields.io/badge/Open%20to-Business%20Analyst%20roles-2E8B57">
  <img alt="Location" src="https://img.shields.io/badge/Jamshedpur%2C%20India-open%20to%20relocation-DCE6F2?labelColor=17283B">
</p>

<p align="center">
  <a href="#-real-world-work">Real-world work</a> ·
  <a href="#-sql--analytics">SQL & analytics</a> ·
  <a href="#-how-i-work">How I work</a> ·
  <a href="#️-toolkit">Toolkit</a>
</p>

I take messy operational data — delivery challans, stock ledgers, purchase orders, freight bills — and turn it into **reconciled, traceable datasets and dashboards that operations and finance teams can act on**. My work is built for audit: every number ties back to a source row, and exceptions are logged, not silently fixed.

**Background:** Business Analysis, Operations & ERP (Prime ERP) at a garment manufacturer · freelance reconciliation and analytics for an industrial distributor and a 10-truck logistics fleet · BBA, Amity University Ranchi (2024)

**Currently:** freelancing on Excel / Power Query reconciliation and analytics work, and open to Business Analyst roles in operations, manufacturing, ERP and data.

**Short on time? Start here:** [Inventory Reconciliation](https://github.com/tanmaymandal0207-cmyk/inventory-reconciliation) (11 years of real challans tied out with an audit register) · [SQL Business Problems → Start here](https://github.com/tanmaymandal0207-cmyk/sql-business-problems#start-here) (five case studies, problem → SQL → validation) · [Commercial Intelligence Dashboard](https://github.com/tanmaymandal0207-cmyk/Commercial-Intelligence-Dashboard) (Power BI, 30 DAX measures) · [Sewing Floor Dashboard](https://github.com/tanmaymandal0207-cmyk/sewing-floor-dashboard) (Power BI production view, built from a real sewing report)

---

## ⭐ Real-world work

Built on real business data (anonymised before publishing).

| Project | Problem | What I built | Result |
|---|---|---|---|
| **[Inventory Reconciliation](https://github.com/tanmaymandal0207-cmyk/inventory-reconciliation)**<br><sub>Excel · Power Query</sub> | 11 years of hand-typed challans and stock ledgers that nobody could reconcile | Flattened 63,360 challan lines, mapped 2,425 parts to a master, evidenced cancellations, consolidated all years with an audit register | **Δ 0 tie-out every year** · 116 findings logged |
| **[Garment PPC System](https://github.com/tanmaymandal0207-cmyk/garment-ppc-system)**<br><sub>Excel 365</sub> | Will each PO ship on time, and do we have the machines for the line plan? | Order planner (`WORKDAY.INTL` scheduling, OTIF) + machine capacity planner (26 lines × 105 days) | 191 POs scheduled · demand vs **920 installed machines** by group |
| **[Sewing Floor Dashboard](https://github.com/tanmaymandal0207-cmyk/sewing-floor-dashboard)**<br><sub>Power BI · Power Query · DAX</sub> | Are we on plan, which garments are behind, and where is the line load sitting? | One-page PBIP dashboard: as-of slider, derived-plan S-curve, rack picture and line-load tiles built as HTML/SVG in DAX, phone layout, masked PO numbers | ~6,700 rows · 1,500+ POs · 28 lines |
| **[Commercial Intelligence Dashboard](https://github.com/tanmaymandal0207-cmyk/Commercial-Intelligence-Dashboard)**<br><sub>Power BI · DAX</sub> | Which products drive revenue, are we pricing well, and which are declining? | 5-page report, 30 DAX measures, lifecycle & risk classification | 7 years · 540 SKUs · ₹41.97 Cr analysed |
| **[Logistics Expense Tracker](https://github.com/tanmaymandal0207-cmyk/logistics-expense-tracker)**<br><sub>Excel 365</sub> | Hand-typed monthly totals that didn't match the load register (9 of 28 months off) | Structured tables, `SUMIFS` reconciliation, year-filtered fleet dashboard | 1,285 loads **tied out to the rupee** |
| **[Condenser Forecast Analysis](https://github.com/tanmaymandal0207-cmyk/Condenser_Forecast_Analysis)**<br><sub>Excel · Power Query · BigQuery · Python · Power BI</sub> | Why did dispatches of a Swift AC condenser fall from ~580 to ~40 units a year? | Code-level trend analysis, fitment mapping, distributor and vehicle-cohort review, with observations kept separate from hypotheses; Phase 2 adds a BigQuery star schema and monthly / quarterly condenser series, then a run-rate × lifecycle forecast with a quarterly order plan in Power BI | Research brief + client report · **Forecast dashboard delivered to the client (Dec 2026)** |

## 🧮 SQL & analytics

| Project | Focus | Tools |
|---|---|---|
| **[SQL Business Problems](https://github.com/tanmaymandal0207-cmyk/sql-business-problems)** | Case studies written as problem → SQL → validation → recommendation, across revenue risk, margin, supply chain and data quality. [Start with these five →](https://github.com/tanmaymandal0207-cmyk/sql-business-problems#start-here) | BigQuery SQL |
| **[Zomato Bangalore Analysis](https://github.com/tanmaymandal0207-cmyk/zomato-bangalore-sql-analysis)** | Found that 51,717 listings are only 12,453 restaurants — per-row metrics were inflated ~4×; rebuilt the analysis at restaurant grain | BigQuery SQL |
| **[Superstore Sales Analysis](https://github.com/tanmaymandal0207-cmyk/superstore-sales-analysis-sql-powerbi)** | Sales, margin and discount-cost drivers, SQL-cleaned and modelled in Power BI | MySQL · Power BI |
| **[IPL Match Intelligence](https://github.com/tanmaymandal0207-cmyk/IPL-Match-Intelligence-Player-Impact-Analysis)** | Practice project: what wins IPL matches · [live dashboard](https://tanmaymandal0207-cmyk.github.io/IPL-Match-Intelligence-Player-Impact-Analysis/dashboard/) | MySQL 8 |

## 🔍 How I work

- **Reconcile before reporting** — totals tie to source, joins are tested for row inflation, nulls and duplicates are counted first.
- **Traceability** — every cleaned row keeps a pointer to its source; originals are kept, not overwritten.
- **Exceptions are visible** — mismatches go into a findings log with evidence instead of being patched.
- **Built for handover** — structured tables, documented formulas and data dictionaries so the next person can run it.

## 🛠️ Toolkit

<p>
  <img alt="SQL" src="https://img.shields.io/badge/SQL-MySQL%208%20·%20BigQuery-17283B">
  <img alt="Excel" src="https://img.shields.io/badge/Excel%20365-advanced-217346?logo=microsoftexcel&logoColor=white">
  <img alt="Power Query" src="https://img.shields.io/badge/Power%20Query-M-217346">
  <img alt="Power BI" src="https://img.shields.io/badge/Power%20BI-DAX-F2C811?logo=powerbi&logoColor=black">
  <img alt="ERP" src="https://img.shields.io/badge/ERP-Prime%20ERP-3B5573">
  <img alt="BigQuery" src="https://img.shields.io/badge/BigQuery-Standard%20SQL-4285F4?logo=googlebigquery&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-pandas-3776AB?logo=python&logoColor=white">
</p>

**Domain:** production planning & control · inventory & challan reconciliation · master-data mapping · freight & fleet cost · data-quality and exception reporting

---

<p align="center">
  <a href="https://github.com/tanmaymandal0207-cmyk?tab=repositories">Browse all repositories</a> ·
  <a href="https://www.linkedin.com/in/tanmay-mandal-286623247">Connect on LinkedIn</a>
</p>
