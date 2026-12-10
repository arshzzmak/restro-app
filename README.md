# restro-app
a fully functional restro app for staffs and management 
Zafaran Mandhi & Grill – Staff App

Staff-only restaurant app (not for customers). Royal dark blue + warm theme, mobile-first with bottom tabs.

Files
index.html – the app (open this)
style.css – theme
data.json – starting staff, dishes, 12 tables
README.md – this guide
Demo logins
Role	Username	Password
Admin	admin	admin123
Manager	manager	manager123
Cashier	cashier	cash123
Waiter	waiter1 / waiter2	waiter123
Chef	chef	chef123

Change these from Admin → Staff after first login.

Flow
Waiter: Tables → Take order → pick table → dishes/qty → Send to kitchen (chef gets a 🔔 alert + badge). Tables glow in the waiter's own colour. Close table sends the bill to the cashier.
Chef: Kitchen tab marks items ready; Dishes tab adds/removes dishes, edits price, sets availability.
Cashier: Billing → Bill → Paid (Cash/Online) → table becomes free. Filters: Today, Paid, Not paid, Cash, Online + daily totals.
Manager: Dashboard – today's orders, collected/pending, tables, staff on duty.
Admin: all tabs + staff (with ID/username/password generator), tables add/remove, dishes, login/logout history, order history (who took each order). Admin can log in through any role card.
Notes
Data is saved in the browser (localStorage) and syncs between tabs of the same browser. For several phones sharing live data, a backend (e.g. Firebase/Node + database) is needed – ask and I'll add it.
Keep data.json next to index.html; if it can't load, a small built-in starter set is used.
