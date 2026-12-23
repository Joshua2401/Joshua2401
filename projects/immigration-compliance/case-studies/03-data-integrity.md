# Data integrity: people, cycles and quotas

[Back to the Immigration Compliance Platform](../README.md)

## Context

The domain looks simple: a person, a permit, a quota. In practice:

- **A person goes through many application cycles** (first application, renewals, redesignations, relinquishment). Each cycle has its own application number, but the portal only ever shows the *current* one.
- **A quota is a numbered work slot.** It can be renewed under the same ID or a new one, vacated, refilled by someone else, or quietly dropped.
- **Dependants are linked to their expatriate** by passport number, and passports change between cycles.

Getting this wrong means silently overwriting history or showing the wrong person in a quota slot.

## Decisions

### Every application cycle is its own record

A sync never writes the portal's current data over an older cycle. If the portal returns an application we don't have yet, it's created as a new record built only from the portal's data. The previous cycle stays exactly as it was. This keeps a full, trustworthy history of every renewal.

### Status comes from the cycle, not the person

The portal carries some fields over from the person's *previous* approved cycle. An early version read one of those as "this application is approved". That made in-progress renewals look approved and switched off their biometrics checks. Status is now taken only from fields scoped to the current application.

### Who holds a quota

Quota occupancy was originally matched by application number. That broke after renewals: the quota still carried the *old* number, so the slot showed as "Needs review" even though the right person held it. The quota also records the occupant's person ID, so the system now falls back to that person's latest application.

### Dependants across passport changes

Dependants are matched against **every passport their expatriate has ever held**, not just the current one. So a renewal with a new passport doesn't orphan the family.

### Renewal chains

Each certificate and quota is linked to the version it renewed:
- **Same quota ID:** the link is certain.
- **New quota ID:** matched by position and expiry, with a confidence score.
- **Admin override:** an admin can choose the previous version by hand, or mark it as new. Overrides survive every automatic re-link.

### Working out who has left

There was no "left the company" field anywhere. I derive it, and label how sure we are:

| Confirmed | Likely (from the quota list) |
|---|---|
| Relinquishment approved | Replaced: their quota is now held by someone else |
| Relinquishment in progress | Their quota is shown as empty |
| A staff note says they left the country | Their quota is no longer on the company's list |
| | Approved, but not on any quota |
| | Their quota lapsed long ago and was never renewed |

Dependants follow their expatriate. There's a safeguard: a company whose quotas have never been synced doesn't have everyone marked as gone.

### Dates and clocks

The web server and the database ran on different timezones. Every comparison now happens on one clock. Portal timestamps are converted before storage, so strict SQL mode accepts them.

## Outcome

- History is never overwritten.
- Quota occupancy is right after renewals.
- Families stay linked across passport changes.
- The business gets an answer to a question it couldn't answer before: *who is no longer with us, and how sure are we?*
