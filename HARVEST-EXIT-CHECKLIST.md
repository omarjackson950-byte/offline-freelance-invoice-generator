# The Harvest Exit Checklist (Read This BEFORE You Hit Cancel)

Leaving Harvest after a renewal price hike? Most freelancers click **Export to CSV**, cancel their subscription, and find out a week later that **Harvest's CSV export silently leaves out half of what you need for tax audits and client disputes.**

Follow this 15-minute checklist in order before you downgrade or close your Harvest account.

---

## What Harvest's Standard CSV Export Leaves Out

1. **Actual Client Invoice PDFs**
   - Harvest's Invoices CSV gives you a summary row (invoice #, total, status), **NOT** the formatted PDFs you sent clients. If a client asks for a copy of an old invoice or the IRS asks for documentation, a CSV row isn't enough.
2. **Attached Expense Receipt Images (JPG / PNG / PDF)**
   - Your Expenses CSV exports vendor, date, and amount—**but drops every attached receipt photo/PDF**. You must download receipts separately.
3. **Full Client Metadata & Contact Details**
   - Billing street addresses, AP contact emails, tax IDs, and custom payment terms often don't come through in time reports.
4. **Estimates, Retainer History & Project Notes**
   - Approved estimates and internal project notes are not included in the standard Detailed Time Report.

---

## Step-by-Step Local Archive Checklist

### Step 1 — Export Your Full Detailed Time Report (CSV)
- [ ] Go to **Reports → Detailed Time**
- [ ] Set the date range to **All Time** (or export year-by-year if you have 5+ years of data)
- [ ] Click **Export → CSV**
- [ ] Verify the file has columns: `Date, Client, Project, Task, Notes, Hours, Billable?, Billable Rate`
- [ ] Save as `harvest-time-all.csv` in a local backup folder (and mirror to cloud/external drive)

### Step 2 — Export Invoices CSV + Save Every Invoice PDF
- [ ] Go to **Invoices → Overview**
- [ ] Filter by **All Invoices** → **Export → CSV** (save as `harvest-invoices-summary.csv`)
- [ ] Open your **current tax year's invoices** (and any open/unpaid invoices) and save each **PDF** locally into `/Archive/Invoices-2026/`
- [ ] Record your **last Invoice #** (e.g., `INV-2026-108`) so your new system continues numbering cleanly without duplicates

### Step 3 — Export Expenses CSV + Download Receipt Images
- [ ] Go to **Expenses** → **Export → CSV**
- [ ] Download any attached receipt images/PDFs for the current and prior 3 tax years (IRS generally audits up to 3 years back, 6 years in some cases)

### Step 4 — Export Clients, Projects & Contacts
- [ ] Go to **Manage → Clients** → copy/export client billing addresses, AP contact emails, and Net 15/30 terms
- [ ] Go to **Projects** → **Export → CSV** to preserve project budgets and hourly/flat rates

### Step 5 — Verify Your Local Backup BEFORE Canceling
- [ ] Open your exported CSVs in Excel, Google Sheets, or **HourBill Local** to confirm nothing is truncated or garbled
- [ ] Confirm no recurring invoices or auto-reminders are still scheduled to fire in Harvest
- [ ] Switch to **Cancel / Free Plan** only after all PDFs, receipts, and CSVs are verified on your own machine

---

## Moving Your History into HourBill Local (5 Seconds)
If you're using **HourBill Local**:
1. Open `hourbill-local.html` in any browser (Chrome, Safari, Firefox, Edge — works 100% offline).
2. Click the **Import Harvest / Toggl** tab.
3. Drop your `harvest-time-all.csv` file onto the dropzone.
4. Review the preview count (new clients, projects, total hours, billable total) and click **Confirm & Import Entries**.
5. Set your next invoice number under **Settings & SoloBooks Sync** so numbering continues seamlessly.

---

*Created by Omar Jackson · jacksonomari.gumroad.com*
