# 💰 SpendWise – Personal Expense Tracker

**SpendWise** is a personal expense tracking dashboard built using React. It helps users record daily expenses, organize spending by category, monitor monthly budgets, and visualize their spending patterns through interactive charts.

## 🎯 Project Objective

The objective of SpendWise is to provide a simple and user-friendly way to manage everyday expenses, track spending habits, and stay within a monthly budget.

## ✨ Features

- **Dashboard:** View monthly budget, total expenses, remaining balance, and total expense entries.
- **Add Expenses:** Record expenses with a title, amount, category, and date.
- **Category Filters:** Filter expenses by Food, Travel, Books, and Other.
- **Search Expenses:** Find expenses quickly by searching their titles.
- **Delete Expenses:** Remove individual expense records.
- **Budget Management:** Update the monthly budget directly from the dashboard.
- **Budget Alerts:** Receive visual warnings when spending exceeds 80% of the budget or goes beyond the budget.
- **Analytics Dashboard:** Visualize spending patterns using bar and doughnut charts.
- **Local Storage:** Automatically persist expense records in the browser.
- **Lazy Loading:** Load the Analytics page on demand to improve initial page loading.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React | Frontend development |
| JavaScript (JSX) | Application logic |
| Tailwind CSS v4 | Styling and responsive design |
| React Router | Navigation |
| Recharts | Data visualization |
| Context API | Global state management |
| Local Storage | Data persistence |
| Vite | Development environment |

## 📁 Project Structure

```text
src/
├── components/
│   ├── Navbar.jsx
│   ├── StatCard.jsx
│   ├── Badge.jsx
│   ├── Button.jsx
│   ├── EmptyState.jsx
│   ├── ExpenseForm.jsx
│   ├── BudgetAlert.jsx
│   └── SearchBar.jsx
├── context/
│   └── ExpenseContext.jsx
├── pages/
│   ├── DashboardPage.jsx
│   ├── AnalyticsPage.jsx
│   └── NotFoundPage.jsx
├── App.jsx
├── main.jsx
└── index.css
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate into the project

```bash
cd spendwise
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

Open the local URL displayed in your terminal to access SpendWise.

## 📊 Learning Outcomes

Building SpendWise provided practical experience with:

- React functional components and hooks.
- Context API for managing shared application state.
- Reusable component architecture.
- React Router for multi-page navigation.
- Lazy loading with React Suspense.
- Data visualization using Recharts.
- Tailwind CSS for responsive interfaces.
- Local Storage for browser-based data persistence.
- Filtering and searching data in React.

## 🔮 Future Improvements

- Monthly and weekly expense reports.
- Expense editing functionality.
- Custom expense categories.
- Downloadable expense reports.
- Persistent monthly budget settings.
- Improved analytics and spending comparisons.

---

**SpendWise – Track your expenses. Manage your budget. Spend smarter.**