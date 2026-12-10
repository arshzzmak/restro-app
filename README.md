# Zafaran Mandhi & Grill – Staff App

Staff-only restaurant app (not for customers). Royal dark blue + warm theme, mobile-first with bottom tabs.

## Files
- `index.html` – the app (open this)
- `style.css` – theme
- `data.json` – starting staff, dishes, 12 tables
- `README.md` – this guide

## Logins & passwords sheet
All passwords are currently **9999**. They live in `passwords.csv` (open it in Excel / Google Sheets). Edit a password there, upload the file to GitHub, and the app picks it up on next load. Admin can also download the current sheet from Admin → Staff.

| Role | Username |
|---|---|
| Admin | admin |
| Manager | manager |
| Cashier | cashier |
| Waiter | waiter1 / waiter2 |
| Chef | chef |

## Flow
1. **Waiter**: Tables → Take order → pick table → dishes/qty → *Send to kitchen* (chef gets a 🔔 alert + badge). Tables glow in the waiter's own colour. *Close table* sends the bill to the cashier.
2. **Chef**: Kitchen tab marks items ready; Dishes tab adds/removes dishes, edits price, sets availability.
3. **Cashier**: Billing → Bill → Paid (Cash/Online) → table becomes free. Filters: Today, Paid, Not paid, Cash, Online + daily totals.
4. **Manager**: Dashboard – today's orders, collected/pending, tables, staff on duty.
5. **Admin**: all tabs + staff (with ID/username/password generator), tables add/remove, dishes, login/logout history, order history (who took each order). Admin can log in through any role card.

## Notes
- Data is saved in the browser (localStorage) and syncs between tabs of the same browser. For several phones sharing live data, a backend (e.g. Firebase/Node + database) is needed – ask and I'll add it.
- Keep `data.json` next to `index.html`; if it can't load, a small built-in starter set is used.
