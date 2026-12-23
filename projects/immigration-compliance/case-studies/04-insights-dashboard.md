# The company insights dashboard

[Back to the Immigration Compliance Platform](../README.md)

## Context

Admins needed one place to answer: *"What's the state of this company — or of all of them?"* Before, that meant cross-checking three portals and several spreadsheets.

## What it does

One admin-only page, usable across all companies or for a single company, with these tabs:

- **Overview:** headline tiles, a 12-month quota expiry timeline, occupancy, permit-expiry pressure, quotas due and not renewed, recent renewals, and the companies that need attention most.
- **Companies:** every company with an attention score built from expired and expiring quotas, permits due, people who left but still hold a slot, and records to review.
- **Quotas and Certificates:** every quota and certificate, with each one's renewal shown ("Renewed → …" or "Renews …"). Filters include expiry window, renewal state, occupancy and "still in use". There are "Hide renewed" and "Hide likely unused" switches, bulk selection, CSV export, and merging many certificate PDFs into one file in the browser.
- **In process:** applications the quota authority hasn't approved yet, how long each has waited, and who has to act next.
- **Permit expiry:** only people still with the company. Anyone who has left is left out, with a link to them.
- **No longer with company:** everyone who has left, with the reason and how sure the system is (see [Data integrity](03-data-integrity.md)). People who left the country but still hold a quota are highlighted and listed first.
- **Payments:** with who each was generated for.
- **Preview drawer:** the certificate PDF beside every detail of its quotas, a version-history timeline, and arrow-key navigation through the filtered list.

## Details I'm pleased with

- **"Likely no longer in use."** A quota that expired over 300 days ago and was never renewed is almost certainly abandoned. These are tagged and kept out of the urgent "expired" counts, so real renewal deadlines don't get lost among dead quotas.
- **Instant filtering.** Data is reshaped once on load, with search text and day counts pre-computed. Filtering hundreds of rows stays instant with no framework.
- **Counts on filter chips respect every *other* filter**, so the numbers always match what clicking the chip will show.
- **Small bugs fixed:**
  - Pressing Escape in a dialog also closed the panel behind it.
  - A column ignored its default sort order.
  - A certificate whose positions had all been renewed showed "2/0 positions".
