SHOP MANAGEMENT & STOCK TRACKER

Mini Project – Gate 0: Problem Formulation
Theme: Ledger and Money Systems
Department: Bachelor of Computer Applications
Institution: KLE Technological University

---

A1. Problem Statement with Stakeholders

Small and medium-sized shopkeepers often maintain product stock, customer details, sales, purchases, and credit/debit transactions manually. Manual records can lead to calculation mistakes, missed entries, unclear stock quantities, and difficulty identifying pending customer payments or supplier dues.

The project proposes a simple digital system that keeps these records in one place and helps the shopkeeper understand the current stock and financial position.

Stakeholders and Their Benefits

Stakeholder| Current Difficulty| Expected Benefit
Shopkeeper / Owner| Manually tracking stock, sales and balances| Centralized records and reports
Customers| Difficulty verifying credit purchases and payments| Clear transaction history
Suppliers| Difficulty tracking outstanding amounts| Purchase records and supplier balances
Shop Staff| Difficulty updating records consistently| Simpler transaction recording

Problem Statement

To develop a user-friendly digital system that manages products, stock, incoming stock, customers, sales, purchases, and credit/debit records in one place, while automatically updating stock quantities and helping the shopkeeper identify outstanding balances and low-stock items.

---

A2. AS-IS and TO-BE Workflows

AS-IS Workflow (Current Manual Process)

1. The shopkeeper receives products from suppliers.
2. Product quantities and purchase amounts are written in notebooks or separate records.
3. When a sale is made, the sale and remaining stock may be updated manually.
4. Customer credit sales and payments are recorded separately.
5. Supplier dues and payments are tracked manually.
6. The shopkeeper calculates stock, sales, and pending balances by checking the records.
7. Errors or missed entries can cause incorrect stock or balance information.

TO-BE Workflow (Proposed Digital Process)

1. The shopkeeper logs in to the system.
2. The dashboard provides access to products, customers, suppliers, sales, purchases, and reports.
3. Products and their minimum stock levels are entered or updated.
4. A purchase or incoming-stock entry increases the available quantity.
5. A sales entry records the sale and decreases available quantity automatically.
6. Customer payments and credit/debit transactions update the customer balance.
7. Supplier purchases and payments update the amount payable to the supplier.
8. The system checks stock levels and shows low-stock alerts.
9. The shopkeeper reviews sales, purchases, stock, and outstanding-balance reports.

Workflow Comparison

AS-IS: Manual Process| TO-BE: Digital Process
Records kept in notebooks| Records centralized in one system
Stock updated manually| Stock updated automatically
Credit/debit balances calculated manually| Balances updated through transactions
Low stock noticed late| Low-stock alerts displayed
Reports require manual calculation| Daily/monthly reports generated

---

A3. Scope, Out-of-Scope, Feasibility and Risks

In Scope

- Login and basic user management.
- Product management: add, edit, delete and search products.
- Stock management and low-stock status.
- Incoming stock and purchase records.
- Customer details and transaction history.
- Sales recording with automatic stock reduction.
- Customer credit/debit and payment tracking.
- Supplier details and outstanding amounts.
- Reports for sales, purchases, stock and outstanding balances.

Out of Scope for the First Version

- Barcode scanner and automatic barcode-based billing.
- Online payment gateway integration.
- Mobile application and cloud synchronization.
- Automatic SMS/WhatsApp payment reminders.
- Multi-branch or multi-store management.
- Advanced accounting and tax filing.

Feasibility Analysis

1. Technical Feasibility:
HTML, CSS and JavaScript (or React) for frontend, Python Flask for backend, and MySQL for database.

2. Operational Feasibility:
The system is designed to be simple and user-friendly, with common shop tasks available through a dashboard.

3. Economic Feasibility:
The project uses commonly available development tools and technologies, making it feasible as a student prototype.

4. Schedule Feasibility:
Development can be completed module by module, starting with login, products, stock, customers, sales, purchases, balances and reports.

Risk Analysis and Mitigation

Risk| Mitigation
Incorrect data entry| Required fields and input validation
Stock or balance calculation errors| Consistent transaction rules and testing
Unauthorized access| Login authentication
Data loss| Regular database backups
Difficulty using the system| Simple forms and instructions
Project delay| Complete and test each module

---

A4. Integration Map V1 – Five Course Areas

Course Area| Where It Appears| Evidence in Project
Web Technology| Frontend pages and forms| HTML, CSS, JavaScript/React
Python Programming| Backend logic| Flask routes for product, purchase, sale and payment operations
Database Management Systems (DBMS)| Data storage| MySQL tables for users, products, customers, suppliers, sales and purchases
Software Engineering / System Analysis| Problem formulation and design| Stakeholder analysis, workflows, scope and risk analysis
Data Analysis / Reporting| Dashboard and reports| Sales, purchases, stock, low-stock items and outstanding balances

---

Theme-Specific Evidence – Rule-Checked Records Register

Governing Rule / Check

A sale must not reduce stock below zero. Available quantity must be checked before confirming a sale.

Record| Governing Rule| Possible Incorrect Decision| System Response
Product Stock Record| Check available quantity before confirming a sale| Sale may be accepted even when requested quantity exceeds available stock| Show an insufficient-stock message and ask the user to correct the quantity or record incoming stock first

---

B1. Governing Rule in One Sentence

Governing Rule: The system must confirm that sufficient stock is available before accepting a sale, and it must not allow the product's stock quantity to become negative.

Record at Risk: Product stock record linked to a sales entry.

The proposed system checks available quantity before confirming the transaction and updates stock only when the sale is valid.

---

Conclusion

The Shop Management & Stock Tracker aims to reduce the difficulties of manual record keeping by bringing stock, customers, sales, purchases, and credit/debit transactions into one digital system.

This project helps improve stock accuracy, maintain financial records, track outstanding balances and make shop management easier and more efficient.
