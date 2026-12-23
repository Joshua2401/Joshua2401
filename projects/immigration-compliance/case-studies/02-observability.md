# Making the background visible

[Back to the Immigration Compliance Platform](../README.md)

## Context

Scheduled jobs are invisible by nature. When something went wrong, the only clue was a line in a server log that nobody looked at. A typical message read:

> documents finished — checked: 1, saved: 0, failed: 1

That says something failed. It doesn't say *who*, *why*, or *what happens next*.

## What I built

### A Scheduled Jobs page (admin only)

- **Jobs:** every job with its schedule in plain words, when it last ran and how it went, and when it runs next. Admins can change a job's time with a schedule builder that previews the next few run times before saving. They can also pause a job, run it now, or cancel a queued run.
- **Run history:** every run, how it was started (on schedule, Run now, or by hand), how long it took, and what it did.
- **Log:** the day's log file, readable in the browser.
- **Live status:** jobs that are running show a spinner, and the page announces when they finish or fail.

### Failures that name names

I added one shared reporting helper that every job now uses. Each failure records three things:

- **Who:** the applicant's name and IDs, or the payment, certificate or company.
- **Why:** the portal's *own* error message, translated into plain words. "No answer from the portal", "login refused", "site busy" are clearer than "HTTP 503".
- **When it retries:** for example "next try in 2 h".

So the earlier example now reads:

> ✖ JOHN A SMITH, applicant 123 — documents not read: the portal has no approval record for this application yet · next try in 1 h

Some failures affect a whole company, such as a rejected login. For those, the system writes **one line for the company** that lists everyone affected, instead of the same reason repeated fifty times.

Problems are saved with each run. They appear as a red, expandable list on the job's card and in the run history. The list stays open while the page refreshes in the background.

### An audit trail

A separate **Activity** page records every change a *person* makes, such as notes, schedule changes and settings. It records who made it, when, and what they entered. Automatic syncs are left out, so the trail shows decisions, not noise. Sensitive values are never written to it.

## Outcome

"Something failed" became "this person's document is missing on the portal; it'll retry at 3pm" — a problem a non-developer can understand and act on.
