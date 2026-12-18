# SpendWise Complete Code Study Guide & 50 Test Questions

This guide explains **every part of SpendWise** (`index.html`, `style.css`, and `script.js`) in plain English so you can understand how the project works even if you are new to web development, followed by **50 high-probability test/viva questions** (focused mainly on **HTML & CSS**).

---

## Part 1: The Big Picture (How the 3 Files Work Together)

Think of SpendWise like building a house:
1. **`index.html` (722 lines) — The Skeleton & Rooms**: Defines every element on the page (sidebar, top header, 7 screens/sections, forms, tables, charts, modal popup, toast notification container).
2. **`style.css` (1,367 lines) — The Paint, Layout & Interior Design**: Controls colors, light/dark themes, spacing, Flexbox/Grid layouts, rounded cards, animations, and mobile responsiveness.
3. **`script.js` (2,448 lines) — The Electricity & Brain**: Makes buttons clickable, validates forms, draws charts using **Chart.js**, calculates totals/health scores, and saves everything in the browser's **`localStorage`** so data stays saved even after refreshing.

### How the "7 Pages" Work Without Reloading (Single-Page App Pattern)
SpendWise has 7 screens (`Dashboard`, `Transactions`, `Budgets`, `Analytics`, `Savings Goals`, `Reports`, `Settings`). Instead of 7 separate `.html` files:
- All 7 `<section class="page-section">` blocks exist inside `index.html` at the same time.
- By default, CSS sets `.page-section { display: none; }` (hidden) and `.page-section.active { display: flex; }` (visible).
- When you click a sidebar button, JavaScript (`switchPage()`) removes `.active` from the other sections and adds `.active` to the selected section.

---

## Part 2: Complete Walkthrough of `index.html` (HTML Structure)

### 1. `<head>` Section (Lines 1–9)
- `<!DOCTYPE html>`: Tells the browser this document uses modern **HTML5**.
- `<html lang="en">`: Root element; `lang="en"` helps screen readers and search engines know the language is English.
- `<meta charset="UTF-8">`: Supports all characters, including currency symbols (`₹`, `$`, `€`, `£`) and emojis (`💸`, `📊`).
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">`: Essential for responsive design—tells mobile browsers to match the page width to the device screen instead of zooming out.
- `<title>SpendWise - Take Control of Your Money</title>`: Text shown in the browser tab.
- `<link rel="stylesheet" href="style.css">`: Connects the external CSS file.
- `<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>`: Loads the third-party **Chart.js** library from a CDN so `<canvas>` elements can render bar, line, pie, and doughnut charts.

### 2. App Shell: Sidebar & Main Wrapper (Lines 11–91 & 649–653)
- `<div class="app-container">`: Outer flex container holding the left sidebar and the right main area side-by-side.
- `<nav class="sidebar" id="sidebar" aria-label="Main Navigation">`:
  - Semantic `<nav>` tag for navigation links; `aria-label` describes it for screen readers.
  - `.brand`: App icon (`aria-hidden="true"` so screen readers skip decorative emoji), `<h1>SpendWise</h1>`, and tagline `<p>`.
  - `<ul class="nav-list">`: Unordered list containing 7 `<li>` items, each with a `<button type="button" class="nav-btn" id="nav-...">`.
    - Why `type="button"`? Inside or outside forms, `type="button"` ensures a button never accidentally submits a form.
    - `#nav-dashboard` starts with `class="nav-btn active"` so Dashboard is highlighted on initial load.
  - `.sidebar-footer`: Holds `#sidebarThemeBtn` (`🌙 Dark Mode`).
- `<div class="main-wrapper">`:
  - `<header class="topbar">`: Sticky top bar showing `<h2 id="pageTitle">Dashboard</h2>`, today's date (`#currentDateLabel`), `#privacyToggleBtn` (`👁️ Hide Amounts`), and `#topbarAddBtn` (`+ Add Transaction`).
  - `<main class="content">`: Semantic `<main>` tag wrapping the 7 page `<section>`s.
  - `<footer class="app-footer">`: Bottom note explaining data is stored locally via `LocalStorage`.

### 3. The 7 Page Sections (`<section class="page-section">`)

1. **Dashboard (`#dashboard-section`, Lines 93–287)** — starts with `class="page-section active"`:
   - `#dashWelcomeBanner`: Onboarding `<article>` with `.hidden` class (shown by JS only when `transactionsList.length === 0`).
   - `.dash-toolbar`:
     - `.segmented-control` with `role="group"` and `aria-label="Dashboard Time Period"` for switching `This Month`, `Last Month`, `All Time`.
     - `.quick-actions-strip` with `.quick-pill` buttons (`− Expense`, `+ Income`, `🎯 Set Budget`, `🏦 New Goal`).
   - `.summary-grid`: 4 clickable KPI `<article>` cards (`#kpiBalanceCard`, `#kpiIncomeCard`, `#kpiExpenseCard`, `#kpiSavingsCard`) displaying `#dashBalance`, `#dashIncome`, `#dashExpense`, `#dashSavings`.
   - Charts row (`.two-col-grid.dash-charts-grid`):
     - **Cashflow Trend**: Controls for `3M`/`6M`/`12M` and `Bar`/`Line`, plus `<canvas id="dashBarChart">`.
     - **Spending Breakdown**: Controls for `Category`/`Method`, `<canvas id="dashPieChart">`, and `#dashCategoryPills` container.
   - Watchlist & Spotlight row (`.two-col-grid`): `#dashBudgetWatchlist` and `#dashGoalSpotlight`.
   - Alerts & Health Score row (`.two-col-grid`): `#smartAlertsBox` and `.health-widget` (`.health-ring` circular gauge + `#healthScoreBar` linear progress bar).
   - **Recent Transactions Table**: `<table class="data-table">` with `<thead>` (column headings, `<th class="text-right">Amount</th>`) and empty `<tbody id="recentTransactionsBody"></tbody>` filled dynamically by JS.

