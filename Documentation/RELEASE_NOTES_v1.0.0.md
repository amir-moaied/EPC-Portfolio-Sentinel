# Release Notes — EPC Portfolio Sentinel v1.0.0

## Release summary
Initial publication package for the independent EPC Portfolio Sentinel Power BI case study.

## Report experience
- One 1280 × 720 (16:9) Power BI canvas; the report is intentionally single-page rather than split into separate pages for each module.
- Four primary bookmark-driven layers: Executive, Receivables, Payables and Forecast.
- A second-level bookmark switch inside Forecast presents Cash Flow Outlook first and Portfolio Overview second.
- Five analytical views are therefore delivered on the same canvas.
- Bookmark Data is disabled so navigation changes the visible report state without overwriting the global date slicer selection.
- A Between-type global date slicer uses `Dim_Date[Date]`.

## Illustrative portfolio snapshot
- Snapshot date: 2026-10-29.
- 5 projects, 15 EPC packages, 16 counterparties.
- 160 financial documents, 90 cleared settlement batches, 129 allocation lines and 138 forecast events.
- Executive: €10.34M open receivables; €9.84M open payables; €17.18M overdue exposure; €5.79M high-risk exposure; €1.00M forecast gap; €7.06M approval queue.
- Receivables: €8.30M overdue receivables; 80.26% overdue share; 93.61 average days past due; oldest invoice 266 days.
- Payables: €8.88M overdue payables; 12 high-risk suppliers; 42.08% payment coverage; 99.93 average days outstanding.
- Forecast: €10.34M gross inflow; €8.94M gross outflow; €1.49M expected cash position; €7.02M weighted inflow; €6.02M weighted outflow; €1.00M forecast gap.
- Dataset validation: 20 checks passed, zero failed.

## Methodology disclosure
Forecast probabilities are synthetic rule-based assumptions. The forecast is not AI-generated and is not a statistical time-series prediction. Cumulative net weighted cash flow is not a bank balance or guaranteed cash realization.

## Date-context disclosure
Document analysis uses `Fact_Documents[DueDate]`; forecast analysis uses `Fact_ForecastEvents[ForecastDate]`. Snapshot balances and aging are fixed as of 2026-10-29; DueDate filtering does not reconstruct historical snapshot states.

## Data disclosure
All project, counterparty and financial data is synthetic and illustrative. No actual company or project records are included.
