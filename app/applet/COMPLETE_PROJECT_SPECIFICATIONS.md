# Complete Project Specifications

## 1. Branding & Identity
- **Application Names**: Accounting & Inventory ERP / New Accountant Pro (Arabic: النظام المحاسبي وإدارة المخزون / المحاسب الجديد برو)
- **Application ID**: `com.aistudio.smartledger.k7m2qx`
- **Namespace**: `com.example`

## 2. Technical Stack
- **Framework**: Native Android (Kotlin & Jetpack Compose, Material 3)
- **Compile / Target SDK**: 36 | **Min SDK**: 24
- **Database**: Room Database (Schema Version 8) with non-destructive migrations
- **Backend & Cloud**: Firebase Firestore & Firebase Auth (Project ID: `gen-lang-client-0693162533`)
- **Build System**: Gradle (Kotlin DSL `.gradle.kts`) with KSP

## 3. Core Modules & ERP Specifications
- **Dashboard & Quick Access**: Live metrics for sales, purchases, gross/net profit, expenses, cash, receivables, payables, inventory value, and low stock warnings.
- **Sales & Purchases**: Cash/credit invoicing, returns, discounts, customer orders, quotations, and supplier statements.
- **Inventory & Warehouse**: Multi-warehouse support, warehouse transfers lifecycle, physical stock counting, variance approvals, and barcode/QR lookup.
- **Double-Entry Accounting**: Hierarchical Chart of Accounts, balanced Journal Entries, General Ledger, Trial Balance, Income Statement, Balance Sheet, Cash Flow, Cost Centers, Opening Balances, Reconciliations, Financial Periods, and Debt Aging.
- **Tax-Free Accounting**: Strictly 0% tax model (no VAT, sales tax, or tax calculations).
- **Multi-Currency Management**: Yemeni Rial (YER - Base), Saudi Riyal (SAR), and US Dollar (USD) with historical exchange rate preservation.
- **Reporting & Import/Export**: XLSX/CSV import/export, system backup with SHA-256 integrity checksums, PDF/printing templates, and Barcode Label Designer.
- **Visual Identity**: Deep Navy Blue (`#103B59`), Primary Blue (`#087FA8`), Turquoise (`#00D5D9`), light/dark themes, Cairo/Tajawal & Inter/Roboto fonts, Arabic RTL and English LTR support.
