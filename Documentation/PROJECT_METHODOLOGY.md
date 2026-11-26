# Project Methodology & Report Behavior

## Purpose
EPC Portfolio Sentinel consolidates document exposure, settlement and allocation context, and probability-weighted forecast events into a single-page Power BI report for an illustrative multi-project EPC portfolio.

## Report map
| Layer | Purpose | Main content |
|---|---|---|
| Executive | Portfolio overview | Six KPIs; open receivables/payables comparison across five projects |
| Receivables | Collection exposure | Aging, high-risk exposure, collection priority |
| Payables | Supplier obligations | Top supplier exposure, payment priority |
| Forecast — Cash Flow Outlook | Forecast timing | Weighted inflows/outflows, net and cumulative net weighted cash flow |
| Forecast — Portfolio Overview | Forecast distribution | Net weighted forecast by project and risk reason |

Cash Flow Outlook is the first Forecast state. Portfolio Overview is the second.

## Single-page interaction & bookmark design
The report deliberately uses one 1280×720 canvas instead of distributing the modules across multiple report pages. Bookmarks are used creatively as a state-based navigation layer: they switch the visible analytical composition while the report remains on the same page.

- Four primary bookmark-driven layers: Executive, Receivables, Payables and Forecast.
- A second-level bookmark switch within Forecast: Cash Flow Outlook first, Portfolio Overview second.
- Five analytical views are therefore delivered on one canvas, not five separate pages.
- Bookmark Data is disabled so navigation does not overwrite the global date slicer selection.
- Visual cross-filtering remains available where intentionally configured; project selection in Net Weighted Forecast by Project filters Net Weighted Forecast by Risk Reason.

This design reduces page-to-page navigation and gives the report a consistent, app-like management interface while retaining the common canvas and date context.

## Date behavior
The global Between slicer uses `Dim_Date[Date]`.
- Document analysis: `Fact_Documents[DueDate]`.
- Forecast analysis: `Fact_ForecastEvents[ForecastDate]`.
- Snapshot-based balances and aging: fixed at 2026-10-29.

Filtering document due dates does not recreate historical snapshot balances or aging states. This is a semantic limitation, not a visual bug.

## Financial interpretation
Documents, settlements, allocation lines and forecast events are separate analytical entities. Do not add settlement batches or allocation lines to document counts or values as if they were additional invoices.

Forecast amounts are scenario weighted:
`Weighted Amount = Event Amount × Event Probability`

`Net Weighted Forecast = Weighted Inflows − Weighted Outflows`

Cumulative net weighted cash flow is an accumulated scenario movement, not a bank balance and not a commitment that an event will occur.

## Snapshot facts
- Executive KPIs: open receivables €10.34M; open payables €9.84M; overdue exposure €17.18M; high-risk exposure €5.79M; forecast gap €1.00M; approval queue €7.06M.
- Receivables KPIs: overdue receivables €8.30M; overdue share 80.26%; average days past due 93.61; oldest invoice 266 days.
- Payables KPIs: overdue payables €8.88M; 12 high-risk suppliers; payment coverage 42.08%; average days outstanding 99.93.
- Forecast KPIs: gross inflow €10.34M; gross outflow €8.94M; expected cash position €1.49M; weighted inflow €7.02M; weighted outflow €6.02M; forecast gap €1.00M.
- Snapshot: 2026-10-29.
- Open receivables: €10.34M.
- High-risk receivables: €5.79M (56.01% of open receivables).
- Weighted inflows: €7.024M.
- Weighted outflows: €6.025M.
- Net weighted forecast: approximately €0.999M.

## Forecast by project
| Project | Net weighted forecast |
|---|---:|
| Northstar EPC | +€1.402M |
| South Refinery Expansion | -€0.119M |
| Karoon Pipeline | +€0.302M |
| Coastal Power Plant | -€0.694M |
| LNG Storage Facility | +€0.108M |

The project values sum to approximately +€0.999M. Negative outcomes are retained to preserve the scenario result.
