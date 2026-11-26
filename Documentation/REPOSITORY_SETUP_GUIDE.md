# Repository Setup Guide

## Suggested repository
- Owner: `amir-moaied`
- Suggested repository name: `EPC-Portfolio-Sentinel`
- Visibility: Public, subject to the author's final review and approval.
- Suggested description: `Power BI portfolio analytics for EPC financial exposure, receivables, payables and probability-weighted cash-flow scenarios using synthetic data.`

The repository name is a proposal and should be checked for availability in GitHub before creation.

## Bilingual publication copy
- Persian README: `README_FA.md`.
- Persian repository setup instructions: `REPOSITORY_SETUP_GUIDE_FA.md`.
- GitHub About text and topic explanations: `GITHUB_ABOUT_AND_TOPICS.md`.
- GitHub Release copy: `GITHUB_RELEASE_DESCRIPTION_EN.md`, `GITHUB_RELEASE_DESCRIPTION_FA.md`, or the combined bilingual version.
- Persian release notes: `RELEASE_NOTES_v1.0.0_FA.md`.

## Suggested topics
`power-bi`, `epc`, `project-controls`, `financial-control`, `accounts-receivable`, `accounts-payable`, `cash-flow-analysis`, `forecasting`, `dax`, `power-query`, `data-modeling`, `construction-management`

## Recommended structure
```text
EPC-Portfolio-Sentinel/
├── README.md
├── README_FA.md
├── PowerBI/
│   └── EPC_Portfolio_Sentinel.pbix
├── Screenshots/
│   ├── Executive.png
│   ├── Receivables.png
│   ├── Payables.png
│   ├── Forecast_Cash_Flow_Outlook.png
│   └── Forecast_Portfolio_Overview.png
└── Documentation/
    ├── PROJECT_METHODOLOGY.md
    ├── DATA_MODEL_AND_METRICS.md
    └── RELEASE_NOTES_v1.0.0.md
```

The PBIX and five screenshots in the rebuilt package are drawn from the supplied 2026-11(5).rar source archive. No separate source workbook was included in that archive. Do not add confidential or real employer data. Review the PBIX, screenshots and metadata for unintended disclosure before making the repository public.

## First commit
Suggested message: `Initial release: EPC Portfolio Sentinel v1.0.0`

## Release
Suggested tag: `v1.0.0`.
Attach only the final, verified release assets. Do not create or update a release until the PBIX and source workbook included in the package have been checked against the published screenshots and documentation.
