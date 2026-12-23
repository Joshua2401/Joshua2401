# Immigration Operations Automation

A desktop tool that reads passports, recognises scanned letters, fills in long permit applications and uploads the right documents. The operator watches, and stays in control.

<img src="../../assets/automation-job.png" alt="A new expatriate application in progress, with passport fields, document status and a live log" width="100%">

<sub>Prototype screen with invented data. The real system is private.</sub>

| | |
|---|---|
| **Client** | Immigration-services firm, Nigeria (name withheld) |
| **Stack** | Python, Flask, Playwright, Tesseract OCR, JavaScript, with a PHP and MySQL back office |
| **Runs on** | The operator's own Windows PC, connected to the office scanner and printer |
| **Status** | Private |

## The problem

Every residence permit application meant typing passport details into a long form, scanning signed letters one by one, renaming every file, and finding the right document for each of 8 to 12 upload slots. The slots change with the applicant's age, relationship and type of service. One wrong date or one document in the wrong slot could get an application rejected.

## What I built

| Job | What it does |
|---|---|
| New expatriate | Reads the passport, finds the right quota, fills in the profile, uploads the documents |
| Dependant | The same for spouses, children, parents and siblings, linked to the main applicant |
| Renewal and redesignation | Finds the existing record and re-uses documents already on file |
| Change of employment | Updates only the fields that changed |
| Invoices and e-permits | Prints paid invoices and saves approved permits with consistent names |
| Letter scanner | Scans, recognises the letter type, reads who it is for, and names the file |

<img src="../../assets/automation-scanner.png" alt="Letter scanner results: five letters recognised, named and matched to people" width="100%">

<sub>Prototype screen with invented data. The real system is private.</sub>

## Rules I designed it around

- **Never guess on fields that matter.** Quota selection and approval checks need an exact match, or the job stops with a clear message.
- **Skip rather than misplace.** A document is uploaded only when it clearly matches a slot. Otherwise the slot is left for the operator.
- **The operator's files win.** Automatic sources only fill slots the operator left empty.
- **Stop means stop.** Every job shows a live log, and the Stop button ends any run within about a second.

## Hard problems

**Large passport scans.** The server rejected uploads over roughly 1 MB. I built compression that steps quality down until the file fits, in the browser and again on the server. In testing, a 19 MB scan went out at about 0.7 MB.

**Telling similar letters apart.** An "acceptance of appointment" must never be mistaken for the appointment letter. The classifier recognises about 15 letter types from the title first, then phrases in the body, with rules for what a letter is *not*.

**Slow scanning.** Each page is now read while the feeder is still pulling the next sheet, across several CPU cores.

**Real hardware.** Some scanner drivers send an empty last page, default to the wrong paper size or reject certain resolutions. The tool handles each case and falls back to safe settings.

## Results

- Reading a batch of 5 letters went from **8.1 seconds to 1.9 seconds**.
- Passport files go from tens of megabytes to **under 1 MB**.
- Common applications that were typed, scanned, named and matched by hand now start with **one click**.

---

Want a walkthrough, or something like this built? Email [joshuaemmanuel240@gmail.com](mailto:joshuaemmanuel240@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/emmanuel-joshua-3034b7290).

[All projects](../../README.md#projects) | Next: [Property Records Ledger](../property-ledger/README.md)
