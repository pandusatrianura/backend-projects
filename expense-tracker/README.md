# 💰 Expense Tracker CLI

A lightweight, command-line interface (CLI) application built in Go to help you manage your personal finances effortlessly. Track your spending, set budgets, and view detailed summaries directly from your terminal.

![Go Version](https://img.shields.io/badge/Go-1.21+-00ADD8?style=flat&logo=go)
![License](https://img.shields.io/badge/license-MIT-green)

## 🚀 Features

### Core Functionality
- **Add Expenses**: Quickly record new spending with descriptions and amounts.
- **Manage Records**: Update or delete existing expense entries using unique IDs.
- **View History**: List all recorded expenses in a clean, tabular format.
- **Financial Summaries**: 
  - View total spending across all time.
  - Filter summaries by specific months (e.g., "Total expenses for August").

### Advanced Features
- **Categorization**: Group your expenses (e.g., Food, Transport, Bills).
- **Budgeting**: Set monthly limits and receive warnings when you're overspending.
- **Data Export**: Export your financial data to CSV for external analysis.

## 🛠️ Installation

```bash
# Clone the repository
git clone https://github.com/pandusatrianura/expense-tracker.git

# Navigate to the directory
cd expense-tracker

# Build the application
go build -o expense-tracker
```

## 📖 Usage Guide

The application uses a simple command structure:

### Adding Expenses
```bash
$ expense-tracker add --description "Lunch" --amount 20
# Expense added successfully (ID: 1)

$ expense-tracker add --description "Dinner" --amount 10
# Expense added successfully (ID: 2)
```

### Listing Expenses
```bash
$ expense-tracker list
# ID  Date       Description  Amount
# 1   2024-08-06  Lunch        $20
# 2   2024-08-06  Dinner       $10
```

### Summaries
```bash
$ expense-tracker summary
# Total expenses: $30

$ expense-tracker summary --month 8
# Total expenses for August: $30
```

### Deleting Records
```bash
$ expense-tracker delete --id 2
# Expense deleted successfully
```

## 🏗️ Implementation Details

- **Storage**: Data is persisted in a local `JSON` file for portability and simplicity.
- **Argument Parsing**: Built using robust CLI flag handling to ensure smooth user interaction.
- **Error Handling**: 
  - Validates against negative amounts.
  - Handles non-existent IDs gracefully.
  - Ensures date formats are consistent.

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
*Built as part of a backend engineering project.*