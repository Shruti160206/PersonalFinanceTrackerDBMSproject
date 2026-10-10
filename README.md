# Personal Finance Tracker
 
A full-stack web application for tracking personal spending, setting monthly category budgets, and getting automatic alerts when you overspend. It is built with **Flask** and **MySQL**, and much of the business logic lives in the database itself: **triggers** generate budget alerts, and a **stored procedure** computes the dashboard summary.
 
---
 
## Features
 
- **User accounts:** registration and login, with passwords hashed using bcrypt and sessions managed by Flask-Login.
- **Transactions:** add and delete expenses by category and date, with a filterable transaction history.
- **Monthly budgets:** set a spending limit per category for any month and year.
- **Automatic budget alerts:** a MySQL trigger creates a notification as soon as spending in a category exceeds its budget. A second trigger confirms when spending is back within the limit after a transaction is deleted.
- **Dashboard:** shows this month's total spending, the number of alerts, and the five most recent transactions. The summary comes from the `GetDashboardSummary` stored procedure.
- **Notifications centre:** lists unread alerts first and marks them as read once viewed.
---
 
## Tech Stack
 
| Layer    | Technology |
|----------|------------|
| Backend  | Python, Flask, Flask-RESTful, Flask-Login, Flask-Bcrypt |
| ORM      | SQLAlchemy (Flask-SQLAlchemy), PyMySQL |
| Database | MySQL (triggers, stored procedures, constraints, indexes) |
| Frontend | HTML (Jinja2 templates), CSS, JavaScript (Fetch API) |
 
---
```
Users ──< Transactions >── TransactionCategories
  │                               │
  ├──< Budgets >──────────────────┘
  │
  └──< Notifications
```
 
