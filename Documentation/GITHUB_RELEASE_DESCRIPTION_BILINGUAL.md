# EPC Portfolio Sentinel v1.0.0

## Overview
The first public release of EPC Portfolio Sentinel, an independent Power BI case study for multi-project EPC portfolio financial exposure, receivables, payables, risk prioritization and probability-weighted cash-flow analysis.

## Report specifications
- One 16:9 Power BI canvas, 1280 × 720; an intentionally single-page report rather than separate pages per module.
- Creative bookmark-driven state navigation: four primary layers plus a second-level switch inside Forecast.
- Five analytical views on the same canvas; Cash Flow Outlook is the first Forecast state and Portfolio Overview is the second.
- Bookmark Data is disabled so navigation preserves the global date selection.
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


---

# انتشار EPC Portfolio Sentinel نسخه 1.0.0

## معرفی نسخه
این نخستین نسخه انتشار پروژه مستقل نمونه‌کار EPC Portfolio Sentinel است؛ راهکاری مبتنی بر Power BI برای تحلیل مواجهه مالی، مطالبات، بدهی‌ها، اولویت‌بندی ریسک و سناریوهای موزون‌شده جریان نقدی در سبدی از پروژه‌های EPC.

## مشخصات گزارش
- یک صفحه Power BI با نسبت تصویر ۱۶:۹ و ابعاد ۱۲۸۰×۷۲۰؛ طراحی عمداً تک‌صفحه‌ای و بدون صفحه جداگانه برای هر ماژول است.
- ناوبری خلاقانه مبتنی بر Bookmark: چهار لایه اصلی به‌علاوه یک جابه‌جایی در سطح دوم داخل Forecast.
- پنج نمای تحلیلی روی همان بوم؛ Cash Flow Outlook نمای اول Forecast و Portfolio Overview نمای دوم است.
- گزینه Data غیرفعال است تا ناوبری، انتخاب فیلتر سراسری تاریخ را حفظ کند.
- فیلتر سراسری تاریخ از نوع Between و مبتنی بر `Dim_Date[Date]`.

## مدل داده و حجم دیتاست ساختگی
در مدل تحلیلی، اسناد مالی، Batchهای تسویه‌شده، ردیف‌های تخصیص و رویدادهای Forecast به‌عنوان موجودیت‌هایی با ماهیت تجاری مجزا نگهداری می‌شوند. ابعاد مشترک تاریخ، پروژه، بسته EPC، طرف حساب و زمینه ارزی، امکان تحلیل و فیلترگذاری را فراهم می‌کنند.

دیتاست نمایشی شامل ۵ پروژه، ۱۵ بسته EPC، ۱۶ طرف حساب، ۱۶۰ سند مالی، ۹۰ Batch تسویه‌شده، ۱۲۹ ردیف تخصیص و ۱۳۸ رویداد Forecast است. در کنترل‌های کیفیت مدل، ۲۰ بررسی موفق و صفر بررسی ناموفق گزارش شده است.

## شاخص‌های منتخب در تاریخ Snapshot — ۲۹ اکتبر ۲۰۲۶
- مطالبات باز: ۱۰٫۳۴ میلیون یورو
- بدهی‌های باز: ۹٫۸۴ میلیون یورو
- مواجهه سررسیدگذشته: ۱۷٫۱۸ میلیون یورو
- مطالبات پرریسک: ۵٫۷۹ میلیون یورو
- صف تأیید: ۷٫۰۶ میلیون یورو
- ورودی Forecast موزون‌شده: حدود ۷٫۰۲ میلیون یورو
- خروجی Forecast موزون‌شده: حدود ۶٫۰۲ میلیون یورو
- خالص Forecast موزون‌شده: حدود ۱٫۰۰ میلیون یورو

## ملاحظات Forecast و زمینه تاریخ
مبلغ موزون‌شده هر رویداد از حاصل‌ضرب مبلغ رویداد در احتمال تخصیص‌یافته به آن محاسبه می‌شود. این روش تحلیل سناریویی قاعده‌محور با فرض‌های ساختگی است؛ نه پیش‌بینی هوش مصنوعی و نه مدل آماری سری زمانی. جریان نقدی خالص تجمعی، مانده حساب بانکی یا تضمین تحقق دریافت و پرداخت نیست.

تحلیل اسناد از `Fact_Documents[DueDate]` و تحلیل Forecast از `Fact_ForecastEvents[ForecastDate]` استفاده می‌کند. مانده‌ها و شاخص‌های Aging در تاریخ ۲۹ اکتبر ۲۰۲۶ ثابت هستند. تغییر فیلتر DueDate مانده یا وضعیت Aging تاریخی را بازسازی نمی‌کند.

## محتویات بسته انتشار
- فایل گزارش Power BI با پسوند `.pbix`.
- پنج تصویر از وضعیت‌های گزارش.
- Case Study در قالب PowerPoint و PDF.
- فایل‌های README انگلیسی و فارسی.
- مستندات روش‌شناسی، مدل داده، تعاریف شاخص‌ها، کنترل کیفیت و راهنمای مخزن.
- متن‌های پیشنهادی انتشار LinkedIn به فارسی و انگلیسی و Alt Text تصاویر.

## شفافیت داده
تمام نام پروژه‌ها، طرف‌های حساب، تراکنش‌ها، مبالغ و فرض‌های Forecast ساختگی و نمایشی هستند و بیانگر سوابق واقعی هیچ شرکت یا پروژه‌ای نیستند.
