# JoshHub News

A personal news desk. It checks about 40 Nigerian and international sources every hour, merges repeated coverage into single stories, and sends one short email each morning.

<img src="../../assets/news-dashboard.png" alt="News dashboard with stories merged from several sources and short key points" width="100%">

<sub>From the working app, with demo data.</sub>

| | |
|---|---|
| **My role** | Everything: idea, design, build and operation |
| **Stack** | PHP 8, MySQL, JavaScript (ES modules), RSS and Atom, cron, optional LLM |
| **Status** | Private, running on the [JoshHub Platform](../joshhub-platform/README.md) |

## The problem

Following the news through several apps cost me a lot of time and still showed me the same story ten times. I wanted one place that was balanced, short, and arrived on its own.

## What it does

- **Merges duplicates.** When several outlets report the same event, it becomes one story with 2 or 3 key points and links to every source.
- **Ranks by what matters**: how many outlets covered it, how much I trust each one, my interests, and how fresh it is.
- **Stays balanced.** Each section has a cap, so no single topic crowds out the rest.
- **Finds opportunities.** Public offers, bonds, dividends and grants get their own list.
- **Mutes noise** such as betting tips and sponsored posts before it is stored.

<p align="center"><img src="../../assets/news-email.png" alt="Morning email with the day's stories" width="460"></p>
<p align="center"><sub>The morning email, with demo data.</sub></p>

## How it works

```mermaid
flowchart LR
  F[About 40 feeds] -->|hourly| P[Parse and clean]
  P --> D[Drop duplicates<br/>and muted topics]
  D --> C[Group the same event<br/>across outlets]
  C --> K[Pick key points]
  K --> AI{Optional LLM polish}
  AI --> DB[(Stories)]
  DB --> UI[Dashboard]
  DB --> M[Morning email]
```

## Decisions worth explaining

- **It works without AI.** Grouping uses classic text search techniques, and key points come from the outlets' own sentences. The LLM is an extra, not a dependency.
- **A wrong merge is worse than a missed one.** Grouping is deliberately cautious. I tuned it on hand-written hard cases, such as the same match with a different score, and on a synthetic test of 1,200 articles.
- **Feeds are treated as untrusted.** Content is stripped to text on the way in and escaped on the way out.
- **Cheap to run.** Unchanged feeds cost almost nothing to check, failing feeds are tried less often, and a lock stops runs from overlapping.
- **One person can run it.** Every run is logged, and the dashboard shows which sources are failing.

## What I learned

Short, formulaic headlines are where text matching struggles. The right answer was cautious defaults and visible sources, not more cleverness.

---

Want a walkthrough, or something like this built? Email [joshuaemmanuel240@gmail.com](mailto:joshuaemmanuel240@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/emmanuel-joshua-3034b7290).

[All projects](../../README.md#projects) | Next: [JoshHub Platform](../joshhub-platform/README.md)
