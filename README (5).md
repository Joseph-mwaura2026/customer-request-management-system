# Customer Request Management System

A web application that lets retail store staff log customer requests for out-of-stock or unavailable products, and gives purchasing teams consolidated demand reports across 150+ stores.

!\[Dashboard](images/01-dashboard.png)

> \*\*Note:\*\* This repository documents the design and features of a system I built for a retail chain. Source code and company data are not published. All screenshots use sample data.

\---

## The problem

In a large retail chain, fast-selling items run out and customers ask for products the store does not carry. These requests were never recorded in a structured way, so purchasing had no data on real customer demand.

## The solution

Store staff record each customer request in seconds. Every request goes into one central database. Purchasing and area managers get grouped, filterable reports and Excel exports to decide what to stock.

## Key features

|Area|What it does|
|-|-|
|**Request form**|Validated form: store, product, quantity, availability, requester name and employee ID. Opens blank so nothing is submitted by default|
|**Product search**|Search-as-you-type over about 35,800 products, with free-text entry for products not yet on the list (reviewed by admin)|
|**Purchasing report**|Groups identical products, counts requests, totals quantities, ranks most requested items|
|**Store breakdown**|Overall view and per-store view with date filters|
|**Excel export**|Two-sheet workbook: *Overall Demand* and *Store Breakdown*|
|**Role-based access**|Least privilege: store staff create requests, store managers see their store, area managers see their stores' breakdown, admins manage everything|
|**Admin tools**|Manage stores and products, Excel bulk import, user accounts, audit log|
|**Interface**|Corporate blue-and-white dashboard with sidebar, request filters and searchable list|

## Screenshots

|Request form|All requests|
|-|-|
|!\[Form](images/02-request-form.png)|!\[List](images/03-all-requests.png)|

|Purchasing report|Store breakdown|
|-|-|
|!\[Report](images/04-purchasing-report.png)|!\[Breakdown](images/05-store-breakdown.png)|

|Excel export|Admin pages|
|-|-|
|!\[Export](images/06-excel-export.png)|!\[Admin](images/07-admin.png)|

## Architecture

```
Browser (store PC)  ->  Flask app  ->  SQLite database
                          |
                          +-- Role checks and audit log
                          +-- Report queries (group, count, total)
                          +-- openpyxl Excel export
```

* **Backend:** Python, Flask
* **Database:** SQLite (central file database; upgrade path to a server database planned)
* **Frontend:** HTML, CSS, Jinja templates
* **Excel:** openpyxl for export and bulk import
* **Run:** Windows launcher script and production run script

## Problems solved along the way

* **Bad data import:** The first ERP product paste put barcodes in as product names and material numbers as categories. I wrote a cleanup script and rebuilt the import around an Excel upload that keeps the material number as the product code.
* **Slow form:** A 35,000-option drop-down froze the page. I replaced it with a search-as-you-type box.
* **Leftover junk rows:** Heading rows and store codes pasted into the product list were found and removed with a targeted script after checking the data.
* **Safe upgrades:** The app upgrades its own database on start-up and a backup is made before each update, so working data is never lost.
* **Access control:** Added roles and scoped reports after deciding that staff should only see what their job needs.

## Testing

* Tested on a laptop with real-structure data
* Tested in domain controller virtual machines in Oracle VirtualBox to simulate company-network use
* Sample accounts created for store, area manager and admin views

## Deployment plan

1. Test on a company server in the domain
2. Pilot in a small group of stores
3. Roll out to all stores through a desktop shortcut to the request page

## Status

Built and tested. Proposal and pilot deck prepared for company review. `\[update when approved or piloted]`

## Results

`\[add once available: stores piloted, requests logged, items added to stock because of the data]`

## Skills demonstrated

Python · Flask · SQL / SQLite · Data cleaning · Excel automation (openpyxl) · Role-based access control · Audit logging · Windows deployment · Virtual lab testing · Technical documentation · Presenting to non-technical stakeholders

## Author

**Joseph Mwaura**
Store Supervisor transitioning into IT and cybersecurity
GitHub: [Joseph-mwaura2026](https://github.com/Joseph-mwaura2026)

