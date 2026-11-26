# EPC Portfolio Sentinel
### An Interactive Power BI Solution for EPC Portfolio Financial Exposure, Risk Prioritization & Weighted Cash-Flow Analysis

**Language:** English | [فارسی](README_FA.md)

[![Power BI](https://img.shields.io/badge/Power%20BI-Portfolio%20Analytics-F2C811?logo=powerbi&logoColor=black)](#technical-stack)
[![DAX](https://img.shields.io/badge/DAX-Financial%20Measures-4472C4)](#financial-methodology)
[![Data](https://img.shields.io/badge/Data-Synthetic%20%26%20Illustrative-168B75)](#data-transparency--limitations)

## Project Overview

EPC Portfolio Sentinel is an independent Power BI portfolio case study for monitoring financial exposure and forward-looking cash-flow scenarios across a multi-project EPC portfolio.

Financial control at portfolio level requires more than a collection of individual project reports. Decision-makers need a consistent view of outstanding receivables and payables, the concentration of collection and supplier exposure, and the expected timing and risk profile of future financial events. EPC Portfolio Sentinel brings these perspectives into one navigable analytical experience.

The report is designed as a **single 16:9 Power BI canvas (1280 × 720)**. Four primary analytical layers are presented through bookmark-driven navigation. The Forecast layer contains two internal states, with Cash Flow Outlook presented first and Portfolio Overview second.

> **Data disclosure:** All project names, counterparties, documents, balances, settlements, allocations and forecast events are synthetic and illustrative. They do not represent any actual company, project, contract, transaction or financial record.

## Business Questions

The solution is structured around the following management questions:

- How much open receivable and payable exposure exists across the selected project portfolio?
- Which projects account for the largest outstanding financial positions?
- Which receivables are aging or classified as high risk, and where should collection follow-up be focused?
- Which suppliers account for significant payable exposure, and how should payment priorities be reviewed?
- What are the probability-weighted inflows and outflows expected over the forecast horizon?
- Which projects and risk reasons contribute to positive or negative net weighted forecast outcomes?

## Report Structure

### 1. Executive

The Executive layer provides the portfolio-level financial position and a project comparison of open receivables and open payables.

**Six KPI cards shown in the Executive layer**
- Open Receivables: **€10.34M**.
- Open Payables: **€9.84M**.
- Overdue Exposure: **€17.18M**.
- High Risk Exposure: **€5.79M**.
- Forecast Gap: **€1.00M**.
- Approval Queue: **€7.06M**.

The layer also compares open receivable and payable exposure across five projects and shows inflow/outflow exposure by risk level. Inflow risk mix is High **56.01%**, Medium **24.97%** and Low **19.02%**. Outflow risk mix is High **71.58%**, Medium **18.65%** and Low **9.76%**.

**Management use:** establish where outstanding financial exposure is concentrated before moving into receivable- or payable-specific analysis.

### 2. Receivables

The Receivables layer focuses on outstanding inflow documents, aging, high-risk exposure and collection follow-up.

**Six KPI cards shown in the Receivables layer**
- Open Receivables: **€10.34M**.
- Overdue Receivables: **€8.30M**.
- High Risk Open Exposure: **€5.79M**.
- Overdue Share: **80.26%**.
- Average Days Past Due: **93.61 days**.
- Oldest Invoice: **266 days**.

The layer also includes receivable analysis by project, receivable aging, a collection-priority table and a high-risk exposure gauge. High-risk exposure represents approximately **56.01%** of open receivables.

**Management use:** identify receivable exposure that may require earlier or more intensive collection attention.

### 3. Payables

The Payables layer provides a supplier-oriented view of outstanding outflow obligations.

**Six KPI cards shown in the Payables layer**
- Open Payables: **€9.84M**.
- Overdue Payables: **€8.88M**.
- High Risk Suppliers: **12**.
- Payment Coverage: **42.08%**.
- Average Days Outstanding: **99.93 days**.
- Approval Queue: **€7.06M**.

The layer also includes Top Supplier Exposure and a Payment Priority table, combining payable amount, average days past due and the calculated priority indicator.

**Management use:** review supplier concentration and support the prioritization of outstanding payment obligations.

### 4. Forecast

The Forecast layer contains two bookmark-driven views. Their order is intentional and consistent throughout the report and its documentation.

#### 4.1 Cash Flow Outlook — first Forecast view

Cash Flow Outlook presents the time dimension of the forecast.

**Analytical content**
- Probability-weighted forecast inflows.
- Probability-weighted forecast outflows.
- Net weighted forecast cash flow.
- Cumulative net weighted cash-flow trajectory over time.

The visible Forecast KPIs report gross forecast inflow of **€10.34M**, gross forecast outflow of **€8.94M**, forecast gap of **€1.00M**, expected cash position of **€1.49M**, weighted forecast inflow of **€7.02M** and weighted forecast outflow of **€6.02M**. The weighted inflow/outflow difference is approximately **€1.00M**. The dashboard labels Forecast Gap and Expected Cash Position separately; this README does not assume an undocumented formula linking those cards.

**Management use:** understand the expected timing and cumulative net effect of forecast financial events.

#### 4.2 Portfolio Overview — second Forecast view

Portfolio Overview shifts attention from timing to the distribution of the forecast result.

**Analytical content**
- Net weighted forecast by project.
- Net weighted forecast by risk reason.
- Cross-filtering from project selection to the risk-reason analysis.

| Project | Net Weighted Forecast |
|---|---:|
| Northstar EPC | +€1.402M |
| South Refinery Expansion | -€0.119M |
| Karoon Pipeline | +€0.302M |
| Coastal Power Plant | -€0.694M |
| LNG Storage Facility | +€0.108M |
| **Portfolio total** | **+€0.999M** |

Negative project results are retained and displayed as calculated; they are not suppressed or converted to zero.

**Management use:** compare project-level expected net outcomes and investigate the risk reasons associated with the selected project.

## Report Screenshots

The following images are captures of the actual report states included in this project:

| Report state | Preview |
|---|---|
| Executive | ![Executive portfolio overview](Screenshots/Executive.png) |
| Receivables | ![Receivables aging and collection priority](Screenshots/Receivables.png) |
| Payables | ![Supplier exposure and payment priority](Screenshots/Payables.png) |
| Forecast — Cash Flow Outlook (first state) | ![Cash Flow Outlook forecast view](Screenshots/Forecast_Cash_Flow_Outlook.png) |
| Forecast — Portfolio Overview (second state) | ![Portfolio Overview forecast view](Screenshots/Forecast_Portfolio_Overview.png) |

## Single-Page Design & Creative Bookmark Navigation

A defining design choice is that the report does **not** use a separate Power BI page for each analytical module. All report states are composed on one **1280 × 720 (16:9) canvas**. Power BI bookmarks are used as a state-based interaction layer: they switch which analytical view is presented while the user remains on the same report page.

This creates a compact, app-like navigation experience rather than a conventional multi-page report:

| Navigation level | Bookmark-driven view | What changes |
|---|---|---|
| Primary | Executive | Portfolio KPIs, risk mix and project exposure comparison |
| Primary | Receivables | Aging, high-risk exposure and collection priority |
| Primary | Payables | Supplier exposure and payment priority |
| Primary | Forecast | Opens the Forecast layer |
| Forecast sub-navigation | Cash Flow Outlook (first) | Forecast timing, weighted inflows/outflows and cumulative net movement |
| Forecast sub-navigation | Portfolio Overview (second) | Net weighted forecast by project and risk reason |

The Forecast layer has its own second-level bookmark switch, so the two Forecast views are presented within the same page and canvas as the other three modules. In total, the experience contains **four primary layers and five analytical views**—not five separate report pages.

The bookmarks are configured with **Data disabled**. This is deliberate: navigation changes the displayed report state without overwriting the user's global date selection. The global slicer therefore remains usable as users move between the main layers and Forecast sub-views. Visual cross-filtering also remains available where configured; for example, selecting a project in *Net Weighted Forecast by Project* filters *Net Weighted Forecast by Risk Reason*.

## Global Date Slicer & Time Context

A Between-type global date slicer is based on `Dim_Date[Date]` and is designed to persist while users navigate between bookmark states.

The report uses different date fields for different analytical contexts:

| Analytical Context | Date Field |
|---|---|
| Financial document analysis | `Fact_Documents[DueDate]` |
| Forecast event analysis | `Fact_ForecastEvents[ForecastDate]` |
| Snapshot balances and aging | Fixed snapshot date: **2026-10-29** |

**Important limitation:** snapshot balances and aging indicators are fixed as of October 29, 2026. Filtering document due dates does not reconstruct historical balances or historical aging snapshots. The slicer must be interpreted according to the date context of each report layer.

## Financial Methodology

### Document Exposure

Receivables and payables are analyzed as separate financial directions. Document-level measures use the status and open-balance logic defined in the semantic model. The two directions should not be combined into one undifferentiated exposure measure.

### Settlement & Allocation Records

Settlement batches and allocation lines represent related but distinct process records. A cleared settlement batch is not interchangeable with an invoice document, and an allocation line is not an additional invoice or cash transaction. They provide the linking and settlement context needed to analyze financial documents consistently.

### Probability-Weighted Forecast

The forecast is a rule-based scenario calculation using synthetic forecast events and assigned probabilities.

`Weighted Forecast Amount = Forecast Event Amount × Forecast Probability`

`Net Weighted Forecast = Weighted Inflows − Weighted Outflows`

Cumulative net weighted cash flow represents the cumulative net effect of the forecast events over the forecast timeline. It is **not** presented as a bank-account balance or a guarantee of future cash realization.

Forecast probabilities are illustrative assumptions. The method is not an AI forecast and is not a statistical time-series prediction model.

## Data Model & Dataset Scale

The synthetic model contains the following record volumes:

| Component | Records |
|---|---:|
| Projects | 5 |
| EPC Packages | 15 |
| Counterparties | 16 |
| Financial Documents | 160 |
| Cleared Settlement Batches | 90 |
| Allocation Lines | 129 |
| Forecast Events | 138 |

### Main Analytical Entities

- **Financial documents:** invoice-level records used for receivable and payable exposure analysis.
- **Settlement batches:** cleared receipt/payment settlement activity.
- **Allocation lines:** links between settlement activity and financial documents.
- **Forecast events:** expected inflow/outflow events, forecast dates, probability weights and risk reasons.
- **Shared dimensions:** date, project, EPC package, counterparty and other analytical context used by the semantic model.

The model separates document exposure, settlement activity, allocations and forecast events to preserve their distinct business meanings.

## Data Quality & Validation

The supplied synthetic model was evaluated using **20 data-quality controls**:

- **20 controls passed**
- **0 controls failed**

The result describes the checks executed against this demonstration dataset. It is not a blanket assurance for an external production data source or an operational financial system.

## Technical Stack

| Technology | Role in the Project |
|---|---|
| Microsoft Power BI | Interactive report and management views |
| DAX | KPI definitions and financial calculations |
| Power Query | Data preparation and transformation |
| Data Modeling | Fact/dimension structure and filter relationships |
| Power BI Bookmarks | Single-page navigation and forecast state switching |

## Data Transparency & Limitations

This project is an independent demonstration portfolio. All data is synthetic. Project names, counterparties, documents, transaction amounts, settlement batches, allocation records and forecast assumptions are illustrative and do not identify real projects or counterparties.

The solution is a reporting and analytical demonstration. It is not an ERP, accounting, treasury, payment execution or contract administration system. Forecast results are scenario-based weighted estimates and should not be interpreted as committed cash flows. The supplied source archive contained the PBIX and report screenshots; a separate Excel source workbook is not included in this release package.

## Case Study & Documentation

The repository includes the Power BI report, five report-state captures, the PowerPoint/PDF case study, technical documentation and publication materials in English and Persian.

**Case study**
- [PowerPoint Case Study](EPC_Portfolio_Sentinel_Case_Study.pptx)
- [PDF Case Study](EPC_Portfolio_Sentinel_Case_Study.pdf)

**Technical documentation — English**
- [Project Methodology](Documentation/PROJECT_METHODOLOGY.md)
- [Data Model & Metrics](Documentation/DATA_MODEL_AND_METRICS.md)
- [Release Notes v1.0.0](Documentation/RELEASE_NOTES_v1.0.0.md)
- [Repository Setup Guide](Documentation/REPOSITORY_SETUP_GUIDE.md)
- [Image Alt Text](Documentation/IMAGE_ALT_TEXT_EN.md)

**مستندات فارسی**
- [روش‌شناسی پروژه](Documentation/PROJECT_METHODOLOGY_FA.md)
- [مدل داده و تعاریف شاخص‌ها](Documentation/DATA_MODEL_AND_METRICS_FA.md)
- [یادداشت انتشار نسخه 1.0.0](Documentation/RELEASE_NOTES_v1.0.0_FA.md)
- [راهنمای ساخت و تنظیم مخزن](Documentation/REPOSITORY_SETUP_GUIDE_FA.md)
- [متن جایگزین تصاویر](Documentation/IMAGE_ALT_TEXT_FA.md)

**GitHub & publication materials**
- [Repository About & Topics](Documentation/GITHUB_ABOUT_AND_TOPICS.md)
- [GitHub Release Description — English](Documentation/GITHUB_RELEASE_DESCRIPTION_EN.md)
- [GitHub Release Description — فارسی](Documentation/GITHUB_RELEASE_DESCRIPTION_FA.md)
- [GitHub Release Description — bilingual](Documentation/GITHUB_RELEASE_DESCRIPTION_BILINGUAL.md)
- [LinkedIn Post — English](Documentation/LINKEDIN_POST_EN.md)
- [متن پست LinkedIn — فارسی](Documentation/LINKEDIN_POST_FA.md)

The five screenshots are direct captures of the report states, not conceptual mockups.

## Project Objective & Professional Relevance

EPC Portfolio Sentinel demonstrates how project financial records can be organized into a coherent analytical model and translated into management-oriented portfolio views. It brings together document exposure, settlement and allocation context, receivable and payable prioritization, and probability-weighted cash-flow scenarios.

The case study is relevant to EPC project controls and financial management topics including portfolio reporting, accounts receivable, accounts payable, financial exposure analysis, cash-flow outlook, data modeling, DAX measures and reporting automation.

## About the Author

**Amir Moaied**  
Senior Project Cost Control Engineer | EPC Financial Control | Power BI & Reporting Automation

Professional interests include EPC project cost control, commercial and financial control, project financial reporting, structured data models, automated reporting and management dashboards.

[LinkedIn Profile](https://www.linkedin.com/in/moaied-amir/)

---

*EPC Portfolio Sentinel is an independent portfolio case study built with synthetic data. Snapshot date: October 29, 2026.*
