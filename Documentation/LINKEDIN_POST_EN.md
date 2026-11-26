I’m pleased to share **EPC Portfolio Sentinel**, an independent Power BI case study for financial visibility across a multi-project EPC portfolio.

**A single-page experience — powered by creative bookmark navigation**
Instead of spreading the report across separate pages, I used bookmarks as an in-page state/navigation layer. One 16:9 canvas (1280 × 720) switches between four primary layers, with a second-level bookmark switch inside Forecast. This creates five report views on the same canvas while keeping the global date selection intact (Bookmark Data is disabled).

▪ **Executive** — six portfolio KPIs, risk mix and project exposure comparison.  
▪ **Receivables** — aging, overdue exposure, high-risk receivables and collection priorities.  
▪ **Payables** — supplier exposure, overdue obligations and payment priorities.  
▪ **Forecast | Cash Flow Outlook** — first Forecast view; gross and weighted inflows/outflows plus cumulative net weighted cash flow.  
▪ **Forecast | Portfolio Overview** — second Forecast view; net weighted forecast by project and risk reason, with project selection cross-filtering the risk analysis.

**Data model & scale**
The model keeps four business entities distinct: **160 invoice-level financial documents**, **90 cleared settlement batches**, **129 settlement-to-document allocation lines**, and **138 forecast events**. Shared analytical context includes date, project, EPC package, counterparty and currency dimensions. The portfolio contains **5 projects, 15 EPC packages and 16 counterparties**. All **20 defined data-quality checks passed**.

**Power BI implementation**
Built with Power BI, DAX measures, Power Query preparation, a relational fact/dimension model and bookmarks. Document analysis uses `Fact_Documents[DueDate]`; forecast analysis uses `Fact_ForecastEvents[ForecastDate]`. Snapshot balances and aging are fixed at **29 October 2026** and are not historically recalculated by changing DueDate.

Selected snapshot indicators: **€10.34M open receivables**, **€9.84M open payables**, **€17.18M overdue exposure**, **€5.79M high-risk receivables** and a **€7.06M approval queue**. Weighted forecast: approximately **€7.02M inflows** versus **€6.02M outflows**, or **€1.00M net**.

Forecast is a **rule-based probability scenario** (event amount × assigned probability), not an AI or statistical time-series prediction. Cumulative net weighted movement is not a bank balance or a guarantee of cash realization.

All project names, counterparties, transactions and values are synthetic and illustrative. They do not represent actual company or project records.

**Case study & repository:** [GitHub link — add after publication]

#PowerBI #EPC #ProjectControls #FinancialControl #CashFlowForecasting #DataAnalytics #DAX #PowerQuery
