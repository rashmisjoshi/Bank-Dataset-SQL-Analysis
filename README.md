# MyBank Database Project

## 📌 Overview

This project simulates a **banking database system** named `mybank`.
It is designed to demonstrate key SQL operations, including data creation, retrieval, updates, deletions, and advanced query handling.

The database models a real-world banking environment, containing data about **customers, accounts, transactions, loans, credit cards, branches, and ATMs**.

Seven CSV files are provided as the base tables for importing data into the database:

* **Customers**
* **Accounts**
* **Transactions**
* **Loans**
* **CreditCards**
* **Branches**
* **ATMs**

---

## 🎯 Objectives

The goal of this project is to:

* Build and explore a **relational database** for a banking system.
* Practice SQL queries covering **basic to advanced concepts**.
* Derive meaningful business insights from data.
* Showcase **data integrity and relationships** between different banking entities.

---

## 🗂 Database Structure

### **1. Customers**

* Stores customer details such as ID, name, and age.
* Serves as the central entity linked with accounts, loans, and credit cards.

### **2. Accounts**

* Represents customer bank accounts (e.g., savings, current).
* Includes fields for balance, status (Active/Inactive), and open date.

### **3. Transactions**

* Records financial transactions for each account.
* Tracks transaction type, date, amount, and description.

### **4. Loans**

* Contains loan details including amount, interest rate, status, and repayment dates.

### **5. CreditCards**

* Stores credit card information like credit limits, balances, and customer ownership.

### **6. Branches**

* Represents different physical bank branch locations.

### **7. ATMs**

* Details of ATM locations and their operational status.

---

## 🔍 Example Use Cases

The project demonstrates SQL queries that answer practical business questions, such as:

* **Customer insights:** Total customers, average age, customers with multiple accounts.
* **Account analysis:** Active vs inactive accounts, balances below thresholds, accounts opened before a given date.
* **Loan insights:** Total loan amounts, high-interest loans, repayment deadlines, second-highest loan.
* **Credit card management:** Total credit limits, customers exceeding their credit limits, average balances.
* **Transaction monitoring:** Transactions after a certain date, monthly summaries, latest transaction per account.
* **Operational checks:** Out-of-service ATMs, inactive accounts cleanup, branch-level performance.

---

## 📊 Key Highlights

* Supports **aggregate calculations** (SUM, AVG, COUNT).
* Demonstrates **joins** across multiple tables for richer insights.
* Includes **subqueries** and advanced filtering.
* Simulates **real-world banking operations** like account closures, overdue loans, and credit limit checks.

---

## 🚀 How to Use

1. Create the database `mybank`.
2. Import the provided CSV files into their respective tables.
3. Run the SQL queries (provided in the SQL script) to analyze and explore the dataset.

---

## 📌 Future Improvements

* Add **indexes** and **constraints** for better data integrity.
* Implement **stored procedures** for automated banking operations.
* Extend with **reporting dashboards** for visual insights.

---

## 📜 License

Feel free to use and modify it for learning or development purposes.

---

Would you like me to also create a **visual ER diagram** for these tables (relationships between Customers, Accounts, Loans, etc.) so your README looks more complete and professional?
