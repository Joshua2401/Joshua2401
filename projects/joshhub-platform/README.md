# JoshHub Platform

The shared foundation under my own products: one API, one database, one sign-in, many sections.

<img src="../../assets/platform-shell.png" alt="Four JoshHub sections sharing one layout: News, Invoicing, Classroom and Account" width="100%">

<sub>News is the working app with demo data. The other three are prototype screens with invented data.</sub>

| | |
|---|---|
| **My role** | Architecture, build and operation |
| **Stack** | PHP 8, MySQL, JavaScript (ES modules), Python, Capacitor |
| **Status** | Private, running at [joshhub.com.ng](https://www.joshhub.com.ng) |

## Why it exists

I kept building tools that needed the same things: login, roles, an API and a consistent interface. Instead of rebuilding those each time, I made a platform where a new product is a section that plugs in.

## How it works

```mermaid
flowchart LR
  S[Section page] --> AJ[Shared sign-in module]
  AJ --> R[API router]
  R --> MW{Login and role check}
  MW --> C[Section controllers]
  C --> DB[(MySQL)]
  CRON[Scheduled jobs] --> C
  C --> MAIL[Email]
```

- **One way in.** Every request goes through a single router. Each route states whether it needs a login and which role, and that is checked before any other code runs.
- **Sections stay independent.** Each product owns its own controllers and tables, while sharing users and sessions.
- **One interface.** Every section starts from the same layout, so a new product starts from a working shell.

## Decisions

| Decision | Why |
|---|---|
| Plain PHP, no framework | It runs on inexpensive hosting with no build step, and I understand every line |
| Access rules in one table | Security can be reviewed at a glance, and a forgotten check is easy to spot |
| Every query goes through one wrapper | Queries are parameterised by default, which designs out SQL injection |
| One response format | The interface handles success and errors the same way everywhere |

## What runs on it

[News](../joshhub-news/README.md), [Invoicing](../joshhub-invoicing/README.md), [Classroom](../joshhub-classroom/README.md), [Databank](../joshhub-databank/README.md), [Auth](../joshhub-auth/README.md), a mobile companion API and a Python analysis pipeline.

## What I learned

Handling sign-in, roles and responses in one place paid for itself by the third product.

---

Want a walkthrough, or something like this built? Email [joshuaemmanuel240@gmail.com](mailto:joshuaemmanuel240@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/emmanuel-joshua-3034b7290).

[All projects](../../README.md#projects) | Next: [JoshHub Auth](../joshhub-auth/README.md)
