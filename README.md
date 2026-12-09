# Personal Budget Tracker in Excel 💰

## 📌 Project Overview

The Personal Budget Tracker is an Excel-based tool that helps track income and expenses, compare spending with monthly budgets, and understand savings habits.



Users enter transactions once, and the tracker automatically calculates category totals, flags overspending and updates a visual dashboard.



Personal Budget Tracker Dashboard

> **Note:** All transactions and budget amounts (in ₹) are sample values created for demonstration, not real financial records.

## 🎯 Objectives

- Organize income and expenses in a simple, structured sheet.
- Calculate total spending per category and per month automatically.
- Highlight overspending using formulas and conditional formatting.
- Visualize spending distribution and savings progress.

## ✨ Key Features

- **Transaction Log:** Date, Category, Description, Amount and Type (Income/Expense) with dropdowns.
- **Budget vs Actual:** Every category is flagged as Over budget, Near limit or Within budget.
- **Monthly View:** Red cells show months where spending crossed the monthly budget.
- **Savings Tracker:** Monthly and cumulative savings with savings rate.
- **Overspending Alerts:** A dashboard table with colored status labels.

## 🛠️ Excel Tools Used

| Tool / Function                    | Purpose                                               |
| ---------------------------------- | ----------------------------------------------------- |
| SUMIFS                             | Total spending by category and by month               |
| IF                                 | Over budget / Near limit / Within budget status       |
| Conditional Formatting             | Highlighting overspending                             |
| Data Validation                    | Dropdowns for Category and Type                       |
| EDATE, TEXT, INDEX, MATCH, COUNTIF | Month window, labels and dynamic insights             |
| Charts                             | Pie chart, clustered column, line chart and bar chart |

## 🏗️ How It Works

1. Add each transaction on the `Transactions` sheet.
2. The `Summary` sheet adds up spending with SUMIFS and checks it against the budgets.
3. IF formulas and conditional formatting flag overspending.
4. The `Dashboard` sheet shows KPIs, charts and the alerts table.

| Sheet          | Purpose                                        |
| -------------- | ---------------------------------------------- |
| `Dashboard`    | KPI cards, 4 charts and overspending alerts    |
| `Summary`      | Budget vs actual, monthly spending and savings |
| `Transactions` | Data entry                                     |
| `Lists`        | Category list for dropdowns                    |
| `Notes`        | Assumptions and instructions                   |

## 📈 Example Results (Sample Data, Jun to Nov 2026)

| Metric         | Value     |
| -------------- | --------- |
| Total income   | ₹2,82,000 |
| Total expenses | ₹2,34,666 |
| Net savings    | ₹47,334   |
| Savings rate   | 16.8%     |

- 3 of 10 categories went over budget: Groceries, Dining Out and Shopping.
- Shopping was the most overspent category, ₹10,100 above budget.

## 📖 How to Use

1. Open `Personal_Budget_Tracker.xlsx` in Excel.
2. Replace the sample rows on `Transactions` with your own data.
3. Edit the yellow **Monthly Budget** cells on `Summary`.
4. Change the **Start month** to move the 6-month window.
5. Check the `Dashboard` sheet.

## ⚠️ Limitations

- Covers a 6-month window at a time.
- Formulas read transaction rows 2 to 2000.
- The 20% savings rate comparison is a common rule of thumb, not financial advice.

## 🚀 Future Enhancements

- Extend to a 12-month yearly view.
- Add savings goals and progress tracking.
- Support multiple accounts or wallets.
- Add recurring transactions.

## 👩‍💻 Developed By

**Nilakshi Chouhan**



B.Tech – Computer Science and Engineering



Government Women Engineering College, Ajmer

## 📄 License

This project is developed for educational and academic purposes.
