# The scheduled sync engine

[Back to the Immigration Compliance Platform](../README.md)

## Context

The platform's data comes from three government portals, none of which send notifications. Everything has to be pulled. When I took this on, that pulling was done by a set of separate cron scripts that had grown over time. Each had its own schedule, its own copy of the login logic, and its own way of failing quietly.

## Problems

- **Too much downloading.** Every run downloaded each company's *entire* application and quota lists, even when nothing had changed.
- **Overlapping runs.** Scripts sometimes overlapped. A slow run would still be going when the next one started, and both wrote the same rows.
- **Hammering failing records.** A record that failed got retried on every single run, forever, wasting the portals' patience and our time.
- **Hidden schedule.** Changing when something ran meant editing the server's crontab, which only a developer could do.
- **Dead code.** Old scripts no longer used were still on the server, and still running.

## What I designed

**One entry point, many jobs.** The server's crontab has one line. That line runs a scheduler, which decides which jobs are due. Each job has a schedule written in standard cron syntax (for example "every 20 minutes, Monday to Saturday"), a maximum run time, a title and a plain-English description. The jobs cover:
- discovering new applications
- syncing applicants
- biometrics appointments
- documents
- payments and payment breakdowns
- approval emails
- quota certificates
- housekeeping

**Incremental fetching.** Instead of downloading everything, discovery first reads a cheap summary of each company. It only goes deeper when that summary has changed since last time. It keeps a fingerprint of each company's quota list and only processes the list when the fingerprint changes. When nothing has changed, a company costs about **one request instead of a full download**.

**A work queue for applicants.** When discovery spots a new or changed application, it puts that person in a queue rather than fetching them immediately. The applicant job works through the queue within its time budget, so one busy company can't starve the others.

**Locks.** Each job holds its own lock while it runs, so the same job can never run twice at once, whether it was started by the schedule, by a person on the dashboard, or by hand on the server.

**Back-off.** A record that fails waits longer before each retry (for example 1 hour, then 2, then 4, up to a daily cap). A record that genuinely has nothing yet, such as "no documents uploaded", waits longer than one that hit a temporary error.

**A circuit breaker.** If a portal suddenly reports that most of a company's occupied quota slots are empty, that's almost certainly a portal fault, not a mass resignation. The job refuses to apply the change, records why, and checks again next run.

**Time budgets.** Every job knows how long it's allowed to run. It stops cleanly before the limit and carries on where it left off next time, rather than being killed half-way through a write.

## Bugs fixed along the way

- **Strict SQL mode rejected dates.** The portals' ISO timestamps were rejected by the database's strict mode. They're now converted on the way in, matching what the old, lenient behaviour used to store.
- **PHP and database clocks disagreed.** The two used different timezones, so "is this stale?" checks gave wrong answers. Each comparison now happens on one clock only.
- **New applications from known people were missed.** Discovery skipped them. A rule based on application dates now catches them.
- **A query broke under stricter SQL grouping rules.** It was rewritten so it works under those rules.

## Outcome

- Polling load dropped sharply for companies with no changes.
- Overlapping runs and endless retries are gone.
- Schedules moved out of the crontab and into the web interface (see [Making the background visible](02-observability.md)).
- Old scripts were removed, with a written list of what to delete and why.
