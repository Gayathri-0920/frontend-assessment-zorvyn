# FinPulse — Financial Dashboard

A clean, interactive financial dashboard built with **vanilla JavaScript** — no frameworks, no build tools, just HTML + CSS + JS.

---

## 🚀 Setup

```bash
# 1. Download / unzip the project folder
# 2. Open index.html directly in any browser
#    (No server needed — it's all static files)
open index.html
```

That's it. No npm install, no config.

---

## 📁 File Structure

```
finance-dashboard/
├── index.html              ← Entry point, loads all scripts
├── styles.css              ← Global styles & design tokens
├── state.js                ← Req 5: Central state management (observer pattern)
├── data.js                 ← Seed data + format helpers
├── app.js                  ← Root renderer, routing, layout
└── components/
    ├── overview.js         ← Req 1: Summary cards
    ├── charts.js           ← Req 1: SVG visualizations (trend + donut)
    ├── transactions.js     ← Req 2: Transactions list, filter, sort, paginate
    ├── rbac.js             ← Req 3: Role-based UI (viewer / admin)
    └── insights.js         ← Req 4: Spending insights & monthly comparison
```

---

## 🎨 Design Approach

**Aesthetic**: Dark editorial — charcoal background (`#0e0e0e`) with electric lime (`#c8f135`) as the sole accent color. This creates a high-contrast, focused reading experience common in financial terminals.

**Typography**:
- `Syne` (display/headings) — geometric, modern, bold
- `DM Mono` (body/data) — monospace, precise, readable for numbers

**Architecture**: The entire app uses a single shared state object (`State`) with a subscriber/observer pattern — similar in concept to Redux but written in ~100 lines of vanilla JS. Every component is a pure function of state.

---

## ✅ Requirements Coverage

| # | Requirement | Implementation |
|---|-------------|----------------|
| 1 | Dashboard Overview | `overview.js` (summary cards) + `charts.js` (SVG line + donut) |
| 2 | Transactions Section | `transactions.js` — search, type/category filter, column sort, pagination |
| 3 | Role-Based UI | `rbac.js` — viewer (read-only) / admin (add/edit/delete), topbar toggle |
| 4 | Insights Section | `insights.js` — top category, savings rate, MoM comparison, avg spend |
| 5 | State Management | `state.js` — central store, observer pattern, derived selectors |
| 6 | UI/UX | Responsive layout, empty states, mobile sidebar, CSS transitions |

---

## 🔐 Role-Based UI

Switch roles via the **topbar toggle** (top right corner):

- **Viewer** — can browse all data; add/edit/delete buttons are hidden
- **Admin** — full access; can add, edit, and delete transactions

No backend. Roles are simulated purely in the frontend `state.js`.

---

## 📊 Visualizations

Both charts are drawn in **pure SVG** — no charting library needed:

1. **Balance Trend** (line chart) — cumulative running balance over the last 6 months
2. **Spending Breakdown** (donut chart) — top 5 expense categories with percentages

---

## 💡 Insights Shown

1. Highest spending category (with % of total)
2. Savings rate with visual progress bar
3. Month-over-month income vs expense comparison
4. Biggest single expense transaction
5. Average daily spend across the recorded period

---

## 📱 Responsive

- Desktop: full sidebar + multi-column grids
- Tablet: charts stack to single column
- Mobile: hamburger sidebar, stacked cards, simplified table

---

## 🧪 Edge Cases Handled

- Empty transaction state shows contextual empty messages
- Filters with no results show a "Clear Filters" prompt
- Division-by-zero guarded in all percentage calculations
- Dates formatted safely with `T00:00:00` to avoid timezone shifts
- HTML in user inputs is escaped before rendering