2. **Transactions (`#transactions-section`, Lines 290–373)**:
   - Search & Filter card (`.filter-grid`): `<label for="...">` paired with inputs (`#txSearchInput` text, `#txFilterDate` date, `#txFilterCategory` select, `#txFilterType` select) + `#txClearFiltersBtn`.
   - All Transactions card: Shows `#txCountLabel` and `<table class="data-table">` with `<tbody id="transactionsTableBody">`.
   - Recurring Monthly Expenses card: `<form id="recurringForm" class="inline-form">` with HTML5 validation attributes (`required`, `min="1"`, `max="28"`, `step="0.01"`), plus `#recurringList`.

3. **Budgets (`#budgets-section`, Lines 376–399)**:
   - `<form id="budgetForm" class="inline-form">`: Includes `<input type="hidden" id="budgetEditCategory" value="">` to track whether the form is creating a new budget or editing an existing one.
   - `<div id="budgetsContainer" class="cards-grid"></div>`: JS injects budget cards here.

4. **Analytics (`#analytics-section`, Lines 402–460)**:
   - `.three-col-grid`: 3 summary cards (Highest Spending Category, Average Daily Spending, Month-over-Month Comparison).
   - `.two-col-grid`: `<canvas id="analyticsPieChart">` and `<canvas id="analyticsBarChart">`.
   - Full-width card: `<canvas id="analyticsLineChart">` inside `.chart-box.tall`.

5. **Savings Goals (`#goals-section`, Lines 463–492)**:
   - `<form id="goalForm" class="inline-form">`: Goal Name, Target Amount, Initial Saved (`value="0"`, `min="0"`), Target Date (`type="date"`).
   - `<div id="goalsContainer" class="cards-grid"></div>`: JS injects goal cards here.

6. **Reports (`#reports-section`, Lines 495–585)**:
   - Month picker: `<label for="reportMonthInput" class="sr-only">Select Month</label>` (hidden visually, readable by screen readers) + `<input type="month" id="reportMonthInput">` + `#exportCsvBtn`.
   - `.summary-grid` of 4 `.mini-stat` boxes (`#reportIncome`, `#reportExpense`, `#reportNet`, `#reportGoalsSaved`).
   - 3 tables: Category-wise breakdown (`#reportCategoryBody`), Savings Goals summary (`#reportGoalsBody`), and Date-wise transactions (`#reportTransactionsBody`).

7. **Settings (`#settings-section`, Lines 588–646)**:
   - Preferences card: Theme button (`#settingsThemeBtn`) and Currency `<select id="settingsCurrencySelect">` with options `₹`, `$`, `€`, `£`.
   - Backup & Demo Data card: Sample data (`#loadSampleBtn`), JSON export (`#exportJsonBtn`), hidden file input wrapped inside a styled `<label class="btn btn-outline file-upload-btn" for="importJsonInput">` (`accept=".json"`), and Clear Data (`#clearDataBtn`).
   - Manage Expense Categories card: `#categoryForm` and `#categoriesList` (renders category chips).

### 4. Floating Button, Modal, Toast & Script (Lines 655–722)
- **Floating Action Button**: `<button type="button" class="fab" id="floatingAddBtn" aria-label="Quick Add Transaction">+</button>`.
- **Transaction Modal (`#transactionModal`)**:
  - `class="modal-backdrop hidden"`, `role="dialog"`, `aria-modal="true"`, `aria-labelledby="txModalTitle"`.
  - `<form id="transactionForm" novalidate>`: `novalidate` disables default browser error popups so JS (`validateTransactionInputs`) can show custom error styling inside `#txFormError`.
  - `<input type="hidden" id="txEditId" value="">`: Empty when adding; holds the transaction ID when editing.
