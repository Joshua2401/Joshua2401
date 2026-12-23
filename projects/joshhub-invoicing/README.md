# JoshHub Invoicing

Clients, invoices and payments for a small service business.

<img src="../../assets/invoicing-dashboard.png" alt="Invoicing dashboard with money waiting to be paid, payments by month and latest invoices" width="100%">

<sub>Prototype screen with invented data. The real system is private.</sub>

| | |
|---|---|
| **My role** | Design and build |
| **Stack** | PHP 8, MySQL, JavaScript (ES modules) |
| **Status** | Private, a section of the [JoshHub Platform](../joshhub-platform/README.md) |

## What it does

- **Clients**: add, edit and remove, or create one in the middle of writing an invoice.
- **Invoices**: create, update and view, each linked to a client.
- **Payments**: record payments against an invoice, including part payments.
- **Dashboard**: the state of the business at a glance.
- **Settings**: business details and invoice defaults in one place.

<img src="../../assets/invoicing-invoice.png" alt="A part-paid invoice with its balance and two recorded payments" width="100%">

<sub>Prototype screen with invented data. The real system is private.</sub>

## Decisions

**Payments are records, not a "paid" tick.** Real customers pay in parts and make mistakes. Keeping each payment separately means part payments work, and corrections leave a history.

**No leaving the invoice to add a client.** Stopping to create a customer record first is the most common interruption when billing someone new, so the system finds or creates the client while you raise the invoice.

**Security comes from the platform.** Every endpoint needs a signed-in user, using the same [sign-in system](../joshhub-auth/README.md) as every other section.

---

Want a walkthrough, or something like this built? Email [joshuaemmanuel240@gmail.com](mailto:joshuaemmanuel240@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/emmanuel-joshua-3034b7290).

[All projects](../../README.md#projects) | Next: [JoshHub Classroom](../joshhub-classroom/README.md)
