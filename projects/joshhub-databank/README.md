# JoshHub Databank

Share prices, company accounts, dividends, public debt and economic data for Nigeria, in one place.

**It is live: [data.joshhub.com.ng](https://data.joshhub.com.ng).** You can use it now without an account.

<img src="../../assets/databank-company.png" alt="Company page showing the MTN Nigeria share price and a one-year price chart" width="100%">

<sub>Screenshot of the live site, 22 December 2026.</sub>

| | |
|---|---|
| **My role** | Founder. Product idea, financial rules, data standards, testing, publishing and daily operation |
| **Stack** | PHP 8, MariaDB, Python, JavaScript, REST API |
| **Status** | Live, with accounts, paid plans and a documented API |

## The problem

Nigerian market data is public but hard to use. Company results arrive as PDFs, many of them scanned. Dividend notices follow no common format. Economic and debt figures sit on separate government sites. To compare two companies, or check whether a share has beaten inflation, you had to gather and clean the numbers by hand.

## What I built

- **Accounts from PDFs.** The system reads quarterly and annual reports from general companies, banks and insurers, digital or scanned, and turns them into figures you can compare.
- **Dividend history and calendar.** It finds dividend notices among general announcements, then works out the amount, the dates and the yield.
- **Prices and returns.** Daily prices and indices, with history adjusted for bonus issues, splits and share reconstructions. Price return and total return are shown separately.
- **Economy and public debt.** Inflation, exchange rates, interest rates, reserves, GDP, oil, public debt, and treasury bill and bond auctions, each with history and charts.
- **Monthly market report.** Drafted from the platform's own data. A draft that fails a check is held until I review it, and I approve every report before it is published.

<table><tr><td width="50%"><img src="../../assets/databank-debt.png" alt="Public debt page with totals and a growth chart"></td><td width="50%"><img src="../../assets/databank-economy.png" alt="Economy page with exchange rate, inflation, interest rate and reserves"></td></tr></table>

<sub>Screenshots of the live site, December 2026.</sub>

## How it works

One rule shapes the whole system: **a wrong number is worse than a missing one.** Anything it cannot verify goes to a person before it is published.

```mermaid
flowchart LR
    A[Public sources] --> B[Scheduled collection]
    B --> C[Document reading<br/>text, OCR and AI]
    B --> D[Validation]
    C --> D
    D -->|passes| E[(Database)]
    D -->|doubtful| F[Human review]
    F --> E
    E --> G[Website, API<br/>and reports]
```

Bulk imports go through stages too: analyse, preview exactly what will change, commit as a batch, and undo the whole batch if something was wrong.

## Hard problems

**Reports that contradict themselves.** One company's balance sheet had the wrong date printed above a column, so its figures looked like they belonged to another period. I designed a check that compares matching columns, spots the misprint and records what it did.

**Totals that are never printed.** Some companies use an older layout with no "Total Assets" line. The system recognises the layout, works out the total, and accepts it only if it reconciles with the liabilities on the page.

**When a dividend looks like a price fall.** On the ex-dividend date a share is marked down by the dividend. Treated as an ordinary fall, that understates what investors earned. I separated the two, so returns show what a shareholder actually received.

**AI that sounds right but isn't.** A language model can read a messy document well and still pick the neighbouring column. Its answer is treated as a claim to test, never as a fact.

**Running costs.** Free, simple methods run first. Paid AI sees only the pages that need it, sometimes a handful out of a report of 80 or more.

## How I work on it

I develop the Databank with the help of AI coding tools. I set the requirements, trace wrong results back to the source documents, and decide what is accurate enough to go live.

<sub>The Databank provides information only and does not give investment advice.</sub>

---

Want a walkthrough, or something like this built? Email [joshuaemmanuel240@gmail.com](mailto:joshuaemmanuel240@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/emmanuel-joshua-3034b7290).

[All projects](../../README.md#projects) | Next: [Immigration Compliance Platform](../immigration-compliance/README.md)