- **Toast Box (`#toastBox`)**: `aria-live="polite"` tells screen readers to announce pop-up notifications without interrupting the user.
- `<script src="script.js"></script>`: Placed at the **bottom of `<body>`** so all HTML elements exist in the DOM before JavaScript runs (and page rendering isn't blocked).

---

## Part 3: Complete Walkthrough of `style.css` (CSS Styling & Layout)

### 1. CSS Variables & Dark Theme (Lines 1–44)
- `:root { ... }` defines global CSS Custom Properties (`--bg-body`, `--bg-card`, `--bg-sidebar`, `--text-main`, `--primary`, `--income`, `--expense`, `--warning`, `--shadow-card`, `--radius: 12px`, etc.) for **Light Mode**.
- `[data-theme="dark"] { ... }` overrides those exact same variables when JS adds `data-theme="dark"` to `<html>` (`document.documentElement`).
- **Why this is great**: Every component uses `var(--bg-card)` or `var(--text-main)`, so switching themes updates the entire app automatically without rewriting individual component rules.

### 2. Reset & Utility Classes (Lines 46–71, 362–382)
- `* { box-sizing: border-box; margin: 0; padding: 0; }`:
  - `box-sizing: border-box` ensures `padding` and `border` are included inside an element's declared `width`/`height` rather than adding extra size.
- `body`: Sets `"Segoe UI", Arial, sans-serif`, `line-height: 1.5`, and smooth `transition` for `background-color` and `color` when toggling themes.
- `.sr-only`: Screen-reader-only class (1px × 1px clipped element).
- `.hidden`: `display: none !important;` — `!important` guarantees it overrides `display: flex` on `.modal-backdrop` or `.card`.
- Color & alignment helpers: `.text-income`, `.text-expense`, `.text-primary`, `.text-right`, `.muted-text`.

### 3. App Shell Layout (Lines 73–229)
- `.app-container`: `display: flex; min-height: 100vh;` (at least full viewport height).
- `.sidebar`: `width: 250px; position: fixed; top: 0; left: 0; bottom: 0; z-index: 30; display: flex; flex-direction: column;`. Because it is `position: fixed`, it stays locked on the left while content scrolls.
- `.nav-list`: `flex: 1;` pushes `.sidebar-footer` cleanly to the bottom of the sidebar.
- `.main-wrapper`: `flex: 1; margin-left: 250px; min-width: 0;`.
  - `margin-left: 250px` prevents the main content from sliding underneath the fixed 250px sidebar.
  - `min-width: 0` prevents flex/grid children (like wide tables or charts) from overflowing horizontally.
- `.topbar`: `position: sticky; top: 0; z-index: 20;` keeps the header pinned to the top as you scroll down.

### 4. Page Visibility & Animation (Lines 231–252)
- `.page-section { display: none; }` hides inactive sections.
- `.page-section.active { display: flex; animation: fadeInPage 0.28s ease; }` reveals the active section with a smooth opacity + 6px upward slide via `@keyframes fadeInPage`.

### 5. Cards, Grids & Typography (Lines 254–360)
- **CSS Grid classes**:
  - `.summary-grid`: `grid-template-columns: repeat(4, 1fr);` (4 equal columns).
  - `.two-col-grid`: `repeat(2, 1fr)` (2 equal columns).
  - `.three-col-grid`: `repeat(3, 1fr)` (3 equal columns).
  - `.cards-grid`: `repeat(auto-fill, minmax(300px, 1fr))` — automatically fits as many 300px+ cards per row as space allows (used for Budgets & Goals).
  - `.filter-grid`: `2fr 1fr 1fr 1fr` — search bar gets twice the width of Date, Category, and Type dropdowns.
  - `.inline-form`: `repeat(auto-fit, minmax(160px, 1fr)); align-items: end;` — aligns form inputs and submit button cleanly along the bottom edge.
  - `.breakdown-layout`: `1.1fr 0.9fr` — doughnut chart and category pills side by side.
- `.summary-value`: Uses `font-variant-numeric: tabular-nums;` so digits align vertically without jittering during the count-up animation.

### 6. Buttons, Inputs & Progress Bars (Lines 384–545)
- `.btn`: `display: inline-flex; align-items: center; justify-content: center; cursor: pointer; font-family: inherit;` with `.btn:active { transform: scale(0.98); }` press effect.
- Variants: `.btn-primary`, `.btn-outline`, `.btn-danger`, `.btn-small`.
- Inputs: Styled uniformly with `input[type="text"], input[type="number"], input[type="date"], input[type="month"], select` and custom `:focus` ring (`outline: 2px solid var(--primary-soft); border-color: var(--primary);`).
- Progress bars: `.progress-track` (`border-radius: 999px; overflow: hidden;`) wraps `.progress-fill` (`width: 0%; transition: width 0.5s ease;`) with `.green`, `.orange`, and `.red` modifier classes.

### 7. Charts, Tables, Modals, FAB, Health Ring & Toasts (Lines 547–1264)
- `.chart-box`: `position: relative; height: 270px; width: 100%; overflow: hidden;` (required by Chart.js when `maintainAspectRatio: false`).
- `.table-wrap`: `overflow-x: auto;` makes wide tables horizontally scrollable on small screens.
- `.data-table`: `border-collapse: collapse;` removes double borders between cells; `white-space: nowrap;` keeps table rows tidy.
- `.file-upload-btn input[type="file"] { display: none; }`: Hides the ugly default browser file input while keeping it clickable through its parent `<label>`.
- `.fab`: `position: fixed; right: 26px; bottom: 26px; width: 54px; height: 54px; border-radius: 50%; z-index: 40;`.
- `.modal-backdrop`: `position: fixed; top: 0; left: 0; right: 0; bottom: 0;` + `display: flex; align-items: center; justify-content: center; z-index: 60;` centers `.modal-card` (`max-width: 480px`) over a semi-transparent dark overlay.
- `.health-ring`: `border-radius: 50%; background: conic-gradient(...);` creates the circular donut progress gauge around `.health-ring-inner`.
- `.toast-box`: `position: fixed; top: 76px; right: 24px; z-index: 80; pointer-events: none;` (`pointer-events: none` ensures toasts don't block clicks underneath them).

### 8. Responsive Breakpoints (Lines 1265–1367)
- **Tablet (`@media (max-width: 1080px)`)**:
  - `.summary-grid` drops from 4 columns to 2 columns.
  - `.two-col-grid`, `.three-col-grid`, `.breakdown-layout` stack into `1fr` (single column).
  - `.filter-grid` becomes 2 columns (`1fr 1fr`).
- **Mobile (`@media (max-width: 820px)`)**:
  - `.sidebar` transforms from a left vertical panel into a **fixed bottom navigation bar** (`width: 100%; top: auto; bottom: 0; flex-direction: row;`).
  - `.brand` and `.sidebar-footer` are hidden (`display: none;`).
  - `.nav-list` becomes a 7-column grid (`grid-template-columns: repeat(7, minmax(0, 1fr))`), and `.nav-label` truncates long labels with `text-overflow: ellipsis`.
  - `.main-wrapper` removes `margin-left` (`0`) and adds `padding-bottom: 72px;` so the bottom nav doesn't cover content.
  - `.fab` moves up to `bottom: 80px;` so it sits above the bottom bar.
  - `.summary-grid`, `.filter-grid`, `.two-col-form` become 1 column (`1fr`).

---

## Part 4: Complete Walkthrough of `script.js` (JavaScript Logic)

`script.js` is organized into **11 clean sections**:

1. **DATA (Lines 1–74)**:
   - `STORAGE_KEYS`: Keys used in `localStorage` (`spendwiseTransactions`, `spendwiseBudgets`, `spendwiseGoals`, `spendwiseRecurring`, `spendwiseCategories`, `spendwiseSettings`).
   - Arrays in memory: `transactionsList`, `budgetsList`, `goalsList`, `recurringList`, `categoriesList`, `appSettings`, plus Chart.js instance variables (`dashBarChartObj`, `dashPieChartObj`, etc.) and dashboard UI state (`dashPeriodMode`, `dashCashflowMonths`, `dashCashflowChartType`, `dashBreakdownMode`, `dashRecentFilter`, `hideBalancesMode`).
2. **HELPERS (Lines 77–407)**:
   - `loadData` / `saveData`: Wraps `localStorage.getItem/setItem` with `JSON.parse` / `JSON.stringify` inside `try/catch`.
   - `normalizeBudgetsData`: Converts either an object map or array into clean `{ category, limit }` objects.
   - `formatMoney` & `formatMaskedMoney`: Formats numbers with `toLocaleString("en-IN")` + currency symbol (or masks with `•••••` in privacy mode).
   - `escapeHtml`: Escapes `&`, `<`, `>`, `"` to prevent broken HTML or XSS injection when building strings for `innerHTML`.
   - Date & math helpers: `getTodayDateString`, `getMonthKey`, `formatMonthLabel`, `getMonthTotalByType`, `getCategorySpentForMonth`, `getCategoryBreakdownList`, `getPaymentBreakdownList`.
   - `switchPage(pageName)` & `refreshAllViews()`: Keeps all 7 screens synchronized whenever data changes.
3. **DASHBOARD (Lines 410–767)**:
   - `animateCardValue`: Uses `setInterval` (14 steps × 20ms) to smoothly count up KPI numbers.
   - `renderDashboard`: Computes all-time net balance, period income/expenses, total savings, watchlist (top 3 budgets by % used), goal spotlight (with `+500` / `+1000` quick save), recent 5 transactions, and Chart.js cashflow & doughnut charts (destroying old chart instances first via `.destroy()`).
4. **TRANSACTIONS (Lines 770–1054)**:
   - Modal open/close (`openTransactionModal`, `closeTransactionModal`), dynamic category list switching between expense and income (`updateModalCategories`), validation (`validateTransactionInputs`), CRUD (`addNewTransaction`, `updateExistingTransaction`, `deleteTransaction`), and multi-criteria filtering + newest-first sorting (`renderTransactionsTable`).
5. **BUDGETS (Lines 1057–1204)**:
   - Create/update/delete category budgets, calculate % spent for the current month, apply color classes (`green` < 80%, `orange` 80–100%, `red` > 100%) and inline alert messages.
6. **ANALYTICS (Lines 1207–1438)**:
   - Calculates top spending category, average daily spending (`thisMonthExpense / daysElapsed`), and month-over-month % change, plus renders 3 Chart.js charts (Pie, 6-Month Bar, Daily Trend Line).
7. **GOALS (Lines 1441–1582)**:
   - Create goals, add money (`addMoneyToGoal`), calculate days remaining/overdue (`getDaysLeftText`), and render progress cards.
8. **REPORTS (Lines 1585–1741)**:
   - Monthly summary cards, 3 tables, and CSV export (`exportMonthlyReportCsv`) with `\uFEFF` UTF-8 BOM, CSV cell escaping (`escapeCsvCell`), `Blob`, and `URL.createObjectURL` via `triggerFileDownload`.
9. **SETTINGS (Lines 1744–1997)**:
   - Theme switching (`applyTheme` adds/removes `data-theme="dark"` on `document.documentElement`), currency switching, custom category management (protecting `"Other"`), JSON full backup export/import (`FileReader`), `clearAllUserData`, and `loadSampleData`.
10. **SMART FEATURES (Lines 2000–2247)**:
    - `renderSmartAlerts`: Warns at ≥80% budget, alerts at >100% budget, and flags if monthly spending jumped >10% over last month.
    - `renderFinancialHealthScore`: 0–100 score = **Savings Rate Score (0–50 pts, max at ≥30% saved)** + **Budget Control Score (0–50 pts, proportion of budgets within limit)**, rendered with a dynamic CSS `conic-gradient` ring.
    - `processDueRecurringExpenses`: Automatically adds recurring monthly transactions when `todayDay >= rule.dayOfMonth` and `rule.lastAddedMonth !== currentMonth`.
11. **START-UP CODE (Lines 2250–2448)**:
    - `setupEventListeners` & `setupDashboardInteractiveControls` attach click/change/submit/input/Escape-key listeners.
    - `document.addEventListener("DOMContentLoaded", startSpendWiseApp)` boots the app once the HTML DOM is ready.

---

## Part 5: 50 High-Probability Test Questions (Majorly HTML & CSS)

### Section A: HTML Questions (Questions 1–20)

**Q1. What is the purpose of `<!DOCTYPE html>` at line 1 of `index.html`?**
- **Answer:** It tells the browser that the document is written in **HTML5** so the browser renders it in standards mode instead of quirks mode.

**Q2. Why does `<head>` include `<meta charset="UTF-8">` and `<meta name="viewport" content="width=device-width, initial-scale=1.0">`?**
- **Answer:** `charset="UTF-8"` ensures symbols like `₹`, `€`, `£`, and emojis render properly. The `viewport` meta tag makes the page responsive on mobile devices by setting the viewport width to the device's screen width at 100% zoom (`initial-scale=1.0`).

**Q3. How are external CSS and JavaScript files linked in `index.html`?**
- **Answer:** CSS is linked in `<head>` using `<link rel="stylesheet" href="style.css">`. External Chart.js is loaded in `<head>` via `<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>`, and `script.js` is loaded at the bottom of `<body>` via `<script src="script.js"></script>`.

**Q4. Why is `<script src="script.js"></script>` placed at the bottom of `<body>` instead of inside `<head>`?**
- **Answer:** Placing it at the bottom ensures the browser parses and builds all HTML elements first before loading/executing `script.js`, preventing render blocking and ensuring DOM elements exist when referenced.

**Q5. Which semantic HTML5 elements are used in `index.html`, and why are they used?**
- **Answer:** `<nav>` (sidebar navigation), `<header>` (`.topbar`), `<main>` (main content area), `<section>` (the 7 distinct app pages), `<article>` (cards and welcome banner), and `<footer>` (`.app-footer`). Semantic tags improve readability, SEO, and screen-reader accessibility compared to using `<div>` everywhere.

**Q6. What is the difference between `id` and `class` attributes as used in `index.html`?**
- **Answer:** `id` must be unique on the page (e.g., `id="dashBalance"`, `id="transactionModal"`) and is used mainly by JavaScript (`document.getElementById`) and `<label for="...">`. `class` can be reused on many elements (e.g., `class="card"`, `class="btn btn-primary"`) and is used mainly for CSS styling.

**Q7. Why do all navigation and action buttons use `type="button"` instead of omitting `type`?**
- **Answer:** Inside a `<form>`, a `<button>` without `type` defaults to `type="submit"`, which would reload/submit the form unexpectedly. Using `type="button"` explicitly makes it a clickable button with no default submit action (while actual submit buttons use `type="submit"`).

**Q8. How are accessibility (ARIA) attributes used in `index.html`?**
- **Answer:**
  - `aria-label` on `<nav>`, `.fab`, `.modal-close`, and `#settingsCurrencySelect` gives screen readers clear names.
  - `aria-hidden="true"` on decorative emojis (`.brand-logo`, `.nav-icon`) prevents screen readers from reading emojis aloud.
  - `role="group"` on `.segmented-control` groups toggle buttons.
  - `role="dialog"`, `aria-modal="true"`, and `aria-labelledby="txModalTitle"` identify `#transactionModal` as a popup dialog.
  - `aria-live="polite"` on `#toastBox` announces toast notifications to screen readers.

**Q9. What is the purpose of `<label for="txAmountInput">`? What happens when you click the label?**
- **Answer:** Connecting a `<label>`'s `for` attribute to an input's `id` associates them for accessibility and automatically focuses (or activates) that input when the user clicks the label.

**Q10. How does SpendWise style a custom "Import Data (JSON)" button for `<input type="file">`?**
- **Answer:** In Settings (lines 622–625), the `<input type="file" id="importJsonInput" accept=".json">` is placed **inside** a `<label class="btn btn-outline file-upload-btn" for="importJsonInput">`. CSS hides the default file input (`display: none`), and clicking the styled `<label>` triggers the file picker dialog.

**Q11. What does the `accept=".json"` attribute do on `#importJsonInput`?**
- **Answer:** It hints to the OS file picker to filter and allow selecting only `.json` files.

**Q12. What HTML5 input types are used across SpendWise forms?**
- **Answer:** `text` (search/description/goal name), `number` (amounts & day of month), `date` (transaction date & goal target date), `month` (monthly report selector `#reportMonthInput`), `file` (JSON import), and `hidden` (`#budgetEditCategory`, `#txEditId`).

**Q13. What is the role of `<input type="hidden">` in `#budgetForm` (`#budgetEditCategory`) and `#transactionForm` (`#txEditId`)?**
- **Answer:** Hidden inputs store state invisibly inside a form—specifically the ID or category name of the item currently being edited—so `submit` handlers know whether to **update** an existing record or **add** a new one.

**Q14. What do `min`, `max`, `step`, and `required` attributes do on `<input type="number">` (e.g., `#recDayInput` and `#txAmountInput`)?**
- **Answer:** `min` and `max` restrict the allowed numeric range (e.g., `1` to `28` for recurring day of month), `step="0.01"` allows decimal values up to 2 decimal places (currency paise/cents), and `required` prevents empty submission in native HTML validation.

**Q15. Why does `<form id="transactionForm" novalidate>` have the `novalidate` attribute?**
- **Answer:** `novalidate` disables the browser's built-in validation tooltip popups so JavaScript (`validateTransactionInputs`) can perform custom validation and display errors cleanly in `#txFormError` and as a toast.

**Q16. How are HTML tables structured in SpendWise (e.g., `#recentTransactionsBody` and `#transactionsTableBody`)?**
- **Answer:** They use `<table class="data-table">` containing `<thead>` (header row `<tr>` with `<th>` cells) and an empty `<tbody>` with an `id`. JavaScript dynamically fills `<tbody>` with `<tr>` and `<td>` rows.

**Q17. What does `colspan="5"` or `colspan="7"` do in empty-state table rows generated by JS?**
- **Answer:** `colspan` merges a single `<td>` cell across all 5 (or 7) columns of the table so the `"No transactions yet"` message spans the full width cleanly.

**Q18. Which HTML tag is used to draw all the charts, and why?**
- **Answer:** The `<canvas>` element (e.g., `<canvas id="dashBarChart">`, `<canvas id="analyticsPieChart">`). `<canvas>` provides a bitmap drawing surface required by **Chart.js** to render graphics.

**Q19. Why are HTML entities like `&amp;` used in `Search &amp; Filter Transactions`?**
- **Answer:** `&` is a reserved character in HTML used to start character entities. Writing `&amp;` ensures valid HTML and displays a literal `&`.

**Q20. What does `<label for="reportMonthInput" class="sr-only">Select Month</label>` achieve?**
- **Answer:** It provides a proper accessible label for the month picker without taking up visual space on screen, because `.sr-only` hides it visually while keeping it readable for screen readers.

---

### Section B: CSS Questions (Questions 21–42)

**Q21. What is `:root` in `style.css` and why are CSS variables (`--primary`, `--bg-card`, etc.) defined inside it?**
- **Answer:** `:root` matches the root `<html>` element. Defining custom properties (`--variable-name`) in `:root` makes them globally available across the entire stylesheet via `var(--variable-name)`, making colors, shadows, and border radius easy to maintain in one place.

**Q22. How does Dark Mode work in `style.css`?**
- **Answer:** Lines 25–44 define `[data-theme="dark"] { ... }`, which redefines the same CSS variables with dark colors. When JavaScript sets `data-theme="dark"` on `<html>`, every rule using `var(...)` automatically updates to dark mode colors.

**Q23. Explain `* { box-sizing: border-box; margin: 0; padding: 0; }`.**
- **Answer:** The universal selector `*` resets default browser margins and padding to `0` for consistency, and `box-sizing: border-box` makes an element's `width` and `height` include its `padding` and `border` (preventing layout overflow).

**Q24. How is the `.hidden` utility class implemented, and why does it use `!important`?**
- **Answer:** `.hidden { display: none !important; }`. The `!important` flag guarantees `.hidden` overrides higher-specificity rules like `.modal-backdrop { display: flex; }` so elements always hide when `.hidden` is added.

**Q25. Explain how `.sr-only` hides an element visually while keeping it accessible.**
- **Answer:** It sets `position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0, 0, 0, 0);`, collapsing the element visually to zero visible area without using `display: none` (which would hide it from screen readers too).

**Q26. What is the difference between `display: flex` and `display: grid` as used in `style.css`?**
- **Answer:**
  - **Flexbox** (1-dimensional, row or column) is used for `.app-container`, `.sidebar`, `.topbar`, `.card-header`, `.btn`, and `.watchlist-stack`.
  - **CSS Grid** (2-dimensional rows & columns) is used for `.summary-grid` (4 columns), `.two-col-grid` (2 columns), `.three-col-grid` (3 columns), `.cards-grid`, `.filter-grid`, and `.inline-form`.

**Q27. What does `grid-template-columns: repeat(4, 1fr);` mean in `.summary-grid`?**
- **Answer:** It creates 4 equal columns, where each column takes `1fr` (one equal fraction of the available grid space).

**Q28. Explain `grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));` in `.cards-grid` vs `auto-fit` in `.inline-form`.**
- **Answer:** Both automatically wrap items onto new rows so every item is at least `300px` (or `160px`) wide and stretches up to `1fr`. `auto-fill` keeps empty track slots if there are few items, whereas `auto-fit` collapses empty tracks so existing items stretch to fill the whole row.

**Q29. Explain `grid-template-columns: 2fr 1fr 1fr 1fr;` in `.filter-grid`.**
- **Answer:** It splits the row into 5 fractional units total: the first column (Search input) gets `2/5` (40%) width, while Date, Category, and Type each get `1/5` (20%).

**Q30. Why does `.main-wrapper` have `margin-left: 250px;` and `min-width: 0;`?**
- **Answer:** `.sidebar` is `position: fixed` with `width: 250px`, taking it out of normal document flow; `margin-left: 250px` shifts `.main-wrapper` to the right so it doesn't overlap the sidebar. `min-width: 0` overrides Flexbox's default `min-width: auto`, allowing charts and `.table-wrap` to shrink/scroll instead of pushing past the screen edge.

**Q31. Compare `position: fixed`, `position: sticky`, and `position: relative` in `style.css`.**
- **Answer:**
  - `position: fixed` (`.sidebar`, `.fab`, `.modal-backdrop`, `.toast-box`): Positioned relative to the **browser viewport**; stays in place even when scrolling.
  - `position: sticky` (`.topbar` with `top: 0`): Flows normally until scrolling reaches `top: 0`, then sticks to the top of the viewport.
  - `position: relative` (`.chart-box`, `.kpi-card`, `.file-upload-btn`): Remains in normal flow and serves as a positioning anchor (e.g., Chart.js uses a `relative` container for responsive canvas sizing).

**Q32. Explain the `z-index` stacking layers used in `style.css`.**
- **Answer:** Higher `z-index` appears on top of lower `z-index` for positioned elements:
  - `.topbar`: `z-index: 20`
  - `.sidebar`: `z-index: 30`
  - `.fab`: `z-index: 40`
  - `.modal-backdrop`: `z-index: 60` (covers topbar, sidebar, and FAB)
  - `.toast-box`: `z-index: 80` (appears even above modals)

**Q33. How are the 7 app pages switched and animated in CSS?**
- **Answer:** `.page-section` has `display: none;`. When `.active` is added, `.page-section.active` sets `display: flex;` and runs `animation: fadeInPage 0.28s ease;`, which uses `@keyframes fadeInPage` to transition `opacity` from `0` to `1` and `transform: translateY(6px)` to `0`.

**Q34. Why is `font-variant-numeric: tabular-nums;` applied to `.summary-value` and `.mini-stat strong`?**
- **Answer:** `tabular-nums` gives every digit (`0–9`) the exact same width, preventing numbers from shifting sideways while the dashboard count-up animation runs and keeping currency columns aligned.

**Q35. How do `.progress-track` and `.progress-fill` create smooth rounded progress bars?**
- **Answer:** `.progress-track` sets `border-radius: 999px; overflow: hidden;` (pill shape that clips inner edges), while `.progress-fill` has `height: 100%; border-radius: 999px; transition: width 0.5s ease, background-color 0.3s ease;` so width and color updates animate smoothly.

**Q36. How does `.health-ring` create the circular Financial Health Score gauge?**
- **Answer:** `.health-ring` is an `88px × 88px` circle (`border-radius: 50%`) using `background: conic-gradient(var(--primary) Xdeg, var(--bg-muted) 0deg);` (updated dynamically by JS), and `.health-ring-inner` is a smaller `66px × 66px` centered circle in `--bg-card` color that masks the center to leave a ring.

**Q37. Why does `.table-wrap` use `overflow-x: auto;` and `.data-table` use `border-collapse: collapse;` and `white-space: nowrap;`?**
- **Answer:** `border-collapse: collapse` merges adjacent table cell borders into clean single lines. `white-space: nowrap` prevents cell text from wrapping awkwardly onto multiple lines, and `overflow-x: auto` adds a horizontal scrollbar on small screens so the table doesn't break the page layout.

**Q38. How does `.modal-backdrop` center the modal dialog box on screen?**
- **Answer:** It covers the full screen (`position: fixed; top: 0; left: 0; right: 0; bottom: 0;`) with a dark semi-transparent background (`rgba(15, 23, 42, 0.55)`) and uses `display: flex; align-items: center; justify-content: center;` to center `.modal-card` both vertically and horizontally.

**Q39. Why does `.toast-box` have `pointer-events: none;`?**
- **Answer:** Because `.toast-box` floats over the top-right corner (`z-index: 80`), `pointer-events: none` lets mouse clicks pass straight through the toast container so it never blocks buttons underneath it.

**Q40. Explain the two responsive breakpoints in `style.css` (`1080px` and `820px`).**
- **Answer:**
  - `@media (max-width: 1080px)` (tablets/small laptops): `.summary-grid` changes from 4 to 2 columns, `.two-col-grid`/`.three-col-grid`/`.breakdown-layout` stack into 1 column, and `.filter-grid` becomes 2 columns.
  - `@media (max-width: 820px)` (mobile): `.summary-grid`, `.filter-grid`, and `.two-col-form` stack into 1 column, `.sidebar` becomes a fixed bottom bar, `.main-wrapper` removes `margin-left: 250px` and adds `padding-bottom: 72px`, and `.fab` moves up to `bottom: 80px`.

**Q41. How does the sidebar transform into a 7-icon mobile bottom navigation bar under `max-width: 820px`?**
- **Answer:** `.brand` and `.sidebar-footer` are hidden (`display: none`), `.sidebar` moves to `bottom: 0; top: auto; width: 100%; height: auto;`, `.nav-list` switches to `display: grid; grid-template-columns: repeat(7, minmax(0, 1fr));`, `.nav-btn` stacks icon above text (`flex-direction: column; font-size: 9px;`), and `.nav-label` uses `overflow: hidden; text-overflow: ellipsis; white-space: nowrap;` so labels never overflow.

**Q42. What pseudo-classes are used in `style.css` and what do they do?**
- **Answer:**
  - `:hover`: Highlights nav buttons, cards (`.summary-card:hover { transform: translateY(-2px); }`), table rows, `.fab`, and `.quick-pill` on mouse hover.
  - `:active`: Scales `.btn` down slightly (`transform: scale(0.98)`) when pressed.
  - `:focus`: Adds a blue outline ring on focused inputs/selects for keyboard accessibility.
  - `:last-child`: Removes the bottom border from the final `.settings-row` (`border-bottom: none;`).

---

### Section C: HTML + CSS + JavaScript Bridge Questions (Questions 43–50)

**Q43. What happens when `DOMContentLoaded` fires at line 2448 of `script.js`?**
- **Answer:** `startSpendWiseApp()` runs: it loads saved data from `localStorage`, applies the light/dark theme, sets default dropdown/date values, auto-adds any due recurring expenses, attaches all event listeners, and renders all views.

**Q44. Why does `handleTransactionSubmit` (and other form submit handlers) call `event.preventDefault()`?**
- **Answer:** By default, submitting an HTML `<form>` reloads the browser page. `event.preventDefault()` stops that reload so JavaScript can validate inputs, save to `localStorage`, and update the UI dynamically.

**Q45. How does SpendWise store data without a backend database?**
- **Answer:** It uses the browser's `localStorage` API (`localStorage.setItem` / `getItem`) with `JSON.stringify()` to convert JavaScript arrays/objects to text when saving, and `JSON.parse()` to convert text back into arrays/objects when loading.

**Q46. What is the purpose of `escapeHtml()` before inserting user text into `innerHTML`?**
- **Answer:** It converts `&`, `<`, `>`, and `"` into HTML entities (`&amp;`, `&lt;`, `&gt;`, `&quot;`) so user-entered descriptions or category names cannot break the HTML layout or execute malicious scripts (**XSS protection**).

**Q47. Why do `renderDashboardCharts()` and `renderAnalyticsCharts()` call `.destroy()` on Chart.js objects before redrawing?**
- **Answer:** Chart.js attaches an active instance to a `<canvas>`. If you draw a new chart on the same `<canvas>` without calling `.destroy()` first, old charts overlap, cause hover flicker, and leak memory.

**Q48. How does `switchPage(pageName)` coordinate HTML and CSS to show the right screen?**
- **Answer:** It loops through all 7 page names, updates `#pageTitle`, adds `.active` to both `<section id="<name>-section">` and `<button id="nav-<name>">`, and removes `.active` from the other 6—triggering CSS `.page-section.active` and `.nav-btn.active`.

**Q49. How do the modal (`#transactionModal`) close mechanisms work across HTML, CSS, and JS?**
- **Answer:** The modal opens when JS removes `.hidden` from `#transactionModal`. It closes (re-adds `.hidden`) in 4 ways: clicking `✕` (`#closeModalBtn`), clicking `Cancel` (`#cancelModalBtn`), clicking the dark `.modal-backdrop` outside `.modal-card` (`if (event.target === this)`), or pressing the `Escape` key.

**Q50. How does the `Export CSV` feature generate a downloadable file purely in the browser?**
- **Answer:** `exportMonthlyReportCsv()` builds CSV text (escaping quotes with `escapeCsvCell` and adding `\uFEFF` for Excel UTF-8 support), wraps it in a `new Blob(...)`, creates a temporary URL via `URL.createObjectURL()`, attaches it to a temporary `<a download="...">` link, programmatically clicks it, and then cleans up with `URL.revokeObjectURL()`.
