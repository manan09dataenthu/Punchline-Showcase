# Punchline: design showcase

**Punchline** is a payroll reconciliation platform for Amazon delivery service partners on **ADP and Paycom**, designed by **Manan Sharma** · [Email](mailto:manan09.work@gmail.com)

Weekly reports go in (timecard, HRMS, Amazon Flex and Cortex, dispatch, training). Punchline matches people across systems, checks 27 discrepancy rules, produces a correction report the client approves on their phone before any payroll edit, then checks compliance and the final payroll register and locks the week.

### ▶ [Browse all 66 screens](https://manan09dataenthu.github.io/Punchline-Showcase/)

![Findings](images/findings.jpg)

| | |
|---|---|
| ![Analyst Today](images/today.jpg) | ![Client approval](images/client_approval.jpg) |
| Analyst: one next action per client | Client approves corrections, time off and bonuses |
| ![Lock review](images/lock_review.jpg) | ![Payroll review](images/payroll_review.jpg) |
| Auditor locks the week against four conditions | Supervisor reviews payroll and submits |

## Highlights

- 27 discrepancy rules and 70+ locked business decisions
- 5 roles (analyst, client, auditor, supervisor, admin), 66 screens
- Client approval before any payroll edit; every edit verified by the next upload
- Compliance checks: 60 hours in 7 days, 12-hour day, 10-hour rest, days in a row
- Independent test data with planted discrepancies and answer keys

**[Read the case study →](https://manan09dataenthu.github.io/Punchline-Showcase/case-study.html)**

## Status

Business rules locked and screens designed (Dec 2026). Foundations built and tested (database, upload command, nightly backup); engine report reading in progress; web app started in parallel (Python · PostgreSQL · Django).

*All names and numbers are invented sample data. This repository holds the design only; the product's code is kept separately.*
