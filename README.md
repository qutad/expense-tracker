# Expense Tracker

A simple browser-based expense tracker built with HTML, CSS, and JavaScript. It lets you record income and expenses, view your current balance, and store transactions locally in the browser.

## Features

- Add income transactions
- Add expense transactions using negative amounts
- View total balance
- View total income
- View total expenses
- Delete transactions
- Store transaction history with `localStorage`
- Responsive layout for desktop and mobile screens

## Tech Stack

- HTML
- CSS
- JavaScript

## Getting Started

No installation or build step is required.

### Run Locally

1. Clone or download this repository.
2. Open `index.html` in your browser.

```bash
open index.html
```
Or simply double-click the index.html file.
Usage
1. Enter a transaction description.
2. Enter an amount.
3. Use a positive number for income.
4. Use a negative number for expenses.
5. Click Add Transaction.
6. Hover over a transaction and click x to delete it.
Example:
Salary: 2500
Groceries: -85
Rent: -1200
Project Structure
```
expense-tracker/
├── index.html
├── style.css
├── script.js
├── LICENSE
└── README.md
```

How It Works
Transactions are stored in the browser using localStorage, so your data remains available after refreshing the page or reopening the browser on the same device.
The app calculates:
- Balance by adding all transaction amounts
- Income by adding all positive amounts
- Expenses by adding all negative amounts
License
GNU General Public License v3.0
