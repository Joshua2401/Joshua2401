# Property Records Ledger

One trusted record of every property, document, tenant and payment for a Lagos real-estate company. I built the software, and I digitised the filing cabinets that went into it.

<img src="../../assets/ledger-property.png" alt="Property page with photos, blocks at the address, rent overdue and missing title documents" width="100%">

<sub>Prototype screen with invented data. The real system is private.</sub>

| | |
|---|---|
| **Client** | Real-estate company, Lagos (name withheld) |
| **Portfolio** | 38 properties, including sites with several buildings |
| **My role** | Full-stack developer and project lead, from requirements to handover |
| **Stack** | PHP 8, MySQL, JavaScript (ES modules), AWS S3, PDF generation, OCR in the browser |
| **Status** | In production, actively maintained |

## The problem

Property records lived in filing cabinets, spreadsheets and people's memories. Title documents were hard to find and easy to lose. Nobody could quickly say which properties lacked a title document, which tenants owed rent, or what needed renewing. A portfolio summary for directors or a bank took days.

## What I delivered

- **The web application**: properties, buildings within an address, documents with versions and approval, tenancies, rent, arrears and reminders.
- **Digitisation**: I scanned and indexed the company's physical title documents, survey plans and tenancy agreements, and made them searchable.
- **Photography**: I photographed the portfolio, then edited and filed each picture against its property.
- **A portfolio book**: a print-ready book of all 38 properties, generated from live data, so it can be made again whenever records change.
- **Private cloud storage**: documents are kept in AWS S3 and served only to signed-in users.

<img src="../../assets/ledger-checklist.png" alt="Document checklist showing verified, missing, pending and expired documents for each property" width="100%">

<sub>Prototype screen with invented data. The real system is private.</sub>

## How it works

```mermaid
flowchart LR
    U[Staff in the browser] -->|signed-in requests| A[PHP application]
    A --> D[(MySQL)]
    U -->|direct, time-limited uploads| S[(AWS S3<br/>private storage)]
    A -->|short-lived links| S
    J[Scheduled jobs] --> A
    A -->|approved reminders| E[Email]
```

## Hard problems

**One address, several buildings.** Partway through, the client needed addresses split into separate blocks. I redesigned the model so one record can cover a whole address, several blocks or a single block, without breaking existing data or reports.

**Changes without downtime.** New features were written to keep working before their database changes were applied. Code went out first and the database followed, so staff were never interrupted.

**A bug that only appeared in background tabs.** Text recognition stalled whenever someone switched tabs. I traced it to a drawing step that browsers pause in hidden tabs, and moved the work to a path that isn't paused. Long batches now finish while staff do other things.

**A history people actually read.** The activity log started as raw technical data. I rebuilt it so every entry is a sentence, with the old and new values.

<img src="../../assets/ledger-activity.png" alt="Activity log where each change is written as a plain sentence with old and new values" width="100%">

<sub>Prototype screen with invented data. The real system is private.</sub>

## Results

- **38 properties** in one searchable system.
- Portfolio reports went from **days to seconds**.
- Missing, expired and unverified title documents are flagged automatically, down to each building.
- Overdue rent and expiring tenancies are visible at a glance.

---

Want a walkthrough, or something like this built? Email [joshuaemmanuel240@gmail.com](mailto:joshuaemmanuel240@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/emmanuel-joshua-3034b7290).

[All projects](../../README.md#projects) | Next: [JoshHub News](../joshhub-news/README.md)
