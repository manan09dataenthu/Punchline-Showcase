# Punchline: case study

*A payroll reconciliation platform for Amazon delivery service partners (DSPs) on ADP and Paycom. Designed and owned by Manan Sharma.*

![Analyst Today page](images/today.jpg)

## The problem

Delivery companies pay drivers from timecards in their HRMS (ADP or Paycom). Every week those timecards have to be checked by hand against several other sources: Amazon's Flex and Cortex reports, the company's own dispatch sign-out sheet, the Amazon training report, and the HR status report. A payroll analyst typically:

- copies data from 6–8 reports into one spreadsheet,
- matches people across systems that use different IDs and spell names differently,
- looks for missing punches, late or early clock-ins, short or missing lunches, over-hours days, training not tagged, people paid after termination,
- writes up a correction list, chases the client for approval, edits the HRMS, then checks it all again.

It is slow, repetitive and easy to get wrong, and a mistake means someone is paid wrongly.

## The solution

Punchline turns that week into a guided, checked process:

```mermaid
flowchart LR
    A[Weekly reports<br/>timecard, HRMS, Amazon,<br/>dispatch, training] --> B[Checks on upload<br/>dates, columns, duplicates]
    B --> C[Employee glossary<br/>match people across systems]
    C --> D[Reconciliation Master<br/>one row per person per day]
    D --> E[27 discrepancy flags]
    E --> F[Correction Report]
    F --> G[Client approves<br/>corrections, PTO, bonuses]
    G --> H[Analyst edits HRMS<br/>next upload verifies]
    H --> I[Compliance check<br/>and final register check]
    I --> J[Week locked<br/>payroll submitted]
```

1. **Upload.** The analyst drops the week's reports. Wrong dates, missing columns or a file already uploaded are stopped on the spot, with the reason.
2. **Glossary.** People are matched across the HRMS, Amazon and dispatch by ID and by normalised name. Uncertain matches are never guessed; they go to a short review list.
3. **Reconciliation Master.** One row per person per day, with every source side by side.
4. **Flags.** 27 rules check each row: missing punches, early/late against the reference, lunch rules, over-hours, training codes, salaried people on the timecard, terminated or inactive people still working.
5. **Correction Report.** One table per flag with every timestamp, the difference and the tolerance, plus separate tables for time-off and bonus requests and for terminated employees.
6. **Client approval.** The client approves, rejects, changes or questions each row on a phone-friendly page. Nothing is edited in the HRMS without approval.
7. **Verification.** The next upload checks every edit against the decision (Verified or Mismatch).
8. **Compliance and lock.** 60 hours in 7 days, 12-hour days, 10-hour rest and days in a row are checked; the final payroll register is checked; the auditor locks the week against four lock conditions and a lock certificate is written.

## Who uses it

| Role | What they do |
|---|---|
| Payroll Analyst | Daily uploads, glossary review, findings, client contact |
| Client | Approves corrections, time off and bonuses; sees payroll and people changes |
| Auditor | Approves profile changes, compliance sign-off, final register, lock |
| Supervisor | Payroll numbers across clients, submits payroll, lock certificate |
| Admin | Users, organisation, HRMS rule sets, onboarding |

66 screens were designed across these roles. See the [screen gallery](https://manan09dataenthu.github.io/Punchline-Showcase/).

## Design decisions worth talking about

- **Rules first, code second.** 27 flags and 70+ numbered business decisions were written down and locked before any code. Every rule has an ID, so every result can be traced to the rule that produced it.
- **Never guess.** When a name or ID match is uncertain, the record stays apart and goes to review. A duplicate entry is better than paying the wrong person.
- **The HRMS is always right about status.** Terminations reported by a client are recorded separately and checked against each new HRMS report; they never overwrite it.
- **No silent approvals.** Late clients get reminders and escalations; silence never counts as approval.
- **One source of truth.** Everything lives in one database; Excel outputs are generated on demand, and the final reports are frozen at lock.
- **Built for the real users.** Analysts get a Today page with one next action per client; US clients get large buttons, 12-hour times and plain words on their phones.

![Client approval on a phone](images/phone_client_approval.jpg)

## Testing approach

A separate test-data stream builds three sample companies (weekly and biweekly, ADP and Paycom, 12–20 weeks each, across a daylight-saving change and a holiday) with **invented** names and IDs and **planted** discrepancies. Each week has an answer key written from the rules alone, without seeing the engine. A third of the weeks are held back and only run at the end, so the engine cannot be tuned to them.

## Technology

Python engine · PostgreSQL · Django web app · Power BI for dashboard design. Runs locally first; cloud later.

## Status

| Stage | State |
|---|---|
| Business rules | Locked (Dec 2026) |
| Screens (5 roles, 66 screens) | Designed |
| Technical workflow and build plan | Written |
| Foundations (B0): database, upload command, nightly backup with restore test | Built and tested |
| Engine (B1–B5): report reading, matching, flags, outputs | In progress (B1 started) |
| Web app: sign-in, roles, uploads, activity log | Started in parallel (Dec 2026) |
| Web app: findings, approvals, compliance, lock | Planned, after the engine |
| Pilot | Planned |

## My role

Everything: the idea, the payroll domain rules, the workflow and approval design, the screens, the data model and the build plan, working with AI assistants for design, documentation and code.
