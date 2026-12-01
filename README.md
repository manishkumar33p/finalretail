# RetailPro – A to Z Retail Shop Local Demo

This is the existing React project with the original folder layout retained. The frontend demo stores shop/workspace data in the current browser using `localStorage`; Firebase and all server integrations are intentionally not connected in this phase.

## Run locally

1. Install Node.js LTS.
2. Open this project folder in Terminal / Command Prompt.
3. Run `npm install`.
4. Run `npm start` and open `http://localhost:3000`.

## Demo access

- Super Admin login ID / email: `admin@retailpro.demo`
- Super Admin password: `admin123`
- Create a shop owner from the Super Admin screen. Then log out and sign in with the owner login ID and password created there.

## Included areas

- Dashboard, POS billing, product inventory, product categories
- Purchase records, suppliers/vendors, customers, customer credit/udhaar
- Returns and exchanges, expenses, offers and discounts
- Barcode/SKU label records with browser print action
- Batch/expiry tracking, warranty/repair tracking
- Leads and follow-ups, team, attendance, payroll
- Multi-store records, notifications/reminders, reports and settings
- Business types include general retail, grocery, sports, fashion, cosmetics, footwear, pharmacy, electronics, hardware, electrical, furniture/interior, stationery, gifts/toys, auto parts, home decor, wholesale and an `Other` option with a custom business type field.

## Important demo limitations before Firebase integration

- All records are browser-local and are not synced across devices or users. Clearing browser data can remove demo records.
- Login and permissions are demo-only. Do not use real customer data or real passwords.
- UPI/card gateway, actual barcode scanner hardware, WhatsApp/SMS/email delivery, cloud backup, GST e-invoice/e-way bill, multi-device sync, real stock ledger automation and production security require backend/provider integration.
- Purchase, expense, return, credit and other management records can be entered and maintained locally. They are not yet automatically reconciled with accounting, stock and payment ledgers.
- Before production, connect Firebase Authentication and Firestore, implement per-workspace security rules, validate role permissions server-side, and migrate the local demo schema deliberately.
