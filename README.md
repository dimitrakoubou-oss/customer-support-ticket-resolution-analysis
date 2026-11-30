# Customer Support & Ticket Resolution Analysis

## Project Overview
Analysis of **8,469 customer support tickets** (with PII removed) using **Google BigQuery (SQL)** and **Tableau Public** to evaluate ticket statuses, resolution times, priority bottlenecks, and customer satisfaction (**CSAT**).

## Live Dashboard
- **Tableau Public:** https://public.tableau.com/app/profile/dimitra.koumpourlioti/viz/CustomerSupportTicketResolution/Dashboard1#2

![Customer Support Dashboard](dashboard.png)
## Data Cleaning & Quality Checks (BigQuery)
- Created a cleaned analytical table (`cleaned_tickets`) and standardized data types (`INT64`, `FLOAT64`, `DATE`, `TIMESTAMP`).
- Identified **5,700 NULL values** in `Time to Resolution` and `Customer Satisfaction Rating`, corresponding **100%** to active tickets (`Pending Customer Response`: 2,881 | `Open`: 2,819), while `Closed` tickets (2,769) contain resolution/CSAT records.
- Audited timestamp logic (`First Response Time` vs. `Time to Resolution`) and calculated `resolution_hours` only where `Time to Resolution >= First Response Time` to prevent negative durations from distorting averages.

## Key Findings
- **Ticket Backlog:** **67.3%** of tickets (5,700 / 8,469) remain open or awaiting customer response, while **32.7%** (2,769) are closed.
- **Resolution Time vs. Priority:** Overall average resolution time is **~7.58 hours**, with **High** priority tickets averaging **~8.07 hours**—slower than **Low** and **Medium** tickets, indicating a potential bottleneck in priority routing/escalation.
- **Customer Satisfaction (CSAT):** Average CSAT across closed tickets is **~2.99 / 5.0**, highlighting room for improvement in post-resolution quality and response handling.

## Recommendations
1. **Audit High-Priority Escalation:** Review why `High` priority tickets take longer than lower-priority tickets and introduce clearer SLA alerts/routing rules.
2. **Manage Pending Tickets:** Set automated follow-ups or aging rules for `Pending Customer Response` tickets to prevent stagnation.
3. **Improve CSAT (~2.99):** Pair resolution time tracking with quality reviews on closed tickets to address drivers of low ratings.

##Dataset & Source

**Dataset:** Customer Support Tickets dataset (8,469 records, 16 columns; PII removed).

**Source:** Publicly available dataset obtained from [Kaggle](https://www.kaggle.com/datasets/suraj520/customer-support-ticket-dataset) for educational and portfolio demonstration purposes.
