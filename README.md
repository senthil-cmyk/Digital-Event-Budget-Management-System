# Digital Event Budget Management System

A modular, client-side web application for planning, tracking, and analyzing event budgets, expenses, and vendors—built with pure **HTML5, CSS3, and Vanilla JavaScript** (no backend server or build tools required).

---

## Modules & Team Members

| # | Module | Directory | Developer | Roll No |
|---|--------|-----------|-----------|---------|
| 01 | **Authentication & Dashboard** | [`01-auth-and-dashbord/01-auth-and-dashboard/`](./01-auth-and-dashbord/01-auth-and-dashboard/) | PRAJWAL T | 4AL25CS106 |
| 02 | **Event Management** | [`02-event-management/02-event-management/`](./02-event-management/02-event-management/) | PRAJWAL ACHARYA | 4AL25CS107 |
| 03 | **Budget & Expense Tracker** | [`03-budget-and-expenses/03-budget-and-expenses/`](./03-budget-and-expenses/03-budget-and-expenses/) | PRAJWAL MANKANI | 4AL25CS108 |
| 04 | **Vendor Management** | [`04-VENDOR-MANAGEMENT/04-vendor-management/`](./04-VENDOR-MANAGEMENT/04-vendor-management/) | PRAMOD RATHOD | 4AL25CS109 |
| 05 | **Reports & Analytics** | [`05-reports-and-analytics/`](./05-reports-and-analytics/) | PRARTHANA N M | 4AL25CS110 |

---

## Key Features

- **Authentication & Dashboard (`01-auth-and-dashboard`):** Single-page Login, Register, and Dashboard views with inline validation, `localStorage` session persistence (`debs_user`, `debs_registered_user`), summary stat cards, CSS bar chart, and recent events table. Demo login: `demo@event.com` / `demo123`.
- **Event Management (`02-event-management`):** Create, edit, search, filter, and delete events with inline validation, confirmation modal, live summary counts, and `localStorage` persistence (`debs_events`).
- **Budget & Expense Tracker (`03-budget-and-expenses`):** Monitor event budget utilization with color-coded progress bars, category-wise breakdowns (Venue, Catering, Decoration, Entertainment, Photography, Miscellaneous), inline expense entry, category filtering, and `localStorage` persistence (`debs_expenses`).
- **Vendor Management (`04-vendor-management`):** Add, search, filter, sort, and delete service vendors, highlight the lowest-quoted vendor per category with a **Best Price** badge, compare quotes in a category price comparison table, and persist data in `localStorage` (`debs_vendors`).
- **Reports & Analytics (`05-reports-and-analytics`):** Visualizes Budget vs. Actual Spend, Expense by Category, and Monthly Expense Trends (via Chart.js CDN with offline fallback), event-wise status tables, category insights, and print/PDF export.

---

## System Flowchart

```mermaid
flowchart TD
    A["01: Login / Register (Auth)"] --> B["01: Dashboard"]
    B --> C["02: Event Management"]
    B --> D["03: Budget & Expense Tracker"]
    B --> E["04: Vendor Management"]
    B --> F["05: Reports & Analytics"]
    C -->|"debs_events (localStorage)"| D
    D -->|"debs_expenses (localStorage)"| F
    E -->|"debs_vendors (localStorage)"| D
    F --> G["Print / Save PDF Report"]
```

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/senthil-cmyk/Digital-Event-Budget-Management-System.git
   cd Digital-Event-Budget-Management-System
   ```
2. Open any module's `index.html` directly in a modern web browser (Chrome, Edge, Firefox, or Safari), **or** serve the repository root with a local static server:
   ```bash
   python3 -m http.server 8000
   ```
   and open `http://localhost:8000` in your browser.
