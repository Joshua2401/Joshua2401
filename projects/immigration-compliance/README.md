# Immigration Compliance Platform

An internal system that keeps an immigration consultancy's records in step with three government portals, without anyone re-typing anything.

<img src="../../assets/immigration-insights.png" alt="Company insights dashboard with quota expiry by month and companies that need attention" width="100%">

<sub>Prototype screen with invented data. The real system is private.</sub>

| | |
|---|---|
| **Client** | Immigration consultancy, Nigeria (name withheld) |
| **My role** | Design, backend, frontend, data model, scheduled jobs, deployment and operations |
| **Stack** | PHP 8.3, MariaDB, JavaScript (ES modules), cURL, cPanel shared hosting |
| **Status** | Private, in daily use |

## The problem

The consultancy manages foreign employees for many client companies. Each person has a residence permit that expires and a work quota that also expires, and moves through applications, biometrics, payments and renewals on three separate portals.

The portals don't talk to each other and never send notifications, so staff checked them by hand. Permits expired unnoticed. Quotas lapsed. People who had left the country still held quota slots. Answering "what's the state of company X?" took an afternoon.

## What I built

- **Everything syncs on a schedule**: applications, permits, quotas, certificates, biometrics appointments, documents and payments.
- **It shows what needs attention**: permits expiring soon, quotas due for renewal, people who left but still hold a quota, and payments not yet linked.
- **It keeps history.** Each renewal is its own record, so nothing is overwritten.
- **It explains failures.** Staff see who was affected, why, and when the system will try again.
- **It is accountable.** Roles are enforced on the server, and every change a person makes is recorded.

<img src="../../assets/immigration-jobs.png" alt="Scheduled jobs page listing failures by person, with the reason and next retry time" width="100%">

<sub>Prototype screen with invented data. The real system is private.</sub>

## How it works

```mermaid
flowchart LR
    subgraph Portals[Government portals]
        C[Permits]
        Q[Quotas]
        M[Biometrics]
    end
    subgraph Host[Shared hosting]
        CR[One cron entry<br/>every 15 min] --> SCH[Scheduler<br/>timing, locks, back-off]
        SCH --> J[Sync jobs]
        J --> DB[(MariaDB)]
        API[REST API<br/>roles and audit log] --> DB
    end
    J <--> C
    J <--> Q
    J <--> M
    UI[Admin web app] <--> API
```

## Results

- When nothing has changed at a company, checking it takes **about one request** instead of a full download.
- **One scheduler** replaced a collection of separate scripts. Timings can be changed, paused or triggered from the browser.
- In a browser test, status checks while a job was waiting fell from 4 or 5 to **1**.
- The business can now answer a question it couldn't before: who is no longer with us, and how sure are we?

## Case studies

| Read this | If you want to see how I |
|---|---|
| [The sync engine](case-studies/01-sync-engine.md) | turn fragile scripts into one reliable scheduler |
| [Making the background visible](case-studies/02-observability.md) | write errors a non-developer can act on |
| [Data integrity](case-studies/03-data-integrity.md) | model messy real-world records without losing history |
| [The insights dashboard](case-studies/04-insights-dashboard.md) | design a screen that answers a manager's question |
| [Safe automation](case-studies/05-safe-automation.md) | stop an hourly job from destroying its own source |

---

Want a walkthrough, or something like this built? Email [joshuaemmanuel240@gmail.com](mailto:joshuaemmanuel240@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/emmanuel-joshua-3034b7290).

[All projects](../../README.md#projects) | Next: [Immigration Operations Automation](../immigration-automation/README.md)
