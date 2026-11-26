# Data Model, Metric Definitions & Validation

## Dataset scale
| Entity | Record count |
|---|---:|
| Projects | 5 |
| EPC Packages | 15 |
| Counterparties | 16 |
| Financial Documents | 160 |
| Cleared Settlement Batches | 90 |
| Allocation Lines | 129 |
| Forecast Events | 138 |

## Analytical entities
### Financial documents
Invoice-level records used to calculate open receivable and payable exposure, due-date analysis, aging and risk views.

### Settlement batches
Cleared receipt/payment activity. A settlement batch is a settlement-process record, not another invoice.

### Allocation lines
Links settlement amounts with financial documents. Allocation lines preserve settlement-to-document traceability and must not be counted as separate financial documents.

### Forecast events
Scenario records containing direction, amount, forecast date, probability weight and risk reason.

### Dimensions
Shared context includes date, project, package and counterparty dimensions. These dimensions provide consistent slicing and aggregation across the report.

## Key figures at the 2026-10-29 snapshot
| Indicator | Value | Interpretation |
|---|---:|---|
| Open receivables | €10.34M | Outstanding inflow exposure |
| Overdue receivables | €8.30M | Overdue subset of open receivables |
| Overdue share | 80.26% | Overdue receivables / open receivables |
| High-risk receivables | €5.79M | High-risk subset of open receivables |
| High-risk share | 56.01% | High-risk exposure divided by open receivables |
| Open payables | €9.84M | Outstanding outflow exposure |
| Overdue payables | €8.88M | Overdue subset of open payables |
| High-risk suppliers | 12 | Supplier count shown in the Payables layer |
| Payment coverage | 42.08% | Dashboard KPI; calculation definition should follow the model measure |
| Average days outstanding | 99.93 days | Dashboard KPI for payables |
| Approval queue | €7.06M | Dashboard KPI shown in Executive and Payables |
| Gross forecast inflow | €10.34M | Gross inflow total shown in Forecast |
| Gross forecast outflow | €8.94M | Gross outflow total shown in Forecast |
| Forecast gap | €1.00M | Dashboard KPI; no formula is assumed in this document |
| Expected cash position | €1.49M | Separate dashboard KPI; no formula is assumed in this document |
| Weighted forecast inflows | €7.02M | Sum of amount × probability for inflow events |
| Weighted forecast outflows | €6.025M | Sum of amount × probability for outflow events |
| Net weighted forecast | about €1.00M | Weighted inflows less weighted outflows |

The README does not state a total open payable amount because a verified portfolio payable figure is not available in the current project facts supplied for documentation.

## Forecast formulas
`Weighted Forecast Amount = Forecast Event Amount × Forecast Probability`

`Net Weighted Forecast = Weighted Inflows − Weighted Outflows`

The cumulative measure accumulates net weighted forecast movement over the forecast timeline. It should not be labeled as cash-at-bank or as a guaranteed receipt/payment balance.

## Data quality
The model reports 20 QA controls passed and zero failed. This is a result for the synthetic demonstration dataset and only for the executed checks.

## Data handling cautions
- Do not sum documents, settlement batches and allocation lines as though they were one transaction population.
- Do not describe scenario-weighted forecast results as committed cash flows.
- Do not infer historical snapshot states from a DueDate slicer.
- Do not imply synthetic project names correspond to real company projects.
