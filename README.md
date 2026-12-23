# Ligatrix

**We build the systems your company runs on, and hand you the keys.**

Ligatrix designs and builds custom internal systems for companies: operations portals, workflow and approval tools, dashboards,
integrations between the software you already use, and client portals. When the work is done, the code, the documentation and every
access move to you.

[Book a 30-minute call](https://ligatrix.com/contact) · [ligatrix.com](https://ligatrix.com) · info@ligatrix.com

## What we build

- **Operations portals**: requests, approvals and records in one place, with a clear owner for every step.
- **Workflow tools**: the process your team runs on spreadsheets and email, turned into software with an audit trail.
- **Dashboards**: the numbers leadership asks for every week, live and from the source.
- **Integrations**: your CRM, helpdesk, accounting and code platforms speaking to each other through one consistent shape.
- **Client portals**: a place where your customers see status, documents and next steps without emailing you.

## What you own at handover

Every system we build ends with a complete handover, so you are never locked in:

| You receive | Where to see an example |
|---|---|
| The code, with the commands that run it and test it | [the worked example's code](https://github.com/ligatrix-com/ligatrix-handover/tree/main/examples/corvane-order-desk/code) |
| Architecture notes | [architecture](https://github.com/ligatrix-com/ligatrix-handover/blob/main/examples/corvane-order-desk/docs/architecture.md) |
| Your data, exported and restored in a drill | [the worked example's data](https://github.com/ligatrix-com/ligatrix-handover/tree/main/examples/corvane-order-desk/data) |
| Backups proven by a real restore, on your own infrastructure | [ligatrix-infra](https://github.com/ligatrix-com/ligatrix-infra) |
| The test suite, running in CI on every change | every repository below |
| An access-transfer list: accounts, secrets, admins | [access transfer](https://github.com/ligatrix-com/ligatrix-handover/blob/main/examples/corvane-order-desk/docs/access-transfer.md) |

## Start here

| Repository | What it is |
|---|---|
| [ligatrix-handover](https://github.com/ligatrix-com/ligatrix-handover) | Hand over a system: code, data, runbooks and a restore drill, every file checked by checksum. |
| [ligatrix-ledger](https://github.com/ligatrix-com/ligatrix-ledger) | Double-entry ledger: exact to the cent, append-only, with period close and reports that tie. |
| [ligatrix-invoicing](https://github.com/ligatrix-com/ligatrix-invoicing) | Invoices with gap-free numbering, tax, PDFs and reminders, posted straight to the ledger. |
| [ligatrix-portal](https://github.com/ligatrix-com/ligatrix-portal) | A working operations portal: request intake, approvals, audit trail and handover export. |
| [ligatrix-integrations](https://github.com/ligatrix-com/ligatrix-integrations) | Webhooks, CRM and helpdesk events in one validated shape: signed, deduped and retried. |
| [ligatrix-infra](https://github.com/ligatrix-com/ligatrix-infra) | Hardened container, PostgreSQL and nginx, with nightly backups proven by a real restore. |

## How we work

- Every change is reviewed and tested before it ships, and every repository runs its tests in CI.
- Documentation is part of the delivery, not an afterthought: architecture notes, a runbook and decision records ship with the code.
- We build on open, well-understood technology, so any competent team can run what we hand over.
- Security is designed in from the first commit: least-privilege access, secrets kept out of code, dependencies reviewed.

Every repository here is MIT-licensed. Issues and pull requests are welcome.

---

**Have a system you need built?** [Book a 30-minute call](https://ligatrix.com/contact). Security reports: info@ligatrix.com.
