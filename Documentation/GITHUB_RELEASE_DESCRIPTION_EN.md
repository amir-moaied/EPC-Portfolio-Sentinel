# EPC Portfolio Sentinel v1.0.0

## Overview
The first public release of EPC Portfolio Sentinel, an independent Power BI case study for multi-project EPC portfolio financial exposure, receivables, payables, risk prioritization and probability-weighted cash-flow analysis.

## Report specifications
- One 16:9 Power BI canvas, 1280 × 720; the report is intentionally designed as a single-page experience rather than a set of separate report pages.
- Creative bookmark-based state navigation: four primary layers (Executive, Receivables, Payables and Forecast) plus a second-level bookmark switch inside Forecast.
- Five analytical views on the same canvas: Executive, Receivables, Payables, Forecast — Cash Flow Outlook (first), and Forecast — Portfolio Overview (second).
- Bookmark Data is disabled so bookmark navigation changes the visible analytical state without resetting the global date selection.
- Global Between date slicer based on `Dim_Date[Date]`.

## Data model and synthetic dataset
The analytical model keeps financial documents, cleared settlement batches, allocation lines and forecast events as distinct business entities, supported by shared date, project, EPC package, counterparty and currency context.

The illustrative dataset contains 5 projects, 15 EPC packages, 16 counterparties, 160 financial documents, 90 cleared settlement batches, 129 allocation lines and 138 forecast events. The model reports 20 data-quality checks passed and zero failed.

## Selected snapshot indicators — 29 October 2026
- Open receivables: €10.34M
- Open payables: €9.84M
- Overdue exposure: €17.18M
- High-risk receivables: €5.79M
- Approval queue: €7.06M
- Weighted forecast inflows: approximately €7.02M
- Weighted forecast outflows: approximately €6.02M
- Net weighted forecast: approximately €1.00M

## Forecast and date-context notes
Forecast amounts are calculated using event amount × assigned probability. This is a rule-based scenario method using synthetic assumptions, not an AI-generated or statistical time-series forecast. Cumulative net weighted cash flow is not a bank balance or a guarantee of future cash realization.

Document analysis uses `Fact_Documents[DueDate]`; forecast analysis uses `Fact_ForecastEvents[ForecastDate]`. Snapshot balances and aging are fixed as of 2026-10-29. Filtering DueDate does not reconstruct historical snapshot balances or aging.

## Included in the release package
- Power BI report (`.pbix`).
- Five report-state screenshots.
- PowerPoint and PDF case study.
- English and Persian README files.
- Methodology, data-model, metric, validation and repository documentation.
- English and Persian LinkedIn publication drafts and image alt text.

## Data disclosure
All project names, counterparties, transactions, amounts and forecast assumptions are synthetic and illustrative. They do not represent actual company or project records.
