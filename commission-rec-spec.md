> **Current rec layout (overrides Format A below):** recs now have 13 columns, Client Name | Artist | Commission Type | Source | Statement Year | Statement Month | Deposit Date | Show Date | Memo/Description | Amount | Rate | Commission | Support (the Google Sheet tab order; ledgers add Check # | Check Date | Payment Amount | Balance Due before Support). Commission = `=J*K` (Amount x Rate) unless the PDF figure must be hardcoded; a Total row at the bottom. See CLAUDE.md, "Add data from an Excel rec".

# Commission Rec System — Build Spec for Claude Code

## Overview

This doc describes a commission reconciliation workflow built through iterative PDF processing. The goal is a web app where a user uploads commission PDFs and the system extracts the data and outputs formatted Excel recs — replicating what was done manually in chat.

---

## PDF Types the System Must Handle

### 1\. Touring Commission Statement (Running Ledger)

**Examples:** Kash May YTD Touring, HTG 2025 Touring  
**Structure:** Multi-row table with one row per show date, embedded payments, running balance.

Key columns in PDF:

- Date, City, State  
- Guarantee \+ Overage  
- Special Appearances  
- Production Allowance  
- Other Adjustments  
- Commissionable Income (= Guarantee \- Adjustments)  
- % Rate  
- Commission  
- Check \#, Check Date, Payment Amount, Balance Due

**Notes:**

- Some rows are \$0 (same-day residuals for multi-day events) — include as greyed rows  
- International shows (marked Z-Foreign) often at 0% commission rate  
- Canadian shows (Y-CAN) typically still commissionable at normal rate  
- Payment rows are sometimes embedded on the same line as a show in the PDF — extract as separate payment rows in Excel  
- Rates can change mid-statement (e.g. "From 6% to 4.5% retro to Mar 1 per Mgmt") — note rate transitions

### 2\. Monthly Touring Invoice (No payments)

**Examples:** Kash June Touring, Kash July Touring  
**Structure:** Simpler table — show dates \+ amounts, commission total at bottom. No payment tracking.

### 3\. Royalties/Other Commission Invoice

**Examples:** Kash July Royalties, Kash August Royalties, Kash July Other, Kash Sep Royalties, Kash Sep Other  
**Structure:** Simple 1–3 row invoice.

Key columns:

- Deposit Date, Source, Description  
- Total Income, Adjustments, Commissionable Income  
- % Rate, Commission Due  
- Invoice \# (support reference)

### 4\. Royalties YTD Statement (Running Ledger)

**Examples:** Kash June YTD Royalty Adjustment  
**Structure:** Like touring ledger but for royalties/other income. Includes payment rows with check \#s.

### 5\. Budget vs Actuals (BvA) — Complex Tour Settlement

**Examples:** Underoath Vans Leg 2, Underoath AOF  
**Structure:** Multi-section P\&L with line-item income and expenses. Commissionable base \= Net Profit \+ total mgmt commission add-back (because mgmt comm was expensed and reduces net profit).

Commission calculation:

```
Commissionable income = Net Profit + Total Management Commission expensed
Commission = Commissionable income × Rate
```

### 6\. Multi-PDF Comparison (Side-by-Side)

**Examples:** Sam Ryder 3-PDF comparisons  
**Structure:** All line items as rows, columns for each PDF version showing net profit and commission. Yellow highlight (\#FFF2CC) where values differ between PDFs.

---

## Excel Output Formats

### Format A: Standard 11-Column Rec

Used for: simple royalties, other commissions, summary-level touring

| \# | Column | Format | Notes |
| :---- | :---- | :---- | :---- |
| 1 | Client Name | text | e.g. "Kashus Culpepper" |
| 2 | Commission Type | text | "Royalties", "Touring", "Other", "Brand" |
| 3 | Source | text | e.g. "SoundExchange", "BMI", "CAA" |
| 4 | Statement Year | number | e.g. 2026 |
| 5 | Statement Month | text | e.g. "July" |
| 6 | Date | text/date | MM/DD/YY |
| 7 | Memo / Description | text | from PDF description field |
| 8 | Amount | `#,##0.00` | commissionable income |
| 9 | Rate | `0.000%` | e.g. 0.045 for 4.5% |
| 10 | Commission | `#,##0.00` | formula `=H*I` or hardcoded |
| 11 | Support | text | invoice \# or check \# |

**Styling:**

- Header: Navy fill (\#1F4E79), white bold Arial 10pt  
- Data rows: Blue font (\#0000FF), Arial 10pt  
- Commission col (10): Black REG\_FONT (not blue), formula or hardcoded  
- Total row: double-border top, bold SUM formulas

### Format B: Touring Ledger

Used for: touring statements with running balance and payment rows

Additional columns after Commission: \| 11 \| Check \# \| text \| \| 12 \| Check Date \| text \| \| 13 \| Payment Amount \| `#,##0.00` \| \| 14 \| Balance Due \| `#,##0.00` \|

**Payment rows:** green fill (\#E2EFDA), green bold font (\#375623), labeled "PAYMENT RECEIVED" in city column.

**Zero-amount show rows:** grey italic (\#595959), grey fill (\#F5F5F5).

### Format C: Multi-PDF Comparison

Columns: Date \| Section \| Source \| Description \| PDF-A Net \| PDF-A Comm \| PDF-B Net \| PDF-B Comm \| PDF-C Net \| PDF-C Comm \| Notes

Yellow fill (\#FFF2CC) on rows where net profit differs across PDFs. Orange bold font (\#833C00) on changed values. Grey italic on TBC/pending items.

---

## Artist-Specific Rate Rules

### Kash Nation LLC / Kashus Culpepper

- Jan–Feb 2026: **6%** (retro'd per management)  
- Mar 1, 2026 onward: **4.5%**  
- International shows (Z-Foreign): **0%**  
- Canadian shows (Y-CAN): **4.5%**  
- Note: "From 6% to 4.5% retro to Mar 1 per Mgmt" appears on YTD statements

### Here There and Gone / Wyatt Culpepper (HTG)

- Through 06/28/25: **4.5%**  
- From 07/01/25 onward: **1.5%**  
- International: **0%**  
- Note: Some year-end production adjustments carry their original rate regardless of when posted

### Underoath

- Total management commission: **15%** (3-way split)  
- MTheory's share: **5%** (= 1/3 of 15%)  
- Applied to: commissionable income \= net profit \+ mgmt comm add-back  
- Foreign income taxes are a pass-through expense (exclude from commissionable)

### Sam Ryder

- Total commission: **20%**  
- Split: Lewis Capaldi mgmt 50% (10%), MTheory 30% (6%), Derek 20% (4%)  
- Net losses → £0 commission (grey row)  
- Grayling/Greene King: 50% recognised net only  
- TBC royalties: grey, no commission until settled

---

## Python Extraction Patterns

### Text Extraction

```py
import pdfplumber

with pdfplumber.open(path) as pdf:
    for page in pdf.pages:
        text = page.extract_text()
        tables = page.extract_tables()
```

For custom-font PDFs where pdfplumber fails: use `pdf2image` \+ visual reading.

### Excel Builder (openpyxl)

```py
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment, Border, Side

NAVY = "1F4E79"
AMT  = '#,##0.00;(#,##0.00);"-"'
PCT  = '0.000%;(0.000%);"-"'

HDR_FILL  = PatternFill("solid", fgColor=NAVY)
HDR_FONT  = Font(name="Arial", bold=True, color="FFFFFF", size=10)
BLUE_FONT = Font(name="Arial", size=10, color="0000FF")
REG_FONT  = Font(name="Arial", size=10)  # for commission column
BOLD_FONT = Font(name="Arial", size=10, bold=True)
GRY_FONT  = Font(name="Arial", size=10, italic=True, color="595959")
PAY_FONT  = Font(name="Arial", size=10, bold=True, color="375623")
PAY_FILL  = PatternFill("solid", fgColor="E2EFDA")

# Tab color
ws.sheet_properties.tabColor = NAVY
ws.freeze_panes = "A2"  # or "A3" if there's a title row above headers

# Total row: double border on top
from openpyxl.styles import Border, Side
dbl_border = Border(top=Side(style='double', color='000000'))

# Commission column: REG_FONT, formula or hardcoded
# Use hardcoded when floating-point rounding could cause $0.01 drift
# Use formula =H{r}*I{r} when amounts are clean
```

### Rounding Drift Fix

When commission total doesn't match PDF due to floating-point math:

- Hardcode the commission column value directly from the PDF  
- Don't use the `=H*I` formula on rows where the PDF shows a specific settled amount

---

## Suggested Database Schema

```sql
-- Artists
CREATE TABLE artists (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,           -- "Kash Nation LLC", "Kashus Culpepper"
  display_name TEXT,            -- "Kash"
  commission_rate DECIMAL(5,4), -- 0.0450
  rate_notes TEXT               -- "6% Jan-Feb, 4.5% Mar+ (2026)"
);

-- Commission Statements
CREATE TABLE statements (
  id SERIAL PRIMARY KEY,
  artist_id INT REFERENCES artists(id),
  statement_type TEXT,          -- 'touring_ledger', 'royalties_invoice', 'touring_invoice', 'bva', 'other'
  period_start DATE,
  period_end DATE,
  invoice_number TEXT,
  source_pdf_path TEXT,
  uploaded_at TIMESTAMP DEFAULT NOW(),
  total_commissionable DECIMAL(12,2),
  total_commission DECIMAL(12,2),
  total_paid DECIMAL(12,2),
  balance_due DECIMAL(12,2)
);

-- Line Items
CREATE TABLE commission_line_items (
  id SERIAL PRIMARY KEY,
  statement_id INT REFERENCES statements(id),
  line_date DATE,
  commission_type TEXT,         -- 'touring', 'royalties', 'other', 'brand'
  source TEXT,                  -- venue, label, brand
  description TEXT,
  city TEXT,
  state_region TEXT,
  is_international BOOLEAN DEFAULT FALSE,
  guarantee DECIMAL(12,2),
  adjustments DECIMAL(12,2),
  commissionable_income DECIMAL(12,2),
  rate DECIMAL(5,4),
  commission DECIMAL(12,2),
  is_zero_commission BOOLEAN DEFAULT FALSE,
  sort_order INT
);

-- Payments
CREATE TABLE payments (
  id SERIAL PRIMARY KEY,
  statement_id INT REFERENCES statements(id),
  check_number TEXT,
  payment_date DATE,
  amount DECIMAL(12,2),
  balance_after DECIMAL(12,2)
);

-- Generated Files
CREATE TABLE generated_files (
  id SERIAL PRIMARY KEY,
  statement_ids INT[],          -- which statements this file covers
  file_type TEXT,               -- 'standard_rec', 'touring_ledger', 'comparison'
  file_path TEXT,
  generated_at TIMESTAMP DEFAULT NOW()
);
```

---

## PDF Upload → Excel Pipeline (Suggested Flow)

1. **User uploads PDF(s)** → store in object storage, save path to `statements` table  
2. **Classify PDF type** → detect from header text:  
   - "Touring Commissions Statement" \+ "Balance Due" column → `touring_ledger`  
   - "Touring Commissions Invoice" (no balance col) → `touring_invoice`  
   - "Commissions Invoice" \+ "Deposit Date" → `royalties_invoice` or `other_invoice`  
   - Multi-page with income/expense sections → `bva`  
3. **Extract line items** → parse with pdfplumber, store to `commission_line_items` \+ `payments`  
4. **Detect artist** → match "Kash Nation" / "Kashus Culpepper" / "Here There and Gone" etc.  
5. **Apply rate rules** → look up artist rate schedule, apply per date  
6. **Generate Excel** → use openpyxl builder (Format A, B, or C depending on type)  
7. **Return download link** → save to `generated_files`, return to user

---

## Key Files Built (Reference Outputs)

| File | Artist | Type | Commission Total |
| :---- | :---- | :---- | :---- |
| `Here There and Gone - 2025 Touring Commissions.xlsx` | HTG / Wyatt | Touring Ledger | \$130,107.19 |
| `Underoath Touring - September 2026 Commissions.xlsx` | Underoath | BvA Flat Rec | \$8,512.08 |
| `Sam Ryder - Jan-Aug 2025 Commissions.xlsx` | Sam Ryder | Standard 11-col | \~£180k |
| `Sam Ryder - 3-PDF Commission Comparison.xlsx` | Sam Ryder | 3-PDF Comparison | — |
| `Sam Ryder - 25-26 3-PDF Commission Comparison.xlsx` | Sam Ryder | 3-PDF Comparison | — |
| `Kash - September 2026 Commissions.xlsx` | Kash | Standard 11-col | \$1,737.58 |
| `Kash - 2026 Commissions Ledger.xlsx` | Kash | Dual-tab Ledger | Touring \$29,067.74 \+ Roy/Other \$2,393.35 |

---

## Notes for Claude Code

- **Always verify totals** against the PDF's stated total before saving the file  
- **Hardcode commission amounts** from the PDF when floating-point rounding could cause \$0.01 drift (common on % calculations of large sums)  
- **Preserve zero-amount rows** in touring statements — they represent real show dates even if \$0 commissionable  
- **Payment rows** belong in the ledger as distinct green rows, not merged with show rows  
- **Rate change notes** should appear in a "STATEMENT NOTES:" section below the total row  
- **International rates**: Z-Foreign prefix \= 0%, Y-CAN \= normal rate (4.5% for Kash)  
- When PDFs use custom fonts that break pdfplumber, fall back to `pdf2image` visual extraction \+ manual parsing