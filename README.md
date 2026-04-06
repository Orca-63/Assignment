# Finvue — Finance Dashboard

A clean, interactive single-page finance dashboard built with vanilla HTML, CSS, and JavaScript (+ Chart.js). No build step required — just open `index.html` in any browser.

---

## Quick Start

```bash
# Option 1 — open directly
open index.html

# Option 2 — serve locally
npx serve .
# or
python3 -m http.server 8080
```

---

## Features

### Dashboard Overview
- **4 Summary Cards** — Net Balance, Total Income, Total Expenses, Savings Rate with month-over-month deltas
- **Balance Trend Chart** — Line chart with 6M / 12M toggle showing monthly net balance
- **Spending Donut Chart** — Categorical breakdown of expenses by category
- **Recent Transactions** — Quick-view of the last 5 activities

### Transactions
- **Full table** with Description, Date, Category, Amount, Type columns
- **Search** — live filter across name and category
- **Filters** — by Type (income/expense), Category, Month
- **Sorting** — by Date, Amount, Name (asc/desc toggle)
- **Pagination** — 8 rows per page
- **Add/Edit/Delete** — modal form (Admin only)
- **CSV Export** — downloads filtered results

### Role-Based UI (RBAC)
- **Admin** — full access: add, edit, delete transactions
- **Viewer** — read-only: all edit/delete controls hidden, info notice shown
- Role switcher in the sidebar footer; persists via localStorage

### Insights
- **6 Insight Cards** — Highest spending category, MoM expense change, MoM income change, Savings rate, Best month, Transaction count
- **Bar Chart** — Monthly Income vs Expenses side-by-side (last 6 months)
- **Category Breakdown** — ranked horizontal bar list of top expense categories

### UX Details
- **Dark luxury aesthetic** — deep navy/charcoal, gold accents, Playfair Display + DM Sans typography
- **Responsive** — adapts to mobile, tablet, desktop; sidebar collapses to hamburger menu
- **Toast notifications** — success/error/info feedback on actions
- **Empty states** — graceful messaging when no data matches filters
- **Data persistence** — transactions and role saved to `localStorage`
- **Smooth animations** — staggered fade-up on cards and rows

---

## State Management

All state lives in a single `state` object:

```js
{
  transactions: [],   // persisted to localStorage
  role: 'admin',      // persisted to localStorage
  filters: {},        // search, type, cat, month
  sort: {},           // col + dir
  page: 1,
  editId: null,
}
```

No framework — state mutations trigger explicit re-renders of affected sections only, keeping it fast and predictable.

---

## Technology

| Concern | Choice |
|---|---|
| Framework | Vanilla JS (no dependencies) |
| Charts | Chart.js 4 (CDN) |
| Fonts | Google Fonts (Playfair Display, DM Sans, DM Mono) |
| Styling | Custom CSS with variables |
| Persistence | localStorage |
| Build | None — single HTML file |

---

## Assumptions

- Seed data covers Jan–Jun 2025 with realistic salary, rent, groceries, and leisure transactions.
- "Viewer" vs "Admin" is simulated client-side; in production this would be enforced by a backend API.
- All monetary values are in USD.
- Months are derived from ISO date strings (`YYYY-MM-DD`).

---

## Folder Structure

```
finance-dashboard/
├── index.html    # Complete application (HTML + CSS + JS)
└── README.md
```
