# n8n Finance & Bookkeeping Workflows (Free, Self-Hosted)

Three production-tested, deduplicated **n8n** workflows built exclusively with built-in `n8n-nodes-base` nodes (zero community nodes, zero hardcoded credentials, zero paid third-party APIs). Designed for solo business owners, freelancers, landlords, and bookkeepers who track expenses and invoices in **Google Sheets**.

![License: MIT](https://img.shields.io/badge/License-MIT-0f6e4a.svg)
![n8n: Built-in Nodes Only](https://img.shields.io/badge/n8n-Built--in%20Nodes%20Only-14261e.svg)

---

## Included Workflows

| File | What It Automates | Key Safeguards | Required Credentials |
| :--- | :--- | :--- | :--- |
| [`free_01_gmail_invoice_to_sheets.json`](./free_01_gmail_invoice_to_sheets.json) | **Gmail Invoice Email → Google Sheets Expense Tracker** | Deduplicates by `message_id`; routes emails missing a clear total to `Needs_Review`; marks processed emails read. | Gmail OAuth2, Google Sheets OAuth2 |
| [`free_02_bank_csv_tax_classifier.json`](./free_02_bank_csv_tax_classifier.json) | **Google Drive Bank CSV → IRS Schedule E & C Tax Classifier** | Watches a Drive folder for bank CSV drops (Chase, BofA, Wells Fargo, Amex), maps lines to IRS categories, and sends unrecognized vendors to `Review_Queue`. | Google Drive OAuth2, Google Sheets OAuth2 |
| [`free_03_overdue_invoice_watchdog.json`](./free_03_overdue_invoice_watchdog.json) | **Overdue Invoice Watchdog → Automated Gmail Follow-Up** | Checks unpaid invoices on a schedule, skips paid or already-reminded rows, and sends tiered polite reminders before logging `last_reminded_at`. | Google Sheets OAuth2, Gmail OAuth2 |

---

## Quick Setup (5 Minutes)

1. Download any `.json` file from this repository (or clone the repo).
2. In your self-hosted or cloud **n8n** instance, open a new workflow and choose **Import from File**.
3. Open the **Configuration** (`Set`) node at the start of the workflow and replace the placeholder Google Sheet ID (`REPLACE_WITH_YOUR_GOOGLE_SHEET_ID`) or Drive Folder ID with your own IDs.
4. Connect your **Google Sheets**, **Gmail**, and/or **Google Drive** OAuth2 credentials on the corresponding nodes.
5. Create the required sheet tabs with the exact Row 1 headers below, then run a manual test execution before toggling the workflow **Active**.

### Required Google Sheets Headers

#### 1. Gmail Invoice Tracker (`free_01_gmail_invoice_to_sheets.json`)
Create two tabs: `Expenses` and `Needs_Review` with Row 1 headers:
```text
message_id | received_date | vendor_name | invoice_number | currency | amount | status | attachment_names | gmail_thread_url | parse_notes | logged_at
```

#### 2. Bank CSV Tax Classifier (`free_02_bank_csv_tax_classifier.json`)
Create two tabs: `Classified_Transactions` and `Review_Queue` with Row 1 headers:
```text
transaction_id | date | description | amount | irs_schedule | irs_category | irs_line | status | source_file | processed_at
```

#### 3. Overdue Invoice Watchdog (`free_03_overdue_invoice_watchdog.json`)
Create an `Invoices` tab with Row 1 headers:
```text
invoice_id | client_name | client_email | amount | due_date | status | last_reminded_at | reminder_count
```

---

## Prefer Zero-Setup Browser or Offline Desktop Tools?

If you do not want to maintain OAuth credentials or a self-hosted n8n instance for year-end tax prep:

- **Free Browser CSV → IRS Preview (No Login, 100% Client-Side):** Test your bank CSV categorization directly in your browser tab — nothing leaves your computer.
  👉 [Bank CSV to IRS Schedule E & C Preview](https://wealthpersonlab-dot.github.io/rental-deal-calculator/bank-csv-to-schedule-e.html)
- **Free 2026 Freelancer 1099 & Quarterly Tax Estimator:** Estimate Self-Employment tax (15.3%), QBI 20% deduction, and quarterly payments.
  👉 [2026 Freelance 1099 Tax Estimator](https://wealthpersonlab-dot.github.io/rental-deal-calculator/freelance-1099-tax-estimator.html)
- **MetricSheet AutoBook 2026 ($49 One-Time, Offline Desktop App):** Drop unlimited Chase, BofA, Wells Fargo, Capital One, or Amex **CSV and PDF statements** locally to generate a 3-tab CPA-ready Excel workbook (`IRS_Tax_Summary`, `Transactions`, `IRS_Categories`) with **Bank Statement Reconciliation Check**. Zero Plaid logins, zero monthly fees.
  👉 [MetricSheet AutoBook 2026 on Gumroad](https://wealthlab765.gumroad.com/l/autobook-offline-bank-to-tax-2026)

---

## Disclaimer & License

These workflows are provided for bookkeeping organization and automation only and do not constitute tax, legal, or accounting advice. Verify final tax classifications with your CPA.

Released under the [MIT License](./LICENSE) &copy; 2026 MetricSheet Studio.
