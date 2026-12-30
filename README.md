<div align="center">

# Personal Expense Tracker

Offline desktop application for income, expenses and budgets

<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"> <img alt="Tkinter" src="https://img.shields.io/badge/Tkinter-3776AB?style=flat-square"> <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white">

</div>

## Features

- Add, edit and delete income and expenses
- Live search and category filters on the dashboard
- Monthly budgets by category, with a warning when a budget is exceeded
- Analytics: total, average, median, highest, lowest, standard deviation and variance, with pie, bar and line charts
- Daily, weekly, monthly, yearly and category reports, with CSV export
- CSV import and export

All data stays on the computer in CSV files. No database or internet connection is needed.

## Run it

Python 3.12 or later on Windows:

```powershell
git clone https://github.com/siam1234-Brand/expense-tracker
cd expense-tracker
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

## Structure

```
main.py       Entry point
gui/          Windows: dashboard, forms, analytics, reports, settings
services/     Business logic, statistics and CSV storage
models/       Expense, income and category
utils/        Constants, helpers and validators
data/         CSV files
```

## Team

Soumik Das Dipon, Md. Mahabubur Rahaman Siam, Dipu Roy and Nahidul Hassan. This is a fork of [Soumikdas3210/expense-tracker](https://github.com/Soumikdas3210/expense-tracker).

---

<div align="center">

<a href="https://github.com/siam1234-Brand">Md. Mahabubur Rahaman Siam</a> | <a href="https://www.linkedin.com/in/md-mahabubur-rahaman-siam-47a283380">LinkedIn</a>

</div>
