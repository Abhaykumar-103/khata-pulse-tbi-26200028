# khatapulse
Kirana shop inventory, billing, batch/expiry tracking, and customer khata (credit) web app for the TBI-GEU Winter Internship Program 2026 (FSD — Week 1).

## Intern Details
- **Name:** Abhay Kumar
- **Intern ID:** TBI-26200028
- **Point of Contact:** Shrey Mehra

## Week 1 Scope
- **Target User:** Local kirana shop owner (with Owner, Cashier, and Admin roles).
- **Planned Data:** `users`, `items`, `batches`, `customers`, `invoices`, `invoice_items`, `khata_ledger`, `stock_movements`.
- **Core Features:**
  1. Unit-based item catalog (kg, g, packet, MRP, low-stock threshold)
  2. Billing with automatic stock deduction and manual payment entry
  3. Batch/expiry and customer khata balance ledger
  4. Low-stock, near-expiry, and daily sales summary view
- **Payments Note:** Cash and UPI are recorded as manual ledger entries only. No real payment gateway or live payment processing is included.
- **AI Layer:** Uses the Google Gemini API over recent invoice velocity, remaining stock, and expiry windows to suggest reorder quantities and flag stock-out risks (not just static low-stock rules).
